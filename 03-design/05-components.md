# Components

**Version:** 0.2.0

**Status:** Draft — In progress

**Stability:** Controlled

---

# Purpose

This document is intended to catalog the shared UI component library (buttons, cards, form fields, the Occasion Workspace shell, dashboards, empty states) used across the Flutter mobile app and the React web app.

---

# Current State

Components are documented as they are built. Each uses only Design System tokens.

| Component | Web | App | What it is |
|---|---|---|---|
| Workspace shell | `OccasionWorkspaceLayout` | `OccasionDetailScreen` | Sidebar (desktop) or icon tabs (smaller screens) around an occasion's sections |
| Occasion cover | `OccasionCover` | `OccasionCover` | The type's gradient, faded motif and rings, with content laid over it |
| Countdown | `Countdown` | `formatCountdown` | Days to or since the occasion's date |
| Stat tile | `StatTile` | `_StatTile` | A key figure with a progress ring, a caption and a link to its section |
| Progress ring | `ProgressRing` | `ProgressRing` | A 0–100 ring in a given color, value in the middle |
| Money chart | `MoneyChart` | `MoneyChart` | Weekly money in and out (Chart Colors), with legend, hover values and a text total |
| Icon | `Icon` | Material outlined | The single icon set |
| Side panel | `SidePanel` | Bottom sheet or full screen | A form opened over the page |

---

# Related Documents

* Design System
* Information Architecture
* Screen Specifications
