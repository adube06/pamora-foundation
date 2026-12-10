# ADR-045 — Committee Structure: Kamati Ndogo and Deputy Roles

**Status:** Accepted

**Date:** 2026-12-10

**Domain(s):** People (owner: committee, roles, kamati ndogo)

**Amends:** ADR-044 §1 (the list of committee roles); Domain Model §3 People (what the domain owns); People PRD §4 (Responsibility), §5 FR-004, §7, §9

**Builds on:** ADR-002 (one membership model), ADR-015 (default deny), ADR-039 (Swahili and English), ADR-044 (committee invitations)

---

# Context

A Tanzanian committee is organised in two ways at once. It has **office holders**, such as the Mwenyekiti, Makamu Mwenyekiti, Mweka Hazina, Katibu and Katibu Msaidizi. It also splits the work into **kamati ndogo** (sub-committees) such as food, decoration, transport and reception. Each kamati ndogo has its own members and usually its own leader.

The walkthrough of the committee page (2026-12-10) found that Pamora models neither well:

1. **Responsibilities repeat roles.** The fixed responsibility labels include Chairperson, Treasurer and Secretary, which are already roles. A member can be "Member" by role and "Treasurer" by responsibility, which reads as a contradiction.
2. **Responsibilities are fixed.** There are seven labels, set in code. A committee cannot add "Vinywaji" or "Kamati ya Send-off".
3. **Responsibilities belong to one person.** A label sits on a member, so a kamati ndogo with five members and a leader cannot be shown as one group.
4. **There are no deputies.** ADR-044 §1 lists Chairperson, Treasurer, Secretary, Coordinator, Member and Observer. Committees commonly elect a Makamu Mwenyekiti and a Katibu Msaidizi, who end up as "Member" or "Coordinator".

---

# Decision

## 1. Kamati ndogo replace responsibilities

Each Occasion has its own **kamati ndogo** (sub-committees). A kamati ndogo has:

* a **name**: either one of the ready-made names below, shown in the reader's language, or a name the committee types;
* an optional **leader**, who must be one of its members;
* its **members**, who are members of the Occasion's committee. A member may belong to several kamati ndogo.

Ready-made names, added with one tap:

| Swahili | English |
| --- | --- |
| Chakula | Food |
| Vinywaji | Drinks |
| Mapambo | Decoration |
| Usafiri | Transport |
| Mapokezi na Uhudumu | Reception and ushering |
| Ukumbi na Mpangilio | Venue and set-up |
| Burudani | Entertainment |
| Michango | Fundraising |
| Ulinzi | Security |
| Picha na Video | Photos and video |

Each ready-made name can be used once per Occasion. Typed names have no such limit, but two kamati ndogo of one Occasion cannot share a name.

The fixed **Responsibility** labels are removed. Existing labels are converted once:

* Catering Lead → leader of Chakula
* Decoration Lead → leader of Mapambo
* Transport Coordinator → leader of Usafiri
* Logistics Lead → leader of Ukumbi na Mpangilio
* Chairperson, Treasurer and Secretary → dropped, since the member's role already says it.

## 2. Kamati ndogo grant no powers

Belonging to a kamati ndogo, or leading one, grants **no permissions**. What a member may do comes from their role alone. This keeps the People PRD rule that responsibility and permission stay separate.

## 3. Who may do what

| Action | Permission |
| --- | --- |
| See the kamati ndogo and who is in them | any committee member |
| Create, rename or delete a kamati ndogo; choose its members and leader | `people.assign_responsibility` |

`people.assign_responsibility` keeps its catalog string. It now covers kamati ndogo, which are how responsibilities are assigned. The Permission Catalog does not change.

A member who leaves or is removed drops out of every kamati ndogo. If they led one, it has no leader until one is chosen. Coming back on a new invitation does not restore their kamati ndogo.

## 4. Two deputy roles

ADR-044 §1's list of committee roles becomes, in this order:

**Chairperson (Mwenyekiti), Vice Chairperson (Makamu Mwenyekiti), Treasurer (Mweka Hazina), Secretary (Katibu), Assistant Secretary (Katibu Msaidizi), Coordinator (Mratibu), Member (Mjumbe), Observer (Mtazamaji).**

Deputies hold **fewer powers** than the office they deputise for. Promoting a deputy is a role change by the Host.

**Vice Chairperson** runs the work but does not change the Occasion, the committee or bookings:

* `people.manage_cards`, `people.check_in_guests`
* `planning.create_task`, `planning.edit_task`, `planning.assign_task`, `planning.complete_task`, `planning.reopen_task`, `planning.manage_checklist`, `planning.manage_milestone`, `planning.manage_timeline`
* `finance.view_budget`
* `communication.publish_announcement`, `communication.schedule_reminder`
* `media.upload`, `media.edit_metadata`
* `marketplace.request_quotation`, `marketplace.leave_review`

Not granted, kept with the Chairperson and Host: `occasion.edit`, `occasion.manage_settings`, `people.invite_member`, `people.assign_responsibility`, `marketplace.confirm_booking`, and recording money.

**Assistant Secretary** helps with the Secretary's daily work:

* `people.manage_cards`, `people.check_in_guests`
* `planning.create_task`, `planning.edit_task`, `planning.manage_checklist`
* `communication.schedule_reminder`
* `media.upload`, `media.edit_metadata`

Not granted, kept with the Secretary: `finance.view_budget`, `planning.manage_milestone`, `planning.manage_timeline`.

Both roles have a plain description (People PRD §7), checked against their permissions by a test. Both can receive ownership of the Occasion, as the other organising roles can.

## 5. Domain events

People removes **ResponsibilityAssigned** and adds **SubcommitteeCreated**, **SubcommitteeUpdated** (renamed, members or leader changed) and **SubcommitteeDeleted**. Each is recorded in the activity log with who did it.

---

# Consequences

* Committees can be shown the way they are organised, with office holders and kamati ndogo, and can name their own kamati ndogo.
* The contradiction between a role and a responsibility label disappears.
* People gains the kamati ndogo record and its members, and loses the member's responsibilities field. The responsibilities API is replaced. No released app depends on it.
* Two roles are added. Every list of roles, the import of committee lists, the role guide and the invitation message follow the new order. Existing members keep their roles.
* Deferred: giving a planning task to a whole kamati ndogo (Planning), and copying kamati ndogo with a committee from a past occasion (People PRD FR-001a).

---

# Related Documents

* [People PRD](../02-product/prd/02-people.md) — §4, §5 FR-004, §7, §9 amended
* [Domain Model](../04-engineering/04-domain-model.md) — §3 People
* [Permission Catalog](../02-product/09-permission-catalog.md) — `people.assign_responsibility`
* [ADR-002 — Unified Occasion Member Model](ADR-002-unified-occasion-member-model.md)
* [ADR-015 — Default Deny](ADR-015-default-deny.md)
* [ADR-039 — Swahili and English](ADR-039-swahili-and-english.md)
* [ADR-044 — Committee Invitations by Phone and WhatsApp](ADR-044-committee-invitations-by-phone-and-whatsapp.md) — §1 amended
