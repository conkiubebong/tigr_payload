# tigr_payload

Android OTA `payload.bin` (update_engine, CrAU major version 2) reader and partition extractor in pure Tigr, with its own protobuf reader, bzip2, LZMA2/xz and SHA-256. Also reads the payload straight out of an OTA `.zip` (stored entry, ZIP64 ok) without unpacking it.

See [the documentation](payload/docs/README.md).

## Install

```sh
daomai install tigr_payload
daomai install tigr_fs          # only for payload.files
daomai install tigr_win32       # needed by tigr_fs on Windows
```

DaoMai 0.2.x does not install dependencies, hence the extra lines. The in-memory API needs none of them.

## Import

```python
import payload
from payload.files import payload_info, payload_extract
```

## Quick start

```python
from payload.files import payload_info, payload_extract

info = payload_info("ota.zip")                 # partitions, sizes, hashes, operation counts
for u in info.partitions:
    print(u.name, u.new_size, len(u.ops))

def show(name: str, done: int, total: int) -> bool:
    return True                                # False cancels

payload_extract("ota.zip", "out", ["boot"], show)   # writes out\boot.img
```

## Capabilities

- Header and manifest parsing: partitions, operations, extents, hashes, dynamic partition groups.
- Operations REPLACE, REPLACE_BZ, REPLACE_XZ, ZERO, DISCARD, and SOURCE_COPY with a source image; every operation's data hash and the final partition hash are checked.
- Streaming by `read_range` / `write_range`: an operation at a time is in memory.
- Other operation types (zstd, zucchini, puffdiff, bsdiff, ...) raise `ValueError` naming the operation. Signatures are not verified.