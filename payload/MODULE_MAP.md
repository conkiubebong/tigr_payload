# Module map

## Capabilities

Distribution `tigr_payload` exposes `import payload`.

| Capability | Public API | Verified targets |
| --- | --- | --- |
| Parse header and manifest | `payload_parse`, `payload_parse_header`, `payload_parse_manifest`, `payload_find`, `payload_summary`, `Payload`, `PartitionUpdate`, `InstallOp`, `Extent` | windows-x64 |
| Protobuf reader | `PbReader` (varint, length-delimited, skip) | windows-x64 |
| Run operations in memory | `payload_partition_image`, `payload_apply_op`, `op_output`, `op_name`, `op_supported` | windows-x64 |
| Decompressors | `payload.bzip2.bzip2_decompress`, `payload.lzma.xz_decompress`, `payload.lzma.lzma2_decompress` | windows-x64 |
| SHA-256 | `payload.sha256`: `Sha256`, `sha256_bytes`, `sha256_hex` | windows-x64 |
| Files and OTA zips | `payload.files`: `payload_info`, `payload_info_text`, `payload_open`, `payload_extract`, `payload_extract_partition`, `zip_find_entry` | windows-x64 |

Public import: `payload`; install with `daomai install tigr_payload`.
Direct dependencies: none for `payload` and its in-memory submodules; `payload.files` needs `tigr_fs` and `tigr_win32`.

## Scope

Full OTA: REPLACE, REPLACE_BZ, REPLACE_XZ, ZERO, DISCARD. Incremental: SOURCE_COPY only, with a source image. Everything else (REPLACE_ZSTD, ZUCCHINI, PUFFDIFF, BROTLI_BSDIFF, SOURCE_BSDIFF, BSDIFF, MOVE, LZ4DIFF_*) raises `ValueError` naming the operation. Not done: payload and metadata signature verification, `payload_properties.txt`, writing payloads, the "randomised" bzip2 mode, xz filters other than LZMA2 (no BCJ/delta), xz SHA-256 and CRC checks other than CRC32/CRC64 (skipped).

## Source ownership

Written from the format descriptions. No upstream source is copied.

## Upstream references

- AOSP `update_engine/update_metadata.proto`, bzip2 and xz format specifications: see `LICENSE-UPSTREAM`.