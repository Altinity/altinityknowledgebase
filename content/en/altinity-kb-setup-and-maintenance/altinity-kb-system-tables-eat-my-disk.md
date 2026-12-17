---
title: "System tables ate my disk"
linkTitle: "Regulating the size of System tables"
description: >
    When the ClickHouse® SYSTEM database gets out of hand
keywords: 
  - clickhouse system tables
---
> **Note 1:** System database stores virtual tables (**parts**, **tables,** **columns, etc.**) and \***_log** tables.
>
> Virtual tables do not persist on disk. They reflect ClickHouse® memory (c++ structures). They cannot be changed or removed.
>
> Log tables are named with postfix \***_log** and have the [MergeTree engine](/engines/mergetree-table-engine-family/). ClickHouse does not use information stored in these tables, this data is for you only.
>
> You can drop / rename / truncate \***_log** tables at any time. ClickHouse will recreate them in about 7 seconds (flush period).

> **Note 2:** Log tables with numeric postfixes (`query_log_0`, `query_log_1`, `trace_log_2` ...) are results of [ClickHouse upgrades](https://altinity.com/clickhouse-upgrade-overview/) or of changes to the table definition in the config (engine, TTL, ORDER BY). When ClickHouse starts and finds that an existing system log table differs from the definition it builds from the config, it renames the old table to the first free postfix and creates a new table. The server log has the debug-level line `Existing table ... for system log has obsolete or different structure. Renaming it to query_log_0`. ClickHouse never drops the renamed tables. You can drop such tables if you don't need such historic data. Since 26.10, `system.all_query_log`, `system.all_text_log`, etc. are created by default. They read the current and the renamed tables together and store no data.
>
> If you export system logs to an external target, note that a materialized view keeps following the **renamed** table after such an upgrade, so the export stops silently. See [Export query and session logs](/altinity-kb-setup-and-maintenance/altinity-kb-export-system-logs/).

Find which tables use the space:

```sql
SELECT table, formatReadableSize(sum(bytes_on_disk)) AS size, sum(rows) AS rows
FROM system.parts
WHERE database = 'system' AND active
GROUP BY table
ORDER BY sum(bytes_on_disk) DESC;
```

## You can disable all / any of them

Do not create log tables at all (a restart is needed for these changes to take effect).

```markup
$ cat /etc/clickhouse-server/config.d/z_log_disable.xml
<?xml version="1.0"?>
<clickhouse>
    <asynchronous_metric_log remove="1"/>
    <asynchronous_insert_log remove="1"/>
    <backup_log remove="1"/>
    <blob_storage_log remove="1"/>
    <error_log remove="1"/>
    <metric_log remove="1"/>
    <query_metric_log remove="1"/>
    <query_thread_log remove="1" />  
    <query_log remove="1" />
    <query_views_log remove="1" />
    <part_log remove="1"/>
    <session_log remove="1"/>
    <text_log remove="1" />
    <trace_log remove="1"/>
    <crash_log remove="1"/>
    <opentelemetry_span_log remove="1"/>
    <zookeeper_log remove="1"/>
    <processors_profile_log remove="1"/>
    <latency_log remove="1"/>
    <background_schedule_pool_log remove="1"/>
    <aggregated_zookeeper_log remove="1"/>
    <zookeeper_connection_log remove="1"/>
    <s3queue_log remove="1"/>
    <iceberg_metadata_log remove="1"/>
    <delta_lake_metadata_log remove="1"/>
    <instrumentation_trace_log remove="1"/>
</clickhouse>
```

Hint: `z_log_disable.xml` is named with **z_** in the beginning, it means this config will be applied the last and will override all other config files with these sections (config are applied in alphabetical order).

**We do not recommend removing `query_log` as it has very useful information for debugging, and logging can be easily turned off without a restart through user profiles:**

```markup
$ cat /etc/clickhouse-server/users.d/z_log_queries.xml
<clickhouse>
    <profiles>
        <default>
            <log_queries>0</log_queries> <!-- normally it's better to keep it turned on! -->
        </default>
    </profiles>
</clickhouse>
```

You can also configure these settings to reduce the amount of data in the `system.query_log` table:

```markup
name                              | value       | description                                                                                                                                                       
----------------------------------+-------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------
log_queries_min_type              | QUERY_START | Minimal type in query_log to log, possible values (from low to high): QUERY_START, QUERY_FINISH, EXCEPTION_BEFORE_START, EXCEPTION_WHILE_PROCESSING.
log_queries_min_query_duration_ms | 0           | Minimal time for the query to run, to get to the query_log/query_thread_log.
log_queries_cut_to_length         | 100000      | If query length is greater than specified threshold (in bytes), then cut query when writing to query log. Also limit length of printed query in ordinary text log.
log_profile_events                | 1           | Log query performance statistics into the query_log and query_thread_log.
log_query_settings                | 1           | Log query settings into the query_log.
log_queries_probability           | 1           | Log queries with the specified probabality.
```

The other system log tables that can be disabled in profiles are:
* query_views_log
* query_thread_log
* processors_profile_log (enabled by default since 24.3)
* query_metric_log (added in 24.10; one row per running query every second)
* trace_log (https://clickhouse.com/docs/operations/system-tables/trace_log)

```markup
$ cat /etc/clickhouse-server/users.d/z_log_tables.xml
<clickhouse>
    <profiles>
        <default>
            <log_query_views>0</log_query_views>
            <log_query_threads>0</log_query_threads>
            <log_processors_profiles>0</log_processors_profiles>
            <query_metric_log_interval>0</query_metric_log_interval>
        </default>
    </profiles>
</clickhouse>
```

## You can configure TTL

{{% alert title="Warning" color="warning" %}}
For each log table, use either a full `<engine>` or the separate `<partition_by>`, `<order_by>`, `<ttl>`, `<storage_policy>`, `<settings>` keys. If the merged config has `<engine>` and any of these keys for the same table, the server does not start:
`Code: 36. DB::Exception: If 'engine' is specified for system table, TTL parameters should be specified directly inside 'engine' and 'ttl' setting doesn't make sense. (BAD_ARGUMENTS)`.
The keys can come from different files. Before 26.10 the default `config.xml` sets `<partition_by>` for most log tables, so an `<engine>` override needs `replace="1"`. Managed platforms (Altinity.Cloud, clickhouse-operator templates) can already define `<engine>` for some tables, for example `query_log`. Check the merged config in `/var/lib/clickhouse/preprocessed_configs/config.xml` before you add `<ttl>`.
{{% /alert %}}

Example for `query_log`. It drops partitions with data older than 14 days:

```markup
$ cat /etc/clickhouse-server/config.d/query_log_ttl.xml
<?xml version="1.0"?>
<clickhouse>
    <query_log replace="1">
        <database>system</database>
        <table>query_log</table>
        <engine>ENGINE = MergeTree PARTITION BY (event_date)
                ORDER BY (event_time)
                TTL event_date + INTERVAL 14 DAY DELETE
        </engine>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
    </query_log>
</clickhouse>
```

After that you need to restart ClickHouse and *if using old clickhouse versions like 20 or less*, drop or rename the existing system.query_log table and then CH creates a new table with these settings. This is automatically done in newer versions 21+: the old table is renamed to `query_log_N` (see Note 2).

```sql
RENAME TABLE system.query_log TO system.query_log_1;
```

Important part here is a daily partitioning `PARTITION BY (event_date)` in this case TTL expression `event_date + INTERVAL 14 DAY DELETE` expires all rows at the same time. In this case ClickHouse drops whole partitions. Dropping of partitions is very easy operation for CPU / Disk I/O.

Usual TTL processing (when table partitioned by toYYYYMM and TTL by day) is heavy CPU / Disk I/O consuming operation which re-writes data parts without expired rows.

You can [add TTL without ClickHouse restart](/altinity-kb-queries-and-syntax/ttl/modify-ttl/) (and table dropping or renaming):

```sql
ALTER TABLE system.query_log MODIFY TTL event_date + INTERVAL 14 DAY;
```

With the default monthly partitions, ClickHouse removes expired rows by rewriting parts (see above). The change also lasts only until the next restart: the altered table no longer matches the config, so ClickHouse renames it to `query_log_N` and creates a new table without TTL (tested on 25.8–26.11). Put the same TTL into the config as well.

## One more way to configure TTL for system tables

This way keeps the default engine and sets only the keys you need. With daily partitions and `ttl_only_drop_parts`, TTL drops whole parts and does not rewrite data:

```markup
$ cat /etc/clickhouse-server/config.d/query_log_ttl.xml
<?xml version="1.0"?>
<clickhouse>
    <query_log>
        <partition_by>event_date</partition_by>
        <ttl>event_date + INTERVAL 14 DAY DELETE</ttl>
        <settings>ttl_only_drop_parts = 1</settings>
    </query_log>
</clickhouse>
```
💡 If any config file already defines `<engine>` for this table (clickhouse-operator templates, managed platforms), use the `<engine>` method above instead, because of the configuration clash described in the warning.

After that you need to restart ClickHouse and *if using old clickhouse versions like 20 or less*, drop or rename the existing system.query_log table and then CH creates a new table with these settings. This is automatically done in newer versions 21+.

## 26.10 and later: one TTL for all log tables

Since 26.10, the `<system_tables>` section sets defaults for every log table. A key in a table's own section overrides it. A table with its own `<engine>` keeps its engine and does not fail.

```markup
$ cat /etc/clickhouse-server/config.d/system_tables.xml
<clickhouse>
    <system_tables>
        <ttl>event_date + INTERVAL 7 DAY DELETE</ttl>
    </system_tables>
    <query_log>
        <ttl>event_date + INTERVAL 14 DAY DELETE</ttl>
    </query_log>
</clickhouse>
```

Older versions ignore `<system_tables>`. Also in 26.10, `system.metric_log` switched to the `bucketed` schema (a few columns instead of thousands). On upgrade the old table is renamed to `metric_log_0`. Add `<schema_type>wide</schema_type>` to `<metric_log>` to keep the old schema.
