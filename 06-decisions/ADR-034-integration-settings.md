# ADR-034 — Integration Settings Managed by Super Admins

**Status:** Accepted

**Date:** 2026-10-25

**Domain(s):** Integrations (Supporting Technical Domain); touches Identity (administrators) and the Security Standards

**Amended by:** ADR-047 (§8: the payments decision, money goes to the family's own account)

---

# Context

Pamora is about to depend on external services it does not yet use: SMS for vendor alerts and reminders, an AI provider for the AI workstream, and — in Release 1.2 — payment providers. Today only email is wired, through the `EmailProvider` contract, and its settings live in server environment variables.

The operators of Pamora want to set these services up from the super-admin panel: choose a provider, enter its keys, switch it on or off, and see whether it works — without asking an engineer to redeploy.

Three Foundation rules stand in the way of doing that naively:

* **Security Standards (Frozen)** — secrets are stored "in environment or managed secret stores".
* **ADR-016** — no manual production changes; nobody "patches a config value directly".
* **The Constitution and ADR-023 / ADR-025** — the core must stay complete with AI fully disabled.

And one rule is about money, not settings: **ADR-027** keeps financial recording manual until payment integrations are decided. Configuring a payment gateway is not the same as deciding that Pamora may collect money (which in Tanzania raises Bank of Tanzania payment-systems questions).

The Integrations PRD already asks for encrypted credentials (FR-004) and failures visible to administrators (FR-005), but does not say who may change credentials, where they live, or how that squares with the rules above.

---

# Decision

## 1. Integration settings are an application feature, not a server edit

The Integrations domain owns an **Integration Settings** store and a super-admin page, **Settings → Integrations**. Changing a setting there is a governed application operation — validated, authorized, audited and tested like any other feature — and is therefore not a "manual production change" under ADR-016.

Business domains never read these settings. They call provider-independent contracts (`EmailProvider`, `SmsProvider`, and later `AiGateway`, `PaymentProvider`); the Integrations domain resolves which adapter to use (Integrations PRD FR-001).

## 2. What can be configured, per channel

For each channel (Email, SMS, AI, and Payments once §8 allows it):

| Setting | Notes |
| --- | --- |
| **On / off** | Off means the channel is not used; see §6 for what still works. |
| **Provider** | Chosen only from adapters that exist in the code. The page never offers a provider Pamora cannot talk to. |
| **Mode** | `sandbox` or `live`, where the provider has both. |
| **Options** | Non-secret values: sender ID, from-address, default country code, model name, monthly limit. |
| **Credentials** | API keys, tokens and secrets — see §3. |

## 3. Credentials are encrypted, write-only and never shown again

* Stored **encrypted at rest** with a dedicated key (`INTEGRATIONS_KEY`) held in the server environment, separate from the database and from `APP_KEY`, so a database copy alone reveals nothing and the key can be rotated on its own (a command re-encrypts every credential).
* **Write-only.** After saving, the page shows only that a value is set and its last four characters (`••••4f2a`). Changing a credential means entering it again in full. Credentials never leave the server: not in Inertia props, API responses, logs, exports, error reports or the activity log.
* Every change is recorded in the activity log as *who changed which setting of which channel, when* — never the value.

## 4. Only super admins change them, deliberately

* A **super admin** is an administrator explicitly marked as such. Ordinary administrators (vendor approval, reports, support) can see whether a channel is on and healthy, but cannot change providers, credentials or options.
* Saving any integration setting requires the super admin to have **re-entered their password within the last 15 minutes**.
* Every change also emails the other super admins, so an unexpected change is noticed.

## 5. The server can lock any setting

A value set in the server environment **wins** over the stored one, and the page shows it as *"Set by the server — read-only"*. Production may therefore pin any channel (or all of them) through deployment, exactly as today; the admin page fills the gaps rather than replacing deployment.

## 6. Test, health, and failing safely

* Each channel has a **Send test** action (a test SMS to the admin's number, a test email, a one-line AI prompt) and records **last success / last failure** with the provider's error message.
* A failing or disabled channel is visible on the admin dashboard and raises `ProviderUnavailable` (Integrations PRD §6).
* **No business flow depends on a channel being up.** If SMS is off or failing, notifications still appear in-app and by email; a booking, quotation or contribution is never blocked or rolled back because a message could not be sent. Failed sends are retried per FR-003 and then logged.

## 7. AI has a master switch and a budget

The AI channel adds:

* a **master off switch** that disables every AI feature at once — and Pamora must remain fully usable with it off (Constitution; ADR-023);
* a **monthly spending limit**, after which AI features switch themselves off until the next month or until a super admin raises the limit;
* **per-feature switches** as AI features are added.

AI features read their availability from the Integrations domain; they never assume a provider is configured.

## 8. Payments are not unlocked by this ADR

This ADR covers *how* a payment provider would be configured, but **does not authorize collecting or moving money**. ADR-027 stands: until a separate ADR decides how Pamora handles payments (who holds funds, licensing, reconciliation, refunds), the Payments channel shows *"Payments are recorded manually"* and cannot be switched on.

> **Amended by ADR-047:** that decision is ADR-047. Contribution payments go straight to the family's own account, and Pamora never holds funds. The channel can be configured, but stays off until a provider is chosen and its adapter passes in sandbox (ADR-047 §6).

## 9. Platform settings use the same rules

Non-secret operational settings that are currently constants — how long vendors have to reply to a request (48 hours), the longest hold a vendor may allow (168 hours), card pricing — move to **Settings → Platform**, with the same audit trail and super-admin restriction. A change applies to records created afterwards; existing requests, holds and bookings keep the values they were created with (BR-043).

## 10. Amendments to Frozen and Accepted documents

On acceptance:

* **Security Standards — Secrets Management** reads: *"Store secrets in environment, managed secret stores, or the encrypted Integration Settings store governed by ADR-034."*
* **ADR-016** gains a clarification: changing Integration or Platform Settings through the super-admin page under ADR-034 is not a manual production change.
* **Integrations PRD** FR-004 and FR-005 reference this ADR; the Permission Catalog gains a *super admin* designation with `admin.manage_integrations` and `admin.manage_platform_settings` (following the catalog's `admin.*` naming).

---

# Consequences

* Operators can bring SMS (and later AI) online, rotate a leaked key, or switch a failing provider off in minutes, without a deployment.
* The attack surface grows: a compromised super-admin account can redirect messages to another provider. Mitigated by the small number of super admins, password re-entry, change emails, the activity log, and server-side locks for production (§5). Two-factor authentication for super admins should follow as a separate decision.
* `INTEGRATIONS_KEY` becomes critical: losing it means re-entering every credential; leaking it together with a database copy exposes them. It must be backed up separately from database backups.
* Every new provider needs an adapter, a settings schema and a test action before it can appear on the page — the page cannot get ahead of the code.
* Engineers lose the ability to assume "the setting is in `.env`"; configuration must be read through the Integrations domain.

---

# Related Documents

* [Integrations PRD](../02-product/prd/10-integrations.md) — FR-001, FR-003, FR-004, FR-005
* [Security Standards](../04-engineering/08-security.md) — Secrets Management
* [ADR-016 — Zero Manual Production Changes](ADR-016-zero-manual-production-changes.md)
* [ADR-023 — AI Assists, Architecture Leads](ADR-023-ai-assists-architecture-leads.md)
* [ADR-027 — Manual Financial Recording During MVP](ADR-027-manual-financial-recording-during-mvp.md)
* [ADR-030 — Requests, Quotations, Holds and Bookings](ADR-030-requests-quotations-holds-and-bookings.md)
* [Permission Catalog](../02-product/09-permission-catalog.md)
