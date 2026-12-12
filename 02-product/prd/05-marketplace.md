# Marketplace Domain PRD

**Version:** 1.9.1

**Status:** Approved

**Stability:** Mixed (see [Stability Within a Domain PRD](../01-prd.md#stability-within-a-domain-prd))

---

# 1. Purpose

The Marketplace Domain connects Occasion Hosts with trusted Vendors.

It enables vendor discovery, availability management, quotations, bookings, rentals, service delivery, and verified reviews.

The Marketplace is fully integrated into the Occasion Workspace.

Its objective is to help users successfully procure everything required for an Occasion.

---

# 2. Business Goals

Enable Hosts to:

* Discover vendors.
* Compare services.
* Request quotations.
* Book vendors.
* Track vendor commitments.
* Review completed work.

Enable Vendors to:

* Showcase services.
* Receive qualified leads.
* Manage bookings.
* Track availability.
* Grow reputation.
* Build repeat business.

---

# 3. Scope

The Marketplace Domain owns:

* Vendor
* Vendor Business Profile
* Services
* Rental Catalog
* Availability
* Quotations
* Bookings
* Reviews
* Vendor Portfolio

It does **not** own:

* Payments
* Budgets
* Invitations
* User Authentication
* Occasion Lifecycle

---

# 4. Core Entities

## Vendor

Represents a registered business.

Required information:

* Business Name
* Owner
* Verification Status
* Categories
* Service Areas
* Contact Information
* Rating
* Status

---

## Service

Represents a fixed-price or custom service.

Examples:

* Photography
* DJ
* MC
* Catering
* Decoration
* Makeup
* Live Band

Each service includes:

* Pricing Model
* Description
* Gallery
* Estimated Duration

---

## Rental Item

Represents rentable inventory.

Examples:

* Chairs
* Tables
* Tents
* Sound Systems
* Vehicles
* Lighting

Attributes include:

* Quantity Available
* Unit Price
* Availability Rules

---

## Quotation

Represents a formal offer from a Vendor.

States:

* Draft
* Submitted
* Accepted
* Rejected
* Expired

A quotation may become a Booking.

---

## Booking

Represents an agreement between an Occasion and a Vendor.

States:

```text
Requested
    │
    ▼
Accepted
    │
    ▼
Confirmed
    │
    ▼
In Progress
    │
    ▼
Completed
```

Alternative paths:

```text
Requested
   ├── Declined
   ├── Cancelled
   └── Expired
```

---

## Vendor Member

A User's membership of a Vendor business, with a vendor role (Owner, Manager, Cashier, Staff). See [ADR-032](../../06-decisions/ADR-032-vendor-business-teams.md).

---

## Location and Bookable Resource

A Vendor's Locations hold Bookable Resources: Spaces (halls, gardens, rooms), Talent (a named person), Crews and Stock. Spaces and Talent are booked by vendor-defined slots, Crews per date, Stock by days. See [ADR-031](../../06-decisions/ADR-031-availability-by-resource-slot-and-stock.md).

---

## Catalog, Price Rules and Terms

Services (including Packages and Menus) and Rental Items are priced by a unit, a base price or "price on request", price rules (day, slot, season, guest band, quantity band, resource), minimums, inclusions, choice groups, add-ons and offers. Vendor Terms hold deposit, balance, cancellation, postponement, outside-vendor, hours and permit rules. See [ADR-029](../../06-decisions/ADR-029-vendor-catalog-and-price-builder.md).

---

## Booking Request, Hold, Change Order and Booking Payment

A Booking Request carries an Occasion's event brief to one vendor (direct) or up to five (broadcast). A Hold reserves quoted resources temporarily. A Change Order alters an accepted Booking. A Booking Payment records a deposit, balance or refund against a Booking's payment schedule. Quotations are itemised and snapshot the Vendor Terms. See [ADR-030](../../06-decisions/ADR-030-requests-quotations-holds-and-bookings.md).

---

## Vendor Customer

A Vendor's record of a client, from Pamora bookings or external bookings, visible only to that Vendor's team. See [ADR-033](../../06-decisions/ADR-033-pamora-business-vendor-app.md).

---

## Review

Represents customer feedback.

Only verified customers may submit reviews.

Reviews become part of the Vendor reputation.

---

# 5. Functional Requirements

## FR-001 — Vendor Registration

Businesses may apply to become Vendors.

Applications require administrative approval before public listing.

Businesses find the way in from a public "List your business" page, from the login page, or by choosing "I run an event business" at sign-up, which leads straight to registering the business. While pending, a vendor may build its catalog; the owner is notified when the business is approved or not. After login, someone who only runs a business lands in it; someone who also belongs to occasions lands in their occasions and switches from the header.

---

## FR-002 — Publish Services

Approved Vendors may publish one or more Services.

Services remain editable while active.

---

## FR-003 — Manage Rental Inventory

Rental Vendors may define inventory quantities and availability.

Inventory reservations should prevent double-booking.

---

## FR-004 — Request Quotation

Hosts may request quotations from one or more Vendors.

Quotation requests belong to a specific Occasion.

---

## FR-005 — Submit Quotation

Vendors may submit detailed quotations.

Hosts receive notifications upon submission.

---

## FR-006 — Confirm Booking

Accepted quotations may become confirmed Bookings.

Confirmation reserves Vendor availability.

---

## FR-007 — Complete Booking

Completed Bookings become eligible for Reviews.

---

## FR-008 — Leave Review

Only verified customers of completed Bookings may submit Reviews.

Reviews become immutable after publication unless moderated.

---

## FR-009 — Build the Catalog

Vendors build their own catalog from category templates using the price builder (ADR-029), preview the price a host would see for a given date, slot and guest count, and publish when ready. Prices that vary by hall and day are entered as a grid; dishes may be marked free; an item may require one of the vendor's other items (ADR-029 §6). Everything a package or menu includes carries a vendor category, so hosts see it grouped and a booking settles every category it includes (ADR-036 §1–2).

A menu needs at least one dish before hosts see it, and vendors may paste a menu one dish per line, with "ofa", "free" or "bure" marking free dishes (ADR-054 §4–5).

Items may carry up to six photos; a decoration item needs at least one before hosts see it, and the setup checklist names those without (ADR-055 §1–2). The vendor's price list says which items are hidden from hosts and what each needs ("Add at least one dish", "Add a photo").

Items may carry up to three links to clips on YouTube, Instagram, TikTok or Facebook; an MC package (per event) needs a photo or a clip before hosts see it. A choice option may name a category it covers ("Bring my DJ" covers DJ & Sound). Category templates may carry inclusions and choice groups and are offered on the web and in the app; the MC template starts with an MC package (Language and DJ choices), an MC + DJ package and Overtime. An MC package always books the MC's own Talent resource, created when missing, so an MC is booked one event at a time (ADR-056 §1–5).

---

## FR-010 — Manage Terms

Vendors define default terms and per-item overrides: deposit, balance deadline, cancellation schedule, postponement, outside-vendor policy per category (not allowed, approved partners only, allowed with a fee — per event, guest, crate or bottle — or allowed; ADR-036 §3), hours and permit. Vendors keep the bank and mobile-money accounts hosts pay into; hosts see them on an agreed booking.

Terms may give an overtime price per hour and a latest finish; both are saved with the quotation and booking (ADR-053 §6).

---

## FR-011 — Manage Resources and Availability

Vendors define locations, resources and slots, block dates, and record external bookings so that availability is complete (ADR-031).

Each space may have a photo — required for every space of a venue with two or more before it is listed — and each session may say which kinds of occasion it suits and from when decorators may enter, which counts as occupied. The vendor's calendar shows a floor board: days down, spaces across, each session free, held, booked or blocked (ADR-053 §4, §6, §7).

---

## FR-012 — Discover and Estimate

Hosts search by date, slot, guest count, area, category and budget, see only available and eligible vendors, and build an itemised estimate from a vendor's catalog. Results show the price for the occasion's date (the cheapest hall that fits), hall + food for venues that cater, and offers; they can be sorted by price and filtered by budget and by whether the host may bring their own caterer or decorator. Once a venue is booked, a category it restricts shows only the venue's own items (and its approved partners), and requests to excluded vendors are refused (ADR-036 §4). A vendor's page shows hall prices as a grid with the host's day highlighted and menus side by side (ADR-029 §6).

The search starts from what the occasion still needs: it opens on the first item still needed, and the needs strip switches between items. The date, number of guests (from the invitations) and area (from the venue's location) are filled in; the item's estimate is shown beside the search but not applied as a filter. Four filters stay visible (what, date, guests, area); sorting, budget, bringing my own and a name search are under More filters; results update as filters change. When nothing matches in the area, the page offers to search every area ([ADR-052 §2](../../06-decisions/ADR-052-finding-vendors-starts-from-what-the-occasion-needs.md)). Every screen is in Swahili and English (ADR-039, ADR-052 §1).

A venue is chosen in at most three questions — space, option, session — each skipped when it has one answer; spaces are cards with a photo, capacity and one price for the host's date, marked free, taken or too small (ADR-053 §1–2).

Menus show their dishes (free ones marked), the price per guest and the total for the guests, and offers in plain words from their condition; food is chosen in at most two questions — menu and plates — and a hall that comes with its own catering asks for a menu next (ADR-054 §1–2).

Decoration is shown as photos of real setups, and two or more packages of the same category are compared side by side; decoration is chosen in at most two questions — grade and colours (up to three) (ADR-055 §1, §3–4). Comparing is on request, to keep the page short: the host ticks Compare on two or three menus or packages of one kind, or taps Compare all, and the comparison opens over the page.

An MC is chosen by clips and in at most two answers — language and whether the MC brings a DJ. An item or option that would cover a category the occasion already has booked, included or arranged outside says so ("You already have DJ & Sound: DJ Mike"); it never blocks (ADR-056 §1, §4, §6).

---

## FR-013 — Send Booking Requests

Hosts send a Booking Request directly to one vendor or broadcast to up to five eligible vendors. A request to a venue whose rules clash with vendors already arranged must be acknowledged, and the venue sees the clash (ADR-036 §5). Vendors respond with a quotation or decline before the response deadline, which is a platform setting.

Every request is for something on the needs list (ADR-052 §3): "Ask for a quote" opens the vendor's page with the item being looked for chosen (a direct request with a selection); "Ask several" broadcasts a brief that must name its category, with the date, guests and area from the search and the budget from the item's estimate. Requests are shown in three groups (to decide, waiting for vendors, closed and folded away), each saying which needs it is for; quotation requests from before itemised quotations are no longer shown to hosts (ADR-052 §5).

When two or more spaces fit, the host may let the venue choose; before sending, the host reads one sentence saying what is asked for, and may ask for overtime hours (ADR-053 §3, §5, §6). The sentence names each menu with its dishes and plates (ADR-054 §3), and each decoration item with its colours (ADR-055 §4).

---

## FR-014 — Hold, Approve and Accept

Hosts place time-limited Holds on quotations, submit quotations for committee approval, and members with `marketplace.confirm_booking` accept them, accepting the vendor's terms.

Before accepting, a quotation shows which of its categories are already booked or included with another vendor; accepting stays allowed ([ADR-050 §5b](../../06-decisions/ADR-050-planning-around-what-the-occasion-needs.md)).

Each quotation shows what it covers, with its price per category; "Lowest" is given only among quotations covering the same categories (ADR-052 §4).

A quotation names the space (and session) for any item linked to two or more spaces (ADR-053 §3).

Quotation and booking lines keep the dishes agreed, shown as "What's on the plate"; later edits to the menu change neither (ADR-054 §6). Outside menus the kept items read "What's included", and lines keep the host's colours (ADR-055 §5–6). Lines keep the categories their chosen options cover, and on acceptance these settle the occasion's needs as included (ADR-056 §3).

---

## FR-015 — Payments, Changes and Cancellation

Bookings carry a payment schedule; deposit and balance payments are recorded by one side and confirmed by the other. Either side proposes Change Orders. Cancellation and postponement amounts are calculated from the booking's terms snapshot.

Every booking can be opened, including single-price bookings from the earlier flow, and each shows what was paid, what is still to pay and the next payment due: the deposit until it is paid, then the balance and its due date (ADR-052 §6).

A booking with menus or decoration gives the vendor a printable event sheet: date, occasion, guests, venue and session, from when setup may start, each menu with plates and dishes, each decoration item with its colours and what it includes, free extras and the host's message (ADR-054 §7, ADR-055 §7). A booking with an MC item gives the MC the same sheet with an MC section: the package, the choices made, whether a DJ comes with the MC and the overtime price per hour (ADR-056 §7). Every booked vendor's sheet shows the occasion's programme of the day, always current, with when it last changed; the names to announce go only to the MC, DJ & Sound, Photography & Video and Live Band, whose bookings always have a sheet (ADR-057 §4).

---

## FR-016 — Vendor Teams

Vendor Owners invite members with vendor roles; Staff see only bookings assigned to them, without prices.

---

## FR-017 — Pamora Business

Vendors run their business from the Pamora Business app and the vendor web dashboard: home, requests, calendar, bookings, customers, money, inventory, team, catalog, reputation and a shareable public page (ADR-033). Every vendor setup page — profile, resources, the full item editor with price grid, rental items, terms with partners and the shop preview — works on the phone as on the web (ADR-036 §7).

---

# 6. Availability Management

Every Vendor maintains an availability calendar.

Availability must account for:

* Existing bookings
* Rental inventory
* Maintenance periods
* Manual blocking
* Public holidays (future)

Availability checks occur before booking confirmation.

Availability is held per Bookable Resource and slot, day or quantity, and the same check guards search, holds, acceptance and confirmation ([ADR-031](../../06-decisions/ADR-031-availability-by-resource-slot-and-stock.md)).

---

# 7. Vendor Reputation

Reputation is based on:

* Verified reviews
* Booking completion rate
* Response time
* Cancellation rate
* Profile completeness
* Verification status

Overall ratings should not rely solely on star averages.

---

# 8. Domain Events

The Marketplace Domain emits:

* VendorApplied
* VendorApproved
* ServicePublished
* QuotationRequested
* QuotationSubmitted
* BookingRequested
* BookingConfirmed
* BookingCompleted
* ReviewPublished
* BookingRequestSent
* BookingRequestDeclined
* HoldPlaced
* HoldReleased
* QuotationAccepted
* ChangeOrderAccepted
* BookingPaymentRecorded
* BookingCancelled

---

# 9. Integrations

Occasion Domain

* Booking ownership

Planning Domain

* Vendor-related Tasks

Finance Domain

* Vendor costs
* Budget comparison

Communication Domain

* Booking notifications

Media Domain

* Portfolio images
* Service galleries

Insights Domain

* Vendor analytics
* Marketplace performance

---

# 10. Permissions

Vendor capabilities are granted by vendor role through Vendor Membership (ADR-032) and include:

* Manage Profile and Team
* Build the Catalog and Terms
* Manage Inventory and Availability
* Submit Quotations
* Manage Bookings and record payments
* View finances and customers
* Respond to Reviews (future)

Host capabilities include:

* Browse Vendors
* Send Booking Requests and place Holds
* Accept Quotations (committee permission)
* Leave Reviews

The enforceable strings are in the [Permission Catalog](../09-permission-catalog.md).

---

# 11. Reporting

Marketplace metrics include:

* Active Vendors
* Booking Requests
* Booking Conversion Rate
* Completion Rate
* Average Response Time
* Most Booked Categories
* Vendor Utilization

---

# 12. Success Metrics

The Marketplace succeeds when:

* Hosts quickly find trusted Vendors.
* Vendors receive qualified business opportunities.
* Booking completion rates remain high.
* Verified reviews build marketplace trust.

---

# 13. Future Enhancements

Potential capabilities:

* Instant booking (vendor opt-in)
* AI vendor recommendations
* AI-drafted catalogs from photographed price lists (vendor publishes)
* Multi-vendor bundles across businesses
* Route planning
* Contract generation
* Escrow payments
* Dispute resolution
* Multi-city operations

---

# Strategic Decision — Marketplace as a Vendor Operating System

Pamora's Marketplace is not a "directory." It is not just a place to search for a vendor.

It is a **Vendor Operating System**.

A Vendor should be able to run their business through Pamora. This is what keeps vendors on the platform even when they have no booking today.

---

# Architecture Note — Vendor, Service, and Booking (ADR-005)

`Vendor ≠ Service ≠ Booking`

These must remain three fully distinct concepts.

```text
Vendor
│
├── Services
│
├── Rental Inventory
│
├── Availability
│
└── Quotations
        │
        ▼
    Booking
```

Do not put all information onto `vendors` or `bookings`.

For example:

* One Vendor can offer DJ, MC, and Sound System services at the same time.
* A Vendor can have fixed-price services and rental inventory simultaneously.
* A Booking should reference the specific Service or Rental Item, not the Vendor alone.

This allows for:

* Multi-service vendors.
* Rental businesses.
* Package deals (future).
* Smart search.
* Dynamic pricing.
* Inventory management.

This is the foundation that makes the Marketplace a Vendor Operating System rather than a business directory. See [ADR-005](../../06-decisions/ADR-005-marketplace-architecture.md).

ADR-029 to ADR-033 build on it: the catalog and price builder, the request–quotation–hold–booking flow, resource-level availability, vendor teams, and the Pamora Business app.

---

# Related Documents

* Occasion PRD
* Finance PRD
* Communication PRD
* Business Rules
* Domain Model
