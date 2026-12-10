# Pamora Design System

**Version:** 1.1.0

**Status:** Mandatory

**Stability:** Mixed — the tokens-before-components principle ([ADR-018](../06-decisions/ADR-018-tokens-before-components.md)) is Frozen; specific token values (exact colors, spacing scale, component list) are Controlled — they can change, but need design review since they ripple across every screen at once.

---

# Purpose

The Pamora Design System provides a unified visual and interaction language for all Pamora products.

It ensures consistency across:

* Web Application
* Mobile Application
* Admin Portal
* Marketing Website

The Design System is the single source of truth for UI components and visual standards.

---

# Design Principles

1. Clarity over decoration.
2. Consistency across platforms.
3. Accessibility by default.
4. Mobile-first thinking.
5. Responsive layouts.
6. Fast interactions.
7. Minimal cognitive load.
8. Progressive disclosure.

---

# Design Tokens

All visual values must originate from design tokens.

## Color Tokens

Use semantic colors instead of hard-coded values.

Examples:

* Primary
* Secondary
* Success
* Warning
* Error
* Info
* Surface
* Background
* Border
* Text Primary
* Text Secondary

Color values should be defined in a shared token source.

### Occasion Cover Colors

Each occasion type has a cover gradient, used on its workspace hero and its card in "My occasions" (web `--color-cover-*`, app `OccasionType.coverGradient`):

| Type | Start | End | Why |
|---|---|---|---|
| Wedding | `#0E6A73` | `#083F49` | Brand teal |
| Birthday | `#C9861A` | `#8A4B08` | Warm gold |
| Funeral | `#52636B` | `#263238` | Muted slate, so a memorial never reads as festive |

Text on a cover is white; the gold accent (`#F2C14E` with `#2A1C00` text) marks the single most important fact on it, the countdown. A funeral cover never uses the gold accent or celebratory motifs.

### Chart Colors

Charts compare money in with money out. The two series colors are validated for color-blind separation, lightness, chroma and contrast against each theme's surface:

| Series | Light | Dark |
|---|---|---|
| Money in | `#008C99` | `#22A0A8` |
| Money out | `#C47A00` | `#CF8F1D` |

Status colors (success, warning, error) are never used as series colors. Every chart has a legend and a text equivalent (a table or a written summary).

---

## Typography Tokens

Primary font:

* Inter (default)

Fallback:

* System UI fonts

Scale:

* Display
* Heading 1
* Heading 2
* Heading 3
* Title
* Body
* Caption
* Label

Typography should follow a consistent spacing rhythm.

---

## Spacing Tokens

Use an 8-point spacing system.

Base values:

```text
4
8
16
24
32
40
48
64
80
96
```

Avoid arbitrary spacing values.

---

## Radius Tokens

| Token | Value | Used for |
|---|---|---|
| Small | 8 | Chips, small buttons |
| Medium | 12 | Inputs, buttons, list rows |
| Large | 16 | Cards |
| Extra Large | 24 | Hero surfaces, dashboard tiles, the workspace sidebar |
| Pill | 999 | Badges, progress bars, the active sidebar item |

Maintain consistency across all components.

---

## Elevation

Use predefined elevation levels.

| Level | Shadow (light theme) | Used for |
|---|---|---|
| 0 | None | Flat surfaces, rows inside a card |
| 1 — Card | `0 4px 16px` primary at 6% | Resting cards and dashboard tiles |
| 2 — Raised | `0 10px 24px` primary at 12% | Hero surfaces |
| Modal | Platform default | Dialogs and side panels |

The dark theme uses no shadows; surfaces are separated by their border and background.

Avoid excessive shadows.

---

# Layout System

Responsive breakpoints:

* Mobile
* Tablet
* Desktop
* Large Desktop

Layouts should adapt gracefully without changing core functionality.

---

# Grid

Desktop:

* 12-column grid

Tablet:

* 8-column grid

Mobile:

* Single-column adaptive layout

---

# Component Library

Core components include:

* Button
* Icon Button
* Input
* Textarea
* Select
* Checkbox
* Radio
* Toggle
* Badge
* Avatar
* Card
* Table
* Tabs
* Modal
* Drawer
* Toast
* Alert
* Tooltip
* Breadcrumb
* Pagination
* Empty State
* Skeleton Loader

No custom component should duplicate an existing component's purpose.

---

# Buttons

Types:

* Primary
* Secondary
* Ghost
* Danger
* Link

States:

* Default
* Hover
* Focus
* Active
* Disabled
* Loading

---

# Forms

Every form should provide:

* Labels
* Helper text
* Validation messages
* Required indicators
* Accessible keyboard navigation

Avoid placeholder-only labels.

---

# Icons

Use a single icon library consistently: Material outlined icons in the app; on the web, Pamora's own line icon set (24 grid, 1.75 stroke, round caps), kept in one component.

Icons should communicate meaning, not decoration.

---

# Navigation

Navigation patterns:

* Top Navigation
* Sidebar
* Bottom Navigation (Mobile)
* Breadcrumbs
* Context Menus

Navigation should remain predictable across products.

### Occasion Workspace Navigation

* Desktop (1024 and wider): a sidebar on the left in the brand gradient, holding the current occasion with a way back to all occasions, the workspace sections with icons, and the signed-in user. The active section is a light pill joined to the content.
* Smaller screens: the top bar stays, and the sections are tabs with icons that scroll sideways.
* The app keeps its cover header and section tabs.

---

# Tables

Tables should support:

* Sorting
* Filtering
* Pagination
* Empty states
* Loading states

Large datasets should avoid rendering unnecessary rows.

---

# Feedback Components

Provide consistent feedback for:

* Success
* Warning
* Error
* Information
* Loading

Feedback should always explain what happened and what the user can do next.

---

# Motion

Animations should:

* Support understanding
* Be subtle
* Be performant

Avoid decorative motion.

Respect reduced-motion user preferences.

---

# Empty States

Every empty state should include:

* Explanation
* Primary action
* Optional secondary guidance

Avoid blank screens.

---

# Responsive Design

All interfaces must support:

* Small phones
* Large phones
* Tablets
* Desktop

Functionality must remain consistent across devices.

---

# Dark Mode

The design system must support:

* Light theme
* Dark theme

Themes should share the same component structure.

---

# Documentation

Every component must document:

* Purpose
* Variants
* States
* Accessibility
* Usage examples
* Do's and Don'ts

---

# Definition of a Design System Component

A component is complete when it includes:

* Design specification
* Interaction rules
* Accessibility guidance
* Responsive behavior
* Implementation reference
* Test scenarios

---

# Architecture Note — Tokens Before Components (ADR-018)

The base rule of the Design Foundation:

```text
Design Tokens
        │
        ▼
Component Library
        │
        ▼
Pages
        │
        ▼
Features
```

This means:

* No component invents its own color, spacing, or typography.
* React and Flutter both consume the same base tokens.
* Changing a token (e.g. Primary Color or Border Radius) updates the look of the entire system without touching every component.

See [ADR-018](../06-decisions/ADR-018-tokens-before-components.md).

---

# Related Documents

* Information Architecture
* UI Principles
* UX Guidelines
* Accessibility Standards
* Brand Guidelines
