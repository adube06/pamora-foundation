# ADR-056 — Choosing an MC: Clips, Language, the MC's DJ and the MC Sheet

**Status:** Accepted

**Date:** 2026-12-12

**Domain(s):** Marketplace, Planning

**Amended by:** ADR-057 (§7: the MC's sheet carries the programme and the names to announce)

**Amends:** ADR-029 §2, §6 (items carry links to clips; an MC package needs a photo or a clip before hosts see it; choice options may cover a category; the MC template); ADR-030 §2 (quotation and booking lines keep the categories their chosen options cover); ADR-031 §1 (an MC package always books the MC's own time); ADR-036 §2 (a chosen option settles a category as a package inclusion does); ADR-055 §7 (the event sheet gains an MC section); Marketplace PRD FR-009, FR-012, FR-013, FR-014, FR-015

**Builds on:** ADR-029 (catalog, packages, choice groups), ADR-031 (availability by resource and slot), ADR-036 (venue packages and house categories), ADR-055 (photos, comparison and the event sheet)

---

# Context

In Dar es Salaam the MC (*mshereheshaji*) carries the whole event, and hosts choose one by **watching them work**: clips of past weddings and send-offs on Instagram, TikTok and YouTube. Their next questions are the **language** — Kiswahili, English, or both for a mixed crowd — and whether the MC **comes with their own DJ**, which many do, priced together. An MC can be in one place at a time.

Pamora lists an MC like any other vendor, and:

1. **Nothing shows how they host.** An item has photos (ADR-055) but no way to point at a clip, and an MC package needs nothing before hosts see it.
2. **Language is never asked.** It is lost in the free message.
3. **"With my DJ" settles nothing.** A package can include a category (ADR-036 §1), but an MC who brings a DJ only on request has no way to say so; the occasion's DJ stays "to find" and the host may book a second one.
4. **An MC can be double booked.** Availability is checked per resource (ADR-031); an MC without one is always free.
5. **The MC has nothing to work from.** The event sheet (ADR-055 §7) serves caterers and decorators only.

---

# Decision

## 1. Items carry links to clips

An item may carry **up to three links** to clips of past work on **YouTube, Instagram, TikTok or Facebook** (https only; other sites are refused). Pamora stores the links, not the videos. Hosts see them as cards that open the clip. Any item may have clips; an MC package needs one or a photo (§2).

## 2. An MC package needs a photo or a clip before hosts see it

An active item in the **MC** category priced **per event** with neither a photo nor a clip is hidden from hosts wherever they see, estimate or request items, as decoration without a photo is (ADR-055 §2). The vendor's price list names it and what it needs. Overtime and other hourly items are unaffected.

## 3. A choice option may cover a category

An option of a choice group (ADR-029 §2) may name a **category it covers**, as a package inclusion does (ADR-036 §1): *"Bring my DJ"* covers **DJ & Sound**. The quotation line keeps the categories its chosen options cover, the booking copies them, and on acceptance they settle the occasion's needs as **included** (ADR-036 §2): *"DJ & Sound — included in MC Juma, MC package"*. An option covering nothing settles nothing.

## 4. The MC template

The MC category template (ADR-029 §2) starts a vendor with:

* **MC package** (per event) — with a ready-made **Language** choice (Kiswahili · English · Kiswahili and English; choose one; no extra charge) and a **DJ** choice (*No DJ — the host has one* · *Bring my DJ*, covering DJ & Sound; the MC sets its price).
* **MC + DJ package** (per event) — including **DJ & sound**, counted as DJ & Sound, with the same Language choice.
* **Overtime** (per hour).

Everything stays editable. Templates may now carry inclusions and choice groups, and are offered on the web and in the app.

## 5. An MC is booked one event at a time

An MC package (MC category, per event) always books the MC's own time. When it is saved with no resource linked, Pamora links the business's **Talent** resource (ADR-031 §1), creating one named after the business if there is none. Talent is booked by session: with no sessions, one booking a day; an MC who hosts a morning and an evening event adds sessions. Once booked, the date shows as taken and the vendor is left out of searches for it.

## 6. The host is told what is already arranged

When the occasion already has a category booked, included in another booking, or arranged outside Pamora, an item or option that would cover it again says so — *"You already have DJ & Sound: DJ Mike"* — beside the package and the option. It is a warning, never a block.

## 7. The event sheet gains an MC section

A booking with an MC item gives the MC the event sheet (ADR-055 §7) — the date, the occasion, the guests, where and the session times — with an **MC section**: the package, the choices made (the language), whether a DJ comes with the MC, the MC's overtime price per hour, and the host's message. The programme (*ratiba*) and the names to announce follow in their own decision.

---

# Consequences

* Hosts judge MCs by clips, and choose language and DJ in two answers.
* MCs must add a photo or a clip before hosts see their package; the price list says which.
* A DJ brought by the MC ticks off the occasion's DJ, so hosts are not led to book a second.
* MCs are protected from double booking without setting anything up; MCs who already linked a resource keep it.
* Quotation and booking lines grow a short list of covered categories; lines without one behave as before.
* Not decided here: one price across a kitchen party, send-off and wedding (separate occasions); an MC's usual DJ as a partner on Pamora; uploaded videos.

---

# Related Documents

* [ADR-029 — Vendor Catalog and Price Builder](ADR-029-vendor-catalog-and-price-builder.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [ADR-031 — Availability by Resource, Slot and Stock](ADR-031-availability-by-resource-slot-and-stock.md)
* [ADR-036 — Venue Packages and House Categories](ADR-036-venue-packages-and-house-categories.md)
* [ADR-055 — Choosing Decoration: Photos, Grades, Colours and the Setup Sheet](ADR-055-choosing-decoration-photos-grades-colours-and-the-setup-sheet.md)
* [Marketplace PRD](../02-product/prd/05-marketplace.md)
