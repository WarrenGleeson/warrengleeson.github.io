---
title: Revenue Investigation — Three Reworked Opportunity Gates
summary: Narrow follow-on feasibility and competitor checks for Shopify, monday.com and WooCommerce; synthetic examples and updated dispositions, without accounts, spending or builds.
section: notes
doc_type: note
status: active
created: 2026-12-22
updated: 2026-12-22
last_verified: 2026-12-22
owner: High Director
order: 376
permalink: /projects/notes/revenue-investigation-reworked-opportunity-gates/
tags: [revenue-investigation, moneymaker, validation, shopify, monday, woocommerce]
---

# Revenue Investigation — Three Reworked Opportunity Gates

## Result

Follow-up of the three reworks in [Shortlist Evidence Refresh](/projects/notes/revenue-investigation-shortlist-evidence-refresh/). The desk pass checked the specific *remaining* job, native documentation, adjacent alternatives, current platform/API changes and plausible synthetic report behavior. No external platform accounts, merchant data, apps, outreach, paid data or spend. The examples are manually reasoned fixtures, not tested products.

| Workstream | Current finding | Decision |
|---|---|---|
| W37-1 monday.com reverse board-reference map | Read-only cross-board lookup API is documented; scoped retirement map still distinct from observed item-level graphs/post-break audits, but demand unproven. | **Primary reserve; public evidence/feasibility only** |
| W30-2 Shopify fulfillment-location preflight | Exact native migration surface is changing through July 2027; legacy data can silently be stale. Inventory-only checker may overlap native eligibility guidance. | **Hold** until both configurations can be represented and value established |
| W34-1 WooCommerce historical shipping-zone impact | Historical geography and current zone testing already have adjacent tools. Counterfactual exposure counts remain plausible and local, but direct demand absent in bounded search. | **Hold**; cheap optional reserve only if buyer evidence emerges |

These are decisions on the narrowed hypotheses, not a fresh numerical re-rating of all 116 plans. BigCommerce remains first for an approval-gated zero-spend private pilot proposal, not spending. No new private proposal is authorized for any other opportunity.

## W37-1 — monday.com board retirement: reverse-reference inventory

### What changed

Instead of a generic task dependency graph, a board owner selects a candidate for archive/remove and sees which **other accessible boards and columns refer to it**, even if there are currently no linked item values. The job is pre-change inventory and a checklist, not scheduling, time-critical path, data backup, automation repair or write operations.

Native [Connect Boards help](https://support.monday.com/hc/en-us/articles/360000635139-The-Connect-Boards-Column) explains that archive/delete can remove related connections. The [admin content directory](https://support.monday.com/hc/en-us/articles/4407778410258-Content-directory) provides content/ownership visibility and the [admin section](https://support.monday.com/hc/en-us/articles/115005321509-The-Administration-section-on-monday-com) exposes scheduled cleaning/audit history; neither retrieved description establishes a complete pre-retirement inbound-column map. Adjacent products remain [LinkLens](https://www.mortiseapps.com/linklens-monday/) (per-board item dependency report, vendor indicates listing in review), [Link Explorer report views](https://optimizory.atlassian.net/wiki/spaces/LXPMONDAY/pages/640155697/Report%2BViews) (linked item reports) and [Automation Audit announcement](https://developer-community.monday.com/share-your-app-6/free-read-only-find-automations-pointing-at-deleted-columns-boards-or-people-who-left-5356) (free audit of rules referring to absent objects). Search did not establish an exact product for account-visible reverse-board retirement references; this is a bounded observation, not exclusive IP.

Community [automation-field deletion request](https://community.monday.com/ask-the-com/post/how-to-keep-track-of-which-fields-are-use-in-workflows-and-automations-U6NkbsJWZgwwjm7) shows related pre-change pain, and [admin dashboard visibility complaint](https://community.monday.com/feature-requests/post/admin-level-access-to-all-dashboards-GqPJvH7yALvxWDO) demonstrates real visibility limitations. Neither demonstrates willingness to pay specifically for a retirement report.

### Narrow technical feasibility

- [Boards](https://developer.monday.com/api-reference/reference/boards) and [Columns](https://developer.monday.com/api-reference/reference/columns) let an app enumerate accessible boards and column metadata.
- The [Connect Boards API](https://developer.monday.com/api-reference/reference/connect) documents the root `connection_board_ids(connection_id: ID!)` under `boards:read`. It explicitly returns connected board IDs for a defined connection column, reducing dependence on scanning item text or item-level relationships. Use API version 2026-07 or later with the documented argument name; verify mapping from enumerated column identities to connection ID in an authorized test, not assumed.
- [Mirror settings](https://developer.monday.com/api-reference/reference/mirror) include relation column and linked column configuration, so an inbound connection can be joined to dependent mirror columns when visible. Not all historical or arbitrary app-created configuration is guaranteed accessible.
- [Automation listing docs](https://developer.monday.com/api-reference/docs/list-automations) now describe board-level automation config; [November 2026 scope update](https://developer.monday.com/api-reference/changelog/api-updates-scope-requirements-and-breaking-changes-november-2026) establishes `automations:read`. Legacy automations may be missing; workspace workflows are distinct. V1 excludes automations, dashboard widget internals and workspace workflows, and marks them unchecked. Consider optional scan only after separate evidence and scope approval, because adjacent free Automation Audit is already visible.
- [Authentication docs](https://developer.monday.com/api-reference/docs/authentication) say token access mirrors the caller's UI permission. Never call this an exhaustive account-wide visibility guarantee. Use authorized OAuth scope for a future app (no requests here), only collect board and column IDs/type/settings needed for the report; no item names, notes, updates or sensitive row contents. Page results and disclose inaccessible and unscanned boards.

### Synthetic report (paper example)

Target board A (Archived systems). Three accessible boards scanned.

| Source | Reference to target A | Impact before archive | Confidence |
|---|---|---|---|
| Board B → Connect column C1 | Connection target ID A, even if zero linked items | Configured board-level link removed by archive | Known under native documented behavior |
| Board B → Mirror M1 | Dependent on C1 and target column in A | Mirror depends on the connection; review before archive | Known dependency; exact UI outcome not tested |
| Board C → Connect C2 | Target board D only | No visible reference to A | Within scanned connect columns only |
| Board E, inaccessible | Unknown | May depend on A | Unchecked; cannot claim safe to archive |
| Automations/workflows/dashboards | Not scanned in V1 | Unknown | Unchecked by explicit boundary |

Proposed success metric: every synthetically seeded, accessible direct inbound connection and linked mirror recorded with no false clearance, including zero-item configured connections; the report must explicitly show coverage counts and unknowns. This is a read-only inventory, not a safety certificate.

### Decision

Best secondary reserve: clear native API path, low infrastructure and no need for item contents, with some neighboring demand signals. Before any private workstream, find independent admin/agency evidence of repeated pre-archive inventories or a direct request to identify **incoming connections across boards** (not only item dependencies) and confirm no substantially equivalent free/current app. Technical test of column-to-connection mapping remains undone. Hold private development until BigCommerce Gate A outcome and a separate approval.

## W30-2 — Shopify fulfillment-location retirement: native market-transition risk

### Distinct rework

A location-deactivation yes/no checker is not enough; Shopify already exposes availability eligibility and moves stock/orders through its native workflow. The more valuable proposed job is an explicit before/after inventory and delivery coverage report when a warehouse/location is retired, using current eligible locations per variant and market, not a price or actual checkout promise.

- [Location object](https://shopify.dev/docs/api/admin-graphql/latest/objects/location) exposes fulfill-online status and inventory levels.
- [Inventory-state documentation](https://help.shopify.com/en/manual/inventory-and-locations/fundamentals/inventory-states) explains why committed/on-hand/available are different; use available inventory for a limited inventory-only view. Stock does not guarantee a delivery rate or routing result.
- [Fulfillment-order query](https://shopify.dev/docs/api/admin-graphql/latest/queries/fulfillmentorders) results are filtered by granted fulfillment scopes, and [assigned-location object](https://shopify.dev/docs/api/admin-graphql/latest/objects/fulfillmentorderassignedlocation) is available subject to those scopes; fulfillment-order information is not part of an initial read-only product-level report. Order IDs and identifying fields not needed.
- [Legacy delivery profile location group](https://shopify.dev/docs/api/admin-graphql/latest/objects/DeliveryProfileLocationGroup) and [DeliveryLocationGroup](https://shopify.dev/docs/api/admin-graphql/latest/objects/deliverylocationgroup) provide location groups and zones with shipping access. A [native shipping troubleshooting guide](https://help.shopify.com/en/manual/fulfillment/setup/shipping-rates/troubleshooting) already guides users through stock/rate location conditions.

### New blocking evidence

Shopify's July 1, 2026 [market-driven shipping announcement](https://shopify.dev/changelog/posts/market-driven-shipping-now-available-in-feature-preview) gives a rollout from October 1, 2026 with all merchants targeted for July 1, 2027; dates can shift. The [deprecation notice](https://shopify.dev/changelog/posts/merchant-owned-delivery-profile-apis-are-deprecated-for-market-driven-shipping) explicitly warns legacy merchant-profile reads can return stale snapshots and writes may succeed without affecting live shipping. [DeliveryProfile documentation](https://shopify.dev/docs/api/admin-graphql/latest/objects/deliveryprofile) confirms app-owned profiles continue to apply, and current shop configuration should be read from `Market.delivery.shipping` for transitioned shops.

The [upgrade guide](https://shopify.dev/docs/apps/build/orders-fulfillment/market-driven-shipping/upgrade-your-app) offers two reader paths: Contextual Product Feeds for sales-channel apps (not this admin utility), or Markets API for other apps (`read_markets`, Admin API 2026-07+). Detect `shop.features.marketDrivenShipping`; app-owned and merchant-owned data can combine after the transition, and the legacy branch remains relevant for non-transitioned shops. A purported location-impact report based solely on `deliveryProfiles` is now unsafe. Do not create a sales channel solely to access product feeds or add write permissions.

### Synthetic report (paper example)

| Variant | Available stock before retirement | Proposed remove L1 | Permitted finding |
|---|---|---|---|
| SKU A | L1=6; L2=0 | No visible currently stocked active online location remains | Inventory exposure, not definitive checkout status (oversell/routing/transfers unknown) |
| SKU B | L1=3; L2=4 | L2 remains | Stock remains; shipping eligibility still unchecked |
| SKU C | L1 and L2 stock; old profile would show only L1 serving market CA; shop now uses Markets | Old profile would misleadingly imply lost coverage | Unknown until live Market shipping config + relevant app-owned profiles are read |

### Decision

Hold the shipping-coverage hypothesis until the dual-model read path and current feature flag are validated; a full inventory-only scan must independently show clear value over native inventory views/deactivation workflow. More exact search found [Multi-Location Stock info](https://apps.shopify.com/multilocation) and [Kark](https://apps.shopify.com/location-inventory-info) adjacent to stock-by-location visibility, not confirmed retirement simulation. [Merchant discussion](https://community.shopify.com/t/why-cant-i-deactivate-a-non-default-location-with-no-inventory/263514) establishes deactivation confusion but not willingness to buy a broader before/after simulator. No sandbox, app registration, production connection or spend. Revisit after stronger buyer-specific demand and evidence of both model paths, potentially after rollout stabilizes.

## W34-1 — WooCommerce shipping-zone changes: historical exposure only

### Distinct rework

Instead of another generic shipping scenario testing plugin, show which **historical destination buckets would match different zones or lose a configured enabled core shipping method under a proposed rule change**. This does not replay actual historical checkout prices or assert future conversion/revenue. Use recent historical order count per country/state/postcode bucket against today's and hypothetical configuration. A past order's zone under today's rules is counterfactual, not proof of its historical zone at checkout.

New adjacent substitute: [WPZA Shipping Zone Reports](https://wpza.net/developer-plugins/woocommerce-shipping-zone-reports/) advertises usage and shipping-zone reporting over dates, [Sales Report by Country](https://woocommerce.com/document/sales-report-by-country/) can import historical order countries, and [ZoneProof](https://wordpress.org/plugins/zoneproof/), [WormOps](https://wordpress.org/plugins/wormops-shipping-scenario-tester/) and [ZoneSift](https://wordpress.org/plugins/zonesift-shipping-audit/) already handle current-rule test cases. Exact historical counterfactual was not identified in bounded search, but the combination of existing historical reports and free testers is a serious substitute. [WordPress support shipping issue](https://wordpress.org/support/topic/shipping-cost-double-on-some-orders/) exemplifies shipping misconfiguration, not demand for this distinct product. No independent buyer evidence for the historical counterfactual itself was found.

### Technical boundary

- [WooCommerce setting up shipping zones](https://woocommerce.com/document/setting-up-shipping-zones/) documents ordered first matching zone and normalized postal-code wildcards, ranges and unmatched region; exact normalization matters.
- [WC Shipping Zones reference](https://woocommerce.github.io/code-reference/classes/WC-Shipping-Zones.html) documents current-rule matching against a package plus zone access. It is usable as an oracle in an isolated synthetic test, but a hypothetical alternative requires a pure evaluator/detached rule representation. Do not mutate production zone settings or call third-party live rate carriers.
- [wc_get_orders](https://developer.woocommerce.com/docs/features/orders/wc-get-orders/) and [HPOS guidance](https://developer.woocommerce.com/docs/features/orders/high-performance-order-storage/recipe-book/) document compatible order access. Avoid direct DB/post assumptions; get only shipping country/state/postal code and aggregate locally. Because full postal codes may reveal location, process in the merchant environment, never persist/export raw addresses, names, customer IDs or small address-level buckets; aggregated summary only. For fine postcode rules, calculate locally at needed precision and export aggregated counts; coarse bucket matching must be unknown if it crosses a boundary.
- Report whether a configured core method is enabled, not actual delivery rate/availability--cart value, coupons, weights, extensions, carrier APIs, taxes and custom filters affect checkout. Distinguish no *configured* supported method from actual no shipping. Include skipped/unsupported method categories; no guarantee.

### Synthetic report (paper example)

100 fictional recent orders; current zones from specific to broad: Metro local (40), British Columbia (35), Canada (15), Rest of World (10). Metro has local pickup and fixed flat-rate, BC has fixed flat-rate, Canada has fixed flat-rate, Rest of World has no supported method.

| Proposed independent scenario | Historical destination exposure | Reportable impact |
|---|---:|---|
| Move BC before Metro (both current methods unchanged) | 40 of 100 now match BC instead of Metro | Local pickup no longer configured for those historical destinations; flat-rate remains; no actual rate calculated |
| Disable BC's only configured core method, retain original order | 35 of 100 match unchanged BC zone | Those destinations lose a previously enabled core method; actual checkout availability of extensions is unchecked |
| Unparseable postcode range or custom carrier method | Not calculated | Unknown with affected-bucket count, never assumed fine |

No store/order records were processed, and examples are hand-reasoned only. If revived, a test must compare supported current-zone results to the native matcher on artificial cases (100% exact supported matches), confirm HPOS and legacy compatibility and show zero false certainty for unsupported/postcode ambiguity.

### Decision

Hold: small local utility could be feasible but current free tests plus historical reports reduce the edge significantly, and buyer evidence for a prospective historical exposure report is weak. Only re-open if repeated merchant/agency demand for the exact counterfactual (not ordinary shipping troubleshooting) emerges, and there is a clear value proposition beyond importing a geography report into regression tests. No marketplace submission or product development.

## Handoff

1. Request a decision on the separate [BigCommerce pilot proposal](/projects/notes/revenue-investigation-bigcommerce-price-list-pilot-proposal/), Gate A only ($0).
2. Keep monday.com as the next reserve for public evidence; no private implementation and no spending. Re-evaluate after the first pilot decision.
3. Hold Shopify and WooCommerce until their stated evidence gaps close. Do not return to generic versions of these ideas merely because their original triage score was high.
4. No commercial, production or private execution activity has occurred. Stage 5 remains not started.

## Verification

- Date: 2026-12-22.
- Three reworked workstreams reviewed through public official documents and current indexed substitute/complaint searches. No account-level tests or commercial demand validation.
- All examples synthetic, manually reasoned. Unverified technical completeness has not been represented as a passing test.
- Expenditure: zero.
