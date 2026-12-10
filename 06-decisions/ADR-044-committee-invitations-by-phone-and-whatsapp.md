# ADR-044 — Committee Invitations by Phone and WhatsApp

**Status:** Accepted

**Date:** 2026-12-09

**Domain(s):** People (owner: invitations and membership); Identity (accounts, later verified phone numbers); Communication (guided WhatsApp, ADR-041)

**Amends:** People PRD §4 (Invitation states), §5 FR-001 and FR-002, §6 (Membership Lifecycle), §9 (Domain Events)

**Amended by:** ADR-045 §4 (two deputy roles)

**Builds on:** ADR-002 (one membership model), ADR-009 (identity separate from membership), ADR-028 (guests are invited with cards), ADR-041 (guided WhatsApp from the committee's own phones)

---

# Context

A committee is how a Tanzanian occasion is organised: the chairperson, the treasurer, the secretary and the members do the work together. People PRD FR-001 requires that an invitation is **created, delivered and recorded**.

The walkthrough of the committee page (2026-12-09) found the following:

1. **Invitations are never delivered.** The host enters an email address and a role, and Pamora creates an invitation with a link. No email or message is sent, and the link is not shown anywhere. The invitation waits under *Pending invitations* until it expires after 7 days. In practice nobody can join a committee.
2. **Invitations use email, but committees use WhatsApp.** Committee members are reached by phone. Many have no email address they check.
3. **Accounts have no phone number yet.** Sign-up is by email, and accepting an invitation checks that the account's email matches the invited email. The Identity PRD already lists a phone number and phone + OTP sign-in, but neither is built.
4. **The page mixes committee work with guest attendance.** Every member sees a *Your RSVP* card ("Will you attend?"), and *Guest* is offered as a committee role. Guests are invited with cards and checked in by card (ADR-028), so this duplicates and confuses that path.

Inviting by phone raises a security question. A WhatsApp link is easily forwarded, and an invitation can carry a role with real powers, such as Treasurer. Without a phone number on accounts, Pamora cannot tell whether the person who opens the link is the person who was invited.

---

# Decision

## 1. Invite by name, phone number and role

To invite someone to the committee, a member holding `people.invite_member` gives:

* the person's **name**, as the committee knows them;
* their **phone number**, which is required and stored in international form (`0712 345 678` → `255712345678`, as in ADR-041 §9);
* their **role**: Chairperson, Treasurer, Secretary, Coordinator, Member or Observer. *(ADR-045 §4 adds Vice Chairperson and Assistant Secretary.)*

Email is not asked for. **Guest is not offered** as a committee role, because guests are invited with cards (ADR-028).

## 2. The inviter sends it from their own WhatsApp

After creating the invitation, the inviter taps **Send on WhatsApp**. Following ADR-041, WhatsApp opens on that person's chat with the message ready, for example:

> *Habari Juma, Amina amekualika kuwa Mweka Hazina wa kamati ya Harusi ya Amina & John kwenye Pamora. Fungua kiungo hiki kujiunga: …*

The message is in the inviter's language (ADR-039). The inviter sends it, returns to Pamora and confirms. The invitation is then marked **shared by hand**, with who shared it and when.

* **Copy link** is also offered, for sending another way (SMS from the inviter's phone, a call, a different chat).
* An invitation can be **sent again** from the pending list. **Revoke** ends it, and its link stops working.
* Pamora never sends WhatsApp automatically (ADR-041 §1).

## 3. Joining, in two stages

The person opens the link and sees the occasion, who invited them and the role. They log in or register (the existing flow returns them to the invitation), then **accept** or **decline**.

The link works **once**. After someone accepts it, nobody else can use it.

### Stage 1 (now): the inviter approves

Accepting does **not** grant the role yet. The person is **awaiting approval** (held on the invitation, not yet a member — §4):

* they hold **no permissions** and see only a waiting screen: the occasion's title and *"Waiting for {inviter} to confirm you"*;
* the committee page shows them to members holding `people.invite_member`, with the **account's name, phone (if the account has one) and email** beside the **name and phone the invitation was sent to**;
* **Approve** gives them exactly the invited role, and they become an active member;
* **Reject** ends the membership and the invitation. The committee can send a new invitation to the right person.

A forwarded link therefore never gives a stranger any access. The worst case is a request the committee rejects.

Invitations created by email before this decision keep their current rule: accepting with the matching email joins directly.

### Stage 2 (later): verified phone accounts

When Identity builds phone numbers verified by an SMS code (Identity PRD: *Phone + OTP*), an invitation accepted by an account whose **verified phone matches the invited phone** joins directly, without approval. Any other account still waits for approval as in Stage 1.

Stage 2 needs an SMS provider configured through Integration Settings (ADR-034), and is planned with the Identity work.

## 4. States

An **Invitation** is:

```text
Pending ──► Accepted ──► Approved
   │            └──────► Rejected
   ├──► Declined
   ├──► Expired   (7 days without a reply)
   └──► Revoked
```

**No OccasionMember exists while awaiting approval.** The person who accepted is held on the invitation (*accepted by*), and the OccasionMember is created only on approval. Every access check in Pamora treats a membership as access to the occasion, so holding the person outside membership guarantees they see nothing before approval (ADR-015, default deny). *(Amended 2026-12-09 during implementation; this replaces an "Awaiting approval" membership state, which would have needed every member check to exclude it.)*

## 5. Who may do what

| Action | Permission |
| --- | --- |
| Invite, share, resend, revoke | `people.invite_member` |
| Approve or reject a member awaiting approval | `people.invite_member` |
| Change an active member's role afterwards | `people.manage_permissions` (unchanged) |

Approving grants the role named on the invitation, never a different one. Every invitation, share, acceptance, approval and rejection is recorded in the activity log with who did it.

## 6. The committee page is for the committee

* The **Your RSVP** card is removed from the committee page. Committee members are the organisers, and their attendance is not asked.
* A member's RSVP (People PRD §8) stays in the model, as ADR-028 keeps it, for any future member guests. Guest attendance comes from cards and check-in (ADR-028).
* The page shows three groups: **Members**, **Awaiting approval**, and **Invitations sent** (with *shared by hand* or *not shared yet*).

## 7. Domain events

People adds **InvitationShared**, **MemberApproved** and **MemberRejected** to its events. *InvitationSent* (People PRD §9) is renamed **InvitationCreated**, because Pamora creates the invitation and a person shares it.

---

# Consequences

* Committees can be formed now, over the channel they already use, with no email, SMS or provider needed.
* Fixes the delivery gap: FR-001's "invitation delivered" becomes *shared by hand*, a claim by the inviter, kept apart from automatic delivery in the same way as ADR-041 §5.
* Joining has one extra step, the inviter's approval, until Stage 2. In return a forwarded link can never give a stranger Treasurer access.
* People gains name, phone, *shared by* and *accepted by* on invitations, two new invitation states and new events. Membership states are unchanged. Existing email invitations keep working.
* Removing *Your RSVP* and the Guest role from the committee page leaves one clear path for guests: cards (ADR-028).
* Stage 2 depends on the Identity phone work and an SMS provider. Until then, approval is the safeguard.
* Creating the first committee invitation moves a Draft occasion to Planning (Occasion PRD §6).

---

# Related Documents

* [People PRD](../02-product/prd/02-people.md) — §4, §5, §6, §9 amended
* [Identity PRD](../02-product/prd/09-identity.md) — Phone + OTP (Stage 2)
* [Permission Catalog](../02-product/09-permission-catalog.md) — `people.invite_member`, `people.manage_permissions`
* [ADR-002 — Unified Occasion Member Model](ADR-002-unified-occasion-member-model.md)
* [ADR-009 — Identity Separate from Membership](ADR-009-identity-separate-from-membership.md)
* [ADR-015 — Default Deny](ADR-015-default-deny.md)
* [ADR-028 — Guest Cards and Entry Check-In](ADR-028-guest-cards-and-entry-check-in.md)
* [ADR-034 — Integration Settings](ADR-034-integration-settings.md) — SMS provider (Stage 2)
* [ADR-039 — Swahili and English](ADR-039-swahili-and-english.md)
* [ADR-041 — Guided WhatsApp Delivery](ADR-041-guided-whatsapp-delivery.md)
