# People Domain PRD

**Version:** 1.9.0

**Status:** Approved

**Stability:** Mixed (see [Stability Within a Domain PRD](../01-prd.md#stability-within-a-domain-prd))

---

# 1. Purpose

The People Domain manages every person participating in an Occasion.

It defines how users join an Occasion, what responsibilities they have, and what information they can access.

This domain is responsible for participation, not authentication.

Authentication belongs to the Identity Domain.

---

# 2. Business Goals

Enable organizers to:

* Invite participants.
* Assign responsibilities.
* Control permissions.
* Track attendance.
* Coordinate collaboration.

The objective is to make teamwork around an Occasion simple and transparent.

---

# 3. Core Concepts

The People Domain is built around **Occasion Membership**.

A User becomes a participant only after joining an Occasion.

Membership defines the user's permissions and responsibilities within that specific Occasion.

The same User may have different roles in different Occasions.

---

# 4. Core Entities

## OccasionMember

Represents a User participating in an Occasion.

Owns:

* Membership Status
* Permissions
* Responsibilities
* Invitation Status
* RSVP Status
* Attendance Status

---

## Invitation

Represents an invitation to join an Occasion's committee (ADR-044).

Carries the invitee's name, phone number (international form) and role, a single-use link, and who shared it and when.

States:

* Pending
* Accepted (awaiting approval)
* Approved
* Rejected
* Declined
* Expired
* Revoked

---

## Kamati Ndogo (Sub-committee)

A group within the committee that takes one part of the work, such as Chakula, Mapambo or Usafiri (ADR-045). It has a name, members from the committee, and an optional leader among them. A member may belong to several. Ready-made names are offered, and the committee may type its own.

Kamati ndogo replace the earlier fixed responsibility labels. Belonging to one, or leading it, grants no permissions.

---

# 5. Functional Requirements

## FR-001 — Invite Participant

The Host or authorized member shall invite a person to the Occasion's committee by name, phone number and role (ADR-044). Guest is not a committee role; guests are invited with cards (ADR-028).

Acceptance Criteria:

* Invitation created.
* Invitation shared by the inviter from their own WhatsApp, or its link copied (ADR-044 §2, ADR-041).
* Sharing recorded as "shared by hand", with who and when.
* Invitation can be resent or revoked.
* Audit entry generated.

---

## FR-001a — Copy a Committee

An organiser who may invite can copy the committee of another of their occasions instead of inviting people one by one. They see that committee as a checklist, with each person's name, phone number and role there. They choose who to invite and the role for each person here.

Acceptance Criteria:

* Only occasions the organiser belongs to can be copied from. Their committee, phone numbers included, is already visible to the organiser.
* These people cannot be chosen, and the reason is shown: the organiser themselves, anyone already on this committee or already invited (matched by account or phone), and anyone with no phone number on record.
* Host and Guest are not offered as roles.
* Each person chosen gets an ordinary invitation, exactly as under FR-001. It is shared on WhatsApp, accepted, then approved (FR-002, FR-002a). Copying grants nobody anything.
* Either everyone chosen is invited, or no one is. The organiser is told who could not be invited and why.
* Tasks, responsibilities and notes are not copied.

Importing a list the organiser already keeps is FR-001b.

---

## FR-001b — Import and Export a Committee List

An organiser who may invite can import a committee list they already keep: an Excel (.xlsx) or CSV file, or names and numbers pasted as lines. They see every person as Pamora understood them, in the same checklist as FR-001a, before anyone is invited.

Acceptance Criteria:

* Columns are found by their headings in Swahili or English (Jina/Name, Simu/Phone, Nafasi/Role). A list without headings is read as Name, Phone, Role.
* Role words are understood in either language. A row without a role is Member. A role Pamora does not understand, or Host or Guest, is left for the organiser to choose.
* These people cannot be chosen, and the reason is shown: anyone with no name, no phone, a number WhatsApp cannot open, the same number twice in the list, or already on this committee or already invited.
* Each person chosen gets an ordinary invitation, exactly as under FR-001. Either everyone chosen is invited, or no one is.
* At most 200 people per import.
* The committee can be downloaded as an Excel list with name, phone, role and status: joined, invited, or waiting for approval. The list imports back as it is. It holds everyone's phone number, so only members who may invite can download it.

## FR-001c — Invite from the Contributor List

An organiser who may invite can choose people from the occasion's contributor list (Finance PRD FR-003a) instead of typing their names and numbers again.

Acceptance Criteria:

* The list shows contributors not on the committee, in the same checklist as FR-001b, with Select all. Nobody is chosen at first: contributing does not make anyone a committee member.
* Contributors without a usable phone, or already invited, cannot be chosen, and the reason is shown.
* Each person chosen gets an ordinary invitation with the role the organiser picks (Member by default), exactly as under FR-001. Either everyone chosen is invited, or no one is.
* When they join, the contributor record is linked to them by phone, so their pledges stay with them and no one appears twice.
* People reads the contributor list through a Finance read service; Finance never adds anyone to the committee (ADR-006).

---

## FR-002 — Accept Invitation

The invited person may accept an invitation after logging in or registering. The link works once.

Acceptance Criteria:

* The invitation becomes **accepted, awaiting approval**, holding the account that accepted it. No membership exists yet, so nothing is granted (ADR-044 §3, §4).
* Activity recorded.

Once accounts have verified phone numbers (Stage 2), an account whose verified phone matches the invited phone joins directly with the invited role.

---

## FR-002a — Approve or Reject a Joining Member

An authorized member (`people.invite_member`) approves or rejects a member awaiting approval, seeing the account's name, phone and email beside the name and phone the invitation was sent to.

Acceptance Criteria:

* Approval grants exactly the invited role, and the member becomes Active.
* Rejection closes the invitation; no membership was ever made.
* Activity recorded.

---

## FR-003 — Decline Invitation

Users may decline invitations without affecting the Occasion.

---

## FR-004 — Organise Kamati Ndogo

Members holding `people.assign_responsibility` may create, rename and delete kamati ndogo, and choose their members and leader (ADR-045). Every committee member sees them.

Acceptance Criteria:

* Ready-made names, each usable once per Occasion, and typed names, unique within the Occasion.
* The leader is one of the kamati ndogo's members.
* A member who leaves or is removed drops out of every kamati ndogo; a kamati ndogo they led has no leader until one is chosen.
* Each change is recorded in the activity log.

---

## FR-005 — Remove Participant

Authorized users may remove members before the Occasion is completed.

Historical records remain intact.

---

## FR-005a — Leave the Committee

A member may leave the committee on their own, at any stage of the Occasion, including after it is completed.

Acceptance Criteria:

* The membership ends as it does when a member is removed (FR-005). Their unfinished tasks become unassigned.
* What they recorded or uploaded stays, with their name.
* The Host is notified, unless they turned that notification off. The activity log records that the member left.
* The Host cannot leave. They must transfer ownership first (FR-006).
* Coming back requires a new invitation and approval (FR-001, FR-002a).

---

## FR-006 — Transfer Ownership

The Host may transfer ownership of the Occasion to another eligible member.

Ownership transfer must be recorded in the audit log.

---

# 6. Membership Lifecycle

```text
Invited
    │
    ▼
Accepted, awaiting approval   (on the Invitation, before any membership exists — ADR-044 §4;
    │                          skipped when a verified phone matches)
    ▼
Active
    │
    ▼
Completed
```

Alternative paths:

```text
Invited
    │
    ├── Declined
    ├── Expired
    └── Revoked

Accepted, awaiting approval
    │
    └── Rejected
```

---

# 7. Permissions

Permissions should be assigned through capabilities rather than hard-coded roles.

The examples below are illustrative umbrella categories, not enforceable permission strings. The actual, canonical permission catalog — the exact strings checked in code — lives in the [Permission Catalog](../09-permission-catalog.md) and is organized per-domain (`finance.edit_budget`, `finance.record_contribution`, etc.), not as broad umbrellas like "Manage Finance."

Illustrative categories:

* Manage Occasion
* Manage Planning
* Manage Finance
* Invite Members
* Manage Vendors
* Publish Announcements
* View Reports

**Committee roles.** Chairperson, Vice Chairperson, Treasurer, Secretary, Assistant Secretary, Coordinator, Member and Observer, in that order (ADR-045 §4). The two deputies hold fewer powers than the office they deputise for.

**Roles in plain words.** Each role is described in one sentence of what it may do, shown wherever a role is chosen or explained: the invite form, a role change, the committee page, and the invitation page. Each sentence must match the role's permissions. A test checks them against each other.

**Seeing the money.** Every member sees pledges and contributions (Product Philosophy Principle 6). Every member also sees the total spent and the money in hand (ADR-048 §5), and the target with what is still to raise (ADR-049 §7). The budget and the expenses themselves (`finance.view_budget`) are seen by the Host, Treasurer, Chairperson, Vice Chairperson and Secretary. Recording money and editing the budget stay with the Host and Treasurer.

Responsibilities describe **what someone does**.

Permissions describe **what someone may do**.

These concepts must remain separate.

---

# 8. RSVP

A member's RSVP is not asked of the committee: committee members are the organisers (ADR-044 §6). Guest attendance comes from cards and check-in (ADR-028).

Guests may respond with:

* Attending
* Not Attending
* Maybe

Optional fields:

* Number of attendees
* Message
* Dietary requirements (Future)

---

# 9. Domain Events

This domain emits events such as:

* InvitationCreated (formerly InvitationSent, ADR-044 §7)
* InvitationShared
* InvitationAccepted
* InvitationDeclined
* MemberApproved
* MemberRejected
* MemberJoined
* MemberRemoved
* SubcommitteeCreated, SubcommitteeUpdated, SubcommitteeDeleted (ADR-045; replace ResponsibilityAssigned)
* OwnershipTransferred

---

# 10. Security

Only authorized members may:

* Invite participants.
* Assign permissions.
* Remove participants.
* Transfer ownership.

Every permission change must be logged.

---

# 11. Reporting

Key metrics include:

* Total Participants
* Accepted Invitations
* Declined Invitations
* RSVP Rate
* Committee Size
* Participation Rate

---

# 12. Future Enhancements

Potential future capabilities:

* Teams within an Occasion
* Delegation of responsibilities
* Volunteer management
* Family relationships
* Contact groups
* Smart invitation suggestions

---

# Architecture Note — Unified Membership Model

Before implementation begins, one architectural correction should be made early.

Do not build tables like:

```text
hosts
guests
committee_members
```

This looks simple today, but after roughly 12 months it becomes a problem.

Instead, the foundation of the system should be:

```text
User
    │
    ▼
OccasionMember
    │
    ├── permissions
    ├── responsibilities
    ├── invitation_status
    ├── attendance_status
    └── metadata
```

Why? Because one person can be:

* Host on their own Wedding.
* Treasurer on a friend's wedding.
* Guest on a Birthday.
* Vendor on another Event.

So the User does not change. What changes is their membership within an Occasion.

This is the same architecture used by large-scale systems such as Slack, GitHub Organizations, and Notion Workspaces. See [ADR-002](../../06-decisions/ADR-002-unified-occasion-member-model.md).

---

# Related Documents

* Occasion PRD
* Business Rules
* User Journeys
* Communication PRD
* ADR-028 — Guest Cards and Entry Check-In
* ADR-044 — Committee Invitations by Phone and WhatsApp
* ADR-045 — Committee Structure: Kamati Ndogo and Deputy Roles
* Identity PRD
* ADR-028 — Guest Cards and Entry Check-In
* ADR-040 — Card Layout Elements (card designs)
