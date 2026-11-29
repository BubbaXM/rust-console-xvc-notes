# Rust Console Edition XVC notes

An investigation into what Windows can read from the Xbox Series X|S retail package for Rust Console Edition. The first package examined is version `1.7.12.0`.

**First boot milestone.** Run the original game's startup code locally on Windows, reach its main menu, and verify that the menu responds to input. Version `1.7.12.0` is the first test case. For later releases, record the package version, runtime revision, and observed boot result separately so that each release's compatibility can be checked.

**Runtime check, November 29, 2026.** The Xbox listing offers Series X|S and cloud play. ScarlettX lists retail XVC decryption as unimplemented. XCL takes already-readable game files. I found no verified local Rust Console Edition menu boot using either runtime with a retail XVC as the input. [Xbox listing](https://play.xbox.com/products/9PJVJ4WF031H/rust-console-edition-xs) · [ScarlettX](https://github.com/Freminet/ScarlettX) · [XCL](https://github.com/xcl-dev/xcl)

**Current result.** The package exposes a directory listing with 192 files. The embedded disk was copied byte for byte into a VHDX, and an independent NTFS reader found `Rust.exe` and `Data/Native/GameAssembly.dll` inside it. Their contents remain encrypted. Windows recognized the VHDX. Mounting it in Explorer is still unverified.

[Browse the file tree](reports/1.7.12.0/rust-file-tree.txt) · [Read the experiment log](EXPERIMENTS.md)

## Package identification

| Field | Observed value |
| --- | --- |
| Package | `DoubleElevenLimited.RustGen-9_1.7.12.0_neutral__0hbmw099njyxm_xs.xvc` |
| XVC file size | 17,476,714,496 bytes |
| XVC SHA-256 | `aed29bf3df2c7ea01060989b193ef03998cca614dbdb0abde1fd830e89e7c7d0` |
| Package type | Scarlett Family Game Core |
| Build ID | `e2289996-ce1b-4e4f-8ebd-c3df99ea6691` |
| Game OS version reported by PackageUtil | `10.0.26100.1874` |

The [PackageUtil output](reports/1.7.12.0/rust-packageutil-info.txt) also records the identifier of the content key. The identifier is package metadata.

Microsoft says the Xbox service encrypts packages for retail distribution using Microsoft-managed keys. Its documented developer file-copy workflow requires a matching development package, the key blob generated for it, and an active Xbox development kit. I found no documented retail-console or account feature for exporting the distribution key or copying the decrypted game files during play. [Distribution encryption](https://learn.microsoft.com/en-us/gaming/gdk/docs/features/common/packaging/deployment/makepkg?view=gdk-2610#remarks) · [Development package requirements](https://learn.microsoft.com/en-us/gaming/gdk/docs/features/common/packaging/overviews/packaging-getting-started-for-console?view=gdk-2604)

## Evidence

| Report | What it contains |
| --- | --- |
| [File tree](reports/1.7.12.0/rust-file-tree.txt) | The 192 package paths arranged by directory |
| [File inventory](reports/1.7.12.0/rust-fileinfo.json) | PackageUtil's file names, installation sizes, and chunk assignments |
| [Chunk inventory](reports/1.7.12.0/rust-chunkinfo.json) | The two chunks present in this XVC and their sizes |
| [Readability results](reports/1.7.12.0/rust-readability.csv) | Format checks across all 192 paths, including three parsed XML files, five decoded PNGs, a parsed game configuration hive, and a catalog with a readable PE header and section table |
| [Catalog comparisons](reports/1.7.12.0/rust-catalog-matches.csv) | Per-file results of matching path text, path hashes, stored-file hashes, and 4 KiB page hashes against the Xbox code catalog |
| [Verified segment map](reports/1.7.12.0/segment-file-map.csv) | All 192 filenames, lengths, and block locations from the XVC's segment metadata, checked against the embedded NTFS volume |
| [Stored-file SHA-256 baseline](reports/1.7.12.0/stored-file-sha256.csv) | Fingerprints of the logical bytes stored for every file in build 1.7.12.0, verified against both the original XVC and the VHDX |

The XVC, VHDX, and game binaries stay outside this repository. The reports can be interpreted using [Microsoft's PackageUtil reference](https://learn.microsoft.com/en-us/xbox/gdk/docs/features/common/packaging/deployment/packageutil).
