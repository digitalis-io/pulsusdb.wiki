> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 3: the cost engine and the combining layer

**Version:** 1.19, 16 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds §14 and §15; the combining layer (§16) is in part 4.

## 14. The cost engine

Owner decision OD21 (2026-12-12), choosing "make CostQL separate from PromQL, with an overarching mechanism that lets the two kinds of query be combined", "it resides within PulsusDB": "then let's design for option 2". Owner decision OD22 (2026-12-12), choosing "the same Prometheus endpoints (`/api/v1/query`, `/query_range`). A cost part in the query is recognised and handed to the cost engine, and the combining happens in the same request, so Grafana's built-in Prometheus data source works unchanged with no plugin": "A then".

### Five parts, one request

| Part | Owns | Code |
|---|---|---|
| Router | Parses the query once with the PromQL parser, classifies every node (below), and sends a query with no cost node to the PromQL engine untouched | `crates/pulsus-server` request handler, before planning |
| PromQL engine | Every metric query, unchanged: parity with Prometheus, no money rule, no cost name | `crates/pulsus-promql`, unchanged |
| Cost engine | Cost names, capacity measures and the functions of §15: windows, coverage, cutoffs (§13), integer money, kinds, the statements over bill rows | New crate `crates/pulsus-costql` |
| Combining layer | The operators that join a cost result with a metric operand (§16): aligns windows and identity, does the arithmetic, keeps unknown apart from zero | `crates/pulsus-costql`, module `combine` |
| Report compiler | The bill-line reports of parts 11 and 13: compiles each report's declaration into one parameterised SQL statement when PulsusDB is built, and the build runs every worked example against it (AT111). A client runs a report by sending that statement, its parameters bound, to `POST /api/v1/cost/sql` (§23). Its `line_selection` and `kinds` are the cost engine's own modules (§13's windows and billing month, this section's kinds and money); `row_key`, `applicable_price` and `measure_compare` are its own | `crates/pulsus-costql`, module `reports` |

**The one change on the PromQL code path** is the parser's function table: the names of §15 that PromQL does not have (`usage_cost`, `compare`, `effects`, `credit`, `changed`, `baseline`, `with_latest`, `topk_over_range`, `bottomk_over_range`, `share`, `discount`, `discount_pct`, `round_half_even`, `cost_rate`, `convert_currency`, `quantile_time_weighted_over_time`, `exceedance_fraction_over_time`, `exceedance_seconds_over_time`, `shortfall_over_time`) are entries there, so a query using them parses. A query without them parses to the same tree as today; the router sends it to the same evaluator. A query that names one of them without a cost operand fails `INVALID_CONTEXT` where it failed to parse before.

### Routing

A node is a **cost node** when it reads a `costql:` name (§14 "Cost names"), capacity measures included, or is a §15 function, and has no metric operand beneath it; a **metric operand** is one of the forms of §16 "The combining layer"; a **combining node** joins the two.

| Query | Route |
|---|---|
| `sum(rate(http_requests_total[5m]))`, and `sum(rate(effective_cost[5m]))` over a stored metric of that name | PromQL engine, as today |
| C13.3, `sum by (app_service, route) (increase(pulsus_http_requests_total{…}[$__interval]))`, sent with `cost_windows_from` | Combining layer: the counter over the windows the manifest recorded (§16) |
| `sum by (provider) (sum_over_time(costql:effective[$__interval]))` (C01) | Cost engine |
| `1000 * sum by (app_service, route) (sum_over_time(costql:allocated_effective{…}[$__interval])) / sum by (app_service, route) (increase(pulsus_http_requests_total{…}[$__interval]))` (C13) | Cost engine for the cost node, PromQL engine for the counter operand, combining layer for `/` |
| `sum(sum_over_time(costql:effective[1d])) / histogram_quantile(0.9, …)`, or a cost node inside `rate(…)` or `label_replace(…)` | `INVALID_CONTEXT`, naming the node: a metric operand is a counter increase, an activity counter or a profile sum (§16), and no PromQL function takes a cost operand |
| `costql:effective` bare, or `costql:effective[1d]` alone | `INVALID_CONTEXT`, naming the form `sum_over_time(costql:effective[$__range])` |

### Cost names

Owner decision OD23 (2026-12-12): "I think cost: prefix makes it more distinctive to the standard metric names, and it stops accidental clash with a real prometheus metric called effective_cost"; corrected the same day to `costql:`: "it's more about branding and the name being ingrained people's minds", and "I know promql doesn't do that but that's the ql origin so they don't need to. costql is an extension".

The measure rows of §7's mapping table are the cost names, and every one begins `costql:`. A cost name is answered by the cost engine from the published bill, never from the metric tables and never by the PromQL evaluator.

| Rule | Behaviour |
|---|---|
| The namespace | A metric name beginning `costql:` belongs to the cost engine. The router recognises a cost node by it alone: no other name is a cost name, so a stored metric called `effective_cost` is an ordinary metric and is answered by PromQL as today |
| A name not in the table | `costql:effectve{…}`, or any `costql:` name §14 does not register, fails `UNKNOWN_COST_NAME` (400), naming the reservation, before any read |
| A metric whose name begins `costql:`, sent to PulsusDB | Reserved, and never stored. It is a naming fault under the ingest contract (`docs/api.md` §1.1, "Which faults are whole-request"): the whole request is refused and nothing from it is stored. Each transport answers as `docs/api.md` §1.1 maps a whole-request `400`: OTLP over HTTP, `400` with a `google.rpc.Status` body, `code = 3`; OTLP over gRPC, HTTP `200` with an empty body, `grpc-status: 3` (`INVALID_ARGUMENT`) and the message in `grpc-message`; Prometheus remote write, `400`, which the sender does not retry; every other metric write route, its own whole-request `400`. The message names the series and the reservation: `metric name costql:legacy is reserved for cost names`. With none ever stored, no selector can read one, whether it names it, matches it by regular expression or has no name, and the PromQL read path needs no filter; a query naming one fails `UNKNOWN_COST_NAME`, and discovery never lists one |
| Function names | §15's functions are not prefixed. They live in the parser's function table, never in the metric namespace, so they cannot clash with a metric; each is refused without a cost operand (§14 "Routing"); and their names read as what they do (`compare`, `baseline`); the `costql:` brand is on every name a user selects, which every cost query has, so a second mark on the functions adds nothing. The one clash possible is with a function a later Prometheus release adds under the same name; AT108 fails the upstream parser sync if that happens, and the CostQL function is renamed then |



| Kind | Names | Release |
|---|---|---|
| Money | `costql:billed`, `costql:effective`, `costql:list`, `costql:contracted`, `costql:pricing_currency_effective` | R1 |
| Quantity | `costql:consumed_quantity`, `costql:pricing_quantity` | R1 |
| Unit price | `costql:list_unit_price`, `costql:contracted_unit_price`, `costql:pricing_currency_list_unit_price`, `costql:pricing_currency_contracted_unit_price` | R1 |
| Allocated money | `costql:allocated_billed`, `costql:allocated_effective`, `costql:allocated_list`, `costql:allocated_contracted` | R2 |
| Estimated and reconciled money | `costql:estimated`, `costql:reconciled_effective`, `costql:reconciled_billed` | R2 |
| Commitment | `costql:commitment_utilisation`, `costql:commitment_coverage`, and `costql:commitment_amount` (the committed amount of each commitment from the Contract Commitment dataset, by `commitment_discount_id`, `commitment_end` and the `billing_account` of the source that delivers it, one point at the start of each billing period in which the commitment is active, so `max_over_time(costql:commitment_amount[31d])` lists every commitment active in the last month whatever its term) | M4 |
| Capacity (R2) | `costql:demand:<metric>`, `costql:capacity:<metric>`, `costql:utilisation:<metric>`: validity intervals of an entity, built by its adapter (§18); read only through the interval functions of §15 | R2 |
| Coverage | `costql:source_observed`: one series per source scope (`provider`, `billing_account`, `dataset`, `source_id`) from the snapshot's coverage vector, not from rows. What a window of it certifies is stated once, in §13's coverage table ("A coverage certificate") | — |

A name of a later release answers `FUNCTION_NOT_AVAILABLE` until it is delivered.

Raw provider names and service names retain source values. The `provider` label maps to ServiceProviderName and may expose an adapter-registered canonical alias such as `aws`; any alias mapping is versioned and the raw value remains accessible. `cloud_service` maps to provider ServiceName. `app_service` refers to an application identity; `product` refers to an approved business product. The label `service` is refused with `UNKNOWN_DIMENSION`, because its earlier meaning was ambiguous; so is any label that is not registered for cost names.

Canonical source dimensions include `billing_account`, `sub_account`, `resource_id`, `resource_type`, `service_category`, `region`, `zone`, `billing_currency`, `pricing_currency`, `consumed_unit`, `pricing_unit`, `charge_category`, `charge_class`, `billing_period_start` and the FOCUS 1.5 dimensions of §7. Their registry entries preserve native FOCUS fields and nullability. `entity_id` is the canonical lifecycle identity. Derived dimensions include `cluster`, `db_engine`, `namespace`, `workload_type`, `environment`, `route`, `app_service` and approved business dimensions. `cluster` is a display attribute; joins use `entity_id` or a registered fully qualified cluster identity. `allocation_category` is an allocation-output label. A namespace, route or application name also requires its registered owner/scope; a bare display string is not globally unique.

### Cost leaves

A cost leaf is a §15 range function over a cost name: `sum_over_time(costql:effective{…}[r])`. Rows are never exposed as samples; each leaf function is computed over its window's rows in the database (§13 owns the window).

| Labels of a leaf's series | Present |
|---|---|
| Axis labels: `currency`, `cost_basis`, `cost_origin`, `cost_kind`, and `unit` for quantities, prices and rates | Always |
| `billing_currency`: the `BillingCurrency` of the rows (conversion does not change it). Every money series carries it and every aggregation over money in the billing currency keeps it like an axis label. Over money converted by FN37, and over a pricing-currency amount (`costql:pricing_currency_*`, whose `currency` is the `pricing_currency`), it is kept only when the `by` list names it: 6 and 7 of one credit currency on a GBP bill and a USD bill are 13. A quantity, a count, or a ratio or flag made from them keeps it only when the `by` list names it, so regional counts, tag coverage and token totals count across currencies | Money: always; other kinds: when named |
| Default dimensions: `provider`, `billing_account`, `sub_account`, `region`, `service_category`, `cloud_service`, `charge_category`, `resource_id` | Always; absent where the row's value is empty |
| Every other registered label: §7's dimensions, `entity_id`, `billing_period_start`, the tag and business labels of §12 | Only where the expression names it in a matcher, a `by` list or an `on` list |

The innermost aggregation over a cost leaf runs in the database: `sum by (team) (sum_over_time(costql:effective[r]))` is one grouping by `team` and the axis labels, and only the grouped series leave the database. Limits count rows read and series returned separately (§17).

Example: 2,000 resources, each GBP 1, all under team T; `cost.max_series` is 1,000.

| Query | Series returned by the statement | Answer |
|---|---|---|
| `sum by (team) (sum_over_time(costql:effective[30d]))` | 1 | `{team="T", currency="GBP", billing_currency="GBP", cost_basis="effective", cost_origin="provider", cost_kind="money"}` 2000, and `{team="(untagged)", …}` 0, the same labels otherwise (§19 "Tags first, untagged always shown") |
| `sum_over_time(costql:effective[30d])` | 2,000 (`resource_id` is a default dimension) | `QUERY_LIMIT_EXCEEDED` |

### Axis labels

Money has independent semantic axes: basis, origin, allocation view/stage, time-attribution policy, currency and publication state. Allocated cost may originate from billed or estimated facts. These axes must not be encoded as mutually exclusive alternatives that lose provenance. The allocation view, the attribution policy and the publication state are pinned per request (§13) and reported in the `cost` member (§17); the rest are labels:

| Label | Values |
|---|---|
| `currency` | The currency of a money value or price: `BillingCurrency` for the billing-currency names, `PricingCurrency` for the `pricing_currency_*` names, the target currency after conversion (FN37). Quantities and counts have none |
| `cost_basis` | `billed`, `effective`, `list`, `contracted`; `consumed`, `pricing` for quantities; `negotiated_saving`, `commitment_saving`, `total_saving`, `accrual_difference` for FN12; `<left>/<right>` for a ratio of two bases |
| `cost_origin` | `provider`; in R2 `estimate`, `internal`, `reconciled` |
| `cost_kind` | `money`, `quantity`, `count`, `price`, `ratio`, `rate`, `flag` |
| `unit` | Quantity: its `ConsumedUnit` or `PricingUnit`. Count: `rows`. Price: the denominator's unit (`rows` for money ÷ count), absent when the denominator is not a cost name. Rate: `hour` or `day` |
| `per` | Price only: the number of denominator units the price is for, `1` unless a scale factor changed it ("Scale of a price") |

Every aggregation over a cost operand also groups by each axis label present, and over money by `billing_currency` (not over converted money unless named, so after conversion `sum by (team)` adds GBP 4 and USD 10 at 0.8 into one GBP 12), and every ranking (`topk`, `bottomk`, `topk_over_range`, `bottomk_over_range`) ranks within each axis partition, so GBP and USD never meet. `without` naming an axis label fails `CURRENCY_MISMATCH` or `UNIT_MISMATCH`. Negative charges remain negative; tax, credits, purchases and adjustments retain their categories; no function silently takes an absolute value or removes credits.

### Known, zero and unknown

Every point the cost engine or the combining layer computes is one of three states, never conflated:

| State | Comes from | On the wire |
|---|---|---|
| Value | Rows, or arithmetic over known values | The point; money by M7 |
| Confirmed zero | A found series with a complete window and no rows (§13 coverage, `known_zero`) | `"0.00"` |
| Unknown | A window not fully reported; a window holding a line whose amount for the leaf's cost basis its source declares unsupplied (part 1 §7, stored NULL; reason `basis_unavailable`): list 100 beside a covered line whose list is unsupplied is an unknown list total, never 100; an estimate with no price or no counter sample (E7); a division by zero; a combining operand that meets no partner (below); a baseline with incomplete history (FN74); a split that cannot be made (FN71) | No point; `cost.unknown` names the series, time and reason |

An aggregation over a group with any unknown member is unknown: a total is never a partial sum. A comparison filter drops an unknown operand (so it never flags), and with `bool` gives an unknown flag. `and`, `or` and `unless` treat an unknown series as present: `x or y * 0` keeps an unknown `x` unknown, never 0.

### Operators

Inside the cost engine and the combining layer, operators are written and matched as PromQL writes them: `on`, `ignoring`, `group_left` and `group_right` keep their meaning, and `and`, `or`, `unless` select series. The cost engine adds these rules:

| Rule | Behaviour |
|---|---|
| Axis labels | Between two cost operands, `*` and `/` match as if `ignoring(cost_basis, cost_kind, unit, per, currency)` were written (a quantity has no `currency`); `cost_origin` must agree, and two money operands must share `currency` (M ÷ M) or fail `CURRENCY_MISMATCH`, so GBP never meets USD. A money ÷ quantity pair matches on the labels both carry; when the money side holds several currencies for one quantity series, the division fails `CURRENCY_MISMATCH`, naming `billing_currency`, which both `by` lists must then name (C38, C42; converted money likewise: USD 10 for two tokens at 0.8 is GBP 4 per token): GBP 6 for one million tokens beside USD 9 for three million, both `by` lists naming `billing_currency`, gives GBP 6 and USD 3 per million; without it the query fails `CURRENCY_MISMATCH` |
| A metric operand | Matches the cost side on the labels both carry, the axis labels and `billing_currency` taking no part; one metric series meets every currency series of its key without `group_left`: GBP 10 and USD 20 over 1,000 operations are GBP 10 and USD 20 per 1,000. The result keeps the cost side's labels |
| No partner | In an arithmetic or comparison operator of the combining layer, a series on either side that meets no partner is an unknown member (`unmatched`), never dropped silently, except the never-monitored key of Q ± X, which meets 0 ("Result by kind"): a service with bytes in a region with no price makes the service's total unknown (C48), and a route billed with no counter series has an unknown unit cost. An unmatched metric series carrying `billing_account` is unknown in that account's registered currency only, so 10 GB with no price on a GBP account leaves the service's USD total standing; without the label it is unknown in every currency of its group. Within the cost engine the same holds under `known_zero`; under `gaps` an unmatched series has no point, as in PromQL |
| Matching cardinality | As PromQL matches: in an arithmetic or comparison operator, one-to-one and `group_left` need one right series per matching key, and `group_right` one left series; otherwise the query fails `AMBIGUOUS_MATCH` (422). GBP 12 for a team over its two request series of 2 and 4 fails, with or without `group_left()`; a regional total of 12 compared with two resources of 5 and 7 fails. The currency series of one key on the cost side are the one exception ("A metric operand" above) |
| Billed against estimated | Compared only by `/` written with `ignoring(cost_origin, cost_attribution)`, or through `baseline` (FN74); `+` and `-` between them are refused |
| Refusals | A pair "Result by kind" does not list fails `UNIT_MISMATCH` (`CURRENCY_MISMATCH` when only the currency differs) before any data is read |

### Money in integers

Owner decision OD16, 2026-12-11: "cost should really be calculated in integer only, at say, pence, or cents, and rendered to be higher denomination in the right currency".

The integer unit is a fixed fraction of the currency's major unit, fine enough that no bill line is ever below it: one **money unit** is 10^−12 of the major unit, the precision every amount is stored at (§7, `Decimal(38,12)`). A stored amount is therefore already a whole number of money units, sums of them are exact, and no grouping, split or allocation can change a total. The one rounding to the currency's own denomination (pence, cents, yen) happens when a value is rendered.

| Rule | Statement |
|---|---|
| M1 The value | A money value is a signed 128-bit integer count of money units (10^−12 of its currency's major unit). The **minor unit** for rendering is the currency's own: ISO 4217's exponent for a national currency (GBP and USD 2, JPY 0, BHD 3); for a consumption currency, the exponent the source declares at registration, which import requires |
| M2 Leaves | The database computes each leaf function (`sum_over_time`, `min_over_time`, `max_over_time`, `avg_over_time`) over the window's stored amounts as integers. A sum is exact; `avg_over_time` divides once, half-even, to the money unit. Nothing is rounded to pence, so a GBP 0.006 charge is never lost and two of them total 0.012 however they are grouped |
| M3 Integer arithmetic | `+`, `-`, unary minus, `abs`, `sum`, `min`, `max`, `topk`, `bottomk`, `topk_over_range`, `bottomk_over_range`, `sort`, comparison and equality on money are on the integers, exact |
| M4 Money times or divided by a number | `money × n`, `n × money` and `money ÷ n` give money: the exact product or quotient of the integer and `n`, rounded once, half-even, to the money unit. A literal `n` is read exactly from its text (the cost engine reads the literal's text from the parser's node, so `1.1` is exactly 1.1); a computed `n` is a float. `avg` of money is the integer sum divided by the count, rounded the same way |
| M5 Money from a price | `price × quantity` (and `quantity × price`) gives money: `value × quantity ÷ per`, rounded once, half-even, to the money unit. A price is a float; below 1,000 major units a float is within 10^−13 of its decimal value, so the money unit absorbs its binary error: GBP 0.03 ÷ 2 units, times 1 unit, is 15,000,000,000 money units, rendered `"0.02"` (the tie 1.5 pence rounds to even) |
| M6 Currency conversion | FN37 multiplies each row's stored amount by its rate (at most 18 decimal places) inside the database, applies the leaf function to the exact products, and rounds that one result, half-even, to the target currency's money unit |
| M7 Rendering | Every money value is rendered once, at the wire: rounded half-even from money units to the currency's minor unit, printed in the major unit with exactly the currency's decimal places: 1,234,560,000,000,000 money units is `"1234.56"` GBP; 0.012 GBP is `"0.01"`; JPY 1234 is `"1234"`; BHD 1.234 is `"1.234"`; a value that renders to zero prints `"0.00"`, never `"-0.00"`. Rendering never changes the value used by any operation. Each rendered value is rounded on its own, so rendered parts need not add up to a rendered total; the total is the exact sum, rendered once. `count_values` keys and labels money by its rendered text |
| M8 Range | A money value beyond the 128-bit range (1.7 × 10^26 major units) fails `NUMERIC_OVERFLOW` (422) |

Three hand-picked inputs behave as follows, by design and untested: a float price can put a charge recovered by M5 one penny off at an exact half penny (GBP 0.03 ÷ 2, over 1,000,001 units, renders `"15000.01"` where the exact charge renders `"15000.02"`); a quoted-unit factor applied to money first is rounded at the money unit, so for an amount with more than 12 significant places after the shift (GBP 10.0050001 × 0.000001) the two spellings can differ by a penny; and money compared with a computed float compares after the float is taken to money units, so `0.1 + 0.2` equals GBP 0.30.

**Every other value is a float.** A quantity, a row count, a price, a ratio, a rate, a flag and anything computed from them is a float, printed as PromQL prints a sample value (`docs/api.md` §3.1). Their labels (`cost_kind`, `unit`, `per`, `currency`, `billing_currency`) still govern which operations are allowed ("Result by kind"). Money compared with a literal or a plain number compares exactly; money is not compared with a ratio or a price.

| Example | Answer |
|---|---|
| Two GBP 0.006 rows on two resources: `sum(sum_over_time(costql:effective[30d]))`, and `sum(sum by (resource_id) (sum_over_time(costql:effective[30d])))` | `"0.01"` both: the integer total is 0.012 either way (M2, M7) |
| A million rows of GBP 0.000003 each, summed | `"3.00"` |
| GBP 1 `/ 3`; then `* 3`; then `== bool 1`; `round_half_even(… * 3, 2) == bool 1` | `"0.33"`; `"1.00"` (0.999999999999 rendered); 0, because the integer is one money unit short; 1 |
| GBP 1 over one token: `(money * 0.001) / quantity` and `(money / quantity) * 0.001` | the same price, 0.001 per token with `per="0.001"`, which recovers `"1.00"` over one token |
| GBP 10 `* 0.25`; `0.25 * ` GBP 10; ratio 0.25 `* 100` | `"2.50"`; `"2.50"`; 25 |
| GBP 0.05 `/ 2`, and GBP 0.15 `/ 2` | `"0.02"` and `"0.08"`: 0.025 and 0.075 are exact in money units, and rendering rounds the half-penny ties to even |
| C39's cache-hit ratio on the specification's data | `round_half_even(…, 12)` in the recipe prints `"0.761904761905"` (§19); unrounded it is `"0.7619047619047619"` |
| `-sum(sum_over_time(costql:effective[30d]))`, total GBP 1234.56 | `"-1234.56"` |
| `topk(1, …)` over GBP 1234.56 and GBP 1234.57 | the GBP 1234.57 series |
| `count_values("amount", …)` over GBP 1.50 and GBP 1.50 | one group `"1.50"` of 2 |
| Instant `scalar(sum(sum_over_time(costql:effective[30d])))`, GBP 10 | `{"resultType":"scalar","result":[t,"10.00"]}`; `cost.scalar` gives currency GBP, kind money |
| GBP 10 `% 3`, `^ 2`, `atan2`; GBP 10 compared with a ratio | `UNIT_MISMATCH` ("Result by kind") |

### Usage estimates

`usage_cost(M, Q, U)` serves cost for hours the bill has not reached, for any usage the bill prices by quantity (instance-hours, tokens), from usage counted by telemetry, and the bill for every hour it has reached. `M` is a money selector and `Q` the matching quantity selector (the same rows, for example compute rows in instance-hours); `U` is a counter `increase` over the window `[t − r, t)` of each evaluated point, grouped by the price key with `sum by`; any other operand, `max by (…) (increase(…))` included, fails `INVALID_CONTEXT` (400) before any row is read (§16), inside `baseline` as elsewhere. It is defined once here; C50 (compute) and C53 (AI tokens) are its recipes.

| Rule | Behaviour |
|---|---|
| E1 Price key | The key is the labels `U` is grouped by, which must include `billing_account`, plus the `currency` of `M`'s rows: `M` and `Q` are grouped by the same labels inside the function. The billing account is FOCUS-mandatory, so the key is always present. The bill is kept per billing currency: a key's posted rows are summed by their own billing currency (E2), never across currencies. An account that bills the key in more than one currency has no estimate for it, unknown with reason `several_currencies` in each of those currencies, so every total that could hold it is unknown (E7), since a counter cannot tell which currency bills its usage; its billed hours keep each currency's amount: one account's model billed GBP 2 and USD 6 in an hour shows GBP 2 and USD 6, and after the cutoff no estimate, never GBP 8. Compute uses `(instance_type, billing_account)` (C50); AI tokens use `(model_id, token_direction, billing_account)` (C53). Two accounts billing one type in GBP and USD are two series: GBP 10 for 100 hours and USD 20 for 100 hours price at GBP 0.10 and USD 0.20 |
| E2 Hours covered | For a point whose window ends at or before its key's source cutoff (§13) and lies wholly inside the source's observation range (§8), the result is the bill: the sum of `M`'s rows in the window by charge start, `cost_origin="provider"`, and `0` when the window has no posting, since it is fully reported, whether or not the range has any other posting. For a point whose window ends after the cutoff, the result is the estimate: price × `U`, `cost_origin="estimate"`. Coverage decides, not the presence of rows, so a confirmed GBP 0 hour shows billed 0 and never an estimate. A window finer than its source's granularity (an hour of a daily bill), or not aligned to its periods (11:30–12:30 of an hourly bill), that the bill has reached gets the bill's uniform share of each period it overlaps, labelled `cost_attribution="uniform"`, so a reported hour of a daily GBP 24 bill shows GBP 1.00, not GBP 24 at 00:00 and 0 elsewhere. A window before the source's first reported period has no point, billed or estimated: Monday is unknown for an account first reported on Tuesday |
| E3 Price | `Σ M ÷ Σ Q` over the latest complete period of the source's granularity ending at or before the earlier of the point's time and the cutoff, provided every row of the key in that period carries a quantity and `Σ Q > 0`; otherwise the key has no price and the hour no estimate, while reported hours keep their bill: two GBP 40 rows, one for 40 units and one without a quantity, give no price, never 80 ÷ 40; rounded to money by M5 when multiplied. A bill four days behind still prices the current hour; a daily source prices each hour at its last complete day: GBP 24 for 240 instance-hours times 50 counted hours is GBP 5.00 |
| E4 No strict check | `usage_cost` reads its own leaves by E2 and E3; §13's strict-grain rule does not apply to them, so a daily bill never refuses an hourly estimate |
| E5 Issued estimates | PulsusIX records each estimate it shows: the amount, its key labels, its hour, and the `execution_manifest_id` returned with it (§17). Accuracy is the bill for that key and hour, once reported, over the recorded amount: GBP 4.80 billed over an issued GBP 5.00 is 0.96, whatever the price, the type mapping or the counter's retention is later. The manifest explains how the amount was made; it is not used to recompute it, so a corrected mapping that moves the pricing rows out of the key cannot change the denominator |
| E6 The same hour on prior days | A spike test compares the trailing hour `[t − 1h, t)` with the same trailing hour on each of the seven days before: `baseline(sum by (…) (usage_cost(M, Q, U)), 7, "1d")` (FN74). Each prior hour reads the bill only, never an estimate, and is unknown where not fully reported; the baseline of a group is the prior bill of the same keys as the group's current members, each needing all seven hours, so an account with six reported hours makes its group's baseline unknown, never a sum over the other accounts; the group keeps its `cost_origin`, so a billed and an estimated group of one model each meet the prior spend of their own keys. A window that cuts across the source's hours gets their uniform share (E2), so like is compared with like at any minute: at 12:30, prior days of GBP 10 for 11:00–12:00 and GBP 30 for 12:00–13:00 give GBP 20 for 11:30–12:30, and a GBP 20 estimate scores 1. Hourly sources only: a daily source has no hourly bill |

| E7 Expected keys | A key is expected in an hour when its counter has samples in the seven days before it. An expected key whose counter has no sample in the hour has an unknown estimate (reason `no_samples`), not an absent one; a key with no usable price is unknown (`no_price`). C53.1 shows each known key; any total over a group with an unknown key is unknown (§14 "Known, zero and unknown"), so input at GBP 2 beside an output counter in an outage, or beside output tokens with no price, shows GBP 2 for input and no total |

### Rows and series

| Function | Works on | Answer for GBP 2 and GBP 8, same labels, same window |
|---|---|---|
| `sum_over_time(x[r])` | the window's rows | `"10.00"`, money |
| `count_over_time(x[r])` | rows with a non-null value | 2, `cost_kind="count"`, `unit="rows"` |
| `avg_over_time(x[r])` | rows: their sum divided by their count (M2) | `"5.00"`, money |
| `min_over_time(x[r])`, `max_over_time(x[r])` | rows | `"2.00"`, `"8.00"`, money |
| `count(sum_over_time(x[r]))` | series | 1 |
| `avg(sum_over_time(x[r]))` | series | `"10.00"`, money |

Rows across many series: `sum(count_over_time(x[r]))` is the row count, and `sum by (C) (sum_over_time(x[r])) / sum by (C) (count_over_time(x[r]))` is the row mean, a price per row, where `C` is the selected measure's own currency label: `billing_currency` for a billing-currency name, `pricing_currency` for a `pricing_currency_*` name. A count has no currency, so money ÷ count (or ÷ quantity) over rows of several currencies must group both sides by that label, or the division has two money series against one count and fails matching: one GBP 10 row and three USD 6 rows give GBP 10 and USD 6 per row by `billing_currency`; rows all billed in GBP but priced at EUR 10 and three at USD 6 give, for `costql:pricing_currency_effective` by `pricing_currency`, EUR 10 and USD 6 per row. The database returns each series's sum and count. An average of `avg_over_time` values is not the row mean. A row mean is an arithmetic statistic over rows, not a daily cost or weighted unit price.

**Result by kind.** Kinds: money (M), quantity (Q), count (C), price (P), ratio (R), rate (T), flag (F), a plain number (N: a literal, a scalar with no cost or telemetry provenance, or any number a ratio of plain numbers gives), a metric operand of the combining layer (X: telemetry, §16) and a capacity statistic (K, §18, compared and combined only with N and K of the same unit). Every multiplication row holds in both operand orders. A row naming a specific pair takes precedence over a general refusal. A pair the table does not list fails `UNIT_MISMATCH` (`CURRENCY_MISMATCH` when only the currency differs).

| Operation | Result | Value | Conditions |
|---|---|---|---|
| M ± M | M | integer | same currency, cost_basis, cost_origin |
| Q ± Q; C ± C; R ± R | same kind | float | Q: same unit |
| Q ± X; X ± Q | Q | float | operational (§13): X is a counter `increase` counting the same unit over the same window. A key the counter has not reported in the 30 days before the window counts 0 (never monitored); a key it reported then but not in the window is unknown (an outage). Q is summed across billing currencies (a quantity carries no currency, "Cost leaves"), so the counted usage is subtracted once. FOCUS's unmonitored-token report is QX.1: 100 billed − 80 counted is 20; 100 billed in GBP and 50 in USD against 80 counted is 70, and a purchase row of 30 tokens beside them is not usage and changes nothing; 100 billed and never counted is 100; 100 billed with the counter last seen ten days ago, or in an outage, has no point |
| T ± T | T | float | same currency; the pair matches across `unit`, and a rate in the other time unit is first converted to the left operand's: GBP 24 per day + GBP 1 per hour is GBP 48 per day |
| P − P | P | float | same currency, unit and `per`; P + P and `sum` over P are refused |
| Q, C, R, T, F, N ± N | that kind (F becomes N) | float | — |
| M × N; M ÷ N; M × R; M ÷ R | M | integer, M4 | — |
| P × Q; P × C | M | integer, M5 | same unit; for C the price has `unit="rows"` |
| Q, C, T × N; Q, C, T ÷ N; R, F × or ÷ N or R | that kind (F becomes N) | float | — |
| P × N; P ÷ N; P × R | P | float | `per` by "Scale of a price" |
| M ÷ Q | P | float | unit from Q; `per` by "Scale of a price" |
| M ÷ C | P | float | `unit="rows"` |
| M ÷ X | P | float | operational (§13); X must be a counter `increase` |
| P × X, X × P | M, `cost_origin="estimate"` | integer, M5 | a usage estimate (C48): X is a counter `increase` or a profile sum counting the price's unit. The price is a rate, not an amount of the window: every cost leaf inside it is anchored to the latest complete window of its own range ending at or before the earlier of the point's time and its scope's cutoff, so a historical day is priced at that day's price and a lagging bill never empties a current one; this is the one exception to §13 rule 2. The result is never added to billed money (`cost_origin` differs). A measured member that meets no price is an unknown contribution ("Operators"). C50 uses `usage_cost` |
| M ÷ M; Q ÷ Q; C ÷ C; P ÷ P; T ÷ T | R | float | M, P, T: same currency; Q, P: same unit; P: same `per`; T: converted to a common time unit first |
| N ÷ N; N × N; C ÷ C counts of series (`count(…)`) | N | float | — |
| R, X or N, any arithmetic operator, between growth or ratio values | N | float | a cost ratio against a telemetry ratio, such as C47's cost growth over request growth (1.30 ÷ 1.10 = 1.1818…); operational, so the cost leaves inside R and the counters inside X follow §13 rule 2 |
| anything ÷ zero | — | — | no point, reason `division_by_zero` |
| comparison, same kind, or a kind against N | filter: the kept operand; `bool`: F | as the kept operand; F is 0 or 1 | money against money, a literal or N exactly (N converted to money units); anything else as floats. Money against R, P, Q, C, T or X is refused |
| `%`, `^`, `atan2` | on Q, C, P, R, T, F, N: as PromQL defines them | float | on M: refused |
| `and`, `or`, `unless` | as "Operators" says | — | — |
| FX (FN37) | M → M; P → P; T → T, in the target currency; `billing_currency` unchanged | M integer (M6); P, T float | Q, C, R, F, N and X fail `TYPE_MISMATCH` |

| Result | Labels |
|---|---|
| P from M ÷ Q, M ÷ C, M ÷ X | currency, cost_basis and cost_origin from the money side; `unit` from Q, `rows` for C, absent for X; `per` by "Scale of a price" |
| R from a division | currency and cost_origin kept; cost_basis kept when equal, else `<left>/<right>`; unit and `per` removed |
| M from P × Q or P × C | currency, cost_basis and cost_origin from the price; unit and `per` removed |
| Comparison filter | PromQL: the series kept carries the vector side's value and labels (the left side's when both are vectors), so `5 < v` keeps `v`'s 10 |
| Comparison with `bool` | 1 or 0, `cost_kind="flag"`, unit and `per` removed, other axis labels kept; a 0 is shown like any computed value (§17) |

Example: GBP 24 per day `/` GBP 1 per hour (two `cost_rate` results) is 1: the hourly rate is first 24 per day.

FOCUS's unmonitored-token report (the Q − X row):

```
# request QX.1 /api/v1/query
  sum by (model_id) (sum_over_time(costql:consumed_quantity{charge_category="Usage", consumed_unit="Tokens"}[$__range]))
- sum by (model_id) (increase(app_llm_tokens_total[$__range]))
```

**Scale of a price.** `per` is always positive. A literal factor on a price, or on the money side of a division that forms one, acts through its effective multiplier `m` (`m = k` for `* k`, `m = 1/k` for `/ k`), so `* 0.000001` and `/ 1000000` are the same operation:

| Effective multiplier `m` | Meaning | Value | `per` |
|---|---|---|---|
| `±10^n`, any whole `n` | A change of quoted unit, with the sign of `m` | × `m` | × `|m|` |
| Any other literal or a computed number | Arithmetic: the price changes | × `m` | unchanged |

So `1000000 * a / b` and `(a / b) * 1000000` both carry `per="1000000"`; a factor applied to the money before the price is formed gives the same price as one applied after. Money recovered from a price is M5. Over a quantity of 2,000,000 tokens:

| Price | Money (M5) |
|---|---|
| GBP 3, `per="1000000"` (C38's form) | `"6.00"` |
| `-(that price)` | `"-6.00"` |
| `that price * 1.2` | `"7.20"` |
| `that price / 1000` or `* 0.001`: 0.003, `per="1000"` | `"6.00"` |
| `that price / 2`: 1.5 | `"3.00"` |
| `that price / 0` | no point, `division_by_zero` |
| GBP 0.1234565 per million, over 20,000,000,000 tokens | `"2469.13"`, with the price quoted per million or per token |

A division with a cost operand and a zero denominator gives no point; `cost.unknown` names the series and the reason `division_by_zero`. It never gives infinity.

**Provenance of a scalar.** A scalar made by `scalar()` from a cost series keeps that series's axis labels as provenance (a money scalar stays an integer); a scalar made from telemetry is marked telemetry, with its window; a literal is a plain number. A scalar stays a scalar for dispatch: vector-and-scalar operators behave as PromQL defines them, so a comparison filter keeps the vector side's value (`scalar(a) < v` with `scalar(a)` GBP 5 and `v` GBP 10 keeps 10). Provenance is used only for checks: the currency and kind rules of "Result by kind", and §13's operational rules, so `sum(sum_over_time(costql:effective[1d])) / scalar(sum(increase(requests_total[1d])))` is a cost ÷ telemetry division and a cost scalar of another currency fails `CURRENCY_MISMATCH`. An instant `scalar(…)` answers the PromQL `scalar` result type; its provenance is in `cost.scalar` (§17). `scalar()` over a cost operand with no series or more than one gives PromQL's `NaN`, with provenance none, and `cost.unknown` names the reason `scalar_cardinality`.

### Where it runs

| Step | What happens |
|---|---|
| 1 | The router parses once and classifies; a query with no cost node leaves here for the PromQL engine |
| 2 | The cost engine checks names, labels and kinds (§14, §15) and fails before reading data |
| 3 | It plans one statement per cost selector, carrying every window the query reads of it (`sumIf`/`countIf` per window), grouped by the labels the expression keeps plus the source and the axis labels; the coverage of each window comes from the snapshot's coverage vector, not from rows |
| 4 | The combining layer evaluates each metric operand once per distinct effective window length through the PromQL engine (normally one range query at the request's step, plus one instant query for a shortened final window), and profiles through ProfileQL's reader |
| 5 | The combining layer applies the operators and the response is encoded as Prometheus JSON with the `cost` member (§17) |

C07, as one statement (ClickHouse; `{…}` are the request's bound values; the table is §7's source facts):

```sql
SELECT cloud_service, region, billing_currency, source_id,
       sumIf(costql:effective, charge_start >= {nov_start} AND charge_start < {nov_end}) AS before,
       sumIf(costql:effective, charge_start >= {dec_start} AND charge_start < {dec_end}) AS after
FROM cost_facts
WHERE tenant = {tenant} AND batch_id IN {snapshot_batches}
  AND billing_period_start >= {first_period} AND billing_period_start <= {last_period}
  AND charge_start >= {nov_start} AND charge_start < {dec_end}
GROUP BY cloud_service, region, billing_currency, source_id
```

Both months come from one read: a group posted in one month only arrives with `0` in the other column, and the cost engine turns that `0` into a confirmed zero or an unknown from the source's coverage of that month. The `billing_period_start` and `charge_start` bounds follow the sort key of §7 (tenant, source, scope, billing-period start, cloud service, charge start); whether they prune as intended is measured when the table exists, not assumed here.

## 15. Function catalogue

Every cost function is written as a PromQL function call, so the PromQL parser accepts it (OD22), and is evaluated by the cost engine. `x[r]` is a cost name with a range; `v` is a cost expression. Each entry lists its form, behaviour and release. FN numbers are kept from v0.6 so references stay stable.

### Core analytics

| ID | Form | Behaviour | Release |
|---|---|---|---|
| FN01 | The cost names (§14) | Each FOCUS measure is a name | R1 |
| FN02 | `sum_over_time(x[r])`; `sum(v)` | Leaf: exact sum of the window's rows. Aggregation: sum of series within each axis partition | R1 |
| FN03 | `count_over_time(x[r])` | Rows with a non-null value. An empty window gives no point, or 0 under `cost_fill_policy=known_zero` | R1 |
| FN04 | `count(count by (D) (count_over_time(x{D!=""}[r]) > 0)) or count(count by (D) (count_over_time(x[r]))) * 0` | Exact count of the distinct values of label D that have a posting in the window; a posting without D is not a value, so one resource and an account fee count 1; `> 0` drops a `known_zero` fill, so A and B on Monday and only A on Tuesday count 1 on Tuesday; neither on a fully reported Tuesday counts 0 from the filled counts; an unreported Tuesday has no point | R1 |
| FN05, FN06 | `min_over_time(x[r])`, `max_over_time(x[r])`; `min(v)`, `max(v)` | Rows, or series (§14 "Rows and series"); a row maximum is not a demand peak | R1 |
| FN07 | `avg_over_time(x[r])`; `avg(v)` | Row mean, or series mean; no time weighting | R1 |
| FN08 | `topk(N, v)`; `topk_over_range(N, v)` | Within each axis partition. `topk` ranks at each point. `topk_over_range` chooses members once, by each member's total over the ranking interval, then returns those members' points; ties go to the lower label set, compared as bytes. The ranking interval runs from the first window's start to the last window's end, and each row in it counts once however many windows hold it. `v` must be an aggregation of money, quantity or count leaves; anything else fails `TYPE_MISMATCH` | R1 |
| FN09 | `bottomk(N, v)`; `bottomk_over_range(N, v)` | Ascending counterparts; credits remain eligible | R1 |
| FN10 | `share(v)` | Each series divided by the sum of `v`'s series in its axis partition; a non-positive total gives no point, with a reason | R1 |
| FN12 | `discount(a, b)` | `a − b` for a registered ordered pair of bases, matched as if `ignoring(cost_basis)`; currency and origin must agree. Pairs: (`list`, `contracted`) gives `cost_basis="negotiated_saving"`; (`contracted`, `effective`) gives `"commitment_saving"`; (`list`, `effective`) gives `"total_saving"`; (`effective`, `billed`) gives `"accrual_difference"`, the cash-against-accrual difference. Any other pair fails `TYPE_MISMATCH` | R1 |
| FN13 | `discount_pct(a, b)` | `100 × discount(a, b) ÷ a`; no point when `a ≤ 0` | R1 |
| FN14 | Division (§14 "Result by kind") | Cost per unit: money ÷ quantity, money ÷ activity. A scale such as "per 1,000" is a scalar factor | R1 source quantities; R2 activity |
| FN15, FN64–FN66 | The tag, state and business labels (§12) | Typed tag access | R1 |
| FN18 | `abs(v)` | Exact; only explicit use changes credit signs | R1 |
| FN19 | `round_half_even(v, digits)` | Half-even rounding to `digits` decimal places: of a number, for display (C39 uses it); of money, of its major unit, giving money rounded to that many places | R1 |
| FN20 | `cost_rate(x[r], "hour")` | The window's sum divided by the window's length in `hour` or `day`; `cost_kind="rate"`. A rate normalisation, not a data-range selector | R1 |

FN12 example, over usage rows only, with the covering purchase excluded: list 100, contracted 80, effective 60. The paid side reads every Usage line; where the scope holds only unused commitment, the `or … * 0` term gives the baseline 0, so GBP 12 of unused commitment is a saving of −12, not no point (ZU23).

```
# request FN12.1 /api/v1/query
discount(sum(sum_over_time(costql:list{charge_category="Usage", commitment_coverage_state!="unused"}[$__range])),
         sum(sum_over_time(costql:contracted{charge_category="Usage", commitment_coverage_state!="unused"}[$__range])))       # 20, negotiated_saving

# request FN12.2 /api/v1/query
discount(sum(sum_over_time(costql:contracted{charge_category="Usage", commitment_coverage_state!="unused"}[$__range]))
           or sum(sum_over_time(costql:contracted{charge_category="Usage"}[$__range])) * 0,
         sum(sum_over_time(costql:effective{charge_category="Usage"}[$__range])))        # 20, commitment_saving

# request FN12.3 /api/v1/query
discount(sum(sum_over_time(costql:list{charge_category="Usage", commitment_coverage_state!="unused"}[$__range]))
           or sum(sum_over_time(costql:list{charge_category="Usage"}[$__range])) * 0,
         sum(sum_over_time(costql:effective{charge_category="Usage"}[$__range])))        # 40, total_saving
```

FN04 per region, the number of sub-accounts with a posting in each day's window, sent with `known_zero`, counted across currencies: a region whose sub-accounts all posted nothing on a fully reported day is 0, a region holding only an account fee is 0, and an unreported day has no point:

```
# request FN04.1 /api/v1/query_range range=30d step=1d
  count by (region) (count by (region, sub_account) (count_over_time(costql:effective{sub_account!=""}[$__interval]) > 0))
or
  count by (region) (count by (region, sub_account) (count_over_time(costql:effective[$__interval]))) * 0
```

FN08 example: a range query with two daily points and `[2d]` windows, so the windows overlap by one day. Member A has one GBP 60 row in the overlapping day; member B has one GBP 100 row in the other day. `topk_over_range(1, sum by (member) (sum_over_time(costql:effective[2d])))` ranks A at 60 and B at 100, and returns B. Summing A's two points would have counted its row twice (120) and returned A.

`ts_of_last_over_time(x[r])` on a cost leaf is the latest charge start with a posting in the window, as a Unix time; a series with no posting has no point, and `cost_fill_policy` never fills it. Every other function on a cost leaf (`rate`, `increase`, `irate`, `delta`, `deriv`, `quantile_over_time`, `last_over_time`, …) fails `INVALID_CONTEXT`, naming the function, as a cost node inside such a function does (§14 "Routing").

### Estimates, allocation and signal composition

| ID | Form | Behaviour | Release |
|---|---|---|---|
| FN29 | `costql:estimated` | Estimated money for selected supported resources and metered components, `cost_origin="estimate"`; historical rate versions, coverage and assumptions required | R2 |
| FN30 | `cost_rate(costql:estimated[r], "hour")` | Interval-average estimated rate; historical values use historical state, never repeated current state | R2 |
| FN31 | `POST /api/v1/cost/allocation-views?preview=1` | Read-only allocation preview retaining source parents, recipient keys, weights and residuals; never publishes | R2 |
| FN32 | `costql:allocated_*` names | A published allocation's recipient amounts under `cost_allocation_view`; labels `allocation_category` and `allocation_stage` | R2 |
| FN33, FN34 | `allocation_category="idle"` (on container allocations split into `workload_idle`, requested but unused, and `cluster_idle`, capacity no workload requested), `allocation_category="unallocated"` | Policy-attributed idle amount, and the residual caused by absent ownership or denominators; no claim of avoidability | R2 |
| FN36 | `costql:utilisation:<metric>` (§18) | 100 × demand ÷ capacity over the intersected validity intervals of one entity | R2 |
| FN37 | `convert_currency(v, "GBP", "rates@3")` | Below | R2 |
| FN38 | `costql:reconciled_*` names | One contribution per matched resource, component and interval; unexplained coverage remains visible | R2 |
| FN54, FN55 | `costql:demand:<metric>`, `costql:capacity:<metric>` (§18) | Observed consumption and usable provisioned capacity, as validity intervals of an entity | R2 |
| FN56 | `quantile_time_weighted_over_time(p, s[r])` | The smallest value at or below which a fraction `p` of the valid elapsed time in the window lies | R2 |
| FN57 | `max_over_time(s[r])`, `min_over_time(s[r])`, `avg_over_time(s[r])` | The largest and smallest value of any interval overlapping the window, and the mean weighted by each interval's valid time inside it | R2 |
| FN60 | `exceedance_fraction_over_time(threshold, s[r])`, `exceedance_seconds_over_time(threshold, s[r])` | Valid time above the threshold ÷ valid time, and that time in seconds | R2 |
| FN68 | `activity:<name>` counters (§16) | A published activity definition read as a counter | R2 |
| FN69 | `usage_cost(M, Q, U)` | The bill where it has arrived, else usage × the bill's own price (§14 "Usage estimates") | R1 |
| FN70 | `compare(b, a)` | `b` and `a` are one aggregation of one cost leaf, `sum by (L) (sum_over_time(x{…}[r]))`, at two windows (different `@`, `offset` or range). One answer with label `part`: `before` (b), `after` (a) and `change` (a − b). Both windows' rows are read together, so a group found in either is found in both (§13 coverage); each part's point depends only on its own windows' coverage: a service first charged GBP 40 in December on an established feed shows before 0, after 40, change +40; on a feed first observed in December, after 40 and no before or change | R1 |
| FN71 | `effects(b, a, "<quantity name>", "account" or "resource")` | As FN70, per priced item (billing account, cloud service, `sku_price_id`, pricing unit, billing currency, the groups' labels, and `resource_key` for `"resource"`; `credit` and `changed` use the same key, so a resource moving 100 hours from a GBP 100 service to a GBP 60 one, with no `sku_price_id`, is usage −40 and credit 40), adding `part` `usage` and `price`. Every cost row of an item, in each window it has rows in, must carry a quantity (row counts equal): a credit or tax row carries none, so it never counts as usage. An item with rows in one window only: all its change is usage. An item with rows in both: usage = (after quantity − before quantity) × before cost ÷ before quantity, needing a non-zero before quantity. Otherwise the group's usage and price are unknown (`split_unknown`) while before, after and change still show: a service at GBP 100 for 100 units in both windows with a credit of −3 in the later one is change −3, usage and price unknown, never usage −3. Price = change − usage. An item in a window its source did not observe makes every part of its group unknown | R1 |
| FN72 | `credit(b, a, "<quantity name>", `{Sc}`, g)` | The C51 credit per billing currency, over the items of the resources the matcher `{Sc}` selects: −(their usage part) − (their before cost) × (1 − g), where `g` is demand after ÷ demand before (a one-series vector; `vector(1)` without a driver). A currency with no item of `{Sc}` is a confirmed 0; with items of `{Sc}` and `g` missing, or a split unknown, it is unknown | R1 |
| FN73 | `changed(b, a)` | One series per `resource_key` with a priced item (service, pricing unit, `sku_price_id`, currency) that has rows in one window only: the C51 evidence. A row with no pricing unit (a credit or tax line) is not a priced item, so a credit posted on an unchanged resource after the fix names no resource | R1 |
| FN74 | `baseline(v, n, "<every>")` | `v` is `sum by (L) (…)` over a cost leaf or `usage_cost`. For each group of `v` at the point, the sum over its current members (each finer series the sum adds) of each member's mean over `v`'s window moved back by k × every, k = 1…n. A member with any of the n windows unknown makes the group unknown (`incomplete_history`). The result keeps the group's labels, `cost_origin` and currency included, so `v / baseline(v, …)` matches one to one. A member first charged in the current window meets its confirmed zeros (§13 coverage); a GBP history in one currency never stands in for a USD group | R1 |
| FN75 | `with_latest(v, "<label>", …)` | `v` is a ranking (`topk`, `topk_over_range`) of `sum by (L) (sum_over_time(x{…}[r]))`. Each ranked group gains the named labels from its own latest row among the rows the ranking summed (latest charge start in the window, or in the ranking interval for `topk_over_range`; ties to the lower label set). The labels never split a group and are never read outside the ranked groups' rows, so a database ranked on its GBP 100 charge never takes a blank instance type from another selection, and a ranked credential of account A never brings account B's | R1 |
| FN76 | `shortfall_over_time(d[r], c[r])` | For one entity: the largest demand minus capacity over the elapsed time where a demand interval and a capacity interval are both valid in the window, at least 0; no point when they never overlap | R2 |

**FN37, currency conversion.** `v` must be a cost leaf, or an aggregation of cost leaves, of kind money, price (a unit-price name) or rate; the conversion runs per row inside the leaf, before any sum, and the result keeps the input's kind ("Result by kind", FX row). A quantity, a row count, a computed price, ratio or flag, and anything else fails `TYPE_MISMATCH` (400): convert the money operand before dividing.

| Rule | Behaviour |
|---|---|
| Rate set | A published definition (`rates@3`): entries of source currency, target currency, rate in target units per one source unit with at most 18 decimal places, and validity `[from, to)` in UTC. A rate with more places is refused at publish (`INVALID_DEFINITION`) |
| Rate instant | The entry valid at the row's `ChargePeriodStart`, in UTC. One rate per row; a row whose charge period spans a rate change is not split |
| Rounding | §14 M6: each row's stored amount × rate, the leaf function over those exact products, then one half-even rounding to the target's money unit; a price or rate stays a float. An aggregation of converted leaves (`sum by (team) (convert_currency(sum_over_time(…), …))`) is admitted and gives the same answer as converting each leaf |
| Missing rate | `CURRENCY_MISMATCH` (422), naming the currency and the instant |
| Consumption currency | Converted only by an explicit entry for it; it is never treated as a national currency |
| Result | `currency` is the target; the facts keep their source amounts and currencies |

AT61's forms: a team's spend in one currency, and a converted price per token, which names `billing_currency` on both sides:

```
# request FN37.1 /api/v1/query
sum by (team) (convert_currency(sum by (team) (sum_over_time(costql:effective[$__range])), "GBP", "rates@3"))

# request FN37.2 /api/v1/query
  convert_currency(sum by (model_id, billing_currency) (sum_over_time(costql:effective{consumed_unit="Tokens"}[$__range])), "GBP", "rates@3")
/ sum by (model_id, billing_currency) (sum_over_time(costql:consumed_quantity{consumed_unit="Tokens"}[$__range]))
```

GBP 4 and USD 10 at 0.8 for one team give the team one GBP `"12.00"` point, beside the untagged `"0.00"` (FN37.1, OD24); USD 10 for two tokens gives GBP 4 per token (FN37.2).

Example: a USD 100 row with charge period 2026-12-09T22:00Z to 2026-12-10T02:00Z, under a rate set with GBP per USD 0.80 from 2026-12-09 and 0.85 from 2026-12-10. The rate instant is 2026-12-09T22:00Z, so the row converts to GBP `"80.00"`. Three GBP 1.00 rows of USD at 0.3333333333335 sum exactly to 1.0000000000005 before the one rounding, giving `"1.00"`. Prices 2 and 8 converted at 0.5 under `min_over_time` give the price 1 (each row converted, then the minimum); money 10 at 0.8 is `"8.00"`; `convert_currency` over `costql:consumed_quantity` or `count_over_time(…)` fails `TYPE_MISMATCH`.

### Planning, financial models and capacity assessments

| ID | Served by |
|---|---|
| FN35, FN42–FN48, FN58, FN59, FN61–FN63 | PulsusIX, from PulsusDB series (OD5, OD9). PulsusDB has no analysis, budget or forecast function |
| FN49, FN50 | The names `costql:commitment_utilisation` and `costql:commitment_coverage`, from the Contract Commitment dataset (M4) |
| FN51, FN52 | Not served: log and trace operands are not metric operands of the combining layer (§16) |
| FN53 | Profile operands: `profile:<type>` (§16 "The combining layer", OD19) |

Cash amounts from an assessment refer to its explicit financial comparison period; nothing silently annualises them. Capacity-reclaimed results use physical units and cannot be added to currency savings. Alternative candidates for the same resource are mutually exclusive; summing them as independent savings is rejected unless the assessment set declares a feasible combined plan.

### Function conformance requirements

Every registered function and name shall have fixtures for valid input, empty input, currency mismatch, unit mismatch, grouping mismatch, unknown provenance and an exact-against-float operand. Finance fixtures must include non-1:1 billing/pricing currencies, credits and corrected publications. Function availability, not release labels, controls what the deployed server accepts.

