# Complete Guide to Streams in Node.js

## Table of Contents
1. [Introduction to Streams](#introduction)
2. [Why Use Streams](#why-streams)
3. [Types of Streams](#stream-types)
4. [Readable Streams](#readable-streams)
5. [Writable Streams](#writable-streams)
6. [Internal Buffer](#internal-buffer)
7. [Streams in HTTP/Browsers](#http-streams)
8. [Practical Examples](#examples)
9. [Response Body Handling](#response-handling)

---

## Introduction to Streams {#introduction}

### What is a Stream?

A **stream** in Node.js is a powerful way to handle data piece by piece (in chunks) rather than loading it all at once.

Think of it as a pipeline through which data flows continuously.

### When to Use Streams

Streams are ideal for:
- Reading/writing large files
- Handling video/audio data
- Transferring data over networks
- Processing real-time input/output

### Real-Life Analogy: The Zipline 🧺

Imagine sending a 10 GiB file from one house to another via zipline:

- You can't carry it all at once
- Instead, you send it in baskets, one after another
- Each basket is like a **chunk of data**
- The receiver starts processing before all baskets arrive

**Benefits:**
- ✅ Saves memory
- ✅ Efficient and faster
- ✅ No waiting for entire file to load

---

## Why Use Streams {#why-streams}

### Without Streams (❌ Inefficient)

```
Entire file → read into memory → process → results
```

Problems:
- Entire file is loaded into memory before processing
- Blocks the event loop
- Wastes RAM for large files
- Slower user experience

### With Streams (✅ Efficient)

```
Data chunk 1 → process → results
Data chunk 2 → process → results
Data chunk 3 → process → results
...
```

Benefits:
- Data is read bit-by-bit
- Low memory usage
- Non-blocking I/O
- Continuous data processing

---

## Types of Streams {#stream-types}

Node.js provides four types of streams for working with data efficiently:

### 1. Readable Streams

**Purpose:** Read data from a source

**Use cases:**
- Reading files
- Receiving HTTP requests
- Consuming data from databases

**Key concept:** Data flows OUT of the stream to your code

### 2. Writable Streams

**Purpose:** Write data to a destination

**Use cases:**
- Writing to files
- Sending HTTP responses
- Logging data

**Key concept:** Data flows INTO the stream from your code

### 3. Duplex Streams

**Purpose:** Both read AND write data

**Use cases:**
- Network sockets (TCP connections)
- WebSocket connections
- Two-way communication protocols

**Key concept:** Bidirectional data flow (both directions simultaneously)

### 4. Transform Streams

**Purpose:** Transform data as it passes through

**Characteristics:**
- Special type of duplex stream
- Output is a transformation of the input
- Modifies or processes data in transit

**Use cases:**
- Compressing data
- Encrypting data
- Converting formats (JSON → CSV, etc.)
- Decompressing files

**Key concept:** Data IN → transformation → Data OUT

---

## Readable Streams {#readable-streams}

### Readable Stream States

A readable stream transitions through different states during its lifecycle:

### 1. Initial State

**Description:** Stream is newly created, hasn't started reading yet

| Property           | Value   |
|--------------------|---------|
| `readableFlowing`  | `null`  |
| `readableEnded`    | `false` |
| `isPaused()`       | `false` |

**Characteristics:**
- No data is being consumed
- Stream hasn't ended
- No reading action taken yet

### 2. Flowing State

**Description:** Stream is actively reading and pushing data automatically

| Property           | Value  |
|--------------------|--------|
| `readableFlowing`  | `true` |
| `readableEnded`    | `false`|
| `isPaused()`       | `false`|

**Characteristics:**
- Data automatically pushed via `'data'` event
- Stream hasn't reached end of data
- Data flows continuously

### 3. Paused State

**Description:** Stream is paused, not pushing data automatically

| Property           | Value  |
|--------------------|--------|
| `readableFlowing`  | `false`|
| `readableEnded`    | `false`|
| `isPaused()`       | `true` |

**Characteristics:**
- Manual control over reading
- Use `read()` method to get data
- Data doesn't flow automatically

### 4. Ended State

**Description:** Stream consumed all data and emitted `'end'` event

| Property           | Value  |
|--------------------|--------|
| `readableFlowing`  | `true` |
| `readableEnded`    | `true` |
| `isPaused()`       | `false`|

**Characteristics:**
- No more data will flow
- `'end'` event has been emitted
- Stream is finished

### Readable Stream States Comparison Table

| Stream State      | `readableFlowing` | `readableEnded` | `isPaused()` |
|-------------------|-------------------|-----------------|--------------|
| **Initial**       | `null`            | `false`         | `false`      |
| **Flowing**       | `true`            | `false`         | `false`      |
| **Paused**        | `false`           | `false`         | `true`       |
| **Ended**         | `true`            | `true`          | `false`      |

### Flowing Mode vs Paused Mode

**Flowing Mode:**
- Data flows automatically
- Listen to `'data'` events
- No manual control
- Faster but less control

```javascript
const readStream = fs.createReadStream('file.txt');

readStream.on('data', (chunk) => {
  console.log('Received chunk:', chunk);
});
```

**Paused Mode:**
- Manually control reading
- Use `read()` method
- More control, slower
- Better for backpressure handling

```javascript
const readStream = fs.createReadStream('file.txt');

readStream.on('readable', () => {
  let chunk;
  while ((chunk = readStream.read()) !== null) {
    console.log('Received chunk:', chunk);
  }
});
```

---

## Writable Streams {#writable-streams}

### Writable Stream States

A writable stream has different states indicating its readiness and progress:

### 1. Writable (Initial) State

**Description:** Default state, stream ready to accept data

**Check:** Use the `writable` property

```javascript
console.log(stream.writable); // true if writable, false if not
```

**Characteristics:**
- Stream can accept new writes
- Data flows in normally
- No restrictions

### 2. Corked State

**Description:** Stream buffers all written data until explicitly uncorked

**Check:** Use the `writableCorked` property

```javascript
stream.cork();
stream.write('data1');
stream.write('data2');

console.log(stream.writableCorked); // > 0 (corked)

stream.uncork(); // Flushes all buffered data
console.log(stream.writableCorked); // 0 (not corked)
```

**Characteristics:**
- Data accumulates in buffer
- Not sent to destination until `uncork()` called
- Useful for batching writes

### 3. Ended State

**Description:** `end()` method called, stream signaled to end but data may still be flushing

**Check:** Use `writableEnded` property

```javascript
stream.end('final data');
console.log(stream.writableEnded); // true
```

**Characteristics:**
- No further writes allowed
- Data still being flushed
- Not all data necessarily written yet

### 4. Finished State

**Description:** `end()` called AND all data flushed to destination

**Check:** Use `writableFinished` property

```javascript
stream.on('finish', () => {
  console.log(stream.writableFinished); // true
});
```

**Characteristics:**
- All operations complete
- Ready to close/cleanup
- Safe to perform cleanup operations

### Writable Stream States Comparison

| State          | `writable` | `writableEnded` | `writableFinished` |
|----------------|------------|-----------------|-------------------|
| **Initial**    | `true`     | `false`         | `false`            |
| **Corked**     | `true`     | `false`         | `false`            |
| **Ended**      | `false`    | `true`          | `false`            |
| **Finished**   | `false`    | `true`          | `true`             |

---

## Internal Buffer {#internal-buffer}

### What is the Internal Buffer in a Readable Stream?

Every Readable Stream in Node.js maintains an **internal buffer** — a temporary storage area that holds chunks of data that have been read from the source but not yet consumed by your code.

**Key Points:**
- Automatically managed by Node.js
- You don't manage it manually
- Stores data between reading and consuming
- Size controlled by `highWaterMark` option

### The highWaterMark Parameter

Controls the internal buffer size:

```javascript
const readStream = fs.createReadStream('large-file.txt', {
  highWaterMark: 64 * 1024 // 64 KB chunks
});
```

**Default:**
- 16 KB for text streams
- 16 KB for object streams

**What happens:**
- Stream reads chunks up to `highWaterMark` size
- If buffer fills, reading pauses (backpressure)
- When consumer processes data, more is read

### Backpressure

Occurs when the internal buffer fills up faster than the consumer processes data:

```javascript
const readStream = fs.createReadStream('huge-file.txt');
const writeStream = fs.createWriteStream('copy.txt');

readStream.on('data', (chunk) => {
  const canContinue = writeStream.write(chunk);

  if (!canContinue) {
    // Backpressure: pause reading
    readStream.pause();
  }
});

writeStream.on('drain', () => {
  // Resume reading when write buffer empties
  readStream.resume();
});
```

**Or use `.pipe()` to handle automatically:**

```javascript
readStream.pipe(writeStream); // Handles backpressure automatically
```

---

## Streams in HTTP/Browsers {#http-streams}

### How Browsers Use Streams in Node.js

When you create a server using the built-in `http` module, Node.js internally uses streams to handle incoming and outgoing data. This mimics how browsers interact with servers.

### Core Concept

When a browser communicates with a Node.js server:

| Component | Type              | Direction       |
|-----------|-------------------|-----------------|
| `req`     | Readable Stream   | Browser → Server|
| `res`     | Writable Stream   | Server → Browser|

**Benefit:** Large files and data chunks can be sent efficiently using streaming instead of loading everything into memory.

### Example: Sending an Image in Chunks

```javascript
import http from "http";
import fs from "fs/promises";

const server = http.createServer(async (req, res) => {
  // Enable CORS
  res.setHeader("Access-Control-Allow-Origin", "*");

  // Set content type
  res.setHeader("Content-Type", "image/webp");

  // Open file and create read stream
  const fileHandle = await fs.open("river.webp");
  const readStream = fileHandle.createReadStream({
    highWaterMark: 1000 // 1000 bytes per chunk
  });

  // Send chunks to browser
  readStream.on("data", (chunk) => {
    res.write(chunk); // Send chunk
    readStream.pause(); // Pause reading

    // Simulate delay to visualize streaming
    setTimeout(() => {
      readStream.resume();
    }, 10);
  });

  // End response when stream ends
  readStream.on("end", () => {
    res.end();
  });
});

server.listen(4000, "localhost", () => {
  console.log("✅ Server started at http://localhost:4000");
});
```

### What's Happening?

1. **Read file in chunks:** `readStream` reads file in 1000-byte chunks
2. **Send to browser:** Each chunk sent via `res.write()`
3. **Simulate delay:** Stream paused and resumed with `setTimeout` to show how streaming works
4. **End response:** `res.end()` called when stream ends

### Real-World Behavior

**Without streaming:**
- Entire file loaded into memory
- Browser waits for complete file
- Large delay before content appears

**With streaming:**
- Partial data received progressively
- Browser starts displaying content before fully downloaded
- Better UX and performance

**Examples where you see streaming:**
- Video buffering (Netflix, YouTube)
- Image loading in infinite scroll
- Progressive loading of web pages
- File downloads

### Bonus Insight

You can stream any file type:
- Images (PNG, JPG, WebP)
- Videos (MP4, WebM)
- Text (TXT, JSON, CSV)
- Audio (MP3, WAV)

Streaming prevents loading huge files into memory all at once — very efficient for performance and scalability!

---

## Practical Examples {#examples}

### Example 1: Reading a Large File in Chunks

```javascript
import fs from 'fs';

const readStream = fs.createReadStream('large-file.txt', {
  highWaterMark: 16 * 1024 // 16 KB chunks
});

let chunkCount = 0;

readStream.on('data', (chunk) => {
  chunkCount++;
  console.log(`Chunk ${chunkCount}: ${chunk.length} bytes`);
});

readStream.on('end', () => {
  console.log(`✅ Finished reading. Total chunks: ${chunkCount}`);
});

readStream.on('error', (error) => {
  console.error('❌ Error:', error);
});
```

### Example 2: Piping (Simplest Way)

```javascript
import fs from 'fs';

const readStream = fs.createReadStream('source.txt');
const writeStream = fs.createWriteStream('destination.txt');

// Automatically handles backpressure
readStream.pipe(writeStream);

writeStream.on('finish', () => {
  console.log('✅ File copied successfully');
});
```

### Example 3: Transform Stream - Uppercase Converter

```javascript
import { Transform } from 'stream';
import fs from 'fs';

const uppercaseTransform = new Transform({
  transform(chunk, encoding, callback) {
    const uppercased = chunk.toString().toUpperCase();
    this.push(uppercased);
    callback();
  }
});

fs.createReadStream('input.txt')
  .pipe(uppercaseTransform)
  .pipe(fs.createWriteStream('output.txt'));
```

### Example 4: Handling Errors in Streams

```javascript
import fs from 'fs';

const readStream = fs.createReadStream('file.txt');
const writeStream = fs.createWriteStream('copy.txt');

readStream.on('error', (error) => {
  if (error.code === 'ENOENT') {
    console.error('❌ File not found');
  } else {
    console.error('❌ Read error:', error);
  }
});

writeStream.on('error', (error) => {
  console.error('❌ Write error:', error);
});

readStream.pipe(writeStream);
```

---

## Response Body Handling {#response-handling}

### Understanding Response.body

When you call `fetch()`, it returns a Promise that resolves to a Response object:

```javascript
const response = await fetch('https://api.example.com/data');
```

### The Response Object Structure

The response contains:
- **Headers:** Metadata about the response
- **Status:** HTTP status code
- **Body:** Actual data — actually a **ReadableStream** under the hood

```javascript
response.body // 👉 ReadableStream of binary data
```

### Why Use Helper Methods?

You usually don't want raw binary chunks — the browser provides helper methods to consume the stream and automatically convert it:

| Method              | Returns             | Use Case                    |
|---------------------|---------------------|-----------------------------|
| `response.json()`   | Promise<Object>     | Parse JSON response         |
| `response.text()`   | Promise<string>     | Get text content            |
| `response.blob()`   | Promise<Blob>       | Get binary data (files)     |
| `response.arrayBuffer()` | Promise<ArrayBuffer> | Get raw bytes           |
| `response.body`     | ReadableStream      | Manual chunk processing     |

### How Data Flows

**Request to Server:**
```
Browser → sends request → Server (as stream of bytes)
```

**Response from Server:**
```
Server → sends data in chunks → Browser
```

**Processing Response:**
```
Browser receives chunks → Binary data → Convert to readable format
```

### Example: Reading JSON Response Chunk by Chunk

```javascript
const response = await fetch('https://api.example.com/users');

// Manual streaming approach
for await (const chunk of response.body) {
  console.log('Received chunk:', new TextDecoder().decode(chunk));
}
```

### Example: Monitoring Download Progress

```javascript
const response = await fetch('https://example.com/video.mp4');
const reader = response.body.getReader();
const contentLength = parseInt(response.headers.get('content-length'), 10);

let receivedBytes = 0;

while (true) {
  const { done, value } = await reader.read();

  if (done) break;

  receivedBytes += value.length;
  const progress = (receivedBytes / contentLength) * 100;

  console.log(`Download progress: ${progress.toFixed(2)}%`);
}
```

### Key Concept: Everything is Chunks

When the browser requests data from a server:

1. **Request sent as stream:** Browser → Server (chunks of bytes)
2. **Response received as stream:** Server → Browser (chunks of bytes)
3. **Binary data arrives:** Not all at once, gradually in chunks
4. **Conversion happens:** Binary chunks → human-readable format
5. **Concatenation:** Browser joins chunks together
6. **Display:** Final result shown to user

### Real-World Timeline

```
Time T0: First chunk arrives → start displaying
Time T1: More chunks arrive → append to display
Time T2: All chunks arrived → complete display
```

**Without waiting for all data to arrive, the browser can start showing content!** This is why streaming is so powerful for UX.

### Visual Example

```javascript
// Simulating chunk-by-chunk reception
for await (const chunk of response.body) {
  // Each iteration represents a different time
  // Chunk arrives and is processed
  console.log(chunk); // Binary data
}
// By the time loop ends, all data received
```

---

## Summary

**Key Takeaways:**

1. **Streams process data in chunks** — not all at once
2. **Memory efficient** — doesn't load entire file into RAM
3. **Four types:** Readable, Writable, Duplex, Transform
4. **States matter:** Initial, Flowing, Paused, Ended (readable)
5. **Backpressure:** Automatically handled by Node.js or `.pipe()`
6. **HTTP uses streams:** `req` (readable) and `res` (writable)
7. **Browsers use streams:** Response.body is a ReadableStream
8. **Always handle errors:** Add error listeners to streams
9. **Helper methods available:** `.json()`, `.text()`, `.blob()` automatically manage streams
10. **Chunk by chunk:** Data arrives gradually and can be processed as it arrives
