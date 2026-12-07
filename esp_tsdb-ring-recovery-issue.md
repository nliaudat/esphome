# 2.4.4: a ring that has wrapped twice is treated as corrupt on the next open (please backport the 2.5.0 fix)

## Summary

In 2.4.4, `tsdb_header_is_sane()` bounds `total_records` by `2 * max_records`:

```c
// src/tsdb_core.c
if (h->max_records > 0 && h->total_records > h->max_records * 2) return false;
```

`total_records` is a lifetime counter: `tsdb_write()` increments it on every write, evictions
included, and derives the ring slot from it (`total_records % max_records`). A healthy database
therefore fails this check as soon as it has taken more than `2 * max_records` writes.

The 3.0.0-beta changelog describes this under **2.5.0** ("A ring that wrapped more than twice was
"corrupt" on the next open"), and the legacy reader in `v3.0.0-beta.3` bounds the ring cursors
instead. I could not find a 2.5.0 tag or registry release, and `main` (2.4.4, 373ae72) still has the
old check.

**Request:** could this fix be released for the 2.x on-disk format, as 2.4.5 or as 2.5.0?

## Impact

From reading the 2.4.4 source:

1. **Newer sidecar state is discarded.** `tsdb_open()` only adopts a sidecar that passes the same
   check. Once the sidecar is over the bound it is ignored (logged as "sidecar geometry mismatch"),
   and an older in-file header that is still within the bound is used instead.
2. **The header is reconstructed.** Once the in-file header is over the bound too, every such open
   goes through `tsdb_reconstruct_header()`.
3. **The next write lands in the wrong slot.** Reconstruction sets `total_records` to the number of
   records found. For a full ring that gives `total_records % max_records == 0`, so the next write
   goes to slot 0 wherever the oldest record is. This breaks the time order of the ring.
4. **Header state is lost.** `total_writes` and `total_evictions` are re-estimated, `max_records` is
   taken from the config (dropping a cap applied by the free-space guard), and fields that
   reconstruction does not restore, such as the overflow ones, stay zero.

How soon this happens depends on capacity and write rate. A device logging one record a minute with
a capacity of 10,000 records crosses the bound after about 14 days.

## Steps to reproduce

Derived from the source; I have not run them.

1. Create a database with `max_records = 100`.
2. Write 250 records with increasing timestamps.
3. `tsdb_close()`, then open the same file again.
4. Expected: the header is accepted and the next write replaces the oldest record.
5. From the code: the open logs "Header magic OK but field values insane", reconstructs the header,
   and the next write replaces slot 0, which is not the oldest record.

`host_test/test_wrap.c` writes 250 records into a ring of 100 and queries it without closing and
reopening first, so adding a close and reopen there should cover this.

## Suggested fix

As in the `v3.0.0-beta.3` legacy reader:

- In `tsdb_header_is_sane()`, drop the `total_records` bound and instead require
  `oldest_record_idx` and `newest_record_idx` to be below `max_records` when it is not zero.
- In `tsdb_reconstruct_header()`, for a full ring derive a slot-consistent counter:

```c
uint32_t next_slot = (newest_idx + 1) % header->max_records;
header->total_records = header->max_records + next_slot;
header->oldest_record_idx = next_slot;
```

## Why not move to 3.0

3.0 is still in beta and changes the on-disk format, with no downgrade path once a database has been
upgraded.
