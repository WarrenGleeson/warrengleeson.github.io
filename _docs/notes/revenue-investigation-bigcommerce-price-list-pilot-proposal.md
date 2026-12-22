---
title: BigCommerce Price-List Simulator — Private Pilot Proposal
summary: Paused conditional proposal for a separate private BigCommerce pilot; broad portfolio validation takes priority.
section: notes
doc_type: note
status: active
created: 2026-12-22
updated: 2026-12-22
last_verified: 2026-12-22
owner: High Director
order: 375
permalink: /projects/notes/revenue-investigation-bigcommerce-price-list-pilot-proposal/
tags: [revenue-investigation, moneymaker, bigcommerce, validation, stage-5-proposal]
---

# BigCommerce Price-List Simulator — Private Pilot Proposal

## Approval boundary

**Status — PAUSED (2026-12-22):** Owner direction is broader zero-spend commercial research across many ideas before any pilot. The [zero-spend portfolio validation programme](/projects/notes/revenue-investigation-zero-spend-portfolio-validation/) supersedes this proposal's earlier approval request. Neither Gate A nor later gates are authorized. Retained as a historical conditional option for comparative review.

W38-2 is the only opportunity from the [shortlist refresh](/projects/notes/revenue-investigation-shortlist-evidence-refresh/) designated for conditional private-pilot planning. This public note is the sanitized proposal, not a private project or live application. No repo/account/store/app was created; no spending, customer contact, checkout, prototype, credential access or platform interaction has occurred. The research is still public; private execution artifacts are to be kept in a separate private workstream, created only after approval.

**Historical decision request (withdrawn, not awaiting approval):** a bounded, zero-spend private technical sprint (Gate A) only. That approval is not approval to contact customers, create a public listing, pay BigCommerce's review fee, connect real stores, or build a commercial product. Gates B and C require fresh approval.

## Product hypothesis

Target buyer: a BigCommerce Performance-plan B2B or multi-storefront merchant, or agency acting for such a merchant, planning a price-list assignment/fallback change. Current official [price-list help](https://support.bigcommerce.com/s/article/Price-Lists?language=en_US) says price lists require the Performance plan; the [October 12 changelog](https://docs.bigcommerce.com/developer/changelog/2026/10/12) says cascading lists are generally available, but feature GA should not be interpreted as price-list entitlement on every plan.

Their job is to answer: *If I remove, change or reorder this assignment or fallback, which products and buyer segments receive different native prices, and why?* The hypothesis is not a generic pricing dashboard, not repricing, not a product-feed platform, not store analytics and not a checkout guarantee.

- **Input:** current variant catalog, currency, customer-group/list/channel IDs, active flags, assignments, ordered fallback layers, price records; user-selected hypothetical change.
- **Output:** affected groups/channels/SKUs, prior and simulated price, delta, source list/layer/catalog, unsupported/unknown flags, downloadable impact matrix. No identifying customer fields.
- **Commercial hypothesis:** one report per pricing reconfiguration, initially US$29 for the validated deliverable, not a promised subscription. Repeat/agency use must be observed before recurring pricing (US$29/month is a separate unvalidated hypothesis).
- **Competition:** [PricePilot](https://www.bigcommerce.com/apps/pricepilot/) offers adjacent pricing operations at a listed US$19/month and [PriceList Duplicator](https://www.bigcommerce.com/apps/pricelist-duplicator/) copies/merges records. Neither reviewed listing highlights pre-change assignment-impact reporting; targeted follow-up searches did not establish an exact equivalent. Absence in indexed results is not proof of exclusivity. No direct verified demand or willingness to pay.

## New feasibility evidence

BigCommerce documents [batch price calculation](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/pricing/products/get-prices) for a specified channel, currency and customer group. This is a read-only-authorized calculation even though the HTTP method is POST. It is a valuable platform **oracle for current configured prices**; it does not accept a hypothetical configuration, so the commercial differentiator remains predicting an uncommitted assignment/layer change. No endpoint was actually called.

The [list price lists response](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists/get-price-lists) documents the `layers` field, so reading it is not merely assumed from write documentation. The current [cascading rules](https://docs.bigcommerce.com/developer/docs/admin/catalog-and-inventory/pricing/cascading-price-lists) specify ordered active layers, up to five, and compatible inclusive/exclusive tax types. Selected-list missing records ultimately resolve to catalog pricing rather than automatically falling through to a less-specific assignment. [Base assignment precedence](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists) documents group+channel, group-only, group discounts, default channel list and catalog order.

| Read surface | Purpose | Documented scope / caution |
|---|---|---|
| [Price lists](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists/get-price-lists), [assignments](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists/price-lists-assignments/get-list-of-price-list-assignments), [records](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/price-lists/price-lists-records/get-price-list-records) | Active state, ordered layers, variant and currency records, group/channel assignments | Products read-only |
| [Catalog](https://docs.bigcommerce.com/developer/docs/admin/catalog-and-inventory/products-overview) | Variant/SKU and base prices | Products read-only |
| [Customer groups](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/customers/v2/customer-groups/get-customer-groups) | Group identity and discount indicators | Customers read-only; broader scope than needed for PII, never request individual customer objects. For initial test, prefer known synthetic group IDs. |
| [Channels](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/channels/get-channels) | Identify storefront channels | Channel Settings read-only; exclude non-target channels |
| [Get Prices (batch)](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/pricing/products/get-prices) | Verify current native amount/price components by group and channel | Products read-only; no customer ID, order or checkout data. Only permitted calculation POST, not a write. |

All actual scopes and response fields must be confirmed in a developer sandbox. Use decimal currency math; no overwrite, update, create or delete endpoints in the simulator. Compare amounts on the exact same currency and inclusive/exclusive basis, and show provenance separately rather than implying the oracle identifies the price source. Limit V1 to fixed regular variant prices with no modifier, sale, discount, conversion, tax transformation, promotion or bulk/quantity interaction. Unsupported rows remain unknown; they are not zero-price, unaffected or safe.

## Gate A — private technical sprint

**Proposed maximum spend: $0. Proposed timebox: one focused sprint (up to 8 implementation/review hours, owner time target under 45 minutes excluding required account authorization).** No account or environment exists from this investigation. After explicit approval only:

1. Create a separate private repository/workstream for execution and a decision log, without publicizing credentials or proprietary code; use a private secret store only if needed.
2. Check availability of a non-transactional developer sandbox. [BigCommerce sandbox docs](https://docs.bigcommerce.com/developer/docs/overview/sandboxes) describe partner sandboxes; [B2B overview](https://docs.bigcommerce.com/developer/docs/b2b-edition/getting-started/overview) calls the developer sandbox free. Confirm price-list eligibility and access before creating anything requiring fees. If free access is unavailable, stop; do not buy a store plan or sign up for a paid service. [Partner setup](https://docs.bigcommerce.com/developer/docs/integrations/becoming-a-partner) distinguishes building/testing from approved Technology Partner status for submission.
3. In the private project, make a minimal deterministic evaluator over synthetic fixtures. Start with catalog/group/channel IDs, price-list records, active/ordered layers, one currency and one fixed tax basis. Run a paper/fixture matrix before any API access. No live commercial system.
4. With sandbox-only authorization, load artificial products, group IDs and pricing rules. Any configuration changes for the oracle comparison are done only in the isolated non-transactional sandbox with synthetic data under separately scoped test authorization. The evaluator/app remains read-only; use the calculated-price endpoint before and after manual sandbox changes to compare predictions with the platform. No real store credentials or customer information.
5. Generate a sample report with explicit supported/unchecked rows, impact counts and source trace. Inspect the report for obvious incorrect conclusions. Capture oracle responses and test results in the private project; no merchant data.

### Acceptance matrix (predictions, not executed tests)

All monetary figures below are fictional same-currency regular-price inputs. Rows are executable test specifications only. Verify predictions against the actual sandbox calculation; do not announce results until tested.

| Case | Fixture / proposed change | Required predicted result |
|---|---|---|
| A01 | Catalog 100; no matching active assignments | Current = 100 |
| A02 | Channel default list 90; no group-specific list or discount | 90 |
| A03 | Group list 92 and channel default 90 | 92 |
| A04 | Group+channel list 80, group 92, channel 90; remove combined assignment | 80 → 92; +12 / +15% |
| A05 | Group+channel selected list has no record, no layers; less-specific group list 92, catalog 100 | Catalog 100, not group list 92 |
| A06 | Active primary record 80 and active fallback record 75 | 80, primary wins |
| A07 | Active primary missing record; layers inactive 70, active 75, active 77; remove first active layer | 75 → 77; inactive layer skipped; +2 |
| A08 | Active primary missing; sole active fallback 75; remove fallback; catalog 100 | 75 → 100; +25 / +33.33% |
| A09 | No effective assignment/list record and catalog price also unavailable | Unknown, not zero |
| A10 | Group discount conflict, sale, bulk tier, modifier, conversion, custom tax or another unsupported condition | Flag unsupported; no asserted precise delta |
| A11 | List, channel or group data inaccessible, inactive state unclear or incompatible tax modes | Unknown with missing data/reason |
| A12 | Hypothetical changes evaluated in memory | No store writes; identical inputs reproducible; no real customer identifier |

Eligibility: platform matches all supported cases to currency minor-unit precision (100%); zero false claims for unsupported cases; no mutation by evaluator; no undisclosed scope use; layered pricing readable; baseline native price can be reconciled for every reported supported row. A mismatch must fail closed; only one bounded rework is allowed before holding the idea. Estimate coverage for the defined scenarios; do not infer real merchant coverage from synthetic cases.

### Gate A decision

- **PASS**: sandbox available with required pricing features at no charge; documented and actual supported-case prices agree; scope/no-write constraints pass; sample report shows the pre-change benefit without complex integration.
- **REWORK ONCE**: a limited, deterministic rule gap can be isolated and corrected within the timebox.
- **HOLD/KILL**: no free qualifying sandbox, inaccessible layer/assignment data, non-deterministic mismatches, requirement for write scopes/real customer data, or insufficient utility under the supported subset.

A passing feasibility test does not validate paid demand. Stop after producing the private technical report and request Gate B approval.

## Gate B — behavioral validation (separate authorization)

No new paid traffic; no public app submission; no mass outreach. Use a truthful sample report only after delivery capability is verified. Qualify a prospect as a real BigCommerce merchant or responsible implementation agency with active price lists, a contemplated assignment/fallback change in the next 60 days, and a relevant decision-maker/operator. Record channel, eligible unique visitors/prospects, exact test price and outcome. Do not count generic community likes, form opens, unqualified visits, self-purchases or survey intent as paid validation.

Proposed manual-first package: one US$29 report covering one explicitly limited assignment/fallback scenario, using only authorized redacted configuration exports or agreed fixture-like input. Before seeking payment, establish an approved, lawful platform-compatible payment/fulfillment route, actual deliverable, customer data-handling terms, and consent; never accept payment for an unavailable service. If no permitted low-cost route exists, stop. Any outreach, account connection, public page or payment starts only with separate user approval. Private pilot evidence must exclude contact details and customer data from public repository.

Precommitted proposed commercial threshold (derived from earlier Stage 4.75 experiment; not historical result):

- Within 30 days or 75 qualified unique visitors, whichever first, **3 completed paid reports**, at least **2 from inbound/self-serve**; no cold-contact requirement. Measure review minutes per delivered report (target at most 15 minutes routine per report after validation) and refund/accuracy issues.
- 1–2 paid reports: one bounded offer/positioning revision may be proposed; no automatic spend or build.
- 0 paid from 75 eligible: kill original commercial hypothesis. Fewer than 75 after the timebox without 3 paid is an acquisition shortfall, not proof of no demand; hold/rework rather than increasing spend automatically.
- Stop on accuracy, excessive bespoke setup, permission/trust, privacy or support problems even if sales occur.
- Only consider monthly packaging after evidence that the same buyers repeatedly need the report; the initial one-off demand is not recurring revenue validation.

## Gate C — listing and production (separate capital approval)

[Publishing instructions](https://docs.bigcommerce.com/developer/docs/integrations/apps/guide/publishing-apps) now explicitly document a **$99 review/listing fee** charged on submission. Verify the fee currency, tax, additional-review exposure and all service costs before paying. [Marketplace approval requirements](https://docs.bigcommerce.com/developer/docs/integrations/apps/guide/approval-requirements) require production-ready callback URLs, single-click OAuth/minimal scopes, working in-control-panel experience and reachable documentation/legal information. [Draft testing instructions](https://docs.bigcommerce.com/developer/docs/integrations/apps/guide/testing-your-app) require testing install/load/uninstall and mention public HTTPS access even for a locally hosted draft. Do not pay for production hosting or tunnel infrastructure at Gate A; private fixture and non-production sandbox testing comes first.

Proposed budget framework, not permission or a quote:

| Cost | Gate A | Later Gate C only after evidence and approval |
|---|---:|---|
| Private workstream and qualifying free sandbox | $0 | $0 if verified |
| Marketplace review/listing | $0 | $99 documented; confirm currency/tax |
| Hosting, payment setup, incidental costs | $0 | $51 USD equivalent maximum remainder if approved; no paid ads |
| Total actual spending authorization | **$0** | Separate proposed cap **US$150 equivalent, all-in for first 90 days**; cancel/re-request approval if fee/other costs exceed cap |

If the pilot passes, provide a precise cost quote and expected ongoing operating burden rather than assuming the budget is sufficient. [Automated Billing Partner terms](https://partners.bigcommerce.com/English/register_tech.aspx) specify 15% net revenue share plus 3% processing and possible disbursement fees. For illustration only, at $29, 18% deductions alone leave $23.78 before other expenses/fees, refunds/taxes and time; 5 such transactions would exceed a $99 fee in receipts after those deductions, but this is not profit, a forecast or proof of profitability. Do not extrapolate pilot revenue to a reliable subscription business.

## Requested next approval

Approve Gate A, a separate private workstream and **zero-spend synthetic technical validation** only; authorize isolated sandbox setup/access separately if free and necessary. No production, customer contact, public listing, payment, private customer information or fee. If approved, return test results, exact scopes and the complete Gate B proposal before proceeding.

## Verification

- Date: 2026-12-22; desk evidence and proposed test expectations, not executed.
- New platform evidence: current pricing oracle, list layer read schema, no-spend sandbox possibility, required listing fee and production-review requirements.
- Unresolved: actual free sandbox price-list entitlement, oracle agreement, permission breadth, market demand and repeat usage, support/economics.
- Stage 5 remains not started; expenditure 0.
