# Pricing — UUID Generator dependency facet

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

