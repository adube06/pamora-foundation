# ADR-053 — Choosing a Venue: Spaces, Sessions and the Floor Board

**Status:** Accepted

**Date:** 2026-12-11

**Domain(s):** Marketplace

**Amends:** ADR-029 §6 (what the host sees of a venue's price list); ADR-030 §1–2 (a request may let the venue choose the space; a quotation names it); ADR-031 §1–2 (space photos, sessions with setup time and what they suit); Marketplace PRD FR-009, FR-010, FR-011, FR-012, FR-013, FR-014

**Builds on:** ADR-029 (catalog and price grid), ADR-030 (requests, quotations, holds and bookings), ADR-031 (availability by resource, slot and stock), ADR-036 (venue packages), ADR-052 (finding vendors from what the occasion needs)

---

# Context

Grand Paradise Social Hall prints one sheet: four floors down the side (Floor 1 Gold for 500, Floor 2 Platinum for 700, Floor 3 Silver for 200, Floor 4 Tanzanite for 1,300), four day groups across (Mon–Tue, Wed, Thu/Fri/Sun, Sat) and a price in every cell. Other venues have one hall and sell it as Silver, Gold and Platinum packages; others have floors *and* packages.

Pamora can already store all of it: halls as Space resources with capacity (ADR-031 §1), prices by hall and day as a grid (ADR-029 §6), sessions per hall (ADR-031 §2), packages with inclusions (ADR-036), one occupancy check for every source (ADR-031 §3), and quotation and booking lines that record the hall and session. What fails is what people see:

1. **A host decides in three places.** The vendor page shows the price table, availability chips elsewhere, and the hall as a dropdown inside "Hall hire". People who do not like technology are left asking "which floor is this, is it free, what does it cost on my day?"
2. **Nobody can see the space.** "Floor 3 (Silver)" means nothing to someone who has not been there.
3. **Floors and packages look alike.** On one sheet Gold is a floor; on another it is a package.
4. **Nothing says what was chosen before it is sent.** The host is not sure they asked for what they meant.
5. **Some hosts do not want to choose.** They want "a hall that fits 300 on the 13th" and would rather the venue picked.
6. **Time is not Day and Night.** Venues rent in sessions of about six hours that each venue sets (14:00–20:00, 18:00–24:00…), suited to some kinds of event, often with decorators let in before the session and overtime charged by the hour.
7. **The vendor cannot see the house.** Their calendar is a list of blocks; they cannot see at a glance that the premium floor is free on the 13th while the others are taken.

---

# Decision

## 1. Choosing a venue is at most three questions, each skipped when it has one answer

On a venue's page the host answers, in order:

1. **Which space?** — only when more than one Space is linked to the venue's items.
2. **Which option?** — only when more than one venue item (hall hire, a package) is offered for that space.
3. **Which session?** — only when the space has sessions.

A question with a single possible answer is answered for the host and not shown. A one-hall, one-price venue therefore shows only "Ask for a quote"; Grand Paradise shows floors, then sessions; a one-hall venue with packages shows packages, then sessions. The full price grid stays available behind "See all prices".

## 2. Spaces are cards with one price, for the host's date

Each space is a card: photo, name, capacity, features, and **one price — for the host's date** (resolved by the same rules as the grid and estimates, ADR-029 §6). Each card says, from the one occupancy check (ADR-031 §3), whether it is **free**, **taken that day** (with the nearest free dates) or **too small** for the guests. Free spaces that fit come first; taken and too-small spaces stay visible, dimmed, and cannot be chosen. Without a date the card shows the lowest price ("from") and no status.

Options and sessions are chosen the same way — large buttons labelled in the host's words ("Night 19:00–24:00"), each marked free or taken.

## 3. "Let the venue choose" — one path with a shortcut, no barrier

When two or more spaces are free and big enough on the host's date, one line above the cards offers: *"Not sure which floor? Let [venue] choose one that fits [guests] guests on [date]."* It sends a request for the venue with the date, guests and message and no space; the vendor sees "The host asks you to choose a space that fits". When only one space fits, it is simply chosen.

The vendor's quotation **must name the space** (and session, where the space has sessions) for any item linked to two or more spaces, so the host always accepts a named floor and reads the same sentence as if they had chosen it (§5). Nothing is held until the host holds or accepts the quotation; the occupancy check runs then as before (ADR-030, ADR-031).

## 4. Every space with others has a photo before the venue is listed

A venue with **two or more spaces** is not shown in search until every space has a photo; the vendor's setup checklist names the missing ones and the dashboard says why the business is hidden. A single-space venue is encouraged, not required, to add one.

## 5. One plain sentence before sending, the same words after

Before the request is sent the host reads one sentence built from the choice, e.g. *"You are asking Grand Paradise for Floor 3 (Silver) — Hall hire, on Saturday 13 December, Night 19:00–24:00, for 200 guests. Estimated TZS 1,200,000; the vendor confirms the final price."* Quotation and booking lines already carry the space and session (ADR-030 §2), and show them in the same words.

## 6. Sessions belong to the vendor: what they suit, setup time, overtime

Pamora never invents or combines sessions. The vendor defines each session's name, start and end per space (ADR-031 §2); overlapping sessions — including a vendor's own "Full day" — already block each other. Added:

* **What a session suits.** A session may name the kinds of occasion it suits (wedding, funeral, birthday). Sessions that suit the host's occasion are shown first; the others still show. Nothing is filtered out.
* **Setup time.** A session may say from when decorators may enter ("Decor from 10:00"). It is shown to the host and counts as occupied: a session's setup time cannot overlap another booking.
* **Overtime.** A vendor's terms may give an overtime price per hour and a latest finish. The host sees "Overtime TZS 100,000 an hour, until 02:00 at the latest" and may ask for extra hours; the hours travel with the request, the estimate adds them, and the vendor prices them in the quotation. Both are saved with the terms on the quotation and booking.

## 7. The vendor sees a floor board

The vendor's calendar gains a **floor board**: days down, spaces across, two weeks at a time. Each cell shows each session as **free**, **held** (by whom, until when), **booked** (for which occasion) or **blocked** (taken outside Pamora, maintenance), read from the same occupancy check as search, holds and acceptance (ADR-031 §3), so the host and the vendor always see the same thing. A free cell offers "Block" for a booking taken outside Pamora.

---

# Consequences

* Any venue — one hall, many floors, packages, or both — is chosen with one rule and no new pricing model; ADR-029 §6 remains how prices are stored and resolved.
* Hosts who do not want to decide can still ask in one tap, and every booking ends with a named space.
* Venues with several spaces must photograph each before they are listed; the setup checklist makes the missing ones obvious.
* Setup time makes occupancy stricter: a session that lets decorators in at 10:00 now clashes with a morning booking that ends after 10:00.
* Overtime is estimated and agreed, not enforced on the day; Pamora does not track the event's actual end time.
* The vendor's floor board and the host's cards read the same check, so there is still one source of truth for availability.

---

# Related Documents

* [ADR-029 — Vendor Catalog and Price Builder](ADR-029-vendor-catalog-and-price-builder.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [ADR-031 — Availability by Resource, Slot and Stock](ADR-031-availability-by-resource-slot-and-stock.md)
* [ADR-036 — Venue Packages and House Categories](ADR-036-venue-packages-and-house-categories.md)
* [ADR-052 — Finding Vendors Starts From What the Occasion Needs](ADR-052-finding-vendors-starts-from-what-the-occasion-needs.md)
* [Marketplace PRD](../02-product/prd/05-marketplace.md)
