# RFC: Beevia Admin API Surface

| | |
|---|---|
| **Status** | Draft — for review · created 2026-08-05 |
| **Scope** | The HTTP surface of `beevia-admin-api`: what exists today, and what "Beevia Admin Dashboard.md" specifies that does not exist yet |
| **Companion artifacts** | [`openapi.admin.yaml`](./openapi.admin.yaml) — implemented, **104 operations** · [`openapi.admin.proposed.yaml`](./openapi.admin.proposed.yaml) — designed but unbuilt, 18 operations |
| **Sibling RFC** | [`api-rfc.md`](./api-rfc.md) — the consumer API |
| **Sources** | `beevia-admin-api/src/**`, `beevia-db-schema/src/schema/*`, `Beevia Admin Dashboard.md` |
| **Base path** | `/api/v1`, with every business route further prefixed `/admin` |

> **Paths in this document.** Unless prefixed otherwise, `src/` refers to `beevia-admin-api/src/`. The service repositories are unmodified by this work.

---

## 1. Summary

`beevia-admin-api` is a **separate NestJS service** from the consumer API, sharing the database through the published `@drumbell-technologies/beevia-db-schema` package. It is **104 operations** across seventeen controllers, backing the admin dashboard specified in `Beevia Admin Dashboard.md`.

**Three of the spec's eight modules are built, a fourth opened on 2026-09-02** when the cross-module activity feed merged (§5.4a), **and a fifth opened on 2026-09-04** when transaction oversight and reconciliation landed (§3.9, §3.10, §5.2) — the first money-oversight surface this service has ever had. Module 5 widened again on **2026-09-06** with the wallets screen (§3.12), leaving flagging as its only unbuilt operation. **On 2026-09-08 a sixth module opened, and it is the one this RFC has called blocking since 5 August**: the `/admin/chats` module merged to `main` (§3.13), implementing Module 4 as the metadata-only Option A of §5.1 — no message content, and the first reader `conversation_reports` has ever had. **On 2026-09-09/10 a seventh opened**: the Reports screen merged (§3.14), giving Module 7 its first exportable dataset and taking this service from 42 to 47 operations in two days. **On 2026-09-17 Module 4 became a workflow and the E2EE question was answered** (§3.13, §5.1b): report detail and a review decision shipped, taking the service to 49 operations, and the consumer app was changed the same night so that a reporter can hand over the messages they chose to disclose — Option B of §5.1, which had waited since 5 August for exactly that consumer change. **On 2026-10-28 the service grew to 60 operations** with eleven Help & Support content routes (§3.15). That work is outside the spec's eight modules and was the first admin-api change in 20 days. **Later the same day it grew to 63** with the dispute queue (§3.16), the admin half of the consumer app's "Report an issue". **On 2026-11-03 it reached 69**: the nine-route support inbox replaced that queue (§3.16). **Later the same day it reached 72** with support hours and the disputed-transaction view. **On 2026-11-05 it reached 75**: a flat, searchable article list (§3.15) and the default card limits (§3.17). **On 2026-11-07 it reached 76** with a take-over route for the support inbox (§3.16). **On 2026-11-23 it reached 85** with status moderation (§3.18): nine routes for Status, a consumer feature that is in neither the PRD nor the dashboard spec, and the first place this service decrypts user content (§5.1c). **On 2026-12-02 it reached 93** (documented 2026-12-04): #35 gave status moderation a review step, five actions with written reasons, a two-person rule for account suspension, appeals and an append-only audit log, replacing the single `close` route with nine new ones (§3.18, §5.1c). The day before, #34 made suspending or deactivating a user close that user's open sockets as well as their sessions (§3.4). What exists is well-made: the permission model is more capable than the spec asked for, KYC values are masked by default with reveals logged, case notes are append-only, and account actions require a structured reason and land in a queryable history.

Against that, three findings need attention before this service is exposed to real staff:

| # | Finding | Severity |
|---|---|---|
| 1 | **No 2FA**, despite the spec making it mandatory. Email + password is the only barrier to an account that can read BVNs and suspend users. Also no lockout and no rate limiting on login. | **High** |
| 2 | **Guards are per-controller, not global.** A new controller that omits `@UseGuards(...)` is completely unauthenticated — not merely under-authorised. | **High** |
| 3 | **Module 4 (Trust & Safety) cannot be built as specified.** It asks the moderation queue to show "reported messages"; chat is end-to-end encrypted and the server holds no key. **Resolved in code across two dates** — Option A (metadata-only) on 2026-09-08, then Option B (reporter-disclosed messages) on both sides on 2026-09-17 (§3.13, §5.1a, §5.1b). The server still decrypts nothing. **The product decision is still recorded nowhere but the code**, and it is now a two-part decision rather than one. | ~~Blocking~~ → **Decided in code, still unrecorded** |

### Module coverage

| # | Spec module | State | Ops |
|---|---|---|---:|
| 1 | Authentication & Access Control | 🟡 **Partial** — login and invite work; **no 2FA** | 2 |
| 2 | Admin Account Management | ✅ **Built** — re-invite added 2026-09-08 | 4 |
| 3 | User Management & Support Tools | 🟡 **Partial** — no assisted PIN reset | 18 |
| 4 | Trust & Safety / Content Moderation | 🟡 **Option A merged 2026-09-08, Option B and the workflow 2026-09-17** (§3.13, §5.1b); not buildable *as written*. Now a workable queue — status, filter, detail, review decision — **and, since 2026-09-21, a dashboard that calls it** (`beevia-admin` `c1b0aeb`, §5.1b). Still no enforcement link and no prior-report history. **Status moderation (§3.18, 2026-11-23; 17 routes since 2026-12-02) is the same kind of work for a feature the spec does not have, and is not counted here.** It now has what this row still lacks for chat: prior-report history on the case and an enforcement link from the decision to the sanction | **6** |
| 5 | Transaction & Wallet Oversight | 🟡 **Partial** — feeds and reconciliation shipped 2026-09-04, wallets 2026-09-06, **the support inbox 2026-11-03, replacing the dispute queue** (§3.16); no flagging, no partner-balance comparison | **18** |
| 6 | Country & Feature Configuration | ⛔ **Not built** | 0 |
| 7 | Analytics & Reporting Dashboard | 🟡 **Partial** — activity feed, the landing-screen summary (2026-09-06) and **the Reports screen, merged 2026-09-09/10** (§3.14). Still no time-series analytics: four exportable datasets, no trend anywhere | **7** |
| 8 | Account Deletion Requests | ⛔ **Not built** | 0 |

Modules 3 and 2 being the built ones is the right call — user search and support tooling is what a support agent needs on day one, and admin account management is its prerequisite.

Module 5 opening is the notable change of 2026-09-04, and it did not arrive the way §6 sequenced it. It was placed in Phase 4, behind config and the deletion queue, on the reasoning that reconciliation was blocked on a partner statement API nobody had built. That dependency was simply resolved — the admin service grew its own Anchor adapter — and four operations shipped in a day. The sequencing advice below is left as written rather than retro-fitted, because the useful lesson is that the blocker was smaller than this RFC judged it to be.

---

## 2. Architecture

### 2.1 What was chosen

| Decision | Implementation |
|---|---|
| Codebase | **Separate repository** (`beevia-admin-api`) |
| Deployment | Separate service and port |
| Database | **Shared** via `@drumbell-technologies/beevia-db-schema` |
| Principal | Separate — `admins` table, not `users` |
| Token | Separate `type` claim (`admin_access`), **same signing secret** |

This is a reasonable shape. Extracting the schema into a package is what makes it defensible: the classic failure of splitting a fintech back office into its own service is ending up with two divergent definitions of the same money, and a shared schema package removes that at the data layer.

### 2.2 What the split does not cover

The package shares **tables**, not **behaviour**. `ResponseInterceptor`, `AllExceptionsFilter`, `ZodValidationPipe` and the pagination helper are duplicated source files in both repositories. They agree today because they were copied recently; nothing keeps them in step.

That is tolerable for presentation-layer code. It would **not** be tolerable for ledger operations — see §5.3, which is why the proposed transaction endpoints are read-and-annotate only.

---

## 3. Implemented surface

Auth legend: 🔓 public · 🔑 admin token · plus the `module:action` permission each route requires.

### 3.1 Admin Auth (2) — spec Module 1

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/admin/auth/login` | 🔓 | 🟡 Email + password. **No 2FA, no lockout, no rate limit, no password reset** |
| POST | `/admin/auth/accept-invite` | 🔓 | ✅ Invite token → set password → account becomes `active` |

Invite-only account creation is correct and matches the spec — there is no registration route.

### 3.2 Admin Accounts (4) — spec Module 2

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/accounts` | `admin_accounts:view` | ✅ Paginated; filter by search, access level, status |
| POST | `/admin/accounts/invite` | `admin_accounts:create` | ✅ Role assigned at invite time |
| POST | `/admin/accounts/{id}/reinvite` | `admin_accounts:create` | ✅ **Shipped 2026-09-08.** Re-issues the setup link for an account still `invited` |
| PATCH | `/admin/accounts/{id}` | `admin_accounts:edit` | ✅ Re-role and activate/deactivate — the immediate-revocation path the spec requires |

**Re-invite closes a real dead end.** The invite token has a fixed TTL; before this, an admin whose link expired had no path forward at all — the account was stuck in `invited`, the row could not be re-invited, and the only workaround was deleting and recreating it. Three details are worth carrying into the UI:

- **It invalidates the previous link.** The stored hash is replaced before the new mail goes out, so a forwarded or stale invite cannot be redeemed afterwards. This is the right default and it is also a support trap: telling a user "check your email again" after a resend means *the newest* one.
- **Only an `invited` account qualifies.** `active` and deactivated accounts both return `409 admin_not_invited`, distinguished only by the message text. A UI that reads the error code alone cannot tell "already set up" from "deactivated — reactivate instead", which are opposite next actions.
- **It records `admin_invited`, not a distinct action.** The `admin_action` enum has no `admin_reinvited` value, so a resend and a first invite are the same event type in `GET /admin/activity`; the summary string ("Re-invited …") and `metadata.resent: true` are the only discriminators. Reasonable — a schema release for one label is expensive — but any client counting invites from the feed will double-count resends.

### 3.3 Roles & Permissions (5) — beyond spec Module 1

| Method | Path | Permission |
|---|---|---|
| GET | `/admin/roles` | `roles_permissions:view` |
| GET | `/admin/roles/{id}` | `roles_permissions:view` |
| POST | `/admin/roles` | `roles_permissions:create` |
| PATCH | `/admin/roles/{id}` | `roles_permissions:edit` |
| POST | `/admin/roles/{id}/assign-admins` | `roles_permissions:manage` |

**The implementation is broader than the spec.** The spec describes three fixed roles — Support, Compliance, Super Admin. The code implements a **general role builder**: roles are database rows with a full 11-module × 7-action permission matrix (13 modules since `help_center` and `disputes` on 2026-10-28, §3.15, §3.16; 14 since `statuses` on 2026-11-23, §3.18), and the three named roles become seed data rather than a constraint.

This is a defensible trade — a fixed enum would have needed a migration for every new role — but it has consequences worth stating:

- **The spec's guarantees are now conventions.** "Support cannot view KYC detail" is true only while nobody ticks `kyc:view` on the Support role. Nothing in the code enforces the spec's role boundaries.
- **`access_level` (`full` / `limited` / `read_only`) is derived, never stored**, from the permission matrix. Good — one source of truth. But it means the dashboard's role labels are computed, not authoritative.
- **A role with no permission rows is vacuously `read_only`**, the safest default. Deliberate, and documented in `views.ts`.

Recommendation: seed the three spec roles and add a test asserting their permission matrices match the spec table, so drift is caught rather than discovered.

### 3.4 User Management (10) — spec Module 3

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/users` | `users:view` | ✅ Rich filters: country, account type, status, verification, wallet, join window |
| GET | `/admin/users/export` | `users:**export**` | ✅ CSV. Correctly gated behind a distinct action, not `view` |
| GET | `/admin/users/recent-searches` | `users:view` | ✅ Per-admin |
| POST | `/admin/users/recent-searches` | `users:view` | ✅ |
| GET | `/admin/users/{id}` | `users:view` | ✅ Verification detail deliberately excluded — see §4.4 |
| GET | `/admin/users/{id}/actions` | `users:view` | ✅ Lifecycle audit trail |
| POST | `/admin/users/{id}/suspend` | `users:edit` | ✅ Structured reason required; revokes every live session. **Since 2026-12-01 (#34) it also closes the user's open sockets** |
| POST | `/admin/users/{id}/restrict` | `users:edit` | ✅ Softer sanction; sessions and sockets deliberately left alone. The phone is told (`account.status`) since #34 |
| POST | `/admin/users/{id}/activate` | `users:edit` | ✅ Also the **restore** for a deactivated account |
| POST | `/admin/users/{id}/deactivate` | `users:**delete**` | ✅ The admin delete — reversible, separately gated. Closes open sockets since #34 |

The `suspend`/`deactivate` permission split is a good detail: a role can be allowed to suspend without being allowed to terminate.

**2026-12-01, `beevia-admin-api` #34 (`1386cb4`): a suspension now reaches a socket that was already open.** Revoking sessions (§3.4a, point 2) did not touch a socket authenticated at connect, and the commit records that in a live test a suspended user kept using theirs, payment events included. After the status change commits, `UserActionsService.apply` now calls `SupportRealtimeService.accountStatusToUser`: it emits `account.status` with `{ status }` to the room `user:<id>` and, for `suspended` and `deactivated`, calls `disconnectSockets(true)` on that room. The sockets belong to the consumer API; the call reaches them through the Socket.IO Redis adapter both services share, which is the path support replies already use. `restrict` and `activate` send the event and close nothing. `deleted` is not an admin action (these routes answer `409 user_deleted`); the consumer API closes sockets itself on self-deletion (`account-deletion.service.ts`). No route, request or response changed, so the audit could not see it. Three limits, all read from the code: the emit is after the commit and best-effort, so a failure is not reported and nothing retries; before the gateway has started, `accountStatusToUser` sends nothing; and no `beevia-mobile` branch on the remote (`main`, `feat-forget-pin-fixes`, `feat-status-delete-account`) has a handler for `account.status`, so today the phone sees only a dropped connection. **2026-12-11:** both branches are now on `main` (`beevia-mobile` #73, `7bd7047`) and there is still no handler.

#### 3.4a The delete semantics — shipped 2026-08-06, first documented 2026-09-02

**Read the two dates.** Everything in this subsection has been on `beevia-admin-api` `main` since 6 August (commits `689acc4`, `c242320`, `e1c1f66`). None of it was in this spec until 2 September — **27 days**, during which `openapi.admin.yaml` described a contract the service had stopped honouring. Nothing caught it: the audit compares *route inventories* between code and spec, and not one route was added, removed or renamed. See the note at the end of this subsection.

Three related changes landed together, and they are worth reading as one design rather than three fixes:

1. **`deactivate` no longer routes into the consumer's erasure pipeline.** It previously moved the account to `deleting` — the same status `DELETE /users/me` uses — so an admin ending an account handed it to a job that scrubs PII and recycles the phone number. It now moves to a distinct `deactivated` status and destroys nothing, which is what makes `activate` a genuine restore. The two paths had been conflated since the service was written; separating them is the right call, because an admin action taken in error was previously unrecoverable.
2. **Ending access now ends the sessions.** `suspend` and `deactivate` revoke every live session in the same transaction as the status change, and report the count as `sessions_revoked`. Previously a suspended user kept working until their access token expired — the sanction was advisory for the length of a token lifetime. `restrict` pointedly does not revoke, because a restricted user is meant to keep using the app.
3. **Ended accounts leave the default list.** `GET /admin/users` excludes `deactivated` and `deleted` unless `includeEnded=true` or `accountStatus` names one explicitly, which makes `accountStatus=deactivated` the restore queue with no new endpoint.

Two further changes from the same 6 August batch were equally undocumented: `GET /admin/users` gained the `includeEnded` filter and learned to accept a bare `YYYY-MM-DD` on `joinedFrom`/`joinedTo` (widening the `To` bound to end-of-day, so the named day is included rather than silently dropped), and the shared pagination cap rose from 100 to 500 for roles and admin accounts — but *not* for users, which keeps its own 100. The spec's single shared `Limit` parameter could no longer describe both; it is now `Limit` (users) and `ConfigLimit` (roles, admin accounts).

**A fourth defect was found and fixed alongside them, and it is the worst of the set.** The four action endpoints have always returned the *transition* — `user_id`, `action`, `previous_status`, `status`, `reason`, `at`, and since 6 August `sessions_revoked` — but `openapi.admin.yaml` documented their `200` as an `AdminUserAction` history row (`id`, `note`, `performed_by`, `created_at`). Every field but `action` differed, and this one was wrong from the day the spec was written, not merely stale. A client generated from it would have read `created_at` off a body that has never carried one. The response is now a distinct `AdminUserActionResult` schema.

**What this says about the audit.** Four contract changes and one original error survived roughly nineteen consecutive daily runs, all reported clean, because every one of them lives *inside* an operation: a response body, a query parameter, an enum value, a status code. The route-level diff is a genuinely useful check and it is not the check that would have caught any of this. The cheapest real fix is for the service to publish its generated OpenAPI document — `main.ts` already builds one with `SwaggerModule.createDocument` — and for the audit to diff *that* against these files, instead of inferring the surface from controller decorators.

### 3.5 KYC Review (6) — spec Module 3

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/users/{id}/verification` | `kyc:view` | ✅ All checks, **values masked** |
| GET | `/admin/users/{id}/verification/{type}/unmask` | `kyc:view` | ✅ **Logged with the admin id** |
| POST | `.../{type}/approve` | `kyc:**approve**` | ✅ |
| POST | `.../{type}/reject` | `kyc:approve` | ✅ |
| POST | `.../{type}/request-reverification` | `kyc:edit` | ✅ |
| POST | `.../{type}/reset` | `kyc:**manage**` | ✅ Most destructive; highest permission |

This is the best-designed part of the service. Masking by default, treating a *reveal* as an auditable event in its own right ("looking at someone's BVN is itself an event"), and escalating the permission with the destructiveness of the action are all correct instincts, applied consistently.

**Gap (2026-12-08): the NIN and its grace period are invisible here.** `beevia-api` now decides who may move money from `nin_verified_at` and `kyc_grace_until` (`api-rfc.md` §5.30). This service reads neither. The five checks above do not include the NIN, and `kyc_level` in the verification view is not the tier the consumer API applies. A frozen account can therefore read as verified, and no route lists who has lapsed or is about to. See `suggestions.md` §4.22.

### 3.6 Case Notes (2) — spec Module 3

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/users/{id}/case-notes` | `users:view` | ✅ Newest first, author resolved |
| POST | `/admin/users/{id}/case-notes` | `users:create` | ✅ **Append-only** — never edited or deleted |

Append-only is the right model for a compliance record.

### 3.7 Platform (1)

`GET /` — liveness. Same limitation as the consumer API: a static string that stays 200 with Postgres down.

### 3.8 Admin Activity (1) — spec Module 7

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/activity` | *(none — filtered per viewer)* | ✅ Merged 2026-09-02. Cursor-paginated cross-module event feed |

Merged from `BVA-1226` and moved out of the proposed spec (§5.4a). Two properties make it unlike every other operation in this service, and both are deliberate:

- **No `@RequirePermission`.** Any authenticated admin may call it; the service resolves the caller's viewable modules and filters rows in SQL, returning an empty list — not a 403 — to an admin entitled to nothing. That is the right shape for a feed, but it moves access control off the route decorator and into the service, so a reviewer checking authorisation by reading controllers will not see it. It is also the one route where an `@UseGuards` omission (§4.2) would be hardest to notice, since "no permission declared" is its normal state.
- **Cursor pagination** (`before` / `next_cursor`) where every other list operation is page-based. Defensible for an append-only feed; worth being a decision rather than an accident.

Events are appended by the producing module inside that module's own transaction, so the feed cannot record a change that rolled back nor miss one that committed. That is the correct construction and it is rarer than it should be.

**"Cross-module" currently means three modules of eleven.** Only `users` (status changes), `roles_permissions` (role assignment) and `admin_accounts` (invite, deactivate, reactivate) write to it. Nothing from money, KYC, chats or reports appends, and those are the modules an oversight feed exists for. The table and the `record()` call site are cheap to extend; until they are, the console's home feed shows admin housekeeping rather than platform activity.

### 3.9 Transactions (2) — spec Module 5, shipped 2026-09-04

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/transactions` | `transactions:view` | Platform-wide ledger feed, newest first, page-based |
| GET | `/admin/transactions/users/{userId}` | `transactions:view` | One user's statement across all their wallets |

Both read the ledger directly, which is the right source: every balance change in the product flows through `ledger_entries`, so this is complete by construction rather than by assembling per-feature histories.

Three contract facts a client needs and cannot guess:

- **A two-sided flow is two rows.** A peer transfer appears as the sender's debit and the recipient's credit, each attributed to its own user. The row count is therefore not the transaction count, and a naive "total transfers today" over this feed double-counts.
- **System and escrow wallets are excluded** by the inner join to `users`. That is correct for a customer-money feed and it means the feed cannot be used to audit the platform's own float — Module 5's wallet-detail operation, still proposed, is where that would live.
- **`direction` is relative to the row's user**, not to Beevia.

**The per-user route shipped at a different path from its proposal** — `/admin/transactions/users/{userId}`, not `/admin/users/{id}/transactions`. Every other user-scoped operation in this service hangs off `/admin/users/{id}`; these two nest the user under the resource instead. Both readings are defensible and the split is now permanent in client code, so it is recorded here rather than argued: **the service has two conventions for user-scoped routes.**

### 3.10 Reconciliation (2) — spec Module 5, shipped 2026-09-04

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/reconciliation/pool` | `transactions:view` | Σ user NGN ledger vs the pooled FBO balance |
| GET | `/admin/reconciliation/users/{userId}` | `transactions:view` | One user's Anchor-rail ledger vs Anchor's own transactions |

Report-only — neither writes to the ledger, which is the constraint §2.2 exists to protect, honoured here without being asked.

**The unmet dependency this RFC flagged (§5.2, and the proposed spec's own note) is resolved.** Both said reconciliation needed "a statement or balance-report call on the partner adapter, which does not exist in either service today". The admin service grew one: `AnchorService.listAccountTransactions` and `getAccountBalanceKobo` on its own copy of the adapter. That closes the gap and widens §4.5 — the duplicated-code finding now covers a provider integration, not just presentation-layer files.

What makes the implementation worth trusting is that it is honest about its own limits, in the response rather than only in comments:

- **Scope is narrow by construction.** Only deposits and NIP payouts have an Anchor counterpart; internal transfers, escrow, fees and Paystack top-ups are excluded up front so they cannot false-flag as missing.
- **Match confidence differs by rail and is disclosed.** Payouts correlate exactly on Anchor's `transfer.id`. Deposits carry a `payment.id` this service does not store, so they fall back to amount + direction + a 10-minute window — and the response's `notes` says an unmatched deposit may be a real gap or a near-duplicate rather than declaring a match.
- **Money is compared in integer kobo**, formatted to naira only for display.

Two things to watch, neither a defect today:

1. **`status: not_configured` is returned with `solvent: false`.** That means "unknown", not "insolvent". A dashboard binding a red/green badge to `solvent` will show an unconfigured pool as a solvency failure. Read `status` first.
2. **The per-user balance check assumes the user's own VBA holds their money.** It compares the wallet balance against Anchor's `balance_after` on the newest transaction in *that* account. The consumer API's treasury change, merged the same day, sweeps deposits out of individual VBAs into the pool — so once `ANCHOR_POOL_ACCOUNT_ID` is set, a fully-reconciled user's VBA reads near zero while their ledger balance does not, and `balance_matches` goes false for everyone. The pool endpoint is the aggregate answer to this, and the per-user balance line will need to stop being a straight equality. **The two commits landed within half an hour of each other in different repositories**, which is exactly the kind of cross-service interaction no single-repo review catches.

---

### 3.11 Dashboard (1) — spec Module 7, shipped 2026-09-06

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/dashboard` | `dashboard:view` | Every landing-screen metric in one payload |

One endpoint backing the whole console landing screen: user counts (total, active, new today/7d/30d, split by onboarding path and account status), the KYC review queue, transaction counts and volume for today and the last 7 days plus volume by ledger type over 30 days, pending payouts, treasury solvency, and admin-account counts.

The shape is the right one for a dashboard. A handful of parallel `COUNT`/`SUM` queries in a single `Promise.all`, no schema change, no new tables, and the treasury tile reuses `ReconciliationService.reconcilePool()` rather than duplicating the solvency logic — so there is exactly one definition of "solvent" in the service. `dashboard` was already a value in `adminModuleEnum`, so the permission is seedable without a migration.

Three contract facts worth stating:

- **"Volume" is gross value moved, not net position.** It sums the ledger's credit legs, so a peer transfer contributes its full amount once. That is the right definition for a dashboard tile and the wrong one for a balance sheet.
- **`by_type_this_month` is an open map**, keyed by ledger transaction type. New ledger types appear as new keys with no spec change — which is deliberate, and means a client must not exhaustively switch on the keys.
- **Nothing is cached.** Every call recomputes, and `generated_at` is the moment of the call. Fine at current volume; the 30-day group-by is the line that will need an index or a materialised rollup first.

**It inherits §3.10's `solvent` trap and puts it on the landing screen.** `treasury.solvent` is `false` whenever the pool is unconfigured, which means *unknown*, not insolvent. §3.10 flagged this as something "a dashboard binding a red/green badge to `solvent`" would get wrong; that dashboard is now specified, and the payload does expose `configured` alongside so the client can distinguish the two. The remaining risk is entirely on the front end reading `solvent` without reading `configured` — which is worth saying to whoever builds the tile, because the naming does not steer them to it.

One inconsistency to note for whoever writes the client: `dashboard.types.ts` documents `configured` with the comment "null when `ANCHOR_POOL_ACCOUNT_ID` is unset", but the field is typed `boolean` and the implementation sets it to `pool.status !== 'not_configured'`. The comment describes `pool_balance_ngn`, not `configured`. The implementation is correct; the comment is stale.

### 3.12 Wallets (2) — spec Module 5, shipped 2026-09-06

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/wallets` | `wallets:view` | Platform summary + filterable, paginated wallet list |
| GET | `/admin/wallets/users/{userId}` | `wallets:view` | One user's wallets across every currency |

The money-shaped counterpart to `GET /admin/users`: where that list answers "who is this person", this one answers "where is the money". A user holding three currency wallets is one row there and three rows here. Both endpoints exclude `wallet_type = 'user'`'s complement — the platform's own fee, escrow and card wallets — so the totals are customer liability rather than the platform's balance sheet. `wallets` was already a value in `adminModuleEnum`, so like `dashboard` the permission seeds without a migration.

Four contract facts worth stating:

- **The summary ignores the query's filters.** `total_wallets`, `by_currency` and `by_status` are computed over every user wallet regardless of `currency`, `status` or `search`. This is deliberate — a "total held" tile should not move as the operator pages — but it is the single most likely thing to be read as a bug by whoever binds the two together. Say it in the UI, not just the spec.
- **`by_status` is a sparse map.** A status with no wallets is absent, not zero. A client that assumes four keys will render `undefined`.
- **`search` matches the owner, not the wallet** — display name, first/last name, username, email or phone, case-insensitively. There is no way to look a wallet up by its own id or by account number, which is the lookup a support call actually starts from ("a transfer went to 9901234567").
- **Balances are presentation values.** `money()` rounds the ledger's scale-8 value to 2 decimals. Summing the displayed column will not reproduce `total_balance`, and neither is a reconciliation input; §3.10 remains the authoritative comparison.

**One `N+1`-shaped edge.** `listWallets` fetches VBAs for the page's users in a single `inArray` query, which is right. `listForUser` instead loads *every* currency and *every* VBA for the user and joins in memory — fine at a handful of rows, and worth remembering only if a user can ever hold many wallets.

**What it does not do is the reason it was proposed.** The retired proposal asked for the ledger balance shown *alongside the partner-reported balance*, with an `in_sync` flag, so a per-wallet mismatch was visible without a reconciliation run. The shipped row carries the ledger balance only. That gap is now the substantive one in Module 5 — see §6.3.

### 3.13 Chats (6) — spec Module 4, shipped 2026-09-08, completed as a workflow 2026-09-17

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/chats` | `chats:view` | Conversations list; filters `type`, `reportedOnly`, `search` |
| GET | `/admin/chats/reports` | `chats:view` | The moderation queue — reporter, reason, conversation, newest first; `status` filter and moderation state added 2026-09-17 |
| GET | `/admin/chats/reports/{reportId}` | `chats:view` | **Shipped 2026-09-17.** One report: reporter, participants, reason, review decision, and the messages the reporter disclosed |
| PATCH | `/admin/chats/reports/{reportId}` | `chats:edit` | **Shipped 2026-09-17.** Records `reviewed` / `actioned` / `dismissed` with an optional note |
| GET | `/admin/chats/users/{userId}` | `chats:view` | A user's conversations plus both directions of their block graph |
| GET | `/admin/chats/{conversationId}` | `chats:view` | Conversation detail — metadata, participants, its reports |

**This is the module §5.1 has called unbuildable since 5 August, built the way §5.1 recommended.** The spec asks the moderation queue to show "reported messages"; chat is E2EE and the server holds no key. Rather than fake it or stall, the module implements Option A — metadata only. The constraint is honoured explicitly, not incidentally: the controller docstring reads *"Chat is end-to-end encrypted, so these endpoints serve metadata + moderation only — never message content"*, and every operation description repeats it. There is no field anywhere in the module for message text, and none should ever be added.

`chats` was already a value in `adminModuleEnum`, so — like `dashboard` and `wallets` — the permission seeds without a migration.

**`GET /admin/chats/reports` is the first reader `conversation_reports` has ever had.** §5.1 has noted since 5 August that the consumer app's `POST /conversations/{id}/report` writes to that table and nothing reads it, so reports accumulated unreviewed. That is now false, which is the single most consequential line in this section.

Six contract facts:

- ~~**It is a queue, not a workflow.**~~ **Closed 2026-09-17.** Reports now carry a `status` (`pending` / `reviewed` / `actioned` / `dismissed`), the list filters on it, and `PATCH /admin/chats/reports/{reportId}` records a decision with a note. Two details are better than the proposal asked for: `pending` cannot be set back, so "somebody already looked" is not erasable; and `review` is `null` rather than an object of nulls until someone has looked, which is the difference a queue actually reads on. Re-reviewing is allowed on purpose and both decisions stay in the activity feed. The feed entry targets the *report*, not the reporter — pointing it at the person who filed would read as an action taken against them.
- **Acting on a report is still disconnected from the report** — the one part of the gap 2026-09-17 did not close. The account actions exist (`suspend`, `restrict`, §3.4) but nothing links a report to the action taken on it, so `actioned` asserts that something was done without recording what. "What did we do about this?" remains unanswerable from the API, and the `admin_activity` feed still records the suspension without the report that prompted it. Tracked in §6.3; the proposed `POST /admin/chats/reports/{reportId}/resolve` is kept in `openapi.admin.proposed.yaml` for this half alone.
- **`message_count` is stored, not derived, and that is the right call.** The count is written on the report when it is filed rather than counted from the disclosed rows, so deleting a message later cannot quietly change what the reporter consented to hand over. The reverse — a count that drifts down as evidence disappears — would be an audit trail that edits itself.
- **The only message content in the admin API is on the detail route, and the reporter put it there.** `GET /admin/chats/reports/{reportId}` returns `messages`: plaintext the reporter could already read on their own device and chose to disclose. The server decrypts nothing, and nothing is captured from a conversation nobody reported. Ordering is the reporter's submitted order, not `sent_at`, because `sent_at` is optional and several messages can share one — so it cannot be trusted to order an exchange a moderator has to read. A sender whose account is since gone comes back as `null` rather than dropping their message out of the evidence.
- **The counters are correlated sub-selects, one per row.** `participant_count` excludes members who left, `message_count` excludes soft-deleted messages, `report_count` counts everything. Three sub-selects × page size, plus a separate `count(*)`; fine at current volume, and the first thing to watch when the conversations table grows, because the list has no index-friendly ordering path — it sorts on `last_message_at desc nulls last`.
- **`search` scans participants via an `exists` sub-query** matching six user columns with `ilike '%term%'`. Leading-wildcard matching cannot use a b-tree index; this is the same pattern as the users list and will need the same attention at the same time.

**Route ordering is correct and load-bearing.** `@Get('reports')` and both `reports/:reportId` handlers are declared before `@Get('users/:userId')` and `@Get(':conversationId')`, so `/admin/chats/reports` resolves to the queue and `/admin/chats/reports/{id}` to a report rather than to a conversation. The 2026-09-17 additions were inserted in the right place, which is worth recording because the next person adding a route here has two ordering constraints to preserve rather than one. Reordering those two methods silently turns the moderation queue into a 404 for a conversation named `reports` — worth a comment in the controller more than a note here.

**The block graph is the quietly good part.** `GET /admin/chats/users/{userId}` returns both who the user blocked and who blocked them. A harassment complaint reads very differently depending on which direction the blocks point, and neither direction is visible anywhere else in the admin API.

### 3.14 Reports (5) — spec Module 7, shipped 2026-09-09/10

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/reports/types` | `reports:view` | The catalogue — four types, each carrying its own columns and filter options |
| POST | `/admin/reports` | `reports:create` | Records the request and returns `queued`; generation is asynchronous |
| GET | `/admin/reports` | `reports:view` | Run history, newest first. **The team's, not the caller's** — `mine=true` narrows it |
| GET | `/admin/reports/{id}` | `reports:view` | Status, then the preview: columns, first 50 rows, totals, breakdowns |
| GET | `/admin/reports/{id}/download` | `reports:**export**` | The stored CSV, byte for byte. A *different* permission from viewing it |

Merged as `434d5e6` (2026-09-09 23:02 UTC), then extended twice on 2026-09-10 — `da01324` turned the admin-actions report into a real audit trail, `4f3df97` made the signups report answer verification outcomes. Roughly 2,400 lines across the three, each with its own `.spec.ts` and each adding its Postman folder in the same commit.

**A "report" here is an exported dataset, not a complaint about a user.** That second meaning already lives at `GET /admin/chats/reports` (§3.13). The two collided at `/admin/reports` and this one took the path — see §5.4b.

Four report types ship: `user_signups`, `transactions`, `kyc_verifications`, `admin_activity`.

**The catalogue drives the form.** `GET /admin/reports/types` returns each type's columns and each filter's allowed options, so the parameter screen is rendered from the response rather than hard-coded per report. Adding a report type is a server change with no client release — the best structural decision in the module, and the reason the three commits could each add a type without touching the shell.

Four contract facts worth carrying into the client:

- **Generation is in-process, not queued.** `POST` returns immediately and the run is a detached `void this.run(...)` in the same Node process. There is no worker and no job table beyond the report row itself. It is handled honestly at the edges — a restart sweeps every `queued`/`generating` row to `failed` at boot with a message telling the operator to re-run it, rather than leaving a spinner that never resolves — but it does mean several concurrent 50,000-row reports compete with live request handling in one process.
- **Truncation is reported, not silent.** The row cap is 50,000 and `truncated` says when it was hit. Worth naming explicitly because it is the **opposite** of the reconciliation caps (§6.3), where exceeding 500 payouts / 1,000 ledger rows produces wrong output with no signal. Same team, same service, two weeks apart — the newer pattern is the right one and reconciliation should adopt it.
- **The CSV is stored, and never recomputed.** `content` is a column on `admin_reports`, so a report downloaded next month is byte-for-byte the file generated today even if the underlying rows have moved. That is the correct choice for an audit artifact. It also means the table grows without bound: a 50,000-row CSV per run, no retention policy, no size cap on the column. Nothing to fix today; something to have decided before someone schedules a monthly export.
- **`409 report_not_ready` covers two opposite situations** — still generating (retry) and failed (regenerate) — distinguished only by the message text. This is the third operation in this service to overload one status code that way, after `409 admin_not_invited` (§3.2). `status` on the report is the reliable discriminator; the client should branch on it rather than on the error code.

**One access-control gap, and it is the finding in this section.** The output of a report is scoped to what the *requesting* admin may see — `viewableModules` is resolved at request time so a mid-run role change cannot widen it. That scoping is applied at generation and **never re-applied at read.** `GET /admin/reports/{id}` and `/download` require only `reports:view` / `reports:export`; neither checks who requested the report. So an admin whose role sees one module can open, preview and download an `admin_activity` report generated by an admin who sees all of them, and read the rows their own role would have excluded. The history is team-wide by design (`mine=false` is the default), so those reports are not merely reachable — they are listed. See §6.3.

Two smaller notes. The `admin_activity` report is the only one of the four that is module-scoped at all; the other three are gated by the `reports` permission alone, which is defensible but should be a decision rather than an omission. And `4f3df97` folded the Users list's verification rule into one place — the SQL filter had a hardcoded `5` while the TypeScript counted off `KYC_CHECK_ORDER`; both now count off `KYC_CHECK_ORDER`. No behaviour changes today, because there are five checks. It is a latent-drift fix, and it is the kind that is invisible until a sixth check is added.

### 3.15 Help & Support content (12): outside the spec, shipped 2026-10-28

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/help/categories` | `help_center:view` | Drafts included; `article_count` and `published_article_count` |
| POST | `/admin/help/categories` | `help_center:create` | Appended at the end; draft unless `published` |
| PATCH | `/admin/help/categories/{id}` | `help_center:edit` | Slug, icon, title (per `locale`), publish state |
| POST | `/admin/help/categories/reorder` | `help_center:edit` | Ordered id list, one transaction |
| DELETE | `/admin/help/categories/{id}` | `help_center:delete` | `409 category_not_empty` while it holds articles |
| GET | `/admin/help/categories/{id}/articles` | `help_center:view` | Titles only, drafts included |
| POST | `/admin/help/categories/{id}/articles/reorder` | `help_center:edit` | Ids from another category are refused |
| GET | `/admin/help/articles` | `help_center:view` | **New 2026-11-05 (#29).** Every article across categories, paged, with `helpful` / `not_helpful`. `search`, `categoryId`, `published`, `untranslated`, `sort` (`position`, `recent`, `most_unhelpful`, `most_helpful`), `locale` |
| GET | `/admin/help/articles/{id}` | `help_center:view` | Markdown body plus `helpful` / `not_helpful` counts |
| POST | `/admin/help/articles` | `help_center:create` | Draft unless `published` |
| PATCH | `/admin/help/articles/{id}` | `help_center:edit` | A new `categoryId` moves the article to the end of that category |
| DELETE | `/admin/help/articles/{id}` | `help_center:delete` | Cascades translations and votes |

`beevia-admin-api` #23 (`437cb68`, merged 28 Oct 13:19 UTC) backs the content the consumer API's `/help/*` serves (`api-rfc.md` §5.17). It is guarded at controller level (`AdminAuthGuard` + `PermissionGuard`, so §4.2 is respected). Sprint 1002 tracks it under the unassigned Story `BVA-I351` *Admin Dashboard: FAQ Content Management* (API task `I352`). There is no dashboard UI for it: `beevia-admin` has no help or FAQ route (still true on 2026-11-02; `64304ef` added support screens, not FAQ ones).

Three things to know before anyone uses it:

- **No role can call it yet.** db-schema v0.0.44 adds `help_center` to the `admin_module` enum, but its migration grants it to no role, and `PermissionGuard` has no super-admin bypass. Someone with `roles_permissions:edit` must tick `help_center` on a role first. Until then, every route here returns `403 insufficient_permission`. **Corrected 2026-12-04: this holds for every role except `Super Admin`. See the seeding note in §3.18.**
- **Reorder does not enforce "the whole list".** The route says to send every id. The code only checks that each id sent exists and is not duplicated. A partial list renumbers those ids from 0 and leaves the others in place, so two rows can share a position (`suggestions.md` §4.10).
- **The admin views are English-only.** Lists and article reads hard-code `en-US`. Writes accept a `locale`, but nothing reads a non-English title back. The route text says `category_id`, but the validator reads `categoryId` (`openapi.admin.yaml` documents the real key).

### 3.16 Support inbox (13): spec Module 5, shipped 2026-11-03

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/support/conversations` | `disputes:view` | **No `status` means the working queue** (`queued` + `in_progress`). Oldest handover first. Filters are camelCase: `kind`, `assignedTo`, `reasonCode`, `topic`, `search`, `sort` |
| GET | `/admin/support/conversations/{id}` | `disputes:view` | Messages, the transaction snapshot, `assistant_summary`. Opening it marks it read for that agent |
| GET | `/admin/support/conversations/{id}/transaction` | `disputes:view` | **New 2026-11-03.** Snapshot beside the live row. **Peer payments are not looked up**, so they read `live: null` |
| POST | `/admin/support/conversations/{id}/claim` | `disputes:edit` | One conditional `UPDATE`; the loser gets `409 already_claimed` naming the holder. **Since 2026-11-07 a thread the assistant holds returns `409 with_assistant`: take it over instead** |
| POST | `/admin/support/conversations/{id}/take-over` | `disputes:edit` | **New 2026-11-07 (#31).** For a thread the assistant still holds (`with_assistant`): yours and `in_progress` at once, in one conditional `UPDATE`. The assistant signs off to the user and writes a handover note through a BullMQ queue (`support-takeover`) that `beevia-api` #103 consumes; if Redis cannot take the job in 5 s, a plain note is posted instead. `409 not_with_assistant` if it was already handed over, `already_claimed`, `conversation_closed` |
| POST | `/admin/support/conversations/{id}/assign` | `disputes:edit` | Any admin, including a reassign. **Since 2026-11-07, assigning a thread the assistant holds runs the same takeover** |
| POST | `/admin/support/conversations/{id}/messages` | `disputes:edit` | Text only; `403 not_assigned` unless you hold it |
| PATCH | `/admin/support/conversations/{id}/status` | `disputes:edit` | `resolved` needs `resolutionNote` and is final. **Moves no money.** `in_progress` on a thread the assistant holds is `409 with_assistant` since 2026-11-07 |
| GET | `/admin/support/agents` | `disputes:view` | Active admins, availability, open load |
| GET | `/admin/support/me/availability` | `disputes:view` | Your own, plus what you hold |
| PUT | `/admin/support/me/availability` | `disputes:edit` | Go on or off duty |
| GET | `/admin/support/hours` | `disputes:view` | **New 2026-11-03.** Always seven days from Sunday |
| PUT | `/admin/support/hours` | `disputes:edit` | **New 2026-11-03.** Replaces the whole week in one transaction. `timezone` is not checked against real zones |

`beevia-admin-api` #25 (`815010a`, merged 3 Nov 13:40 UTC), #27 and #26 build the contract in `beevia-admin/docs/hs7-support-inbox-api-contract.md`, with three stated differences: one status vocabulary (`with_assistant`, `queued`, `in_progress`, `resolved`), `assistant_summary` instead of `triage_context`, and `data` + `meta` instead of `{conversations, pagination}`. **`/admin/disputes*` (#24, 28 Oct) is gone**, because schema migration 0042 dropped its table; the schema commit records that the table had zero rows. A Socket.IO gateway on the same Redis as the consumer API pushes inbox events and carries an agent's reply to the phone. 321 tests are reported by the commit; nothing was run here.

Things to know (`suggestions.md` §4.12, §5.16):

- **No role can call it yet.** `disputes` is still granted to no role by any migration or seed. **Corrected 2026-12-04: the seed does grant it to `Super Admin`, and a workflow runs the seed. See the seeding note in §3.18.**
- **The dashboard does not use it.** `beevia-admin` still defaults to its mock, and switching the flag would fail on the response shape, statuses and filter names (`suggestions.md` §5.16).
- **"Logged" means an application log line.** `this.logger.log` records who opened a thread, not a queryable audit row.
- **The socket has no permission check.** Any active admin joins the inbox room. Events carry ids and row summaries.
- **`/support/triage-config` has no server, and now will not get one.** #28 builds only its out-of-hours half as `/admin/support/hours`. `beevia-db-schema` #29 dropped `support_flows` and `flow_state`, since the assistant replaced the scripted triage.
- **Two list filters from #28 misbehave** (`suggestions.md` §4.13). `transactionType` can only match `payment`, and that value escapes the other filters. `unreadOnly` filters after paging, so `meta.total` overstates and pages run short.
- **Assign does not check the agent is active.**

### 3.17 Settings (2): outside the spec, shipped 2026-11-05

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/settings/card-limits` | `system_settings:view` | The daily and monthly funding limits a card without its own is held to; `updated_by`, `updated_at` |
| PUT | `/admin/settings/card-limits` | `system_settings:edit` | **Replaces both in one save.** Positive naira, at most 2 decimals, or `null` for none; daily may not exceed monthly. Applies at once to every card without a limit of its own |

`beevia-admin-api` #30 (merged 5 Nov 14:57 UTC) over `beevia-db-schema` #31 (v0.0.50, `card_settings`, one row). It is guarded at controller level. The consumer API reads the row on every funding attempt and every limits read (`api-rfc.md` §5.21). **Migration 0050 seeds NGN 500,000 for both windows**, so the default is live for every card from deploy.

- **Unlike `help_center` and `disputes`, `system_settings` has existed since v0.0.20**, and the seed script grants every module to the Super Admin role. A Super Admin created by it can probably call these routes already. Whether production's role was seeded before or after that is not visible here. **2026-12-04: the seed re-runs after every schema release (§3.18), so the order no longer matters.**
- **It caps funding, not merchant spending**, and the route text says so: the provider has no spend controls (`suggestions.md` §4.13).
- **No audit row.** `updated_by` and `updated_at` record only the last change; there is no history of what the default was before, and the admin activity feed does not see it.
- **Nothing in `beevia-admin` calls it.** Its `/settings` page is a one-line placeholder.
- This is not Module 6 (country and feature configuration), which stays unbuilt.

---

### 3.18 Status moderation (17): Trust & Safety for a feature the spec does not have, shipped 2026-11-23, widened 2026-12-02

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/statuses/reports` | `statuses:view` | The queue. Cases still to decide first: auto-hidden on top, then urgent, then by deadline. **Since 2026-12-02** `state` takes `in_review`, and rows carry `received_at`, `time_left_seconds`, `auto_hidden`, `assigned_to`, `pending_approval` and the appeal |
| GET | `/admin/statuses/reports/{caseId}` | `statuses:view` | The reports and the evidence, **decrypted here with the key a reporter handed over**. **Since 2026-12-02 each read of readable evidence is written to the audit log**, and the case carries `poster_history`, `actions`, `approval_request`, `appeal` and `rights` |
| GET | `/admin/statuses/reports/{caseId}/evidence/media` | `statuses:view` | The reported photo or video, decrypted and streamed. Not enveloped. `410` after retention, `503` without the `S3_*` settings. **Each fetch is audited since 2026-12-02** |
| POST | `/admin/statuses/reports/{caseId}/review` | `statuses:edit` | **New 2026-12-02.** Moves the case to `in_review`, assigned to the caller. Takes over someone else's. `409` once closed |
| POST | `/admin/statuses/reports/{caseId}/actions` | `statuses:edit` | **New 2026-12-02, replaces `/close`.** `dismiss`, `remove_status`, `warn_poster`, `suspend_posting` or `suspend_account`, each with a written `reason`; all but `dismiss` need `policyReason`. `suspend_account` only files a request. `409 case_already_closed`, `approval_pending` |
| GET | `/admin/statuses/reports/{caseId}/audit` | `statuses:view` | **New 2026-12-02.** The case's audit log, oldest first, not paged |
| GET | `/admin/statuses/approvals` | `statuses:view` | **New 2026-12-02.** Account suspensions waiting for a second reviewer, oldest first, not paged |
| POST | `/admin/statuses/approvals/{actionId}/approve` | `statuses:**approve**` | **New 2026-12-02.** Not the requester (`403 same_reviewer`). Suspends the account, removes the status, closes the case |
| POST | `/admin/statuses/approvals/{actionId}/reject` | `statuses:**approve**` | **New 2026-12-02.** Same rules. The account is untouched and the case stays in review |
| GET | `/admin/statuses/appeals` | `statuses:view` | **New 2026-12-02.** Undecided first, then by the 72-hour deadline; `state` filter |
| POST | `/admin/statuses/appeals/{appealId}/review` | `statuses:edit` | **New 2026-12-02.** Not the reviewer who closed the case (`403 original_reviewer`) |
| POST | `/admin/statuses/appeals/{appealId}/decide` | `statuses:edit` | **New 2026-12-02.** `uphold` or `overturn`, with a written reason. Same exclusion. Final |
| GET | `/admin/statuses/users/{userId}/suspensions` | `statuses:view` | History, newest first; `active` marks the one in force |
| POST | `/admin/statuses/users/{userId}/suspensions` | `statuses:edit` | Until a date, or until lifted. The user can still chat and pay |
| POST | `/admin/statuses/suspensions/{suspensionId}/lift` | `statuses:edit` | Idempotent. Audited on the case since 2026-12-02, when the suspension belongs to one |
| GET | `/admin/statuses/settings` | `statuses:view` | Evidence retention in days (90 by default) |
| PUT | `/admin/statuses/settings` | `statuses:edit` | 1 to 3650. Read by the consumer API's sweep every minute |

`beevia-admin-api` #33 (merged 23 Nov 10:14 UTC) over `beevia-db-schema` #39 (v0.0.58). The consumer half is `api-rfc.md` §5.29. It is guarded at controller level (`AdminAuthGuard`, `PermissionGuard`), and every route declares a permission. #32, a few hours earlier, was a package update that also moved this service from schema 0.0.50 to 0.0.55; #33 took it to 0.0.58, so the two APIs are on the same schema again.

**2026-12-02: `beevia-admin-api` #35 (`2de038c`, merge `d49641d`) over `beevia-db-schema` #40 (v0.0.59, migration 0057).** One route went (`POST .../close`) and nine came, in the same controller, so the guards and the per-route permissions still hold: all seventeen declare one. The service pins schema `0.0.59`; the schema package itself is at `0.0.60` since 3 Dec (#41, account deletion records), which this service does not use yet. What follows was read from the code on `origin/main`; nothing was run.

- **A case has three states.** `open`, `in_review` (someone started on it, or asked for an account suspension) and `closed`. Starting review is not a lock: any admin with `statuses:edit` can act on a case another admin holds, with or without starting review first.
- **Five actions, each with a written reason.** `dismiss` is no breach: the case closes, a hidden status comes back if it is still live, and the poster is told nothing. The other four remove the status and need `policyReason`, one of the six report reasons, which is what the poster is told. The reviewer's own `reason` is internal. `warn_poster` adds a warning notice; `suspend_posting` adds a posting suspension tied to the case; `suspend_account` waits for approval. Bodies are strict, so a misspelt key is a `400`.
- **The poster is told, and can appeal.** A removal writes a `status_removed` notice with `appealable_until` 14 days on (`APPEAL_WINDOW_DAYS`, `status-case-rules.ts`) and pushes `status.notice`. The consumer API lists the notices and takes the appeal (`GET /statuses/notices`, `POST /statuses/notices/{id}/appeal`, `beevia-api` #122). Reporters still get `status.report_reviewed` with the outcome and nothing about the poster.
- **Account suspension takes two people.** Anyone with `statuses:edit` can ask (`suspend_account`); the request is stored as `pending`, one per case (a partial unique index enforces it), and every other action on the case is refused with `approval_pending` until it is decided. Approving or rejecting needs `statuses:approve` and an admin other than the requester. Approval suspends the account through `UserActionsService.suspend`, the same path as `POST /admin/users/{id}/suspend`, so sessions are revoked and sockets closed (§3.4). The approver does not need `users:edit`. A request has no expiry and the requester cannot withdraw it.
- **Appeals go to someone else.** One appeal per case, filed by the poster through the consumer API. Reviewing or deciding needs `statuses:edit` and an admin other than the case's `reviewed_by`. `overturn` restores the status if it is still within its 24 hours, lifts a posting suspension the case created and records the case as `no_breach`. The target is 72 hours from arrival; missing it raises one alert and changes nothing.
- **An audit log that cannot be edited.** `status_moderation_audit` takes one row for every read of readable evidence (`evidence_viewed`), every media fetch (`evidence_media_viewed`), every start of review, action, approval request and decision, appeal step, lifted case suspension and evidence deletion. Decisions are written in the same transaction as the change. A database trigger refuses `UPDATE`, `DELETE` and `TRUNCATE`, and the admin's name is copied into the row. `GET .../audit` reads one case's log; there is no route that lists what one admin looked at across cases.
- **Evidence retention counts from the decision and waits for appeals.** `retention_starts_at` is set when the case closes and again when an appeal is decided. The consumer API's sweep (`sweepEvidence`, every minute) deletes evidence only for a `closed` case whose clock is older than the setting, with no appeal waiting and no notice still inside its appeal window. **A case nobody closes still keeps its evidence without limit**: the sweep skips `open` and `in_review`, and nothing closes a case but a reviewer. Overdue cases raise an alert, once.
- **A bell for Compliance.** Admins whose role can view `statuses` join the socket room `admin:statuses` at connect. This service sends `status.approval_requested` and `status.approval_decided` there; the consumer API sends `status.case_urgent`, `status.case_overdue`, `status.appeal_received` and `status.appeal_overdue`. The room name is the only link between the two services, and a test in each pins it. Membership is decided once, at connect.

Things to know (`suggestions.md` §4.21 for the earlier ones; the new ones are not yet filed there):

- **Who holds `statuses`: corrected 2026-12-04.** Migration 0056 adds the module to the enum and grants it to nobody, exactly as with `help_center` (v0.0.44) and `disputes` (v0.0.45), and `PermissionGuard` has no super-admin bypass. Earlier editions of this section went on to say that no workflow runs the seed. **That was wrong.** `beevia-db-schema/.github/workflows/sync.yml` runs `pnpm db:migrate` and then `pnpm db:seed` after every successful Release, and has since the workflow was added on 2 Aug (`2470ec5`). `seedSuperAdminRole` (`src/seed/admin.seed.ts`) upserts a full row, `can_approve` and `can_manage` included, for every value of `adminModuleEnum` on each run. So as the workflows are written, the `Super Admin` role has held `help_center`, `disputes` and `statuses` since the release that introduced each. No other role holds any of the three until someone ticks it in the role builder; the spec's Support and Compliance roles are still not seeded. Whether those workflow runs succeeded, and what production's `admin_role_permissions` holds, cannot be seen from the repositories.
- **The two-person rules need more than one person.** With a single Super Admin and no Compliance role, an account suspension can be requested and never approved (`same_reviewer`), and an appeal against that admin's own decision can never be decided (`original_reviewer`). Both then sit in the queue with no expiry.
- **The appeal rule excludes the approver, not the requester.** `closeIn` records the admin who closes the case as `reviewed_by`. For an account suspension that is the second reviewer, so the admin who asked for the suspension is free to decide the appeal against it.
- **A suspended account cannot use its appeal.** Approval writes a `status_removed` notice with a 14-day appeal window, then the account is suspended and the consumer API refuses it on every request (`jwt-auth.guard.ts`), including the notices list and the appeal route. Overturning an appeal lifts posting suspensions only; nothing reactivates an account.
- **Approval is two steps, not one transaction.** The account is suspended first; the decision, audit row and case close follow in a second transaction. Two approvers at once both pass the pending check, and each closes the case and writes notices.
- **This is where the server reads user content.** The case route and the media route decrypt a status on this service. That is by design and is bounded to statuses someone reported with a valid key (§5.1c). ~~Reading a case or its media writes neither a log line nor an activity row.~~ **Closed 2026-12-02**: both are audited. The media route still answers with the content type the poster's phone wrote inside the sealed status, unchecked (`suggestions.md` §4.21).
- **Changing the retention period is still logged nowhere.** Shortening it deletes evidence past the new period within a minute; the deletions appear on the feed and in each case's audit log, the change of setting in neither.
- **Deadlines.** Urgent reasons are due in 24 hours and the rest in 72. A status lives 24 hours, so a `dismiss` inside the deadline, or an overturned appeal, will usually find nothing left to bring back.
- **The media route needs the `S3_*` settings, and nothing checks them at startup.** They are optional in `src/common/env.ts`; without them a reported photo or video answers `503 evidence_storage_unavailable` when a reviewer opens it, and the rest of the case works.
- **Nothing in `beevia-admin` calls it.** There is no Status moderation screen, no call to any of the seventeen routes and no listener for the `admin:statuses` events; the dashboard repository has not changed since 30 Oct.
- **Not a spec module.** `Beevia Admin Dashboard.md` has no Status. In kind this is Module 4 work (trust and safety), and it is counted separately from Module 4's six chat routes in the coverage table.

### 3.19 Live captions (11): outside the spec, shipped 2026-12-22

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/admin/captions/settings` | `system_settings:view` | The switch: `enabled` (false is off for everyone, test users included), `rollout` (`test_users` or `everyone`), `test_user_count`, `updated_by`, `updated_at` |
| PATCH | `/admin/captions/settings` | `system_settings:edit` | `enabled`, `rollout` or both; an empty body or unknown key is a 400. `{ "enabled": false }` keeps the rollout group. A save that changes nothing records nothing |
| GET | `/admin/captions/test-users` | `system_settings:view` | Who gets captions while the rollout is `test_users`, newest first; `page` (≤ 500), `limit` (≤ 100) |
| POST | `/admin/captions/test-users` | `system_settings:edit` | By `userId`; `200`, idempotent; `404 user_not_found`, also for a deleted account |
| DELETE | `/admin/captions/test-users/{userId}` | `system_settings:edit` | Idempotent |
| GET | `/admin/captions/languages` | `system_settings:view` | Every language in phone order; only `active` ones are offered. Not paginated |
| POST | `/admin/captions/languages` | `system_settings:edit` | `201`. Code stored canonical (`en-us` → `en-US`); starts `inactive`; `409 caption_language_exists` |
| PATCH | `/admin/captions/languages/{id}` | `system_settings:edit` | `status`, `name`, `nativeName`, `position`; the code cannot change |
| DELETE | `/admin/captions/languages/{id}` | `system_settings:delete` | Takes it off for good; history and past numbers keep the code |
| GET | `/admin/captions/history` | `system_settings:view` | Every change to the switch, test users and languages, newest first, with the fields that changed. Written in the same transaction as the change; cannot be edited |
| GET | `/admin/captions/metrics` | `analytics:view` | Sessions, delay (average, median and p95 of sessions, max), failures and rate, and language pairs for sessions started in `from`..`to` (default 30 days, 366 at most). Never what a caption said |

`beevia-admin-api` #39 (merged 22 Dec 00:58 UTC, head `a26db39`) over `beevia-db-schema` #45 (v0.0.64). It is guarded at controller level with `AdminAuthGuard` and `PermissionGuard`. The consumer side, which reads the switch afresh on every request so that an off is never outlived by a cache, is `api-rfc.md` §5.33.

- **Settings and counts only.** No caption text reaches this service or its database; the session table holds numbers, times and two language codes.
- **Every change is audited.** Unlike the card limits in §3.17 (which keep only the last `updated_by`), each change to the switch, a test user or a language writes a history row in the same transaction.
- **Nothing in `beevia-admin` calls it.** The dashboard has not changed since 10 Dec.
- **Permissions reuse `system_settings` and `analytics`**, which exist since v0.0.20; no new module, so nothing waits on a seed.

---

## 4. Findings

### 4.1 Admin and consumer tokens share a signing secret

`AdminAuthGuard` documents this directly: the consumer API "issues `type: 'access'` against the same secret and rejects anything else".

The mitigation works — each side checks `type` and rejects the other's value, and the guard additionally verifies `sub` resolves to a live `admins` row. This is **not a live vulnerability**.

It is, however, a single point of failure with an unusually bad blast radius. A type-confusion bug, a library change in claim handling, or a future token variant that forgets the check converts a customer session into an admin session. The two realms have nothing in common — different principals, different tables, different threat models — and there is no benefit to sharing a key.

**Recommendation:** give the admin service its own `ADMIN_JWT_SECRET`, and add an `aud` claim to both realms (`aud: "beevia-admin"` / `"beevia-app"`) so the separation is structural rather than a string comparison. This is a small change now and a migration later.

### 4.2 Guards are per-controller — a new controller is wide open

Both guards are applied via `@UseGuards(AdminAuthGuard, PermissionGuard)` on each controller. `app.module.ts` registers only `APP_INTERCEPTOR` and `APP_FILTER` — **there is no `APP_GUARD`**.

Compare the two services:

| | Consumer API | Admin API |
|---|---|---|
| Global guard | `JwtAuthGuard` via `APP_GUARD` | **none** |
| A new controller with no decorators is… | authenticated; reachable by any logged-in customer | **completely unauthenticated** |

The consumer API's default fails *open to customers*, which is bad. The admin API's default fails *open to the internet*, which is worse — and this is the service where a mistake exposes BVNs and account suspension.

**Recommendation:** register `AdminAuthGuard` (and `PermissionGuard`) as `APP_GUARD`, add a `@Public()` decorator for the two auth routes, and make `PermissionGuard` **deny when no `@RequirePermission` is present** rather than allowing through. That inverts the default from fail-open to fail-closed, so forgetting a decorator produces a 403 in testing instead of an incident.

### 4.3 No 2FA, despite the spec making it mandatory

`AdminAuthService` states it plainly: "no password reset, no lockout/rate-limiting, no 2FA".

Module 1 lists "Mandatory two-factor authentication (2FA) for every admin account" as a key capability, and Module 2's rationale explains why — "controlling who has privileged access to user data is a security-sensitive responsibility in its own right".

Today a single leaked or guessed password grants an account that can read unmasked BVNs, suspend users, and (with the right role) create more admin accounts. There is no lockout, so the password can be attacked at whatever rate the network allows.

**This is the highest-severity gap in either service.** Proposed as three routes in `openapi.admin.proposed.yaml` (`/admin/auth/2fa/enrol`, `/verify`, `/challenge`), which also requires changing `POST /admin/auth/login` to return a challenge token rather than a full session.

### 4.4 Role-based field visibility is done structurally — good

The spec requires that Support see standard profile information while Compliance additionally sees verification detail. The implementation does not filter fields inside one response based on role; it puts verification behind a **separate route with a separate permission** (`GET /admin/users/{id}/verification`, `kyc:view`).

That is the more robust choice — no risk of a serializer leaking a field a role should not see, and the boundary is visible in the routing table. Worth preserving as the pattern when Modules 4–8 are built.

### 4.5 Duplicated service-layer code

`ResponseInterceptor`, `AllExceptionsFilter`, `ZodValidationPipe` and the pagination `meta` helper exist as near-identical copies in both repositories.

Note the consumer-side pagination bug from `suggestions.md` §1.3 — `Math.ceil(total/limit)` vs `Math.ceil(total/limit) || 1` — has now had an opportunity to propagate. Either extract these into the shared package alongside the schema, or add a CI check that the copies stay byte-identical.

### 4.6 Same gaps inherited from the consumer API

The admin service reproduces several issues already documented in `suggestions.md`: no `ParseUUIDPipe` on path params (so a malformed uuid yields 500, not 400), no rate limiting, no helmet, no request-id correlation, and Swagger served unauthenticated at `/api/docs`.

The last one matters more here. **The admin API's Swagger UI is an index of every privileged operation in the system.** If this service is ever reachable outside a private network, that page is a map for an attacker. It should be disabled in production, and the service itself should not be publicly routable.

---

## 5. The unbuilt modules

All 18 proposed operations are in [`openapi.admin.proposed.yaml`](./openapi.admin.proposed.yaml), and all 18 are designs — nothing in that file describes code that exists. Two left it on **2026-09-04**, when the per-user statement and reconciliation shipped (§5.2); one left it on **2026-09-02**, when the activity feed merged (§5.4a); one left it on **2026-09-06**, when the wallets screen shipped (§3.12); one left it on **2026-09-08**, when the moderation queue shipped as `GET /admin/chats/reports` (§3.13); and one left it on **2026-09-17**, when report detail shipped at the proposed path `GET /admin/chats/reports/{reportId}` (§5.1b).

### 5.1 Module 4 cannot be built as specified — needs a product decision

The spec asks for "context needed to assess a report (**reported messages**, reporting user, reported user)".

**The server cannot produce reported messages.** Beevia's chat is genuinely end-to-end encrypted: the server stores ciphertext and per-device envelopes and holds no key that decrypts them. This is not an implementation gap — it is the product's central privacy claim. The PRD states it directly (§1.5: E2EE "limits any form of message moderation") and §2.2 commits that Beevia "is not a content policing platform".

No endpoint can satisfy this requirement. There are three honest options:

| Option | What it means | Cost |
|---|---|---|
| **A. Metadata-only moderation** *(proposed)* | The queue shows who reported whom, when, the reporter's free-text reason, both parties' report history, and conversation metadata. Moderators act on patterns and reporter accounts, not content. | Weaker signal; some reports undecidable |
| **B. Reporter-attached excerpts** ✅ **BUILT 2026-09-17** | At report time the consumer app offers to attach specific messages, decrypted **on the reporter's device** and uploaded as plaintext with explicit consent. | Requires a consumer-side change; only the reporter's view, which they could fabricate |
| **C. Break E2EE** | Escrow keys or server-side plaintext copies. | **Destroys the product's core claim. Not recommended.** |

The proposed endpoints implemented **A**, with a `reporter_excerpts` field ready for **B**. Both have now shipped — A on 2026-09-08, B on 2026-09-17 — and neither has a field for server-decrypted content. **C was never built and should not be.**

~~Note the data already accumulates: `conversation_reports` is populated by the consumer app's `POST /conversations/{id}/report`, and **nothing reads it**. Reports are piling up unreviewed today.~~ **Closed 2026-09-08** — `GET /admin/chats/reports` reads it (§3.13). The reports that accumulated between the consumer app shipping reporting and that merge are all still in the queue, undifferentiated from new ones, because the queue has no status.

#### 5.1a Option A was built, and merged on 2026-09-08

**Found 2026-09-08 on an unmerged branch; merged to `main` the same day** as commit `6b105d8`, and now documented in §3.13 and in `openapi.admin.yaml`. The branch it sat on, `feat/admin-chats`, was one of the eight carrying the 2026-09-07 malware payload; it was the only one of the eight with unique content, and rather than being deleted with the rest it was brought onto the clean history. That was the right call and it is the reason this module exists on `main` rather than being lost.

**The product decision is still recorded nowhere but the code.** §5.1 laid out three options and asked for a decision; Option A was implemented, merged and is now the shipped behaviour, and no document anywhere says it was chosen. That matters more now than it did as a branch: the spec module says "reported messages", the API says metadata-only, and the gap between them is currently reconciled only by a controller docstring. Someone should write down that Option A is the answer, so that the next person reading `Beevia Admin Dashboard.md` does not file the difference as a bug.

**What was built is the queue, not the workflow.** Option A as proposed had a `status` filter (open / reviewing / actioned / dismissed) and a `resolve` action; neither shipped. §6.3 carries this as a gap rather than §5.1 carrying it as a blocker, because the unbuildable-as-specified problem is genuinely solved — what remains is ordinary unfinished scope. **Closed 2026-09-17 — see §5.1b.**

#### 5.1b Option B was built too, on both sides, on 2026-09-17

**The decision this RFC asked for on 5 August is now fully answered in code: A, then B, never C.** In one night the consumer API learned to accept disclosed messages and the admin API learned to show them.

Consumer side (`beevia-api`): `POST /conversations/{id}/report` and the `conversation.report` socket command now take `messages` (up to 20) and `blockContact`. The messages are plaintext the reporter could already read on their own device. Report, evidence and block commit in one transaction — a block that outlived a failed report would leave someone silently muted with nothing written down to explain why. `blockContact` on a group is refused (`block_requires_direct`) rather than guessed at, because there is no single contact to block and silently ignoring the toggle would leave the reporter believing they had blocked someone they had not.

Admin side (`beevia-admin-api`): `GET /admin/chats/reports/{reportId}` returns those messages as `messages`, at the path this file proposed, alongside the conversation's full participant list.

**This is not a weakening of E2EE, and the shape of the implementation is what makes that true rather than the claim.** Nothing is decrypted server-side; nothing is captured from a conversation nobody reported; the disclosure is per-report, bounded at 20, ordered as the reporter submitted it, and its count is frozen at filing time so later deletion cannot rewrite what was consented to. The PRD's §1.5 and §2.2 commitments are intact: the server still cannot read a conversation, and Beevia still is not policing content — it is showing a moderator what a user handed over.

**Two things still need writing down, and one of them is not a documentation task.**

1. **The decision is still recorded nowhere but the code** — now doubly so, because it is a two-part decision taken two weeks apart. `Beevia Admin Dashboard.md` still says "reported messages" without saying whose or how they got there. Someone should write the two sentences that reconcile the module spec with A-then-B, or the next reader files the difference as a bug.
2. **The consumer *client* has not shipped its half.** As of 2026-09-18 the Flutter app still posts `{"reason": reason}` and nothing else — no `messages`, no `blockContact`, no count picker. Until it does, every report reaching the queue carries `message_count: 0` and an empty `messages` array, so the admin detail route is correct and empty. Option B is built on the server and absent on the device that is supposed to originate the consent.

**Update 2026-09-22 — the dashboard half landed; the device half still has not.** `beevia-admin` `c1b0aeb` (21 Sep) added the Module 4 screens — conversations list and detail, a per-user chat activity view, the report queue, report detail with a `reported-messages` panel, and a review form — and all six chat operations are called through `liveClient`, i.e. against the real service rather than fixtures. The same day `beevia-admin-api` `b4c545e` fixed `GET /admin/chats` and `GET /admin/chats/{conversationId}` reporting 0 participants, 0 messages and 0 reports for every conversation (a correlated subquery bound to its own `id`; no contract change). So the admin side is now end-to-end, and the gap in point 2 is the only thing between Option B and a moderator actually seeing evidence: re-checked on 2026-09-22, `chat_service.dart:258` at `beevia-mobile` `origin/main` still posts `{"reason": reason}`, and no mobile commit has landed since 15 September. One client detail worth removing once confirmed: `useReportDetail` carries a `TODO(backend)` fallback that unwraps a list envelope from the detail route, written against the Postman sample that `e128cc6` has since corrected — the service has always returned a bare report there.

#### 5.1c Status reports are a third shape: the reporter hands over a key, and the server checks it (2026-11-23)

Status (24-hour posts, `api-rfc.md` §5.29) shipped with its own moderation path (§3.18), and it is neither A nor B as written above.

A reporter sends the status's own key. The consumer API checks that the key opens the sealed status it already stores (the AES-GCM tag proves it), then keeps the sealed status, the key and a copy of the file. This service opens them when a reviewer reads the case. Compared with Option B, the evidence **cannot be fabricated** (the server holds the ciphertext; the reporter supplies only the key) and it is **exactly what was posted**, not an excerpt. Compared with Option C, nothing is escrowed in advance: the server gains the ability to read one status, after one of its recipients chose to report it.

It is still a step past B. Under B the server stores plaintext a user typed into a report. Under this design the server stores a key, and decrypts on its own side. The PRD's "limits any form of message moderation" (§1.5) and "not a content policing platform" (§2.2) were written about chat, and Status is not in the PRD at all, so no document says whether this is acceptable. Three specifics are worth deciding on the record (`suggestions.md` §4.21): the key is stored as received, next to the ciphertext; evidence is kept until 90 days after a case **closes**, and a case nobody closes is kept without limit; and three reporters hide a status with no reviewer involved.

**Update 2026-12-02: #35 answers some of this in code, and none of it on paper.** Read from `origin/main` on 2026-12-04.

| Question | State after #35 |
|---|---|
| Is every look at decrypted content recorded? | **Answered.** Each case read that returns readable evidence and each media fetch writes an audit row naming the admin; the table is append-only by trigger (§3.18). There is still no cross-case view of what one admin has read |
| Who can remove a status, and is the poster told? | **Answered.** Five actions with a written reason; the poster gets the policy reason and 14 days to appeal; a different admin decides the appeal |
| Can one person suspend an account over a status? | **Answered: no.** A second admin with `statuses:approve` must approve. The rule is per request, not per role, and it does not stop the requester deciding the later appeal (§3.18) |
| How long is evidence kept? | **Partly answered.** The clock now counts from the decision, restarts when an appeal is decided, and waits while an appeal is possible or pending. **Still open: a case nobody closes keeps the sealed status, its key and the file without limit.** Nothing sweeps or auto-closes unreviewed cases |
| Is the key protected at rest? | **Open.** Unchanged: stored as received, next to the ciphertext |
| Should three reporters be able to hide a status with no reviewer? | **Open.** Unchanged. A `dismiss` restores it only if it is still inside its 24 hours |
| Who is Compliance? | **Open.** No Compliance role is seeded; only `Super Admin` holds `statuses` (§3.18), and both two-person rules need a second admin who has it |
| Is any of this a recorded product decision? | **Open.** Status is still in neither the PRD nor the dashboard spec, and the appeal window (14 days), the review targets (24 and 72 hours) and the two-person rule exist only as constants in code |

### 5.2 Module 5 — Transaction & Wallet Oversight (1 proposed, 6 shipped 2026-09-04 → 09-06)

**Almost all of this module shipped.** The per-user statement and reconciliation are built and documented in §3.9 and §3.10, the wallets screen in §3.12. What remains proposed is a single operation, `POST /admin/transactions/{id}/flag`.

The wallet view shipped at a different path from its proposal (`/admin/wallets/users/{userId}`, not `/admin/users/{id}/wallets`) and alongside a platform-wide list that was never proposed at all. **The proposal's actual point did not ship**: it asked for the partner-reported balance beside the ledger balance with an `in_sync` flag, and the shipped row has neither.

**Flagging annotates, never mutates.** Flagging marks a transaction for investigation; it does not reverse, hold, or alter the ledger. Any actual reversal must go through the consumer API's ledger primitives, so there remains exactly one implementation of money movement. This is the constraint §2.2 exists to protect — and the operations that did ship honour it, being read-only.

**Reconciliation's "unmet dependency" was resolved, not waited out.** This section previously said comparing Beevia's ledger against the partner's records needed a statement or balance-report call on the partner adapter, "which does not exist in either service today", and §6 sequenced Module 5 last partly on that basis. The admin service built the call on its own Anchor adapter and shipped in a day. The judgement was wrong in a specific and repeatable way: it treated an absent integration as a blocker without checking how much of one was actually needed.

**What shipped is not what was proposed**, and the differences matter to whoever builds the dashboard against it — see §6.3.

### 5.3 Module 6 — Country & Feature Configuration (4 proposed)

`GET/PATCH /admin/countries`, `GET/PATCH /admin/feature-flags`.

The spec's motivation — "expanding banking to a second country requires an engineering release" — is accurate. Country eligibility is not modelled anywhere.

There is a second, sharper case for this module that the spec does not make: `currency_provider_configs` and `fee_configs` are both documented in code as **"admin-managed"**, and `ProviderResolverService.invalidate()` carries the comment *"call after admin mutations"*. Neither service exposes a route. **Changing a fee or repointing a currency's banking rail is today a hand-written `UPDATE` against production Postgres, unaudited.** That is a more urgent gap than country gating, and it belongs in this module.

One safety rule for the toggle: disabling banking for a country must gate **new** onboarding and wallet creation only. Existing wallets and balances must be unaffected, or a config toggle becomes a way to strand customer funds.

### 5.4 Module 7 — Analytics & Reporting (5 proposed)

Signups, onboarding funnel, path split, engagement, and a dashboard overview.

Mostly queries over data that already exists — the `onboarding_step` enum models the whole state machine, so funnel analysis needs no new instrumentation. Engagement counts read message and call *metadata* rows, never content.

The `dashboard` permission module exists in the enum with no routes behind it; the overview endpoint is its natural first occupant.

### 5.4a `GET /admin/activity` — **shipped 2026-09-02**, no longer proposed

Documented as proposed on 2026-09-01 with an explicit instruction to move it on merge; `BVA-1226` merged the next day, so it has moved to [`openapi.admin.yaml`](./openapi.admin.yaml) and out of the proposed file. Its contract is now described in §3.8.

Two notes for the record, because this is the first proposal this pipeline has watched ship:

- **The transcribed contract was nearly right, and wrong where it mattered.** Documenting it from the branch rather than from a design got the parameters, the permission model and the pagination scheme correct. It got the **key casing** wrong: the transcription copied the TypeScript property names (`adminId`, `entityType`, `occurredAt`, `nextCursor`), but `ResponseInterceptor` converts every response key to snake_case recursively before it leaves the service. The implemented spec carries the wire shape — `admin_id`, `entity_type`, `occurred_at`, `next_cursor` — and the same conversion applies inside the free-form `metadata` object, so a `user_status_changed` event carries `previous_status`, not `previousStatus`. Reading a controller tells you the shape a handler *returns*; it does not tell you the shape a client *receives*.
- **It closes the drift the 2026-09-01 edition opened deliberately.** Putting a written-but-unmerged route in the proposed file was the right call — it would have created false drift in the live spec and let someone generate a client for a route that 404s — and the move took one day. The pattern is worth reusing, but only with the merge actually following; a "proposed" entry that describes real code is a liability if it sits there.

Not resolved by this: the per-user audit trail the admin console calls at `GET /users/{id}/audit-trail` (`beevia-admin/src/features/users/api.ts`), which still matches no operation in either spec and still lacks the `/admin` prefix every other admin route carries. The activity feed is a global stream, not a per-user one. It does, however, add a third way to close it — filtering `admin_activity` on `target_type = 'user'` would make the trail a query parameter on the feed rather than a fourth endpoint.

### 5.4b The `/admin/reports` collision — predicted 2026-09-09, landed 2026-09-09, resolved 2026-09-10

**This section was written on 2026-09-09 as a warning about an unmerged branch. The branch merged the same evening**, as `434d5e6` at 23:02 UTC, so it is rewritten here as a record of what happened and what was done about it.

The feature is described as built in §3.14. What matters here is the path.

**The collision.** `/admin/reports` was claimed by two unrelated resources:

| | Path | Resource |
|---|---|---|
| **Shipped** (§3.14) | `GET /admin/reports/{id}` | A **generated CSV dataset** |
| **Proposed** (Module 4) | `GET /admin/reports/{reportId}`, `POST …/resolve` | A **moderation report** — a complaint about a user |

The word "report" means both things, and this API needs both. They cannot share a path.

**Resolution, 2026-09-10.** Module 4's two workflow operations are renamed in `openapi.admin.proposed.yaml` to hang off the path its shipped queue already occupies:

```
/admin/reports/{reportId}          ->  /admin/chats/reports/{reportId}
/admin/reports/{reportId}/resolve  ->  /admin/chats/reports/{reportId}/resolve
```

Their schemas are renamed to match — `Report` → `ChatReport`, `ReportDetail` → `ChatReportDetail`, `ResolveReportRequest` → `ResolveChatReportRequest`, `ReportId` → `ChatReportId` — because the same ambiguity was about to reappear in the schema namespace, where the audit caught it as a cross-file divergence rather than as a naming problem. Nothing else changed: same two operations, same permissions, same shapes, proposed total unmoved at 19.

**Why the rename waited a day, and what that cost.** The 2026-09-09 edition deliberately left the proposal at its original path and wrote the collision as a comment instead, on the grounds that renaming a proposal on the strength of an *unmerged* branch is guessing. That reasoning was right and the outcome was still the worse one: the branch merged roughly seven hours after the note was written, and the recommendation to "decide `/admin/reports` before `feat/admin-reports` merges" had no time to be acted on. The cost was small — nothing consumed either path, so this is a spec edit rather than a breaking change — but it is a clean example of a real pattern: **a proposal and an unmerged branch racing for a name is decided by whoever merges, not by whoever is right**, and the merge can happen the same day the conflict is noticed.

The generalisable version is in `suggestions.md` §5.6: `/admin/reports` was never a good name for either resource, and a CI check comparing extracted routes against both spec files would have flagged the overlap when the branch was pushed rather than when a human read it.

Worth noting separately: this feature is the answer to "Analytics & Reporting" that Module 7 has been waiting for, and it arrived as **exports rather than as the five time-series operations §5.4 proposes**. That is a reasonable substitution — an operator who can export a filtered CSV can answer more questions than five fixed charts can — but it is a substitution, not a completion: there is still no trend, no time series and no chart-shaped endpoint anywhere in this service. §5.4 should now be re-read as "what the CSVs do not answer" rather than as a standing proposal.

### 5.5 Module 8 — Account Deletion Requests (3 proposed)

`GET /admin/deletion-requests`, `GET /admin/deletion-requests/{id}`, `POST /admin/deletion-requests/{id}/confirm`.

The PRD tracks deletion completion within 5 days as a compliance KPI, which is unmeasurable today.

**Corrected 2026-09-02 — this module's premise no longer holds.** Earlier editions of this RFC said `DELETE /users/me` moves accounts to a `deleting` status that nothing reads, and proposed these endpoints as the reader of that queue. Migration `0027` (2026-08-06) renamed the enum value `deleting` to `deactivated` and handed it to the *admin* deactivate path (§3.4a); `AccountDeletionService` now writes `deleted` directly. **There is no in-flight deletion state any more, so there is no queue.** An account is either untouched or finished, and the 5-day KPI is not merely unsurfaced — it is unrecorded.

Building Module 8 therefore starts one step further back than these three endpoints suggest: either reintroduce an in-flight status, or add a deletion-request table. The table is the better answer, because the detail endpoint below wants per-partner progress and a retention basis, and neither fits in a status column.

The detail endpoint carries what Compliance actually needs: per-partner progress, what is **retained** and under what legal basis, and a `residual_messages` count for ciphertext left in other users' conversations that the deleted user's keys no longer exist to read. The confirm endpoint records a human attestation — an auditor needs a named sign-off, not only a job status.

---

## 6. Suggested sequencing

**Do first — before any staff account exists in production.**
2FA (§4.3), global fail-closed guards (§4.2), separate admin signing secret and `aud` claim (§4.1), Swagger disabled in production and the service made non-publicly-routable (§4.6).

None of these are features. All of them are cheaper now than after the first real admin account is created.

**Phase 1 — finish what is started.**
Assisted PIN reset (the one missing Module 3 capability), and seeding the three spec roles with a test asserting their permission matrices.

**Phase 2 — the config gap.**
Module 6, prioritising `fee_configs` and `currency_provider_configs` over country gating — those are being edited by hand in production today.

**Phase 3 — the deletion queue.**
Module 8. Small, and unblocks a compliance KPI that is currently unmeasurable.

**Phase 4 — oversight and analytics.**
Modules 5 and 7. ~~Module 5's reconciliation depends on a partner statement API that does not exist yet; scope that separately.~~ **Overtaken on 2026-09-04**: half of Module 5 shipped, out of order, and the dependency turned out to be a day's work (§5.2). What remains here is Module 7's analytics queries and Module 5's wallet detail and flagging.

~~**Blocked on a decision — Module 4.**~~ **Unblocked and largely built.** Option A shipped 2026-09-08, Option B and the review workflow on 2026-09-17 (§5.1a, §5.1b); C was never built and should not be. What remains in this module is not a decision but two pieces of scope: the enforcement link (§6.3) and the client half of the disclosure flow, which is a `beevia-mobile` task rather than an admin-API one.

### 6.3 What the shipped modules went without — six gaps for the dashboard

The seventeen operations that landed between 2026-09-04 and 2026-09-17 are narrower than their proposals in six ways. Five are scope gaps a dashboard build will hit on day one; **the sixth is an access-control gap and is the only entry here that is a defect rather than a narrowing.** Resolved entries are kept with their resolution rather than deleted, so the list reads as a record rather than a snapshot.

| Gap | Proposed | Shipped | Consequence |
|---|---|---|---|
| ~~**Statement filters**~~ **— mostly closed 2026-09-08** | `direction`, `from`, `to` on the per-user statement | `dateFrom` / `dateTo` on **both** feeds, bounding the count as well as the rows; `direction` still missing | The date half is done and done carefully: a bare `dateTo` widens to `23:59:59.999Z` so picking a day includes that day, an impossible date is a `400` rather than a filter that silently matches nothing, and `pagination.total` under a filter is the total *for that range*. What remains is `direction` — "show me only money out" is still a client-side filter over a paged feed. |
| **Reconciliation period** | `from` / `to` / `currency`, required | None; the run is unbounded and NGN-only | Reconciliation always covers the account's whole history, capped at 500 payouts and 1000 ledger rows. On an active account those caps bind silently, and movements older than the window fall into the buckets as false discrepancies. |
| **Pagination shape** | `meta: PaginationMeta` | `data.pagination`, with `page` where `PaginationMeta` says `current_page` | This service has **four** pagination conventions, not the three this row claimed until 2026-09-22 — `meta`/`PaginationMeta` on roles, admin accounts and reports; cursor `before`/`next_cursor` on the activity feed; `data.pagination` on the transaction feeds, wallets, chats and the report queue; **and a fourth on `GET /admin/users`, which puts `items`, `page`, `limit`, `total` and `total_pages` flat on `data` with no `meta` at all.** The fourth was found by the backend's own Postman pass on 2026-09-21 (`e128cc6`), which probed each list route on a running service; the spec had described users as `data[]` + `meta` since 4 August and was corrected on 2026-09-22. A shared client-side pager cannot cover all four. **Since 2026-12-18 the users list and the wallets list also accept a keyset `cursor` and return `next_cursor` (`total` and `total_pages` come back `null` on a cursor page), and every page-numbered list is capped at page 500 — a mix of the offset and keyset styles *inside* two lists, on top of the four conventions above.** The status case, appeal and chat-report queues stopped defaulting to everything: with no filter they return only the work still to do (`open` and `in_review`, or `pending`), and `all` returns the rest. |
| **Per-wallet partner balance** | `partner_balance` and `in_sync` beside the ledger balance on every wallet row (§5.2) | Ledger balance only | A per-wallet mismatch is invisible in the Wallets screen. Answering "is this one wallet in sync" means leaving the screen for `GET /admin/reconciliation/users/{userId}`, which runs a full unbounded comparison for the whole account. |
| ~~**Module 4 is a queue without a workflow**~~ *(new 2026-09-09)* **— mostly closed 2026-09-17** | `status` (open/reviewing/actioned/dismissed), the reported user's prior report history, and a `resolve` action closing the report with an outcome | `status` (`pending`/`reviewed`/`actioned`/`dismissed`) with a list filter, a detail route, and `PATCH .../{reportId}` recording a decision + note. **Still missing: prior-report history, and any link between the decision and an account action** | **The queue can now be worked off** — two of the three pieces shipped, and the status enum is better chosen than the proposal's (`pending` cannot be restored, so "someone looked" is not erasable). Two consequences remain. **`actioned` says something was done without saying what**: suspension is still an unlinked call to `POST /admin/users/{id}/suspend`, so "what did we do about this?" is answerable only as far as "something". And **a first complaint still reads identically to a tenth** — no per-party report history on the row or the detail view, which §5.1 argues is the primary signal this kind of moderation has. |
| **A generated report is readable by any admin with `reports:view`** *(new 2026-09-10 — a defect, not a narrowing)* | n/a — the module was never proposed here, so nothing specified its read model | Output is scoped to the **requesting** admin's viewable modules at generation time. `GET /admin/reports/{id}` and `/download` check only `reports:view` / `reports:export`; neither re-applies that scoping, and neither checks who requested the report | **A narrow role can read a broad role's rows.** An admin who may view one module can open, preview and download an `admin_activity` report generated by an admin who views all of them. The history is team-wide by default (`mine=false`), so those reports are not merely reachable — they are listed, with the requester's name beside them. The stored CSV makes it durable: the artifact keeps the wider scope even after the generating admin's role is narrowed. |

The pagination gap is the one worth fixing while it is cheap, and it has now spread from two endpoints to six (seven, counting the users list's flat shape, which predates all of them) — the chats list and the report queue both use `data.pagination` too — so it gets cheaper to fix only in the sense that it will never be cheaper than today. (The Reports history is the exception and the right one: it returns `meta: PaginationMeta`, the majority convention.) The reconciliation caps should become a board item rather than a surprise, because exceeding them produces *wrong output* rather than a truncation the caller can see — and §3.14 shows the same team getting this right two weeks later, with a `truncated` flag on every report row.

**The sixth is the one to act on first**, and it displaces Module 4's workflow gap from that position. It is the only entry in this table where the shipped behaviour is wrong rather than merely narrow, it is in the newest code, and it is cheapest to fix now — before any admin has generated a report worth reading. Two options, either sufficient: store the generating admin's `viewableModules` on the row and re-filter the preview and the CSV at read time, or scope reads to reports whose requester's role is a subset of the reader's. The first is more honest about what the artifact *is*; the second is fewer lines.

**Module 4's remaining gap moves from second to third**, because 2026-09-17 closed the part that made it urgent. The queue is workable: a moderator can filter to `pending`, open a report, read what the reporter disclosed and record a decision. What is left is narrower and should be sized accordingly — the prior-report counters (a query, not a design question) and the enforcement link (a design question: whether `actioned` should *perform* the account action or merely reference one). The counters are the cheaper half and the more valuable: §5.1 argues that patterns across reports are the primary signal this kind of moderation has, and a reviewer who cannot tell a first complaint from a tenth is reading each report as though it were the only one.

**A new second, from 2026-09-17, and it is not in the table above because it is not an admin-API gap.** Option B is built on the server and absent on the client: the Flutter app still posts a bare `reason`, so every report reaching this queue has `message_count: 0` and no `messages`. The most capable part of the module — the evidence a moderator reads — has no producer. Whoever picks up Module 4's dashboard screen should know that the field will be empty against today's app, and whoever owns the client should know that the server has been waiting for it since 2026-09-17.

---

## 7. Open questions

1. **Do the three spec roles have fixed permission matrices?** The code allows any matrix. If Support must *never* have `kyc:view`, that needs to be an invariant with a test, not a convention.

2. **What happens to a suspended user's money?** `POST /admin/users/{id}/suspend` blocks access. Can they still receive an incoming transfer? Does a pending escrow still expire and refund on schedule? The account and ledger lifecycles are not obviously joined up. **One part closed 2026-12-01**: a suspended user's open socket, which #34's commit says still carried payment events in a live test, is now disconnected at suspension (§3.4). The questions about incoming transfers and escrow are still open.

3. **Who reviews the reviewers?** ~~Is there a single admin-activity log spanning both?~~ **Answered 2026-09-02**: `admin_activity` is that log, and `GET /admin/activity` reads it (§3.8). What remains open is its coverage — only three of eleven modules append to it, so money and KYC actions are still recorded nowhere but their own module's history. **Can a Super Admin edit their own role?** Still open, and now more visible: the feed would record the change, but nothing prevents it.

4. **Is there an admin session model?** The consumer API has a `sessions` table with refresh-token rotation. The admin API issues an access token at login with no refresh, no revocation endpoint and no session listing.

   **The sub-question "does deactivating an admin invalidate live sessions immediately?" is answered: effectively yes.** `AdminAuthGuard` reloads the admin row and rejects anything but `status === 'active'` on *every* request, so flipping the status locks the account out on its next call without needing a session table at all. That is a legitimate design and it should be recorded as such rather than left as an open worry.

   What stays open is narrower: there is no way to revoke **one** session (a lost laptop) without deactivating the whole account, no way to see where an admin is signed in, and the per-request `admins` lookup is a database read on every authenticated call. Note the contrast with the consumer side, which reaches the same guarantee by the opposite route — an explicit `sessions` table revoked inside the status-change transaction (§3.4a). Two services, two mechanisms, one property; worth converging deliberately rather than by accident.

5. **Where does this service run?** The security posture depends almost entirely on the answer. If it is publicly routable, §4.2 and §4.6 become urgent; if it is VPN-only, they are still worth fixing but the exposure is bounded.

6. **Should the two services share more than the schema?** §4.5 duplicates four presentation-layer files today. That is manageable, but the boundary should be a decision rather than an accident — particularly before anything ledger-adjacent is written on the admin side.
