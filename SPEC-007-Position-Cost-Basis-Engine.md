# SPEC-007 — Position & Cost Basis Engine

| | |
|---|---|
| **Status** | Draft |
| **PRD source** | [§6.3](PRD#63-preço-médio-average-cost), [§6.4](PRD#64-realized-gain), [§6.8](PRD#68-rounding-and-precision), CR-2–CR-4, DM-4 |
| **Depends on** | SPEC-006 (ledger) |
| **Required by** | SPEC-009, SPEC-010, all report specs |
| **Milestone** | M2 |

# Description

The engine that turns the transaction ledger into positions: quantity held, average cost (*preço médio*), and realized gain — correctly across splits, grupamentos, bonificações, subscriptions and partial sales.

This is where the product's credibility is won or lost. The user's broker shows a *preço médio* and Receita Federal expects a specific cost basis; if this engine's numbers disagree with either, trust collapses regardless of how good the rest of the product is. The conventions below are chosen to match Brazilian practice, not because they are the only defensible ones.

Nothing here is configurable (SPEC-002, DL-002-03): a runtime toggle between average cost and FIFO would make two users' reports incomparable and one user's own history unreproducible.

# Business rules

## Average cost

| ID | Rule |
|---|---|
| BR-007-01 | Cost basis is **moving weighted average**, the Brazilian convention and what Receita Federal expects. |
| BR-007-02 | **Buy:** `new average = (existing qty × existing average + purchase qty × purchase price + fees) ÷ total qty`. Fees increase cost basis. |
| BR-007-03 | **Sell:** quantity decreases; **average cost is unchanged**. Sales never alter cost basis. |
| BR-007-04 | **Split / grupamento:** quantity adjusts by the ratio; total cost unchanged; average cost adjusts inversely. |
| BR-007-04a | **Where the ratio comes from.** A B3 `Desdobro` row states the shares added and a `Grupamento` row the resulting quantity, never a ratio. The ratio is **derived** from the position immediately before the event in replay order and the quantity B3 states, and is applied only when it **agrees with B3's published factor** for the issuer and date (SPEC-008 BR-008-29). A derivation that disagrees, or has no factor to check against, is not applied: the row stays `unclassified` with both figures shown. *(Amended 2026-09-15, [#113](https://github.com/rafaelfqueiroz/allmywallet/issues/113) — see DL-007-08.)* |
| BR-007-04b | **Fraction left by a split, grupamento, conversion or liquidation:** the fractional quantity B3 removes (`Fração em Ativos`) and sells at auction (`Leilão de Fração`) is a **sale** at the auction value — quantity decreases, average cost unchanged (BR-007-03), realized gain per BR-007-09. *(Amended 2026-09-15, #113 — see DL-007-09.)* A fraction B3 removes **between** a same-date grupamento and desdobramento is sold at the later event's scale — quantity × its ratio, unit price ÷ it — since replay applies both ratio events before the day's sales (BR-007-15); proceeds, cost removed and realized gain are those of the real sequence. *(Amended 2026-09-21, [#139](https://github.com/rafaelfqueiroz/allmywallet/issues/139) — see SPEC-005 DL-005-18.)* |
| BR-007-05 | **Bonificação:** quantity increases; total cost increases by the value B3 attributes to the bonus shares, or zero where none is attributed; average recomputed. |
| BR-007-05a | **Fraction left by a bonificação:** the fractional quantity B3 removes leaves the position with **total cost unchanged** (average recomputed on the remaining quantity) and **no realized gain**; the auction cash is a provento of type *leilão de frações* (SPEC-014 BR-014-01). *(Amended 2026-09-15, #113 — see DL-007-09.)* |
| BR-007-05b | **Asset conversion:** every linked `conversion_out` leg removes its quantity and proportional average-cost basis without realised gain; the group's `conversion_in` legs add their stated quantities and exact allocated cost basis. The sum of incoming cost equals the sum removed **less the cash the outgoing legs carry**. An incoming leg carries no cash. An outgoing leg carries only the cash B3 states on it (quantity × price − fees ≥ 0), and that cash is a **return of capital**: it lowers the carried cost, realises nothing, and counts as an external outflow. No current conversion carries cash: the one real case was a liquidation, which is a sale and an acquisition (BR-007-03, BR-007-06), not a conversion. A one-to-many conversion without explicit allocation weights is not applied. *(Added 2026-09-18, [#121](https://github.com/rafaelfqueiroz/allmywallet/issues/121) — see DL-007-10; amended 2026-09-21, [#143](https://github.com/rafaelfqueiroz/allmywallet/issues/143) — see DL-007-11.)* |
| BR-007-06 | **Subscription:** treated as a buy at the subscription price. |
| BR-007-07 | **Position fully closed then reopened:** average cost resets — a new lot begins. Residual cost from the closed lot must not carry over. |
| BR-007-08 | Positions are tracked per `(user, asset, institution)`, and aggregated across institutions for portfolio-level views. Which institution that is comes from SPEC-005 BR-005-14's identity rule: two spellings of one broker are one institution and therefore one position. *(Amended 2026-09-20, [#136](https://github.com/rafaelfqueiroz/allmywallet/issues/136).)* |

## Realized gain

| ID | Rule |
|---|---|
| BR-007-09 | `realized gain = (sale price − average cost at sale date) × quantity sold − fees`. |
| BR-007-10 | Average-cost basis is used, **not FIFO** — consistent with BR-007-01 and with Brazilian tax rules. |
| BR-007-11 | Realized gain is computed at the moment of sale using the average cost then in force, and is not retroactively restated by later purchases. |

## Precision & rebuildability

| ID | Rule |
|---|---|
| BR-007-12 | Exact decimals throughout: 2 places for currency, 8 for quantities. Never floating point (CR-2). |
| BR-007-13 | Rounding applies **only at display time**; intermediate calculations retain full precision (CR-3). |
| BR-007-14 | Positions at any historical date are derivable from the ledger alone. A rebuild command exists and is part of the test suite (DM-4). |
| BR-007-15 | Corporate events apply in correct chronological order relative to trades; a split processed out of order silently corrupts every subsequent average. |
| BR-007-16 | Only `active` transactions participate; `unclassified` and `superseded` rows are excluded (SPEC-006, BR-006-03). |

# Acceptance Criteria

- [ ] Average cost after a sequence of buys matches a hand-computed weighted average to the stored precision.
- [ ] A sale leaves average cost unchanged and reduces quantity correctly.
- [ ] Buy fees increase the average cost; sale fees reduce realized gain.
- [ ] A 1:2 split doubles quantity, halves average cost, and leaves total cost unchanged.
- [ ] A grupamento (reverse split) does the inverse.
- [ ] A bonificação with attributed value increases quantity and total cost, and recomputes average correctly.
- [ ] A bonificação with zero attributed value increases quantity and reduces average cost proportionally.
- [ ] A one-to-one asset conversion moves quantity and the source's exact total cost to the target with no cash or realised gain; one whose outgoing leg states cash moves the source's cost less that cash, realises nothing, and records the cash as an outflow (a capability no current definition uses); a weighted one-to-many conversion conserves the same group total exactly, and one without weights is not applied.
- [ ] A split or grupamento ratio is derived from the position before the event and B3's stated quantity, applied only when it matches B3's factor; a mismatch or a missing factor leaves the row `unclassified` with both figures shown.
- [ ] A fraction removed after a split or grupamento is a sale at the auction value: average unchanged, realized gain recorded.
- [ ] A fraction removed after a bonificação leaves total cost unchanged, records no realized gain, and its auction cash is a *leilão de frações* provento.
- [ ] A subscription is treated as a buy at the subscription price.
- [ ] Selling to zero then rebuying resets average cost — no residual carries over.
- [ ] Realized gain on a partial sale uses the average cost at sale date and is not restated by a later purchase.
- [ ] A corporate event backdated between existing trades reorders correctly and every subsequent average is right.
- [ ] Positions are correct per institution and when aggregated across institutions.
- [ ] `unclassified` transactions are excluded; classifying one changes the position.
- [ ] **Full rebuild from the ledger produces byte-identical positions to the incrementally-maintained state** — the primary regression guard.
- [ ] Average cost for a real portfolio matches the broker's statement for at least three assets with corporate-event history.
- [ ] No intermediate calculation rounds before display.

# Out of Scope

- Market valuation and unrealized gain (SPEC-009) — this spec produces cost, that one produces value.
- Fixed income accrual (SPEC-009).
- Time-weighted or money-weighted returns (SPEC-012).
- Tax computation, IR reporting, DARF, or the exempt-sale threshold — realized gain is computed, not taxed.
- Day-trade separation for tax purposes.
- FIFO or specific-lot identification.
- Currency conversion.
- Corporate event data sourcing — events arrive via SPEC-005 or manual entry. The published split factor used to confirm a derived ratio (BR-007-04a) is served by SPEC-008.

# Decision Logs

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| DL-007-01 | **Moving weighted average cost.** | FIFO; LIFO; specific-lot identification | It is the Brazilian convention, what Receita Federal expects for cost basis, and what the user's broker statement shows. Any other choice guarantees the app disagrees with both the broker and the tax return — the fastest way to lose a user's trust. |
| DL-007-02 | **Realized gain on average-cost basis, explicitly not FIFO.** | FIFO, common in other jurisdictions | Consistency with DL-007-01 and with Brazilian tax rules. FIFO would produce figures contradicting what the user must actually report. |
| DL-007-03 | **Sales do not change average cost.** | Recompute average on every event | Matches Brazilian convention and broker behaviour. Recomputing on sale would make the figure drift away from the statement the user compares against. |
| DL-007-04 | **Average cost resets when a position closes fully.** | Preserve historical average across a re-entry | A reopened position is economically a new investment. Carrying forward a stale average from a closed lot produces a *preço médio* matching nothing — not the broker, not the tax return, not intuition. |
| DL-007-05 | **Not configurable** (reinforces SPEC-002 DL-002-03). | Let users choose their convention | Two users' reports would become incomparable and a single user's history unreproducible — flip the setting and last year's realized gain changes. A change here is a versioned product decision with a migration. |
| DL-007-06 | **Rebuild-equals-incremental asserted in the test suite.** | Trust the incremental path; rebuild only for support | The incremental path is where subtle ordering bugs live, and they are invisible until someone reconciles. Asserting the two agree turns a class of silent corruption into a failing test. |
| DL-007-07 | **Rounding at display only.** | Round at each step to keep stored values tidy | Rounding intermediates accumulates error across hundreds of transactions until the average visibly diverges from the broker's. The stored value must carry full precision. |
| DL-007-08 | **A split ratio is derived and confirmed against B3's published factor.** *(2026-09-15, [#113](https://github.com/rafaelfqueiroz/allmywallet/issues/113).)* | Derive only; B3's factor only; manual ratio only | B3's Movimentação states a quantity, not a ratio. Derivation alone is wrong whenever earlier history is incomplete (a real account's reverse split followed shares still unclassified) and ambiguous for same-day split-and-grupamento pairs. B3's factor alone is keyed by issuer, not ticker, and has no class. Requiring both to agree applies an event only when two independent sources say the same thing, and a disagreement surfaces instead of corrupting every later average (BR-007-15). The classify form's ratio stays the manual fallback. |
| DL-007-09 | **A fraction sold at auction is treated by origin.** *(2026-09-15, #113.)* | Always a sale; always income | Brazilian IRPF guidance declares a bonificação fraction's auction proceeds as exempt income without changing *preço médio*, while a split or grupamento fraction is an alienação that counts towards the monthly exemption and recomputes the average. One rule would disagree with what the user must report for one of the two. |
| DL-007-10 | **An asset conversion is a grouped ledger event with exact cost conservation and no realised gain.** *(2026-09-18, [#121](https://github.com/rafaelfqueiroz/allmywallet/issues/121).)* | Reuse custody transfers; treat the source as a sale and target as a buy; ignore `Atualização` | A conversion changes the instrument, not the investment's economic cost. Reusing transfers cannot express one-to-many conversion or bind all legs atomically, while sale/buy invents cash and taxable gain. B3's `Atualização` is an absolute balance statement with no old code, so it is evidence only; an explicit conversion definition is what makes the cross-asset relationship reviewable instead of guessed. |
| DL-007-11 | **Cash stated on a conversion is a return of capital.** *(2026-09-21, [#143](https://github.com/rafaelfqueiroz/allmywallet/issues/143). The case it was written for was reclassified the same day as a liquidation — SPEC-005 DL-005-21 — so no definition uses it.)* | A pro-rata partial sale; income with no cost effect; a separate cost-reducing transaction type | A partial sale needs the value of the part received in kind, and B3 never states it. Treating the cash as income leaves cost overstated by it. A new transaction type would spread the rule across every engine, where one field on a leg that already exists carries it: the group invariant becomes Σ out cost = Σ in cost + Σ out cash, enforced in `core/` and by the database trigger. |
