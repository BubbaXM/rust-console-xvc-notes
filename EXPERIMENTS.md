# Experiment log

## November 28–29, 2026 · Xbox build 1.7.12.0

### 1. Try a direct Windows mount

Windows `Mount-DiskImage` was asked to attach the original XVC read-only. It returned `0xC03A0014`, indicating that Windows had no virtual disk provider for the specified file. The loader never received a game executable during this attempt.

### 2. Inspect the XVC metadata

Microsoft-signed PackageUtil `2610.410.23000.0` successfully ran `info`, `fileinfo`, and `chunkinfo`. Its file inventory contains 192 entries with zero unknown names. Chunk `1000` contains `Rust.exe`, `Data/Native/GameAssembly.dll`, and `Data/Native/Data/Metadata/global-metadata.dat`. PackageUtil separately reports 960 sub-file update entries.

[Package info](reports/1.7.12.0/rust-packageutil-info.txt) · [File inventory](reports/1.7.12.0/rust-fileinfo.json) · [Chunk inventory](reports/1.7.12.0/rust-chunkinfo.json)

### 3. Copy the embedded disk into a VHDX

The source contains a readable GPT partition table and NTFS file records. A 4,096-byte logical sector size preserved the original disk geometry. A second VHDX parser compared all 17,029,771,264 logical bytes against the embedded source disk. They matched byte for byte. The SHA-256 of that logical disk is `f46ec10fb690e711627428ad68122e3e8c9e060d210a5d076cff679dd5ff4959`. The outer VHDX file occupies 17,041,457,152 bytes.

An NTFS reader opened these entries from the converted image:

| Path | Logical file length | First two bytes |
| --- | ---: | --- |
| `Rust.exe` | 35,317,760 | `90 3F` |
| `Data/Native/GameAssembly.dll` | 77,206,528 | `AE 7A` |
| `MicrosoftGame.Config` | 1,397 | `3C 3F` (the XML opening characters) |

PackageUtil's installation sizes can differ from these logical file lengths. For example, it reports 35,319,808 bytes for the installed `Rust.exe`.

### 4. Try a read-only Windows VHDX mount

`Get-DiskImage` recognized the converted image, its full virtual size, and its 4 KB logical sectors. `Mount-DiskImage` returned `0x80070522` because the session lacked the required privilege. No drive letter was assigned. A separate 7-Zip test also failed to open the VHDX as an archive. Whether Windows Explorer can browse the disk after an elevated read-only attach remains an open question.

### 5. Hand the actual executable bytes to the Windows loader

A temporary copy of `Rust.exe` was read from the VHDX and verified byte for byte against its NTFS stream. Calling `CreateProcessW` on that copy returned Win32 error `216` before a process started. The first bytes were still `90 3F`; a readable Windows PE executable normally starts with `4D 5A` (`MZ`). This experiment exercised the encrypted bytes only. Compatibility of a decrypted build and online service behavior remain untested.
