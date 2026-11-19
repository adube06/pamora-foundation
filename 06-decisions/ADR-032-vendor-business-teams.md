# ADR-032 — Vendor Business Teams

**Status:** Accepted

**Date:** 2026-10-25

**Domain(s):** Marketplace (with Identity)

---

# Context

A Vendor has exactly one owner (BR-023), and the Permission Catalog scopes every vendor-side permission to "Platform (Vendor owner)". Real vendors are run by more than one person: venues have a manager who answers requests, a cashier who records payments and receptionists who check the calendar; decorators and caterers have crews who need to know where to be but must not see prices. Marketplace PRD §13 lists "Vendor teams" as a future enhancement.

ADR-009 already anticipates this: a person's "Vendor Owner on Business D" role is a membership context, not an account type.

---

# Decision

## 1. Vendor Member is the vendor-side membership

A **Vendor Member** links one Identity `User` to one Vendor with a **vendor role**. It is the vendor equivalent of `OccasionMember` (ADR-002) and follows the same rules: no roles on `users` (ADR-009), default deny (ADR-015), and authorization always resolved through the membership record. The same person may be a Host in an Occasion and a Manager of a Vendor through one account.

## 2. Vendor roles grant vendor-scoped permissions

| Role | Purpose |
| --- | --- |
| **Owner** | Everything, including team, terms and deleting the vendor. Exactly one; changed only by transfer. |
| **Manager** | Catalog, availability, requests, quotations, bookings, customers; finances read-only. |
| **Cashier** | Record and view payments; view bookings and finances. |
| **Staff** | Sees only bookings assigned to them, without prices or customer contact beyond the event contact person. |

The vendor-side permissions in the Permission Catalog change scope from "Platform (Vendor owner)" to **Vendor** and are granted by role. New vendor-scoped permissions are added: `marketplace.manage_team`, `marketplace.manage_terms`, `marketplace.manage_bookings`, `marketplace.record_vendor_payment`, `marketplace.view_vendor_finances`, `marketplace.manage_customers`.

## 3. Ownership is unchanged

BR-023 still holds: a Vendor has one Vendor Profile and one Owner. The Owner is a Vendor Member with the Owner role, so existing vendors migrate with their owner as their first member.

---

# Consequences

* Vendors can delegate day-to-day work safely; crews get what they need for an event without seeing money.
* Marketplace authorization needs a vendor-context policy layer parallel to the occasion-context one; every vendor endpoint must check a Vendor Member permission, never `vendor.owner_id` alone.
* Invitations to join a vendor team reuse the Identity account flow; a staff member without a Pamora account must create one.
* Replaces Marketplace PRD Section 13 item "Vendor teams", which is now decided.

---

# Related Documents

* [ADR-002 — Unified Occasion Member Model](ADR-002-unified-occasion-member-model.md)
* [ADR-009 — Identity Separate from Membership](ADR-009-identity-separate-from-membership.md)
* [ADR-015 — Default Deny](ADR-015-default-deny.md)
* [ADR-033 — Pamora Business](ADR-033-pamora-business-vendor-app.md)
* [Permission Catalog](../02-product/09-permission-catalog.md)
