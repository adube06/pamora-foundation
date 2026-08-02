# API Hardening Checklist

**Version:** 1.0.0

**Status:** Mandatory

**Stability:** Living

---

# Purpose

This document is the standard operating procedure for bringing an already-implemented domain's API surface to production readiness.

It applies to a domain whose web/business logic already exists — this is verification and hardening of existing implementation, not new feature design. It was established by two hardening slices (Identity API Auth, Occasion API) and is expected to keep improving as more domains go through it. Update this document directly as new patterns or anti-patterns are discovered — no ADR required (see the Stability Model).

---

# When to Use This

A domain has `routes-api.php` wired to `auth:sanctum` (or is about to be), has web test coverage, but has little or no dedicated API-level test coverage. Both conditions have been true for every domain audited so far — the backend was built web-first, with API routes scaffolded ahead of a way to actually authenticate against them.

---

# Before Starting

1. Read the domain's PRD, relevant ADRs, and Permission Catalog entries.
2. Read every file in the domain: models, services, policies, requests, resources, both controllers, routes, existing tests.
3. Do not assume the API controller behaves like the web controller just because they share Application Services — verify it.

---

# The 11 Deliverables

Work through all 11, in order. Several are legitimately satisfied by "reviewed, no issue found" — that is a valid outcome, not a shortcut.

## 1. Complete Engineering Audit
Read everything listed above. Don't sample a domain and extrapolate.

## 2. API-Specific Test Suite
One test per endpoint at minimum: happy path, one authorization-denied path, one validation-failure path. Use `Sanctum::actingAs()` for ordinary authenticated requests — only mint a real token manually when the endpoint under test *is* the token-issuing or token-lifecycle endpoint itself.

## 3. Security Review
Auth enforced on every route? Public (unauthenticated) endpoints rate-limited? No secrets or tokens logged?

## 4. Authorization Review
Does every mutating action route through a Policy? Flag any raw `abort(403)` or manual `can()` check that bypasses `Gate::authorize()` or a FormRequest's `authorize()` method — see Known Anti-Patterns.

## 5. Validation Review
Request-shape validation belongs in FormRequests. Business-rule validation (state machines, cross-field rules) belongs in the Service layer. Flag anything in the wrong layer.

## 6. API Contract Verification
Success responses use `ApiResponse::success()`. Error responses are asserted against real HTTP calls, not assumed to match the global handler.

## 7. Performance Observations
Note unbounded queries, but only fix them if the collection is actually unbounded in practice. A user's own Occasions is not the same risk profile as a public vendor listing — don't paginate away a non-problem.

## 8. Error Envelope Verification
Actually trigger a 403, a 404, and a 422 through the real endpoint and assert the JSON shape. Don't trust that the global exception handler covers a case without observing it happen — pre-existing controller code can produce exceptions the handler wasn't written against (see Known Anti-Patterns).

## 9. Audit Log Verification
For each domain event the PRD names, assert an `ActivityLog` row exists after triggering it via the API — not just via web. The web path and the API path can diverge in ways that silently skip event dispatch.

## 10. Documentation Impact Review
Does anything found here contradict a Frozen or Controlled Foundation document? If yes, stop and follow the Constitution's governance process (ADR for Frozen, flagged update for Controlled). Otherwise, no Foundation change is required — the test suite is the API's living contract until OpenAPI generation exists (see Known Platform Gaps).

## 11. Production Readiness Assessment
State explicitly whether the API would be acceptable for a real client (the Flutter app) to depend on. Silence is not an assessment.

---

# Known Anti-Patterns

Found at least once in every domain audited so far — check for these specifically.

- **Raw `abort(403)` / `abort(404)` in a controller** instead of `Gate::authorize()` or a FormRequest's `authorize()`. Produces a generic `HTTP_ERROR` envelope instead of the semantic `FORBIDDEN` / `NOT_FOUND` code every other action gets from the global handler.
- **Returning a model straight from `::create()` when any column relies on a database-level default.** The in-memory object doesn't reflect that default — only the database row does. This is silent under the web flow (which usually redirects or re-fetches on the next request) and fatal under the API flow (which serializes the same-request object immediately). Refresh the model after `create()` if any field is left to a DB default.
- **No API test coverage despite a mature `routes-api.php`.** A domain can be fully correct on the web path and still be broken on the API path. Never infer API correctness from web test coverage.

---

# Reusable Platform Capabilities

Use these — do not rebuild a domain-specific equivalent.

- `App\Domains\Shared\Presentation\Http\ApiResponse::success($data, $status)` — the success envelope for every API controller action.
- `bootstrap/app.php`'s exception renderer — the error envelope for every `api/*` request. Extend it there if a new exception type needs a specific error code; don't build per-domain error handling.
- `App\Domains\Shared\Infrastructure\ActivityLog\AuditLogSubscriber` — register new domain events here; don't build a parallel audit mechanism.

---

# Known Platform-Level Gaps

Decide these once, platform-wide — do not re-litigate or re-fix them per domain.

- **No named rate limiters.** Current `throttle:N,1` usage is IP-keyed only and shared across every route using the same literal middleware string. Adequate for now; revisit with named `RateLimiter::for()` limiters if a domain needs true per-route isolation.
- **No pagination convention established.** No domain has needed it yet. The first domain that genuinely does (a large, growing, or public collection) should set the pattern — cursor-based, per API Standards — rather than inventing one locally.
- **No Request/Correlation ID propagation** (ADR-017). Platform-wide, cross-cutting gap, not domain-specific. Should be its own infrastructure slice, not bundled into a domain hardening pass.
- **No OpenAPI/contract documentation generated anywhere.** API Standards recommend it; nothing produces it yet.

---

# Definition of Done for a Hardening Slice

- All 11 deliverables addressed.
- Full application test suite green, Pint clean.
- One commit, with a message describing what was found and fixed — not just what was added.
- This checklist updated if the slice surfaced a new reusable capability or a new anti-pattern to watch for in future domains.

---

# Related Documents

* Testing Strategy
* API Standards
* Security Standards
* Coding Standards
* ADR-017 — Request Traceability
