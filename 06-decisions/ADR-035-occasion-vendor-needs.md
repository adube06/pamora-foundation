# ADR-035 — Occasion Vendor Needs

**Status:** Accepted

**Date:** 2026-10-26

**Amended by:** ADR-050 (needs can be own items and carry an estimate, person and settle-by date; the committee chooses them from suggestions; no "Arrange …" or payment tasks; estimates are planned cost in Finance, with a budget made if missing)

**Domain(s):** Planning (owner); Marketplace, Finance and Insights react through events

---

# Context

An occasion is planned around a handful of vendors — a venue, food, decoration, an MC, sound, photos. Today Pamora connects Planning and Finance to vendors only *after* a booking exists (ADR-030 §9):

* an accepted booking creates "Pay the deposit", "Pay the balance" and permit tasks, which tick themselves off as the vendor confirms payments and are cancelled with the booking;
* its cost is planned in the budget category matching what was booked ("Venue", "Catering"), payments become expenses in the same proportions, and a cancellation leaves only what the vendor keeps.

Before a booking, nothing connects. A committee that writes the task "Find a venue" gets no help finding one on Pamora, the task is not completed when a venue is booked, and nothing tells the committee which vendors the occasion still lacks. A vendor arranged outside Pamora — common, since many vendors are not on Pamora yet — cannot be recorded at all, so tasks, budget and readiness never learn about it.

What is missing is the list of **what the occasion needs from vendors**, with a status each, that tasks, search, bookings, the budget and readiness can all refer to.

---

# Decision

## 1. A Vendor Need belongs to Planning

A **Vendor Need** is something the occasion must arrange from a vendor, named by a vendor category (Venue, Catering, Decoration, MC, DJ & Sound, Photography & Video, Rentals …). It belongs to the **Planning** domain — it is part of planning the occasion (ADR-003), alongside Milestones, Checklists, Tasks and the Timeline. Marketplace, Finance and Insights never write it; they publish events that Planning reacts to (ADR-006).

| Status | Meaning | Set by |
| --- | --- | --- |
| `open` | Nobody has been asked yet | Created; reopened after a cancellation |
| `asking` | A booking request for this category is waiting | `BookingRequestSent` |
| `quoted` | At least one quotation has arrived | `QuoteSubmitted` |
| `booked` | A Pamora booking covers it | `BookingAccepted` |
| `arranged_outside` | Arranged with a vendor who is not on Pamora | A member (§5) |
| `not_needed` | The occasion does without it | A member |

A booking covers every category it contains: a hall booked together with a menu settles both **Venue** and **Catering**, using the same per-category split Finance uses.

## 2. Each occasion starts from its type, and can change

Platform reference data — managed by administrators, like vendor categories — lists the needs each occasion type starts with, and how long before the event each should be settled. Only active vendor categories are used. Proposed launch defaults (Dar es Salaam):

| Occasion type | Starting needs (settle by, days before the event) |
| --- | --- |
| Wedding | Venue (90), Catering (60), Decoration (45), MC (45), DJ & Sound (45), Photography & Video (45), Makeup (30) |
| Funeral | Rentals — tents and chairs (2), Catering (2) |
| Birthday | Venue (30), Catering (21), Decoration (14) |

Members add needs from any active category and mark any need *not needed*. Existing occasions get their needs the first time a member opens the vendor list, never silently.

## 3. A need comes with its task, and the task follows the need

Each need creates one task — "Find a venue", due by the settle-by date — linked to the need. The task shows **Find on Pamora**: vendor search filtered by the need's category, the occasion's date and guest count, its area, and what is left in the matching budget category, with the three best matches shown on the task itself. Matching is deterministic: available that day, seats the guests, within budget, then by price and reputation.

When the need becomes `booked` or `arranged_outside`, its task is completed automatically ("Done — booked Grand Paradise, Platinum"). When the booking is cancelled, the need returns to `open`, the task reopens, and members are notified. A milestone may be defined on needs ("Venue confirmed"), achieved automatically per BR-017.

## 4. The vendor knows because the booking is the agreement

For a Pamora vendor, `booked` is only ever set by an accepted booking — a quotation the vendor sent and the host accepted under the vendor's terms (ADR-030). Pamora never marks a Pamora vendor as booked on the host's word alone.

## 5. Vendors outside Pamora are recorded, not pretended

A member may mark a need **arranged outside Pamora** with the vendor's name and phone, the agreed price, the deposit and the event-day details. Then:

* Finance plans the agreed price in the matching budget category, and payments are recorded by members as expenses (ADR-027), with the same deposit and balance tasks as a Pamora booking;
* the need shows *"Not on Pamora — the vendor has not confirmed in Pamora"*, so the committee knows the difference;
* the member may **invite the vendor** to Pamora: the app opens the phone's SMS or WhatsApp share with a link to the business sign-up page. Pamora sends nothing to the vendor by itself. If that vendor later joins, the record can be replaced by a Pamora booking.

Automatic confirmation messages to outside vendors (an SMS asking them to confirm a date) are **not** decided here; they cost money per message and need the vendor's consent, and belong to a later decision.

## 6. A booked venue's rules shape the other needs

When a booked venue does not allow an outside vendor for a category (ADR-029 §4), that need says so and offers the venue's own items; if the venue's booking already covers the category, it is `booked`. A need for a category the venue charges for shows the fee and its unit (ADR-029 §6).

## 7. Where it shows

* The occasion overview: **"Vendors: 4 of 6 settled"**, with what is still open and how close its settle-by date is.
* Readiness (Insights, read-only from live data, BR-033): open needs past their settle-by date lower the score.
* The Marketplace tab lists needs first; each opens its search.

## 8. Permissions

Needs use the existing Planning permissions: adding, removing or marking a need *not needed* requires `planning.create_task`; marking one *arranged outside Pamora* also requires `finance.record_expense`, because it creates planned cost. Asking and accepting stay with `marketplace.request_quotation` and `marketplace.confirm_booking`.

## 9. AI may suggest, never decide

The AI workstream may later suggest needs from an occasion's description or rank vendors for a need. It never changes a need's status, creates a booking, or marks anything arranged (ADR-023, ADR-025). Everything above works with AI switched off.

---

# Consequences

* Committees see at a glance what the occasion still lacks, and each lack leads straight to vendors who can fill it.
* One booking updates the need, its task, the budget, the timeline and readiness together, so nothing is marked done twice or forgotten.
* Vendors outside Pamora are first-class in planning without Pamora claiming they confirmed anything — and every such record is an invitation to bring the vendor onto Pamora.
* Planning gains an entity and must keep its statuses consistent with Marketplace events, including out-of-order and repeated events.
* Occasion types beyond Wedding, Funeral and Birthday (send-off, kitchen party, graduation) need their own default needs once the Occasion domain adds them.

---

# Related Documents

* [ADR-003 — Planning Domain Hierarchy](ADR-003-planning-hierarchy.md)
* [ADR-006 — Event-Driven Communication](ADR-006-event-driven-communication.md)
* [ADR-027 — Manual Financial Recording During MVP](ADR-027-manual-financial-recording-during-mvp.md)
* [ADR-029 — Vendor Catalog and Price Builder](ADR-029-vendor-catalog-and-price-builder.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [Planning PRD](../02-product/prd/03-planning.md)
* [Business Rules — BR-017, BR-033](../02-product/05-business-rules.md)
