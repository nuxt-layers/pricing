# Pricing

Pricing is the Domain authority for what something costs, for whom, under which conditions and why. It owns revisioned price books, exact calculations, commercial adjustments, seller tax schedules, promotions and budgets, quotes, rating decisions and reconstructible price history.

The core is headless and framework-independent; optional Nuxt presentation provides seller, approval and operator journeys. Consumers do not calculate prices from internal rules or use Pricing to accept orders, charge buyers, reserve stock or determine legal obligations.

**Status:** accepted target public contract only. No package manifest, production code or accepted release exists. The documented installation and composition surface is intended for future implementation and isolated test doubles, not current operational use.

After implementation and acceptance, a host installs `@nuxt-layers/pricing`, supplies its scoped PostgreSQL-compatible connection, trusted IAM, Clock, Configuration, UUID Generator, Cryptographic, Error Normalisation and Audit bindings, then composes the service via `composePricing`. Other providers are conditional on selected modes. Optional Nuxt presentation is separate; the host owns shell and route placement. Consult the exact contract before integrating.

- [Public contract](CONTRACT.md) — types, operations, behaviour, security, consumer and provider integration.
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json).
- [Resources](RESOURCES.md), [contribution instructions](CONTRIBUTING.md), [change history](CHANGELOG.md).
