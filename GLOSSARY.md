# SlabScope

Research pages for graded trading cards: what a specific slab is worth, how sure we are, and why.

## Cards and grades

**Card**:
A printed card, independent of condition: one player, year, set, card number and parallel.
_Avoid_: Product, SKU

**Parallel**:
A variant print run of a Card (for example Silver or Gold /10), which makes it a different Card from the base version.
_Avoid_: Variant, refractor (unless that's the set's own name)

**Grader**:
The company that authenticated and graded a slab: PSA, BGS, SGC or CGC.
_Avoid_: Grading company, TPG

**Grade**:
A Grader's assessment of condition: a number on that Grader's scale plus an optional Designation.
_Avoid_: Score, rating

**Designation**:
A named tier that distinguishes Grades sharing the same number, such as BGS Black Label 10 vs. BGS Pristine 10. It is part of the Grade's identity.
_Avoid_: Label, subgrade

**Grade Ladder**:
The ordered list of one Grader's Grades, from lowest to highest, used to find the nearest Grade for anchoring.

**Graded Item**:
A Card at one specific Grade (Grader, number and Designation). It's the unit that gets valued.
_Avoid_: Slab (fine in UI copy, not in the model), listing

**Population**:
The number of slabs a Grader has issued for a Graded Item. "Population higher" is the count at higher Grades on the same Grader's Grade Ladder.
_Avoid_: Pop count, census

## Sales and valuation

**Sale**:
One completed sale of a Graded Item at a known price and time, whether or not any valuation uses it.
_Avoid_: Transaction, sold listing

**Comp**:
A Sale that one specific Valuation used after windowing and outlier removal.
_Avoid_: Using "comp" for any Sale

**Excluded Sale**:
A Sale in a Valuation's window that the Valuation did not use, recorded with a reason (for example, outlier).

**Listing**:
An active offer to sell a Graded Item at an asking price. Never a Sale and never a Comp.
_Avoid_: Ask (as a noun for the record)

**Valuation**:
A computed estimate for one Graded Item at one point in time: an Estimated Value, a Range, a Confidence and a Method.

**Estimated Value**:
The point estimate of a Valuation. It is not a price anyone has offered or will pay.
_Avoid_: Price, market price, offer, fair value

**Range**:
The low-to-high band around an Estimated Value.
_Avoid_: Spread, interval

**Confidence**:
How much a Valuation should be trusted: High, Medium, Low, or None (no Estimated Value).

**Method**:
How a Valuation was produced: Direct (from the Graded Item's own Comps), Anchored (from another Graded Item's Valuation scaled by a Grade Ratio), or Insufficient (no Estimated Value).

**Anchor**:
The Graded Item whose Direct Valuation an Anchored Valuation is scaled from.

**Grade Ratio**:
The typical price multiple between two specific Grades, measured across Cards or taken from the default table.

**Method Mix**:
The share of Graded Items valued Direct, Anchored or Insufficient at a point in time.
_Avoid_: Coverage (on its own, without saying of what)

## Data provenance

**Source**:
Where a Sale, Listing or Population figure came from: a named API, a hand-collected CSV, or the synthetic generator.

**Real Data**:
Records from an API or a hand-collected CSV that describe something that actually happened.
_Avoid_: Live data, production data

**Demo Data**:
Records produced by the synthetic Source. Always labeled as such wherever they appear, and never mixed with Real Data in one Valuation.
_Avoid_: Fake data, mock data

## Ledger

**Journal**:
The append-only, hash-chained record of every money movement. It is the only source of truth for Balances.
_Avoid_: Log, history table

**Transaction**:
One business event recorded in the Journal as a set of Entries that sum to zero (for example, an auction settling).
_Avoid_: Payment, transfer (both are kinds of Transaction, not synonyms)

**Entry**:
One debit or credit, in integer cents, to one Account within a Transaction.
_Avoid_: Line item, posting (as a noun)

**Account**:
A named bucket that Entries post to, such as a seller's payable, platform fee revenue, or cash-advance receivable.
_Avoid_: Wallet, user account

**Balance**:
The sum of an Account's Entries, always computed from the Journal and never stored as an editable value.

**Reversal**:
A Transaction that exactly cancels an earlier one. It's the only way to correct the Journal.
_Avoid_: Void, undo, delete

**Idempotency Key**:
A caller-supplied identifier that makes recording the same Transaction twice a no-op.

**Checkpoint**:
A published snapshot of the Journal's latest position and hash, used by outsiders to detect rewritten history.
_Avoid_: Snapshot (that word is for Population)

**Hammer Price**:
The winning bid when an auction closes, before any premium or fee.
_Avoid_: Sale price (the Sale's price includes the Buyer's Premium)

**Buyer's Premium**:
A percentage of the Hammer Price that the buyer pays on top of it.

**Seller Bonus**:
A percentage of the Hammer Price paid to the seller on top of it, instead of charging a seller fee.

**Cash Advance**:
Money paid to a seller upfront against an item's Estimated Value, then recovered from that item's sale proceeds.
_Avoid_: Loan (Lending is a separate product)

**Shortfall**:
The amount by which sale proceeds fall short of a Cash Advance, which the seller then owes.
