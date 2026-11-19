# Pamora Release Plan

**Version:** 1.0.0

**Status:** Approved

**Stability:** Controlled

---

# Purpose

This document defines how Pamora evolves from MVP to a mature platform.

Each release delivers a complete and usable product increment.

Releases are organized around business value rather than technical components.

---

# Guiding Principles

* Ship small, complete increments.
* Maintain backward compatibility where practical.
* Avoid feature creep.
* Validate with real users before expanding scope.
* Every release must improve user value.

---

# Release 0.1 – Foundation

## Objective

Establish the engineering foundation.

### Deliverables

* Repository structure
* CI/CD pipeline
* Authentication
* Design system
* Database migrations
* Domain architecture
* Audit logging
* Event system
* Developer tooling

### Exit Criteria

* Development environment stable.
* Automated tests running.
* Coding standards enforced.

---

# Release 0.5 – Internal Alpha

## Objective

Validate the core Occasion workflow.

### Deliverables

* Occasion management
* Committee management
* Tasks
* Checklists
* Budget
* Contributions
* Expenses
* Basic dashboard

### Audience

Internal team only.

### Exit Criteria

* Internal users complete full planning flow.
* Critical defects resolved.

---

# Release 1.0 – Public MVP

## Objective

Launch the first production-ready version.

### Deliverables

* Occasion Workspace
* Invitations
* RSVP
* Planning
* Finance
* Documents
* Notifications
* Basic Insights
* Admin Portal

### Audience

Early adopters.

### Exit Criteria

* Production deployment complete.
* Monitoring enabled.
* Backup strategy validated.
* Security review passed.

---

# Release 1.1 – Marketplace

## Objective

Connect Hosts with Vendors.

### Launch Market

Dar es Salaam, with six categories: Venue, Catering, Decoration, MC, DJ & Sound, Rentals. Further categories are enabled as data (ADR-029).

### Deliverables

* Vendor profiles, locations and teams (ADR-032)
* Vendor catalog and price builder: services, packages, menus, rental items, price rules, offers and terms (ADR-029)
* Bookable resources and availability by slot and stock, including external bookings (ADR-031)
* Booking requests (direct and broadcast), itemised quotations, holds, committee acceptance, bookings, change orders and manual payment recording (ADR-030)
* Pamora Business vendor app and vendor web dashboard (ADR-033)
* Reviews

### Delivery Phases

Status (2026-10-25): phases 1–3 built. Pamora Business runs as the `business` Android flavor of the mobile app (home, requests and quote builder, calendar, bookings, money, customers, price-list quick edits, staff, terms); the web vendor area has matching Money and Customers pages. Still open for Release 1.1: push notifications (vendors get in-app and email alerts for now), the iOS Business target, and per-customer notes. The full price builder stays web-only by design. Price lists the way vendors print them (ADR-029 §6) are built: hall × day price tables, free dishes, "booked only with" rules, payment accounts shown on agreed bookings, corkage units and a Drinks & Bar category; hosts see the price for their date, hall + food, offers, menu comparisons, and can sort by price, set a budget and filter by bringing their own caterer or decorator.

1. **Catalog** — vendor registration and teams, locations, resources, catalog and price builder, terms, category templates, vendor web dashboard, public vendor page.
2. **Booking flow** — host discovery and estimates, booking requests, quotations, holds, acceptance, bookings, payment schedules, change orders, cancellation calculation, cross-domain events (Finance, Planning, Communication).
3. **Pamora Business** — the vendor mobile app: home, requests, calendar, bookings, customers, money, inventory, team, reputation.
4. **Hardening** — reputation signals, vendor verification levels, analytics, load testing of availability under concurrent holds.

### Success Indicators

* First successful vendor booking.
* Vendor onboarding process validated.
* Vendors in every launch category active in Dar es Salaam.
* Median vendor response time to a booking request under 24 hours.

---

# Release 1.2 – Payments & Integrations

## Objective

Reduce manual financial processes.

### Deliverables

* Mobile Money integration
* Email improvements
* Calendar synchronization
* File storage enhancements

### Success Indicators

* Automated payment confirmation.
* Reduced manual data entry.

---

# Release 2.0 – Intelligent Platform

## Objective

Transform Pamora into an intelligent planning platform.

### Deliverables

* AI Assistant
* AI planning suggestions
* Smart budgeting
* Predictive readiness
* Natural language search
* Advanced analytics

### Success Indicators

* AI recommendations actively used.
* Improved planning completion rates.

---

# Release 3.0 – Organization Platform

## Objective

Expand beyond individual Occasions.

### Deliverables

* Organization Workspace
* Multi-team management
* Shared templates
* Organization reporting
* Enterprise administration

---

# Release 4.0 – Platform Ecosystem

## Objective

Open Pamora to partners and developers.

### Deliverables

* Public APIs
* Webhooks
* Developer portal
* Marketplace extensions
* Third-party integrations

---

# Cross-Release Activities

Every release includes:

* Security review
* Performance testing
* Accessibility review
* Documentation updates
* Automated testing
* Backup verification
* Monitoring updates

---

# Quality Gates

A release cannot ship unless:

* Critical defects are resolved.
* Acceptance criteria are met.
* Regression tests pass.
* Documentation is updated.
* Database migrations are validated.
* Rollback plan is available.

---

# Success Metrics

Progress is measured using:

* User adoption
* Occasion completion rate
* User retention
* Vendor adoption
* Financial activity
* Performance metrics
* Support requests
* System availability

---

# Release Philosophy

Pamora will not follow a pattern of building many features before shipping a product.

Instead:

```text
Foundation
      │
      ▼
Internal Alpha
      │
      ▼
Public MVP
      │
      ▼
Marketplace
      │
      ▼
Payments
      │
      ▼
AI Platform
      │
      ▼
Organization Platform
```

Every stage must be:

* Deployable
* Testable
* Usable
* Measurable

No release will be "50% complete." See [ADR-010](../06-decisions/ADR-010-release-philosophy.md).

---

# Related Documents

* MVP Definition
* Product Roadmap
* Engineering Playbook
* Architecture Decision Records
* Success Metrics
