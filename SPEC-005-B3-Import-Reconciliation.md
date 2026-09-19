# SPEC-005 — B3 Extract Import & Reconciliation

| | |
|---|---|
| **Status** | Draft |
| **PRD source** | [F2](PRD#f2--b3-import--reconciliation) (FR-2.4–2.26), [§4.3–4.4](PRD#43-freshness-and-staleness-ux) (FR-4.1–4.5) |
| **Depends on** | SPEC-003, SPEC-006 (ledger), SPEC-004 (CPF stripping) |
| **Required by** | SPEC-020 (onboarding) |
| **Milestone** | M1 |

# Description

Ingestion of the three `.xlsx` extracts a user exports from investidor.b3.com.br, and reconciliation of the resulting ledger against B3's own position snapshot.

This is the feature the product lives or dies on. B3's Área do Investidor APIs are B2B-only — *"Não oferecemos acesso direto às APIs para pessoas físicas"* — so file import is how custody data enters the system (PRD §4.1). It must be forgiving of user error, impossible to corrupt through repetition, and transparent about what it did.

All custody ingestion passes through a single **ingestion port** accepting normalized transaction and position records. The `.xlsx` parsers are one implementation; manual entry (SPEC-006) is a second; an Open Finance aggregator adapter is a designed-for third.

# Business rules

## Parsing

| ID | Rule |
|---|---|
| BR-005-01 | Three extracts are supported, each with a distinct role: **Movimentação** (richest source — earnings, splits, subscriptions, transfers, amortisations), **Negociação** (authoritative trade record with tradeable ticker), **Posição** (point-in-time snapshot of holdings, one tab per asset class; the source of indexer, issue date and maturity for CDB/LCI/LCA — see BR-005-06). |
| BR-005-02 | Accepts `.xlsx` and `.xls` up to the configured size cap (default 10 MB). |
| BR-005-03 | The extract type is identified from **file structure, not filename** — users rename files. |
| BR-005-04 | Column detection tolerates leading metadata rows and minor header variations, and does not depend on column order. |
| BR-005-05 | An unidentifiable or unparseable file produces a specific, actionable error naming what was expected. Generic failure messages are a defect. |
| BR-005-06 | The Posição `Renda Fixa` tab is parsed for indexer, issue date and maturity, creating or updating a `FixedIncomeContract`. B3's export carries **no contracted rate**, so the rate is **typed by the user** (from the broker statement) and the contract is valued at cost and flagged until then (SPEC-009 BR-009-13). A later Posição never erases a rate already typed. *(Amended 2026-09-14, [#108](https://github.com/rafaelfqueiroz/allmywallet/issues/108) — see DL-005-08.)* |
| BR-005-06a | A Posição row's **asset class comes from its tab**: `Acoes` → stock, `Fundo de Investimento` → FII, `BDR` → BDR, `ETF` → ETF, `Tesouro Direto` → Tesouro Direto, and on `Renda Fixa` the `Produto` prefix (`CDB`/`LCI`/`LCA`). The tab is part of the file's structure, not its name, so BR-005-03 holds. A row on an unknown tab, or a `Renda Fixa` product that is none of the three, is not imported rather than guessed. *(Added 2026-09-14, #108.)* |
| BR-005-07 | **CPF is stripped at parse time and never persisted** (SPEC-004, BR-004-02). |
| BR-005-08 | No parsing or file-format logic exists outside an ingestion adapter. Everything downstream consumes only the normalized record. |

## Staging & commit

| ID | Rule |
|---|---|
| BR-005-09 | Upload stages rows into an `ImportBatch` with status `pending`. Nothing reaches the ledger before user confirmation. |
| BR-005-10 | The preview summarises: rows read, new rows, duplicates skipped, rows needing attention, and the resulting date range. |
| BR-005-11 | The user can drill into any category and inspect individual rows before committing. |
| BR-005-12 | Cancelling writes nothing to the ledger and deletes the staged rows and the source file. |
| BR-005-13 | Commit is atomic: the batch applies fully or not at all. |

## Idempotency

| ID | Rule |
|---|---|
| BR-005-14 | Each row receives a deterministic natural key: `date + normalized product + movement type + quantity + value + institution + user`. |
| BR-005-15 | A row whose natural key already exists is classified as duplicate and skipped, not inserted. Enforced by a unique constraint (DM-1), not by application logic alone. |
| BR-005-16 | **Genuine same-day identical transactions are not duplicates.** Two identical buys of the same ticker at the same price on the same day are real. An occurrence counter within the natural key distinguishes the second legitimate occurrence from a re-imported row. |
| BR-005-17 | Re-importing an identical file produces zero new ledger rows and reports as such — including after the mapping table changed or a row was classified by hand: an occurrence stored under any other key the same B3 row can have (mapped, unmapped, or staged for want of a price) counts as that row's. *(Amended 2026-09-14, #110.)* |

## Unmapped data

| ID | Rule |
|---|---|
| BR-005-18 | B3 `Movimentação` types map to internal transaction types through an explicit, **versioned** mapping table. Version 3 maps `APLICAÇÃO` → buy, an ordinary fixed-income/FII `Resgate` and `RESGATE ANTECIPADO/` → sell, and `Restituição de Capital` → amortisation. *(Amended 2026-09-14, #110.)* Version 4 also names the **corporate-event rows** — `Desdobro` (credit, states the shares added), `Grupamento` (credit, states the resulting quantity), `Fração em Ativos` (debit, no price) and `Leilão de Fração` (credit, price and value) — which stage exactly as version 3 stored them (unmapped key form) and are resolved at commit by BR-005-20b. *(Amended 2026-09-15, [#113](https://github.com/rafaelfqueiroz/allmywallet/issues/113).)* Version 5 also names **asset-conversion evidence** — `Atualização`, `Incorporação`, a price-less `Resgate` on a listed asset, and price-less `Transferência` legs whose asset codes together match an explicit cross-asset definition — without changing ordinary custody-transfer mapping; commit resolves only an explicitly defined complete source/target conversion under BR-005-20c, while every other `Resgate` keeps version 3's sell meaning and every other `Transferência` keeps its transfer meaning. *(Amended 2026-09-19, [#121](https://github.com/rafaelfqueiroz/allmywallet/issues/121).)* |
| BR-005-19 | An unrecognised movement type is **never silently dropped**. It is imported with status `unclassified`, excluded from all calculations, and surfaced in the "Needs attention" queue. A row that **mirrors a record another extract owns** (`Transferência - Liquidação`, `Dividendo - Transferido`, `Juros Sobre Capital Próprio - Transferido`) is instead classified `ignored`: stored and visible on the batch, never written to the ledger, not in "Needs attention", and still classifiable by hand under BR-005-20. Re-importing a file whose mirror rows an earlier map version stored as `unclassified` transactions marks each untouched one `superseded` and its original row `ignored`. *(Amended 2026-09-15, #110 — see DL-005-09.)* A `Leilão de Fração` whose price is carried into a split or grupamento fraction sale (BR-005-20b) is treated the same way: its stored copy `superseded`, its row `ignored`. *(Amended 2026-09-15, #113.)* |
| BR-005-20 | The user can manually classify an `unclassified` or `ignored` row, bringing it into calculations. A row B3 exported without a price cannot be classified as a type whose effect depends on price. Re-importing a file whose rows an earlier map version stored as `unclassified` classifies, in place, each one the current map now maps and no user has touched — key kept, not marked as a user edit, recalculated; a row whose position cannot replay with it stays `unclassified`. *(Amended 2026-09-15, #110.)* |
| BR-005-20a | A `Transferência` credit exported without a price takes, at commit, the **average cost of the source position immediately before the matching debit is applied** in replay order — the source position including the ledger and the batch's own rows. The matching debit is in the same batch, on the same asset, date and quantity, at a known institution other than the credit's, and each is the other's only match. With no such match, a debit that is not written, or a source that cannot be replayed, held fewer shares or held them at no cost, the row stays `unclassified`. A later import of the same file recomputes that transfer's cost unless a user has edited it — an unclassified one takes it, a carried one whose figure changed is updated in place — keeping its key and without marking it as a user edit; a cost that can no longer be computed is kept. *(Amended 2026-09-14, #110 — see DL-005-10.)* |
| BR-005-20b | **Corporate-event rows are resolved at commit**, in replay order, after transfer carries (BR-005-20a) and before positions replay; a row a user has classified by hand is never touched. **Desdobro/Grupamento** apply SPEC-007 BR-007-04a: the ratio derived from the position immediately before the event and B3's stated quantity must agree with B3's published factor (SPEC-008 BR-008-29) dated within a configured window before the row; otherwise — no basis, no or ambiguous factor, disagreement, a ratio not exactly storable, or two ratio events on one position and date — the row stays `unclassified` and the batch page shows the derived and published figures. **Fração em Ativos** takes its origin from the unique share-base event on the same asset and institution, within a configured origin window (default **60 calendar days**), whose resulting fractional quantity equals the fraction: after a bonificação it becomes *fração de bonificação* (SPEC-007 BR-007-05a) and its paired `Leilão de Fração` a *leilão de frações* provento; after a split or grupamento it becomes a sale dated at the fraction's date and priced by its paired `Leilão de Fração` (BR-007-04b). A fraction and an auction pair one-to-one on asset, institution and quantity, the auction on or after the fraction within a configured window, each the other's only match, within the batch and the active ledger. With no unique origin or pair the rows stay `unclassified`. Resolved rows stored `unclassified` by an earlier import are activated in place, key kept, not marked as a user edit (BR-005-20). The origin is taken after the position has been replayed with the conversions of BR-005-20c that precede it, and the conversions are then measured again against the settled events. *(Added 2026-09-15, amended 2026-09-18, [#113](https://github.com/rafaelfqueiroz/allmywallet/issues/113), and 2026-09-19, [#128](https://github.com/rafaelfqueiroz/allmywallet/issues/128) — see DL-005-10, DL-005-12.)* |
| BR-005-20c | **Asset conversions are resolved as one atomic group at commit**, after transfer carries, and **measured against a position whose BR-005-20b corporate events have settled**: conversions are planned once, corporate events are settled once against those legs, and conversions are then planned again against the settled events. The dependency runs both ways and the passes are bounded, never iterated to a fixpoint. The versioned conversion table names every allowed source and target asset code; an `Atualização` is only balance evidence and never sufficient by itself. Resolution replays every involved position, derives each statement's delta, and emits linked `conversion_out`/`conversion_in` legs only when the definition and evidence identify one complete, unique group within the configured conversion window. The outgoing legs remove quantity at average cost, the incoming legs receive exactly the same total cost, and no realised gain or cash value is recorded (SPEC-007 BR-007-05b). One target receives all carried cost; multiple targets require explicit exact allocation weights in the definition, with any storage-scale residual assigned deterministically to its final target and repeated same-target evidence sharing that target allocation proportionally, with its residual on the final row. Without source history, sufficient quantity, a unique complete group, or multi-target weights, every row stays `unclassified`. Rows stored `unclassified` by an earlier import activate in place where a row-backed leg exists; generated companion legs use deterministic keys; neither is marked as a user edit, and a second re-import changes nothing (BR-005-17/20). The v1 definitions include the observed KLBN11 unit decomposition into KLBN3/KLBN4 at explicit 1:4 weights; its price-less transfer rows are consumed as conversion legs only when the complete group is present. *(Amended 2026-09-19, [#121](https://github.com/rafaelfqueiroz/allmywallet/issues/121) and [#128](https://github.com/rafaelfqueiroz/allmywallet/issues/128) — see DL-005-11, DL-005-12.)* |
| BR-005-21 | Unmapped type strings are logged (the type string only, no values) so the mapping table can be extended. |

## Reconciliation

| ID | Rule |
|---|---|
| BR-005-22 | Committing a batch containing a Posição file triggers comparison of computed positions against the B3 snapshot as of that date. The export states no reference date, so **the user confirms it on the preview** (defaulting to today, never in the future) and a Posição batch does not commit without it. *(Amended 2026-09-14, #108 — see DL-005-08.)* |
| BR-005-23 | The report lists per asset: computed quantity, B3 quantity, difference. |
| BR-005-24 | Discrepancies are explained by likely cause where determinable: missing history before the import range, unclassified rows affecting that asset, an uncaptured corporate event. "Unclassified rows affecting that asset" reads the **ledger's** `unclassified` transactions on the position, not the Posição batch's own rows, which never hold any. *(Amended 2026-09-15, #113.)* |
| BR-005-25 | Accepting the B3 figure creates a dated, clearly-labelled **adjustment transaction**. History is never silently overwritten. It is refused, writing nothing, when the ledger holds no active transaction for the position at or before the reconciliation date — the history has not been imported — or when the ledger's quantity is no longer the one the report computed; both are checked against the ledger at the moment of accepting, and where either applies the report offers no accept action and says what to import. *(Amended 2026-09-15, #110.)* |
| BR-005-26 | Portfolio reconciliation status (`reconciled` / `discrepancies found` / `never reconciled`) is visible on the dashboard. |

## Freshness

| ID | Rule |
|---|---|
| BR-005-27 | Every screen showing portfolio value displays the valuation as-of date and the date of the most recent custody import. |
| BR-005-28 | When the last import exceeds the configured staleness threshold (default 30 days), a non-blocking refresh prompt appears with a direct link and the steps. |
| BR-005-29 | Optional monthly email reminder, opt-in, per SPEC-004 consent rules. |

# Acceptance Criteria

- [ ] An extract can be uploaded on its own or alongside the others, in any order, and reaches the same staged preview. *(The guided first-run flow itself moved to [SPEC-020](SPEC-020-User-Onboarding) at M8, which also replaced FR-2.1’s screenshots with project-authored diagrams — see SPEC-020 DL-020-06.)*
- [ ] Files upload together or individually, in any order.
- [ ] A renamed file is still correctly identified by structure.
- [ ] A file with leading metadata rows and reordered columns parses correctly.
- [ ] An unparseable file yields an error naming the expected structure, not a generic failure.
- [ ] Indexer, issue date and maturity are extracted from the Posição `Renda Fixa` tab into `FixedIncomeContract`, and the contracted rate the user types is kept across later Posição imports. *(Amended 2026-09-14, #108.)*
- [ ] No CPF exists anywhere after importing a real extract (joint with SPEC-004).
- [ ] The preview shows accurate counts and no ledger row exists until commit.
- [ ] Cancelling leaves the ledger unchanged and removes staged rows and the source file.
- [ ] A commit interrupted mid-way leaves no partial batch.
- [ ] **Importing full history, then re-importing an overlapping range, yields identical positions and zero duplicates.**
- [ ] Two genuine identical same-day trades both import; re-importing that file adds neither again.
- [ ] An unknown movement type imports as `unclassified`, is excluded from calculations, and appears in "Needs attention".
- [ ] A settlement mirror (`Transferência - Liquidação`) imports as `ignored`, writes no ledger row, stays out of "Needs attention", is listed on its batch, and can be classified by hand. *(Added 2026-09-14, #110.)*
- [ ] Classifying an unclassified row brings it into calculations and triggers recalculation.
- [ ] Re-importing a file whose Desdobro, Grupamento, Fração em Ativos and Leilão de Fração rows are stored `unclassified` resolves each one BR-005-20b can resolve, in place and key kept; a second re-import changes nothing; an unresolved one stays `unclassified` with the derived and published figures shown.
- [ ] Re-importing a file whose asset-conversion evidence is stored `unclassified` resolves each complete BR-005-20c group atomically, keeps row-backed keys, creates deterministic companion legs once, and preserves total cost with no realised gain; incomplete, ambiguous or unallocated groups stay `unclassified`.
- [ ] A discrepancy on a position holding `unclassified` ledger rows reads "unclassified rows affecting that asset", not missing history.
- [ ] Reconciliation against a same-date Posição snapshot reports zero discrepancies for a correctly imported portfolio.
- [ ] An induced discrepancy is reported per asset with a plausible cause.
- [ ] Accepting a B3 figure creates a visible adjustment transaction, not an edit to history.
- [ ] An import of 10,000 rows previews in under 30s and commits in under 60s.
- [ ] Import staleness prompt appears after the configured threshold and the threshold is config-driven.

# Out of Scope

- Automatic sync from B3 by API or credential-based scraping (PRD §4.1 — unavailable and rejected respectively).
- The Open Finance aggregator adapter — the port is built, the adapter is v2.
- Broker-specific note (nota de corretagem) parsing.
- Investment fund (fundos) positions.
- OFX, CSV or any non-B3 file format.
- Manual transaction entry (SPEC-006).
- Tax basis or IR reporting derived from imports.
- Editing history in place to resolve discrepancies — explicitly replaced by adjustment transactions.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-005-01 | **File import as the v1 ingestion mechanism.** | B3 API direct; Open Finance aggregator; credential scraping | B3 APIs are B2B-only and unavailable to individuals. Aggregators cost ~R$2.5–6k/month and need a CNPJ. Scraping needs stored B3 credentials — rejected in SPEC-003 DL-003-05. File import is free, legal and robust; its cost is manual friction, mitigated by staleness UX. |
| DL-005-02 | **Staged preview before commit, always.** | Import directly with an undo | Undo of a partially-applied financial ledger is far harder than preview-then-commit, and the user's trust is established or destroyed on the first import. Seeing what will happen beforehand is worth the extra step. |
| DL-005-03 | **Structure-based file identification, not filename.** | Require specific filenames; ask the user which file is which | Users rename downloads. Asking adds a step and users guess wrong. Structure is unambiguous and costs nothing. |
| DL-005-04 | **Natural-key dedupe with an occurrence counter.** | Hash the whole row; trust B3 transaction IDs; ask the user to avoid overlaps | B3 extracts carry no stable per-row identifier. A plain hash would wrongly collapse two genuine identical same-day trades into one — a real and silent data-loss bug. The occurrence counter distinguishes "same row imported twice" from "two real identical trades". |
| DL-005-05 | **Unmapped types imported as `unclassified` rather than dropped or guessed.** | Drop them; map to a best-guess type | Dropping loses data silently and breaks reconciliation with no explanation. Guessing corrupts calculations invisibly. Surfacing keeps the ledger honest and turns an unknown into a visible, resolvable item — and feeds the mapping table. |
| DL-005-06 | **Discrepancies resolved by adjustment transaction, never by editing history.** | Overwrite computed positions with B3's figures | Overwriting destroys the audit trail and violates the PRD's "every number is explainable" principle. An adjustment row is visible, dated, reversible, and explains itself in the transaction list. |
| DL-005-07 | **Source file deleted after commit or cancel.** | Retain for support and re-processing | Retention would ease debugging, but the file is the only place a raw CPF exists (SPEC-004 DL-004-04). Parsed rows carry everything needed. |
| DL-005-08 | **Posição's contracted rate is typed by the user, and its reference date is confirmed by the user.** *(2026-09-14, [#108](https://github.com/rafaelfqueiroz/allmywallet/issues/108).)* | Parse the rate (impossible — no such column); read the date from the filename; use the upload date | The first real Posição export has no `Categoria`, no reference date and no contracted rate on any tab. The rules had been written against an invented layout. Reading the filename contradicts DL-005-03. The upload date silently mis-reconciles an export that is older than the upload. A date the user confirms costs one field, and the user already knows the rate from the broker statement. |
| DL-005-09 | **Rows mirroring another extract's record are `ignored`, not `unclassified`.** *(2026-09-14, [#110](https://github.com/rafaelfqueiroz/allmywallet/issues/110).)* | Leave them `unclassified`; drop them; map settlements to trades | The first real Movimentação had 684 settlement and broker-transfer mirrors among 1,214 unclassified rows. In Needs attention they bury the rows that do need a decision, and classifying them as trades doubles what Negociação already imports (BR-005-01). Dropping them breaks BR-005-19. `ignored` keeps them stored and visible and classifiable by a Movimentação-only user. |
| DL-005-10 | **Corporate-event rows resolve at commit and stage unchanged; the configured fraction-origin window defaults to 60 calendar days.** *(2026-09-15; amended 2026-09-18, [#113](https://github.com/rafaelfqueiroz/allmywallet/issues/113).)* | Map them at staging; ask the user to classify each; keep the original 30-day default | Every such row on a real ledger is already stored `unclassified` under the unmapped key; mapping at staging would change keys and import them a second time (BR-005-17). Resolution needs the replayed position before the event, which only commit settlement has — the same reason BR-005-20a's carry lives there. Hand classification stays the fallback for what cannot be confirmed. The first personal reconciliation found valid bonus-to-fraction intervals of 35, 37 and 38 days; 30 days refused them, and 45 was set to cover that maximum. A 48-day interval then appeared (AXIA7, #128), so the bound is **60 calendar days**. Widening it can only ever turn a resolution into an `ambiguous_origin` refusal, never into a wrong attribution — the exact fractional-part equality and the uniqueness guard are what establish correctness — so the margin is deliberately generous rather than tracking each observed maximum. *(Amended 2026-09-19, [#128](https://github.com/rafaelfqueiroz/allmywallet/issues/128).)* |
| DL-005-10 | **A price-less custody transfer carries the source's average cost immediately before the debit, resolved at commit and recomputed on every re-import.** *(2026-09-14, [#110](https://github.com/rafaelfqueiroz/allmywallet/issues/110).)* | Ask the user for a price; commit at zero; use the day before, at staging; freeze the figure at first commit | The first real Movimentação left 115 transfers without a price. Zero opens a lot at no cost; a typed price guesses a number the ledger knows. Staging saw only the ledger, so a bonificação or buy earlier in the same file was missed. A figure frozen at first commit let import order decide it — a transfer imported before a backdated source buy kept the lower cost. Re-importing the transfer file promotes or corrects every unedited carried transfer in place, and all of a commit's corrections are validated and recalculated together. **Not covered:** a source edited or deleted later leaves the carried cost stale until the transfer file is imported again. |
| DL-005-11 | **Asset conversions use explicit versioned definitions and grouped ledger legs; `Atualização` is evidence, not a transaction by itself.** *(2026-09-18, [#121](https://github.com/rafaelfqueiroz/allmywallet/issues/121).)* | Reuse transfer pairs; map every `Atualização` to an adjustment; ignore the rows | A real `Atualização` states only an absolute balance for the current code — no old code, ratio or cost — and repeats for ordinary balance changes, so treating it as an acquisition guesses both provenance and cost. The same ledger contains one-to-one, chained and one-to-many code conversions. An explicit definition makes the relationship and any multi-target allocation reviewable; grouped legs preserve auditability, exact cost and idempotency without inventing a sale. |
| DL-005-12 | **Conversions are measured against a position whose corporate events have settled, in two bounded passes.** *(2026-09-19, [#128](https://github.com/rafaelfqueiroz/allmywallet/issues/128).)* | Keep conversions strictly before corporate events; swap the order; iterate both to a fixpoint | An unresolved `Fração em Ativos` is stored `unclassified` and excluded from replay, so planning conversions first measured AXIA7 as 68,34 rather than 68 and moved 4,34 units — and 4,34/68,34 of the cost — into AXIA13 instead of 4: a quantity error and a silent cost-basis error, each indistinguishable from a correct figure on the report. The order cannot simply be swapped, because the dependency is mutual: the KLBN3/KLBN4 fractions need their KLBN11 conversion legs in the replay before their origin can be computed. Two bounded passes — conversions, one corporate settlement, conversions again — resolve both directions and stay deterministic, where a fixpoint loop would reintroduce what #125 removed. A conversion group already written keeps its stored legs: re-resolution is gated before the key, so a definition or window change is remediated by deleting the group and re-importing, not silently in place. |
