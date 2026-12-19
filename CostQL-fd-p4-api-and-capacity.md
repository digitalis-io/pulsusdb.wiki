> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 4: the combining layer, the query service and capacity

**Version:** 1.22, 18 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds §16–§18.

## 16. The combining layer and unit economics

### The combining layer

It joins a cost result with a **metric operand**, does the arithmetic, and answers as one request. It is deliberately narrow: it is not a second PromQL.

| A metric operand is | Evaluated by |
|---|---|
| `increase(<counter>{…}[r])`, optionally under `sum by (…)` | The PromQL engine, unchanged, with the generated text `sum by (…) (increase(<counter>{…}[w]))` for each effective window `w` |
| `increase(activity:<name>{…}[r])` (§16 "Activity-definition registry") | The same |
| `sum_over_time(profile:<type>{…}[r])`, optionally under `sum by (…)` | ProfileQL's storage reader ("Profile operands" below) |
| Arithmetic between metric operands and literals (a growth ratio, bytes ÷ 1,000,000,000) | The combining layer, on floats |

Anything else beside a cost node (a gauge, `rate`, `histogram_quantile`, a subquery, `label_replace`), including under `and`, `or` and `unless`, fails `INVALID_CONTEXT` (400), naming it; this shape check runs before any unit or grain check, so it is the only error such an operand gets. The operators allowed between a cost node and a metric operand are the arithmetic and comparison operators, `and`, `or`, `unless`, and the aggregations and rankings over their result; the matching and unknown rules are §14 "Operators".

| Rule | Behaviour |
|---|---|
| Windows | A metric operand is evaluated over the cost node's effective windows: the operational windows of §13 (whole periods, cut at the scope's cutoff), so cost and activity always cover the same span. Its `[r]`, `@` and `offset` must equal a cost leaf's on the other side of its own operator (§13 rule 2) |
| A companion panel | A metric-only request sent with `cost_windows_from=<execution_manifest_id>`, or from Grafana with `cost_windows_of=<the cost query>` (§17), is evaluated by the combining layer over the effective windows that manifest recorded or that query has, so a volume or utilisation panel beside a price covers exactly the price's hours |
| Identity | Joins are on labels both sides carry, after the tenant's label map (OD11) and the resource register (§12): `app_service`, `route`, `entity_id`, `region`, `billing_account`. A label present on only one side is not joined on. A metric operand's value of a label the cost side reads from a place of part 12's masked-places table (a tag the label map names) is masked first by the tenant's rule for that place, unless its masking is `off`, and the operand's matchers on that label are tested against the masked value, so both sides carry one form and a team chosen from discovery, which lists the token, selects the counter's series too: GBP 12 and 600 requests of `team` `ops@example.org` give GBP 20 per thousand, labelled with the team's token under `display` and with the address under `off`. A companion panel's series are masked the same way |
| Statements | One PromQL evaluation per metric operand per distinct window length, normally one range query at the request's step and one instant query for a shortened last window; one profile read per profile operand |

Example, C13 at 10:30 with an hourly source complete to 10:00: the cost node's last window is 09:00–10:00, and the counter operand is evaluated over the same hour, so 100 calls in each half of that hour meet the price over 200 calls, never the 400 a 09:30–10:30 window would count.

### Profile operands


Owner decision OD19 (2026-12-11): cost queries can use profile data directly ("sure why not unless it's a problem"). A profile is a metric operand of the combining layer; the ProfileQL compiler is not involved.

| Rule | Behaviour |
|---|---|
| P1 Name | `profile:<type>{…}` reads the stored profiles of one profile type through ProfileQL's storage reader, which returns rows already aggregated in the database (labels, window, value); the combining layer calls that reader and never ProfileQL's parser or compiler. `profile:cpu` is CPU time |
| P2 Unit | Seconds for CPU and wall time, bytes for memory types: the reader converts the profile type's sample unit (nanoseconds, for CPU). The series carries `unit`; in "Result by kind" it is telemetry (X), so it meets cost as a counter `increase` does |
| P3 Labels | The profile's series labels (`service_name` and the rest) by default; `function`, the leaf frame's function, so the value is that function's self time, only when the expression names it in a `by` list or matcher, like the other non-default labels (§14 "Cost leaves") |
| P4 Window | Only through `sum_over_time(profile:<type>{…}[r])`. A profile counts in the window holding its start time, `[t − r, t)`, the closure of a cost window (§13), and `@` and `offset` move `t` as in PromQL. It is telemetry for §13: it may stand in for a counter `increase` in an operational query, with the same `r` and `t` as the cost leaves |
| P5 Statements and limits | A query with a profile leaf sends one more statement, the profile read, aggregated by the labels the expression keeps; no other query changes. Grouping by `function` can return many series, so `cost.max_series` applies to it |

Example: GBP 0.40 per vCPU-hour, and the function `encodeJSON` of service `checkout` used 900 CPU-seconds in the day: C48's CPU request (C48.2, part 7) gives `encodeJSON` GBP `"0.10"` with `cost_origin="estimate"`. Its price is the bill's money per vCPU-hour, taken only from rows that all state their vCPU-hours, so two GBP 40 rows with one quantity give no price and no point (AT72); the product of that price and profile hours is money (P × X), never the plain number 0.1 a literal 0.40 would give.


### Activity-definition registry

Cost per unit is a governed measurement. Its numerator and denominator shall describe the same business population, observation intervals and aggregation boundaries. Enterprise owners can publish several definitions, such as cost per attempted HTTP request and cost per successful checkout, but each definition has a distinct ID and explanation. Changing a definition creates a new version.

| Definition field | Required content |
|---|---|
| Identity and ownership | Stable definition ID, immutable version, accountable owner and lifecycle state |
| Useful unit | Unit name, scale and business meaning, such as successful logical checkout or accepted ingress message |
| Population | Application, environment, region, tenant/customer segment where permitted, and effective identity-selection rules |
| Counting boundary | Client, gateway, coordinator, broker or other explicitly named observation boundary |
| Counting rules | Attempts versus completions, success criteria, retry handling, deduplication, timeout treatment and late events |
| Source and expression | Registered counter/event dataset or a counter selector, source version and canonical result labels |
| Measurement quality | Exact/estimated status, sampling, reset handling, boundary treatment, minimum observations and supported grain |
| Financial compatibility | Permitted numerator bases, allocation views and eligible cost components |
| Retention | Required denominator aggregates/evidence for published reports and permitted recomputation period |

A published definition `checkout_successful_operations@3` is read as the counter `activity:checkout_successful_operations` (R2). Its series are the definition's counter series with its declared labels; the label `activity_version` selects a version, and its absence means the latest published. The query applies `increase(…[r])` as to any counter, so the window is the request's (§13). A definition cannot widen the query's window or bypass the tenant's isolation. Expensive preparation or aggregation can run separately and publish immutable activity facts.

Exploration can divide cost by any counter in the same query, as C40 does (§19). Saving such an expression does not make its result an approved unit metric. Publishing a financial unit-economics report requires a versioned definition and retained denominator evidence. This supports the accountability and measurement concerns of FinOps Unit Economics [R03].

### Matching and interpretation

The engine shall aggregate each operand to declared compatible keys before division. An application cost grouped by region can be divided by that application's successful operations grouped by region. An all-company request count cannot be paired with the cost of one application merely because both are scalar values. The planner checks declared population identity and the metric definition's compatible scope; unresolved scope returns POPULATION_MISMATCH.

Money and activity that remain unmatched shall be returned as coverage/residual evidence. Missing telemetry shall not remove a resource's cost from the financial total. A unit-cost point with an incomplete denominator is unknown under a strict metric definition; an exploratory partial ratio requires `cost_partial_result_policy=allow` and a visible incomplete label. The API never substitutes zero activity for an unavailable counter.

For a whole-period unit cost, calculate `total eligible cost / total eligible activity`. Do not average daily or regional unit costs. For example, GBP 100 over 100 operations and GBP 100 over 900 operations produce a combined GBP 0.20 per operation. Averaging the two displayed rates would give a different and misleading number. Multiplying by 1000 scales the resulting price to GBP per 1,000 operations; it does not change time selection.

The same activity must not be counted once at the gateway and again in every downstream service unless the definition deliberately measures all such work. Retry attempts, replica work and successful logical operations are different units. Trace sampling, log loss and profile sample weights remain part of the measurement evidence; a trace's elapsed duration is not automatically its CPU demand or monetary cost.

### AI model and token unit cost

FOCUS 1.5 bills AI model usage on ordinary Cost and Usage rows. `ConsumedQuantity` counts tokens with `ConsumedUnit` `Tokens`, and `SkuPriceDetails` carries the model and each token's direction and cache interaction (§7). Cost per token is therefore money divided by quantity (§14, R1), matched by model, direction and cache action. It follows the whole-period rule above: total cost divided by total tokens. FOCUS 1.5 forbids counting a cached token both on its cache row and in the prompt total, so a sum of tokens is not double counted. Token cost can be divided by an application's own request or token counters through a shared label, through the combining layer. [AI Model Billing](https://focus.finops.org/docs/specification/v1-5/features/ai-model-billing/)

### API attribution and shared infrastructure

Cost attribution shall declare a driver for every shared component. Supported policy drivers can include direct ownership, measured resource consumption, reserved capacity, requests, approved fixed shares and a centrally retained residual. The policy identifies whether allocation is causal measurement, a proxy, or an organisational agreement. A hierarchy can allocate a node to workloads, then an application to routes, provided each stage conserves its parent amount and the report selects one consistent terminal view.

Request-weighted route allocation has a specific limitation. If a GBP 1,000 shared application cost is split across routes solely in proportion to each route's request count, each route receives the same shared cost per request. That result is valid showback under the policy; it cannot establish which endpoint consumes more CPU per call. Differentiating physical processing cost requires supported route-level resource evidence or a validated attribution model. The UI shall expose the driver beside the unit-cost measure.

Database and messaging definitions also need deliberate boundaries. A client-facing Cassandra operation must not silently include each replica operation. Kafka ingress, replicated bytes and consumer deliveries are separate units. Storage unit costs require compatible usage and pricing units; heterogeneous storage classes can be shown as a deliberately blended measure only when the definition states that interpretation.

## 17. Query service and API contracts

### Compilation and execution

1. Authenticate the request and resolve its tenant.
2. Read the leading `# cost_…=` comment lines as parameters (§13); parse once with the PromQL parser; the router classifies the nodes (§14 "Routing"). A query with no cost node and no `cost_*` parameter goes to the PromQL engine exactly as today, and the steps below do not apply; a request carrying `cost_windows_from` or `cost_windows_of` goes to the combining layer whatever it holds, so a companion is evaluated over the windows of the manifest or the cost query it names (C13.3 at 10:30 counts the 200 calls of 09:00–10:00, never the 400 of the last hour).
3. Resolve the cost parameters and pins once (§8, §13).
4. Check names, labels and kinds (§14, §15); a refused query fails before any data is read.
5. Run the cost statements, the metric operands and the operators (§14 "Where it runs", §16).
6. Return the Prometheus response with the `cost` member.

The tenant predicate is part of every statement; a label matcher is never an access-control mechanism. Cached cost answers include the tenant and every pinned identifier in their key.

| Query shape | Statements |
|---|---|
| Metric names only | As today (the PromQL engine) |
| Cost names only | One per cost selector, every window of it in that one statement |
| Cost and a counter or activity operand | Those, plus one PromQL evaluation per operand per distinct window length (normally 1, or 2 with a shortened last window) |
| Cost and a profile operand | Those, plus one profile read per operand |
| Capacity measures | One sample read per measure and entity selection (§18) |

These counts are the design; the build measures them against the alternatives (OD10), and tests count statements by the request's query id in `system.query_log`.

`X-Pulsus-Explain: only` (`docs/api.md` §3.7) plans a cost query, lists the statements it would send and sends none; this is validation. `X-Pulsus-Explain: 1` adds the generated statements and plan to the answer. The server stops a cost statement when the client closes the request or the request's `timeout` passes.

### Endpoint catalogue

| Endpoint | Product | Contract |
|---|---|---|
| `GET\|POST /api/v1/query`, `/api/v1/query_range` | PulsusDB | Every query: PromQL unchanged; a query with a cost node is answered by the cost engine and the combining layer (OD22, §14) |
| `GET\|POST /api/v1/labels`, `GET /api/v1/label/{name}/values`, `GET\|POST /api/v1/series`, `GET /api/v1/metadata` | PulsusDB | Discovery, cost names included (below); a request about metric names only is answered as today |
| `POST /api/v1/cost/sql` | PulsusDB | One read-only SQL statement over the tenant's bill-line views; the engine's rows in the requested format (§23, OD25) |
| `GET\|POST /api/v1/cost/sources` | PulsusDB | Register a source with its configuration (§7); PulsusDB fetches nothing (OD38), so a registration carrying a credential is refused, 400 `bad_data`; list sources and their health |
| `PUT /api/v1/cost/sources/{source_id}/manifests/{mapping_version}` | PulsusDB | Register one immutable capability manifest version (§8 "Pushed deliveries") |
| `POST /api/v1/cost/sources/{source_id}/imports` | PulsusDB | Create an import of a delivery, a failure record or a validation import (§8 "Pushed deliveries") |
| `PUT /api/v1/cost/imports/{import_id}/parts/{n}` | PulsusDB | Upload one numbered part (§8 "Pushed deliveries") |
| `POST /api/v1/cost/imports/{import_id}/commit` | PulsusDB | Close the part list; the import goes on (§8) |
| `GET /api/v1/cost/imports/{import_id}` | PulsusDB | State, control totals, failures and replay eligibility; rows per part and the parts held; on quarantine, the scope's active sequence (§8) |
| `POST /api/v1/cost/imports/{import_id}/replay` | PulsusDB | Retry under the idempotent delivery contract; never duplicates accepted facts |
| `POST /api/v1/cost/snapshots/resolve` | PulsusDB | Resolve a cutoff to one immutable snapshot |
| `POST /api/v1/cost/identity/imports` | PulsusDB | Identity, alias and assignment records |
| `POST /api/v1/cost/resources/resolve` | PulsusDB | Canonical identity, aliases and match evidence for source identifiers |
| `POST /api/v1/cost/classifications/preview` | PulsusDB | Evaluate a draft classification against a pinned population and return differences |
| `POST /api/v1/cost/definitions/{kind}/{id}/publish` | PulsusDB | Publish a finished definition version: classification, label map, rate set, and in R2 allocation policy, rate card and activity |
| `POST /api/v1/cost/allocation-views` (with `?preview=1`), `GET /api/v1/cost/allocation-views/{view_id}` | PulsusDB, R2 | Materialise and read an allocation view with its conservation checks |
| Drafting and approval, reports, exports, analyses, budgets, audit views | PulsusIX | OD5, OD6, OD9 |

**Grafana.** The built-in Prometheus data source, pointed at PulsusDB's base URL, sends cost, metric and combined queries unchanged (OD22): the response is a Prometheus `vector`, `matrix` or `scalar`, money values are the decimal strings Prometheus already uses for sample values, and the `cost` member is an extra top-level field Grafana ignores. Its metric picker and autocomplete show cost names through the discovery endpoints:

| Request Grafana sends | Answer for a tenant with a registered cost source |
|---|---|
| `GET /api/v1/label/__name__/values` | The metric names as today, plus every registered `costql:` name of §14 the tenant's sources can answer (R1 names, and R2 names once delivered), sorted into the list; no `costql:` metric is ever stored (§14), so none is listed from storage |
| `GET /api/v1/labels?match[]=costql:effective` or `match[]={__name__="costql:effective"}` | The labels of that name's rows: the default dimensions, tags, business and mapped labels of §12, and the axis labels |
| `GET /api/v1/label/region/values?match[]=costql:effective{provider="aws"}` | The values in the rows that selector matches, within `start` and `end` |
| `GET /api/v1/series?match[]=costql:effective{"business:team"="payments"}` | One label set per distinct group of the selected rows, capped by `cost.max_series` |
| `GET /api/v1/metadata?metric=costql:effective` | `type` `unknown`, `unit` the currency or the quantity's unit, `help` the §14 meaning |
| A `match[]` mixing a cost name and a metric name | Each answered by its engine, the results merged |

A tenant with no registered cost source gets every discovery answer exactly as today (AT104). The cost parameters of §13 apply to the `costql:` answers.

**Cost parameters from a Grafana panel.** The built-in Prometheus data source sends a panel's query text as typed, after filling its variables, and adds to the URL only the data source's own settings. So a panel names its cost parameters in its query text, as leading comment lines (§13): PromQL reads a `#` line as a comment, so the same text parses everywhere, and the router reads each leading `# cost_…=` line as that parameter. Another comment is ignored. The data source's Custom query parameters setting (`cost_snapshot_id=snap-finance-2026-11-v3`) gives a parameter to every panel of that data source; a dashboard pins a snapshot for all its panels with a variable, `# cost_snapshot_id=$snapshot`.

```text
# cost_fill_policy=known_zero
# cost_snapshot_id=$snapshot
sum by (provider) (sum_over_time(costql:effective[$__interval]))
```

A companion panel in Grafana cannot read the manifest another panel's response returned, so it names that panel's cost query instead, `# cost_windows_of=<the cost query, on one line>`: the server takes the effective windows that query has in this request, from its scope's granularity and cutoff at the request's snapshot (§13), and evaluates the companion over them. With the snapshot pinned, they are the windows the cost panel's response recorded, if Grafana sends both panels the same `start`, `end`, `step` and `$__interval`: the two panels have the same Min interval and Max data points and no relative time or time shift of their own, and the companion's line is the cost panel's query text as typed. A price panel with Min interval `1h` beside a companion without one, which Grafana gives a 2-hour interval, counts 200 calls at 100 an hour against the price's hour; with the companion's Min interval and Max data points set as the price panel's, Grafana resolves both to the same step and interval, here one hour, and it counts 100. C40.2 in Grafana:

```text
# cost_windows_of=1000 * sum by (team) (sum_over_time(costql:effective{service_category="AI and Machine Learning"}[$__interval])) / sum by (team) (increase(llm_requests_total[$__interval])) or sum by (team) (sum_over_time(costql:effective{service_category="AI and Machine Learning"}[$__interval]))
sum by (team) (increase(llm_requests_total[$__interval]))
``` `$__interval` and `$__range` fill the recipes' windows. Grafana's `warnings` display shows the coverage notices.

**No separate cost endpoint tree.** A `/cost/api/v1/…` tree (OD22 option B) is not provided: every cost-only query is already answered at `/api/v1/…`, and a second tree would double the surface to authenticate, limit, discover and test for no capability users lack. A data source meant to show cost names only is a data source whose users type cost names.

Write requests accept an idempotency key scoped to tenant and operation. Reusing a key with a different body fails `IDEMPOTENCY_CONFLICT`. Asynchronous creation returns HTTP 202 and the created resource's URI. Published objects never update in place. A concurrent publication conflict returns HTTP 409 and the current version without overwriting it. PulsusDB holds no cloud credential (OD38).

### Request and response

The C01 daily chart for two days of November, pinned to a snapshot:

```
# request C01.2 /api/v1/query_range range=1d step=1d
GET /api/v1/query_range
  ?query=sum by (provider) (sum_over_time(costql:effective{provider="AWS"}[1d]))
  &start=2026-11-02T00:00:00Z&end=2026-11-03T00:00:00Z&step=1d
  &cost_snapshot_id=snap-finance-2026-11-v3
```

A companion panel (C13.3, C17's activity and resource panels, C34.2, C47's growth panels) adds `&cost_windows_from=<execution_manifest_id>`, naming the manifest its cost panel's response returned: the server evaluates it over that response's effective windows (§16). Without it or `cost_windows_of`, a metric-only query is a PromQL query.

The point at 2026-11-02 covers 1 November, and the point at 2026-11-03 covers 2 November (§13). The fixture has one provider, AWS, with effective cost on two complete days:

```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {"provider": "AWS", "currency": "GBP", "billing_currency": "GBP", "cost_basis": "effective",
                   "cost_origin": "provider", "cost_kind": "money"},
        "values": [[1793577600, "120.00"], [1793664000, "135.00"]]
      }
    ]
  },
  "cost": {
    "snapshot_id": "snap-finance-2026-11-v3",
    "execution_manifest_id": "exec-example-v3",
    "classification": {"view": "historical", "manifest": "class-history-v7"},
    "identity_version": "identity-v12",
    "attribution": "charge_start",
    "coverage": [
      {"source_id": "aws-example-export", "import_state": "published", "provider_coverage": "complete",
       "provider_period": "open", "source_grain": "day", "known_missing_intervals": [],
       "last_publication_at": "2026-11-04T08:00:00Z"}
    ],
    "unknown": []
  }
}
```

`data` is a PromQL `vector`, `matrix` or `scalar`; a client that reads only `data` gets a standard answer. The instant `scalar(sum by (currency) (sum_over_time(costql:effective[30d])))` at `time=2026-12-01T00:00:00Z` over a GBP and a USD series answers:

```json
{"status":"success",
 "data":{"resultType":"scalar","result":[1796083200,"NaN"]},
 "warnings":["scalar() over 2 cost series: NaN"],
 "cost":{"snapshot_id":"…","execution_manifest_id":"…","scalar":"none",
         "unknown":[{"labels":{},"t":1796083200,"reason":"scalar_cardinality"}]}}
```

An empty vector gives the same answer, with the warning `scalar() over 0 cost series: NaN`. The `cost` member is present when the query has a cost node:

| Field | Meaning |
|---|---|
| `snapshot_id`, `execution_manifest_id` | The pins used (§8) |
| `classification`, `identity_version`, `allocation_view`, `rate_set` | The definitions used |
| `attribution` | `charge_start`, or the modelled policy (§13) |
| `complete_until`, `windows` | Each source's granularity and cutoff; every cost leaf's effective window where it differs from the requested one (§13 "Served up to the last fully reported period") |
| `scalar` | For a `scalar` result: its provenance (currency, cost_basis, cost_origin, cost_kind, unit, per), or `telemetry`, or `number`, or `none` for the `NaN` of `scalar()` over zero or several cost series (§14) |
| `coverage` | Per source: import state, provider coverage, provider period, source grain, known missing intervals, last publication. Expected scopes unknown gives `unknown`, never a percentage |
| `unknown` | Per missing point: series labels, time and reason (`division_by_zero`, `incomplete_source`, `insufficient_observations`, …). One exception keeps its point: `scalar()` over zero or several cost series returns PromQL's timestamped `"NaN"`, and `unknown` lists it with empty labels and reason `scalar_cardinality` |

The notices of `cost` that a person must see (a float conversion, a crossing row, a partial source) are also added to the API's `warnings`. A query can return several currencies as separate series; a client must not sum them without explicit conversion. `cost_fill_policy` governs only absent postings: an empty window has no point, or a `0` point under `known_zero` with complete coverage. A computed value is always shown, zero included: `v < bool 5` for GBP 10 is a `0` flag, and GBP 10 netted against a GBP −10 credit is a `0` point. An unknown value is a missing point listed in `unknown`, except the `scalar()` `NaN` above, which keeps its point.

### Errors

Errors keep the PromQL error envelope unchanged (`{"status":"error","errorType":…,"error":…}`, `docs/api.md` §3 errors). The cost code begins the `error` text: `"UNSUPPORTED_TEMPORAL_GRAIN: …"`.

| Code | HTTP, `errorType` | Trigger |
|---|---|---|
| `INVALID_CONTEXT` | 400 `bad_data` | Bare cost selector; a cost node under a PromQL function or beside a metric operand that is not a counter increase or profile sum (§16); a §15 function with no cost operand; conflicting pins; unknown `cost_*` parameter |
| `UNKNOWN_COST_NAME` | 400 `bad_data` | A `costql:` name §14 does not register |
| `UNKNOWN_DIMENSION` | 400 `bad_data` | `service`, or any label not registered for cost names |
| `TYPE_MISMATCH` | 400 `bad_data` | A §15 function given an operand it does not take; `convert_currency` over a shape FN37 excludes (a quantity, a count, a computed price, ratio or flag); an unregistered `discount` pair |
| `FUNCTION_NOT_AVAILABLE` | 400 `bad_data` | A name or function of a later release |
| `UNKNOWN_MEASUREMENT_TYPE` | 400 `bad_data` | An unregistered adapter or activity name (R2) |
| `ALLOCATION_VIEW_REQUIRED` | 400 `bad_data` | An allocated name without `cost_allocation_view` |
| `SNAPSHOT_UNAVAILABLE` | 400 `bad_data` | An unknown snapshot or manifest identifier |
| `CURRENCY_MISMATCH` | 422 `execution` | Currencies combined against §14; `without` an axis label; a missing FX rate |
| `UNIT_MISMATCH` | 422 `execution` | Kinds or units combined against §14 |
| `POPULATION_MISMATCH`, `AMBIGUOUS_MATCH` | 422 `execution` | Activity scope does not match the cost population; several series of one matching key where §14 "Operators" needs one |
| `UNSUPPORTED_TEMPORAL_GRAIN` | 422 `execution` | §13 strict grain |
| `INSUFFICIENT_OBSERVATIONS` | 422 `execution` | Too few samples, unless `cost_partial_result_policy=allow` makes it a listed unknown point |
| `NUMERIC_OVERFLOW` | 422 `execution` | A money value beyond the 128-bit range of minor units (§14 M8) |
| `QUERY_LIMIT_EXCEEDED` | 422 `execution` | A limit below |
| `REVISION_EXPIRED` | 410 `bad_data` | A pin outside retained revision history (§11) |
| `SOURCE_UNAVAILABLE` | 503 `unavailable` | The cost store is unreachable |
| Timeout | 503 `timeout` | As for every PromQL query |
| `PRECISION_LOSS`, `INVALID_DEFINITION`, `ALLOCATION_CONSERVATION_FAILED` | 422, on the write endpoints | §7, definition validation, §9 |
| `VERSION_CONFLICT`, `IDEMPOTENCY_CONFLICT` | 409, on the write endpoints | Stale publication version or changed body under the same key |

Unsupported requirements fail explicitly rather than generating plausible-looking fallback results.

### Limits

| Limit | Counts | Applies to | Breach |
|---|---|---|---|
| `cost.max_rows_read` | Rows the cost statement reads | Queries and discovery | `QUERY_LIMIT_EXCEEDED`, naming rows read |
| `cost.max_series` | Series the cost statement returns, after its grouping | Queries | `QUERY_LIMIT_EXCEEDED`, naming series |
| `cost.sql_*` | The tenant's SQL profile and hourly quota: run time, memory, rows read, rows returned; statements and rows read per hour (§23 "The tenant's SQL user") | `POST /api/v1/cost/sql` | §23's outcome table: HTTP 422 for a profile limit, 429 for the quota |
| `cost.max_label_values` | Values a discovery request returns (default 200) | Discovery | Truncated, with the API's warning |

Limits are tenant-configurable and exposed in the server's configuration. The request's `timeout` and the server deadline apply as for every query. Imports, exports and model jobs have separate admission and concurrency controls from interactive queries.

## 18. Capacity, peak demand and planning

### Measurement and resource adapters

Capacity features shall distinguish measured consumption, usable capacity, assessed requirements and financially avoidable expenditure. A `costql:demand:<metric>` series exposes measured consumption in a registered unit; it does not infer work that a saturated or unavailable system could not serve. A `costql:capacity:<metric>` series exposes historical usable provisioned capacity. Neither series establishes that spare capacity can be removed safely.

Every supported workload adapter shall publish the following contract through metadata:

| Field | Required definition |
|---|---|
| `adapter_id`, `version` | Immutable implementation and semantic version used by the analysis |
| `metric`, `unit` | Measurement meaning and physical unit, such as consumed CPU cores, working-set bytes, operations/second or bytes/second |
| `entity_scope` | Canonical entity type, historical membership and permitted node, shard, cluster or pool aggregation |
| `source_mapping` | Metric fingerprints/definitions, inventory fields and entitlement requirements |
| `capacity_basis` | Nominal, provisioned and usable capacity, including reserved/system capacity and applicable constraints |
| `validity_policy` | Sampling, sparse-value reconstruction, heartbeat, staleness and missing-input rules |
| `aggregation_policy` | Concurrent aggregation, weighting, counter conversion and valid population rules |
| `saturation_evidence` | Throttling, queueing, dropped work or other registered signals that limit interpretation |
| `candidate_support` | Supported configuration changes, calibration evidence and unsupported comparisons |

Kubernetes resource requests, limits, node allocatable capacity and observed consumption shall remain distinct fields. A change in requests shall not be represented as a reduction in paid infrastructure. Memory capacity analysis shall use the adapter's defined working-set or reservation measure rather than silently equating every reported memory value with reclaimable memory. Storage adapters shall distinguish occupied bytes, usable space, throughput and IOPS.

### Capacity measures

An adapter's measurements are capacity measures of the cost engine (R2), never PromQL series: the cost engine reads the adapter's source samples from metric storage through the storage reader, without the PromQL evaluator, and builds each entity's **validity intervals**.

| Measure | Meaning | Example |
|---|---|---|
| `costql:demand:<metric>_<unit>` | Observed consumption | `costql:demand:cpu_cores{entity_id="res-cassandra-prod"}` |
| `costql:capacity:<metric>_<unit>` | Historical usable provisioned capacity | `costql:capacity:cpu_cores{entity_id="res-cassandra-prod"}` |
| `costql:utilisation:<metric>_percent` | 100 × demand ÷ capacity over the intersected intervals of one entity | `costql:utilisation:cpu_percent{entity_id="res-checkout-prod"}` |

| Rule | Behaviour |
|---|---|
| Interval | A sample at `s` holds its value over `[s, next sample)`, cut at `s` + the adapter's declared maximum gap (`validity_policy`); after the gap the entity's time is unknown, not carried |
| Entity | One series per `entity_id`, whatever its other labels do: a label that changes mid-window (an owner, a `censoring` state) never splits the entity. The result carries `censoring`, the most severe state among the intervals it used (`censored` > `unknown` > `potentially_censored` > `unconstrained`), and the entity's business labels of §12 |
| Statistics | §15 FN56, FN57, FN60, FN76: over each interval's valid elapsed time inside the window, whatever the adapter's cadence or the chart's step. An hourly adapter's 100-core hour is a 100-core peak at any step; demand of 90 against capacity of 80 in one interval is a 10 shortfall whatever the other intervals hold |
| The intervals themselves | An instant query of the bare range, `costql:demand:cpu_cores{…}[$__range]`, returns the entity's intervals in the window as a matrix: a point at each interval's start; `cost.intervals` gives each interval's end and `censoring` (C20.5) |

Example: nine valid hours at 40 cores and one at 100 under another `censoring` label give one series: exceedance fraction above 80 of 0.1, peak 100, median 40; 21 hours at 20% and one at 80% under another label set give an average utilisation of (21 × 20 + 80) ÷ 22 = 22.73%.

Historical entity membership shall be resolved through the shared identity and classification model. A selection by business tag shall select the same authorised entity intervals for cost, capacity and activity operands. Names and matching tag strings alone shall not establish a join. Each result shall retain unmapped entities and unsupported dimensions in quality metadata.

### Observation validity and statistics

The request's window defines the entire observation interval (§13). The adapter's cadence sets the analytical resolution; `step` controls chart output. Increasing the display step shall not remove an observed peak or alter a completed capacity assessment. If stored observations cannot support the requested analysis, return `INSUFFICIENT_OBSERVATIONS` or an explicitly unknown exploratory result.

Sparse, changed-only telemetry shall be reconstructed into validity intervals using the adapter's heartbeat and staleness rules. A value that remains unchanged is not missing. A value shall not be carried across an unobserved outage indefinitely. Time-weighted means and quantiles shall weight valid elapsed time rather than the number of arriving updates. Results shall expose valid, unknown and excluded durations separately.

For a shared pool, aggregate simultaneous compatible observations before computing its percentile or peak. Preserve per-node and per-shard evidence so that an aggregate cannot conceal a hotspot. CPU capacity across different hardware families shall require a supported calibration when comparing candidate performance; equal core counts alone shall not establish equivalence.

The peak (FN57) shall return the maximum valid observation and its timestamp. The time-weighted quantile (FN56) shall report its method, weighting and approximation information. Exceedance (FN60) shall expose the fraction and duration of valid time above the threshold, longest continuous breach, unknown duration and breach intervals. An unknown interval interrupts proof of a continuous breach and shall remain visible.

Every demand result shall identify whether consumption is unconstrained, potentially censored, demonstrably censored or unknown. Material throttling, dropped requests, exhausted queues or missing capacity inputs shall prevent a definitive rightsizing result unless a validated model explicitly accounts for them. A quiet period selected by the user shall not silently trigger a longer history query. Policies may reject insufficient history and explain the required evidence.

### Capacity policies and candidate constraints

A published policy shall define its owner, version, eligible workload classes, minimum evidence coverage, target utilisation, business SLOs, growth assumptions and tolerated failures. It shall also define minimum replicas, quorum/placement requirements, maintenance and recovery load, allowed hardware, scaling behaviour and contractual constraints. These are workload requirements, not universal defaults.

Each candidate shall be evaluated across all required dimensions. Passing CPU screening cannot compensate for insufficient disk, memory, network, IOPS, replica placement or recovery capacity. The assessment shall record each constraint as `pass`, `fail`, `unknown` or `not_applicable`, with its evidence and limiting resource. Unknown mandatory constraints shall prevent `validated` status.

Failure scenarios shall specify the affected nodes or failure domains and the resulting redistribution of work. Policies shall distinguish a single-node loss, an availability-zone loss and maintenance overlap. Growth and repair headroom shall have explicit meanings so the engine does not add the same reserve twice. Stateful adapters shall model only supported operations; unsupported bootstrap, repair or rebalancing behaviour shall be exposed as a limitation rather than replaced with a generic CPU multiplier.

The candidate set shall consist of eligible purchasable or provisionable configurations. A fractional theoretical reduction in cores is descriptive headroom until a feasible configuration realises it. Excess capacity shall therefore remain a capacity result, not a cash-saving result.

### Chronological replay and peak requirements

Scenario evaluation shall replay chronological demand against the candidate's usable-capacity timeline. A sorted demand-duration curve may explain peak frequency, but cannot establish scaling feasibility because it removes event order.

An autoscaling scenario shall specify trigger measurements, thresholds, decision cadence, provisioning delay, readiness, warm-up, maximum/minimum sizes, cooldown and scale-down behaviour. Candidate capacity becomes usable only when the modelled resource is ready. Stateful changes shall include supported data movement and recovery effects. Missing provisioning or workload calibration shall yield an unvalidated candidate.

Where buffering is permitted, replay shall track arrivals, service capacity, queue backlog, queue limits, dropped or deferred work and recovery after a peak. Short excess demand is not harmless merely because average utilisation is low. The assessment shall apply the workload's permitted latency, backlog and loss constraints. When no validated latency model exists, report a capacity proxy and withhold a claim that the latency SLO is satisfied.

Initial state shall be supplied explicitly. If replay requires auxiliary warm-up observations, the job request shall declare their bounds and purpose. They shall not change the selected observation interval or its reported totals. The analysis manifest shall record both the selected interval and any auxiliary inputs.

### Analysis lifecycle and query behaviour

Candidate evaluation shall run as an explicit PulsusIX analysis job (OD5, OD9) over PulsusDB series. A job request shall accept a resource selection, the observation range, a `cost_execution_manifest_id`, analytical cadence, policy/scenario versions and requested analysis type. Pricing and financial comparison assumptions shall be explicit. The service shall resolve and freeze these inputs before execution and return an `analysis_id` with status `queued`.

| State | Behaviour |
|---|---|
| `queued` | Inputs validated and pinned; waiting for execution; no assessment is queryable |
| `running` | Execution underway; progress and coverage available; partial outputs are not completed recommendations |
| `completed` | Immutable outputs published atomically with evidence, constraints and provenance |
| `failed` | Execution failed; structured error and retained input manifest available |
| `cancelled` | Cancellation confirmed; no partial result may appear as a completed assessment |

PulsusIX shall expose status, progress, errors and the completed result manifest, and shall accept cancellation of queued or running work. A completion/cancellation race shall return the committed terminal state. Terminal results are immutable; retry or revised inputs create a new analysis linked to its predecessor. Idempotency keys shall prevent accidental duplicate submissions.

FN58, FN59, FN61, FN62 and FN63 are PulsusIX results of a completed compatible analysis. Resource scope, selected entity intervals, observation bounds, policies, scenarios and requested dimensions shall match. A PulsusDB query never enqueues an analysis.

The PulsusIX results are required capacity, excess capacity, capacity shortfall, candidate capacity and capacity risk. Whole-period assessments use the whole observation interval. Candidate timelines may be resampled for display, preserving extrema and breach evidence. The query shall not recompute recommendations independently for each chart point.

### Assessment and benefit outputs

A completed analysis shall expose a typed record/frame with the following fields:

| Field group | Required content |
|---|---|
| Identity and context | `analysis_id`, `candidate_id`, entity identities, observation bounds, snapshot and classification/allocation versions |
| Model inputs | Adapter, policy, scenario, price and activity-definition versions; cadence and calibration references |
| Capacity | Provisioned, required, candidate, surviving, excess and shortfall quantities, each with metric, unit and scenario |
| Evidence | Coverage durations, saturation state, observed peak/time, quantiles, breach intervals and limiting constraints |
| Decision | `feasible`, `infeasible` or `unvalidated`, constraint results, explanation and validation requirements |
| Economics | Baseline/candidate cost, selected benefit class, comparison period, currency, recurring amount and one-time costs |
| Freshness | Completion time and changes to relevant inputs since completion; historical results remain immutable |

PulsusIX projects the registered fields. Capacity risk shall report observed or modelled failures under the named scenario, not a probability of future failure. A historical assessment whose resource state has changed shall be marked stale for a current operational decision without rewriting its original conclusion.

Savings potential shall distinguish three outcomes. `cash_recurring` is avoidable recurring expenditure under the candidate and its contractual terms. `capacity_reclaimed` is a physical quantity available for other work. `future_avoided` is expenditure avoided at an explicitly identified future event or comparison period. The latter shall retain the demand and purchasing assumptions that make it conditional. These outcomes shall not be added together as one savings total.

The financial model shall price all affected compute, storage, network and licence components, including dependencies and minimum purchasing increments. Existing commitments shall be represented as continuing obligations unless an evidenced cancellation, transfer or reuse changes them. Reducing an allocated share of owned infrastructure shall not automatically reduce cash expense. A candidate may reclaim capacity while delivering zero immediate cash benefit.

One-time migration/change cost shall be separate from recurring benefit. Payback shall be returned only when a compatible benefit and cost model support it. No function silently annualises a short observation period. Alternatives affecting the same resource are mutually exclusive; summing their savings shall fail unless the assessment set represents a feasible combined plan. Simulated baseline, candidate and delta-cost timelines are read from completed analyses. Wasted cost is supported avoidable recurring cash cost and is unavailable for descriptive idle observations.

### Worked CPU screening example

The following fixture is synthetic. Twelve nodes each provide 16 usable CPU cores across three equal availability zones. Concurrent observed demand has median 30 cores and peak 112 cores. The policy requires surviving one whole-zone loss while keeping CPU utilisation at or below 80% at that observed peak.

| Candidate | Normal capacity | Capacity after one equal-zone loss | Peak utilisation after loss | CPU screening result |
|---|---:|---:|---:|---|
| 12 nodes × 16 cores | 192 cores | 128 cores | 87.5% | Fail |
| 9 nodes × 16 cores | 144 cores | 96 cores | 116.7% | Fail |
| 15 nodes × 16 cores | 240 cores | 160 cores | 70% | Pass |

The required surviving capacity for this screening calculation is 112/0.8 = 140 cores. Median utilisation of the existing cluster is approximately 15.6%, yet its surviving capacity does not meet the stated CPU requirement. The fifteen-node candidate passes only this CPU screening. Replica placement, storage, memory, workload redistribution, recovery and latency must still be evaluated. These figures do not constitute a production resize recommendation.

### Forecast, budget and commitment prerequisites

Forecasting is PulsusIX's (OD5): it shall require a completed matching forecast analysis, with its training history and output interval recorded by the analysis. The result shall identify model version, training coverage, seasonality assumptions, prediction intervals and validation evidence. Insufficient selected history shall return an evidence error. Provider corrections and missing sources shall not be treated automatically as changes in workload demand.

Budgets are PulsusIX's (OD5). Budget records shall contain an approved owner, business scope, currency, cost basis, amount and period; actual spend is read with an instant query whose window runs from the budget period start. Remaining budget may be negative; utilisation is unknown for a non-positive budget.

Commitment metrics shall require the applicable provider/internal contract definition, eligibility rules, purchase quantity, covered usage, effective dates and compatible units. `costql:commitment_utilisation` measures used eligible commitment relative to purchased commitment; `costql:commitment_coverage` measures covered eligible usage relative to all eligible usage. Financial discounts alone do not establish either denominator. Missing contract evidence returns unknown, and all results retain the contract version.

### Acceptance examples

| Fixture | Required result | Served by |
|---|---|---|
| Sparse unchanged CPU with valid heartbeats | Duration remains valid; quantiles do not weight the number of transmitted updates | PulsusDB, M3 |
| Short spike with hourly chart step | Analytical peak and breach remain; display resampling cannot erase them | PulsusDB, M3 |
| Two nodes peaking at different times | Pool analysis uses simultaneous demand, not the sum of individual maxima | PulsusDB, M3 |
| Saturated source without offered-work evidence | Demand is censored; unsupported definitive rightsizing is withheld | PulsusIX |
| CPU pass but mandatory disk constraint failure | Candidate is infeasible, with the disk evidence retained | PulsusIX |
| Synthetic three-zone fixture above | Twelve and nine nodes fail CPU screening; fifteen pass CPU screening only | PulsusIX |
| Smaller Kubernetes requests without node removal | Reclaimed scheduling capacity may increase; immediate cash savings remain zero | PulsusIX |
| Missing or running analysis | No job is launched and no completed recommendation is returned | PulsusIX |
| Different display step with the same completed analysis | Assessment and economics remain identical; only timeline presentation changes | PulsusIX |
| Updated policy or resource scope with an old analysis | Context mismatch reported; no silent substitution | PulsusIX |
