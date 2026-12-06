# Understanding Memory, Bits, Bytes, Addresses and Data Width

*A practical guide to memory fundamentals, with examples from ARM Cortex-M3.*

To understand how memory works in a microcontroller, we need to understand three things:

1. How information is stored.
2. How the processor identifies where information is stored.
3. How much information the processor can read or write at a time.

These concepts are related, but they mean different things. Let's build the understanding step by step.

## 1. How does a computer store information?

Computers store information using binary digits called **bits**.

A bit can have only two possible values:

- `0`
- `1`

A group of 8 bits is called a **byte**.

For example:

```
One byte = 8 bits

1 0 1 1 0 0 1 0
```

A byte can represent 256 different combinations because:

\[
2^8=256
\]

Therefore, one byte can represent values from 0 to 255 if interpreted as an unsigned integer.

Here are some common units:

| Unit          | Size       |
| ------------- | ----------:|
| 1 bit         | 0 or 1     |
| 1 byte (B)    | 8 bits     |
| 1 KB (binary) | 1024 bytes |
| 1 MB (binary) | 1024 KB    |
| 1 GB (binary) | 1024 MB    |

For technical accuracy, binary units are also called KiB, MiB and GiB. In everyday usage, KB and MB are often used for both binary and decimal quantities.

## 2. What is memory?

Memory is where a computer stores information that it needs to use.

Think of memory as a large collection of storage locations.

Each location holds some amount of data.

For example, consider a simplified RAM containing four storage locations:

| Memory address | Stored data |
| -------------- | ----------- |
| `0x00000000`   | `10101010`  |
| `0x00000001`   | `11110000`  |
| `0x00000002`   | `00001111`  |
| `0x00000003`   | `01010101`  |

Each location stores 8 bits, or 1 byte, assuming byte-addressable memory.

This brings us to an important concept: **memory addresses**.

## 3. What is a memory address?

A memory address is a number used to identify a particular location in memory.

Think of a building with thousands of lockers.

- The locker number identifies the locker.
- The contents of the locker represent the stored data.

Memory works similarly:

- Address tells us WHERE the data is.
- Data tells us WHAT is stored there.

For example:

| Memory address | Stored data |
| -------------- | ----------- |
| `0x20000000`   | `10101010`  |
| `0x20000001`   | `11110000`  |
| `0x20000002`   | `00001111`  |
| `0x20000003`   | `01010101`  |

Here, `0x` indicates that the number is written in hexadecimal (base 16).

Why use hexadecimal?

Because binary numbers become very long. Hexadecimal provides a shorter, more readable representation.

For example:

```
00000000 00000000 00000000 00000001
```

Can be written as:

```
0x00000001
```

Each hexadecimal digit represents exactly four binary bits.

## 4. What does it mean when memory is byte-addressable?

This is one of the most important concepts in understanding memory.

**Addressability** means the amount of storage represented by one memory address.

There are different addressing schemes:

- Byte-addressable: Each address identifies one byte (8 bits).
- Word-addressable: Each address identifies one word, such as 16 or 32 bits.
- Bit-addressable: Each address identifies one bit.

Most general-purpose processors, including ARM Cortex-M3, use byte-addressable memory.

This means:

- Address `0x20000000` identifies one byte.
- Address `0x20000001` identifies the next byte.
- Address `0x20000002` identifies the next byte.

Notice that addresses increment by one byte, not one bit.

An important distinction: this is how the architecture exposes memory to software. The physical RAM chip may internally organize its storage differently.

## 5. What is address width?

Now that we understand addresses, let's understand how many addresses a processor can identify.

Address width is the number of bits used to represent a memory address.

For example, a processor with a 32-bit address space uses 32 bits to represent an address.

A 32-bit number can represent:

\[
2^{32}=4,294,967,296
\]

Different address values.

If the architecture is byte-addressable, this theoretically represents:

\[
2^{32}\text{ bytes}=4\text{ GiB}
\]

This is called the **address space**.

Address space is the range of addresses that the architecture can represent. It does not mean the processor physically has 4 GB of RAM.

The actual RAM may be much smaller.

### Example: 32-bit address

`0x00000000`

In binary:

`00000000 00000000 00000000 00000000`

And:

`0x00000001`

In binary:

`00000000 00000000 00000000 00000001`

These represent two different memory addresses.

For Cortex-M3, the address space is 32 bits, so the architectural address space is 4 GB.

However, that entire space can contain different memory regions, including RAM, Flash, peripherals and reserved areas.

## 6. How much memory do we actually have? (RAM size example)

Let's say a microcontroller has:

- RAM starting address: `0x20000000`
- RAM size: 4 MB

First, convert the memory size into bytes.

Using binary units:

\[
4\text{ MiB}=4\times1024\times1024
\]

\[
=4,194,304\text{ bytes}
\]

In hexadecimal:

\[
4,194,304=0x400000
\]

Now, because RAM is byte-addressable, each address represents one byte.

Therefore, we have 4,194,304 consecutive byte addresses.

To calculate the last valid address:

\[
\text{End}=\text{Start}+\text{Size}-1
\]

Substituting:

\[
=0x20000000+0x400000-1
\]

\[
\boxed{0x203FFFFF}
\]

Why do we subtract 1?

Imagine you have 4 lockers starting with locker number 0.

Their numbers are:

`0, 1, 2, 3`

The last locker is 3, not 4.

The same principle applies to memory addresses.

### What does 4 MB mean in actual storage?

It means RAM can store:

- 4,194,304 bytes.
- 33,554,432 bits.

But what can we fit inside it?

| Data type      | Typical storage | Number that fit in 4 MiB |
| -------------- | ---------------:| ------------------------:|
| 8-bit integer  | 1 byte          | 4,194,304                |
| 16-bit integer | 2 bytes         | 2,097,152                |
| 32-bit integer | 4 bytes         | 1,048,576                |
| 64-bit integer | 8 bytes         | 524,288                  |

These are theoretical counts, assuming all RAM is available for those values without additional overhead.

## 7. If addresses are 32 bits, does the processor read 32 bits at a time?

This is where another important concept comes in: **data width**.

Address width and data width are not the same thing.

- Address width determines how many different addresses can be represented.
- Data width determines how much data a processor can operate on in a particular operation.

The Cortex-M3 is a 32-bit processor.

It has 32-bit general-purpose registers and supports 8-bit, 16-bit and 32-bit memory accesses.

For example, suppose RAM contains:

| Address      | Data       |
| ------------ | ---------- |
| `0x20000000` | `10101010` |
| `0x20000001` | `11110000` |
| `0x20000002` | `00001111` |
| `0x20000003` | `01010101` |

Each address stores one byte.

But the processor can read different amounts of data depending on the instruction.

### Reading 8 bits

It reads just one byte.

```asm
LDRB R0, [R1]
```

### Reading 16 bits

It reads two consecutive bytes.

```asm
LDRH R0, [R1]
```

### Reading 32 bits

It reads four consecutive bytes.

```asm
LDR R0, [R1]
```

For the 32-bit read, if `R1 = 0x20000000`, the processor accesses the bytes at:

- `0x20000000`
- `0x20000001`
- `0x20000002`
- `0x20000003`

It combines them into one 32-bit value in register `R0`.

The exact byte order depends on endianness. Cortex-M3 systems commonly use little-endian ordering.

One important clarification: a 32-bit processor does not necessarily transfer 32 bits in every physical bus transaction. The actual bus width, memory interface and access implementation determine how the transfer happens.

## 8. What is the difference between address bus and data bus?

These two terms help explain how the processor communicates with memory.

### Address bus

Carries the address of the memory location that needs to be accessed.

In simple terms:

"Memory, I want to access this location."

### Data bus

Carries the actual information being read from or written to memory.

In simple terms:

"Here is the data you requested" or "Here is the data I want to store."

For example, if the processor wants to read a 32-bit value from address `0x20000000`:

1. It issues the address `0x20000000`.
2. The memory system decodes that address.
3. The requested data is returned through the data interface.
4. The processor places the value into a register.

The address and data are separate concepts, even though they work together.

## 9. Does every type of memory use byte-addressing?

No. Addressability depends on the architecture and the way the memory is exposed to the processor.

Here are some examples:

| Memory type              | Typical organization                      |
| ------------------------ | ----------------------------------------- |
| SRAM used as system RAM  | Byte-addressable                          |
| RAM in Cortex-M3 systems | Byte-addressable                          |
| Flash memory             | Often byte-addressable at processor level |
| EEPROM                   | Depends on device/interface               |
| CPU registers            | Accessed as fixed-width register values   |
| Some DSP architectures   | May use word-addressable memory           |

An important distinction:

**Physical memory organization is not necessarily the same as processor-visible addressability.**

For example, Flash memory may physically be programmed in pages or larger units, but the processor may still read it through byte addresses.

## 10. Interview revision: Three concepts you must never confuse

This is probably the most important part to remember.

| Concept        | Meaning                                         | Cortex-M3                                  |
| -------------- | ----------------------------------------------- | ------------------------------------------ |
| Address width  | How many bits represent an address?             | 32 bits                                    |
| Addressability | How much storage does one address identify?     | 1 byte                                     |
| Data width     | What size of data can the processor operate on? | 8, 16 or 32 bits for these memory accesses |

### Common interview questions

**Q1. If a processor is 32-bit, does each memory address store 32 bits?**

No. The Cortex-M3 uses byte-addressable memory, so each address identifies 8 bits. A 32-bit memory read accesses four consecutive bytes.

**Q2. If a processor has a 32-bit address bus, how much memory can it theoretically address?**

It can represent \(2^{32}\) different addresses. With byte-addressable memory, that is 4 GiB of address space.

**Q3. If RAM starts at `0x20000000` and its size is 1 KB, what is its last address?**

1 KB = 1024 bytes = `0x400`.

\[
0x20000000+0x400-1
\]

Answer: `0x200003FF`.

**Q4. What is the difference between address width and data width?**

Address width determines the range of locations that can be identified. Data width determines the amount of data processed in an operation.

**Q5. Can a 32-bit processor read an 8-bit value?**

Yes. The Cortex-M3 supports byte, halfword and word loads using `LDRB`, `LDRH` and `LDR`, respectively.

**Q6. What is byte-addressable memory?**

Memory in which each unique address identifies one byte (8 bits).

## 11. Final mental model

Keep these five concepts separate:

1. **Address width:** How many different locations can I identify?
2. **Addressability:** How much storage does one address represent?
3. **Data width:** How much data can the processor operate on?
4. **Memory capacity:** How much total storage is available?
5. **Bus width:** How much data can be transferred in a bus transaction?

**The one sentence to remember for an interview:**

A Cortex-M3 is a 32-bit processor with a 32-bit address space and byte-addressable memory, meaning each address identifies one byte, while the processor supports different-sized memory accesses, including 8-bit, 16-bit and 32-bit operations.

If you understand that sentence and can explain the examples above, you have a solid foundation for understanding memory maps, pointers, registers, linker scripts and embedded C memory operations.
