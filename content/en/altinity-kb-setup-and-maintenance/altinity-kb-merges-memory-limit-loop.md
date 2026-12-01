---
title: "Merges that fail with MEMORY_LIMIT_EXCEEDED again and again"
linkTitle: "Merges failing on memory in a loop"
description: >
    Why a big ClickHouse® merge can fail on memory forever, how to stop the loop, and how to make merges of wide rows use less memory.
keywords:
  - MEMORY_LIMIT_EXCEEDED merge
  - vertical merge memory
  - index_granularity
---

A ClickHouse® merge that fails with `MEMORY_LIMIT_EXCEEDED` can run again and again for days, with high CPU and I/O while queries are almost idle. This page applies to `ReplicatedMergeTree` tables and was checked on 25.8.

## Symptoms

- CPU is high, but `system.processes` shows few queries.
- `system.merges` shows the same big merges again and again.
- `system.part_log` shows `MergeParts` rows with `error = 241` and `size_in_bytes = 0`.

Failed merges per day and table:

```sql
SELECT
    event_date,
    database,
    table,
    merge_algorithm,
    countIf(error = 0) AS ok,
    countIf(error != 0) AS failed,
    formatReadableSize(max(peak_memory_usage)) AS max_peak
FROM system.part_log
WHERE event_type = 'MergeParts' AND event_date >= today() - 7
GROUP BY event_date, database, table, merge_algorithm
HAVING failed > 0
ORDER BY event_date, failed DESC
```

Merge entries that keep failing in the replication queue (use this for alerting):

```sql
SELECT database, table, new_part_name, num_tries, num_postponed, last_exception
FROM system.replication_queue
WHERE type = 'MERGE_PARTS' AND num_tries > 10 AND last_exception LIKE '%MEMORY_LIMIT_EXCEEDED%'
```

## Why the merge repeats

- A replicated merge is a fixed entry in the replication log. It names its exact source parts, and every replica must run it as it is or fetch the result. ClickHouse does not replace it with a smaller merge.
- After a failure, the entry waits at most `max_postpone_time_for_failed_replicated_merges_ms` (60 s by default in 25.8) and runs again.
- `max_bytes_to_merge_at_max_space_in_pool` does not stop an entry that is already in the log. When at least `number_of_free_entries_in_pool_to_lower_max_size_of_merge` pool slots are free, ClickHouse runs a logged merge of any size ([source](https://github.com/ClickHouse/ClickHouse/blob/v25.8.16.34-lts/src/Storages/MergeTree/ReplicatedMergeTreeQueue.cpp)).
- The memory limit covers the whole server. When several big merges run at the same time, they push each other over the limit.

## Stop the loop

Let only one or two big merges run at a time. Set the threshold to the number of pool slots minus 1. The pool has `background_pool_size` × `background_merges_mutations_concurrency_ratio` slots, 16 × 2 = 32 by default:

```sql
ALTER TABLE db.table ON CLUSTER '{cluster}'
    MODIFY SETTING number_of_free_entries_in_pool_to_lower_max_size_of_merge = 31;
```

The setting applies when a merge starts. To cancel the merges that run now, run this on each replica:

```sql
SYSTEM STOP MERGES db.table;
SYSTEM START MERGES db.table;
```

The cancelled merges end with error 236 (`ABORTED`) in `system.part_log`. Merges that start in the same scheduling pass all go through, so you can still see 2–3 big merges right after `START MERGES`.

If one merge alone fits in memory, the entries finish one by one. After the backlog clears, remove the setting:

```sql
ALTER TABLE db.table ON CLUSTER '{cluster}'
    RESET SETTING number_of_free_entries_in_pool_to_lower_max_size_of_merge;
```

If a merge cannot fit in memory even alone, you must add memory for a short time or remove its source data.

{{% alert title="Warning" color="warning" %}}
`DROP PARTITION` deletes data on all replicas. Use it only when the data is not needed, for example when the partition is already older than the table TTL. Parts that a stuck merge holds are not removed by `ttl_only_drop_parts`, so expired partitions can stay on disk until the merge is gone.
{{% /alert %}}

## Why a merge needs so much memory

Merge memory depends on the size of one granule, not on the size of the result part. A merge reads one granule from each source part at a time: one column of it in a vertical merge, all columns in a horizontal merge.

Granules can be much larger than `index_granularity_bytes` (10 MB):

- At insert, adaptive granularity uses the average row size of the insert block. When most rows are small and a few are large, every granule gets up to `index_granularity` (8192) rows.
- The `ORDER BY` key can put the large rows next to each other, for example all spans of one service with big attributes. Then some granules hold 8192 large rows.
- Large granules can survive later merges. In the test below, they stayed when source parts did not overlap in key order, as with time-ordered data inside one service.

Test on 25.8.16: a table with a `Map` column, every 33rd row about 25 KB, and 6 parts of 300,000 rows. All merges were vertical.

| Table settings | First merge peak | Later merges peak |
|---|---|---|
| defaults | 1.49 GiB | 844 MiB |
| `merge_max_block_size_bytes = 1048576` | 1.49 GiB | 844 MiB |
| `merge_max_block_size = 1024` set at `CREATE` | 1.49 GiB | 120 MiB |
| `merge_max_block_size = 1024` set with `ALTER` | 1.49 GiB | 844 MiB |
| `index_granularity = 1024` | 397 MiB | 120 MiB |
| `index_granularity_bytes = 1048576` | 450 MiB | 132 MiB |

The result part was 13 MiB compressed in every case.

## Fix the table

Make granules smaller for tables with wide rows of very different sizes, for example OpenTelemetry tables with `Map` attributes:

- `index_granularity = 1024`, or `index_granularity_bytes = 1048576`. These limits apply at insert and at merge. Both settings are read-only after `CREATE`, so you must create a new table. With a TTL table, you can send new data to the new table and let the old table expire.
- `merge_max_block_size` helps only where rows of different source parts overlap in key order. It does not split granules of existing parts.
- `merge_max_block_size_bytes` did not reduce the memory of vertical merges in the test.

Smaller granules give more marks and a bigger primary index in memory. Measure query speed after the change. Also check the source of the large rows: a limit on attribute value length in the OpenTelemetry SDK or collector removes the problem at the source.

## Related resources

- [Aggressive merges](/altinity-kb-setup-and-maintenance/altinity-kb-aggressive_merges/)
- [Replication problems](/altinity-kb-setup-and-maintenance/altinity-kb-check-replication-ddl-queue/)
- [Merge performance and OPTIMIZE FINAL](/engines/mergetree-table-engine-family/merge-performance-final-optimize-by/)
- [MergeTree settings: `merge_max_block_size`](https://clickhouse.com/docs/operations/settings/merge-tree-settings#merge_max_block_size)
- [MergeTree data storage and granules](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree#mergetree-data-storage)
- [ClickHouse issue #135911: merge-storm control](https://github.com/ClickHouse/ClickHouse/issues/135911)
