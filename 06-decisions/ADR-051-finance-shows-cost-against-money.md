# ADR-051 — Finance Shows What the Occasion Will Cost Against the Money

**Status:** Accepted

**Date:** 2026-12-11

**Domain(s):** Finance; Planning (what the occasion needs); Insights (progress, recommendations)

**Amends:** ADR-048 §3 (a budget with no planned amount), ADR-049 §4 (the plan and the items), ADR-049 §7 (what every member sees); Finance PRD FR-001, FR-006, §7, §8

**Builds on:** ADR-049 (a budget plan the committee keeps up to date), ADR-050 (planning around what the occasion needs)

---

# Context

Since ADR-050, the occasion's needs list prices itself: vendor list prices, quotes and the committee's own estimates become budget lines on their own. The Finance page has not caught up.

**1. Lines from the needs list are labelled as the wrong thing.** Pamora knew two kinds of line it adds itself: from a booking, and "arranged outside Pamora". A line from the needs list fell into the second. A venue priced from Demo Hall & Hotel's list price read "Arranged outside Pamora". It could not be changed in Finance, and nothing said where it could.

**2. The page shows money coming in, not what the occasion will cost.** The opening figures are pledged, received and still owed. What the occasion will cost appears only on the last part of the page, Budget, and only to those who may see the budget. An occasion with 29 million pledged and about 4.9 million of costs could not see at a glance that the pledges cover the costs.

**3. The target had to be typed in.**
* The items' total now fills itself from the needs list.
* The planned amount (the target) was still a number someone had to type.

Until someone typed it, there was no target, no "still to raise", no status and no progress towards a target. A committee using Pamora for the first time did not know it had to.

**4. Items not yet priced were silent.** An occasion listing an MC, a DJ and a photographer with no estimate showed a cost that left them out, and said nothing.

**5. The budget listed categories the occasion did not use.** Every budget is made with seven default categories. Transport, Entertainment and Miscellaneous sat empty beside the needs list's own categories.

**6. Two progress bars meant different things.** One showed the share raised towards the target, the other the share of pledges received. Side by side they read as the same thing.

---

# Decision

## 1. A line from the needs list says so

A budget line Pamora adds from the needs list (ADR-050 §5) is a third kind of line, beside lines from a booking and lines arranged outside Pamora. Its label says where its figure came from, using the same words as Planning (ADR-050 §5a):

* "Your estimate"
* "List price · \<vendor\>"
* "Quote · \<vendor\>"

The vendor shows as its supplier. Like the other lines Pamora adds, it changes only where it comes from. The line links to the item in Planning, where it is changed.

An item got outside Pamora keeps the label "Arranged outside Pamora".

## 2. The target follows the items' total, unless the committee set its own

This is the rule ADR-050 §5a set for vendor prices, applied to the target. The target is:

* **the planned amount the committee typed**, once it has typed one;
* **otherwise, what the budget items add up to.**

"Use the items' total" hands the target back to the items. With no items and no typed amount there is still no target, so no status and no "still to raise" (ADR-048 §3).

The status (ADR-049 §5), funding progress and still to raise (ADR-049 §6) are worked out from the target, whichever it is. The page says which it is: "Follows the budget items" or "Set by the committee".

* **Existing budgets with a planned amount** keep it as their own.
* **Budgets with none** follow their items.

ADR-049 §4's offer to "make the items' total the planned amount" becomes "use the items' total".

## 3. Cost against money opens the page, for every member

The Finance page opens with one card, for every member:

* **the target:** what the occasion is expected to cost;
* **pledged:** with how many people pledged;
* **received;**
* **spent;**
* **in hand.**

One sentence gives the answer:

| Answer | When |
|---|---|
| "Payments and confirmed pledges cover the target." | What was received, plus what confirmed pledges still owe, is at least the target. |
| "Short by TZS X." | They come to less than the target. X is the still to raise (ADR-049 §6). |
| "No cost planned yet." | There is no target. |

Pending pledges are shown apart, as now.

The target was already shown to every member (ADR-049 §7). Under §2, when the target follows the items, every member therefore sees what the items add up to. The categories, items, expenses and receipts stay with `finance.view_budget`.

## 4. Items not priced yet are named

Beside the target, the page names the items on the needs list that have no figure yet, for example "4 items not priced yet: MC, DJ, Photography, Makeup". It links to Planning.

Items counted are those still needed, with no estimate, quote, list price, booking or agreed price. Items no longer needed are left out. The needs list is already open to every member in Planning, so this is shown to every member.

## 5. The budget lists the categories in use

The Budget part lists each category that has budget lines or spending. Empty categories are hidden from the list, but are still offered when adding a budget item or recording an expense. The seven default categories are still made with each budget (ADR-048 §4), so nothing about adding or recording changes.

## 6. One bar

The two progress bars become one. It measures against the target, or, with no target, against what was pledged. It shows:

* what was received, solid;
* what confirmed pledges still owe, lighter;
* the rest is the gap.

## 7. The occasion's currency

Amounts show in the budget's currency, not a fixed "TZS".

---

# Consequences

* **The first thing a committee sees answers whether the money is enough.** It needs no typed target, since the needs list sets one.
* **Every occasion that lists what it needs gets a status, a still-to-raise and a progress bar without extra work.** The "Target reached" progress step (ADR-050 §6) can now be reached on occasions that never typed a target.
* **A committee that types a target keeps it.** The items' total still shows beside it with the difference (ADR-049 §4).
* **Members see the expected cost when the target follows the items.** This is consistent with ADR-049 §7 and the custom of announcing the lengo. A committee that wants the cost kept private can type its own target.
* **Insights reads the same target.** Readiness and the budget recommendation therefore apply to more occasions.
* **The budget looks like the occasion, not a template.**
* **The status rarely warns while the target follows the items.** The target and the items' total are then the same, so "At Risk" means spending in a category ran past what its items plan.

---

# Related Documents

* [Finance PRD](../02-product/prd/04-finance.md) — FR-001, FR-006, §7, §8
* [ADR-048](ADR-048-corrections-by-reversal-and-spending-without-a-plan.md), [ADR-049](ADR-049-a-budget-plan-the-committee-keeps-up-to-date.md), [ADR-050](ADR-050-planning-around-what-the-occasion-needs.md)
* [Planning PRD](../02-product/prd/03-planning.md) — FR-008 What We Need
