> **Status:** part of the CostQL functional specification, version 1.22 (18 December 2026), which passed design review (round 58). Overview: [costql-functional-design](costql-functional-design).

# CostQL functional design, part 9: recipe output contracts

**Version:** 1.9, 12 December 2026. Part of the CostQL functional design; the overview, the owner decisions (OD1–OD38) and the list of parts are in `CostQL-functional-design.md`. This part holds §19's output contracts: for every request a recipe sends, what it returns and what the panel uses it for. The requests themselves are in parts 4, 6 and 7 and §12.

Each row is what the recipe promises, written from its question, chart, Request column and stated action in §19 without reading its requests; the requests were then changed to meet the rows (self-check §1i records one promise per recipe). Period: a range request's range and step, or an instant request's windows (`selected range` is the dashboard's whole selection; a fixed window is written with its `@` or `offset`). Measures: the cost names and telemetry the request reads. Returns: the kind of what comes back (§14), and the `part` values of a function that returns several (FN70–FN72). Grouping: the labels each returned series is told apart by, beyond the axis labels. A panel that needs a companion series has a row for it. `parse-check/contract_check.py` derives the first four columns from the vendored parser's tree of each marked request (`ckinds.py`) and fails on any difference, on a mark with no row, or on a row with no mark.

| Request | Period | Measures | Returns | Grouping | What the panel shows |
|---|---|---|---|---|---|
| C01.1 | range 90d, step 1d | costql:effective | money | provider | stacked daily bars by provider |
| C01.2 | range 1d, step 1d | costql:effective | money | provider | the §17 HTTP example: C01 for two days of November |
| C02.1 | range 90d, step 1d | costql:effective | money | provider,region | stacked daily bars by region |
| C03.1 | range 30d, step 1d | costql:effective | money | cloud_service,provider | stacked daily bars by database service |
| C04.1 | selected range | costql:effective | money | instance_type,provider,region,resource_id,resource_key | ranked top-20 resources, each with its latest labels |
| C05.1 | range 30d, step 1d | costql:effective | money | provider,service_category | stacked daily bars by category |
| C06.1 | selected range | costql:effective | money | team | treemap of teams, the (untagged) series kept |
| C07.1 | [30d] @ 1796083200; [31d] @ 1798761600 | costql:effective | money; parts before, after, change | cloud_service,region | both month totals and the change by service and region, 0 for a month a service was not charged in |
| C08.1 | range 30d, step 1d | costql:consumed_quantity, costql:effective | price | (none) | unit-cost line, daily rows |
| C08.2 | [30d] @ 1796083200 | costql:consumed_quantity, costql:effective | price | (none) | unit cost of one month, monthly rows |
| C09.1 | [30d] @ 1796083200 | costql:contracted, costql:list | money | provider | list and contracted bars by provider, November |
| C10.1 | range 30d, step 1d | costql:effective | money | instance_type,provider,region,resource_id,resource_key | resource-by-day heat map, 50 resources with their latest labels |
| C11.1 | range 30d, step 1d | costql:allocated_effective | money | cluster,db_engine,entity_id | stacked daily bars by engine and cluster |
| C12.1 | range 30d, step 1d | costql:allocated_effective | money | allocation_category,entity_id | stacked daily recipient bars |
| C13.1 | range 7d, step 1h | costql:allocated_effective, pulsus_http_requests_total | price | app_service,route | cost per 1,000 calls by route |
| C13.2 | range 7d, step 1h | costql:allocated_effective, pulsus_http_requests_total | price | app_service,route | the HTTP form of C13.1 |
| C13.3 | windows of C13.1 | pulsus_http_requests_total | telemetry | app_service,route | the calls per route on the same windows |
| C14.1 | range 30d, step 1d | activity:cassandra_prod_coordinator_operations, costql:allocated_effective | price | (none) | cost per million requests |
| C14.2 | windows of C14.1 | activity:cassandra_prod_coordinator_operations | telemetry | (none) | the requests on the same windows |
| C15.1 | range 30d, step 1d | activity:kafka_prod_ingress_messages, costql:allocated_effective | price | (none) | cost per million messages |
| C15.2 | windows of C15.1 | activity:kafka_prod_ingress_messages | telemetry | (none) | the messages on the same windows |
| C16.1 | selected range | activity:checkout_successful_operations, costql:allocated_effective | price | region | cost per transaction by region |
| C16.2 | windows of C16.1 | activity:checkout_successful_operations | telemetry | region | the transactions per region |
| C17.1 | range 30d, step 1d | costql:allocated_effective | money | (none) | the cost panel |
| C17.2 | windows of C17.1 | activity:checkout_successful_operations | telemetry | (none) | the activity panel |
| C17.3 | windows of C17.1 | costql:utilisation:cpu_percent | capacity | entity_id | the resource panel |
| C18.1 | range 7d, step 1h | costql:estimated | rate | provider,region | estimated rate line |
| C19.1 | range 30d, step 1h | costql:capacity:cpu_cores | capacity | entity_id | capacity line |
| C19.2 | range 30d, step 1h | costql:demand:cpu_cores | capacity | entity_id | demand line |
| C19.3 | range 30d, step 1h | costql:demand:cpu_cores | capacity | entity_id | peak demand line |
| C20.1 | selected range | costql:demand:cpu_cores | capacity | entity_id | median marker |
| C20.2 | selected range | costql:demand:cpu_cores | capacity | entity_id | 95th percentile marker |
| C20.3 | selected range | costql:demand:cpu_cores | capacity | entity_id | 99th percentile marker |
| C20.4 | selected range | costql:demand:cpu_cores | capacity | entity_id | peak marker |
| C20.5 | selected range | costql:demand:cpu_cores | capacity | entity_id | the validity intervals with their censoring |
| C21.1 | range 90d, step 1h | costql:demand:cpu_cores | capacity | entity_id | hour-of-week maximum demand |
| C22.1 | selected range | costql:demand:cpu_cores | capacity | entity_id | fraction above the threshold |
| C22.2 | selected range | costql:demand:cpu_cores | capacity | entity_id | seconds above the threshold |
| C23.1 | range 30d, step 1h | costql:demand:iops | capacity | entity_id | demand, one dimension |
| C23.2 | range 30d, step 1h | costql:capacity:iops | capacity | entity_id | capacity, the same dimension |
| C23.3 | range 30d, step 1h | costql:capacity:iops, costql:demand:iops | capacity | entity_id | the shortfall, the largest excess over the valid time both overlap in each hour, at least 0 |
| C25.1 | selected range | costql:allocated_effective | money | (none) | the idle bar |
| C25.2 | selected range | costql:allocated_effective | money | (none) | the total bar |
| C29.1 | selected range | costql:effective | money | billing_account,business_state:owner | bars by account and ownership state |
| C30.1 | selected range | costql:effective | ratio | business_state:owner | signed share bars |
| C31.1 | selected range | costql:effective | money | business:team,business_state:team,resource_tag:team,resource_tag_state:team,resource_tag_type:team,tag:team,tag_state:team,tag_type:team | provenance table, each tag with its state and type |
| C32.1 | selected range | costql:allocated_effective | money | business:cost_centre,business:product,business_state:cost_centre,business_state:product | hierarchical showback bars |
| C34.1 | range 30d, step 1d | costql:allocated_effective | money | entity_id | the cost panel |
| C34.2 | windows of C34.1 | costql:utilisation:cpu_percent | capacity | entity_id | the CPU panel |
| C35.1 | selected range | activity:payments_successful_operations, costql:allocated_effective | price | app_service | cost per operation by application |
| C35.2 | windows of C35.1 | activity:payments_successful_operations | telemetry | app_service | the operations per application |
| C37.1 | selected range | costql:effective | money | model_developer,model_family,team | stacked bars by team and model family, the (untagged) team kept |
| C38.1 | selected range | costql:consumed_quantity, costql:effective | price | billing_currency,model_id,provider,token_cache_action,token_direction | grouped price bars |
| C39.1 | selected range | costql:consumed_quantity | ratio | model_id,provider | cache-share bars |
| C40.1 | range 30d, step 1d | costql:effective, llm_requests_total | price and money | team and team | unit-cost line by team, and the untagged spend |
| C40.2 | windows of C40.1 | llm_requests_total | telemetry | team | the requests per team |
| C41.1 | selected range | costql:effective | money | billing_account,credential_id,credential_name,principal_name,provider | ranked identified keys, each with its latest name and owner |
| C41.2 | selected range | costql:effective | money | (none) | the AI total |
| C42.1 | selected range | costql:consumed_quantity, costql:effective | price | billing_currency,model_family,model_version,provider | bars by provider |
| C43.1 | range month, step 1d | costql:billed | money | sub_account | month-to-date bars |
| C43.2 | range 7d, step 1d | costql:billed | money | sub_account | the seven days the forecast averages |
| C44.1 | range 30d, step 1d | costql:effective | money | sub_account | spike days, seven-day form |
| C44.2 | range 30d, step 1d | costql:effective | money | sub_account | spike days, weekly form |
| C44.3 | range 30d, step 1d | costql:effective | money | sub_account | the seven-day baseline |
| C44.4 | range 30d, step 1d | costql:effective | money | sub_account | the weekly baseline |
| C45.1 | selected range | costql:effective | ratio | commitment_discount_id | utilisation per commitment |
| C45.2 | selected range | costql:effective | ratio | billing_currency,provider | coverage per provider |
| C45.3 | selected range | costql:effective | money | instance_type,region | on-demand hot spots |
| C45.4 | selected range | costql:effective | money | commitment_discount_id | least-used commitments |
| C45.5 | selected range | costql:effective, costql:list | ratio | provider | effective savings rate |
| C46.1 | selected range | costql:effective | money | customer | ranked customer bars, tagged cost |
| C46.2 | range 30d, step 1d | app_requests_total, costql:effective | price and money | customer and customer | unit-cost line per customer, tagged cost, and the untagged spend |
| C46.3 | selected range | costql:allocated_effective | money | customer | ranked customer bars, allocated cost (R2) |
| C46.4 | range 30d, step 1d | app_requests_total, costql:allocated_effective | price and money | customer and customer | unit-cost line per customer, allocated cost (R2), and the unallocated spend |
| C47.1 | windows of C47.3 | costql:effective | ratio | app_service | cost growth |
| C47.2 | windows of C47.3 | http_requests_total | number | app_service | traffic growth |
| C47.3 | [7d]; [7d] offset 7d | costql:effective, http_requests_total | number | app_service | the flagged ratio |
| C48.1 | [1d] | costql:consumed_quantity, costql:effective, network_cross_zone_bytes_total | money | app_service,billing_account,region | transfer estimate by region, account and service |
| C48.2 | [1d] | costql:effective, costql:pricing_quantity, profile:cpu | money | function,service_name | CPU estimate by function |
| C48.3 | [1d] | costql:consumed_quantity, costql:effective, network_cross_zone_bytes_total | money | app_service | the service's transfer total |
| C48.4 | [1d] | costql:effective, costql:pricing_quantity, profile:cpu | money | service_name | the service's CPU total |
| C49.1 | range 7d, step 1h | costql:effective | money | commitment_discount_id | unused-by-hour heat map |
| C49.2 | [31d] | costql:commitment_amount | money | billing_account,commitment_discount_id,commitment_end | the expiry list |
| C49.3 | [30d] @ 1796860800 | costql:effective, costql:source_observed | money and flag | commitment_discount_id,commitment_end and billing_account,source_id | covered spend by commitment, and the feed's certificate by account and source |
| C50.1 | range 24h, step 1h | costql:consumed_quantity, costql:effective, instance_hours_total | money | billing_account,instance_type | bill or estimate by hour |
| C50.2 | range 24h, step 1h | costql:consumed_quantity, costql:effective, instance_hours_total | ratio | billing_account,instance_type | spike test per instance type and billing account |
| C51.1 | [14d] @ 1796083200; [14d] @ 1797292800 | costql:effective, costql:pricing_quantity | money; parts before, after, change, usage, price | billing_currency | before and after bars, the change and its parts |
| C51.2 | [14d] @ 1796083200; [14d] @ 1797292800 | costql:effective, costql:pricing_quantity, ticket_driver_total | money; parts credit | billing_currency | credit, with the ticket's driver |
| C51.3 | [14d] @ 1796083200; [14d] @ 1797292800 | costql:effective | flag | resource_key | evidence: changed resources |
| C51.4 | [14d] @ 1796083200; [14d] @ 1797292800 | costql:effective, costql:pricing_quantity | money; parts credit | billing_currency | credit, without a driver |
| C52.1 | [30d]; [30d] offset 30d | costql:effective, costql:pricing_quantity | money; parts before, after, change, usage, price | cloud_service | change and its effects, equal periods |
| C52.2 | [30d] @ 1796083200; [31d] @ 1798761600 | costql:effective, costql:pricing_quantity | money; parts before, after, change, usage, price | cloud_service | change and its effects, calendar months |
| C53.1 | range 24h, step 1h | app_llm_tokens_total, costql:consumed_quantity, costql:effective | money | billing_account,model_id,token_direction | AI bill or estimate by model, direction and account |
| C53.2 | range 24h, step 1h | app_llm_tokens_total, costql:consumed_quantity, costql:effective | money | model_id | the hourly total per model, withheld when partial |
| C53.3 | range 24h, step 1h | app_llm_tokens_total, costql:consumed_quantity, costql:effective | ratio | model_id | per-model spike test |
