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

### 6. Check which files have readable contents

On November 29, a read-only NTFS pass opened all 192 paths in the PackageUtil inventory. Three complete XML documents parsed and five PNGs decoded to pixels. The remaining entries comprise 142 failed format or text checks and 42 files opened without a content-format test. A failed check establishes only that the bytes did not pass that specific test.

| Readable files | What we verified |
| --- | --- |
| `MicrosoftGame.Config` and `appxmanifest.xml` | Both identify package version `1.7.12.0` and name `Rust.exe` as the executable. The game config gives its target device family as `Scarlett`. |
| `layout_515d428f-bbfb-4336-b045-f18b27c7535f_xs.xml` | The XML has one `Chunk` element and 25 `FileGroup` elements. These are counts within this document. PackageUtil's chunk inventory covers the container. |
| `SplashScreenImage.png`, `default480x480.png`, `Square150x150Logo.png`, `Square44x44Logo.png`, `StoreLogo.png` | Pillow loaded each image. Dimensions in the same order are 1920×1080, 480×480, 150×150, 44×44, and 100×100. |

None of the 34 EXE/DLL streams passed the PE header check. The Unity metadata file lacked its expected opening signature, and neither of the two Unity JSON files parsed. All five default settings files under `Data/StreamingAssets/cfg/` failed the text check. This pass recovered no game code or settings values for a rebuild.

The CSV records the logical file length and the test applied to each stream. Header tests used at most the first 128 KiB. Text checks required printable UTF-8 or BOM-marked UTF-16, allowing tabs and line breaks. The three files larger than the text sampling limit are marked `text prefix`. PNG successes required a full pixel decode. [Per-file results](reports/1.7.12.0/rust-readability.csv)

### 7. Inspect the compiled configuration, package catalog, and Unity assets

An offline registry parser traversed all eight keys in `microsoft_gameconfig.bin`, counting the root. The executable entry names `Rust.exe` and specifies `Scarlett`, matching the XML game config. The `PersistentLocalStorage` key sets `SizeMB` to `1024`. That value describes the storage requested by the build. Actual usage and saved files on a console were outside this test.

`Catalog000.bin` has a readable x64 PE header and section table. The header reports zero bytes of code and an entry-point address of zero. Its one section has 675,840 raw bytes and read-only flags. The catalog payload's internal format remains unidentified. [Microsoft PE format reference](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)

UnityPy 1.25.4 tested full-length, seekable streams from the read-only VHDX. All 14 candidate bundles and seven candidate serialized asset files returned its generic `ResourceFile` classification. This included `content.bundle`, `maps.bundle`, and `level0`. The detector recognized no bundle or serialized asset header in those streams. Separately, `libDTLS.so` lacked the ELF signature. These checks do not determine why a header is absent. [UnityPy format detector](https://github.com/K0lb3/UnityPy/blob/master/UnityPy/helpers/ImportHelper.py)

Across both passes, ten files passed their respective tests, 164 failed, and 18 still lack a format-specific test. A successful catalog header check establishes its outer structure only. The 18 remaining files comprise ten library resource files, four Unity resource streams, and four input recordings. [Updated per-file results](reports/1.7.12.0/rust-readability.csv)

### 8. Compare the catalog against all 192 file paths

No catalog entry could be assigned to a named file. The scan covered all 679,936 bytes of `Catalog000.bin` and read 17,025,278,939 logical bytes across all 192 listed NTFS streams, including the catalog itself. The catalog's SHA-256 is `0a120d73f8d28292c1e44ea5536a874b57d5f66d6c027f49f172093efff9c3a4`. Its PE subsystem is 17, which Microsoft names `IMAGE_SUBSYSTEM_XBOX_CODE_CATALOG`. [Microsoft SDK subsystem definitions](https://github.com/microsoft/win32metadata/blob/main/generation/WinSDK/RecompiledIdlHeaders/um/winnt.h)

| Comparison | Search scope | Paths with a match |
| --- | --- | ---: |
| Literal paths and filenames | Case-insensitive UTF-8, UTF-16LE, and UTF-16BE. Tested both slash styles and paths with and without a leading separator. | 0 |
| Hashes of paths and filenames | Raw MD5, SHA-1, and SHA-256 digests of those forms, including original, lower, and upper case, with and without a null terminator. Searched the whole catalog at any offset. | 0 |
| Whole-file hashes | Raw SHA-1 and SHA-256 of every stream as stored in the image. Searched the whole catalog at any offset. | 0 |
| File-page hashes | SHA-256 of all 4,156,668 file-relative 4 KiB pages, compared to every aligned 32-byte slot in the catalog's PE section. Short final pages were tested both at their true length and zero-padded to 4 KiB. | 0 |

The unnamed PE section contains 21,120 aligned 32-byte slots, of which 20,831 contain at least one nonzero byte. The split into slots was a search assumption. The catalog's record semantics remain unresolved. For encrypted streams such as `Rust.exe`, the content tests covered only the bytes available in the image. A catalog computed from plaintext or a loaded executable would require a different comparison. [Results for every path](reports/1.7.12.0/rust-catalog-matches.csv)

#### Does the catalog hash the readable executable?

Microsoft documents that Xbox Code Integrity scans and signs the input binaries and updates their PE headers before MakePkg writes them into the package. This supports the hypothesis that a catalog entry could depend on executable bytes available during packaging. The guide leaves the byte ranges, hash calculation, and record layout unspecified. [Microsoft GDK binary signing](https://learn.microsoft.com/en-us/gaming/gdk/docs/features/common/packaging/title-packaging-streaming-install-testing?view=gdk-2510#binary-signing)

For `Rust.exe` specifically, the whole-file digests and all 8,623 page digests from the stored stream produced zero matches under the comparisons above. Those results cannot distinguish a digest of selected plaintext bytes from another untested calculation. A build-time record from Double Eleven that identifies the input and catalog entry, or a reproducible match using the exact packaged plaintext and a known hashing rule, would settle that question for build `1.7.12.0`.

### 9. Look for a publisher reference for the executable

On November 29, 2026, searches of Double Eleven’s public release notes, indexed support pages, and GitHub code search turned up no publisher-issued executable digest or build record for Xbox Series X|S package `1.7.12.0`. The search used the package identity `DoubleElevenLimited.RustGen-9`, build ID `e2289996-ce1b-4e4f-8ebd-c3df99ea6691`, content ID `515d428f-bbfb-4336-b045-f18b27c7535f`, and terms including `Rust.exe` and `SHA-256`. These identifiers are recorded in the [local package report](reports/1.7.12.0/rust-packageutil-info.txt).

Double Eleven’s public Patch Notes 1.7 describe gameplay changes and omit the four-part Xbox package version, executable checksum, and catalog records. The patch label alone cannot establish a match to this build. The search produced no independent digest to test against `Catalog000.bin`. [Publisher’s patch notes](https://rust.double11.com/news/patch-notes-17) · [Publisher’s support guidance](https://rustconsolesupport.zendesk.com/hc/en-us/articles/40765588506525-Where-can-I-find-a-list-of-known-issues-and-workarounds)

### Follow-up options for an independent comparison

For the retail title, the most direct reference would be a publisher-supplied Xbox Code Integrity record for `Rust.exe` from the build ID above, identifying the digest algorithm and the bytes covered.

For a controlled test of the packaging process, Microsoft publishes a sample with a Series X|S package script. A builder can retain the sample's executable and resulting XVC for comparison. On this workstation the project tools directory contains `PackageUtil.exe`. The command path and standard GDK locations checked on November 29 yielded no `MakePkg.exe` or `xcihash.exe`. The sample has separate desktop and console targets, and Microsoft supplies the Xbox console extensions to licensed partners. A result from the sample would apply directly to that test package. Linking a particular Rust entry would still require evidence for the retail build. [Microsoft’s packaging sample](https://learn.microsoft.com/en-us/samples/microsoft/xbox-gdk-samples/simplemultiexepackage/) · [Microsoft’s GDK console requirements](https://github.com/microsoft/GDK#note-for-xbox-console-developers)

### 10. Use installed Microsoft runtimes as independent references

The package lists ten distinct Visual C++ runtime DLL names across 18 paths. Among the 39 distinct x64 DLLs with those names checked in System32, the registered VCLibs 14 packages, and the installed Visual Studio desktop and OneCore redistributables, one set matched all ten package filenames and logical byte lengths. Each matching reference came from the OneCore x64 redistributable and had file version `14.44.35211.0`. Windows SDK SignTool verified all ten local signatures. This makes that release a candidate for the game's runtime dependency. It does not establish the version embedded in the encrypted streams.

No whole-file SHA-256 from any of the 39 binaries occurred in the catalog. We also tested 2,911 distinct SHA-256 digests from 4 KiB pages of the raw reference files and executable sections arranged at their PE virtual addresses, including final partial pages at their original lengths and zero-padded. None matched an aligned 32-byte slot in the catalog section. Finally, none of the ten size-matched references' Authenticode SHA-256 digests reported by SignTool appeared anywhere in the catalog. These measurements supply readable reference binaries for further comparisons. They identify no catalog record for `Rust.exe`. [Digests and signature results for the ten reference DLLs](reports/1.7.12.0/runtime-reference-digests.csv)

### 11. Look for a public Xbox test executable and catalog from the same build

On November 29, 2026, the complete default-branch tree of Microsoft's Xbox GDK samples (`b1e77b6ac10f95b07296025fda171ca2ddc42dbe`) had 7,308 files. I also checked the ZIP member lists for all 150 archives attached to the public MicrosoftDocs-Samples release. None listed an XVC, XVD, or numbered `Catalog*.bin`. The two executable names that did appear belonged to AMD FidelityFX tools. The default-branch trees and published release asset lists for Microsoft's Xbox Godot Sample and NetRumble repositories also yielded no pair. This search establishes what those repositories and archives contain. [GDK samples](https://github.com/microsoft/Xbox-GDK-Samples) · [Public sample archives](https://github.com/microsoft/Xbox-GDK-Samples/releases/tag/MicrosoftDocs-Samples)

### 12. Map the package metadata records to actual file locations

PackageUtil lists six user-data entries separate from the 192 game files. I read those entries directly from the original XVC, verifying the six names against PackageUtil and the consecutive offsets and lengths against the data. `Summary.json` describes package features and gives GDK version `10.0.26100.1874`. `Metadata.json` contains the empty object `{}`. Neither supplies an executable digest.

`SegmentMetadata.bin` is 21,128 bytes (SHA-256 `e209146274c93ae7e519599f94932885d82337fd1fa3c17f3d9bbf5cce0294be`). After its 100-byte header are 192 fixed-size 16-byte file records, a 17,188-byte UTF-16LE name table, and 192 four-byte starting block numbers. These areas account for the entire file. All 192 names and logical lengths matched the prior NTFS inventory in order. Every starting block and extent matched the NTFS allocation runs after accounting for the partition start. I also compared the first and last 64 bytes (or the whole file if shorter) of every stream against direct virtual-disk reads at the mapped offsets.

For `Rust.exe`, the metadata gives virtual-disk block 2,148 (4 KiB units), byte offset 8,798,208, logical size 35,317,760 bytes, and an extent of 8,623 blocks. Each offset in the CSV is measured from the beginning of the embedded virtual disk. The per-file records describe locations and sizes. They supply no per-file digest or link to a particular `Catalog000.bin` slot. [Verified segment map for all 192 files](reports/1.7.12.0/segment-file-map.csv)

### 13. Fingerprint the stored files for a future build comparison

I read each file's logical length from its mapped location in the original XVC, compared every byte with the corresponding VHDX NTFS stream, and computed SHA-256 over that length. The baseline covers 192 paths and 17,025,278,939 bytes. All 192 comparisons agreed. There were 191 distinct digests. A direct comparison confirmed that `Data/StreamingAssets/cfg/ai/scientist.cargoship.turret` and `Data/StreamingAssets/cfg/ai/scientist.ch47.gunner` contain the same 84 stored bytes at separate disk locations. [Per-file baseline](reports/1.7.12.0/stored-file-sha256.csv)

The stored `Rust.exe` SHA-256 is `74a2fcd12bd0d56aa87f60cb02dfe23e1121c919c820b40fad5b024061260260`. The corresponding digest for `Data/Native/GameAssembly.dll` is `24af2005768b3f4bb9fc60a9db6e578956ae19dc946319073d526471d3d323df`. Both describe the encrypted bytes present in this image.

A filename search in Downloads and the Codex workspace located one matching RustGen-9 XVC, its derived VHDX, and three byte-identical copies of the existing file inventory. A cross-version comparison is pending another build. On a future pair, compare paths, logical lengths, and stored SHA-256. A difference at equal length establishes that the stored bytes differ. Changes in encryption can also cause that result.

As an optional control, I invoked PackageUtil's built-in comparison on the same XVC twice. It exited with code 3 because it could not load `xpfapi.dll` or a dependency. The verified per-file baseline was generated independently of that command.

### 14. Export the readable files and check for project inputs

The local export contains three XML files, five decoded-and-verified PNGs, and the two outer package JSON files, preserving all ten files byte for byte. Each file was checked against its previously recorded digest and parsed or decoded before export. Together they occupy 1,266,948 bytes. The export is outside this repository.

Across the 192 named game files, there were zero paths under a root `Assets/` or `ProjectSettings/` directory, no Unity package manifest or lockfile at its standard path, and no filenames with the C#, C/C++, Visual Studio project, PDB, Unity scene, assembly-definition, or Unity asset-metadata extensions tested. This checks the visible inventory only. The inventory names `Rust.exe`, `GameAssembly.dll`, and `global-metadata.dat`, but none passed its earlier format check. The package cannot currently be used as a buildable Unity project. [File inventory](reports/1.7.12.0/rust-fileinfo.json) · [Format results](reports/1.7.12.0/rust-readability.csv)

### 15. Search for any Xbox build that reaches the menu on Windows

On 2026-11-29 I checked the Xbox One and Series releases, including the pre-order beta and Public Test Branch. I found no public release with a verifiably readable Xbox executable and matching game data. Double Eleven says the test branch replaced the pre-order beta in Xbox libraries and describes the test branch as a separate store or library download. [Original beta announcement](https://rust.double11.com/news/public-test-branch-is-almost-here) · [Current test branch FAQ](https://rustconsolesupport.zendesk.com/hc/en-us/articles/6084587492637-What-is-the-Public-Test-Branch-PTB-and-how-do-I-access-it)

I also looked for independent evidence of the genuine interactive menu running locally on Windows. A title search for Rust in the WinDurango compatibility tracker and an exact-title search for Rust Console Edition in XCL's issues returned zero matches. No build or local boot was verified. [WinDurango compatibility tracker](https://github.com/WinDurango/WinDurango-game-compatibility/issues) · [XCL issues](https://github.com/xcl-dev/xcl/issues)

### 16. Check for public references to the encryption key ID

PackageUtil reports `9cf8821e-d517-a03c-4577-2ef0f053a34a` as the encryption key ID for `1.7.12.0`. This field identifies the key the package references. It can be compared with the same field from another version. The ID alone cannot decrypt the package. [PackageUtil report, line 11](reports/1.7.12.0/rust-packageutil-info.txt#L11)

On 2026-11-29 I searched the web with and without the hyphens and searched GitHub code and issues for the full ID. The only exact occurrence I verified was this repository's published PackageUtil report. GitHub issue search returned one unrelated pull request. Its commit hash begins with `9cf8821eda`, while the ID without hyphens begins with `9cf8821ed5`. The search yielded no independent record linking the ID to another build or to the key itself. [Unrelated commit](https://github.com/archiveSmith/hack-hour-17/commit/9cf8821eda81d8bf7be810662d8fddc9178e1048)
