# payload

Read Android OTA `payload.bin` files (update_engine, major version 2) and extract the partition images. Data are `list[int]` byte values.

## Contents

- [Quick start](quick-start.md)
- [Format notes](format.md)

## API

| Function | What it does |
| --- | --- |
| `payload_parse(data) -> Payload` | header and manifest of a payload in memory; `ValueError` when bad |
| `payload_partition_image(p, data, name, source=[], verify=True)` | raw image of a partition from an in-memory payload |
| `payload_summary(p) -> str` | one line per partition: name, size, operation count, sha256 |
| `op_output(op, data, block_size, verify)` | bytes written by a REPLACE / REPLACE_BZ / REPLACE_XZ operation |
| `PbReader` | protobuf reader: `next()`, `varint()`, `bytes_()`, `text()`, `skip()`, and `pb_sub(r)` for a nested message |
| `payload.bzip2.bzip2_decompress(data)` | bzip2 (CRC checked) |
| `payload.lzma.xz_decompress(data)` / `lzma2_decompress` | .xz (LZMA2, CRC32/CRC64 checked) |
| `payload.sha256.Sha256`, `sha256_bytes`, `sha256_hex` | SHA-256 |
| `payload.files.payload_info(path) -> Payload` | open `payload.bin` or an OTA `.zip` and parse the manifest |
| `payload.files.payload_extract(path, outdir, names, progress, verify, source_dir)` | write `outdir\<name>.img`; returns the number written |

`progress(name, done_bytes, total_bytes) -> bool`: return `False` to cancel (the partial image is deleted).