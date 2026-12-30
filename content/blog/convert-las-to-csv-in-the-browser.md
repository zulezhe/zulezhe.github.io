---
title: "Convert LAS to CSV in the Browser: Decoding Point Clouds with WebAssembly"
description: "How a browser turns a LAS or LAZ point cloud into a CSV without uploading anything — reading the header, decoding LAZ chunks with laz-perf, streaming records, and writing attribute columns. Working patterns from the geotools.cc implementation."
date: "2026-12-30"
tags: ["gis", "tutorial", "webassembly", "lidar"]
faq:
  - q: "Can a LAS file be converted to CSV entirely in the browser?"
    a: "Yes. The LAS header is parsed in JavaScript, LAZ-compressed files are decoded chunk by chunk with the laz-perf WebAssembly build, and the CSV is written as the points stream through — the file never leaves the device."
  - q: "Which attributes become CSV columns?"
    a: "Whatever the point data record format carries: x, y and z always, plus intensity, return number, classification, RGB, NIR or GPS time depending on the format. Column names match the source fields."
  - q: "How is LAZ decoded without unzipping first?"
    a: "LAZ stores points in variably-sized compressed chunks with a chunk table at the start of the point data. A decoder walks the table and inflates each chunk in order — the same way any LASzip reader consumes the stream."
  - q: "How large a file can this handle?"
    a: "Because decoding and writing are streamed, the limit is device memory and disk rather than a server cap. Files up to 500 MB convert free on geotools.cc; the Pro tier removes the size limit."
---

**TL;DR:** A LAS-to-CSV conversion in the browser is three jobs — parse the 227-byte header, decode the point records (inflating LAZ chunks with WebAssembly if the file is compressed), and stream rows out as text. All three can run client-side, so the point cloud never leaves the device. This walkthrough shows the working patterns, adapted from the implementation I use on [geotools.cc](https://geotools.cc).

You have a LiDAR scan and want the points as a table — for Excel, for pandas, for a database import. Desktop tools like LAStools or CloudCompare do this well, but they need installing, licensing and a file transfer first. A browser can do the whole job locally: JavaScript reads the file, WebAssembly handles the compressed stream, and the CSV is written while the points flow through.

This is how the converter at [geotools.cc](https://geotools.cc/tools/pointcloud/) works. The patterns below are adapted from that implementation.

## Read the header before anything else

The LAS header tells you everything about the point records: the point data record format (PDRF), the record length, the point count, and the scale factors and offsets that turn stored integers into real-world coordinates.

```ts
const view = new DataView(headerBytes);
const versionMajor = view.getUint8(24);
const versionMinor = view.getUint8(25);
const pointDataRecordFormat = view.getUint8(104) & 0b111;
const pointDataRecordLength = view.getUint16(105, true);
const pointCount = Number(view.getUint32(107, true)); // 64-bit in LAS 1.4
const pointDataOffset = view.getUint32(96, true);
```

The scale and offset matter most for CSV output. Coordinates inside a LAS file are stored as integers; the real-world values are `integer * scale + offset`. Applying both is what makes the exported numbers match the survey.

```ts
const x = record.x * header.xScale + header.xOffset;
```

## Decode LAZ chunks with WebAssembly

A LAZ file is a LAS file whose point records are compressed with LASzip. The points sit in variably-sized chunks, and a chunk table at the start of the point data maps each chunk to its byte offset. The [laz-perf](https://github.com/hobu/laz-perf) project ships a WebAssembly build that exposes exactly this decode step.

```ts
import { createLazPerf } from "laz-perf";

const laz = await createLazPerf({
  locateFile: (name) => `/wasm/${name}`,
});
const decoder = new laz.LASZip();
// point the decoder at the chunk table, then feed it each chunk
```

The key property: you never need the whole file in memory. Read a chunk, decode it, emit rows, read the next chunk. A two-gigabyte LAZ exports on a laptop with eight gigabytes of RAM, provided the output disk has room for the text.

## Stream the CSV as points arrive

The writer is the simple part — but writing 22 million rows through string concatenation will melt a browser tab. Stream instead: accumulate rows into a buffer, flush it as a Blob chunk, and let the File System Access API write chunks to disk as they are produced.

```ts
const columns = ["x", "y", "z", "intensity", "classification"];
let buffer: string[] = [];

for await (const chunk of pointRecordChunks(file, header)) {
  for (const record of chunk) {
    buffer.push(columns.map((c) => record[c]).join(","));
    if (buffer.length >= 10_000) {
      await sink.write(buffer.join("\n") + "\n");
      buffer = [];
    }
  }
}
```

Column names match the source fields, so a downstream join against survey records needs no mapping step. XYZ export is the same pipeline with the attribute columns dropped.

## Try it on a real file

The [geotools.cc converter](https://geotools.cc/tools/pointcloud/) runs this pipeline on LAS 1.0–1.4, LAZ and cloud-optimized COPC, including waveform point formats. If you want a file to test with, the [geotools-sample-data](https://github.com/legjs/geotools-sample-data) repository has synthetic LAS samples (150,000 points, CC BY 4.0) — drop one in and watch the header report before converting.

## Wrap-up

Browser-based point cloud conversion is no longer a compromise: WebAssembly decodes at native-ish speed, streaming keeps memory bounded, and local processing removes the upload entirely. The next time a CSV of a scan would have meant installing something, try opening the file where it already is — in the browser.

