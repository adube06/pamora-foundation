# Business Rules

**Version:** 1.0.0

**Status:** Approved

**Stability:** Frozen

---

# Purpose

This document defines the official business rules governing the Pamora platform.

Business Rules describe **how the platform must behave** regardless of implementation details.

These rules are technology-independent and must be respected across:

* Mobile Application
* Web Application
* APIs
* Admin Panel
* Background Jobs
* Integrations

When implementation conflicts with a Business Rule, the Business Rule takes precedence.

---

# Rule Format

Each rule has:

* Unique ID
* Domain
* Priority
* Description

Priority levels:

* Critical
* High
* Medium
* Low

---

# Identity Domain

### BR-001

**Priority:** Critical

A User Account must be unique.

Duplicate accounts using the same verified identifier are not permitted.

---

### BR-002

A User may participate in multiple Occasions simultaneously.

---

### BR-003

A User may own multiple Occasions.

---

### BR-004

Authentication is required for all private workspace operations.

---

# Occasion Domain

### BR-005

Every Occasion must have exactly one Host.

Ownership may be transferred but cannot be shared simultaneously in the initial release.

---

### BR-006

Every Occasion belongs to exactly one Occasion Type.

Examples:

* Wedding
* Funeral
* Birthday

---

### BR-007

Every Occasion must have one lifecycle status.

Example statuses:

* Draft
* Planning
* Active
* Completed
* Archived
* Cancelled

---

### BR-008

Completed Occasions become read-only except where explicitly permitted.

---

### BR-009

Archived Occasions cannot receive new activities.

---

# People Domain

### BR-010

An OccasionMember belongs to an Occasion.

Membership has no meaning outside an Occasion (see [ADR-002](../06-decisions/ADR-002-unified-occasion-member-model.md)).

---

### BR-011

An OccasionMember may hold multiple responsibilities within the same Occasion.

Example:

A person may be both Treasurer and Committee Member.

---

### BR-012

Invitation links may expire.

---

### BR-013

A Guest may respond to an invitation only once unless the Host reopens RSVP.

---

# Planning Domain

### BR-014

Every Task belongs to one Occasion.

---

### BR-015

A Task may have zero or one assignee.

Future releases may support multiple assignees.

---

### BR-016

Completed Tasks cannot be modified except by authorized users.

---

### BR-017

Milestones are achieved automatically when all required conditions are satisfied.

---

# Finance Domain

### BR-018

Every Contribution belongs to exactly one Occasion.

---

### BR-019

A Pledge is not equivalent to a received Contribution.

---

### BR-020

Every Expense must belong to a Budget Category.

---

### BR-021

Expenses cannot exist without an Occasion.

---

### BR-022

Financial summaries must always be derived from source transactions.

Summary values should never become the primary source of truth.

---

# Marketplace Domain

### BR-023

Every Vendor owns exactly one Vendor Profile.

---

### BR-024

Bookings may only be requested from approved Vendors.

---

### BR-025

Bookings cannot overlap when the Vendor has marked the same resource as unavailable.

No hold, accepted booking or confirmed booking may exceed a Bookable Resource's capacity for its slot or date ([ADR-031](../06-decisions/ADR-031-availability-by-resource-slot-and-stock.md)).

---

### BR-026

Only completed Bookings may receive Reviews.

---

### BR-027

A Review may only be submitted by a verified customer of that Booking.

---

### BR-041

A catalog estimate is never binding. Only a submitted Quotation commits a Vendor to a price ([ADR-029](../06-decisions/ADR-029-vendor-catalog-and-price-builder.md)).

---

### BR-042

A submitted Quotation is immutable; a revision is a new version that supersedes it ([ADR-030](../06-decisions/ADR-030-requests-quotations-holds-and-bookings.md)).

---

### BR-043

A Booking keeps the lines and terms of the Quotation it was accepted from. Later catalog or terms changes never alter an existing Booking; only accepted Change Orders do ([ADR-030](../06-decisions/ADR-030-requests-quotations-holds-and-bookings.md)).

---

### BR-044

Accepting a Quotation on behalf of an Occasion requires `marketplace.confirm_booking` in that Occasion ([ADR-030](../06-decisions/ADR-030-requests-quotations-holds-and-bookings.md)).

---

### BR-045

Cancellation and postponement amounts are calculated from the Booking's terms snapshot, never from the Vendor's current terms ([ADR-030](../06-decisions/ADR-030-requests-quotations-holds-and-bookings.md)).

---

### BR-046

Every vendor-side action is authorized through a Vendor Member's permissions, never through vendor ownership alone ([ADR-032](../06-decisions/ADR-032-vendor-business-teams.md)).

---

### BR-047

A Booking Request may not select an item without one of the items it requires from the same Vendor. Quotations written by the Vendor are not checked ([ADR-029 §6](../06-decisions/ADR-029-vendor-catalog-and-price-builder.md)).

---

### BR-048

A Vendor's payment accounts are shown only to the host side of that Vendor's agreed Bookings ([ADR-029 §6](../06-decisions/ADR-029-vendor-catalog-and-price-builder.md)).

---

# Communication Domain

### BR-028

Announcements belong to an Occasion.

---

### BR-029

Notifications must reference an originating business event.

---

### BR-030

Deleted announcements remain available in audit history.

---

# Media Domain

### BR-031

Uploaded files belong to an owning entity.

No orphaned files are permitted.

---

### BR-032

Deleted media should follow the platform retention policy.

---

# Insights Domain

### BR-033

Readiness Score must always be calculated from live business data.

It must never be manually edited.

---

### BR-034

Reports should be reproducible from historical records.

---

# Cross-Domain Rules

### BR-035

Every business entity must have an owner.

---

### BR-036

Every significant action must create an Activity Log entry unless explicitly exempted.

---

### BR-037

Soft deletion should be preferred over permanent deletion for important business records.

---

### BR-038

Business identifiers must remain stable after creation.

---

### BR-039

Authorization decisions should depend on Occasion context rather than global roles whenever possible.

---

### BR-040

Business terminology must remain consistent across:

* User Interface
* APIs
* Documentation
* Database
* Source Code

---

# Rule Governance

Business Rules may only be changed when:

* Product requirements change.
* Business policy changes.
* Regulatory requirements change.

Implementation convenience is not a valid reason to modify a Business Rule.

---

# Related Documents

* Domain Model
* Product Scope
* PRD
* Engineering Playbook
* Architecture Decision Records
