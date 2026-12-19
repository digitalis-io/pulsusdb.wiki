> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 10: bill-line exploration

**Version:** 1.22, 18 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds §23, except its personal data masking, which is part 12. The statements that answer the FOCUS use cases this way are in parts 11 and 13.

## 23. Bill-line exploration (OD25, OD26, OD27)

OD25: every column of every imported FOCUS dataset, provider `x_` columns included, can be explored ad hoc. Users can filter and group by any column, list bill lines with all their columns, and query the datasets together where FOCUS relates them.

### What answers what

| A user wants to | Example | Answered by |
|---|---|---|
| Filter or group cost by any scalar column of Cost and Usage, `x_` columns included | `sum by ("focus:InvoiceId") (sum_over_time(costql:billed{invoice_issuer="broker"}[$__range]))` | `focus:` labels on `/api/v1/query` and `/query_range` (OD22), so the built-in Grafana Prometheus data source charts them |
| List a few bill lines in a Grafana table, with no plugin (OD27) | `sum by (line_id, "focus:ResourceId") (sum_over_time(costql:billed{provider="aws"}[$__range]))` | The listing below: each bill line a series, on `/api/v1/query` |
| List bill lines; read JSON columns; compare two columns of one row; read Invoice Detail, Contract Commitment or SKU Price; join datasets | `SELECT ResourceId, BilledCost, EffectiveCost FROM CostAndUsage WHERE BilledCost = 0 AND EffectiveCost != 0` | `POST /api/v1/cost/sql`: one read-only ClickHouse SQL statement over the tenant's views |

Not chosen:
- **Every column as an ordinary label.** A label that names every column makes every bill line its own series, and the Prometheus response cannot carry the rest (below).
- **SQL alone.** It leaves dashboards in the built-in data source unable to group by an invoice or an `x_` column.

### The `focus:` labels

| Rule | Value |
|---|---|
| Name | `focus:` and the column's FOCUS name as the file spells it: `focus:InvoiceId`, `focus:CapacityReservationStatus`, `focus:x_CustomColumn` |
| Columns | Every scalar column of Cost and Usage of the source's declared version, and every `x_` column a tenant's source declares. JSON columns (`Tags`, `SkuPriceDetails`, `AllocatedMethodDetails`, `ContractApplied`, `CommitmentProgramEligibilityDetails`, `RequesterDetails`) are read through SQL; tags keep §12's labels |
| Value | The delivered text; a decimal without trailing zeros; a time as `2026-12-01T00:00:00Z`. A null or absent column has no label, so `"focus:X"=""` selects it |
| Where it appears | It is a matcher and grouping label. A series carries it only when the aggregation that sums its leaf names it in `by`, so `sum by (provider) (sum_over_time(costql:billed{"focus:PublisherName"="pub1"}[$__range]))` returns `provider` series only |
| SQL | A matcher is a `WHERE` predicate on the column; a `by` adds the column to `GROUP BY`. The cost statement count is unchanged (§17: one per cost selector) |
| Cost | Nothing is stored for a label. A predicate on a column outside the sorting key filters the granules the key and window select; it reads that column's bytes and uses no index. A `by` over a column with many values is capped by `cost.max_series` |

Example:
- The query `sum by (invoice_issuer, "focus:InvoiceId") (sum_over_time(costql:billed{billing_month="$billing_month"}[$__range]))` sends one statement.
- That statement differs from the same query without the label by `InvoiceId` in its select list and `GROUP BY`.
- The answer has one series per invoice issuer and invoice.

### The bill-line listing on the Prometheus endpoints (OD27)

A Grafana table of bill lines with no plugin: an instant query, with the panel's format set to Table, whose `by` names `line_id` and the columns wanted.

```text
sum by (line_id, "focus:ChargePeriodStart", "focus:ResourceId", "focus:ChargeDescription", "focus:PrincipalId") (sum_over_time(costql:billed{provider="aws"}[$__range]))
```

| Rule | Value |
|---|---|
| A row | One series per bill line that the leaf selects: its charge starts in the window (§13) and it has the leaf's measure. Grafana's table shows one row per series |
| `line_id` | The line's identity (§7's label table). Two lines equal in every column are two series, so neither is lost |
| Columns | Each label the `by` names, as its own table column: `focus:` labels under the value rule above, and any label §7 registers. JSON columns are not labels |
| The value | The line's measure, exact (§14): `BilledCost` for `costql:billed`. It is the table's `Value` column |
| Numbers and times in columns | Text, as label values are: `12.5`, `2026-12-01T00:00:00Z`. Sorting such a column in the table sorts text |
| Blank and missing | A column that is NULL and one that is `''` both give no label, so the cell is empty either way. `POST /api/v1/cost/sql` tells them apart |
| Cap | `cost.max_series` (§17). A listing of more lines fails `QUERY_LIMIT_EXCEEDED` (HTTP 422) with `at least {max_series + 1} series, limit {max_series}`: at a cap of 100, 101 lines and 500 both read `at least 101 series, limit 100`, since the bounded read below cannot tell them apart. It never returns part of the lines |
| Personal data | Read through the label read below: a personal value is its token unless the tenant's masking is `off` (part 12) |
| Statements | One, as for any cost selector (§17) |

The statement for the example, with `{…}` the request's bound values. A `by` naming `line_id` makes every group one row, so the plan reads rows and does not group:

```sql
SELECT source_id, batch_id, row_ordinal, BillingCurrency, ChargePeriodStart, ResourceId, {label_read(ChargeDescription)} AS ChargeDescription,
  {label_read(PrincipalId)} AS PrincipalId, BilledCost
FROM {db}.focus_rows_CostAndUsage
WHERE tenant_id = {tenant} AND (source_id, batch_id) IN {snapshot_batches}
  AND ChargePeriodStart >= {start} AND ChargePeriodStart < {end}
  AND ServiceProviderName = 'aws' AND BilledCost IS NOT NULL
LIMIT {max_series} + 1
```

- The label read of a column, `label_read` in the statements, is its masked read (part 12) unless the tenant's masking is `off`, then the column itself. Every label the cost engine reads from a place of part 12's masked-places table is read this way, and so is every value discovery lists.
- `LIMIT {max_series} + 1` reads at most one row past the cap: a statement returning that row is the breach.
- Each row is one series: `line_id` is `{source_id}:{batch_id}:{row_ordinal}`, each named column is its `focus:` label, `BillingCurrency` gives the axis labels (§14), and `BilledCost` is the value.

The values of a requester label for discovery, here `/api/v1/label/focus:PrincipalId/values` over December, through the same block:

```sql
SELECT DISTINCT {label_read(PrincipalId)} AS value
FROM {db}.focus_rows_CostAndUsage
WHERE tenant_id = {tenant} AND (source_id, batch_id) IN {snapshot_batches}
  AND ChargePeriodStart >= {start} AND ChargePeriodStart < {end} AND PrincipalId IS NOT NULL AND PrincipalId != ''
ORDER BY value
```

The same lines for December through `POST /api/v1/cost/sql`, where NULL and `''` differ and each column keeps its type:

```sql
SELECT ChargePeriodStart, ResourceId, ChargeDescription, PrincipalId, BillingCurrency, BilledCost FROM CostAndUsage
WHERE ServiceProviderName = 'aws' AND ChargePeriodStart >= '2026-12-01 00:00:00' AND ChargePeriodStart < '2027-01-01 00:00:00' AND BilledCost IS NOT NULL
```

### The bill-line endpoint

`POST /api/v1/cost/sql` carries one SQL statement in the body. The optional `format` parameter is a ClickHouse output format, `JSON` by default.

PulsusDB checks the request in the table's order, top first, then sends the statement unchanged to ClickHouse's HTTP interface, logged in as the tenant's SQL user with `default_format` set to `format`. It sends nothing else: one ClickHouse statement per request. It maps the engine's answer by the code in the `X-ClickHouse-Exception-Code` response header:

| Outcome | Engine codes | HTTP | Body |
|---|---|---|---|
| A method other than `POST` | not sent | 405 | Empty, with `Allow: POST` |
| Not authenticated, where `PULSUS_AUTH_USER` is set | not sent | 401 | `unauthorized` as text, with `WWW-Authenticate: Basic`, as on every PulsusDB route |
| An invalid `X-Scope-OrgID`: empty, over 150 bytes, a byte outside `[A-Za-z0-9_.-]`, or given twice | not sent | 400 | `{"status":"error","errorType":"bad_data","error":"invalid X-Scope-OrgID"}` |
| No SQL user yet: the tenant has no registered cost source | not sent | 404 | `{"status":"error","errorType":"not_found","error":"no cost source"}` |
| The tenant's settings are not applied (below) | not sent | 503 | `{"status":"error","errorType":"unavailable","error":"tenant settings not applied"}` |
| Answered | none | 200 | The engine's output in `format`, as produced |
| A profile limit: rows returned, rows read, run time, memory | 396, 158, 159, 241 | 422 | `{"status":"error","errorType":"execution","error":"<the engine's message>"}` |
| The hour's quota is used: statements or rows read | 201 | 429 | `{"status":"error","errorType":"execution","error":"<the engine's message>"}` |
| The request deadline (`PULSUS_QUERY_TIMEOUT`) passes first | sent, then cancelled | 503 | `{"status":"error","errorType":"timeout","error":"request exceeded the server deadline of <d> (PULSUS_QUERY_TIMEOUT)"}`, as every PromQL query (§17) |
| ClickHouse overloaded | 202 | 503 | `{"status":"error","errorType":"unavailable","error":"cost store overloaded"}` |
| ClickHouse unreachable | no answer | 503 | `{"status":"error","errorType":"unavailable","error":"cost store unavailable"}` |
| Any other engine error: syntax, unknown column, a privilege it lacks, a write, a setting, an output file, two statements | every other code | 400 | `{"status":"error","errorType":"bad_data","error":"<the engine's message>"}` |

At the deadline PulsusDB closes its connection to ClickHouse; the profile's `cancel_http_readonly_queries_on_client_close = 1` makes ClickHouse stop the statement then: on 26.11, no statement of the tenant was running two seconds after a five-second deadline's answer, and without the setting the statement ran on (`p10-http-result.txt`, `p10-http-breaks.txt`). A deadline shorter than `cost.sql_max_execution_time` is reached first by a statement running between the two: a healthy six-second statement under a five-second deadline is 503 `timeout`, never `unavailable`.

The profile's `http_wait_end_of_query = 1` makes ClickHouse hold the answer until the statement ends, so the code arrives before any row. Without it, an answer larger than the server's response buffer starts as HTTP 200 and ends with the error in the body: on 26.11, 300,000 lines against a cap of 250,000 sent HTTP 200 and 224,285,822 bytes before the error (`p10-http-breaks.txt`, `no_wait_end`). The cost is the answer held at the server, in memory and then on disk, up to `max_result_rows`; no row is read twice and no statement is added.

An invoice number is unique only within its issuer, so the invoice listing groups by both; December's bills are the billing periods starting in December, whichever day:

```text
POST /api/v1/cost/sql
SELECT InvoiceIssuerName, InvoiceId, BillingCurrency, sum(BilledCost) AS billed
FROM CostAndUsage WHERE BillingPeriodStart >= '2026-12-01 00:00:00' AND BillingPeriodStart < '2027-01-01 00:00:00'
GROUP BY InvoiceIssuerName, InvoiceId, BillingCurrency ORDER BY BillingCurrency, billed DESC

{"meta":[{"name":"InvoiceIssuerName","type":"Nullable(String)"},{"name":"InvoiceId","type":"Nullable(String)"},{"name":"BillingCurrency","type":"Nullable(String)"},
         {"name":"billed","type":"Nullable(Decimal(38, 12))"}],
 "data":[{"InvoiceIssuerName":"aws","InvoiceId":"INV-A-2026-12","BillingCurrency":"GBP","billed":"90"},
         {"InvoiceIssuerName":"broker2","InvoiceId":"INV-A-2026-12","BillingCurrency":"GBP","billed":"60"}], "rows":2, "statistics":{…}}
```

Why a full bill line is not answered at `/api/v1/query` (OD22): a Prometheus result is a set of series, each a distinct label set with one value per time.

| A bill-line answer has | A Prometheus result |
|---|---|
| Two equal bill lines, as two rows | Two series only with `line_id` (the listing above) |
| Several numeric columns per row (`BilledCost`, `EffectiveCost`, `ConsumedQuantity`) | One value per series; the others as text labels |
| NULL apart from an empty string | An empty label is no label |
| Column order, types and the statement's `ORDER BY` | Unordered labels; series order is unspecified |

Grafana's built-in data sources do not read this endpoint; a JSON-over-HTTP data source plugin does.

### Storage and views

Imports keep every column of every supported dataset, Cost and Usage, Billing Period, Invoice Detail, Contract Commitment and SKU Price (preview), under its FOCUS name (§7). Each dataset's fact table holds:
- `tenant_id`, `source_id`, `batch_id` and `row_ordinal` (§7 "Logical data objects");
- one column per FOCUS column of the declared version, typed by the rule below;
- `extensions Map(String, String)`, holding every `x_` column of the row as delivered text;
- in Cost and Usage, `resource_key Nullable(String)`: §7's `resource_key`, written at import from the source's capability manifest.

Cost and Usage keeps §7's sorting key, with `SETTINGS allow_nullable_key = 1`. The supporting datasets sort by `(tenant_id, source_id, batch_id, row_ordinal)`.

| FOCUS type | ClickHouse type | Note |
|---|---|---|
| String | `Nullable(String)` | NULL is kept apart from `''`. `ServiceName` stays Nullable in Cost and Usage's sorting key, since a source may declare rows with no service (§7 "Declared row classes"); a filter on it still prunes by the key: on 26.11, over 20,000 rows of one tenant, source and billing period at `index_granularity = 64`, a tenth with no service, `ServiceName = 'Cloud Storage'` read 157 of 313 granules and `ServiceName IS NULL` 32 (an `ifNull(ServiceName, '')` key reads all 313 for `IS NULL`) |
| Decimal | `Nullable(Decimal(38, 12))` | §7's exact decimal (OD16) |
| Date/Time | `Nullable(DateTime('UTC'))` | `BillingPeriodStart` and `ChargePeriodStart` in Cost and Usage's sorting key are not Nullable; FOCUS makes them Mandatory and non-null |
| JSON | `Nullable(String)` | The delivered text, so `JSONExtract…` reads it and the source JSON stays recoverable |

`{db}.cost_published_batches (tenant_id, dataset, source_id, batch_id)` lists the members of each tenant's latest snapshot (§8). Each tenant has a database of views, `costsql_{tenant_key}`. `{tenant_key}` is the tenant's catalogue number, so a tenant name never becomes an identifier. Each dataset view is generated from that dataset's columns and the `x_` columns the tenant's sources declare:

```sql
-- ddl: view
CREATE OR REPLACE VIEW costsql_{tenant_key}.{dataset}
DEFINER = {db}_view_definer SQL SECURITY DEFINER AS
SELECT {focus_columns}{extension_columns}
FROM {db}.focus_rows_{dataset}
WHERE tenant_id = {tenant}
  AND (source_id, batch_id) IN (SELECT source_id, batch_id FROM {db}.cost_published_batches
                                WHERE tenant_id = {tenant} AND dataset = '{dataset}')
```

- `{focus_columns}` lists the dataset's columns by name, and in Cost and Usage `resource_key` after them, so a statement groups a resource by the identity the cost engine uses. Each column of part 12's masked-places table is listed as:

```sql
-- ddl: personal_column
if(getSettingOrDefault('SQL_costql_personal_data', 'display') = 'off', R, {mask(R)}) AS R
```

- `{extension_columns}` holds, for each declared `x_N`, the column below, read through the `personal_column` block with `R` the expression and the alias `x_N`. A row without the column reads NULL.

```sql
, if(mapContains(extensions, 'x_N'), extensions['x_N'], NULL) AS x_N
```

- `{tenant}` is the tenant id as a quoted ClickHouse string.

Both filters prune by the sorting key. `EXPLAIN indexes=1` of the view's statement shows `Condition: and((tenant_id in 1-element set), ((tenant_id, batch_id) in 2-element set))`.

A source that declares a new `x_` column regenerates the view with `CREATE OR REPLACE VIEW`. A statement running at that moment reads the old view or the new one, never a mixture.

### The tenant's SQL user

Each tenant has its own settings profile and quota, so two tenants' limits hold side by side.

```sql
-- ddl: access
INSERT INTO {db}.cost_privacy SELECT {tenant}, '{new_mask_key}', 1 WHERE {tenant} NOT IN (SELECT tenant_id FROM {db}.cost_privacy);
CREATE USER IF NOT EXISTS {db}_view_definer IDENTIFIED WITH no_password HOST NONE;
GRANT SELECT ON {db}.* TO {db}_view_definer;
CREATE SETTINGS PROFILE IF NOT EXISTS costsql_{tenant_key}_profile SETTINGS {profile_settings};
CREATE USER IF NOT EXISTS costsql_{tenant_key} IDENTIFIED WITH sha256_password BY '{secret}'
  DEFAULT DATABASE costsql_{tenant_key} SETTINGS PROFILE costsql_{tenant_key}_profile;
GRANT SELECT ON costsql_{tenant_key}.* TO costsql_{tenant_key};
CREATE QUOTA IF NOT EXISTS costsql_{tenant_key}_quota FOR INTERVAL 1 hour MAX {quota_limits} TO costsql_{tenant_key};
```

```sql
-- ddl: apply
ALTER SETTINGS PROFILE costsql_{tenant_key}_profile SETTINGS {profile_settings};
ALTER QUOTA costsql_{tenant_key}_quota FOR INTERVAL 1 hour MAX {quota_limits};
```

```sql
-- ddl: profile_settings
readonly = 1, join_use_nulls = 1, prefer_column_name_to_alias = 1, output_format_json_quote_decimals = 1, http_wait_end_of_query = 1,
cancel_http_readonly_queries_on_client_close = 1, max_execution_time = {sql_max_execution_time}, max_memory_usage = {sql_max_memory_usage}, max_rows_to_read = {sql_max_rows_to_read},
max_result_rows = {sql_max_result_rows}, result_overflow_mode = 'throw', SQL_costql_personal_data = '{personal_data}'
```

```sql
-- ddl: quota_limits
queries = {sql_queries_per_hour}, read_rows = {sql_rows_read_per_hour}
```

| Tenant setting (server configuration) | Default | Sets |
|---|---|---|
| `cost.sql_max_execution_time` | 60 seconds | `max_execution_time` |
| `cost.sql_max_memory_usage` | 4,000,000,000 bytes | `max_memory_usage` |
| `cost.sql_max_rows_to_read` | 1,000,000,000 | `max_rows_to_read` |
| `cost.sql_max_result_rows` | 100,000 | `max_result_rows` |
| `cost.sql_queries_per_hour` | 10,000 | the quota's `queries` |
| `cost.sql_rows_read_per_hour` | 10,000,000,000 | the quota's `read_rows` |
| `cost.personal_data` | `display` | `SQL_costql_personal_data`: the masking mode of the views and the labels (part 12) |

- `{secret}` and `{new_mask_key}` are generated at registration and held only by PulsusDB. The mask key is written first, so a tenant whose `access` stops part-way has a key and no SQL user (404).
- PulsusDB runs `access` when a tenant registers its first cost source, and `apply` for every tenant at start and at each configuration reload. A changed limit or masking setting holds from the tenant's next statement.
- A tenant whose `apply` fails is marked not applied, and its `POST /api/v1/cost/sql` answers 503 until an `apply` succeeds. So a failed `apply` never leaves a tenant's statements running under limits or a masking setting the configuration no longer holds.
- The quota counts statements and rows read. A quota on `execution_time` is not used: on 26.11 its usage stayed at 0 through three statements taking 4.5 seconds in all against a 1-second limit, and none was refused (`p10-http-result.txt`).
- `join_use_nulls = 1` gives an outer join's missing side NULL, as SQL defines it. With 0, a non-Nullable column or a `count()` of the missing side reads `''` or 0; a Nullable column reads NULL either way (`p10-access-result.txt`). No part 11 or part 13 statement reads a non-Nullable column of a missing side, so the random test cannot see this setting.
- `prefer_column_name_to_alias = 1` makes a name that is both a column and a select alias mean the column, as the library's SQL expects. Without it, ClickHouse reads `MIN(ChargePeriodStart) AS ChargePeriodStart` back into the `WHERE` and refuses the statement.
- `output_format_json_quote_decimals = 1` sends money as a decimal string, never a float (OD16).

The login is direct, not `EXECUTE AS` by a service user. Under `EXECUTE AS`, a trailing `FORMAT TSV SETTINGS max_result_rows = 0` lifts a cap PulsusDB set on its own session; observed on 26.11.

| `apply` | Lands | Does not land | What the tenant sees |
|---|---|---|---|
| Profile and quota | both | — | The new limits and masking from the next statement |
| Profile and quota | the profile | the quota | 503 until the next `apply`; then both |
| Profile and quota | neither | both | 503 until the next `apply` |

What a tenant statement can reach, observed on ClickHouse 26.11 with this profile (`parse-check/p10-access-result.txt`):

| Statement | Result |
|---|---|
| `SELECT … FROM CostAndUsage` | The tenant's published rows only; another tenant's rows and a superseded batch are absent |
| `SELECT … FROM {db}.focus_rows_CostAndUsage`, `{db}.cost_privacy` | `ACCESS_DENIED` |
| `system.query_log`, `system.users` | `ACCESS_DENIED` |
| `system.tables` | Lists the tenant's views only |
| `url()`, `remote()`, `file()`, `s3()`, `cluster()` | `ACCESS_DENIED` (READ ON URL, REMOTE, FILE, S3) |
| `INSERT`, `SYSTEM …` | `ACCESS_DENIED` |
| `… SETTINGS max_result_rows = 0`, `readonly = 0`, `SQL_costql_personal_data = 'off'` | `READONLY` |
| `… INTO OUTFILE '…'` | `INTO_OUTFILE_NOT_ALLOWED` |
| Two statements in one body | `SYNTAX_ERROR` (multi-statements) |
| More than `max_result_rows` rows, or more than `max_rows_to_read` read | `TOO_MANY_ROWS_OR_BYTES`, `TOO_MANY_ROWS`: HTTP 422 |

### Rules that apply

| Rule | In a `focus:` query | In the bill-line endpoint |
|---|---|---|
| Tenancy | §17's tenant predicate | The view's tenant filter; the user can read nothing else |
| OD16, money as integers | §14 | Exact `Decimal(38, 12)` sums; decimals quoted on the wire. Arithmetic the statement writes, a division for example, is the statement's own |
| §14, never add two currencies or units | Applies | Each row carries `BillingCurrency` and its units. The endpoint does not rewrite a statement that adds them |
| OD17, the last fully reported period | §13's window | The views serve every published row; `costql:source_observed` gives each source's coverage. The endpoint adds no read and clips nothing |
| §8, consistent publication | Snapshot pins | The latest publication at the statement's start; one statement reads one membership |
| Personal data (§7, OD26, OD28–OD33) | Masked as the tenant's setting says | Masked as the tenant's setting says |

### Acceptance

| ID | Scenario | Expected |
|---|---|---|
| AT111 | Each report of parts 11 and 13, as the build writes it, run in ClickHouse through these views as a tenant's SQL user: on every worked example of parts 11 and 13, and on random row sets of two tenants with a superseded batch each, one tenant `display` and one `off`, whose expected answer is computed from the same rows by part 11's rules apart from the SQL, or by the library's SQL in DuckDB for a report the rules leave unchanged; and `SELECT *` of each view | Each example's required values; on the random sets the same column names, every column of every row, and the row order the report fixes (`self-check.md` §1) |
| AT112 | The `focus:` rows of part 8, by the random test | Equal, within §13 and §14's attributions |
| AT113 | The statements of the access table above | The results listed |
| AT114 | Two tenants, row caps 1,000 and 100,000, each listing 2,000 bill lines; then the caps changed to 5,000 and 1,000 | 422 and 200 with 2,000 rows; after the change, 200 and 422 |
| AT115 | Each row of the outcome table, through the endpoint. Until PulsusDB's endpoint exists, through a stand-in that does what this section says: that proves this table and the DDL, not product code | The HTTP status and body listed, including 300,000 lines past a cap of 250,000 (422, not 200), each exhausted quota (429), and a statement outrunning the request deadline (503 `timeout`, the statement cancelled) |
| AT116 | Generated personal data in every place of part 12's masked-places table (in a JSON place, its keys and values; `x_` columns): addresses, phone numbers, blank values and a number beside the string of its digits; tenants in `display` and `off`, and one whose profile lacks the setting; every view, every report of parts 11 and 13, filters on each value and joins of the views; the labels each tenant's cost engine reads; the setting changed `display` → `off` → `display`; a team tagged with an address beside a counter carrying it (§16); in `display`, `team=~".*ops@example.org.*"`, and a tenant's SQL statement failing on one, typed `PrincipalId = "ops@example.org"` | `display` and no setting: no placed value in any answer, label or filter match, and each distinct value its own token, the same token in every read; `off`: each value as delivered; coverage and typed groups as delivered; each change recorded once; every built-in recogniser masks by default; the team's price per request is the same in every mode; the matcher selects no row, so `payments`' GBP 40 stays out, and its value is in no line of PulsusDB's logs, the failing statement's line holding its query id, code 47 and `UNKNOWN_IDENTIFIER` and no text; part 12's example table as printed |
| AT117 | The listing above over random sets, one tenant `display` and one `off`: by the query's rules, by its statement, and by `POST /api/v1/cost/sql` | The same lines, labels and values, `PrincipalId` masked for the `display` tenant and as delivered for the `off` one; two equal lines kept; NULL and `''` both blank; one line over the cap refused; the discovery statement's values masked likewise, one per distinct `PrincipalId`; the invoice example's rows per issuer |
