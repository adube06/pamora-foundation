# ADR-043 — Venue Location by Tanzanian Address

**Status:** Accepted

**Date:** 2026-12-09

**Domain(s):** Occasion (owner: the occasion's venue); Shared (the list of regions, districts and wards); Marketplace (venue vendors' locations); People (the venue on cards and card pages)

**Amends:** ADR-040 §4 (venue and location link)

---

# Context

An occasion's place is a single free-text **Location** box. Hosts type anything ("Ukumbi", "kwa mzee", "Mbezi"), so Pamora cannot show a map, give guests directions, or later find occasions and vendors by area.

ADR-040 §4 (Accepted) already decided that the free text becomes a **venue**: a venue name, an area or address, and an optional map link. It has not been built yet: the occasion still stores free text.

During the walkthrough of the create form (2026-12-09), the product owner asked for the place to be **chosen, not typed**, following the way Tanzania now addresses places through the National Addressing and Postcode system (NaPA): **region → district → ward → street (mtaa) → house**. The organiser should also be able to **take the location with their phone** when they are at the venue, and correct it later when they are not.

Three facts shape the decision:

1. **Regions, districts and wards are a short, stable list** (31 regions, about 190 districts, about 4,000 wards) and work well as choices.
2. **Streets are not.** There are tens of thousands, they are renamed and split, and no reliable public list exists. Forcing a street list would block hosts whose street is missing.
3. **The host often does not know the venue yet** when creating the occasion ("until we get the place"), or is not standing at it.

Pamora uses NaPA's *structure*, not the NaPA app or any NaPA service.

---

# Decision

## 1. A venue is a name and a Tanzanian address

An occasion's venue has:

| Part | How it is given | Required |
| --- | --- | --- |
| **Venue name** | Typed, e.g. *Ukumbi wa Diamond Jubilee* | Yes, when a venue is given |
| **Region** | Chosen from Pamora's list | Yes, when a venue is given |
| **District** | Chosen, filtered by the region | Yes, when a venue is given |
| **Ward** | Chosen, filtered by the district | No |
| **Street / mtaa** | Typed, with suggestions from streets already used in that ward | No |
| **House number or landmark** | Typed, e.g. *Nyumba Na. 12* or *karibu na kanisa la KKKT* | No |
| **Map point** | Taken with the phone (§3) | No |
| **Map link** | Made from the map point, or pasted by the host | No |

Tanzania is the default country. For an occasion outside Tanzania, the host types the area as text, and only the venue name, typed address and map link apply.

**The venue stays optional when the occasion is created.** A host may create an occasion without one and add it later. It can be edited at any time until the occasion is archived.

## 2. Pamora keeps the list of regions, districts and wards

The list is **reference data owned by the Shared domain**, read by Occasion and Marketplace. No domain copies it.

* It covers Mainland Tanzania and Zanzibar, each name in its usual Swahili spelling.
* Pamora compiles the first version from public sources (the 2022 census administrative units and NaPA's published structure). **The product owner reviews it before it goes live.**
* Super admins update it through an import, not by hand in production (ADR-016). Each import is versioned.
* **A change to the list never changes a past occasion.** An occasion keeps the region, district and ward it was given, even after a ward is renamed or split. Retired entries stay readable but can no longer be chosen.
* Streets are **not** part of the list. A typed street is suggested to later hosts in the same ward, but it is never promoted to the official list automatically.

## 3. "Use my current location"

The host can tap **Use my current location** on the web or in the app. Pamora then:

* asks the phone or browser for its position, **only when tapped**, never in the background and never for any other purpose;
* stores the point (latitude, longitude and accuracy) as the **venue's** map point, not as the user's location;
* builds the map link from the point, unless the host pasted their own;
* warns when the accuracy is poor (worse than about 100 m) and suggests trying again outside.

The host can clear or retake the point at any time, for example after taking it at home by mistake.

**Choosing a point on a map** (for hosts who are not at the venue) is the next step. It needs a map provider such as Google Maps or OpenStreetMap, which is a new dependency, so it gets its own decision. Until then a host who is not at the venue pastes a map link or retakes the point later.

## 4. A booked venue fills the address

When a booking with a venue vendor is confirmed (ADR-030), and the occasion's venue is still empty, Pamora **offers** to fill the venue from the vendor's location. It never replaces a venue the host has already entered without asking.

Vendor locations should use the same region, district and ward list. Moving them to it is a Marketplace follow-up. Until then, the offer fills the venue name and typed address, and the host chooses the area.

## 5. Existing occasions

Every existing free-text location becomes the **venue name**, as ADR-040 §4 already decided. Its region and district are empty. The occasion's overview asks the host to complete the address, and nothing else is blocked.

## 6. How the venue is shown

* **On the occasion and in lists**, shortest first: *Diamond Jubilee, Upanga Mashariki, Ilala, Dar es Salaam*.
* **On the card, the card page and in delivery messages**, as ADR-040 §4 already decides. The card page's *"Get directions"* button uses the map point or link, and appears only when one exists.
* **Event parts** on a card (ADR-042, e.g. church service and reception, each with its own place) keep their own typed places. This decision covers the occasion's main venue only.

---

# Consequences

* Hosts pick their place in a few taps and guests get real directions. Pamora can later show and search occasions and vendors by district or ward.
* Pamora takes on a reference list that it must keep accurate. The first version needs the product owner's review, and every later change goes through a versioned import.
* Streets remain typed, so spelling varies. Suggestions within a ward reduce this, but street-level reports are not reliable.
* The map point depends on the host being at the venue, or returning to it. A map picker is deferred until a provider is chosen.
* The occasion gains structured venue fields, with a data migration that keeps every existing location as the venue name.
* Location permission is asked only on tap and only stores the venue's position, which is consistent with Pamora's privacy and security standards.

---

# Related Documents

* [ADR-040 — Card Layout Elements](ADR-040-card-layout-elements.md) — §4 amended
* [ADR-042 — Cards as Tanzanian Cards Are Made](ADR-042-cards-as-tanzanian-cards-are-made.md) — event parts keep their own places
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md) — confirmed venue bookings
* [ADR-013 — Domain-Owned Database](ADR-013-domain-owned-database.md) — Shared owns the area list
* [ADR-016 — Zero Manual Production Changes](ADR-016-zero-manual-production-changes.md) — list updates by import
* [Occasion PRD](../02-product/prd/01-occasion.md) — §4 Venue
