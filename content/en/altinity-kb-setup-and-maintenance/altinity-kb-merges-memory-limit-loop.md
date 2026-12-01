---
title: "Repeated MEMORY_LIMIT_EXCEEDED during replicated merges"
linkTitle: "Repeated merge memory failures"
description: >
    Diagnose repeated merge memory failures in ClickHouse® and reduce memory pressure during replicated merges.
keywords:
  - MEMORY_LIMIT_EXCEEDED merge
  - vertical merge memory
  - index_granularity
---

A ClickHouse® `ReplicatedMergeTree` merge can repeatedly fail with `MEMORY_LIMIT_EXCEEDED`, consuming CPU and I/O even when query load is low. This article was checked on 25.8.16.34.

## Diagnose the problem

Look for recurring large merges in `system.merges` and `MergeParts` events with `error = 241` in `system.part_log`. Run the following queries on each affected replica.

Daily merge outcomes (includes failures other than code 241 and the peak across all recorded merges):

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

Find queued merge entries with many attempts and a memory-limit exception:

```sql
SELECT database, table, new_part_name, num_tries, num_postponed, last_exception
FROM system.replication_queue
WHERE type = 'MERGE_PARTS' AND num_tries > 10 AND last_exception LIKE '%MEMORY_LIMIT_EXCEEDED%'
```

Check whether the same entries remain queued, their attempt counts increase, and code 241 continues to appear in the part log.

## Why merges retry

Replicated merge entries specify their source parts. A failed merge is retried rather than automatically replaced with smaller merges. In 25.8, the retry backoff is capped by `max_postpone_time_for_failed_replicated_merges_ms` (60 seconds by default); actual scheduling can take longer.

Reducing `max_bytes_to_merge_at_max_space_in_pool` alone may not stop an already queued merge: when the scheduler permits the maximum merge size, it can bypass the size restriction for logged merges ([source](https://github.com/ClickHouse/ClickHouse/blob/v25.8.16.34-lts/src/Storages/MergeTree/ReplicatedMergeTreeQueue.cpp#L1675-L1718)).

## Reduce memory pressure

Check the memory-limit exception and available server memory. Concurrent merges can compete for memory with each other and with queries.

Increasing `number_of_free_entries_in_pool_to_lower_max_size_of_merge` makes the scheduler lower the eligible merge size earlier as the shared merge/mutation pool fills. This is not a concurrency limit: eligibility also depends on the configured minimum and maximum merge sizes ([source](https://github.com/ClickHouse/ClickHouse/blob/v25.8.16.34-lts/src/Storages/MergeTree/Compaction/CompactionStatistics.cpp#L92-L133)).

The following temporary setting was used on a 25.8.16 deployment with 32 pool slots. Check your actual `background_pool_size` and `background_merges_mutations_concurrency_ratio`, and record the original table setting before changing it.

```sql
ALTER TABLE db.table ON CLUSTER '{cluster}'
    MODIFY SETTING number_of_free_entries_in_pool_to_lower_max_size_of_merge = 31;
```

On each affected replica, stop merges:

```sql
SYSTEM STOP MERGES db.table;
```

Wait for the running merges to disappear from `system.merges` before restarting them:

```sql
SYSTEM START MERGES db.table;
```

Cancelled merges can log error 236 (`ABORTED`). Several large merges may still run concurrently. Monitor memory, queued merge attempts and active part counts; stopping or restricting merges for too long can cause insert failures. Restore the original setting after recovery (use `RESET SETTING` only if no table-specific value was configured before).

If a single merge still exceeds available memory, increase memory headroom or consider whether a healthy replica can complete the merge and provide the resulting part for fetching.

{{% alert title="Warning" color="warning" %}}
As a last resort, `DROP PARTITION` deletes data across replicas. Use it only after confirming that all data in the partition is disposable and that retention and backup requirements are satisfied. Partition age alone does not prove that every row has expired.
{{% /alert %}}

## Reduce merge memory for wide rows

Granules may contain much more data than expected when row sizes vary widely and sorting groups large rows together. Vertical merges can still require substantial memory when reading wide non-key columns such as `Map` attributes. Compressed part size alone is not a reliable memory estimate.

For new tables with this workload, test `index_granularity = 1024` or `index_granularity_bytes = 1048576`. In the author's 25.8.16.34 vertical-merge test, these settings reduced the first merge peak from 1.49 GiB to 397 MiB and 450 MiB, respectively. Both settings are [read-only after table creation in 25.8](https://github.com/ClickHouse/ClickHouse/blob/v25.8.16.34-lts/src/Storages/MergeTree/MergeTreeSettings.cpp#L2479-L2487), so create a new table and migrate data as needed.

Reducing `merge_max_block_size` helped subsequent merges in the test when set at creation, but did not reduce peak memory after an `ALTER` on the existing table. Reducing `merge_max_block_size_bytes` alone did not help in this test.

Smaller granules increase the number of marks and primary index entries. Benchmark query performance and consider limiting oversized attributes at ingestion.

## Related resources

- [Aggressive merges](/altinity-kb-setup-and-maintenance/altinity-kb-aggressive_merges/)
- [Replication problems](/altinity-kb-setup-and-maintenance/altinity-kb-check-replication-ddl-queue/)
- [Merge performance and OPTIMIZE FINAL](/engines/mergetree-table-engine-family/merge-performance-final-optimize-by/)
- [MergeTree settings](https://clickhouse.com/docs/operations/settings/merge-tree-settings)
- [MergeTree data storage and granules](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree#mergetree-data-storage)
- [ClickHouse issue #135911: merge-storm control](https://github.com/ClickHouse/ClickHouse/issues/135911)
