> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 12: personal data

**Version:** 1.17, 15 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds §23's personal data masking (OD26, OD28–OD33); part 10 holds the rest of §23.

## 23. Bill-line exploration (continued)

### Personal data masking (OD26, OD28–OD33)

OD28 widens OD26 from requester email addresses to any personal data, and OD31 to the account, resource and charge names; OD29 masks it when it is read; OD30 makes that masking, every built-in recogniser included, on by default.

PulsusDB never shows a raw personal value by default: `display` with every built-in recogniser is on for every tenant until the operator sets `off`.

Where personal data is looked for, and how:

| Method | Finds | Does not find |
|---|---|---|
| FOCUS-named | `RequesterDetails`: FOCUS 1.5 names its `Name` and `Email` as personal data, so each `Name` and `Email` value (the key compared without case) is masked whole | A person named in another `RequesterDetails` property |
| Email pattern | Each email address in every place of the masked-places table below (in a JSON place, its keys and string values) | An address written with JSON escapes (`alice\u0040example.com`) outside an `Email` value; a non-ASCII local part outside an `Email` value keeps its non-ASCII prefix (`jö` of `jörg@…`) |
| Phone pattern | In the same places, each phone number in international form (`+` and 8 to 15 digits, with up to two spaces, dots, dashes or brackets between digits, as `+1 (415) 555-0100`). Its fixed syntax makes a match almost never anything else | A number without its `+` (an account or cost-centre number has the same digits) |

The name columns (OD31) are the masked-places table's rows of kind name: the Cost and Usage columns whose text the customer or its resources supply. Each is matched as one value, and only the match is replaced: `SubAccountName` `alice@x.com sandbox` reads `[masked:H] sandbox`, so the rest of the name still tells accounts apart, and two accounts named with two addresses stay two groups. Not scanned: the columns whose values come from the provider's catalogue, the same for every customer (`ServiceName`, `RegionName`, `ServiceProviderName`, `HostProviderName`, `InvoiceIssuerName`, `PublisherName`, `AllocatedServiceName`, and Sku Price's `PricingServiceName` and `SkuPriceDescription`). A personal name that no pattern matches is not found by any method.

How a pattern masks:

| Rule | |
|---|---|
| What is matched | One value at a time: the text of a place the masked-places table reads whole, or one key or one string value of a JSON place. JSON numbers, Booleans and nulls are not matched |
| What is replaced | The whole match. Each scan's pattern is in one capture group, and that outer group is what `extractAll` returns, so a group inside a pattern never narrows what is replaced |
| Several matches | Every match in the value; one inside a longer match goes with the longer one (longest first) |
| A token already in the value | Never matched again: neither built-in pattern can match across or inside a token, which holds no `@` or `+` |
| Syntax | RE2, as ClickHouse's `extractAll`: no backreferences or lookaround |

What masking keeps:

| Delivered | Masked | So |
|---|---|---|
| `""`, or an empty whole-value column | `""` | `"tag_state:<key>"` stays `empty`, so X.5's coverage is the same in every mode |
| `null`, a Boolean, or the key absent | Unchanged | `null`, `value` and `absent` as delivered |

| Item | Rule |
|---|---|
| Setting | `cost.personal_data`, per tenant: `display` (the default) or `off`. A profile that lacks it masks (`getSettingOrDefault(…, 'display')`) |
| `display` | Stored as delivered; every read is masked: the SQL views, the labels, discovery (`/api/v1/labels`, `/api/v1/label/<name>/values`, `/api/v1/series`), the listing and every cost-engine read, its matchers, groupings and series. Turning it `off` later shows the values |
| `off` | Every place as delivered: SQL views, labels, discovery and the listing. A personal value, an email address included, may be a label like any other (the owner, 2026-12-13: "I never said email shouldn't become a label") |
| Why `display` is the default | It masks every read from the first statement, as OD26's masked default requires, and loses nothing |
| The token | `[masked:H]`, or `[masked-number:H]` for a number: H is the first 16 hex digits of SHA-256 of the tenant's token secret followed by the masked text (the decoded JSON string, or a number's JSON text). Two values give two tokens, so two people stay two groups, two ranking entries and two `with_latest` owners; one value gives one token everywhere in the tenant, so a matcher or `WHERE` on a token selects its rows; another tenant's token for it differs. Two spellings of one phone number are two tokens. A token and the empty text are never masked (the `token` block) |
| The token secret | `mask_key`: 32 random bytes as hex, made when the tenant registers (part 10's `access`), in `{db}.cost_privacy`, which the tenant's SQL user cannot read (`ACCESS_DENIED`, part 10's access table), and held by PulsusDB for the cost engine. Nothing changes it, so a value's token is the same for the tenant's life |
| Not offered | Replacing the token secret: every token would change, so a person seen before and after would be two groups |
| A filter | Masked reads see the masked value: `WHERE PrincipalId LIKE '%alice%'` and `"tag:contact"=~".*alice.*"` match no row by a masked value |
| Who changes the settings | The operator, in the server's configuration, as for every tenant limit (§17 "Limits"). No API changes them. The tenant's SQL user cannot set `SQL_costql_personal_data` (`READONLY`, part 10's access table) |
| How a change is recorded | Each change writes a line to PulsusDB's log naming the tenant, the setting, the old and new values, the time, the server and the configuration's SHA-256 |
| Switching modes | `off` and `display` change only reads, from the tenant's next statement |
| Logs | The logs table below |
| Exports | An export or report (PulsusIX, OD5) is made from reads, so it holds what the tenant's mode showed when it was made. One made while masking was `off` keeps the delivered values after a switch to `display`, as a backup does, until its owner deletes it; PulsusIX records the mode each export was made under |
| Identities | `PrincipalId` and `CredentialId` are identities (C41 ranks `credential_id`): a token is one per value, so ranking and `with_latest` work on tokens. No FOCUS join key, and no key of the resource register (`resource_key`, §7), is a masked place. A masked tag that a §9 allocation rule or a business rule (§12) reads matches on the token, so a rule naming the raw value matches nothing once masked; it is written against the token, which discovery shows. The combining layer's label join (§16) masks the metric side's value by the same rule first, so a counter labelled with the raw value meets the bill's token |
| Cost | Per masked value read, at most the two built-in scans over its whole text, a JSON place's included, and one SHA-256 per match; a value holding neither `@` nor `+` is returned unscanned (the paths below). A column the statement does not read is not masked, and no statement is added. CPU per 1,000,000 values (`cost-result.txt`; median of 7 interleaved, two runs on a quiet machine, load average 1.8 to 2.2; the two runs differ by at most 4% on any shape; `Tags` with a phone number in one in ten and an address in one in twenty, names with an address in one in ten): `Tags` 256 to 263 ms, v1.12's 450 to 455; a name 109 to 113 ms, v1.12's 206 to 208, unmasked 26. Every value masks as in v1.12 on this workload |

Logs, under `display`. A cost query's matcher value is bound into the cost engine's statement unchanged and compared with the masked read of its place, as every other matcher is: `team=~".*ops@example.org.*"` matches no token, so `payments`' GBP 40 stays out. PulsusDB's own logs leave the value out (OD32). What ClickHouse writes to its query log, its server log and `system.text_log` is for whoever runs ClickHouse: this design sets no ClickHouse logging setting and no `query_masking_rules` (OD32, OD33).

| PulsusDB's log line | Holds | Never holds |
|---|---|---|
| A cost query, and each `match[]` of a discovery request | The text, each matcher value on a label a masked place gives written whole as `[masked-literal:H]`, H the 16 hex digits of that value's token: `"tag:owner"="Ana Lima"` is logged as `"tag:owner"="[masked-literal:H]"`, whatever the value holds | The value |
| `POST /api/v1/cost/sql` | The tenant, the status, the engine code, the statement's length in bytes and the ClickHouse query id | The statement's text |
| An engine error, from the cost engine or the SQL endpoint | The tenant, the query id, the engine code and the exception name, the last bracketed upper-case name in the engine's message, never an earlier one, which may be quoted from the statement: a filter typed `PrincipalId = "ops@example.org"` is logged as code 47, `UNKNOWN_IDENTIFIER` | The engine's message, which can quote any part of the statement: here it names `ops@example.org` as the unknown identifier |
| An import error, in the log and in the import's status | The source, the delivery, the dataset, the column and the row number | The value |

Under `off` a cost query's and a discovery request's text is logged as typed; the other lines are as above in every mode.

The masked places: the one list of what is masked. Part 10's views, the cost engine's label reads, discovery, the listing and the stores of inventory observations and classifications are each generated from it, and `places_check.py` compares every list of masked places in this design and in its checks with it, and every label part 1 §7 or part 2 §12 takes from a place with this table's labels. A column of the same name in another dataset is masked the same way. (`R` is the place's text; the `pii_patterns` block masks one value `V`; in the blocks a token call names the `token` block with its `X` and `FORM`.)

| Place | Kind | Labels it gives | Masked read, `mask` in the statements |
|---|---|---|---|
| `RequesterDetails` | requester, JSON | `principal_name`, `principal_type`, `credential_name`, `credential_type` | `pii_json` over `pii_keys` of `R` with `K` = `'email\|name'` |
| `PrincipalId` | requester | `principal_id`, `"focus:PrincipalId"` | `pii_patterns` with `V` = `R` |
| `CredentialId` | requester | `credential_id`, `"focus:CredentialId"` | `pii_patterns` with `V` = `R` |
| `Tags` | tags, JSON | `"tag:<key>"`, a mapped name | `pii_json` of `R` |
| `AllocatedTags` | tags, JSON | `"alloc_tag:<key>"` | `pii_json` of `R` |
| `EntityTags` | observation, JSON | `"resource_tag:<key>"` | The tags and labels observed on a linked entity (R2), as one JSON object: `pii_json` of `R`, on every read |
| `ClassificationValue` | classification | `"business:<key>"` | A value a published mapping policy assigns, and each classification explanation or preview that quotes a place's value: `pii_patterns` with `V` = `R`, the quoted value masked by its own place's rule |
| `BillingAccountName` | name | `"focus:BillingAccountName"` | `pii_patterns` with `V` = `R` |
| `SubAccountName` | name | `"focus:SubAccountName"` | `pii_patterns` with `V` = `R` |
| `ResourceName` | name | `"focus:ResourceName"` | `pii_patterns` with `V` = `R` |
| `AllocatedResourceName` | name | `"focus:AllocatedResourceName"` | `pii_patterns` with `V` = `R` |
| `CommitmentDiscountName` | name | `"focus:CommitmentDiscountName"` | `pii_patterns` with `V` = `R` |
| `ChargeDescription` | name | `"focus:ChargeDescription"` | `pii_patterns` with `V` = `R` |
| every `x_` column | extension | `"focus:<x_ column>"` | `pii_patterns` with `V` = `R` |

`{email}` and `{phone}` are the patterns below as string literals. A read takes the cheapest path that gives the full path's answer (the Cost row above has the figures):

| Path | Taken when | Same answer because |
|---|---|---|
| The two built-in patterns as two scans, not one alternation | Always | Each scan finds what the alternation would |
| A JSON place's whole text in one pass, not each string in turn | Always | Neither built-in pattern matches a `"` or holds an anchor |
| The value returned as it is, no scan | The value holds neither `@` nor `+` | Every email match holds `@` and every phone match `+` |

| Pattern | Text |
|---|---|
| Email | `[A-Za-z0-9._%+'-]+@[A-Za-z0-9-]+(?:\.[A-Za-z0-9-]+)+` |
| Phone | `\+[0-9](?:[ .()-]{0,2}[0-9]){7,14}` |

In a view, `mask_key` is a scalar subquery of the tenant's latest `cost_privacy` row, the `argMax` of `mask_key` by `version`; in a cost-engine statement it is a bound value.

```sql
-- ddl: pii_patterns
if(position(V, '@') = 0 AND position(V, '+') = 0, toNullable(V),
   arrayFold((pacc, a) -> replaceAll(pacc, a, {token(a, 'masked')}),
             arraySort(x -> -length(x), arrayDistinct(arrayConcat(extractAll(V, concat('(', {email}, ')')), extractAll(V, concat('(', {phone}, ')'))))), toNullable(V)))
```

```sql
-- ddl: pii_json
{pii_patterns(J)}
```

```sql
-- ddl: pii_keys
arrayFold((acc, m) -> replaceAll(acc, m[1], concat(m[2], '"', if(startsWith(m[3], '"'),
            {token(JSONExtractString(concat('[', m[3], ']'), 1), 'masked')}, {token(m[3], 'masked-number')}), '"')),
          extractAllGroups(R, concat('(("(?i:', K, ')"\\s*:\\s*)("(?:[^"\\\\]|\\\\.)*"|-?[0-9][0-9.eE+-]*))')), toNullable(R))
```

```sql
-- ddl: token
if(X = '' OR match(X, '^\\[masked(-number)?:[0-9A-F]{16}\\]$'), X, concat('[', FORM, ':', substring(hex(SHA256(concat({mask_key}, X))), 1, 16), ']'))
```

```sql
-- ddl: privacy
CREATE TABLE IF NOT EXISTS {db}.cost_privacy (tenant_id String, mask_key String, version UInt64)
  ENGINE = ReplacingMergeTree(version) ORDER BY tenant_id
```

With token secret `k3y` (`self-check.md` §1j runs these):

| Column | Delivered | Masked |
|---|---|---|
| `RequesterDetails` | `[{"key":"Principal","value":{"Type":"User","Name":"Dan <dan+1@example.com>","Email":"dan@example.com"}}]` | `[{"key":"Principal","value":{"Type":"User","Name":"[masked:F0CDA241B027D67A]","Email":"[masked:82B9145A11444139]"}}]` |
| `PrincipalId` | `user:dan@example.com` | `user:[masked:82B9145A11444139]` |
| `RequesterDetails` | `{"key":"Credential","value":{"Type":"API Key","Name":"k1","email":"jörg@example.de"}}` | `{"key":"Credential","value":{"Type":"API Key","Name":"[masked:5A91714DFC3B7417]","email":"[masked:6C4633E5A9E81144]"}}` |
| `Tags` | `{"owner":"Ana Lima","contact":"call +44 7700 900123","team":"pay"}` | `{"owner":"Ana Lima","contact":"call [masked:7804A19ABA95524E]","team":"pay"}` |
| `SubAccountName` | `alice@x.com sandbox` | `[masked:E5A9312C46C99D1F] sandbox` |
| `CredentialId` | `ops@example.org` | `[masked:CE46670DB3AD8E13]` |
| `CommitmentDiscountName` | `ops@example.org sandbox` | `[masked:CE46670DB3AD8E13] sandbox` |
| `SubAccountName` | `acct-71 sandbox` | `acct-71 sandbox` |
| `EntityTags` | `{"owner":"ops@example.org","env":"prod"}` | `{"owner":"[masked:CE46670DB3AD8E13]","env":"prod"}` |
| `ClassificationValue` | `ops@example.org sandbox` | `[masked:CE46670DB3AD8E13] sandbox` |
