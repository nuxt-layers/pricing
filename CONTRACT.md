# Pricing public contract

| Item | Declaration |
|---|---|
| Package | `@nuxt-layers/pricing` |
| Compatibility | 1; target package version `1.0.0-target` |
| Classification | Domain capability service; framework-independent core, optional Nuxt presentation |
| Status | Proposed target contract. Repository has no implementation, package manifest, release or acceptance evidence. |
| Authority | [Pricing conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/pricing/capability-record.md); governing architecture in [RESOURCES.md](RESOURCES.md). |

The contract is self-contained for Pricing-owned operations. Sections 1–7 state the approved operating guarantees and acceptance conditions; §§8–10 specify the target interfaces, transport and dependencies. Existing published facets at the end are preserved for compatibility. Owner-side candidate projections and their precise review revisions are identified in §9; they are target requirements, not implemented provider exports. The exact target interface refinements in this PR are proposed for owner acceptance, not a change to the approved business rules.

## 1. Purpose and ownership

Without one price authority, shops, baskets, bookings, subscriptions and billing each calculate differently, lose the reason for a past price and oversell limited offers. Pricing gives all of them one deterministic, explainable answer that can be reconstructed later, natively and without an external pricing engine.

| User | Outcome |
|---|---|
| Seller: an individual, a team or an organisation | Maintain list, member, trade and contract prices, fees and offers; publish safely on a date; quote accurately |
| Approver | Review exact changes and their effect before prices reach anyone |
| Buyer or visitor, usually through a consuming application | See a clear total, what it includes, how long it holds and whether an offer applies |
| Consuming service | Obtain prices, firm quotes, limited-offer holds and rating evidence through one contract |
| Operator | Find stale sources, stuck reservations and failed work without reading commercial data they have no right to |

The headless service is mandatory and useful alone: one seller, one price book and a direct call are enough to publish and calculate a price. Presentation, promotions, tax schedules, restricted audiences, external tariff sources and events are used only when selected (PRI-06).

| ID | Requirement |
|---|---|
| PRI-01 | Pricing is the independent Domain authority for commercial price decisions. No consumer recalculates them from private rule data |
| PRI-02 | Native calculation is deterministic, exact and tied to immutable revisions |
| PRI-03 | Pricing owns its promotion budgets. Membership owns membership benefit and quota facts |
| PRI-04 | Quotes are indicative or conditionally firm. Order owns acceptance and commitment |
| PRI-05 | A qualified external tariff source may be authoritative for an explicitly selected scope, with reconciliation |
| PRI-06 | A headless core with optional presentation in the host |
| PRI-07 | Public commands, queries and events, with reconstructible history |

| Responsibility outside the artefact | Owner |
|---|---|
| Item identity, variants, units, bundles and saleability | Product |
| Stock, capacity, time slots and availability | Inventory, Booking and other capacity owners |
| Membership eligibility and quotas; recurring agreements, entitlements and price-change notice or consent | Membership; Subscription |
| Basket contents, checkout attempts, listings, commission | Shopping Basket, Checkout, Marketplace |
| Acceptance of an offer and the commercial commitment | Order |
| Period charges and proration; invoices; payments and refunds; ledgers and revenue | Billing; Invoice; Payment Gateway; Accounting |
| Which delivery options exist and carrier rates | Logistics or the fulfilment owner; Pricing prices its own delivery tariffs and carries attributed external amounts |
| Legal interpretation of tax, consumer-pricing and promotion rules | Legal Compliance and qualified advisers |
| Publishing exchange rates | A qualified external source through Integrations |
| Identity, sessions, roles and access decisions; approval routing | IAM suite; Workflow |
| Evidence custody, logs, metrics, reports, message transport, shared discovery | Audit, Logging, Observability, Reporting, Message Queue, Search |
| Storefront pages, advertising and the display of legally required wording | Shop, Marketplace or host |

Pricing does not provide cost or margin management, auctions or negotiation, loyalty points, stored value or gift cards, buyer-chosen (pay-what-you-want) amounts, or algorithmic prices personalised from behaviour or profile data.

All price rules, arithmetic, budgets, history and their storage are private to Pricing. Consumers use only the public contract. Caller claims about eligibility, tax, exchange rates and completed purchases are untrusted unless they come from a source authorised under §2.5.

## 2. Functional design and lifecycle

### 2.1 Scope, visibility and sharing

Every commercial record belongs to exactly one installation, tenant and owning group. An individual seller uses their personal group; an organisation uses its own group. The host or trusted caller selects the scope and IAM verifies it. A supplied identifier is never proof of authority.

| Context | Rule |
|---|---|
| Public | Only the effective public fields of a published book with the `public` audience may be read without sign-in |
| Personal | A buyer may read quotes bound to their own verified identity. A person selling uses their personal group under the same rules as any seller |
| Organisation or group | Records are visible only with a permission in that exact group. Parent, child and sibling groups inherit nothing |
| Tenant | Records never cross tenants. A buyer from another tenant is served only through the seller's authorised consumer and receives only their own result |
| Platform | Installation safety limits and reference data shipped with the release (currencies, units, message keys) are shared and read-only. The operator's own offers are ordinary price books of a designated group. Installation administration grants no access to tenant prices |

**Sharing (PRI-18).** An owner may share a price book with named groups in the same tenant for `use` (calculate and quote) or `view` (also read entries). A share is revocable, may expire and grants no permission by itself: the recipient's actor still needs the relevant permission in the recipient group. A quote issued through a share belongs to the issuing group and records the source book's owner. Seller identity, promotion budgets and price-book control remain the owner's; the owner sees aggregate use, not the recipient's buyers. Shares cannot be passed on. Revocation stops new use and leaves issued quotes intact.

### 2.2 Price books and rates (PRI-08)

A **price book** belongs to one seller and has a fixed currency and audience. Each of its revisions also states the tax basis (`inclusive`, `exclusive` or `not-chargeable`) and tax method, optional markets and channels, a selection priority and rounding rules, so none of these changes without approval. The audiences are:

| Audience | Applies when |
|---|---|
| public | To anyone, including unauthenticated visitors |
| general | To any authorised consumer of the seller's scope |
| restricted | A trusted source attests a named eligibility kind, such as membership or trade status |
| agreement | A named buyer and agreement reference match |

Entries price an **offer**: a source-owned reference such as a Product item or variant, a bookable offering, a plan, a fee, a delivery service or a seller's own code, with its unit. An optional seller offer key separates different offers of the same item. A Product reference is checked through Product when that mode is selected; other references are recorded as supplied. Pricing never infers identity or availability from a reference.

Each entry has one charge model:

| Model | Amount for quantity q |
|---|---|
| flat | One fixed amount, whatever q is |
| per-unit | q × unit rate |
| package | Number of packages, rounded up, × package amount |
| volume | q × the rate of the single tier containing q |
| graduated | Sum over tiers of the quantity falling in each tier × its rate, with optional flat tier amounts |
| stairstep | The flat amount of the tier containing q |

Tiers start at zero, are contiguous and use lower-inclusive, upper-exclusive bounds; only the last may be open. A zero-rate tier expresses an included quantity. A quantity outside the tiers is refused.

An entry may add a minimum or maximum amount, a price floor, a one-off set-up fee, and a billing basis: `one-off`, `recurring` (interval and count) or `usage` (unit of measure). Recurring entries may define up to four introductory phases, each with a length in intervals and its own amount, followed by the standard amount. Conditions are limited to quantity range, market, channel and weekly time windows or date ranges in a named IANA time zone, evaluated against the requested service time. Overlapping conditions for the same offer and unit must have different priorities. There are no free-form expressions or scripts.

A free offer is an explicit zero entry. A missing price is never zero.

### 2.3 Publication lifecycle (PRI-09)

Price books, tax schedules and promotions are changed only through revisions.

| From | Action and conditions | To |
|---|---|---|
| — | Create or copy a revision | draft |
| draft | Edit with the expected revision number; discard | draft; discarded |
| draft | Submit; the whole revision validates | submitted |
| submitted | Approve, or reject with a reason, by an authorised actor | approved; rejected |
| submitted, approved | Return to editing, which voids approval | draft |
| approved | Publish from a stated instant | published |

Where independent approval is required (§5.1), the approver is neither the submitter nor any editor of that revision. A configured external procedure may be required; its completion never publishes by itself.

Publication adds an entry to the book's timeline: from this instant, use this revision. The effective revision at time T is the publication with the latest start at or before T. Two publications cannot share a start. Published revisions never change. A future publication may be cancelled. **Stop pricing** publishes an explicit gap from a chosen instant; it never silently restores an older price. Scheduled changes take effect by time alone, without a job.

A start earlier than now is a **correction**: it needs the separate backdating permission, a reason, elevated assurance and independent approval in every case. Pricing reports the quotes and decisions already issued for the affected period and publishes an event. It never alters them, nor any order, charge or ledger entry.

A book is `active`, `suspended` (no new calculation or quote from it) or `archived` (terminal, history retained). A book with published history is never deleted.

### 2.4 Price selection and calculation (PRI-02, PRI-10)

One calculation has one seller scope, one currency and up to 200 lines.

1. Establish context: one seller reference, currency, market, channel, buyer, evidence, the pricing instant and each line's service time. The instant is Clock's current time unless an authorised request names another. Only indicative results may name a future instant, within the configured horizon; only authorised services and price-book viewers may name a past one.
2. For each line, select one entry from matching active books of that seller, owned by the calling group or shared with it. At equal priority an owned book beats a shared one. A matching agreement book wins. Otherwise the highest-priority matching book among public, general and eligible restricted books wins. A restricted book never charges more than the matching general price unless it says so. Publication refuses two books of equal priority that could both match the same context and offer. No match is `no-price`; remaining ambiguity is `price-ambiguous`.
3. Calculate the base charge from the charge model.
4. Apply adjustments in fixed phases: contract, then eligibility benefit, then promotion. Within a phase, apply by ascending priority, then identifier. Document-level discounts are allocated across eligible lines in proportion to their amounts. Percentages apply to the running amount. In each stacking group only the rule best for the buyer applies; an `exclusive` rule suppresses all other promotions on its lines.
5. Apply price floors and line minimum or maximum amounts.
6. Add fees, surcharges and delivery amounts as separate components.
7. Determine tax (§2.5), then round.

For public queries the host, not the visitor, resolves the seller's tenant and group. Buyer identity for agreement prices comes from verified context or an authorised consumer. Offers in a calculation or indicative quote apply without a hold and are marked subject to availability.

An authorised service may pin a published revision, so that an agreement keeps its accepted rates. A withdrawn or superseded revision remains calculable when pinned; the result says so and Pricing does not judge whether the agreement still permits it.

**Arithmetic.** Use exact decimals, never binary floating point. Quantities have up to 18 significant digits and six decimal places and must be whole for indivisible units. Unit rates allow twelve decimal places; money amounts at most 18 significant digits. Each book states its rounding mode (`half-up` by default, `half-even`, `up` or `down`) and whether tax rounds per line or per tax group on the document. Components round to the currency's ISO 4217 minor unit. Residuals go by largest remainder, then line identifier. Component amounts always sum exactly to line and document totals. No amount payable is negative; overflow and incompatible units are refused.

Every result records each component, the revisions and rules used, rejected promotions with reasons, rounding, certainty and an engine version. The same inputs and revisions always reproduce the same amounts. A release that would change them keeps the earlier behaviour available for pinned revisions and recorded results.

**Amount allocation (PRI-16).** For partial fulfilment, amendment, cancellation or return, Pricing splits a quoted or decided line into stated quantities. Parts sum exactly to the original components. It allocates the original price; it decides neither entitlement to a refund nor any new charge.

### 2.5 Tax, currency and supplied facts (PRI-11, PRI-12)

Tax is determined in one of three ways, chosen in each price book revision:

- **not chargeable:** an attributed seller declaration with its reason;
- **seller tax schedule:** an approved, effective revision mapping jurisdiction and tax category to a rate or to exempt or zero-rated treatment, with a source citation and review date. Pricing applies the seller's determination and does not interpret tax law;
- **external determination:** a configured source returns treatment, rate or amount per line with reference, revision and validity.

Inclusive tax is extracted from the gross amount; exclusive tax is added to the net. Zero-rated, exempt, out of scope and unknown are distinct. Unknown tax permits only an indicative result that omits the tax-inclusive total and says why.

A calculation uses one currency. Native multi-currency trading uses a book per currency. Conversion happens only when the seller enables it, using an attributed rate from a configured source with pair, rate, observation time and expiry. Without a current rate there is no converted price.

**Supplied facts.** Eligibility, tax, exchange-rate, external component and completion facts are accepted only from a service identity registered for that fact kind and scope (a source binding), or through a host-bound verification port. Each carries issuer, subject, scope, reference, revision and validity. A buyer cannot attest their own entitlement. Absent optional evidence means the benefit does not apply; absent required evidence holds the result.

### 2.6 Promotions and limited offers (PRI-03, PRI-14)

A promotion revision states scope (offers, books, markets, channels, audience), window, benefit, conditions, stacking, priority and limits. Benefits are limited to percentage off, amount off, fixed unit price, buy-N-get-M free or discounted, and waiving a named fee. Conditions are limited to minimum quantity, minimum subtotal, required offers, first use per subject and coupon code.

Activation is automatic, by a public code, or by issued codes with a use limit each. Issued codes are random with at least 100 bits of entropy and are stored only as digests with a short hint. For v1 use the existing UUID Generator generateUuid(4) contract (122 independent secure random bits; canonical lowercase hyphenated text), never v7, a digest-derived code or a fallback. Code values are secret and distinct from public record identifiers. Verify variant/version, byte/text agreement and atomic digest uniqueness before issuance; bound collision retries and refuse the whole affected batch on exhaustion or generator failure. They are returned in the issuing response and nowhere else; repeating the request returns the receipt without them, so a lost batch is revoked and reissued. Published shared codes are not secrets and need usage limits.

Limits may cap total redemptions, redemptions per subject and total discount value per currency. A per-subject limit needs a trusted subject reference; without one the promotion does not apply. A promotion is `scheduled`, `active`, `paused`, `ended` or `exhausted`. Pausing or ending stops new holds but honours existing ones.

| Reservation transition | Trigger and conditions | Effect |
|---|---|---|
| → held | Firm quote, or explicit reservation lasting no longer than the maximum hold; all limits pass | Consumes capacity atomically until expiry |
| held → committing | The consumer is about to commit the purchase | Capacity stays consumed beyond expiry until the outcome is known |
| held, committing → redeemed | Authorised completion evidence naming the commitment | Final; recorded once |
| held, committing → released | Consumer cancels, or an authorised operator confirms from evidence that no commitment exists | Capacity returns |
| held → expired | Expiry without `committing` | Capacity returns |
| redeemed → reversed | Authorised cancellation or return evidence | Capacity returns only if the promotion revision says so |

A consumer marks `committing` before an irreversible step and must report the outcome. A reservation committing for longer than the configured time raises an exception; it is never released automatically. Late evidence for an expired or released hold succeeds only if the commitment time is within the original hold and capacity can still be taken. Otherwise Pricing records an exception and reports `capacity-lost`; it neither exceeds the budget nor disputes the consumer's commitment. Competing reservations never exceed any limit.

### 2.7 Calculations, decisions and quotes (PRI-04, PRI-13, PRI-15)

| Result | Stored | Holds capacity | Use |
|---|---|---|---|
| Calculation | No | No | Browsing, basket previews and comparisons |
| Simulation | No | No | Staff testing, including a draft revision, with full trace; never a buyer offer |
| Price decision | Yes, immutable | No | Durable rating evidence for Billing, Subscription and other services |
| Indicative quote | Yes | No | A provisional offer that may change or lack evidence |
| Firm quote | Yes | Yes, where limited | A price and its conditions protected until expiry |

A quote binds seller, issuing scope, buyer subject (or an opaque consumer reference), lines, quantities, evidence, components, currency, tax certainty, conditions and expiry, with a digest over them. It is never edited: a changed request issues a new quote that may supersede it.

| State | Meaning and transitions |
|---|---|
| held | Required evidence is missing; no total is promised. A new request may issue a priced quote |
| indicative | Priced without guarantee. May expire, be superseded or withdrawn |
| firm | All required facts are known and capacity is held. May expire, be superseded or withdrawn |
| expired, superseded, withdrawn | Terminal; retained with reasons |

A firm quote requires determined tax, current evidence and every reservation. It is issued completely or not at all. Its expiry is the earliest of the configured validity, evidence and rate expiry and reservation expiry. A later price publication does not change it. Superseding or withdrawing releases held capacity unless the reservation is committing. Withdrawing a firm quote needs a separate permission and reason; whether the seller may lawfully do so is not decided by Pricing.

A quote whose limited-offer hold has been redeemed no longer verifies.

For usage rating, the service supplies the total quantity for the rating period so that tiers apply once to the whole period; Billing owns the period and the charge.

A **bespoke line** prices something with no published entry: an authorised seller records description, unit, amount and tax category on a quote. It is attributed, limited by the configured maximum and never creates a price-book entry.

Before committing, Order, Checkout or another consumer calls **verify quote** with the quote, digest and context. Pricing answers `valid` or `not-valid` with reasons as at a stated time. Verification is not acceptance and consumes nothing.

A sale of several sellers is several independent requests; no response reveals one seller's data to another. A quote does not establish an agreement, payment, stock or a lawful contract.

### 2.8 Price history and advertised prior price (PRI-07, PRI-17)

History answers both "what price applied at T" and "what did we record at K as applying at T". Corrections add records; nothing is overwritten.

Published list prices are not proof of what was advertised. Channel owners record **advertisement observations**: offer, channel, market, amount shown, start and end. For public books Pricing also derives publication periods. A prior-price query returns the lowest observed price for a stated window (30 days by default), its sources and whether coverage is complete, partial or unavailable. Incomplete coverage must not be presented as a qualifying reference price. Legal Compliance and the display owner decide which rule applies and what claim may be made.

### 2.9 External tariff sources and exchange (PRI-05, PRI-19)

Native authority is the default. A source binding may make a named external source authoritative for named price books, using Integrations. Each delivery has a source revision, effective time and complete or incremental coverage. It is validated as a revision and published automatically only if the binding allows it and nothing exceeds its change thresholds; otherwise it waits for approval. Duplicate deliveries have no further effect; out-of-order, partial or conflicting ones are quarantined. An outage keeps the last published revision, shows its age and, beyond the configured staleness limit, stops new firm quotes. It never switches authority automatically. Changing authority is an approved operation with an explicit cut-over instant, an identifier mapping and reconciliation of outstanding quotes.

**Import** accepts versioned JSON (complete model) and UTF-8 CSV (entries and tiers). A preview reports additions, changes, omissions and row errors. Applying it creates drafts only; it never publishes, and omission removes nothing unless the request says replace. The job manifest lists each row as applied, rejected or uncertain. **Export** produces authorised JSON with a manifest and digest, CSV protected against formula injection, or a price-list document through Export when selected. Secrets, codes and other sellers' data are never exported.

### 2.10 Concurrency, repetition and failure

- Each change states the expected revision number; a stale change is refused.
- Operations with effects take an idempotency key, scoped to tenant, owning group, caller and operation. The same request returns the original receipt, subject to current access; a different request conflicts. Receipts are kept at least as long as the records they affected.
- A command commits its state, budget counters, receipt and outbox entry in one transaction, or none of them.
- If the outcome is uncertain, the caller reads the original operation before trying again. Pricing never reports success it cannot prove.
- Publication is serialised per book and capacity changes per promotion.
- Unavailable Clock, access decisions, storage or required evidence intake stops the affected command. Unavailable optional providers affect only their mode.

### 2.11 Scheduled and long-running work

Expiry and effective times are always evaluated from Clock when read, so correctness never depends on a job. Due work releases expired holds, emits effective and expiry events, raises overdue-commitment and stale-source exceptions, relays the outbox and applies retention. Scheduler triggers it when selected; otherwise the host invokes the due-work entry point. It is idempotent, bounded, safe to overlap and catches up after a missed run.

Imports, exports and dispositions are jobs: `queued`, `running`, `cancel-requested`, then `completed`, `partial`, `failed`, `cancelled` or `uncertain`, with progress and a checkpoint. Cancellation stops further batches without undoing committed ones. Jobs resume after interruption and recheck authority before each batch and download.

### 2.12 Retention, disposition and recovery

Published revisions, issued quotes that were relied on, decisions, redemptions and corrections are commercial evidence, retained for the configured qualified period and any hold. Unreferenced indicative and held quotes expire from storage sooner. Archive precedes disposal where history is still required. An authorised disposition previews affected records, then removes or irreversibly pseudonymises buyer references where permitted, keeps amounts and revision evidence, and reports completed, blocked, partial or unknown. Disposition reaches derived copies and is reapplied after restore.

Closing a group or tenant suspends its books and refuses new quotes; records remain until authorised disposition. Restore keeps writes disabled until counters are reconciled with reservations and redemptions, expired holds are settled from consumer evidence and the outbox is replayed. Unreconciled budgets stay closed.

### 2.13 Capacity and performance

Reference workload: 100 tenants, 1,000 selling groups, one million published entries, 100,000 quotes a day, 200 calculations and 20 firm quotes a second with 100 concurrent staff. On the reference environment with local required providers, excluding external sources:

| Operation | Target (p95) |
|---|---|
| Calculation: 1 line; 200 lines | 150 ms; 750 ms |
| Firm quote, 10 lines | 500 ms |
| Reservation or redemption | 300 ms |
| Management page or change | 1 s |
| Publication of a 50,000-entry revision | 60 s, atomically effective |

Limits: 200 lines per calculation; 50,000 entries per revision; 100 tiers per entry; 500 adjustment rules per revision; 20 codes applied to one calculation; 10,000 codes per issue; 500 changes per edit; page size 50 by default, 200 maximum; 256 KiB request body, except a 10 MiB import file. Export files expire after 24 hours. Excess is refused, never truncated. Apply per-caller and per-tenant quotas, with calculation capacity separated from jobs; shed load with `throttled` and retry advice. Instances scale horizontally without affinity.

Published revisions are immutable and may be cached by identifier. Selection caches are keyed by tenant, group, book and publication version and invalidated on publication; public responses carry a maximum age no longer than the configured value or the next scheduled change. Quote validity, evidence, budgets, shares and access are never served from cache. Without Caching, Pricing reads its store.

### 2.14 Logical information model

The logical schema is `pricing`. It needs transactional relational storage with atomic conditional updates and tenant isolation enforced in every key and query. All records carry an opaque UUID, installation, tenant and owning group, a revision number, and created and updated time and actor; these are not repeated below. References never cross scopes except recorded shares. `?` marks optional fields.

| Model | Fields and constraints |
|---|---|
| PriceBook | code (1–64, unique in group); name (1–200); description? (≤2,000); sellerRef (Party or host-qualified seller reference); currency (ISO 4217); audience; eligibilityKind? (restricted); buyerRef? and agreementRef? (agreement); state. Seller, currency and audience fields are fixed after first publication |
| Price book revision settings | taxBasis; taxMode not-chargeable/schedule/external; taxRef? or declaration reason; markets (ISO 3166, 0..250); channels (0..20); priority (0–1,000); roundingMode; taxRounding line/document; mayExceedGeneral (default false) |
| Revision | parentRef (book, schedule or promotion); number (unique, increasing); state (§2.3); basedOn?; changeNote (≤2,000); contentDigest; submittedBy?; approvals (0..10); procedureRef? |
| PriceEntry | revisionRef; offerRef (ownerKind, id, offerKey?); description (1–300); unit; chargeModel; amount or tiers (1..100); minimum?, maximum?, floor?, setupFee?; billingBasis; interval?; phases (0..4); taxCategory?; conditions (0..20); priority. Unique by offer, unit, condition and priority within a revision |
| AdjustmentRule | revisionRef; kind discount/surcharge/fee; phase; benefit; scope; conditions; stackingGroup?; exclusive; priority; label (1–200, buyer-safe) |
| Publication | bookRef; revisionRef or explicit gap; effectiveFrom (Instant, unique per book); recordedAt; publisher; correctionReason?; cancelledAt? |
| TaxSchedule and its revisions | name; jurisdiction; rows of category, treatment, rate (0–1,000 %) ≤1,000; sourceCitation; reviewDue |
| Promotion and its revisions | name; scope; window [from, until); benefit; conditions; stacking; priority; activation; limits (total, perSubject, value per currency); restoreOnReversal; state |
| PromotionCode | promotionRef; digest (unique in scope); hint; useLimit; used; expiresAt?; state; batchRef |
| BudgetCounter | promotion and limit key; consumed; limit. Never negative or above limit |
| Reservation | promotion revision and code?; quoteRef?; subjectRef?; consumerRef; quantity; discountValue; state (§2.6); expiresAt; commitmentRef?; evidence; restored |
| Quote | number (readable, unique in the issuing group); kind; state; issuingGroup; sourceOwners; buyerSubject? or consumerRef; agreementRef?; context; lines (1..200); components; totals; taxCertainty; validUntil?; digest; supersedes?; reasons; engineVersion |
| Line and Component | lineId; offerRef; description; quantity; unit; service time?; entry and revision refs or bespoke author. Components: type base/adjustment/fee/tax/rounding; signed exact amount; tax treatment and rate?; rule ref; safe label |
| PriceDecision | context, lines, components and totals as for a quote; pricingInstant; pinnedRevision?; consumerRef; digest; never changes |
| Share | bookRef; recipientGroup; level use/view; expiresAt?; revokedAt? |
| SourceBinding and SourceFact | kind tariff/eligibility/tax/rate/component/completion; service identity or port; bound books or fact kinds; thresholds; authority epoch. Facts: issuer, subject, reference, revision, observedAt, validUntil, status, digest |
| Advertisement | offerRef; channel; market; currency; amount; from, until?; recorder |
| Exception, Operation, Job, OutboxEvent | type and safe references, status and resolution; idempotency key, request digest, outcome; job state, checkpoint and manifest; event envelope and delivery state |

Money is an exact decimal string with currency; quantities are decimal strings with unit. Times are UTC instants at microsecond precision unless a civil window names its zone. Buyer and subject references and agreement prices are confidential; no names, addresses or contact details are stored. Product, Party, agreement and order references point to external authorities and keep the source revision seen. Migrations are versioned, preserve identifiers and history and never rewrite published amounts.

## 3. Public interfaces

Interfaces: `price-book`, `price-decision`, `quote`, `promotion-redemption`, `price-history`, `pricing-exchange`, `pricing-events`, `pricing-report-source`, `pricing-settings`, `pricing-operations`, `pricing-http`, `pricing-errors`, `pricing-presentation`, `help-resources`, `internationalisation-resources`. The root `CONTRACT.md` publishes versioned serialisable types, validation schemas, a framework-independent typed service and the HTTP mapping.

### 3.1 Common rules

Each protected call receives a server-established caller context (actor or service, installation, tenant, group, assurance, correlation); clients cannot supply it. Commands take an idempotency key (1–128 safe characters) and, when changing a record, an expected revision (`If-Match` over HTTP). Unknown fields are rejected.

A command returns `Result<T>`: operation identifier; outcome `committed`, `not-committed`, `pending` or `unknown`; value or error; recorded time; retry advice. Calculations and queries return their value with `asOf`, certainty (`complete`, `partial` or `unavailable`, with reasons) and source freshness. Lists use an opaque cursor bound to filters, scope and access, valid for 15 minutes. Filters are allow-listed: code or name prefix, quote number, state, audience, currency, offer reference, buyer or consumer reference, dates, kind and the state of a pending version (so approvals can be listed). Sorting is by name, code, updated, effective or expiry time, then identifier. There is no free-text search, arbitrary expression or count beyond what the caller may see.

Status codes: 200 for reads and completed changes, 201 for creation, 202 for jobs and pending results, 400 invalid, 401, 403, 404 (also for hidden records), 409 conflict, 412 stale revision, 413 too large, 429 throttled and 503 unavailable. Errors use Problem Details from Error Normalisation.

### 3.2 Typed operations and HTTP

Paths are relative to `/api/pricing/v1`. Permissions omit the `pricing.` prefix. Each operation is one public typed operation with the same rules whether called directly, over HTTP or from the interface.

| Operations | HTTP | Permission | Input → Output |
|---|---|---|---|
| listPriceBooks; getPriceBook | GET /price-books; GET /price-books/:id | price-books:view | filters → page; book, timeline, warnings |
| createPriceBook; updatePriceBook | POST /price-books; PATCH /price-books/:id | price-books:edit | header (name and description only after publication) → book |
| setPriceBookState | POST /price-books/:id/state | price-books:approve | suspend, resume or archive with reason → book |
| listShares; setShare; revokeShare | GET /price-books/:id/shares; PUT …/shares/:group; POST …/shares/:group/revocation | price-books:share | recipient, level, expiry → share |
| createRevision; editRevision; discardRevision | POST /price-books/:id/revisions; PATCH /revisions/:rid; POST /revisions/:rid/discard | price-books:edit | copy source or changes → revision with validation findings |
| adjustRevision | POST /revisions/:rid/adjustments | price-books:edit | selection and percentage or amount change → draft with preview of changes |
| getRevision; compareRevisions | GET /revisions/:rid; GET /revisions/:rid/comparison | price-books:view | paged entries; added, removed and changed prices |
| submitRevision; returnRevision | POST /revisions/:rid/submission; POST …/return | price-books:edit | → state |
| decideRevision | POST /revisions/:rid/decision | price-books:approve | approve or reject, reason → state |
| publishRevision | POST /revisions/:rid/publication | price-books:approve; past start also price-books:backdate | start instant, reason → publication and impact |
| previewPublication | POST /revisions/:rid/publication-preview | price-books:approve | start instant → changes, large movements, affected quotes and decisions; no change |
| stopPricing; cancelPublication | POST /price-books/:id/stop; POST /publications/:pid/cancel | price-books:approve | instant or publication, reason → timeline |
| listTaxSchedules; getTaxSchedule | GET /tax-schedules; GET /tax-schedules/:id | tax-schedules:view | → schedule and revisions |
| createTaxSchedule; reviseTaxSchedule; submitTaxSchedule | POST /tax-schedules; POST, PATCH /tax-schedules/:id/revisions; POST …/submission | tax-schedules:edit | rows and citation → revision |
| decideTaxSchedule; publishTaxSchedule | POST /tax-schedules/:id/decision; …/publication | tax-schedules:approve | as for price revisions |
| listPromotions; getPromotion; getPromotionUsage | GET /promotions; /promotions/:id; …/usage | promotions:view | → definition; consumed and remaining |
| createPromotion; revisePromotion; submitPromotion | POST /promotions; POST, PATCH …/revisions; POST …/submission | promotions:edit | §2.6 definition → revision |
| decidePromotion; publishPromotion | POST /promotions/:id/decision; …/publication | promotions:approve | → state |
| controlPromotion | POST /promotions/:id/control | promotions:control | pause, resume or end, reason → state |
| issueCodes; listCodes; revokeCodes | POST, GET /promotions/:id/codes; POST …/codes/revocation | promotion-codes:issue | count and limits → codes once; list of hints and states |
| queryPrices | POST /price-queries | None for public books; otherwise prices:calculate | up to 200 offers and context → effective display prices, interval and phases, restrictions, freshness |
| calculatePrice; calculatePrices | POST /calculations; POST /calculations/batch | prices:calculate | context and lines, or up to 20 seller requests → independent results |
| simulatePrice | POST /simulations | prices:simulate | context, lines, optional draft and hypothetical facts → full trace |
| recordPriceDecision; getPriceDecision | POST /price-decisions; GET /price-decisions/:id | prices:calculate | calculation request, optional pinned revision → immutable decision |
| issueQuote | POST /quotes | quotes:issue; firm also quotes:issue_firm; bespoke also quotes:issue_bespoke | kind, context, lines, codes, supersedes? → quote |
| getQuote; listQuotes | GET /quotes/:id; GET /quotes | quotes:view; own subject quotes:view_own | → quote filtered for audience; page |
| verifyQuote | POST /quotes/:id/verification | quotes:view or quotes:view_own | digest, context → valid or reasons, asOf |
| allocateAmounts | POST /allocations | quotes:view | quote or decision line and quantities → exact parts |
| withdrawQuote | POST /quotes/:id/withdrawal | quotes:withdraw | reason → state |
| reserveRedemption; getReservation; listReservations | POST /reservations; GET /reservations/:id; GET /reservations | reservations:manage; reads reservations:view | promotion or code, subject, quantity, value → hold |
| markCommitting; releaseReservation | POST /reservations/:id/committing; …/release | reservations:manage | consumer and commitment references → state |
| confirmRedemption; reverseRedemption | POST /reservations/:id/redemption; …/reversal | reservations:confirm for human decision; reservations:record_outcome for qualified service outcome intake | completion or cancellation evidence → state |
| getPriceHistory; getPriorPrice | GET /history; GET /prior-prices | advertised-prices:view and price-books:view | offer, context, asAt, knownAt or window → evidence and coverage |
| recordAdvertisement | POST /advertisements | advertised-prices:record | observation → record |
| getEvidence | GET /evidence/:resultId | evidence:view | → full rule trace and source facts |
| previewImport; applyImport | POST /imports; POST /imports/:id/application | exchange:import; apply also price-books:edit | file and mapping → report; drafts |
| startExport; downloadExport | POST /exports; GET /exports/:id/content | exchange:export with view permission for each content type | selection and format → job; file |
| getJob; cancelJob | GET /jobs/:id; POST /jobs/:id/cancellation | permission of the originating operation | → progress and manifest |
| listSourceBindings; putSourceBinding | GET /source-bindings; PUT /source-bindings/:id | sources:manage | binding → validated binding |
| changeSourceAuthority | POST /source-bindings/:id/authority | sources:manage and price-books:approve | cut-over and mapping → authority epoch |
| submitSourceTariff; submitSourceFact | POST /source-bindings/:id/tariffs; …/facts | bound service identity | delivery or fact → accepted, duplicate or quarantined |
| listExceptions; resolveException | GET /exceptions; POST /exceptions/:id/resolution | operations:view; operations:manage plus the underlying action's permission | evidence and chosen safe action → resolution |
| getOperation | GET /operations/:id | permission of the original operation | → receipt |
| getHealth | GET /health | operations:view | → readiness, backlog, source age without commercial data |
| previewDisposition; executeDisposition | POST /dispositions/preview; POST /dispositions | records:dispose | subject or records and authority → impact; job |
| queryReportSource | GET /report-source | reports:view | measures, dimensions, period, checkpoint → aggregates or changes |

Server-only entry points, with no HTTP route: `runDueWork` and `relayOutbox` (host or Scheduler workload identity), `getReadiness` and `shutdown` (host). Settings are declared to Configuration and managed through it under `pricing.settings:view` and `pricing.settings:manage`; Pricing adds no settings endpoint.

### 3.3 Events

Events are named `pricing.<name>`, version 1: price-book-published, price-book-stopped, price-book-corrected, price-book-state-changed, share-changed, tax-schedule-published, promotion-changed, promotion-exhausted, quote-issued, quote-expired, quote-withdrawn, quote-superseded, reservation-held, reservation-released, redemption-confirmed, redemption-reversed, source-quarantined, exception-raised, disposition-completed.

Each envelope has event identifier, type, version, tenant and owning group, aggregate identifier, revision and sequence, effective and recorded time, correlation and causation. Payloads carry references and states, never price rules, codes or buyer details. Events are written to Pricing's outbox with the change and relayed at least once through Message Queue. Order is per aggregate only. Consumers deduplicate and reread current state; an event grants no authority and does not prove another owner acted. Authorised replay is bounded by scope and retention and repeats no effect. Without Message Queue, events remain available for later relay and consumers use queries.

Pricing consumes no event as authority. Product retirement, group closure and source changes arrive as source facts or are checked when used.

### 3.4 Errors

Codes are `pricing.<code>` with message key `pricing.error.<code>`, defined in a versioned Error Normalisation catalogue. Precondition failures are known not-committed and not retryable unless stated.

| Codes | Meaning and category | Recovery and disclosure |
|---|---|---|
| invalid-request, invalid-unit, invalid-amount, tier-invalid, rule-conflict, limit-exceeded | Invalid input or definition | Correct the named safe field |
| unauthenticated; assurance-required | Sign-in or stronger sign-in needed | Reauthenticate; no account detail |
| forbidden, not-found | Not permitted or not visible | Same response for hidden and absent records |
| stale-revision, idempotency-conflict, invalid-transition, separation-required | Conflict | Reload, compare or use another approver |
| no-price, price-ambiguous, book-unavailable, unit-mismatch, currency-mismatch | Price cannot be established | Seller corrects books; buyer sees no invented amount |
| evidence-missing, evidence-invalid, tax-unknown, rate-unavailable, source-stale | Required fact absent, invalid or old | Obtain a current qualified fact; offer an indicative result |
| quote-expired, quote-not-valid | Quote no longer applies | Request and confirm a new quote |
| code-not-applicable | Code unknown, used, expired or ineligible | One response for all, to prevent guessing |
| budget-exhausted, capacity-lost, subject-required | Limited offer unavailable | Continue without the offer |
| dependency-unavailable, clock-unavailable, audit-required, storage-unavailable, mode-unavailable | Unavailable; no effect | Retry the same request after recovery |
| outcome-unknown | Commit cannot be established | Read the operation; do not issue a new key |
| throttled | Capacity limit | Wait as advised |
| export-unavailable, import-invalid, hold-blocked | Exchange or disposition cannot proceed | Correct rows or seek custodian review; no hold detail without authority |
| internal-error | Unexpected or malformed failure | Safe correlation reference only |

Expected unpriced lines are returned per line, so one failure does not hide other results; a firm quote fails as a whole. Provider errors are mapped at the adapter; raw text, rules, amounts of others and stack traces are never disclosed.

## 4. Roles, permissions and data protection

Apply ADR-0003, ADR-0005, ADR-0017 and ADR-0018, the Identity and Access, Security and Privacy Standards and Installation Architecture. The IAM suite establishes identity, session, assurance, membership and decisions; Pricing enforces them on every operation, job, export and disclosure, and checks its own resource facts (owner, share, subject and audience). If identity or a decision cannot be established, refuse; only public price queries continue.

### 4.1 Permissions

All are prefixed `pricing.`, scoped to the owning group unless stated, and declared to Authorisation.

| Permission | Allows | Risk |
|---|---|---|
| price-books:view, :edit | Read books and revisions; draft and submit | low, medium |
| price-books:approve | Decide, publish, stop, suspend and archive | high |
| price-books:backdate, :share | Retrospective correction; share management | critical, high |
| tax-schedules:view, :edit, :approve | Read, draft and approve tax schedules | low, medium, high |
| promotions:view, :edit, :approve, :control | Read, draft, approve and pause or end | low, medium, high, high |
| promotion-codes:issue | Generate, list and revoke codes | high |
| prices:calculate, :simulate | Calculate and record decisions; test drafts with trace | low, medium |
| quotes:issue, :issue_firm, :issue_bespoke | Issue the three kinds | medium, medium, high |
| quotes:view, :view_own, :withdraw | Read scoped or own quotes; withdraw | medium, low, high |
| reservations:view, :manage, :confirm | Read, hold and release; discretionary redemption/reversal decisions by humans | low, medium, high |
| reservations:record_outcome | Bound service only: apply already-established, independently verified completion/cancellation evidence for one reservation; no discretionary decision | medium |
| advertised-prices:view, :record | Read history; record observations | medium, medium |
| evidence:view | Read full traces and source facts | high |
| exchange:import, :export | Import; export | high, high |
| sources:manage | Manage source bindings and authority | critical |
| operations:view, :manage | Health and exceptions; recovery | low, high |
| records:dispose | Privacy and retention disposition | critical |
| reports:view | Report source | medium |
| settings:view, :manage | Pricing settings through Configuration | low, high |

Permissions are not fixed roles; the organisation assigns them. Typical bundles are catalogue price editor, approver, sales quoter, promotions manager, finance reader, operator and consuming service. Only `quotes:view_own` is self-scoped; only public price queries are guest-eligible. Delegation follows Authorisation rules and never crosses tenants. Service identities receive only the operations and seller scopes they need and cannot approve prices or represent a buyer's consent.

High-risk actions need the Authorisation assurance floor (AAL2 or stronger); critical actions need phishing-resistant authentication within 900 seconds. Service identities have null human AAL and cannot satisfy either floor. The distinct medium-risk reservations:record_outcome permission is service-only, bound to the verified commitment authority, tenant, owner group, reservation, audience and exact operation. It may record an already-established authorised commercial outcome, including late evidence where the existing capacity rules permit it; it cannot approve a purchase, decide or waive reversal policy, alter capacity or pricing rules, resolve exceptions discretionarily, or act without positive, current independent completion/cancellation evidence. Human confirm/reverse remains high-risk and unchanged. If any human decision or stronger policy is required, hold until that actual authority is established. The typed and HTTP confirmRedemption/reverseRedemption operations select the actor-appropriate permission server-side; callers may not select it. Authority is rechecked when a job runs and at download. Losing membership or a share ends access at the next decision.

### 4.2 Disclosure, privacy and security

- Results are filtered by audience. Buyers see their own components, safe labels and reasons; rule definitions, floors, other buyers' agreements, budgets and source detail need the matching permission.
- Guests reach a quote only through an authorised consumer that holds the buyer's purpose-limited session. Pricing issues no guest tokens. Quote identifiers are unguessable and never sufficient for access.
- Store minimal opaque buyer references. Eligibility is used for the stated calculation only; no profiling, protected characteristics, browsing history or device data may affect a price.
- Privacy supplies purpose, disclosure and rights instructions; Legal Compliance supplies retention, holds and jurisdictional constraints. Pricing applies them to its own records and reports the actual result.
- Treat requests, imports, source deliveries and supplied facts as hostile until validated: closed schemas, size and depth limits, safe CSV and XML handling, plain text only for labels, no executable content or caller-chosen URLs.
- Protect against code guessing, scraping, budget exhaustion by abandoned holds, replay, forged completion and cross-scope inference with quotas, per-subject hold limits (20 by default), uniform refusals, expiry and anomaly signals.
- Encrypt in transit and at rest. Digests use Cryptographic profiles. Connection secrets come from the host and never appear in settings, events, errors or logs.
- Apply OWASP ASVS 5.0 Level 2 and relevant Level 3 controls to price publication, redemption and disposition. No certification is claimed.

### 4.3 Audit, logging and measures

**Audit** (required evidence): `pricing.` price-book-approved, published, stopped, corrected, state-changed, shared, unshared; tax-schedule-published; promotion-published, controlled; codes-issued, revoked; firm-quote-issued, quote-withdrawn, bespoke-price-entered; redemption-confirmed, reversed, resolved; source-bound, authority-changed; data-imported, exported, evidence-viewed; disposition-executed; access-denied; separation-refused. Each records producer, actor or service and assurance, tenant and group, action, target and revision, outcome, reason code, time and correlation, without rules or personal detail. Critical and high-risk changes are refused if evidence intake cannot accept them; routine firm quotes and redemptions commit an outbox assertion with the change and retry, refusing new ones if the configured backlog limit is reached. Successful calculations are not audited individually.

**Logging** codes: `pricing.` request-refused, price-unresolved, evidence-rejected, dependency-failed, source-quarantined, reservation-overdue, budget-exhausted, job-failed, relay-delayed, settings-invalid, throttled, internal-error. Use info for expected refusals, warning for degradation and suspicious refusals, error for failed work. Context is operation, outcome, safe error code, duration, counts, opaque scope reference and correlation. Never log request bodies, amounts, rules, codes or buyer references. Logging failure does not stop pricing and is never reported through itself. Log access is Logging's.

**Signals** for Observability: request rate, latency and errors by operation; unresolved prices; hold, redemption and expiry rates; overdue commitments; job and outbox backlog; source age; dependency state. No tenant commercial values.

**Reporting source:** price changes and approval time; quotes by kind, state, currency and age; unpriced reasons; promotion holds, redemptions, reversals and discount value; exceptions. Dimensions are period, book, promotion, currency, market and channel within one owning group; money is never summed across currencies. Figures state cut-off and completeness and are refreshed within five minutes of commitment. Quoted value is not sales or revenue. Reporting owns report definitions, presentation and export.

## 5. Dependencies and composition

| Dependency | Public contract | Applicability | Behaviour when missing or failing |
|---|---|---|---|
| Authentication | authentication-assertion | Required for protected operations | Refuse; public queries continue |
| Authorisation | access-decision | Required for protected operations | Refuse |
| Clock | current-time, temporal-validation, time-zone-interpretation | Required | Refuse commands, calculations and expiry decisions |
| Configuration | setting-declaration, effective-settings | Required | Affected features are not ready |
| UUID Generator; Cryptographic | generate-uuid; content-digests | Required | Refuse new records |
| Error Normalisation | normalise-error | Required | Safe internal fallback |
| Audit | evidence-intake | Required | As §4.3 |
| Product | product-query | Catalogue-checked offers | New catalogue references refused; existing published prices unaffected |
| Workflow | approval-outcome | External approval procedures | Native approval only where permitted; otherwise hold |
| Legal Compliance | qualified-constraint | Regulated tax, price or retention rules | Affected claim, quote or disposal held |
| Privacy | disclosure-constraint, retention-coordination | Coordinated rights handling | Native authorised disposition; coordination reported pending |
| Integrations | provider-operation | External tariff, tax or rate sources | That mode unavailable or stale; native pricing unaffected |
| Message Queue | message-handoff | Event delivery | Outbox retained; no delivery promise |
| Scheduler | schedule-registration | Unattended due work | Host invokes due work; lazy expiry remains correct |
| Export | generate-file | Price-list documents | Native JSON and CSV remain |
| Caching | cache-read, cache-write, cache-invalidation | Optional acceleration | Read the store |
| Logging; Observability | diagnostic-intake; signal-intake | Optional diagnostics | Pricing continues |
| UI; Theme Manager | component-library; effective-theme | Presentation only | Headless unaffected |
| Host persistence | Transactional PostgreSQL-compatible store with separate migration, runtime and diagnostic roles | Required | Not ready; no temporary substitute |

Membership, Subscription, Marketplace, Booking and other eligibility or offer owners supply facts through source bindings or in authorised requests; Pricing calls none of them. Party references are recorded as supplied by the authorised seller. Reporting, Help and Search-type consumers are not runtime dependencies. Pricing needs no search projection: native filtering is sufficient and confidential prices are not published to shared discovery.

**Consumers** depend on Pricing and Pricing never calls them back:

| Consumer | Uses |
|---|---|
| Product, Shop, Marketplace | queryPrices, calculatePrice; Marketplace listings store an offer reference, not an amount |
| Shopping Basket, Checkout | calculatePrices per seller, issueQuote, verifyQuote, reservations. Baskets keep quote references as observations, not rules or holds |
| Order | issueQuote including bespoke lines, verifyQuote, allocateAmounts, markCommitting, redemption |
| Subscription, Membership, Booking | Plan, fee and time-based prices, quotes and pinned decisions; they own agreements, eligibility and capacity |
| Billing | recordPriceDecision with pinned revisions; Billing owns charges and proration |
| Invoice, Accounting | Authorised historical evidence; no postings or documents from Pricing |

A quote does not create a subscription or change accepted terms. Subscription pins accepted terms and quote revision and checks authorised changes. Material change to a price at checkout requires renewed confirmation by the owner of that step. Payment outcomes are never inferred.

Composition follows ADR-0012 and the Composition Standard: one documented operation, no more than 50 host lines. The host supplies persistence, trusted context, provider ports, workload identities and route placement; the artefact supplies migrations, permissions, settings, errors, events, routes, components, help and messages declaratively. Initialisation validates the schema, migrations, providers and settings; readiness is reported per mode. Shutdown stops intake, finishes or checkpoints work and releases connections; incomplete work is recovered on restart. The core is framework-independent TypeScript; Nuxt integration is separable. A single money model is used; an exact decimal library, preferably [decimal.js](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#decimaljs), with [Zod](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#zod) validation and [fast-check](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#fast-check) for tests, is subject to current licence and security review.

**Compatibility.** Contracts, events, exports and schemas are versioned. Additive optional fields are compatible; changed meaning needs a new major version with a documented transition and at least one minor release of deprecation. Upgrades preserve identifiers, history, outstanding quotes and holds, and tolerate the previous version during a rolling deployment. Maintenance may stop writes while reads continue; it never extends a quote silently.

### 5.1 Configuration

Pricing declares these settings under `pricing.` to Configuration. Precedence is mandatory legal and security floors, installation limits, tenant, then owning group; a narrower scope may only tighten a bound. Changes need `pricing.settings:manage`, are validated together, audited and versioned, and apply to new operations. Issued quotes, holds and published prices keep their recorded values. A missing or invalid setting disables the affected feature; it never loosens a limit. No setting contains a secret.

| Setting | Type and default | Constraints and scope |
|---|---|---|
| approval.independent | boolean, true; false for personal groups | Tenant may require it for all groups; corrections always independent |
| approval.procedureRef | reference, none | Group; requires Workflow |
| publication.changeWarningPercent | decimal, 20 | 0–1,000; group |
| calculation.futureHorizonDays | integer, 366 | 0–1,095; tenant, group |
| quotes.indicativeValiditySeconds | integer, 86,400 | 60–7,776,000; group |
| quotes.firmValiditySeconds | integer, 1,800 | 60–7,776,000; group |
| quotes.bespokeMaximum | money per currency, none (bespoke disabled) | Group |
| reservations.maximumHoldSeconds | integer, 3,600 | 60–86,400; installation maximum, group; limits firm quotes with offers |
| reservations.committingAlertSeconds | integer, 900 | 60–86,400; group |
| reservations.maximumPerSubject | integer, 20 | 1–100; installation, tenant |
| sources.maximumStalenessSeconds | integer, 86,400 | 60–2,592,000; per binding |
| sources.autoPublish | boolean, false | Per binding; still bounded by change thresholds |
| priorPrice.windowDays | integer, 30 | 1–366; group, not below qualified rule |
| public.maximumAgeSeconds | integer, 60 | 0–300; group |
| retention.indicativeDays | integer, 30 | 1–365; tenant |
| retention.evidenceDays | integer, 2,192 | 365–5,478; tenant; a design default that qualified rules must confirm before production |
| evidence.maximumBacklog | integer, 10,000 | 100–1,000,000; installation |

## 6. Presentation, help and internationalisation

Presentation is optional. When selected it covers every staff journey; service and job operations have no control. The host owns shell, branding, sign-in, group selection and route placement. Consumers own buyer storefronts and may embed Pricing's read-only components.

### 6.1 Experience principles

- **Say what will happen.** Each rule, offer and publication shows a plain-language sentence and a worked result before it is committed.
- **One obvious next step.** Each view has at most one primary action. Destructive actions are separate and never preselected.
- **Simple first.** A single price needs only an item, a unit and an amount. Tiers, phases, conditions and time windows appear when chosen.
- **Never guess about money.** Every amount shows its currency and tax basis. Unknown is written as unknown, never blank or zero.
- **Safe to explore.** Drafts and simulations are visibly distinct from live prices and cannot affect buyers.
- **Familiar words.** The interface says *version* for revision, *held offer* for reservation, *checking out* for committing and *record of the calculation* for evidence. Contracts keep their technical names.

### 6.2 Visual design

Apply UX-01–12 and the [shared visual language](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md#22-shared-visual-language), with the accepted Configuration workspace as the reference for forms and Logging for operational lists. These are visual references, not dependencies. Use Theme Manager tokens and UI primitives only: no private palette, fonts or spacing values.

Every screen has the same anatomy, inside one rounded workspace:

```text
Pricing › Price books › Retail UK                      [host group switcher]
Retail UK   GBP · prices include tax        (Live) (Draft: 4 changes)
Overview | Price books | Offers | Quotes | Operations        section navigation
[search by name or code] [filters] [sort]              [Primary action]
---------------------------------------------------------------------------
main content (table, form or record)            | context panel
                                                | summary, warnings, history
---------------------------------------------------------------------------
[unsaved changes: 4]                              [Discard]  [Save changes]
```

| Element | Treatment |
|---|---|
| Hierarchy | One page title; a metadata line beneath it; section headings; cards only to group related content, never nested |
| Navigation | Icon and label; current section has a neutral fill and bottom indicator. Sections: Overview; Price books (with tax schedules); Offers (promotions and held offers); Quotes (with price history); Operations |
| Spacing and density | Theme spacing scale. Comfortable density for forms, compact for entry and reservation tables, following the user's preference |
| Numbers | Tabular figures, aligned on the decimal point, currency in the column header or beside the amount. Changes show old, new and signed difference with an arrow and words |
| Actions | One filled primary button; secondary outlined; tertiary as text; destructive styled as danger and worded with the effect, for example *Stop pricing* |
| Status | A passive badge of icon, word and semantic tone, never a button and never colour alone |
| Motion | Brief transitions only to show where content came from; none under reduced motion |
| Empty states | An icon, one sentence on what belongs here and the first permitted action. No decorative artwork |

| Status words | Tone and icon |
|---|---|
| Draft, Not yet active | neutral, pencil or clock |
| Waiting for approval, Scheduled, Held, Checking out | information, clock |
| Live, Active, Firm, Redeemed, Healthy | success, tick |
| Ends soon, Stale, Incomplete, Needs attention | warning, triangle |
| Stopped, Suspended, Withdrawn, Failed, Capacity lost | danger, stop |
| Expired, Archived, Superseded, Released | muted, archive |
| Unknown outcome | warning, question mark, with *Check status* |

Layout follows container width. Wide: content with a context panel. Medium: the panel moves below a sticky summary. Narrow: one column; tables become labelled cards led by name and amount; filters open in a drawer; the save bar stays reachable without covering the focused field. No page scrolls sideways; the tier and comparison tables may scroll inside a labelled region.

### 6.3 Screens

| Screen and route | Layout, content and actions |
|---|---|
| Overview `/pricing` | *Needs your attention*, ordered by urgency: approvals, changes going live within 7 days, overdue checkouts, stale sources, offers above 80 % of a limit, exceptions. Each row says why and links to the exact record. Below: live books and expiring quotes. A new seller sees the three-step start instead |
| Price books `/pricing/price-books` | Table: name, audience, currency, status, next change, last published. Filters for status, audience, currency and waiting for approval. *New price book*. Tax schedules are a second tab |
| Price book `…/price-books/:id` | Header with status; version timeline (past, live, scheduled, gaps); live entries; context panel with audience, sharing and warnings. Primary *Change prices* copies the live version. Secondary: suspend, archive, share, import, export |
| Version editor `…/:id/revisions/:rid` | Persistent *Draft* banner. Entry table with search, inline amount editing and *Add price*; selecting a row opens a side editor grouped as What, Price, When, Advanced. Tabs: Prices, Discounts and fees, Settings, Changes, Try it. Save bar; then *Send for approval* |
| Review (same route) | Summary counts; largest increases and decreases first; large movements flagged; unchanged rows hidden by default; simulator with current and proposed results side by side. *Approve* or *Request changes* with a reason; then *Publish now* or *Schedule* |
| Tax schedules `/pricing/tax-schedules[/:id]` | Rate rows, source citation, review date with overdue warning, version timeline; same draft and approval pattern |
| Offers `/pricing/promotions[/:id]` | Cards or table with plain summary, window, status and budget used as a labelled meter with numbers. Detail: summary, limits, usage, codes, *Pause*, *End*. *Held offers* tab (`/pricing/promotions/held`) lists state, age, expiry and resolution actions |
| Quotes `/pricing/quotes[/:id]` | List by number, buyer reference, kind, total, status, expiry. *New quote* is a two-pane builder: lines on the left, live breakdown on the right. Detail: breakdown, validity countdown in words, check, replace, withdraw, calculation record. *Price history* tab (`/pricing/quotes/history`): as-at and recorded-at selectors, step chart with equivalent table, advertisements and 30-day prior price with coverage |
| Operations `/pricing/operations` | Tabs for Health, Exceptions, Jobs, Sources and Data requests. Exceptions explain what happened, what is safe to do and what will not change |

The overview, lists and tabs show only what the user may see. Record identifiers are secondary, copyable details; names and numbers lead. Item, buyer and group pickers are supplied by the host from their owners; without one, the form accepts a reference and labels it unverified.

### 6.4 Key components

**Price breakdown**, used for quotes, simulations and embedding:

```text
Studio hire, 3 hours                                  £90.00
  Member discount (10%)                               −£9.00
Booking fee                                            £2.50
                                               -------------
Total including VAT £13.92                            £83.50
Firm price until 14:30 today (BST)
Not applied: SUMMER10 (cannot be combined with member discount)
```

Mandatory charges are never collapsed. An indicative or incomplete result replaces the validity line with what is missing and labels the total accordingly; with unknown tax it shows no inclusive total.

**Price entry editor** asks *What are you pricing?*, *How is it charged?* and *How much?* The six charge models are labelled cards with a one-line example (for example *Graduated: first 10 at £5, the rest at £4*). Tier rows fill in each start from the previous end and highlight gaps. Where permitted, a test quantity shows the result from simulatePrice; the interface never calculates prices itself.

**Rule and offer builder** reads as a sentence with fillable parts: *Give [10 %] off [these items] to [members] when [quantity is at least 2], from [date] to [date].* The summary, stacking effect, limits and an example update as it is completed.

**Version timeline** is an ordered list with a visual rail, so it reads correctly without graphics.

Reusable components are the price breakdown, read-only quote view (also for a buyer's own quote), price-book editor, offer builder, quote builder and exception list. Each uses an authorised public service binding, emits navigation and selection events and holds no price rules.

### 6.5 Journeys

| Journey | Steps and operations |
|---|---|
| First price | Name and currency (createPriceBook) → tax and audience settings, one price (createRevision, editRevision) → check and publish (simulatePrice, submitRevision, decideRevision, publishRevision). A sole seller sees these as *Review* and *Publish* |
| Change prices | Change prices → edit or bulk adjust → review differences → send → approve → schedule (createRevision, editRevision, adjustRevision, compareRevisions, submitRevision, decideRevision, previewPublication, publishRevision) |
| Correct the past | Choose an earlier start → see affected quotes and decisions and what stays unchanged → reason, reauthentication, independent approval (previewPublication, publishRevision) |
| Run an offer | Build → preview → approve → publish → watch usage → pause or end; save issued codes (promotion operations, issueCodes) |
| Quote a customer | Choose buyer and lines → live indicative breakdown (calculatePrice) → *Save as quote* or *Make firm* with expiry stated (issueQuote) → check, replace or withdraw |
| Resolve a stuck checkout | Open exception → see evidence and consequences → record completion or confirm no purchase (resolveException, confirmRedemption, releaseReservation) |
| Import | Choose file → map columns → row-level preview → create draft (previewImport, applyImport, getJob) → normal review |

A multi-step journey shows progress, keeps entered values when moving back and resumes from the saved draft.

### 6.6 Feedback, errors and accessibility

| Situation | Behaviour |
|---|---|
| Loading | Skeleton in the final layout; controls that depend on it are disabled with a reason |
| Saving or publishing | Button shows progress and cannot repeat; success states what changed and when it takes effect |
| Validation | On leaving a field and on submit; message beside the field saying how to fix it, with a linked summary for several errors |
| Conflict | Show what changed and by whom where permitted; keep the user's edits for comparison and reapplication |
| Unknown outcome | State that it may or may not have happened; *Check status* reads the original operation; no blind retry |
| Unavailable or partial | Name the affected function and what still works; never present old figures as current |
| Empty or filtered empty | Distinguish *nothing yet* from *no matches*, with *Clear filters* |
| Irreversible action | Confirmation naming record, effect, time and what will not change; initial focus on the safe choice |
| Session, group or access change | Clear protected content, explain, and return to a permitted view |

Meet WCAG 2.2 AA. Every journey works by keyboard alone; the entry table supports arrow-key movement, Enter to edit and Escape to cancel, with an equivalent form. Charts and meters have text or table equivalents. Announce totals, save results and job progress without moving focus; restore focus after dialogs. Targets are at least 44 × 44 CSS pixels where possible. Unsaved edits prompt before leaving. Lists keep filters and position on return, links are deep-linkable without personal data, and no amount or buyer reference appears in a page title or URL. An expiry is shown with its time and zone, is never conveyed by a moving countdown alone and warns before a firm quote lapses.

### 6.7 Help and internationalisation

Settings are edited through Configuration's interface. Reports and audit records are linked, not duplicated.

**Help.** Pricing supplies native help under ADR-0011, contextual to screens, fields and error codes and filtered by permission: getting started, price books and charge models, tax basis and schedules, publishing and corrections, how a price is chosen and stacked, promotions and codes, quote kinds and expiry, reservations, sharing, prior-price evidence, import and export, external sources, privacy and retention, operator recovery and error guidance. Essential instructions and examples appear on the screen itself; Help adds depth. The root `CONTRACT.md` and developer documentation give independent integration examples for each consumer journey, idempotency, uncertainty and events. Pricing maintains them with each release.

**Internationalisation.** The `pricing` message namespace supplies all labels, instructions, statuses, reasons, confirmations, errors and accessible announcements, initially `en-GB`, with key families `screen.*`, `action.*`, `field.*`, `state.*`, `reason.*`, `validation.*`, `feedback.*`, `error.*`, `help.*` and `a11y.*`. Parameters are typed, bounded values. Sentence-style builders use whole translatable patterns, not joined fragments. Negotiate BCP 47 locales with fallback to language then `en-GB`, with validated host overrides and right-to-left layout. Format money, numbers, dates and zones with CLDR; formatting never alters amounts or currency. Book, entry, rule and promotion names are seller content stored as plain text, optionally with variants by locale supplied by the seller; translation workflows belong to Localisation.

<a id="security-compliance-internationalisation-and-standards"></a>

### 6.8 Standards and legal constraints

Use [ISO 4217](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#iso-4217) currencies, [ISO 8601](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#iso-8601) time interchange, ISO 3166 markets, [BCP 47](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#bcp-47-2) locales, [UN/CEFACT Recommendation 20](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#uncefact-recommendation-20-2) unit codes where exchanged, and [Schema.org PriceSpecification](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#schemaorg-offerpricespecification) as an optional public mapping by display owners.

For UK trade, relevant duties include the [Digital Markets, Competition and Consumers Act 2024](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#uk-digital-markets-competition-and-consumers-act-2024) (including total price and mandatory charges), [CMA209](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#cma209-price-transparency-guidance), the [Price Marking Order 2004](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#price-marking-order-2004) as amended (including unit prices) and VAT rules. In the EU, [Directive 98/6/EC Article 6a](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md#eu-price-indication-directive-986ec-article-6a) governs prior prices, subject to national variations. UK and EU rules are not interchangeable. Pricing provides total and unit prices, itemised mandatory charges, tax certainty and attributable history so that the responsible owner can comply. Applicability, wording and lawfulness are determined by qualified authorities for the market and date; Pricing makes no compliance claim.

## 7. Acceptance criteria

| ID | Gate | Outcome and references | Acceptance condition |
|---|---|---|---|
| A01 | G2 | Complete contract (§§2–6) | Every operation, model, permission, error, event, setting, screen, help topic and message family exists and agrees with the root contract; no placeholder or private dependency |
| A02 | G3 | Independent use (PRI-01, PRI-06) | A consumer using only `CONTRACT.md` creates, approves and publishes a book and obtains a calculation and firm quote headlessly within the composition limit |
| A03 | G3 | Exact arithmetic (§§2.2, 2.4) | Property tests show reproducible results, component sums equal totals, no negative payable amounts, correct tier boundaries, rounding modes, inclusive and exclusive tax and residual allocation, including zero-, two- and three-decimal currencies |
| A04 | G3 | Selection (§2.4) | Agreement, restricted, general and public precedence, pinned revisions, time windows across daylight-saving changes and ambiguous definitions behave as specified; missing prices never become zero |
| A05 | G3 | Publication (§2.3) | Self-approval where separated, edits after approval, same-start races and unauthorised backdating are refused; scheduled changes apply at the instant without jobs; corrections leave earlier results intact |
| A06 | G3 | Limited offers (§2.6) | Under 100 competing requests no limit is exceeded; replay redeems once; committing holds survive expiry; late evidence, reversal and restore behave as specified |
| A07 | G3 | Quotes (§2.7) | Firm quotes are all-or-nothing, survive later publication, expire on time and fail verification after any material change; bespoke limits apply |
| A08 | G3 | Facts and sources (§§2.5, 2.9) | Self-attested, expired or unbound facts are rejected; duplicate, stale and conflicting tariff deliveries do not publish; outage never changes authority |
| A09 | G3 | Isolation (§§2.1, 4) | Direct typed and HTTP calls across tenant, group, buyer and share boundaries are denied without revealing existence; hierarchy grants nothing; revocation applies to lists, jobs, downloads and caches |
| A10 | G3 | Traceability (§§3–6) | Every route maps to one operation and its permission; every screen control calls an authorised operation; every permission protects a listed operation or Configuration setting; every dependency has a tested absent or failing mode |
| A11 | G3 | Failure and recovery (§§2.10–2.12) | Interrupted commands, jobs and relay resume without duplicate effects; unknown outcomes are reconcilable; required audit failure blocks high-risk change |
| A12 | G3 | Privacy and security (§4) | No rules, codes, personal data or secrets in errors, logs or events; code guessing and oversized input are limited; disposition honours holds |
| A13 | G3 | Performance (§2.13) | Reference workload meets targets with limits enforced and no loss of correctness |
| A14 | G3 | History and exchange (§§2.8, 2.9) | As-at and known-at answers are reproducible; incomplete prior-price coverage is labelled; export and import round-trip into drafts with identical prices |
| A15 | G3 | Presentation, help and messages (§6) | Each §6.5 journey works by keyboard and touch at 320, 768, 1440 and 1920 CSS pixels and in a narrow container, in light, dark and high-contrast themes, with no serious or critical accessibility finding |
| A16 | G4 | Real composition (§5) | Real IAM, Clock, Configuration, Audit and persistence, plus selected providers, complete basket-to-order pricing with holds, partial return allocation and billing rating, including provider outages and restart |
| A17 | G3 | Usability and visual quality (§§6.1–6.4) | At least five first-time users attempt, without coaching: publish a first price, schedule a change, build a two-for-one offer, issue a firm quote and explain its total. At least four complete each task, none publishes or withdraws anything unintentionally, and resulting defects are resolved. The owner approves the composed screens against §6.2 and the reference workspaces |

No conceptual Pricing decision remains open. Qualified tax, legal and retention facts for each market are deployment inputs, and affected modes remain unavailable without them.


## 8. Normative TypeScript and transport declarations (target v1)

The following declarations are the public shapes, not code supplied by this repository. The behavioural rules in §§1–7 apply to every call. All fields are required unless marked optional. All arrays are readonly on input and output; replace rather than mutate revisions. IDs are opaque UUID strings, not access tokens. External references have an owner, type, opaque identifier and optional source revision; their scope is independently resolved by the trusted caller and verified, never inferred from ID format. Use a canonical ISO 8601 UTC instant with six fractional digits; decimal strings are base ten without exponent, leading plus, redundant leading zeros or negative zero. Decimal input limits follow §2.13 and §2.14. Money always identifies ISO 4217 currency. No implicit conversion. Closed object schemas reject unknown fields at all levels; unions are selected by their discriminant; arrays and strings are bounded by §§2.13–2.14, with 128 characters for unqualified references, 2,000 for reasons and 1–128 safe ASCII characters for keys. Reject duplicate JSON properties, non-finite values, excessive nesting (32), non-UTF-8 and malformed enumeration values. Optional values are omitted, except expressly nullable tax and gross.

```ts
export type Id = string
export type Instant = string
export type Decimal = string
export type Currency = string
export type Ref = {owner:string; type:string; id:string; revision?:string}
export type Scope = {installationId:string; tenantId:string; ownerGroupId:string}
export type Caller = {scope:Scope; actor:Ref; correlationId:string; purpose:string;
  deadline:Instant; signal?:AbortSignal}
export type PublicCaller = {scope:Scope; correlationId:string; deadline:Instant}
export type Money = {amount:Decimal; currency:Currency}
export type Command = {idempotencyKey:string}
export type Change = Command & {expectedRevision:number}
export type Meta = {id:Id; scope:Scope; revision:number; createdAt:Instant;
  updatedAt:Instant; createdBy:Ref; updatedBy:Ref}
export type Problem = {type:string; title:string; status:number; code:`pricing.${string}`;
  messageKey:`pricing.error.${string}`; correlationId:string;
  field?:string; retry:'no'|'yes'|'conditional'|'unknown'; retryAfterSeconds?:number}
export type Query<T> = {asOf:Instant; certainty:'complete'|'partial';
  reasons:readonly string[]; freshness:readonly Freshness[]; value:T}
  | {asOf?:Instant; certainty:'unavailable'; reasons:readonly string[]; error:Problem}
export type Result<T> = {operationId:Id; recordedAt:Instant; outcome:'committed'; value:T}
  | {operationId?:Id; recordedAt?:Instant; outcome:'not-committed'; error:Problem}
  | {operationId:Id; recordedAt:Instant; outcome:'pending'|'unknown'; error?:Problem}
export type Freshness = {source:Ref; observedAt:Instant; validUntil?:Instant; stale:boolean}
export type Page<T> = {items:readonly T[]; nextCursor?:string}
export type Filters = {cursor?:string; limit?:number; codePrefix?:string; namePrefix?:string;
  quoteNumber?:string; state?:string; audience?:Audience['kind']; currency?:Currency;
  offer?:OfferRef; buyer?:Ref; consumer?:Ref; from?:Instant; until?:Instant;
  kind?:string; pendingState?:RevisionState; sort?:'name'|'code'|'updated'|'effective'|'expiry';
  direction?:'asc'|'desc'}
export type Audience = {kind:'public'|'general'} | {kind:'restricted'; eligibilityKind:string}
  | {kind:'agreement'; buyer:Ref; agreement:Ref}
export type OfferRef = {ownerKind:string; id:string; offerKey?:string; revision?:string}
export type BookHeader = {code:string; name:string; description?:string; seller:Ref;
  currency:Currency; audience:Audience}
export type Book = Meta & BookHeader & {state:'active'|'suspended'|'archived'}
export type Tax = {basis:'not-chargeable'; mode:'not-chargeable'; reason:string}
  | {basis:'inclusive'|'exclusive'; mode:'schedule'; scheduleId:Id}
  | {basis:'inclusive'|'exclusive'; mode:'external'; bindingId:Id}
export type BookSettings = {tax:Tax; markets:readonly string[]; channels:readonly string[];
  priority:number; roundingMode:'half-up'|'half-even'|'up'|'down';
  taxRounding:'line'|'document'; mayExceedGeneral:boolean}
export type Tier = {from:Decimal; until?:Decimal; rate?:Decimal; flatAmount?:Decimal}
export type Model = {kind:'flat'|'per-unit'; amount:Decimal}
  | {kind:'package'; amount:Decimal; packageQuantity:Decimal}
  | {kind:'volume'|'graduated'|'stairstep'; tiers:readonly Tier[]}
export type BillingBasis = {kind:'one-off'} | {kind:'usage'; unit:string}
  | {kind:'recurring'; interval:'day'|'week'|'month'|'year'; count:number;
    phases:readonly {intervals:number; amount:Decimal}[]}
export type Condition = {kind:'quantity'; minimum?:Decimal; maximum?:Decimal}
  | {kind:'market'|'channel'; values:readonly string[]}
  | {kind:'weekly'; zone:string; weekdays:readonly (1|2|3|4|5|6|7)[];
    from:string; until:string}
  | {kind:'dates'; zone:string; from:string; until:string}
export type Entry = {id:Id; offer:OfferRef; description:string; unit:string; model:Model;
  minimum?:Decimal; maximum?:Decimal; floor?:Decimal; setupFee?:Decimal;
  billing:BillingBasis; taxCategory?:string; conditions:readonly Condition[]; priority:number}
export type Selection = {offers?:readonly OfferRef[]; books?:readonly Id[];
  markets?:readonly string[]; channels?:readonly string[]; audience?:Audience}
export type Benefit = {kind:'percentage'; percent:Decimal}
  | {kind:'amount'|'fixed-unit-price'; amount:Money}
  | {kind:'buy-n-get-m'; buy:Decimal; get:Decimal; discountPercent:Decimal}
  | {kind:'waive-fee'; feeId:Id}
export type PromotionCondition = {kind:'minimum-quantity'; quantity:Decimal}
  | {kind:'minimum-subtotal'; subtotal:Money} | {kind:'required-offers'; offers:readonly OfferRef[]}
  | {kind:'first-use'} | {kind:'coupon'; codeRequired:true}
export type Adjustment = {id:Id; kind:'discount'|'surcharge'|'fee'; phase:'contract'|'eligibility'|'promotion';
  benefit:Benefit; scope:Selection; conditions:readonly (Condition|PromotionCondition)[];
  stackingGroup?:string; exclusive:boolean; priority:number; label:string}
export type BookContent = {settings:BookSettings; entries:readonly Entry[]; rules:readonly Adjustment[]}
export type RevisionState = 'draft'|'submitted'|'approved'|'rejected'|'discarded'|'published'
export type Finding = {field:string; code:string; severity:'error'|'warning'}
export type Revision<T> = Meta & {parentId:Id; number:number; state:RevisionState; basedOn?:Id;
  changeNote:string; contentDigest:string; submittedBy?:Ref; approvals:readonly Ref[];
  procedureRef?:Ref; content:T; findings:readonly Finding[]}
export type Publication = Meta & {parentId:Id; revisionId:Id|null; effectiveFrom:Instant;
  recordedAt:Instant; publisher:Ref; correctionReason?:string; cancelledAt?:Instant}
export type Difference = {entryId:Id; before?:Entry; after?:Entry}
export type Impact = {changes:readonly Difference[]; largeMovements:readonly Id[];
  affectedQuotes:readonly Id[]; affectedDecisions:readonly Id[]; nextCursor?:string}
export type BookView = {book:Book; timeline:Page<Publication>; warnings:readonly string[]}
export type ShareInput = {recipientGroupId:Id; level:'use'|'view'; expiresAt?:Instant}
export type Share = Meta & ShareInput & {bookId:Id; revokedAt?:Instant}
export type TaxRow = {category:string; treatment:'standard'|'zero-rated'|'exempt'|'out-of-scope';
  rate:Decimal}
export type TaxContent = {name:string; jurisdiction:string; rows:readonly TaxRow[];
  sourceCitation:string; reviewDue:Instant}
export type TaxSchedule = Meta & {name:string; jurisdiction:string; revisions:Page<Revision<TaxContent>>}
export type PromotionContent = {name:string; scope:Selection; from:Instant; until:Instant;
  benefit:Benefit; conditions:readonly PromotionCondition[]; stackingGroup?:string;
  exclusive:boolean; priority:number; activation:'automatic'|'public-code'|'issued-code';
  publicCode?:string; limits:{total?:number; perSubject?:number; value?:Money};
  restoreOnReversal:boolean}
export type Promotion = Meta & {name:string; state:'scheduled'|'active'|'paused'|'ended'|'exhausted';
  revisions:Page<Revision<PromotionContent>>}
export type Usage = {promotionId:Id; total:number; held:number; redeemed:number;
  remaining?:number; discount:readonly Money[]; remainingValue?:Money}
export type Code = {id:Id; batchId:Id; hint:string; useLimit:number; used:number;
  expiresAt?:Instant; state:'active'|'revoked'|'expired'|'exhausted'}
export type CodeBatch = {batchId:Id; count:number; issued?:readonly {id:Id; code:string}[]}
export type FactKind = 'tariff'|'eligibility'|'tax'|'rate'|'component'|'completion'
export type FactData = {kind:'eligibility'; eligibilityKind:string; eligible:boolean; allowance?:Decimal; allowanceUnit?:string}
  | {kind:'tax'; lineId:string; treatment:TaxRow['treatment']; rate?:Decimal; amount?:Money}
  | {kind:'rate'; from:Currency; to:Currency; rate:Decimal}
  | {kind:'component'; lineId:string; amount:Money; label:string}
  | {kind:'completion'; commitment:Ref; outcome:'committed'|'not-committed'|'returned'|'cancelled';
    occurredAt:Instant}
  | {kind:'tariff'; bookId:Id; revision:Ref}
export type Fact = {issuer:Ref; subject:Ref; scope:Scope; reference:Ref; revision:string;
  observedAt:Instant; validUntil:Instant; status:'verified'|'refused'|'unknown'|'unavailable';
  digest:string; data:FactData}
export type PriceLine = {lineId:string; offer:OfferRef; quantity:Decimal; unit:string; serviceTime?:Instant}
export type BespokeLine = {lineId:string; description:string; quantity:Decimal; unit:string;
  amount:Money; taxCategory:string; serviceTime?:Instant}
export type Calculation = {seller:Ref; buyer?:Ref; consumer?:Ref; agreement?:Ref; currency:Currency;
  market?:string; channel?:string; pricingInstant?:Instant; pinnedRevision?:Id;
  lines:readonly PriceLine[]; codes?:readonly string[]; facts?:readonly Fact[]}
export type Component = {type:'base'|'adjustment'|'fee'|'tax'|'rounding'; amount:Money;
  taxTreatment?:TaxRow['treatment']|'unknown'; rate?:Decimal; rule?:Ref; label:string}
export type Priced = {lineId:string; offer?:OfferRef; description:string; unit:string; quantity:Decimal;
  serviceTime?:Instant; entry?:Ref; priceRevision?:Ref; bespokeAuthor?:Ref;
  components:readonly Component[]; net:Money; tax:Money|null; gross:Money|null;
  taxCertainty:'determined'|'unknown'; restrictions:readonly string[]; billing?:BillingBasis}
export type LineOutcome = {status:'priced'; line:Priced} |
  {status:'unpriced'; lineId:string; code:string; reasons:readonly string[]}
export type CalculationResult = {seller:Ref; currency:Currency; pricingInstant:Instant;
  lines:readonly LineOutcome[]; totals:{net:Money; tax:Money|null; gross:Money|null}|null;
  revisions:readonly Ref[]; rejectedPromotions:readonly {reference?:Ref; reason:string}[];
  certainty:'complete'|'partial'|'unavailable'; reasons:readonly string[];
  engineVersion:string; pinnedHistoric:boolean; subjectToAvailability:boolean;
  commercial:CommercialPricingFacetV1.CommercialCalculation}
export type Decision = Meta & {calculation:CalculationResult; consumer:Ref; digest:string;
  commercial:CommercialPricingFacetV1.CommercialDecision}
export type Quote = Meta & {number:string; kind:'indicative'|'firm';
  state:'held'|'indicative'|'firm'|'expired'|'superseded'|'withdrawn';
  buyer?:Ref; consumer?:Ref; agreement?:Ref; sourceOwners:readonly Scope[];
  calculation:CalculationResult|null; digest:string; validUntil?:Instant; supersedes?:Id;
  reasons:readonly string[]; reservations:readonly Id[];
  commercial:CommercialPricingFacetV1.CommercialQuote}
export type QuoteInput = Omit<Calculation,'lines'> & {kind:'indicative'|'firm';
  lines:readonly (PriceLine|BespokeLine)[]; supersedes?:Id}
export type VerifyInput = {quoteId:Id; digest:string; seller:Ref; buyer?:Ref; consumer?:Ref;
  agreement?:Ref; lines:readonly PriceLine[]; currency:Currency; market?:string; channel?:string}
export type Verification = {valid:boolean; reasons:readonly string[]; asOf:Instant}
export type Allocation = {parts:readonly {partId:string; quantity:Decimal; components:readonly Component[];
  net:Money; tax:Money|null; gross:Money|null}[]}
export type ReserveInput = {promotionId:Id; code?:string; subject?:Ref; consumer:Ref;
  quoteId?:Id; quantity:Decimal; discount:Money; holdSeconds:number}
export type Reservation = Meta & Omit<ReserveInput,'code'|'holdSeconds'> & {promotionRevision:Ref;
  state:'held'|'committing'|'redeemed'|'released'|'expired'|'reversed'; expiresAt:Instant;
  commitment?:Ref; evidence?:Ref; restored:boolean}
export type Advertisement = {offer:OfferRef; channel:string; market:string; amount:Money;
  from:Instant; until?:Instant}
export type History = {periods:readonly {from:Instant; until?:Instant; recordedAt:Instant;
  price:Money|null; source:Ref; revision:Ref}[]; nextCursor?:string}
export type PriorPrice = {lowest:Money|null; sources:readonly Ref[]; coverage:'complete'|'partial'|'unavailable';
  from:Instant; until:Instant}
export type Evidence = {resultId:Id; calculation:CalculationResult; facts:readonly Fact[];
  appliedRules:readonly Ref[]; rejectedRules:readonly {rule:Ref; reason:string}[];
  digest:string; rounding:readonly {lineId:string; original:Money; rounded:Money}[]}
export type ImportInput = {bookId:Id; format:'json'|'csv'; content:string;
  mapping?:readonly {column:string; field:string}[]; replace:boolean}
export type ImportPreview = {id:Id; digest:string; additions:number; changes:number;
  omissions:number; rows:readonly {row:number; findings:readonly Finding[]}[]; expiresAt:Instant}
export type ExportInput = {selection:Filters; content:'price-books'|'tax-schedules'|'promotions'|'quotes'|'history';
  format:'json'|'csv'|'document'}
export type Job = Meta & {kind:'import'|'export'|'disposition';
  state:'queued'|'running'|'cancel-requested'|'completed'|'partial'|'failed'|'cancelled'|'uncertain';
  completed:number; total?:number; checkpoint?:string;
  manifest:readonly {item:string; outcome:'applied'|'rejected'|'uncertain'; code?:string}[];
  expiresAt?:Instant}
export type ExportFile = {name:string; mediaType:string; digest:string;
  length:number; bytes:Uint8Array; expiresAt:Instant}
export type SourceBinding = {kind:FactKind; issuer:Ref; books:readonly Id[];
  maximumStalenessSeconds:number; autoPublish:boolean; changeThresholdPercent:Decimal;
  epoch:number}
export type TariffDelivery = {sourceRevision:string; effectiveFrom:Instant;
  coverage:'complete'|'incremental'; bookId:Id; content:BookContent; digest:string}
export type Intake = {status:'accepted'|'duplicate'|'quarantined'; reference:Ref; reason?:string}
export type Exception = Meta & {kind:string; target:Ref; status:'open'|'resolved';
  reason:string; resolution?:Ref}
export type Health = {ready:boolean; modes:readonly {mode:string; ready:boolean; reason?:string}[];
  backlog:number; sourceAge:readonly {bindingId:Id; seconds:number}[]}
export type Disposition = {subject?:Ref; records?:readonly Ref[]; authority:Ref}
export type DispositionImpact = {affected:number; retained:number; blocked:number;
  outcome:'complete'|'partial'|'unavailable'; digest:string}
export type ReportQuery = {measure:'price-changes'|'approval-time'|'quotes'|'unpriced'|'holds'|
  'redemptions'|'reversals'|'discount-value'|'exceptions'; from:Instant; until:Instant;
  dimensions:readonly ('period'|'book'|'promotion'|'currency'|'market'|'channel')[];
  checkpoint?:string}
export type Report = {cutoff:Instant; completeness:'complete'|'partial'|'unavailable';
  rows:readonly {dimensions:readonly {key:string; value:string}[];
    count?:number; value?:Money; seconds?:Decimal}[]; checkpoint?:string}
export type EventName = 'price-book-published'|'price-book-stopped'|'price-book-corrected'|
 'price-book-state-changed'|'share-changed'|'tax-schedule-published'|'promotion-changed'|
 'promotion-exhausted'|'quote-issued'|'quote-expired'|'quote-withdrawn'|'quote-superseded'|
 'reservation-held'|'reservation-released'|'redemption-confirmed'|'redemption-reversed'|
 'source-quarantined'|'exception-raised'|'disposition-completed'
export type PricingEvent = {id:Id; type:`pricing.${EventName}`; version:1; scope:Scope;
  aggregate:Ref; revision:number; sequence:number; effectiveAt:Instant; recordedAt:Instant;
  correlationId:string; causationId?:Id; payload:{state?:string; references:readonly Ref[]}}
```

Tier validation is model-specific: volume requires rate only, graduated requires rate and may include a flat amount, stairstep requires flatAmount only. Quantity and date intervals are lower inclusive, upper exclusive. Weekly civil boundaries are interpreted by Clock, not the client's zone. Component signs express additions and discounts; final amounts are non-negative. Firm results must have a priced result for every line and determined tax; held quotes have no promised calculation. Full trace, code digests, confidential scope references and rules are never returned through public price queries or own-subject quote views. Those use a projection of the same results, with absent confidential fields rather than fabricated values; see the projection below.

```ts
export type DisplayLine = Pick<Priced,'lineId'|'offer'|'description'|'quantity'|'unit'|'net'|'tax'|'gross'|'taxCertainty'|'restrictions'|'billing'> &
 {components:readonly Pick<Component,'type'|'amount'|'taxTreatment'|'rate'|'label'>[]}
export type DisplayResult = Pick<CalculationResult,'currency'|'pricingInstant'|'totals'|'certainty'|'reasons'|'subjectToAvailability'> &
 {lines:readonly ({status:'priced';line:DisplayLine}|{status:'unpriced';lineId:string;code:string;reasons:readonly string[]})[]}
export type QuoteView = {id:Id; number:string; kind:Quote['kind']; state:Quote['state'];
  calculation:DisplayResult|null; validUntil?:Instant; digest:string; reasons:readonly string[]}
export type QuoteRead = {audience:'staff'; quote:Quote} | {audience:'own'; quote:QuoteView}
export type Read<I,O> = (caller:Caller,input:I)=>Promise<Query<O>>
export type Write<I,O> = (caller:Caller,input:I & Command)=>Promise<Result<O>>
export type Mutate<I,O> = (caller:Caller,input:I & Change)=>Promise<Result<O>>
export type IdInput = {id:Id}
export type Reason = {reason:string}
export type Start = {effectiveFrom:Instant; reason?:string}
export type Review = {decision:'approve'|'reject';reason?:string}
export type Revise<T> = {content:T;changeNote:string;basedOn?:Id}
export type RevisionEdit = {rid:Id; settings?:BookSettings; changeNote?:string;
  changes:readonly ({action:'put';entry:Entry}|{action:'remove';entryId:Id}|
  {action:'put-rule';rule:Adjustment}|{action:'remove-rule';ruleId:Id})[]}
export interface PricingService {
 listPriceBooks:Read<Filters,Page<Book>>; getPriceBook:Read<IdInput & Filters,BookView>
 createPriceBook:Write<BookHeader,Book>; updatePriceBook:Mutate<IdInput & Partial<BookHeader>,Book>
 setPriceBookState:Mutate<IdInput & Reason & {action:'suspend'|'resume'|'archive'},Book>
 listShares:Read<IdInput & Filters,Page<Share>>
 setShare:Mutate<IdInput & ShareInput,Share>
 revokeShare:Mutate<IdInput & {recipientGroupId:Id} & Reason,Share>
 createRevision:Mutate<IdInput & {basedOn?:Id;changeNote:string;settings:BookSettings},Revision<BookContent>>
 editRevision:Mutate<RevisionEdit,Revision<BookContent>>
 discardRevision:Mutate<{rid:Id} & Reason,Revision<BookContent>>
 adjustRevision:Mutate<{rid:Id;selection:Selection;change:{kind:'percentage'|'amount';value:Decimal}}, {revision:Revision<BookContent>;impact:Impact}>
 getRevision:Read<{rid:Id} & Filters,{revision:Revision<Omit<BookContent,'entries'>>;entries:Page<Entry>}>
 compareRevisions:Read<{rid:Id;against:Id} & Filters,Impact>
 submitRevision:Mutate<{rid:Id},Revision<BookContent>>
 returnRevision:Mutate<{rid:Id} & Reason,Revision<BookContent>>
 decideRevision:Mutate<{rid:Id} & Review,Revision<BookContent>>
 publishRevision:Mutate<{rid:Id} & Start,{publication:Publication;impact:Impact}>
 previewPublication:Read<{rid:Id} & Start & Filters,Impact>
 stopPricing:Mutate<IdInput & Start & Reason,Publication>
 cancelPublication:Mutate<{pid:Id} & Reason,Publication>
 listTaxSchedules:Read<Filters,Page<TaxSchedule>>
 getTaxSchedule:Read<IdInput & Filters,TaxSchedule>
 createTaxSchedule:Write<Revise<TaxContent>,TaxSchedule>
 reviseTaxSchedule:Mutate<IdInput & Revise<TaxContent> & {rid?:Id},Revision<TaxContent>>
 submitTaxSchedule:Mutate<IdInput & {rid:Id},Revision<TaxContent>>
 decideTaxSchedule:Mutate<IdInput & {rid:Id} & Review,Revision<TaxContent>>
 publishTaxSchedule:Mutate<IdInput & {rid:Id} & Start,Publication>
 listPromotions:Read<Filters,Page<Promotion>>
 getPromotion:Read<IdInput & Filters,Promotion>
 getPromotionUsage:Read<IdInput,Usage>
 createPromotion:Write<Revise<PromotionContent>,Promotion>
 revisePromotion:Mutate<IdInput & Revise<PromotionContent> & {rid?:Id},Revision<PromotionContent>>
 submitPromotion:Mutate<IdInput & {rid:Id},Revision<PromotionContent>>
 decidePromotion:Mutate<IdInput & {rid:Id} & Review,Revision<PromotionContent>>
 publishPromotion:Mutate<IdInput & {rid:Id} & Start,Publication>
 controlPromotion:Mutate<IdInput & Reason & {action:'pause'|'resume'|'end'},Promotion>
 issueCodes:Mutate<IdInput & {count:number;useLimit:number;expiresAt?:Instant},CodeBatch>
 listCodes:Read<IdInput & Filters,Page<Code>>
 revokeCodes:Mutate<IdInput & Reason & {batchId?:Id;codeIds?:readonly Id[]},Page<Code>>
 queryPrices:(caller:Caller|PublicCaller,input:Calculation)=>Promise<Query<DisplayResult>>
 calculatePrice:Read<Calculation,CalculationResult>
 calculatePrices:Read<{requests:readonly Calculation[]},readonly Query<CalculationResult>[]>
 simulatePrice:Read<Calculation & {draftRevision?:Id;hypotheticalFacts?:readonly Fact[]},Evidence>
 recordPriceDecision:Write<Calculation & {consumer:Ref},Decision>
 getPriceDecision:Read<IdInput,Decision>
 issueQuote:Write<QuoteInput,Quote>
 getQuote:Read<IdInput,QuoteRead>
 listQuotes:Read<Filters,Page<QuoteRead>>
 verifyQuote:Read<VerifyInput,Verification>
 allocateAmounts:Read<{resultId:Id;lineId:string;parts:readonly {partId:string;quantity:Decimal}[]},Allocation>
 withdrawQuote:Mutate<IdInput & Reason,Quote>
 reserveRedemption:Write<ReserveInput,Reservation>
 getReservation:Read<IdInput,Reservation>
 listReservations:Read<Filters,Page<Reservation>>
 markCommitting:Mutate<IdInput & {consumer:Ref;commitment:Ref},Reservation>
 releaseReservation:Mutate<IdInput & Reason & {consumer:Ref;evidence?:Fact},Reservation>
 confirmRedemption:Mutate<IdInput & {evidence:Fact},Reservation>
 reverseRedemption:Mutate<IdInput & {evidence:Fact},Reservation>
 getPriceHistory:Read<{offer:OfferRef;currency:Currency;market?:string;channel?:string;
  asAt:Instant;knownAt:Instant} & Filters,History>
 getPriorPrice:Read<{offer:OfferRef;currency:Currency;market:string;channel:string;
  asAt:Instant;windowDays?:number},PriorPrice>
 recordAdvertisement:Write<Advertisement,Meta & Advertisement>
 getEvidence:Read<{resultId:Id},Evidence>
 previewImport:Write<ImportInput,ImportPreview>
 applyImport:Mutate<IdInput & {digest:string},Job>
 startExport:Write<ExportInput,Job>
 downloadExport:Read<IdInput,ExportFile>
 getJob:Read<IdInput,Job>
 cancelJob:Mutate<IdInput & Reason,Job>
 listSourceBindings:Read<Filters,Page<Meta & SourceBinding>>
 putSourceBinding:Write<IdInput & SourceBinding & {expectedRevision?:number},Meta & SourceBinding>
 changeSourceAuthority:Mutate<IdInput & Reason & {cutover:Instant;mapping:readonly {external:string;local:Id}[]},Meta & SourceBinding>
 submitSourceTariff:Write<IdInput & TariffDelivery,Intake>
 submitSourceFact:Write<IdInput & {fact:Fact},Intake>
 listExceptions:Read<Filters,Page<Exception>>
 resolveException:Mutate<IdInput & Reason & {action:'confirm-redemption'|'release'|'quarantine'|'reconcile';evidence:Fact},Exception>
 getOperation:Read<IdInput,Result<unknown>>
 getHealth:Read<Record<string,never>,Health>
 previewDisposition:Read<Disposition,DispositionImpact>
 executeDisposition:Write<Disposition & {previewDigest:string},Job>
 queryReportSource:Read<ReportQuery,Report>
 runDueWork:(caller:Caller,input:{maxItems:number})=>Promise<Query<{processed:number;remaining:boolean}>>
 relayOutbox:(caller:Caller,input:{maxItems:number})=>Promise<Query<{processed:number;remaining:boolean}>>
 getReadiness:()=>Promise<Health>
 shutdown:(options:{deadline:Instant})=>Promise<{checkpointed:boolean}>
}
```

A reading of an operation receipt contains precisely the original result union and operation-specific value, selected by the recorded operation type; `unknown` is a type parameter for that heterogeneous lookup, never an arbitrary payload. Unknown command outcomes are resolved using the original key/operation and not resent with a new key. `Write` and `Mutate` are server-only. A new source binding accepts no expected revision; replacement requires one. Revisions and entries in large administrative responses are paginated using getRevision; command responses may include the persisted complete bounded revision. All mutating calls require qualified current authority. A caller object is constructed by the composed trusted resolver, not accepted from HTTP or untrusted code.

### 8.1 HTTP serialisation

§3.2 is the operation-to-route catalogue; ellipses repeat the preceding resource prefix. All routes use /api/pricing/v1 and literal path parameters map to the named scalar input, including group → recipientGroupId, id → id (quote verification → quoteId), rid → rid and pid → pid. GET takes query fields only; nested reference/filter fields are JSON strings; reject duplicates and conflicting path/query/body keys. POST, PATCH and PUT accept JSON objects matching the operation input omitting path fields, command key and expected revision. Idempotency-Key is required on Write/Mutate, If-Match is a quoted positive decimal revision on Mutate and on binding replacement. Server reconstructs canonical input from these values. Import uses one UTF-8 JSON or CSV file and metadata encoded in multipart form, bounded to 10 MiB; normalise to ImportInput. Download returns bytes with validated Content-Type, attachment file name and content digest; no credential or public reusable file URL. All other successful responses are JSON Query or Result envelopes. Failed HTTP calls use application/problem+json (Problem, with operationId/outcome extensions when known); HTTP 202 returns the pending Result or job receipt. HTTP 401 is absent authentication, 403 insufficient authority/assurance where safely distinguishable, 404 hidden or absent, 412 stale revision, 409 other state/semantic conflict, 413 body limit, 429 throttle with Retry-After, 503 required provider unavailable. Invalid input is 400. Reads and calculations are 200; create 201; job start 202. The HTTP adapter never accepts Caller, scopes or evidence authority headers from the browser, and cancellation does not imply rollback.

For tax and promotion revise routes POST creates a copied or new revision and PATCH updates the named rid in the input; submission is POST /tax-schedules/:id/revisions/submission and /promotions/:id/revisions/submission with rid; decisions and publications use the resource :id path and rid in JSON. Share path group is mandatory. Report queries expose only allowed dimensions. Public price queries through the host reject a request for private books, private facts, pinning or hypothetical context; the public result is never a raw CalculationResult.

### 8.2 Package and resource surface

Target package @nuxt-layers/pricing, compatibility 1, package version 1.0.0-target. Headless TypeScript/Node server runs without framework, UI or Theme Manager; browser imports only safe data shapes, error/catalogue definitions and optional presentation. Explicit entry points:

| Export | Surface |
|---|---|
| . | composePricing and server-only PricingService |
| ./contracts | Types above, contractVersion (1), pricingSchemas (operation name → closed serialisable input and result schemas), pricingPermissions, pricingErrorCatalogue, pricingSettingDeclarations, pricingEventNames |
| ./nuxt | Optional Nuxt layer contribution; routes, components, server binding and resources |
| ./presentation | Six components below and their typed props and emitted events |
| ./help | Scoped native help topic catalogue in §6.7 |
| ./i18n | pricing namespace message catalogue, en-GB baseline |

Target server composition accepts a trusted database connection resource, provider binding set (§9), a resolver that independently establishes caller authority from server request/workload and validated mode selection. It checks readiness before admitting operations and returns the service, versioned declarations, readiness and shutdown; repeated composition for the same instance must not duplicate registrations, migrations or routes. The host supplies credentials, not price rules, schemas or business logic. The headless API is never a browser-callable plugin. Nuxt host extends the optional entry point, installs compatible peers and registers the same composed server service once; disabling presentation removes UI routes but not explicitly enabled authorised API routes. Host controls base route placement, shell and branding. In a released package, install with pnpm add @nuxt-layers/pricing; no package or runnable example exists today. The target integration outline is one call to composePricing with selected host bindings, not host-side rule composition.

```ts
export type PresentationEvent = {kind:'navigate';route:string} |
 {kind:'select';reference:Ref} | {kind:'refresh';operation:string}
export type ComponentProps = {
 PricingPriceBreakdown:{result:DisplayResult}
 PricingQuoteView:{quote:QuoteView}
 PricingPriceBookEditor:{bookId:Id;revisionId:Id}
 PricingOfferBuilder:{promotionId?:Id;revisionId?:Id}
 PricingQuoteBuilder:{seller:Ref;currency:Currency;buyer?:Ref}
 PricingExceptionList:{filters:Filters}
}
```

All six components emit navigate, select and refresh with the corresponding typed payload; no privileged custom slot, no imperative price API or private store. Read-only components emit navigation/selection only; editor and builder actions call §3.2 operations through the authorised host-bound adapter (not an arbitrary caller prop); no component owns pricing calculations. Default slot only for harmless host-provided heading/adjacent layout, never permits replacement of security or mandatory totals. Use §6.3 screens, §6.5 action map and §6.6 feedback. The adapter maps UI form state to the typed request, clears protected state on scope/access change and does not expose any bearer credential.

### 8.3 Consumer examples (contract only)

A seller creates a book, creates a revision, adds entries, submits, receives a separate qualified approval where required, then publishes. A buyer-facing host calls queryPrices with trusted public seller selection and never displays an absent result as zero. Checkout partitions by seller, calls calculatePrices, then issueQuote with a stable key; record and read the durable quote, verifyQuote against the exact selection and digest, markCommitting for each limited hold before irreversible commitment, and confirmRedemption only with qualified Order completion evidence. On unknown, reconcile getOperation; release only when non-commitment is established. Order uses allocateAmounts for partial fulfilment and retains original prices. Billing supplies rating-period aggregate quantity and pinned revision to recordPriceDecision; it owns charges. These examples require the signatures above, and no reading of internal state.

An independent substitute implements the same service and closed schemas, permissions, scope checks, fake qualified time, deterministic arithmetic and publication selection, atomic budget transitions, immutable history, idempotency, provider invalidity, certainty, expiry, job and outbox behaviour. Isolate substitutes from production resource registration. Simulate unknown outcome and reconcile original identity, rejected approvals and stale revision, source outage, guest filtering, shared-book revocation and budget contention. No mock may grant default access or bypass mandatory providers in production.

### 8.4 Commercial consumer projection (v1)

The canonical Pricing-owned projection is an additive typed projection of the approved price-decision, quote and promotion-redemption interfaces. It does not introduce a new operation, permission, price owner or HTTP route. All methods delegate to the same PricingService operations and apply the same permissions and state machine. The root server package additionally exposes bindCommercialPricing(service: PricingService): CommercialPricingFacetV1.Service; the adapter and all exact aggregates belong to Pricing, not host or consumer. Consumers use only its documented surface. No private rule disclosure, extra authority, alternate arithmetic or new quote state. Old Subscription facet and existing operation names/results remain compatible.

```ts
export namespace CommercialPricingFacetV1 {
 export type CommercialLine = {
  lineId:string;offer?:OfferRef;quantity:Decimal;unit:string;unitPrice:Money|null;
  subtotal:Money|null;discount:Money|null;mandatoryFees:Money|null;net:Money|null;tax:Money|null;total:Money|null;
  components:readonly Pick<Component,'type'|'amount'|'taxTreatment'|'rate'|'label'>[];
  priceRevision?:Ref;restrictions:readonly string[]
 }
 export type CommercialCalculation = {
  seller:Ref;currency:Currency;lines:readonly CommercialLine[];
  unpriced:readonly {lineId:string;code:string;reasons:readonly string[]}[];
  subtotal:Money|null;discount:Money|null;mandatoryFees:Money|null;net:Money|null;
  tax:Money|null;total:Money|null;certainty:'complete'|'partial'|'unavailable';
  observedAt:Instant;validUntil?:Instant;revisions:readonly Ref[];restrictions:readonly string[];
  subjectToAvailability:boolean
 }
 export type CommercialQuote = {quote:Ref;kind:'indicative'|'firm';state:Quote['state'];
  digest:string;buyer?:Ref;consumer?:Ref;calculation:CommercialCalculation|null;
  reservations:readonly {id:Id;revision:number;expiresAt:Instant}[];
  validUntil?:Instant}
 export type CommercialDecision = {decision:Ref;digest:string;calculation:CommercialCalculation}
 export interface Service extends Pick<PricingService,'verifyQuote'|'allocateAmounts'|'markCommitting'|
 'releaseReservation'|'confirmRedemption'|'reverseRedemption'|'getReservation'|'getOperation'|'withdrawQuote'> {
  calculatePrice:Read<Calculation,CommercialCalculation>
  issueQuote:Write<QuoteInput,CommercialQuote>
  getQuote:Read<IdInput,CommercialQuote>
  recordPriceDecision:Write<Calculation & {consumer:Ref},CommercialDecision>
  getPriceDecision:Read<IdInput,CommercialDecision>
 }
}
export declare function bindCommercialPricing(service:PricingService):CommercialPricingFacetV1.Service
```

The safe commercial projection is calculated from the same exact owner result snapshot at original operation time (not recalculated on read); the internal owner result and output types include the following fields in addition to existing ones: CalculationResult.commercial: CommercialPricingFacetV1.CommercialCalculation; Quote.commercial: CommercialPricingFacetV1.CommercialQuote; Decision.commercial: CommercialPricingFacetV1.CommercialDecision. The projection contains no recursive Pricing entity. The fields are required in target owner results and preserved in idempotent receipts. The commercial facet getQuote is for authorised consumers with quotes:view; own-subject QuoteRead continues to use the existing buyer-safe QuoteView without reservation references or confidential source fields. Never expose full proof, raw code or source-only eligibility details.

Commercial subtotal is the tax-exclusive, pre-discount base at specified quantity; discounts are positive magnitudes of the applied reduction; mandatoryFees includes all separately charged mandatory fees, surcharges and delivery amounts. Allocate floors, minimum/maximum adjustments and all rounding to the originating bucket using the same exact source component allocation, so net = subtotal - discount + mandatoryFees and total = net + tax where tax determined. UnitPrice is the actual source-qualified single uniform per-unit price, not the quotient of any total; it is null for flat/package/nonuniform tiers or when absent. Source computations, not consumer divisions, supply subtotal/discount/mandatoryFees/net/tax/total per line and at seller level. Unknown tax is null, not zero; zero only if qualified. Where inclusive tax is unresolved and the exclusive base or net cannot be determined, return null for affected projected exclusive amounts (never infer them from a gross input). All document sums include exact original rounded component portions; unknown/unpriced lines make totals incomplete (nullable), never treat partial as complete. One currency per projection. ObservedAt is the original owner observation at commitment/calculation, validUntil no later than any controlling source or quote/hold expiry; absence cannot support a firm confirmation. References carry the immutable version using the canonical owner reference and decimal revision string, with scope independently verified. A firm quote must be complete, current, all line IDs present, tax determined and all limited holds bound; no fresh pricing substituted on getQuote/verifyQuote. Alternatively consumers call original PricingService and project these same owner-produced fields. Only the consumer with permitted quote scope may receive the quote proof and reservation references; public display stays on queryPrices.

### 8.5 Pricing external operation contribution v1

Pricing owns operation request/result/evidence schemas and authority. Integrations v1 owns connector, operation dispatch, envelope, mapping and read-back, not tax interpretation or Pricing state. The following is the versioned serialisable payload for the selected operation, registered through existing Integrations.OperationDefinition and DestinationRegistration.

```ts
export namespace PricingExternalFacetV1 {
 export type TariffRequest = {kind:'tariff';bookId:Id;asAt:Instant;afterRevision?:string}
 export type TaxRequest = {kind:'tax';subject:Ref;lineId:string;jurisdiction:string;
  taxCategory:string;basis:'inclusive'|'exclusive';amount:Money;asAt:Instant}
 export type RateRequest = {kind:'rate';subject:Ref;from:Currency;to:Currency;asAt:Instant}
 export type Request = TariffRequest|TaxRequest|RateRequest
 export type TaxFact = Omit<Fact,'data'> & {data:Extract<FactData,{kind:'tax'}>}
 export type RateFact = Omit<Fact,'data'> & {data:Extract<FactData,{kind:'rate'}>}
 export type EvidencePayload = {kind:'tariff';delivery:TariffDelivery} |
  {kind:'tax';fact:TaxFact} | {kind:'rate';fact:RateFact}
 export type OperationId = 'pricing.tariff.read'|'pricing.tax.read'|'pricing.rate.read'
 export type JsonSchema = Readonly<Record<string,unknown>>
 export type Definition = {contract:{id:OperationId;version:1};owner:'pricing';
   requestSchema:JsonSchema;resultSchema:JsonSchema;evidenceSchema:JsonSchema}
 export declare const operations:readonly Definition[]
}
```

The three definitions each have one exact discriminated request schema and corresponding EvidencePayload discriminator as result and evidence schema; use Draft 2020-12, recursively closed object properties, required fields from the concrete types, optional ones omitted, type/enum/decimal/ISO/ref/size bounds in §§2 and 8, no remote references, local definitions expanded from the Pricing contract schema catalogue. Tariff payload includes the full closed TariffDelivery and BookContent shapes; incremental source revisions are reconciled under §2.9, never silently applied as a partial full revision. Tax response Fact must match subject, lineId, currency, jurisdiction/category and asAt binding from the request and qualified source, and rate/amount as required by treatment. Rate Fact must match exact pair, asAt and qualified source; rate must be positive and unexpired; no inverse or fallback invented. Register definitions once as trusted declarative contributions; only authorised selected bindings dispatch permitted operationId/version. Pricing service constructs actual Integrations OperationIntent with binding's connection, operationId, version 1, verified domain resource target/revision, qualified mapping reference/revision, request payload, deadline and the original stable command key in Integrations.Command. Require applicable integration.use and original Pricing permission; source-binding configuration is critical and cannot be altered by a workload. Remote-confirmed never enough by itself: use getReceipt evidence, verified identity, connection, operation/schema version, mapping/authority epoch, remote/source revision, current scope and freshness. No direct arbitrary HTTP endpoint or remote credentials.

Register matching typed EvidenceDeliveryV1.Destination with schemaVersion "1" and verified Pricing service identity. On deliverEvidence validate exact payload against defined schema, verify origin/scope/issuer/subject and current source binding independently; submitSourceTariff or submitSourceFact using stable key derived from evidence identity, retaining original remote revision. Project accepted/duplicate from durable matching intake to accepted disposition; quarantine/reject/conflict to durable rejected/conflict disposition with safe code; pending/unknown does not acknowledge success and relies on original identity reconciliation. Facts labelled provider-asserted are not verified merely because Integrations delivered them. Pricing owns final source authority, exact source validation, calculations and publication; no automatic provider switch.

### 8.6 Issued-code and workload boundary

Use generateUuid(4), checking ok, selected version 4, variant 2, canonical text and matching 16 bytes. This provides 122 secure random bits satisfying §2.6, without an additional dependency. Use the full canonical lowercase hyphenated UUID text as the newly issued coupon secret; never use UUID v7, a public record identity, code hint, digest-derived or truncated token. The new code and the durable code ID are separate fresh allocations. Compute the approved Cryptographic sha256-v1 digest over domain-separated canonical bound scope, promotion identity and secret; store only digest, hint (last four characters), and metadata. Match constant-time digest comparison; scope and promotion must match; exact canonical input controls lookups, no code logging or export. Atomic uniqueness by scope/promotion digest; retry a confirmed collision at most three additional times, then refuse the whole batch. On entropy, digest, validation or storage failure no partial code issuance. A repeated idempotency key returns receipt and count but no code material, as in §2.6. getOperation, logs, evidence and exports never contain plaintext codes, including after unknown outcome; only a successfully committed first issue response may expose them.

For protected machine paths preserve null human assurance, verified service standing, issuer, audience, purpose, decision and expiry; require independently authorised current scope and exact operation. RequiredAal=null is valid only for explicitly authorised eligible low/medium service operations including the proposed reservations:record_outcome in §4.1; never allow a human path without actual assurance, or any service to approve price, manage source authority or decide reversal policy. Attribute source evidence to the actual commitment authority. A verified recorded source outcome is not a human approval; attach and validate genuine procedure/human authorisation where applicable rather than inventing it. The separate machine outcome permission is a proposed architectural refinement in the linked architecture PR; until accepted, keep existing high-risk human confirm/reverse floors intact and fail affected automated intake closed.

## 9. Provider binding, composition and reconciliation

Pricing owns the receiving port below. These are **not provider exports**: the artefact owns the projection from each named owner contract and its refusal semantics; the host only supplies selected compatible provider instances and scopes. Each call is independently qualified against exact subject, action, resource, revision, issuer, purpose and validity; a missing/malformed/expired response or unverified source is not success. A provider decision never substitutes for Pricing's own state and ownership checks. Provider calls observe the caller deadline; stop admission at cancellation, preserve committed results and durable reconciliation identities. All incoming provider facts are minimum necessary. No cross-owner atomic transaction or synchronous callback to a consumer.

```ts
export type Qualified<T> = {status:'verified';value:T;source:Ref;observedAt:Instant;validUntil:Instant}
 | {status:'refused'|'unknown'|'unavailable';code:string}
export type ProviderCall<I,O> = (caller:Caller,input:I)=>Promise<Qualified<O>>
export type SqlValue = string|number|boolean|null|Uint8Array
export interface PricingSqlSession {
 query<R extends Record<string,SqlValue>>(sql:string,parameters:readonly SqlValue[]):
  Promise<{rows:readonly R[];rowCount:number}>
}
export interface PricingDatabase {
 transaction<T>(isolation:'serializable'|'repeatable-read',work:(session:PricingSqlSession)=>Promise<T>):Promise<T>
 read<T>(work:(session:PricingSqlSession)=>Promise<T>):Promise<T>
 migrate:(work:(session:PricingSqlSession)=>Promise<void>)=>Promise<void>
 diagnostic:()=>Promise<{ready:boolean;schemaVersion:string}>
 close:()=>Promise<void>
}
export type TrustedRequest = {kind:'http'|'workload';credential:unknown;correlationId:string}
export type AuthorityInput = {permission:string;resource:Ref;scope:Scope;purpose:string;requiredAal:'aal1'|'aal2'|null;
 phishingResistant:boolean;maximumAuthenticationAgeSeconds?:number}
export type AuditAssertion = {id:Id;type:string;target:Ref;action:string;outcome:string;
  reason?:string;occurredAt:Instant;correlationId:string}
export interface PricingProviders {
 authenticate:(request:TrustedRequest)=>Promise<Qualified<Caller>>
 decide:ProviderCall<AuthorityInput,{allowed:boolean;decision?:Ref}>
 clock:()=>Qualified<Instant>
 validateTime:(input:string)=>Qualified<Instant>
 civilTime:(input:{local:string;zone:string;disambiguation?:'earlier'|'later'})=>Qualified<Instant>
 settings:ProviderCall<{keys:readonly string[]},{revision:string;values:PricingSettings}>
 newId:(version?:4|7)=>Qualified<Id>
 digest:(canonicalBytes:Uint8Array)=>Promise<Qualified<string>>
 normalise:(code:string,correlationId:string)=>Problem
 audit:ProviderCall<AuditAssertion,{receipt:Ref;accepted:true}>
 product?:ProviderCall<{offer:OfferRef;unit:string;quantity?:Decimal},{offer:OfferRef;unit:string;increment:Decimal;valid:boolean;reasons:readonly string[]}>
 approval?:ProviderCall<{procedure:Ref;target:Ref;digest:string;action:string},{completed:boolean}>
 legal?:ProviderCall<{target:Ref;market?:string;action:string;category:string},{permitted:boolean;held:boolean;constraints:readonly Ref[]}>
 privacy?:ProviderCall<{target:Ref;action:'disclose'|'dispose';subject?:Ref},{permitted:boolean;held:boolean;instruction:Ref}>
 external?:ProviderCall<{binding:Ref;request:PricingExternalFacetV1.Request},PricingExternalFacetV1.EvidencePayload>
 queue?:ProviderCall<{event:PricingEvent},{custody:Ref;accepted:true}>
 scheduler?:ProviderCall<{handler:'runDueWork'|'relayOutbox';intervalSeconds:number},{schedule:Ref}>
 exportDocument?:ProviderCall<{title:string;columns:readonly string[];rows:readonly (readonly string[])[]},ExportFile>
 cache?:{read:ProviderCall<{key:string},BookContent|null>;
  write:ProviderCall<{key:string;content:BookContent;validUntil:Instant},boolean>;
  invalidate:ProviderCall<{key:string},boolean>}
 log?:ProviderCall<{code:string;operation:string;durationMs:number;outcome:string;count?:number},boolean>
 observe?:ProviderCall<{name:string;value:number;operation:string},boolean>
}
export type PricingSettings = {
 'approval.independent':boolean; 'approval.procedureRef'?:Ref;
 'publication.changeWarningPercent':Decimal; 'calculation.futureHorizonDays':number;
 'quotes.indicativeValiditySeconds':number; 'quotes.firmValiditySeconds':number;
 'quotes.bespokeMaximum'?:readonly Money[]; 'reservations.maximumHoldSeconds':number;
 'reservations.committingAlertSeconds':number; 'reservations.maximumPerSubject':number;
 'sources.maximumStalenessSeconds':number; 'sources.autoPublish':boolean;
 'priorPrice.windowDays':number; 'public.maximumAgeSeconds':number;
 'retention.indicativeDays':number; 'retention.evidenceDays':number; 'evidence.maximumBacklog':number
}
export interface PricingComposition {
 database:PricingDatabase; providers:PricingProviders; installationId:string;
 modes:{presentation:boolean;http:boolean;catalogue:boolean;external:boolean;procedure:boolean;
   coordinatedPrivacy:boolean;events:boolean;scheduler:boolean;documentExport:boolean;cache:boolean};
}
export declare function composePricing(options:PricingComposition):Promise<PricingService>
```

Only the artefact-owned adapter uses SQL; the supplied resource is an isolated provider-neutral PostgreSQL-compatible role binding, never a public query service. Migration work uses separate owner migration authority; run/runtime and diagnostics have least privileges. No other capability has SQL access to Pricing's schema. Use PostgreSQL 18 application database, not Temporal's database; resolve environment roles and lifecycle from Infrastructure's public connection contract and catalogue. Apply APP-03, DB-01, applicable UTC-01 assurance and backup/recovery gates. The database port is required, and no other infrastructure resource is independently required. Pricing uses no direct Temporal, broker, search, file bucket or cache server. Its selected optional capability providers own their infrastructure. Host must not use synthetic provider success or in-memory persistence in an operational mode.

### 9.1 Published provider contract mapping

Versions below describe documents, not releases. Review against the actual owner root CONTRACT.md; a legacy-compatible or published target facet is not a functioning provider. Owners retain their distinct authority. Where a receiving projection has no corresponding provider-owned published mapping, it is a target requirement only; enable neither production bindings nor speculative imports. Existing provider contracts are unchanged.

| Provider/interface | Published surface and projection | Failure or outstanding reconciliation |
|---|---|---|
| Authentication / authentication-assertion | Target v2 getAuthenticatedPrincipal and requireAuthenticatedPrincipal with AuthenticationRequirement; authenticate with actual request/workload credentials, not asserted subject. For high risk minimum AAL2; critical phishing-resistant and max age 900 seconds. | Manifest describes legacy v1; target v2 AuthenticatedPrincipal supports null for service identity and Authorisation v5 CallerAssertion accepts it. Authentication PR #81 corrects outdated prose; IAM Integration PR #37 binds verified context. Never invent human AAL. |
| Authorisation / access-decision | v5 owner service authorise(DecisionInput) or bound decide(caller, action, resource). Register Pricing permission definitions; project exact scoped permission, owner resource and caller, require allow and qualified execution context. | Refusal, unknown, missing or stale authority blocks protected effects. Authorisation v5 accepts service kind and null assurance, with credentialId, audience and owner group; only eligible low/medium workload actions, subject to actual grant and policy. High/critical human floors remain unchanged. Use §8.6 and the candidate IAM Integration projection. |
| Clock / current-time, temporal-validation, time-zone-interpretation | Compatibility 1; createRequiredClock(provider, settings?) from /core and now(), use published temporal validation and civil-time functions. Read actual trusted provider; independently check Infrastructure synchronisation for sensitive time. | No system clock fallback, fabricated observation or client zone. Nonexistent/ambiguous civil time requires explicit qualification. |
| Configuration / setting-declaration, effective-settings | Target 2; defineConfigurationSetting from /contracts, resolveScopeEffective for human group scope, resolveQualifiedScopeSnapshot for platform/tenant where supported, and proposed resolveQualifiedWorkloadSnapshot in Configuration PR #39 for verified tenant/group workload with null AAL; exact owner/version, keys, purpose and expiry. Map installation to platform, tenant to tenant, owner group to matching group, not account. Apply qualified snapshot and per-binding source settings; register all §5.1 keys. | Do not invent per-binding overrides in Configuration; per-binding restrictions are Pricing source-binding data constrained by effective settings. Missing, differently scoped or unqualified values block mode. |
| UUID Generator / generate-uuid | v1, generateUuid as existing preserved facet below. Project accepted value.text only; use v4 or default v7 as approved for the identifier. | No fallback. |
| Cryptographic / content-digests | v1, generateDigest with Request and Content, sha256-v1 profile, canonical supplied UTF-8 octets; encodeValue sha256-hex v1. Canonicalise versioned payloads at Pricing boundary. | Refuse on failed/invalid digest; no fallback or secret coupon storage. Issued codes use UUID Generator v4 (122 random bits) as §8.6; Cryptographic owns digest only. |
| Error Normalisation / normalise-error | v1 normaliseError(NormaliseRequest) with registered Pricing catalogue, exact inputCode and correlation. Project permitted safe Problem Details; generic internal-error if normaliser fails. | Never expose raw provider errors. |
| Audit / evidence-intake | v1 submit(event, AuditAssertion), from composed Audit; register source/version/type and bounded safe scalar fields. Use distinct immutable sourceEventId for intent and committed assertion with shared correlation. Accepted matching receipt only is custody. createAuditRelay may relay owner outbox. | High/critical change needs prior qualified intake; routine firm/confirmed-redemption outbox evidence retained until accepted; backlog threshold stops new admissions. Audit does not decide business success. |
| Product / product-query | Existing root has Subscription product-query v1. Product PR #3 extends that interface with ProductPricingFacetV1.Service.validateOffer for exact offer/unit/optional quantity and verified increment. | Candidate owner binding is exact and independently mockable; accepted publication required before activation. Existing published prices unaffected; catalogue-checked new references refuse until qualified. |
| Workflow / approval-outcome | v1 getOutcome(call, {caseId,expected:CaseBinding}) or scoped facet getOutcome(context,{case,expectedBinding}). Match source, target, revision, required route, approval participants, digest/action and validity. | Only qualified approved outcome satisfies procedure. No automatic publication; otherwise pending. |
| Legal Compliance / qualified-constraint | v1 getQualifiedConstraints(context,ConstraintRequest). Match jurisdiction, purpose, source evidence, target and validity; only qualified permitted/applicable constraints, including hold/requirements. | No local interpretation; claims, quote or disposition held where necessary. |
| Privacy / disclosure-constraint, retention-coordination | v1 resolveDisclosure and resolveRetention; pass exact purpose/subject/category/target/trigger and source revision. Project qualified permitted/held outcome and instruction; Pricing executes own disposition and reports actual status. | Native authorised handling only where allowed, coordination pending; never report finished erasure without evidence. |
| Integrations / provider-operation | Current full v1 contract: IntegrationsService provider-operation, Contributions.operations/destinations, submitProviderOperation, getAttempt, getReceipt, reconcileAttempt; evidence-delivery. PricingExternalFacetV1 registers exact schemas; reciprocal Integrations PR #7. | §8.5 fixes exact request/result/evidence and intake mapping. Refuse or hold after stale/unverified evidence. Never auto-switch authority. |
| Message Queue / message-handoff | v1 handoff(context,claim,sourceClaimPort). Provide committed Pricing outbox claim with opaque stable ID/version/source/scope and event type, qualified reader; checkpoint only accepted matching custody receipt. | Retain outbox for retry; query-based recovery available. Does not create synchronous dependency on a consumer. |
| Scheduler / schedule-registration | v1 registerSchedule(context,{definition,command}) with scoped workload, versioned owner handler and stable operation identity. Handler delegates to Pricing runDueWork/relayOutbox; no scheduling business decisions outside Pricing. | Host invokes bounded due work when absent; effective time/expiry remains lazy and correct. |
| Export / generate-file | v1 target document generation generateFile with transient semantic document projection; Pricing authorises price-list rows, supplies already formatted exact amounts, owns final release. No raw rule export. | JSON/CSV remain; qualify selected document format/backend; no arbitrary renderer or inferred format availability. |
| Caching / cache-read/write/invalidation | v1 cacheFor owner-bound handle lookup/store/invalidate; scoped immutable revision and publication version keys. Use only validated current immutable entries, no stale selection. | Read owner store; never cache current authority, budgets or quote verification. |
| Logging / diagnostic-intake | v1 registered DiagnosticDefinition and submit/submitDurable; safe code, correlation, counts, duration. | Failure does not stop Pricing; never recursive logging. |
| Observability / signal-intake | v1 submitTelemetry(call) registered operation measures and signals (§4.3). | No commercial values; pricing continues. |
| UI / component-library | v1 public components including UiButton, UiInput, UiSelectMenu, UiTable, UiBadge, UiAlert and UiWorkspace. Optional and selected capabilities only. | No UI implementation dependency in headless. |
| Theme Manager / effective-theme | v1 ThemeManagement and SemanticPresentationTheme public contracts; useThemeRuntime().effectiveTheme and semantic presentation vocabulary. | No change to Theme Manager. Headless only if required presentation resources absent. |

The typed ports are receiving contracts for implementers and substitutes. They deliberately do not assert provider package signatures beyond the published calls described above. Production owner adapters must use the full provider type and verified exact outcome. The exact owner-side reconciliations are presented in §9.3. Pending owner PR acceptance and actual selected provider operational evidence remain distinct from the prepared target contract.

### 9.2 Consumer-side reconciliation and compatibility

Pricing provides the complete target operations in §§3 and 8. Existing UUID Generator and Subscription consumption facets are retained verbatim at the end. Subscription's qualified Scope includes broader installation/personal forms than Pricing's tenant/group commercial scope; reject unsupported forms rather than manufacture a tenant or group. Map its buyer/seller/item Ref only from independently verified references, preserve quote/decision revision, exact line IDs and decimals, tax/gross null and expiry. A facade may read the authoritative quote's original selection by digest and compare required buyer/seller scope; a valid negative is not unavailable. An indicative quote never grants commitment. Map CommandResult committed/pending/unknown/rejected to matching owner receipt. The preserved legacy facet retains its published names and results; it adds no new HTTP permissions or routes.

| Consumer and contract evidence | Pricing interface and ownership |
|---|---|
| Subscription (existing published Pricing facet) | issueQuote, getQuote, verifyQuote, recordPriceDecision, getPriceDecision. No change to legacy surface. |
| Order / Checkout / Shopping Basket | §§2.6–2.7 and 3.2: issue/verify, reserve/mark/confirm/release, calculation and allocation. They own basket, acceptance and commitment. Consumer passes qualified outcome. CommercialPricingFacetV1 exact commercial projection and original-operation semantics reconciled in respective Order, Checkout and Shopping Basket PRs (see §9.3). |
| Billing | price-decision and quote; rating quantity and pinned revision, attributed tax and exact pricing facts. Billing alone owns charge and proration. Billing PR #3 adds exact rated evidence and preserves legacy uniform-rate projection without inventing rates. |
| Booking / Membership | time and plan selection, price decisions, quote; capacity and eligible benefits are their own facts. Booking PR #5; Membership's authoritative conceptual fact exchange in architecture PR #252. No direct Pricing dependency on Membership or fabricated entitlement. |
| Product / Shop / Marketplace | queryPrices/calculatePrice only, public or verified seller context. Product item/unit facts are authoritative; consumer display does not change pricing. Shop PR #1 publishes target Pricing facet using existing POST /price-queries and exact display semantics. |
| Invoice / Accounting | scoped historical evidence and source decision references, never postings or invoices from Pricing. |
| Reporting / Help | queryReportSource and help contributions; no callback or mandatory runtime requirement. |

### 9.3 Authoritative source-review ledger

The following owner PRs are the coordinated target contract revisions. Each is reviewed at its immutable head listed here; acceptance and merging of these changes are separate owner actions. The Pricing descriptor's approved design remains authority until the proposed refinement is accepted. The new target projection names are not proof that the package is available. No Theme Manager change.

| Owner | Pull request | Reviewed head |
|---|---|---|
| product | [PR #3](https://github.com/nuxt-layers/product/pull/3) | `276bf6e35a09ed54501c34c51a62b66c23951139` |
| order | [PR #4](https://github.com/nuxt-layers/order/pull/4) | `3581928dc56195532833decc6d120aa428d0763a` |
| shopping-basket | [PR #3](https://github.com/nuxt-layers/shopping-basket/pull/3) | `80600b60337cc70a73b8b1234f004b316dd84622` |
| billing | [PR #3](https://github.com/nuxt-layers/billing/pull/3) | `48c9a782e96623d11e737dcee1526e90c4e2fca2` |
| integrations | [PR #7](https://github.com/nuxt-layers/integrations/pull/7) | `d4cd2f15fbc4372293d272158dd9b6c16e479f6a` |
| authentication | [PR #81](https://github.com/nuxt-layers/authentication/pull/81) | `3d3390745cb3962ba40d9c89c0b06a07057da7cd` |
| checkout | [PR #4](https://github.com/nuxt-layers/checkout/pull/4) | `5dd3a77e42e1f11f908ad14ce13be2d62d81a7e8` |
| shop | [PR #1](https://github.com/nuxt-layers/shop/pull/1) | `c856567f3a93e9f380a6bf0a6bb333286b4493d3` |
| configuration | [PR #39](https://github.com/nuxt-layers/configuration/pull/39) | `dc70863c929796f687fd797f9229fb71591f46cc` |
| architecture | [PR #252](https://github.com/nuxt-layers/architecture/pull/252) | `62dc165b8db5e03e735cdb9db86389529f1da3a9` |
| iam-integration | [PR #37](https://github.com/nuxt-layers/iam-integration/pull/37) | `860e70c233e91a13a0dfefc5f527e56b56bf4664` |
| booking | [PR #5](https://github.com/nuxt-layers/booking/pull/5) | `e3e35913f73079e896d80c02b63de9b547349e81` |

Membership repository access returned 404 and no published root contract was available. The authoritative architecture revision above explicitly specifies MembershipPricingFactV1 (eligibility projection) for future owner publication. As Membership is a source-fact supplier, not a Pricing runtime dependency, this absence does not require a fictitious provider or prevent independent Pricing implementation. Paid/member eligibility remains restricted to actual verified bound facts. Shop's Pricing-facing root facet is proposed, not a full Shop contract. No cross-owner production acceptance is implied.

Review order: accept architecture #252 first (coupon entropy and service-only outcome permission plus Membership source fact); Configuration #39 and Authentication #81 before IAM Integration #37; Product #3 and Integrations #7 before final Pricing acceptance; the consumer PRs (Shop, Basket, Checkout, Order, Booking and Billing) may be evaluated concurrently against the same Pricing candidate and accepted with Pricing in a coordinated release. No merge is authorised by this document. Legacy Subscription and UUID facets retained. The exact documents are available at their PR heads for independent implementation and isolated contract substitutes; selected modes stay unavailable until accepted compatible revisions and provider evidence exist. No circular runtime dependency.

## 10. Acceptance and change control

The nine repository deliverables describe a target. A01–A17 in §7 are requirements for future G2–G4 acceptance, not results. Verify closed schema and route/type/permission parity independently, including each named operation, exact decimal properties, fact authority, tenant/group isolation, limits, immutable revision history, late and uncertain redemption, source failures, current-session enforcement, optional dependency absence, integration budget, accessibility and the existing Subscription and UUID facets. Verify actual selected provider compatibility, infrastructure connection roles, recovery, published package and host composition before operational acceptance. No tests, builds or CI run as part of this documentation change. The proposed reservations:record_outcome permission is isolated to the new qualified service outcome path; existing human permission and high-risk rules are preserved. It requires architectural acceptance. Any change to approved behaviour, permission or interface meaning requires architectural review and coordinated version transition; review targeted corrections in the appropriate owner rather than introduce a consumer fallback.

## 11. Preserved published compatibility facets

The following existing text is retained unchanged in substance and signatures. The earlier status applies to those facets individually, not the entire proposed contract above.

### Existing UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/pricing/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for all modes. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Subscription consumption facet v1

Scope: quote, price-decision. Normative source: [Pricing conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/pricing/capability-record.md). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

```ts
export namespace SubscriptionPricingFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface Line { lineId:string; item:Ref; quantity:Decimal; unit:string; net:Decimal; tax:Decimal|null; gross:Decimal|null; currency:string }
export interface Quote { quote:Ref; kind:'indicative'|'firm'; digest:string; buyer:Ref; seller:Ref; lines:readonly Line[]; expiresAt:Instant; priceRevision:Ref }
export interface Decision { decision:Ref; priceRevision:Ref; lines:readonly Line[] }
export interface Calculation { buyer:Ref; seller:Ref; lines:readonly {lineId:string;item:Ref;quantity:Decimal;unit:string}[]; currency:string; codes:readonly string[]; priceRevision?:Ref }
export interface Service {
 issueQuote(ctx:Context,input:Calculation & {kind:'indicative'|'firm';operationKey:string;supersedes?:Ref}):Promise<CommandResult<Quote>>
 getQuote(ctx:Context,input:{quote:Ref}):Promise<Result<Quote>>
 verifyQuote(ctx:Context,input:{quote:Ref;digest:string;buyer:Ref;seller:Ref}):Promise<Result<{valid:boolean;reasons:readonly string[];quote:Quote}>>
 recordPriceDecision(ctx:Context,input:Calculation & {operationKey:string}):Promise<CommandResult<Decision>>
 getPriceDecision(ctx:Context,input:{decision:Ref}):Promise<Result<Decision>>
}
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

Use quotes:issue (firm additionally quotes:issue_firm), quotes:view or quotes:view_own and prices:calculate. Decimal amounts are exact; unresolved tax is null rather than zero. Firm quotes bind buyer, seller, selection, currency, price revision, digest and expiry; a verified indicative quote is not commitment authority. Price decisions are immutable; never silently substitute a new price. Pricing owns price computation, not charge or agreement acceptance.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour. Production availability requires implementation and separate acceptance.

