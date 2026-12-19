> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 7: savings-loop recipes

**Version:** 1.9, 12 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds the savings-loop recipes of §19, C47–C53; the rest of §19, its index and the recipe execution rules are in part 6. Every recipe is sent to `/api/v1/query` or `/api/v1/query_range` (OD22).

### Savings-loop recipes

| ID | User question and chart | Release and required data | Request |
|---|---|---|---|
| C47 | Which services' cost grows faster than their traffic? Cost growth, traffic growth and their ratio | R1; the label map (OD11) and a per-service request counter | Instant; this week against last |
| C48 | What do a service's cross-zone bytes, or its CPU, cost? Estimated cost bars by service | R1; a classification of inter-zone transfer rows (an assumption, below), a per-service cross-zone byte counter, and ProfileQL | Selected day; instant |
| C49 | Which commitments expire soon, and when do they go unused? Expiry list with covered spend; hour-by-day heat map | R1 for the hourly view (hourly bill rows); M4 for the list (Contract Commitment dataset, `costql:commitment_amount`) | Expiry list: next 30 days, instant (request 1, and request 2 per billing feed); heat map: previous 7 days, range, step 1h |
| C50 | What is compute costing right now? The bill where it has arrived, an hourly estimate where it has not; a spike test; estimate accuracy | R1; the `instance_type` label (an assumption, §7) and a usage counter in the bill's pricing unit, labelled by `instance_type` and `billing_account` | Last 24 hours; range, step 1h |
| C51 | Did the fix save what we estimated? Before-and-after bars for the ticket's whole scope beside PulsusIX's estimate | R1; the ticket's scope (the resources or service before and after) and its driver counter, both from PulsusIX | Two equal windows either side of the fix date |
| C52 | Did spend change because we used more, or because the price moved? Change bars split into usage and price effects | R1 | Two equal periods (`offset`), or two calendar months pinned with `@` |
| C53 | What is AI costing right now, per model? Hourly estimate from the application's own token counters, the bill replacing it | R1; a token counter labelled with the bill's `model_id`, `token_direction` and `billing_account` | Last 24 hours; range, step 1h |

```
# C47, the two growth rates the owner sees, and their ratio; a ratio above 1.1 is flagged; all sent with known_zero, and both
# growth panels on the effective windows of the alert (C47.3), so a charge at the boundary is in the same week everywhere
# request C47.1 /api/v1/query windows=C47.3
sum by (app_service) (sum_over_time(costql:effective[7d])) / (sum by (app_service) (sum_over_time(costql:effective[7d] offset 7d)) > 0)

# request C47.2 /api/v1/query windows=C47.3
sum by (app_service) (increase(http_requests_total[7d])) / sum by (app_service) (increase(http_requests_total[7d] offset 7d))

# C47, the ratio, flagged above 1.1; sent with known_zero, so a service with an account not observed in both weeks has no point
# request C47.3 /api/v1/query
  ( sum by (app_service) (sum_over_time(costql:effective[7d]))
  / (sum by (app_service) (sum_over_time(costql:effective[7d] offset 7d)) > 0) )      # growth only over positive prior spend, per currency
/ ( sum by (app_service) (increase(http_requests_total[7d]))
  / sum by (app_service) (increase(http_requests_total[7d] offset 7d)) )
> 1.1

# C48, cross-zone transfer cost per service and billing account: each account's price per GB in the region, from rows that all
# state their GB, times that account's cross-zone GB; bytes that meet no anchored price are an unknown contribution (§16), so their service has no point.
# An account billing the priced key in two currencies in one region (rare: a billing account is an invoice scope) makes the price division fail
# CURRENCY_MISMATCH (§14 "Axis labels"), refused rather than priced in either currency; the same holds for the CPU requests below
Pt = (sum by (region, billing_account) (sum_over_time(costql:effective{"business:network_path"="inter_zone", consumed_unit="GB"}[1d])) / sum by (region, billing_account) (sum_over_time(costql:consumed_quantity{"business:network_path"="inter_zone", consumed_unit="GB"}[1d])))
    and on (region, billing_account) (sum by (region, billing_account) (count_over_time(costql:consumed_quantity{"business:network_path"="inter_zone", consumed_unit="GB"}[1d])) == on (region, billing_account) sum by (region, billing_account) (count_over_time(costql:effective{"business:network_path"="inter_zone", consumed_unit="GB"}[1d])))
Bt = sum by (region, billing_account, app_service) (increase(network_cross_zone_bytes_total[1d])) / 1000000000
Jt = Pt * on (region, billing_account) group_right() Bt                 # each account's contribution, the price anchored (§14, P × X)
# request C48.1 /api/v1/query
Jt

# C48, the service's total across regions and accounts, per currency; no point when any of its bytes met no price (§16)
# request C48.3 /api/v1/query
sum by (app_service) (Jt)

# C48, CPU cost per function in one query (OD19): each region and billing account's price per vCPU-hour, from rows that all state
# their vCPU-hours, times the function's CPU hours there, summed per currency; a function with hours that meet no price has no point
P = (sum by (region, billing_account) (sum_over_time(costql:effective{service_category="Compute", pricing_unit="vCPU-Hours"}[1d])) / sum by (region, billing_account) (sum_over_time(costql:pricing_quantity{service_category="Compute", pricing_unit="vCPU-Hours"}[1d])))
    and on (region, billing_account) (sum by (region, billing_account) (count_over_time(costql:pricing_quantity{service_category="Compute", pricing_unit="vCPU-Hours"}[1d])) == on (region, billing_account) sum by (region, billing_account) (count_over_time(costql:effective{service_category="Compute", pricing_unit="vCPU-Hours"}[1d])))
H = sum by (region, billing_account, service_name, function) (sum_over_time(profile:cpu{service_name="checkout"}[1d])) / 3600
J = P * on (region, billing_account) group_right() H                     # each region and account's contribution, the price anchored (§14, P × X)
# request C48.2 /api/v1/query
sum by (service_name, function) (J)

# C48, the service's CPU total; no point when any of its measured hours met no price (§16)
# request C48.4 /api/v1/query
sum by (service_name) (J)

# C49, unused commitment by hour, for a heat map of hour of day against day
# request C49.1 /api/v1/query_range range=7d step=1h
sum by (commitment_discount_id) (sum_over_time(costql:effective{commitment_coverage_state="unused"}[1h]))

# C49, request 1, sent with known_zero: every commitment active at the endpoint (the inventory is a snapshot dataset, §13); the
# response carries each feed's cutoff in its coverage vector and the execution manifest
# request C49.2 /api/v1/query
max by (commitment_discount_id, commitment_end, billing_account, currency) (max_over_time(costql:commitment_amount[31d]))

# C49, request 2, one per cost-and-usage feed f, sent with known_zero and request 1's manifest, pinned at the earlier of the endpoint
# and f's cutoff (here 1796860800): each commitment's covered spend in f's last 30 reported days, and f's coverage certificate
# request C49.3 /api/v1/query
  sum by (commitment_discount_id, commitment_end, currency) (sum_over_time(costql:effective{commitment_coverage_state="covered", source_id="f"}[30d] @ 1796860800))
or
  max by (billing_account, source_id) (max_over_time(costql:source_observed{dataset="cost_and_usage", source_id="f"}[30d] @ 1796860800))

# C50, the bill where it has arrived, else counted usage times the bill's own price (§14 "Usage estimates")
# request C50.1 /api/v1/query_range range=24h step=1h
usage_cost(
  costql:effective{service_category="Compute", consumed_unit="Hours"},
  costql:consumed_quantity{service_category="Compute", consumed_unit="Hours"},
  sum by (instance_type, billing_account) (increase(instance_hours_total[1h])))

# C50 spike test for an hourly source (§14 E6, FN74): the trailing hour against the same hour on the seven days before, each
# per billing account, so one account's spike is never averaged with another's; its prior hours all reported, origin kept
M = costql:effective{service_category="Compute", consumed_unit="Hours"}
Q = costql:consumed_quantity{service_category="Compute", consumed_unit="Hours"}
U = sum by (instance_type, billing_account) (increase(instance_hours_total[1h]))
# request C50.2 /api/v1/query_range range=24h step=1h
  sum by (instance_type, billing_account) (usage_cost(M, Q, U))
/ baseline(sum by (instance_type, billing_account) (usage_cost(M, Q, U)), 7, "1d")
> 1.5

# C52, sent with cost_fill_policy=known_zero: per service, the last 30 days against the 30 before, and December against
# November pinned at each month's end; parts before, after, change, usage and price, per billing account and priced item (FN71)
# request C52.1 /api/v1/query
effects(sum by (cloud_service) (sum_over_time(costql:effective[30d] offset 30d)),
        sum by (cloud_service) (sum_over_time(costql:effective[30d])), "costql:pricing_quantity", "account")

# request C52.2 /api/v1/query
effects(sum by (cloud_service) (sum_over_time(costql:effective[30d] @ 1796083200)),
        sum by (cloud_service) (sum_over_time(costql:effective[31d] @ 1798761600)), "costql:pricing_quantity", "account")

# C53, AI tokens: the bill where it has arrived, else counted tokens times the bill's own price per token
Ma = costql:effective{service_category="AI and Machine Learning", consumed_unit="Tokens"}
Qa = costql:consumed_quantity{service_category="AI and Machine Learning", consumed_unit="Tokens"}
Ua = sum by (model_id, token_direction, billing_account) (increase(app_llm_tokens_total[1h]))
# request C53.1 /api/v1/query_range range=24h step=1h
usage_cost(Ma, Qa, Ua)

# C53, the hourly total per model, per currency and origin; no point while any expected key of the model is unknown (§14 E7)
# request C53.2 /api/v1/query_range range=24h step=1h
sum by (model_id) (usage_cost(Ma, Qa, Ua))

# C53, the per-model spike test (§14 E6, FN74), as C50's
# request C53.3 /api/v1/query_range range=24h step=1h
  sum by (model_id) (usage_cost(Ma, Qa, Ua))
/ baseline(sum by (model_id) (usage_cost(Ma, Qa, Ua)), 7, "1d")
> 1.5
# C50 and C53 every five minutes: the same with [5m] in U, sent at step 5m

# C51, sent with cost_fill_policy=known_zero: before (B) and after (A) the fix on 2026-12-01 (1796083200), 14 days each, over the
# ticket's whole scope {S}, as PulsusIX sends it, e.g. {resource_key=~"k1|k2"}; each priced item valued at its own before price (FN71)
B = sum by (billing_currency) (sum_over_time(costql:effective{S}[14d] @ 1796083200))
A = sum by (billing_currency) (sum_over_time(costql:effective{S}[14d] @ 1797292800))
# the before and after bars, the observed change (a saving is negative) and its usage and price parts, per currency
# request C51.1 /api/v1/query
effects(B, A, "costql:pricing_quantity", "resource")

# the credit with the ticket's driver counter (ticket_driver_total stands for it): usage saved per unit of demand on the changed
# resources {Sc}; no point when the driver is missing (FN72)
# request C51.2 /api/v1/query
credit(B, A, "costql:pricing_quantity", `{Sc}`,
       sum(increase(ticket_driver_total[14d] @ 1797292800)) / sum(increase(ticket_driver_total[14d] @ 1796083200)))

# the evidence: the resources whose priced items are gone after the fix or new after it (FN73)
# request C51.3 /api/v1/query
changed(B, A)

# the credit for a ticket with no driver: the changed resources' usage part, {Sc} being C51.3's resources
# request C51.4 /api/v1/query
credit(B, A, "costql:pricing_quantity", `{Sc}`, vector(1))
```

C47 is sent with `known_zero`, so a newly connected account's unknown earlier week withholds its service: A at GBP 100 both weeks beside B connected this week at 60 is not 1.6. C47 flags only over positive prior spend, filtered inside each currency's denominator, so weekly net spend moving from GBP −100 to −200 after credits is not growth, and a USD baseline beside it cannot qualify it. C47 shows the owner both growth rates and their ratio: cost up 30% on traffic up 10% scores 1.18 and is flagged; both up 10% scores 1.0. The ratio of a cost ratio to a telemetry ratio is a plain number (§14 "Result by kind"). The cost windows are complete or shortened alike (§13); the request counters use the same windows (§13 rule 2), and the two growth panels are sent with `cost_windows_from` naming C47.3's manifest, so a charge at the midnight between the weeks falls in the same week in all three (§16).

C48's price is a rate, anchored to the latest complete day ending at or before the earlier of the point's time and the cutoff (§14, P × X): a historical day is priced at that day's price, GBP 0.01 per GB, never at a later cutoff's GBP 0.02, so 600 GB is GBP 6. The byte counter is telemetry; their product is money with `cost_origin="estimate"`, never added to billed cost.  **Assumption:** FOCUS has no standard flag for inter-zone transfer; C48 relies on a tenant classification rule over the provider's usage-type field. Where none is published, C48 has no price and returns nothing; the byte counter alone still ranks services. Its second form prices profile CPU per function in one query (OD19, §16 "Profile operands"): CPU-seconds converted to hours times the compute price per vCPU-hour, so 900 CPU-seconds at GBP 0.40 is GBP 0.10. Both forms keep `billing_account` on the activity and the price and match before summing, so one service sending 60 GB on its GBP account and 40 GB on its USD account, at GBP 1 and USD 2 a GB, shows GBP 60 and USD 80, never GBP 100 and USD 200; activity without an account (an empty `billing_account`) withholds its service, since its currency is unknown. **Assumption:** byte counters and profiles carry the `billing_account` of the cloud account they run in, from resource attributes or the tenant's label map. Each region's price comes from regions whose rows all state their quantity, so two GBP 40 rows with only one quantified give no price, never GBP 20 for 10 hours. A bill two days behind still prices today's 600 GB at the last complete day's GBP 0.01 as GBP 6, and today's hour at the last complete day's GBP 0.40. Measured bytes or hours that meet no price are an unknown contribution (§14 "Operators"), so the function's and the service's totals have no point, never the priced part as the whole: one hour in a GBP 0.40 region and one in an unpriced region gives no point, not GBP 0.40; at GBP 0.40, functions of 900 and 1,800 CPU-seconds give 0.10 and 0.20 and the service 0.30 (C48.4). Each region's CPU time meets that region's price before the sum: one CPU-hour in a GBP 0.40 region and one in a GBP 0.80 region is GBP 1.20. **Assumption:** profiles carry the `region` label from their resource attributes; otherwise the tenant's label map maps it. **Assumption:** the compute price per vCPU-hour needs rows priced in vCPU-hours (`pricing_unit="vCPU-Hours"`); where the provider prices whole instances, the per-function form has no price and returns nothing.

C49's hourly view needs hourly bill rows; a source that bills daily has no hourly view, and its daily totals are C01's. The expiry list starts from the commitments active in the last month (`costql:commitment_amount`, a point per active billing period, M4), so a five-year prepaid commitment expiring in ten days with no posting in 30 days still appears, and its covered spend is assembled per cost-and-usage feed. Request 1 is one expression: it lists the commitments active at the endpoint, read as a snapshot, so a commitment first seen in inventory after a billing feed's cutoff is still listed; its response carries each feed's cutoff and the execution manifest. Request 2 is one expression per billing feed, pinned at the earlier of the endpoint and that feed's cutoff and carrying the manifest; it returns the commitments that feed covered and the feed's coverage certificate (§13). PulsusIX takes membership from request 1 only. For each listed commitment and each billing feed of its account: the covered amount if the feed returned it; otherwise 0 if the feed's certificate is present; otherwise unknown. It shows the sum only when every feed is known: feeds complete to days 30 and 28 each read their own last 30 reported days (300 each at GBP 10 a day); a feed observed five days has no certificate, so no 0; a commitment whose only feed was observed five days is listed with no covered amount, never `"0.00"` (AT, §1g family G); if request 1 fails, the panel shows the error and no amount; PulsusIX filters it by `commitment_end` to the next 30 days. Standardise instance types before buying: C04 and C10 show each resource's latest `instance_type`.

C50 is the fast path, and §14 "Usage estimates" defines it: one series per instance type, billing account and currency (E1); the bill for every hour its source has reported, GBP 0 included, and the estimate only for later hours (E2); the price of the last complete period before the cutoff, so a bill four days behind and a daily source both still price the current hour (E3); no strict check (E4). Accuracy divides the bill for an hour by the amount PulsusIX recorded when it showed the estimate (E5): GBP 4.80 over GBP 5.00 is 0.96. The spike test takes the same hour on each of seven prior days from the hourly bill, every account of the group complete (E6, FN74). **Assumption:** FOCUS may not define an instance-type property in `SkuPriceDetails`; where neither the provider nor a classification rule fills `instance_type`, C50 keys on `resource_type` instead.

C51 compares the ticket's whole scope `S`, the resources before and after the fix as PulsusIX records them, so a GBP 100-a-day resource replaced by a GBP 90-a-day one shows before 1,400, after 1,260 and change −140 over 14 days (a saving of 140, not 1,400); GBP 100 → 80 and GBP 200 → 180 show different bars and the same change −20. Both windows are pinned with `@`; it is sent once the after-window is fully reported. Each priced item (service, pricing unit and `SkuPriceId`) is valued at its own before price, so moving to a cheaper item is usage, not price, even where a source has no `SkuPriceId`; an item new after the fix has no before price and all of its change is usage. C51.1's change splits into a usage part and a price part, the provider's; both are shown, and neither is credited as such. A saving is a negative change.

**The credit rule.** The ticket is credited only for the resources it changed, `Sc`, and only for the usage saved per unit of demand:

credit = − Σ over `Sc` of the usage part − before cost of `Sc` × (1 − `G`)   (FN72; a usage part is negative when usage fell)

| Ticket | `Sc` | `G` |
|---|---|---|
| With a driver counter `D` (requests, jobs, tokens) | The resources the ticket changed, as PulsusIX records them | Demand after ÷ demand before; when it is missing the credit has no point, never 0 and never the usage part |
| With no driver | Only the changed resources C51.3 returns: a priced item (the same service, pricing unit, `SkuPriceId` and currency key the savings use) gone after the fix (deleted, resized, retiered) or new after it | 1 |

C51 values each changed resource on each priced item at its own before price, then sums by currency, so two resources at GBP 1 and 2 a unit moving from 100 units each to 150 and 50 credit −50 + 100 = GBP 50, not the 0 a pooled price gives. Presence is read from row counts, never from a filled 0: an item is present in a window only with cost rows there, and its quantity is complete only when every cost row carries one (FN71). Both queries are sent with `known_zero`, so a window the source did not observe has no fill and the item's change has no point (§13). The whole of an item's change counts as usage only when the item has rows in one window only, each with a quantity; an item with rows in both windows needs complete quantities in both, and without them the usage and price parts, and any credit in that currency, have no point, while the observed saving still shows: GBP 100 for 100 units, then GBP 80 with no quantity, is GBP 20 observed, split unknown, never GBP 100 credited; two GBP 40 rows after, one for 40 units and one with no quantity, are incomplete, so never 60 credited against 20 observed; a new GBP 60 item under `known_zero` is usage +60, its filled before cost notwithstanding. A billing credit carries no quantity or pricing unit: a credit of −3 posted on a changed resource after the fix leaves the split and the credit without a point, never usage −3 credited; one posted on a resource the ticket did not change is no evidence (FN73) and earns nothing. A currency with no changed resource is a confirmed 0 (FN72): a GBP resource saving 20 beside an unchanged USD resource at 100 gives credit GBP 20 and a confirmed USD 0. An after-only currency is credited too: its before cost is 0, so GBP 1,400 replaced by USD 1,260 at flat demand credits GBP 1,400 and USD −1,260, both shown and compared by hand. When no resource changed, the credit is a confirmed 0 in each currency the scope was billed in; when `G` is missing and resources did change, the credit has no point. So demand never earns credit: with a driver, usage that moves with demand cancels against the demand term; without one, a resource whose own priced items did not change is not in `Sc`. A resource the ticket did not change earns nothing either way, so fixed capacity under rising requests credits 0. PulsusIX compares the credit with its estimate; a shortfall reopens the ticket.

C52 splits any change into what usage did and what the price did, so the owner acts on the first and procurement on the second: S3 at 10,000 GB for GBP 230 then 12,000 GB for GBP 252 is +GBP 22, of which usage +GBP 46 (2,000 GB at GBP 0.023) and price −GBP 24. Working per `sku_price_id` first keeps a shift between items as usage: items at GBP 1 and GBP 3 an hour moving from 50 hours each to 25 and 75 is +GBP 50 usage and GBP 0 price, where one quantity per service would have reported a GBP 50 price rise. The `offset` leaves are shortened alike under the cutoff (§13 pairing). An item new in the later period, or gone from it, is all usage effect when its rows carry a quantity; a credit, which carries none, leaves its service's usage and price effects without a point (a service at GBP 100 for 100 units in both periods with a credit of −3 in the later one: change −3, never usage −3); an item with rows in both periods but a row without a quantity in either leaves its service's usage and price effects without a point, and the change still shows; C52 works per billing account and item, and a service has no parts unless every account found in it, in either window, is complete in both (§13 coverage): an established account at GBP 100 in both periods beside one that joined five days ago with GBP 60 gives no change, usage or price for the service, never 0 or +60. C52 works per item, not per resource: two resources on one item at different effective rates (commitment coverage) show the difference as price. Each split reads the cost and quantity rows of both windows in one statement, with their row counts; C51 and C52 are sent once per ticket or review. Where a source has no `SkuPriceId`, the item is the service and pricing unit, and a mix shift within it reads as price. Calendar months use C52.2, which pins each month at its end and splits per account and item exactly as C52.1, so 100 → 120 GBP is usage +20 when units rose from 100 to 120 at GBP 1, and price +20 when 100 units went from GBP 1 to 1.20.

C53 is `usage_cost` for AI (§14 "Usage estimates", key `(model_id, token_direction, billing_account)`): GBP 3 per million input tokens on the last complete day, and 2,000,000 input tokens counted this hour, give an estimate of GBP 6.00; C53.2 totals per model and C53.3 is E6's spike test per model, so a runaway agent shows within the hour, not after the bill: GBP 20 in the hour after seven GBP 10 hours scores 2. Input at GBP 2 beside output tokens whose counter is in an outage, or that have no price, shows GBP 2 for input in C53.1 and no C53.2 total (E7). The counter must carry the bill's `ModelId` as `model_id`; otherwise the tenant's label map maps it.
