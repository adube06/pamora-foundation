# ADR-052 — Finding Vendors Starts From What the Occasion Needs

**Status:** Accepted

**Date:** 2026-12-11

**Domain(s):** Marketplace; Planning (what the occasion needs); Finance (vendor prices in the budget)

**Amends:** ADR-030 §1 (a broadcast request names what it is for); Marketplace PRD FR-012, FR-013, FR-014, FR-015

**Builds on:** ADR-029 (catalog and estimate), ADR-030 (requests, quotations, holds and bookings), ADR-039 (Swahili and English), ADR-050 (planning around what the occasion needs)

---

# Context

Since ADR-050, the occasion's needs list drives Planning and Finance. The Marketplace, where those needs are found, does not follow it yet.

**1. It is in English only.** ADR-039 makes Swahili first and requires both languages on every screen. Every screen of the occasion's Marketplace was written in English:
* the search;
* the vendor's page;
* the requests;
* the bookings.

**2. The search starts from nothing.** It opens on "Any kind of vendor", below a strip listing what is still needed. Of what Pamora already knows, only the date is filled in:
* the number of guests (from the invitations);
* where the venue is (ADR-043);
* the estimate for each item.

Without a number of guests, the most useful price, "hall + food for 200", never shows. Eight filters and a Search button come before any result.

**3. There are two ways to ask vendors, and they behave differently.**

| | "View & build a quote" | "Compare" → "Ask them for offers" |
|---|---|---|
| **Sent to** | One vendor | Up to five vendors |
| **What it carries** | Items from that vendor's price list | A brief whose category could be "anything they offer" |
| **The item's estimate** | Gets a list price at once | Gets nothing until quotes arrive |
| **The brief** | Comes from the vendor's page | Asks for the date and guests again |

A request with no category is not tied to anything on the needs list.

**4. Quotes are compared by their total, even when they cover different things.** A hall's quote for venue, catering and decoration sat beside a hall-only quote. The cheaper one was marked "Lowest", though it covered less.

**5. Requests and bookings are hard to scan.**
* **Requests:**
  * Requests are listed newest first, with closed ones at full size beside ones that need an answer.
  * A section of "earlier quotation requests", from before itemised quotations, is shown to hosts.
* **Bookings:**
  * Bookings from the earlier single-price flow cannot be opened.
  * No booking shows what is still to pay or when the next payment is due.

---

# Decision

## 1. The Marketplace is in Swahili and English

Every word on the occasion's Marketplace screens is in both languages, as ADR-039 requires:
* the search;
* the vendor's page;
* requests and quotations;
* bookings and payments.

Labels that come from the server (statuses, categories) are already translated there.

## 2. The search starts from what is still needed

* **The first item still needed is the starting point.** The search opens on its category. The needs strip is the way to switch to another item. "Any kind of vendor" is still one choice away.
* **The search is filled in from what Pamora knows:**
  * **the date**, from the occasion;
  * **the number of guests**, from the invitations;
  * **the area**, from the venue's location (ADR-043). The area can be cleared like any other filter. When nothing matches, the page offers to search every area.
* **The item's estimate is shown beside the search, not applied as a filter.** "Your estimate for Venue: TZS 880,000" helps the committee judge prices without hiding vendors above it.
* **Only four filters stay visible:** what is being looked for, the date, the guests and the area. Sorting, budget, "bringing my own" and a name search sit under "More filters".
* **Results update when a filter changes.** There is no Search button.

## 3. Every request is for something on the needs list

There are still two ways to ask, and both are now for an item on the needs list.

* **"Ask for a quote"** is the main button on a vendor's card. It opens the vendor's page with the item being looked for already chosen. The committee builds its selection from the vendor's price list, as before (ADR-029 §5). This is a direct request.
* **"Ask several"** sends a brief to up to five vendors at once (ADR-030 §1). The brief is for what is being searched for, so:
  * a broadcast request must name a category;
  * the date, guests and area come from the search;
  * the budget comes from the item's estimate;
  * the committee can still change any of them.

A direct request with a selection keeps taking its categories from what was selected (ADR-050 §5a).

## 4. Quotes are compared like with like

* **Each quote shows what it covers:** "Venue + Catering + Decoration", with its price for each.
* **"Lowest" is only given among quotes that cover the same things.** A quote covering more is not compared with one covering less.

## 5. Requests are ordered by what needs an answer

Requests appear in three groups:

* **To decide:** requests with a quote waiting for the committee.
* **Waiting for vendors.**
* **Closed:** answered, expired, cancelled or declined, folded away with their number.

Each request says which items on the needs list it is for.

The "earlier quotation requests" section is no longer shown to hosts. Its records stay where they are.

## 6. Bookings show the money

* **Every booking opens,** including bookings from the earlier single-price flow.
* **Each booking shows:**
  * what was paid;
  * what is still to pay;
  * the next payment due: the deposit until it is paid, then the balance and its due date.

## 7. Smaller fixes

* **The open tab is kept in the address**, so a refresh or a shared link returns to it.
* **The response time is the platform setting**, not a fixed "48 hours".

---

# Consequences

* **Searching is quicker.** A committee usually needs one tap to find vendors for an item, and sees prices for its own date and guests at once.
* **Every request is tied to the needs list.** Its prices therefore reach Planning and Finance (ADR-050 §5a). A broadcast without a category, possible before, is now refused with a clear message.
* **A cheaper quote that covers less is no longer marked as the best.**
* **The committee sees first what is waiting on it.** Closed requests stay one tap away.
* **Prefilling the area can hide vendors who serve the area but have not said so.** The offer to search every area is the way out.
* **Old single-price quotations are no longer shown to hosts.** Their bookings still are.

---

# Related Documents

* [Marketplace PRD](../02-product/prd/05-marketplace.md) — FR-012, FR-013, FR-014, FR-015
* [ADR-029](ADR-029-vendor-catalog-and-price-builder.md), [ADR-030](ADR-030-requests-quotations-holds-and-bookings.md), [ADR-039](ADR-039-swahili-and-english.md), [ADR-043](ADR-043-venue-location-by-tanzanian-address.md), [ADR-050](ADR-050-planning-around-what-the-occasion-needs.md)
