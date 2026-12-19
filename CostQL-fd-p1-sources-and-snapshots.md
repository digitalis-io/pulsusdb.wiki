> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 1: sources, snapshots, allocation and reports

**Version:** 1.22, 18 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds §7–§11.

## 7. Financial sources and data contract

### Supported source contract

CostQL consumes provider billing exports, their accompanying metadata and approved internal cost sources. Each connector registers a versioned capability manifest before its data is queryable (§8 "Pushed deliveries"); PulsusDB fetches nothing from a provider (OD38). A connector declaring FOCUS support shall identify the exact specification version and supported datasets; the declaration does not imply that every provider implements the same version or supplies every conditional field.

FOCUS 1.5 defines a 69-column Cost and Usage dataset and supporting Billing Period, Contract Commitment and Invoice Detail datasets. Pulsus accepts FOCUS 1.0 to 1.5 as each file declares. Pulsus shall preserve the original FOCUS column names and types at the ingestion boundary. The cost names (§14) expose stable query names without changing the meaning of the source fields. Source requirements are defined by the pinned specification; the publication, retention and allocation rules below are Pulsus product requirements. FOCUS 1.5 also adds a SKU Price dataset marked preview, which may change without notice; Pulsus imports it as a preview dataset (OD25), its columns as the file's declared version gives them. [FOCUS Cost and Usage](https://focus.finops.org/docs/specification/v1-5/datasets/cost-and-usage/) and [SKU Price](https://focus.finops.org/docs/specification/v1-5/datasets/sku-price/)

| Capability-manifest field | Required content |
|---|---|
| Identity | Tenant, source ID, connector and connector version, the providers its rows can carry (a list, and for a feed that carries marketplace sellers it cannot list in advance, an open set besides), authenticated account scope and dataset instance ID |
| Schema | FOCUS version, available datasets, column presence, source extensions and mapping version |
| Delivery | Scope keys, the provider sequence's elements by name (§8 "Provider sequence"), overwrite or append mechanism and correction style |
| Time | Charge and billing grain, expected delivery cadence, native timestamp precision and available completeness metadata |
| Financial evidence | Currency fields, invoice references, control totals, close status and reconciliation tolerances |
| Resources | Supported native identifiers, account/region scope, provider allocation fields and known matching limitations |
| Features | Supported cost bases, pricing/quantity fields, commitment information and unavailable capabilities, among them the list or contracted cost the provider leaves unsupplied on a class of lines, delivered as 0 (billed and effective cost are always supplied; they are the bill), such as `ListCost` and `ContractedCost` on covered usage, and the Mandatory name columns `ServiceName`, `ServiceProviderName` and `InvoiceIssuerName` on a class of rows where the provider supplies no value. Each class is a declared row class (below). An unused commitment row (`CommitmentDiscountStatus` Unused) is never such a line: its list and contracted cost are the commitment's own, so a scope of unused commitment alone keeps a known baseline of 0 |
| Quantity tiers | Whether the provider's SKU prices are Volume bands (the band reached prices the whole quantity) or Graduated bands (each band prices its own slice), and any SKU that differs; the bill-line reports price by it (part 11, price for a charge). A source with SKU Price data that declares neither fails validation |

**Declared row classes.** A declaration names one column and a row class. A row class is one or more condition sets; a row is in the class when every condition of one set holds. A condition compares a delivered column, FOCUS or `x_`, with `=`, `!=` or `IN` to literal values or to another column, or tests it with `IS NULL` or `IS NOT NULL`. What a declaration does is the import checks' (below).

| Declared for | Examples |
|---|---|
| `ListCost` or `ContractedCost` unsupplied | covered usage, `CommitmentDiscountStatus = 'Used'`; marketplace usage, `InvoiceIssuerName != ServiceProviderName`; the cost agent's Google correction replacements, `x_AgentRule = 'R1c'` |
| `ServiceName`, `ServiceProviderName` or `InvoiceIssuerName` without a value | Google rows with no service description, `ServiceName IS NULL` |

An administrator can inspect a source's manifests and run a validation import (§8 "Pushed deliveries"); validating cloud credentials and previewing account scopes are the cost agent's commands, since it holds the credentials (OD38). Source configuration includes expected coverage, retention class and failure notifications. Unsupported fields remain unavailable; the importer shall not fill them with fabricated values merely to satisfy a target schema. A connector version change requires schema and fixture validation before publication.

R1 imports Cost and Usage, Billing Period, Invoice Detail, Contract Commitment and SKU Price (preview) when supplied, and Recency metadata; every column of each is kept and explorable (§23, OD25). Formal reconciliation and contractual analysis are enabled only when their required evidence is supported. The source-health view shall distinguish unsupported metadata from an import failure.

### Financial field mapping

| CostQL measure or dimension | Source field | Type and meaning |
|---|---|---|
| `costql:billed` | `BilledCost` | Money in `BillingCurrency` |
| `costql:effective` | `EffectiveCost` | Money in `BillingCurrency`, retaining the provider's effective-cost treatment |
| `costql:list` | `ListCost` | Money in `BillingCurrency` |
| `costql:contracted` | `ContractedCost` | Money in `BillingCurrency` |
| `costql:list_unit_price` | `ListUnitPrice` | Price in `BillingCurrency` per `PricingUnit` |
| `costql:contracted_unit_price` | `ContractedUnitPrice` | Price in `BillingCurrency` per `PricingUnit` |
| `costql:pricing_currency_list_unit_price` | `PricingCurrencyListUnitPrice` | Price in `PricingCurrency` per `PricingUnit` |
| `costql:pricing_currency_contracted_unit_price` | `PricingCurrencyContractedUnitPrice` | Price in `PricingCurrency` per `PricingUnit` |
| `costql:pricing_currency_effective` | `PricingCurrencyEffectiveCost` | Money in `PricingCurrency` |
| `costql:consumed_quantity` | `ConsumedQuantity` | Quantity carrying `ConsumedUnit` |
| `costql:pricing_quantity` | `PricingQuantity` | Quantity carrying `PricingUnit` |
| `billing_currency`, `pricing_currency` | `BillingCurrency`, `PricingCurrency` | Source currency dimensions, including on the corresponding usage population |
| `consumed_unit`, `pricing_unit` | `ConsumedUnit`, `PricingUnit` | Source unit dimensions; values come from the feed's metering contract |
| `charge_category`, `charge_class` | `ChargeCategory`, `ChargeClass` | Preserved source category and nullable classification |
| `cloud_service` | `ServiceName` | Provider service, distinct from `app_service` |
| `sku_id` | `SkuId` | The provider's SKU; its price tiers and terms are separate `sku_price_id` values of one `sku_id` |
| `sku_price_id` | `SkuPriceId` | The priced item within a service; one price per item and period, so C52 separates usage mix from price |
| `provider`, `host_provider`, `invoice_issuer` | `ServiceProviderName`, `HostProviderName`, `InvoiceIssuerName` | Separate participating entities |
| `service_subcategory` | `ServiceSubcategory` | Source subcategory, such as `Generative AI` |
| `model_developer`, `model_family`, `model_id`, `model_version` | `SkuPriceDetails` properties `ModelDeveloper`, `ModelFamily`, `ModelId`, `ModelVersion` | AI model identity. `ModelId` may be namespaced by the provider, so one model compared across providers is grouped by developer, family and version |
| `token_direction`, `token_cache_action` | `SkuPriceDetails` properties `TokenDirection`, `TokenCacheAction` | `Input` or `Output`; `Uncached`, `Read`, `Write` or `Other`. Absent where the SKU does not meter tokens that way |
| `principal_id`, `credential_id` | `PrincipalId`, `CredentialId` | Opaque requester identities: the principal granted access, and the credential presented |
| `principal_name`, `principal_type`, `credential_name`, `credential_type` | `Name` and `Type` of the `Principal` and `Credential` entries of `RequesterDetails` | Descriptive requester attributes |
| `allocated_resource_id` | `AllocatedResourceId` | The recipient resource of a provider split-allocation row; absent on a split row with no recipient resource |
| `allocated_cloud_service` | `AllocatedServiceName` | Consuming service on a provider split-allocation row, present exactly on those rows (`AllocatedMethodId` set); `cloud_service` keeps the origin service |
| `focus_version` | The source's declared FOCUS version | Tells apart sources whose list and contracted costs follow different FOCUS definitions |
| `billing_period_start` | `BillingPeriodStart` | The provider billing period, as a label (OD3, §13) |
| `charge_period_start`, `charge_period_end` | `ChargePeriodStart`, `ChargePeriodEnd` | The charge's own period, for a report per charge period; named only where a query groups or matches on it |
| `charge_alignment` | Derived from the charge and billing periods | `within` when the charge period lies inside its billing period (start at or after the period's start, end at or before its end), `outside` otherwise |
| `resource_key` | Derived from `ResourceId` | The resource's identity, defined once. Absent when `ResourceId` is empty, so a charge with no resource (an account fee, a shared charge) is never a resource. Otherwise `ResourceId` itself when the source's capability manifest declares it globally unique (an ARN, for example); else a JSON array of the provider, each field the manifest declares as the identifier's namespace (billing account, sub-account or project, region, zone, in that order, as the provider scopes it) and `ResourceId`, as `["gcp","proj-1","db-prod"]`. Two projects' `db-prod` in one account and region are two resources. Every resource count and ranking selects `resource_key!=""`; §23's SQL views carry it as the column `resource_key` |
| `billing_month` | Derived from `BillingPeriodStart`: its year and month, as `2026-12` | One point per calendar billing month, whatever day each account's billing period starts |
| `line_id` | The bill line: `source_id`, `batch_id` and `row_ordinal` (§7 "Logical data objects and storage") joined with `:` | One bill line of the tenant's published snapshot. Carried only where the aggregation that sums its leaf names it in `by`, as a `focus:` label is; the bill-line listing (§23, OD27) |
| `commitment_discount_id`, `commitment_discount_status`, `commitment_discount_type` | `CommitmentDiscountId`, `CommitmentDiscountStatus`, `CommitmentDiscountType` | The commitment discount (reserved instance, savings plan, committed use) a row used or left unused |
| `commitment_coverage_state` | Derived from the commitment columns and `CommitmentProgramEligibilityDetails` (FOCUS 1.4 onwards) | `covered` (a commitment id, status `Used`) and `unused` (status `Unused`) are read from the commitment columns alone, whether or not the file has eligibility details; a row with no commitment is `eligible_uncovered` (the eligibility details list a program) or `ineligible` (they list none), and absent when the file has no eligibility details (C45) |
| `instance_type` | The provider's instance-type value in `SkuPriceDetails`, where the provider fills it; otherwise a classification rule over the SKU fields | The compute instance type a row prices (C50) |
| `commitment_end` | `ContractCommitmentPeriodEnd` of the Contract Commitment dataset, joined by commitment id at import (M4) | When the commitment a row used ends (C49) |
| `amount_sign` | The sign of the row's value of the cost name being read | `positive`, `negative` or `zero`; a matcher-only label, computed per row in the database, so `costql:effective{amount_sign="positive"}` selects rows before any sum |
| `period_read` | The request | `whole`: the leaf reads whole billing periods (§13 "The billing period"); a matcher-only label, never on a series |

`ListUnitPrice` and `ContractedUnitPrice` are denominated in billing currency. The pricing-currency variants are separate measures. Unit prices shall not be summed as costs. Quantity aggregation requires compatible units and a declared metering scope. [List Unit Price](https://focus.finops.org/docs/specification/v1-5/columns/cost-and-usage/list-unit-price/) and [Contracted Unit Price](https://focus.finops.org/docs/specification/v1-5/columns/cost-and-usage/contracted-unit-price/)

Under FOCUS 1.5, contracted cost reflects negotiated pricing terms only, and the effect of a commitment discount appears only in effective cost. Over usage rows, list minus contracted is therefore the negotiated saving, and contracted minus effective is the commitment saving. A source's FOCUS version is a dimension, so sources of different versions can be told apart. A pricing currency may be a consumption currency, such as platform credits; it is a currency value like any other and is never added to a national currency. `RequesterDetails` can carry names and email addresses, which FOCUS identifies as personal data. Pulsus keeps `RequesterDetails` as delivered and masks personal data as part 12 says (OD26, OD28, OD29): when reading.

Every result retains independent attributes for cost basis, data origin, allocation stage, time-attribution policy and reporting currency; §14 carries them as axis labels. For example, a provider effective cost allocated to a service remains provider-derived effective cost; allocation does not make it an estimate. Conversely, an allocation of an estimate remains estimated. Results shall not silently merge those populations.

All source decimals are parsed exactly. Money and quantities are stored as `Decimal(38,12)`. A value with a non-zero digit past the 12th decimal place, or with more than 26 integer digits, refuses the delivery (Import checks, below); digits past the 12th that are all zero are accepted, because nothing is lost. Raw source text is retained for the configured evidence period. Query arithmetic, rounding and currency conversion are owned by §14 and FN37.

### Logical data objects and storage

| Logical object | Required information |
|---|---|
| Source facts | FOCUS fields, extensions, tenant/source identity, source object/version, row ordinal and immutable batch ID |
| Import manifest | Delivery scope, mechanism, correction style, object hashes, validation results, control totals and publication state |
| Snapshot manifest | Exact active batch/revision membership for every selected scope and a catalogue publication epoch |
| Execution manifest | One snapshot plus the definition versions a query used (§8) |
| Supporting datasets | Invoice, billing-period, commitment and recency records with their independent source lineage |
| Price and rate-card versions | Currency, unit, validity, applicable scope, charge component and owner |
| Estimate facts | Resource/interval, calculation inputs, price version, component coverage and calculated amount |
| Allocation outputs | View/version, parent references, recipient, basis, amount, category, denominator evidence and residual |
| Report publication | Query/context, input manifests, semantic versions, retained result/evidence and publication lifecycle |

Source facts use immutable ClickHouse MergeTree generations. The initial physical design partitions by billing-period month and orders by tenant, source, scope, billing-period start, cloud service, charge start and batch/revision identity. The final key is validated against representative queries before release. Source facts, supporting datasets and derived outputs can have different physical layouts; the logical contracts do not require one table per object.

The active view is resolved through published manifests, not eventual duplicate removal. Additive materialised aggregates shall be keyed by immutable generation or built from explicit compensating records. Replacing a source snapshot must never add its totals to the superseded snapshot. Tags remain typed JSON-compatible data with indexed or materialised access paths for frequently used keys. Every FOCUS column and every `x_` extension column is kept under its FOCUS name; a JSON column is kept as its delivered text (§23).

### Import checks

The checks below decide whether a delivery publishes. The version is the one the source's capability manifest declares for the dataset. The lists of Mandatory columns, conditional columns and allowed values are generated from the FOCUS specification's own tables at the pinned tag (1.5: tag `v1.5`, commit `09d09ab07fbbb098eea09452222154c5d14eb407`), never retyped. A delivery that fails any check is `failed`, with each failing row, column and check named, and the previous publication stays active. The partial mode of §8 is the only way to publish the valid rows of such a delivery, and it is marked partial.

| Check | Versions | Passes | Fails |
|---|---|---|---|
| Every Mandatory column of the declared version is present | all | 1.4 and 1.5: the 21 Mandatory columns | any missing |
| A Mandatory column that the specification makes non-null holds a value | all | value present; or, in `ServiceName`, `ServiceProviderName` or `InvoiceIssuerName`, null on a row of the class the source declares for that column (Declared row classes), stored NULL: the column's label is absent on that row, and PulsusDB stores no substitute name | null anywhere else |
| `ListCost` or `ContractedCost` declared unsupplied on a row class (Declared row classes) | all | stored NULL on the class's lines, never the delivered 0: the amount is unknown, and coverage lists the column as unavailable for that class | — |
| A conditional column whose condition the source declares is present (for example `PrincipalId`, `CredentialId`, `RequesterDetails` under "Includes Requester Attribution") | 1.5 | present | absent |
| A conditional column whose condition the source does not declare | 1.5 | absent: accepted; its labels are absent and coverage lists the feature as unavailable | — |
| An optional property is missing (a model or token property of `SkuPriceDetails`; `Name` of a `RequesterDetails` entry) | 1.5 | accepted; the label is absent | — |
| A supplied JSON value has the specified shape: `RequesterDetails` is an array of objects each with `key` and `value`; `SkuPriceDetails` is an object | 1.5 | shape matches | valid JSON of the wrong shape, such as an object where the array belongs; text that is not JSON |
| A supplied property holds an allowed value: `TokenDirection` is `Input` or `Output`; `TokenCacheAction` is `Uncached`, `Read`, `Write` or `Other` | 1.5 | allowed value | any other value |
| `AllocatedServiceName` is not null when `AllocatedMethodId` is not null | 1.5 | both present, or both null | method present, service null |
| BilledCost is 0 on a covered row (`CommitmentDiscountStatus` Used) and on an unused row (Unused) | all | 0 | any other value: the cash of such a row sits on the commitment's purchase, so the bill would count it twice. The check reads `CommitmentDiscountStatus` alone: an unused capacity reservation (`CapacityReservationStatus` Unused) is billed for the reserved capacity as it accrues, cash no purchase holds, so its BilledCost stands (F24: billed 4, effective 3) |
| The delivered rows' content hash equals the one the import declared (§8 "Pushed deliveries") | all | equal | different |
| A unit price times `PricingQuantity` against the cost | all | not checked: `ListUnitPrice` or `ContractedUnitPrice` × `PricingQuantity` may differ from `ListCost` or `ContractedCost` by the provider's rounding and, on contracted cost, by a negotiated credit; each is stored as delivered, and no report rebuilds money from a unit price | — |
| A money or quantity value fits `Decimal(38,12)` exactly | all | no non-zero digit past the 12th decimal place, and at most 26 integer digits | otherwise (`PRECISION_LOSS`) |

Example: a provider split row of GBP 12 with `AllocatedMethodId="usage-split"` and no `AllocatedServiceName`. The delivery fails on that row; the GBP 12 is never published as unattributed spend, and the earlier publication of the scope stays the latest answer.

## 8. Ingestion, corrections and snapshot publication

### Import lifecycle

An import follows `receiving → staged → validated → loaded → ready → published`. Failure at any pre-publication stage ends it `failed`, and a delivery that cannot be applied as declared ends it `quarantined` (below); either leaves the previous publication active. A published import can subsequently become superseded by a later valid delivery; its retained evidence remains immutable.

1. Receive the delivery ("Pushed deliveries", below): the create's metadata, then its numbered parts. The commit closes the part list, which is the delivery's complete object list; a delivery with a part missing cannot be committed.
2. Stage immutable bytes and record each part's number, SHA-256 and length, and the delivery ID.
3. Validate schema, precision, timestamps, account scope, correction semantics, row counts, the content hash and available currency control totals.
4. Load immutable facts under a batch/generation ID. Preserve legitimate equal-valued charge rows; duplicate detection uses delivery identity, not equality of financial columns.
5. Verify query readiness on the replica set eligible to serve the new generation.
6. Atomically publish the active manifest using a fenced compare-and-set operation in the control-plane catalogue. The compare-and-set also applies the version fence and the sequence comparison (both below) against the source's state at that moment, on the first attempt or on replay; a published import is never reopened.

A failure at load or readiness (steps 4 and 5) is replay-eligible: `replay` (§17) reruns from step 4 on the staged bytes. A failure at validation is final.

A retry of an acknowledged delivery is idempotent. An ambiguous delivery is quarantined with a reason and a replay action; it is not treated as a complete replacement. The default financial import is atomic: malformed monetary rows reject that delivery. An explicitly permitted partial-import mode publishes a visibly partial dataset and cannot satisfy a report's complete-source requirement.

### Pushed deliveries

PulsusDB fetches nothing (OD38): a connector, the cost agent, pushes each delivery through §17's source and import endpoints. Each request is checked in this order, with the bill-line endpoint's answers (part 10 "The bill-line endpoint", the first three rows of its outcome table): its method (405, `Allow` naming the endpoint's), its authentication where `PULSUS_AUTH_USER` is set (401) and its `X-Scope-OrgID` (400); it acts in the header's tenant only; a source or import of another tenant is 404 `not_found`. A principal's authority over a tenant is OD4's, deferred.

**Manifest versions.** A source's capability manifest is registered once per mapping version, with `PUT /api/v1/cost/sources/{source_id}/manifests/{mapping_version}`, and never changes. Two manifests have the same content when the SHA-256 of their canonical JSON (RFC 8785) is equal.

| Request | Answer |
|---|---|
| A version above the source's newest, or the source's first | 201: registered; it is the newest |
| The newest version, the same content | 200 |
| The newest version, other content | 409; the registered content stands |
| A version below the source's newest, registered or not | 409 |

Every production import names the mapping version its rows conform to; a version the source has not registered is refused, 400 `bad_data`. The **version fence**: an import naming a version below the source's newest is quarantined `stale_sequence`.

**Delivery identity and content.** A create carries the delivery ID, dataset, scope, correction style, sequence, mapping version, FOCUS version, format (Parquet or CSV, §4), rows per part, part count, row count, content hash and, for Cost and Usage, control totals (Σ BilledCost and Σ EffectiveCost per billing currency). The **content hash** is the SHA-256 of the row digests in order (parts by number, rows within a part as delivered), 32 bytes each, concatenated; a row's digest is the SHA-256 of its line, which ends `\n` and is the RFC 8785 serialisation of the array of its values, over the columns the delivery carries, FOCUS and `x_` alike, in byte order of their names; each value a string, or `null` for a null: a decimal as its text at exactly 12 places (`"10.500000000000"`), a timestamp as `"2026-11-15T10:00:00.000000Z"`, a string or JSON column as its delivered text. A row's digest does not depend on how the rows are split into parts. PulsusDB owns this definition; the cost agent's encoder implements it. Example: columns `BilledCost`, `ChargePeriodStart`, `ServiceName`, `x_AgentRule`, two rows:

```text
["10.500000000000","2026-11-15T10:00:00.000000Z","Compute Engine","R1"]
["-0.010000000000","2026-11-15T10:00:00.000000Z",null,"R2"]
```

The two lines (72 and 60 bytes) have digests `bd1f196c2f895c91f7e5532b3d7720418d0141199eb64fb46d399022244cac59` and `3c05b4886401db11085a015b211699324f50e5f95edd250c6a151ae1896dbdf0`, and the content hash is `8a9fc4843bf9531e3e27aa129a3d029f2abf90ff78a370bcf0bfc9ac8b528bb2`.

| Request | Answer |
|---|---|
| Create, a delivery ID new to the source | The version fence, then the sequence rule ("Provider sequence", below): failing either, 409 `quarantined` with its reason, recorded as a quarantined import; past both, 201, state `receiving`, with its rows per part and the parts it holds, none yet |
| Create, a delivery ID the source holds, the same content hash | 200: that import as it stands (its state, rows per part and the parts it holds), whatever its state and whatever version was registered since |
| Create, a delivery ID the source holds, another content hash | 409 `quarantined`, reason `sequence_conflict` |
| `PUT /api/v1/cost/imports/{import_id}/parts/{n}`, the part's SHA-256 in `X-Pulsus-Part-SHA256`, as lowercase hex | 200: stored, or part n already held with that hash. 409: part n held with another hash. 400 `bad_data`: the body's SHA-256 is not the header's |
| `POST /api/v1/cost/imports/{import_id}/commit`, parts 1 to the part count all held | 202: the import goes on from step 2; a repeated commit is 202 and changes nothing |
| A commit with a part missing | 409 naming the missing parts; the import stays `receiving` |

PulsusDB takes each row's digest from the delivered values as it receives the part and keeps the digests with the import; step 3 computes the content hash from them, for production and validation imports alike, and a mismatch fails the import there (Import checks), before any `validated` state.

**Failure records.** A create with `source_failure`, naming a check of the connector's own, and no parts records a `failed` import of its scope and sequence, the check its reason: 201, after the version fence and the sequence rule, as any create. Nothing is staged or published; the scope's active sequence and publication stay, and coverage lists the failed import.

**Validation imports.** A create with `validate_only` carries its manifest inline and registers nothing. It is identified by its source, dataset, scope, sequence, manifest content (the SHA-256 above) and content hash, apart from production delivery IDs, so an edited manifest or edited rows are a new validation and an exact resend returns the same import and verdict. Neither the version fence nor the sequence rule applies. It is received, committed, staged and validated as any import, every import check and the content hash included, and ends `validated` with its control totals, or `failed` with each failing row, column and check. It is never loaded, published or kept as its scope's sequence; a later production import of the same rows publishes as any other.

### Delivery and financial corrections

FOCUS distinguishes Replacement, Delta and Ledger correction styles. The connector shall declare the style per dataset and delivery scope, including any transition tied to billing-period state. [FOCUS Correction Handling](https://focus.finops.org/docs/specification/v1-5/attributes/correction-handling/)

| Style | Active-view behaviour |
|---|---|
| Replacement | Publish a complete new membership set for the affected scope; superseded members are excluded |
| Delta | Add identified batches containing additive adjustments; previously accepted batches remain active |
| Ledger | Add identified reversal and re-entry records; preserve their lineage and aggregate their signed values |

A corrected file and a credit relating to an earlier invoice are separate events. The former changes the delivered representation; the latter is a financial record whose source charge, billing period and invoice references remain intact. Pulsus shall not move a late credit to an earlier period merely because it concerns an earlier resource. Financial restatement is an explicit reporting policy.

A transition from open-period replacement to closed-period append requires a declared boundary and a validated initial membership set. Reopening or changing a provider period is recorded as source evidence; an internal report is never reopened implicitly. Metadata-only corrections can publish a new source revision with unchanged monetary totals.

### Provider sequence

A Replacement delivery for a scope carries the provider sequence its capability manifest names: a list of non-negative integers, one per element the manifest names (an export revision number; an export time in microseconds; or several, such as a mapping version, an export time and a row count), compared element by element, the first unequal element deciding. A create whose sequence has another number of elements is refused, 400 `bad_data`. The catalogue keeps the active sequence per source, dataset and scope. A create whose delivery ID the source already holds is answered by "Pushed deliveries" and never reaches this comparison. One delivery for scope S, whose active sequence is `a`:

| The delivery | Outcome | Latest answer |
|---|---|---|
| Sequence `q > a` | Publishes; S's membership is replaced | The new delivery |
| Sequence `q = a`, another content hash | `quarantined`, reason `sequence_conflict` | Unchanged |
| Sequence `q < a` | `quarantined`, reason `stale_sequence` | Unchanged |
| The source declares no sequence | Arrival order decides; the capability manifest and coverage say `unsequenced` | The last arrival |

Every quarantine answer, at create and from `GET /api/v1/cost/imports/{import_id}`, carries the scope's active sequence, or none when the scope has no publication.

Delta and Ledger batches each have their own identity and are additive, so their arrival order does not change a total; a retried batch is idempotent.

Example: November revision 3 (GBP 90, sequence `[3]`) publishes at epoch 12. Revision 2 (GBP 100, `[2]`) arrives late at epoch 13 and is quarantined `stale_sequence`, its answer carrying the active `[3]`. The latest November answer stays GBP 90; a query pinned to a snapshot before epoch 12 still answers what that snapshot held.

### Consistent multi-source queries

The catalogue stores publication events under a monotonically ordered epoch. At query start, the coordinator resolves one snapshot manifest containing the exact membership of every selected source scope at that epoch. `cost_as_of` resolves the last eligible publication at or before the requested timestamp; `cost_snapshot_id` resolves its immutable manifest directly.

Each worker receives the manifest and queries only its listed facts. Replica routing excludes replicas that have not acknowledged the required generations. A failed worker produces an error or explicitly opted-in partial result; it cannot silently read an older generation. A source failing to import does not remove its last good snapshot, but staleness remains visible.

A multi-source snapshot provides reproducibility, not a claim that independent providers represent the same freshness. Its coverage vector records each source's watermark, billing status and observation range. Source configurations can declare an atomic publication bundle for related Cost and Usage, Invoice Detail and Billing Period exports where reconciliation requires them to advance together.

All panels in one dashboard refresh can share the source snapshot ID. A source snapshot does not freeze mutable telemetry; PulsusIX's report publication retains denominator and analysis inputs itself (§11).

### Snapshots and execution manifests

One publication epoch per tenant orders every publication, of facts and of definitions alike. Two identifiers pin a query:

| Identifier | Pins | Made by |
|---|---|---|
| `cost_snapshot_id` | The fact membership of every source scope, and the supporting datasets, at one fact publication | Each fact publication |
| `cost_execution_manifest_id` | One `cost_snapshot_id`, plus the definition epoch, the classification view and versions, identity registry version, label-map version, and in R2 the allocation view and rate set | The server, the first time a query resolves a new combination; the same combination always gets the same identifier |

A request resolves them in this order:

1. With `cost_execution_manifest_id`, everything comes from the manifest. Any other pin in the request must equal the manifest's value, or the request fails with `INVALID_CONTEXT` (400).
2. Otherwise the facts come from `cost_snapshot_id`, or from `cost_as_of`, or from the latest fact publication when the request is accepted. The first two are mutually exclusive.
3. The definition epoch is the manifest's, or else the tenant's latest epoch when the request is accepted. Each definition comes from its explicit request parameter (§13), or is the latest published at or before the definition epoch. Historical classification applies the versions published by that epoch, each over its effective interval (§12).
4. The response returns both identifiers (§17).

A manifest pins the bill and the definitions, not metric samples: a query that combines cost with telemetry repeats only while those samples are retained, and a PulsusIX report keeps the denominator it used (§11). Definition versions are never deleted, so a manifest stays answerable for as long as its snapshot's generations are retained (§11).

Example: one November charge, re-owned after close, then replaced.

| Epoch | Publication |
|---|---|
| 10 | Facts: the November charge, GBP 100. Classification C1 puts it under team A. A query now records manifest M1 = (snapshot 10, historical classification as published at epoch 10) |
| 11 | Classification C2, effective from 1 November, puts it under team B |
| 12 | A late replacement: the November charge is GBP 90 |

| Request pins | Answer of `sum by ("business:team") (sum_over_time(costql:effective[30d]))` at `time=2026-12-01T00:00:00Z` |
|---|---|
| `cost_execution_manifest_id=M1` | team A, GBP 100 |
| `cost_snapshot_id=10`, `cost_classification_view=restated`, `cost_classification_version=C1` | team A, GBP 100 (a second manifest, differing from M1 only in its view) |
| `cost_snapshot_id=10` only | team B, GBP 100 (classification is latest) |
| none | team B, GBP 90 |
| `cost_execution_manifest_id=M1` and `cost_snapshot_id=12` | `INVALID_CONTEXT` |

A PulsusIX report that stored M1 and its answer keeps GBP 100 and team A after both later publications.

### Coverage and finality

| State axis | Values and evidence |
|---|---|
| Import | The import states of §8, from `receiving` to `published`, or `failed` or `quarantined`; a published import can be partial |
| Provider coverage | Complete, partial or unknown, with source/time-sector evidence |
| Provider period | Open, closed or unknown, with issuer and source revision |
| Reconciliation | Not assessed, matched within declared tolerance, mismatch or waived with reason |
| Internal publication | Draft, validated, approved, published or superseded |

These axes are independent. A recent successful import does not establish completeness. Provider closure does not constitute internal approval. FOCUS Recency metadata describes completeness and update information, while Billing Period supplies billing-cycle status; both shall be retained when supplied. [Recency Metadata](https://focus.finops.org/docs/specification/v1-5/features/recency-metadata/) and [Billing Period](https://focus.finops.org/docs/specification/v1-5/datasets/billing-period/)

The coverage response includes expected scopes, available scopes, known missing intervals, last successful publication, monetary fields unavailable, and resource-matching coverage. If expectations are unknown, it returns unknown coverage rather than a percentage. An empty, completely observed and valid scope can yield zero spend; absent or incomplete evidence yields unknown or an explicitly partial amount.

## 9. Allocation and operational cost views

### Policy and view lifecycle

An allocation policy is an immutable published version with an owner, eligible parent population, recipient definition, allocation stages, cost bases, weighting inputs, residual handling and effective interval. Policy administration supports draft, validation, publication and retirement. Queries are read-only. `POST /api/v1/cost/allocation-views?preview=1` calculates a preview; it cannot publish a policy or official allocation output.

A published allocation view binds a parent snapshot, policy version, external observation range, classification/topology versions and denominator inputs. The allocated cost names require the request parameter `cost_allocation_view` (§13); without it they fail with `ALLOCATION_VIEW_REQUIRED`. Preview outputs carry preview status and are not used in approved chargebacks.

Provider-generated allocations retain both original and allocated resource identities and the corresponding tag namespaces. Internal allocation can consume those outputs as a defined stage. It shall not combine parallel alternative views into a single total. A provider may deliver allocated rows without duplicating the original row; Pulsus shall preserve the source's additive representation rather than fabricate an additional charge.

### Conservation and residuals

For each parent charge, monetary basis and currency:

`parent amount = sum(recipient amounts) + explicit residual`

The same invariant applies at every stage. Residual categories distinguish unknown identity, missing usage denominator, unsupported allocation, known idle capacity and centrally retained cost. Resilience reserve can be a separate policy category; it is not automatically waste. Credits remain signed and follow a documented attribution rule.

Weights are calculated over the full approved policy population. A user's visibility filter is applied to the resulting recipients, not to the denominator used for authoritative allocation. Thus, once relationship-based permissions exist (§12), a Payments owner sees the same £60 allocation from a £100 pool that finance sees, even when the other £40 is restricted.

Allocation is exact in money units (§14 M1): every parent amount is already a whole number of units, 10^−12 of the major unit, so no allocation works at a coarser scale and none rounds to pence. For each parent charge, basis and currency, with parent amount `A` in money units:

1. Each recipient's exact share is `|A| × w_i / Σw`.
2. Each recipient gets the whole part of its share. The `R` units left over go one each to the `R` recipients with the largest fractional parts. Equal fractional parts are ordered by recipient key, ascending: the recipient's `entity_id`, then its label set, compared as bytes.
3. Every recipient amount takes the sign of `A`.

Residual categories are recipients like any other. Conservation is checked before publication, in money units. A failed check blocks the view and retains the previous published version. Recipient amounts are rendered to pence (or the currency's minor unit) only on output (§14 M7), each on its own, so rendered parts need not add to a rendered total.

| Parent | Weights | Recipients, in money units | Rendered |
|---|---|---|---|
| GBP −0.000000000001 (one unit) | A 1, B 1 | A −1, B 0 (equal fractions, A's key is lower) | A `"0.00"`, B `"0.00"` (zero is never printed `"-0.00"`) |
| GBP 100.00 | A 1, B 1, C 1 | A 33.333333333334, B and C 33.333333333333 | `"33.33"` each; the group total `"100.00"` |
| Two parents of GBP 0.006 | one recipient | 0.012 | `"0.01"` |

Once relationship-based permissions exist, a reader whose view holds only B sees B's amounts in the table; the allocation is not recomputed for the reader.

### Temporal attribution and estimation

Operational allocation shall respect source intervals. If a requested output grain is finer than the financial evidence, the engine shall reject it for a strict view or apply an explicitly selected modelled time-attribution policy. Modelled outputs retain the parent facts, calculation method and quality label. Neither chart resolution nor a tag-change timestamp authorises implicit financial proration.

Estimates are calculated from resource lifetimes, metered components, historical prices and measured or declared usage. Each output identifies price basis, price version, required components, observed coverage and uncertainty. Missing network, storage or request components remain visible; a compute-only estimate shall not be labelled total service cost.

An optional reconciled view uses provider-derived facts where a documented component/interval match exists and estimates only for uncovered components or intervals. It never sums both for the same usage. Unmatched provider records and unmatched estimates remain separate residual populations. Estimate replacement is a view decision, not deletion of prior estimate evidence.

## 10. Internal infrastructure costs

R2 includes a controlled source for private-cloud and on-premises cost pools and rate cards. It supports one-off asset records, recurring hosting/licence expenses and resource rates without requiring a public-cloud billing export.

Each entry contains tenant/source ID, owner, currency, cost component, amount or rate, unit, applicable resource/business scope, effective interval, evidence reference and version. The accounting basis is explicit: purchase cash flow, depreciation/amortisation, recurring expense or internal transfer rate. Mutually exclusive reporting views prevent purchase cost and depreciation for the same asset from being counted as the same expense twice.

PulsusDB computes no amortisation schedule. Provider effective cost is read as the provider delivered it, with commitment purchases already spread over the usage they cover. An internal prepayment or commitment is imported already spread, one entry per period, with `cost_origin="internal"` and its accounting basis; these entries are a separate population and are never applied to provider rows, so covered usage is not amortised twice. Example: a GBP 1,200 prepayment for a non-leap calendar year shows February as GBP 100.00 when the source imports twelve equal monthly entries, and as GBP 92.05 (1,200 × 28 ÷ 365, at display precision) when it imports day-weighted entries. Term boundaries, unused commitment and residuals are the source's.

Rate-card calculations are labelled internal estimates. They do not become provider-billed amounts. Actual internal expense facts can be imported under an identified internal source with their accounting evidence. Allocation of owned capacity can change a team's attributed cost without changing current cash spend; optimisation results retain that distinction.

A rate-card publication requires validation of unit compatibility, overlapping validity intervals, covered components and currency. Changing a rate creates a new version. Existing reports retain their original rate versions; a retrospective recalculation is a new view or restatement. Imports can initially use CSV/JSON plus authenticated API upload, with validation preview and control totals.

## 11. Reproducible financial reports

### Report publication contract

Reports are PulsusIX (OD6). PulsusDB's part is the pinned answer: a query sent with a `cost_execution_manifest_id` (§8) returns the same series until that manifest's snapshot expires. The contract below is what PulsusIX builds on those answers. Formal finance approval and ERP integration are optional enterprise capabilities, but they use the same publication objects. The report workflow is `draft → validated → approved → published`; approval can be an authorised single-owner action or a tenant-configured separation-of-duties rule. A published report is immutable.

| Report field | Purpose |
|---|---|
| Identity | Report ID, owner, audience, version and publication timestamp |
| Query contract | The query text (PromQL syntax, OD22), its request parameters (`time` or `start`/`end`/`step`, and the cost parameters of §13) and the execution manifest |
| Financial inputs | Source snapshot manifest, invoice references, cost bases, FX/rate-card versions and reconciliation evidence |
| Attribution | Tag/classification, resource/topology and allocation policy/output versions |
| Business activity | Unit-metric definition and retained denominator aggregates with exact/estimated status |
| Analysis | Analysis ID, policy/model versions and retained input evidence where assessments are included |
| Output | The values as the response rendered them (money in its currency's denomination, other numbers as returned), coverage, exclusions, warnings, content hash and export schema version. Reproducing a figure exactly is by its execution manifest (§8), not from the rendered text |
| Lifecycle | Validation/approval identities, exception reasons and predecessor/successor restatement links |

Publishing materialises the result and the minimum evidence required to reproduce its reported calculations. This can include canonical denominator aggregates rather than all original raw telemetry. Reports shall state whether they support exact result retrieval, recalculation from retained inputs, or both. A saved expression alone is not a published report.

### Reconciliation and restatement

Reconciliation compares like currencies, billing scopes, cost bases and charge categories against identified invoice or provider control totals. Both sides are read with the same scope, and an amount on either side with no match on the other is a variance, never left out. The policy declares tolerated differences and explains excluded tax, settlement conversion or other categories. A tolerance does not alter source facts. Unexplained variance blocks a report requiring reconciliation unless an authorised exception is recorded.

A later correction does not overwrite a published report. The user can create a new report referencing the earlier publication, with a change explanation and a variance breakdown by source correction, ownership mapping, allocation policy, FX, denominator or other version change. Historical and restated views remain selectable by report ID. This supports finance close and adjustments without changing the external time-selection rule. [FinOps Invoicing and Chargeback](https://www.finops.org/framework/capabilities/invoicing-chargeback/)

### Retention and recovery

Source history, revision replay and published-report evidence have separate retention classes. Retention has no default (owner decision, 2026-10-23): the deployment sets `PULSUS_COST_RETENTION_MONTHS` for billing facts and `PULSUS_COST_REVISION_RETENTION_DAYS` for superseded revisions, and PulsusDB refuses to build the cost tables or serve cost queries without them. Report evidence has its own PulsusIX retention policy and protects its materialised calculation evidence for that period.

Garbage collection shall not remove evidence required by an active report-retention rule. Arbitrary historical `cost_as_of` queries outside retained revision history return `REVISION_EXPIRED`; they must not substitute the latest view. Expired report access returns a distinct report-retention status. Retention duration is a deployment/customer decision, not an assumed legal requirement.

Backup and restore cover facts, manifest membership, publication epochs, policy versions, report objects and retained evidence consistently. Recovery validation checks that a published report resolves to the same output hash and that replaying accepted deliveries does not change totals. Import diagnostics expose failed scopes, last good publications, currency totals, completeness gaps and reconciliation differences without revealing credentials.
