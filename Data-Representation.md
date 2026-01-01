# Complete Guide to Number Systems, Data Storage, and Character Encoding

## Table of Contents
1. [Fundamentals of Computer Data](#fundamentals)
2. [Number Systems](#number-systems)
3. [Data Units and Storage](#data-units)
4. [Physical Data Storage](#physical-storage)
5. [Binary Data Transfer](#binary-transfer)
6. [File Type Recognition](#file-recognition)
7. [Character Sets and Encoding](#character-encoding)
8. [UTF-8 Deep Dive](#utf-8)
9. [Byte Order and Endianness](#endianness)
10. [JSON Data Flow](#json-flow)

---

## Fundamentals of Computer Data {#fundamentals}

### Core Principles
- Computers store files (MP4, audio, video, text, image) in **binary format** (0s and 1s)
- Computers can only understand **binary** and **hexadecimal** number systems
- On networks, all data flows in binary
- Every file, regardless of type, is ultimately a sequence of 0s and 1s

---

## Number Systems {#number-systems}

### What is a Number System?
A number system is a way to represent numbers using a set of symbols (digits) and rules that define:
- What digits can be used
- How digit positions determine their value

### Overview of Number Systems

| Number System   | Base | Digits Used | Example           | Common Use                    |
|-----------------|------|-------------|-------------------|-------------------------------|
| **Binary**      | 2    | 0, 1        | `1011₂ = 11₁₀`    | Computers, digital logic      |
| **Octal**       | 8    | 0–7         | `57₈ = 47₁₀`      | Older computing systems       |
| **Decimal**     | 10   | 0–9         | `345₁₀`           | Everyday arithmetic           |
| **Hexadecimal** | 16   | 0–9, A–F    | `1A₁₆ = 26₁₀`     | Programming, memory addresses |

---

### Decimal Number System
- **Base:** 10
- **Digits:** 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
- **Place Value:** Each position represents a power of 10
- **Use:** Everyday arithmetic

---

### Octal Number System
- **Base:** 8
- **Digits:** 0, 1, 2, 3, 4, 5, 6, 7
- **Place Value:** Each position represents a power of 8
- **Use:** Older computing systems

#### Octal Examples

| Octal Number | Expanded Form            | Decimal Equivalent |
|--------------|--------------------------|-------------------|
| 7₈           | 7 × 8⁰                   | 7₁₀               |
| 13₈          | 1×8¹ + 3×8⁰              | 11₁₀              |
| 725₈         | 7×8² + 2×8¹ + 5×8⁰      | 469₁₀             |

#### Working with Octal in JavaScript

| Method              | Syntax              | Notes                    |
|---------------------|---------------------|--------------------------|
| ES6+ Octal literal  | `0o17`              | Preferred modern way     |
| ES5 Octal literal   | `017`               | Deprecated in strict mode|
| String to octal     | `parseInt("17", 8)` | Safe for dynamic input   |

**Examples:**
```javascript
console.log(parseInt(17, 8))      // 15
console.log(0o123)                // 83
console.log(0o15)                 // 17

// Convert decimal to octal
const num = 1890
console.log(num.toString(8))      // "3522"
```

---

### Hexadecimal Number System
- **Base:** 16
- **Digits:** 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F (where A=10, B=11, ..., F=15)
- **Place Value:** Each position represents a power of 16
- **Uses:** Programming, memory addresses, CSS color codes, compact binary representation

#### Working with Hexadecimal in JavaScript

**Parse hex string to decimal:**
```javascript
const hexString = "2F"
const num = parseInt(hexString, 16)
console.log(num)  // 47 (decimal)
```

**Convert decimal to hex:**
```javascript
const decimal = 255
const hex = decimal.toString(16)
console.log(hex)  // "ff"
```

**Using hex literals:**
```javascript
const hexValue = 0x1A  // 26 in decimal
console.log(hexValue)  // 26
```

#### Hexadecimal Conversion Reference

| Purpose        | Syntax               | Example           | Output      |
|----------------|----------------------|-------------------|-------------|
| Hex literal    | `0x<hex>`            | `0x1A`            | 26          |
| Parse string   | `parseInt("1A", 16)` | `"1A"`            | 26          |
| Decimal → Hex  | `(num).toString(16)` | `255.toString(16)`| `"ff"`      |

---

### Binary Number System
- **Base:** 2
- **Digits:** 0, 1
- **Place Value:** Each position represents a power of 2
- **Why:** Computers use binary because they work with ON/OFF electrical states (1 or 0)

#### How Binary Works
Computers operate with electrical signals: **ON = 1** and **OFF = 0**

#### Working with Binary in JavaScript

**Binary literals:**
```javascript
const binaryValue = 0b1011  // Represents decimal 11
console.log(binaryValue)     // 11
```

**Decimal to binary string:**
```javascript
const decimalNumber = 42
const binaryString = decimalNumber.toString(2)
console.log(binaryString)  // "101010"
```

**Binary string to decimal:**
```javascript
const binaryString = "1101"
const decimalNumber = parseInt(binaryString, 2)
console.log(decimalNumber)  // 13
```

---

## Data Units and Storage {#data-units}

### Basic Units

| Unit         | Name         | Symbol | Definition                    |
|--------------|--------------|--------|-------------------------------|
| Smallest     | **Bit**      | b      | Single binary digit (0 or 1)  |
|              | **Nibble**   | —      | 4 bits                        |
|              | **Byte**     | B      | 8 bits (stores 1 character)   |
|              | **Kilobyte** | KB     | 1,024 Bytes                   |
|              | **Megabyte** | MB     | 1,024 KB                      |
|              | **Gigabyte** | GB     | 1,024 MB                      |
|              | **Terabyte** | TB     | 1,024 GB                      |
|              | **Petabyte** | PB     | 1,024 TB                      |

---

### Two Systems for Measuring Data

#### SI Units (Decimal System)
- **Base:** 10 (powers of 10)
- **Used by:** Hard drive manufacturers, internet speeds

| Unit       | Symbol | Value               |
|------------|--------|---------------------|
| Kilobyte  | **kB** | 10³ = 1,000 bytes   |
| Megabyte  | **MB** | 10⁶ = 1,000,000 bytes |
| Gigabyte  | **GB** | 10⁹ = 1,000,000,000 bytes |
| Terabyte  | **TB** | 10¹² bytes          |

#### IEC Units (Binary System)
- **Base:** 2 (powers of 2)
- **Used by:** Computer memory (RAM), operating systems

| Unit      | Symbol | Value                  |
|-----------|--------|------------------------|
| Kibibyte | **KiB** | 2¹⁰ = 1,024 bytes      |
| Mebibyte | **MiB** | 2²⁰ = 1,048,576 bytes  |
| Gibibyte | **GiB** | 2³⁰ bytes              |
| Tebibyte | **TiB** | 2⁴⁰ bytes              |

**Important Note:** Computers internally use IEC units, but the GUI typically displays SI units.

---

## Physical Data Storage {#physical-storage}

### How Binary Data is Physically Stored

#### RAM (Volatile Memory)
- **Technology:** Transistors and capacitors
- **Characteristic:** Data is lost when power is turned off

#### ROM / Flash Memory (Non-Volatile)
- **Technology:** Floating-gate transistors
- **Characteristic:** Data is retained without power

#### Hard Disk Drives (HDD)
- **Technology:** Magnetic platters
- **Representation:** Magnetized regions represent 0/1

#### Solid State Drives (SSD)
- **Technology:** NAND flash cells
- **Representation:** Electrons stored in floating gates represent 0/1

---

## Binary Data Transfer {#binary-transfer}

### How Binary is Transmitted Physically

Data moves between devices through different media, each representing 0s and 1s uniquely:

| Medium                          | How 0/1 is Represented                  |
|---------------------------------|----------------------------------------|
| Copper wires (USB, Ethernet)    | High voltage = 1, Low voltage = 0      |
| Fiber optic cables              | Light ON = 1, Light OFF = 0            |
| Wireless (Wi-Fi, Bluetooth)     | Different radio frequencies = 0 or 1   |

### Data Transfer Process

For longer transfers (files, videos):
1. Data is split into packets/frames
2. Each packet is a series of binary bits
3. Packets are sent sequentially
4. Receiver verifies and reassembles packets

**Flow:**
```
[Computer A: Data]
    ↓ convert to binary
[Binary stream] → electrical/optical/wireless signals
    ↓ transmit via medium
[Computer B: receive binary]
    ↓ convert to bytes/files
[Output: text, image, video, etc.]
```

### Analogy: Morse Code in Electricity
- **1** = high pulse or light ON
- **0** = low pulse or light OFF
- Sequence of pulses = meaningful data

---

## File Type Recognition {#file-recognition}

### How Computers Understand File Types

Everything stored—text, images, audio, video—is ultimately sequences of 0s and 1s. Computers determine file types through two mechanisms:

#### File Headers (Magic Numbers)
Most files include a **header** (magic bytes) that identifies the file type:

- **PNG images** start with: `89 50 4E 47 0D 0A 1A 0A`
- **MP4 videos** start with: `00 00 00 18 66 74 79 70 6D 70 34 32`

When opening a file, programs check the header to determine how to interpret the binary data.

#### File Extensions
The operating system and applications use file extensions to decide how to interpret bytes:
- `.jpg` → Image viewer
- `.mp4` → Video player
- `.txt` → Text editor
- `.pdf` → PDF reader

### Example: Opening "Cat.jpg"
1. Disk stores image in binary (millions of 0s and 1s)
2. OS recognizes `.jpg` extension and opens an image viewer
3. Image viewer reads JPEG headers and decodes the binary
4. Binary is interpreted as pixels, color values, and compression data
5. Image is displayed on screen

### CPU Architecture Note
- **32-bit CPU:** 32-bit registers process 32 bits (4 bytes) at a time
- **64-bit CPU:** 64-bit registers process 64 bits (8 bytes) at a time

---

## Character Sets and Encoding {#character-encoding}

### Character Sets
A character set is a collection where each character is assigned a unique number.

**Examples:**
- **ASCII:** 128 characters (A–Z, a–z, 0–9, punctuation, control characters)
- **Unicode:** Includes characters from all languages worldwide

### Character Encoding
Character encoding is a system that tells computers how to represent characters (letters, numbers, symbols) as binary numbers for storage, processing, and transmission.

**Why it's needed:** Without standard encoding, the same binary could represent completely different characters.

### Common Encoding Systems

| Encoding    | Mechanism                 | Notes                                  |
|-------------|---------------------------|----------------------------------------|
| **ASCII**   | 7-bit codes (0–127)       | English letters, digits, punctuation   |
| **UTF-8**   | 1–4 bytes per character   | All Unicode characters, widely used    |
| **UTF-16**  | 2 or 4 bytes per character| Used in Windows, Java, some APIs      |
| **ISO-8859-1** | 1 byte per character    | Western European languages             |

### Character Set vs Character Encoding

| Aspect                | Character Set                      | Character Encoding                    |
|-----------------------|-----------------------------------|---------------------------------------|
| **What it defines**   | List of characters (what exists)  | How to represent in binary            |
| **Example**           | ASCII = {A, B, …, 0, 1, …}        | ASCII: A → 65 → 01000001             |
| **Unicode Example**   | {A, α, あ, 你, …}                 | UTF-8, UTF-16, UTF-32 map chars→bytes|

### File Encoding in Practice

- **When saving:** The OS uses UTF-8 encoding by default, converting each character to binary
- **When opening:** The program reads with that encoding
- **If opened with wrong encoding:** Characters may appear garbled or strange

---

## UTF-8 Deep Dive {#utf-8}

### What is UTF-8?

UTF-8 (Unicode Transformation Format - 8-bit) is a variable-length encoding designed to:
- Support all Unicode characters (worldwide scripts, symbols, emojis)
- Be backward compatible with ASCII (characters 0–127 use 1 byte)

### UTF-8 Character Byte Allocation

| Code Point Range    | Bytes Used | Pattern                                 |
|---------------------|------------|-----------------------------------------|
| U+0000 – U+007F     | 1 byte     | `0xxxxxxx`                              |
| U+0080 – U+07FF     | 2 bytes    | `110xxxxx 10xxxxxx`                     |
| U+0800 – U+FFFF     | 3 bytes    | `1110xxxx 10xxxxxx 10xxxxxx`            |
| U+10000 – U+10FFFF  | 4 bytes    | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx`  |

### How UTF-8 Uses Header Bits

UTF-8 uses the first few bits as headers to indicate how many bytes a character uses:

| Pattern (Binary) | Meaning                   | Bytes Used               |
|------------------|---------------------------|--------------------------|
| `0xxxxxxx`       | 1-byte character (ASCII)  | 1                        |
| `110xxxxx`       | Start of 2-byte sequence  | 2                        |
| `1110xxxx`       | Start of 3-byte sequence  | 3                        |
| `11110xxx`       | Start of 4-byte sequence  | 4                        |
| `10xxxxxx`       | Continuation byte         | (part of multi-byte char)|

### UTF-8 Examples

**'A' (ASCII character):**
- Code point: U+0041
- UTF-8 encoding: `01000001` (1 byte)
- Starts with 0 → 1 byte total

**'é' (Extended character):**
- Code point: U+00E9
- UTF-8 encoding: `11000011 10101001` (2 bytes)
- Starts with 110 → 2 bytes total

**'ह' (Devanagari character):**
- Code point: U+0939
- UTF-8 encoding: `11100010 10100010 10101100` (3 bytes)

### UTF-8 vs UTF-16

| Feature                | UTF-8                    | UTF-16                   |
|------------------------|--------------------------|--------------------------|
| **Bytes per character**| 1–4                      | 2 or 4                   |
| **ASCII compatible**   | ✅ Yes                   | ❌ No                    |
| **Common usage**       | Web, files, Linux, internet | Windows, Java, some APIs |
| **Best for**           | Mixed-language text      | Asian-language-heavy text|
| **Endianness issue**   | Not needed               | UTF-16LE / UTF-16BE      |

---

### Real-World Example: Saving and Opening Files

**When you save "ĀB" in UTF-8:**

| Character | Unicode Point | UTF-8 Bytes (Binary)            | UTF-8 Bytes (Hex) |
|-----------|---------------|---------------------------------|-------------------|
| Ā         | U+0100        | `11000010 10000000`             | C2 80             |
| B         | U+0042        | `01000010`                      | 42                |

File stores: `C2 80 42`

**When opened with wrong encoding (UTF-16):**

UTF-16 reads in 2-byte pairs:
- First 2 bytes: `C2 80` → interpreted as different character
- Next bytes: `42` → incomplete or garbage

Result: Garbled characters instead of "ĀB"

### Analogy
Think of it like written language:
- You wrote a message in Morse code (UTF-8: dots and dashes)
- Someone tried to decode it as Braille (UTF-16)
- Same symbols, different interpretation system = nonsense

---

## Byte Order and Endianness {#endianness}

### What is Byte Order?

In files using **UTF-16** or **UTF-32**, the **Byte Order Mark (BOM)** is a header that indicates how multi-byte data is arranged:

- **Big-endian (BE):** Most significant byte first
- **Little-endian (LE):** Least significant byte first

**Note:** UTF-8 doesn't require a BOM since it's already byte-oriented.

### Byte Order Marks

| Encoding   | BOM (Hex)     | Meaning       |
|------------|---------------|---------------|
| UTF-16 BE  | `FE FF`       | Big-endian    |
| UTF-16 LE  | `FF FE`       | Little-endian |
| UTF-32 BE  | `00 00 FE FF` | Big-endian    |
| UTF-32 LE  | `FF FE 00 00` | Little-endian |

### Big-Endian vs Little-Endian

| Type              | Description                                    |
|-------------------|------------------------------------------------|
| **Big-endian**    | Most significant byte (MSB) at lowest address |
| **Little-endian** | Least significant byte (LSB) at lowest address|

### Example: Storing 0x12345678

**Big-endian (MSB first):**

| Address | Value |
|---------|-------|
| 0       | 0x12  |
| 1       | 0x34  |
| 2       | 0x56  |
| 3       | 0x78  |

Stored as: `12 34 56 78`

**Little-endian (LSB first):**

| Address | Value |
|---------|-------|
| 0       | 0x78  |
| 1       | 0x56  |
| 2       | 0x34  |
| 3       | 0x12  |

Stored as: `78 56 34 12`

### Consequences of Wrong Byte Order
Saving a file in UTF-16LE and opening it as UTF-16BE will show garbled or "uneven" characters.

### Node.js Note
Node.js only supports **little-endian** byte order.

---

## JSON Data Flow {#json-flow}

### Complete Journey of JSON Data

#### 1. Application Level (Human-Readable)
JSON starts as text:
```json
{"name": "Ayush", "age": 21}
```

#### 2. Encoding (Software Level)
- JSON text is encoded into bytes using **UTF-8**
- Each character → binary representation

#### 3. Transport (Network Level)
- Encoded bytes placed in HTTP request/response body
- Wrapped into TCP/IP packets for transmission

#### 4. Physical Layer (Hardware Level)
- Packets sent as:
  - Electrical signals (copper cables)
  - Light pulses (fiber optic cables)
  - Radio waves (Wi-Fi)
- Still representing 0s and 1s

#### 5. Receiving End
1. System reassembles packets
2. Extracts bytes
3. Decodes bytes back to text (UTF-8)
4. Parses JSON text into an object
5. Application uses the data

---

## Summary

**The Complete Picture:**

1. Everything in computers is ultimately **binary (0s and 1s)**
2. **Number systems** (binary, octal, decimal, hexadecimal) provide different ways to represent values
3. **Data units** measure storage capacity using SI or IEC standards
4. **Physical storage** uses transistors, magnetism, or electron charges to represent 0s and 1s
5. **Binary transmission** converts 0s and 1s to electrical, optical, or wireless signals
6. **File types** are identified through headers/magic bytes and file extensions
7. **Character encoding** (especially UTF-8) maps characters to bytes
8. **Byte order** matters for multi-byte encodings like UTF-16
9. **All data flows** through encoding → transmission → decoding at each stage
