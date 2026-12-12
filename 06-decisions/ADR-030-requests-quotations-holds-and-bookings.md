# ADR-030 — Requests, Quotations, Holds and Bookings

**Status:** Accepted

**Date:** 2026-10-25

**Domain(s):** Marketplace (with Occasion, People, Finance, Planning, Communication)

**Amended by:** ADR-056 (§2: quotation and booking lines keep the categories their chosen options cover); ADR-055 (§2: quotation and booking lines keep the host's colours); ADR-054 (§6: quotation and booking lines keep the dishes agreed); ADR-053 (§1–2: a request may let the venue choose the space; the quotation names it); ADR-052 (§1: a broadcast request names the category it is for)

---

# Context

The Release 1.1 booking flow was a single request → single-price quotation → booking. Event procurement in Dar es Salaam works differently:

* Hosts compare several vendors before choosing, and want to ask more than one at a time (the "send to many, first good answer wins" pattern of ride-hailing apps), as well as book a vendor they have already chosen.
* Decisions are made by a committee (kamati). A date must be protected while the committee decides, and the person who finds the vendor is often not the person allowed to commit money.
* Vendors' terms (deposit, balance deadline, cancellation and postponement deductions) differ widely and change over time, but an agreement must keep the terms that applied when it was made.
* Guest counts change after booking, and per-person prices must follow them.
* Payments are recorded manually until Release 1.2 (ADR-027).

---

# Decision

## 1. A Booking Request carries the event brief

A host creates a **Booking Request** from an Occasion: date, slot, event type, guest count, area, optional budget, message, and optionally a pre-priced selection from one vendor's catalog (ADR-029 §5). A request is sent either:

* **Direct** — to one chosen vendor, usually with a selection; or
* **Broadcast** — to up to five vendors that are eligible: approved, in the category and service area, available for the date and slot (ADR-031), with enough capacity, and whose terms do not forbid what the host asked for.

Each vendor has a **response deadline** (default 48 hours); an unanswered request expires for that vendor. A vendor responds by submitting a quotation (accepting the pre-priced selection as-is or adjusting it) or by declining with a reason.

## 2. Quotations are itemised and snapshot their terms

A **Quotation** has line items, each a snapshot of name, unit, quantity, unit price and amount, linked to the catalog item when there is one, plus discount lines, a currency, a validity date and a **copy of the vendor's Terms** at the moment of submission. A submitted quotation is immutable; a revision is a new version that supersedes the previous one.

Vendor and host contact details are shown to each other once a quotation has been submitted.

## 3. A Hold protects the date while the committee decides

On a submitted quotation the host may place a **Hold**: the quoted resources are reserved for that date and slot until the hold expires (default 72 hours, vendor-configurable up to 7 days, or disabled by the vendor). A hold blocks other holds and bookings on the same resource and slot (ADR-031). It is released on expiry, on the host's cancellation, or when the quotation is accepted or rejected.

## 4. Accepting a quotation is a committee decision

Any member who may request quotations can prepare and compare them. **Accepting** a quotation commits the Occasion and requires `marketplace.confirm_booking` in that Occasion (by default the Host and Chairperson). A member without it may submit a quotation **for approval**, which notifies those who hold the permission.

## 5. A Booking keeps the agreed lines, terms and payment schedule

Acceptance creates a **Booking** (status `accepted`) holding the accepted quotation's lines and terms snapshot and a **payment schedule** derived from those terms: deposit amount and due date, balance and due date. The host accepts the vendor's terms (structured and free text) as part of acceptance; that acceptance, with who accepted and when, replaces the paper signature.

The booking becomes `confirmed` when its deposit is recorded. Until Release 1.2, deposit and balance payments are recorded manually by the vendor or the host and confirmed by the other side, audit-logged (ADR-027).

## 6. Changes after acceptance are Change Orders

Changing a booking — guest count, adding or removing lines, moving the date — is a **Change Order** proposed by either side and accepted by the other. Repricing uses the booking's snapshotted unit prices, not the current catalog; new items use the vendor's current prices. A booking's total is always its accepted quotation plus accepted change orders — never an edited number.

## 7. Cancellation and postponement follow the snapshotted terms

When a booking is cancelled or postponed, Pamora calculates the amount retained and refundable from the booking's terms snapshot and the notice given. A refund conditional on resale becomes refundable when the vendor confirms another booking on the released resource and slot. Pamora calculates and records; money moves outside Pamora until Release 1.2.

## 8. Outside-vendor rules are checked across bookings

When an Occasion books a venue and then requests a vendor in a category the venue marks `not_allowed`, the host is warned and must acknowledge before sending. For `allowed_with_fee`, the fee is shown and added to the occasion's estimate, and the venue may add it to its booking by change order.

## 9. Bookings feed the rest of the Occasion through events

Marketplace emits events; it never writes another domain's data (Constitution Article V, ADR-006):

* **Finance** records the booking as a committed vendor cost and its payments as expenses.
* **Planning** creates tasks for the deposit and balance deadlines, permits and deliveries.
* **Communication** sends reminders to both sides.
* For booked per-person lines, the vendor sees the occasion's **current expected guest count** through a read-only People service — a number only, never guest names or contacts.

## 10. Clarifications made while building it

* **Accepting closes the request.** When one quotation on a request is accepted, the request closes: vendors who have not answered are withdrawn and the other open quotations are turned down (their holds released).
* **A vendor who cancels refunds everything paid.** The cancellation schedule in the terms applies when the host cancels.
* **Without cancellation rules the deposit is kept;** with rules, a cancellation later than every band keeps everything paid.
* **A booking with no deposit is confirmed at acceptance.**
* **Refunds are not expenses.** Finance records confirmed payments to the vendor as expenses, against the budget's "Vendors" category, only when the Occasion has a budget. *Refined 2026-10-26:* planned cost and expenses are filed under the budget category matching each vendor category booked ("Venue", "Catering", "Rentals"), payments shared in the booking's proportions; a cancelled booking's planned cost is reduced to what the vendor retains; the deposit and balance tasks complete themselves when the vendor confirms the money, and all of a booking's open tasks are cancelled with it.
* **Coordinators may request.** The Coordinator role gains `marketplace.request_quotation` by default, so committee members can research vendors and ask the Host or Chairperson to approve (§4).
* **Itemised and single-price records stay apart.** Quotations and bookings from the single-price flow keep working for older app versions; the single-price endpoints never return itemised records.

## 11. Not in this decision

Instant booking (confirmation without vendor review), payment collection and escrow, and dispute resolution are deferred. Instant booking may later be offered as a vendor opt-in.

---

# Consequences

* Hosts can compare like-for-like itemised quotations, and committees keep control of commitments without slowing the person doing the research.
* Vendors' terms can change freely without affecting agreements already made; every amount on a booking is explainable from its snapshot and change orders.
* Holds introduce time-bound reservations that must be expired reliably by a scheduled process, and every reservation path must use the same availability check (ADR-031).
* Broadcast requests must be limited and matched carefully to avoid flooding vendors; response time becomes part of vendor reputation (Marketplace PRD §7).
* Revealing contacts only after a quotation reduces scraping but accepts that hosts and vendors may continue on WhatsApp; ADR-033's business tools are what keep vendors on Pamora.
* Booking states remain those of the Marketplace PRD; a booking now starts at `accepted`, and `requested` describes a Booking Request awaiting quotations.

---

# Related Documents

* [ADR-005 — Marketplace Architecture](ADR-005-marketplace-architecture.md)
* [ADR-006 — Event-Driven Communication](ADR-006-event-driven-communication.md)
* [ADR-027 — Manual Financial Recording During MVP](ADR-027-manual-financial-recording-during-mvp.md)
* [ADR-029 — Vendor Catalog and Price Builder](ADR-029-vendor-catalog-and-price-builder.md)
* [ADR-031 — Availability by Resource, Slot and Stock](ADR-031-availability-by-resource-slot-and-stock.md)
* [Marketplace PRD](../02-product/prd/05-marketplace.md)
* [Permission Catalog](../02-product/09-permission-catalog.md)
