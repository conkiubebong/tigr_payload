# Quick start

In memory (no dependencies):

```python
from payload import payload_parse, payload_partition_image, payload_summary

p = payload_parse(data)                 # data: the whole payload.bin
print(payload_summary(p))
boot = payload_partition_image(p, data, "boot")   # raw image, hashes checked
```

On disk (Windows; needs `tigr_fs` and `tigr_win32`), for a `payload.bin` or an OTA zip that stores it:

```python
from payload.files import payload_info, payload_extract

def show(name: str, done: int, total: int) -> bool:
    print(name + " " + str(done * 100 // total) + "%")
    return True                          # False cancels

info = payload_info("ota.zip")
for u in info.partitions:
    print(u.name, len(u.ops))
payload_extract("ota.zip", "out", ["boot", "vendor_boot"], show)   # out\boot.img ...
```

Operations are read, decoded and written one at a time with `read_range` / `write_range`, so a multi-gigabyte payload never sits in memory. Pass `verify=False` to skip the SHA-256 checks (they dominate the run time on a big image). An incremental payload needs `source_dir` with the old `<name>.img` files and only SOURCE_COPY works.