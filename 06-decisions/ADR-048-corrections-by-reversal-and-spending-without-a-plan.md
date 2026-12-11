# ADR-048 — Corrections by Reversal, and Spending Without a Plan

**Status:** Accepted

**Date:** 2026-12-10

**Domain(s):** Finance; Media (receipts)

**Amends:** Finance PRD §4 (Budget, Budget Category, Contribution, Expense), §9 (Domain Events), §11 (Permissions); People PRD "Seeing the money"

**Builds on:** ADR-004 (ledger-first), ADR-027 (manual recording), ADR-046 (contributors), ADR-047 (payments to the family's own account)

**Amended by:** ADR-049 (§3: the budget status is defined and "Under Budget" dropped; §4: categories can also be added from the budget; §5: every member also sees the target and what is still to raise); ADR-051 (§3: with no planned amount, the target follows the budget items' total)

---

# Context

ADR-004 makes contributions and expenses append-only, but it does not say how a mistake is put right, which details each entry carries, or what happens when a committee spends before it has a plan.

In practice:

* A treasurer types a wrong amount, the wrong person or the wrong category, or records the same thing twice. Without a way to correct it, every total and status built on it stays wrong.
* Many committees never set a planned amount but spend from the first week. An expense needs a budget category (BR-020), and a category needs a budget, so their spending could not be recorded at all.
* At every committee meeting the treasurer is asked how much money is in hand, in cash and on each account. Nothing showed it, and expenses did not record how they were paid.
* Members ask the same question. Product Philosophy Principle 6 names budgets, contributions and expenses as things people should see. Until now, only those holding `finance.view_budget` saw any spending figure.

The Payments work (Finance PRD 1.5.0) already added reference codes and reversal entries to Contribution, and the event ContributionReversed, without an ADR. This ADR records that decision too, so Section 4 and Section 9 of the Finance PRD change through an ADR, as the PRD's stability rules require.

---

# Decision

## 1. Mistakes are corrected by reversal

A contribution or an expense is never edited or deleted. A wrong one is **reversed**: a new entry of the opposite amount, linked to the one it reverses, with the reason, an optional note, the day of the reversal and who reversed it. Totals add both, so the original no longer counts. The original stays on every list, struck through. A reversal cannot be reversed, and an entry is reversed only once.

* Reasons for a payment: wrong amount, wrong person, recorded twice, money never came.
* Reasons for an expense: wrong amount, wrong category, recorded twice, did not happen.

Changing an expense's category is a reversal followed by a new expense.

An expense that Pamora recorded from a vendor booking's payment (ADR-030 §9) is corrected on the booking, not reversed in Finance.

The Finance Domain emits **ContributionReversed** and **ExpenseReversed**.

## 2. What each entry carries

* **Contribution:** adds its reference code (the M-Pesa, Tigo Pesa, Airtel Money or bank code) and its source (typed in, or from an imported list).
* **Expense:** what it was for (required), who was paid (optional), how it was paid (cash, mobile money, bank transfer, other), the reference code, its source (typed in, or from a booking), and receipt photos.

A reference code is never used twice by entries that still stand. A new entry that looks like one already recorded asks first, but is not refused:

* for a payment: same person, amount and day;
* for an expense: same category, amount and day.

Receipts are Media assets attached to the expense. Only those who may see the budget can open them, and they do not appear on the Media page for anyone else.

## 3. Spending without a plan

A Budget's planned amount is optional. If an occasion has no budget, its first expense creates the budget, with the default categories and no planned amount. Until a planned amount is set:

* the spending and funding percentages are not shown;
* the budget status (Under Budget … Over Budget) is not shown;
* nothing pretends a plan exists.

Those who edit the budget can set the planned amount at any time. BR-020 still holds: every expense belongs to a Budget Category.

## 4. Categories can be added

Whoever records expenses may add a Budget Category while recording one. Categories are not renamed or removed, so past expenses keep the category they were recorded under.

## 5. Every member sees what was spent and what is in hand

Every member sees two figures:

* **total spent;**
* **money in hand**: what was received, less what was spent.

The expense list, its receipts, the categories and the budget plan stay with `finance.view_budget`.

Money in hand is also shown by how it was paid (cash, mobile money, bank transfer, other) to those who may see the budget, so the treasurer can check each figure against the cash held and each account.

---

# Consequences

* Every correction leaves a trail of who corrected what, when and why. No total is patched by hand, which is what ADR-004 asks for.
* A wrong category takes two steps (reverse, record again). That is deliberate: the history shows the change.
* Committees without a plan can record spending from day one. Screens and reports must handle a budget with no planned amount. Insights' readiness score already treats a missing planned amount as "no plan".
* Money in hand by method is only as good as the methods recorded. Older expenses have none and count under Other.
* Members gain two figures about spending but no detail. That is a deliberate middle ground between Principle 6 and the privacy of payees and amounts.
* Receipts become Media assets with a stricter rule than other occasion media. Media's download rule and its page now know about expense receipts.

---

# Related Documents

* [Finance PRD](../02-product/prd/04-finance.md) — §4, FR-004, FR-004a, FR-005, FR-005a, FR-006, §9, §11
* [People PRD](../02-product/prd/02-people.md) — Seeing the money
* [ADR-004](ADR-004-financial-ledger-architecture.md), [ADR-027](ADR-027-manual-financial-recording-during-mvp.md), [ADR-030](ADR-030-requests-quotations-holds-and-bookings.md), [ADR-047](ADR-047-contribution-payments-to-the-familys-own-account.md)
* [Business Rules](../02-product/05-business-rules.md) — BR-020, BR-022
* [Product Philosophy](../00-overview/03-product-philosophy.md) — Principle 6
