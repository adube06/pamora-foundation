# ADR-050 — Planning Around What the Occasion Needs

**Status:** Accepted

**Date:** 2026-12-10

**Domain(s):** Planning (owner); Finance (planned cost), Marketplace (bookings settle items), Insights (readiness, Overview)

**Amended by:** ADR-057 (§7: the programme can start ready-made, items are edited and removed, names to announce sit beside it, and it can be shared)

**Amends:** Marketplace PRD FR-014 (a warning before booking an item twice); ADR-035 (vendor needs: own items, estimates, no "Arrange" or payment tasks, chosen rather than started by default); ADR-003 (milestones are worked out, not kept by hand); Planning PRD §4 (Milestone, Timeline Event, Vendor Need), §6 (FR-005, FR-006, FR-008), §9 (Templates), §10 (Domain Events); Finance PRD §4 (Budget Item origins), FR-001

**Builds on:** ADR-030 §9 (booking costs in the budget), ADR-036 (venue packages), ADR-048 §3 (a budget made without a plan), ADR-049 (a budget plan the committee keeps up to date)

---

# Context

A committee plans an occasion the way it is done on paper. It lists what is needed (the hall, food, a tent, chairs, sound, a burial permit), finds someone for each, agrees a price, and pays. Pamora's Planning tab did not follow that order.

* **"Arrange …" everywhere.** Each vendor need created a task named "Arrange Venue", "Arrange Catering", "Arrange MC" and so on. An outside vendor added "Pay the deposit to …" and "Pay the balance to …". One thing to get became up to three tasks, and committees added their own ("Find a venue") beside them.
* **The list was imposed, and too narrow.** Needs were created from the type's defaults when the occasion was made, without anyone choosing them. They could only be vendor categories, so "Turubai" had to be "Rentals", and a burial permit or transport for relatives could not be listed at all. The list also lived on the Marketplace tab, not in Planning.
* **No cost until a vendor was chosen.** A need had no estimate, so Finance could not say what the occasion would cost until everything was booked.
* **A chosen vendor's cost could be lost.** When the occasion had no budget yet, a booking's or outside vendor's planned cost was skipped and never added later.
* **Milestones and the timeline were empty forms.** A milestone was a name and tasks ticked by hand. A timeline event was a name and a time. Neither told a first-time user anything.

---

# Decision

## 1. What the occasion needs is the heart of Planning

The occasion's list of needs ("What we need", *Mahitaji*) moves to the top of the Planning tab. An item is one of two kinds:

* **From a vendor:** it has a vendor category, so Pamora can find vendors for it, and it may carry its own name ("Tent" and "Chairs", both in Rentals). Several items may share a category.
* **Own item:** a name only ("Burial permit", "Rice 50 kg", "Transport for relatives"). It is got by the committee itself.

## 2. The committee chooses the list

A new occasion starts with no items. The first time Planning is opened, it offers its type's **suggestions**, with the usual ones ticked, plus "Add your own". Nothing is created until the committee confirms. Items can be added at any time afterwards.

Suggestions are reference data per occasion type. Each one names its kind, category (for vendor items), name, how many days before the occasion it should be settled, and whether it is ticked by default. The first set:

| Type | Ticked | Offered |
|---|---|---|
| Wedding | Venue, Food, Decoration, MC, Photos & video | Sound / DJ, Makeup, Drinks, Cake, Transport |
| Funeral | Tent, Chairs, Food, Transport, Burial permit | Sound, Coffin |
| Birthday | Venue, Food, Decoration, Cake | Photos & video, Sound / DJ |

Occasions that already have needs keep them.

## 3. What an item carries

* an **estimate**: an amount, or a quantity times a unit price;
* the **person responsible**, a committee member;
* a **settle-by date**, from the suggestion and changeable;
* notes.

Its status reads as a simple path:

**Needed → Asking → Quote received → Chosen**, or **Not needed**.

"Chosen" covers booked on Pamora, included in a booked package (ADR-036), and arranged outside Pamora. An own item is chosen by recording that it was got, with the price paid or agreed and, optionally, from whom.

Once chosen, the item shows **what has been paid against it**: the expenses recorded against its budget line or its booking's lines (ADR-049 §3). It reads as **Paid** when that covers its price.

## 4. The item is the to-do

An item has **no "Arrange …" task**, and an outside vendor no longer adds deposit or balance tasks. The deposit shows on the item. Tasks are kept for real one-off jobs ("Print the programme", "Meet the pastor").

Existing tasks made for needs (the "Arrange …" tasks and the deposit and balance tasks) are removed from the task list. Their history stays in the activity log.

Items past their settle-by date still lower readiness. Items still needed, soonest first, appear with tasks in the Overview's "Next up" (Insights PRD FR-007).

## 5. Costs reach Finance from the first estimate

Finance keeps one planned budget line per item, with the origin `need:{item}` (ADR-049 §1: such lines change only through the item):

| The item | Its budget line |
|---|---|
| Needed, Asking or Quote received, with an estimate | the estimate |
| Arranged outside Pamora, or own item got | the agreed price, named with the vendor |
| Booked on Pamora, or included in a package | removed: the booking's own lines carry the cost (ADR-030 §9) |
| Not needed, or no estimate | removed |

A line that already has expenses against it is set to zero instead of removed. The line sits in the budget category named after the item's vendor category; own items go to "Other".

**If the occasion has no budget, one is created**, with no planned amount (ADR-048 §3). The same applies to booking costs. Bookings and outside vendors whose planned cost was skipped for lack of a budget are added once, when this decision ships.

A booking settles every open item in the category it was booked for (ADR-035 §4). A booking cancelled, or an outside vendor who fell through, puts the item back to Needed and its line back to the estimate.

## 5a. Vendor prices fill the estimate, unless the committee set its own

An item's estimate fills itself from what vendors have priced, so the expected cost shows before anything is booked:

| What has happened | The vendor price for the item |
|---|---|
| A direct request went out with items chosen from the vendor's catalog | the **list price** of what was chosen for the item's category, as the estimate tool prices it (ADR-029 §5) |
| A vendor sent a quotation | the **quoted** amount for the category; quotes replace list prices |
| Several vendors priced the same category | the **highest**, so the budget is never understated, with the range and count shown |
| The request was cancelled, declined or turned down | that vendor's price no longer counts |

A selection or quotation is split by category as bookings are (ADR-030 §9): its lines by their item's category, unnamed lines shared out. Items priced on request add nothing until quoted.

**Who wins.** The estimate follows the vendor price until someone on the committee types an estimate. That figure is **their own** and stays. The vendor price is then shown beside it with **Use vendor price**. Clearing the estimate hands it back to the vendor price. Estimates typed before this amendment count as the committee's own.

Where several items share a category (Food and Cake are both catering), the vendor price goes to the first one still needed. A booked category's price shows on the first item it settles, not on every one, so nothing is counted twice.

Each item says where its figure comes from: *Your estimate*, *List price · {vendor}*, *Quote · {vendor}*, or *3 quotes · {low}–{high}*.

The budget line follows the estimate as in §5. When the booking is accepted, the booking's lines take over.

## 5b. One vendor for several items

**Items with one vendor show together.** Examples:
- one request priced to the same vendor;
- one booking that settles several categories, such as a venue with its catering and decoration.

They appear under the vendor's name with their total, for example *Demo Hall & Hotel — Venue, Catering, Decoration · ≈ TZS 4,580,000*. This makes plain that the catering is part of the venue, not a cost on top.

**A warning before booking an item twice.** A quotation shows, before it is accepted, which of its categories are already booked or included with another vendor: *Catering is already booked with Demo Hall & Hotel*. Accepting it is still allowed, since a second caterer may be wanted, and it is then listed as an item of its own (§4, ADR-035 §4).

**Requests no longer needed can be withdrawn.** Once an item is chosen, it lists the other open requests that asked only for things already chosen, with **Withdraw them**. Such a request is cancelled as if the host had cancelled it: vendors are told and its open quotations closed. A request that still covers something needed is never withdrawn this way.

## 6. Progress steps are worked out, not ticked

Milestones are no longer created by hand on the Planning tab. The tab shows the occasion type's **progress steps**, each worked out from data:

| Wedding, Birthday | Funeral |
|---|---|
| Committee formed (two or more active members) | Committee formed |
| Venue chosen | Tent and chairs chosen |
| Everything chosen (every item needed is chosen) | Food chosen |
| Target reached (received at least the planned amount) | Transport chosen |
| Cards sent (every guest card sent) | Money in for the costs (received at least the expected cost) |
| The day | The day |

A step about an item the committee did not list is left out. Milestones made by hand before this decision stay visible, read-only. The milestone endpoints remain for older app versions.

## 7. The timeline becomes the Ratiba

A timeline event gains a **place** and a **person responsible** (free text, so it can be the pastor or the MC). The Ratiba shows:

* **Key dates**, worked out: the settle-by dates of items still needed, and the day;
* **The programme of the day**: events on the occasion's date, by time;
* **Other dates**: events on any other day (committee meetings, a fitting).

## 8. Tasks are simple

A task is created with a title, a person and a due date. Priority, group (checklist) and what it depends on are in the task's details, not on every row.

## 9. Events

* **VendorNeedCostChanged** (Planning): an item's estimate (typed or from a vendor price), status or agreed price changed. Finance brings the item's budget line in line with §5.
* **VendorNeedsChosen** (Planning): the committee confirmed its list from the suggestions.
* Planning listens to Marketplace's BookingRequestSent, BookingRequestCancelled, BookingRequestDeclined, QuoteSubmitted, QuoteRejected, BookingAccepted and BookingCancelled to keep vendor prices current (§5a).
* VendorNeedArrangedOutside and VendorNeedReopened stay. Finance now reads the cost from VendorNeedCostChanged.

## 10. Language

The Planning tab is in Swahili and English, like the rest of the workspace (ADR-039).

---

# Consequences

* A first-time user meets one list in the order they think: what we need, who is on it, what it costs, whether it is chosen and paid.
* Finance shows an expected cost from the first vendor price or estimate, without anyone typing a figure, and a chosen vendor's price can no longer be lost for want of a budget.
* The task list holds only real jobs; "Arrange" disappears.
* Milestones need no upkeep, but committees can no longer name their own; that can return later if asked for.
* A venue that also caters reads as one vendor for both, and a second caterer is booked only knowingly.
* Readiness and the Overview keep working from the same items.
* Older app versions that still read "Arrange …" tasks see them gone, and still see the items through the needs endpoints.

---

# Related Documents

* [ADR-003 — Planning Domain Hierarchy](ADR-003-planning-hierarchy.md)
* [ADR-035 — Occasion Vendor Needs](ADR-035-occasion-vendor-needs.md)
* [ADR-036 — Venue Packages and House Categories](ADR-036-venue-packages-and-house-categories.md)
* [ADR-048 — Corrections by Reversal, and Spending Without a Plan](ADR-048-corrections-by-reversal-and-spending-without-a-plan.md)
* [ADR-049 — A Budget Plan the Committee Keeps Up to Date](ADR-049-a-budget-plan-the-committee-keeps-up-to-date.md)
* [Planning PRD](../02-product/prd/03-planning.md)
* [Finance PRD](../02-product/prd/04-finance.md)
