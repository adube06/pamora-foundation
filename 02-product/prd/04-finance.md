# Finance Domain PRD

**Version:** 1.9.0

**Status:** Approved

**Stability:** Mixed (see [Stability Within a Domain PRD](../01-prd.md#stability-within-a-domain-prd))

---

# 1. Purpose

The Finance Domain manages all financial activities related to an Occasion.

It provides complete visibility into planning finances without attempting to replace full accounting software.

The objective is financial clarity throughout the Occasion lifecycle.

---

# 2. Business Goals

Enable Hosts and authorized Committee Members to:

* Plan budgets.
* Track contributions.
* Monitor expenses.
* Compare planned versus actual costs.
* Understand overall financial readiness.

---

# 3. Scope

The Finance Domain owns:

* Budget
* Budget Categories
* Budget Items
* Contributors (ADR-046)
* Pledges
* Contributions
* Contribution Rules (ADR-046)
* Expenses
* Financial Summary

It does **not** own:

* Payment Gateway Integrations
* Vendor Services
* Accounting
* Bank Reconciliation

---

# 4. Core Entities

## Budget

Represents the financial plan for an Occasion.

Stored attributes:

* Budget ID
* Occasion ID
* Name
* Currency
* Planned Amount
* Status
* Created By
* Created At

The Planned Amount is optional. When an Occasion has no Budget, its first Expense creates one, with the default categories and no Planned Amount; percentages and the Budget Status are shown only once a Planned Amount is set (ADR-048 §3). A Budget can also be made with no Planned Amount, and its Name defaults to "<occasion> budget" (ADR-049 §4).

A Budget has many Budget Categories (a separate entity, see below) — Categories are a relationship, not a field on Budget.

Current Spending, Remaining Balance, Total Received, and Total Expense are **not** stored on Budget. They are derived values, calculated at read time from Budget Items, Pledges, Contributions, and Expenses, per the ledger-first architecture below (see ADR-004). Storing them here would contradict that architecture.

---

## Budget Category

Examples:

* Venue
* Catering
* Decoration
* Transport
* Photography
* Entertainment
* Miscellaneous

Every Budget starts with these. Whoever records expenses may add a category while recording one, and whoever edits the budget may add one from the budget; categories are not renamed or removed, so past expenses keep theirs (ADR-048 §4, ADR-049 §4).

---

## Budget Item

Represents an individual planned cost.

Example:

Decoration

Estimated Cost:

TZS 800,000

A Budget Item has a category, a name and an estimated cost. It may also carry a quantity and a unit price (the estimated cost is then worked out from them) and a supplier. Budget Items are a plan, not money that moved: those who edit the budget may change or remove them, and every change is recorded in the activity log. Items a booking or an item of what the occasion needs added say so and change only through it: a need's line follows its estimate, then its agreed price, and goes when the need is booked or dropped (ADR-050 §5), and says where its figure came from (your estimate, list price or quote, with the vendor) and links to the item in Planning (ADR-051 §1); an item with expenses against it is not removed or moved to another category (ADR-049 §1, §2).

---

## Contributor (Mchangiaji)

A person expected to contribute to an Occasion: a name and, usually, a phone number, unique per Occasion. Committee members are added automatically; others are added by the committee, one by one or from a list. Being a Contributor gives no access to the Occasion. A Contributor may be marked *Not contributing*. See [ADR-046](../../06-decisions/ADR-046-contributors-pledge-links-and-contribution-rules.md).

---

## Contribution Rules

Optional, per Occasion: a minimum per person (never a maximum), the date pledging closes, the contribution deadline (shown, never enforced), and how to pay (ADR-046 §5).

---

## Pledge

Represents a commitment to contribute.

Every Pledge belongs to a Contributor. It is made either by the committee or by the Contributor themself, through their personal pledge link or "My pledge" (ADR-046 §4).

A Pledge is not confirmation that money has been received.

Possible statuses:

* Pending
* Confirmed
* Cancelled
* Expired

---

## Contribution

Represents money actually received.

Possible sources:

* Mobile Money
* Bank Transfer
* Cash
* Card (Future)

Every Contribution may reference a Pledge but is not required to. Every Contribution belongs to a Contributor; people who never pledged contribute normally.

A Contribution may carry the payment's reference code (the M-Pesa, Tigo Pesa or bank transaction code) and records where it came from: typed in, or brought in from an imported list. A Contribution is never edited or deleted; a wrong one is reversed by a new entry (FR-004a, ADR-004, ADR-048).

---

## Expense

Represents money spent.

Required fields include:

* Amount
* Category
* Date
* What it was for
* Recorded By

An Expense may also carry who was paid, how it was paid (cash, mobile money, bank transfer, other), the payment's reference code, and receipt photos (Media assets, seen only by those who may see the budget). It records where it came from: typed in, or from a vendor booking's payment (ADR-030 §9). It may name the Budget Item it paid for, in its own category (ADR-049 §3). An Expense is never edited or deleted; a wrong one is reversed by a new entry (FR-005a, ADR-048).

---

# 5. Financial Dashboard

The dashboard should always display:

* Planned Budget
* Total Pledged
* Total Received
* Total Expenses
* Money in Hand (received, less spent)
* Remaining Budget
* Funding Progress
* Still to Raise (planned, less received, less what confirmed pledges still owe)
* Spending Progress
* Still to Pay to suppliers

Users should understand financial health within seconds.

---

# 6. Functional Requirements

## FR-001 — Create Budget

Priority: Critical

The Host may create a Budget during Occasion setup.

Acceptance Criteria:

* Budget created, with or without a planned amount; its name is optional.
* A budget is also made, with no planned amount, by the first expense (ADR-048 §3), the first estimate of what the occasion needs, or the first booking or outside vendor (ADR-050 §5). Booking and outside-vendor costs skipped earlier for want of a budget are added once.
* Default categories available.
* Those who edit the budget can add categories from the budget. Categories are not renamed or removed (ADR-048 §4).
* The planned amount can be set or changed at any time. Until the committee sets one, the target follows what the budget items add up to; "Use the items' total" hands it back to them. The budget shows which it is, and its items' total beside the planned amount, with the difference (ADR-049 §4, ADR-051 §2).
* The budget lists the categories that have items or spending; empty ones are still offered when adding an item or recording an expense (ADR-051 §5).
* The budget can be downloaded as Excel: each category's items with supplier, quantity, unit price, estimate, paid and still to pay, and the totals.

---

## FR-002 — Add Budget Item

Authorized users may add Budget Items.

Acceptance criteria:

* An item has a category (chosen, never pre-selected), a name and an estimated cost. A quantity and unit price are optional; given both, they work out the estimate. A supplier is optional.
* Those who edit the budget can change an item or remove it. The activity log records what it was before and after (ADR-049 §1).
* Items added by a booking or an outside arrangement are labelled as such and are changed only through it.
* An item with expenses against it cannot be removed or moved to another category; its cost can be set to 0.
* Each item shows what was paid against it and what is still to pay.

---

## FR-003 — Record Pledge

Users may record financial promises.

Pledges should appear immediately within funding progress.

Acceptance criteria (ADR-046):

* A pledge is recorded by choosing a Contributor; their name and phone are filled in. Typing a new name adds a Contributor, reusing one with the same phone.
* Each Contributor has a personal pledge link, shared from the organiser's WhatsApp. The page needs no account and shows only the occasion, the Contributor's own pledges and payments, the rules and how to pay.
* A pledge made through the link or "My pledge" is Pending, must reach the minimum, and can be changed by the Contributor until it is confirmed.
* After pledging closes, the link accepts no new or changed pledges; the committee can still record late ones.

## FR-003a — Contributor List

The committee sees every Contributor with what they pledged, paid and still owe, and their status (Not pledged yet, Pledged, Paid part, Paid in full, Not contributing). Committee members appear automatically; others are added one by one or from an Excel file or pasted lines. Those who may record pledges manage the list and share links (ADR-046 §1, §6).

## FR-003b — Contribution Rules

Those who may edit the budget set an optional minimum per person, the date pledging closes, the contribution deadline, and how to pay. The deadline never stops a contribution from being recorded (ADR-046 §5).

## FR-003c — Import and Export Pledges

Those who may record pledges can import pledges already written down (for example in the meeting notebook) from an Excel (.xlsx) or CSV file, or pasted lines, and download the contributor list as Excel.

Acceptance criteria:

* Columns are found by their headings in Swahili or English (Jina/Name, Simu/Phone, Ahadi/Kiasi/Amount, Alicholipa/Alichopunguza/Paid, Tarehe/Date, Maelezo/Note), in any of the first ten rows, so a title above them is fine. A list without headings is read as Name, Phone, Amount.
* A numbering column (S/N), a balance column (Kilichobaki/Balance) and a total row (Jumla/Total) are left out: Pamora works out balances and totals itself.
* Every line is shown as Pamora understood it before anything is saved. Nothing is saved until the organiser confirms, and then either every chosen line is saved or none is.
* Each line is matched to a Contributor so no one is entered twice: first by phone; with no phone, by a name that matches exactly one Contributor, which the organiser confirms ("Is this Juma Ali (Committee)?") or declines to add a new person. A line matching no one adds a new Contributor.
* A Contributor who already has a pending or confirmed pledge is flagged with its amount and skipped unless the organiser chooses to replace it.
* A line without a name, without a pledge or paid amount, with an amount that is not a number, or repeating a person already in the list cannot be imported, and the reason is shown. An amount below the minimum is a warning only.
* A phone number written on lines with different names (often the organiser's own number, used as filler) belongs to none of them: it is left out of those lines, with a note, and is never used to match them.
* When the list keeps what each person paid, that amount is what they paid so far. Only what Pamora has not already recorded for them is added, as a payment (a Contribution, method Other, dated the day of the import), recorded like any payment typed in. Importing an updated list again never counts a payment twice. A line may be a payment only, with no pledge.
* A pledge equal to the one the Contributor already has is no change and needs no replacing.
* Imported pledges are Confirmed: the committee recorded them. Pledging having closed does not block an import.
* At most 1000 lines per import.
* The download holds, per Contributor: name, phone, whether on the committee, pledged, whether the pledge is confirmed, paid, still owed, and status. It holds phone numbers, so only those who may record pledges can download it.
* Importing payments from a list of payments alone (with their own dates and methods) is a later enhancement.

## FR-003d — No Duplicate Contributors

* A phone number appears once per Occasion; committee members are Contributors, so adding or importing a committee member's number reuses them.
* Adding a Contributor whose name matches someone already on the list asks "Is this the same person as …?" before saving; the organiser either cancels or confirms it is a different person.
* Those who may record pledges can merge two Contributors who are the same person ("Same person"): pledges and payments move to the one kept, a missing phone is filled in from the other, and the other is removed. Two committee members cannot be merged; when one of the two is on the committee, they are the one kept.
* Pledging never adds anyone to the committee: committee roles grant powers. The committee can invite people from the contributor list instead (People PRD FR-001c); when they join, they keep their Contributor record and pledges.

## FR-003e — Working the Contributor List

The committee works from the contributor list the way it works from its own sheet: find a person, see where they stand, and record what happened.

Acceptance criteria:

* The list reads like the committee's sheet: name, pledged, paid, still owes and status, with a total row for the people shown. It is searched by any part of a name or phone number, filtered (Everyone, To confirm, Not pledged yet, Still owing, Paid in full), sorted (committee first, name, owes the most, pledged the most, paid the most), and shown 50 at a time.
* "To confirm" lists those who pledged themselves and wait for the committee; it appears only when someone does.
* Opening a person shows their pledges and payments, and the actions for them: record a payment (filled in with what they still owe), record a pledge or change the one they have, confirm a pending pledge, cancel a pledge, and send or copy their pledge link. Editing, "Same person", "Not contributing" and removing are kept apart under More.
* Those who may record pledges can change the amount of a pending or confirmed pledge. It becomes Confirmed, and PledgeChanged records who changed it. A cancelled or expired pledge is not changed; a new pledge is recorded instead.
* Cancelling a pledge asks first. A pledge's status never changes from a single tap.
* A pledge the committee records is Confirmed: the committee heard it. Only pledges people make themselves wait for confirming.
* A person is chosen by typing part of their name or phone. Adding someone new is a deliberate choice, never the default.
* Dates start at today. Amounts show thousands separators while they are typed.

---

## FR-004 — Record Contribution

Authorized users may record received funds.

The platform must distinguish between:

* Promised
* Received

In V1.0, recording is manual and self-reported — there is no payment gateway verification. Trust is established through audit logs, the immutable ledger, and role permissions, not payment confirmation. See [ADR-027](../../06-decisions/ADR-027-manual-financial-recording-during-mvp.md).

Acceptance criteria:

* A payment may carry its reference code. A reference code already used on this Occasion by a payment that still stands is refused, with who it was recorded for.
* A payment from the same Contributor, of the same amount, on the same day as one that still stands asks "Is this the same payment?" before saving; the organiser either cancels or confirms it is another payment.
* Every payment shows who recorded it. A payment brought in from an imported list says so, rather than a method and the day of the import.

## FR-004a — Correcting a Payment

A payment recorded by mistake is never edited or deleted: it is reversed (ADR-004, ADR-027; ADR-047 does the same for provider reversals).

Acceptance criteria:

* Those who may record contributions can mark a payment as wrong, choosing why: the amount was wrong, it was the wrong person, it was recorded twice, or the money never came. A note is optional.
* Reversing adds an entry of the opposite amount, linked to the payment it reverses, dated the day of the reversal and recorded by whoever reversed it. Every total, balance and status counts both, so the payment no longer counts. The right payment, if any, is then recorded as usual.
* A reversed payment stays on the list, struck through, with the reason. A reversal cannot itself be reversed, and a payment is reversed only once.
* Reversed payments and reversals are not counted in the number of payments.
* No message goes out about a reversal. A card the payment earned stays when the person did pay and only the amount was wrong; when it was the wrong person or the money never came, and what that person has paid no longer reaches any card tier, the card it earned is withdrawn.

---

## FR-005 — Record Expense

Authorized users may record spending.

Expenses immediately update summaries.

Acceptance criteria:

* An expense records its category, amount, date and what it was for; who was paid, how it was paid, the reference code and a receipt photo are optional. The category is chosen, never pre-selected.
* Spending can be recorded before any budget exists: the first expense creates the budget, with no planned amount (ADR-048 §3).
* A new category can be added while recording an expense.
* A reference code is stored in capitals without spaces and is never used twice by expenses that still stand. An expense in the same category, of the same amount, on the same day as one that still stands asks "Is this the same expense?" before saving.
* Every expense shows who recorded it and whether it has a receipt. An expense Pamora recorded from a booking's payment says so, names the vendor as who was paid, and is linked to the booking's budget item.
* An expense may name the budget item it paid for, from its category's items. It is optional (ADR-049 §3).

## FR-005a — Correcting an Expense

An expense recorded by mistake is never edited or deleted: it is reversed (ADR-004, ADR-048).

Acceptance criteria:

* Those who may record expenses can mark an expense as wrong, choosing why: the amount was wrong, the category was wrong, it was recorded twice, or it did not happen. A note is optional.
* Reversing adds an entry of the opposite amount, linked to the expense it reverses, dated the day of the reversal and recorded by whoever reversed it. Every total counts both. The right expense, if any, is then recorded as usual; a wrong category is fixed this way.
* A reversed expense stays on the list, struck through, with the reason. A reversal cannot itself be reversed, and an expense is reversed only once.
* An expense recorded from a booking's payment is corrected on the booking, not here.

---

## FR-006 — Financial Summary

Financial summaries are calculated dynamically.

They must never become the primary source of truth.

The Finance page opens on cost against money, for every member (ADR-051 §3): the target (what the occasion is expected to cost), pledged with how many people pledged, received, spent and in hand, with one sentence: payments and confirmed pledges cover the target, short by what is still to raise, or no cost planned yet. Beside the target it names the needed items not priced yet, linking to Planning (ADR-051 §4). One bar measures against the target, or what was pledged with no target: received solid, what confirmed pledges still owe lighter (ADR-051 §6). Amounts show in the budget's currency.

The Payments part shows the total and how much came by each method (cash, mobile money, bank, other, and from an imported list), so the treasurer can check them against the cash held and the accounts. Payments are grouped by day and can be searched by name, phone or reference code, filtered by date and method, and downloaded as Excel. Opening a payment's person shows their details (FR-003e). Each payment shows whether its thank-you message was sent.

Still owed and pending pledges show beside these figures. The target, funding progress and still to raise are shown to every member (ADR-048 §5, ADR-049 §7, ADR-051 §3).

The Expenses part shows the total spent and the money in hand, by how it was paid; the total for each category beside what was planned for it, marking categories over their plan; and the expenses grouped by day. Expenses can be searched by what they were for, who was paid or reference code, filtered by date, category and method, and downloaded as Excel. The Expenses part also shows what is still to pay to suppliers beside the money in hand. The Budget part shows the planned amount (or a way to set it), the items' total and its difference from the plan, the status, what was spent, what is still to pay, and what is still to raise with pending pledges apart; then each category's planned, spent and still to pay, with its items, each with its supplier, quantity and unit price, paid and still to pay. Those who edit the budget add, change and remove items and add categories there, and anyone who may see the budget can download it as Excel.

Below them the page shows one part at a time: Contributors (the default), Payments, Expenses and Budget (the last two only for those who may see the budget). The address keeps the part open, so a refresh or a shared link returns to it. Every word on the page is in Swahili and English (ADR-039).

---

# 7. Funding Progress

Funding Progress is calculated from:

```text
Received Contributions
+
What Confirmed Pledges still owe (each pledge less what was paid against it)
=
Funding Progress
```

A pledge counts only for its unpaid part, because what was paid already counts as received (ADR-049 §6).

Still to Raise = Target − Received Contributions − What Confirmed Pledges still owe, never below 0.

What Pending Pledges still owe is displayed separately and not counted.

---

# 8. Budget Status

Each Budget with a target (the planned amount, or what its items add up to until one is set — ADR-051 §2) is one of:

* On Track
* At Risk
* Over Budget

Each category's expected cost is the larger of what its items plan and what was spent in it; the budget's expected cost is their sum (what was spent plus what is still to pay). The status is the first that applies:

* **Over Budget:** spent is more than the planned amount.
* **At Risk:** the expected cost is more than the planned amount, or spent is 90% of it or more.
* **On Track:** otherwise.

"Under Budget" is no longer used: before spending begins it only meant nothing had been spent (ADR-049 §5). With no target there is no status.

The status should update automatically.

---

# 9. Domain Events

The Finance Domain emits:

* BudgetCreated
* BudgetUpdated
* PledgeRecorded (made by the committee or by the Contributor)
* PledgeChanged
* PledgeLinkShared
* ContributorAdded
* ContributorUpdated
* ContributorRemoved
* ContributionRulesUpdated
* PledgesImported
* ContributorsMerged
* ContributionReceived
* ContributionReversed
* ExpenseRecorded
* ExpenseReversed (ADR-048; ContributionReversed likewise)
* BudgetCategoryAdded (ADR-049)
* BudgetItemAdded
* BudgetItemAdjusted (a booking or vendor need changed it)
* BudgetItemUpdated (ADR-049)
* BudgetItemRemoved (ADR-049)
* BudgetExceeded
* FundingGoalReached

---

# 10. Integrations

Planning Domain

* Budget-related Tasks

Marketplace Domain

* Vendor quotations
* Booking costs

Communication Domain

* Contribution notifications

Insights Domain

* Financial Health (see Insights PRD)

---

# 11. Permissions

Capabilities include:

* View Budget
* Edit Budget
* Record Pledges (also: manage, merge and download Contributors, import pledges, and share pledge links; confirm pledges Contributors made themselves)
* Record Contributions
* Record Expenses

Contribution Rules are set with Edit Budget. Contributors and pledges are visible to every member, like contributions (ADR-046 §6). Every member also sees the total spent and the money in hand (ADR-048 §5), and the target, funding progress and what is still to raise (ADR-049 §7); the expenses themselves, their receipts, the categories and the budget items stay with View Budget.
* Export Reports

Permission decisions are based on Occasion Membership.

---

# 12. Reporting

Metrics include:

* Budget Accuracy
* Funding Progress
* Expense Breakdown
* Outstanding Pledges
* Largest Expense Categories
* Cash Flow Timeline

---

# 13. Success Metrics

The Finance Domain succeeds when users can immediately understand:

* How much is needed.
* How much has been promised.
* How much has been received.
* How much has been spent.
* Whether the Occasion remains financially healthy.

---

# 14. Future Enhancements

Future capabilities may include:

* Integrated Mobile Money, paid straight to the family's own account ([ADR-047](../../06-decisions/ADR-047-contribution-payments-to-the-familys-own-account.md))
* Bank Integration
* Automatic Payment Reconciliation
* Installment Contributions
* Recurring Donations
* Vendor Payment Tracking
* Financial Forecasting
* AI Budget Recommendations

---

# Product Decision — Finance Is Not Accounting

The Finance Domain is not Accounting.

Its goal is not to build QuickBooks or Xero.

Its goal is to answer these questions for the Host:

* How large is our budget?
* How much have we been promised?
* How much have we received?
* How much have we spent?
* How much do we still need?
* Are we financially safe?

This is the "financial operating system" of the Occasion.

---

# Architecture Note — Ledger-First Architecture (ADR-004)

Do not create summary fields such as:

```text
total_received
total_expense
remaining_balance
```

on the `occasions` table.

Instead, the Finance Domain should follow a ledger-first architecture:

```text
Budget
│
├── Budget Items
│
├── Pledges
│
├── Contributions
│
└── Expenses
```

The dashboard then computes (or uses materialized views/caching where needed) from these source records.

Benefits:

* Auditability.
* No data inconsistency.
* Easy to correct mistakes.
* Financial reports can be regenerated at any time.
* Suitable for future integration with M-Pesa, Airtel Money, Tigo Pesa, banks, or other payment gateways.

See [ADR-004](../../06-decisions/ADR-004-financial-ledger-architecture.md).

---

# Related Documents

* [ADR-046 — Contributors, Pledge Links and Contribution Rules](../../06-decisions/ADR-046-contributors-pledge-links-and-contribution-rules.md)
* [ADR-047 — Contribution Payments Go to the Family's Own Account](../../06-decisions/ADR-047-contribution-payments-to-the-familys-own-account.md)
* Occasion PRD
* Planning PRD
* Marketplace PRD
* Business Rules
* Insights PRD
