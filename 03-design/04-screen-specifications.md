# Screen Specifications

**Version:** 0.2.0

**Status:** Draft — In progress

**Stability:** Living

---

# Purpose

This document is intended to hold per-screen specifications (layout, states, empty/error states, interactions) for each screen listed in the Information Architecture navigation trees.

---

# Current State

Screens are specified as they are designed, referencing the relevant User Journey and PRD functional requirements. Specified so far: My Occasions and the Occasion Overview.

---

# My Occasions

Where a signed-in person starts (web `/occasions`, the app's Occasions list).

**Purpose:** see every occasion I belong to and open the one I need.

**Layout:** a grid of occasion cards (one column on phones, two on tablets, three on desktop), with a "Create occasion" card first. Each card shows:

* the type's cover gradient with its icon, the type and the stage;
* the title;
* the date and a countdown ("In 23 days", "Today", "3 days ago");
* my role.

**Order:** occasions still to come first, soonest first; then those with no date; then past, completed, archived and cancelled ones, most recent first.

**Empty state:** an explanation and the "Create occasion" action.

**Primary action:** Create occasion.

---

# Occasion Overview

The workspace dashboard (Insights PRD FR-007). Every member opens it; what they see follows their permissions.

**Purpose:** know at a glance how ready the occasion is, what needs attention and what to do next.

**Layout (desktop):** the workspace sidebar, then a main column and a side column.

Main column:

1. **Hero** — the type's cover gradient and motif; type and stage; title; date and venue; a large countdown; the primary action; "Edit details" (opens a side panel holding the edit form) and a "More" menu holding Mark as completed, Archive and Cancel, for those allowed.
2. **Key figures** — five tiles, each linking to its section: Readiness, Money (received against the target), Tasks (share done), Committee (invitations accepted, members active) and Vendors (settled of listed).
3. **Money in and out** — a bar chart of money received and money spent per week over the last 12 weeks, with a legend and a written total. Shown to every member.
4. **Recent money** — the last five payments and expenses. Only for people who may see the budget.

Side column:

1. **You** — my role, and the committee's faces with how many are active.
2. **Needs attention** — the recommendations, critical first, each with its reason.
3. **Next up** — the next five open tasks, overdue first, then by due date, each with who it is assigned to.
4. **Details** — stage and why, visibility, venue directions and the description.

**Phones:** one column: hero, key figures (two per row), needs attention, next up, money in and out, recent money, details.

**Primary action (ADR-019), by stage:**

| Stage | Primary action | When the person can't |
|---|---|---|
| Draft | Invite committee | Add task |
| Planning, Active (before the day) | Record payment | Add task |
| Active, the day has passed | Mark as completed | none |
| Completed, Archived, Cancelled | none | none |

When the person may do none of these, the hero shows no primary action.

**Occasion type:** a funeral uses the slate cover, no gold countdown and no celebratory motifs; the countdown reads as a plain date phrase.

**Empty states:** each tile says what to do first ("No tasks yet", "No target set"), and the chart says "No money recorded yet."

---

# Related Documents

* Information Architecture
* User Journeys
* PRD
* Design System
