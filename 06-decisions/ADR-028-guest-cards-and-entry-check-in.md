# ADR-028 — Guest Cards and Entry Check-In

**Status:** Accepted

**Date:** 2026-10-24

**Domain(s):** People (with Occasion, Communication)

**Amended by:** ADR-058 (§5: a card's own WhatsApp button sends the occasion's card message through the guided queue and records whether it went)

---

# Context

Product Scope §3 commits Pamora to "Digital invitations, Public invitation pages, QR codes, RSVP, Guest lists," and User Journey 4 requires that guests can access Occasion information *without the mobile application*. Neither had been implemented.

In the markets Pamora targets first (Tanzania, East Africa), the established practice — offered by local vendors such as Digikadi, Fika, Golden eCards and Linkadi — is a personal digital invitation card ("kadi") per guest, delivered to the guest's phone over WhatsApp or SMS, carrying a unique QR code that is scanned at the venue entrance. A card admits a fixed number of people (single, double, family). Hosts expect a live view of who has arrived.

This collides with the current People model. ADR-002 makes `OccasionMember` the single participant entity, and ADR-009 keeps each member tied to exactly one Identity `User` account. A wedding guest list is hundreds of names and phone numbers; requiring each guest to create a Pamora account (and to have an email address, as Invitations do) before they can receive a card would make the feature unusable for its primary audience.

---

# Decision

## 1. Guest Card is a People-domain entity, separate from OccasionMember

A **Guest Card** represents one invitation card issued to one invitee (a person or a household) for one Occasion. It is owned by the People domain alongside Invitation and RSVP.

* A Guest Card does **not** require a `User` account. It carries the invitee's display name and optional phone/email for delivery only.
* A Guest Card **may** be linked to an `OccasionMember` when the invitee is (or later becomes) a member, but the link is optional and never required for the card to work.
* `OccasionMember` remains the only entity that holds permissions or responsibilities (ADR-002 unchanged). A Guest Card grants nothing except entry and the ability to RSVP through its own link.

## 2. A card admits a fixed number of people

Each card has a **card type** (Single, Double, Family, VIP) and an **admit count**. Check-ins accumulate admitted people against that count; the server rejects any check-in that would exceed it. Partial arrival is allowed (a Double card may admit one person, then the second later).

## 3. The card is reached by an unguessable token

Every card has a long random token (its public link and QR payload) and a short human-readable code (for SMS delivery and manual entry at the gate). The QR code encodes only the card's link, which carries nothing but the token — never names, phone numbers or other personal data — so an ordinary phone camera opens the guest's card, and the gate scanner reads the token from it. Anyone holding the link can view that one card and submit its RSVP; nothing else about the Occasion is exposed. Revoking a card invalidates its token and code.

## 4. Only authorized members can check guests in

Check-in requires an authenticated `OccasionMember` holding `people.check_in_guests`. Issuing, editing, revoking and sending cards requires `people.manage_cards`. Both are added to the Permission Catalog. Every check-in records who performed it, when, how (QR, code or manual search) and how many people were admitted, so the entry log is auditable. Check-in requests carry a client-generated scan id so a retried request (poor venue connectivity) can never admit people twice.

## 5. Delivery stays within MVP scope

MVP excludes WhatsApp and SMS *integrations*. V1.0 delivers cards through the host's own device: the app opens WhatsApp or the SMS composer pre-addressed to the guest with their personal card link, or copies the link. Automated bulk sending through the WhatsApp Business API or an SMS gateway is deferred to the Integrations work in Release 1.2.

## 6. Every issued card is billed

Pamora charges per card, like the local vendors it competes with (TZS 1,000–2,500 per card). Every card issued on an Occasion is billable — including cards later revoked, since they were created and could be sent. Each Occasion snapshots its price per card when its first card is issued, so a later price change never reprices an occasion already in progress. All card features (custom designs, no Pamora mark) are available to every Occasion.

Because payment processing is out of MVP scope (ADR-027), payments for cards are recorded manually by a Platform Administrator, who sees per Occasion: cards issued, people those cards admit, price per card, amount due, amount paid and balance. Recording a payment is audit-logged. Card issuing is not blocked on payment in V1.0; collection is a business process, not a system gate.

## 7. Contribution tiers can issue cards automatically

A host may optionally define contribution tiers ("viwango vya mchango") for an Occasion — a minimum amount and the card it earns (e.g. TZS 50,000 → Single, 100,000 → Double, 300,000 → VIP for 4). When tiers exist:

* A contributor's tier is decided by the **total** of all their recorded Contributions to that Occasion, matched by phone number. Contributions recorded without a phone cannot be matched and never issue cards.
* When a Contribution brings a contributor to a tier, People issues them a card of that tier, or upgrades their existing card (matched by the same phone). Cards are never downgraded automatically, and a card the host has set higher by hand is left alone.
* Pledges never issue cards — only received Contributions do — but a pledge shows which tier it would reach once paid.
* People reacts to Finance's `ContributionReceived` event and reads contributor totals through a Finance application service; Finance never writes People data (Constitution Article V, ADR-006).

Tier-issued cards are billed like any other card (§6).

## 8. Card designs: Pamora templates or the host's own artwork

A card's look is either a Pamora template (per occasion type, with the host's headline, message and colour) or artwork the host uploads (for example from their designer). For uploaded artwork the host places the QR code and the guest's name on it. Pamora renders each guest's finished card as an image — artwork or template, plus that guest's name, QR code and card code — which the guest can download and share. The QR code is always generated by Pamora, so every card remains verifiable at the gate.

---

# Consequences

* Journey 4 and the Product Scope's invitation commitments become implementable without weakening ADR-002 or ADR-009: membership and identity rules are untouched, and guests never need accounts.
* Two attendance concepts now coexist: a member's RSVP (People PRD §8) and a card's RSVP. They are deliberately separate — a card RSVP is how a non-member answers; a member's RSVP stays on their membership. Insights should report both.
* The public card page is the first unauthenticated, token-addressed surface beyond invitation acceptance; it must be covered by the same rate limiting and the hardening checklist as the API.
* Card tokens are bearer credentials for entry. Losing a phone or forwarding a link transfers entry rights up to the admit count; the admit cap, the duplicate-scan log and revocation are the mitigations.
* Billing is per card and recorded manually until payments are integrated; the admin billing view is the source of truth for what each Occasion owes.
* Contribution tiers couple Finance and People only through Finance's event and a read-only Finance service; contributions without a phone number stay outside the card system.
* Uploaded card artwork is public by nature (it is printed on every guest's card) and is stored as such; it must never contain anything guest-specific.

---

# Related Documents

* [ADR-002 — Unified Occasion Member Model](ADR-002-unified-occasion-member-model.md)
* [ADR-009 — Identity Separate from Membership](ADR-009-identity-separate-from-membership.md)
* [ADR-027 — Manual Financial Recording During MVP](ADR-027-manual-financial-recording-during-mvp.md)
* [Domain Model — People](../04-engineering/04-domain-model.md)
* [Permission Catalog](../02-product/09-permission-catalog.md)
* [Product Scope §3 — Invitations](../02-product/00-product-scope.md)
* [User Journeys — Journey 4, Journey 5](../02-product/04-user-journeys.md)
