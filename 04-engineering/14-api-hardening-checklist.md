# API Hardening Checklist

**Version:** 1.4.0

**Status:** Mandatory

**Stability:** Living

---

# Purpose

This document is the standard operating procedure for bringing an already-implemented domain's API surface to production readiness.

It applies to a domain whose web/business logic already exists — this is verification and hardening of existing implementation, not new feature design. It was established by six hardening slices (Identity API Auth, Occasion API, People API, Planning API, Finance API, Communication API) and is expected to keep improving as more domains go through it. Update this document directly as new patterns or anti-patterns are discovered — no ADR required (see the Stability Model).

**The Finance slice found this process's first Critical-severity finding**: a read endpoint (`PledgeController::index()`) with *no* authorization check at all — not a wrong check, not a bypassed one, just absent, while every sibling read action in the same domain checked something. Treat deliverable 4 (Authorization Review) as the highest-stakes item in this list, not a formality — verify every single read action has a check, not just that the checks present are the right kind.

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
Does every mutating action route through a Policy? Flag any raw `abort(403)` or manual `can()` check that bypasses `Gate::authorize()` or a FormRequest's `authorize()` method — see Known Anti-Patterns. Also check the opposite direction: does any route require `auth:sanctum` when its own FormRequest's `authorize()` (or the equivalent web route) establishes that the action needs no authentication at all? A token-based "no permission gate applies here" action (e.g., responding to something via an unguessable token) gated behind Sanctum forces an unnecessary account signup — see Known Anti-Patterns.

**Before anything else, build a checklist of every read action (`index`/`show`) in the domain and confirm each one has an authorization check present at all** — not just that the check is the right one. A domain with five list/show endpoints where four check `can('view', ...)` and one checks nothing is not "4/5 correct," it's an unauthenticated-read vulnerability sitting next to four correct examples that make it easy to assume the pattern holds everywhere. This was this process's first Critical-severity finding (Finance's `PledgeController::index()`) — treat it as the standing reason this sub-check exists, not a one-off.

## 5. Validation Review
Request-shape validation belongs in FormRequests. Business-rule validation (state machines, cross-field rules) belongs in the Service layer. Flag anything in the wrong layer.

## 6. API Contract Verification
Success responses use `ApiResponse::success()`. Error responses are asserted against real HTTP calls, not assumed to match the global handler. Check for read coverage, not just mutation coverage: a domain can have a complete set of create/update/delete endpoints and no way to *read* the resulting state at all — see Known Anti-Patterns.

## 7. Performance Observations
Note unbounded queries, but only fix them if the collection is actually unbounded in practice. A user's own Occasions is not the same risk profile as a public vendor listing — don't paginate away a non-problem.

## 8. Error Envelope Verification
Actually trigger a 403, a 404, and a 422 through the real endpoint and assert the JSON shape. Don't trust that the global exception handler covers a case without observing it happen — pre-existing controller code can produce exceptions the handler wasn't written against (see Known Anti-Patterns).

## 9. Audit Log Verification
For each domain event the PRD names, assert an `ActivityLog` row exists after triggering it via the API — not just via web. The web path and the API path can diverge in ways that silently skip event dispatch. Don't stop at the PRD's own Domain Events list, though — it's frequently illustrative ("events such as...") rather than exhaustive. Cross-check every create-service against its siblings in the same domain: if four of five creation actions dispatch a `*Created` event and one doesn't, that's a gap the PRD's wording won't surface — see Known Anti-Patterns.

## 10. Documentation Impact Review
Does anything found here contradict a Frozen or Controlled Foundation document? If yes, stop and follow the Constitution's governance process (ADR for Frozen, flagged update for Controlled). Otherwise, no Foundation change is required — the test suite is the API's living contract until OpenAPI generation exists (see Known Platform Gaps).

## 11. Production Readiness Assessment
State explicitly whether the API would be acceptable for a real client (the Flutter app) to depend on. Silence is not an assessment.

---

# Known Anti-Patterns

Found at least once in every domain audited so far — check for these specifically.

- **Raw `abort(403)` / `abort(404)` in a controller** instead of `Gate::authorize()` or a FormRequest's `authorize()`. Produces a generic `HTTP_ERROR` envelope instead of the semantic `FORBIDDEN` / `NOT_FOUND` code every other action gets from the global handler.
- **Returning a model straight from `::create()` when any column relies on a database-level default.** The in-memory object doesn't reflect that default — only the database row does. This is silent under the web flow (which usually redirects or re-fetches on the next request) and fatal under the API flow (which serializes the same-request object immediately) *if* the field is enum-cast (dereferencing `->value` on `null` crashes). If the field is a plain string/int column, the same bug produces a **different symptom**: no crash, just a silently wrong `null` in the API response where the database has the correct default value (Communication's `PublishAnnouncementService` — `audience`/`status` read `null` in the create response despite being correct on disk). The crash variant gets caught by any test that calls the endpoint at all; the silent variant only gets caught by a test that asserts the specific field's value — check for both. Refresh the model after `create()` if any field is left to a DB default, regardless of whether it's cast.
- **No API test coverage despite a mature `routes-api.php`.** A domain can be fully correct on the web path and still be broken on the API path. Never infer API correctness from web test coverage.
- **Mutation-only API surface.** A domain can wire up every write endpoint (create, update, delete) and never add a way to read the result back via API — because the web controller's Inertia page already renders that data, so nobody noticed the API had no equivalent. Check explicitly for a list/show endpoint per resource; a mobile client cannot render a UI it cannot query.
- **A route requires `auth:sanctum` that shouldn't.** The mirror image of the missing-auth anti-pattern: if a FormRequest's `authorize()` unconditionally returns `true` with a comment explaining that "the token/credential is the authorization," and the equivalent web route is deliberately outside the `auth` middleware group, the API route copying the domain's *other* routes into a blanket `auth:sanctum` group by default is a bug, not a safe default. Check each route's auth requirement against what its own FormRequest and web counterpart actually say, not against the pattern of the routes around it.
- **List/collection API Resources exposing a bearer credential.** If a model has a field that acts as a secret (an invitation token, a reset token, an API key), a Resource used for a *list* endpoint anyone with read access can call must omit it — even if the equivalent web page already exposes it via raw Eloquent serialization. Building the API version is a chance to not carry a pre-existing web-side leak forward; flag the web-side instance as a separate, existing finding rather than silently fixing unrelated code in the same commit.
- **A list endpoint doesn't eager-load a relation its own Resource depends on.** If a Resource uses `whenLoaded('relation')` for a field, and the controller's list query never calls `->with('relation')`, that field silently vanishes from every item in the response — no error, no 500, just missing data. Compare the API `index()` query's eager-loads against what the web equivalent loads for the same Resource; a mismatch here is a silent data-completeness regression, not a crash, so it won't show up unless a test explicitly asserts the field's presence.
- **One create-service in a domain skips the `*Created` event its siblings all dispatch.** Not always visible from the PRD (whose Domain Events list is often illustrative, not exhaustive) — visible by comparing the domain's own create-services against each other. One outlier with no event means that action has no audit trail at all while everything else in the same domain does.
- **A read action has no authorization check at all — not a wrong one, none.** More severe than the `abort(403)` anti-pattern above, and easy to miss for the same reason: when four of five list/show actions in a domain correctly check `can('view', ...)`, it's natural to assume the fifth does too. It doesn't get caught by "is this the right check" review — it's caught by "does a check exist here" review, which means walking every read action explicitly rather than pattern-matching across the file. This was the first Critical-severity finding in this process (Finance's `PledgeController::index()` — any authenticated user could read any occasion's pledges, PII included).
- **A nested/child resource is write-only even though its parent is readable.** A domain can correctly expose `GET /parents/{parent}` while a Resource used by that endpoint omits a child relation entirely (no `whenLoaded()` key for it) and the controller never eager-loads it — so the child (e.g., Budget Items under a Budget's Categories) is creatable via its own `POST` endpoint but permanently unreachable for reading. Distinct from the plain "mutation-only API surface" anti-pattern above: here the *parent* resource has full read coverage, which makes the child's absence easy to miss unless you specifically check whether every entity with a `store()` action also has a path back to being read. Recurred a second time in Communication (Reminder Rules, `POST` existed with no `GET`) — this is now a standing check, not a one-off: for every entity with a `store()` action in a domain, confirm there is *some* way to read it back, whether standalone or nested.

---

# Reusable Platform Capabilities

Use these — do not rebuild a domain-specific equivalent.

- `App\Domains\Shared\Presentation\Http\ApiResponse::success($data, $status, $meta)` — the success envelope for every API controller action. `$meta` is optional and only appears in the response when passed — use it for response-level context that isn't part of `data` itself (e.g. a computed summary alongside a list).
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
