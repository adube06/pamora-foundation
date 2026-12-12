# ADR-031 — Availability by Resource, Slot and Stock

**Status:** Accepted

**Date:** 2026-10-25

**Domain(s):** Marketplace

**Amended by:** ADR-056 (§1: an MC package always books the MC's own Talent resource, created when missing); ADR-053 (§1–2: space photos; sessions with what they suit and setup time; the floor board)

---

# Context

Release 1.1 availability was a vendor-level calendar of blocked dates. Real vendors are constrained differently:

* A venue with four halls can host four events on one date — one per hall — and Leopard Hall hosts a day event (13:00–18:00) and a night event (19:00–24:00) in the same hall on the same date.
* A solo MC or DJ can be at one event at a time.
* A decorator or DJ company with three crews can serve three events a day.
* A rental business can rent out as many chairs as it owns, for as many days as they are away.

BR-025 already forbids overlapping bookings on an unavailable resource, but "resource" was never defined. Vendors also take bookings outside Pamora; if those are not on the calendar, Pamora's availability is wrong.

---

# Decision

## 1. Vendors have Locations and Bookable Resources

A vendor has one or more **Locations** (address and district, used in search). Each location has **Bookable Resources** of four kinds:

| Kind | Example | Capacity |
| --- | --- | --- |
| **Space** | A hall, floor, garden or hotel room, with seated/standing capacity and features | 1 per slot |
| **Talent** | A named person: MC, DJ, photographer | 1 per slot |
| **Crew** | A team unit: decor crew, catering crew | N events per date |
| **Stock** | A rental item pool: 500 chairs, 20 tents | Quantity per date |

Each catalog item (ADR-029) declares the resources it consumes: a hall booking consumes its Space; a decor package consumes one Crew; renting 300 chairs consumes 300 Stock. A Stock resource is a Rental Item's own quantity — a Rental Item is its stock pool, so it needs no separate resource record. When a service is linked to several resources of the same kind (four halls), the host chooses one.

## 2. Time is booked in vendor-defined slots or days

Spaces and Talent are booked in **slots** the vendor defines per resource (e.g. Day 13:00–18:00, Night 19:00–24:00, Full Day). Stock is booked by whole days from delivery to return, with optional buffer days for cleaning or transport. Crew is booked per date.

## 3. One occupancy check for every source

A resource's occupancy on a date and slot is the sum of:

* accepted and confirmed bookings;
* active holds (ADR-030);
* **manual blocks**, including **external bookings** the vendor took outside Pamora (with an optional client name and amount) and maintenance.

Search, holds, quotation acceptance and booking confirmation all use the same check. Creating a hold, accepting a quotation and confirming a booking lock the affected resources and re-check occupancy in the same transaction, so two requests can never reserve the same capacity.

---

# Consequences

* BR-025 becomes precise: no reservation may exceed a resource's capacity for its slot or date.
* Multi-hall venues, day/night venues, solo talent, multi-crew companies and rental stock are all covered by one model.
* Search can answer "free on Saturday 13 December, night, for 400 guests" accurately.
* Vendors must keep external bookings on the calendar for availability to be trustworthy; making that quick (one tap from the Business app calendar) is part of ADR-033.
* Replaces the vendor-level `availability_blocks` model with resource-level blocks; existing data migrates to a default resource per vendor.

---

# Related Documents

* [ADR-005 — Marketplace Architecture](ADR-005-marketplace-architecture.md)
* [ADR-029 — Vendor Catalog and Price Builder](ADR-029-vendor-catalog-and-price-builder.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [Business Rules — BR-025](../02-product/05-business-rules.md)
* [Marketplace PRD §6 — Availability Management](../02-product/prd/05-marketplace.md)
