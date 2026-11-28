# unitutti

unitutti is a planned HumHub extension for structured offers and requests with membership-based access. Communities can run it on their own infrastructure and define their own categories and membership rules.

The first use case is a network for music and arts students, applicants and alumni. An orchestra looking for a substitute player, for example, could reach students at several universities without posting the same request in multiple groups.

The same listing model can be used for housing, instruments, vacancies and artistic projects. unitutti is intended to grow into a mobile social network, using existing HumHub features where possible.

## Status

The project is in the design phase. This repository contains the proposed data model, operating model and sample records. There is no installable module or live pilot.

HumHub Community Edition is the preferred base. The first technical check is whether a separate module can control access in search results, detail views and attachments without changing the core. Each installation would be operated independently, without a central unitutti service. The initial design covers exchange between organisations on one installation, not federation between servers.

## Documentation

- [Design](docs/design.md) — listing fields, memberships and access rules
- [Features](docs/features.md) — first release and longer-term app plans
- [Development plan](ROADMAP.md) — prototype, release and operator trial
- [Operations](docs/operations.md) — pilot setup, deployment and maintenance
- [Examples](examples/) — fictional listings, categories and access scenarios

The examples use German labels because they describe the first use case in Germany. The JSON files are sample records and proposed test cases, not implementation code or test results. The intended licence for the extension is AGPL-3.0-only. See [LICENSE](LICENSE).
