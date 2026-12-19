# Changelog

All notable changes to the Pamora Foundation documentation are recorded here.

---

## [1.0.0] — 2026-07-14

### Added

* Initial Pamora Foundation established.
* Overview: AI Master Context, Vision, Mission, Product Philosophy, Glossary, North Star.
* Business: Market Analysis, Customer Personas, Business Model, Value Proposition, Competition Analysis, Revenue Model, Go-To-Market Strategy.
* Product: PRD structure and domain PRDs (Occasion, People, Planning, Finance, Marketplace, Communication, Media, Insights, Identity, Integrations), MVP Definition, User Journeys, Business Rules, Release Plan / Roadmap.
* Design: Information Architecture.
* Engineering: Engineering Playbook, Domain Model, Coding Standards, API Standards, Database Standards, Testing Strategy, Security Standards, Deployment Standards.
* Decisions: ADR-001 through ADR-016.

---

## [1.1.0] — 2026-07-14

### Added

* Engineering: Observability Standards (structured logging, metrics, tracing, health endpoints, alerts, SLOs).
* Decisions: ADR-017 — Every Request Must Be Traceable.

### Changed

* `04-engineering/11-monitoring.md` upgraded from a Draft — Pending stub to the full Observability Standards document.

---

## [1.2.0] — 2026-07-14

### Added

* Engineering: Performance Standards (performance budgets, database/query/caching/queue guidelines, load testing, release gates).
* Design: Design System, UI Principles, UX Guidelines, Brand Guidelines (all mandatory).
* Decisions: ADR-018 (Tokens Before Components), ADR-019 (One Primary Action Per Screen), ADR-020 (Design for Completion), ADR-021 (Accessibility by Default).

### Changed

* `03-design/03-design-system.md` upgraded from a Draft — Pending stub to the full Design System document.
* `03-design/06-accessibility.md` upgraded from a Draft — Pending stub to the full Accessibility Standards document.

---

## [1.3.0] — 2026-07-14

### Added

* AI: Claude Context (`05-ai/01-claude-context.md`) — the primary project context document for AI assistants.
* AI: Pamora AI Prompt Library (`05-ai/02-ai-prompt-library.md`) — 20 standard prompts for recurring work categories.
* AI: Pamora Development Workflow (`05-ai/07-development-workflow.md`) — the mandatory 10-phase process from request to post-release.
* Decisions: ADR-023 (AI Assists, Architecture Leads), ADR-024 (Standardize AI Conversations), ADR-025 (AI Is a Team Member, Not the Architect), ADR-026 (Follow the Workflow, Not Shortcuts). Note: ADR-022 was not provided and is intentionally skipped in this sequence.

### Changed

* `05-ai/06-ai-rules.md` upgraded from the original 10-rule "AI Development Rules" extract to the full, authoritative 20-rule "Pamora AI Rules" document. All existing cross-references to this file remain valid.

### Removed

* `05-ai/01-claude-project-start.md`, `02-claude-feature.md`, `03-claude-review.md`, `04-claude-refactor.md` — placeholder stubs superseded by Claude Context and the AI Prompt Library.

---

## [1.3.1] — 2026-07-14

### Added

* Decisions: ADR-022 — One Brand, Many Platforms. Fills the gap noted in 1.3.0; brand identity now formally extends through Design Tokens to every surface Pamora appears on (web, mobile, admin, documentation, marketing, presentations, emails, social media).

### Changed

* `03-design/09-brand-guidelines.md` — added the Architecture Note cross-referencing ADR-022, matching the pattern already used in the other Design Foundation documents.

---

## [1.4.0] — 2026-07-15

### Added

* README: **Stability Model** section defining `Frozen` / `Living` / `Mixed` as a formal category alongside every document's Version and Status, distinguishing one-way-door decisions (require an ADR to change) from two-way-door decisions (expected to evolve directly from observed user behavior, no ADR required).
* Claude Context: new "Check Stability Before Deciding How to Change a Document" section instructing AI assistants to check a document's Stability tag before proposing how to change it.

### Changed

* Every document across `00-overview/`, `01-business/`, `02-product/` (including all 10 domain PRDs), `03-design/`, `04-engineering/`, and `05-ai/` now carries a `**Stability:**` tag.
  * `00-overview/`, `04-engineering/`, `05-ai/06-ai-rules.md`, `05-ai/07-development-workflow.md`, `05-ai/01-claude-context.md` → **Frozen** (vision/mission/philosophy, all engineering standards, AI governance).
  * `01-business/`, `02-product/02-mvp.md`, `03-feature-catalog.md`, `04-user-journeys.md`, `06-acceptance-criteria.md`, `07-edge-cases.md`, `08-roadmap.md`, `03-design/01-information-architecture.md`, `02-navigation.md`, `04-screen-specifications.md`, `05-components.md`, `05-ai/02-ai-prompt-library.md`, `05-chatgpt-product.md` → **Living** (business strategy, MVP/roadmap sequencing, UX flows and screens, prompt wording).
  * `02-product/00-product-scope.md`, `01-prd.md`, `05-business-rules.md`, all 10 domain PRDs, `03-design/03-design-system.md`, `06-accessibility.md`, `07-ui-principles.md`, `08-ux-guidelines.md`, `09-brand-guidelines.md` → **Frozen**, except `03-design-system.md` which is **Mixed** (token architecture principle Frozen, specific token values Living) and each domain PRD which is Frozen-with-an-inline-note (entities/events/ADRs Frozen; illustrative FR flows Living).
* `02-product/01-prd.md` — added a "Stability Within a Domain PRD" section explaining the split within each domain PRD, referenced from all 10 domain PRD files.

---

## [1.5.0] — 2026-07-15

### Changed

* **Stability Model upgraded from two categories to three: `Frozen` / `Controlled` / `Living`.** The binary model conflated two genuinely different kinds of decision under "Living" — things that evolve purely from observed user behavior (a screen flow) and things that are deliberate business/design calls that still shouldn't be edited casually (a revenue phase, a UI principle). `Controlled` closes that gap: changeable without an ADR, but requires a documentation update plus review, not a silent edit.
* README: Stability Model section rewritten with the three categories and their respective change processes (ADR + architectural review / documentation update + review / direct update).
* Claude Context: "Check Stability Before Deciding How to Change a Document" section rewritten for the three-way split.
* PRD index: "Stability Within a Domain PRD" section rewritten — each domain PRD is now `Mixed` across all three categories (Frozen entities/events, Controlled functional requirements, Living illustrative flows), not just Frozen/Living.
* Re-tagged documents:
  * `01-business/*` (7 files): Living → **Controlled** — business strategy requires deliberate leadership review to revise, not simple observation-driven updates.
  * `02-product/02-mvp.md`, `08-roadmap.md`: Living → **Controlled** — release scope and sequencing decisions need product/leadership review.
  * `02-product/prd/*` (all 10 domain PRDs): Frozen → **Mixed** — each PRD blends Frozen entities/events, Controlled functional requirements, and Living illustrative flows; a single Frozen tag overstated how much of each PRD is actually architecture.
  * `03-design/03-design-system.md`: Mixed (Frozen/Living) → **Mixed (Frozen/Controlled)** — specific token values need design review, not silent edits.
  * `03-design/05-components.md`: Living → **Controlled** — shared component states/variants need design review since changes ripple across both React and Flutter.
  * `03-design/06-accessibility.md`, `07-ui-principles.md`, `08-ux-guidelines.md`, `09-brand-guidelines.md`: Frozen → **Controlled** — durable design philosophy, but not literally domain/aggregate architecture; the specific ADR-backed principles within each (ADR-019, ADR-020, ADR-021, ADR-022) remain Frozen as recorded decisions regardless of the surrounding document's tag.
  * `04-engineering/11-monitoring.md`, `13-performance.md`: Frozen → **Controlled** — the underlying principles (traceability, measure-before-optimizing) stay Frozen via their ADRs, but specific SLOs/budgets are operational numbers meant to be recalibrated against real production evidence.
  * `05-ai/02-ai-prompt-library.md`: Living → **Controlled** — prompt wording changes don't need an ADR, but do need a quick review to avoid team-wide quality regressions.

---

## [1.6.0] — 2026-07-15

### Fixed — architectural audit findings #1 and #2 (blockers)

**#1 — MVP scope contradiction (Marketplace in V1.0 or not).** `02-mvp.md`'s "Included Domains" section listed Marketplace capabilities as part of the base MVP while its own "Recommendation" section deferred Marketplace to V1.1 — and the Roadmap and Customer Personas disagreed with each other about which was correct. Resolved: Marketplace is not part of V1.0.

* `02-product/02-mvp.md` — Marketplace subsection now states "Deferred to Release 1.1. Not part of V1.0" instead of listing included capabilities. Also removed "Vendor profiles" from the Web Application Included list and "Vendor approval" from the Admin Portal Included list (both had nothing to reference without Marketplace present), and reworded Target Users to state Vendor is not a V1.0 persona. The "Recommendation — Slice V1.0 Further" section is retitled "Release Slicing (Adopted)" since it is now the authoritative scope, not a suggestion sitting alongside a contradicting one.
* `01-business/02-customer-personas.md` — "Persona Priority (MVP)" no longer lists Vendor; it now states Vendor is deferred to Release 1.1, with a cross-reference to the Roadmap.
* `02-product/08-roadmap.md` — no change; it was already correct and is now the single source of truth this decision aligns to.

**#2 — Finance ledger contradiction.** `04-finance.md`'s own Budget entity description listed "Current Spending" and "Remaining Balance" as fields the Budget "contains" — directly violating ADR-004 (ledger-first architecture) three sections later in the same document.

* `02-product/prd/04-finance.md` — Budget's stored attributes are now: Budget ID, Occasion ID, Name, Currency, Planned Amount, Status, Created By, Created At. Categories are documented as a relationship (Budget Category is its own entity), not a field. Current Spending, Remaining Balance, Total Received, and Total Expense are explicitly called out as derived values that must never be stored, with a direct pointer to ADR-004.

### Fixed — architectural audit findings #3 and #8 (terminology)

**#3 — "Health Score" vs "Readiness Score."** The Glossary and Business Rules used "Health Score" as the canonical name for the platform's readiness metric; the Insights PRD — the domain that actually owns it — used "Readiness Score" throughout and never used "Health Score" at all. Resolved: **Readiness Score** is canonical, since it required the fewest changes (the owning domain's PRD didn't need to move).

* `00-overview/04-glossary.md` — "Health Score" entry renamed to "Readiness Score"; also now explicitly cross-references the Insights PRD and BR-033, and flags that the "Vendor confirmations" input isn't available until Marketplace ships in Release 1.1.
* `00-overview/00-ai-master-context.md`, `00-overview/03-product-philosophy.md`, `04-engineering/04-domain-model.md`, `02-product/05-business-rules.md` (BR-033), `06-decisions/ADR-008-analytics-read-only.md` — all "Health Score" references renamed to "Readiness Score."
* `02-product/prd/04-finance.md` — "Financial Health Score" corrected to "Financial Health" to match Insights PRD's actual (distinct) sub-metric name, avoiding confusion with the renamed Readiness Score.

**#8 — "Participant" vs "OccasionMember."** Business Rules BR-010 and BR-011 defined "Participant" as if it were the canonical entity name, while ADR-002, ADR-009, and the People PRD all use "OccasionMember." The Glossary defined neither term.

* `02-product/05-business-rules.md` — BR-010 and BR-011 now use "OccasionMember," with BR-010 cross-referencing ADR-002.
* `00-overview/04-glossary.md` — added the missing "OccasionMember" entry (the actual root cause of the ambiguity — the ubiquitous-language document never defined the single most important entity ADR-002 introduced), noting that "Participant" remains acceptable as informal plain-English usage elsewhere in the Foundation.

### Deferred to next round

Findings #4 (Integrations Domain classification), #7 (canonical permission list), #11 (Constitution), and #13 (V1.0 manual-reconciliation limitation) remain open and are intentionally not addressed in this pass.

---

## [2.0.0] — 2026-07-15 — Foundation v1.0 Released

Closes the remaining four audit findings and formally releases the Foundation. Status moves from "Under Active Development" to **Released**, and governance moves to **maintenance mode**.

### Added

* **Constitution** (`04-engineering/01-constitution.md`) — written for the first time, closing Finding #11. The supreme governing document: establishes the full precedence hierarchy (Article I), the Occasion as the permanent core aggregate (Article II), the permanent separation of Identity and Membership (Article III), ledger-first financial truth (Article IV), domain data ownership and the Integrations boundary (Article V), default-deny security (Article VI), the Stability Model as constitutional law (Article VII), AI assistants' binding to the Constitution (Article VIII), the amendment process (Article IX), and the definition of a Foundation in good standing (Article X).
* **ADR-027 — Manual Financial Recording During MVP** (`06-decisions/ADR-027-manual-financial-recording-during-mvp.md`) — closes Finding #13. States explicitly that V1.0 Contributions are self-reported and audit-logged, not payment-verified, and that trust rests on audit logs, the immutable ledger, and role permissions until Release 1.2 introduces Mobile Money integration. Cross-referenced from Finance PRD's FR-004.
* **Canonical Permission Catalog** (`02-product/09-permission-catalog.md`) — closes Finding #7. One `{domain}.{action}` string per capability across all 9 Core Business Domains plus Platform Administration, replacing the informal, inconsistent permission examples scattered across each domain PRD. Tagged Frozen — it is an authorization contract. Cross-referenced from People PRD Section 7.

### Changed

* **Integrations reclassified as a Supporting Technical Domain, not a Core Business Domain** — closes Finding #4. `04-engineering/04-domain-model.md` now explicitly separates the 9 Core Business Domains from Integrations, with a new Section 10 explaining the classification (it owns no business data or business rules, in DDD terms it is a supporting/generic subdomain) and why it doesn't appear in the Domain Relationships diagram. `02-product/01-prd.md` and `02-product/prd/10-integrations.md` cross-reference the same classification.
* README — "Repository Status" now reads **Released** instead of "Under Active Development." New "Foundation Governance Mode" section: no more speculative Foundation documents; changes only via new ADR or implementation-discovered issue; Frozen/Controlled documents follow their normal governance process; Living documents update freely from real usage.
* Claude Context — new "Foundation Is in Maintenance Mode" section instructing AI assistants not to add Foundation content speculatively going forward.

### Foundation status

All 15 findings from the architectural audit are now resolved or explicitly and durably documented (#13 via ADR-027). The Foundation has moved from well-structured documentation to an internally consistent, governed architecture repository: no known contradictions between Frozen documents, canonical terminology throughout, every foundational commitment traceable to an ADR. Primary effort moves to `pamora-app`.

---

## [2.1.0] — 2026-10-24

Implementation-discovered change: digital entry cards, already promised by Product Scope §3 and Journey 4, could not be built on the account-bound membership model.

### Added

* **ADR-028 — Guest Cards and Entry Check-In** (`06-decisions/ADR-028-guest-cards-and-entry-check-in.md`). Guest Card becomes a People-domain entity that needs no User account; cards admit a fixed number of people through an unguessable token/QR; check-in is restricted and audit-logged; delivery uses the host's own WhatsApp/SMS in V1.0; Free and Premium card plans, with Premium activated manually until payments arrive.
* Permission Catalog: `people.manage_cards`, `people.check_in_guests`.

### Changed

* Domain Model — People now lists Guest Card and Check-In.
* ADR-028 amended (same release, before any rollout): §6 Free/Premium plans replaced by per-card billing with a per-occasion price snapshot and manual payment recording; new §7 contribution tiers that issue and upgrade cards from received contributions; new §8 card designs from templates or uploaded artwork.


---

## [2.2.0] — 2026-10-25

Implementation-discovered change before Release 1.1: price lists from four Dar es Salaam venues (multi-hall, single-hall, day/night slots, per-person menus, packages that include items from other categories, conditional refunds) and from solo MCs, DJs, decorators and rental businesses could not be represented by a fixed/custom Service and a single-price Quotation.

### Added

* **ADR-029 — Vendor Catalog and Price Builder.** Vendors build their own catalog; every priced item uses the same parts (unit, base price or price on request, price rules, minimums, inclusions, choice groups, add-ons, offers); structured Vendor Terms; deterministic estimates; categories become data, launching with six.
* **ADR-030 — Requests, Quotations, Holds and Bookings.** Direct and broadcast Booking Requests with response deadlines; itemised, immutable Quotations that snapshot terms; time-limited Holds; committee acceptance; payment schedules; Change Orders; cancellation from the snapshot; outside-vendor checks; cross-domain events.
* **ADR-031 — Availability by Resource, Slot and Stock.** Locations and Bookable Resources (Space, Talent, Crew, Stock); vendor-defined slots; one locked occupancy check including external bookings.
* **ADR-032 — Vendor Business Teams.** Vendor Member with Owner, Manager, Cashier and Staff roles.
* **ADR-033 — Pamora Business.** A separate vendor app from the same Flutter codebase on the same Identity account, plus a vendor web dashboard.
* Business Rules BR-041 to BR-046.
* Permission Catalog: a Vendor scope, and `marketplace.register_vendor`, `marketplace.manage_terms`, `marketplace.manage_bookings`, `marketplace.record_vendor_payment`, `marketplace.view_vendor_finances`, `marketplace.manage_customers`, `marketplace.manage_team`.

### Changed

* Permission Catalog — vendor-side Marketplace permissions move from "Platform (Vendor owner)" to Vendor scope, granted by vendor role.
* BR-025 — defined against Bookable Resource capacity.
* Domain Model — Marketplace owns Vendor Member, Location, Bookable Resource, Vendor Terms, Booking Request, Hold, Change Order, Booking Payment and Vendor Customer.
* Marketplace PRD 1.1.0 — new entities, FR-009 to FR-017, events, permissions; "Dynamic pricing", "Package bundles" and "Vendor teams" removed from Future Enhancements as now decided.
* Release Plan — Release 1.1 launch market (Dar es Salaam, six categories), deliverables and four delivery phases.

---

## [2.3.0] — 2026-10-25

Release 1.1 phases 1 and 2 built. Clarifications found while building the booking flow.

### Changed

* ADR-030 — new §10 "Clarifications made while building it": accepting a quotation closes its request and turns the others down; a vendor who cancels refunds everything paid; deposit kept when there are no cancellation rules; zero-deposit bookings confirm at acceptance; refunds are not expenses; Coordinators may request quotations; single-price and itemised records stay apart.
* ADR-031 — a Rental Item's own quantity is its Stock resource; a service linked to several resources of one kind lets the host choose.
* Release Plan — Release 1.1 status line.

---

## [2.4.0] — 2026-10-25

Release 1.1 phase 3 built: the Pamora Business app.

### Changed

* Release Plan — Release 1.1 status line: phase 3 built; push notifications, the iOS Business target and customer notes are still open.

---

## [2.5.0] — 2026-10-25

Price lists the way vendors print them, and the way hosts compare them.

### Changed

* ADR-029 — new §6: complimentary dishes, "requires" rules, vendor payment accounts, outside-vendor fee units, price grids, and the date-aware price, hall + food total, offer badges, sort and filters hosts see in search.
* Marketplace PRD 1.2.0 — FR-009, FR-010 and FR-012 extended accordingly.
* Business Rules — BR-047 (requires rules) and BR-048 (who sees payment accounts).
* Domain Model — Vendor Payment Accounts.
* Release Plan — Release 1.1 status line records ADR-029 §6 as built.

---

## [2.6.0] — 2026-10-25

### Changed

* Marketplace PRD 1.2.1 — FR-001 describes how businesses find their way in (public business page, sign-up choice, approval notices) and where users land after login.

---

## [2.7.0] — 2026-10-25

Integration settings managed by super admins.

### Added

* ADR-034 — Integration Settings Managed by Super Admins (Accepted).

### Changed

* Security Standards — Secrets Management allows the encrypted Integration Settings store (ADR-034).
* ADR-016 — clarification that ADR-034 settings changes are not manual production changes.
* Permission Catalog — `admin.manage_integrations`, `admin.manage_platform_settings` and the super admin designation.
* Integrations PRD — FR-004 and FR-005 reference ADR-034.

---

## [2.8.0] — 2026-10-26

### Changed

* ADR-030 §10 — booking costs are planned and spent per vendor category; cancellation adjusts the plan; booking tasks complete and cancel with the booking.

### Added

* ADR-035 — Occasion Vendor Needs (Accepted).
* Planning PRD 1.1.0 — FR-008 Vendor Needs.
* Domain Model — Vendor Need in Planning.

---

## [2.9.0] — 2026-11-02

### Added

* ADR-036 — Venue Packages Decide the House Categories (Accepted).

### Changed

* ADR-029 §2, §4 — inclusions carry a vendor category; outside-vendor policy gains `partners_only`.
* ADR-030 §8 — an excluded vendor is refused rather than acknowledged; clashes with a venue's rules are acknowledged instead.
* ADR-035 §1, §6 — need status `included`; a booked venue's rules decide a need's suggestions.
* Marketplace PRD 1.3.0 — FR-009, FR-010, FR-012, FR-013, FR-017.
* Planning PRD 1.2.0 — FR-008 included needs and venue-first ordering.

---

## [2.10.0] — 2026-11-03

### Added

* ADR-037 — Guest Messaging: Card Delivery, Thank-Yous and Pledge Reminders (Accepted).
* ADR-038 — The Business Console (Accepted).
* Communication PRD 1.1.0 — FR-006 Guest Messaging.
* Integrations PRD 1.1.0 — FR-006 Business Console Settings.
* Permission Catalog — `admin.manage_templates`; `admin.manage_platform_settings` covers the Business Console.

### Changed

* ADR-028 §5–6 — cards are delivered by Pamora; a card's price includes its delivery.
* ADR-034 §9 — platform settings are realised as the Business Console.

---

## [2.11.0] — 2026-11-18

### Changed

* Brand Guidelines: the new Pamora logo — the Outfit wordmark with the flower (teal gear, eight gold dots) as its "o". Full color is primary, white is secondary, and the flower alone is the icon-only variant for launcher icons and favicons. The designer's master files live in `resources/brand/source/`, and all product logo files are generated from them with outlined letters.

---

## [2.12.0] — 2026-11-19

### Added

* ADR-039 — Swahili and English: Swahili First (Accepted). Pamora is offered in Swahili and English with Swahili as the default; messages reach each person in their own language; one approved Swahili glossary; a missing translation fails the build. The mobile apps are translated straight after the web app.
* Glossary 1.1.0 — Swahili Terms (proposed terms, pending native-speaker approval). Glossary is Frozen; this addition is made under ADR-039 §6.

### Changed

* Identity PRD 1.1.0 — Preferred Language is Swahili or English (Swahili by default); set at sign-up (FR-001), changeable any time and used for the person's emails and notifications (FR-005).
* Brand Guidelines — Localization: Swahili first; money, date and time formats; layouts checked in Swahili.

---

## [2.13.0] — 2026-12-02

### Added

* ADR-040 — Card Layout Elements (Accepted). Every card is built from placeable elements (guest name with an optional name line, QR, venue, date, time, dress code, location link, own text); eight card fonts; long names always fit; start time or start–end time; location link on the card, the card page and/or the delivery message; digital cards, print-ready PDFs or both. Amends ADR-028 §8.

### Changed

* Occasion PRD 1.1.0 — an Occasion gains an optional start and end time, a structured venue with an optional map link (replacing free-text Location) and a card language.
* People PRD — references ADR-028 and ADR-040 for guest cards and their designs.

---

## [2.14.0] — 2026-12-03

### Added

* ADR-041 — Guided WhatsApp Delivery from the Committee's Own Phones (Accepted). A send queue that the committee works through one tap per guest from their own WhatsApp, shareable among members; cards arrive as a picture through the link preview; "sent by hand" kept apart from "delivered"; no credits used; Pamora never automates WhatsApp. Amends ADR-037 §3, §5, §6, §7.

### Changed

* ADR-037 — header notes the amendment by ADR-041; launch defaults list guided WhatsApp (on, no credits) beside automatic WhatsApp (off until Meta approves Release B).

---

## [2.15.0] — 2026-12-03

### Added

* ADR-042 — Cards as Tanzanian Cards Are Made (Accepted). Per-guest details (QR, card type, card number, optional name) as separate movable elements; uploaded designs keep their own words; Pamora templates with inviting family, invitation line, honoured names, event parts, colours, contacts and closing; Swahili time on Swahili cards as the host's choice; guest lists imported from Excel/CSV with a preview. Contribution request cards deferred to their own ADR.

### Changed

* ADR-040 and ADR-039 note their amendment by ADR-042.

---

## [2.16.0] — 2026-12-03

### Changed

* ADR-042 amended (§7, §8). The guest's name is shown by default on a new uploaded design, with plain show/hide switches. A guest may get several cards at once; guests without a name become MGENI 1, MGENI 2… per phone number; the WhatsApp send queue carries all of a number's cards in one message.

---

## [2.17.0] — 2026-12-09

### Added

* ADR-043 — Venue Location by Tanzanian Address (Accepted). A venue is a name plus region, district and ward chosen from a Pamora-kept list, a typed street and house or landmark, and an optional map point taken with "Use my current location". A booked venue offers to fill the address. Choosing a point on a map is deferred until a map provider is chosen. Amends ADR-040 §4.
* ADR-044 — Committee Invitations by Phone and WhatsApp (Accepted). Invite by name, phone and role, shared from the inviter's own WhatsApp (ADR-041). Stage 1: whoever accepts waits for the inviter's approval. Stage 2: verified phone accounts join directly. The Guest role and "Your RSVP" are removed from the committee page. Amends People PRD §4, §5, §6, §9.

### Changed

* People PRD 1.1.0 — invitations by name, phone and role shared on WhatsApp; awaiting-approval state; FR-002a approve or reject; RSVP not asked of the committee; new events (ADR-044).
* ADR-040 — header notes the amendment by ADR-043.
* Occasion PRD 1.2.0 — venue follows ADR-043. §6.1: Draft → Planning and Planning → Active happen automatically; Completed, Archived and Cancelled stay manual; the manual stage choice is removed; Active returns to Planning when the date is postponed.

---

## [2.18.0] — 2026-12-09

### Changed

* ADR-044 §4 amended during implementation: a person who accepted an invitation by phone is held on the invitation until approved, and no OccasionMember exists before approval, instead of an "Awaiting approval" membership state. Every access check treats a membership as access, so this keeps them from seeing anything before approval (ADR-015). People PRD §5 and §6 updated to match.

---

## [2.19.0] — 2026-12-10

### Added

* ADR-045 — Committee Structure: Kamati Ndogo and Deputy Roles (Accepted). Kamati ndogo (sub-committees) with members and an optional leader replace the fixed responsibility labels, from ready-made or typed names, granting no permissions. Vice Chairperson and Assistant Secretary roles with fewer powers than the office they deputise for. Amends ADR-044 §1 and Domain Model §3.

### Changed

* People PRD 1.2.0 — §7: the Chairperson and Secretary see the budget and expenses.
* People PRD 1.3.0 — FR-001a: copy a committee from a past occasion.
* People PRD 1.4.0 — FR-001b: import a committee list from Excel or pasted lines, and download it.
* People PRD 1.5.0 — §7: every role described in plain words; FR-005a: a member may leave the committee at any stage.
* People PRD 1.6.0 — §4 and FR-004: kamati ndogo replace responsibilities; §7: the committee roles and who sees the budget; §9: kamati ndogo events (ADR-045).
* ADR-044 — header and §1 note the amendment by ADR-045.
* Domain Model — People owns Kamati Ndogo (ADR-045).

---

## [2.20.0] — 2026-12-10

### Added

* ADR-046 — Contributors, Pledge Links and Contribution Rules (Accepted). Finance keeps a list of contributors: committee members join it automatically, and others are added by the committee. Each contributor has a personal pledge link, sent from the organiser's WhatsApp, where they make or change a pending pledge. Each occasion can set a minimum per person (never a maximum), the date pledging closes, a contribution deadline that never blocks contributions, and how to pay.
* ADR-047 — Contribution Payments Go to the Family's Own Account (Accepted). Pamora never holds funds; provider-confirmed payments are recorded as contributions automatically. The provider is chosen later, and the Payments channel stays off until then. Amends ADR-034 §8.

### Changed

* Finance PRD 1.1.0 — Contributor and Contribution Rules entities; FR-003 acceptance criteria; FR-003a contributor list; FR-003b contribution rules; new events; permissions (ADR-046, ADR-047).
* ADR-034 — header and §8 note the amendment by ADR-047.
* ADR-027 — header points to ADR-046 and ADR-047.
* Domain Model — Finance owns Contributor and Contribution Rules; payments go to the family's own account.

---

## [2.21.0] — 2026-12-10

### Changed

* Finance PRD 1.2.0 — FR-003c: import pledges from Excel or pasted lines, matched to contributors by phone or a confirmed name, imported as Confirmed; download the contributor list. FR-003d: no duplicate contributors — a same-name check when adding, and merging two records of the same person; pledging never adds anyone to the committee. New events PledgesImported and ContributorsMerged.
* People PRD 1.7.0 — FR-001c: invite people from the contributor list, in the import checklist, none chosen at first.

---

## [2.22.0] — 2026-12-10

### Changed

* Finance PRD 1.3.0 — FR-003c, from a real committee pledge list: headings are found below a title; S/N, balance and total rows are left out; a phone shared by different names is left out of those lines; a paid column brings in what each person paid that Pamora has not recorded, as payments, so re-importing an updated list counts nothing twice; an unchanged pledge needs no replacing.

---

## [2.23.0] — 2026-12-10

### Changed

* Finance PRD 1.4.0 — FR-003e: working the contributor list like the committee's own sheet: search, filters (including "To confirm"), sorting, totals, a person's details with their pledges, payments and actions; the committee can change a pledge's amount, which confirms it; cancelling asks first; committee-recorded pledges are Confirmed; people are chosen by typing. FR-006: the Finance page opens on pledged, received and still owed, budget or not, then Contributors, Payments, and Budget and expenses one at a time, in Swahili and English.

---

## [2.24.0] — 2026-12-10

### Changed

* Finance PRD 1.5.0 — FR-004: a payment may carry its reference code, which is never used twice; the same person, amount and day asks before saving; every payment shows who recorded it and whether it came from an imported list. New FR-004a: a wrong payment is reversed by an entry of the opposite amount, never edited or deleted; reversals send no message, and a card is withdrawn only when it was the wrong person or the money never came and no tier is still reached. FR-006: the Payments part shows totals by method, grouping by day, search, filters, an Excel download and whether the thank-you was sent. New event ContributionReversed.

---

## [2.25.0] — 2026-12-10

### Added

* ADR-048 — Corrections by Reversal, and Spending Without a Plan: contributions and expenses are corrected by an opposite entry, never edited; what each entry carries (reference codes, source, and for expenses what it was for, who was paid, how, and receipts); a budget's planned amount is optional and the first expense creates the budget; categories can be added while recording an expense; every member sees the total spent and the money in hand. Records the Contribution fields and ContributionReversed added in 2.24.0.

### Changed

* Finance PRD 1.6.0 — §4: Budget planned amount optional; categories can be added; Expense carries what it was for, payee, method, reference, source and receipts. §5: Money in Hand. FR-005 acceptance criteria; new FR-005a Correcting an Expense; FR-006: an Expenses part and a Budget part, and the total spent and money in hand for every member. New event ExpenseReversed.
* People PRD 1.8.0 — Seeing the money: every member sees the total spent and the money in hand.

---

## [2.26.0] — 2026-12-10

### Added

* ADR-049 — A Budget Plan the Committee Keeps Up to Date: budget items are a plan and can be changed or removed, with each change in the activity log; items carry an optional quantity, unit price and supplier; an expense can name the budget item it paid for, giving paid and still to pay; the plan is compared with its items' total; the budget status is defined from the expected cost and "Under Budget" is dropped; Funding Progress counts each confirmed pledge only for its unpaid part, with Still to Raise; every member sees the target. New events BudgetItemUpdated, BudgetItemRemoved and BudgetCategoryAdded; BudgetItemAdded and BudgetItemAdjusted listed.

### Changed

* Finance PRD 1.7.0 — §4: Budget Item fields and rules, Expense may name its budget item, a budget may be made with no planned amount. §5: Still to Raise and Still to Pay. FR-001 acceptance criteria (categories are added, not edited; items' total against the plan; Excel download). FR-002 acceptance criteria. FR-005: booking expenses name the vendor and link to the booking's item; an expense may name its item. FR-006: the Budget part and the target for every member. §7 Funding Progress counts pledges once; §8 Budget Status defined. ADR-048 marked as amended by ADR-049.
* People PRD 1.9.0 — Seeing the money: every member also sees the target and what is still to raise.

---

## [2.27.0] — 2026-12-10

### Changed

* Insights PRD 1.1.0 — FR-002 acceptance criteria: every member sees the target and funding progress; money in and out per week for 12 weeks; recent payments and expenses only for people who may see the budget. New FR-007 Occasion Overview: the dashboard that brings readiness, money, tasks, committee and vendors together with the countdown, needs attention, next up and one primary action chosen by the stage.
* Design System 1.1.0 — radius values; elevation levels (Card and Raised, none in dark); occasion cover colors per type, with the funeral cover never festive; chart colors for money in and out, validated in both themes; the web line icon set; the occasion workspace sidebar on desktop.
* Screen Specifications 0.2.0 — My Occasions and Occasion Overview.
* Components 0.2.0 — the component catalog: workspace shell, occasion cover, countdown, stat tile, progress ring, money chart, icon, side panel.

---

## [2.28.0] — 2026-12-10

### Added

* ADR-050 — Planning Around What the Occasion Needs: the list of what the occasion needs is the heart of Planning; items from a vendor or the committee's own, chosen from per-type suggestions; each with an estimate, person and settle-by date; the item is the to-do, with no "Arrange …" or payment tasks; estimates and agreed prices are planned cost in Finance, with a budget made if missing and skipped costs added once; milestones become progress steps worked out from data; the timeline becomes the Ratiba with place and person; new events VendorNeedsChosen and VendorNeedCostChanged; vendor list prices and quotes fill an item's estimate unless the committee set its own (§5a); items with one vendor show together, quotations warn before booking a category twice, and requests no longer needed can be withdrawn (§5b). Amends ADR-035, ADR-003 and Marketplace PRD FR-014.

### Changed

* Planning PRD 1.3.0 — §4 Milestone, Vendor Need and Timeline Event; FR-005 Progress Steps; FR-006 Ratiba; FR-008 What We Need; §9 Templates (suggestions in use); §10 events.
* Finance PRD 1.8.0 — Budget Item: a need's line follows its estimate and agreed price; FR-001: a budget is also made by the first estimate, booking or outside vendor.
* Insights PRD 1.2.0 — FR-007: Next up also lists the items still needed.
* Marketplace PRD 1.4.0 — FR-014: a quotation warns which of its categories are already booked with another vendor.

---

## [2.29.0] — 2026-12-11

### Added

* ADR-051 — Finance Shows What the Occasion Will Cost Against the Money: lines from the needs list say where their figure came from and link to Planning; the target follows the budget items' total until the committee sets its own; the Finance page opens with cost against money for every member, with one sentence on whether the money covers it; needed items not priced yet are named; the budget lists the categories in use; one progress bar; amounts in the budget's currency. Amends ADR-048 §3 and ADR-049 §4, §7; both marked as amended.

### Changed

* Finance PRD 1.9.0 — Budget Item: a need's line names its source and links to Planning. FR-001: the target follows the items until set; categories in use listed. FR-006: the opening card is cost against money, with items not priced yet and one bar. §7 and §8 use the target.

---

## [2.30.0] — 2026-12-11

### Added

* ADR-052 — Finding Vendors Starts From What the Occasion Needs: the occasion's Marketplace in Swahili and English; the search opens on the first item still needed, with date, guests and area filled in and the item's estimate shown; four visible filters and results that update as they change; every request is for a need, and a broadcast must name its category; quotations show what they cover, with "Lowest" only among like quotes; requests grouped as to decide, waiting and closed; every booking opens and shows paid, still to pay and the next payment due; the tab kept in the address. Amends ADR-030 §1, marked as amended.

### Changed

* Marketplace PRD 1.5.0 — FR-012 search from the needs list; FR-013 requests tied to a need and grouped; FR-014 coverage and like-for-like comparison; FR-015 booking money.

---

## [2.31.0] — 2026-12-11

### Added

* ADR-053 — Choosing a Venue: Spaces, Sessions and the Floor Board: a venue is chosen in at most three questions (space, option, session), each skipped when it has one answer; spaces are cards with a photo, capacity and one price for the host's date, marked free, taken or too small; "let the venue choose" when two or more spaces fit, with the quotation required to name the space; a photo of every space before a multi-space venue is listed; one plain sentence before sending; sessions that say what they suit, setup time that counts as occupied, and overtime per hour with a latest finish; a floor board on the vendor's calendar. Amends ADR-029 §6, ADR-030 §1–2 and ADR-031 §1–2, each marked as amended.

### Changed

* Marketplace PRD 1.6.0 — FR-010 overtime; FR-011 space photos, sessions and the floor board; FR-012 choosing a venue; FR-013 letting the venue choose and the sentence before sending; FR-014 quotations name the space.

---

## [2.32.0] — 2026-12-11

### Added

* ADR-054 — Choosing a Menu: Dishes, Plates and the Kitchen Sheet: menus show their dishes (first six, then the rest), free dishes, the price per guest and the total for the guests, and offers in plain words from their condition; food is chosen in at most two questions (menu, plates), with a hall that requires its own catering asking for a menu next; the sentence before sending names each menu; a menu needs a dish before hosts see it; vendors paste a menu one dish per line ("ofa", "free", "bure" mark free dishes); quotation and booking lines keep the dishes agreed; a printable kitchen sheet for bookings with menus. Amends ADR-029 §3, §6 and ADR-030 §2, each marked as amended.

### Changed

* Marketplace PRD 1.7.0 — FR-009 dishes required and pasted menus; FR-012 menu cards and two questions; FR-013 the sentence names the food; FR-014 lines keep the dishes; FR-015 the kitchen sheet.

---

## [2.33.0] — 2026-12-12

### Added

* ADR-055 — Choosing Decoration: Photos, Grades, Colours and the Setup Sheet: items carry up to six photos and a decoration item needs one before hosts see it (the setup checklist names those without); packages of the same category are compared side by side (ADR-036 §2, now built); decoration is chosen in at most two questions — grade and up to three colours — named in the sentence before sending; quotation and booking lines keep the colours; kept items read "What's included" outside menus; the kitchen sheet becomes the event sheet, with decoration, colours and from when setup may start. Amends ADR-029 §6, ADR-030 §2, ADR-036 §2 and ADR-054 §6–7, each marked as amended.

### Changed

* Marketplace PRD 1.8.0 — FR-009 item photos; FR-012 decoration photos, comparison and two questions; FR-013 the sentence names the colours; FR-014 lines keep the colours; FR-015 the event sheet.

---

## [2.33.1] — 2026-12-12

### Changed

* Marketplace PRD 1.8.1 — FR-009: the vendor's price list names the items hidden from hosts (a menu without a dish, decoration without a photo) and what each needs.

---

## [2.33.2] — 2026-12-12

### Changed

* Marketplace PRD 1.8.2 — FR-012: menus and packages are compared on request (tick Compare on two or three of one kind, or Compare all), opening over the page, instead of tables always shown.

---

## [2.34.0] — 2026-12-12

### Added

* ADR-056 — Choosing an MC: Clips, Language, the MC's DJ and the MC Sheet: items carry up to three links to clips (YouTube, Instagram, TikTok, Facebook) and an MC package needs a photo or a clip before hosts see it; a choice option may cover a category, kept on quotation and booking lines and settled as included on acceptance; the MC template starts with an MC package (Language and DJ choices), an MC + DJ package and Overtime, and templates carry inclusions and choice groups on the web and in the app; an MC package always books the MC's own Talent resource, so an MC is booked one event at a time; the host is told when an item would cover a category already arranged; the event sheet gains an MC section. Amends ADR-029 §2 and §6, ADR-030 §2, ADR-031 §1, ADR-036 §2 and ADR-055 §7, each marked as amended.

### Changed

* Marketplace PRD 1.9.0 — FR-009 clips, options that cover a category, the MC template and one event at a time; FR-012 choosing an MC and what is already arranged; FR-014 lines keep covered categories; FR-015 the MC section of the event sheet.

---

## [2.35.0] — 2026-12-12

### Added

* ADR-057 — The Ratiba: a Ready-made Programme, Names to Announce and the Vendors' Sheet: an empty programme may start from a ready-made one for the occasion's type; items are edited and removed; names to announce (role, name, how to say it, note) sit beside the programme; every booked vendor's event sheet carries the programme, and the MC, DJ, photographer and band also get the names; the programme and names are shared on WhatsApp and printed as one message. Amends ADR-050 §7, ADR-055 §7 and ADR-056 §7, each marked as amended.

### Changed

* Planning PRD 1.4.0 — FR-006 ready-made programme, editing items, names to announce, sharing.
* Marketplace PRD 1.9.1 — FR-015 the event sheet carries the programme and, for those who run the day, the names.

---

## [2.36.0] — 2026-12-19

### Added

* ADR-058 — Sending the WhatsApp Queue in One Go: one button starts a run through the guided WhatsApp queue, with two taps per guest (Send in WhatsApp, then "Sent · next guest", which opens the next guest's chat); an opt-in "Keep going" in the app continues after a 3-second countdown; the run pauses for a short break after a set number of sends (Business Console: `messaging.guided_break_after`, `messaging.guided_break_minutes`); the Pamora app gets the full ADR-041 queue; a card's own WhatsApp button uses the occasion's template and records whether the card was sent. Pamora still never sends WhatsApp itself; automatic sending stays with ADR-037 Release B. Amends ADR-041 §2 and ADR-028 §5, each marked as amended.

### Changed

* Communication PRD 1.2.0 — FR-006 the guided WhatsApp queue, Send to all, Keep going, short breaks and a card's own WhatsApp button.
