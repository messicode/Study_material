# Modern Platform Trust Architecture

## How Windows 11 and Ubuntu Linux Establish, Verify, Maintain, and Rebuild Trust from Power-On to Shutdown

---

## Purpose and Scope

This document explains how a modern computer establishes trust from the moment the power button is pressed until the system shuts down and starts again.

The objective is not to memorize acronyms such as:

- UEFI
- TPM
- PCR
- Secure Boot
- Measured Boot
- DRTM
- Intel TXT
- ACM
- BitLocker
- LUKS
- VBS
- HVCI

Instead, the objective is to understand the underlying process and the responsibility of each component.

The central question is:

**When an operating system starts, how can it determine whether the platform, firmware, boot components, and security configuration are in an acceptable state?**

The beginning of the startup process is largely common between operating systems. The machine does not initially start "as a Windows computer" or "as a Linux computer."

It starts as a hardware platform:

text

```
Power
  ↓
Processor
  ↓
Platform firmware
  ↓
TPM
  ↓
UEFI boot manager
  ↓
Selected operating-system bootloader
```

Only after UEFI selects and launches an operating-system bootloader does the process divide into paths such as:

- Windows 11
- Ubuntu Linux

---

# 1. The Five Fundamental Operations

Before following the boot process, it is important to distinguish five operations that are often incorrectly treated as the same thing.

## 1.1 Execution

Execution means the processor is running instructions.

Conceptually:

cpp

```
void executeComponent(const Component& component)
{
    // Transfer processor control to the component's entry point.
    // In a real machine, this may involve changing execution modes,
    // page tables, security state, stack configuration, and privileges.
    jumpToEntryPoint(component.entryPoint);
}
```

Execution alone does not prove that the component is safe or trusted.

A processor can execute:

- authorized code
- unauthorized code
- correctly signed code
- vulnerable code
- malicious code

Other security mechanisms decide whether the code should be permitted to execute.

## 1.2 Verification

Verification asks:

**Is this component authorized by a trusted authority?**

A simplified verification operation is:

cpp

```
bool verifyComponent(
    const Component& component,
    const PublicKey& trustedPublicKey)
{
    // Calculate a cryptographic fingerprint of the component.
    Hash256 calculatedDigest =
        SHA256(component.contents);

    // Verify that the component's signature was produced by the
    // private key corresponding to a trusted public key.
    return verifyDigitalSignature(
        trustedPublicKey,
        calculatedDigest,
        component.signature
    );
}
```

Verification contributes to a policy decision:

cpp

```
if (verifyComponent(bootloader, trustedKey))
{
    // The component is authorized by the current trust policy.
    executeComponent(bootloader);
}
else
{
    // The component is not authorized, so execution is blocked.
    blockExecution(bootloader);
}
```

This is the fundamental idea behind Secure Boot.

## 1.3 Measurement

Measurement asks:

**What exact component or configuration was observed?**

A measurement is generally a cryptographic hash:

cpp

```
Hash256 measureComponent(const Component& component)
{
    // SHA-256 produces a fixed-size fingerprint of the component.
    // Changing even one bit normally produces a different digest.
    return SHA256(component.contents);
}
```

Measurement does not automatically mean approval.

Malicious code can still be measured:

cpp

```
void recordComponent(const Component& component)
{
    // Measuring the component records its identity.
    // It does not claim that the component is trustworthy.
    Hash256 digest = measureComponent(component);

    TPM2_PCR_Extend(
        component.assignedPcr,
        digest
    );
}
```

This is the fundamental idea behind Measured Boot.

## 1.4 Policy-Based Secret Release

A TPM can protect a secret so that it is usable only when a policy is satisfied.

Conceptually:

cpp

```
TpmResult requestProtectedSecret(
    const TpmProtectedObject& object,
    Secret& outputSecret)
{
    // Read the current measured platform state.
    PlatformState currentState =
        readCurrentPlatformState();

    // Evaluate the TPM policy associated with the protected object.
    if (!policyIsSatisfied(
            object.authorizationPolicy,
            currentState))
    {
        // The platform state does not satisfy the policy.
        return TpmResult::PolicyFailure;
    }

    // The TPM authorizes access to the protected secret.
    outputSecret =
        TPM2_Unseal(object);

    return TpmResult::Success;
}
```

This concept is used by technologies such as:

- Windows BitLocker
- Linux LUKS2 with TPM-backed unlocking
- device identity keys
- certificate private keys
- attestation keys

## 1.5 Attestation

Attestation asks:

**Can this machine provide cryptographically protected evidence of its measured state to another party?**

A verifier sends a fresh random challenge called a nonce. The TPM includes that challenge in its signed response so an older response cannot simply be replayed.

Conceptually:

cpp

```
AttestationResponse createAttestation(
    const Nonce& verifierNonce)
{
    // Select the PCRs the verifier wants to inspect.
    PcrSelection selectedPcrs = {0, 2, 4, 7};

    // Ask the TPM to sign a quote containing the selected PCR state
    // and the verifier's fresh nonce.
    TpmQuote quote =
        TPM2_Quote(
            attestationKey,
            selectedPcrs,
            verifierNonce
        );

    // Return both the protected quote and the event log that
    // explains how the PCR values were produced.
    return {
        .quote = quote,
        .eventLog = readTpmEventLog()
    };
}
```

The verifier then evaluates the response:

cpp

```
bool verifyAttestation(
    const AttestationResponse& response,
    const Nonce& issuedNonce)
{
    // Confirm that this response includes the current challenge.
    // This helps prevent reuse of an old valid quote.
    if (response.quote.nonce != issuedNonce)
    {
        return false;
    }

    // Verify that the quote was signed by an accepted TPM
    // attestation key.
    if (!verifyTpmQuoteSignature(response.quote))
    {
        return false;
    }

    // Replay the event log and verify that it produces the
    // PCR values signed by the TPM.
    if (!replayEventLogAndMatchPcrs(
            response.eventLog,
            response.quote.pcrValues))
    {
        return false;
    }

    // A valid signature proves authenticity of the evidence.
    // A separate policy still determines whether the state is acceptable.
    return organizationPolicyAccepts(
        response.quote.pcrValues,
        response.eventLog
    );
}
```

Attestation does not automatically mean:

"This computer is secure."

It means:

"Here is TPM-protected evidence about this computer's measured state."

A policy engine must still interpret that evidence.

---

# 2. Essential Definitions

## 2.1 Hash

A hash is a fixed-length mathematical fingerprint of data.

For example:

cpp

```
Hash256 calculateHash(
    const unsigned char* data,
    size_t dataLength)
{
    Hash256 result;

    // Process the input through the SHA-256 cryptographic hash function.
    SHA256(
        data,
        dataLength,
        result.bytes
    );

    return result;
}
```

A good cryptographic hash function has several important properties:

- The same input produces the same digest.
- A small input change produces a substantially different digest.
- It is computationally difficult to reconstruct the original data from only the digest.
- It is computationally difficult to find two different useful inputs with the same digest.

The digest identifies the measured bytes. It does not encrypt those bytes.

## 2.2 Encryption

Encryption transforms readable data into unreadable ciphertext using a key.

cpp

```
Ciphertext encryptData(
    const Plaintext& plaintext,
    const EncryptionKey& key)
{
    // Encryption is reversible when the correct key is available.
    return AES_GCM_Encrypt(
        key,
        plaintext
    );
}
```

Decryption reverses the operation:

cpp

```
Plaintext decryptData(
    const Ciphertext& ciphertext,
    const EncryptionKey& key)
{
    // The correct key and authentication information are required
    // to recover the original data.
    return AES_GCM_Decrypt(
        key,
        ciphertext
    );
}
```

The distinction is:

**Hashing:**

- Produces a fingerprint.
- It is not meant to be reversed.

**Encryption:**

- Protects data confidentiality.
- It is meant to be reversed using an authorized key.

## 2.3 Digital Signature

A digital signature helps prove:

1. The signed data has not been changed.
2. The signer possessed the corresponding private key.

Signing can be visualized as:

cpp

```
DigitalSignature signComponent(
    const Component& component,
    const PrivateKey& privateKey)
{
    // First calculate a digest of the component.
    Hash256 digest =
        SHA256(component.contents);

    // Sign the digest using the publisher's protected private key.
    return signDigest(
        privateKey,
        digest
    );
}
```

Verification uses the corresponding public key:

cpp

```
bool verifySignedComponent(
    const Component& component,
    const PublicKey& publicKey)
{
    // Recalculate the digest from the component received by the machine.
    Hash256 calculatedDigest =
        SHA256(component.contents);

    // Verify the signature using the trusted public key.
    return verifySignature(
        publicKey,
        calculatedDigest,
        component.signature
    );
}
```

If the component changes after signing:

cpp

```
// Simulate modification of one byte in the signed component.
component.contents[500] ^= 0x01;

// The newly calculated digest no longer matches the signed digest,
// so verification should fail.
bool valid =
    verifySignedComponent(
        component,
        trustedPublicKey
    );
```

An attacker who changes the component generally cannot create a valid replacement signature without the trusted private key.

## 2.4 Chain of Trust

A chain of trust means one component validates another component before transferring control to it.

text

```
Firmware
   verifies
      ↓
Operating-system bootloader
   verifies
      ↓
Operating-system loader or kernel
   verifies
      ↓
Boot-critical modules and drivers
```

A simplified implementation looks like:

cpp

```
bool continueChainOfTrust(
    const Component& currentComponent,
    const Component& nextComponent)
{
    // The current trusted component validates the next component.
    if (!currentComponent.verify(nextComponent))
    {
        return false;
    }

    // Control is transferred only after successful validation.
    executeComponent(nextComponent);

    return true;
}
```

The chain is only as strong as:

- its initial root of trust
- its trusted keys
- its verification implementation
- its revocation policy
- the integrity of the components performing verification

## 2.5 Root of Trust

A root of trust is a component or mechanism accepted as the foundation for subsequent trust decisions.

Examples can include:

- immutable or hardware-protected processor startup logic
- platform firmware security mechanisms
- TPM identities and protected functions
- Secure Boot trust anchors
- processor-specific authenticated launch mechanisms

A root of trust is not necessarily one single chip. Modern systems can contain multiple roots of trust for different purposes.

## 2.6 UEFI

UEFI means:

**Unified Extensible Firmware Interface**

UEFI provides the pre-operating-system environment responsible for activities such as:

- early processor and chipset initialization
- memory initialization
- device discovery
- boot-option management
- Secure Boot enforcement
- TPM interaction
- loading UEFI drivers and applications
- transferring control to an operating-system bootloader

UEFI replaces many aspects of the older legacy BIOS boot model.

## 2.7 TPM

TPM means:

**Trusted Platform Module**

A TPM is a security component that provides protected cryptographic capabilities, including:

- key generation
- protected private-key operations
- PCR storage
- sealing and unsealing
- random-number generation
- attestation
- nonvolatile security storage

A useful mental model is:

text

```
TPM = protected cryptographic evidence and key-processing device
```

The TPM is not:

- the operating system
- the entire BIOS
- a general application processor
- the disk-encryption system itself
- a device that continuously approves every CPU instruction

---

# 3. Complete Lifecycle Overview

## COMMON PLATFORM PATH

text

```
Power button
    ↓
Power rails stabilize
    ↓
Processor released from reset
    ↓
Platform firmware starts
    ↓
Processor, chipset, and memory initialized
    ↓
TPM initialized
    ↓
Firmware measurements extended into TPM PCRs
    ↓
UEFI devices and boot options initialized
    ↓
Secure Boot verifies selected EFI boot image
    ↓
Selected EFI image is measured
    ↓
Operating-system-specific path begins
```

## WINDOWS PATH

text

```
Windows Boot Manager
    ↓
Windows Loader
    ↓
BitLocker volume unlock, if enabled
    ↓
Windows kernel and boot-critical drivers
    ↓
Optional Secure Launch / DRTM
    ↓
Optional Hyper-V and VBS
    ↓
Optional HVCI and Credential Guard
    ↓
Windows services and sign-in
```

## UBUNTU PATH

text

```
Microsoft-signed shim
    ↓
Canonical-signed GRUB
    ↓
Signed Linux kernel
    ↓
initramfs
    ↓
Optional TPM-backed LUKS unlock
    ↓
Real root filesystem
    ↓
systemd
    ↓
Ubuntu services and sign-in
```

## COMMON RUNTIME AND SHUTDOWN CONCEPTS

text

```
Processes execute
    ↓
Runtime security policies enforced
    ↓
Shutdown requested
    ↓
Applications and services stopped
    ↓
Filesystems and storage flushed
    ↓
Runtime secrets discarded
    ↓
TPM shutdown transition performed
    ↓
Platform enters off state
    ↓
Next power-on reconstructs measured trust
```

---

# 4. Common Platform Startup

The following stages occur before the selected operating system gains control.

## Stage 1: The Power Button Is Pressed

The power button does not directly execute Windows or Linux. It signals platform power-management logic.

The physical process is approximately:

text

```
Standby power is already available
        ↓
Power-button signal is detected
        ↓
Main voltage rails are enabled
        ↓
Power rails stabilize
        ↓
Power-good signals are asserted
        ↓
Processor is released from reset
```

Conceptually:

cpp

```
void powerOnPlatform()
{
    // Enable the platform's main power rails.
    enableMainPowerRails();

    // Wait until voltages and clocks are within acceptable limits.
    waitForVoltageStabilization();

    // Inform the processor and chipset that power is stable.
    assertPowerGoodSignal();

    // The processor can now leave its reset state.
    releaseProcessorFromReset();
}
```

At this point:

- Windows is not running.
- Linux is not running.
- The operating-system kernel is not loaded.
- UEFI firmware has not yet completed initialization.

## Stage 2: Processor Reset and Initial Execution

When released from reset, the processor starts from an architecture-defined state.

Conceptually:

cpp

```
void processorResetEntry()
{
    // Establish the processor's architecture-defined reset state.
    configureInitialProcessorState();

    // Obtain the platform firmware entry location.
    Address firmwareEntry =
        locateFirmwareResetEntry();

    // Transfer control to the earliest platform firmware code.
    jumpToAddress(firmwareEntry);
}
```

In real systems, this process may involve:

- processor-internal initialization
- platform security engines
- microcode loading
- boot processor selection
- temporary execution environments
- vendor-specific verification mechanisms

The important point is that the OS is not performing this work.

## Stage 3: Early Firmware Initialization

The earliest firmware establishes enough processor and chipset state to continue booting.

cpp

```
void initializeEarlyFirmware()
{
    // Initialize the bootstrap processor and required processor state.
    initializeBootProcessor();

    // Apply processor microcode according to the platform design.
    applyProcessorMicrocode();

    // Initialize essential chipset functions.
    initializeChipset();

    // Establish temporary memory if full DRAM is not yet available.
    establishTemporaryMemory();

    // Initialize early platform security mechanisms.
    initializeFirmwareSecurityFeatures();
}
```

## Stage 4: Memory Initialization and DRAM Training

The firmware initializes the memory controller and trains installed DRAM.

DRAM training determines timing and electrical parameters needed for reliable communication with memory.

A conceptual model is:

cpp

```
bool initializeSystemMemory()
{
    // Configure the processor's or chipset's memory controller.
    configureMemoryController();

    // Search for timing and signaling parameters that work reliably.
    if (!performDramTraining())
    {
        // The machine cannot continue without usable system memory.
        reportMemoryInitializationFailure();
        haltPlatform();
        return false;
    }

    // Make the trained DRAM available to firmware.
    enableMainSystemMemory();

    return true;
}
```

A deliberately simplified training loop is:

cpp

```
bool performDramTraining()
{
    // Try a range of possible timing configurations.
    for (int timing = minimumTiming;
         timing <= maximumTiming;
         ++timing)
    {
        // Program the candidate timing into the memory controller.
        configureMemoryTiming(timing);

        // Write and read test patterns to evaluate reliability.
        if (runMemoryPatternTest())
        {
            // Preserve the working timing parameters.
            saveWorkingTiming(timing);
            return true;
        }
    }

    // No acceptable timing configuration was found.
    return false;
}
```

Real DRAM training is far more complex and includes platform-specific calibration of multiple channels, ranks, devices, voltages, delays, and signal relationships.

## Stage 5: TPM Startup

The firmware starts or resumes communication with the TPM according to the current power transition.

cpp

```
bool initializeTpm()
{
    // Determine whether this is a cold start, resume, or another
    // platform transition requiring a particular TPM startup mode.
    TpmStartupType startupType =
        determineTpmStartupType();

    // Issue the TPM startup command.
    TpmResult result =
        TPM2_Startup(startupType);

    if (result != TpmResult::Success)
    {
        // Platform policy determines whether boot can continue
        // with reduced security or must stop.
        reportTpmInitializationFailure();
        return false;
    }

    return true;
}
```

TPM startup does not normally erase all TPM data.

A simplified state model is:

cpp

```
struct SimplifiedTpmState
{
    // PCRs hold values used during measurement and policy evaluation.
    PcrBank pcrValues;

    // Persistent objects can survive normal shutdown and restart.
    PersistentObject persistentObjects[32];

    // TPM NV indexes contain nonvolatile TPM-managed information.
    NvIndex nonvolatileIndexes[32];

    // Clock and orderly-state information support TPM operations.
    TpmClockState clockState;
};
```

PCR behavior depends on the PCR, TPM startup transition, and applicable specification. Boot-related PCRs are reconstructed for the new boot rather than accumulating every historical boot forever.

The Trusted Computing Group's PC Client Platform Firmware Profile defines firmware-to-TPM responsibilities including boot measurements, PCR usage, event reporting, and platform power transitions.

References:

- [Trusted Computing Group](https://trustedcomputinggroup.org/)
- [Trusted Computing Group specifications](https://trustedcomputinggroup.org/resource/pc-client-specific-platform-firmware-profile-specification/)

---

# 5. Static Root of Trust for Measurement

Early firmware measurement is part of a model called:

**Static Root of Trust for Measurement, or SRTM.**

"Static" means measurement begins from the platform's initial startup path and grows from that original measurement chain.

text

```
Initial platform measurement
        ↓
Additional firmware measurement
        ↓
UEFI driver measurement
        ↓
Secure Boot policy measurement
        ↓
Operating-system bootloader measurement
```

Microsoft describes SRTM as the measurement of early UEFI components during the static startup chain.

References:

- [Microsoft Learn](https://learn.microsoft.com/en-us/)
- [Microsoft](https://www.microsoft.com/)

A conceptual firmware measurement routine is:

cpp

```
void performEarlyFirmwareMeasurements()
{
    // Measure an early firmware region into a designated PCR.
    measureFirmwareComponent(
        0,
        earlyFirmwareRegion,
        "Early platform firmware"
    );

    // Measure relevant platform configuration into another PCR.
    measureFirmwareComponent(
        1,
        platformConfiguration,
        "Platform configuration"
    );
}
```

The measurement helper could look like:

cpp

```
void measureFirmwareComponent(
    unsigned int pcrNumber,
    const FirmwareComponent& component,
    const std::string& description)
{
    // Calculate the SHA-256 fingerprint of the component.
    Hash256 componentDigest =
        SHA256(
            component.data,
            component.size
        );

    // Extend the digest into the selected TPM PCR.
    TPM2_PCR_Extend(
        pcrNumber,
        componentDigest
    );

    // Record a descriptive entry in the TPM event log.
    appendToTpmEventLog(
        pcrNumber,
        componentDigest,
        description
    );
}
```

---

# 6. PCRs and the Extend Operation

PCR means:

**Platform Configuration Register**

A PCR stores an accumulated cryptographic value representing an ordered measurement history.

A PCR is not normally changed like a regular variable.

The incorrect mental model is:

cpp

```
void incorrectPcrModel(
    unsigned int pcrNumber,
    const Hash256& measurement)
{
    // This incorrectly treats a PCR as ordinary writable memory.
    PCR[pcrNumber] = measurement;
}
```

The correct conceptual model is:

text

```
New PCR = HASH(Old PCR || New measurement)
```

The `||` notation means concatenation.

Microsoft documents PCR extension in this form:

text

```
PCR[N] = HASHalg(PCR[N] || ArgumentOfExtend)
```

Reference:

- [Microsoft Learn](https://learn.microsoft.com/)

A teaching implementation is:

cpp

```
Hash256 extendPcr(
    const Hash256& oldPcrValue,
    const Hash256& newMeasurement)
{
    // A SHA-256 value is 32 bytes, so two values require 64 bytes.
    unsigned char combined[64];

    // Copy the existing PCR value into the first half.
    memcpy(
        combined,
        oldPcrValue.bytes,
        32
    );

    // Append the new measurement into the second half.
    memcpy(
        combined + 32,
        newMeasurement.bytes,
        32
    );

    Hash256 resultingPcr;

    // Hash the concatenated old value and new measurement.
    SHA256(
        combined,
        sizeof(combined),
        resultingPcr.bytes
    );

    return resultingPcr;
}
```

In a real system, software sends a TPM command. The TPM performs the protected PCR extension internally.

## 6.1 Why the Measurement Order Matters

Suppose the machine measures:

- A = Firmware
- B = UEFI driver
- C = Operating-system bootloader

The accumulated value is:

cpp

```
Hash256 calculatePcrInExpectedOrder()
{
    // Begin from the PCR's defined startup value.
    Hash256 pcr = initialPcrValue();

    // Extend measurements in the order events occurred.
    pcr = extendPcr(pcr, SHA256(firmwareA));
    pcr = extendPcr(pcr, SHA256(uefiDriverB));
    pcr = extendPcr(pcr, SHA256(bootloaderC));

    return pcr;
}
```

Changing the order produces a different value:

cpp

```
Hash256 calculatePcrInDifferentOrder()
{
    // Start from the same original PCR value.
    Hash256 pcr = initialPcrValue();

    // The components are the same, but B and C are reversed.
    pcr = extendPcr(pcr, SHA256(firmwareA));
    pcr = extendPcr(pcr, SHA256(bootloaderC));
    pcr = extendPcr(pcr, SHA256(uefiDriverB));

    return pcr;
}
```

Therefore:

cpp

```
// The final values should differ because the event order changed.
assert(
    calculatePcrInExpectedOrder() !=
    calculatePcrInDifferentOrder()
);
```

The final PCR commits to:

- what was measured
- the order in which it was measured

---

# 7. The TPM Event Log

The TPM PCR contains the accumulated result, but it does not contain a human-readable explanation of every measurement.

The firmware and OS therefore maintain an event log.

A simplified event structure is:

cpp

```
struct TpmEvent
{
    // The PCR into which the event digest was extended.
    unsigned int pcrNumber;

    // The cryptographic digest associated with the event.
    Hash256 digest;

    // A descriptive label identifying the event.
    std::string description;
};
```

Example entries might look like:

cpp

```
std::vector<TpmEvent> events =
{
    {
        0,
        SHA256(earlyFirmware),
        "Early platform firmware"
    },
    {
        2,
        SHA256(pcieOptionRom),
        "PCIe option ROM"
    },
    {
        7,
        SHA256(secureBootPolicy),
        "Secure Boot policy"
    },
    {
        4,
        SHA256(operatingSystemBootloader),
        "Operating-system EFI bootloader"
    }
};
```

A verifier can reconstruct a PCR from the event log:

cpp

```
Hash256 replayEventLog(
    unsigned int requestedPcr,
    const std::vector<TpmEvent>& events)
{
    // Begin with the PCR's proper startup value.
    Hash256 calculatedPcr =
        initialPcrValue();

    for (const TpmEvent& event : events)
    {
        // Ignore events assigned to other PCRs.
        if (event.pcrNumber != requestedPcr)
        {
            continue;
        }

        // Reproduce the same extend operation used during boot.
        calculatedPcr =
            extendPcr(
                calculatedPcr,
                event.digest
            );
    }

    return calculatedPcr;
}
```

Then compare the reconstruction with the actual TPM value:

cpp

```
bool validateEventLogForPcr(
    unsigned int pcrNumber,
    const std::vector<TpmEvent>& events)
{
    // Recalculate the expected PCR using the event sequence.
    Hash256 calculated =
        replayEventLog(
            pcrNumber,
            events
        );

    // Read the protected PCR value from the TPM.
    Hash256 actual =
        TPM2_PCR_Read(pcrNumber);

    // Use a constant-time comparison in security-sensitive code.
    return constantTimeCompare(
        calculated,
        actual
    );
}
```

This creates an important division:

**PCR:**

- Protected accumulated result.

**Event log:**

- Explanation of the measurements that produced the PCR values.

---

# 8. Main UEFI Initialization

Once main memory is available, UEFI initializes more of the system:

cpp

```
void initializeUefiPlatform()
{
    // Initialize the UEFI core environment.
    initializeUefiCore();

    // Discover and configure PCI Express devices.
    enumeratePcieDevices();

    // Initialize storage controllers and attached storage.
    initializeStorage();

    // Initialize USB controllers and devices needed before OS startup.
    initializeUsb();

    // Initialize pre-OS graphics output.
    initializeDisplay();

    // Discover UEFI boot variables and their configured order.
    discoverBootOptions();
}
```

UEFI may also discover executable components such as:

- UEFI drivers
- PCI option ROMs
- UEFI applications
- operating-system bootloaders
- firmware update utilities
- UEFI Shell applications

Under Secure Boot, applicable third-party pre-OS executable images are subject to the platform's image-verification policy.

References:

- [UEFI Forum](https://uefi.org/)
- [UEFI specifications](https://uefi.org/specifications)

A simplified driver-processing loop is:

cpp

```
void processUefiDrivers(
    const std::vector<UefiDriver>& drivers)
{
    for (const UefiDriver& driver : drivers)
    {
        // Record the driver's identity in the measurement chain.
        measureUefiImage(driver);

        if (secureBootIsEnabled())
        {
            // Block drivers that do not satisfy Secure Boot policy.
            if (!secureBootAuthorize(driver))
            {
                logSecurityEvent(
                    "Blocked unauthorized UEFI driver."
                );
                continue;
            }
        }

        // Execute only after policy processing is complete.
        executeUefiDriver(driver);
    }
}
```

---

# 9. Secure Boot

Secure Boot answers:

**Is this pre-OS executable authorized to run under the platform's current policy?**

It is primarily an enforcement mechanism.

## 9.1 Important Secure Boot Databases

UEFI Secure Boot uses authenticated variables such as:

- PK: Platform Key
- KEK: Key Exchange Keys
- db: authorized signatures, certificates, or hashes
- dbx: revoked or forbidden signatures, certificates, or hashes

The UEFI specification defines Secure Boot's image-verification framework, while the databases provide authorization and revocation information.

References:

- [UEFI Forum](https://uefi.org/)
- [UEFI specifications](https://uefi.org/specifications)
- [U.S. Department of Defense](https://www.defense.gov/)

A conceptual policy structure is:

cpp

```
struct SecureBootPolicy
{
    // Highest-level platform ownership key.
    PublicKey platformKeyPk;

    // Keys allowed to authorize changes to relevant Secure Boot databases.
    std::vector<PublicKey> keyExchangeKeysKek;

    // Authorized certificates, signatures, or image hashes.
    SignatureDatabase authorizedDatabaseDb;

    // Revoked or forbidden certificates, signatures, or hashes.
    SignatureDatabase revokedDatabaseDbx;
};
```

## 9.2 Simplified Secure Boot Authorization

cpp

```
bool secureBootAuthorize(
    const EfiImage& image,
    const SecureBootPolicy& policy)
{
    // Hash the EFI image according to applicable image rules.
    Hash256 imageDigest =
        hashEfiImage(image);

    // Revocation takes precedence over ordinary authorization.
    if (matchesRevocationDatabase(
            image,
            imageDigest,
            policy.revokedDatabaseDbx))
    {
        return false;
    }

    // Accept a signature chaining to an authorized certificate.
    if (signatureChainsToAuthorizedCertificate(
            image,
            policy.authorizedDatabaseDb))
    {
        return true;
    }

    // Some policies can explicitly authorize an image digest.
    if (digestIsExplicitlyAuthorized(
            imageDigest,
            policy.authorizedDatabaseDb))
    {
        return true;
    }

    // No authorization rule accepted this executable.
    return false;
}
```

The selected image can then be processed:

cpp

```
void processSelectedBootImage(
    const EfiImage& bootImage)
{
    // Measure the image whether or not authorization eventually succeeds.
    measureUefiImage(bootImage);

    if (secureBootIsEnabled())
    {
        // Secure Boot may block execution.
        if (!secureBootAuthorize(
                bootImage,
                currentSecureBootPolicy))
        {
            displaySecurityViolation();
            haltPlatform();
        }
    }

    // Transfer control only after policy processing.
    executeEfiImage(bootImage);
}
```

---

# 10. Measurement and Verification Are Not the Same

This distinction is foundational.

**Secure Boot verification asks:**

Is this image authorized?

cpp

```
bool authorized =
    secureBootAuthorize(
        image,
        currentSecureBootPolicy
    );
```

**Measured Boot asks:**

What image was observed?

cpp

```
Hash256 observedIdentity =
    SHA256(image.contents);

TPM2_PCR_Extend(
    image.assignedPcr,
    observedIdentity
);
```

Possible outcomes include:

| Outcome                      | Meaning                                                            |
| ---------------------------- | ------------------------------------------------------------------ |
| Authorized and measured      | The image is permitted and its identity is recorded.               |
| Unauthorized and measured    | Its identity may be recorded, but execution is blocked.            |
| Measured without enforcement | Evidence is collected, but local policy may still allow execution. |

Secure Boot and Measured Boot complement each other, but neither replaces the other.

---

# 11. UEFI Boot Options and OS Selection

UEFI boot entries are stored in firmware-managed variables.

A simplified boot entry is:

cpp

```
struct UefiBootEntry
{
    // Example: Boot0000 or Boot0001.
    unsigned int bootNumber;

    // Human-readable description shown in firmware menus.
    std::string description;

    // Device and file path of the EFI executable.
    DevicePath executablePath;

    // Whether the entry may be used.
    bool active;
};
```

Example Windows and Ubuntu entries:

cpp

```
UefiBootEntry windowsEntry =
{
    // Example UEFI boot-entry number.
    0,

    // Firmware-visible description.
    "Windows Boot Manager",

    // Standard Windows EFI boot-manager path.
    "\\EFI\\Microsoft\\Boot\\bootmgfw.efi",

    // Entry is enabled.
    true
};
```

cpp

```
UefiBootEntry ubuntuEntry =
{
    // Another UEFI boot-entry number.
    1,

    // Description commonly created by Ubuntu installation.
    "ubuntu",

    // Ubuntu shim path on the EFI System Partition.
    "\\EFI\\ubuntu\\shimx64.efi",

    // Entry is enabled.
    true
};
```

Firmware follows BootOrder:

cpp

```
EfiImage locateConfiguredBootImage()
{
    // Read the ordered list of UEFI boot entries.
    std::vector<UefiBootEntry> bootOrder =
        readUefiBootOrder();

    for (const UefiBootEntry& entry : bootOrder)
    {
        // Skip entries disabled by firmware configuration.
        if (!entry.active)
        {
            continue;
        }

        // Use the first active entry whose file can be located.
        if (fileExists(entry.executablePath))
        {
            return loadEfiImage(
                entry.executablePath
            );
        }
    }

    // No usable operating-system boot entry was found.
    throw NoBootableDevice();
}
```

This is where the OS-specific paths begin.

---

# 12. Common Path Summary Before the Split

Up to this point, the platform process is substantially OS-independent:

text

```
Power button
    ↓
Power rails
    ↓
Processor reset
    ↓
Early firmware
    ↓
Memory initialization
    ↓
TPM startup
    ↓
SRTM firmware measurements
    ↓
UEFI device initialization
    ↓
Secure Boot policy
    ↓
Boot entry selection
    ↓
Selected EFI boot image
```

The split is typically:

**Windows:**

text

```
\EFI\Microsoft\Boot\bootmgfw.efi
```

**Ubuntu:**

text

```
\EFI\ubuntu\shimx64.efi
```

---

# 13. Windows Boot Path

The simplified Windows path is:

text

```
UEFI
  ↓
Windows Boot Manager
  ↓
Windows Loader
  ↓
Windows kernel and boot-critical drivers
  ↓
Optional Secure Launch
  ↓
Optional hypervisor and VBS
  ↓
Services
  ↓
Sign-in
```

## Stage 13W-1: Windows Boot Manager

UEFI launches:

text

```
bootmgfw.efi
```

A conceptual implementation is:

cpp

```
void bootWindows()
{
    // Load Windows Boot Manager from the EFI System Partition.
    WindowsImage bootManager =
        loadWindowsImage(
            "\\EFI\\Microsoft\\Boot\\bootmgfw.efi"
        );

    // Verify and measure it according to the boot trust chain.
    if (!verifyAndMeasureWindowsComponent(bootManager))
    {
        haltWithSecurityViolation();
    }

    // Read the Windows Boot Configuration Data store.
    WindowsBootConfiguration bcd =
        readBootConfigurationData();

    // Determine which Windows installation and loader to use.
    WindowsImage windowsLoader =
        loadSelectedWindowsLoader(bcd);

    // Continue the Windows trust chain.
    if (!verifyAndMeasureWindowsComponent(windowsLoader))
    {
        enterWindowsRecovery();
    }

    // Continue into encrypted-volume handling and kernel startup.
    continueWindowsStartup(windowsLoader);
}
```

Windows Boot Manager is responsible for tasks such as:

- reading boot configuration
- selecting a Windows installation
- handling recovery choices
- locating the Windows loader
- transferring control to the next Windows startup stage

## Stage 13W-2: Windows Loader

The Windows loader prepares components needed to start Windows:

cpp

```
void continueWindowsStartup(
    const WindowsImage& windowsLoader)
{
    // If the Windows volume is encrypted, obtain authorized access.
    if (bitLockerIsEnabled())
    {
        unlockBitLockerVolume();
    }

    // Load the Windows kernel image.
    WindowsImage kernel =
        loadWindowsKernel();

    // Load drivers required before the complete OS is available.
    std::vector<WindowsDriver> bootDrivers =
        loadBootCriticalDrivers();

    // Verify and measure relevant Windows components.
    verifyAndMeasureWindowsComponent(kernel);

    for (const WindowsDriver& driver : bootDrivers)
    {
        verifyAndMeasureWindowsComponent(driver);
    }

    // Prepare Secure Launch if configured and supported.
    if (secureLaunchIsConfigured())
    {
        performWindowsSecureLaunch();
    }

    // Initialize the kernel, hypervisor, and security environment.
    startWindowsExecutionEnvironment(
        kernel,
        bootDrivers
    );
}
```

---

# 14. Windows BitLocker and TPM Policy

BitLocker encrypts storage. The TPM can protect key material or authorization objects used by the boot process.

The oversimplified mental model is:

cpp

```
if (currentPcrs == expectedPcrs)
{
    releaseKey();
}
```

A more accurate surface-level model is:

cpp

```
struct TpmSealedObject
{
    // Secret encrypted or wrapped under TPM protection.
    EncryptedSecret protectedSecret;

    // Policy describing acceptable authorization conditions.
    TpmPolicy authorizationPolicy;
};
```

TPM policy evaluation can be represented as:

cpp

```
TpmResult unsealProtectedObject(
    const TpmSealedObject& object,
    Secret& outputSecret)
{
    // Collect the state needed for policy evaluation.
    PlatformState currentState =
        readCurrentPlatformState();

    // The policy can involve PCRs and other authorization conditions.
    if (!policyIsSatisfied(
            object.authorizationPolicy,
            currentState))
    {
        return TpmResult::PolicyFailure;
    }

    // The TPM authorizes the unseal operation.
    outputSecret =
        TPM2_Unseal(object);

    return TpmResult::Success;
}
```

BitLocker startup logic can then be visualized as:

cpp

```
void unlockBitLockerVolume()
{
    Secret bitLockerKeyMaterial;

    // Ask the TPM to authorize use of the protected key material.
    TpmResult result =
        unsealProtectedObject(
            bitLockerTpmProtector,
            bitLockerKeyMaterial
        );

    if (result == TpmResult::Success)
    {
        // Use the authorized key material to unlock the volume.
        unlockEncryptedWindowsVolume(
            bitLockerKeyMaterial
        );

        // Remove this working copy as soon as practical.
        securelyErase(
            bitLockerKeyMaterial
        );

        return;
    }

    // Current platform state did not satisfy automatic-unlock policy.
    requestBitLockerRecoveryKey();
}
```

Windows can bind TPM-protected key use to a measured device state. Changes to policy-relevant firmware, configuration, Secure Boot state, or startup components can change PCR values and prevent automatic release.

Reference:

- [Microsoft Learn](https://learn.microsoft.com/)

## 14.1 Why Firmware Changes Can Trigger Recovery

Suppose an update changes:

- Secure Boot certificates
- Secure Boot revocation databases
- firmware-measured code
- boot configuration
- a bootloader
- TPM configuration
- measurement behavior

The measured state may change:

cpp

```
bool automaticUnlockPolicyMatches()
{
    // Read the current relevant PCR state.
    PcrValues currentPcrs =
        TPM2_PCR_Read(selectedBitLockerPcrs);

    // Evaluate the current PCR state against the TPM policy.
    return evaluateBitLockerPolicy(
        currentPcrs,
        bitLockerAuthorizationPolicy
    );
}
```

If policy does not match:

cpp

```
if (!automaticUnlockPolicyMatches())
{
    // The TPM does not silently release protected material.
    denyAutomaticKeyRelease();

    // Recovery credentials provide an alternate authorized path.
    requestBitLockerRecoveryKey();
}
```

This does not automatically mean the firmware change was malicious. It means the system no longer satisfies the same automatic-release policy.

---

# 15. Windows Secure Launch and DRTM

DRTM means:

**Dynamic Root of Trust for Measurement**

SRTM begins measuring from the original firmware startup path.

DRTM allows the processor and operating-system boot environment to establish a new measured launch boundary later.

The conceptual difference is:

**SRTM:**

text

```
Power-on
  ↓
Firmware measurement chain
  ↓
Bootloader
  ↓
Operating system
```

**DRTM:**

text

```
Power-on
  ↓
Initial firmware activity
  ↓
OS boot environment prepares protected transition
  ↓
Processor establishes new measured launch state
  ↓
Trusted OS security environment continues
```

Microsoft describes Secure Launch as using processor-backed DRTM capabilities to transition into a trusted state and reduce continuing reliance on all early UEFI code inside the later trust boundary.

References:

- [Microsoft Learn](https://learn.microsoft.com/en-us/)
- [Microsoft](https://www.microsoft.com/)

A conceptual model is:

cpp

```
bool performWindowsSecureLaunch()
{
    // Secure Launch requires compatible processor support.
    if (!processorSupportsDrtm())
    {
        reportSecureLaunchUnavailable();
        return false;
    }

    // A TPM is needed for the applicable measured-launch evidence.
    if (!tpmIsAvailable())
    {
        reportSecureLaunchUnavailable();
        return false;
    }

    // Bring logical processors into the state needed for launch.
    coordinateAllLogicalProcessors();

    // Prepare memory that will contain the launch environment.
    prepareProtectedLaunchMemory();

    // Restrict devices from modifying protected memory through DMA.
    configureDmaProtectionForLaunch();

    // Build architecture-specific launch structures.
    prepareSecureLaunchContext();

    /*
     * This function represents a processor-specific protected
     * transition. A real DRTM launch is not an ordinary C call.
     */
    processorEnterDrtm(
        secureLaunchContext
    );

    // Confirm that the expected measured launch state was established.
    return verifySecureLaunchState();
}
```

DRTM does not rewrite all firmware or erase everything that happened earlier. It establishes a new hardware-controlled trust boundary for a later launch stage.

---

# 16. Intel TXT and Authenticated Code Modules

Intel TXT means:

**Intel Trusted Execution Technology**

TXT is one technology family associated with measured launch on compatible Intel platforms.

An ACM is an:

**Authenticated Code Module**

An ACM is Intel-signed code that the processor can authenticate and execute through specialized mechanisms.

A conceptual ACM structure is:

cpp

```
struct AuthenticatedCodeModule
{
    // Metadata identifying format, version, chipset compatibility,
    // module size, security version, and entry information.
    AcmHeader header;

    // The executable body of the authenticated module.
    std::vector<unsigned char> code;

    // Signature used by the processor's authentication mechanism.
    DigitalSignature intelSignature;
};
```

Conceptual authentication:

cpp

```
bool authenticateAcm(
    const AuthenticatedCodeModule& acm)
{
    // Hash the authenticated module according to its defined format.
    Hash256 digest =
        SHA256(
            acm.code.data(),
            acm.code.size()
        );

    // Represent processor-level verification using Intel's trust anchor.
    return processorVerifyIntelSignature(
        digest,
        acm.intelSignature
    );
}
```

A conceptual TXT-style launch is:

cpp

```
bool launchIntelTxtEnvironment()
{
    // Locate an ACM compatible with this processor and chipset.
    AuthenticatedCodeModule sinitAcm =
        locateCompatibleSinitAcm();

    // Reject an ACM that the processor cannot authenticate.
    if (!authenticateAcm(sinitAcm))
    {
        return false;
    }

    // Prepare TXT-specific data exchanged between firmware,
    // launch software, and the processor.
    prepareTxtHeap();

    // Protect memory regions required during the launch.
    configureProtectedMemoryRanges();

    // Coordinate all logical processors for the transition.
    coordinateLogicalProcessors();

    /*
     * This is conceptual notation only.
     * Real Intel TXT launch uses special processor instructions,
     * architecture-defined structures, and strict preconditions.
     */
    GETSEC_SENTER(sinitAcm);

    return true;
}
```

Intel TXT requires compatible processor and chipset support, TPM integration, authentication modules, and correctly prepared platform state.

References:

- [coreboot documentation](https://doc.coreboot.org/)
- [coreboot](https://www.coreboot.org/)

It is too simplistic to say:

"Windows merely injects an ACM into the CPU."

A better explanation is:

Firmware, processor-specific authenticated-launch components, the TPM, and the Windows boot/security environment coordinate to create a hardware-backed measured launch state.

---

# 17. Traditional TXT Launch Control Policies

A traditional Intel TXT deployment could use a Launch Control Policy, or LCP, defining acceptable measured launch environments.

A teaching model is:

cpp

```
struct LaunchControlPolicy
{
    // Hashes of measured launch environments accepted by policy.
    std::vector<Hash256> allowedEnvironmentHashes;

    // Minimum security version accepted by the organization.
    unsigned int minimumSecurityVersion;

    // Additional policy-specific behavior flags.
    unsigned int policyFlags;
};
```

Evaluation might look like:

cpp

```
bool evaluateLaunchControlPolicy(
    const LaunchControlPolicy& policy,
    const Hash256& measuredEnvironment,
    unsigned int actualSecurityVersion)
{
    // Reject a launch environment below the minimum version.
    if (actualSecurityVersion <
        policy.minimumSecurityVersion)
    {
        return false;
    }

    // Accept only a measured environment listed by policy.
    return hashExists(
        measuredEnvironment,
        policy.allowedEnvironmentHashes
    );
}
```

Older deployments could require explicit policy creation and TPM NV provisioning.

Modern Windows Secure Launch abstracts much of this complexity. That does not mean TPM policy or nonvolatile storage no longer exists. It means a system builder normally should not have to manually construct old-style TXT policies merely to use the standard Windows Secure Launch feature.

---

# 18. Windows Virtualization-Based Security

VBS means:

**Virtualization-Based Security**

VBS uses the Windows hypervisor to establish memory and execution isolation.

text

```
Physical hardware
       ↓
Windows hypervisor
       ↓
+----------------------+----------------------+
| Normal Windows       | Isolated security    |
| environment          | environment          |
+----------------------+----------------------+
```

A conceptual initialization routine is:

cpp

```
void initializeWindowsVbs()
{
    // VBS requires hardware virtualization support.
    if (!hardwareVirtualizationIsEnabled())
    {
        reportVbsUnavailable();
        return;
    }

    // Second-level address translation improves and supports
    // the required virtualization and isolation model.
    if (!secondLevelAddressTranslationAvailable())
    {
        reportVbsUnavailable();
        return;
    }

    // Start the Windows hypervisor before normal runtime completes.
    startWindowsHypervisor();

    // Create the ordinary Windows execution environment.
    VirtualPartition normalWindows =
        createNormalWindowsPartition();

    // Create an isolated environment for protected security services.
    VirtualPartition secureEnvironment =
        createIsolatedSecurityPartition();

    // Prevent ordinary Windows from directly reading protected memory.
    restrictPartitionMemoryAccess(
        normalWindows,
        secureEnvironment
    );

    // Start the Windows secure kernel in the isolated environment.
    startSecureKernel(
        secureEnvironment
    );
}
```

---

# 19. Windows HVCI

HVCI means:

**Hypervisor-Protected Code Integrity**

HVCI helps protect kernel code-integrity decisions through virtualization-backed isolation and memory enforcement.

A conceptual model is:

cpp

```
bool requestKernelPageExecution(
    MemoryPage& page)
{
    // Writable and executable memory is dangerous because code
    // could be modified after authorization.
    if (page.isWritable)
    {
        return false;
    }

    // Calculate the identity of the code page.
    Hash256 pageDigest =
        SHA256(
            page.contents,
            page.size
        );

    // Ask an isolated code-integrity service for a decision.
    CodeIntegrityDecision decision =
        isolatedCodeIntegrityService(
            pageDigest,
            page.signature,
            page.publisher
        );

    if (decision != CodeIntegrityDecision::Allowed)
    {
        return false;
    }

    // The hypervisor applies the executable memory permission.
    hypervisorMarkPageExecutable(page);

    return true;
}
```

The core idea is:

The normal kernel should not freely create or modify kernel code and then declare that code trusted.

---

# 20. Windows Credential Guard

Credential Guard uses VBS-backed isolation to protect sensitive authentication operations and material.

A conceptual service boundary is:

cpp

```
class SecureCredentialService
{
private:
    // Sensitive authentication material remains within
    // an isolated security environment.
    ProtectedSecret kerberosMaterial;
    ProtectedSecret authenticationKeys;

public:
    AuthenticationResult process(
        const LoginRequest& request)
    {
        // Reject malformed or unauthorized requests.
        if (!validateRequest(request))
        {
            return AuthenticationResult::Denied;
        }

        // Perform the sensitive operation inside the protected service.
        return performProtectedAuthentication(
            request,
            kerberosMaterial,
            authenticationKeys
        );
    }
};
```

Normal Windows submits requests instead of receiving unrestricted access to the protected secret store:

cpp

```
AuthenticationResult authenticateUser(
    const LoginRequest& request)
{
    // Cross the controlled interface into the isolated service.
    return secureCredentialService.process(
        request
    );
}
```

The goal is not that credentials never exist in memory.

The goal is that compromise of the normal Windows environment should not automatically provide unrestricted access to every isolated authentication secret.

---

# 21. Windows Runtime

After initialization, Windows starts:

- the kernel scheduler
- memory management
- I/O management
- boot and system drivers
- services
- security subsystems
- interactive sign-in

Conceptually:

cpp

```
void windowsKernelMain()
{
    // Initialize core kernel resource management.
    initializeMemoryManager();
    initializeScheduler();
    initializeIoManager();

    // Initialize operating-system security services.
    initializeWindowsSecuritySubsystem();

    // Start boot-critical drivers.
    startBootDrivers();

    // Start core system processes and services.
    startWindowsSystemProcesses();
    startWindowsServices();

    // Start the interactive sign-in environment.
    displayWindowsSignIn();
}
```

At this stage, the trust architecture includes distinct layers:

| Component        | Responsibility                                  |
| ---------------- | ----------------------------------------------- |
| Secure Boot      | Which pre-OS executables were authorized?       |
| Measured Boot    | What was measured during startup?               |
| TPM PCRs         | What is the accumulated measured state?         |
| Event log        | Which events produced the PCR values?           |
| BitLocker        | Is encrypted-volume key use authorized?         |
| Secure Launch    | Was a DRTM-based trusted launch established?    |
| VBS              | Are sensitive services isolated?                |
| HVCI             | Is kernel code-integrity policy protected?      |
| Credential Guard | Are applicable authentication secrets isolated? |

---

# 22. Ubuntu Linux Secure Boot Path

A typical Ubuntu 24.04 LTS x86-64 Secure Boot chain is:

text

```
UEFI firmware
   ↓
Microsoft-signed shim
   ↓
Canonical-signed GRUB
   ↓
Signed Ubuntu kernel
   ↓
Signed kernel modules
```

Ubuntu documents that UEFI validates shim, shim contains an embedded trust database including Canonical's signing certificate, and shim validates the next stage such as GRUB or MokManager.

Ubuntu also enforces verification of critical boot components, including the bootloader, kernel, and kernel modules, in supported Secure Boot configurations.

Reference:

- [Ubuntu Secure Boot documentation](https://documentation.ubuntu.com/)

## Stage 22L-1: UEFI Loads Shim

cpp

```
void bootUbuntuLinux()
{
    // Load Ubuntu's shim from the EFI System Partition.
    EfiImage shim =
        loadEfiImage(
            "\\EFI\\ubuntu\\shimx64.efi"
        );

    // Firmware Secure Boot validates shim against its policy.
    if (!secureBootAuthorize(
            shim,
            currentSecureBootPolicy))
    {
        haltWithSecurityViolation();
    }

    // Measure shim into the applicable boot measurement chain.
    measureUefiImage(shim);

    // Transfer control from firmware to shim.
    executeShim(shim);
}
```

Shim is a small pre-bootloader that bridges the firmware's trust database to Ubuntu's signing hierarchy.

## Stage 22L-2: Shim Validates GRUB

cpp

```
void executeShim(const EfiImage& shim)
{
    // Load Ubuntu's next-stage bootloader.
    EfiImage grub =
        loadEfiImage(
            "\\EFI\\ubuntu\\grubx64.efi"
        );

    // Shim validates GRUB using its embedded and enrolled trust stores.
    if (!shimValidateImage(grub))
    {
        displaySecurityViolation();
        haltPlatform();
    }

    // Record GRUB's identity in the measured boot chain.
    measureUefiImage(grub);

    // Transfer control to GRUB.
    executeGrub(grub);
}
```

A conceptual shim trust store is:

cpp

```
struct ShimTrustStore
{
    // Certificate used to trust Canonical-signed components.
    Certificate canonicalCertificate;

    // Locally enrolled Machine Owner Keys.
    std::vector<Certificate> machineOwnerKeys;

    // Revocation information identifying forbidden components.
    RevocationList revokedComponents;
};
```

Validation could be represented as:

cpp

```
bool shimValidateImage(
    const EfiImage& image)
{
    // Reject an explicitly revoked component.
    if (imageIsRevoked(image))
    {
        return false;
    }

    // Accept a component signed through Canonical's trust chain.
    if (signatureChainsToCanonicalKey(image))
    {
        return true;
    }

    // Accept a component signed by an enrolled Machine Owner Key.
    if (signatureChainsToEnrolledMok(image))
    {
        return true;
    }

    // No shim trust source authorized this component.
    return false;
}
```

---

# 23. Machine Owner Keys

A Machine Owner Key, or MOK, allows an administrator to establish a local trust relationship for applicable Linux components.

This is useful for:

- locally built kernel modules
- certain third-party drivers
- organization-controlled signing keys
- specialized boot components

Conceptually:

cpp

```
void processPendingMokEnrollment()
{
    // Continue normally if no enrollment request exists.
    if (!pendingMokRequestExists())
    {
        return;
    }

    // Start Canonical-signed MokManager through the shim trust chain.
    executeSignedMokManager();

    // Require the intended local authorization workflow.
    if (userConfirmsPhysicalEnrollment())
    {
        // Add the requested certificate to the MOK trust store.
        enrollMachineOwnerKey(
            pendingMokCertificate
        );
    }
}
```

MOK enrollment does not mean "disable Secure Boot." It adds an approved local trust source within that Secure Boot ecosystem.

---

# 24. GRUB

GRUB means:

**GRand Unified Bootloader**

GRUB is responsible for tasks including:

- reading boot configuration
- presenting a boot menu
- selecting a Linux kernel
- selecting an initramfs
- passing kernel command-line parameters
- loading the selected kernel and initramfs into memory

A simplified GRUB entry is:

cpp

```
struct GrubMenuEntry
{
    // Human-readable boot-menu label.
    std::string title;

    // Path to the selected Linux kernel image.
    std::string kernelPath;

    // Path to the corresponding initramfs image.
    std::string initramfsPath;

    // Parameters passed to the Linux kernel.
    std::string kernelCommandLine;
};
```

Example:

cpp

```
GrubMenuEntry ubuntuEntry =
{
    // Boot-menu title.
    "Ubuntu 24.04 LTS",

    // Simplified path representing the selected kernel.
    "/boot/vmlinuz-current",

    // Simplified path representing the corresponding initramfs.
    "/boot/initrd.img-current",

    // Example kernel command line.
    "root=UUID=<root-filesystem-uuid> ro quiet splash"
};
```

GRUB's conceptual loading logic is:

cpp

```
void grubBootLinux(
    const GrubMenuEntry& entry)
{
    // Read the selected Linux kernel from storage.
    LinuxKernelImage kernel =
        readLinuxKernel(
            entry.kernelPath
        );

    // Read the early user-space filesystem image.
    InitramfsImage initramfs =
        readInitramfs(
            entry.initramfsPath
        );

    if (secureBootIsEnabled())
    {
        // Reject a kernel that does not satisfy the active trust policy.
        if (!verifyLinuxKernel(kernel))
        {
            haltWithSecurityViolation();
        }
    }

    // Record the selected kernel and initramfs as applicable.
    measureLinuxKernel(kernel);
    measureInitramfs(initramfs);

    // Place the kernel and initramfs into memory.
    loadKernelIntoMemory(kernel);
    loadInitramfsIntoMemory(initramfs);

    // Supply parameters such as the root-volume identifier.
    passKernelCommandLine(
        entry.kernelCommandLine
    );

    // Transfer control to the Linux kernel entry point.
    transferControlToLinuxKernel(kernel);
}
```

---

# 25. Linux Kernel Initialization

The Linux kernel initializes:

- processor management
- memory management
- interrupts
- scheduling
- device model
- compiled-in drivers
- early filesystems
- early user space

Conceptually:

cpp

```
void linuxKernelMain()
{
    // Initialize processor-specific kernel functionality.
    initializeCpuSubsystem();

    // Build the virtual and physical memory-management systems.
    initializeMemoryManager();

    // Configure interrupt and exception handling.
    initializeInterruptHandling();

    // Start the kernel scheduler.
    initializeScheduler();

    // Initialize Linux device discovery and driver infrastructure.
    initializeDeviceModel();

    // Initialize drivers compiled directly into the kernel.
    initializeBuiltInDrivers();

    // Mount the temporary initial root filesystem.
    mountInitialRootFilesystem();

    // Start the initramfs init process as early user space.
    startInitramfsInitProcess();
}
```

At this point, the actual Ubuntu root filesystem may still be:

- unavailable
- encrypted
- located on storage requiring drivers
- dependent on RAID, LVM, or another storage layer

This is why initramfs exists.

---

# 26. initramfs

initramfs means:

**Initial RAM Filesystem**

It is a temporary early user-space filesystem loaded into memory.

It may contain:

- storage drivers and firmware
- filesystem tools
- device-discovery tools
- LVM support
- RAID support
- LUKS unlocking tools
- TPM libraries
- early boot scripts
- the switch_root mechanism

Linux kernel documentation describes initramfs as a RAM-based early filesystem used before transition to the normal root filesystem.

Reference:

- [Linux kernel documentation](https://docs.kernel.org/)

A simplified initramfs process is:

cpp

```
int initramfsMain()
{
    // Load kernel modules required to access the real storage devices.
    loadRequiredKernelModules();

    // Discover disks, partitions, and device-mapper components.
    discoverStorageDevices();

    if (rootFilesystemIsEncrypted())
    {
        // Attempt TPM, recovery-key, or passphrase-based unlocking.
        if (!unlockLinuxRootVolume())
        {
            // Provide a limited diagnostic environment if unlocking fails.
            startEmergencyRecoveryShell();
            return 1;
        }
    }

    // Locate the real Ubuntu root filesystem.
    Device rootDevice =
        locateRealRootFilesystem();

    // Mount it at a temporary mount point.
    mountFilesystem(
        rootDevice,
        "/newroot"
    );

    // Replace the temporary initramfs root with the real root.
    switchToRealRoot(
        "/newroot"
    );

    // Start the real init system, normally systemd on Ubuntu.
    executeProgram(
        "/sbin/init"
    );

    return 0;
}
```

The transition is:

text

```
Temporary initramfs root
        ↓
Discover storage
        ↓
Unlock encrypted storage if necessary
        ↓
Mount the real root filesystem
        ↓
switch_root
        ↓
Start systemd
```

---

# 27. Linux LUKS Disk Encryption

LUKS means:

**Linux Unified Key Setup**

LUKS provides a standard structure for Linux disk-encryption metadata and key slots.

A useful conceptual distinction is:

**User passphrase:**

- Used to derive or recover key-encryption material.

**Volume key:**

- Used by the encryption layer to encrypt and decrypt disk sectors.

**LUKS key slot:**

- Stores a protected form of volume-key material.

A simplified passphrase-based unlock is:

cpp

```
bool unlockLuksWithPassphrase(
    const std::string& passphrase)
{
    // Read the LUKS metadata and encrypted key-slot information.
    LuksHeader header =
        readLuksHeader(rootDevice);

    // Derive a key-encryption key using the passphrase,
    // salt, and configured key-derivation parameters.
    DerivedKey keyEncryptionKey =
        deriveKeyFromPassphrase(
            passphrase,
            header.salt,
            header.keyDerivationParameters
        );

    VolumeKey volumeKey;

    // Attempt to decrypt an applicable key slot.
    if (!decryptMatchingLuksKeySlot(
            header,
            keyEncryptionKey,
            volumeKey))
    {
        return false;
    }

    // Activate the encrypted block-device mapping.
    activateDeviceMapperVolume(
        rootDevice,
        volumeKey
    );

    // Remove the temporary software copy after activation.
    securelyErase(volumeKey);

    return true;
}
```

The human passphrase is not necessarily used directly as the disk-sector encryption key.

---

# 28. TPM-Backed LUKS2 Unlocking

TPM-backed LUKS unlocking is optional. Ubuntu, Linux, and LUKS do not inherently require TPM automatic unlocking.

With a compatible deployment, the TPM can protect material used to unlock a LUKS2 volume.

Conceptually:

cpp

```
bool unlockLuksWithTpm()
{
    // Read TPM token metadata stored with the LUKS2 volume.
    LuksTpmToken token =
        readTpmTokenFromLuksHeader();

    Secret volumeKeyMaterial;

    // Ask the TPM to unseal the protected material under its policy.
    TpmResult result =
        TPM2_Unseal(
            token.sealedObject,
            token.policy,
            volumeKeyMaterial
        );

    if (result != TpmResult::Success)
    {
        return false;
    }

    // Activate the encrypted Linux volume.
    activateDeviceMapperVolume(
        rootDevice,
        volumeKeyMaterial
    );

    // Erase the temporary software copy when no longer needed.
    securelyErase(volumeKeyMaterial);

    return true;
}
```

The combined unlock strategy might be:

cpp

```
bool unlockLinuxRootVolume()
{
    if (tpmTokenIsEnrolled())
    {
        // First attempt unattended TPM-authorized unlocking.
        if (unlockLuksWithTpm())
        {
            return true;
        }
    }

    if (recoveryKeyIsAvailable())
    {
        // Use an alternate recovery credential if configured.
        if (unlockLuksWithRecoveryKey())
        {
            return true;
        }
    }

    // Fall back to interactive passphrase entry.
    std::string passphrase =
        requestPassphraseFromUser();

    return unlockLuksWithPassphrase(
        passphrase
    );
}
```

systemd-cryptenroll supports enrolling TPM 2.0 devices into LUKS2 volumes. TPM policies can bind access to selected PCR states or signed policies representing accepted software and configuration states.

References:

- [freedesktop.org](https://www.freedesktop.org/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-cryptenroll.html)

---

# 29. BitLocker and LUKS: Shared Concept, Different Implementations

The common conceptual process is:

text

```
Encrypted operating-system volume
        ↓
Obtain or derive authorized volume-key material
        ↓
Activate the decrypted block-device view
        ↓
Continue operating-system startup
```

A shared teaching abstraction is:

cpp

```
bool unlockEncryptedOperatingSystem(
    EncryptedVolume& volume)
{
    Secret keyMaterial;

    if (tpmPolicyCanReleaseKey())
    {
        // The measured platform state satisfies TPM policy.
        keyMaterial =
            tpmUnsealProtectedKey();
    }
    else
    {
        // Request a recovery key, passphrase, or alternate credential.
        keyMaterial =
            requestRecoveryCredential();
    }

    // Use the recovered material to activate the encrypted volume.
    bool unlocked =
        volume.unlock(keyMaterial);

    // Remove the working copy when it is no longer needed.
    securelyErase(keyMaterial);

    return unlocked;
}
```

The implementations differ:

**Windows:**

- BitLocker and Windows boot integration

**Linux:**

- LUKS, dm-crypt, initramfs, cryptsetup, and optional TPM integration

TPM-backed automatic unlocking is a configuration decision, not an automatic consequence of installing Ubuntu.

---

# 30. systemd

After the real root filesystem is available, Ubuntu normally starts systemd as process ID 1.

Responsibilities include:

- mounting remaining filesystems
- starting device management
- starting logging
- starting networking
- starting system services
- tracking dependencies
- starting the graphical or multi-user target
- coordinating shutdown

A simplified model is:

cpp

```
int systemdMain()
{
    // Process ID 1 has special lifecycle responsibilities on Linux.
    becomeProcessIdOne();

    // Mount filesystems not already mounted by initramfs.
    mountAdditionalFilesystems();

    // Start device-management services.
    startDeviceManager();

    // Start journal and logging infrastructure.
    startLoggingServices();

    // Bring up configured network services.
    startNetworkServices();

    // Start services according to dependency relationships.
    startConfiguredSystemServices();

    if (graphicalTargetConfigured())
    {
        // Start the display manager and graphical sign-in environment.
        startDisplayManager();
    }

    // Continue processing service, device, and shutdown events.
    waitForSystemEvents();

    return 0;
}
```

A simplified dependency model is:

cpp

```
Service graphicalTarget =
{
    // Name of the desired high-level system state.
    .name = "graphical.target",

    // Services and targets that must be available first.
    .dependencies =
    {
        "multi-user.target",
        "display-manager.service"
    }
};
```

Systemd does not simply execute one long startup script. It manages units and their dependency relationships.

---

# 31. Ubuntu Kernel Module Verification

Ubuntu Secure Boot can enforce signatures for critical components including kernel modules.

Reference:

- [Ubuntu Secure Boot documentation](https://documentation.ubuntu.com/)

A conceptual module-loading path is:

cpp

```
bool loadKernelModule(
    const KernelModule& module)
{
    if (kernelLockdownIsActive())
    {
        // Reject modules that are not signed by an accepted key.
        if (!moduleSignatureIsTrusted(module))
        {
            logSecurityEvent(
                "Rejected untrusted kernel module."
            );
            return false;
        }
    }

    // Map the authorized module into kernel address space.
    mapModuleIntoKernelMemory(module);

    // Resolve references to exported kernel symbols.
    resolveModuleSymbols(module);

    // Start the module's initialization routine.
    callModuleInitialization(module);

    return true;
}
```

A locally built module may fail to load under Secure Boot if:

- it is unsigned
- its signature is malformed
- its signing certificate is not trusted
- its signing certificate has been revoked
- the applicable policy rejects it

An organization may sign the module and enroll an appropriate MOK rather than disabling Secure Boot.

---

# 32. Linux Runtime Security

Linux does not reproduce every Windows security feature one-for-one.

Ubuntu commonly combines mechanisms such as:

- user and group permissions
- Linux capabilities
- AppArmor
- kernel lockdown
- kernel module signature enforcement
- seccomp
- memory-protection features
- TPM-backed keys
- LUKS disk encryption
- measured boot
- audit logging

A simplified Linux access decision is:

cpp

```
bool authorizeLinuxOperation(
    const Process& process,
    const ProtectedObject& object,
    Operation requestedOperation)
{
    // First apply traditional owner, group, and mode permissions.
    if (!unixPermissionsAllow(
            process,
            object,
            requestedOperation))
    {
        return false;
    }

    // Evaluate fine-grained Linux process capabilities.
    if (!linuxCapabilitiesAllow(
            process,
            requestedOperation))
    {
        return false;
    }

    // Apply AppArmor mandatory access-control policy.
    if (!apparmorPolicyAllows(
            process,
            object,
            requestedOperation))
    {
        return false;
    }

    return true;
}
```

A conceptual AppArmor decision is:

cpp

```
bool apparmorPolicyAllows(
    const Process& process,
    const File& file,
    Operation operation)
{
    // Find the security profile attached to the executable.
    SecurityProfile profile =
        lookupAppArmorProfile(
            process.executablePath
        );

    // Check whether that profile permits the requested file operation.
    return profile.matches(
        file.path,
        operation
    );
}
```

These Linux protections pursue goals such as:

- limiting process authority
- protecting system integrity
- reducing the effect of compromise
- controlling access to files and devices
- preventing unauthorized kernel extension
- protecting sensitive data

They should not be described as exact equivalents of:

- Windows VBS
- Windows Credential Guard
- Windows HVCI

The goals overlap, but the architectures differ.

---

# 33. Windows and Ubuntu Side-by-Side

## COMMON PLATFORM FOUNDATION

text

```
Power management
Processor reset
UEFI firmware
Memory initialization
TPM startup
Firmware measurement
PCR extension
TPM event log
Secure Boot
UEFI boot options
```

## WINDOWS 11 PATH

text

```
bootmgfw.efi
Windows Boot Manager
Windows Loader
BitLocker
Windows kernel
Optional Secure Launch / DRTM
Optional Hyper-V and VBS
Optional Credential Guard
Optional HVCI
Windows services
Windows sign-in
```

## UBUNTU 24.04 PATH

text

```
shimx64.efi
Shim trust store and optional MOK
GRUB
Signed Linux kernel
initramfs
Optional LUKS2 TPM-backed unlock
Real Linux root filesystem
systemd
AppArmor and Linux runtime controls
Ubuntu services
Ubuntu sign-in
```

---

# 34. Common TPM Attestation

Both operating-system families can use TPM attestation.

First, a verifier generates a fresh nonce:

cpp

```
Nonce createVerifierNonce()
{
    Nonce nonce;

    // Fill the nonce with unpredictable cryptographically secure bytes.
    cryptographicallySecureRandom(
        nonce.bytes,
        sizeof(nonce.bytes)
    );

    return nonce;
}
```

The machine obtains a TPM quote:

cpp

```
AttestationResponse createTpmAttestation(
    const Nonce& verifierNonce)
{
    // Select firmware, boot, and Secure Boot-related PCRs.
    PcrSelection selection =
    {
        0,
        2,
        4,
        7
    };

    // Ask the TPM to sign selected PCR state plus the fresh nonce.
    TpmQuote quote =
        TPM2_Quote(
            attestationKey,
            selection,
            verifierNonce
        );

    // Return the signed quote plus the explanatory event log.
    return {
        .quote = quote,
        .eventLog = readTpmEventLog()
    };
}
```

The verifier evaluates it:

cpp

```
bool verifyTpmAttestation(
    const AttestationResponse& response,
    const Nonce& issuedNonce)
{
    // Reject a response that does not contain the current challenge.
    if (!constantTimeCompare(
            response.quote.nonce,
            issuedNonce))
    {
        return false;
    }

    // Validate the TPM quote signature.
    if (!verifyTpmQuoteSignature(
            response.quote))
    {
        return false;
    }

    // Reconstruct PCR values from the event log.
    if (!replayEventLogAndMatchPcrs(
            response.eventLog,
            response.quote.pcrValues))
    {
        return false;
    }

    // Apply organizational policy to the authenticated evidence.
    return organizationPolicyAccepts(
        response.quote.pcrValues,
        response.eventLog
    );
}
```

A quote can be cryptographically valid while the measured state is unacceptable to policy.

For example:

**Valid TPM signature:**

- Evidence is authentic.

**Unexpected bootloader measurement:**

- Evidence describes a state the organization does not accept.

---

# 35. Common Runtime Model

Once either OS reaches normal operation, the processor repeatedly schedules work, handles interrupts, services devices, and enforces policy.

cpp

```
void runOperatingSystem()
{
    while (!shutdownRequested())
    {
        // Select the next thread that should receive processor time.
        Thread* nextThread =
            schedulerSelectNextThread();

        // Switch processor context to the selected thread.
        switchToThread(nextThread);

        // Handle pending hardware and software interrupts.
        processPendingInterrupts();

        // Enforce page permissions and memory-isolation rules.
        enforceMemoryProtection();

        // Enforce OS-specific security policy.
        enforceRuntimeSecurityPolicies();

        // Process requests from storage, network, and other devices.
        serviceDeviceRequests();
    }
}
```

The startup trust chain establishes an initial condition. Runtime security attempts to preserve acceptable integrity and isolation after startup.

A successful Secure Boot does not prove that the machine can never be compromised later.

Likewise, a successful measured boot does not replace:

- patching
- malware protection
- access control
- network security
- application security
- credential protection
- monitoring

---

# 36. Windows Shutdown

A normal Windows shutdown is coordinated:

cpp

```
void shutdownWindows()
{
    // Notify interactive applications that shutdown has started.
    notifyWindowsApplications();

    // Stop background Windows services in a controlled order.
    stopWindowsServices();

    // Flush registry data that must persist across reboot.
    flushRegistryData();

    // Commit pending filesystem writes.
    flushFilesystemBuffers();

    // Ask storage devices to complete cached writes.
    flushStorageDeviceCaches();

    // Stop isolated security services where applicable.
    stopCredentialGuard();
    stopSecureKernel();

    // Stop or transition hypervisor state as required.
    stopWindowsHypervisorIfApplicable();

    // Remove temporary software copies of runtime keys.
    eraseRuntimeKeyMaterial();

    // Inform the TPM of the applicable shutdown transition.
    TPM2_Shutdown(
        determineTpmShutdownMode()
    );

    // Request the platform's firmware-controlled power-off state.
    requestAcpiPowerOff();
}
```

---

# 37. Ubuntu Linux Shutdown

Ubuntu performs comparable high-level work through Linux and systemd components:

cpp

```
void shutdownUbuntuLinux()
{
    // Ask systemd to begin coordinated shutdown.
    systemdRequestShutdown();

    // Stop services associated with logged-in users.
    stopUserServices();

    // Stop system daemons according to dependency order.
    stopSystemServices();

    // Unmount filesystems that are no longer needed.
    unmountFilesystems();

    // Deactivate swap where applicable.
    deactivateSwap();

    // Deactivate encrypted storage mappings where applicable.
    deactivateEncryptedVolumes();

    // Commit pending filesystem writes.
    flushFilesystemBuffers();

    // Complete pending writes in storage-device caches.
    synchronizeStorageDevices();

    // Remove temporary software copies of key material.
    eraseRuntimeKeyMaterial();

    // Inform the TPM of the applicable shutdown transition.
    TPM2_Shutdown(
        determineTpmShutdownMode()
    );

    // Request firmware-controlled power-off.
    requestAcpiPowerOff();
}
```

At a very high level, Linux may eventually issue operations conceptually similar to:

cpp

```
void finalLinuxPowerOff()
{
    // Ask the kernel to flush pending filesystem state.
    sync();

    // Request the kernel's power-off reboot command.
    reboot(
        LINUX_REBOOT_CMD_POWER_OFF
    );
}
```

---

# 38. Runtime Secret Destruction

Sensitive material may temporarily exist in:

- CPU registers
- CPU caches
- stacks
- heaps
- kernel memory
- DMA buffers
- device memory
- hypervisor-protected memory
- cryptographic work buffers

A simple memory clear might be optimized away by a compiler:

cpp

```
void potentiallyUnsafeErase(
    unsigned char* secret,
    size_t length)
{
    // A sufficiently aggressive compiler could remove this write
    // if it concludes that the buffer is never used again.
    memset(
        secret,
        0,
        length
    );
}
```

A conceptual protected erase routine is:

cpp

```
void securelyErase(
    volatile unsigned char* secret,
    size_t length)
{
    // Write zero to each byte through a volatile pointer.
    while (length > 0)
    {
        *secret = 0;
        ++secret;
        --length;
    }

    // Prevent unintended reordering across this conceptual boundary.
    memoryBarrier();
}
```

This still does not prove every historical copy has disappeared.

Secure erasure depends on:

- compiler behavior
- operating-system APIs
- architecture
- memory technology
- virtualization
- caching
- copied buffers
- snapshots
- device behavior

Shutdown attempts to terminate and discard runtime state, but it should not be simplistically described as a guaranteed wipe of every physical trace.

---

# 39. Clean Shutdown Versus Forced Power Loss

## Clean shutdown

cpp

```
void performCleanShutdown()
{
    // Stop applications and services in a controlled order.
    stopApplicationsAndServices();

    // Commit operating-system state to persistent storage.
    flushFilesystems();
    flushStorageCaches();

    // Tear down runtime security services.
    destroyRuntimeSecurityState();

    // Notify the TPM of the orderly transition.
    TPM2_Shutdown(
        determineTpmShutdownMode()
    );

    // Enter the platform off state.
    powerOffPlatform();
}
```

## Forced loss of power

cpp

```
void forcedPowerLoss()
{
    /*
     * No guarantee that:
     * - applications receive notification
     * - services stop cleanly
     * - filesystems flush all changes
     * - storage caches complete writes
     * - security environments tear down
     * - the TPM receives an orderly shutdown command
     */
    removeMainPower();
}
```

The next startup may therefore require recovery:

cpp

```
void recoverAfterUncleanShutdown()
{
    // Inspect firmware and platform security state.
    inspectFirmwareSecurityState();

    // Process TPM startup state according to the transition observed.
    inspectTpmStartupState();

    // Replay journals or perform filesystem consistency recovery.
    recoverFilesystems();

    // Repair or replay storage metadata where applicable.
    recoverStorageState();

    // Process TXT or DRTM error state on applicable systems.
    processMeasuredLaunchErrorState();

    // Continue only according to platform and OS policy.
    continueBootIfPermitted();
}
```

Some Intel TXT environments include reset-attack handling. Following an ungraceful reset, firmware may need to process residual TXT security state or clear memory before permitting a subsequent trusted launch.

References:

- [coreboot documentation](https://doc.coreboot.org/)
- [Broadcom documentation](https://knowledge.broadcom.com/)

---

# 40. Warm Restart Versus Cold Boot

A restart and a full power-off/power-on are not always electrically identical.

## Warm restart

text

```
OS requests restart
    ↓
Platform reset occurs
    ↓
Some devices or power domains may remain active
    ↓
Firmware starts a new boot path
    ↓
TPM transition is processed
    ↓
New measurements are generated
```

## Cold boot

text

```
System enters off state
    ↓
Main power domains turn off
    ↓
Power button is pressed
    ↓
Power rails initialize again
    ↓
Processor starts from reset
    ↓
Firmware and TPM begin a new lifecycle
```

This distinction matters when troubleshooting:

- firmware-update completion
- TPM state
- TXT errors
- device initialization
- stale controller state
- memory clearing
- BMC or embedded-controller behavior

Some issues cleared by a cold boot may survive a warm restart.

---

# 41. What Happens to the PCRs on the Next Boot?

Boot-related PCRs begin according to the applicable TPM startup and reset rules. The platform then extends new measurements.

Conceptually:

cpp

```
void beginNewMeasuredBoot()
{
    // Start the TPM according to the observed power transition.
    TPM2_Startup(
        determineTpmStartupType()
    );

    // Initialize boot PCR state according to the TPM profile.
    initializeBootPcrState();

    // Extend the measurements produced by this new boot.
    performEarlyFirmwareMeasurements();
    measureSecureBootPolicy();
    measureSelectedBootloader();
}
```

If the same applicable components and configuration are measured in the same order, the final PCR values can be reproduced:

cpp

```
bool currentStateMatchesExpectedState()
{
    // Read current PCRs after this boot's measurement sequence.
    PcrValues currentValues =
        TPM2_PCR_Read(
            trustedBootPcrSelection
        );

    // Evaluate them against an expected or signed policy.
    return trustedBootPolicy.accepts(
        currentValues
    );
}
```

The TPM is not simply doing this:

text

```
Boot 1 measurements
    +
Boot 2 measurements
    +
Boot 3 measurements forever
```

Each appropriate boot lifecycle reconstructs its relevant measured state.

---

# 42. Complete Combined Boot Model

The following pseudocode combines the full common path and both OS paths.

cpp

```
enum class BootTarget
{
    Windows,
    Ubuntu
};

void trustedPlatformBoot(
    BootTarget target)
{
    // =========================================================
    // PHASE 1: PHYSICAL POWER AND PROCESSOR RESET
    // =========================================================

    // Enable and stabilize platform power.
    enableMainPowerRails();
    waitForVoltageStabilization();
    assertPowerGoodSignal();

    // Allow the processor to begin its reset execution sequence.
    releaseProcessorFromReset();

    // =========================================================
    // PHASE 2: EARLY PLATFORM FIRMWARE
    // =========================================================

    // Initialize processor and chipset prerequisites.
    initializeBootProcessor();
    initializeChipset();
    applyProcessorMicrocode();

    // Start the TPM for this power transition.
    initializeTpm();

    // Measure early firmware into a designated PCR.
    measureFirmwareComponent(
        0,
        earlyFirmware,
        "Early platform firmware"
    );

    // Train and enable main system memory.
    initializeSystemMemory();

    // Measure relevant platform configuration.
    measureFirmwareComponent(
        1,
        platformConfiguration,
        "Platform configuration"
    );

    // =========================================================
    // PHASE 3: MAIN UEFI PLATFORM INITIALIZATION
    // =========================================================

    // Initialize device buses and controllers needed before OS boot.
    initializePcie();
    initializeStorage();
    initializeUsb();
    initializeDisplay();

    for (const UefiDriver& driver :
         discoveredUefiDrivers)
    {
        // Record the driver's identity.
        measureUefiImage(driver);

        if (secureBootIsEnabled())
        {
            // Refuse unauthorized pre-OS executable code.
            if (!secureBootAuthorize(
                    driver,
                    currentSecureBootPolicy))
            {
                blockExecution(driver);
                continue;
            }
        }

        // Execute authorized or policy-permitted UEFI drivers.
        executeUefiDriver(driver);
    }

    // =========================================================
    // PHASE 4: SELECT OS-SPECIFIC EFI BOOT IMAGE
    // =========================================================

    EfiImage bootImage;

    if (target == BootTarget::Windows)
    {
        // Select Windows Boot Manager.
        bootImage =
            loadEfiImage(
                "\\EFI\\Microsoft\\Boot\\bootmgfw.efi"
            );
    }
    else
    {
        // Select Ubuntu's shim.
        bootImage =
            loadEfiImage(
                "\\EFI\\ubuntu\\shimx64.efi"
            );
    }

    // Record the selected EFI image.
    measureUefiImage(bootImage);

    if (secureBootIsEnabled())
    {
        // Firmware authorizes the first OS-specific EFI image.
        if (!secureBootAuthorize(
                bootImage,
                currentSecureBootPolicy))
        {
            haltWithSecurityViolation();
        }
    }

    // =========================================================
    // PHASE 5A: WINDOWS-SPECIFIC PATH
    // =========================================================

    if (target == BootTarget::Windows)
    {
        // Transfer control to Windows Boot Manager.
        executeWindowsBootManager(
            bootImage
        );

        // Load and verify the selected Windows loader.
        WindowsImage loader =
            loadWindowsLoader();

        if (!verifyAndMeasureWindowsComponent(loader))
        {
            enterWindowsRecovery();
        }

        if (bitLockerIsEnabled())
        {
            // Attempt automatic TPM-authorized volume unlocking.
            if (!unlockBitLockerUsingTpm())
            {
                // Use a recovery credential when automatic policy fails.
                requestBitLockerRecovery();
            }
        }

        // Load the Windows kernel and boot-critical drivers.
        WindowsImage kernel =
            loadWindowsKernel();

        verifyAndMeasureWindowsComponent(kernel);
        loadBootCriticalDrivers();

        if (secureLaunchIsConfigured())
        {
            // Establish a DRTM-based trusted launch when supported.
            performWindowsSecureLaunch();
        }

        if (vbsIsConfigured())
        {
            // Start the hypervisor and isolated security environment.
            initializeWindowsVbs();

            if (credentialGuardIsEnabled())
            {
                startCredentialGuard();
            }

            if (hvciIsEnabled())
            {
                enableHvci();
            }
        }

        // Start normal Windows services and interactive sign-in.
        startWindowsKernel();
        startWindowsServices();
        displayWindowsSignIn();
    }

    // =========================================================
    // PHASE 5B: UBUNTU-SPECIFIC PATH
    // =========================================================

    else
    {
        // Firmware already validated shim.
        // Shim now validates Canonical-signed GRUB or another
        // component accepted by the shim/MOK trust hierarchy.

        EfiImage grub =
            loadEfiImage(
                "\\EFI\\ubuntu\\grubx64.efi"
            );

        if (!shimValidateImage(grub))
        {
            haltWithSecurityViolation();
        }

        // Record and start the authorized GRUB image.
        measureUefiImage(grub);
        executeGrub(grub);

        // GRUB selects a kernel and its associated initramfs.
        LinuxKernelImage kernel =
            selectUbuntuKernel();

        InitramfsImage initramfs =
            selectUbuntuInitramfs();

        if (secureBootIsEnabled())
        {
            // Verify the Ubuntu kernel under the active trust chain.
            if (!verifyLinuxKernel(kernel))
            {
                haltWithSecurityViolation();
            }
        }

        // Measure the selected Linux boot artifacts.
        measureLinuxKernel(kernel);
        measureInitramfs(initramfs);

        // Place kernel and initramfs into memory and start Linux.
        startLinuxKernel(
            kernel,
            initramfs
        );

        if (linuxRootIsEncrypted())
        {
            // Try TPM-backed, recovery-key, or passphrase unlocking.
            if (!unlockLinuxRootVolume())
            {
                startEmergencyRecoveryShell();
            }
        }

        // Mount the real Ubuntu root filesystem.
        mountRealLinuxRoot();

        // Replace initramfs user space with the real system.
        switchToRealRoot();

        // Start Ubuntu's service manager.
        startSystemd();

        // Start Ubuntu services and the configured sign-in environment.
        startUbuntuServices();
        displayUbuntuSignIn();
    }
}
```

---

# 43. Unified Shutdown Model

cpp

```
void trustedPlatformShutdown(
    BootTarget runningOs)
{
    // =========================================================
    // OPERATING-SYSTEM-SPECIFIC SHUTDOWN
    // =========================================================

    if (runningOs == BootTarget::Windows)
    {
        // Notify applications and stop Windows services.
        notifyWindowsApplications();
        stopWindowsServices();

        // Persist registry changes.
        flushRegistryData();

        // Stop isolated Windows security components.
        stopCredentialGuard();
        stopSecureKernel();
    }
    else
    {
        // Ask systemd to stop user and system services.
        systemdStopUserServices();
        systemdStopSystemServices();

        // Unmount Linux filesystems cleanly.
        unmountLinuxFilesystems();

        // Deactivate encrypted storage mappings.
        deactivateLuksVolumes();
    }

    // =========================================================
    // COMMON STORAGE AND SECURITY SHUTDOWN CONCEPTS
    // =========================================================

    // Commit pending filesystem writes.
    flushFilesystemBuffers();

    // Commit writes held in storage-device cache.
    flushStorageDeviceCaches();

    // Remove temporary software copies of cryptographic secrets.
    eraseRuntimeKeyMaterial();

    // Notify the TPM of the shutdown transition.
    TPM2_Shutdown(
        determineTpmShutdownMode()
    );

    // Ask ACPI/firmware to enter the soft-off state.
    requestAcpiS5();

    // Platform power logic removes the main power rails.
    platformRemoveMainPower();
}
```

---

# 44. The Five-Function Mental Model

The entire architecture can be reduced to five conceptual operations.

## 44.1 Authorize

cpp

```
bool authorize(
    const Component& component)
{
    // Secure Boot and signature verification answer:
    // "Is this component permitted to execute?"
    return verifyTrustedSignature(
        component
    );
}
```

## 44.2 Measure

cpp

```
void measure(
    const Component& component)
{
    // Calculate the component's cryptographic identity.
    Hash256 digest =
        SHA256(component.contents);

    // Add that identity to the TPM-protected measurement history.
    TPM2_PCR_Extend(
        component.assignedPcr,
        digest
    );

    // Log what the measurement represented.
    appendToTpmEventLog(
        component.assignedPcr,
        digest,
        component.description
    );
}
```

## 44.3 Protect

cpp

```
Secret requestProtectedSecret(
    const TpmPolicy& policy)
{
    // Ask the TPM to release a secret only if
    // the current authorization policy is satisfied.
    return TPM2_UnsealUnderPolicy(
        policy
    );
}
```

## 44.4 Re-establish

cpp

```
bool establishFreshTrustBoundary()
{
    // DRTM or Secure Launch asks the processor to create
    // a new measured launch boundary later in startup.
    return processorEnterDrtm();
}
```

## 44.5 Maintain

cpp

```
void maintainRuntimeTrust()
{
    // Prevent unauthorized code execution.
    enforceCodeIntegrity();

    // Enforce virtual-memory and isolation boundaries.
    enforceMemoryProtection();

    // Apply operating-system access-control policy.
    enforceAccessControl();

    // Keep sensitive secrets in the strongest available isolation.
    isolateSensitiveSecrets();
}
```

---

# 45. Final Mental Model

If every acronym is forgotten, the complete process can still be understood with the following model:

| Technology                  | Responsibility                                                                                        |
| --------------------------- | ----------------------------------------------------------------------------------------------------- |
| Secure Boot                 | Decides which pre-OS components are authorized to execute.                                            |
| Measured Boot               | Records cryptographic evidence of what was observed during startup.                                   |
| TPM                         | Protects PCR state, keys, policies, and cryptographic operations.                                     |
| PCRs                        | Accumulate an ordered cryptographic summary of measured events.                                       |
| TPM event log               | Explains which measurements produced the PCR values.                                                  |
| BitLocker                   | Encrypts Windows storage and can use TPM policy for automatic unlock.                                 |
| LUKS                        | Provides Linux disk-encryption metadata and key management.                                           |
| DRTM                        | Establishes a new measured trust boundary later in startup.                                           |
| Intel TXT and ACM           | Provide Intel-specific authenticated measured-launch mechanisms.                                      |
| Windows Secure Launch       | Uses compatible DRTM capabilities for a Windows trusted launch.                                       |
| Windows VBS                 | Uses virtualization to isolate sensitive security services.                                           |
| Windows HVCI                | Protects kernel code-integrity enforcement.                                                           |
| Windows Credential Guard    | Isolates applicable authentication secrets and operations.                                            |
| Ubuntu shim                 | Bridges firmware Secure Boot trust to Ubuntu's signing hierarchy.                                     |
| GRUB                        | Selects and loads the Linux kernel and initramfs.                                                     |
| initramfs                   | Provides temporary early Linux user space before the real root is ready.                              |
| systemd                     | Starts and manages Ubuntu services after the real root is mounted.                                    |
| AppArmor and Linux controls | Enforce runtime restrictions using Linux security mechanisms.                                         |
| Attestation                 | Provides signed evidence of measured platform state.                                                  |
| Shutdown                    | Stops services, persists data, tears down runtime state, and performs an orderly platform transition. |
| Next power-on               | Reconstructs the measured state instead of permanently assuming trust.                                |

The complete architecture ultimately answers this question:

**Can the operating system establish that its boot components were authorized, record what actually ran, obtain protected secrets only under acceptable conditions, and preserve the intended security boundaries while the system continues running?**

The shortest possible summary is:

> Secure Boot controls what may start. Measured Boot records what started. The TPM protects the resulting evidence and keys. Windows and Linux then build different operating-system security architectures on top of that common platform foundation. Shutdown ends the runtime environment, and the next power-on establishes trust again from a new measured startup lifecycle.
