# Pamora Brand Guidelines

**Version:** 1.0.0

**Status:** Mandatory

**Stability:** Controlled

---

# Purpose

This document defines the visual identity, communication style, and branding standards for Pamora.

Every public-facing asset should follow these guidelines to maintain a consistent and recognizable brand.

---

# Brand Vision

Pamora helps people organize life's important occasions with confidence, simplicity, and collaboration.

The brand should communicate:

* Trust
* Simplicity
* Reliability
* Celebration
* Organization
* Professionalism

---

# Brand Personality

Pamora is:

* Helpful
* Calm
* Modern
* Reliable
* Friendly
* Organized
* Human

Pamora is not:

* Loud
* Overly playful
* Aggressive
* Confusing
* Overly technical

---

# Brand Voice

Communication should be:

* Clear
* Friendly
* Direct
* Encouraging
* Respectful

Avoid:

* Unnecessary jargon
* Blameful language
* Ambiguous instructions
* Excessive marketing language

---

# Logo

The logo should always remain:

* Clear
* Readable
* Properly spaced
* Consistent

Never:

* Stretch
* Distort
* Rotate
* Change proportions
* Add effects
* Place on unreadable backgrounds

---

# Logo Clear Space

Maintain a minimum clear space around the logo equal to the height of the "P" in the primary logo.

No other visual elements should enter this area.

---

# Logo Variants

The logo is the **wordmark** "Pamora", set in Outfit Regular, whose "o" is the **flower**: a teal eight-part gear holding eight gold (#F2C14E) dots. Letters and gear are Brand Primary (#0B5563).

Supported variants:

* **Full color (primary)** — teal wordmark, gold dots. The default on light backgrounds.
* **White (secondary)** — white wordmark, gold dots. For teal, dark, or photo backgrounds.
* **Monochrome** — the whole logo in Brand Primary, for single-color uses such as stamps and embossing.
* **Icon-only** — the flower alone, wherever the wordmark does not fit: app launcher icons, favicons, small avatars.

Use the appropriate version based on the background and available space. Because the wordmark already spells the name, never set "Pamora" as text beside it.

The designer's master files are kept in `resources/brand/source/`. Every logo file the products use (`resources/brand/`, `public/brand/`, the app's `brand_logo_path.dart`, launcher icons and favicons) is generated from them with the letters converted to outlines, so the logo never depends on the Outfit font being installed.

---

# Color Palette

Primary

* Brand Primary
* Brand Secondary

Supporting

* Success
* Warning
* Error
* Information

Neutral

* Surface
* Background
* Border
* Text Primary
* Text Secondary
* Disabled

All color values must originate from the shared design tokens.

---

# Typography

Primary Typeface

* Inter

Fallback

* System UI fonts

Typography hierarchy:

* Display
* H1
* H2
* H3
* Title
* Body
* Caption
* Label

Maintain consistent spacing and line height.

---

# Iconography

Use one icon family across all products.

Icons should:

* Be simple
* Be recognizable
* Match visual weight
* Support user understanding

Avoid mixing multiple icon styles.

---

# Illustrations

Illustrations should:

* Support understanding
* Feel modern
* Represent diverse users
* Avoid unnecessary complexity

Illustrations should never replace essential instructions.

---

# Photography

Images should reflect:

* Authentic moments
* Diversity
* Collaboration
* Celebration
* Real environments

Avoid generic or misleading imagery.

---

# Buttons

Primary actions should always use the primary button style.

Secondary actions should use the approved secondary styles.

Do not invent custom button styles.

---

# Forms

Forms should follow the Design System.

Maintain:

* Consistent spacing
* Labels
* Validation styles
* Input states

---

# Notifications

Use consistent visual language for:

* Success
* Error
* Warning
* Information

Messaging should be concise and actionable.

---

# Marketing Materials

All public materials should use:

* Approved colors
* Approved typography
* Approved logo usage
* Consistent imagery
* Brand voice

Consistency strengthens recognition.

---

# Documentation

Internal documentation should:

* Use brand typography where applicable.
* Maintain visual consistency.
* Use approved terminology.

---

# Naming Conventions

Product names, feature names, and terminology should remain consistent across:

* UI
* Documentation
* APIs
* Marketing
* Support

Terminology changes require documentation updates.

---

# Localization

Pamora speaks **Swahili first, English second** (ADR-039). Swahili is the default wherever a person's choice is unknown; English is one tap away through the language switch on every page.

Brand tone should remain consistent across supported languages: warm, respectful and plain in both. Funerals are never "celebrated" in either language.

Translations should prioritize clarity over literal wording, and always use the approved Swahili term from the Glossary for a business word.

* Money is written `TSh 150,000` in both languages.
* Dates follow the reader's language: *19 Novemba 2026* / *19 November 2026*.
* Times use the standard clock (`09:30`, East Africa Time) in both languages, never Swahili time.
* Layouts are checked in Swahili, which often runs 20–30% longer than English.
* The logo and the name "Pamora" are never translated.

---

# Definition of On-Brand

A deliverable is considered on-brand when it:

* Uses approved visual assets.
* Follows design tokens.
* Uses the correct terminology.
* Reflects Pamora's personality.
* Maintains visual consistency across platforms.

---

# Architecture Note — One Brand, Many Platforms (ADR-022)

The base rule of the Brand Foundation:

```text
Brand Identity
       │
       ▼
Design Tokens
       │
       ▼
Web
Mobile
Admin
Documentation
Marketing
Presentations
Emails
Social Media
```

Regardless of whether a user encounters Pamora through the Web App, the Flutter App, the Landing Page, an Email, a PDF, a Presentation, or Social Media, they should immediately recognize it as the same Pamora product. See [ADR-022](../06-decisions/ADR-022-one-brand-many-platforms.md).

---

# Related Documents

* Design System
* UI Principles
* UX Guidelines
* Accessibility Standards
* Marketing Assets
