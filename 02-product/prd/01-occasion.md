# Occasion Domain PRD

**Version:** 1.2.0

**Status:** Approved

**Stability:** Mixed (see [Stability Within a Domain PRD](../01-prd.md#stability-within-a-domain-prd))

---

# 1. Purpose

The Occasion Domain is the core of the Pamora platform.

Every business capability exists to support an Occasion throughout its lifecycle.

An Occasion represents a real-world event that people organize together, such as a wedding, funeral, birthday, graduation, religious celebration, fundraiser, or corporate gathering.

Every workspace, participant, task, contribution, booking, announcement, and document ultimately belongs to one Occasion.

---

# 2. Business Goals

The Occasion Domain enables users to:

* Create an Occasion in minutes.
* Organize planning in one workspace.
* Coordinate participants.
* Track readiness.
* Preserve historical records.
* Reuse knowledge for future occasions.

Success is measured by successful completion of real-world occasions.

---

# 3. Scope

The Occasion Domain owns:

* Occasion
* Occasion Type
* Occasion Lifecycle
* Occasion Settings
* Occasion Visibility
* Occasion Templates (Future)
* Occasion Archive

It does **not** own:

* Tasks (Planning)
* Contributions (Finance)
* Vendor Bookings (Marketplace)
* Announcements (Communication)
* Photos (Media)

---

# 4. Core Entity

## Occasion

Represents one collaborative workspace.

### Required Attributes

* Unique Identifier
* Public Slug
* Title
* Occasion Type
* Description
* Primary Date
* Start Time (optional) and End Time (optional) — ADR-040 §3
* Timezone
* Venue — venue name, and in Tanzania a region, district and optional ward chosen from Pamora's list, a typed street and house or landmark, and an optional map point and map link (ADR-040 §4, ADR-043); replaces the free-text Location, whose existing values become the venue name. Optional when the occasion is created
* Card Language — Swahili (default) or English (ADR-039, ADR-040 §5)
* Visibility
* Status
* Host
* Created Date
* Updated Date

---

# 5. Occasion Types (MVP)

Supported:

* Wedding
* Funeral
* Birthday

Future:

* Graduation
* Baby Shower
* Kitchen Party
* Religious Event
* Community Fundraiser
* Corporate Event
* Conference

The platform must support adding new Occasion Types without changing core business logic.

---

# 6. Occasion Lifecycle

Every Occasion progresses through defined states.

```text
Draft
   ↓
Planning
   ↓
Active
   ↓
Completed
   ↓
Archived
```

Alternative transitions:

```text
Draft / Planning / Active
   ↓
Cancelled

Active
   ↓
Planning   (only when the date is moved into the future)
```

Rules:

* Only valid transitions are permitted.
* Every transition creates an Activity Log.
* State changes may trigger notifications.

## 6.1 How the stage changes

Hosts should not have to manage the stage. Pamora moves it forward when the work shows it, and leaves to the host only the decisions that only the host can make.

| Change | How | When |
| --- | --- | --- |
| Draft → Planning | **Automatic** | The first time any of these happens: a committee member is invited (ADR-044), a planning task or item is added, or anything is recorded in Finance (budget line, pledge, contribution or expense). |
| Planning → Active | **Automatic** | At the start of the occasion's primary date, in the occasion's timezone. A Draft occasion that reaches its date passes through Planning to Active, and both changes are recorded. An occasion with no date stays in Planning. |
| Active → Planning | **Automatic** | The host moves the primary date into the future after the occasion became Active (postponement). |
| Active → Completed | **Manual**, by the Host | The host taps **Mark as completed**. Pamora suggests it from 7 days after the date, but never completes an occasion by itself, because contributions and pledges often arrive after the event and a completed occasion is read-only (BR-008). |
| Completed → Archived | **Manual**, by the Host | Unchanged (FR-003). |
| Draft / Planning / Active → Cancelled | **Manual**, by the Host | Unchanged (FR-004). |

* The edit form **no longer offers a stage choice**. The overview shows the stage with its reason ("Planning since Juma was invited to the committee, 3 Dec") and only the actions the host may take now: **Mark as completed** and **Cancel occasion**, plus **Archive** once completed.
* An automatic change is recorded in the activity log as made **by Pamora**, with the action that caused it.
* An automatic change happens once. Removing the item that caused it (for example deleting the only planning task) does not move the occasion back to Draft.
* A cancelled, completed or archived occasion is never changed automatically.

---

# 7. Functional Requirements

## FR-001 — Create Occasion

Priority: Critical

The system shall allow an authenticated user to create a new Occasion.

Acceptance Criteria:

* Required fields validated.
* Occasion created successfully.
* Host assigned automatically.
* Default settings applied.
* Activity recorded.

---

## FR-002 — Edit Occasion

Priority: High

The Host or authorized member may update Occasion information while the Occasion is not Archived.

---

## FR-003 — Archive Occasion

Priority: High

Completed Occasions may be archived.

Archived Occasions become read-only except for explicitly permitted operations.

---

## FR-004 — Cancel Occasion

Priority: Medium

Hosts may cancel an Occasion before completion.

Cancellation preserves historical records.

---

## FR-005 — Duplicate Occasion (Future)

The system may allow a completed Occasion to be copied as the starting point for another Occasion.

---

# 8. Visibility

Supported visibility levels:

* Private
* Invitation Only
* Public

Visibility affects:

* Searchability
* Invitation access
* Public pages
* Contribution pages

---

# 9. Permissions

## Host

Can:

* Edit details
* Invite members
* Change settings
* Archive
* Cancel
* Transfer ownership

---

## Committee Member

May perform delegated actions based on assigned permissions.

---

## Guest

Can only access information explicitly shared with them.

---

## Vendor

Can only access booking-related information relevant to their services.

---

# 10. Domain Events

The Occasion Domain emits events including:

* OccasionCreated
* OccasionUpdated
* OccasionPublished
* OccasionArchived
* OccasionCancelled
* OccasionCompleted
* OccasionOwnershipTransferred

Other domains subscribe to these events when needed.

---

# 11. Integrations

Planning Domain

* Creates default planning structure.

Finance Domain

* Initializes budget workspace.

Marketplace Domain

* Links vendor bookings.

Communication Domain

* Enables invitation workflows.

Media Domain

* Creates media library.

Insights Domain

* Starts readiness tracking.

---

# 12. Security

Only authorized users may:

* Edit
* Archive
* Cancel
* Transfer ownership

Sensitive actions require audit logging.

---

# 13. Reporting

Key metrics include:

* Total Occasions
* Active Occasions
* Completed Occasions
* Cancelled Occasions
* Average Planning Duration
* Repeat Hosts

---

# 14. Success Metrics

The domain succeeds when:

* Occasion creation is fast.
* Planning begins immediately.
* Collaboration is straightforward.
* Completion rate increases.
* Users return for future occasions.

---

# 15. Future Enhancements

Potential future capabilities:

* Occasion Templates
* AI Planning Assistant
* Multi-day Occasions
* Recurring Occasions
* Linked Occasions
* Cross-organization Occasions
* Smart Recommendations
* AI-generated Checklists

---

# Architecture Note — Occasion as Workspace

After reviewing the full architecture, the Occasion should not be treated as a "record" only.

It should be treated as a **Workspace**.

For example, opening a single Wedding should not show "details" alone. It should open into a workspace containing:

```text
Amina & John Wedding
────────────────────────
Overview
Planning
Committee
Guests
Invitations
Finance
Marketplace
Timeline
Media
Announcements
Activity
Settings
```

So in Flutter and Laravel:

```text
Occasion = Workspace
Workspace = Container for all business domains
```

This is an architecture decision that makes Pamora feel like a Notion for occasions, a Slack for committees, and an Airbnb for vendors — all within one workspace. See [ADR-001](../../06-decisions/ADR-001-occasion-as-workspace.md).

---

# Related Documents

* Domain Model
* Business Rules
* User Journeys
* Information Architecture
* Planning PRD
* Finance PRD
* ADR-040 — Card Layout Elements (event time, venue and map link)
* ADR-043 — Venue Location by Tanzanian Address
* ADR-044 — Committee Invitations by Phone and WhatsApp (an invitation moves Draft to Planning)
