---
title: Revenue Investigation — Shortlist Evidence Refresh
summary: Current competitor, demand-signal, distribution and feasibility review of ten Stage 4 portfolio workstreams; one conditional lead for private pilot planning.
section: notes
doc_type: note
status: active
created: 2026-12-22
updated: 2026-12-22
last_verified: 2026-12-22
owner: High Director
order: 374
permalink: /projects/notes/revenue-investigation-shortlist-evidence-refresh/
tags: [revenue-investigation, moneymaker, research, validation, stage-4]
---

# Revenue Investigation — Shortlist Evidence Refresh

## Scope and evidence standard

This is the follow-on to [Stage 4 Portfolio Triage](/projects/notes/revenue-investigation-stage-4-portfolio-triage/). On 2026-12-22, exact and adjacent product searches, platform/native documentation, marketplace pages and publicly observable complaints or substitute-product evidence were checked across all ten shortlisted concepts. This is **desk research only**. No product, account, private repository, service, paid data, ad, outreach, marketplace submission or payment was created/initiated. Expenditure: zero. Stage 5 remains unstarted.

This pass tests whether the previously proposed differentiation survives current substitutes. It does not measure search volume, addressable market, conversion, revenue, churn or actual willingness to pay. Vendor claims are not independently performance-tested; marketplace/usage figures are point-in-time snapshots, and competitor listings with no verifiable usage are not treated as demand proof. No authenticated platform or real merchant data was accessed. Failure to find an exact competitor is not proof that one does not exist.

## Decision table

Scores use the same judgment rubric as the previous register: D/W/A/F/O/M (buyer pain, wedge, acquisition, feasibility, operational ease, monetization), 1–5 each; weighted total = 4D + 4W + 4A + 3F + 3O + 2M. This updates only the ten reviewed plans; it does not re-rank the other 106 on stale evidence. The lowest score differences are immaterial. Decision reflects negative evidence and gate conditions, not just numerical rank.

| ID | Concept | Before | D/W/A/F/O/M | Revised | Decision |
|---|---|---:|---|---:|---|
| W38-2 | BigCommerce price-list assignment simulator | 88 | 3/4/4/4/3/3 | 71 | **Advance to private-pilot proposal (conditional)**; no spending or build authorization |
| W30-2 | Shopify location/fulfillment retirement | 86 | 4/3/4/3/3/3 | 68 | **Rework**: actual before/after coverage and migration impact, not eligibility checker |
| W37-1 | monday.com board retirement preflight | 86 | 4/3/4/3/3/3 | 68 | **Rework**: account-wide reverse board references; do not compete on generic task dependency map |
| W05-2 | Canada Market Entry Snapshot | 82 | 3/2/3/5/4/3 | 65 | **Hold**; refined report still cheap to test but free substitutes now strong |
| W32-1 | GitHub repository rename/transfer dependency check | 87 | 4/2/3/4/4/2 | 64 | **Hold original**; free graph/CLI and monetization hurdle |
| W39-1 | Notion vendor price-increase decision pack | 82 | 3/2/3/5/5/1 | 64 | **Hold original**; crowded free/cheap template substitutes |
| W31-1 | Figma variable retirement preflight | 91 | 4/1/4/4/4/1 | 62 | **Drop as standalone**; free tools substantially cover the core |
| W34-1 | WooCommerce shipping-zone simulator | 88 | 4/2/4/3/3/2 | 62 | **Rework only** around historical counterfactual impact; generic tests are crowded |
| W23-2 | Wholesale case-pack/UOM audit | 82 | 4/2/2/4/3/2 | 57 | **Hold original**; direct bundled competitor and weak inbound evidence |
| W29-1 | Jira project retirement preflight | 86 | 4/1/4/3/3/1 | 56 | **Drop original**; existing impact-analysis product substantially overlaps |

The first decision is a recommendation to prepare an approval-gated private pilot proposal, not to create it, pay for it or proceed with development today. Three reworks need additional public evidence before a private proposal. Hold and drop entries remain recorded instead of being silently deleted.

## W31-1 — Figma variable retirement / rename preflight

**Competition and demand:** Figma community [consolidation request](https://forum.figma.com/ask-the-community-7/consolidate-variables-451) and [unused variable request](https://forum.figma.com/suggest-a-feature-11/purge-unused-components-variants-variables-26463) establish the workflow pain; both reference existing plugins. [Variable Master](https://figmaplugins.co/guides/figma-delete-unused-variables/) advertises whole-file unused-variable checks. [Variable, Style & Effect Finder](https://github.com/SilvT/figma-searcher-plugin/blob/main/README-publishing.md) is MIT-licensed and describes a current/all-pages variable/component finder with exports and an impact-analysis use case. [Atomize](https://chromewebstore.google.com/detail/atomize-%E2%80%94-design-system-a/onmdheeebcgghpcnmhegbklfidialcba) advertises free unused-variable cleanup, variable-reference replacement, visual rename diffs and token auditing. Exact cross-file completeness isn't proven for those tools but wasn't included in the proposed V1 either.

**Feasibility/economics:** Figma exposes [node variable bindings](https://developers.figma.com/docs/plugins/api/properties/nodes-boundvariables/) including aliases and component properties. [Creator selling documentation](https://help.figma.com/hc/en-us/articles/12067637274519-About-selling-Community-resources) includes Canada in supported payout countries. This is feasible at current-file scope, but feasibility does not create a paid reason to switch.

**Decision:** Drop original standalone file-local retirement report. If in future a substantially different, cross-library or alias-chain-specific job is discovered, investigate separately rather than copying an existing free finder. No pilot.

## W34-1 — WooCommerce shipping-zone change impact simulator

**Competition and demand:** [ZoneProof](https://wordpress.org/plugins/zoneproof/) offers saved destination comparisons, methods/cost estimates, CSV and regression checks; [WormOps](https://wordpress.org/plugins/wormops-shipping-scenario-tester/) offers free saved cart/destination scenarios with batch pass/fail checking and a paid export/report edition; [ZoneSift](https://wordpress.org/plugins/zonesift-shipping-audit/) provides free-form multi-destination configuration audits; [AP Shipping Rules Tester](https://wordpress.org/plugins/ap-shipping-rules-tester-for-woocommerce/) inspects rates read-only; [Checkout Simulator](https://en-gb.wordpress.org/plugins/checkout-simulator-for-woocommerce/) also covers cart, shipping, coupons and payment context. These listings signal active developer attention to the problem, not proven buyer volumes.

**Native and technical:** WooCommerce's [shipping settings](https://woocommerce.com/document/configuring-woocommerce-settings/) and [troubleshooting docs](https://woocommerce.com/document/troubleshooting-core-shipping/) include debug zone matching. The [zone ordering documentation](https://woocommerce.com/document/setting-up-shipping-zones/) explains first-match rules and warns about overlapping hierarchy. Core zone matching is amenable to read-only simulation; dynamic rate APIs, plugin hooks, coupons and third-party fulfillment make actual checkout prices potentially unreliable.

**Decision:** Rework only: contrast current and proposed zone rules against aggregate historical destination buckets to report the proportion/count that would change zone, lose an available supported method, or fall into a fallback zone. Local/on-site processing; do not need names, street addresses or customer export. Exclude dynamic rates, do not call it a checkout guarantee. No exact historical counterfactual tool was identified in the bounded search, but free regression tools are a formidable substitute. Next gate: find real merchant/agency demand specifically for the historical exposure report and show a differentiated sample on synthetic aggregates. Drop if this is simply a minor feature of free testers.

## W38-2 — BigCommerce price-list assignment change simulator

**Competition and demand:** [PricePilot](https://www.bigcommerce.com/apps/pricepilot/) is a listed adjacent paid tool advertised at US$19/month, with bulk pricing changes, scheduling, history and undo. [PriceList Duplicator](https://www.bigcommerce.com/apps/pricelist-duplicator/) clones/merges price records. Neither retrieved listing advertises a pre-change customer-group/channel assignment impact matrix; this is a possible gap, not proof of exclusivity. A [consultant support article](https://www.projectthunder.com/kb/bigcommerce/bigcommerce-a-customer-sees-the-wrong-contract-or-group-price.html) addresses incorrect effective contract/group prices; it is indirect pain evidence, not independently verified demand. The app marketplace listing verifies a nearby monetization channel, not uptake of this concept.

**Feasibility:** Official [price list rules](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists) specify group/channel precedence and catalog fallback, [cascading price lists](https://docs.bigcommerce.com/developer/docs/admin/catalog-and-inventory/pricing/cascading-price-lists) add up to five ordered fallback layers, and [price list records](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists/price-lists-records/get-price-list-records), [price lists](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists/get-price-lists) and [assignments](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists/price-lists-assignments/get-list-of-price-list-assignments) document products read-only scope. [Product Prices](https://support.bigcommerce.com/s/article/Product-Prices?language=en_US) describes plan eligibility and the interactions of group discounts and bulk pricing; price lists are associated with the Performance plan in the current help page, limiting target population. [Catalog overview](https://docs.bigcommerce.com/developer/docs/admin/catalog-and-inventory/products-overview) and [List Customer Groups](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/customers/v2/customer-groups/get-customer-groups) establish related data surfaces, but exact scope combinations and accessible layer settings have not been tested in a tenant.

**Bounded synthetic example (paper calculation, not a working prototype):**

| Variant/currency | Current rule and price | Proposed assignment change | Predicted native price | Difference |
|---|---|---|---:|---:|
| Example A, USD | Channel+group price list = $80; group-only list = $90; catalog = $100 | Remove combined assignment; group-only list remains active | $90 | +$10 (+12.5%) |
| Example B, USD | Primary assigned list has no record; enabled fallback list = $75; catalog = $100 | Remove sole fallback, all else unchanged | $100 | +$25 (+33.3%) |

Both assume a simple fixed variant price, one currency, no custom storefront overrides, no conflicting discounts, no modifiers and no bulk or tax interaction. Model the documented precedence explicitly instead of estimating checkout totals. Flag every unsupported rule as unchecked/unknown. The proposed report is a before/after matrix by selected customer group, storefront and SKU, plus price-source explanation, missing/fallback records, affected SKU counts and export; it must not activate/edit assignments or write to store data.

**Distribution and commercial constraints:** [Unified Billing](https://docs.bigcommerce.com/developer/docs/integrations/apps/unified-billing/overview) supports app charges through merchant invoices, and [Marketplace approval requirements](https://docs.bigcommerce.com/developer/docs/integrations/apps/guide/approval-requirements) apply. [Partner automated-billing terms](https://partners.bigcommerce.com/English/register_tech.aspx) specify 15% of net revenue plus 3% processing and method-dependent disbursement fees; do not model 15% as the whole deduction. At a purely illustrative US$29 monthly charge, 15%+3% alone would leave US$23.78 before any other fees/operating expenses, not a revenue forecast. Confirm real pricing economics and eligibility before a paid listing.

**Decision:** Advance to a **private pilot proposal only**. Narrow buyer: multi-storefront/B2B merchant or implementing agency with active price lists and a contemplated assignment change; narrow promise: inspect effective native price changes without touching live assignments. Remaining unknowns: proportion of eligible merchants, search volume, exact API visibility and permission comfort, prevalence of custom pricing, and actual willingness to pay. Do not build based on the absence of readily found exact competitors.

Proposed next gate, to be approved separately: a small read-only feasibility test on synthetic/development fixtures and a buyer-facing sample report; no write scopes or order/customer PII. Validate combinations including group-only, channel-only, both, fallback layers, missing prices, discounts/tiers and unsupported custom rules. A proposed commercial behavioral test, only after approval and a usable deliverable exists, tracks qualified prospects and actual completed paid pilot purchases (not survey intent or generic installs); suggest the earlier 3 purchases within 75 qualified visitors, at least 2 inbound, as an initial decision rule, revisable before testing. Zero sales after 75 eligible visits kills/reworks; no paid traffic or account creation is implied. Determine a strict time and money cap in the private proposal before any action.

## W32-1 — GitHub repository rename / transfer dependency preflight

**Competition and demand:** GitHub's [renaming documentation](https://docs.github.com/en/enterprise-cloud@latest/repositories/creating-and-managing-repositories/renaming-a-repository) explains important exceptions to its normal redirects, notably Actions references to renamed action repositories and project-site URLs. The [repository transfer documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository) covers migration constraints. But [gh-repo-map](https://github.com/mona-actions/gh-repo-map/blob/main/README.md) is a publicly available alpha GitHub CLI extension mapping cross-repository package, Actions, submodule, IaC and build dependencies with blast-radius/migration reporting. [vcopy](https://github.com/jpmicrosoft/vcopy) covers repeatable verified copy/migration adjacent to the job. Search/read access is plausible, but inaccessible external repos, private consumers and dynamic strings cannot be reliably enumerated.

**Economics:** [Marketplace requirements](https://docs.github.com/en/apps/github-marketplace/creating-apps-for-github-marketplace/requirements-for-listing-an-app) state paid apps must meet publisher requirements and GitHub Apps should have at least 100 installations. A free graph/script competitor and native redirects reduce the initial paid wedge.

**Decision:** Hold original. Only reconsider with buyer evidence of repeated agency/enterprise migration projects needing narrowly scoped, actionable rename findings beyond existing graph output. No broad repo content install or commercial app now.

## W29-1 — Jira project archive/delete dependency preflight

**Competition and demand:** [Impact Analysis for Jira](https://marketplace.atlassian.com/apps/4251492671/impact-analysis-for-jira) directly targets pre-change impact analysis across configuration objects, including project impact, filters, boards, automations and reports; it displayed 49 installs and eight ratings during the source inspection. [Vendor feature detail](https://www.stable-point.io/product) advertises read-only Forge-native processing and exports, free for small teams. [Sapper Project Cleaner](https://marketplace.atlassian.com/apps/3862368906/sapper-project-cleaner) specifically handles inactive project/archive operations. Competitor claims are broad and actual complete dependency coverage has not been independently tested; the exact project-picking behavior was not tested. Nonetheless, the proposed value is materially overlapped.

**Decision:** Drop original standalone Jira configuration impact tool rather than enter against a direct Forge-native competitor. Demand appears real, but a new product must solve an independently identified uncovered workflow. No private work.

## W30-2 — Shopify location / fulfillment-service retirement preflight

**Competition and buyer pain:** Shopify's [location setup instructions](https://help.shopify.com/en/manual/inventory-and-locations/locations/setup) and [custom fulfillment documentation](https://help.shopify.com/en/manual/fulfillment/fulfilling-orders/custom-fulfillment) already guide deactivation/deletion/stock and order inheritance. An actual [merchant community thread](https://community.shopify.com/t/why-cant-i-deactivate-a-non-default-location-with-no-inventory/263514) describes a failed deactivation with no inventory; support advises reviewing open orders. [Locations Plus](https://apps.shopify.com/locations-plus) was an adjacent multi-location toolbox but its live listing said it was unavailable; do not count it as a currently available competitor. No exact comprehensive retirement-impact app appeared in the bounded search.

**Technical:** The [location query](https://shopify.dev/docs/api/admin-graphql/latest/queries/location) explicitly exposes deactivatable/active-inventory/shipping status, overlapping the original basic checker. [Location deactivation documentation](https://shopify.dev/docs/api/admin-graphql/2026-07/mutations/locationDeactivate) already supports moving inventory, pending orders and transfers, and details blockers; do not invoke the mutation in validation. [Fulfillment orders](https://shopify.dev/docs/api/admin-graphql/latest/queries/fulfillmentorders) are filtered by granted scope. [Delivery profiles](https://shopify.dev/docs/api/admin-graphql/latest/queries/deliveryProfiles) expose shipping grouping and location-related configuration. Third-party routing and inaccessible fulfillment orders remain insufficiently proven. Avoid all customer-identifying fields and verify [protected customer-data requirements](https://shopify.dev/docs/apps/launch/protected-customer-data).

**Economics:** [Current Shopify revenue-share docs](https://shopify.dev/docs/apps/launch/distribution/revenue-share) show US$19 one-time App Store registration per Partner account, 2.9% processing and, subject to eligibility, zero revenue share on the first US$1M lifetime gross app revenue earned from 2025, 15% above. No registration or payment authorized.

**Decision:** Rework: *inventory and fulfillment network before/after impact report*, specifically last eligible fulfillment location per SKU, shipping-zone coverage changes and unresolved order/location dependencies--not a yes/no deactivation status. Next public gate: map visibility for test cases in documentation, confirm incremental value over existing deactivation transfer preview and identify more buyers with multi-location migration pain. Stop if meaningful calculations require broader protected data or write access.

## W37-1 — monday.com board archive/delete dependency preflight

**Competition and demand:** Official [board guide](https://support.monday.com/hc/en-us/articles/115005317249-The-basics-of-a-board) confirms board archive/delete can remove connected-board relationships. [LinkLens Dependency Map](https://www.mortiseapps.com/linklens-monday/) advertises cross-board item links, read-only graphing and dependency reports, and describes its marketplace listing as in review; not a proven listed/full account retirement solution. A developer's [Automation Audit announcement](https://developer-community.monday.com/share-your-app-6/free-read-only-find-automations-pointing-at-deleted-columns-boards-or-people-who-left-5356) describes a free read-only audit for automation rules referring to missing boards/columns/people. A [community user request](https://community.monday.com/ask-the-com/post/how-to-keep-track-of-which-fields-are-use-in-workflows-and-automations-U6NkbsJWZgwwjm7) specifically asks how to avoid deleting fields referenced by automations/workflows. This is a relevant demand signal, albeit not evidence of buying a board retirement tool.

**Technical/economics:** Official [Connect Boards API](https://developer.monday.com/api-reference/reference/connect) documents board-read scope and linkage reads; [Mirror API](https://developer.monday.com/api-reference/reference/mirror) exposes mirror configurations; [board column API](https://developer.monday.com/api-reference/reference/columns) is another source. Coverage of all account-wide automation/dashboard/app-owned connections is not established. [Marketplace submission](https://developer.monday.com/apps/docs/submit-your-app) and [billing terms](https://developer.monday.com/apps/docs/subscriptions-payments-and-billing) require review/monetization; docs specify 15% revenue share after US$200k lifetime revenue. Do not confuse revenue share with all possible payout costs.

**Decision:** Rework around selecting a board and finding all *inbound* connected/mirror references to it before retirement across the accessible account. Explicitly list incomplete automation or dashboard coverage; no mutations. Next gate: verify board-level reverse scans and current workflow API/permissions, compare with LinkLens and Automation Audit. Drop if a complete enough account-wide report cannot be produced or the alternatives already provide the same pre-change inventory.

## W05-2 — Canada Market Entry Snapshot

**Competition:** [ISED Canadian Importers Database](https://www.ised-isde.canada.ca/site/ised/en/research-and-business-intelligence/canadian-importers-database) supplies free product/city/origin lists; [2024 open dataset](https://open.canada.ca/data/en/dataset/e5eae1d4-687c-4db2-9273-a8d2d711144c) is published in spreadsheet resources; the [FAQ](https://ised-isde.canada.ca/site/ised/en/canadian-importers-database/frequently-asked-questions) defines coverage as major importers collectively accounting for up to 80% of imports, not all buyers. [Trade Data Online](https://www.ised-isde.canada.ca/site/ised/en/canadian-importers-database/trade-data-online) provides free customized trade statistics. [TariffPlus directory](https://tariffplus.com/importers/ca) reorganizes the ISED dataset by HS code/origin/city; [HSCode.ca methodology](https://hscode.ca/en/about/) and a [sample product page](https://hscode.ca/en/hs/61091000/) combine importer names, tariff and regulatory context (China-focused); [TFO Canada](https://tfocanada.ca/faq/how-do-i-find-buyers-in-canada/) offers buyer-finding guidance. [Volza](https://www.volza.com/features/trade-intelligence-platform/) offers broader trade intelligence. These are stronger alternatives than an importer directory and generic analysis.

**Feasibility/demand:** Public data means a manual, source-dated report remains cheap to produce, but free alternatives make willingness to pay for cleaned exports and interpretation an open question. No purchases, qualified visits or actual customer evidence observed. Product-year and origin/city-year differences must be explicit; no proprietary data, contact claims, current shipment data or customs advice.

**Decision:** Hold refined report as a manual-first reserve, not the previous automatic leader. Reconsider only if source-dated, country-neutral trends/concentration plus spreadsheet output and a specific time-saving deliverable materially outperform the free examples. Preserve the existing Stage 4.75 CA$29, 3/75 qualified, 2 inbound threshold as an unexecuted proposal; no ads, reports for actual buyers, payment or private project has been initiated.

## W23-2 — Wholesale case-pack / UOM consistency audit

**Competition/demand:** [Weeva Stock Data Audit](https://www.weeva.ai/stock-data-audit) explicitly advertises mismatched UOM, inconsistent pack sizes and missing prices, continuously compared to order/master data and tied to an ERP API. It is bundled with broader order/inventory products and sells via demo. This is a close functional competitor. The [GS1 package measurement standard](https://ref.gs1.org/standards/ppm/) and [GS1 US data-quality framework](https://www.gs1us.org/content/dam/gs1us/documents/tools-resources/services/data-quality/GS1-US-National-Data-Quality-Framework.pdf) demonstrate the underlying data-quality job, not buyer willingness to pay a standalone checker.

**Feasibility:** A no-account CSV audit for simple each/inner/case hierarchies is feasible using deterministic factor/ID rules and marked unknowns. A useful broad audit needs customer-specific mapping, reliable records across catalog/order/invoice and handling multiple GTINs/UOMs. No verified evidence of a high-intent self-serve acquisition path for that standalone wedge surfaced in this pass.

**Decision:** Hold original. Only rework if a sharply bounded cross-file CSV audit for small wholesalers can differentiate from the bundled ERP solution, with real buyer pain around a one-off audit and no bespoke integration. No pilot.

## W39-1 — Notion vendor price-increase decision pack

**Competition:** [Vendor Contract & Renewal Manager](https://www.notion.com/templates/vendor-contract-renewal-manager) is indexed with negotiation actions, renewal decisions and history; [Vendor & Contract Register](https://www.notion.com/templates/vendor-contract-register) advertises cost/deadline/decision calculations; [CFO Vendor & Contract Tracker](https://www.notion.com/en-US/templates/cfo-vendor-contract-tracker) is indexed as free. [Procurement OS](https://www.notion.com/en-US/templates/procurement-os) is a broader comparator. Some dynamic Marketplace details could not be retrieved on direct opens, so no unverified current competitor prices, ratings or sales are asserted. The available indexed descriptions nevertheless show commoditized vendor and contract decisions.

**Feasibility/economics:** A local template is easy to prepare, but no buyer evidence for the narrow price-increase pack was verified. [Notion seller docs](https://www.notion.com/help/selling-on-marketplace) state 8% + US$0.40 per transaction and 1% FX fee for non-US creators, with approval and payments setup requirements.

**Decision:** Hold the original template. A standalone price-increase response/alternative economics calculator might differentiate, but discoverability and willingness to pay remain weak versus free registries; don't create a generic vendor management template or submit one.

## Next actions

1. Prepare a separate approval-gated private pilot **proposal** for W38-2. Keep actual private execution artifacts, credentials, merchant data, accounts and costs out of the public repository.
2. Run targeted public document-only rework checks for W30-2, W37-1 and W34-1 before considering alternative private proposals. Revisit the Canada report only if a concrete sample shows a material advantage over the free substitutes.
3. Do not resurrect hold/drop entries without new, independently recorded differentiation/demand evidence. The unrevised 106 plans and pending Wave 40 are not fresh alternatives simply because their prior scores look higher.
4. No spending, customer interaction, prototype, deployment, marketplace submission or operational integration without explicit separate approval.

## Verification record

- Date: 2026-12-22.
- Prior source: ten shortlisted workstreams in portfolio triage PR #75.
- Evidence: public indexed search and linked direct documents/marketplace listings; limited by indexing and dynamic pages.
- 10/10 reviewed, scores revised; 1 conditional private-pilot-planning lead, 3 rework, 4 hold and 2 drop.
- Stage 5: not started. Expenditure: zero.
