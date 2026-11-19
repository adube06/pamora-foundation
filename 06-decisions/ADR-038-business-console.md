# ADR-038 — The Business Console: Prices, Plans, Templates and Rules Set by Admins

**Status:** Accepted

**Date:** 2026-11-03

**Domain(s):** Platform administration (Integrations owns the settings store); every domain reads its settings through its own services; Insights reports

**Extends:** ADR-034 §9 (Platform settings)

---

# Context

Pamora's commercial and operational choices are written into code and documents: the card price is a server environment value (TZS 1,200), vendors' reply window (48 hours) and the longest hold (168 hours) are constants, message prices and allowances are numbers in ADR-037, and default message wording would ship in code. ADR-034 §9 already said such values should move to *Settings → Platform*; that page was never built.

The product owner's direction (2026-11-03): **the business must be run from the admin area, not from code** — prices, plans, templates and rules change with the market (a competitor lowers prices, a season starts, a promotion runs), and an admin must be able to make that decision, see its effect, and undo it, without a release.

The same direction must not let a setting break promises Pamora has made to guests and hosts (Constitution; revenue model: guests never pay, hosts are not the primary revenue source), or reprice something a customer already agreed to (BR-043).

---

# Decision

## 1. One Business Console for everything the business decides

The super-admin area gains a **Business Console** with these sections:

| Section | What admins set |
|---|---|
| **Pricing** | Card price (per card type, optionally per occasion type), message credit price and packs, free message allowances, and — once their ADRs decide them — vendor commission and subscription plans |
| **Offers** | Time-limited discounts and promotion codes, with who they apply to, start and end dates and usage limits |
| **Messaging** | Default message templates per message type, occasion type and language (ADR-037 §4); reminder caps and spacing; quiet hours; which channels are on |
| **Card designs** | The card template gallery: designs per occasion type, which are featured on the public website |
| **Booking rules** | Vendor reply window, longest hold, response deadlines and other marketplace timings now in constants |
| **Catalog data** | Vendor categories and need templates (already admin-managed; moved under the console) |
| **Features** | Switches for whole features per occasion type (e.g. WhatsApp delivery on, event reminders off for funerals) |

Domains never read the console directly; each reads its settings through its own application service, as ADR-034 §1 requires for integrations. A setting's code default applies until an admin changes it, so a fresh installation works without setup.

## 2. Every setting is typed, bounded and explained

A setting is declared in code once — its key, type (money, number, duration, switch, choice, template), unit, default, **allowed range** and a plain explanation of what it affects. The console renders the form from that declaration, so adding a setting needs no new admin screen, and it refuses values outside the range. Ranges are where the business's promises live (§5).

## 3. Changes are safe: reason, preview, schedule, undo

* **A reason is required** for every change, and the change is audit-logged with who, when, old value, new value and reason.
* **Impact preview** before saving a price or rule: e.g. *"New card price TZS 1,000 (was 1,200). Applies to occasions issuing their first card from now. Last 30 days: 1,840 cards issued → TZS 368,000 less at the same volume."*
* **Scheduled changes**: a change may start now or at a chosen date and time (a December promotion), and may end on a date, after which the previous value returns.
* **History and undo**: every setting shows its history; restoring an earlier value is a new change with its own reason.
* **Templates are versioned**: editing a message template creates a new version; messages already queued keep the version they were created with.

## 4. Nothing already agreed is repriced

Prices and rules are snapshotted where they are agreed, as today (ADR-028 §6, BR-043): an occasion keeps its card price from its first card; a credit pack keeps the price it was bought at; a booking request keeps its deadlines. A console change applies only to what is created after it takes effect. The preview (§3) says so in words.

## 5. Some promises cannot be switched off

These are fixed in code and in this ADR; the console shows them as locked, with the reason:

* **Guests never pay** for anything.
* **Guest protection floors**: quiet hours cover at least 21:00–07:00; no more than one automatic message a day per guest per occasion; at most 10 reminders per pledge; opt-outs are always honoured; funerals send no reminders unless the family turns them on.
* **Hosts can always run an occasion free**: creating an occasion, members, planning, budget and contribution records are never priced.
* **No setting moves money** — collecting payments stays with ADR-027 until a payments ADR.

Admins tune within these floors; changing a floor needs a new ADR.

## 6. The console shows the business, so decisions follow the trend

A **Business dashboard** (Insights, read-only — ADR-008) sits beside the settings:

* cards issued and paid, per week and per occasion type; average guests per occasion;
* messages sent, delivered and failed by channel; credits bought and used; cost per delivered message (from provider reports);
* occasions created, active and completed; vendors joining, bookings and booking value;
* **the effect of each change**: for any price change or offer, the same figures for the period before and after it, marked on the charts;
* offers: uses and revenue per promotion.

It reads live data (BR-033) and never changes anything.

## 7. Roles

* **Super admins** (ADR-034) change Pricing, Offers, Features, Booking rules and locked-adjacent Messaging rules.
* **Platform administrators** may edit message templates and card designs, and view the dashboard, but not prices or rules.
* Every change in either role is audit-logged (§3).

## 8. AI may advise, never decide

The AI workstream may later read the dashboard and *suggest* a change ("cards above 400 guests are often abandoned — consider a large-wedding price"). A suggestion is shown with its reasoning; only an admin applies it, through the same reason, preview and audit (§3). Nothing is applied automatically (ADR-023, ADR-025).

---

# Consequences

* Prices, plans, templates and timings change from the admin area, with a reason, a preview and an undo — no release needed.
* Constants and environment values for business choices (card price, reply window, hold limit) migrate to declared settings with their current values as defaults.
* ADR-037's numbers become console settings with ADR-037's values as defaults and its guest protections as floors.
* A settings registry, a scheduled-change runner and versioned templates are added; they are small but must be tested like business rules (ADR-014), since a wrong range or a failed schedule changes what customers pay.
* Future pricing decisions (vendor commission, subscriptions, organization plans) only need an ADR for *whether and how* they work; their amounts are then set in the console.

---

# Related Documents

* [ADR-008 — Analytics Read-Only](ADR-008-analytics-read-only.md)
* [ADR-014 — Test the Business](ADR-014-test-the-business.md)
* [ADR-023 — AI Assists, Architecture Leads](ADR-023-ai-assists-architecture-leads.md)
* [ADR-025 — AI Is a Team Member, Not the Architect](ADR-025-ai-team-member-not-architect.md)
* [ADR-027 — Manual Financial Recording During MVP](ADR-027-manual-financial-recording-during-mvp.md)
* [ADR-028 — Guest Cards and Entry Check-In](ADR-028-guest-cards-and-entry-check-in.md)
* [ADR-034 — Integration Settings Managed by Super Admins](ADR-034-integration-settings.md)
* [ADR-037 — Guest Messaging](ADR-037-guest-messaging-card-delivery.md)
* [Revenue Model](../01-business/06-revenue-model.md)
