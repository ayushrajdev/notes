# Complete Guide to Signed/Unsigned Binary, Buffers, and Data Transfer

## Table of Contents
1. [Signed vs Unsigned Binary Numbers](#signed-unsigned)
2. [Buffers - Core Concepts](#buffers-core)
3. [ArrayBuffer](#arraybuffer)
4. [DataView](#dataview)
5. [TypedArray](#typedarray)
6. [HTTP Data Transfer](#http-transfer)
7. [Node.js Buffer](#nodejs-buffer)
8. [Buffer Methods and Properties](#buffer-methods)
9. [EventEmitter](#eventemitter)

---

## Signed vs Unsigned Binary Numbers {#signed-unsigned}

### Overview

Computers represent numbers in binary, but binary alone doesn't indicate whether a number is positive or negative. This is where signed and unsigned concepts come in.

### Unsigned Binary

- Can store **only non-negative values** (0 and positive)
- Entire bit space is used to represent magnitude
- **8-bit Unsigned Range:** 0 to 255 (2⁸ = 256 possible values)

### Signed Binary (2's Complement)

- Used to represent **both positive and negative numbers**
- The most significant bit (MSB) is reserved as a sign bit:
  - **0** → positive number
  - **1** → negative number
- **8-bit Signed Range:** -128 to +127 (still 256 values, split between negative and positive)

### 2's Complement Method

2's complement is how negative numbers are stored. To find the 2's complement of a binary number:

1. Flip all bits (0 → 1, 1 → 0)
2. Add 1 to the result

**Example:**
```
Positive:   00000101  → 5
Flip bits:  11111010
Add 1:      11111011  → -5 (2's complement representation)
```

So `11111011` is how -5 is stored in an 8-bit signed buffer.

### Important Note

For values 0 to 127, signed and unsigned binary are identical because the MSB is 0.

However, from 128 to 255, they differ:
- **Unsigned:** 128–255 (remains positive)
- **Signed:** -128 to -1 (interpreted using 2's complement)

---

## Buffers - Core Concepts {#buffers-core}

### What is a Buffer?

A buffer is a temporary region of memory (RAM) used to hold data while it's being transferred between two places:
- Between disk and memory
- Between network and application
- Between CPU and device (GPU, sound card, etc.)

Think of it as a **waiting room for data** — data comes in, sits temporarily, and then goes out.

---

## ArrayBuffer {#arraybuffer}

### What is an ArrayBuffer?

An `ArrayBuffer` is a fixed-length block of raw binary memory that:
- Doesn't know what the data means — just stores bytes
- Can only be read/written through special **views** (TypedArray or DataView)
- Is like a box full of bytes (0s and 1s) — not numbers, not strings, just raw memory

### Creating an ArrayBuffer

```javascript
const buffer = new ArrayBuffer(8);
console.log(buffer.byteLength); // 8 (8 bytes of memory, 64 bits total)
```

Initially, all bytes are 0.

### Example: Storing Data in an ArrayBuffer

```javascript
const buffer = new ArrayBuffer(4);
const view = new Uint8Array(buffer);
view.set([65, 66, 67, 68]);
```

**Memory layout:**

| Byte | Binary     | Decimal | Character |
|------|-----------|---------|-----------|
| 0    | 01000001  | 65      | A         |
| 1    | 01000010  | 66      | B         |
| 2    | 01000011  | 67      | C         |
| 3    | 01000100  | 68      | D         |

### ArrayBuffer Properties

| Property         | Type    | Description                        | Editable               |
|------------------|---------|------------------------------------|-----------------------|
| `byteLength`     | number  | Current size in bytes              | Changes with `resize()`|
| `maxByteLength`  | number  | Maximum growable size              | Fixed at creation     |
| `resizable`      | boolean | `true` if buffer is resizable      | Fixed at creation     |
| `detached`       | boolean | `true` if buffer memory is invalid | System-set            |
| `resize()`       | method  | Changes size of resizable buffer   | ✅ Yes                 |

### Resizable ArrayBuffer Example

```javascript
const buffer = new ArrayBuffer(8, { maxByteLength: 16 });
console.log(buffer.byteLength);    // 8
console.log(buffer.maxByteLength); // 16
console.log(buffer.resizable);     // true

buffer.resize(12); // Increase from 8 → 12 bytes
console.log(buffer.byteLength); // 12

buffer.resize(4);  // Decrease to 4 bytes
console.log(buffer.byteLength); // 4
```

⚠️ **Warning:** You can only resize up to `maxByteLength` — exceeding it throws an error.

### Detached ArrayBuffers

A detached ArrayBuffer is one that no longer points to valid memory. This happens when:
- The buffer was transferred to another thread (e.g., Web Workers with `postMessage`)
- The buffer was explicitly detached by the runtime

**When detached:**
- `.byteLength` becomes 0
- `.detached` returns `true`
- Any view over it becomes invalid

**Example:**

```javascript
const buf1 = new ArrayBuffer(8);
const view1 = new Uint8Array(buf1);
view1.set([10, 20, 30, 40, 50, 60, 70, 80]);

// Transfer the data
const buf2 = buf1.transfer();

console.log(buf1.detached);     // true (no longer valid)
console.log(buf2.byteLength);  // 8

const view2 = new Uint8Array(buf2);
console.log(view2);            // Uint8Array(8) [10, 20, 30, 40, 50, 60, 70, 80]
```

---

## DataView {#dataview}

### What is a DataView?

A `DataView` is a JavaScript object that lets you read and write **different kinds of binary data** (integers, floats, signed/unsigned) from an `ArrayBuffer`.

Each index in an ArrayBuffer stores binary bits, but through DataView, you can interpret those bits as decimal, hexadecimal, or binary — they're the same data underneath.

### Why We Need DataView

- `TypedArray` (Uint8Array, Float32Array, etc.) supports only **one data type**
- `DataView` gives more control:
  - Mix different data types in one buffer
  - Choose endianness (little-endian or big-endian)
  - Read/write signed or unsigned integers
  - Read/write floating-point numbers

### DataView Writing Methods (set)

| Method                                  | Bytes | Signed | Description    |
|----------------------------------------|-------|--------|-----------------|
| `setInt8(offset, value)`                | 1     | ✅      | 8-bit integer   |
| `setUint8(offset, value)`               | 1     | ❌      | 8-bit unsigned  |
| `setInt16(offset, value, littleEndian?)`| 2     | ✅      | 16-bit signed   |
| `setUint16(offset, value, littleEndian?)`| 2    | ❌      | 16-bit unsigned |
| `setInt32(offset, value, littleEndian?)`| 4     | ✅      | 32-bit signed   |
| `setFloat32(offset, value, littleEndian?)`| 4   | ❌      | 32-bit float    |
| `setFloat64(offset, value, littleEndian?)`| 8   | ❌      | 64-bit float    |

### DataView Reading Methods (get)

| Method              | Bytes | Signed | Range                              |
|---------------------|-------|--------|-------------------------------------|
| `getInt8(offset)`   | 1     | ✅      | -128 → 127                         |
| `getUint8(offset)`  | 1     | ❌      | 0 → 255                            |
| `getInt16(offset, le?)`  | 2   | ✅      | -32,768 → 32,767                   |
| `getUint16(offset, le?)` | 2   | ❌      | 0 → 65,535                         |
| `getInt32(offset, le?)`  | 4   | ✅      | -2,147,483,648 → 2,147,483,647     |
| `getUint32(offset, le?)` | 4   | ❌      | 0 → 4,294,967,295                  |
| `getFloat32(offset, le?)` | 4  | ❌      | Floating-point range               |
| `getFloat64(offset, le?)` | 8  | ❌      | Floating-point range               |

### Endianness Control

The optional second parameter controls byte order:
- `true` → little-endian (least significant byte first)
- `false` → big-endian (most significant byte first)

**Example:**

```javascript
const view = new DataView(new ArrayBuffer(2));

view.setUint16(0, 0x1234, true);  // little-endian
console.log(view.getUint16(0, true));  // 0x1234
console.log(view.getUint16(0, false)); // 0x3412 (reversed order)
```

### Multiple DataView Objects on One Buffer

You can attach multiple DataView objects (or even TypedArray views) to the same ArrayBuffer. Each view can:
- Read or write different portions (byte ranges)
- Interpret the same bytes in different ways (signed/unsigned, int/float)
- Share the same underlying bytes

**Example:**

```javascript
// Create a shared ArrayBuffer of 8 bytes
let buffer = new ArrayBuffer(8);

// Create multiple DataView objects pointing to same buffer
let view1 = new DataView(buffer, 0, 4);    // first 4 bytes
let view2 = new DataView(buffer, 4, 4);    // next 4 bytes
let viewAll = new DataView(buffer);        // whole buffer

// Write data through view1
view1.setInt32(0, 123456); // writes into bytes 0–3

// Write data through view2
view2.setFloat32(0, 3.14); // writes into bytes 4–7

// Read through viewAll
console.log(viewAll.getInt32(0));    // 123456
console.log(viewAll.getFloat32(4));  // 3.140000104904175
```

**Visualization:**
```
ArrayBuffer (8 bytes of shared memory)
[ 00 00 00 00 | 00 00 00 00 ]
   ↑ view1     ↑ view2
```

✅ Both view1 and view2 are working on different regions of the same buffer.

### Node.js Buffer Note

In Node.js, buffers can only be read and written in **little-endian (LE)**.

---

## TypedArray {#typedarray}

### What is a TypedArray?

A `TypedArray` is a special JavaScript object that lets you work directly with binary data **with a fixed data type for all elements**. TypedArray uses **Little Endian** by default.

```javascript
const buffer = new ArrayBuffer(8);        // 8 bytes of raw memory
const view = new Uint16Array(buffer);     // each element = 2 bytes (16 bits)

view[0] = 500;
view[1] = 1000;
view[2] = 1500;
view[3] = 2000;

console.log(view);
// Uint16Array(4) [ 500, 1000, 1500, 2000 ]
```

Here:
- `ArrayBuffer(8)` → 8 bytes = 4 × 2-byte numbers (Uint16)
- `TypedArray (Uint16Array)` interprets memory as unsigned 16-bit integers

### TypedArray Types

| TypedArray       | Bytes per Element | Range              | Description                |
|------------------|-------------------|--------------------|-----------------------------|
| `Int8Array`      | 1                 | -128 → 127         | Signed 8-bit integer        |
| `Uint8Array`     | 1                 | 0 → 255            | Unsigned 8-bit integer      |
| `Int16Array`     | 2                 | -32768 → 32767     | Signed 16-bit integer       |
| `Uint16Array`    | 2                 | 0 → 65535          | Unsigned 16-bit integer     |
| `Int32Array`     | 4                 | -2³¹ → 2³¹−1       | Signed 32-bit integer       |
| `Uint32Array`    | 4                 | 0 → 2³²−1          | Unsigned 32-bit integer     |
| `Float32Array`   | 4                 | —                  | 32-bit floating point       |
| `Float64Array`   | 8                 | —                  | 64-bit floating point       |
| `BigInt64Array`  | 8                 | —                  | 64-bit signed big integer   |
| `BigUint64Array` | 8                 | —                  | 64-bit unsigned big integer |

### Multiple TypedArrays on One Buffer

You can attach multiple TypedArrays of different types to the same ArrayBuffer:

```javascript
// Create a 4-byte buffer
let buffer = new ArrayBuffer(4);

// Different views on the same buffer
let u8  = new Uint8Array(buffer);
let u16 = new Uint16Array(buffer);
let u32 = new Uint32Array(buffer);
```

**Visualization:**
```
ArrayBuffer (4 bytes)
[ F4 | 01 | 00 | 00 ]
  ↑     ↑     ↑     ↑
  u8: 1 byte per element
  u16: [F4 01] [00 00]
  u32: [F4 01 00 00]
```

### The `.buffer` Property

`TypedArray.buffer` returns the underlying `ArrayBuffer` that the TypedArray view is using.

**Example:**

```javascript
let buffer = new ArrayBuffer(4);
let u8 = new Uint8Array(buffer);

u8[0] = 10;
u8[1] = 20;
u8[2] = 30;
u8[3] = 40;

console.log(u8.buffer); // → ArrayBuffer { byteLength: 4 }
```

**Real use case:** Share data between different views:

```javascript
let u8 = new Uint8Array([10, 20, 30, 40]);

// Create another view (Uint16) over the same memory
let u16 = new Uint16Array(u8.buffer);

console.log(u8);  // Uint8Array(4) [10, 20, 30, 40]
console.log(u16); // Uint16Array(2) [5130, 10270]

// Both share the same .buffer
```

### TypedArray Properties

| Property      | Description                                  |
|---------------|----------------------------------------------|
| `.buffer`     | The underlying `ArrayBuffer`                 |
| `.byteOffset` | Starting byte position inside the buffer     |
| `.byteLength` | Total bytes covered by this view             |
| `.length`     | Number of elements (depends on element size) |

### TypedArray vs DataView Comparison

| Feature                | TypedArray                                    | DataView                                       |
|------------------------|-----------------------------------------------|------------------------------------------------|
| **Purpose**            | Fast access to uniform data types             | Flexible access to mixed data types            |
| **Element size**       | Fixed (depends on type)                       | You choose per read/write                      |
| **Endianness control** | No (uses platform default, usually LE)        | Yes (you specify true/false)                   |
| **Index access**       | Array-like (`arr[0]`, `arr[1]`)               | Method-based (`getInt8()`, `setFloat32()`)     |
| **Performance**        | Very fast for uniform data                    | Slightly slower, more flexible                 |
| **Use case**           | WebGL, image/audio data, numeric buffers      | Parsing binary files, network protocols        |

---

## HTTP Data Transfer {#http-transfer}

### Basics: HTTP Protocol

HTTP is a request-response protocol used to transfer data between a client (browser, app) and a server:
- Client sends a request (GET, POST, etc.)
- Server sends a response (data, status codes, headers)
- Data can be text, JSON, images, audio, video, or binary

### HTTP Message Structure

**Request:**
```
GET /file.mp3 HTTP/1.1
Host: example.com
Accept: audio/mpeg
User-Agent: Browser/Client

[Optional Body for POST/PUT]
```

**Response:**
```
HTTP/1.1 200 OK
Content-Type: audio/mpeg
Content-Length: 5242880
Cache-Control: no-cache

[binary data of audio file]
```

**Components:**
- **Headers:** Metadata about data (type, length, encoding, cache)
- **Body:** Actual data being sent

### How Different Data Types Are Sent

| Data Type                             | Encoding / Format               | Notes                                          |
|---------------------------------------|--------------------------------|------------------------------------------------|
| **Text (HTML, CSS, JS)**              | UTF-8 by default                | Just plain bytes representing characters       |
| **JSON**                              | UTF-8 bytes of stringified JSON | Usually `application/json` header              |
| **Images (PNG, JPG, GIF)**            | Binary bytes                    | Sent as-is with `Content-Type: image/png` etc. |
| **Audio/Video (MP3, MP4, WAV)**       | Binary bytes                    | Sent as-is with `Content-Type: audio/mpeg` etc.|
| **Binary data (ArrayBuffer, Buffer)** | Raw bytes or base64             | Depends on API / Content-Type                  |

### Example: Server Sending Binary Data (Node.js)

```javascript
const express = require('express');
const fs = require('fs');

const app = express();

app.get('/file', (req, res) => {
  const file = fs.readFileSync('video.mp4');
  res.setHeader('Content-Type', 'video/mp4');
  res.send(file); // raw bytes
});

app.listen(3000);
```

### Example: Client Receiving Binary Data (Fetch API)

```javascript
fetch('/file')
  .then(res => res.arrayBuffer())
  .then(buffer => {
    console.log(buffer.byteLength); // size of video in bytes
  });
```

Data travels as raw bytes. Client can convert it into ArrayBuffer, Blob, or directly stream to `<video>`.

### Data Transfer Flow Summary

```
Client request → HTTP request sent over TCP/IP
↓
Server receives request → prepares data
↓
Server sends headers → Content-Type, Content-Length, etc.
↓
Server sends body → actual bytes (text, JSON, image, audio, video)
↓
Client receives bytes → decodes based on headers
↓
Application uses data → renders HTML, parses JSON, plays audio/video
```

### Important: Everything is Binary

No matter what you're sending:
- HTML
- JSON
- Base64
- Images
- Videos
- Headers
- Anything

**Everything is ultimately converted to bytes (0 and 1) before transmission over the network.**

### Base64 Note

Base64 represents binary data using text characters, but when transmitted:
- Base64 converts binary → printable ASCII characters
- Those ASCII characters are then encoded as bytes (binary) for transmission
- Network always sends bytes, never literal "text"

---

## Node.js Buffer {#nodejs-buffer}

### What is a Node.js Buffer?

A `Buffer` is a fixed-size block of memory used to store raw binary data (bytes). It's similar to an `ArrayBuffer`, but designed specifically for **Node.js** to handle binary data efficiently in I/O operations.

### Creating Buffers

#### a) From a String

```javascript
const buf = Buffer.from('Hello', 'utf-8');
console.log(buf);
// <Buffer 48 65 6c 6c 6f>
```

Each byte is the UTF-8 encoding of characters in "Hello".

#### b) From an Array of Numbers

```javascript
const buf = Buffer.from([72, 101, 108, 108, 111]);
```

#### c) Allocate Empty Buffer

```javascript
const buf = Buffer.alloc(10);        // fills with zeros
const buf2 = Buffer.allocUnsafe(10); // faster, but memory not cleared
```

### Buffer Methods: Creation

| Method                          | Description                                  | Example                    |
|---------------------------------|----------------------------------------------|----------------------------|
| `Buffer.from(data, encoding)`   | Create buffer from string/array/buffer       | `Buffer.from('data')`      |
| `Buffer.alloc(size, fill)`      | Allocate zero-filled buffer                  | `Buffer.alloc(10)`         |
| `Buffer.allocUnsafe(size)`      | Allocate fast, uninitialized buffer          | `Buffer.allocUnsafe(10)`   |
| `Buffer.concat(list, length)`   | Merge multiple buffers                       | `Buffer.concat([a, b])`    |

### Buffer Properties

| Property        | Description                     |
|-----------------|--------------------------------|
| `buf.length`    | Number of bytes                |
| `buf.buffer`    | Underlying ArrayBuffer          |
| `buf.byteOffset`| Offset in ArrayBuffer           |
| `buf[index]`    | Get/set individual byte (0–255)|

**Example:**

```javascript
const buf = Buffer.from('Hi');
console.log(buf.length);      // 2
console.log(buf[0]);          // 72
console.log(buf.toString());  // "Hi"
```

### Buffer Pool

Node.js uses an internal memory pool called the **Buffer Pool** to optimize creation of small Buffers.

**How it works:**
- Node.js pre-allocates a large chunk of memory (~8 KB) called a pool
- When you create a small buffer (< 8 KB), Node slices it from the existing pool
- This avoids asking the OS for new memory every time
- When the pool is used up, Node allocates a new pool

**Example:**

```javascript
// Small buffers: taken from the pool
const buf1 = Buffer.allocUnsafe(100);
const buf2 = Buffer.allocUnsafe(200);

// Large buffer: allocated separately (not from pool)
const largeBuf = Buffer.allocUnsafe(9000);
```

`buf1` and `buf2` come from the same pool (if space available). `largeBuf` is too big, so Node allocates separate memory.

### Why "allocUnsafe"?

`Buffer.allocUnsafe(size)` is faster because:
- Does not clear the allocated memory (for performance)
- May contain old data — that's why it's called unsafe
- You must manually overwrite it before using sensitive data

If you need a clean (zero-filled) buffer, use: `Buffer.alloc(size)`

### Buffer.concat()

`Buffer.concat()` combines multiple Buffer objects into a single Buffer:

```javascript
const buf1 = Buffer.from('Hello, ');
const buf2 = Buffer.from('World!');
const result = Buffer.concat([buf1, buf2]);

console.log(result.toString()); // "Hello, World!"
```

---

## Buffer Methods and Properties {#buffer-methods}

### Instance Properties

| Property      | Description                |
|---------------|---------------------------|
| `length`      | Size in bytes              |
| `byteLength`  | Actual byte length         |

### Common Instance Methods

| Method                                      | Description                              | Example                     |
|---------------------------------------------|------------------------------------------|----------------------------|
| `buf.toString([encoding], [start], [end])` | Convert to string with encoding          | `buf.toString('utf8')`     |
| `buf.write(string, offset, length, enc)`   | Write string to buffer                   | `buf.write('Hi', 0)`       |
| `buf.slice([start], [end])`                | Returns new Buffer (references subset)   | `buf.slice(0, 4)`          |
| `buf.copy(target, tStart, sStart, sEnd)`   | Copy to another buffer                   | `buf1.copy(buf2)`          |
| `buf.equals(otherBuf)`                     | Compare two buffers                      | `buf1.equals(buf2)`        |
| `buf.fill(value, offset, end, encoding)`   | Fill buffer with value                   | `buf.fill(0)`              |
| `buf.includes(value, offset, encoding)`    | Check if buffer contains value           | `buf.includes('Hi')`       |
| `buf.subarray([start], [end])`             | Create sub-view (no copy)                | `buf.subarray(0, 4)`       |

### Integer Read/Write Methods

| Method                          | Description              | Range                      |
|---------------------------------|--------------------------|----------------------------|
| `buf.readUInt8(offset)`         | Read unsigned 8-bit      | 0 → 255                    |
| `buf.writeUInt8(value, offset)` | Write unsigned 8-bit     | 0 → 255                    |
| `buf.readInt16LE(offset)`       | Read signed 16-bit (LE)  | -32768 → 32767             |
| `buf.writeInt16LE(val, offset)` | Write signed 16-bit (LE) | -32768 → 32767             |
| `buf.readInt32LE(offset)`       | Read signed 32-bit (LE)  | -2³¹ → 2³¹−1               |
| `buf.writeInt32LE(val, offset)` | Write signed 32-bit (LE) | -2³¹ → 2³¹−1               |

### Byte Swapping Methods

| Method         | Description                          |
|----------------|--------------------------------------|
| `buf.swap16()` | Swap byte order for 16-bit values    |
| `buf.swap32()` | Swap byte order for 32-bit values    |
| `buf.swap64()` | Swap byte order for 64-bit values    |

### Type Comparison: Buffer, ArrayBuffer, TypedArray

| Type          | Environment    | Mutable | Resizable | Use Case                  |
|---------------|----------------|---------|-----------|---------------------------|
| `Buffer`      | Node.js        | ✅      | ❌        | File & network I/O        |
| `ArrayBuffer` | Browser + Node | ✅      | ✅        | Binary processing         |
| `TypedArray`  | Both           | ✅      | ✅        | Reading/writing data      |

---

## EventEmitter {#eventemitter}

### What is EventEmitter?

`EventEmitter` is a core Node.js class (from the `events` module) that allows you to:
- Create custom events
- Listen for events
- Emit (trigger) events
- Pass data with events
- Remove event listeners

It is the foundation of many Node.js features:
- Streams
- HTTP server
- File system watchers
- Socket.io
- Process events

### Core Methods

| Method                          | Purpose                    |
|---------------------------------|---------------------------|
| `.on(event, listener)`          | Add event listener         |
| `.once(event, listener)`        | Add one-time listener      |
| `.emit(event, ...args)`         | Trigger/emit event         |
| `.removeListener(event, fn)`    | Remove specific listener   |
| `.removeAllListeners(event)`    | Remove all listeners       |
| `.listenerCount(event)`         | Count listeners for event  |

### How `.once()` Works

`.once()` emits an event once — after the first emission, it's no longer available:

```javascript
const EventEmitter = require('events');
const emitter = new EventEmitter();

emitter.once('test', () => {
  console.log('This runs only once');
});

emitter.emit('test'); // "This runs only once"
emitter.emit('test'); // Nothing happens
```

### Writing and Transferring ArrayBuffer to Disk and Network

#### Writing ArrayBuffer to Disk

**Using TypedArray:**

```javascript
import fs from "fs/promises";

// Create an 8-byte Uint8Array
const uint8Array = new Uint8Array(8);

// Store text "ProCodrr" in hex
uint8Array[0] = 0x50; // P
uint8Array[1] = 0x72; // r
uint8Array[2] = 0x6f; // o
uint8Array[3] = 0x43; // C
uint8Array[4] = 0x6f; // o
uint8Array[5] = 0x64; // d
uint8Array[6] = 0x72; // r
uint8Array[7] = 0x72; // r

// Save to file
fs.writeFile("buffer-text.txt", uint8Array);
```

**Using DataView:**

```javascript
const view = new DataView(uint8Array.buffer);
fs.writeFile("buffer-text.txt", view);
```

Both methods write the binary content to `buffer-text.txt`.

#### Transferring Buffer Over Network

When you "transfer a buffer over a network," you're sending a sequence of bytes through TCP, HTTP, or WebSocket.

A Buffer in Node.js is just bytes in memory. When sent, Node doesn't convert to text unless you choose to — it sends raw bytes directly through the TCP stream.

**Server (Node.js + Express):**

```javascript
import express from 'express';
import fs from 'fs';

const app = express();

app.get('/file', (req, res) => {
  const buffer = fs.readFileSync('photo.png'); // returns a Buffer
  res.setHeader('Content-Type', 'image/png');
  res.send(buffer); // sends raw binary bytes
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

**Client (Browser or Fetch):**

```javascript
fetch('http://localhost:3000/file')
  .then(res => res.arrayBuffer())
  .then(buf => {
    console.log('Received bytes:', buf.byteLength);
  });
```

**Data flow:**
```
Buffer → raw bytes → TCP → HTTP response body
↓
Browser → receives bytes → decodes as image (based on header)
```

---

## Summary

**Key Takeaways:**

1. **Signed vs Unsigned:** Determines if numbers can be negative (signed) or only positive (unsigned)

2. **Buffers:** Temporary memory regions for data transfer between different locations

3. **ArrayBuffer:** Raw binary memory that requires a view (TypedArray or DataView) to read/write

4. **DataView:** Flexible reader for mixed data types with endianness control

5. **TypedArray:** Fast reader for uniform data types with array-like access

6. **HTTP Transfer:** All data (text, JSON, binary) is converted to bytes for network transmission

7. **Node.js Buffer:** Optimized binary data handler specifically for I/O operations

8. **EventEmitter:** Foundation for event-driven programming in Node.js

9. **Everything is Binary:** Regardless of format, all data ultimately transmits as 0s and 1s
