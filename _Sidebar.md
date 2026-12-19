**[Home](Home)**

**Overview and reference**

- [116: silent data loss when ClickHouse is down](116)
- [119: local Grafana exploration stack](119)
- [PulsusDB API Reference](api)
- [PulsusDB Architecture](architecture)
- [ClickHouse issues that affect PulsusDB](clickhouse-issues)
- [PulsusDB Configuration](configuration)
- [Connection spreading & availability-zone affinity](connection-spreading)
- [Two ways to cache recent metrics across a cluster](distributed-caching)
- [PulsusDB Features & Compatibility Matrix](features)
- [One push, one insert into one table](ingest-one-source-table)
- [Production-readiness checklist](production-readiness)
- [Query lowering: compiling pipeline stages to SQL](query-lowering)
- [Query to SQL](query-to-sql)
- [Where the reference implementations are wrong, and what we do instead](reference-defects-we-do-not-copy)
- [Releasing](releasing)
- [PulsusDB ClickHouse Schemas](schemas)
- [Changing the trace tables](traceql-schema-migration)

**TraceQL**

- [TraceQL storage and query: functional requirements](TraceQL-functional-requirements)
- [The TraceQL query catalogue: the 150 queries the design renderer's run served](TraceQL-query-catalogue-accepted)
- [The TraceQL query catalogue: the 49 refused queries](TraceQL-query-catalogue-refused)
- [The TraceQL query catalogue](TraceQL-query-catalogue)
- [TraceQL in the PulsusDB server: write path, compiler, and what changes](TraceQL-server-implementation)
- [TraceQL storage: the tables, the SQL, and what each costs](TraceQL-sql-schema)

**PromQL rollups**

- [PromQL rollups: design](promql_rollups-README)
- [PromQL rollups: building the levels](promql_rollups-building)
- [PromQL rollups: reading the levels](promql_rollups-reading)
- [PromQL rollups: tests](promql_rollups-tests)

**PromQL rollups: measurements**

- [Reproducing the numbers in docs/promql_rollups/](promql_rollups-measure-README)

**CostQL**

- [CostQL functional design (v1.22, current)](costql-functional-design)
  - [Part 1: sources and snapshots](CostQL-fd-p1-sources-and-snapshots)
  - [Part 2: tags and time](CostQL-fd-p2-tags-and-time)
  - [Part 3: cost engine](CostQL-fd-p3-cost-engine)
  - [Part 4: api and capacity](CostQL-fd-p4-api-and-capacity)
  - [Part 5: operations and acceptance](CostQL-fd-p5-operations-and-acceptance)
  - [Part 6: recipes](CostQL-fd-p6-recipes)
  - [Part 7: savings recipes](CostQL-fd-p7-savings-recipes)
  - [Part 8: focus coverage](CostQL-fd-p8-focus-coverage)
  - [Part 9: output contracts](CostQL-fd-p9-output-contracts)
  - [Part 10: bill lines](CostQL-fd-p10-bill-lines)
  - [Part 11: bill line sql](CostQL-fd-p11-bill-line-sql)
  - [Part 12: personal data](CostQL-fd-p12-personal-data)
  - [Part 13: bill line sql preview](CostQL-fd-p13-bill-line-sql-preview)

**Decisions (ADRs)**

- [ADR 0001: ClickHouse client crate](decisions-0001-clickhouse-client)
- [ADR 0002: promql-parser validation spike (M2 PromQL parser)](decisions-0002-promql-parser-selection)
- [ADR 0003: patch-and-vendor promql-parser (supersedes 0002's port fallback)](decisions-0003-promql-parser-vendor-patch)
- [ADR 0004: vendor-and-patch opentelemetry-proto for OTLP/JSON non-finite doubles](decisions-0004-opentelemetry-proto-vendor-patch)
- [ADR 0005: native (sparse) histogram storage — a separate co-sharded samples table](decisions-0005-native-histogram-storage)
- [ADR 0006: Log-pattern extraction (deterministic token-class templating)](decisions-0006-log-pattern-extraction)
- [ADR 0007: vendor-and-patch clickhouse to keep the exception code off the wire text](decisions-0007-clickhouse-vendor-patch)
- [ADR 0008: SQL composition for lowered query pipelines](decisions-0008-sql-composition-for-lowered-pipelines)
- [ADR 0009: vendor-and-patch clickhouse-types for a named tuple column, and the driver's validator for a JSON column](decisions-0009-clickhouse-types-vendor-patch)

**Benchmarks and differential ledgers**

- [ClickHouse 24.8 → 26.3: what moved in the query plans (issue #376)](benchmarks-clickhouse-26.3-plan-deltas)
- [Logs differential divergence ledger](benchmarks-logs-differential-ledger)
- [M1 follow-up: late label hydration for broad selectors with small limits](benchmarks-m1-logs-late-hydration)
- [M1: Logs read-path benchmark against captured slow queries](benchmarks-m1-logs-read-path)
- [M4: Traces read-path shard-locality evidence (2-shard cluster)](benchmarks-m4-traces-read-path)
- [Metrics differential divergence ledger](benchmarks-metrics-differential-ledger)
- [Metrics read-path perf: range binop reclaim, evaluate offload, M6-08 finalize reclaim](benchmarks-metrics-read-path)
- [Profiles differential ledger](benchmarks-profileql-differential-ledger)
- [Traces differential divergence ledger](benchmarks-traces-differential-ledger)

**Archive**

