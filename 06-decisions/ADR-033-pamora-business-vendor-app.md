# ADR-033 — Pamora Business: a Separate Vendor App on One Identity

**Status:** Accepted

**Date:** 2026-10-25

**Domain(s):** Marketplace (with Identity, Integrations); Mobile and Web clients

---

# Context

Pamora's Marketplace is positioned as a Vendor Operating System (Marketplace PRD, Strategic Decision): vendors should run their business through Pamora, which is what keeps them on the platform between bookings and stops bookings moving to WhatsApp.

Vendors and hosts need different products. A host plans one occasion at a time; a vendor runs a business every day — requests, calendar, bookings, money, customers, team. Solo MCs and DJs work entirely from a phone; venues and caterers with large menus and price lists need a bigger screen to set up. Professional two-sided platforms (ride-hailing driver apps, hotel partner apps, salon partner apps, wedding-vendor apps) give the supply side its own app, with its own notifications and store presence.

---

# Decision

## 1. Two mobile apps, one codebase, one account

Pamora ships two mobile apps built from the same Flutter project as separate build flavors:

* **Pamora** — hosts, committees and guests.
* **Pamora Business** — vendors and their teams.

Both use the same backend, the same versioned API, and the same Identity account (ADR-009). Signing in to Pamora Business with an account that has no Vendor Membership starts vendor onboarding. Vendor endpoints live under the existing API version and are authorized by Vendor Membership (ADR-032).

## 2. A vendor web dashboard for heavy setup

The existing web application gains a vendor dashboard with the same capabilities. Catalog building, menus, price rules and terms are designed web-first; Pamora Business supports them fully but is optimised for daily operations.

## 3. What the vendor product contains

| Module | Purpose |
| --- | --- |
| **Home** | Today's events, new requests, payments due, income this month, outstanding balances |
| **Requests & Quotations** | Inbox with response deadlines, quotation builder from the catalog, reusable quotation templates |
| **Calendar** | Per resource and slot; holds, bookings and quick external bookings (ADR-031) |
| **Bookings** | Each event's agreement, terms, change orders, payment schedule, run sheet and contact person |
| **Customers** | Every client from Pamora bookings and external bookings, with history and notes |
| **Money** | Payment schedules, recorded payments, receipts, refunds, outstanding balances, income reports |
| **Inventory** | Rental stock out, returned and damaged (ADR-031 Stock) |
| **Team** | Members, roles and crew assignment (ADR-032) |
| **Catalog** | The price builder, portfolio, terms and promotions (ADR-029) |
| **Reputation** | Reviews, responses, response time, verification |
| **Profile & sharing** | Public vendor page and link to share on WhatsApp and Instagram, visit and conversion statistics |

Receipts and agreements are generated as branded documents.

## 4. Vendor money stays booking-scoped

The vendor's financial view is built from Marketplace records: each booking's payment schedule and the payments recorded against it (append-only and audit-logged, consistent with ADR-004 and ADR-027). It is not a general accounting system. When a payment is recorded for a Pamora booking, Finance records the matching occasion expense from Marketplace's event; both sides reference the same booking payment so they reconcile.

## 5. One brand, distinguishable surfaces

Pamora Business uses the same design tokens and brand (ADR-018, ADR-022) with its own app name and icon. New-request notifications use a high-priority channel. WhatsApp and SMS alerts for vendors arrive with the Integrations work in Release 1.2; until then, push notifications, email and in-app alerts.

---

# Consequences

* Vendors get a product that matches their daily work, which is the main defence against disintermediation.
* Two store listings, two release tracks and two sets of store assets must be maintained; the shared codebase keeps feature code single-sourced.
* The host app and the vendor app must never diverge on shared models; Marketplace models live in shared packages used by both flavors.
* Vendor-side web pages add a second authenticated area to the web app with its own navigation.
* Customer records include people who are not Pamora users (external bookings); they belong to the vendor, are visible only to that vendor's team, and fall under the Security Standards' personal-data rules.

---

# Related Documents

* [ADR-009 — Identity Separate from Membership](ADR-009-identity-separate-from-membership.md)
* [ADR-022 — One Brand, Many Platforms](ADR-022-one-brand-many-platforms.md)
* [ADR-029 — Vendor Catalog and Price Builder](ADR-029-vendor-catalog-and-price-builder.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [ADR-031 — Availability by Resource, Slot and Stock](ADR-031-availability-by-resource-slot-and-stock.md)
* [ADR-032 — Vendor Business Teams](ADR-032-vendor-business-teams.md)
* [Marketplace PRD](../02-product/prd/05-marketplace.md)
