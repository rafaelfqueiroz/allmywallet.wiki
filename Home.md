# AllMyWallet

A web app for Brazilian retail investors to consolidate every investment — stocks, FIIs, BDRs, ETFs,
Tesouro Direto, CDB, LCI and LCA — group holdings into purpose-driven wallets, and get honest answers
about performance, portfolio value, earnings and composition.

## Documents

| | |
|---|---|
| **[PRD](PRD)** | Product requirements — problem, scope, functional and non-functional requirements, calculation rules, data model |
| **[Specs](Specs)** | 16 specifications decomposing the PRD into implementable units |
| **[Spec Template](Spec-Template)** | Template and conventions for writing a new spec |

Engineering guidelines (architecture, development, testing) live in the
[repository](https://github.com/rafaelfqueiroz/allmywallet/blob/main/docs/guidelines/README.md) alongside the code they govern.

Work is tracked on the [project board](https://github.com/users/rafaelfqueiroz/projects/3/views/1).

## Specifications

| Spec | Subject |
|---|---|
| [SPEC-001](SPEC-001-Authentication-Account) | Authentication Account |
| [SPEC-002](SPEC-002-Configuration-Layer) | Configuration Layer |
| [SPEC-003](SPEC-003-Tenant-Isolation-Security) | Tenant Isolation Security |
| [SPEC-004](SPEC-004-LGPD-Data-Rights) | LGPD Data Rights |
| [SPEC-005](SPEC-005-B3-Import-Reconciliation) | B3 Import Reconciliation |
| [SPEC-006](SPEC-006-Transaction-Ledger) | Transaction Ledger |
| [SPEC-007](SPEC-007-Position-Cost-Basis-Engine) | Position Cost Basis Engine |
| [SPEC-008](SPEC-008-Market-Data-Service) | Market Data Service |
| [SPEC-009](SPEC-009-Valuation-Engine) | Valuation Engine |
| [SPEC-010](SPEC-010-Wallets-Allocation) | Wallets Allocation |
| [SPEC-011](SPEC-011-Reporting-Framework) | Reporting Framework |
| [SPEC-012](SPEC-012-Performance-Report) | Performance Report |
| [SPEC-013](SPEC-013-Portfolio-Value-Report) | Portfolio Value Report |
| [SPEC-014](SPEC-014-Earnings-Report) | Earnings Report |
| [SPEC-015](SPEC-015-Composition-Report) | Composition Report |
| [SPEC-016](SPEC-016-Platform-Performance-Accessibility) | Platform Performance Accessibility |

## One constraint worth knowing up front

B3's Área do Investidor APIs are **B2B only** — individuals cannot obtain credentials. So v1 takes
custody data from the `.xlsx` extracts a user exports from investidor.b3.com.br, while market data
(quotes, Tesouro prices, CDI/IPCA/IBOV) syncs automatically. The reasoning, the alternatives weighed,
and the path to true auto-sync are in [PRD §4](PRD#4-data-sourcing-strategy).
