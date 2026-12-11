# ADR-049 — A Budget Plan the Committee Keeps Up to Date

**Status:** Accepted

**Date:** 2026-12-10

**Domain(s):** Finance; Insights (budget recommendation)

**Amends:** Finance PRD §4 (Budget, Budget Category, Budget Item, Expense), §7 (Funding Progress), §8 (Budget Status), §9 (Domain Events), §11 (Permissions); People PRD "Seeing the money"

**Amended by:** ADR-051 (§4: the target follows the items' total until the committee sets its own; §7: the opening card shows cost against money)

**Builds on:** ADR-004 (ledger-first), ADR-030 §9 (booking costs in the budget), ADR-035 (vendor needs), ADR-048 (corrections by reversal, spending without a plan)

---

# Context

A committee's budget is a sheet of lines: what each thing will cost, often written as a quantity times a price ("300 chairs × 500"), with the supplier named. The sheet changes all the time: a quotation comes in lower, a line is cut, a typo is fixed. What the committee asks of it is:

* Does the plan fit what we mean to spend?
* How much more do we still need to raise?
* How much do we still owe the suppliers, and does the money in hand cover it?

Until now Pamora could not answer any of these.

* **Budget items could not be changed or removed.** They were treated like ledger entries, but they are a plan: no money moved. ADR-004's append-only rule is for money, not for estimates.
* **The planned amount and the items were never compared.** The planned amount is one typed number; the items add up to another. Nothing said when the items came to more than the plan.
* **The budget status only looked at what was spent.** A new budget showed "Under Budget" because nothing had been spent yet. A plan whose items already came to more than the planned amount kept showing "Under Budget" until the money was gone. The Finance PRD names the four states but never defined them.
* **Expenses were not linked to what they paid for.** So no one could see what was still to pay on a line.
* **Funding Progress counted pledges twice.** It added a confirmed pledge in full on top of the payments already made against it. A person who pledged 100,000 and paid 60,000 counted as 160,000.
* **Members never saw the target.** In michango the "lengo" (what the family hopes to raise) is announced. Under ADR-048 §5 members saw what was spent and in hand, but not what was being raised towards.

Two smaller gaps sit alongside these:

* The Finance PRD's FR-001 says categories are editable, which contradicts ADR-048 §4 (categories are added, never renamed or removed).
* Expenses that Pamora records from a booking payment were saved as typed in. That let them be reversed in Finance, which ADR-048 §1 forbids.

---

# Decision

## 1. Budget items are a plan, and can be changed

Those who may edit the budget can change a budget item's name, category, cost, quantity, unit price and supplier, and can remove it. Each change is recorded in the activity log, with what it was before and after. This is the audit trail ADR-004 asks for, without making the plan append-only.

The limits are:

* **Lines from a booking or an outside arrangement** (ADR-030 §9, ADR-035 §5) say so. They change only through the booking or the vendor need, as now.
* **A line with expenses against it** cannot be removed, and cannot move to another category. Its cost can be set to 0 instead, so the record of what was paid stays.

## 2. What a budget item carries

A budget item has a category, a name and an estimated cost. It may also have:

* **a quantity and a unit price:** when both are given, the estimated cost is worked out from them;
* **a supplier.**

## 3. An expense can say which budget item it paid for

An expense may name one budget item in its own category. It is optional. For each item, this gives:

* **paid:** the expenses against it;
* **still to pay:** the estimate less what was paid, never below 0.

For each category, **still to pay** is what its items plan, less everything spent in the category, never below 0. Spending not linked to an item still counts against the category's plan, so nothing is counted twice. The total still to pay to suppliers is the sum over the categories.

Other links:

* A reversal keeps the link of the expense it reverses.
* An expense Pamora records from a booking payment is linked to that booking's line in the category. It is marked as from a booking, with the vendor as who was paid.

## 4. The plan and the items are compared

The budget shows the items' total beside the planned amount, with the difference. When they differ, those who may edit the budget can make the items' total the planned amount in one step. With no planned amount yet, the items' total is offered as the plan.

A budget can be made with no planned amount (ADR-048 §3 already allows this when the first expense creates one). Its name is optional and defaults to "\<occasion\> budget".

Those who may edit the budget can add a category from the budget itself, not only while recording an expense. Categories are still never renamed or removed (ADR-048 §4).

## 5. The budget status is defined

The status uses each category's **expected cost**: the larger of what its items plan and what was spent in it. The budget's expected cost is the sum over its categories, which is the same as what was spent plus what is still to pay.

With a planned amount, the status is the first of these that applies:

| Status | When |
|---|---|
| **Over Budget** | What was spent is more than the planned amount. |
| **At Risk** | The expected cost is more than the planned amount, or what was spent is 90% of it or more. |
| **On Track** | Otherwise. |

**"Under Budget" is dropped.** While planning it only meant that nothing had been spent yet, which told the committee nothing.

With no planned amount there is no status (ADR-048 §3). Insights' budget recommendation follows the same rule:

* **critical** when Over Budget;
* **warning** when At Risk.

## 6. Funding is counted once

Each Confirmed Pledge counts only for the part not yet paid. Payments already count as received.

* **Funding Progress** = (received + what confirmed pledges still owe) ÷ planned amount.
* **Still to raise** = planned amount − received − what confirmed pledges still owe, never below 0.

What pending pledges still owe is shown separately and is not counted.

## 7. Every member sees the target

ADR-048 §5 is extended. Every member sees:

* the planned amount (the target);
* the funding progress;
* what is still to raise.

The categories, items, expenses and receipts stay with `finance.view_budget`.

## 8. Events

The Finance Domain emits:

* **BudgetItemAdded:** already emitted, now listed.
* **BudgetItemAdjusted:** already emitted when a booking or vendor need changes a line, now listed.
* **BudgetItemUpdated**
* **BudgetItemRemoved**
* **BudgetCategoryAdded**

---

# Consequences

* **The plan can be kept current, and every change is traceable.** Lines from bookings cannot be changed in two places.
* **The status warns while there is still time to act.** It does so as soon as the items come to more than the plan, not only once the money is spent.
* **"Still to pay to suppliers" and "money in hand" can be read together.** That answers the treasurer's question at every meeting.
* **Linking an expense to an item is optional.** Older expenses and quick entries have no link. They still count against their category's plan, so the figures stay right; only the item-level "paid" is missing for them.
* **Funding Progress is lower than before wherever people had paid part of a confirmed pledge.** The old figure overstated it.
* **Members see the target.** A committee that wants the target kept private cannot hide it. This follows Product Philosophy Principle 6 and the custom of announcing the lengo.
* **The Insights PRD's example is unchanged.** "Budget exceeds the planned amount." remains; an At Risk warning is added beside it.

---

# Related Documents

* [Finance PRD](../02-product/prd/04-finance.md) — §4, FR-001, FR-002, FR-005, FR-006, §7, §8, §9, §11
* [People PRD](../02-product/prd/02-people.md) — Seeing the money
* [ADR-004](ADR-004-financial-ledger-architecture.md), [ADR-030](ADR-030-requests-quotations-holds-and-bookings.md), [ADR-048](ADR-048-corrections-by-reversal-and-spending-without-a-plan.md)
* [Insights PRD](../02-product/prd/08-insights.md) — Recommendations
* [Product Philosophy](../00-overview/03-product-philosophy.md) — Principle 6
