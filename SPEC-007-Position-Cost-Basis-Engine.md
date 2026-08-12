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
| BR-007-05 | **Bonificação:** quantity increases; total cost increases by the value B3 attributes to the bonus shares, or zero where none is attributed; average recomputed. |
| BR-007-06 | **Subscription:** treated as a buy at the subscription price. |
| BR-007-07 | **Position fully closed then reopened:** average cost resets — a new lot begins. Residual cost from the closed lot must not carry over. |
| BR-007-08 | Positions are tracked per `(user, asset, institution)`, and aggregated across institutions for portfolio-level views. |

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
- Corporate event data sourcing — events arrive via SPEC-005 or manual entry.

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
