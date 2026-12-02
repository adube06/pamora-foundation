# ADR-039 — Swahili and English: Swahili First

**Status:** Accepted

**Date:** 2026-11-19

**Domain(s):** Identity (a person's preferred language); Communication (the language of emails, notifications and messages); every domain's screens and API messages; Shared presentation (the language switch, formatting)

**Amended by:** ADR-042 §4 (a Swahili card may print Swahili time when its host chooses)

**Builds on:** ADR-037 §4 (message templates already exist in Swahili and English), ADR-038 §1 (templates per language are a Business Console setting)

---

# Context

Pamora's first market is Tanzania. The Vision and Product Philosophy name multiple languages as a goal, the Identity PRD lists *Preferred Language* on a person's profile, the Communication PRD says templates support localization, and ADR-037 already writes guest messages in Swahili and English. But the website and the web app are written in English only, with every text typed directly into the screens, and nothing decides:

* which language a visitor or a signed-in person sees, and which comes first;
* whose language an email or notification uses when one person's action reaches another;
* how one business word (Occasion, Committee, Pledge) is said in Swahili, so every screen says it the same way;
* how dates, times and money are written in each language;
* what is never translated.

The product owner's direction (2026-11-19): **Pamora is offered in Swahili and English, and Swahili is the default.** Most hosts, committees and guests are more at home in Swahili, and a committee treasurer recording contributions should never have to work in a second language.

Without one rule, each screen would solve this differently, translations would drift, and an email could reach a guest in a language the sender happened to use.

---

# Decision

## 1. Two languages, Swahili first

Pamora supports **Swahili (`sw`)** and **English (`en`)**. **Swahili is the default** everywhere a person's choice is not yet known. English is one tap away on every screen.

Adding a third language later must need only translations and a glossary, never a change to screens or rules; nothing below may assume there are exactly two.

## 2. What is translated, and what is not

| Translated | Not translated |
|---|---|
| The public website (home, how it works, pricing, vendor and card pages) | **Anything people type**: occasion names, notes, task titles, vendor descriptions, comments, guest names. Shown exactly as written, never machine-translated |
| Sign in, sign up, password reset, email verification | **The admin panel**, which stays English for now (internal staff) |
| The whole web app: occasions, people, planning, finance, guests and cards, marketplace, media, insights, the vendor console | **API field names and stored values** (ADR-012): codes such as `pledged` or `wedding` are the same in both languages; only what a person reads is translated |
| Validation and error messages, empty states, confirmations | Audit logs and technical logs |
| Emails, in-app notifications, push notifications | |
| Guest messages and cards (already ADR-037 §4) | |
| PDFs and exports people read (reports, receipts, cards) | |

## 3. How the language is chosen

In this order, the first that applies wins:

1. **The person chose it.** A signed-in person's *Preferred Language* on their profile (Identity), set at sign-up and changed any time. It follows them to every device.
2. **The visitor chose it.** A visitor not signed in who used the language switch; the choice is remembered on that device and becomes their profile language if they sign up.
3. **The page's address.** A public page reached through its language address (§4).
4. **Swahili.**

The phone or browser language is **not** used to choose. Many phones in Tanzania are set to English though their owners prefer Swahili; following the device would quietly undo the Swahili default. The switch is visible instead, in the header of every page and on the sign-in screen.

## 4. Public pages have an address per language

Every public page exists in both languages at its own address: the Swahili page at its plain address (`/`, `/bei`…) and the English page under `/en/`. Each names the other so search engines list both, and a shared link opens in the language it was shared in. The signed-in app does not use language addresses; the profile decides (§3).

## 5. Messages reach people in *their* language

Anything sent to a person — email, notification, push, guest message — is written in **the recipient's language**, never the sender's:

* **Members and vendors**: their profile language.
* **Guests** (who may have no account): the language the committee set for that guest, which starts as the occasion's guest language, which starts as Swahili. The committee can change one guest or the whole list.
* A message queued before someone changes their language keeps the language it was written in.

The admin-written templates (ADR-038 §1, *Messaging*) exist per language; if a template is missing in the recipient's language, the other language's version is sent and the gap is reported in the Business Console, never a blank or a raw key.

## 6. One glossary, one word

The Foundation glossary gains a **Swahili column**: one approved Swahili term for each business term, used on every screen, email and message. The starting proposal is the Appendix. **A native Swahili speaker on the Pamora side approves the glossary and the public pages before they are released**; machine or AI translation may draft, never publish (ADR-023).

Tone follows the brand guidelines in both languages; a funeral is never "celebrated" in either (ADR-037 §4).

## 7. Dates, times and money

* **Money**: Tanzanian shillings are written the same way in both languages: `TSh 150,000`. Amounts are stored as numbers and formatted only on display.
* **Dates**: in the reader's language: *19 Novemba 2026* / *19 November 2026*.
* **Times**: the standard clock in both languages (`09:30`, East Africa Time). **Swahili time (*saa tatu na nusu*) is not used**: one occasion read in two clock systems is how guests arrive six hours apart.
* **Plurals and numbers in sentences** (*mgeni 1 / wageni 5*) use proper plural forms, never "guest(s)".

## 8. Released only when complete

A screen is released in both languages or not at all: **a missing Swahili text fails the build**, and so does a text typed directly into a screen instead of the translation files. Every screen is checked at phone width in Swahili, which often runs 20–30% longer than English. The page declares its language, so screen readers pronounce it correctly (ADR-021).

Key flows are tested in both languages (ADR-014): sign-up, creating an occasion, recording a contribution, sending cards, and a member receiving an email in their own language when another member acts.

## 9. The mobile apps follow the same rules

The Pamora and Pamora Business apps (ADR-033) use the same glossary, the same choice order (§3, with the profile language shared with the web) and the same defaults. The API answers in the language the app asks for, falling back to the profile language, then Swahili. **The apps are translated straight after the web app** (§10, step 5), not in a later release.

## 10. Order of work

1. Groundwork: language switch, profile language, the glossary, the build checks (§8).
2. Public pages and sign-in/sign-up.
3. The web app, area by area: Occasions → Guests and cards → Finance → Planning → Marketplace → Vendor console.
4. Emails, notifications and PDFs in the recipient's language.
5. The mobile apps.

Each step ships whole (§8); English continues to work throughout.

---

# Consequences

* A Tanzanian host, committee member or guest uses Pamora in Swahili without asking for it; English remains one tap away.
* Every text people read moves out of the screens into translation files. This is a large one-time change across the web app; afterwards a new screen costs one extra translation, enforced by the build.
* People and guests gain a language on their record; emails and messages choose their language per recipient, so one action can produce messages in two languages.
* Public pages gain Swahili addresses as their main addresses; current English addresses move under `/en/` and are redirected, so existing links keep working.
* A Swahili glossary becomes part of the Foundation and needs an owner on the Pamora side; releases of new public text wait for that review.
* The admin panel and anything people type stay as they are.

---

# Open Questions

1. **Who approves the Swahili** (§6): the named native speaker on the Pamora side. Until named, nothing in Swahili is released publicly.

*Resolved 2026-11-19:* the mobile apps are translated straight after the web app (§9).

---

# Appendix — Proposed Swahili Glossary (for native-speaker approval)

| English | Swahili (proposed) |
|---|---|
| Occasion | Shughuli |
| Wedding | Harusi |
| Funeral | Msiba |
| Graduation | Mahafali |
| Send-off | Send-off |
| Kitchen party | Kitchen party |
| Committee | Kamati |
| Committee member | Mjumbe wa kamati |
| Host | Mwenyeji |
| Contribution | Mchango |
| Pledge | Ahadi |
| Pledge balance | Salio la ahadi |
| Budget | Bajeti |
| Expense | Matumizi |
| Guest | Mgeni (wageni) |
| Invitation card | Kadi ya mwaliko |
| Check-in (at the door) | Kuingia |
| Task | Kazi |
| Checklist | Orodha ya kazi |
| Reminder | Kikumbusho |
| Vendor | Mtoa huduma |
| Service | Huduma |
| Quotation | Makadirio ya bei |
| Booking | Uhifadhi |
| Review | Maoni |
| Sign in / Sign up / Sign out | Ingia / Jisajili / Toka |
| Settings | Mipangilio |

---

# Related Documents

* [ADR-012 — APIs Are Contracts](ADR-012-apis-are-contracts.md)
* [ADR-014 — Test the Business](ADR-014-test-the-business.md)
* [ADR-021 — Accessibility by Default](ADR-021-accessibility-by-default.md)
* [ADR-022 — One Brand, Many Platforms](ADR-022-one-brand-many-platforms.md)
* [ADR-023 — AI Assists, Architecture Leads](ADR-023-ai-assists-architecture-leads.md)
* [ADR-033 — Pamora Business Vendor App](ADR-033-pamora-business-vendor-app.md)
* [ADR-037 — Guest Messaging](ADR-037-guest-messaging-card-delivery.md)
* [ADR-038 — The Business Console](ADR-038-business-console.md)
* [Identity PRD](../02-product/prd/09-identity.md) — Preferred Language
* [Communication PRD](../02-product/prd/06-communication.md) — localized templates
* [Glossary](../00-overview/04-glossary.md)
* [Brand Guidelines](../03-design/09-brand-guidelines.md) — Localization
