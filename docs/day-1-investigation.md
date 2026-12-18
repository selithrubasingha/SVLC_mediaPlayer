# Day 1 — Reverse Engineering VLC's MP4 Demultiplexer

**Date:** December 18, 2026  
**Project:** SVLC Media Player  
**Environment:** Fedora 43, x86-64; VLC 3.0.24; REA 7.2.0; Ghidra 12.2

## Objective

Investigate how VLC recognizes and begins opening an MP4 file using static analysis of its compiled binaries, without consulting VLC's original source code. The scope is limited to plugin registration, the opening callback, and two directly related box-processing helpers.

## 1. Locate the target

The installed VLC executable was located using:

```bash
which vlc
vlc --version
file "$(which vlc)"
find /usr/lib64/vlc/plugins -iname '*mp4*'
```

The initial package installation encountered mirror HTTP 404 errors. Refreshing Fedora's package metadata and installing VLC through DNF resolved the issue:

```bash
sudo dnf clean metadata
sudo dnf --refresh install vlc
```

The MP4-related plugins discovered were:

- `/usr/lib64/vlc/plugins/demux/libmp4_plugin.so` — MP4 demultiplexer (selected target).
- `/usr/lib64/vlc/plugins/mux/libmux_mp4_plugin.so` — MP4 multiplexer (not analyzed).

The demultiplexer was selected because opening an existing MP4 file requires interpreting the container and its constituent media streams.

## 2. Initial binary inspection

| Property | Finding |
| --- | --- |
| Target | `libmp4_plugin.so` |
| Format | ELF64 shared object, little-endian |
| Architecture | x86-64 |
| Size | 181,400 bytes (approximately 177.1 KiB) |
| Symbols | Stripped; dynamic imports and exports remain |
| Package | `vlc-plugins-base-3.0.24-1.fc43.x86_64` |
| Build ID | `929698653c9676c6c15e7df8ab04bc6e0d3cd0b8` |
| SHA-256 | `1a7f610360a43be2bb665737aaa80864aae9a4fbbfb94a44a90f06efc1527004` |
| ELF entry address | `0x0` |

The ELF dynamic table declares four dependencies: `libvlccore.so.9`, `libc.so.6`, `libm.so.6`, and `libz.so.1`. Runtime library resolution was not tested.

The analysis identified 79 named undefined dynamic symbols, including stream-reading APIs (`vlc_stream_Peek`, `vlc_stream_Read`, `vlc_stream_Block`), seeking APIs, metadata functions and buffer-management functions.

Three named exported functions were reported:

| Export | ELF virtual address |
| --- | ---: |
| `vlc_entry__3_0_0f` | `0x2cc0` |
| `vlc_entry_copyright__3_0_0f` | `0x2f10` |
| `vlc_entry_license__3_0_0f` | `0x2f20` |

The initial REA overview and session-status requests were cancelled, leaving deeper analysis incomplete. A narrower follow-up targeting the plugin registration function succeeded. The exact cause of cancellation was not established.

## 3. Recover plugin registration

Ghidra successfully decompiled `vlc_entry__3_0_0f`. The plugin registers strings identifying itself as an MP4 stream demultiplexer with capability `demux`, along with function pointers labelled `Open` and `Close`.

| Function | ELF address | Ghidra address |
| --- | ---: | ---: |
| Plugin registration | `0x2cc0` | `0x102cc0` |
| Open callback | `0x5bd0` | `0x105bd0` |
| Close callback | `0x22c0` | `0x1022c0` |

This Ghidra analysis used an address offset of `0x100000`. These are analysis addresses, not necessarily addresses in a running process.

The following excerpt from the reported disassembly demonstrates the Open callback registration:

```asm
0x102df2: LEA R8, [0x105bd0]
0x102df9: MOV EDX, 0x104
0x102e01: LEA RCX, [0x1217ab]  ; "Open"
0x102e08: CALL RBX
```

The concept can be expressed using illustrative pseudocode:

```c
register_property(context, module, 0x104, "Open", Open);
register_property(context, module, 0x105, "Close", Close);
```

The registration function passes callback addresses; it does not invoke those callbacks at that point. The callback registration and strings were observed directly. The precise meaning of every numeric registration code was not established.

## 4. Investigate the Open callback

We then examined exactly three functions:

| Function | ELF address | Ghidra address |
| --- | ---: | ---: |
| `Open` | `0x5bd0` | `0x105bd0` |
| `MP4_ReadBoxContainerChildrenIndexed_lto_priv_0` | `0x1a690` | `0x11a690` |
| `MP4_BoxGet_Path_lto_priv_0` | `0x1dd70` | `0x11dd70` |

### Initial 11-byte probe

One of the most interesting discoveries was that the Open callback begins by requesting 11 bytes through `vlc_stream_Peek`.

Its reported assembly includes:

```asm
0x105bd5: MOV EDX, 0xb
0x105c0c: CALL 0x00100890       ; vlc_stream_Peek
0x105c11: CMP RAX, 0xa
0x105c15: JLE 0x00105c50       ; failure
0x105c1e: MOV EAX, [RDX + 0x4]
0x105c21: CMP EAX, 0x70797466  ; bytes "ftyp"
```

The probe rejects an input if fewer than 11 bytes are available, then checks the four-byte box type at offset 4.

Recognized initial box types were reported as `ftyp`, `free`, `uuid`, `wide`, `udta`, `moof`, `skip`, `foov`, `mdat`, `pnot` and `moov`. In the `ftyp` branch, a three-byte `f4v` prefix at offsets 8–10 triggers rejection.

The probe does **not** validate the box size in the first four bytes. Passing it is not proof that the file is valid or playable.

A simplified illustration of a conventional box header:

```text
Byte offset:   0       1       2       3 | 4       5       6       7 | 8       9      10      11
Example:      00      00      00      20 | 66      74      79      70 | 69      73      6f      6d
Meaning:                 box size       |           ftyp            |            isom
              <------------------------- first 11 bytes requested -------------------->
```

These example bytes are illustrative; they were not recovered from a particular media file in this investigation.

### Box-tree parsing and lookup

Open allocates private state and a root object, installs Demux and Control function pointers, queries stream capabilities, and starts reading boxes.

Initially, the box-reader stops after finding `moov` or `mdat`. Open then looks for `moov`; if it is missing and the stream supports the relevant capability, it can continue looking for it. The diagnostic about a non-seekable stream supports interpreting that capability as seekability.

A simplified MP4 hierarchy:

```text
example.mp4
├── ftyp                 File type information
├── moov                 Movie metadata
│   ├── mvhd             Movie header
│   ├── trak             Video track information
│   └── trak             Audio track information
└── mdat                 Media payload
```

The specific box-reader helper was reported to check minimum box size, parent boundaries and truncation, and to link successfully parsed children into a tree. It delegates detailed header and type-specific parsing to further functions that were not decompiled.

The box-lookup helper supports tree paths and optional indices, allowing the caller to search structures rather than search arbitrary raw bytes.

Additional findings:

- The absence of `/ftyp` can be tolerated; Open logs that it is assuming ISO Media.
- Brand comparisons and diagnostics recognize several media brands.
- A lookup for `moov/mvex` and subsequent branches suggest fragmented MP4 handling.
- The movie-header checks require a valid `mvhd` object and payload, a nonzero identified timescale field, and a bounded following value inferred to represent duration.

## 5. Recovered opening workflow

```text
VLC core
    |
    v
Register MP4 demultiplexer callbacks
    |
    v
Open callback
    |
    v
Peek at the first 11 bytes and check the box type
    |
    v
Read initial boxes and build a box tree
    |
    v
Locate movie metadata
    |
    v
Validate required structures and continue initialization
```

This diagram summarizes observed early opening behavior. Video/audio decoding, synchronization, playback controls and the full demultiplexing loop were not investigated.

## 6. Evidence record

The following identifiers were reported by Codex from the local REA investigation.

| Evidence | Identifier |
| --- | --- |
| ELF identity, imports, dependencies | `ev_c8f9f15388696c8498d1041eb5435190370cc5c5d1874952a4e4f1a7544f740f` |
| Export inventory | `ev_03c3d09a502f1d11b9428900e9df83d52e9e9bbd88d6c2e70bd2b69fed67b53b` |
| Entry decompilation | `ev_cca2399afd4cf04ab49eebbedddbe734d30b8ce353175de1c3148739743ec41b` |
| Entry assembly and callbacks | `ev_1bac8313811133d503821b010acc4fb05134793b02c9c81fec7c346b8a7afbf6` |
| Entry address mapping | `ev_a183fa768be0e715b45f1b1c916e4a2b8883ba5493b96ba117273640a92be3f9` |
| Entry string bytes | `ev_45adf9a617a0c36f5978d7b0d9958ebe8ef768b4c75f3b57136ef4284a662a82` |
| Open pseudocode | `ev_f973f1fde2acf8604241a1c905e838b960141c90d7797a6855eeee5974802e75` |
| Open assembly | `ev_acb7bc6da13d04bb92b2d1c7f7beae9a77e2a40f173f835365f250bd4d05b4f0` |
| Box-reader pseudocode | `ev_75ca60373d242f05433524e8c32225aa71bbd5b73e104f0f40bbcb9da767efe1` |
| Box-lookup pseudocode | `ev_51fa4437ec2057944316f22d2ddff78b983c55e9fba5ae31f650140b718ed197` |

The initial and Open evidence bundles were reported as `svlc-day1-initial-evidence.json` and `svlc-day1-open-evidence.json`, respectively. An entry-function evidence bundle was also reported. These are local artifacts; this Markdown log does not include or independently verify their raw contents. Preserve them from temporary storage before cleanup, and review licensing and contents before publishing raw decompilation artifacts.

## 7. Day 1 conclusions and next steps

- [x] Install VLC and locate its MP4 demultiplexer.
- [x] Inspect the compiled library, dependencies and exported symbols.
- [x] Recover plugin registration and callback addresses.
- [x] Decompile the Open callback and two helpers.
- [x] Identify an initial file probe and early box-processing logic.
- [ ] Build a small, independently written MP4 box inspector based on these findings.
- [ ] Build a minimal media player using an existing playback/decoding library.
- [ ] Test the inspector and playback demo against representative MP4 files.

The investigation was static; no VLC source code was consulted, and no target code was executed for the analysis. The reported Ghidra sessions were closed. Player implementation remains future work.

**Day 1 outcome:** Successfully recovered and understood selected parts of VLC's MP4-opening logic from a compiled binary. This provides a concrete reverse-engineering result and a focused feature to independently implement in SVLC Media Player.
