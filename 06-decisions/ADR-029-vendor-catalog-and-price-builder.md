# ADR-029 — Vendor Catalog and Price Builder

**Status:** Accepted

**Date:** 2026-10-25

**Domain(s):** Marketplace

**Amended by:** ADR-056 (§2, §6: items carry links to clips; an MC package needs a photo or a clip before hosts see it; choice options may cover a category; the MC template); ADR-055 (§6: decoration items carry photos and need one before hosts see them); ADR-054 (§1, §4–5: menus show their dishes and offers in plain words; a menu needs a dish before hosts see it; menus can be pasted); ADR-053 (§6: a venue is chosen as space cards priced for the host's date; the grid stays behind "See all prices")

---

# Context

Release 1.1 (Marketplace) was specified with a Service that is either `fixed` price or `custom`, and a Quotation that carries one price. Real price lists collected from Dar es Salaam vendors before Release 1.1 show that this cannot describe how event vendors actually sell:

* **Grand Paradise Social Hall** — four halls on four floors (200 / 500 / 700 / 1,300 guests), each priced by day of week; nine per-person menus (TZS 14,000–30,000); decor packages priced by hall *and* guest band; a drinks price list; add-ons; free offers that apply above a guest count; outside food, drinks, decor and music not allowed.
* **Super Rose Function Hall** — one hall priced by day of week; outside caterers and decorators allowed for a service charge; a fixed deposit, balance three weeks before; cancellation deductions that depend on notice.
* **Leopard Hall & Hotel** — separate day (13:00–18:00) and night (19:00–24:00) events, kitchen parties ending at 22:00; decor "grades" whose packages include a cake, champagne, water per table, a hotel room and a car; per-person menus with "10 free plates from 100 guests"; a goat roast at a negotiated price; outside food allowed for a TZS 300,000 levy; a postponement refund only if another client takes the date.
* **Blue Sapphire Hotel** — TZS 40,000 per person with the hall free; a menu where the client chooses one of chicken, fish or mutton; conferences at USD 25 per person all-inclusive; decoration referred to an outside decorator.

Individual MCs, DJs and decorators sell per event or per hour with overtime and travel fees, often as packages; rental businesses (chairs, tents, plates) charge per item per day regardless of the event type.

No fixed form can hold all of this. Each vendor must be able to build their own price list, while Pamora must still be able to calculate a correct, explainable estimate from it.

---

# Decision

## 1. The vendor builds the catalog; Pamora provides the structure

Vendors create and maintain their own catalog. Pamora supplies a common set of pricing parts (§3) and per-category templates that pre-fill a starting structure, which the vendor may change completely. Pamora staff may help a vendor set up on request, and AI may later draft a catalog from a photographed price list, but nothing is published until the vendor publishes it (AI Rules; ADR-025).

## 2. Catalog items stay within ADR-005

The catalog is made of the existing **Service** and **Rental Item** concepts (ADR-005 unchanged), plus:

* **Package** — a Service whose inclusions may reference any of the vendor's items, in any category, and/or free-text inclusions (a decor grade that includes a cake, a room and a car). A package may declare that removing an inclusion does not reduce its price.
* **Menu** — a per-person Service with a list of dishes and optional choice groups.

Categories become platform-managed reference data, each with a template, rather than a fixed enum. Launch categories (Dar es Salaam): Venue, Catering, Decoration, MC, DJ & Sound, Rentals. Further categories (Photography & Video, Makeup, Live Band, Lodging, Transport, Cake, Ushers, Funeral Services) are enabled by data, not code.

## 3. Every priced item is described by the same parts

| Part | Meaning |
| --- | --- |
| **Unit** | `per_event`, `per_slot`, `per_day`, `per_hour`, `per_person`, `per_unit`, `per_km` |
| **Currency** | TZS by default; USD allowed. A single quotation is in one currency. |
| **Base price** | The default price per unit, or **price on request** (priced only in a quotation). |
| **Price rules** | Vendor-defined rows that replace the base price when their conditions match: day of week, slot, date range (season), guest band, quantity band, linked resource (e.g. which hall). |
| **Minimums** | Minimum guests, quantity, hours or days. |
| **Inclusions** | What the item includes, as linked items with quantities and/or text. |
| **Choice groups** | "Choose N of these options", each option optionally with a surcharge. |
| **Add-ons** | Optional extras: other catalog items or simple named prices. |
| **Offers** | A condition and a reward: free quantity per guest band ("10 plates per 100 guests"), a free item ("hall free when food is ordered"), or a discount. |

Price rule resolution is deterministic: among matching rows the most specific (most conditions matched) wins; ties are broken by the vendor's row order. The same inputs always produce the same price.

## 4. House rules are structured where they affect money or decisions

A vendor has default **Terms**, which an item may override:

* **Deposit** — a percentage or a fixed amount; **balance due** — days before the event.
* **Cancellation schedule** — notice bands, each retaining a fixed amount or a percentage.
* **Postponement** — a fee, and whether the deposit is refundable only if the released date is rebooked.
* **Outside vendors** — per category: `not_allowed`, `allowed`, or `allowed_with_fee` (amount).
* **Hours** — slot times, and end times per event type (e.g. kitchen party until 22:00).
* **Permit** — who obtains it and any fee.
* **Damage deposit** for rentals.
* **Free text** for anything else.

Structured terms are used in calculations and checks. Free text is shown to and accepted by the host, but never calculated.

## 5. The catalog produces estimates; quotations are binding

Pamora's pricing engine (Marketplace domain, deterministic) turns a host's selection — date, slot, guest count, chosen items, quantities and choices — into an itemised estimate: lines, applied rules, offers and the resulting deposit and balance schedule. An estimate is never binding. Only a submitted Quotation (ADR-030), which snapshots its lines and terms, is a commitment.

## 6. Additions after setting up a real price list (2026-10-25)

Setting up Grand Paradise Social Hall's printed price list end to end showed four things the parts above could not say, and that the host could not read the result the way the paper reads. These are added; nothing above changes.

* **Free dishes.** An inclusion may be marked *complimentary* ("ofa"). It is shown with a free badge and never priced. Menus are compared by their dishes, so the mark is data, not text in the label.
* **Requires.** An item may require one of a list of the vendor's other items ("Hall hire is booked with one of our menus"). A request whose selection breaks it is refused with the reason; estimates warn. A quotation the vendor writes is not checked — the vendor may waive their own rule.
* **Payment accounts.** A vendor keeps the bank and mobile-money accounts hosts pay into (provider, account name, number; one marked primary). They are shown to the host on an agreed booking, never in search or on the public page. Pamora does not move money in Release 1.1; payments are still recorded and confirmed on the booking (ADR-030 §6).
* **Outside-vendor fee unit.** An `allowed_with_fee` policy states its unit: per event (a levy), per guest, per crate or per bottle (corkage). A **Drinks & Bar** category is enabled (data, per §2) so venues can set rules for outside drinks.

**Price grids.** When an item's price rules vary only by linked resource and by day of week, editors show and accept them as a grid — resources down, day groups across — which is the shape vendors print. The stored rules are unchanged (§3), so resolution stays deterministic.

**What the host sees in search** is computed from the same rules, never typed separately:

* When the occasion has a date (and guests), a vendor's price is the price **for that date**: the cheapest resource that seats the guests on that day, labelled with the resource. Without a date it is the lowest price ("from").
* A vendor selling both a venue and catering shows **hall + food** for the guest count: that hall price plus the cheapest menu × guests, after offers. It is an estimate, labelled as one.
* Offers appear as badges; results may be sorted by that price and filtered by budget and by whether the vendor lets the host bring their own caterer or decorator.

---

# Consequences

* Any vendor in the launch categories — a four-hall venue, a one-hall venue, a solo MC or a chair-rental business — can be represented without a schema change, and new categories are data.
* Venues that sell other categories (food, decor, drinks, rooms) do so as ordinary items in their own catalog; solo vendors not linked to any venue are first-class.
* The pricing engine becomes core business logic and must be covered by tests built from the real price lists above.
* The flexibility moves complexity into the vendor-facing editors; templates, previews ("this is what a host will see for 400 guests on a Saturday") and the web dashboard (ADR-033) are required, not optional.
* Two currencies are possible in one occasion; Finance totals per currency until currency conversion is decided separately.
* Replaces Marketplace PRD Section 13 items "Dynamic pricing" and "Package bundles", which are now decided.

---

# Related Documents

* [ADR-005 — Marketplace Architecture](ADR-005-marketplace-architecture.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [ADR-031 — Availability by Resource, Slot and Stock](ADR-031-availability-by-resource-slot-and-stock.md)
* [Marketplace PRD](../02-product/prd/05-marketplace.md)
* [Domain Model — Marketplace](../04-engineering/04-domain-model.md)
