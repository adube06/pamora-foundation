# ADR-054 — Choosing a Menu: Dishes, Plates and the Kitchen Sheet

**Status:** Accepted

**Date:** 2026-12-11

**Domain(s):** Marketplace

**Amended by:** ADR-055 (§6: kept items are labelled "What's included" outside menus; §7: the kitchen sheet becomes the event sheet, with decoration and setup time)

**Amends:** ADR-029 §3, §6 (menus show their dishes and offers in plain words; a menu needs a dish before hosts see it); ADR-030 §2 (quotation and booking lines keep the dishes agreed); Marketplace PRD FR-009, FR-012, FR-013, FR-014, FR-015

**Builds on:** ADR-029 (catalog, inclusions, offers, menus side by side), ADR-030 (requests, quotations, holds and bookings), ADR-036 (venue packages and house categories), ADR-053 (choosing a venue)

---

# Context

Grand Paradise prints its catering on one sheet: **Menu No. 1 — TZS 14,000** and **Menu ya 2 — TZS 16,000** a guest, eighteen dishes each, some marked **"ofa"** (included at no extra charge), and one line at the bottom: *"Tunatoa maji madogo kuanzia watu 250"* — small bottled water free from 250 guests. Menu 2 is Menu 1 with spaghetti, potatoes and green banana added and a few dishes made free.

Pamora can already store all of it: a menu is a Service of kind *menu* priced per guest, its dishes are inclusions that may be marked free (ADR-029 §6), "from 250 guests: water" is an offer (ADR-029 §3), and two or more menus with dishes are compared side by side. What fails is what people see and keep:

1. **A menu can be published with no dishes.** The host sees "Menu 1 — 14,000" and "Menu 2 — 16,000" and cannot tell what the 2,000 buys; the side-by-side table never appears.
2. **Typing a menu is slow.** Eighteen dishes are eighteen rows of four fields, twice — although every caterer already has the list on paper or in WhatsApp.
3. **Offers read as labels, not conditions.** "Free water" does not say "from 250 guests".
4. **The dishes are lost once the host asks.** Requests, quotations and bookings say "Menu 2 · 300 × 16,000". If the menu is edited later, nobody can show what was agreed — the venue rule that *the host knows exactly what they chose* (ADR-053) is broken for food.
5. **The kitchen has nothing to cook from.** The vendor sees a booking line, not the dishes and plates for that event.

---

# Decision

## 1. A menu card shows what is on the plate

Each menu shows its dishes — the first six, then "+12 more" to open the rest — with free dishes marked **Free**, the price per guest, and, when the guests are known, the total ("300 guests ≈ TZS 4,800,000"). Offers are shown in plain words built from their condition: *"From 250 guests: small water free"*, *"10 free plates for every 100 guests"*, *"With Hall hire: …"*. Two or more menus open side by side first, with the dishes that differ highlighted (ADR-029 §6, unchanged).

## 2. Choosing food is at most two questions

**Which menu?** and **how many plates?** — plates start at the occasion's guests, and the vendor's minimum is shown. A third question appears only where the vendor set choices ("Main: chicken or beef", ADR-029 §3). Pamora offers no free-form dish swaps: a host who wants one writes it in the message, and the vendor confirms it in the quotation.

When a venue's hall is booked only with its own menus (an item that requires another, ADR-029 §6), choosing the space is followed straight away by *"[Venue]'s hall comes with its own catering — choose a menu"*, with the menus to add.

## 3. One plain sentence names the food too

The sentence before sending (ADR-053 §5) names each menu with its dish count and plates: *"You are asking Grand Paradise for Gold · Night (18:00–00:00), Menu 2 (18 dishes, 6 free) for 300 plates on 12 Dec 2026."*

## 4. A menu needs a dish before hosts see it

A menu with no dishes is not shown to hosts and cannot be added to a selection. The vendor's setup checklist names the empty menus. Other items are unaffected.

## 5. Vendors paste their menu

The menu editor accepts the menu as written — one dish per line. Numbering ("1.", "2)") is removed; a line marked **ofa**, **(OFA)**, **free** or **bure** becomes a free dish with the mark removed. The vendor checks the list and saves; editing one dish stays as before. "Ofa" means *included at no extra charge*, not optional.

## 6. Quotations and bookings keep the dishes agreed

A quotation line for an item with inclusions records them — label and whether free — when the quotation is submitted, and the booking copies them on acceptance. Hosts and vendors see **What's on the plate** under the line; offers met appear as offer lines as before (ADR-029 §3). Later edits to the menu change neither.

## 7. The vendor gets a kitchen sheet

A booking with menus shows the vendor a **kitchen sheet**: the date, the occasion, where (the venue, space and session when the occasion has booked one), each menu with its plates and full dish list, free dishes marked, the extras the offers give, and the host's message — printable, for the kitchen to cook from.

---

# Consequences

* Hosts compare menus by what they contain, and every booking keeps the dishes it was agreed with.
* Caterers enter a menu in one paste; a menu without dishes is hidden until they do.
* Quotation and booking lines grow a small list of dishes; past quotations without one show the line as before.
* Dish swaps stay a conversation confirmed by the quotation, not a Pamora feature.
* The kitchen sheet reads the booking, so what the kitchen cooks is what the host accepted.

---

# Related Documents

* [ADR-029 — Vendor Catalog and Price Builder](ADR-029-vendor-catalog-and-price-builder.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [ADR-036 — Venue Packages and House Categories](ADR-036-venue-packages-and-house-categories.md)
* [ADR-053 — Choosing a Venue: Spaces, Sessions and the Floor Board](ADR-053-choosing-a-venue-spaces-sessions-and-the-floor-board.md)
* [Marketplace PRD](../02-product/prd/05-marketplace.md)
