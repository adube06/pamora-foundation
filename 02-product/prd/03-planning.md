# Planning Domain PRD

**Version:** 1.4.0

**Status:** Approved

**Stability:** Mixed (see [Stability Within a Domain PRD](../01-prd.md#stability-within-a-domain-prd))

---

# 1. Purpose

The Planning Domain coordinates all work required to successfully complete an Occasion.

It transforms a high-level idea into an executable plan by organizing tasks, milestones, timelines, and responsibilities.

This domain is responsible for execution management.

---

# 2. Business Goals

Enable every Occasion to be planned in a structured and collaborative way.

The platform should answer:

* What needs to be done?
* Who is responsible?
* When is it due?
* What is blocking progress?
* How close are we to readiness?

---

# 3. Scope

The Planning Domain owns:

* Tasks
* Checklists
* Milestones
* Timeline
* Dependencies
* Calendar Events
* Planning Templates (Future)

It does **not** own:

* Participants (People)
* Budgets (Finance)
* Vendor Services (Marketplace)
* Notifications (Communication)

---

# 4. Core Entities

## Task

Represents a unit of work.

Attributes:

* Title
* Description
* Status
* Priority
* Due Date
* Assignee
* Labels
* Attachments
* Completion Date

---

## Checklist

A collection of related Tasks.

Examples:

* Catering
* Decorations
* Transportation
* Invitations
* Ceremony
* Reception

---

## Milestone

Represents a significant planning objective.

Examples:

* Venue Confirmed
* Invitations Sent
* Budget Approved
* Vendors Confirmed
* Ceremony Ready

Milestones summarize progress rather than replacing Tasks. They are the occasion type's **progress steps**, worked out from data (committee formed, venue chosen, everything chosen, target reached, cards sent, the day), not kept by hand. Milestones made by hand before ADR-050 stay visible, read-only.

---

## Vendor Need (What we need, *Mahitaji*)

Something the occasion must get: **from a vendor** (with a vendor category, and optionally its own name, such as "Tent" in Rentals) or an **own item** (a name only, such as "Burial permit"). It carries an estimate (an amount, or quantity × unit price), the person responsible, a settle-by date and notes. Its status is Needed, Asking, Quote received, Chosen (booked, included in a package, or arranged outside Pamora) or Not needed; once chosen it shows what has been paid against it. See [ADR-035](../../06-decisions/ADR-035-occasion-vendor-needs.md) and [ADR-050](../../06-decisions/ADR-050-planning-around-what-the-occasion-needs.md).

---

## Timeline Event

Represents a dated activity, with an optional place and person responsible. The timeline is shown as the **Ratiba**: key dates worked out from what is still needed, the programme of the day, and other dates (ADR-050 §7).

Examples:

* Committee Meeting
* Vendor Visit
* Dress Fitting
* Funeral Service
* Reception

---

# 5. Task Lifecycle

```text
Draft
  │
  ▼
Open
  │
  ▼
In Progress
  │
  ▼
Completed
```

Alternative transitions:

```text
Open
 │
 ├── Cancelled
 └── Deferred
```

Rules:

* Every state transition creates an activity entry.
* Completed Tasks become read-only unless reopened by an authorized user.

---

# 6. Functional Requirements

## FR-001 — Create Task

Priority: Critical

Authorized users shall create Tasks within an Occasion.

Acceptance Criteria:

* Task belongs to one Occasion.
* Creator recorded.
* Activity logged.

---

## FR-002 — Assign Task

A Task may be assigned to one Occasion Member.

Future releases may support multiple assignees.

---

## FR-003 — Update Task Status

Authorized members may update Task status.

Progress updates should appear immediately within the Occasion workspace.

---

## FR-004 — Create Checklist

Users may organize related Tasks into Checklists.

---

## FR-005 — Progress Steps

Planning shows the occasion type's progress steps, each worked out from data (ADR-050 §6).

Acceptance Criteria:

* Wedding and birthday: committee formed, venue chosen, everything chosen, target reached, cards sent, the day. Funeral: committee formed, tent and chairs chosen, food chosen, transport chosen, money in for the costs, the day.
* A step about an item the committee did not list is left out.
* Steps update by themselves; nobody ticks them.
* Milestones made by hand before ADR-050 stay visible, read-only.

---

## FR-006 — Ratiba

Planning activities may be scheduled on the Occasion timeline, each with a date and time, and optionally a place and a person responsible.

Acceptance Criteria:

* Key dates are worked out: the settle-by dates of items still needed, and the day.
* The programme of the day lists events on the occasion's date by time.
* Events on other days are listed under other dates, soonest first.
* An empty programme may start from a ready-made one for the occasion's type (wedding, funeral, birthday), at usual times; every item stays editable ([ADR-057 §1](../../06-decisions/ADR-057-the-ratiba-a-ready-made-programme-names-to-announce-and-the-vendors-sheet.md)).
* Members who manage the Ratiba change and remove items (ADR-057 §2).
* Names to announce sit beside the programme: role, name, how to say it and a note, in the committee's order; the same members edit them and the whole committee sees them (ADR-057 §3).
* The programme and the names are shared on WhatsApp and printed as one plain message (ADR-057 §5).

---

## FR-007 — Reopen Task

Authorized users may reopen completed Tasks.

All reopen actions must be logged.

---

## FR-008 — What We Need

Each Occasion keeps the list of what it needs at the top of Planning ([ADR-035](../../06-decisions/ADR-035-occasion-vendor-needs.md), [ADR-050](../../06-decisions/ADR-050-planning-around-what-the-occasion-needs.md)).

Acceptance Criteria:

* The first time Planning is opened, the committee chooses from its type's suggestions (the usual ones ticked) and may add its own; nothing is created until it confirms. Items can be added later.
* An item is from a vendor (a category, optionally its own name) or an own item (a name only); several items may share a category.
* An item carries an estimate (an amount, or quantity × unit price), a person responsible, a settle-by date and notes, all changeable by those who create tasks.
* A vendor item still needed shows the best Pamora vendors and leads to the search for its category. A booking settles the open items in its category, and a cancelled booking puts them back. A need covered by what a booked package includes is *included*; while the venue is open it is listed first ([ADR-036](../../06-decisions/ADR-036-venue-packages-and-house-categories.md)).
* Those who record expenses may record a vendor arranged outside Pamora, or an own item got, with its price, deposit and, for vendors, name and phone; and undo it if it falls through.
* Once chosen, an item shows what has been paid against it, and reads as Paid when that covers its price.
* Items have no tasks of their own: no "Arrange …" task, no deposit or balance task.
* An item's estimate fills itself from the vendors asked: the list price of a direct request's selection, then quotations (the highest when several), until the committee types its own; the vendor price then shows beside it with *Use vendor price*, and each item says where its figure comes from ([ADR-050 §5a](../../06-decisions/ADR-050-planning-around-what-the-occasion-needs.md)).
* Items priced or booked with one vendor show together under that vendor with their total; once an item is chosen, open requests that asked only for chosen things can be withdrawn from it (ADR-050 §5b).
* An item's estimate, then its agreed price, is planned cost in Finance; a budget is made if there is none (Finance PRD FR-001).
* The Overview shows how many items are chosen and lists items still needed in Next up; items past their settle-by date lower readiness.

---

# 7. Priorities

Supported priorities:

* Critical
* High
* Medium
* Low

Priority affects:

* Dashboard ordering
* Notifications
* Readiness calculations

---

# 8. Dependencies

Tasks may depend on other Tasks.

Example:

```text
Book Venue
      │
      ▼
Pay Deposit
      │
      ▼
Decorate Venue
```

A blocked Task should clearly indicate which dependency is preventing progress.

---

# 9. Templates

Planning Templates allow reusable planning structures. The first in use are the **suggestions of what an occasion needs**, per type: each names its kind, category, name, settle-by days and whether it is ticked by default (ADR-050 §2). Suggestions for tasks and checklists remain future work.

Examples:

* Wedding Template
* Funeral Template
* Birthday Template

Templates generate default Checklists, Milestones, and Tasks for new Occasions.

---

# 10. Domain Events

The Planning Domain emits events such as:

* TaskCreated
* TaskAssigned
* TaskStarted
* TaskCompleted
* TaskReopened
* ChecklistCreated
* MilestoneCompleted
* VendorNeedsChosen — the committee confirmed its list from the suggestions (ADR-050)
* VendorNeedCostChanged — an item's estimate, status or agreed price changed; Finance keeps its planned line in step (ADR-050 §5)
* VendorNeedArrangedOutside, VendorNeedReopened (ADR-035)

Other domains may subscribe to these events where appropriate.

---

# 11. Integrations

People Domain

* Assignees
* Responsibilities

Finance Domain

* Budget-related Tasks

Marketplace Domain

* Vendor-related Tasks

Communication Domain

* Reminders
* Notifications

Insights Domain

* Readiness calculations
* Progress dashboards

---

# 12. Security

Permissions include:

* Create Tasks
* Edit Tasks
* Assign Tasks
* Complete Tasks
* Manage Checklists
* Manage Milestones

Permission decisions are based on Occasion Membership.

---

# 13. Reporting

Metrics include:

* Total Tasks
* Completed Tasks
* Overdue Tasks
* Completion Rate
* Milestones Achieved
* Average Completion Time

---

# 14. Success Metrics

Planning succeeds when:

* Responsibilities are clear.
* Deadlines are met.
* Bottlenecks are visible.
* Readiness improves over time.

---

# 15. Future Enhancements

Potential additions:

* Recurring Tasks
* AI-generated Planning Plans
* Automatic Deadline Suggestions
* Calendar Synchronization
* Workload Balancing
* Smart Dependency Detection

---

# Architecture Note — Planning Hierarchy (ADR-003)

Most "event apps" treat an occasion as `date + invitation`. In reality:

> **Occasion = Hundreds of small coordinated decisions.**

This is why the Planning Domain is the execution engine of Pamora.

A Task alone is not enough. The Planning Domain must have this hierarchy:

```text
Occasion
    │
    ▼
Planning
    │
    ├── Milestones
    │
    ├── Checklists
    │
    ├── Tasks
    │
    └── Timeline
```

This has several advantages:

* Milestone shows the big step (e.g. Venue Confirmed).
* Checklist groups related work together (e.g. Decorations).
* Task is the actual unit of execution.
* Timeline shows when things happen.

This is the difference between a "to-do list" app and an Occasion Operating System. When someone opens the Occasion Workspace, they should see real progress on the event, not just an unstructured long list of tasks. See [ADR-003](../../06-decisions/ADR-003-planning-hierarchy.md).

---

# Related Documents

* Occasion PRD
* People PRD
* Finance PRD
* Business Rules
* User Journeys
* Insights PRD
