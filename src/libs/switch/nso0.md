## [Switch](../../formats.md#nintendo-switch) > NSO0 Files

An `NSO0` file contains an executable.

The loader maps `NSO0` files at a random address using ASLR.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number (`NSO0`) |
| 0x4 | 4 | Version (always 0) |
| 0x8 | 4 | Padding (always 0) |
| 0xC | 4 | [Flags](#flags) |
| --- | --- | --- |
| 0x10 | 4 | Offset to `.text` segment in file (absolute) |
| 0x14 | 4 | Offset of `.text` segment in memory, relative to ASLR base |
| 0x18 | 4 | Size of `.text` segment in memory |
| 0x1C | 4 | Offset to null-terminated module name in file (absolute) |
| --- | --- | --- |
| 0x20 | 4 | Offset to `.rodata` segment in file (absolute) |
| 0x24 | 4 | Offset of `.rodata` segment in memory, relative to ASLR base |
| 0x28 | 4 | Size of `.rodata` segment in memory |
| 0x2C | 4 | Size of module name, including null terminator |
| --- | --- | --- |
| 0x30 | 4 | Offset to `.data` segment in file (absolute) |
| 0x34 | 4 | Offset of `.data` segment in memory, relative to ASLR base |
| 0x38 | 4 | Size of `.data` segment in memory |
| 0x3C | 4 | Size of `.bss` segment in memory |
| --- | --- | --- |
| 0x40 | 32 | Module id (random bytes / hash) |
| --- | --- | --- |
| 0x60 | 4 | Size of `.text` segment in file |
| 0x64 | 4 | Size of `.rodata` segment in file |
| 0x68 | 4 | Size of `.data` segment in file |
| --- | --- | --- |
| 0x6C | 28 | Padding (always 0) |
| --- | --- | --- |
| 0x88 | 4 | Offset to [embedded section](#embedded-section), relative to `.rodata` segment |
| 0x8C | 4 | Size of [embedded section](#embedded-section) |
| 0x90 | 4 | Offset to `.dynstr` section, relative to `.rodata` segment |
| 0x94 | 4 | Size of `.dynstr` section |
| 0x98 | 4 | Offset to `.dynsym` section, relative to `.rodata` segment |
| 0x9C | 4 | Size of `.dynsym` section |
| --- | --- | --- |
| 0xA0 | 32 | SHA-256 of decompressed `.text` segment |
| 0xC0 | 32 | SHA-256 of decompressed `.rodata` segment |
| 0xE0 | 32 | SHA-256 of decompressed `.data` segment |
| --- | --- | --- |
| 0x100 | | Null-terminated module name |
| | | `.text` segment data (optionally compressed) |
| | | `.rodata` segment data (optionally compressed) |
| | | `.data` segment data (optionally compressed) |

Notes:
* For games, the module name was empty before SDK version 17.x.x.
* The compressed `.text`, `.rodata` and `.data` segments do not need to be aligned to word boundary in the file (there is no padding between them).

## Flags
| Flag | Description |
| --- | --- |
| `0x1` | `.text` segment is compressed |
| `0x2` | `.rodata` segment is compressed |
| `0x4` | `.data` segment is compressed |
| `0x8` | `.text` hash is valid |
| `0x10` | `.rodata` hash is valid |
| `0x20` | `.data` hash is valid |
| `0x40` | Execute-only memory is enabled |
| `0x80` | ZBIC compression is used instead of LZ4 |

Zbic is a custom compression algorithm that is based on zlib. A C implementation of this algorithm can be found [here](https://github.com/hexkyz/zstd), and a Python package that wraps this implementation can be found [here](https://github.com/kinnay/zbic).

Compared to zlib, the zbic algorithm was likely optimized by Nintendo to provide strong compression for executable files, at the cost of being weaker on generic files.

## Embedded Section
This section contains an array of null-terminated SDK version strings.

Examples of SDK version strings include:
* `SDK MW+Nintendo+NintendoSDK_NVN-20_5_19-Release `
* `SDK MW+Nintendo+Pia-6_42_1-Release`
* `SDK MW+Microsoft+Havok_Animation-2019_1`
* `SDK MW+UnityTechnologies+Unity-2019_4_16_f1`

## References
* [https://switchbrew.org/wiki/NSO0](https://switchbrew.org/wiki/NSO0)
