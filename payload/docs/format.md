# Format notes

Header (24 bytes, big endian): `CrAU`, major version u64 (2), manifest size u64, metadata signature size u32. Then the manifest (protobuf `DeltaArchiveManifest`), the metadata signature, and the blob. `data_offset` of every operation counts from the start of the blob (header + manifest + signature).

Manifest fields read: `block_size` (3), `signatures_offset/size` (4, 5), `minor_version` (12), `partitions` (13), `max_timestamp` (14), `dynamic_partition_metadata` (15), `partial_update` (16), `security_patch_level` (18). Partition: `partition_name` (1), `filesystem_type` (4), `old_partition_info` (6), `new_partition_info` (7, size and sha256), `operations` (8), `version` (17). Operation: `type` (1), `data_offset` (2), `data_length` (3), `src_extents` (4), `dst_extents` (6), `data_sha256_hash` (8), `src_sha256_hash` (9). Unknown fields are skipped.

Operation types: REPLACE 0, REPLACE_BZ 1, MOVE 2, BSDIFF 3, SOURCE_COPY 4, SOURCE_BSDIFF 5, ZERO 6, DISCARD 7, REPLACE_XZ 8, PUFFDIFF 9, BROTLI_BSDIFF 10, ZUCCHINI 11, LZ4DIFF_BSDIFF 12, LZ4DIFF_PUFFDIFF 13, REPLACE_ZSTD 14. Executed here: 0, 1, 4 (with a source), 6, 7, 8.

Output of an operation is written over its `dst_extents` in order; shorter output is zero padded, longer output is an error. ZERO and DISCARD leave zeros (the image is created zero-filled).

An OTA `.zip` holds `payload.bin` stored (method 0); the reader finds it through the central directory (ZIP64 too) and reads in place. A deflated entry raises `ValueError`.