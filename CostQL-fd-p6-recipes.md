> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 6: the dashboard query catalogue

**Version:** 1.9, 12 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds §19, except the savings-loop recipes C47–C53, which are in part 7. Every recipe is a query in PromQL's syntax sent to `/api/v1/query` (an instant recipe) or `/api/v1/query_range` (a range recipe), with the cost parameters of §13; its cost nodes are evaluated by the cost engine (§14) and its metric operands joined by the combining layer (§16).

## 19. Dashboard query catalogue

The following recipes define the required dashboard behaviour and the acceptance queries. Source values, entity IDs, activity definitions, allocation views and policy IDs are fixture names. A pinned time (`@` and Unix seconds) or a month printed in a recipe, in this part or part 7, is the worked value of the period the reader selects, which PulsusIX computes from the selection as the request's comment says (C07.1, C08.2, C09.1, C49.3, C51, C52.2: each month's end, the fix date, the feed's cutoff); a dashboard panel takes the month from its variables as part 8 states; deployment adapters shall map the customer's data to the registered schema. These examples do not assert that an integration already exists.

Currency, classification, allocation view, source snapshot, evidence quality and coverage shall be visible in the panel and export. Different currencies shall never be stacked together.

### The savings loop

The owner's goal: "Ultimately it needs to lead to cost reduction". The evidence gathered for it (the research note in `plans/CostQL/research/`, a study of how a leading monitoring vendor's cost features are used) credits savings to five steps, in this order, and credits budgets, forecasts and reports alone with none. Every recipe below names the step it serves, the action it leads to and the evidence it gives the owner; a recipe that leads to no action is marked **reporting only**.

| Step | What happens | PulsusDB (the queries) | PulsusIX (the workflow) |
|---|---|---|---|
| 1 Owner | Every amount has an owner; shared cost is split, including by a usage metric | Tag, business and mapped labels (§12); allocation views with idle split into workload idle and cluster idle (§9, R2); the coverage queries (§12) | The ownership catalogue, tag and allocation-policy drafting and approval |
| 2 Detect | A change worth acting on is found | Spikes on the bill (C44, two to three days late, against the prior seven days or the same weekday) and on usage priced in minutes (C50 compute, C53 AI tokens); cost growth against traffic growth (C47) | Thresholds, alert routing, anomaly records and their resolution reasons |
| 3 Explain | The owner sees why, from their own telemetry | A change split into usage and price effects (C52); cost against the owner's metrics and non-billing signals (C13–C17, C35, C40, C48); capacity series (C19–C23) | Evidence packs and dashboards built from those queries |
| 4 Act | A change is chosen and made | Ranked candidates with their amounts (C04, C10, C25, C26, C49; C45's on-demand hot spots and least-used commitments) and guard-rails (C28) | Recommendation state (open, in progress, completed, dismissed with reason), tickets, automation, the saving estimate |
| 5 Verify | The saving is measured against its estimate | Before and after a fix date, credited per unit of demand (C51); estimate against bill (C50, C53) | The estimate stored with the ticket, the comparison and sign-off |

Recipe index, in loop order:

| Step | Recipe | Action it leads to | Evidence it gives the owner |
|---|---|---|---|
| 1 | C06 spend by team; C32 by cost centre and product | Each owner reviews their own number | Their total, and unresolved ownership as its own group |
| 1 | C29 accounts without usable ownership; C30 ownership-state shares; C31 tag disagreements | Fix tags or classification rules | The amount with no owner, by account and by state |
| 1 | C11, C12 allocated cluster and namespace cost | Owners of over-requesting workloads reduce requests; platform owners remove unrequested capacity | Workload idle and cluster idle as separate categories (C12) |
| 1 | C46 cost per customer | Price or contract review for unprofitable customers | Cost and cost per 1,000 of the customer's requests |
| 2 | C44 daily spikes | Open an investigation for the owner | The day, its amount and its seven-day baseline |
| 2 | C47 cost growth against traffic growth | Investigate a service whose cost grows faster than its traffic | Both growth rates for the service |
| 2 | C50 minutes-old estimate | Catch a usage spike within the hour instead of after the bill | Usage × the bill's own price, labelled an estimate |
| 2 | C07 change since last month | Investigate the largest changes | Change by service and region |
| 2 | C53 AI cost now, per model | Stop a runaway agent or switch model within the hour | Tokens counted × the bill's price per token, labelled an estimate |
| 3 | C13, C14, C15, C16, C35, C40 unit costs | Optimise the route, cluster or model whose unit cost rose | Cost per request or operation beside the volume |
| 3 | C48 cost of a non-billing signal | Remove cross-zone traffic or hot code paths | Bytes crossing zones, or CPU by function, priced from the bill |
| 3 | C52 change drivers | Act on a usage rise; take a price rise to procurement | The change split into usage and price effects |
| 3 | C17 deployment efficiency | Revert or fix a deployment that raised cost | Cost, activity and utilisation over the same hours |
| 3 | C08 storage unit cost; C38, C39, C42 AI unit costs | Change storage class, model, caching or purchase channel | Price per unit, cache-hit rate, the cheaper channel |
| 3 | C19, C20, C21, C22, C23, C34 capacity and utilisation | Rightsize, or schedule work into quiet hours | Demand against capacity, peaks, breaches, the limiting resource |
| 4 | C04, C10 most expensive resources | Rightsize, migrate or delete the top entries | Each resource's cost, with its identity and region |
| 4 | C25 idle cost; C26 clusters to investigate first | Remove idle capacity, starting with the largest | Idle amount and the ranked list (PulsusIX adds savings and constraints) |
| 4 | C45 commitment use and coverage; C49 expirations and unused commitment by hour | Buy, resize or let lapse a commitment; move flexible jobs into unused hours; standardise instance types before committing | Utilisation, coverage, what expires in 30 days, the hours a commitment goes unused |
| 4 | C18 estimated VM rate; C41 API keys by AI spend | Stop or resize VMs; limit or revoke a key | The estimated rate; the keys and their owners |
| 4 | C28 capacity shortfall | Do not cut below the required capacity | Shortfall against available capacity |
| 5 | C51 realized saving | Close the ticket, or reopen it when the saving fell short | Cost before and after the fix date; the part credited is usage saved per unit of demand, against the estimate |
| — | C01, C02, C03, C05, C09, C37 spend by provider, region, service, category, basis and AI model; C43 budget and forecast | Reporting only | — |

### Tags first, untagged always shown

Owner decision OD24 (2026-12-12), asked "Should cost charts always group by tags, with an 'untagged' bar always shown?": "sure that's good".

| Rule | Behaviour |
|---|---|
| Default grouping | A recipe that charts spend by owner groups by the engineers' resource labels: a mapped tag label of §12 (`team`, `project`, `customer`). Business classification (`"business:…"`) and raw tags (`"tag:…"`) stay available, as C31 and C32 use them |
| The untagged series | Grouped by a mapped label, every row with no value for it falls into one series whose label value is `(untagged)`: `{team="(untagged)"}` GBP 5 beside `{team="pay"}` GBP 10. It applies to every chart grouped by a tag: money, quantities and the counters of a companion panel. Money: the series is always returned, and a fully reported selection in which every row is tagged shows it as `"0.00"` in each currency of the chart. A quantity: the same per unit, so 200 requests all tagged `pay` show `(untagged)` 0 requests. A companion's counter (C40.2): a series with no value for the label is shown as `(untagged)`, with no zero added; in a cost ÷ counter division such a series meets no cost series and is listed in `cost.unknown` ("A unit cost" below). An unreported window has no point. Grouped by a raw tag or business label, each untagged state that occurs is its own series with the value `(untagged)` and its state companion (§12); when none occurs in a currency (or unit) of a fully reported selection, it has one `(untagged)` series at 0 with no state companion: C32 with GBP 10 for cost centre `cc` and product `p` returns that GBP 10 and `{"business:cost_centre"="(untagged)", "business:product"="(untagged)"}` GBP 0. C31 and C32 are those advanced views |
| Never spread | No recipe moves untagged spend into tagged groups. Only an allocated name under a stated `cost_allocation_view` does (C11, C12, C32, C34, C46.3, C46.4, each saying so), and its unallocated residual is still its own series (§9) |
| A unit cost | A cost ÷ counter panel returns, beside the prices, the spend of every group of the same grouping as money (`cost_kind="money"`), the `(untagged)` group included and `"0.00"` when every row is tagged; the untagged price is unknown, listed in `cost.unknown`, and never computed against unlabelled requests, which form no `(untagged)` counter group (C40.1, C46.2, C46.4) |
| Checked | `parse-check/contract_check.py` refuses a recipe whose grouping holds a tag label and whose selector or an `and`/`unless` on that label removes the untagged rows, which spreads them without an allocation view, or whose unit-cost panel lacks the untagged money series; §1 of the self-check runs every such recipe on a fully tagged selection and on a row with no tag |

### Recipe execution rules

0. Every request in a code block is marked on the line above it, `# request <id> <endpoint>`, and is the text from that mark to the next mark, the next definition or the end of the block; it is sent, and parsed, whole. `NAME = expr` lines are definitions written into the requests after them; they are never sent alone.
1. A **range** recipe is a range query whose cost leaves use `[$__interval]` (equal to `step`), so each point covers its own step, and whose `start` is one step after the first day charted (§13 "Point stamp and grid"). An **instant** recipe is an instant query at the end of the selected period whose cost leaves use `[$__range]`. Suggested periods are UI presets resolved to explicit instants before the request; a calendar period is one instant query per interval (OD8). Display resolution shall not alter an instant total.
2. Financial facts retain their source grain. An operational window that cuts a charge fails under `strict` (§13 rule 1); a daily charge shall not silently become measured hourly expenditure.
3. Allocated cost recipes require `cost_allocation_view`. Each view contains mutually exclusive recipients and explicit idle or unallocated residuals. Parent cost and allocated child cost shall not be added together.
4. Entity, group and time matching are checked before a ratio is evaluated (§14). Unknown cost, missing activity or a zero denominator produces a missing point with a reason. Whole-period unit cost is total eligible cost divided by total eligible activity.
5. For the cluster examples, `res-cassandra-prod` is one canonical database-cluster entity. Its adapter defines eligible node membership and concurrent aggregation. A selection shall not include both a parent aggregate and its constituent nodes in the same additive population.
6. Cluster allocation fixtures expose the canonical recipient `entity_id`; `cluster` is its display label. The fixture registry resolves application and route IDs within their declared owning scope. Display names alone do not establish joins.

### Savings-loop recipes

C47–C53 are in part 7 (`CostQL-fd-p7-savings-recipes.md`).

### Cloud and infrastructure expenditure

| ID | User question and chart | Release and required data | Request |
|---|---|---|---|
| C01 | Where is expenditure going? Stacked amount bars by provider | R1; effective cost | Previous 90 days; range; daily step |
| C02 | Which regions are expensive? Regional stacked bars or area | R1; provider and region mapping | Previous 90 days; range; daily step |
| C03 | What do managed databases cost? Stacked bars by cloud service | R1; supported service categorisation | Previous 30 days; range; daily step |
| C04 | Which database resources cost most? Ranked top-20 bars | R1; resource identifiers | Previous calendar month; instant |
| C05 | What do storage and networking cost? Stacked category bars | R1; category mapping | Previous 30 days; range; daily step |
| C06 | Which teams own expenditure? Treemap or ranked bars | R1; approved business classification | Previous calendar month; instant |
| C07 | What changed since the previous month? Diverging change bars | R1; comparable complete scopes | Current month and baseline month; one instant query, both pinned |
| C08 | What is the average cost per billed storage unit? Unit-cost line | R1; matched storage cost/quantity | Previous 30 days; range; daily step where the storage rows are daily, else one instant query per month |
| C09 | How do list and contracted costs compare? Grouped amount bars | R1; both cost measures | Six complete calendar months; one instant query per month |
| C10 | Which resources have persistent spend? Resource-by-day heatmap | R1; resource identifiers | Previous 30 days; range; daily step |

```
# C01
# request C01.1 /api/v1/query_range range=90d step=1d
sum by (provider) (sum_over_time(costql:effective[$__interval]))

# C02
# request C02.1 /api/v1/query_range range=90d step=1d
sum by (provider, region) (sum_over_time(costql:effective[$__interval]))

# C03
# request C03.1 /api/v1/query_range range=30d step=1d
sum by (provider, cloud_service) (sum_over_time(costql:effective{service_category="Databases"}[$__interval]))

# C04: the top 20, each with the provider, region, ID and instance type of its latest ranked row (FN75)
# request C04.1 /api/v1/query
with_latest(
  topk(20, sum by (resource_key) (sum_over_time(costql:effective{service_category="Databases", resource_key!=""}[$__range]))),
  "provider", "region", "resource_id", "instance_type")

# C05
# request C05.1 /api/v1/query_range range=30d step=1d
sum by (provider, service_category)
  (sum_over_time(costql:effective{service_category=~"Storage|Networking"}[$__interval]))

# C06
# request C06.1 /api/v1/query
sum by (team) (sum_over_time(costql:effective[$__range]))

# C07, sent with known_zero: November and December, each pinned at its month's end, and the change, as three parts (FN70)
# request C07.1 /api/v1/query
compare(
  sum by (cloud_service, region) (sum_over_time(costql:effective[30d] @ 1796083200)),
  sum by (cloud_service, region) (sum_over_time(costql:effective[31d] @ 1798761600)))

# C08
# request C08.1 /api/v1/query_range range=30d step=1d
  sum(sum_over_time(costql:effective{cloud_service="Amazon S3", billing_currency="GBP",
    consumed_unit="GB-month", charge_category="Usage"}[$__interval]))
/ sum(sum_over_time(costql:consumed_quantity{cloud_service="Amazon S3", billing_currency="GBP",
    consumed_unit="GB-month", charge_category="Usage"}[$__interval]))

# C08, where the storage rows are monthly: one instant request per month, pinned at its end (November shown)
# request C08.2 /api/v1/query
  sum(sum_over_time(costql:effective{cloud_service="Amazon S3", billing_currency="GBP",
    consumed_unit="GB-month", charge_category="Usage"}[30d] @ 1796083200))
/ sum(sum_over_time(costql:consumed_quantity{cloud_service="Amazon S3", billing_currency="GBP",
    consumed_unit="GB-month", charge_category="Usage"}[30d] @ 1796083200))

# C09, both bars in one instant query per month, told apart by `cost_basis`; each month's window is that month (November shown)
# request C09.1 /api/v1/query
  sum by (provider) (sum_over_time(costql:list[30d] @ 1796083200))
or
  sum by (provider) (sum_over_time(costql:contracted[30d] @ 1796083200))

# C10: the 50 chosen once over the range, each with the labels of its latest row in the range (FN75)
# request C10.1 /api/v1/query_range range=30d step=1d
with_latest(
  topk_over_range(50, sum by (resource_key) (sum_over_time(costql:effective{resource_key!=""}[$__interval]))),
  "provider", "region", "resource_id", "instance_type")
```

C01-C02 shall retain an explicit unknown-region group and reconcile their complete group populations to the scoped total. C03-C04 select provider-classified managed databases; self-managed database clusters use C11. C05 category values come from source metadata rather than substring guesses about service names.

C06 groups by the mapped `team` label (OD24) and shows spend with no team as its `(untagged)` series; the business classification of the same spend is C31's and C32's. C04 and C10 rank by `resource_key` (§7) alone, so a resource that changed instance type stays one entry (GBP 60 before resizing and GBP 50 after rank as GBP 110, above a GBP 90 database) and two regional `db-prod` of GBP 60 and GBP 50 are two entries; `with_latest` (FN75) attaches the labels of each ranked resource's latest row among the rows it was ranked on, in the same request: a database last billed two days before the end keeps its type, type A billed at 08:00 then type Z at 16:00 shows Z, and a later GBP 1 transfer row of another service never blanks the type. C07 is one request with three parts (FN70): November, December and the change, from one read, so a service charged in one month only shows its confirmed 0 in the other where that month was observed (GBP 40 against nothing is +40), and a feed first observed in December shows its December total with no November or change. C08 is a cost per billed consumption unit for one GBP-billed storage population, not a catalogue price; the adapter shall constrain any additional SKU or storage-class dimensions required for comparability. Quantities billed in another currency cannot enter this denominator. C09 series are comparisons and shall not be stacked as additive cost. C10 bounds resource cardinality with a stable top 50 over the whole range.

### Applications, databases and unit economics

| ID | User question and chart | Release and required data | Request |
|---|---|---|---|
| C11 | What does each database cluster cost? Stacked bars by engine and cluster | R2; historical topology and full-cluster allocation | Previous 30 days; range; daily step; `cost_allocation_view=cluster-full-cost-v3` |
| C12 | Which Kubernetes namespaces consume cost? Stacked recipient bars | R2; published namespace-recipient allocation | Previous 30 days; range; daily step; `cost_allocation_view=k8s-full-cost-v3` |
| C13 | What is cost per API call by route? Unit-cost lines plus activity volume | R2; route attribution and a request counter | Previous seven days; range; hourly step; `cost_allocation_view=checkout-route-cost-v3` |
| C14 | What is cost per million Cassandra requests? Unit-cost line | R2; cluster costs and coordinator-operation definition | Previous 30 days; range; daily step; `cost_allocation_view=cluster-full-cost-v3` |
| C15 | What is cost per million Kafka messages? Unit-cost line | R2; cluster costs and defined ingress boundary | Previous 30 days; range; daily step; `cost_allocation_view=cluster-full-cost-v3` |
| C16 | Which region has the lowest cost per successful transaction? Comparison bars | R2; region-scoped service allocation and activity | Previous calendar month; instant; `cost_allocation_view=checkout-app-full-cost-v3` |
| C17 | Did a deployment change efficiency? Aligned cost, activity and resource panels | R2; deployment events and service identity | Previous 30 days; range; daily step; `cost_allocation_view=checkout-app-full-cost-v3` |
| C18 | What is the estimated VM expenditure rate? Currency-per-hour line | R2; resource intervals and historical rates | Previous seven days; range; hourly step |

```
# C11
# request C11.1 /api/v1/query_range range=30d step=1d
sum by (entity_id, db_engine, cluster)
  (sum_over_time(costql:allocated_effective{workload_type="database"}[$__interval]))

# C12
# request C12.1 /api/v1/query_range range=30d step=1d
sum by (entity_id, allocation_category) (sum_over_time(costql:allocated_effective[$__interval]))

# C13
# request C13.1 /api/v1/query_range range=7d step=1h
1000 * sum by (app_service, route)
  (sum_over_time(costql:allocated_effective{app_service="checkout", environment="production"}[$__interval]))
/ sum by (app_service, route)
  (increase(pulsus_http_requests_total{app_service="checkout", environment="production"}[$__interval]))

# C13, the activity volume beside it, on the same hourly windows
# request C13.3 /api/v1/query_range range=7d step=1h windows=C13.1
sum by (app_service, route) (increase(pulsus_http_requests_total{app_service="checkout", environment="production"}[$__interval]))

# C14
# request C14.1 /api/v1/query_range range=30d step=1d
1000000 * sum(sum_over_time(costql:allocated_effective{entity_id="res-cassandra-prod"}[$__interval]))
/ sum(increase(activity:cassandra_prod_coordinator_operations{activity_version="1"}[$__interval]))

# C14, the Cassandra requests beside the price, on its effective windows
# request C14.2 /api/v1/query_range range=30d step=1d windows=C14.1
sum(increase(activity:cassandra_prod_coordinator_operations{activity_version="1"}[$__interval]))

# C15
# request C15.1 /api/v1/query_range range=30d step=1d
1000000 * sum(sum_over_time(costql:allocated_effective{entity_id="res-kafka-prod"}[$__interval]))
/ sum(increase(activity:kafka_prod_ingress_messages{activity_version="1"}[$__interval]))

# C15, the Kafka messages beside the price, on its effective windows
# request C15.2 /api/v1/query_range range=30d step=1d windows=C15.1
sum(increase(activity:kafka_prod_ingress_messages{activity_version="1"}[$__interval]))

# C16
# request C16.1 /api/v1/query
  sum by (region) (sum_over_time(costql:allocated_effective{app_service="checkout", environment="production"}[$__range]))
/ sum by (region) (increase(activity:checkout_successful_operations{activity_version="1"}[$__range]))

# C16, the successful transactions per region beside the price
# request C16.2 /api/v1/query windows=C16.1
sum by (region) (increase(activity:checkout_successful_operations{activity_version="1"}[$__range]))

# C17, aligned panels
# request C17.1 /api/v1/query_range range=30d step=1d
sum(sum_over_time(costql:allocated_effective{app_service="checkout", environment="production"}[$__interval]))

# request C17.2 /api/v1/query_range range=30d step=1d windows=C17.1
sum(increase(activity:checkout_successful_operations{activity_version="1"}[$__interval]))

# request C17.3 /api/v1/query_range range=30d step=1d windows=C17.1
avg_over_time(costql:utilisation:cpu_percent{entity_id="res-checkout-prod"}[$__interval])

# C18
# request C18.1 /api/v1/query_range range=7d step=1h
sum by (provider, region)
  (cost_rate(costql:estimated{environment="production", resource_type="vm", cost_basis="contracted"}[$__interval], "hour"))
```

C11 shall include eligible compute, storage and shared components exactly once and disclose unavailable categories. C12's fixture assigns each namespace a canonical recipient entity_id; cluster and namespace names remain display metadata. Non-namespace idle/unattributed residual recipients receive distinct stable identities and explicit categories. Narrowing visibility shall not recalculate the approved allocation weights.

C13 reports average attributed cost per 1,000 attempted calls; without the factor it is cost per attempted call. The counter's adapter defines units, canonical service/route identities, resets and sample sufficiency. The window is the step (`$__interval`), and an hourly step over a daily allocation fails `UNSUPPORTED_TEMPORAL_GRAIN` unless the request adds `cost_grain_policy=modelled&cost_time_policy=uniform` (§13). The route view shall state its allocation driver. Request-weighted allocation shall not be described as measured route processing cost. A checkout cost billed in two currencies gives one price per currency against the one request count (§14 "Operators").

In C13–C16 an application or cluster billed in two currencies has one cost series per currency against one activity series, and the combining layer gives each its price: GBP 10 and USD 20 over 1,000 operations are GBP 10 and USD 20 per 1,000. C08 and C16 have no scale factor, so their prices carry `per="1"`: C08 at GBP 6 for two units is 3, C16 at GBP 24 for 120 operations is 0.2. C14 counts coordinator operations at the declared client-facing boundary, rather than adding replica operations. C15 counts one approved ingress boundary, excluding replication traffic. C16 counts successful logical operations under an explicit retry/deduplication definition. Each activity definition shall declare its result labels; the definitions in C14-C15 shall return the exact selected cluster population.

C17's activity and utilisation panels are sent after its cost panel with `cost_windows_from` (§16), so they cover that panel's effective windows: where the cutoff shortened a cost bar to 22 hours, the companion bars cover the same 22 hours, so GBP 22 stands beside 2,200 requests, not 2,400. C17 overlays deployment events without asserting causation. Companion latency and error panels use registered telemetry definitions with the same identity scope. C18 estimates the selected VM population and its registered metered components, with explicit coverage. It is an interval-average estimated rate. A contracted-rate estimate with missing contract data returns unknown coverage rather than falling back silently to list prices.

The C13 request in full:

```
# request C13.2 /api/v1/query_range range=7d step=1h
GET /api/v1/query_range
  ?query=<C13>
  &start=2026-11-01T01:00:00Z&end=2026-11-08T00:00:00Z&step=1h
  &cost_allocation_view=checkout-route-cost-v3
```

The allocation view must support the requested hourly financial grain. If it only contains daily amounts, the server shall require the modelled policy above or reject the operational hourly view. It shall not infer that hourly timestamps make the original allocation hourly evidence.

### Capacity utilisation and observed peaks

| ID | User question and chart | Release and required data | Request |
|---|---|---|---|
| C19 | How much provisioned CPU is used? Demand and capacity lines | R2; historical capacity and demand adapter | Previous 30 days; range; hourly step |
| C20 | Is capacity sized for rare peaks? Duration curve and percentile markers | R2; valid demand intervals | Previous 90 days; instant markers, and the observations as validity intervals, instant |
| C21 | When do peaks occur? Hour-of-week maximum-demand heatmap | R2; timestamped demand | Previous 90 days; range; hourly step |
| C22 | How often does demand exceed a threshold? Fraction bar and breach seconds | R2; comparable demand unit | Previous 90 days; instant; threshold in CPU cores |
| C23 | Which resource dimension is limiting? CPU/memory/storage/I/O small multiples | R2; adapter for each dimension | Previous 30 days; range; hourly step |

```
# C19, independent aligned series
# request C19.1 /api/v1/query_range range=30d step=1h
avg_over_time(costql:capacity:cpu_cores{entity_id="res-cassandra-prod"}[$__interval])

# request C19.2 /api/v1/query_range range=30d step=1h
avg_over_time(costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__interval])

# request C19.3 /api/v1/query_range range=30d step=1h
max_over_time(costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__interval])

# C20, instant markers, then the observations for the duration curve: each a validity interval of the entity (§18), with its
# `censoring`; every capacity statistic is over those intervals, weighted by elapsed time, one series per entity
# request C20.1 /api/v1/query
quantile_time_weighted_over_time(0.50, costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__range])

# request C20.2 /api/v1/query
quantile_time_weighted_over_time(0.95, costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__range])

# request C20.3 /api/v1/query
quantile_time_weighted_over_time(0.99, costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__range])

# request C20.4 /api/v1/query
max_over_time(costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__range])

# request C20.5 /api/v1/query
costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__range]

# C21, range query with step 1h
# request C21.1 /api/v1/query_range range=90d step=1h
max_over_time(costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[1h])

# C22
# request C22.1 /api/v1/query
exceedance_fraction_over_time(80, costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__range])

# request C22.2 /api/v1/query
exceedance_seconds_over_time(80, costql:demand:cpu_cores{entity_id="res-cassandra-prod"}[$__range])

# C23, repeat with each registered compatible metric
# request C23.1 /api/v1/query_range range=30d step=1h
max_over_time(costql:demand:iops{entity_id="res-cassandra-prod"}[$__interval])

# request C23.2 /api/v1/query_range range=30d step=1h
avg_over_time(costql:capacity:iops{entity_id="res-cassandra-prod"}[$__interval])

# C23, the shortfall: the largest excess of demand over capacity over the elapsed time both are valid in each hour, 0 when
# capacity was enough throughout, no point when no valid time overlaps (FN76)
# request C23.3 /api/v1/query_range range=30d step=1h
shortfall_over_time(costql:demand:iops{entity_id="res-cassandra-prod"}[$__interval], costql:capacity:iops{entity_id="res-cassandra-prod"}[$__interval])
```

C19 and C23 keep the intervals' extrema through `max_over_time` beside the time-weighted mean, whatever the step (§18 "Capacity measures"). C23 runs for CPU, memory, disk capacity, IOPS, storage throughput and network where the adapter supports them. Different dimensions have separate axes; cores, bytes and operations per second are not stacked.

C20.5 returns the entity's validity intervals over the 90 days in one instant request, each with its `censoring` (§18); there is no step, so no step cap. C20 weights observations by valid elapsed time. Its duration curve sorts demand only for presentation, in the client; scaling decisions retain chronological observations. Quantiles shall be calculated before display downsampling, and simultaneous node demand shall be aggregated before computing a cluster percentile.

C21 pivots hourly maxima into local weekday/hour cells in the client, preserving timezone-offset metadata. A percentile heatmap requires aggregation of the underlying valid observations, not percentiles of already-computed maxima. C22's breach table needs the demand intervals, read as C20.5; its two scalar results alone cannot tell one 30-minute breach from two of 15 minutes. C22 returns the fraction and the breached seconds; its breach-interval table is computed by PulsusIX from the demand series (OD9). Threshold 80 means 80 CPU cores in this fixture, not 80% utilisation.

### Resilience, candidate capacity and savings

These recipes are PulsusIX analyses (OD5, OD9). PulsusDB serves the series each one reads; the analysis, its constraints, breach intervals and savings are PulsusIX's. Candidate sets used for additive savings contain one selected, non-overlapping alternative per resource scope; competing configurations are never summed.

| ID | User question and chart | PulsusDB series it reads |
|---|---|---|
| C25 | How much idle spend is avoidable? Grouped total, idle and savings bars | C11's allocated cost for `res-cassandra-prod`, and its idle part over every idle category of the view (C25.1 below): GBP 20 workload idle and GBP 10 cluster idle give GBP 30; a complete allocation with no idle recipient shows GBP 0; with no allocation evidence there is no total and no point |
| C26 | Which clusters deserve investigation first? Ranked savings and constraint table | C11 across clusters, and the `costql:demand:cpu_cores` and `costql:capacity:cpu_cores` intervals per cluster, read as C20.5 |
| C28 | Are peaks exceeding required available capacity? Shortfall summary and breach timeline | C20's intervals and markers for `res-cassandra-prod`, `costql:capacity:cpu_cores` intervals over the same range, and C23.3's shortfall for CPU: 100 cores of demand for 15 minutes is a 20-core shortfall against 80 available and none against 120 |

```
# C25, the idle part of one entity's allocated cost over the selected range; 0 when its allocation has no idle recipient
# request C25.1 /api/v1/query
  sum(sum_over_time(costql:allocated_effective{entity_id="res-cassandra-prod", allocation_category=~"idle|workload_idle|cluster_idle"}[$__range]))
or
  sum(sum_over_time(costql:allocated_effective{entity_id="res-cassandra-prod"}[$__range])) * 0

# C25, the entity's whole allocated cost over the same range, beside its idle part
# request C25.2 /api/v1/query
sum(sum_over_time(costql:allocated_effective{entity_id="res-cassandra-prod"}[$__range]))
```

C25 shall label idle cost, cash savings, reclaimed capacity and future expenditure avoided separately. C26 retains limiting constraints, evidence quality, owner and implementation cost beside each rank. C28 distinguishes a point-in-time required-capacity assessment from replayed observed breach intervals. None of these changes infrastructure.

### Enterprise tags, ownership and correlation

| ID | User question and chart | Release and required data | Request |
|---|---|---|---|
| C29 | Which accounts lack usable ownership? Amount bars by ownership state | R1; business classification and state rules | Selected month; instant; pinned classification |
| C30 | How is net usage cost distributed by ownership state? Signed share bars | R1; declared charge population | Selected month; instant; same population across states |
| C31 | Where do billing, inventory and approved team labels differ? Provenance table | R2; historical resource matching | Selected month; instant; historical classification |
| C32 | How is spend distributed across cost centres and products? Hierarchical showback bars | R2; published allocation view | Selected month; instant; `cost_allocation_view=company-showback-v4` |
| C34 | What cost and utilisation belong to Payments databases? Aligned cost and CPU panels | R2; common historical cluster entities and recipient allocation | Selected 30 days; range; daily step; one `cost_execution_manifest_id`; `cost_allocation_view=cluster-full-cost-v3` |
| C35 | Which Payments applications have high cost per successful operation? Unit-cost bars | R2; business ownership, application allocation and activity definition | Selected month; instant; `cost_allocation_view=payments-app-full-cost-v3` |

```
# C29
# request C29.1 /api/v1/query
sum by (billing_account, "business_state:owner") (sum_over_time(costql:effective[$__range]))

# C30
# request C30.1 /api/v1/query
share(sum by ("business_state:owner") (sum_over_time(costql:effective{charge_category="Usage"}[$__range])))

# C31
# request C31.1 /api/v1/query
sum by ("tag:team", "resource_tag:team", "business:team") (sum_over_time(costql:effective[$__range]))

# C32
# request C32.1 /api/v1/query
sum by ("business:cost_centre", "business:product") (sum_over_time(costql:allocated_effective[$__range]))

# C34: the two queries of §12 "Temporal selection and join execution"

# C35
# request C35.1 /api/v1/query
  sum by (app_service) (sum_over_time(costql:allocated_effective{"business:team"="payments"}[$__range]))
/ sum by (app_service) (increase(activity:payments_successful_operations{activity_version="1"}[$__range]))

# C35, the successful operations per application beside the price
# request C35.2 /api/v1/query windows=C35.1
sum by (app_service) (increase(activity:payments_successful_operations{activity_version="1"}[$__range]))
```

C29 preserves absent, null, empty and value states and exposes unavailable classification evidence separately. C30 measures signed net usage-cost shares, including applicable corrections; it is not tag-compliance coverage. Individual shares may be negative or above 100% because credits remain signed, and a non-positive total gives no point. The tag-quality queries of §12 separately provide coverage of positive spend (positive rows only, on both sides, so GBP 100 tagged against a GBP −20 correction is 100%, not 125%) and resource-count coverage.

C31 highlights disagreements without assuming raw value inequality is an error: a normalisation rule can legitimately map several raw values to one approved team. C32 reconciles all recipient groups and residuals to its published pool.

C34 shall reuse the same effective canonical cluster IDs and membership intervals across panels; cluster names are display labels. Charges without verified resource links appear as unmatched cost outside the matched allocation view, not as zero-utilisation resources. C35's activity definition outputs `app_service` groups with the same historical Payments scope as the numerator.

### AI model expenditure

`team` is a tag mapped to a metric label by the tenant's label map (OD11). `llm_requests_total` stands for the application's own request counter.

| ID | User question and chart | Release and required data | Request |
|---|---|---|---|
| C37 | Which teams spend most on which AI models? Stacked bars by model family | R1; FOCUS 1.5 model properties; approved team classification | Selected month; instant |
| C38 | What does each model cost per million tokens, input against output, cached against not? Grouped bars | R1; token rows with direction and cache action | Selected month; instant |
| C39 | How much of each model's input is served from the prompt cache? Ratio bars | R1; token rows with cache action | Selected month; instant |
| C40 | What does AI cost per 1,000 application requests, per team? Unit-cost line | R1; label map; application request counter | Previous 30 days; range; daily step where the source grain is daily |
| C41 | Which API keys drive AI spend, and whose are they? Ranked bars, beside the AI total | R1; FOCUS 1.5 requester attribution | Selected month; instant |
| C42 | Is one model cheaper bought direct or through a cloud provider? Bars by provider | R1; model properties on both sources | Selected month; instant |

```
# C37
# request C37.1 /api/v1/query
sum by (team, model_developer, model_family) (sum_over_time(costql:effective{service_category="AI and Machine Learning"}[$__range]))

# C38
# request C38.1 /api/v1/query
1000000 * sum by (provider, model_id, token_direction, token_cache_action, billing_currency) (sum_over_time(costql:effective{charge_category="Usage", consumed_unit="Tokens"}[$__range]))
  / sum by (provider, model_id, token_direction, token_cache_action, billing_currency) (sum_over_time(costql:consumed_quantity{charge_category="Usage", consumed_unit="Tokens"}[$__range]))

# C39
# request C39.1 /api/v1/query
round_half_even(
  ( sum by (provider, model_id) (sum_over_time(costql:consumed_quantity{charge_category="Usage", charge_class="", consumed_unit="Tokens", token_direction="Input", token_cache_action="Read"}[$__range]))
    or sum by (provider, model_id) (sum_over_time(costql:consumed_quantity{charge_category="Usage", charge_class="", consumed_unit="Tokens", token_direction="Input"}[$__range])) * 0 )
  / (sum by (provider, model_id) (sum_over_time(costql:consumed_quantity{charge_category="Usage", charge_class="", consumed_unit="Tokens", token_direction="Input"}[$__range])) > 0), 12)

# C40
# request C40.1 /api/v1/query_range range=30d step=1d
  1000 * sum by (team) (sum_over_time(costql:effective{service_category="AI and Machine Learning"}[$__interval]))
  / sum by (team) (increase(llm_requests_total[$__interval]))
or
  sum by (team) (sum_over_time(costql:effective{service_category="AI and Machine Learning"}[$__interval]))

# C40, the requests per team beside the price, on its effective windows
# request C40.2 /api/v1/query_range range=30d step=1d windows=C40.1
sum by (team) (increase(llm_requests_total[$__interval]))

# C41, the ranking of identified API keys
# request C41.1 /api/v1/query
with_latest(
  topk(10, sum by (provider, billing_account, credential_id) (sum_over_time(costql:effective{service_category="AI and Machine Learning", credential_type="API Key", credential_id!=""}[$__range]))),
  "credential_name", "principal_name")
# C41, the AI total beside it, attributed or not
# request C41.2 /api/v1/query
sum(sum_over_time(costql:effective{service_category="AI and Machine Learning"}[$__range]))

# C42
# request C42.1 /api/v1/query
1000000 * sum by (provider, model_family, model_version, billing_currency) (sum_over_time(costql:effective{charge_category="Usage", consumed_unit="Tokens", token_direction="Output"}[$__range]))
  / sum by (provider, model_family, model_version, billing_currency) (sum_over_time(costql:consumed_quantity{charge_category="Usage", consumed_unit="Tokens", token_direction="Output"}[$__range]))
```

C38 and C42 keep `billing_currency` in both `by` lists, so each billing currency divides by its own tokens: GBP 6 for one million tokens and USD 9 for three million are GBP 6 and USD 3 per million. C38 and C42 are prices (`cost_kind="price"`, `unit="Tokens"`, `per="1000000"`), and C39 is a ratio of postings: cache reads over all input tokens, two different row sets (§14). A model with no cache reads has no numerator series; `or (… * 0)` supplies 0 from its input tokens, so 0 reads of 100 shows a 0 bar. C39 is rounded for display to 12 places by `round_half_even` (FN19), so it prints `"0.761904761905"` as the binding example does; other ratios print as ordinary PromQL numbers. C39's denominator is every input token, including rows with no cache action, as FOCUS's own cache-hit query defines it. C38, C39 and C42 are posting ratios (§13): answered at any step, with the crossing warning when a row crosses a window, and never read as an hourly price. C40 combines cost with a counter, so it is operational: it is answered when every cost row overlapping a window lies inside it, and fails at a step that cuts a charge period. C40's counter must be read with the same `[r]`, `@` and `offset` as its cost (§13 rule 2; the boundary example there is AT45). A team billed in two currencies has one C40 price per currency against its one request series (§14 "Operators"). C41 ranks only API keys with an identifier, so a GBP 50 row of type API Key with no `credential_id` never outranks key K at GBP 12; each ranked key's name and owner come from that key's own rows, so account A's credential 7 never brings account B's (FN75); all AI spend, attributed or not, stays in the C41 total (C41.2, AT39).

### Budgets, spikes, commitments and customers

Added at the owner's direction (2026-12-11) to cover the FOCUS use-case library's budgeting, anomaly, rate-optimisation and per-customer questions (§21 "FOCUS use-case coverage").

| ID | User question and chart | Release and required data | Request |
|---|---|---|---|
| C43 | Are we within budget, and where will the month end? Month-to-date bars, run-rate forecast, budget line | R1; billed cost; budgets and the forecast in PulsusIX (OD5) | Month to date: this month only, range, daily step `[1d]`, `gaps`; forecast: the last seven complete days, range, daily step, `known_zero` |
| C44 | Which day spiked? Daily spend against its trailing seven-day average, by sub-account | R1; effective cost | Previous 30 days; range; daily step |
| C45 | How well are commitment discounts used, and how much eligible usage do they cover? Utilisation and coverage bars | R1; FOCUS commitment discount columns, and `CommitmentProgramEligibilityDetails` (FOCUS 1.4 onwards) | Selected month; instant |
| C46 | What does each customer cost, and per 1,000 of its requests? Ranked bars and a unit-cost line | R1 for tagged cost, R2 for allocated shared cost; a `customer` tag mapped by the label map (OD11) and a per-customer request counter | Selected month; instant, and previous 30 days; range; daily step |

```
# C43, month to date: sent with the default `gaps` over the month, so every posted amount counts whatever each account's history
# start one step after the month's first day, end at the reporting cutoff, so only the month's days are bars; while no whole
# day of the month is reported (the 1st, before its cutoff) the range would end before it starts: PulsusIX sends no request
# and shows the month as not yet reported
# request C43.1 /api/v1/query_range range=month step=1d
sum by (sub_account) (sum_over_time(costql:billed[$__interval]))

# C43, forecast rate: sent with cost_fill_policy=known_zero over the last seven complete days, for the budget's scope named by
# equality matchers, so a quiet week is seven found zeros; PulsusIX averages the seven only when all have points
# request C43.2 /api/v1/query_range range=7d step=1d
sum by (sub_account) (sum_over_time(costql:billed{sub_account="payments-prod"}[$__interval]))

# C44, sent with cost_fill_policy=known_zero on a grid at midnight UTC: a day's spend over the average
# of the seven days before it, zero-spend days included; a day above 1.5 times a positive baseline, or 500 above a zero or negative one, is a spike, only once all seven days are known; the point is the day's spend
D7  = sum by (sub_account) (sum_over_time(costql:effective[1d]))
B7  = baseline(D7, 7, "1d")
# request C44.1 /api/v1/query_range range=30d step=1d
  D7
and ( (D7 > 1.5 * B7 and B7 > 0)
      or (D7 - B7 >= 500 and B7 <= 0) )

# C44, the seven-day baseline beside the flagged days, by sub-account and currency (FN74)
# request C44.3 /api/v1/query_range range=30d step=1d
B7

# C44, weekly form, sent like C44 with known_zero: usage only, against the same weekday on the four weeks before, flagged only when
# 50% above that baseline B and at least 500 above it; the point is the day's spend
D   = sum by (sub_account) (sum_over_time(costql:effective{charge_category="Usage"}[1d]))
B   = baseline(D, 4, "7d")
# request C44.2 /api/v1/query_range range=30d step=1d
  D > 1.5 * B
and
  D - B >= 500

# C44, the weekly form's baseline beside its flagged days
# request C44.4 /api/v1/query_range range=30d step=1d
B

# C45, utilisation of each commitment: the used part of its cost
# request C45.1 /api/v1/query
  ( sum by (commitment_discount_id) (sum_over_time(costql:effective{commitment_coverage_state="covered"}[$__range]))
    or sum by (commitment_discount_id) (sum_over_time(costql:effective{commitment_coverage_state=~"covered|unused"}[$__range])) * 0 )
/ sum by (commitment_discount_id) (sum_over_time(costql:effective{commitment_coverage_state=~"covered|unused"}[$__range]))

# C45, coverage of eligible usage, per provider; a provider with usage of unknown eligibility has no point
# request C45.2 /api/v1/query
  ( ( sum by (provider, billing_currency) (sum_over_time(costql:effective{charge_category="Usage", commitment_coverage_state="covered"}[$__range]))
      or sum by (provider, billing_currency) (sum_over_time(costql:effective{charge_category="Usage", commitment_coverage_state=~"covered|eligible_uncovered"}[$__range])) * 0 )
    unless on (provider, billing_currency)
      (sum by (provider, billing_currency) (count_over_time(costql:effective{charge_category="Usage", commitment_coverage_state=""}[$__range])) > 0) )
/ sum by (provider, billing_currency) (sum_over_time(costql:effective{charge_category="Usage", commitment_coverage_state=~"covered|eligible_uncovered"}[$__range]))

# C45, on-demand hot spots: eligible usage no commitment covers, by region and instance type, largest first
# request C45.3 /api/v1/query
topk(10, sum by (region, instance_type) (sum_over_time(costql:effective{charge_category="Usage", commitment_coverage_state="eligible_uncovered"}[$__range])))

# C45, least-used commitments: unused spend per commitment, largest first; by utilisation, bottomk(10, …) of the utilisation form above
# request C45.4 /api/v1/query
topk(10, sum by (commitment_discount_id) (sum_over_time(costql:effective{commitment_coverage_state="unused"}[$__range])))

# C45, effective savings rate per provider, in percent: what commitments and negotiated prices saved against list, unused commitment included
# request C45.5 /api/v1/query
discount_pct(sum by (provider) (sum_over_time(costql:list{charge_category="Usage", commitment_coverage_state!="unused"}[$__range])),
             sum by (provider) (sum_over_time(costql:effective{charge_category="Usage"}[$__range])))

# C46, cost per customer, unresolved ownership kept as its own group
# request C46.1 /api/v1/query
sum by (customer) (sum_over_time(costql:effective[$__range]))

# C46, cost per 1,000 of each customer's requests
# request C46.2 /api/v1/query_range range=30d step=1d
  1000 * sum by (customer) (sum_over_time(costql:effective[$__interval]))
/ sum by (customer) (increase(app_requests_total[$__interval]))
or
  sum by (customer) (sum_over_time(costql:effective[$__interval]))

# C46, allocated form (R2, `cost_allocation_view=customer-shared-cost-v1`): shared cost split to customers by the view
# request C46.3 /api/v1/query release=R2
sum by (customer) (sum_over_time(costql:allocated_effective[$__range]))

# request C46.4 /api/v1/query_range range=30d step=1d release=R2
  1000 * sum by (customer) (sum_over_time(costql:allocated_effective[$__interval]))
/ sum by (customer) (increase(app_requests_total[$__interval]))
or
  sum by (customer) (sum_over_time(costql:allocated_effective[$__interval]))
```

C43 sums every charge category in the budget's scope, tax and credits included: GBP 100 usage, GBP 20 tax and a GBP −5 credit are GBP 115 against the budget. C43 serves the series; the budget, the month-to-date total and the run-rate forecast are PulsusIX's (OD5), and the forecast uses only days up to `cost.complete_until` (§13), so a delayed bill lowers the days counted, not the daily rate. Month to date and the forecast are two requests. Month to date uses `gaps`, so it shows everything posted: account A at GBP 10 a day for ten days and account B joining on day 8 at GBP 5 a day is GBP 115, over a GBP 100 budget, never 45; the response's coverage vector discloses that B has no history before day 8. The forecast request covers the last seven complete days under `known_zero`, so a day on which any account of the scope was not yet observed has no point, and the rate is always seven complete days, across the month start in its first days: day 1 at GBP 70 after six zero days is GBP 10 a day, after six GBP 70 days GBP 70 a day. With fewer than seven known days PulsusIX shows no forecast yet, and month to date only. Because the forecast selector names the budget's sub-account, a week with no charges is seven reported zeros: GBP 70 on day 1 and nothing after gives a rate of 0 and a month-end forecast of GBP 70. How the four-day case is reached: the forecast request covers the seven days before day 5; the three days before the source's first reported period lie outside its observation range, so `known_zero` does not fill them and they return no point; PulsusIX counts four days with points, fewer than seven, and shows no forecast. Had those three days been reported with no posting, they would return `"0.00"`, seven days would be known, and the rate would be 280 ÷ 7 = GBP 40 a day. Example: GBP 10 a day for the first 10 complete days of a 31-day month against a GBP 300 budget is GBP 100 to date and a forecast of GBP 310, GBP 10 over. C44's weekly form compares a day with the same weekday on each of the four weeks before, over usage only (taxes, credits and purchases left out), and flags only a rise of 500 or more in the series' own currency (each sub-account and currency is its own group), so a regular Monday peak is not a spike: Mondays of GBP 300 and other days of GBP 100 give a Monday baseline of 300, where the seven-day form scores 300 ÷ 128.57 = 2.33; a sub-account going from GBP 10 to GBP 20 doubles but is not flagged; new spend of GBP 800 on a sub-account with four reported weeks at zero is flagged, since the test compares amounts and never divides. The baseline's empty weeks are filled from the current day's series (§13), so a source with less than four weeks of reported history gives no point. C44's baseline is the seven days before each day (`baseline`, FN74), whose days fall on midnight UTC because the request's grid is at midnight (start and end on a day boundary, as a client aligning to a 1d step does) and the bar and its baseline share day boundaries; the range ends at the last midnight its sources have reported (`cost.complete_until`), so the last bar is a whole day. It is sent with `cost_fill_policy=known_zero`, so a fully reported day with no posting counts as 0 in the baseline and an unreported day stays unknown: one GBP 70 day and six zero days average GBP 10, and a GBP 20 day then flags at 2. The ratio is used only over a positive baseline; where credits make the baseline zero or negative, the day flags when it is at least 500 above it, so a mean of GBP −100 and a day of −200 is not flagged (a decrease), and a rebound to +600 is (700 above). The baseline needs all seven days known for every member of the group, in the group's own currency: with one reported day of GBP 10 and six unreported, the GBP 20 day has no spike point, and seven known GBP days never certify six known USD days. The panel shows no point for that sub-account until its seventh known day; its daily spend still shows in C01. C45's further forms answer where to buy and what to fix: on-demand hot spots rank eligible but uncovered usage by region and instance type (where a new commitment pays); least-used commitments rank unused spend (what to exchange, resell or fill with flexible work, C49); the effective savings rate is what commitments and negotiated prices saved against list, with unused commitment counted as cost (FN13): list GBP 1,000 and effective GBP 700, of which GBP 50 unused, is 30. FOCUS does not make `ListCost` zero on unused-commitment rows: it must not be null, and "The product of ListUnitPrice and PricingQuantity MUST match the ListCost when ListUnitPrice is not null, PricingQuantity is not null, and ChargeClass is not 'Correction'" (FOCUS specification v1.2, `specification/columns/listcost.md`, lines 10 and 16). So the list side leaves those rows out; GBP 80 of list cost on them would otherwise give 35.2. FN12's examples (§15) take list and contracted cost from the same rows, so the total saving is GBP 300, 30% of GBP 1,000, and negotiated plus commitment saving add up to it. C45 reads the derived label `commitment_coverage_state` (§7): utilisation is the used part of each commitment's cost, so a commitment never used is 0, never absent; coverage divides covered usage by eligible usage (covered plus eligible but uncovered), as the FOCUS library's eligibility-adjusted rate does, leaving ineligible usage (support fees, storage) out of the denominator; the quantity-based FN49 and FN50 over the Contract Commitment dataset are M4. C46 groups by the mapped `customer` label, so untagged spend is the `(untagged)` series, kept visible; a customer billed in two currencies has one price per currency over its one request counter (§14 "Operators"); shared cost reaches customers only through an R2 allocation view whose recipients are customers.

### Native rules that replaced earlier fix patterns

The PromQL forms earlier versions needed for these classes are gone; the cost engine owns each rule once:

| Class | Rule | Recipes it removed a guard from |
|---|---|---|
| A partial total shown as the total | An aggregation over an unknown member is unknown (§14 "Known, zero and unknown") | C48, C53 (no `unless` guard) |
| Currency partitions against one activity series | The combining layer gives each currency its own result (§14 "Operators") | C13–C16, C35, C40, C46, C47 (no `group_left`) |
| Money against a quantity of the same rows | Both carry `billing_currency` (§14 "Cost leaves") | C38, C42 |
| Two windows of one selector | `compare`, `effects`, `credit`, `changed` read both in one statement (FN70–FN73) | C07, C51, C52 |
| A trailing baseline | `baseline` (FN74) | C44, C50, C53 |
| Display labels of ranked groups | `with_latest` (FN75) | C04, C10, C41 |
| Capacity statistics | Validity intervals per entity (§18) | C17, C19–C23, C34 |
