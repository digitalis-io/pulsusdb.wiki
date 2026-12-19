> **Status:** functional specification, version 1.22 (18 December 2026). Passed design review (round 58). Building starts after the PromQL compiler rebuild (#989). Bills arrive only from the separate cost agent (pulsusiq/costql-agent); PulsusDB never fetches from a cloud. Parts: [p1-sources-and-snapshots](CostQL-fd-p1-sources-and-snapshots) · [p2-tags-and-time](CostQL-fd-p2-tags-and-time) · [p3-cost-engine](CostQL-fd-p3-cost-engine) · [p4-api-and-capacity](CostQL-fd-p4-api-and-capacity) · [p5-operations-and-acceptance](CostQL-fd-p5-operations-and-acceptance) · [p6-recipes](CostQL-fd-p6-recipes) · [p7-savings-recipes](CostQL-fd-p7-savings-recipes) · [p8-focus-coverage](CostQL-fd-p8-focus-coverage) · [p9-output-contracts](CostQL-fd-p9-output-contracts) · [p10-bill-lines](CostQL-fd-p10-bill-lines) · [p11-bill-line-sql](CostQL-fd-p11-bill-line-sql) · [p12-personal-data](CostQL-fd-p12-personal-data) · [p13-bill-line-sql-preview](CostQL-fd-p13-bill-line-sql-preview)

# CostQL functional design

**Product:** PulsusDB and PulsusIQ  
**Version:** 1.22  
**Date:** 18 December 2026  
**Status:** Functional design baseline for implementation  
**Audience:** Product engineering, platform engineering, FinOps and enterprise architecture

This file is the overview: the owner decisions, the changes in v1.10a to v1.22, and §1–§6. The design continues in thirteen parts. Section numbers are unchanged from v0.6, so a reference such as "§13" means the same section in every part.

| File | Sections |
|---|---|
| `CostQL-functional-design.md` (this file) | Owner decisions; Changes in v1.10a to v1.22; §1–§6 |
| `vendor-query-comparison.md` | CostQL against a leading monitoring vendor's cost query surface |
| `self-check.md`, `self-check-2.md` | The mechanical checks and the generator that runs every printed request; acceptance numbers recomputed, and where each rule is used |
| `CostQL-fd-p1-sources-and-snapshots.md` | §7 Financial sources and data contract; §8 Ingestion, corrections and snapshot publication; §9 Allocation and operational cost views; §10 Internal infrastructure costs; §11 Reproducible financial reports |
| `CostQL-fd-p2-tags-and-time.md` | §12 Tags, business scopes and resource correlation; §13 Query time and the request |
| `CostQL-fd-p3-cost-engine.md` | §14 The cost engine: routing, names, labels, money, operators; §15 Function catalogue |
| `CostQL-fd-p4-api-and-capacity.md` | §16 The combining layer and unit economics; §17 Query service and API contracts; §18 Capacity, peak demand and planning |
| `CostQL-fd-p6-recipes.md` | §19 Dashboard query catalogue, ordered by the savings loop |
| `CostQL-fd-p7-savings-recipes.md` | §19 savings-loop recipes C47–C53 |
| `CostQL-fd-p8-focus-coverage.md` | §21 FOCUS use-case coverage |
| `CostQL-fd-p9-output-contracts.md` | §19 output contracts: what every request returns and what its panel shows |
| `CostQL-fd-p10-bill-lines.md` | §23 Bill-line exploration: `focus:` labels, the bill-line listing, the bill-line SQL endpoint, its views, access and email masking |
| `CostQL-fd-p11-bill-line-sql.md` | §21 what each bill-line report of part 8's use cases must return, with worked examples; the five concepts, the one place each lives, and the library's defects each fixes |
| `CostQL-fd-p13-bill-line-sql-preview.md` | §21 what each bill-line report of part 8's use cases marked preview must return, those reading SKU Price, with worked examples |
| `reference/bill-line-sql.md` | Not design (OD34): the SQL that answered every worked example of parts 11 and 13 at v1.21, the build's starting point |
| `CostQL-fd-p12-personal-data.md` | §23 personal data masking: where it is looked for, how a pattern masks, the modes, the token and its key |
| `CostQL-fd-p5-operations-and-acceptance.md` | §20 PulsusIQ experience and enterprise operations; §21 Acceptance criteria and implementation plan; §22 References |

**Contents**

1. [Document purpose and authority](#1-document-purpose-and-authority)
2. [Product objectives](#2-product-objectives)
3. [Enterprise users and workflows](#3-enterprise-users-and-workflows)
4. [Release boundaries](#4-release-boundaries)
5. [Functional requirement register](#5-functional-requirement-register)
6. [Architecture and service responsibilities](#6-architecture-and-service-responsibilities)
7. Financial sources and data contract (p1)
8. Ingestion, corrections and snapshot publication (p1)
9. Allocation and operational cost views (p1)
10. Internal infrastructure costs (p1)
11. Reproducible financial reports (p1)
12. Tags, business scopes and resource correlation (p2)
13. Query time and the request (p2)
14. The cost engine (p3)
15. Function catalogue (p3)
16. The combining layer and unit economics (p4)
17. Query service and API contracts (p4)
18. Capacity, peak demand and planning (p4)
19. Dashboard query catalogue (p6)
20. PulsusIQ experience and enterprise operations (p5)
21. Acceptance criteria and implementation plan (p5)
22. References (p5)

## Owner decisions

These bind every part. Where a sentence anywhere in the design disagrees with one, the decision wins and the sentence is a defect.

| ID | Date | Decision |
|---|---|---|
| OD1 | 2026-12-07 | This functional design is the only CostQL design. The earlier designs (the HLD, the TID, D1–D31 and T1–T26, archived under `docs/costql/archive/`) do not bind and are not cited ("forget the existing CostQL") |
| OD2 | 2026-12-07; superseded by OD21 and OD22 on 2026-12-12 | CostQL was a PromQL extension served by the PromQL engine. Superseded: CostQL is a separate cost engine (OD21), reached through the Prometheus endpoints in PromQL's syntax (OD22) |
| OD3 | 2026-12-11, reaffirmed | No `during`, no `billing_period(...)`, no `billing_period_ids` and no other period keyword or parameter ("no during - definitely not"). Time comes only from the request: `time` for an instant query, `start`, `end` and `step` for a range query. A cost series takes a `[range]`, and `@` and `offset` work as in PromQL. The billing period is only the `billing_period_start` label (§13) |
| OD4 | 2026-12-07 | Business-scope permissions are relationship-based (Zanzibar-style), the product-wide authorisation design. The check is deferred and no R1 part builds it ("let's not worry about this thing yet"). §12 states what a reader can see until then |
| OD5 | 2026-12-07 | PulsusDB does FOCUS ingest with its snapshot publication, and the CostQL queries against that data. Drafting, approval, budgets, analysis jobs, the UI and audit views are PulsusIX |
| OD6 | 2026-12-07 | Frozen, reproducible reports are PulsusIX ("that's IX functionality") |
| OD7 | 2026-12-07 | On a cluster, an expression mixing cost and metrics is at least two statements: the cost part and the metric part (§17 gives the counts under OD21) |
| OD8 | 2026-12-07 | Calendar and local-time buckets are one instant query per calendar interval. The engine's range grid stays fixed-step |
| OD9 | 2026-12-07 | Record- and table-shaped results (`breach_intervals`, `capacity_risk`, a table `field()`) are computed by PulsusIX from the series PulsusDB returns. PulsusDB has no records endpoint |
| OD10 | 2026-12-07 | No performance targets now; figures are measured in the build ("let's measure when it comes to it") |
| OD11 | 2026-12-07/08 | A per-tenant tag-to-label map renames a cloud tag key to a metric label name, so cost series join metrics on shared labels ("Yes, add!") |
| OD12 | 2026-12-08; amended by OD38 on 2026-12-18 | Ingest credentials stay with the customer: a cost agent in the customer's infrastructure pushes to PulsusDB; no static keys in ClickHouse. The pull through cloud identity it also allowed is withdrawn (OD38) |
| OD13 | 2026-12-08 | FOCUS 1.5 `RequesterDetails` is kept as delivered, names and emails included ("let's keep it"). The rule that an email is never a label was the design's, not the owner's (the owner, 2026-12-13: "I never said email shouldn't become a label"); it is withdrawn |
| OD14 | 2026-12-08 | The FOCUS 1.5 AI cost recipes (C37–C42) ship in R1 ("initial release") |
| OD15 | 2026-12-08 | FOCUS 1.5 is supported as in v0.6: files declaring FOCUS 1.0 to 1.5 are accepted |
| OD16 | 2026-12-11 | "cost should really be calculated in integer only, at say, pence, or cents, and rendered to be higher denomination in the right currency" (§14) |
| OD17 | 2026-12-11 | "run up to the last fully reported period": a request ending now is served to each source's last fully reported period, never refused (§13) |
| OD18 | 2026-12-11 | "Yes" to: check the query set against the FOCUS standard use cases, add budget and forecast, spikes, commitment discounts and per-customer cost, and drop the four niche recipes (C24, C27, C33, C36) |
| OD19 | 2026-12-11 | Cost queries can use profile data directly, linking CostQL to ProfileQL: "sure why not unless it's a problem" (§16 "Profile operands") |
| OD20 | 2026-12-11 | Asked whether to keep a few example dashboards and build the rest later: "keep all". Every recipe stays in this design and must be right here (part 9) |
| OD21 | 2026-12-12 | Asked to choose between "make CostQL an integral part of PromQL" and "make CostQL separate from PromQL, with an overarching mechanism that lets the two kinds of query be combined", "it resides within PulsusDB": "then let's design for option 2". A separate cost engine in PulsusDB; PromQL unchanged; a narrow combining layer (§14, §16) |
| OD22 | 2026-12-12 | Asked which endpoint shape to use, A being "the same Prometheus endpoints (`/api/v1/query`, `/query_range`). A cost part in the query is recognised and handed to the cost engine, and the combining happens in the same request, so Grafana's built-in Prometheus data source works unchanged with no plugin": "A then" (§14 "Routing", §17) |
| OD23 | 2026-12-12 | Asked whether cost names should carry a reserved prefix (`cost:`) rather than bare names such as `effective_cost`: "I think cost: prefix makes it more distinctive to the standard metric names, and it stops accidental clash with a real prometheus metric called effective_cost". Corrected the same day to `costql:`, as in `costql:effective{team="payments"}`: "it's more about branding and the name being ingrained people's minds"; "I know promql doesn't do that but that's the ql origin so they don't need to. costql is an extension" (§14 "Cost names") |
| OD24 | 2026-12-12 | Asked "Should cost charts always group by tags, with an 'untagged' bar always shown?": "sure that's good". Recipes chart by the engineers' tag labels; untagged spend is always its own series and never spread outside a stated allocation view (§19 "Tags first, untagged always shown") |
| OD25 | 2026-12-12 | Asked "Do you want raw exploration of every bill column as part of this design, or is grouping by the main fields and tags enough?": "Of course, otherwise what's the point of it". Every column of every imported FOCUS dataset, `x_` columns and the datasets now skipped included, is to be explorable: filter and group by any column, list bill lines, and query related datasets together. Applied in §23 (parts 10 and 11) |
| OD26 | 2026-12-13 | Asked "Should the SQL endpoint show requester email addresses, or hide them?" (`RequesterDetails`, as delivered): "We should make the masking optional". A per-tenant setting, masked by default. Applied in part 12 |
| OD27 | 2026-12-13 | Offered summary tables only, a no-plugin bill-line listing, or full bill lines through a JSON data-source plugin, and asked "Should option 2 be added, so small bill-line listings work in Grafana with no plugin?": "2 then". Each bill line its own series with a line-ID label so duplicates survive, the requested columns as labels, in Grafana's built-in table view; capped by the series limit, blank and missing alike, columns as text. Applied in §23 "The bill-line listing" |
| OD28 | 2026-12-13 | Asked "Should email masking also cover email addresses found in tags and provider-specific columns, even though that hides them on charts grouped by that tag?": "Yes, any pii". Masking, per tenant and on by default, covers personal data wherever it appears, each value a stable per-tenant token; with masking off every value is as delivered, labels included (part 12) |
| OD29 | 2026-12-13 | Masking modes per tenant: `off` and `display` (the default), one token for all (part 12) |
| OD30 | 2026-12-13 | Masking at display time, on by default, with the built-in detection: every built-in recogniser, the phone pattern included (part 12) |
| OD31 | 2026-12-13 | Asked "Should masking also scan account and resource names for personal data?" (an account named "alice@x.com sandbox"; scanning adds a little processing to every query that reads those names): "yes". Part 12's name columns |
| OD32 | 2026-12-15 | "clickhouse is not our responsibility." What ClickHouse writes to its own logs (its query log, server log and `system.text_log`) belongs to whoever runs ClickHouse. CostQL's personal-data duty covers PulsusDB's own logs and outputs only (part 12) |
| OD33 | 2026-12-15 | Asked about v1.15's server-wide `query_masking_rules`, which masked every quoted value in every statement: "why would I want that?" and "masking rules are not available for the logs". The design sets no `query_masking_rules` and no ClickHouse logging setting for masking (part 12) |
| OD34 | 2026-12-15 | Asked whether the design should keep exact working SQL for every report or state what each report must return and leave the SQL to the build: "That is he point of design I would have thought". The design states what each bill-line report must return, as worked examples with numbers, which are the build's acceptance tests; the SQL is written and proved in the build (parts 11 and 13) |
| OD35 | 2026-12-16 | "Yes and yes": CostQL supports graduated tier pricing, each band's slice at its own rate (150 hours at GBP 3 to 100 and GBP 2 above are GBP 400), beside volume pricing (GBP 300). Each source declares its providers' mode (part 1); the price for a charge applies it (part 11) |
| OD36 | 2026-12-17 | Asked whether CostQL's savings rate should count unused commitment as waste: "Yes". A savings rate charges unused commitment against the savings: its baseline sums the used Usage lines and its paid side every Usage line, unused commitment included (part 11, comparing two measures), so unused commitment lowers the rate, to 0% or below; with no used line there is no baseline and no rate |
| OD37 | 2026-12-17 | Asked whether CostQL's first version should ship a core set of its reports first: "then keep 206 reports". The first version keeps all 206 reports: the 47 bill-line reports of parts 11 and 13, the 105 FOCUS use cases of part 8 (43 answered by another report) and the 54 recipes and request families of §19; no core-set split |
| OD38 | 2026-12-18 | "I don't think pulsusdb will fetch from cloud directly." PulsusDB fetches no bill: source transport is the push of the cost agent, a separate component (`pulsusiq/costql-agent`) that holds the cloud identity, reads each provider's export, converts it to FOCUS rows and pushes them; a source has no credentials reference. Providers in order: Google Cloud, then AWS, then Azure (§4, part 1 §8) |

## Changes in v1.22

The cost agent's design (`plans/CostQL/agent/design.md`, r2) §7 lists what PulsusDB's import side must offer it, A1 to A14, under the owner's decisions of 18 December 2026 (OD38). Applied to v1.21 (`plans/CostQL/v1.21/`). Parts 1, 2, 4, 5 and 10 change; every other part changes only the decision range in its header. Each change's cases are in the case catalogue: the pushed-delivery cases DL12–DL22 (`case-catalogue-engine.md` §3.11), the import cases IM1–IM3 (`case-catalogue.md` §2.8), and the report cases F03.9, C45.16 and S19.11 (`catalogue/hand-cases-v122-agent.md`).

| Change | Now | Where |
|---|---|---|
| OD38; agent A1 | PulsusDB fetches nothing: transport is the cost agent's push only. A source has no credentials reference; validating cloud credentials and previewing account scopes are the agent's commands; M1 builds the import endpoints, and a further provider is the agent's (DL12) | overview (OD12, OD38, §4, FR01); parts 1, 4, 5 |
| A2 | Manifest versions: `PUT …/manifests/{mapping_version}` registers one immutable version; other content, or a version below the newest, is 409; an import naming a version below the newest is quarantined `stale_sequence`, at create or in the publication step (DL13–DL15) | part 1 §8 "Pushed deliveries"; part 4 |
| A3 | An import is created, filled part by part and committed; a create resent returns it with its rows per part and the parts it holds, and a resent part or commit changes nothing; a load or readiness failure is replay-eligible (DL16) | part 1 §8; part 4 |
| A4 | A provider sequence is a list of non-negative integers its manifest names, compared element by element, kept per source, dataset and scope (DL17) | part 1 §7, §8 |
| A5 | A delivery's identity is its delivery ID and content hash, defined in part 1; a resend with the same hash returns the import whatever its state; another hash is `sequence_conflict`; step 3 recomputes the hash (DL18) | part 1 §7, §8 |
| A6 | A quarantine answer carries the scope's active sequence (DL19) | part 1 §8; part 4 |
| A7 | The source and import endpoints authenticate and resolve the tenant as the bill-line endpoint does (DL20) | part 1 §8 |
| A8 | Google rows reach PulsusDB in FOCUS's credit and commitment shape through the agent's conversion: research R11's Google row answers as the separate Credit row (discount unchanged, 0%), R9's utilization is the covered share (100%), and a credit counts in the pricing-currency report (F03.9) | `case-catalogue.md` §2.4, §2.6 |
| A9 | No import check tests a unit price times `PricingQuantity` against the cost (IM1) | part 1 §7 |
| A10 | A source declares the providers its rows can carry; one that declares an open set (a marketplace feed) is never excluded on `provider`, so `provider="Example Seller Ltd"` reads its rows under its cutoff (C45.16) | part 1 §7; part 2 §13 |
| A11 | `ServiceName`, `ServiceProviderName` and `InvoiceIssuerName` may be null on a declared row class; `ServiceName` stays Nullable in the sorting key, with `allow_nullable_key = 1` (IM3, S19.11) | part 1 §7; part 10 |
| A12 | A connector can record its own failed check as a failed import with no parts; nothing publishes (DL21) | part 1 §8 |
| A13 | A validation import carries its manifest inline, runs every import check and ends `validated` or `failed`; it registers nothing and never publishes (DL22) | part 1 §8 |
| A14 | An unsupplied list or contracted cost is declared on a row class, a predicate over delivered columns (IM2) | part 1 §7 |

## Changes in v1.21

The case catalogue (`plans/CostQL/case-catalogue.md` and `catalogue/`, passed in catalogue reviews r29, r31 and r33) applied to v1.20 (`plans/CostQL/v1.20/`), whose changes follow. Parts 1, 3, 8 and 11, `self-check.md` and the reference SQL change; every other part changes only the decision range in its header.

| Change | Now | Where |
|---|---|---|
| F17, research R18 | Invoice reconciliation reads the selected month's bills whole, by issuer, invoice and currency: an October-usage refund on the November invoice counts, INV-11 gives 1,575, not 1,595 | part 8 |
| r56 1 | Part 8's rows take the month from the dashboard: `billing_month="$billing_month"` (or `=~"$billing_months"`), and the two month-over-month rows pin their windows at `$month_end` and `$previous_month_end`; with November selected the invoice row returns November's INV-11, 1,575. Every other printed month, date or pinned time is a worked example the text names as such (part 2 §13, the recipes' pinned requests, part 10's statement count) | part 8 |
| r56 note | D9's check reads `CommitmentDiscountStatus` alone; an unused capacity reservation's billed cost stands | part 1 |
| r2 pre-review | Usage estimates keep the bill per billing currency: an account that bills a key in two currencies shows each currency's billed hours and no estimate (`several_currencies`), never one summed amount (§14 E1) | part 3 |
| r2 pre-review | `commitment_coverage_state`'s `covered` and `unused` come from the commitment columns alone, so a file without eligibility details still keeps unused commitment out of every baseline (LS30 30%, R4 −33.3%, ZU23 −12) | part 1 |
| r2 pre-review | The untagged series named in the design's own worked answers: FN37.1 (part 3), AT47, AT51, AT61 (part 5) | parts 3, 5 |
| r2 pre-review | A billing credit carries no quantity or pricing unit, so it never counts as usage: `effects` and `credit` (FN71, FN72) leave a split with a credit row without a point, and `changed` (FN73) takes no row without a pricing unit as a priced item. A service at GBP 100 for 100 units in both windows with a credit of −3 in the later one is change −3, usage and price no point, never usage −3; a credit on a resource a ticket did not change is no evidence and earns nothing (AT71 (r), AT75) | parts 3, 5, 7 |
| r2 pre-review notes | D22's declaration covers list and contracted cost only (billed and effective cost are the bill); the average-rate statement returns NULL only at 0 signed cores, as part 11 states (a correction-only group of −20 over −4 cores is 5) | part 1; reference SQL |
| S26, research R2 | Unit cost divides effective cost (D21): transfer billed 10, effective 8 for 40 GB is 0.20 per GB, not 0.25 | part 11; `reference/bill-line-sql.md` |
| Research D9 | The import refuses a covered or unused row whose BilledCost is not 0 | part 1 |
| Research R8, ZU24 (D22) | A cost column the source declares unsupplied on a class of lines (a covered or marketplace line's list and contracted cost, delivered as 0) is stored NULL and is unknown: a sum over it is unknown, and so is every discount, saving or rate reading it. List 100 and effective 80 beside a covered line of effective 7.20 whose list is unsupplied: effective 87.20, the discount unknown, not 12.8% | part 1 §7; part 3 "Known, zero and unknown"; part 11 typed values; reference SQL |
| Reversals (D23) | A count a report sums line by line, CoreCount, takes the line's sign, so a reversal takes its cores back: 4 cores at 20, reversed and re-entered at 16, is 4 per core, not 4/3 | part 11 typed values; reference SQL |
| ZU23, LS20 | FN12's commitment and total savings examples take a zero baseline where the scope holds only unused commitment: GBP 12 unused is a saving of −12, not no point | part 3 FN12 |
| OD36 | The savings rate counts unused commitment as waste, as v1.20's rule (comparing two measures, part 11) already did in every report that computes one: the savings rates S27 and S28 (FOCUS use cases F81 and F82 answer through them) and C45.5; the same rule gives the discount percentages S19 (F62), F34 and FN13 and the commitment savings S34 (F59). Research R4 gives −33.3%, not the use case's +20.0%. No answer and no hand case changes | overview; part headers |
| OD37 | The first version keeps all 206 reports; no core-set split | overview; part headers |

## Changes in v1.20

Design review r55's six findings (of v1.19) and OD35, applied to v1.19 (`plans/CostQL/v1.19/`), whose changes follow. Parts 1, 8, 11 and 13, `self-check.md` and the reference SQL change; every other part changes only the decision range in its header.

| Change | Now | Where |
|---|---|---|
| OD35 | The price for a charge applies each provider's declared tier mode: Volume, the band reached prices the whole total; Graduated, each band its own slice, with the average rate where a report shows one rate. Part 1's capability manifest declares the mode | parts 1, 11, 13 |
| r55 1, 5 | Comparing two measures is C45.5's: a discount or savings rate compares Usage lines, the baseline (list or contracted) without unused commitment, the paid side with it; billed totals keep every line. Part 8's invoice-discount row and both savings-rate reports follow it: GBP 100 prepaid and GBP 100 covered usage give 0%; GBP 1,000 list and 700 effective with GBP 80 unused give 30% | parts 8, 11 |
| r55 2 | The recorded-price comparison's public comparator is the line's own recorded public price; C1's comes from the price for a charge | part 13 |
| r55 3, 4 | The tier that applies is chosen from the account's total of the subject across its billing currencies, and a price is listed only where it is in force at the start of one of those charges | parts 11, 13 |
| r55 6 | The SKU report states its whole order once, every key in sequence; the particular-SKU report takes it | part 11 |
| Zero quantity | A total of 0 or none takes no price; the reference SQL now reads a missing minimum as 0 throughout, and its known-defect note is removed | part 11; `reference/bill-line-sql.md` |

## Changes in v1.19

Design review r54's five findings and its notes, and the owner's approved restructuring of the bill-line reports after a second architect's review of v1.18 ("Yes to all", 16 December 2026), applied to v1.18 (`plans/CostQL/v1.18/`), whose changes follow. Parts 3, 11 and 13, `self-check.md` and the reference SQL change; every other part is unchanged.

| Change | Now | Where |
|---|---|---|
| Structure | Part 11's twenty rules become five concepts that every report gets from the report compiler: which lines and typed values (the cost engine's own `line_selection` and `kinds`: money exact and within its currency for every report, not those a rule listed), the row key, the price for a charge (`applicable_price`, holding the band and eligibility rules), and comparing two measures. The old rule numbers remain as tags on the examples, each mapped to the concept that fixes it. Part 3 names the report compiler: it compiles each report's declaration into one parameterised statement when PulsusDB is built | parts 3, 11, 13 |
| Root of r52 to r54 | Every price a report applies to a quantity comes from the price for a charge; each such report declares subject, quantity, time, kind and account; the rest declare bands compared or prices listed, and `examples_check.py` finds a report reading SKU Price without one. The recorded-price comparison no longer finds C1's price by SKU price ID, which contradicted the band rule | parts 11, 13 |
| r54 1 | The recorded-price comparison publishes each line's applicable public and C1 prices: 150 covered hours recorded at GBP 2.50 against C1's GBP 2 above 100 hours, under its own ID, differ by GBP 75 | part 13 |
| r54 2 | The negotiation report gives one row for each overlap of a C1 band with a public usage band, with the overlap's bounds: C1 at GBP 2 throughout against public GBP 3 to 100 hours and 2 above shows 33⅓% to 100 hours and 0% above | part 13; part 11 |
| r54 3 | The planned workload's named price applies only where its band covers the plan; otherwise the plan keeps one row with no price | part 13 |
| r54 4 | A discount's lines are every line but a prepaid purchase, for the savings rates and the discount alike; billed totals keep it (comparing two measures) | part 11 |
| r54 5 | The tier that applies classifies public tiers too and lists none "Not eligible" for the account | part 13 |
| r54 notes | The listing count is the run's (`self-check.md`); a report's rules are derived from its declaration, so a price report missing a rule is found | `self-check.md` |

## Changes in v1.18

Design review r53's four findings and its notes (of v1.17), applied to v1.17 (`plans/CostQL/v1.17/`), whose changes follow. Parts 11 and 13, `self-check.md` and the reference SQL change; every other part is unchanged.

| Change | Now | Where |
|---|---|---|
| r53 1 | The projection finds each charge's SKU, region and unit from its public usage price and prices it at C1's contracted band covering its account's total, not at a contracted price of the charge's own SKU price ID: 150 hours billed at a flat GBP 3 project to GBP 300, a GBP 150 reduction (D16). The negotiation report likewise matches its public price by SKU and band, not by SKU price ID | part 13; part 11 D16 |
| r53 2 | A discount sums the same lines on every side (D18): covered usage billed 0 keeps its list and contracted cost, so GBP 100 of effective cost against 200 of list is a 50% effective discount, not 0% | part 11 |
| r53 3 | A price that rates usage is a usage price (D19): the tier that applies lists no purchase price; the negotiation report and the planned workload read no purchase price beside a usage rate | parts 11, 13 |
| r53 4 | D9 states the SKU reports' whole order once, every key in sequence, so the 100th row is determined: of two groups starting together, the one ending first | part 11 |
| r53 notes | Each rule's last column lists every report it applies to, as `examples_check.py` derives it from the report rows; examples are counted, not compared as a set; the reference SQL's zero-quantity band test is recorded there as a known defect of the build input | part 11; `self-check.md`; `reference/bill-line-sql.md` |
| Sweep | A public price stating no eligibility is open to every account, "Eligible" in the eligible-price report, not "Unresolved" (D12) | parts 11, 13 |

## Changes in v1.17

Design review r52's two findings and its note (of v1.16), and OD34, applied to v1.16 (`plans/CostQL/v1.16/`), whose changes follow. Parts 8, 10, 11, 12 and 13 and `self-check.md` change, and every part's header names OD34.

| Change | Now | Where |
|---|---|---|
| r52 1 | The tier that applies finds a charge's SKU and unit from its public price, tiered or flat, so usage billed at a flat public rate counts toward the negotiated tier its total reaches; only the prices it lists as tiers must be tiers (D16) | parts 11, 13 |
| r52 2 | The next-tier report reads a missing minimum as 0: a first tier up to 100 hours with no minimum is 100 wide, and is listed before the tier above it; its minimum is still returned as published (D16) | parts 11, 13 |
| r52 note | An engine error's exception name is the last bracketed upper-case name in the engine's message, never an earlier one; `p12_logs.py` reads the last, and a ninth failing statement quotes a bracketed value before the name | part 12 |
| OD34 | Parts 11 and 13 state each of the 47 bill-line reports as what it reads, what one row is, the columns it returns in order and its order, with 68 worked examples covering every report and every finding of r43 to r52 on them; each rule lives in one named place of the report compiler, `price_band` among them (D16). Removed: the 47 statements, now `reference/bill-line-sql.md`, build input, and `self-check.md`'s hand-case table, now the examples. AT111 judges the build's reports by the examples | parts 8, 10, 11, 13; `self-check.md` |

## Changes in v1.16

Design review r51's three findings and its kind-check note (of v1.15), and OD32 and OD33, applied to v1.15 (`plans/CostQL/v1.15/`), whose changes follow. Parts 1, 4, 10, 11, 12 and 13 and `self-check.md` change; every other part changes only the decision range in its header.

| Change | Now | Where |
|---|---|---|
| OD32, OD33 | Removed: the two `query_masking_rules`, `log_queries = 0` and `log_queries_cut_to_length` in the tenant profile and on cost-engine statements, and every claim, AT116 item and check about ClickHouse's query log, server log or `system.text_log`. The logs table covers PulsusDB's own log lines only | parts 10, 12 |
| r51 1 | Of the finding, ClickHouse's server log and debug lines are out of scope (OD32). PulsusDB's own: the line for `POST /api/v1/cost/sql` holds the statement's length and query id, never its text; an engine error is logged as its query id, code and exception name, never its message, so a typo `PrincipalId = "ops@example.org"` leaves no value in PulsusDB's logs; an import error names the column and row, never the value, in every mode | part 12 |
| r51 2 | A price comparison at a quantity accepts a flat public rate covering it, and a price with no minimum covers a quantity from 0, in the comparison and in the tier that applies (D16) | parts 11, 13 |
| r51 3 | Invoice details are reconciled from both sides, each without tax (D17); both reconciliations filter each side to the invoice before joining; part 1 says an amount on either side alone is a variance | parts 1, 11 |
| r51 kind check | `ckinds.py` and the evaluator give `INVALID_CONTEXT` for `rate(costql:demand:cpu_cores[1h])` and `stddev_over_time(costql:effective[1h])`, and agree on every upstream function over a cost name or capacity measure (`kind_sweep.py`); the design is unchanged | `self-check.md` |
| Notes | The Grafana pairing example sets Min interval and Max data points alike | part 4 |

## Changes in v1.15

Design review r50's four findings (of v1.14), applied to v1.14 (`plans/CostQL/v1.14/`), whose changes follow. Parts 4, 5, 10, 11, 12 and 13 and `self-check.md` change; every other part is unchanged.

| Change | Now | Where |
|---|---|---|
| r50 1 | A cost query's matcher value is bound unchanged, so `team=~".*ops@example.org.*"` keeps `payments` out; v1.14's binding with each pattern match replaced by `[masked-literal:H]` is removed | part 12 |
| r50 2 | The logs table: the cost engine sends a statement with a matcher value on a masked label with `log_queries = 0`; two `query_masking_rules` mask every quoted literal in ClickHouse's server log at every level; the request log replaces each such matcher value whole; AT116 covers the three logs. Removed: v1.14's claim that the server log at `information` holds no query text (its `error` lines do) and its two pattern rules at `debug` | parts 10, 12 |
| r50 3 | `cost_windows_of` routes a request to the combining layer as `cost_windows_from` does; a Grafana companion and its cost panel share Min interval, Max data points and time range | parts 4, 5 |
| r50 4 | The eligible-price report classifies each price by D12 and lists `Eligible`, then `Unresolved`, with its `Eligibility`; v1.14's filter admitting complex scope as eligible is removed | parts 11, 13 |

## Changes in v1.14

Design review r49's four findings and two notes (of v1.13), OD28's remaining places, and two gaps the plain-English guide found, applied to v1.13 (`plans/CostQL/v1.13/`), whose changes follow. Parts 2, 3, 4, 8, 10, 11, 12 and 13 and `self-check.md` change; every other part is unchanged.

| Change | Now | Where |
|---|---|---|
| r49 1 | Inventory tag observations (`EntityTags`, the source of `"resource_tag:<key>"`) and classification values (`ClassificationValue`, of `"business:<key>"`, with the explanations that quote a value) are masked places; every label a place gives is listed beside it, and `places_check.py` holds parts 1 and 2's label tables to it | parts 2, 12 |
| r49 2 | A metric operand's matchers on a masked label test the masked value, so a team chosen from discovery keeps its price per request | part 4 |
| r49 3, 4 | The projection and the tier report match published prices in the pricing currency (D15): the projection with `PricingCurrencyEffectiveCost`, the tier report returning `PricingCurrency` beside the unit price | parts 11, 13 |
| OD28: logs, the audit, exports | No tenant SQL statement reaches ClickHouse's query log (`log_queries = 0`); a matcher value compared with a masked place is bound with its matches masked; an export keeps what its mode showed when made | parts 10, 12 |
| `rate()` on a cost name | One code, `INVALID_CONTEXT`, as §14's routing says | part 3 |
| Grafana | A panel sends its cost parameters as leading `# cost_…=` comment lines; a companion panel names its cost query with `cost_windows_of` | parts 2, 4 |
| Notes | Part 11 references that now include part 13 (parts 8, 10); part 12's cost figures from a quiet machine, with the spread of the two runs | parts 8, 10, 12 |

## Changes in v1.13

Design review r48's five findings (of v1.12), applied to v1.12 (`plans/CostQL/v1.12/`), whose changes follow. Parts 4, 10, 11 and 12 and `self-check.md` change, part 8 changes only its pointers to the preview statements, and part 11's thirteen preview statements move, unchanged, to the new part 13 to keep part 11 under 60 KB; every other part is unchanged.

| Change | Now | Where |
|---|---|---|
| r48 1 | Part 12's masked-places table is the one list of what is masked, `CommitmentDiscountName` among its six name columns; part 10's views, the label reads, discovery and the listing are generated from it, and `places_check.py` compares every other list with it | parts 10, 12 |
| r48 2 | A token already in a value is never masked again, inside a name included | part 12 |
| r48 3 | The combining layer masks a metric operand's label by the rule of the place its cost-side label comes from, so a team tagged with an address keeps its price per request in every mode | parts 4, 12 |
| r48 4 | The published-rate comparison prices a charge in its pricing currency (D15) | parts 11, 13 |
| r48 5 | A capped listing over its cap answers `at least {max_series + 1} series, limit {max_series}` | part 10 |
| Cost | A value with neither `@` nor `+` is returned unscanned; the two built-in scans stay two; part 12's Cost row gives each path's CPU and the machine's load | part 12 |
| Checks | `places_check.py`; `p12_combine.py`; the hand cases of r48 2 and 4; the listing's message; the access record's setting name | `self-check.md` |

## Changes in v1.12

Design review r47's five findings (of v1.11) and OD31, applied to v1.11 (`plans/CostQL/v1.11/`), whose changes follow. Parts 10, 11 and 12 and `self-check.md` change; every other part changes only its header.

| Change | Now | Where |
|---|---|---|
| r47 1 (OD30) | The phone pattern masks by default, as every built-in recogniser does | part 12 |
| r47 2 | A pattern masks its whole match, never a group inside it; it is matched against one value at a time | part 12 |
| r47 3 | The token secret never changes, so every token stays as it was for the tenant's life | part 12 |
| r47 4 | An empty value stays empty, so coverage is unchanged; a masked number is `[masked-number:H]`, distinct from the string with its digits | part 12 |
| r47 5 | `Unresolved` is decided before `Eligible`, by complex scope or an eligibility member the rule does not read; a projection is given only for `Eligible` | part 11 (D12) |
| OD31 | The account, resource and charge name columns are scanned by the same recognisers; only the match is replaced | part 12 |
| Checks | `p10_mask.py` covers every masking feature, the hand cases of r47 3 and 4 included, with one break each; `identity_check.py` adds the eligibility rule | `self-check.md` |

## Changes in v1.11

Design review r46's eight findings (of v1.10c), the mid-month billing period, OD28, OD29 and OD30, and the owner's correction of 2026-12-13 that the rule "an email is never a label" was the design's, not his, applied to v1.10c (`plans/CostQL/v1.10c/`), whose changes follow. Parts 1, 2, 8, 10 and 11 and `self-check.md` change, part 12 is new; every other part changes only its header.

| Change | Now | Where |
|---|---|---|
| r46 1, 2; OD28, OD29, OD30; the correction | Personal data, not only requester addresses, is masked wherever it appears: FOCUS's `Name` and `Email` and the email pattern. Modes `display` (the default) and `off`; masking covers SQL, labels, discovery and the listing alike, and `off` shows every value, labels included. Each value is a stable per-tenant token, so two people stay two groups | part 12, part 10, part 2 §12 |
| r46 3 | The invoice listing selects and groups by issuer and invoice | part 10 |
| r46 4 | The compute chart groups both queries by `pricing_unit` and `billing_currency`; its statement by `resource_key` | part 8, part 11 |
| r46 5 | A resource is grouped by `resource_key`, which the views carry as a column (§7 defines its text) | part 1 §7, part 10, part 11 (D12) |
| r46 6 | The tag report keeps each value's JSON type (D7) | part 11 |
| r46 7 | A contracted rate is offered only to accounts its eligibility admits, complex scope returned as `Unresolved`; tiers per billing account (D12) | part 11 |
| r46 8 | The endpoint table lists 405, 401, a bad tenant header, the request deadline (503 `timeout`, the statement cancelled) and an overloaded store with its own message | part 10 |
| Mid-month billing periods | A month's bill is `billing_month`, every period starting in the month; part 11's month ranges test the period's start (D14) | part 2 §13, part 8, part 11 |
| Checks | `identity_check.py` reads every statement and query of parts 8, 10 and 11 for scope, returned scope, resource, tag type, unit and contract rules; `p11_sweep.py` adds the month class; `p10_mask.py` covers every place, mode and build | `self-check.md` |

## Changes in v1.10c

Design review r43's finding 9 and its note that the HTTP layer was never tested, OD26 and OD27, and review r45's six findings (of v1.10b), applied to v1.10b (`plans/CostQL/v1.10b/`), whose changes follow. Parts 1, 2, 4, 8, 10 and 11 and `self-check.md` change; every other part changes only the decision range in its header.

| Change | Now | Where |
|---|---|---|
| r43 9: one SQL profile for every tenant | Each tenant has its own settings profile and quota, created from its settings and altered at start and at each configuration reload; a tenant whose alter fails answers 503 until one succeeds | part 10 "The tenant's SQL user", part 4 §17 "Limits" |
| r43 note: the HTTP layer untested | The outcome table maps each engine code to a status: 200, 400, 404, 422, 429, 503. The profile holds the answer until the statement ends (`http_wait_end_of_query`), so a cap that fires past the first rows is a 422, not a 200. The quota counts statements and rows read; a run-time quota never counted | part 10 "The bill-line endpoint" |
| OD26: requester email masking | `cost.requester_email` per tenant, `masked` by default; every email address in `RequesterDetails`, `PrincipalId` and `CredentialId` masked in the views and in every cost-engine read; set only in the server's configuration; each change recorded | part 10 "Requester email masking", part 2 §12 |
| OD27: the no-plugin listing | An instant query whose `by` names `line_id` and the wanted `focus:` columns: one series per bill line, capped by `cost.max_series`; `line_id` registered | part 10 "The bill-line listing", part 1 §7 |
| D11: a bill line counted once per array element | The burn-down counts each line's `EffectiveCost` once per commitment, and the three program-type reports each line once per program type | part 11 |
| r45 1, 2: identifiers read without their scope | An invoice is matched with its issuer, a SKU and SKU price with the provider, a commitment with its contract; a charge is compared only with the price of a contract that covers it (D12) | part 11, part 8 |
| r45 3, 4: precision and case | Quantities and ratios at the stored precision; transfer descriptions matched without case (D13) | part 11 |
| r45 5: one month, two billing-period starts | Grouped by `billing_month`, the billing period's year and month | part 8, part 1 §7 |
| r45 6: four reports without their charge dates | Each has a part 11 statement of its name returning every group's first charge start and last charge end; part 8 points to it | part 8, part 11 |
| Checks | The HTTP contract through a stand-in (`p10_http.py`), masking (`p10_mask.py`), the listing (`p10_listing.py`), every identifier with its scope (`identity_check.py`), D11 and D13's classes (`p11_sweep.py`), dates left to part 11 (`p8_columns.py`) | `self-check.md` |

## Changes in v1.10b

Design review r43's findings 3–8 and review r44's five findings (of v1.10a), applied to v1.10a (`plans/CostQL/v1.10a/`), whose changes follow. Parts 8 and 11, part 10's AT111 and `self-check.md` change.

| Change | Now | Where |
|---|---|---|
| r43 3: the closing charge | Every charge window tests the charge's start (D1) | part 11 |
| r43 4: currencies added together | Every sum of money is per currency, and an amount is ordered within its currency (D2); applied cost is exact (D3) | part 11 |
| r43 5: the projection's rate | Each charge is priced at the rate in force at its start (D4); the tier report lists every rate in force over the period (D5) | part 11 |
| r43 6: contracted savings | The unit-price difference times the quantity (D6) | part 11 |
| r43 7: tag sets | Grouped by the parsed key/value set (D7) | part 11 |
| r43 8: the particular SKU | Filtered to that SKU (D8); the SKU reports order on every grouping column before `LIMIT` (D9) | part 11 |
| Capacity reservation report | Returns the reservation it groups by (D10) | part 11 |
| r44 1: unit cost | Both rates and their totals read only usage with a consumed quantity (`"focus:ConsumedQuantity"!=""`) | part 8 |
| r44 2: account entity | Grouped by each account's and sub-account's name and type as printed on the bill, beside the IDs | part 8 |
| r44 3: application spend | Over the selected range (`$__range`), grouped by billing period | part 8 |
| r44 4: daily anomalies | `[1d]`, sent with `step=1d` from midnight UTC, whatever the dashboard's resolution | part 8 |
| r44 5: ratio and saving reports | The five reports also return their published totals, so a group whose ratio has no point still shows | part 8 |
| Part 8 checks | Every library output column is a compared key or value, a column its identifier determines, or a first or last charge time (`p8_columns.py`); renamed accounts, priced usage with no consumed quantity and a model with input tokens only in the random sets | `self-check.md` §1 |
| Bill-line test (AT111) | Each statement part 11 changes is checked against its answer under part 11's rules, computed in Python apart from the SQL; column names, every column and row order are compared; each view is listed with every column | part 10, `self-check.md` §1 |

## Changes in v1.10a

Design review r43's findings 1 and 2 and its part 8 sweep note, applied to v1.9 (`plans/CostQL/v1.9/`). Part 8 and `self-check.md` change; every other part is v1.9's text.

| Change | Now | Where |
|---|---|---|
| r43 1: tag coverage | Unknown tag evidence withholds only its own billing currency's point (`unless on (billing_currency)`) | part 8 |
| r43 2: merged report groups | Five rows group by the library's columns as `focus:` labels: credit memos and billed sources by `InvoiceId`, credit targets and resource components by `ChargeDescription`, commitment purchases by `CommitmentDiscountUnit`, `CommitmentDiscountQuantity` and `ChargeFrequency` | part 8 |
| Part 8 break sweep | No break is called equivalent where a cutoff or another currency's rows can change its answer | `self-check.md` §1 |
| Part 8 | All 105 rows value-checked: 63 by CostQL queries, 14 of them with `focus:` labels; 42 by part 11's statements | part 8, part 11 |

**Issue text that v0.7 changes.** The issue bodies follow this design; these passages need bringing in line.

| Issue | Passage | Now |
|---|---|---|
| #924 | "One epoch per tenant pins facts, definitions, identity and allocation views together" (K3) | Two identifiers, §8 |
| #924 | provider sequence not stated | §8 "Provider sequence" |
| #925 | "In a range query `r` must equal `step`" (K10) | Any range, §13 |
| #925 | `x-pulsus-validate`; the error `code` field; `POST /api/v1/cost/queries/{id}/cancel`; `POST /api/v1/cost/metadata/tags/{keys,values,quality}`; `registry_version` | §17, §12 |
| #925 | `cost_records`; "`count`, `min`, `max` and `avg` work over series" (K29) | §14 "Rows and series" |
| #925 | "A float operand drops the decimal" (K14) without literal rules | §14 "Money in integers" |
| #926 | `convert_currency` rate instant not stated | §15 FN37 |
| #927 | "half-even rounding with largest-remainder residuals" | §9 |
| #927 | `activity("name@v")` | Activity counters, §16 |

## 1. Document purpose and authority

This document defines the functional behaviour of CostQL, its supporting financial data services and its use in PulsusIQ. It supersedes the earlier 0.1 to 0.22 drafts. It includes the query-function catalogue, enterprise tag operations, correlation with infrastructure metrics, APIs, chart recipes, financial reporting, capacity analysis and acceptance criteria.

The words **must**, **must not** and **shall** define requirements of the proposed Pulsus implementation. They do not assert that the functionality already exists. Source standards are identified in the references; product-specific behaviour is defined here.

**Authority.** The owner decisions above, then this design. `plans/CostQL/assessment.md` assessed v0.5 against the archived designs; it is a historical record, and none of its recommendations is an acceptance requirement. The issue bodies (#921, #924–#927) follow this design.

**Time comes only from the request** (OD3). The window rules are owned by §13.

CostQL is a separate cost engine in PulsusDB, reached through the Prometheus query endpoints in PromQL's syntax and combined with metric queries by a narrow combining layer (OD21, OD22). The ingestion, identity, classification, allocation and reporting services provide the facts and policies on which it operates. Query execution is read-only. Publishing definitions and replaying imports use separately authorised APIs (§17).

## 2. Product objectives

CostQL shall let an enterprise answer:

1. What does each provider, region, database cluster, platform, application and business product cost?
2. Who owns that expenditure, how was shared cost allocated, and which amounts remain unexplained?
3. What is the cost per useful unit of activity, such as a successful API operation, database query or delivered message?
4. Which resources appear underused, and which spare capacity is required for peaks, failover, maintenance or growth?
5. Which proposed change satisfies the applicable reliability and performance policy, and which financial benefit would it actually deliver?
6. Can a previously issued report be reproduced and explained after bills, tags, policies or organisational ownership change?

The initial enterprise pilot shall demonstrate one complete service or database workflow across cost, tags, resource identity and operational evidence. Broad source coverage and general optimisation are later capabilities. A source must not be presented as complete infrastructure cost when required cost components are unavailable.

## 3. Enterprise users and workflows

| Role | Primary workflow | Required outcome |
|---|---|---|
| FinOps analyst | Discover tags, classify spend, investigate changes and publish allocation views | Scoped totals reconcile; ownership and residuals are explainable |
| Finance/report owner | Reconcile source amounts, freeze a reporting view, export it and issue adjustments | Reproducible figures with source and policy lineage |
| Application/product owner | Compare total cost and cost per agreed useful operation | Consistent metric definitions, attribution and quality indicators |
| Platform/database engineer | Compare capacity and consumption, inspect peaks, evaluate a candidate | Evidence of bottlenecks and policy compliance, with uncertainty |
| Procurement | Assess contracted prices, commitments and the cash effect of a change | Cash savings, released capacity and future avoided expense kept distinct |
| Administrator | Configure sources, retention and query limits | Tenant isolation with auditable operations; business-scope isolation when relationship-based permissions exist (§12) |

These workflows use explicit business scopes such as legal entity, cost centre, product and environment. Finance and engineering may use different approved allocation views of the same source facts. A view must identify its purpose, basis and policy. Official chargeback is an optional reporting capability; trustworthy showback and source lineage are foundational. The FinOps Framework and its Allocation, Unit Economics and Invoicing capabilities inform these roles [R01-R04].

## 4. Release boundaries

| Release | Functional boundary | Completion criterion |
|---|---|---|
| R1: Financial and classification foundation | FOCUS import, revisions, the cost engine and combining layer with exact money, raw/business tags, tenant isolation, identity registry, source metadata, pinned reproducible answers and billing charts | One supported source can be classified, queried and reproduced without double counting |
| R2: Operational enterprise pilot | Historical telemetry/topology links, workload allocation, internal rate cards, estimates, unit economics and descriptive capacity | One application or database in use has a defensible cost and capacity dashboard with visible coverage |
| R3: Planning and constrained optimisation | Analysis jobs, validated candidate models, forecasts, budgets and commitment analytics, built by PulsusIX on PulsusDB series; the commitment dataset in PulsusDB | Each assessment identifies its pinned evidence, policy, limitations and financial benefit |

R1 source transport is the cost agent's push (OD38); PulsusDB fetches nothing from a provider. CSV with explicit encoding and schema, and Parquet with exact numeric decoding, are the initial interchange formats. Provider-native billing transformations are the cost agent's, one provider at a time (Google Cloud, then AWS, then Azure); a feed is supported only after its capability profile and fixtures pass acceptance. No universal support for every provider's latest FOCUS version is implied.

Infrastructure discovery can reuse PulsusIQ inventory capabilities. The R1 identity registry accepts imported identity and ownership mappings; automated temporal linkage is an R2 deliverable. The first R2 workload adapter shall be selected against the pilot's actual metrics and topology. This is a deployment choice, not a change to the contracts in this document.

## 5. Functional requirement register

| ID | Requirement | Release |
|---|---|---|
| FR01 | Register a source, its scope and expected coverage, and its capability manifest versions (declared schema and delivery semantics) | R1 |
| FR02 | Import and validate exact source data; expose errors, quarantine and replay status | R1 |
| FR03 | Publish revision-consistent cost facts with source and correction lineage | R1 |
| FR04 | Query billed, effective, list and contracted costs with explicit currency and units | R1 |
| FR05 | Filter, group and discover typed tags; distinguish missing, unknown, null and empty | R1 |
| FR06 | Publish versioned business classification and ownership rules with precedence and history | R1 |
| FR07 | Enforce tenant isolation (R1). Business-scope, sensitive-field, metadata and export permissions arrive with relationship-based permissions (OD4); until then §12 "Access before relationship-based permissions" governs | R1 tenant; later the rest |
| FR08 | Take every query's time only from the request, for all query branches (§13) | R1 |
| FR09 | Return coverage, attribution, source state and pinned identifiers with every result (§17 `cost` member) | R1 |
| FR10 | Pin answers so PulsusIX can freeze and export a reproducible report, with explicit later restatements (OD6) | R1 PulsusDB pins; reports PulsusIX |
| FR11 | Map cost and metric identifiers to canonical historical entities | R1 registry; R2 automated correlation |
| FR12 | Allocate direct and shared cost with conservation and visible residuals | R2 |
| FR13 | Preserve provider-supplied allocation and compose it with internal allocation stages | R1 source preservation; R2 composition |
| FR14 | Price supported infrastructure from versioned rates and usage, with estimate coverage | R2 |
| FR15 | Ingest controlled internal cost pools/rate cards for private and on-premises infrastructure | R2 |
| FR16 | Calculate versioned unit metrics using matched cost and activity populations | R2 |
| FR17 | Display database, regional, namespace, application and route economics | R1/R2 by recipe |
| FR18 | Measure capacity, observed consumption, peaks, quantiles and exceedance without display-resolution bias | R2 |
| FR19 | Evaluate candidate configurations against workload, SLO and resilience constraints | R3, PulsusIX |
| FR20 | Distinguish immediate cash savings, released capacity and future avoided expense | R3, PulsusIX |
| FR21 | Create, cancel, retain and query immutable analysis jobs separately from dashboard refreshes | R3, PulsusIX |
| FR22 | Provide forecasts, budgets, anomalies and commitment views with explicit prerequisites | R3, PulsusIX; commitment names PulsusDB |
| FR23 | Serve every supported cost name and function through the cost engine under the rules of §14, with PromQL answers unchanged | R1 onward |
| FR24 | Provide query validation, cancellation, bounded results and deterministic exports | R1 onward |
| FR25 | Expose source, mapping, allocation and data-quality problems as actionable drill-downs | R1/R2 |
| FR26 | Audit source, policy, entitlement, report and analysis lifecycle changes | R1 onward |
| FR27 | Protect interactive workloads from expensive analysis and unbounded tag/resource searches | R1 onward |

## 6. Architecture and service responsibilities

```mermaid
flowchart TD
  A["Billing exports and internal cost sources"] --> B["Validated immutable cost facts"]
  C["Discovery and metric metadata"] --> D["Historical entity and classification registry"]
  B --> E["Allocation and measurement services"]
  D --> E
  F["Metric samples and business activity"] --> E
  R["Router: one parse, /api/v1/query"] --> P["PromQL engine, unchanged"]
  R --> G["Cost engine"]
  B --> G
  D --> G
  E --> G
  F --> P
  P --> K["Combining layer"]
  G --> K
  K --> I["PulsusIQ charts, Grafana, exports"]
  P --> I
  K --> H["PulsusIX reports, analyses and budgets"]
```

The cost-fact store is analytical and retains the wide FOCUS shape. Historical identity and business metadata remain independently versioned. Allocation outputs are materialised views with parent lineage. Query evaluation pins a manifest of these dependencies before execution (§8). PulsusIX's scenario generation reads pinned PulsusDB series and keeps its own results (OD9).

The shared inventory is an integration boundary. An inventory outage shall not remove retained financial reports or already-published allocations. Live correlation may become stale or unavailable, and the result must state that limitation. The product must continue to distinguish zero expenditure, missing expenditure and inaccessible information.
