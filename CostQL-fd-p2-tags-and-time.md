> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 2: tags, business scopes and query time

**Version:** 1.22, 18 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds §12 and §13.

## 12. Tags, business scopes and resource correlation

### Enterprise classification model

Pulsus shall provide consistent financial and operational views of the same infrastructure. A user selecting a product, cost centre, team or environment shall obtain an explicitly defined population of resources, cost records and telemetry for the externally selected period.

Business classification is separate from provider identity. The registered dimensions shall distinguish `cloud_service`, such as a provider's database service, from `app_service`, such as checkout. `provider`, `host_provider` and `invoice_issuer` shall also remain distinct. Provider-name aliases are versioned mappings; they do not overwrite source values.

The business catalogue shall support legal entity, business unit, cost centre, product, application service, owner team and environment. Each dimension has a stable ID, display name, owner, validity interval and permitted parent relationships. Customers may register additional dimensions. Different views may overlap: an application can belong to a product and a cost centre without requiring those dimensions to form one tree. A reporting hierarchy must be acyclic. Multiple membership within an additive reporting view requires explicit allocation weights; it must not duplicate expenditure.

Raw source tags, observed resource labels and approved business classifications shall remain separately inspectable. The system shall expose which source value and rule produced each business dimension. Reports shall retain their classification version.

### Tag labels

Tags and classifications are labels with quoted names. The PromQL parser already accepts quoted label names in matchers and in `by` lists (`vendor/promql-parser/src/parser/promql.y:755-760` for matchers and `promql.y:422-425` for `by` lists, at `d4a72439`), so the router needs no parser change for them.

| Label | Source | Valid on |
|---|---|---|
| `"tag:<key>"` | FOCUS `Tags` on the billing row | every cost name |
| `"alloc_tag:<key>"` | FOCUS `AllocatedTags` on a provider split-allocation row | every cost name; absent on rows without provider allocation |
| `"resource_tag:<key>"` | Tags or labels observed on the linked canonical entity (R2) | cost rows with an established resource link; adapter series (§18) |
| `"business:<key>"` | Classification produced by a published mapping policy | cost names and adapter series covered by that policy |
| A mapped name, such as `team`, `application` or `application_id` | The tenant's label map (OD11) renames a tag key, such as `Team` → `team`; part 8's examples map `Application` → `application` and `ApplicationId` → `application_id`, two keys kept apart | every cost name |

Each label in this table holds a value from a place of part 12's masked-places table and is masked by that place's rule, in the label and in discovery, unless the tenant's masking is `off`: `"resource_tag:<key>"` from `EntityTags`, the linked entity's observed tags, and `"business:<key>"` from `ClassificationValue`.

Each `tag`, `alloc_tag` and `resource_tag` label has two companions: `"tag_type:<key>"` and `"tag_state:<key>"` (and `alloc_tag_type`, `alloc_tag_state`, `resource_tag_type`, `resource_tag_state`). Each `"business:<key>"` has `"business_state:<key>"`. Selecting a resource tag on an unmatched cost row gives state `unknown`; it does not fall back to the billing namespace.

Keys and source values shall be preserved exactly, including case and punctuation. The engine shall not silently make `Owner` equivalent to `owner`, or trim a value, unless an identified business-mapping rule performs that transformation.

JSON value types shall be preserved. Strings, Boolean values and nulls shall remain distinguishable, including Boolean `true` versus the string `"true"`. A source containing a complex value shall retain it in the raw record. FOCUS `Tags` and `AllocatedTags` are distinct columns, and valueless tags may be represented by Boolean true under the specification. [FOCUS Tags](https://focus.finops.org/docs/specification/v1-5/columns/cost-and-usage/tags/) and [Allocated Tags](https://focus.finops.org/docs/specification/v1-5/columns/cost-and-usage/allocated-tags/) define the source semantics.

`"tag_state:<key>"` takes one of these values:

| State | Meaning |
|---|---|
| `value` | A scalar value is present |
| `absent` | The source is known and the key is not present |
| `null` | The key is present with an explicit null value |
| `empty` | The key is present with an empty string |
| `invalid` | A business value fails its registered validation rule (`business_state` only) |
| `conflict` | A business rule cannot resolve competing eligible values (`business_state` only) |
| `unknown` | The source, historical value or required identity link is unavailable |

A null source tag object shall default to `unknown` unless the source capability contract establishes that it means a known empty set. `invalid` and `conflict` are business-classification outcomes; they do not rewrite raw source tags.

| Rule | Behaviour |
|---|---|
| Label value | The scalar's text: a string as delivered; a Boolean as `true` or `false`; a number as its JSON text. `"tag_type:<key>"` is `string`, `bool`, `number`, `object` or `array`, and is present only in state `value` |
| Complex values | An object or array has type `object` or `array` and no `"tag:<key>"` value; no matcher matches it |
| Matchers `=`, `!=`, `=~`, `!~` | Compare the text of rows in state `value`. A row in any other state matches neither `=` nor `!=`. Regular expressions apply to text only, with a bounded linear-time implementation |
| Types in a matcher | Text only: `{"tag:k"="true"}` matches Boolean `true` and string `"true"`. `{"tag_type:k"="bool"}` narrows it |
| Grouping | `by ("tag:k")` also groups by `"tag_type:k"` and `"tag_state:k"`; `by ("business:k")` also groups by `"business_state:k"`. Values of different types, and the absent, null, empty and unknown rows, stay separate groups |
| Presence | `{"tag_state:k"=~"value|null|empty"}` is "key present"; `{"tag_state:k"="absent"}` is "known absent"; `unknown` is neither |
| Mapped label | A plain label: the text of rows in state `value`, absent otherwise. It is matched like the tag, so absent and unknown rows match neither `=` nor `!=`. Grouping by it adds no companions; rows with no value form one `(untagged)` group (§19 "Tags first, untagged always shown"), and the combining layer joins cost to metrics on `team` (§16). `"tag:Team"` still works |
| Denied tag key | Once permissions exist, an authorisation error, never `unknown` or `absent` |

Example: three rows, GBP 4 with Boolean `enabled: true`, GBP 6 with string `enabled: "true"`, and GBP 5 without the key.

| Query, over a window holding all three | Answer |
|---|---|
| `sum by ("tag:enabled") (sum_over_time(costql:effective[30d]))` | `{"tag:enabled"="true","tag_type:enabled"="bool","tag_state:enabled"="value"}` 4; the same with `"tag_type:enabled"="string"` 6; `{"tag:enabled"="(untagged)","tag_state:enabled"="absent"}` 5 (§19) |
| `sum(sum_over_time(costql:effective{"tag:enabled"="true"}[30d]))` | 10 |
| `sum(sum_over_time(costql:effective{"tag:enabled"!="true"}[30d]))` | no series: the absent row matches neither |
| `sum(sum_over_time(costql:effective{"tag_state:enabled"="absent"}[30d]))` | 5 |

```
# Raw provider tag, preserving its original spelling
# request X.1 /api/v1/query
sum by (cloud_service) (sum_over_time(costql:effective{"tag:CostCenter"="4100"}[$__range]))

# Governed business dimensions
# request X.2 /api/v1/query
sum by ("business:cost_centre", "business:environment")
  (sum_over_time(costql:effective{"business:team"="payments"}[$__range]))

# Expenditure with incomplete or invalid business ownership
# request X.3 /api/v1/query
sum by ("business_state:cost_centre")
  (sum_over_time(costql:effective{"business_state:cost_centre"!="value"}[$__range]))

# Presence is different from a non-empty value
# request X.4 /api/v1/query
sum(sum_over_time(costql:effective{"tag_state:owner"=~"value|null|empty"}[$__range]))
```

`$__range` is the dashboard's range variable; time and revision come from the request (§13).

### Classification policies and inheritance

A classification policy shall contain `policy_id`, immutable `version_id`, owner, lifecycle status, effective interval, input schemas, ordered rules, validation rules and provenance. Its lifecycle is `draft`, `published` or `retired`. Editing a published policy creates a new draft version. Retirement prevents new default selections but does not invalidate retained reports.

Each rule shall specify its input namespace, eligible population, target business dimension, transformation, priority and conflict behaviour. Inheritance must name the permitted relationship, such as account-to-resource or namespace-to-workload; arbitrary topology traversal is prohibited. A direct resource value does not automatically outrank a CMDB value. The policy declares the order. Equal-priority conflicting candidates produce `conflict` unless the policy defines a deterministic resolution. Every inherited value records the parent entity and rule that supplied it.

R1 shall support explicit key aliases, enumerated value mappings, exact-match population rules, declared inheritance and validated constant overrides. General executable scripts are outside the classification contract. Customers can preview policy changes against a pinned scope and receive changes in ownership, unresolved cost, conflicts and per-group totals before publishing.

The request selects `cost_classification_view=historical` (the default) or `cost_classification_view=restated` (§13). Historical classification uses the published rules and ownership facts effective for each relevant interval, among those published at or before the request's definition epoch (§8). Restatement requires an explicit `cost_classification_version` and applies its documented mapping to the selected historical population. Neither mode modifies original billing tags. Published reports record the resolved view and versions.

### Tag discovery and quality interfaces

PulsusIQ shall provide key/value autocomplete, source selection, raw-versus-business inspection, missing-value filters and classification explanations. Tag filters apply consistently to charts, drill-downs and exports. The interface shall display unresolved ownership and avoid hiding its financial contribution behind an empty label.

Discovery uses the Prometheus discovery endpoints with a cost name in `match[]`; the router sends such a request to the cost engine (§17). Label names that are not plain identifiers use the API's `U__` escaping in the path.

| Need | Request |
|---|---|
| Tag keys of a cost selection | `GET /api/v1/labels?match[]=costql:effective&start=…&end=…` (returns `tag:CostCenter`, `business:team`, …) |
| Values of one key | `GET /api/v1/label/U__tag_3a_CostCenter/values?match[]=costql:effective&start=…&end=…` |
| Types and states of one key | The same request for `U__tag__type_3a_CostCenter` and `U__tag__state_3a_CostCenter` |
| Series of a selection | `GET /api/v1/series?match[]=costql:effective{"tag:CostCenter"="4100"}` |

The cost parameters of §13 apply. A discovery request sent with `cost_execution_manifest_id` returns the same values every time, derived labels (`business:`, mapped labels, `entity_id`) included; one sent with `cost_snapshot_id` alone repeats only the labels read from the facts, because its definitions are the latest (§8). A request returns at most `cost.max_label_values` values (default 200) and adds the API's truncation warning when it cuts any. Bulk enumeration and regular-expression searches are subject to the limits of §17.

Tag quality is a query. Required-tag policies (which charges or resources are eligible, the required keys and permitted values, and explicit exemptions) are PulsusIX definitions (OD5) that it turns into queries of this shape:

```
# cost-weighted coverage of the key "owner" over positive spend: positive rows only, on both sides.
# N: tagged spend; D: all spend; U: spend whose owner tag state is unknown.
# A group with any unknown row has no point; a group with known states and no tagged row is 0.
# request X.5 /api/v1/query
  ( ( sum by (billing_currency) (sum_over_time(costql:effective{charge_category=~"Usage|Purchase", amount_sign="positive", "tag_state:owner"="value"}[$__range]))
      or sum by (billing_currency) (sum_over_time(costql:effective{charge_category=~"Usage|Purchase", amount_sign="positive"}[$__range])) * 0 )
    unless on (billing_currency)
      (sum by (billing_currency) (count_over_time(costql:effective{charge_category=~"Usage|Purchase", amount_sign="positive", "tag_state:owner"="unknown"}[$__range])) > 0) )
/ sum by (billing_currency) (sum_over_time(costql:effective{charge_category=~"Usage|Purchase", amount_sign="positive"}[$__range]))

# negative rows (credits, refunds, usage corrections), reported beside it, never netted into it
# request X.6 /api/v1/query
sum(sum_over_time(costql:effective{amount_sign="negative"}[$__range]))

# resource-count coverage, a resource identified by `resource_key` (§7), so two accounts' or two regions' "db-prod" are two;
# rows with no resource (account fees, shared charges) have no resource_key and are in neither count
# request X.7 /api/v1/query
  ( ( count(count by (resource_key) (count_over_time(costql:effective{resource_key!="", "tag_state:owner"="value"}[$__range]) > 0))
      or count(count by (resource_key) (count_over_time(costql:effective{resource_key!=""}[$__range]) > 0)) * 0 )
    unless count(count by (resource_key) (count_over_time(costql:effective{resource_key!="", "tag_state:owner"="unknown"}[$__range]) > 0)) )
/ count(count by (resource_key) (count_over_time(costql:effective{resource_key!=""}[$__range]) > 0))
```

PulsusIX's daily form of X.5 and X.7 (TAG14) is the same text sent as a range request at step 1d with each window `[1d]` and `cost_fill_policy=known_zero`. A numerator group with no tagged rows is absent; `or (… * 0)` supplies 0 for every group the denominator has, and `unless` removes every group holding a row whose tag state is `unknown`. So zero coverage is 0 only when every eligible row's tag state is known; missing tag evidence leaves the group without a point (unknown), never a confirmed 0%. Positive rows are selected before either sum, and negative rows are reported separately, so credits and usage corrections cannot produce negative or greater-than-100% coverage: a tagged GBP 100 usage row and an untagged GBP −20 usage correction give 100 ÷ 100, 100%, with GBP −20 reported beside it, never 100 ÷ 80. A zero denominator produces unknown coverage (§14). Account-level charges and shared fees can be classified without inventing a physical resource.

### Canonical resource and telemetry model

Pulsus shall assign an immutable `entity_id` within the tenant to each resource lifecycle. Names and network addresses are attributes or aliases, not primary identity. Reusing a name after resource deletion does not reuse the prior entity identity.

| Logical record | Minimum fields |
|---|---|
| Resource entity | Tenant, entity ID, type, lifecycle start/end, source provenance |
| Identity alias | Entity ID, provider/platform, account/project/cluster scope, identifier kind/value, validity interval, evidence and adapter version |
| Tag observation | Entity ID or source record ID, namespace, key, typed value, effective interval, observed/publication time, source revision |
| Business assignment | Subject, dimension ID, value ID, validity interval, knowledge revision, policy/rule version and explanation |
| Metric link | Tenant, fingerprint, entity ID, observed role, aggregation level, validity interval and adapter version |
| Topology edge | Source/target entity IDs, typed relationship, validity interval, provenance and revision |
| Cost link | Source record/revision, original and allocated entity IDs where available, match status and evidence |

These records may be implemented in existing inventory tables, dedicated tables or materialised views. Their identity and history semantics are mandatory.

Provider adapters shall reconcile qualified billing identifiers with telemetry identifiers. OpenTelemetry attributes such as `cloud.provider`, `cloud.account.id`, `cloud.resource_id`, `host.id` and Kubernetes UIDs are supported inputs; their availability does not eliminate the need for provider-specific matching. [OpenTelemetry cloud attributes](https://opentelemetry.io/docs/specs/semconv/registry/attributes/cloud/), [host conventions](https://opentelemetry.io/docs/specs/semconv/resource/host/) and [Kubernetes conventions](https://opentelemetry.io/docs/specs/semconv/resource/k8s/) describe these inputs.

Match status shall be `verified`, `approved_manual`, `ambiguous` or `unmatched`. Verified matching requires sufficient scoped identity evidence. A manual mapping is versioned and records its authorised owner. Hostname/IP-only guesses cannot establish verified financial identity. Ambiguous or unmatched amounts remain visible in coverage and residuals and are excluded from calculations requiring a verified link unless an explicitly permitted manual mapping resolves them.

Metrics retain native labels and fingerprints. Discovered financial tags shall not be injected into every metric series solely to support correlation. Inventory-only changes therefore update classification history without requiring metric rekeying. If a source changes a native metric label, the normal new-series behaviour remains valid; the resource link connects both histories.

Metric adapters shall declare whether a series describes a host, process, pod, workload, cluster, route or other aggregate. A cluster-total series must not be copied to every member. Labels identifying the observed entity are distinguished from labels identifying a peer or destination.

### Temporal selection and join execution

The planner shall perform these steps:

1. Resolve the authorised business population and pin identity/classification revisions.
2. Evaluate resource/business predicates into an entity-and-validity-interval set within the request's window (§13).
3. Resolve cost links, metric fingerprints and required topology edges for that set.
4. Intersect the selected intervals with source-record and metric-link validity, deduplicating overlapping selection paths.
5. Apply the registered financial time-attribution and telemetry measurement policies.
6. Aggregate using compatible entity dimensions, units, currencies and allocation stages.

Resource filters shall use set-based joins or equivalent indexed operations. The planner shall not issue one query per resource or join every metric sample against an unrestricted billing table. Cached resource selections shall include tenant, identity/classification snapshot and the request's window.

For example, a Payments tag can select an EC2 entity whose ARN appears in the bill and whose instance ID appears in CPU metadata. A mid-period ownership change splits the resource selection into valid intervals. If discovery cannot determine the exact change time, the interval carries uncertainty. A coarse financial charge crossing that change is split only under an explicit time-allocation policy; temporal joins do not invent finer financial precision.

The same selection can feed cost and utilisation panels. Both use the same predicate:

```
# request C34.1 /api/v1/query_range range=30d step=1d
sum by (entity_id) (sum_over_time(costql:allocated_effective{"business:team"="payments", resource_type="database_cluster"}[$__interval]))

# request C34.2 /api/v1/query_range range=30d step=1d windows=C34.1
avg_over_time(costql:utilisation:cpu_percent{"business:team"="payments", resource_type="database_cluster"}[$__interval])
```

Both panels are sent with the same `cost_allocation_view` and `cost_execution_manifest_id`, so they use one cluster-recipient allocation view and one historical classification. They return canonical entity IDs for matching and expose cluster names as display labels. Differences in cost or metric coverage shall remain visible. Missing metrics must not remove the corresponding cost from the financial total, and source costs that could not be assigned to a verified cluster remain visible as a separate unmatched population.

### Shared-resource allocation boundary

Topology identifies relationships; allocation assigns financial responsibility. A node-to-pod edge or service-to-database edge shall never copy the entire parent cost into each child. An allocation view specifies eligible costs, recipients, drivers, stage and residual handling. Provider allocation and Pulsus allocation stages retain their lineage and remain distinguishable.

Allocated cost names use recipient labels. Where users need source dimensions, they are exposed as origin labels rather than overloading the recipient's tags. The `alloc_tag:` labels remain the original provider-split context; Pulsus business classifications are the `business:` labels.

A route receiving shared cost in proportion to request count shall expose that driver. The resulting cost per request must not be labelled as measured endpoint processing cost. Resource matching alone does not establish per-API attribution.

### Access, publication and audit

When relationship-based permissions exist (OD4), authorisation shall cover business scopes, source accounts, tag keys, sensitive price/contract fields, exports, classification previews and policy publication. Mutable cloud tags are not grants. Historical report replay checks current access rights while preserving the report's historical data definitions.

Approved shared-cost allocations shall be computed against their full policy population by an authorised service or principal. Recipient visibility is applied to the resulting allocations. A team allocated £60 of a £100 pool must see £60 when restricted to its own view; its denominator must not be recomputed after removing the other £40 recipient. Ad hoc previews requiring restricted inputs are rejected unless the caller can authorise the full calculation population.

`share()` (FN10) divides by the population its own query selects. Organisation-wide comparisons require an explicitly granted aggregate scope and do not expose its constituent rows through drill-down.

Policy publication shall use optimistic concurrency and record author, publication time, effective interval, source preview ID and change reason. Deployments may require an independent publisher role. Publishing classification does not publish a financial report or alter an existing allocation publication. Audit records shall cover manual identity mapping, rule changes, publication, retirement and privileged exports without logging secrets or unnecessarily copying sensitive tag values.

### Access before relationship-based permissions

Until relationship-based permissions exist (OD4), the tenant is the unit of visibility. Every statement carries the tenant predicate.

| Surface | Visible to |
|---|---|
| Every cost name, label and value: `"business:*"`, requester names and types, allocation recipients and residuals, totals | Every reader of the tenant |
| Discovery: labels, label values and series of cost names | Every reader of the tenant |
| Ingest, definition publish, preview and resolve endpoints | Every authenticated client of the tenant |
| Anything of another tenant | Nobody |

- No R1 surface, document or screen claims a scope narrower than the tenant. FR07's business-scope half, TAG11 and the restricted half of AT20 wait for relationship-based permissions.
- Owners who must not see each other's cost are separate tenants. A bill is registered once per tenant, each registration filtered by sub-account or tag, so a tenant holds only the rows its registration admits.
- Example: a GBP 100 shared pool split GBP 60 to team A and GBP 40 to team B in one tenant. Every reader of that tenant sees A 60, B 40 and the total 100. With A and B as separate tenants, a reader of A's tenant sees only A's rows; a pool whose rows land in one tenant is not split across tenants before relationship-based permissions exist.
- Requester names and types, and any personal value in a tag, are visible to every reader of the tenant as per-person tokens unless its `cost.personal_data` is `off` (part 12, OD26, OD28, OD29).

### Acceptance requirements

| ID | Scenario | Required result | Served by |
|---|---|---|---|
| TAG01 | Same instance name in two accounts | Distinct canonical entities; no cross-account join | PulsusDB, M2 |
| TAG02 | Billing ARN and telemetry instance ID | One verified entity when scoped adapter evidence agrees | PulsusDB, M2 |
| TAG03 | Resource deleted and name/IP reused | New lifecycle; old costs retain the original identity | PulsusDB, M2 |
| TAG04 | Owner changes mid-period | Historical selection follows valid intervals; explicit restatement is separately reproducible | PulsusDB, M2 |
| TAG05 | Null, empty, absent and Boolean tag values | The GBP 4 / 6 / 5 example above: separate groups, matcher total 10, absent row in neither `=` nor `!=` | PulsusDB, M2 |
| TAG06 | Required tag source unavailable | `unknown`, not a fabricated absent value or zero cost | PulsusDB, M2 |
| TAG07 | Equal-priority ownership conflict | Visible conflict and unresolved amount; no arbitrary winner | PulsusDB, M2 |
| TAG08 | Inventory tag change only | Metric fingerprints unchanged; classification cache revision changes | PulsusDB, M3 |
| TAG09 | Metric observation covers a cluster | Cluster total is not replicated per member | PulsusDB, M3 |
| TAG10 | Node hosts several teams' pods | Allocation conserves the node cost and exposes residuals | PulsusDB, M3 |
| TAG11 | Restricted team views shared allocation | Its amount equals the finance view without exposing other recipients | Deferred (OD4) |
| TAG12 | User changes a resource's team tag | No new permission (deferred, OD4); an issued report is unchanged (PulsusIX) | Deferred; PulsusIX |
| TAG13 | Missing telemetry for a billed resource | Cost retained, cross-signal coverage incomplete | PulsusDB, M3 |
| TAG14 | Tag-quality report over a tagged GBP 100 usage row, an untagged GBP −20 usage correction, a credit, resource R1 tagged, resource R2 untagged, and an account fee with no `resource_id` | Cost-weighted coverage 1 (100%), never 1.25; the negative rows reported beside it; resource coverage 1 of 2 (the fee is in neither count). With only two untagged resources of GBP 10 each: cost coverage 0 (0 of 20) and resource coverage 0 (0 of 2), not empty; with the same two resources whose tag objects are unavailable (state `unknown`), no point for either coverage; accounts A and B each with a resource `db-prod`, only A's tagged: resource coverage 0.5; one account with a `db-prod` in each of two regions, only one tagged: resource coverage 0.5; two projects in one account and region each with `db-prod`, only one tagged: 0.5; a GBP 120 fee with no resource is in no count; with `known_zero` at step 1d, a day whose rows are all known, after a day with an unknown row, has a point, and a resource with no posting that day is not counted; a GBP 20 charge of unknown owner in a GBP 100 period: cost coverage has no point | PulsusDB, M2 |
| TAG15 | Discovery of `business:team` sent with the manifest M1 of §8's example, before and after classification C2 | Team A both times, matching the query under M1; with `cost_snapshot_id=10` alone, team B after C2. Permission-scoped values deferred (OD4) | PulsusDB, M2 |

## 13. Query time and the request

### The request

A cost query is sent to the Prometheus query endpoints and written in a form the PromQL parser accepts (OD22). Time comes only from the request (OD3): `time` on `/api/v1/query`, and `start`, `end` and `step` on `/api/v1/query_range`, with the API's formats, defaults and its 11,000-interval cap (`docs/api.md` §3.1–3.2). The cost parameters below pin inputs; none of them selects time.

| Parameter | Meaning | Default |
|---|---|---|
| `cost_snapshot_id` | Fact membership to read (§8) | Latest at acceptance |
| `cost_as_of` | Which facts had been published by this instant (§8); a knowledge cutoff, never an observation range. Exclusive with `cost_snapshot_id` | — |
| `cost_execution_manifest_id` | Every input pinned (§8) | Recorded by the server |
| `cost_classification_view` | `historical` or `restated` (§12) | `historical` |
| `cost_classification_version` | The version for `restated`; required with it | — |
| `cost_allocation_view` | The allocation view the allocated names read (§9, R2) | None: allocated names fail `ALLOCATION_VIEW_REQUIRED` |
| `cost_grain_policy` | `strict` or `modelled` (below) | `strict` |
| `cost_time_policy` | With `modelled`: `uniform` (R2) | — |
| `cost_fill_policy` | `gaps`, or `known_zero`: a series a cost leaf returns at any point of the request, the windows `compare`, `effects` and `baseline` read included, is judged by the coverage rule below this table. Leaves with the same selector that differ only in range, `offset` or `@` share one series set: a series any of them returns is filled in all of them, so new spend of GBP 800 on a sub-account with four reported empty weeks meets a baseline of 0 (C44). No row is read for this: the series come from the leaves already read, the coverage from the cutoffs. A filled `0` is a value, so `unless`, `and`, `group` and `count` see it as present: a presence test is written on a positive posting count, `count_over_time(x[r]) > 0` (§12, C45, FN04), and matched with `on (…)` naming the labels both sides keep: a count carries `cost_kind`, `unit` and the `cost_origin` of the rows it counts, but not `currency` or `cost_basis`, so it never matches a money series by default, and `M ÷ C` (a mean per row) matches on the labels both keep; a window not fully reported stays absent (`not_yet_reported`) | `gaps` |
| `cost_partial_result_policy` | `reject`, or `allow` for explicitly incomplete exploratory results, never silent omission | `reject` |
| `cost_windows_from` | An execution manifest whose recorded effective windows this request is evaluated over (a companion panel, §16) | — |
| `cost_windows_of` | A cost expression whose effective windows, at this request's `start`, `end`, `step` and snapshot, this request is evaluated over: a companion panel in Grafana, which cannot read another panel's manifest (§17). Exclusive with `cost_windows_from` | — |

Each parameter is a URL parameter of the request, or a leading comment line of the query text, `# <parameter>=<value>`, one per line before the expression; Grafana's built-in Prometheus data source sends a panel's parameters this way (§17 "Grafana"). A parameter given both ways with two values fails `INVALID_CONTEXT`, naming it.

**Coverage of a window, per source.** One rule decides every `known_zero` point, for every recipe:

| Element | Rule |
|---|---|
| A series' source | The source scope that delivers its rows: `provider`, `billing_account` and the dataset (the cost and usage feed, the contract commitment feed, …). A cost name is read from one dataset, so one feed's coverage never stands for another's |
| A source's coverage | Its observation range in the snapshot's coverage vector (§8): from its first reported period to its cutoff |
| A window complete for a source | It starts at or after the first reported period and is reported to its end, or to the cutoff where the cutoff rule above shortens it; a shortened window counts as observed up to the cutoff |
| A snapshot dataset | For a dataset that states what exists at a time (the contract commitment inventory), a window is complete when its end lies inside the observation range; its latest point answers, so a commitment in an inventory feed connected five days ago is found by a 31-day window |
| A coverage certificate | `max_over_time(costql:source_observed{dataset="…", source_id="…"}[r])` is 1 only when that feed observed the whole `[t − r, t)` and reported it to its end, and has no point otherwise: five observed days never certify thirty. It is not a snapshot read, and one feed's certificate never stands for another's. Both matchers are needed: one registration can supply several datasets (part 1 §7, the manifest's datasets), so `source_id` alone would let 30 observed inventory days certify five billing days. §14 defines the name by this row |
| The series a leaf finds | Every series with rows anywhere in the request's reads, shared by every leaf of the same selector whatever its range, `offset` or `@`, and every group a selector names wholly by equality matchers on the labels it is summed by (`costql:billed{sub_account="S"}` summed by `sub_account` finds `S` with no rows), whose sources are the ones registered for those labels |
| A point | A found series with a complete window: its rows' sum, 0 when none; with an incomplete window: no point, rows or not |
| An aggregate | No point where any series it groups has none: two accounts with different first reports give a group no point until both are observed; a second feed for one account is judged on its own |
| The last r reported days | A lookback that must cover whole reported days is sent pinned with `@` at the earlier of the selected endpoint and its own feed's cutoff, one request per feed, carrying the `cost_execution_manifest_id` of the response that reported the cutoffs (§8), so the amounts are those of that publication; if that first response failed, the panel shows the error and no amount, never 0 |
| Recipes it decides | Sent with `known_zero`: §13 change and percent change, C07, C43's forecast, C44, C47, C49's list (inventory membership at the endpoint, by the snapshot row) and its covered spend (by the certificate row), C51, C52 in both forms, and FN04 on a `known_zero` dashboard; C50 and C53, whose shown values come from E2's billed, unknown or estimated hours, apply the same ranges. Not applicable, sent with `gaps` and showing what is posted: C01–C06, C08–C42, C43's month to date, C45, C46, C48, C49's hourly view and the §12 coverage queries (their daily form is sent with `known_zero`), whose own requirements for activity, classification, allocation or price still apply |

An unknown `cost_*` parameter fails `INVALID_CONTEXT` (400). The request's other parameters (`timeout`, `limit`, `lookback_delta`) behave as for every query; `lookback_delta` does not touch a cost leaf, which always has a range.

### The window of a cost leaf

A cost name is read only through a range: `f(<name>{…}[r])` with a function of §15. A bare cost selector fails `INVALID_CONTEXT`, and the error names the form `sum_over_time(<name>[$__range])`.

At evaluation time `t`, after `@` and `offset` have moved `t` exactly as in PromQL (`@ T` sets `t = T`; `offset d` subtracts `d`), the window holds the rows whose `ChargePeriodStart` `s` satisfies

```text
t − r ≤ s < t
```

A metric range selector holds `(t − r, t]`. A cost window is closed at its start and open at its end, so windows that tile a range count each row exactly once and a daily charge starting at midnight lands in the window of its own day.

Example: GBP 10 charged for 9 December 2026 (`ChargePeriodStart` 2026-12-09T00:00:00Z) and GBP 20 for 10 December.

| Request | `t` | Window | Answer |
|---|---|---|---|
| `/api/v1/query?time=2026-12-11T00:00:00Z`, `sum(sum_over_time(costql:effective[1d]))` | 12-11 00:00 | [12-10, 12-11) | GBP 20 |
| The same query with `[1d] offset 1d` | 12-10 00:00 | [12-09, 12-10) | GBP 10 |
| The same query with `[1d] @ 1796860800` (12-10 00:00) | 12-10 00:00 | [12-09, 12-10) | GBP 10 |
| `time=2026-12-10T15:00:00Z`, `[1d] offset 1d` | 12-09 15:00 | [12-08 15:00, 12-09 15:00) | GBP 10 |
| `/api/v1/query_range?start=2026-12-10T00:00:00Z&end=2026-12-11T00:00:00Z&step=1d`, `[1d]` | 12-10, 12-11 | one window per point | 10 at 12-10, 20 at 12-11 |

Under the metric closure `(t − r, t]` the first row of the table would answer 0 (the 10 December charge starts exactly at the excluded bound) and the 11 December charge would count instead.

| Rule | Behaviour |
|---|---|
| Point stamp and grid | The point at `t` covers the window ending at `t`. A range query has a point at `start + k × step` for every whole `k` with that time at or before `end` (`crates/pulsus-promql/src/eval/mod.rs:752`), so it has a point at `end` only when `end − start` is a whole number of steps: `start=01:00, end=02:30, step=1h` gives points at 01:00 and 02:00 only. For a selected interval `[S, E)` charted at step `s` with `[s]` windows, the request is `start = S + s`, `end = E`; the matching instant query is `time = E` with `[E − S]`. Example, daily postings of 5, 10 and 20 on D0, D1 and D2: `start=D2, end=D3, step=1d` gives points 10 and 20, summing to 30, as does the instant `[2d]` at D3; `start=D1` adds a point for D0 (5) and sums to 35, as does the instant `[3d]` at D3. A dashboard whose range starts at D1 therefore shows D0 as its first point, exactly as `rate(…[1d])` does for a metric. The range-to-instant equality holds only when `E − S` is a whole number of steps. Otherwise, as for `[00:00, 02:30)` at step 1h, the client requests the whole steps (`start=01:00`, `end=02:00`) and the trailing part as one instant query (`time=02:30` with `[30m]`), drawn as a short final bar labelled with its bounds; a posting at 02:15 appears in that bar and in the instant `[2h30m]` total. The trailing part, like any point, is served only up to the last fully reported period (below) |
| Range and step | Any `r`. With `r = step` the windows tile the range; with `r > step` they overlap, so `[30d]` at step `1d` is a rolling 30-day total; with `r < step` rows between windows are not counted. Each point is correct for its own window; a total over the range is an instant query (above) or `topk_over_range`'s ranking interval (FN08), never the sum of overlapping points. A dashboard uses `$__interval` for per-step amounts and `$__range` for a total over the whole range |
| A calendar month | One instant query per calendar interval (OD8): November 2026 is `time=2026-12-01T00:00:00Z` with `[30d]`; December is `time=2027-01-01T00:00:00Z` with `[31d]`. A local-time day is resolved by the client to UTC bounds, so a 23-hour or 25-hour day is `[23h]` or `[25h]` |
| Subqueries | Not admitted over a cost node (`INVALID_CONTEXT`); a trailing average is `baseline` (FN74) |

### Posting and operational queries

Financial source facts retain their original charge and billing intervals. A row is counted whole in the window that holds its `ChargePeriodStart`: this is charge-start attribution, the posting view. The response's `cost.attribution` says `charge_start`, and a warning names the rows whose charge period crossed a window boundary. The posting view must not be labelled measured hourly consumption cost when the source covers a day or month.

A query is **operational** when an arithmetic operator or comparison combines a cost leaf with telemetry, including telemetry turned into a scalar by `scalar()` (§14 provenance): it states cost against activity over an interval. `and`, `or` and `unless` select series and do not make a query operational. Arithmetic between cost leaves only (C08, C38, C39, C42, the tag-quality ratios of §12) is posting arithmetic: a ratio of the postings each window selects, answered at any step, with the crossing warning whenever a selected or overlapping row crosses the window. Such a ratio is never an interval price: daily cost over hourly quantity at an hourly step is, under charge-start attribution, 24 at the point stamped 01:00 (the window 00:00–01:00), a ratio of those two postings, and the response says so; under `modelled, uniform` it is 1 at every hour (fixture table below). Under `cost_grain_policy=strict` (the default) an operational query is answered only when, for every cost leaf and every evaluated window `[t − r, t)`:

1. every row whose charge period `[s, e)` **overlaps** the window, after the window is set to whole periods ("Served up to the last fully reported period", operational windows), lies inside it, so no charge is cut; and
2. every metric operand is `increase(c[r])` of a counter (or an activity counter), or a profile sum `sum_over_time(profile:<type>{…}[r])` (§16 "The combining layer"); the exceptions are a usage estimate, price × counter, whose price is anchored as §14 says, and `usage_cost`, which reads its own leaves (§14 "Usage estimates"). It is an estimate from the counter's samples inside `(t − r, t]`, so it depends on where the counter is observed: a counter flat at 3,600 through the window gives `increase` 0, and the division gives no point with reason `division_by_zero` (§14), whatever requests a log might show. `rate` is a count per second; a price per unit of activity needs `increase`. The operand is taken with the same `r` and the same effective `t` after `@` and `offset` as a cost leaf of the operand it is paired with, the other side of its own operator (for `credit`, its two windows); a matching leaf elsewhere in the expression does not admit it. A counter read over `(t − r, t]` measures the activity of `[t − r, t)`: its value at `t` counts what happened before `t`. Any other operand (`rate`, `sum_over_time` of a gauge, `avg_over_time`, a bare gauge) has no such interval and fails `INVALID_CONTEXT` (400), naming it, before any unit or grain check (§16), the one error for an unsupported metric operand.

Otherwise the query fails `UNSUPPORTED_TEMPORAL_GRAIN` (422), naming the first row or operand that broke the rule: a window shorter than a charge period, a row longer than the source's declared granularity, or a telemetry operand of another kind. A window that is misaligned or ends after the source's last fully reported period is set to whole, reported periods (next subsection), never refused.

`cost_grain_policy=modelled` with `cost_time_policy=uniform` (R2) counts each row by the share of its charge period inside the window, and each point carries `cost_attribution="uniform"`; rule 1 is then met by construction. A source amount of GBP 240 over one day is GBP 10 per hour only under that policy; it remains one GBP 240 source fact, and the 24 hourly amounts sum back to it. The UI may display a posting chart at finer resolution, but must use the posting label rather than an operational-cost label.

Fixtures: daily rows of GBP 240 starting at 00:00, hourly rows of GBP 10, hourly quantity rows of 10, and a request counter sampled every 60 s that rises evenly by 3,600 in each hour, from 0 at 00:00 (so `increase` over each hour is 3,600); each request leaves `cost_fill_policy` at its default, `gaps`. Each point is stamped at its window's end ("Point stamp and grid" above), so the window 00:00–01:00 is the point at 01:00:

| Query | Step | Policy | Answer |
|---|---|---|---|
| `sum(sum_over_time(costql:effective[$__interval]))`, daily rows only | 1h | strict GBP 240 at 01:00, with the posting warning; the points at 02:00 to 24:00 are absent. Under `cost_fill_policy=known_zero`, and only when coverage shows the day complete, they are 0 |
| `sum(sum_over_time(costql:effective[$__interval])) / sum(increase(http_requests_total[$__interval]))`, daily and hourly rows together | 1h | strict | `UNSUPPORTED_TEMPORAL_GRAIN` at every hour: the daily row overlaps each hour and is not inside it, so the hourly GBP 10 is never divided alone |
| `sum(sum_over_time(costql:effective[$__interval])) and on () sum(increase(http_requests_total[$__interval]))`, daily rows only | 1h | strict | GBP 240 at 01:00 with the posting warning: `and` selects, so the query is a posting query |
| `sum(sum_over_time(costql:effective[$__interval])) / sum(sum_over_time(costql:consumed_quantity[$__interval]))`, daily cost, hourly quantity | 1h | strict (charge-start attribution) | Posting ratio: 24 at 01:00 with the crossing warning; no point at 02:00 to 24:00 (no numerator) |
| The same posting ratio | 1h | modelled, uniform | 1 at each point from 01:00 to 24:00: GBP 10 of the daily row over 10 units each hour |
| The cost ÷ requests division | 1d, windows at 00:00 | strict | One ratio per day |
| The cost ÷ requests division | 1d, windows at 12:00 | strict | Each window set to the whole day before it (`[D − 1, D)` for the point at noon on D), for cost and requests alike |
| The cost ÷ requests division with `sum_over_time(requests_per_second[$__interval])` as denominator | 1d | strict | `INVALID_CONTEXT`: not a counter increase |
| The cost ÷ requests division | 1h | modelled, uniform | GBP 20 ÷ 3,600 requests at each point from 01:00 to 24:00 (10 from the daily row, 10 hourly) |
| The cost ÷ requests division with `rate(http_requests_total[$__interval])` as denominator | 1h | any | `INVALID_CONTEXT`, naming `rate`: it is requests per second (1 here), so GBP 36 ÷ it would be GBP 36 per request-per-second, not per request; `increase` gives 3,600 and GBP 0.01 per request |

A boundary example, with both operands moved by `@` and `offset` (AT45). Hourly rows: GBP 10 for `[3600, 7200)` and GBP 20 for `[7200, 10800)`. A counter sampled every 60 s reads 0 at 3600 and 3660, then rises evenly to 1,000 at 7200 and to 11,000 at 10800.

| Query, instant at any time | Effective `t` | Cost window | Counter window | Answer |
|---|---|---|---|---|
| `1000 * sum(sum_over_time(costql:effective[1h] @ 10800 offset 1h)) / sum(increase(requests_total[1h] @ 10800 offset 1h))` | 7200 | `[3600, 7200)`: GBP 10 | `(3600, 7200]`: 1,000 (the first sample in the window is 0, so nothing is extrapolated before it; the last is at `t`) | GBP 10 per 1,000 requests |
| The same without `offset 1h` | 10800 | `[7200, 10800)`: GBP 20 | `(7200, 10800]`: 10,000 | GBP 2 per 1,000 requests |
| Cost with `offset 1h`, counter without | — | — | — | `UNSUPPORTED_TEMPORAL_GRAIN` (rule 2) |

Pairing the wrong hours would give GBP 1 or GBP 20 per 1,000 requests.

### Served up to the last fully reported period

Owner decision OD17, 2026-12-11: "run up to the last fully reported period". A request is never refused for ending at the request's own time. How far a source has fully reported depends on its granularity and export delay: an hourly source is complete up to a few hours ago, a daily source up to the last full day. The rule is applied to each evaluated window, never by moving the whole query.

| Rule | Behaviour |
|---|---|
| Granularity | A source's granularity is the length of its charge periods (an hour, a day), declared in its capability manifest (§7 "Time") |
| A source's cutoff `C` | The latest boundary at its granularity up to which every period is published: the completeness timestamp of the source's FOCUS Recency metadata when it supplies one, rounded down to its granularity; otherwise the latest boundary at or before (request acceptance time − the manifest's declared export delay) for which every period has a published row set. With `cost_snapshot_id` or a manifest, `C` comes from that snapshot's publications |
| A window's scope | The sources that can contribute to a leaf's window, decided from the pinned source registrations before any row is read: every source of the tenant, less those its matchers exclude on source-level labels (`source_id`, `provider`, `billing_account`, `sub_account`), and, for one output series, less those its grouping labels of that kind exclude. A source's `provider` values are the providers its newest capability manifest declares (§7 "Identity"); a source that declares an open set of providers besides is never excluded on `provider`, so a marketplace seller's rows in it are read under the source's cutoff. The scope's cutoff is the earliest `C` among them. A source with no row in the window still counts, so a total never admits a value while any source that could contribute is unreported |
| Range and instant queries | One rule for every window, of a range point or an instant query. The window is first set as "Operational windows" below requires. A window that ends at or before its scope's cutoff (`offset 1d`, `@` in the past) is unchanged. A window that ends after it keeps its start and ends at the cutoff; if that leaves it empty, the point is absent and listed in `cost.unknown` once per series, with the first such time and reason `not_yet_reported`. The start is kept so a fixed period (month to date) never takes in spend from before it. A range point whose window overlaps the next point's (a rolling window, `r` greater than `step`) and ends past the cutoff is absent instead, so a rolling line stops at the last reported endpoint and never shows a false decline (`[24h]` at step 1h with a 10:00 cutoff: points to 10:00 only). A tiled point (`r` equal to `step`) that straddles the cutoff is a shortened final bar, the same as the matching instant query: from yesterday noon to today noon with an hourly cutoff of 10:00 and GBP 1 an hour, the one bar and the instant `[24h]` both give GBP 22 |
| Operational windows | Under `cost_grain_policy=strict` (charge-start attribution), an operational window (§13 "Posting and operational queries") holds whole periods of its scope's granularity (the coarsest granularity of the sources in scope), by one rule for range points and instant queries alike. Each source's cutoff `C` is a boundary of that source's own granularity, and the scope's cutoff is the earliest of them. For a window at least one period of the coarsest granularity long, let `E` be its end clipped at the scope's cutoff and rounded down to a boundary of the coarsest granularity. The window holds every whole period whose end lies in `(t − r, E]`: a period counts in the window that holds its end, the same closure as a metric window. Cost and the telemetry operand are both evaluated over exactly those periods. Examples: a daily bar or an instant `[1d]` for 10 December noon to 11 December noon, with a midnight cutoff, both hold 10 December (GBP 24 over 120 requests: 200 per 1,000, `per="1000"`); month to date `[10d12h]` at 11 December noon holds 1 to 10 December, because 30 November ends on 1 December 00:00, the window's own start; daily complete to 11 December and hourly to 10 December 23:00 give a cutoff of 10 December 00:00, so a three-day instant at 01:00 on 11 December holds 8 and 9 December; a strict `[90m]` ending at 12:00 over hourly rows holds 10:00 to 12:00. A window shorter than one period of the coarsest granularity holds no whole period: it is kept as requested and clipped at the scope's cutoff as it is, never rounded down to the coarsest granularity, and rule 1 decides it. An hourly window over a daily charge fails `UNSUPPORTED_TEMPORAL_GRAIN`. With a daily feed complete to the next midnight and an hourly feed complete to 11:00, the window 09:00–10:00 touched only by an hourly GBP 10 charge, with 100 calls, gives GBP 100 per 1,000 for cost and calls alike. Under `cost_grain_policy=modelled` no window is set to whole periods and none is too short: each row counts by the share of its charge period inside the window as requested, so a daily GBP 240 gives GBP 10 to each hour |
| Disclosure | `cost.complete_until` lists each source with its granularity and `C`. `cost.windows` gives every cost leaf's effective window when it differs from the requested one (for a range query, the rule applied to every point). A warning states the shortened end, for example "data complete to 2026-12-11T00:00:00Z". Points keep the PromQL timestamps of the request |

Examples: the request is sent at 2026-12-11T12:00:00Z. Source H is hourly with a two-hour export delay and no Recency metadata (cutoff 10:00); source D is daily (cutoff 2026-12-11T00:00:00Z).

| Request | Answer |
|---|---|
| H only, `sum(sum_over_time(costql:effective[$__interval]))`, range to 12:00, step 1h | Points to 10:00; 11:00 and 12:00 absent, one `unknown` entry from 11:00, `not_yet_reported` |
| H only, instant `sum(sum_over_time(costql:effective[30d]))` at 12:00 | Window `[2026-11-11T12:00, 2026-12-11T10:00)`, disclosed in `cost.windows` |
| H only, instant `…[1h] offset 1d` at 12:00 | Window `[2026-12-10T11:00, 12:00)`, complete, unchanged |
| H only, instant `…[1h] @ 1796990400` (2026-12-11T12:00:00Z) | No point, `not_yet_reported` (the window would end before it starts) |
| D only, C40 as a range query, step 1h, `cost_grain_policy=modelled&cost_time_policy=uniform`, hourly spend GBP 10 besides the daily GBP 240, 3,600 requests an hour | Each hour to the cutoff: 1000 × 20 ÷ 3,600, about GBP 5.56 per 1,000 requests, `per="1000"`; no hour is rejected |
| D only, C40 as an instant query over `[30d]` at 12:00 | Cost and the request counter both over 11 November to 10 December, 30 whole days (the periods ending in `(2026-11-11T12:00, 2026-12-11T00:00]`); never refused |
| D only, C40 as a range query, step 1d, points at noon from 2026-12-01T12:00 to 2026-12-11T12:00 | Each point at noon on day D uses `[D − 1, D)` at midnight boundaries for both operands; the point at 2026-12-11T12:00 shows 10 December (GBP 24 over 120 requests: 1000 × 24 ÷ 120 = GBP 200 per 1,000 requests, `per="1000"`); none fails |
| D only, C01 (posting) as the same range | Each point keeps its noon window; the point at 2026-12-11T12:00 is a shortened bar over `[2026-12-10T12:00, 2026-12-11T00:00)`, disclosed in `cost.windows` |
| D only, month to date: instant `sum(sum_over_time(costql:effective[10d12h]))` at 12:00, with GBP 50 posted 2026-11-30T15:00 | Window `[2026-12-01, 2026-12-11)`; the GBP 50 is not in it |
| H and D, `sum by (team) (…)`, range step 1h, the point at 09:00 where H posted GBP 10 for a team and D has no row | Absent, `not_yet_reported`: D is in the team total's scope and complete only to 00:00 |
| H and D, `sum by (provider) (…)`, range step 1h to 12:00 | H's series to 10:00; D's series answered at points whose window ends by 00:00 |

### The billing period

The billing period is the `billing_period_start` label (OD3). As a matcher it filters like any label: the window still reads by charge start, and a window wholly after a source's cutoff has no point for it. To read a whole bill, a leaf adds the matcher-only label `period_read="whole"` beside a `billing_period_start` or `billing_month` matcher (`=` or `=~`). A month's bill is `billing_month="2026-12"`: every billing period starting in December, so an account whose period starts on 15 December is in it:
- It reads every row of those periods, whatever its charge start, so a correction started months before its bill is in it.
- The window only places the point; a window wholly after every selected source's cutoff has no point.
- It is an instant query's form: one bill has one total. In a range query, or without a `billing_period_start` or `billing_month` matcher, `period_read` is `INVALID_CONTEXT`.

Example: the November 2026 billing period holds usage of GBP 300 (charge starts in November), tax of GBP 60 (charge start 1 November) and a late credit of GBP −20 whose `ChargePeriodStart` is 28 October. In December the period of December 2026 holds GBP 10 on 1 December and GBP 20 on 2 December; the source's cutoff is 3 December 00:00.

| Query | Answer |
|---|---|
| `sum(sum_over_time(costql:billed{billing_period_start="2026-11-01T00:00:00Z", period_read="whole"}[30d]))` at `time=2026-12-01T00:00:00Z` | GBP 340: the period's every row, the October credit included |
| `sum(sum_over_time(costql:billed{billing_period_start="2026-11-01T00:00:00Z"}[30d]))` at the same time | GBP 360: the period's rows whose charge starts in the window |
| `sum(sum_over_time(costql:billed{billing_period_start="2026-12-01T00:00:00Z"}[1d]))`, range query 2–4 December, step 1d | 10 at 2 December, 20 at 3 December, no point at 4 December (the window is after the cutoff) |
| The same with `period_read="whole"` as a range query | `INVALID_CONTEXT` |

A late credit stays in the billing period and charge period the provider gave it; Pulsus never moves it.

### Counter and business-activity measurement

PromQL `increase()` is an estimated counter increase and may extrapolate. It must not be relabelled as an exact ledger count. Each supported activity/metric definition specifies source unit, canonical keys, counting boundary, sampling, reset policy, minimum observations, treatment of missing data and boundary evidence.

When sampling is too coarse for an interval, the engine shall return INSUFFICIENT_OBSERVATIONS or an explicit unknown point under `cost_partial_result_policy=allow`. It must not manufacture a zero or silently widen the interval. Exact business counts from an event/transaction source are supported through registered activity facts. A whole-period ratio is recomputed as whole-period numerator divided by whole-period denominator, not as an average of displayed ratios.

### Comparison and ranking

| Need | Form |
|---|---|
| Change against a period of equal length | `compare(prev, cur)` (FN70), or `effects` (FN71) for its usage and price parts, sent with `cost_fill_policy=known_zero`, with `cur` = `sum by (…) (sum_over_time(costql:effective[30d]))` and `prev` the same with `offset 30d`; `cur - prev` gives the change alone. A group with spend in one period only is compared with the other period's filled 0, which exists only where that period was observed: GBP 40 this month and nothing before is +40, the reverse −40; a source connected this month has no earlier observation, so no change. When the cutoff shortens `cur`, every `offset` leaf of the same range in a change or growth expression (a difference or ratio of a leaf and the same leaf moved by one or more `offset`s, as here and in C44's weekly form, C47 and C52), numerator and denominator alike, and the telemetry operands paired with them, is shortened by the same span, so both sides cover equal spans (GBP 2 an hour now and GBP 1 before: (1436 − 718) ÷ 718 is +100%): at noon with an hourly cutoff of 10:00 and constant GBP 1 an hour, 718 hours each side and a change of 0. Only a change's paired `offset` operand follows: a window pinned with `@`, or any other leaf of the query, is shortened only when it passes its own cutoff (an `or` panel showing account A's current `[24h]` beside account B's `[24h] @` yesterday noon gives GBP 22 and GBP 24) |
| Change against an unequal calendar period | `compare` of the two months, each pinned at its end with its own range (C07) |
| Percent change | `100 * (cur - prev) / (prev > 0)`, sent with `known_zero`, with `cur` and `prev` as in the change row above: a complete saving (GBP 40 before, nothing now) is −100%; a baseline that is absent, zero or negative gives no point |
| Top N at each point | `topk(N, …)`: membership can change from point to point |
| Top N chosen once over the range | `topk_over_range(N, …)` (FN08): membership from each member's total over the ranking interval, each row counted once, then those members' values at every point |
| The rest beside a top N | `sum(x) - (sum(topk_over_range(N, x)) or sum(x) * 0)`, within each currency: on a complete day when no selected member posted, the subtotal is 0 and the rest is the whole day (A wins with GBP 100 on day one; B's GBP 20 on day two stays as the rest) |

Budgets are PulsusIX (OD5); a budget panel reads the series above.
