# fujifilm-x-s20-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-S20** (`FWUP0031.DAT`, v3.48).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-S20** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0031.DAT` (v3.48, 109.37 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `ca1c02452f8eb7763a5a4d2b042665dd10156d63dfa63b8da316e0385889ea8b` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x300274.bin` | `0x300274` | 64-bit | `0x1101000` | `0x14d918c` | 1 | `decompiled/stream_00_0x300274.c.gz` |
| `stream_01_0x840274.bin` | `0x840274` | 64-bit | `0x291b000` | `0x295ffa4` | 1 | `decompiled/stream_01_0x840274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0031.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0031.DAT
node open-camera-firmware.mjs unpack FWUP0031.DAT unpacked/
```
