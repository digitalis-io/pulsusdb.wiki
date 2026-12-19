PulsusDB's design, reference and measurement documents, grouped by the `docs/` folder they came from.

## Overview and reference

From `docs/`.

- [116](116): PulsusDB has no WAL; three gaps in the disk spool make data loss silent and permanent under a ClickHouse outage.
- [119](119): A local-only Grafana stack on top of the e2e compose fixture, to browse real logs, metrics and traces flowing through PulsusDB.
- [api](api): PulsusDB API Reference
- [architecture](architecture): PulsusDB Architecture
- [clickhouse-issues](clickhouse-issues): ClickHouse issues that affect PulsusDB
- [configuration](configuration): PulsusDB Configuration
- [connection-spreading](connection-spreading): Connection spreading & availability-zone affinity
- [distributed-caching](distributed-caching): Two ways to cache recent metrics across a cluster
- [features](features): PulsusDB Features & Compatibility Matrix
- [ingest-one-source-table](ingest-one-source-table): One push, one insert into one table
- [production-readiness](production-readiness): Production-readiness checklist
- [query-lowering](query-lowering): Query lowering: compiling pipeline stages to SQL
- [query-to-sql](query-to-sql): Query to SQL
- [reference-defects-we-do-not-copy](reference-defects-we-do-not-copy): Where the reference implementations are wrong, and what we do instead
- [releasing](releasing): Releasing
- [schemas](schemas): PulsusDB ClickHouse Schemas
- [traceql-schema-migration](traceql-schema-migration): Changing the trace tables

## TraceQL

From `docs/TraceQL/`.

- [TraceQL-functional-requirements](TraceQL-functional-requirements): TraceQL storage and query: functional requirements
- [TraceQL-query-catalogue-accepted](TraceQL-query-catalogue-accepted): The TraceQL query catalogue: the 150 queries the design renderer's run served
- [TraceQL-query-catalogue-refused](TraceQL-query-catalogue-refused): The TraceQL query catalogue: the 49 refused queries
- [TraceQL-query-catalogue](TraceQL-query-catalogue): The TraceQL query catalogue
- [TraceQL-server-implementation](TraceQL-server-implementation): TraceQL in the PulsusDB server: write path, compiler, and what changes
- [TraceQL-sql-schema](TraceQL-sql-schema): TraceQL storage: the tables, the SQL, and what each costs

## PromQL rollups

From `docs/promql_rollups/`.

- [promql_rollups-README](promql_rollups-README): PromQL rollups: design
- [promql_rollups-building](promql_rollups-building): PromQL rollups: building the levels
- [promql_rollups-reading](promql_rollups-reading): PromQL rollups: reading the levels
- [promql_rollups-tests](promql_rollups-tests): PromQL rollups: tests

## PromQL rollups: measurements

From `docs/promql_rollups/measure/`.

- [promql_rollups-measure-README](promql_rollups-measure-README): Reproducing the numbers in docs/promql_rollups/

## CostQL

- [costql-functional-design](costql-functional-design): CostQL functional design (v1.22, passed review)
  - [CostQL-fd-p1-sources-and-snapshots](CostQL-fd-p1-sources-and-snapshots)
  - [CostQL-fd-p2-tags-and-time](CostQL-fd-p2-tags-and-time)
  - [CostQL-fd-p3-cost-engine](CostQL-fd-p3-cost-engine)
  - [CostQL-fd-p4-api-and-capacity](CostQL-fd-p4-api-and-capacity)
  - [CostQL-fd-p5-operations-and-acceptance](CostQL-fd-p5-operations-and-acceptance)
  - [CostQL-fd-p6-recipes](CostQL-fd-p6-recipes)
  - [CostQL-fd-p7-savings-recipes](CostQL-fd-p7-savings-recipes)
  - [CostQL-fd-p8-focus-coverage](CostQL-fd-p8-focus-coverage)
  - [CostQL-fd-p9-output-contracts](CostQL-fd-p9-output-contracts)
  - [CostQL-fd-p10-bill-lines](CostQL-fd-p10-bill-lines)
  - [CostQL-fd-p11-bill-line-sql](CostQL-fd-p11-bill-line-sql)
  - [CostQL-fd-p12-personal-data](CostQL-fd-p12-personal-data)
  - [CostQL-fd-p13-bill-line-sql-preview](CostQL-fd-p13-bill-line-sql-preview)

## Decisions (ADRs)

From `docs/decisions/`.

- [decisions-0001-clickhouse-client](decisions-0001-clickhouse-client): ADR 0001: ClickHouse client crate
- [decisions-0002-promql-parser-selection](decisions-0002-promql-parser-selection): ADR 0002: `promql-parser` validation spike (M2 PromQL parser)
- [decisions-0003-promql-parser-vendor-patch](decisions-0003-promql-parser-vendor-patch): ADR 0003: patch-and-vendor `promql-parser` (supersedes 0002's port fallback)
- [decisions-0004-opentelemetry-proto-vendor-patch](decisions-0004-opentelemetry-proto-vendor-patch): ADR 0004: vendor-and-patch `opentelemetry-proto` for OTLP/JSON non-finite doubles
- [decisions-0005-native-histogram-storage](decisions-0005-native-histogram-storage): ADR 0005: native (sparse) histogram storage — a separate co-sharded samples table
- [decisions-0006-log-pattern-extraction](decisions-0006-log-pattern-extraction): ADR 0006: Log-pattern extraction (deterministic token-class templating)
- [decisions-0007-clickhouse-vendor-patch](decisions-0007-clickhouse-vendor-patch): ADR 0007: vendor-and-patch `clickhouse` to keep the exception code off the wire text
- [decisions-0008-sql-composition-for-lowered-pipelines](decisions-0008-sql-composition-for-lowered-pipelines): ADR 0008: SQL composition for lowered query pipelines
- [decisions-0009-clickhouse-types-vendor-patch](decisions-0009-clickhouse-types-vendor-patch): ADR 0009: vendor-and-patch `clickhouse-types` for a named tuple column, and the driver's validator for a `JSON` column

## Benchmarks and differential ledgers

From `docs/benchmarks/`.

- [benchmarks-clickhouse-26.3-plan-deltas](benchmarks-clickhouse-26.3-plan-deltas): ClickHouse 24.8 → 26.3: what moved in the query plans (issue #376)
- [benchmarks-logs-differential-ledger](benchmarks-logs-differential-ledger): Logs differential divergence ledger
- [benchmarks-m1-logs-late-hydration](benchmarks-m1-logs-late-hydration): M1 follow-up: late label hydration for broad selectors with small limits
- [benchmarks-m1-logs-read-path](benchmarks-m1-logs-read-path): M1: Logs read-path benchmark against captured slow queries
- [benchmarks-m4-traces-read-path](benchmarks-m4-traces-read-path): M4: Traces read-path shard-locality evidence (2-shard cluster)
- [benchmarks-metrics-differential-ledger](benchmarks-metrics-differential-ledger): Metrics differential divergence ledger
- [benchmarks-metrics-read-path](benchmarks-metrics-read-path): Metrics read-path perf: range binop reclaim, evaluate offload, M6-08 finalize reclaim
- [benchmarks-profileql-differential-ledger](benchmarks-profileql-differential-ledger): Profiles differential ledger
- [benchmarks-traces-differential-ledger](benchmarks-traces-differential-ledger): Traces differential divergence ledger

## Archive

