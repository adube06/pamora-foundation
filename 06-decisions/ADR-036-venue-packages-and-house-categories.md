# ADR-036 — Venue Packages Decide the House Categories

**Status:** Accepted

**Date:** 2026-11-02

**Domain(s):** Marketplace (catalog, terms, search); Planning (vendor needs) reacts through events; Finance reads

**Amended by:** ADR-056 (§2: a chosen option that covers a category settles it as included); ADR-055 (§2: packages of the same category are compared side by side — built as ADR-055 §3)

**Amends:** ADR-029 §2 and §4, ADR-030 §8, ADR-035 §1 and §6

---

# Context

Venues in Dar es Salaam sell **packages**: a hall with a menu, drinks and a decor grade, often with the rule that food, drinks and decoration may come only from the venue (ADR-029 Context — Grand Paradise, Leopard Hall). Pamora models the parts of this, but not how they fit together for the host:

1. **What a package contains has no category.** An inclusion is a linked item or free text ("Stage decoration", "Soft drinks per table"). Booking the package settles only the categories of its *priced* lines (ADR-035 §1), so a host who booked a hall package with decoration included still sees **Decoration — open**, with a task "Find a decorator" and three outside decorators suggested.
2. **A venue's outside-vendor rule is only a warning.** When the booked venue does not allow outside catering, the Catering need says so (ADR-035 §6), but "Find on Pamora" still ranks outside caterers first, and the host can request one by ticking "I understand" (ADR-030 §8).
3. **Venues cannot name the vendors they work with.** Many halls let in only their own or approved decorators and photographers. ADR-029 §4 offers `not_allowed`, `allowed` and `allowed_with_fee`, which cannot say "only these vendors".
4. **Order is not guided.** A committee can book a caterer first and then a venue that forbids outside food, and learns of the clash only from the venue.

Setting up and testing real venue price lists end to end showed that hosts expect what the paper price list implies: *once you choose the venue, its packages decide where your food, drinks and decoration come from, and Pamora should show you that venue's menus — not a market of caterers.*

---

# Decision

## 1. Package contents carry a vendor category

Every inclusion of a Package or Menu (ADR-029 §2) has a **category**:

* an inclusion linking one of the vendor's items takes that item's category;
* a free-text inclusion is given a category by the vendor ("Stage decoration" → Decoration), or none, meaning an extra that settles no need (a hotel room, a car).

The host sees a package **grouped by category** — *Venue · Catering · Drinks & Bar · Decoration · Extras* — and packages of the same vendor can be compared side by side by those groups, as menus already are by their dishes.

## 2. A booking settles every category it includes

ADR-035 §1 is extended: a booking covers the categories of its priced lines **and** the categories of their inclusions. A need settled only through an inclusion gets a new status:

| Status | Meaning | Set by |
| --- | --- | --- |
| `included` | Covered by what another booking's package includes | `BookingAccepted` |

It counts as settled, like `booked` and `arranged_outside`: its task completes ("Done — included in Grand Paradise, Gold package"), and it is reopened with the booking's cancellation. A category that is both priced and included in the same booking is `booked`.

Finance plans nothing for an `included` need: the package's cost stays on the categories of its priced lines (ADR-030 §10), so nothing is counted twice. Where the committee had planned an amount for that category, the budget shows it as **covered by the package**, with the amount free to move. Pamora does not move it automatically; the committee decides (ADR-027).

## 3. Outside-vendor rules gain "approved partners only"

ADR-029 §4's outside-vendor policy gains a fourth value:

| Policy | Meaning |
| --- | --- |
| `not_allowed` | Only the venue supplies this category (house only) |
| `partners_only` | Only the vendors the venue lists for this category |
| `allowed_with_fee` | Anyone, for the stated fee and unit (ADR-029 §6) |
| `allowed` | Anyone |

A venue's partners are **Pamora vendors**, chosen by the venue from search and stored in Marketplace with the venue's terms; a partner who leaves Pamora drops off the list. Partners are snapshotted with the terms on each quotation, as all terms are (ADR-030). A partner is not told it was listed and gains nothing in search beyond the venue's own customers. Editing partners uses `marketplace.manage_terms`.

## 4. A booked venue decides what "Find on Pamora" shows

For an open need whose category a booked venue restricts (an accepted or confirmed booking's terms snapshot, as in ADR-030 §8):

| Venue's policy | The need's suggestions and search |
| --- | --- |
| `not_allowed` | Only **that venue's own items** for the category — items in the category and packages including it — priced for the occasion's date and guests. Other vendors are not shown. |
| `partners_only` | The venue's own items first, then its listed partners. Other vendors are not shown. |
| `allowed_with_fee` | Everyone; outside vendors' estimates show the venue's fee added, as "+ 300,000 venue levy". |
| `allowed` | Everyone, unchanged. |

A **booking request** to a Pamora vendor that the booked venue's policy excludes is refused with the reason ("Grand Paradise allows only its own catering"). There is no "I understand" bypass for an excluded vendor; ADR-030 §8's acknowledgement is used instead for the clash check of §5, and a fee (`allowed_with_fee`) is shown, not acknowledged. Pamora does not create a booking that contradicts another booking's agreed terms on the same occasion.

The committee may still record a need **arranged outside Pamora** (ADR-035 §5): Pamora cannot know what was agreed with the venue in person, and refusing would only push the arrangement out of the app. The record shows the venue's rule beside it ("Grand Paradise's terms do not allow outside catering"), so the committee sees the risk.

Further items from the same venue (a better menu, extra drinks) are a further request to that venue; they are never treated as outside, and settle the same needs as `booked`.

## 5. The venue is chosen first, and clashes are caught before asking

* While an occasion has an open **Venue** need, the needs list puts it first, and needs whose categories venues commonly restrict (Catering, Drinks & Bar, Decoration) say "Choose your venue first — it may decide this."
* Before a request goes to a venue, Pamora checks the venue's terms against the occasion's needs that are `asking`, `quoted`, `booked` or `arranged_outside` with another vendor. A clash is shown and must be acknowledged before sending: "Grand Paradise does not allow outside catering. You have booked Mama Lishe Catering." The venue's quotation shows the same notice, so the vendor knows before agreeing.
* Cancelling the venue's booking reopens its `included` needs and lifts its rules from the others.

## 6. The vendor states it once

In the package editor the vendor sees each inclusion's category (taken from linked items, chosen for free text). In Terms, each category's outside-vendor policy offers *approved partners only*, with a search for Pamora vendors to list. A request's detail shows the vendor what its booking will settle: "Catering and Decoration for this event come from you."

## 7. Vendor setup is complete on the phone

ADR-033 §2 says Pamora Business supports catalog building, menus, price rules and terms **fully**. The first release of Pamora Business did not: it offers only quick price and availability changes. With this decision, every vendor setup page has a phone version before the features above ship to vendors:

* business profile, photos and locations;
* resources (halls, rooms, slots);
* the service editor: basics, packages and inclusions with categories, menus and choice groups, add-ons, offers and "requires";
* the price grid, edited one row (resource or season) at a time rather than as a table;
* rental items;
* terms with partners, and a preview of the shop as hosts see it.

Behaviour is identical on web and phone; only the layout differs (ADR-022).

## 8. AI may suggest, never decide

The AI workstream may later suggest an inclusion's category from its text, or draft a package from a photographed price list. It never sets a need's status, a policy or a partner list (ADR-023, ADR-025). Everything above is deterministic and works with AI switched off.

---

# Consequences

* Booking a venue package settles everything it contains in one step. Hosts are no longer sent to find what they already bought.
* Restricted categories lead hosts to the venue's own menus and packages, so it is easy to stay within what the venue agreed to, and harder to make a booking that will clash on the day.
* Venues gain a way to state their real partner arrangements; partners gain customers from those venues.
* Vendors can set up and run their business entirely from Pamora Business.
* Existing inclusions have no category. Inclusions linking an item take its category at migration; free-text inclusions start with none and are settled only once their vendor categorises them. Vendors with packages are prompted to review them.
* Existing bookings are re-read once to set `included` needs. Their terms snapshots have no partners, so `partners_only` affects only new quotations.
* Planning's need statuses gain one value, and the readiness score and overview treat it as settled.

---

# Related Documents

* [ADR-022 — One Brand, Many Platforms](ADR-022-one-brand-many-platforms.md)
* [ADR-027 — Manual Financial Recording During MVP](ADR-027-manual-financial-recording-during-mvp.md)
* [ADR-029 — Vendor Catalog and Price Builder](ADR-029-vendor-catalog-and-price-builder.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [ADR-033 — Pamora Business: a Separate Vendor App on One Identity](ADR-033-pamora-business-vendor-app.md)
* [ADR-035 — Occasion Vendor Needs](ADR-035-occasion-vendor-needs.md)
* [Marketplace PRD](../02-product/prd/05-marketplace.md)
* [Permission Catalog](../02-product/09-permission-catalog.md)
