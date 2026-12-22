# Suggestions — `beevia-api`

Observations from a read-only review of the codebase, the Postman collection and the PRD, written while producing [`api-rfc.md`](./api-rfc.md), [`openapi.yaml`](./openapi.yaml) (implemented surface) and [`openapi.proposed.yaml`](./openapi.proposed.yaml) (designed but unbuilt).

**No code was changed.** Everything below is a proposal.

> **Paths in this document.** This file lives at the root of the `beevia-management` workspace. Unless prefixed otherwise, every `src/`, `postman/`, `docs/`, `README.md` and `.gitignore` path refers to the `beevia-api/` service directory — e.g. `src/common/env.ts` means `beevia-api/src/common/env.ts`. The `beevia-api` repository is unmodified.

Findings are grouped by theme and ordered within each group by impact. Each names the specific file or behaviour so it can be verified independently.

---

## What is already good

Worth stating plainly, because the rest of this document is criticism and the baseline is high.

- **One envelope, one error filter, one validation strategy, one guard model.** `ResponseInterceptor`, `AllExceptionsFilter`, `ZodValidationPipe`, `JwtAuthGuard`/`StepUpGuard` are applied uniformly. There are no bespoke response shapes hiding in individual controllers.
- **Money is handled correctly.** `numeric(20, 8)` in Postgres, `decimal.js` at `precision: 40` with `ROUND_HALF_EVEN`, major-unit strings across the wire, and a single `money.ts` module that is the only sanctioned way to parse and serialize. No floats anywhere.
- **REST and WebSocket share services, not logic.** `ConversationsHttpController` and `MessagingGateway` both call `ConversationsService` / `MessagesService` / `ReceiptsService` / `ReactionsService`. There is no second implementation to drift. Protect this invariant.
- **Escrow ordering is deliberate.** `PaymentService.send()` places the hold *before* creating the payment row, so a rejected send leaves nothing behind; expiry is idempotent and scheduled through BullMQ.
- **Route-ordering hazards are handled and commented.** `GET /users/:id` is declared last with an explanatory comment; `POST /conversations/bulk` precedes the `:id` routes.
- **Private-field stripping is centralized** and recursive, with a per-route escape hatch (`@PrivateFields`).
- **Webhooks verify signatures over raw bytes.** `rawBody: true` is enabled in `main.ts` specifically so HMAC is computed over the exact bytes received, and `partner_webhook_events` provides dedup.
- **Comments explain *why*, not *what*.** The `MUTE_FOREVER` sentinel, the `acceptedInviteId` no-FK decision, the read-through cache TTL rationale in `ProviderResolverService` — these are genuinely useful.

---

## 1. Correctness

### 1.1 A malformed UUID in a path parameter returns 500, not 400

**Severity: high — trivially reachable from any client.**

No route validates path parameters. `ParseUUIDPipe` appears nowhere in `src/`; every id is taken as `@Param('id') id: string` and passed straight to a DAL.

`BaseDal.findById()` does not wrap driver errors — only `create`, `update` and `paginate` throw `DalError`. So a non-UUID id reaches `node-postgres`, which raises `22P02` (`invalid input syntax for type uuid`).

`AllExceptionsFilter.mapPostgresError()` handles only `23505`, `23503` and `23502`, and returns `null` otherwise. The exception is not a `DalError` and not an `HttpException`, so it falls through to:

```ts
return { status: HttpStatus.INTERNAL_SERVER_ERROR, message: 'Internal server error' };
```

`GET /api/v1/users/not-a-uuid` therefore returns **500** where it should return **400**, and logs at `error` level with a stack trace. Affected routes include every `/users/{id}`, `/payments/{id}/*`, `/conversations/{id}/*`, `/messages/{id}/*`, `/calls/{id}/*`, `/devices/{id}`, `/attachments/{id}/*`, and `/wallets/{walletId}/transactions`.

Two independent fixes, both worth applying:

1. Add `ParseUUIDPipe` (or a Zod param pipe, for consistency with the rest of the codebase) to every uuid path parameter.
2. Map `22P02` in `mapPostgresError()` to a `400` with `error: 'invalid_identifier'`, as a backstop for any route that is missed.

The second matters more than the first: it also protects query parameters and future routes.

**Update 2026-10-13.** Until #70 (12 Oct), fix 2 would not have worked. Drizzle wraps the driver error, so `mapPostgresError()` never saw any SQLSTATE (§1.6). It now reads the `cause` chain, so mapping `22P02` is one `case` in `all-exceptions.filter.ts`. Path parameters are still unvalidated, and `22P02` is still unmapped.

### 1.2 `OTP_ECHO` is guarded by a comment, not by code

`src/common/env.ts` documents `OTP_ECHO` as *"MUST be off (unset) in real production"*, and `SLACK_OTP_CHANNEL` carries the same warning. Neither is enforced. There is no `.refine()` or `.superRefine()` tying either to `NODE_ENV`.

The failure mode is that a production deploy with a copied `.env` echoes live OTPs in the `POST /auth/register` response body (`dev_otp`) and mirrors them to Slack — a complete bypass of phone-possession verification, which is the *only* identity factor at signup.

Suggested: a cross-field refinement on the env schema that fails startup when `NODE_ENV === 'production'` and `OTP_ECHO` is true (and likewise for `SLACK_OTP_CHANNEL`). The app already fails fast on env validation, so this costs one refinement and makes the misconfiguration unbootable rather than silent.

### 1.3 `WalletQueryService` reimplements pagination metadata

`src/wallets/wallet-query.service.ts:124` defines a private `meta()` helper that duplicates the construction in `BaseDal.paginate()` (`src/database/dals/base.dal.ts:242`). They already differ: the DAL computes `Math.ceil(total / limit)`, while the service computes `Math.ceil(total / limit) || 1` — so an empty result set reports `total_pages: 0` from one path and `1` from the other.

Extract one `buildPaginationMeta(total, page, limit)` into `src/common/` and have both call it.

### 1.4 Postman pagination examples are stale

The saved examples for `GET /wallets/transactions` and `GET /wallets/{walletId}/transactions` show:

```json
"meta": { "total": 1, "page": 1, "limit": 20, "pages": 1 }
```

The code emits `PaginationMeta` (`src/database/dals/dal.types.ts:39`) snake_cased:

```json
"meta": { "total": 1, "current_page": 1, "limit": 20, "total_pages": 1, "has_next_page": false, "has_prev_page": false }
```

A client author working from the collection will write `meta.page` and `meta.pages` and get `undefined`. The collection is the artifact most likely to be trusted by someone integrating, so stale examples there cost more than stale prose.

**Resolved 2026-09-24.** Both saved examples now carry the real `PaginationMeta` shape, updated in the same commit that added transaction row titles (`beevia-api` `4d81f9f`). The `GET /wallets/transactions` example was also widened from one row to five, one per title form. `openapi.yaml`'s `TransactionPageOk` note, which pointed here, has been corrected. This is §5.3's hand-maintenance policy working — but note it took fifty days and only happened because the same commit had another reason to touch the collection.

### 1.5 `POST /devices` documents 200 but returns 201

`src/devices/devices.controller.ts:40` combines `@HttpCode(HttpStatus.CREATED)` with `@ApiOkResponse(...)`. The generated OpenAPI document claims `200`; the route returns `201`. Use `@ApiCreatedResponse`.

### 1.6 ~~Every constraint-violation handler was dead code, and failed queries logged their bound values~~ — **resolved 2026-10-12** (#70)

`drizzle-orm` has been `^0.45` since the project's first commit (26 Jun). Since 0.44, Drizzle wraps every failed query in `DrizzleQueryError` and keeps the node-postgres error, the one that carries the SQLSTATE `code`, in `.cause`. Both `isUniqueViolation()` and `AllExceptionsFilter.asPostgresError()` read `code` off the thrown object, so neither ever matched. Three consequences, all in place for the project's whole life:

- **The 29 `isUniqueViolation()` call sites in 15 services never fired.** These include the duplicate-delivery paths of four webhook handlers (Paystack, Anchor, Entrust, LiveKit), the ledger, wallet provisioning, invites and reactions. Every race those branches were written for fell through to the generic error path instead.
- **A uniqueness clash returned `500`, not the documented `409 unique_constraint_violation`.** `openapi.yaml`'s shared `Conflict` response was correct. The code did not honour it.
- **Failed-query logs carried the query's bound parameters.** `DrizzleQueryError`'s message embeds every bound value, so phone numbers, account numbers and amounts reached the log sink, past `redactBody`.

`beevia-api` #70 (`50a9217`, merged 12 Oct 16:11 UTC) adds `findPostgresError()`, which walks the `cause` chain (depth 5), and shares it between the filter and the services so the two cannot disagree. It checks `HttpException` first, so a deliberate exception wrapping a Postgres cause keeps its meaning. It also logs `Failed query: <sql> (N params withheld)` in place of the raw message, in the filter and in two queue processors. Tests were added for both.

**Two things are left.** First, whatever reached the logs before 12 Oct is still there. Retention and access for the log sink are worth checking, as for any PII spill. Second, §1.1's suggested backstop, mapping `22P02` to `400`, would have silently failed for the same reason before #70. It now needs only one more `case`.

---

## 2. Documentation and repository hygiene

### 2.1 The canonical design documents are gitignored

`.gitignore` ends with:

```
documents/
service-account.json
```

Yet code comments across the repository cite that directory as authoritative:

- `src/common/all-exceptions.filter.ts` — *"Single source of truth for the error envelope (see `documents/api-surface.md`)"*
- `src/common/money.ts` — *"see the ledger plan (`documents/ledger-wallets-payments-plan.md`)"*
- `src/database/schema/enums.ts` — *"see `documents/chat-engine-plan.md`"*
- `src/database/schema/users.ts` — *"Onboarding follows the state machine in `documents/onboarding-flow.md`"*
- The Postman collection description — *"full planned surface: `documents/api-surface.md`"*

No collaborator, new hire, or reviewer can read any of them. Comments reference documents that, from a fresh clone, do not exist. ADR identifiers are cited the same way (`ADR-0003`, `ADR-0004`, `ADR-0006`) with no ADR directory in the repo, and open-question tags (`OQ-CHAT-2`, `OQ-FREEZE`, `LD-5`, `CH-E2EE-3`) have no glossary.

If the directory is ignored because it contains commercially sensitive vendor terms, split it: keep the architectural documents and ADRs in version control, and move only the sensitive material elsewhere. If it is ignored because the files live in an external tool, replace the paths in comments with links that resolve.

This is the single highest-leverage fix in this document. Everything else is a defect; this one silently degrades every other document's usefulness.

### 2.2 `README.md` is still largely the NestJS starter

The file opens with the Nest logo, CircleCI badges pointing at `nestjs/nest`, a PayPal donation link for Kamil Myśliwiec, and *"Nest framework TypeScript starter repository"* as the description. Genuinely project-specific content (env var table, Drizzle usage) has been added beneath it.

It also contains a stale path: *"The schema lives in `src/database/schema.ts`"* — it is a directory, `src/database/schema/`, with 30+ modules.

For a repository this substantial, the README should open with what Beevia is, the architecture in a paragraph, how to run it (Postgres + Redis + MinIO), where the API docs are (`/api/docs`, plus the `openapi.yaml` at the workspace root), and how the WebSocket and REST transports relate.

### 2.3 Vendor names leak inconsistently through the abstraction

The PRD is explicit that the product describes *capabilities, not vendors*, and that partners are named only in a companion specification. The codebase half-follows this: some seams are abstracted (`ProviderResolverService`, `payment_provider` enum, `TranslatePort`, `NotificationPort`, `StoragePort`), while elsewhere vendor names are load-bearing in public-facing surface area:

- The identity webhook path is `POST /kyc/entrust/webhook` — a partner-facing URL naming a vendor, in a module named `entrust`, whose own comment in `main.ts` says the signature is *"Onfido's X-SHA2-Signature"*. Two vendor names for one integration, one of them in the route.
- `anchor_customer_id` and `entrust_applicant_id` are column names in `users`.
- `POST /webhooks/anchor` and `POST /webhooks/livekit` name vendors in paths.

Webhook paths naming the sender is a defensible convention — the partner configures that URL, and it aids routing and log triage. But it should be a stated convention rather than an accident, and `entrust` vs `Onfido` should be reconciled either way. User-table columns would be better as `provider_customer_id` + `provider` given the enum already supports multiple rails.

### 2.4 Swagger is served unauthenticated

`SwaggerModule.setup('/api/docs', ...)` in `main.ts` has no guard. In production this publishes the complete API surface — every route, schema, error code and example — to anyone who requests it. That is reconnaissance material for an app that moves money, and it is at odds with the PRD's compliance posture.

Serve it only when `NODE_ENV !== 'production'`, or place it behind basic auth or an internal-network check.

---

## 3. API design consistency

### 3.1 The camelCase-in / snake_case-out asymmetry is undocumented outside Swagger

Requests use camelCase (`recipientPhone`, `signedPrekeySig`, `messageHistorySyncEnabled`); responses use snake_case (`recipient_phone`, `signed_prekey_sig`, `message_history_sync_enabled`). This is intentional and consistently applied, but it means no round-trip is symmetric: a client cannot take a response object, modify a field, and send it back.

The Swagger description mentions snake_case responses but never states that requests are camelCase. Worth a prominent note in the README and the Postman collection description — or, if the cost is acceptable, converting requests on the way in as well so the wire format is uniform.

### 3.2 POST status codes are inconsistent

Creating resources returns 201 in some places and 200 in others, with no discernible rule:

| Creates a resource | Returns |
|---|---|
| `POST /devices` | 201 |
| `POST /conversations` | 201 |
| `POST /conversations/{id}/messages` | 201 |
| `POST /attachments/upload-url` | 201 |
| `POST /conversations/{id}/calls` | 201 |
| `POST /wallets` | **200** |
| `POST /invites` | **200** |
| `POST /payments/send` | **200** |
| `POST /payments/request` | **200** |
| `POST /users/me/username` | **200** |

Chat and device creation use 201; money and invites use 200. Pick one rule — *"201 when a new addressable resource is created, 200 otherwise"* is the conventional one — and note the deliberate exceptions (`POST /wallets` is idempotent and returns the whole list, so 200 is arguably right).

### 3.3 `POST /wallets` returns a list, not the created wallet

`WalletsController.create()` provisions the wallet and then returns `this.query.listWallets(user.id)`. Convenient for the client's wallet screen, but it makes the response indistinguishable from `GET /wallets`, and the caller cannot tell which entry was just created — particularly awkward because provisioning is asynchronous, so the new wallet may have `vba: null` and look identical to a stale one.

Suggested: return the created wallet as `data`, and let the client refetch the list. If the current behaviour is retained for convenience, document it explicitly.

### 3.4 `DELETE /notifications/token` takes a request body

`deviceId` is sent in a JSON body on a `DELETE`. This is legal but poorly supported — some HTTP clients, proxies and caches drop `DELETE` bodies. Prefer `DELETE /notifications/token/{deviceId}` or `DELETE /notifications/token?deviceId=`.

### 3.5 The identity webhook sits outside `/webhooks`

`POST /kyc/entrust/webhook` is under `/kyc`; the other two partner callbacks are under `/webhooks`. Grouping them makes the set easier to secure at the edge — rate limits, IP allowlists and body-size caps are naturally expressed per path prefix.

### 3.6 `recipientPhone` and `payerPhone` are validated more loosely than every other phone field

`src/payments/dto/payments.dto.ts` validates them as `z.string().trim().min(6).max(20)`, while every other phone input in the service now goes through `src/common/phone.util.ts`.

Money-moving routes are the *last* place that should have the loosest input validation. `"abc123"` passes the schema and fails later in lookup. The original ask was to reuse a shared E.164 validator, ideally hoisted into `src/common/`.

**Escalated 2026-09-25 — the gap widened rather than closed.** §5.2's consolidation landed on 24 September and `payments.dto.ts` was not part of it: it still declares its own local `const phone = z.string().trim().min(6).max(20)` and imports nothing from `phone.util.ts`. So `/payments/send` and `/payments/request` are now the only two endpoints in `beevia-api` that will accept a phone number nobody has checked is dialable — and, more to the point, the only two that do **not** get the trunk-prefix repair. A payer who types `08089421407` where every other screen in the app would have resolved it now fails, or worse, matches nothing and is treated as a non-user. The fix is one import and one deleted line; the spec records the looseness on both fields so a client is not misled in the meantime.

**Escalated again 2026-09-28 — a third caller now depends on it.** `beevia-api` #57 (25 Sep) exposed escrowed send over the socket as `payment.send`, reusing `sendMoneySchema` unchanged. That command is the one the unmerged mobile branch `update-fixes` now uses for every in-chat send, so once the branch merges, **every chat payment in the product will pass through the one phone field that is not parsed**. The fix is still one import and one deleted line.

### 3.7 There is no API versioning mechanism

`app.setGlobalPrefix('api/v1')` hard-codes the version into a string prefix. Nest's `enableVersioning()` (URI or header) would let `v2` routes coexist with `v1` during a migration, which matters once a mobile app is in the field and cannot be force-upgraded. Not urgent pre-launch, but cheap to adopt now and expensive to retrofit later.

---

## 4. Security and operations

### 4.1 No rate limiting anywhere

`@nestjs/throttler` is not a dependency and no equivalent exists. The OTP service enforces a *resend cooldown* and a max-attempts counter, which is good and specific, but it is per-phone application logic, not transport-level protection.

Unprotected and reachable without authentication or with a single valid session:

- `POST /auth/register`, `/auth/login`, `/auth/otp/request` — SMS cost amplification, phone enumeration.
- `POST /auth/pin/verify`, `/auth/step-up` — PIN brute force. A 4-digit PIN has 10,000 combinations; without a lockout, exhausting it is seconds of work. **Update 2026-11-12:** a 5-attempt, 30-minute lock exists since `beevia-api` #110, but without a rate limit a burst of parallel requests is compared before it lands (§4.19).
- `POST /users/lookup`, `POST /contacts/sync` (500 numbers per call) — bulk phone enumeration of the user base.
- `GET /keys/{userId}` — **consumes a one-time prekey per call.** An authenticated attacker can drain a victim's entire prekey pool in a loop, degrading their forward secrecy until the pool is replenished.
- `POST /translate` — third-party cost amplification.

Add global throttling with tighter per-route limits on the auth, lookup and key-bundle routes. The PIN routes additionally need a lockout, not just a rate limit.

### 4.2 No CORS policy, and the WebSocket gateway allows all origins

`main.ts` never calls `enableCors()`, so browser clients are blocked by default — fine for a mobile-only product today, but it means the policy is unstated rather than chosen.

Meanwhile `src/messaging/gateway/messaging.gateway.ts:82` declares:

```ts
@WebSocketGateway({ cors: { origin: '*' } })
```

Any origin may open a socket. Authentication still gates what can be done, so this is not an immediate breach, but `*` should not survive to production. Drive both from an env-configured allowlist.

### 4.3 No security headers

`helmet` is not a dependency. HSTS, `X-Content-Type-Options`, frame options and referrer policy are all absent. This matters most for `/i/:code`, which serves HTML to browsers, and for `/api/docs` if it stays public.

### 4.4 No real health probe

`GET /` returns a static `"Hello World!"` and will happily return 200 with Postgres, Redis and MinIO all down. There is nothing an orchestrator or load balancer can key on, against a stated objective of 99.9% uptime and 2-second transaction latency.

`@nestjs/terminus` provides this with very little code. Proposed as `GET /health` in `openapi.proposed.yaml`.

### 4.5 No request correlation id

Logs record `[METHOD] url status - message` with no request id, and error responses carry no reference the user can quote. `POST /wallets/withdraw`'s documented error path tells the user to keep a reference number for support — there is no correlation identifier to tie that to a log line.

A `RequestIdMiddleware` populating an `X-Request-Id` header, echoed in the error envelope and included in every log line, is small and pays for itself the first time someone debugs a production payment.

### 4.6 `POST /cards/{id}/reveal` (when built) must be excluded from logging

Flagged now so it is not overlooked: the proposed reveal endpoint returns PAN and CVV. Whatever request/response logging is added later must exclude it explicitly, and the same applies today to `POST /kyc/bvn/verify-ownership`, which accepts a base64 selfie and an 11-digit BVN in the request body. `bvn` is stripped from *responses* by the interceptor, but nothing prevents a future request logger from capturing it on the way in.

### 4.7 A generated report outlives the permissions it was generated under

**Added 2026-09-10**, on `beevia-admin-api`'s new Reports module (`admin-api-rfc.md` §3.14).

`ReportsService.generate` does the careful thing: it resolves the requesting admin's `viewableModules` **at request time**, so a role change mid-run cannot widen or narrow the output. The comment says so explicitly — *"the report must reflect what the admin who asked for it was allowed to see, even if their role changes mid-run"*.

That scoping is then never re-applied. `GET /admin/reports/{id}` and `GET /admin/reports/{id}/download` are gated by `reports:view` and `reports:export` and nothing else — neither checks who requested the report, and the run history is team-wide by default. So an admin whose role sees one module can list, preview and download an `admin_activity` report generated by an admin who sees all of them.

Three properties make this worth fixing before the module is used rather than after:

- **The artifact is durable.** The CSV is stored on the row, so it keeps the wider scope permanently — narrowing the generating admin's role later does not narrow the file.
- **It is discoverable, not just reachable.** The history lists every report with its requester's name, so a narrower admin does not have to guess an id.
- **It is a generic escalation, not a report-specific one.** Any future report type inherits it, and the module is explicitly designed for report types to be added server-side without a client release.

Two fixes, either sufficient: persist the generating admin's `viewableModules` on the row and re-filter the preview and the CSV on read; or scope reads to reports whose requester's permissions are a subset of the reader's. The first is more honest about what a stored export *is* — a snapshot of one person's view — and it is the one to prefer if the reports are ever going to be shared.

**The general shape is worth naming**, because it will recur: *authorisation applied when an artifact is produced is not authorisation applied when it is read.* Every export, cache, snapshot and emailed attachment in this system has the same structure.

### 4.8 A statement PDF is encrypted with the account's phone number (2026-10-27)

`POST /statements` (`src/statements/`, #84) emails a PDF encrypted with AES-256 (`pdfVersion: '1.7ext3'`), and the password is the user's registered phone number in E.164 form. The cipher is sound; the password is not a secret. Every contact who has the user's number can open the file, and anyone who gets the attachment can find the password offline. A Nigerian mobile number is `+234`, a known operator prefix and seven more digits: about 10^7 candidates per prefix, a few hundred million across all prefixes, with no rate limit on offline guessing.

Options, cheapest first: say in the email and the app that the password is the phone number, so users can judge it (it may be an accepted bank convention); add a user-chosen statement password; or skip the attachment and send a short-lived, signed download link behind the app's own session. Whichever is chosen, write it down: this is the first path by which financial history leaves the app.

### 4.9 Blocking now stops calls, but not money (2026-10-27)

#83 made `CallsService.start` refuse a blocked direct pair (`403 blocked`), matching messages and conversation creation. Its commit says payments were "deliberately left alone for now". So a user who has been blocked can still `POST /payments/request` against the user who blocked them, which shows up in that user's Activity tab as needing attention. For harassment, an unwanted money request is the remaining channel. A `blocks.existsBetween` check in `PaymentService` for `request` (and, arguably, `send`, to stop unsolicited escrow holds) would close it. It needs a product decision on whether an incoming transfer from a blocked user should be refused or accepted silently.

**Update 2026-10-30.** `beevia-api` #88 adds ten real-Postgres tests for the whole block → unblock lifecycle (messaging both ways, the directional `blocked` flag, the flagged thread, the list, idempotency both ways). It pins the messaging half and leaves this gap exactly where it was. No test, and no code, touches `PaymentService`. The tests also showed that `openapi.yaml` described a different contract: "thread is hidden" (it stays, flagged), a `404` on unblock that the server never returns, and no `404` on block, which it does return. The spec was corrected the same day. `BVA-I353`'s `9e489f3` (28 Oct) reads exactly what #88 pins: `/users/blocks`, `DELETE /users/blocks/{userId}` and `blocked` as a boolean.

### 4.10 Help & Support: no admin can write the content, and search ignores the language fallback (2026-10-28)

`beevia-api` #86, `beevia-admin-api` #23 and `beevia-db-schema` #25 shipped the FAQ end to end on 28 Oct. The work is careful: real-Postgres tests, `websearch_to_tsquery` instead of `to_tsquery`, drafts by default, and a `restrict` foreign key under the "category not empty" check. Four things remain:

1. **No role holds `help_center`.** Migration `0040` adds the enum value and grants it to no one, and `PermissionGuard` has no super-admin bypass. Every `/admin/help/*` call returns `403` until someone with `roles_permissions:edit` grants it to a role. Without that grant, no FAQ content can be written, and the app's FAQ screen stays empty. Grant it to the content-owning role (and Super Admin) in a seed or migration, so a fresh environment does not depend on a manual click. **Corrected 2026-12-04 (§4.22, correction): `Super Admin` does hold this module. `beevia-db-schema`'s `sync.yml` runs `pnpm db:seed` after every release, and the seed grants every module to that role. What stays true is that no other role holds it.**
2. **Search has no `en-US` fallback, but every read does.** `HelpService.runSearch` filters `faq_article_translations.locale = <caller's locale>`. Categories, questions and answers fall back to `en-US`. While only English content exists, **every search from a Spanish, French or Chinese phone returns nothing**, although the same articles are listed and readable. Search the caller's locale first, then `en-US` for any article with no row in that locale, de-duplicated by article.
3. **Reorder does not check that the list is complete.** `assertCompleteOrder` checks that each id sent exists and is unique, not that every category (or every article in the category) was sent. A partial list renumbers those ids from 0 and leaves the rest in place, so two rows can share a position. The route text promises "Send **every** category id". Either enforce it (`existing.length === total`) or renumber the omitted rows after the ones sent.
4. **Small contract slips.** `GET /help/categories/{slug}` computes `article_count` before dropping untitled articles, so it can exceed the list it returns. Both category and article misses report `article_not_found`. The admin route text says `category_id`, but the validator reads `categoryId` and ignores the snake-case key.

### 4.11 Disputes: users can file them, and no admin can answer them yet (2026-10-29)

`beevia-db-schema` #26 (v0.0.45), `beevia-api` #87 and `beevia-admin-api` #24 shipped "Report an issue" end to end between 15:49 and 16:21 UTC on 28 Oct. The core design is sound. The server builds the transaction snapshot from the caller's own rows, so a user cannot claim a different amount. Ownership is in the `where` clause. Attachments must be on Beevia's own storage origin. A partial unique index allows one open report per transaction, which `409` explains rather than hides. Someone else's report returns `404`, not `403`. Closing a dispute requires a written answer, and the dispute module never moves money. Seven things remain:

1. **No role holds `disputes`.** This is §4.10.1 again, with a user-facing cost from the first day: `POST /disputes` is live (deploy on push), so complaints about money can be filed now, and every `/admin/disputes` call is `403`. Grant `disputes` with `help_center` in the same seed or migration. **Corrected 2026-12-04 (§4.22, correction): `Super Admin` does hold this module. `beevia-db-schema`'s `sync.yml` runs `pnpm db:seed` after every release, and the seed grants every module to that role. What stays true is that no other role holds it.**
2. **Card spending cannot be disputed.** It has no local row, so the reference resolves to `transaction_not_found`. `BVA-I339` lists "virtual card payment" among the types the sheet must cover. The schema already allows a dispute with neither foreign key, so a card dispute could be resolved against the partner's transaction list by reference.
3. **The transaction type is not stored.** `BVA-I341` asks for "the transaction's type on the dispute … so admin can filter and report by reason and type". The snapshot keeps `source` (`ledger`/`payment`) and uses the type only as a fallback for `description`. There is no type column or filter.
4. **Nothing tells the user when a dispute is answered.** Neither service's dispute code sends a push or socket event. The answer appears only when the user reopens the history.
5. **Claims are anonymous and unguarded.** `reviewed_by` is written only on the final answer. `resolve()` reads the status and then updates by id alone, so two admins can both claim, or both answer. Make the update conditional on the status that was read (`WHERE status = $read`) and record the claimant.
6. **`age_hours` ignores `reviewed_at`.** It is computed from `created_at` to now on every row. The commit says the answer time is stamped "so the age of an answered dispute means how long the person waited". Use `reviewed_at` when it is set. It is also the input to the PRD's 72-hour resolution KPI (§7.4).
7. **A malformed id is a `500`** on `GET /disputes/{id}` and both admin `/{id}` routes (§1.1, `22P02`).

**Update 2026-11-03: the module this section reviews was replaced** (§4.12). Item 1 still holds. Item 2 still holds. Item 3 is partly met, as the type feeds the derived title but is still not stored or filterable. Item 4 is half met, with a socket event and no push. Item 5 is fixed by the atomic claim. Item 6 is replaced by `waiting_since`. Item 7 still holds on the new `/{id}` routes. **A correction to this section's premise:** it called the cost of item 1 user-facing "from the first day", and the status report added that every complaint about money was waiting. The 3 Nov schema commit records that `transaction_disputes` had zero rows, and no client on any `main` called it. On that record, nobody was waiting.

Not built: dispute messaging (`BVA-I344`, `I343`'s thread), the open-dispute count (`I332`), agent assignment (`I350`) and support chat (`I347`). The board has `I350` (*Agent-Facing Conversation & Dispute APIs*) as To do, although #24 delivered its list, claim and status half.

### 4.12 Support threads: what stands between the code and a working service (2026-11-03)

`beevia-api` #89–#91, `beevia-admin-api` #25–#27 and `beevia-db-schema` #27–#28 replaced disputes with support threads and put an AI assistant in front of them (`api-rfc.md` §5.19, `admin-api-rfc.md` §3.16). The design is careful in the places that matter most: the tools only read, the user id cannot be chosen by the model, claims are atomic, and a resolved thread is read-only on the server. All of this comes from reading the code; nothing was run.

1. **No role holds `disputes`.** No migration or seed grants it, and `PermissionGuard` has no super-admin bypass. All nine inbox routes return `403` until a role is edited. A thread the assistant hands over therefore has no reader, and the user has been told "Someone from the team will pick this up". **Corrected 2026-12-04 (§4.22, correction): `Super Admin` does hold this module. `beevia-db-schema`'s `sync.yml` runs `pnpm db:seed` after every release, and the seed grants every module to that role. What stays true is that no other role holds it.**
2. **`support_hours` is empty and nothing writes it.** No migration inserts into it, `src/seed` does not mention it, and neither API has a route for it. With no row, `isWithinHours` is false, so `GET /support/availability` reports offline permanently.
3. **The assistant is not told what a dispute is about.** `runAssistant` passes only message bodies, and `SupportAgentService.respond` uses `thread.id` and `thread.userId`. The reason, reference and snapshot never reach the model, although #89's commit says most reports are answered by reading the transaction's status back. Pass them in as context.
4. **A fraud reason does not go straight to a person.** `STRAIGHT_TO_HUMAN` tests message text only. A dispute with reason `didnt_make_this_transaction` and a note saying "please check this" goes to the model. Force handoff on that reason as well.
5. **A dispute with no `details` calls the model with no messages.** `details` is optional. That request should fail and be caught, handing over with outcome `error`. It would work by accident, and would record every such report as an assistant failure. Skip the turn.
6. **Run one real chat.** Every chat's first stored message is the assistant's greeting, so the model call opens with an `assistant` turn. The specs stub the model, so they cannot show whether the provider accepts that. The API docs consulted did not settle it. If it is refused, every chat would hand over at the first message and the assistant would never answer one.
7. **Account data now goes to a third party, and no consent record exists.** Support messages, balances, transaction descriptions and masked card numbers are sent to the model provider. The PRD does not mention an assistant, and its consent list (location, biometrics, translation) does not cover this. Decide it explicitly, and cover it in the privacy notice. Whether the user is told they are talking to an AI also needs a decision: `support.views.ts` says the client shows both as Beevia Support.
8. **No push on an agent's reply.** `support_replies` was added to notification preferences and nothing reads it. A reply reaches only a connected socket, so a user who has left the app hears nothing. `BVA-I347` asks for the push.
9. **"Logged" is an application log line.** The route description says who read what is recorded, and `hs7` asks for that record. `this.logger.log` is not queryable and rotates. Use the admin activity log.
10. **Smaller points.** Card spending still cannot be disputed. `rejected` is gone, so a refused dispute reads as `resolved`. Malformed ids still return `500` on `/{id}` routes, and a non-UUID `assignedTo` will too (§1.1; #91 fixed the reference path only). `SupportAvailabilityService.current` counts `support_available` admins without checking they are active, so a suspended admin can keep support "online". The controller description still says `assigned_to` and `resolution_note`; the schema takes camelCase and ignores unknown keys. `GET /admin/support/agents` and assign do not agree on active admins. `support_flows` is unused and can be dropped, as #89's commit says.

**The migration order was stated and accepted.** #27's commit says the table drop lands before the new API, so the dispute routes return `500` in between. By merge times that was about 2h 10m (11:27 → 13:38 UTC). With no rows and no client it cost nothing this time. It is §7.7's point in practice: nothing in any of the three pipelines would have stopped it.

**Update 2026-11-04.** Item 2 is **closed**: `beevia-db-schema` #29 seeds weekdays 09:00–18:00 Africa/Lagos, and `/admin/support/hours` writes it. Support still reads offline, because `online` also needs an on-duty admin and going on duty needs `disputes`. Item 1 is therefore now the single blocker. Item 10's `support_flows` was dropped. Items 3–9 are unchanged: `runAssistant` still passes message bodies only, `STRAIGHT_TO_HUMAN` still tests text only, and the read log is still `this.logger.log`. #92 widened what the assistant is asked to handle (five topics) without changing what it is told about a dispute. The availability count still does not check that an admin is active.

### 4.13 Card limits and card disputes: what the code does against what it says (2026-11-04)

`beevia-api` #92–#94, `beevia-admin-api` #28 and `beevia-db-schema` #29–#30 (`api-rfc.md` §5.20, `admin-api-rfc.md` §3.16). All of this comes from reading the code; nothing was run. The commits are unusually frank about their limits, and the funding-cap naming is the right call.

1. **Decide what a card limit is.** `BVA-I385` asks for limits "actually enforced on card spending", `BVA-I387` for "applying them at the provider", and `BVA-I372` for approving or declining payments in real time against the wallet balance. #94 says the provider cannot do this, and its public docs agree as far as they go (`description` is the only editable attribute, and `cardPayment.*` events are after the fact). What exists is a cap on money moved onto the card. Either accept that and rewrite the stories and the screen copy, or take the requirement to the provider, including whether card product configuration can hold limits. `I372` shows REVIEW/QA with no code behind it.
2. **A merchant payment still cannot be disputed.** #92 resolves `card_transfers` and `card_topups`. The schema defines the first as "money moved between a user's wallet and one of their cards" and the second as "a user-initiated wallet funding by card (Paystack)". Neither holds a purchase, and `CardActivityService` says spending "is never stored here". So "my card was charged twice" still gets `404 transaction_not_found`, including from a `spend` row's own reference. The schema's own comment calls this "the transaction most likely to be disputed" and already allows a reference and snapshot with no foreign key. Resolve the reference against `listCardPayments` before giving up. §4.11 item 2 stays open.
3. **The assistant is told the opposite.** `getTransaction`'s description says it covers "card spending", the prompt repeats it, and the same description says `notFound` means the reference "is not one of this user's — say so plainly". A user asking about a real charge could be told it is not theirs. The prompt's "explain a decline" has no decline data behind it either, as no tool reads the partner. Add a card-payments tool, or correct both texts and hand over.
4. **A withdrawal is labelled `card_payment`.** The dispute path and the tool both map `direction !== 'fund'` to `card_payment`. In the dispute path the type only feeds the title, where both map to "Virtual card". The tool hands it to the model, which could read a user's own withdrawal as a purchase, although its description does say "Money moved off the card".
5. **`transactionType` on the inbox list does not work.** It tests the snapshot's `type` and `source` keys. No snapshot has a `type` key, and `source` holds `ledger`, `payment`, `card_transfer` or `card_topup`, so of the nine accepted values only `payment` can match. That value then escapes the other filters: the raw `a or b` fragment is not parenthesised, and Drizzle's `and()` (checked in 0.45.2) wraps the whole list, not each item. So the SQL reads `status in (…) and a or b and …`, and a resolved thread appears in the working queue. #28's tests do not cover this filter. Store the type on the thread and wrap the `or`.
6. **`GET /admin/support/conversations/{id}/transaction` does not read payments.** `liveTransaction`'s last branch returns `null` whether or not the reference is a UUID, while the route description says payments are covered. A payment dispute reads "Transaction no longer found", a false signal to an agent deciding it.
7. **`unreadOnly` filters after paging.** `meta.total` still counts the unfiltered rows, so a page can be short or empty with more behind it.
8. **The funding check can be raced.** `assertFundingAllowed` reads the total and returns before `cardTransfers.create`, with no lock or transaction around them, so two simultaneous fundings can both pass. #94 counts pending fundings to stop several slipping past, and this is the remaining gap. The sum could also be taken under a per-card lock.
9. **`PUT /admin/support/hours` accepts any `timezone` string.** `SupportAvailabilityService.minutesIn` passes it to `Intl.DateTimeFormat` unguarded, which throws on an unknown zone, so one typo would make `GET /support/availability` fail for every app user. Validate it against `Intl.supportedValuesOf('timeZone')`.
10. **Same deploy ordering as 3 Nov.** Release for #29 (15:26 UTC) dropped `support_threads.flow_state`, while `beevia-api` #92 and `beevia-admin-api` #28 merged at 15:47 and 15:50. Code on the previous schema package names that column when it selects from the table, so support reads probably failed for about 20 minutes. This is inferred from merge times; workflow and deploy times cannot be seen from here. There was little to break today, but nothing in any pipeline would have stopped it (§7.7).

### 4.14 Cards: today's fixes, and the default limit that applies to everyone (2026-11-05)

`beevia-api` #95–#99, `beevia-admin-api` #29–#30 and `beevia-db-schema` #31 (`api-rfc.md` §5.21, `admin-api-rfc.md` §3.15, §3.17). All of this comes from reading the code and the commit messages; nothing was run, and the production facts below are the commits' own.

1. **Card funding and reveal were broken against the real provider, per the commits.** #97 says all three production fundings failed with "Insufficient balance", because transfers drew on the user's own (empty, by design) Anchor account instead of the pool. #95 says every reveal answered `401` because the code called a path that is not a provider route (checked against sandbox), and moves it to the documented one. Both fixes are right in kind, and both are exactly what a mock cannot show. This report has scored the card routes from the code alone, and those scores say nothing about whether they ran. Whether `ANCHOR_POOL_ACCOUNT_ID` is set in production is not visible; unset, the fallback silently restores the failing behaviour.
2. **The seeded default is a behaviour change for every card, on deploy.** Migration 0050 inserts NGN 500,000 for both windows, and `assertFundingAllowed` now applies `card.dailyLimit ?? default`. A card with no limit of its own, which until today meant no cap, is now capped on deploy. Per-transfer maximum is 1,000,000, so a single funding between 500,000 and 1,000,000 that worked yesterday is refused. Nobody is told in the app, because the client does not read `source`. **Decide whether that is the intended default**, and whether the app should say so.
3. **`PATCH /cards/{id}/limits` changed meaning.** `null` used to remove the limit; it now clears the card's own limit, so the default applies. A client that sends `null` to mean "no limit" now gets the 500,000 default instead, and a user can no longer choose "no limit"; the only way past the default is a larger limit of their own. That is intended, per the commit ("a card's own limit overrides the default, above or below").
4. **`PUT /admin/settings/card-limits` is unaudited and unlimited above.** It records the last editor only, accepts any positive amount up to 12 digits, and takes effect for every card at once. The dashboard has no screen for it, so today it is reachable with a token and a Super Admin role.
5. **The article list's `search` is not locale-bound.** The route text and the DTO say it matches "the title in `locale`". The query matches any translation's title, then keeps only the matching translation rows, so an article found by a Spanish title while `locale=en-US` comes back with `title: null`. It reads as an untranslated article.
6. **The article list's `meta.total` ignores `untranslated`.** The count query has the same `where` but no `having`, so with `untranslated=true` the total counts every article and the last pages are short.
7. **Top-up sweep (#98) is sound, with one cost.** A top-up stays `pending` for 30 minutes, so a user who abandons a checkout now sees "pending" where the old code said "abandoned" at once. Late payments are credited, which is the point.
8. **Carried from §4.13 and not touched today:** merchant payments cannot be disputed, the assistant's text says they can, `transactionType` matches only `payment`, the transaction view never reads payments, `unreadOnly` filters after paging, the funding check can be raced (and now has one more input, the default), and `PUT /admin/support/hours` accepts any timezone.

### 4.15 KYC tiers: a NIN step with no client, and limits that nothing applies (2026-11-06)

`beevia-api` #100–#101 and `beevia-db-schema` #32–#33 (`api-rfc.md` §5.22). All of this is from reading the code and the commit messages; nothing was run.

1. **~~The app cannot create a banking account on this contract.~~ Resolved on the server on 2026-11-09 (§4.16).** Provisioning no longer waits for the NIN (#104), so a new banking user gets an account without it. What remains is the second half: nothing in the app can send a NIN, so every new account falls to Tier 0 after 30 days. As published on 6 Nov: provisioning waited for a verified NIN, and neither `beevia-mobile` `main` nor `origin/BVA-I353` calls `POST /kyc/nin` or `POST /upgrade/nin`. A new user who finishes the BVN and profile steps gets `200` from `POST /kyc/profile` and nothing is queued; the client reads `GET /wallets` only, so it has no error to show. Until the NIN step ships in the app, either hold the server change back from users or expect support tickets that say "my account never appeared". Existing accounts are unaffected.
2. **The branch's Transaction Limits screen parses a response that no longer exists as proposed.** `wallet_limits.dart` reads `per_transaction_max`, `daily_max`, `daily_remaining`, `monthly_max` and `monthly_remaining` from a list. The route returns one object with `daily.limit`, `daily.used` and so on, so the parser yields zeros and the usage card would read 0 of 0. Fix the client to the shipped shape (`api-rfc.md` §5.22), and handle `limits_tier` and `grace_until`, which the proposal did not have.
3. **The tier limits are reported and not applied.** Only `GET /kyc/status` and `GET /wallets/limits` read `kyc_tier_limits`. Sends, payouts and card fundings do not check the daily, monthly, single-transfer or maximum-balance figure, and `kyc_holds` (money received above a Tier 2 cap, "parked until they upgrade") has no code. The commit message for #101 says the computation is shared "so limit enforcement can reuse it", which reads as an intention. Until enforcement lands, the screen shows a cap the server does not hold, and a user who reads "NGN 200,000 a day" can send more. Decide whether the screen should ship before the check does.
4. **Tier 3 is a table with no route.** `address_verifications` and `address_verified_at` exist, and nothing creates a check or receives the YouVerify field agent's result. `GET /kyc/status` will report `next: { tier: 3, missing: ['address'] }` to every Tier 2 user for a step that cannot be done.
5. **The grace period ends in about thirty days and nothing happens then.** Migration 0051 sets `kyc_grace_until` to now plus 30 days for every user with a verified BVN, including users whose wallet was never provisioned. After it, `tier` is 0 and `limits_tier` is 0, so every limit reads `0`. With no enforcement that changes only what the screen says. With enforcement it would block every existing user who has not added a NIN. Agree what happens at the end of the grace before enforcement is written.
6. **`isSubjectConsent: true` is a constant.** Both the BVN and the new NIN lookups tell YouVerify the subject consented, with no consent step in the app and no consent record anywhere (PRD consent management is the rubric's line 10 at 0). The NIN is more sensitive than a BVN in a way a user would recognise, and it is stored whole in `users.nin` (`varchar(20)`, unique), as the BVN is. Account deletion clears it. Record the consent that is being asserted.
7. **The name match is a set test on first and last name.** `sameIdentity` accepts the NIN record when the date of birth matches and the BVN's first and last name words are all among the NIN's names. A common name with a matching date of birth passes, which is how an identity match usually works, but the check proves the two records agree with each other, and not that the person holding the phone is the person named. The BVN step's face or record proof is what carries that, and `phone` ownership is still unavailable (`method_unavailable`).
8. **The only document check was removed, and `POST /kyc/international/start` was written to mirror it.** The Entrust columns stay in `users`. Tier 3 and the international tier both need a document or an agent, and neither has a provider wired. The `entrust` naming findings in §3 and §4 are now partly moot: the route is gone, the column `entrust_applicant_id` is not.
9. **The tier limits have no admin.** The migration says an administrator can change them, and `beevia-admin-api` has no route for `kyc_tier_limits`, so a change today is a SQL update. The seeded Tier 2 figures (NGN 200,000 a day, NGN 500,000 held) and the single-transfer limit (seeded to the daily limit) are the author's reading of the CBN rules.
10. **`GET /cards/{id}/transactions` is now the one route that returns kobo.** #100 fixed the balance, the activity rows and the statement, and left this route passing the partner's payments through, with a note in the route text. A client that renders `amount` here shows card spending 100 times too high, and the same screen's other fields are naira. Convert it in the response, or retire the route in favour of `/activity` (which already merges fundings). No card payment has happened yet, per the commit, so nobody has seen it.
11. **Carried from §4.14 and not touched today:** the funding default, the pool variable, the article list's `search` and `meta.total`.

---

### 4.16 The NIN moved after account opening, and the limits routes had been failing (2026-11-09)

`beevia-api` #102–#105, `beevia-db-schema` #34 (v0.0.53) and `beevia-admin-api` #31 (`api-rfc.md` §5.23). From reading the code and the commit messages; nothing was run.

1. **The grace clock now starts for every new banking user, and the app cannot end it.** A new NGN account without a NIN gets 30 days at Tier 2 limits, then Tier 0 until `POST /kyc/nin` succeeds. `beevia-mobile` has no NIN step, on `main` or on `BVA-I353`, and no design for one is on the board. Because nothing enforces the limits, the end of the 30 days changes only what `GET /wallets/limits` reports, so the cost is hidden today and arrives the day enforcement is written. Ask design for the screen and its four error states (`nin_not_found`, `nin_mismatch`, `nin_already_used`, the attempt limit) before that.
2. **A contract described from the code was wrong, and no test in the suite could have said so.** `GET /wallets/limits` and `GET /kyc/status` returned `500` for most users from publication until #102. The unit specs mocked the lookup that threw. #102's database-backed spec is the right fix; the other new routes in this cycle (`POST /activity/seen`, take-over) also ship database-backed specs, which is a good change in practice. Treat any route that has only mocked specs as unproven until someone calls it once.
3. **Hand-edited specs keep drifting.** Two more contract changes this cycle (`POST /kyc/nin` returning a different body, `unattended_count` meaning something new) are the kind a generated spec would carry for free. Carried from §5.4.
4. **`beevia-admin-api` pins `beevia-db-schema` 0.0.50, while the consumer API is on 0.0.53 and the database has migration 0053.** The two services share one database, so each runs against columns the other's package does not know. That is harmless until the admin API writes to a table a later migration changed. Nothing here says whether it is intended.
5. **The takeover queue crosses a service boundary on Redis.** The admin API enqueues, the consumer API consumes, and the only fallback is a plain note after 5 seconds. If the consumer API's worker is down or a deploy is rolling, every takeover posts the plain note and the agent gets no summary, with no error. Add a metric or a log line for the fallback before agents rely on the summary.
6. **A reply the assistant was writing is silently dropped on takeover** (logged as `superseded`). That is the right behaviour for the user, and the log is the only evidence. Worth a count in whatever dashboard watches the assistant.
7. **`POST /activity/seen` is meant to be called on entering and on leaving the tab.** If the client calls it only on entry, anything that arrives while the tab is open will count from the next visit. Say which in the client brief when the work is scheduled.

### 4.17 A reset route and test identities, and half of §4.16 moved on the client (2026-11-10)

`beevia-api` #106 and #107 (`api-rfc.md` §5.24), and `beevia-mobile` `origin/BVA-I353` at `c04e207`. From reading the code; nothing was run.

1. **`DELETE /kyc/nin` lets any signed-in user clear their own NIN and restart their own grace, wherever `KYC_RESET_ENABLED` is true.** It defaults to false and is a `404` otherwise, which is the right shape. But it is guarded the way `OTP_ECHO` is (§1.2), by a default and a comment saying it must be off in real production, and nothing fails startup if `NODE_ENV` is `production` and the flag is on. Add the same cross-field refinement that §1.2 asks for, for both. `KYC_TEST_IDS_ENABLED` already does the right thing, because the code ignores it unless `ANCHOR_BASE_URL` is the sandbox.
2. **The reset interacts with the tier limits the day they are enforced.** `grace=expired` sets every limit to zero for that account, which is a useful test and a quick way to lock a real tester out of a live account. Say which environment the flag is on.
3. **§4.16 items 1 and 7 now have client code, on a branch.** `c04e207` adds a NIN screen (`verify_nin.dart`), a banner that reads `grace_until`, and a call to `POST /activity/seen` on entering and leaving the Activity tab; the limits model reads the shipped `daily.limit` shape. None of it is on `main`, and it was read, not run. Item 2 (a route with only mocked specs is unproven) stands, and the branch's own mock server answers the new routes, so its tests do not prove them either.
4. **The branch is the only place the client meets the contract**, and its mock fixtures were written from the specs. Call each of `GET /wallets/limits`, `GET /kyc/status`, `POST /kyc/nin` and `POST /activity/seen` once from a real build against the sandbox before the branch is merged.

### 4.18 The client merged; ringing and voice notes arrive with no client (2026-11-11)

`beevia-mobile` #58 (merged to `main` 10 Nov 15:07 UTC) and `beevia-api` #108 and #109 (`api-rfc.md` §5.25). From reading the code; nothing was run.

1. **§4.17 items 3 and 4 are now on `main`.** #58 carried `BVA-I353` (NIN screen, deadline banner, limits screen, the Activity "seen" call, card management) together with the test and UI-audit branches. The debug `print` in the Activity provider is gone. `verify_nin.dart` still matches only `too_many_attempts`, `nin_mismatch` and `nin_already_used` by name; `nin_not_found`, `bvn_required` and `verification_unavailable` fall to a generic message. The "call each route once against a real account" check is still not shown to have happened.
2. **Voice notes are now validated, and the app has no voice notes yet.** `durationMs` appears nowhere in `beevia-mobile/lib`, and no send path on `main` chooses `type: audio` (the attachment picker never does), so nothing breaks today. When a recorder is built, it must send `contentMeta.durationMs` and a single `audio/*` file under 10 MB, or every note is a `400`.
3. **`call.ringing` has no client.** Nothing on `main` sends the command or handles the event, so the caller still cannot tell "ringing" from "delivered nowhere". Small, and a natural pair with the still-unhandled `call.ended` push.
4. **The upload fix is good, and it leaves orphans.** Files uploaded before attribution can no longer be deleted through `DELETE /upload` by anyone, including their owner. #108's cleanup on photo replacement covers attributed files only. A one-off backfill of uploader metadata from `avatar_url` / group photo columns would let both paths reach the old files.
5. **Was the photo-deletion hole exploited?** Until #108 any signed-in user could delete another user's or group's photo by key. Storage access logs, if kept, would show it. Worth one look.

### 4.19 The PIN lock: right idea, three gaps (2026-11-12)

`beevia-api` #110 and `beevia-db-schema` #35 (`api-rfc.md` §5.26). From reading `AuthService.checkPin`; nothing was run.

1. **Requests sent together are all compared before the lock lands.** `checkPin` reads `pin_locked_until` from the user row loaded at the start of the request, then runs scrypt, and only a *wrong* answer touches the counter. The counter is atomic, as the commit says, but the comparison is not gated by it: every request that loaded the row before the fifth wrong answer was written gets its PIN compared, and a right one among them succeeds. With no HTTP rate limit (§4.1), a single session can send a burst far larger than five. Reserve the attempt first (`UPDATE users SET pin_failed_attempts = pin_failed_attempts + 1 WHERE id = $1 AND (pin_locked_until IS NULL OR pin_locked_until < now()) AND pin_failed_attempts < $max RETURNING …`), compare only if a row came back, and give the attempt back on a right PIN.
2. **The lock does not escalate.** Locking sets the count back to zero, so the pattern is five guesses per 30 minutes, indefinitely: about 240 a day, all 10,000 PINs in about 42 days, half in about 21. Count consecutive locks and lengthen them, or require Forgot PIN after the second or third.
3. **A `reset_token` can be used more than once in its 5 minutes**, and a reset does not end other sessions. Record a `jti` on use, and consider revoking the account's other refresh sessions on reset, since the reset is exactly what a session thief would do next.
4. **The client is on a branch.** `beevia-mobile` `main` still answers "Forgot PIN?" with "coming soon" (`wallet_widgets.dart`). `feat-forget-pin-fixes` (pushed 12 Nov 06:49 UTC) calls the three routes and handles `pin_locked`, `attempts_remaining` and `pin_reset_invalid`. Until it merges, a user who trips the lock waits 30 minutes with no way out.

### 4.20 Edit and delete fixed on the server; the app reads only half of it (2026-11-16)

`beevia-api` #112 and `beevia-db-schema` #36 (`api-rfc.md` §5.28). From reading the code; nothing was run.

1. **The app cannot edit.** `beevia-mobile` `main` has no edit action, no `message.edit` call and no `message.edited` handler. The server half is complete; the feature is not in users' hands. It is not an item on any board.
2. **Catch-up `changes` are not read.** The app's catch-up (`fetchPendingMessages(afterSeq: …)`) reads `messages` and ignores `changes`, so a phone that was offline when a message was deleted or edited still shows the old message. The server now sends what is needed.
3. **`deleted_for` is read as a list.** The app on `main` treats `deleted_for` as user ids, or looks for a `deleted_for_everyone` flag that the server does not send. The server sends the string `everyone`. The history rows of messages deleted for everyone therefore reach the app's decrypt path with no ciphertext rather than being removed. The workspace spec was also wrong here until today (it said list); the commit says the Postman example was too, and that the app followed it.
4. **An edit replaces every envelope.** A recipient device the sender's app does not include in the edit (for instance one registered since the original send) loses the message's content and counts as `unresolved`. Worth a line in the client's edit code when it is written: encrypt to the current device list, as for a send.
5. **The migration ran through the ungated path.** 0.0.55 rewrites existing rows (`deleted_for = 'sender'` → `message_hides`) and was applied by `beevia-api`'s `sync` job on push, with no test job before it (§7.7).

**Update 2026-11-17: points 1–4 are written on a branch, not on `main`.** `beevia-mobile` `feat-forget-pin-fixes` gained `d55630e` (17 Nov 05:51 UTC, 47 files). It adds an edit action (text only, the sender's own, a 15-minute window), `message.edit` with `{requestId, messageId, envelopes}`, which matches `wsEditMessageSchema`, and a `message.edited` handler. Catch-up now applies each `changes` entry (`ChatEvents.applyChange`: edited, deleted, updated), and `deleted_for` is read as the string the server sends. Edit envelopes go through the same builder as a send, which answers point 4 as far as reading can tell. Two notes for the review. The client hard-codes the 15-minute window, but the server reads `MESSAGE_EDIT_WINDOW_MINUTES`, so changing that setting alone would make the two disagree. And none of this reaches users until the branch is merged: it has no pull request. Read, not run.

**Update 2026-12-11: points 1 to 3 are closed on `main`.** `beevia-mobile` #73 merged the work above. The edit action, `message.edit`, the `message.edited` handler, catch-up `changes` (`conversation_provider.dart` → `ChatEvents.applyChange`) and `deleted_for` read as a string are on `main`, so a phone that was offline when a message was deleted now removes it on catch-up. Read, not run on two devices. The 15-minute edit window is still a constant in the client (`chat_details.dart:185`) while the server reads `MESSAGE_EDIT_WINDOW_MINUTES`.

### 4.21 Status: a whole feature in one morning, and what stands between it and a safe launch (2026-11-23)

`beevia-api` #115 and #118, `beevia-admin-api` #33, `beevia-db-schema` #39 (`api-rfc.md` §5.29, `admin-api-rfc.md` §3.18 and §5.1c). From reading the code; nothing was run. The design is careful in several places worth keeping: the audience is fixed at posting, every read re-checks blocks and hides, the report key is verified against the stored ciphertext, a mute sends no event, and the strict close body was fixed with a test the same hour. The points below are what reading found beyond that.

1. **~~No role can review a report.~~ Wrong as written; corrected 2026-12-04 (§4.22, correction).** `Super Admin` holds `statuses` through the seed, which the schema repo's `sync.yml` runs after each release. As published: Migration 0056 adds the `statuses` permission module and grants it to no role, as 0044 and 0045 did for `help_center` and `disputes` (§4.10, §4.11). `admin.seed.ts` grants every module to Super Admin when it is run, and no workflow runs it. Until it is granted: reports are accepted, the third reporter hides the status, and no one can open or close the case.
2. **An unreviewed case keeps readable evidence without limit.** The retention sweep deletes evidence a set number of days after a case **closes** (`status-reports.service.ts`, `sweepEvidence`). A case nobody closes is never swept. With point 1, every report filed today leaves a sealed status, its key and a copy of its file stored indefinitely. Sweep open cases too after a longer limit, or close overdue cases automatically.
3. **The review deadlines are as long as the content lives.** Urgent reports are due in 24 hours and the rest in 72 (`statuses.constants.ts`); a status lives 24. `no_breach` restores only a status that is still live. So when three people report a status, it is gone for the rest of its life in practice, whatever the reviewer later decides. The audience includes everyone in any group chat the poster has written in, so three members of one group are enough. Either give auto-hidden cases a much shorter target, or accept that three reports is a removal and say so in the product.
4. **A status that was deleted or has expired cannot be reported.** `report()` needs a live status the reporter can still see. A poster can post, wait for it to be seen, and delete it; the server then has nothing, and the route answers `404`. Decide whether that is acceptable. One option is to keep the sealed status (not the key) for a short time after deletion, so a report can still be checked.
5. **The evidence key is stored as received.** `status_report_evidence.content_key` holds the key in the clear beside the ciphertext, and the file copy sits in the same bucket as attachments under `status-evidence/`. The `statuses` permission guards the admin route, not the database or the bucket. Wrapping the key with a server-held key would mean a database dump alone opens nothing.
6. **Reading evidence leaves no trace.** `GET /admin/statuses/reports/{caseId}` and `.../evidence/media` decrypt user content and write neither a log line nor an activity row. The KYC unmask route logs the admin id for the same kind of access. Log these the same way.
7. **The evidence file is served with a content type the poster chose.** `evidenceMedia()` sets `Content-Type` from `media.mime` inside the decrypted status, with no list of allowed types, and neither API sends `X-Content-Type-Options` (§4.3). A file posted as `text/html` would come back from the admin API as HTML. What a browser does with that depends on how the dashboard shows it, and that screen is not written yet. Allow `image/*` and `video/*` only, send anything else as `application/octet-stream` with `Content-Disposition: attachment`, and add `nosniff`.
8. **Upload size is enforced only at complete.** The part URLs are plain presigned `UploadPart` URLs with no length in the signature, valid for an hour and reissued on every `GET /statuses/uploads/{id}`. Nothing limits how many uploads a user has open, and an upload never completed is cleared only after 24 hours. With no rate limiter (§4.1), one account can park far more than 16 MB in the bucket. Cap open uploads per user, and add a bucket lifecycle rule for incomplete multipart uploads as a backstop.
9. **The daily limit counts statuses that still exist.** `assertUnderDailyLimit` counts rows posted in the last 24 hours, and deleting a status deletes its row. Post, delete, post again is unlimited, and every post sends `status.posted` to the whole audience. Count from something deletion does not lower.
10. **The file is not checked against the key.** A report verifies the key against the text or caption only. If the file was sealed differently, the reviewer's media route fails with an unmapped `500` where the case view has an `unreadable` flag. Low, since official phones seal both with one key.
11. **Leaving a group does not take its members out of your audience.** `StatusAudienceService.recipients` checks that the recipient is still in the chat, not that the poster is. Someone who left a group last month still reaches its current members if they seal keys for them. Probably unintended; one extra join condition.
12. **It went out through the ungated path.** Migration 0056 creates twelve tables, and `beevia-api`'s `sync` job applied it on push with no test job in front (§7.7). The commits describe integration and storage tests; whether they ran before the deploy is not visible.
13. **No client, no board item, no PRD line.** Neither app calls any of the 26 routes, and the sealed payload's shape is defined only in the Postman folder. Before a client is written, put the format (`v: 1`) in a document both client teams read, and record who decided to build Status and where it sits against the four MVP gaps.

### 4.22 Limits that now bite, a deletion without the PIN, and moderation that needs two people (2026-12-04)

`beevia-api` #120–#124, `beevia-admin-api` #34–#35, `beevia-db-schema` #40–#41 (v0.0.59, v0.0.60), and `beevia-mobile` `origin/feat-status-delete-account` at `144a79d` (`api-rfc.md` §5.30, `admin-api-rfc.md` §3.18 and §5.1c). From reading the code on `origin/main` and on the branch; nothing was built or run. Where a point rests on reading two sides and inferring the result, it says so.

**Correction to §4.10.1, §4.11.1, §4.12.1 and §4.21.1.** Those points said no role holds `help_center`, `disputes` or `statuses`, and that the seed which grants them is run by no workflow. The second half is wrong, and has been since the points were written. `beevia-db-schema/.github/workflows/sync.yml` runs `pnpm db:migrate` and then `pnpm db:seed` after every successful Release (the step is named "Migrate and seed", and has been there since `2470ec5` on 2 Aug). `src/seed/index.ts` calls `seedSuperAdminRole`, which upserts a full row for every value of `adminModuleEnum` on each run. So `Super Admin` should have held each module from the release that introduced it. The earlier reading looked at the migrations and at `beevia-api`'s `release.yml`, and not at the schema repo's second workflow. What remains true: no migration grants these modules, `PermissionGuard` has no bypass, **no role other than `Super Admin` holds them, and no Support or Compliance role is seeded.** Whether the Sync runs succeeded, and what production's `admin_role_permissions` table holds, is not visible from here.

**Update 2026-12-07 to point 1: the date has passed.** No commit reached any repository between 3 Dec 21:15 UTC and this reading, so the code that ran into the date is the code described below. Read again from `origin/main`, the effect is wider than point 1 says:

- **Nobody can pay a lapsed user.** Tier 0 has a maximum balance of zero (`NO_TIER`), so `assertRecipientCanReceive` refuses every send, transfer and paid request addressed to them with `recipient_cannot_receive`.
- **Bank deposits still arrive.** They are credited whatever the balance (`anchor-webhook.service.ts` → `flagIfOverMaxBalance`), so money can go in and cannot come out.
- **The account cannot be deleted while it holds money** (`nonzero_balance`).
- **The admin API has no way to extend or lift it,** for a user whose NIN lookup fails.
- **It repeats.** An account opened without a NIN since #104 (9 Nov, 09:47 UTC) gets its own 30 days, so the earliest of those lapse from 9 Dec.
- **The app does say something.** `beevia-mobile` `main` shows `NinBanner` on Home and Wallet with the deadline, and after it "Your limits are paused. Add your NIN to send money again." The HTTP screens show the server's sentence. The chat actions do not (§5.18). The 4 Dec reading that a refused user sees a generic failure was wrong.

Whether production's `kyc_grace_until` values were changed by hand, and how many accounts are affected, cannot be seen from here.

**Update 2026-12-08 to point 1: nobody is warned off the app, and staff cannot see who is affected.** Read from `origin/main`; no commit since 3 Dec.

- **No reminder is sent.** No scheduled job in `beevia-api` looks at `kyc_grace_until`, and no push, email or text mentions it. The only warning is the app's banner, which needs the person to open a build from 10 Nov or later. A messaging tool outside these repositories would not show here.
- **The admin API never reads the NIN or the grace date.** `beevia-admin-api` has no reference to `nin_verified_at` or `kyc_grace_until`. Its five checks are phone, email, BVN, liveness and address, so a frozen account whose five checks pass reads **verified**, with an active wallet.
- **The support assistant does not read them either.** `getAccountStatus` (`beevia-api/src/support/support-agent.tools.ts`) returns `kyc_level` and the BVN, ID, phone and email flags, and the instructions name "BVN, ID, phone or email" as the possible outstanding steps. A frozen user who asks why gets an assistant that cannot know. Add `nin_verified_at`, `kyc_grace_until` or the effective tier to the lookup, and name the NIN in the instructions.
- **The 30 days start when the NGN account is opened** (`wallet-provisioning.service.ts` → `startNinGrace`), not at signup, and signup no longer asks for the NIN (#104). So every banking account opened without one has its own date.
- **The length is a constant in code** (`KYC_GRACE_DAYS = 30`). Lengthening it needs a release and affects only accounts opened afterwards; dates already set need a data change.

**Update 2026-12-09 to points 6 to 8: a public web path now deletes accounts, and it asks for the PIN (`api-rfc.md` §5.31).** `beevia-api` #126 and #127 add four routes under `/account-deletion` for Google Play's delete-account page. Read from `origin/main`.

- **The web path asks for more than the app does.** A `chat_banking` account confirms with its PIN under the shared wrong-PIN lock; `DELETE /users/me` still takes only the texted code. Point 6 stands for the app: put the PIN (or step-up) back there.
- **Point 7 now has a public front door.** The same `OtpService.verify` read-then-write backs `POST /account-deletion/verify`, reachable with only a phone number. The new hourly limits (5 codes per number, 10 per address; 30 verifies per address) help, and fail open without Redis. The wrong-code guess is still not atomic.
- **Point 8 applies as well:** `start` returns `dev_otp` when `OTP_ECHO` is on.
- **Anyone who knows a number can text that person a deletion code** (5 an hour). The SMS wording is the only mitigation; a flood is a nuisance, not a deletion. Decide whether the 404 `account_not_found` answer, which says whether a number has an account, is acceptable on a public route (it is what the design shows).
- **Point 14 (Anchor deposit account outlives the user) is unchanged** and now reachable without the app.

**Money (#120, #121)**

1. **The end of the NIN grace now freezes money, and the date is about 6 Dec.** The tier limits are enforced since 1 Dec (`MoneyPolicyService`, called from sends, transfers, paid requests, bank withdrawals, card fundings and top-ups). `effectiveTier` puts a BVN-only user at Tier 0 once `kyc_grace_until` has passed, and Tier 0 answers `403 kyc_required`. Migration 0051 set that date to 30 days after it ran for every existing banking user; v0.0.51 was released on 6 Nov at 12:13 UTC. From then, a user who has not added a NIN cannot send, pay a request, fund a card, **or withdraw their own balance to their bank** (`payout.service.ts` → `assertCanPay`), and cannot accept money, request it or top up. §4.15.5 asked for this decision before enforcement was written; it was not recorded anywhere this workspace can read. Decide whether a bank withdrawal should stay open at Tier 0, and tell the affected users before the date. `beevia-mobile` `main` has the NIN screen (since #58) and no handling of `kyc_required` by name.
2. **The limit checks read and then act.** `assertCanPay` reads the day's usage and returns; nothing serialises one user's outflows, so requests sent together can each pass. The #120 commit says so and names it as a follow-up. The monthly limit is null unless someone set it by hand (migration 0052 does not seed it).
3. **Funding your own card spends the transfer limit, and moving the money back restores nothing.** `OutflowService` counts wallet-to-card fundings as outflow. A round trip can use up the day's limit without a naira leaving the user's control.
4. **`recipient_cannot_receive` tells the sender something about the recipient.** The code comment says the refusal "leaks nothing", but varying the amount shows how close the recipient is to their maximum balance (`assertRecipientCanReceive`). Small; worth knowing before a cap is raised or lowered per user.
5. **A stuck card transfer has no exit.** A debited transfer with no partner id is alerted once and left pending (`card-funding.service.ts`). It then blocks card termination (`card_transfer_pending`) and account deletion indefinitely, and no route settles one by hand. The sweep takes the 100 oldest pending rows each run, so enough stuck rows would starve newer ones.

**Account deletion (#123, #124)**

6. **Deleting an account no longer needs the PIN.** `DELETE /users/me` lost `StepUpGuard` (verified against the controller before and after). The second factor is now a code texted to the phone that usually holds the session, so an unlocked phone is enough to destroy an account. Ask for the step-up token as well as the code.
7. **The code can be guessed in parallel, and re-requested without limit.** `OtpService.verify` reads `attempts`, runs the comparison, then writes `attempts + 1`, so requests sent together see the same count. This is the same shape as the PIN lock in §4.19.1. Resends have a 60-second cooldown and no daily cap, and there is still no HTTP rate limiter (§4.1). Make the increment a conditional update and cap codes per day.
8. **`OTP_ECHO` returns the deletion code in the response** (`dev_otp`) and posts it to Slack. Wherever that flag is on, the SMS factor is void. Exclude the deletion purpose from the echo, in the same change as the startup check §1.2 asks for.
9. **Deletion is not atomic across its side effects.** The code is consumed, the cards are closed at Anchor and the statuses are purged before the database transaction. If a later card fails to close (`card_close_failed`) or the transaction fails, the user keeps an active account whose cards are already terminated.
10. **The kept record has no reader and no key id.** Nothing in either API decrypts `identity_ciphertext`, and the row stores no key version. Rotating or losing `ACCOUNT_RECORDS_KEY` would make five years of records unreadable without anyone noticing. Add a key id, and write down who may read a record and how that read is logged. Without the key set, deletion answers `503`; whether production has it is not visible.
11. **Deletion leaves personal data in the clear outside the encrypted record.** `account_deletions.details` (the user's free text) and `reason` are kept unencrypted and no job clears them. `user_vbas` (account name and number), `statement_requests.delivered_to`, and the phone and email verification rows are not touched by the deletion transaction. `verification_logs`, `kyc_checks` and `address_verifications` sit as they are for the five years. The BVN and NIN are inside the encrypted blob. A privacy review should see this list before the feature reaches users.
12. **A restricted account that asks to delete is told it is already deleted.** `requireActiveUser` answers `409 already_deleted` for any status other than `active`.
13. **Anyone can hold an account open.** A pending money request addressed to the user counts as `open_payment_exists`, so a third party can block a deletion by sending requests. Decide whether requests the user did not make should block.
14. **The deposit account outlives the user.** Nothing closes the account number at Anchor. A later transfer is credited to a closed wallet and relies on a Slack alert and a manual refund. Open disputes, support threads and status appeals do not block deletion either.

**Status moderation (#122, admin #35, schema #40)**

15. **Both two-person rules deadlock while one role holds `statuses`.** A request to suspend an account must be approved by a different admin (`403 same_reviewer`), and an appeal must be decided by someone other than the original reviewer (`403 original_reviewer`). With one Super Admin doing the work, a suspension request can never be approved, and it has no expiry and no withdrawal, so it blocks every other action on the case (`409 approval_pending`). Seed a Compliance role, and add a way to withdraw a request.
16. **The appeal rule excludes the approver, not the requester.** Closing through an approval records the approver as `reviewed_by`, so the admin who asked for the suspension can decide the appeal against it.
17. **A suspended account cannot read its notice or appeal.** An approved `suspend_account` writes a `status_removed` notice with a 14-day window and then suspends the account. `JwtAuthGuard` now refuses that account on every route, including `/statuses/notices` and the appeal, so the window runs out unread. `decideAppeal` with `overturn` lifts posting suspensions only and never reactivates an account. Read from both services; not run.
18. **Decisions are read-then-write.** `approve` suspends the account before a separate transaction, so a failure in between leaves a suspended account with a pending request. Two approvers, two appeal deciders or two reviewers acting together each pass the check. The support inbox's claim route already uses one conditional `UPDATE`; use the same here.
19. **`statuses:approve` suspends accounts without `users:edit`.** Worth stating in the role builder, since the two permissions will be given to different people.
20. **Unreviewed cases still keep readable evidence without limit** (§4.21.2, narrowed). The clock now starts at the decision and waits for appeals, which is right. `sweepEvidence` still touches only `closed` cases; an `open` or `in_review` case is alerted once when overdue and never closed. A new reporter on a closed case reopens it and clears `retention_starts_at`.
21. **§4.21.6 is resolved: reading evidence is now logged.** A case read and every media fetch write a row to an append-only audit table (triggers refuse update, delete and truncate). Gaps: a change to the retention setting is logged nowhere, a manual posting suspension created with a `caseId` writes no audit row, and because every case read adds a row a dashboard that polls would flood the log.
22. **The admin API still does not check `S3_*` at startup**, so a reviewer finds out at a `503` on the media route. The evidence file is still served with the content type the poster chose and no `nosniff` (§4.21.7). Open uploads are still uncapped (§4.21.8) and the daily limit still resets on delete (§4.21.9). Points 3, 4, 5, 10 and 11 of §4.21 were not re-read today.
23. **Closing a suspended user's sockets (#34) can silently do nothing.** The admin API reaches the consumer API's sockets through the shared Redis adapter, and `RedisIoAdapter` falls back to an in-memory adapter with one log line if Redis is unreachable at boot. The same fallback would drop `status.notice` and the Compliance alerts. Since #120 the HTTP side is covered regardless: the guard reads the account's status on every request.
24. **`admin:statuses` room membership is fixed at connect.** A role that loses `statuses:view` keeps receiving alerts until it reconnects.
25. **The two APIs are on different schema versions again** (`beevia-api` 0.0.60, `beevia-admin-api` 0.0.59; §4.16.4). Harmless today, because 0.0.60 adds only `account_deletions`, which the admin API does not read.

**The app, on an unmerged branch (`144a79d`)**

26. **The delete-account screens disagree with the server in three places.** Two of six reason values are not in the server's enum (`not_using`, `different_app` against `no_longer_using`, `using_another_app`); the client then retries without the survey, so the deletion goes through and the reason and free text are lost. The client shows a blocker only if it carries readable text, and the server sends codes and amounts, so the user sees a generic sentence with no amount, currency or card. And when the delete response is lost the client treats a following `401` as success, where the server would answer `403 account_deleted` (inferred from `jwt-auth.guard.ts`). The branch's mock uses a blocker shape and an error code the server does not have, so its tests pass regardless. The server merged at 19:04 UTC on 3 Dec and the commit is from 21:15 UTC.
27. **The deletion screen promises more than the server does.** Step 1 lists "Your chats and messages" under what gets deleted. The server's own comment says messages, attachments and call history are left alone; only the user's membership rows go. Fix the copy or the server, with whoever owns the privacy wording.
28. **A report hands Beevia the key, and the screen does not say so.** The only wording is "The status and recent details will be sent to Beevia for review." It does not say the report gives Beevia the means to read that status, or that a readable copy is kept (§4.21.5).
29. **A viewed video is written decrypted to the temp directory** (`status_<id>.mp4`), and nothing deletes it short of the account wipe. Delete it when the viewer closes or the status expires.
30. **Nothing in the app handles an account that was suspended or restricted.** No listener for `account.status`, no reference to any `account_*` code, and the interceptor acts only on `401`. A suspended user would stay on the signed-in screens with every call failing (inferred). The app has no notices list, no appeal and no `status.notice` handler either, so a poster whose status is removed cannot learn why or appeal from the app.
31. **`pro_video_editor` was added to `pubspec.yaml` with no change to `ios/Podfile.lock`.** Whether the branch builds on iOS as committed was not tested.

**Update 2026-12-11: the app's screens are on `main` (`beevia-mobile` #73), with points 26 to 31 mostly as written.** Checked on `7bd7047`:

- **Point 26 stands.** `account_deletion.dart` still sends `not_using` and `different_app`; the server's enum has `no_longer_using` and `using_another_app` (`beevia-db-schema` `account-deletions.ts`). Blockers without readable text are still dropped.
- **Points 27 and 28 stand.** Step 1 still lists "Your chats and messages", and the report screen still says only that the status "will be sent to Beevia for review".
- **Point 29 stands, narrowed.** A viewed video is still written decrypted to `status_<id>.mp4` (`status_provider.dart`) and nothing removes it when the viewer closes. The account wipe clears the temp directory.
- **Point 30 stands.** No `account.status` listener and no `account_*` code anywhere in `lib/`.
- **Point 31 was not tested.** `ios/Podfile.lock` still has no `pro_video_editor` entry; it may be resolved through Swift Package Manager. `main.yml` builds iOS on push, and its result is not visible from here.
- **Points 6 to 8 are no longer ahead of the client.** `DELETE /users/me` still asks for the code only, and the screens that call it are now on `main`.
- **§4.21's "before any client ships Status" list is now due.** The client is merged: name who reviews, close or sweep unreviewed cases, fix the evidence content type, cap open uploads.

### 4.23 Live captions: the server and the client branch were built to two different contracts (2026-12-22)

`beevia-api` #131 to #137, `beevia-admin-api` #39 and `beevia-db-schema` #45 and #46 merged on 22 Dec (`api-rfc.md` §5.33, `admin-api-rfc.md` §3.19). The phone side is `beevia-mobile`'s unmerged `feat-captions` (`f7e66f2`). Read from code on both sides; nothing was built or run.

1. **The client calls none of the new routes.** `feat-captions` has no reference to `/captions`, `/calls/{id}/captions`, `call.captions`, `/calls/{id}/switch` or `call.switched`; its only call route is `/calls/{id}/ringing`. So an admin turning the switch off, the test-user rollout, the saved defaults and the failure numbers have no effect on that client: it asks the other person for consent over the call itself.
2. **The two sides disagree on the message.** The branch publishes `{ type: 'caption', text, src, dst }` on the LiveKit topic `beevia.captions`, after **translating on the speaker's phone**. The server's draft (`beevia-api` `docs/live-captions.md` §3) specifies the topic `beevia.caption` and `{ v, call_id, speaker_id, stream_id, seq, language, text, age_ms }`, with the sentence **untranslated** and the receiver translating. Both phones must be built to one of them; the draft's own boxes ("Approved for iOS", "Approved for Android") are unticked.
3. **Finished sentences only, says the draft.** The branch's recogniser options ask for partial results and its own comment says captions update several times per sentence.
4. **The privacy question moved but did not close.** The server is built so that no caption text can reach it (the report route takes numbers only, and logs redact `text`, `caption`, `sentence`, `transcript`). The words still travel through the LiveKit server as data messages, and the branch still does not ask the phone's recogniser to work on-device (§4.22 carried point). The draft raises the same question for LiveKit's transcription streams.
5. **One person outside the test list switches captions off for the whole call.** `CaptionAccessService` allows a call only if every member is allowed; with `rollout = test_users` a test user calling a non-test user gets `available: false`. That is by design, and a tester will not see why.
6. **A second effect of the same merge.** `POST /conversations/{id}/calls` now closes an `active` call whose room the SFU no longer reports, and the LiveKit webhook route now reads `application/webhook+json`. The fix's own comment says every LiveKit webhook was refused before; what production did is not visible.

**What to do.** Settle one message format before more client code is written, and have the client read `GET /captions` first, so that the admin switch means something. Test navigation separately: `04c1702` on the same branch changes every screen's transition.

## 5. Maintainability

### 5.1 Zod schemas and Swagger DTO classes are duplicated by hand

Every DTO file defines the validation schema twice — once as Zod, once as a decorated class purely so `@ApiBody({ type: ... })` renders. `auth.dto.ts` says so directly:

> *"These classes exist only so `@ApiBody({ type: … })` can render an accurate request schema in Swagger. Keep them in sync with the schemas above."*

Nothing enforces that. The drift risk is not hypothetical: `verifyBvnOwnershipSchema` accepts `method: "phone"`, the route then rejects it at runtime with `method_unavailable`, and the only record of that is a prose note on the Swagger class (`"phone is not yet supported"`). Three places describe one rule, and only one of them is executable.

Options, roughly in order of effort:

- `nestjs-zod` — derives both the pipe and the Swagger schema from one Zod schema.
- `zod-to-openapi` — generates OpenAPI components from Zod, keeping the pipe as-is.
- Keep the duplication but add a test that asserts the class's declared keys match the schema's shape.

Any of the three removes an entire class of silent documentation drift.

### 5.2 ~~The E.164 regex is copy-pasted into three DTO files~~ — **resolved 2026-09-24**

`^\+[1-9]\d{6,14}$` appeared in `auth.dto.ts`, `invites.dto.ts` and `users.dto.ts`, with a fourth, looser variant in `payments.dto.ts` (see §3.6). The ask was to hoist a shared `phoneSchema` into `src/common/`.

**Done, and for a better reason than tidiness.** `feat/contact-sync-normalisation` (merged 24 Sep) replaced the regex with `libphonenumber-js` behind `src/common/phone.util.ts`. Verified at `origin/main`: the string `[1-9]\d{6,14}` now occurs in exactly one file, and that occurrence is the doc comment explaining why the regex was retired.

The retirement note is worth reading, because the regex was not merely duplicated — it was **wrong in a way that created duplicate accounts**. `^\+[1-9]\d{6,14}$` accepts `+23408089421407`: a Nigerian number pasted on in national form, trunk `0` and all. E.164 requires that `0` to be dropped, so the same person typing their number the two obvious ways produced two distinct strings, and a unique index stored both happily. Knowing which leading digits are a trunk prefix, and which countries keep theirs, is exactly the knowledge a phone library holds and a regex cannot.

**§3.6 is the remaining half** — `payments.dto.ts` was not migrated, so the money-moving routes are now the *only* phone inputs in the service that are not parsed.

### 5.3 The Postman collection is maintained by hand

Its description sets the policy — *"when a session ships a new endpoint, add that one request here in the same change"* — which is disciplined but relies entirely on memory, and §1.4 shows it has already drifted.

Now that `openapi.yaml` exists, two options:

- Generate the collection from the OpenAPI document in CI (`openapi-to-postman`), keeping hand-written examples in a separate overlay.
- Keep it hand-maintained, but add a CI check that every route registered by Nest appears in the collection. The route list is enumerable at runtime from the Nest router, so this is a short script.

The same check should compare against `openapi.yaml` so the three artifacts cannot silently diverge.

### 5.4 Generate `openapi.yaml` from the running app

`SwaggerModule.createDocument()` already builds a complete document at startup. A script that boots the app, writes the document to `beevia-api/docs/openapi.generated.yaml`, and fails CI if it differs from the committed `openapi.yaml` would keep the implemented surface honest automatically — no annotation, marker or decorator required, because that file now contains *only* implemented routes.

`openapi.proposed.yaml` stays hand-maintained, which is correct: it describes routes that do not exist, so nothing can generate it.

**Update 2026-09-03 — this is now the highest-value item in this document, and there is a second demonstration.** On 2026-09-02 five contract facts were found wrong in `openapi.admin.yaml`, four of them shipped on 6 August and unnoticed through nineteen daily audits. Today `POST /contacts/sync` and `GET /contacts` changed the shape of the `user` object they return — a new `path` field — with no route added, renamed or removed. The daily audit compares route inventories, so it reported both services clean on both days. Every one of these findings came from a person reading a diff.

The pattern is now well enough evidenced to state as a property rather than a run of incidents: **this pipeline reliably detects new routes and reliably misses changed contracts.** Response bodies, query parameters, enum values and status codes are all invisible to an inventory diff. Generating the document from the app and diffing it in CI is not a tidiness improvement — it is the only proposal here that closes the class, and it applies to `beevia-admin-api` (whose `main.ts` also already calls `SwaggerModule.createDocument`) exactly as much as to `beevia-api`.

Credit where it is due on the same commit: the Postman examples for both contacts responses were updated in the same change, which is §5.3's stated policy actually being followed.

**Update 2026-09-04 — the strongest evidence yet, and it cuts the other way too.** Today the audit *worked*: four new admin routes were added, the inventory diff caught all four, and the spec was corrected the same morning. That is the pipeline's good case, and it took minutes.

In the same twenty-four hours it missed two changes that matter more than any of the four:

- **`POST /webhooks/anchor` went from processing nothing to processing everything.** For sixty-seven days it acknowledged every real Anchor delivery with `200` and dropped it (`api-rfc.md` §5.6). No route changed, so no audit ever saw it — nineteen consecutive clean runs over an endpoint that was a silent no-op on the money path.
- **NGN payouts changed which account they draw on** (`api-rfc.md` §5.7). Same path, same request, same response; different money movement.

Neither is a documentation slip. The first is the single most consequential defect this pipeline has encountered, and an inventory diff was structurally incapable of noticing it — the route existed and returned `200` throughout, which is exactly what "healthy" looks like from the outside.

**That bounds what generating the document from the app would buy, and it is worth being honest about.** It would have caught the contacts response shape, the five wrong admin facts, and today's pagination divergence. It would **not** have caught the webhook no-op or the treasury change, because neither altered the document. Generation closes the contract-drift class; it does not close the behaviour-drift class, and this cycle produced one of each. The second class needs a different instrument — a provider-event fixture exercised end to end against a real delivery shape, and an alert on "webhook received, no handler matched" rather than a silent acknowledgement. That last one is five lines and would have flagged this on day one of sixty-seven.

Two cheap CI guards are worth adding alongside:

- **No overlap.** Fail if any `(path, method)` appears in both files, except the three deliberate entries under `MODIFICATIONS TO LIVE ENDPOINTS`. This catches the most likely mistake — copying an operation across instead of moving it.
- **Shared schemas agree.** The proposed file duplicates component definitions rather than `$ref`ing across files (so it opens in Swagger UI and any generator without bundling). Assert that same-named components are structurally identical in both, or they will drift.

  Two must be **excluded** from that assertion — `SendMoneyRequest` and `RequestMoneyRequest` differ *by design*, since the proposed file carries their widened target form. Keep the exclusion list in the check itself, next to the `MODIFICATIONS TO LIVE ENDPOINTS` allowlist, so both shrink together as those endpoints ship.

**Update 2026-10-14 — another contract miss, seventy days long.** `openapi.yaml`'s `NotificationPreferences` described five categories (`chat`, `calls`, `payments`, `security`, `system`). That was the server's 11 Jul shape. It was replaced on 4 Aug by fourteen different fields (`notifications.dto.ts`, `PreferencesView`), the day before the spec was written, and `PATCH` used the response schema for its camelCase body. It surfaced only because `beevia-api` #71 made `walletActivity` matter. Corrected by hand today (`api-rfc.md` §5.13). The `@ApiPropertyOptional` decorators on `UpdatePreferencesDto` already carry the right fields, so a generated document would have shown it on day one.

### 5.5 Test coverage is uneven in a predictable way

Unit specs sit next to almost every service, and integration specs exist for the ledger, payments, attachments, devices, chat DALs and account deletion. E2E specs cover messaging, chat groups, chat flow and the queue.

The gap is that **no controller has an HTTP-level test**. Guards, pipes, the response interceptor and the exception filter have unit specs, but nothing asserts the composed behaviour — that `POST /payments/send` without `X-Step-Up-Token` returns 401 with `error: "step_up_required"`, or that a validation failure produces the documented `details[]` shape. §1.1 is exactly the kind of defect a thin supertest pass over each route would have caught.

---

### 5.6 A shipped feature and a standing proposal claimed the same path — and the merge decided it

**Added 2026-09-09. Resolved 2026-09-10, by the branch merging rather than by anyone deciding.**

`openapi.admin.proposed.yaml` had reserved `/admin/reports/{reportId}` for Module 4's moderation-report detail since 5 August. The branch `feat/admin-reports` implemented `GET /admin/reports/{id}` as a *generated CSV report*. Same path, unrelated resources.

**The timing is the lesson.** This section was written on 2026-09-09 saying "whichever merges first silently takes the name", and recommending the decision be made *before* the merge. The branch merged as `434d5e6` at **23:02 UTC that same evening** — roughly seven hours later. The recommendation was correct, actionable, and had no chance of being acted on, because nobody reading it had until the next morning.

Nothing broke: no client consumed either path, so the resolution was a rename inside a proposal file (`admin-api-rfc.md` §5.4b). But the general shape is worth keeping. **A conflict noticed by a human review pass is noticed on that pass's cadence — daily, here — while a merge happens on the branch author's cadence, which can be hours.** A check that runs on push is not a nicer version of the review; it is the only one of the two that is fast enough.

The renamed proposal now also renames its schemas — `Report` → `ChatReport`, `ReportDetail` → `ChatReportDetail` — because the collision had already reproduced itself one level down, in the shared schema namespace, where the audit caught it as a cross-file divergence rather than as the naming problem it actually was. **A path collision between two meanings of a word will collide again in every namespace that word touches.**

This is not a mistake by either author — the proposal is a year-old design document and the branch is this week's work, and nobody read one against the other. It is a structural gap worth one cheap habit: **`/admin/reports` was never a good name for either of them.** "Report" means both "a complaint about a user" and "an exported dataset", and the admin API now needs both.

Two mitigations, in order of cost:

- **Grep the proposed specs for the path before naming a new controller.** Four files, one `grep -n "'/admin/<segment>"`. It costs seconds and it is the only check that catches this class of collision before the merge rather than after.
- **A CI check** that fails when a route in either service matches a path in the *proposed* spec for a different operation. The audit already extracts routes and parses all four specs, so it is a small addition to work already done — and unlike most lint rules it catches a design problem rather than a formatting one. **Run on push, not on the daily audit**, for the reason above: the daily pass found this one and was still a day too slow.

For this specific case the resolution is recorded in `admin-api-rfc.md` §5.4b: Module 4's workflow operations now sit at `/admin/chats/reports/{reportId}`, where the shipped queue already lives.

### 5.7 A commit labelled `otp fix` fixed nothing, and deleted four safety rationales (2026-09-16)

`5843ccf otp fix` in `beevia-api` touches `auth.service.ts` and `otp.service.ts` and changes **no behaviour whatsoever**. Diffed with `-w` and with comment lines filtered out, the entire remainder is line-wrapping: multi-line import braces, a wrapped `ForbiddenException` literal, a wrapped `verify()` signature. It is a Prettier pass wearing a bug-fix label.

What it did remove is four comment blocks, and all four documented *why* the code around them is safe:

- on `login()`, that the response is deliberately identical whether or not the account exists, **to avoid phone-number enumeration** — and separately, why the falsy check rather than `!== null` (the DAL is typed `Row | null` but returns `undefined` on a miss);
- on `verifyOtp()`, that `assertCanSignIn` is the *real* gate because a code may have been issued before the account was stopped, or through another purpose;
- on `sendOtp()`, that the Slack echo is gated on `OTP_ECHO` and **must never fire unconditionally, because that would post live OTP codes for real users into Slack in production** — which is §1.2 on this list, still open.

Two separate problems, both cheap to avoid:

- **The message is wrong.** A reader scanning `git log` for the OTP behaviour change that this cycle's board items describe will open this commit and find nothing, or worse, assume the OTP path was fixed. Formatting passes should say so and should not ride along with a domain noun.
- **Deleting a rationale is a real change even when the bytes around it are not.** Each of those comments answers a question that a future reader will otherwise re-derive or, more likely, guess — and one of them is the only in-code marker on the single most dangerous config flag in the service. If the project wants Prettier to own this file, run it as its own commit; the comments should survive it either way, since Prettier does not remove comments on its own.

### 5.8 A green pipeline shipped a release that could not boot (2026-09-18)

**The strongest single piece of evidence §5.4 has produced, and it arrived as a production incident rather than an argument.**

Sequence, from the commits and their messages:

| Time (UTC) | Event |
|---|---|
| 17 Sep 02:58 | `sentAt: z.coerce.date()` added to the reported-message DTO (`dc53f63`, §5.9 of `api-rfc.md`) |
| 18 Sep 03:55–04:34 | NestJS 12 upgrade + validation moved to Nest 12's Standard Schema support |
| 18 Sep 10:28 | PR #47 merged to `main`. **CI green.** |
| — | The deploy rolled back: the new release never bound `:3000`, the health check failed, the previous release was reactivated |
| 18 Sep 11:29 | PR #48 merged — `fix(openapi): render Zod dates instead of crashing the boot` |

`@nestjs/swagger` 12 derives request schemas from the Zod schema a route carries, asking Zod for JSON Schema with Zod's defaults — and those **throw** on any type JSON Schema cannot express. `z.coerce.date()` is one such type. `SwaggerModule.createDocument()` runs at boot, so **one optional field on one route took the process down before it could listen.**

Three things are worth extracting, in increasing order of importance.

**1. The failure mode was the bad one.** The app stayed up on old code and nothing looked down. A crash-loop announces itself; a rolled-back deploy behind a passing health check on the previous release looks like a quiet afternoon. The commit message says this plainly, which is to its credit.

**2. The fix chose the honest option.** Narrowing `z.coerce.date()` to an ISO string would also have made the document render — and would have quietly stopped accepting the epoch numbers and offset timestamps the route takes today, i.e. a wire-contract change smuggled in as a crash fix. Instead the conversion goes through a `zodOpenApiConverter` with `unrepresentable: 'any'` and a `date` override rendering `{ type: string, format: date-time }`. Validation is untouched. That is the right call and it is worth naming, because the wrong one was cheaper.

**3. CI was green because nothing ran `main.ts`.** This is the general finding. The e2e suites boot `AppModule` through `Test.createTestingModule` and never call `SwaggerModule.createDocument`, so a schema Swagger cannot render **throws nowhere in the pipeline and everywhere in production**. Every test passed, on code that could not start.

The same commit added `openapi-schema.spec.ts`, which builds the document the way `main.ts` does and asserts the date renders. **That closes the class, not just this instance**, and it is the single most valuable file added this cycle — any future schema the document cannot express now fails in CI instead of at a health check.

The remaining gap, and it is small: **the new spec builds the document but does not compare it to the committed `openapi.yaml`.** That is the other half of §5.4, and the boot check has now paid for the infrastructure it needs — the document is already constructed in a test. Diffing it against the committed file, and failing on a difference, is a few more lines in a file that already exists and would close the contract-drift class §5.4 has been arguing for since 3 September.

**A second, narrower lesson for the upgrade itself.** Nest 12 runs global guards for gateway handlers as well as HTTP routes, which Nest 11 did not. `JwtAuthGuard` read `switchToHttp().getRequest().headers.authorization` unconditionally, so every WebSocket message threw a `TypeError` before its handler ran and the chat e2e suites hung on events that were never coming. The fix stands the guard aside for non-HTTP contexts, which is correct rather than a relaxation: the socket is authenticated on its handshake by `WsPrincipalService`, and `handleConnection` calls `socket.disconnect(true)` when that fails — verified at `messaging.gateway.ts:156`. Per-message re-authentication was not happening on Nest 11 either, because the guard never ran there. Worth recording because "a guard now runs where it did not before" is exactly the kind of major-version change that is safer to find in a test than in an incident, and this one was found by a hanging suite rather than by reading the changelog.

### 5.19 Android has no release signing and its version has not moved (2026-12-11)

`beevia-mobile` `main` at `7bd7047`: `android/app/build.gradle:53` signs the release build with `signingConfigs.debug`, and `pubspec.yaml` is `1.0.1+2`, which Android takes as `versionName` and `versionCode`. iOS is at 1.1.7 build 16, set in `project.pbxproj`. `flutter-ci.yml` says the APK it uploads is built this way "until real release signing is set up". Google Play does not accept a debug-signed build, and the web delete-account page (§4.22, 9 Dec) was written for a Play listing. This is not new; it had not been recorded. A build signed and versioned outside this repository would not show here.

## 6. Product-facing gaps

These are specified in detail in [`api-rfc.md`](./api-rfc.md) §4–§5 and appear as operations in [`openapi.proposed.yaml`](./openapi.proposed.yaml). Listed here only so this document stands alone:

| Gap | Impact |
|---|---|
| **Cross-currency conversion does not exist.** `PaymentService` calls a private `activeNgn()` helper at `payment.service.ts:62` and `:155` and uses NGN unconditionally. No rate, quote, or conversion anywhere. | The PRD's headline differentiator ("Multi-Currency by Design") is unimplemented. `exchange_rate` is already a routable provider capability with no consumer. |
| **Virtual cards do not exist.** No module, controller, table or capability. | An MVP feature with a user story, a flow, a feature spec and a roadmap phase has no code. |
| **Payments have no read path.** No `GET /payments`, no `GET /payments/{id}`. | The 24-hour escrow countdown the PRD requires cannot be rendered after an app restart. `payment_card` messages carry a `ref_id` that cannot be resolved. |
| **No preview before confirmation.** | "Blocked with clear message before confirmation" is impossible; the user is prompted for their PIN before the app can know the send will fail. |
| **Only the local KYC tier exists**, and `kyc_level` is an opaque integer with no status endpoint. | The client cannot explain why a currency is locked, and discovers gates only as errors from `POST /wallets`. |
| **No consent record**, despite §10.4 listing Consent Management as MVP and Phase 4 requiring consent logging and audit trails. | A stated MVP feature and a pre-launch compliance requirement are both unmet. |
| **No dispute or support surface.** | §7.4 tracks dispute resolution time and partner escalations as KPIs; neither is instrumentable. |
| **No deletion status.** `DELETE /users/me` acknowledges synchronously while partner deletion is asynchronous. | Flow 8 explicitly requires "deletion in progress", "not a silent failure". **Corrected 2026-09-02:** this row used to add that "the `user_status` enum already has a `deleting` value that nothing reads" — migration `0027` (2026-08-06) renamed it to `deactivated` for the admin deactivate path, so there is now no in-flight state at all and the work is larger than this row implied. |
| **`account_resolution` has no endpoint.** | The payee's account name is returned only *after* the debit, so a user cannot confirm who they are paying. |
| **Message deletion is modelled but unreachable.** `message_delete_scope` and `deleted_for` exist; no route sets them. | Flow 1 lists deletion as an expected thread action. |
| **Translation is stateless only.** | §8.1 requires per-conversation *and* global opt-in; the preference cannot survive a reinstall. |

---

## 7. Supply chain and repository integrity

Added 2026-09-07, after `origin/main` of `beevia-api`, `beevia-admin-api` and `beevia-db-schema` was force-pushed with a malware loader appended to `eslint.config.mjs`. Full incident detail is in `project-status/project-status-2026-09-07.md` §0; this section is the durable engineering lesson, not the incident log.

### 7.1 `main` was force-pushable

The single control whose absence turned a stolen token into a rewrite of three repositories' history. **Enable branch protection on all five repos with force-push disabled and deletion disabled**, require a pull request to `main`, and enable signed commits if the org plan allows it. This is a settings change, not an engineering task, and it is the highest value-per-minute item in this document.

The rewrite was also detectable in seconds and nobody was watching: `git reflog show origin/main` printed `forced-update` on all three. A CI job or a scheduled script that alerts when the default branch's history is not a fast-forward of its previous state is a few lines and would have raised this at the moment it happened.

### 7.2 Config files are executable code, and nothing treats them that way

The payload lived in `eslint.config.mjs`. That is a JavaScript module, executed by any lint invocation — `npm run lint`, a pre-commit hook, an editor integration, a CI job. Two properties made it a good hiding place, and both generalise beyond this incident:

- **The file exempts itself from linting.** Its first line is `globalIgnores(['eslint.config.mjs'])`, so no lint run will ever inspect it.
- **The payload was appended to the last line**, after a long run of tab characters. In a diff view the line reads as unchanged; in an editor it is off-screen.

The same is true of `jest.config.js`, `next.config.js`, `vite.config.*`, `postcss.config.js`, `tailwind.config.js` and every `package.json` lifecycle script. **Review them with the same care as application code**, and consider a CI check that fails on any config file exceeding a sane line length or byte size — a 9 KB ESLint config is not a thing that happens by accident.

### 7.3 Lockfiles and install scripts

`npm ci` runs arbitrary `postinstall` scripts from every transitive dependency. Given a compromise of this shape, the cheap hardening is `npm config set ignore-scripts true` in CI with an explicit allowlist for the packages that genuinely need to build, plus `npm audit signatures` to verify registry provenance. Neither would have stopped this particular payload, but both narrow the next one.

### 7.4 The spec pipeline cannot see this class of problem — and one guardrail could

For the second consecutive cycle the most serious finding touched no route, no DTO, no schema and no spec. §5.4's recommendation — generate both services' OpenAPI documents and diff them in CI — closes *contract* drift. It does not close behaviour drift (the Anchor webhook no-op, 3 Sep) and it does not close *supply chain* drift. Three distinct classes, one instrument.

What actually caught this was `sync_repos.py` refusing a non-fast-forward merge. That rule exists so the refresh pipeline never creates a merge commit in a repository it is only meant to read; it caught a malware push as a side effect, because **"the remote's history changed shape" and "the remote is hostile" produce the same signal**. The generalisable version: *prefer tooling that fails closed on an unexpected repository state rather than reconciling it automatically.* A `git pull` with default settings would have merged the payload into this workspace without comment.

### 7.5 Rotate on the assumption of workstation compromise, not remote compromise

The payload reached `origin/main` in a commit that also contained genuine, well-written application work (`09fda4f`, the admin dashboard endpoint). That means it was authored on a machine whose working copy already held the malicious file — so the remote is a symptom. **Cleaning the remote without cleaning the workstation does not hold**, because the next legitimate commit re-introduces the file. Credential rotation should assume everything that machine could read: GitHub and npm tokens, both services' `.env` files, and the Anchor, Paystack, Entrust and database credentials in them.

### 7.6 Cleaning `main` is not cleaning the repository

**Added 2026-09-08, after the remediation. Closed 2026-09-09.** `main` was rebuilt on all three repositories and is now verifiably clean. On 2026-09-08 `beevia-admin-api` still had **eight other remote branches carrying the payload**, byte-identical.

**As of 2026-09-09 they are gone.** Seven were deleted and `feat/admin-chats` — the only one with unique content — was merged onto the clean history rather than discarded, which is exactly the disposition §7.6 recommended and the one that preserved an entire module (`admin-api-rfc.md` §3.13). A full-history sweep of **every remote ref in all five repositories** now finds only the two known-good `eslint.config.mjs` blobs (`09fc5b23`, 1485 B, and its `4e9f8271` predecessor, 899 B) in the Node services; the 9167-byte payload is reachable from nothing. The one new branch, `feat/admin-reports`, is clean.

The remediation is therefore complete **on the remote**. Two things this workspace still cannot see, and which are the reason this section stays open rather than being deleted: whether the workstation that authored the poisoned commit has been cleaned (§7.5), and whether branch protection is now enabled (§7.1). Both are invisible from a git clone.

The lesson below is kept in full, because it is the part that generalises.

That is the durable lesson, and it is not specific to this incident. A force-push cleanup naturally targets the branch everyone looks at, and every long-lived feature branch that was cut from, or rebased onto, the poisoned tip keeps its own copy. Three consequences follow:

- **The payload is still one `git checkout` away.** Anyone resuming work on a feature branch, and any CI job triggered by a push or PR from one, loads the malicious config and executes it. The exposure did not end with the `main` rebuild.
- **A merge re-infects `main`.** These are open feature branches. Merging one without rebasing onto the clean history reintroduces the file into the branch the cleanup just fixed.
- **A repo-wide sweep is the only check that answers the question.** "Is `main` clean" and "is the repository clean" are different queries. The second is one command:

  ```bash
  git for-each-ref --format='%(refname:short)' refs/remotes/origin/ |
    while read b; do
      s=$(git rev-parse "$b:eslint.config.mjs" 2>/dev/null) || continue
      echo "$b $(git cat-file -s $s)"
    done
  ```

  Run it against every ref, not just the default branch, and compare blob hashes rather than eyeballing diffs — the payload is appended after a run of tabs and is invisible in a diff view (§7.2).

The generalisable rule: **after any history-rewrite remediation, enumerate every ref and every reachable object, and verify by content hash.** Then delete the branches that cannot be salvaged rather than leaving them for someone to find later, because a stale infected branch is indistinguishable from an active one in the GitHub branch list.

### 7.7 `beevia-admin` has no CI at all — not a missing control, a missing directory (2026-09-16)

Previous editions recorded this as "`beevia-admin` and `beevia-mobile` are missing the two org security workflows". Checked properly at `origin/main` today, the two repos are not in the same situation:

| Repo | `.github/workflows` | `dependabot.yml` |
|---|---|---|
| `beevia-api` | `pr` · `release` · `secrets-scan` · `semgrep` · `supply-chain-guard` · `test` | ✅ |
| `beevia-admin-api` | `ci` · `deploy` · `postman-sync` · `secrets-scan` · `semgrep` · `supply-chain-guard` · `sync` | ❌ |
| `beevia-db-schema` | `ci` · `release` · `secrets-scan` · `semgrep` · `supply-chain-guard` · `sync` | ❌ |
| `beevia-mobile` | `flutter-ci` · `main` · `pr` — `secrets-scan`, `supply-chain-guard` **and** `semgrep` absent | ✅ |
| **`beevia-admin`** | **no `.github` directory exists** | ❌ |

**Updated 2026-09-18.** `semgrep.yml` landed in the three backend repos on 18 Sep 03:05 UTC (`BVA-I270`), running `semgrep ci` on `pull_request`, `push` to `main`/`master` and a daily cron. That is a real improvement and it went in cleanly.

Two qualifications a reader needs, and neither is a criticism of the work:

- **It is advisory, not blocking.** A workflow that runs on a pull request cannot prevent a merge unless it is a *required* status check, and that is a branch-protection setting (§7.1). Until that is configured, Semgrep reports findings that nobody is obliged to act on.
- **The remaining coverage gap is not a scope oversight — it is a permissions wall.** The item's own comment records it: *"this is done on all backend repos but I cannot add it organisation wide yet as I do not have admin access to the organisation."* Branch protection, GitHub secret scanning, push protection and org-wide Dependabot alerts are all org-level settings. **Three of the four remaining security items are gated on a GitHub org-admin grant, not on engineering time**, which is why `BVA-I269` is BLOCKED and `BVA-I272`/`BVA-I273` have not started. Granting that access — or having whoever holds it spend twenty minutes in the org settings — unblocks more security posture than any amount of further workflow authoring.

So `beevia-mobile` is one `cp` away from parity: it already has a working CI surface and is missing two specific workflows. **`beevia-admin` has never had CI of any kind** — nothing lints it, nothing builds it, nothing tests it, nothing scans it, and no status check can be required on a pull request because there is no check to require. It is also the repo whose sole contributor has no board presence, so neither the board nor CI observes the work.

That matters more than the security workflows on their own: branch protection (§7.1) is the control that failed in the September incident, and on this repo there is nothing for branch protection to gate.

Order: add a build/lint workflow to `beevia-admin` first (it is the prerequisite for everything else), then copy `secrets-scan.yml`, `supply-chain-guard.yml` **and now `semgrep.yml`** into both `beevia-admin` and `beevia-mobile`. All are reusable-workflow callers or short YAML files, and none of them needs org access — which makes them the part of the security push that is *not* blocked and is therefore the part worth doing next.

**Updated 2026-09-24 — the three backend workflows became one, in two of the three repos.** `beevia-api` and `beevia-admin-api` replaced `secrets-scan.yml`, `semgrep.yml` and `supply-chain-guard.yml` with a single `code-scan.yml` that calls `Drumbell-Technologies/.github/.github/workflows/code-scan.yml@main` with `secrets: inherit`. The workflow inventory now reads:

| Repo | `.github/workflows` | `dependabot.yml` |
|---|---|---|
| `beevia-api` | `code-scan` · `pr` · `release` · `test` | ✅ |
| `beevia-admin-api` | `ci` · `code-scan` · `deploy` · `postman-sync` · `sync` | ❌ |
| `beevia-db-schema` | `ci` · `release` · `secrets-scan` · `semgrep` · `supply-chain-guard` · `sync` | ❌ |
| `beevia-mobile` | `flutter-ci` · `main` · `pr` | ✅ |
| **`beevia-admin`** | **still no `.github` directory** | ❌ |

Two things follow. **The consolidation is a genuine improvement to the part it covers:** detection now lives in the org `.github` repo, so a rule change reaches every caller on its next run instead of needing a copy edited in each repo, and the secrets scan went from weekly to daily. **But it makes the gap harder to see, not smaller.** `beevia-db-schema` is now the odd repo out with three ageing standalone copies, and the recommendation below is now cheaper than when it was written — copying one four-line `code-scan.yml` caller into `beevia-mobile` and `beevia-admin` replaces copying three files each. Nothing about the org-permissions wall changed, and neither front-end repo gained a workflow today.

`beevia-mobile` also still carries **nine unmerged Dependabot branches**, the oldest from 11 August (38 days). `BVA-I271` ("check and fix any vulnerabilities already found") was moved to REVIEW/QA on 18 Sep against the three backend repos; the nine open dependency bumps in the repo with the largest attack surface and the least CI are untouched by it. Merging or closing those nine is the cheapest unblocked security work available, and it requires no permissions anybody lacks.

**Updated 2026-09-29 — the scans now run on pull requests only, and nothing yet guarantees every change is a pull request.** `beevia-api` #59 (merged 28 Sep 16:39 UTC, `e8377de` "ci: scan on pull requests only, no cron") removed both the `push` trigger and the daily `cron` from `code-scan.yml`; it now runs on `pull_request` and `workflow_dispatch` only. The same change is written, unmerged, for the other two backends: `beevia-admin-api` `origin/ci/node-26-only` (`66737d7`) and `beevia-db-schema` `origin/ci/pr-only-no-cron` (drops the schedule from its three standalone scan workflows as well). The commit's reasoning is sound as far as it goes — on a merge the push run re-scanned the tree the pull request had just passed — and it is cheaper. Two things it gives up:

- **A direct push to `main` is now never scanned.** That is only safe if `main` requires a pull request, which is §7.1's branch protection — still unverified from here, and shown on 28 Sep *not* to prevent force-pushing `beevia-db-schema`'s `main`. The removed comment recorded the purpose plainly: *"so a payload or a credential committed to a quiet branch surfaces within a day"*. The September payload arrived by exactly that route.
- **A quiet repository is never re-evaluated.** Semgrep rules and supply-chain advisories change while the code does not; a scheduled run is what surfaces a newly disclosed problem in an unchanged lockfile.

The cheap middle ground: keep a **weekly** schedule on the default branch, and restore the `push` trigger on `main` until branch protection requiring a pull request is confirmed. Neither needs org access.

**Updated 2026-09-30 — in `beevia-db-schema` the same assumption now gates a production migration, not just a scan.** `beevia-db-schema` #19 (`de06516`, merged 30 Sep 02:14 UTC) moved `ci.yml` and the three scan workflows to `pull_request` only, as `beevia-api` #59 did. Because Release used to wait on CI (`workflow_run` + `conclusion == 'success'`), it also rewired **Release to trigger on every `push` to `main` directly**, and removed both the success gate and CI's `paths-ignore` list. `sync.yml` ("Migrate the production database", `environment: production`) still runs after every successful Release. The chain is now: **any push to `main` → publish to GitHub Packages → migrate production, with no test, lint or scan in between.** The new comment in `release.yml` states the premise: *"CI is a required check, so anything on main has already passed it."*

That premise is §7.1, and it is unverified. On 28 Sep a forced update to this repository's `main` was observed from here, so a change *can* reach `main` without a pull request. Before #19 such a push still ran CI, and Release waited for it to pass. After #19 it goes straight to production. It is visible already in a benign form: #19 touched only `.github/**`, which the old `paths-ignore` would have kept out of a release, and it produced `be14bc3 chore(release): v0.0.38` 41 seconds after merging. (That bump also closes the version mismatch noted on 28 Sep. `main`'s `package.json` now matches the registry. Tag `v0.0.38` still points at `e285f10`, which is on no branch, and its tree differs from `main`'s only under `.github/`.)

Two options, neither of which needs org access: **(a)** have Release run CI's `verify` job itself before publishing (a `needs:` on a reusable job, not a second `workflow_run`), so a direct push is tested before it can migrate anything; or **(b)** keep the new trigger but confirm, in the GitHub UI, that `main` on `beevia-db-schema` requires a pull request with the CI check required and force-push disabled, and record that confirmation somewhere a reader can find it. (a) is the one that does not depend on a setting nobody here can see.

**The same rewiring is waiting for `beevia-admin-api`.** Its pending branch `origin/ci/node-26-only` (`66737d7`, "check on pull requests only, and trigger the deploy chain from push") makes `sync.yml` ("Sync source") fire on any push to `main`, and Deploy still follows it. It rests on the same sentence: *"CI is a required status check, so a commit cannot reach main without it having passed."* Apply (a) there before it merges.

**Updated 2026-10-02: all three backend repositories now reach production on a push to `main` with no test gate, and one of them has been that way since 24 Sep without this document saying so.**

- **`beevia-admin-api`:** the branch above merged unchanged as #20 (`535da3d`, 1 Oct 15:56 UTC). `sync.yml` now fires on `push` to `main`, the `conclusion == 'success'` guard is gone, and Deploy follows Sync. CI runs on pull requests only, on Node 26 only. The scheduled and `push` code scans are gone too.
- **`beevia-api` (correction):** `bf2b27a` ("ci: deploy without waiting on the test job", 24 Sep 21:49 UTC) removed `needs: test` from the `sync` job in `release.yml`. Since then `test` runs alongside sync and deploy, but nothing waits for it. The commit's own reason was *"Hosted runners cannot start jobs … Restore `needs: test` on sync once hosted runners are back."* The 30 Sep and 1 Oct updates above described `beevia-db-schema` as the ungated path and `beevia-admin-api` as pending, and implied `beevia-api` was gated. It was not.
- **What changed on 1 Oct:** `beevia-api` #62 and `beevia-db-schema` #20 moved every remaining job, including the production `sync`/`deploy`/migrate jobs, from self-hosted runners to `ubuntu-latest`. Per their commit messages, the reason is that the self-hosted box's workspace became unwritable, and no self-hosted runner remains in the organisation. That removes the stated reason for `bf2b27a`. The deploy now runs on a hosted runner. If hosted runners can start the deploy, they can start the test job it should wait for, and if they cannot, nothing deploys either way. So restoring `needs: test` costs nothing. It was not restored in #62.
- **The same commit messages record the production host's network posture:** *"the server restricts nothing by source — ufw inactive, iptables INPUT policy ACCEPT with no rules, no AllowUsers or Match in sshd_config."* That was checked to justify the move, and it is accurate as a reason the move works. It also means SSH on the production host accepts connections from anywhere. Moving deploys to GitHub's address ranges makes an IP allowlist harder, but not impossible (GitHub publishes them at `api.github.com/meta`). At minimum, confirm `PasswordAuthentication no` and add rate limiting (`fail2ban` or `ufw limit`). This document cannot see `sshd_config`. The quote above is the only evidence.

The fix is the same as before, now in three places. In `beevia-api`, put back `needs: test` and the success condition on `sync`. In `beevia-db-schema` and `beevia-admin-api`, have the release/sync chain run the verify job itself before it touches production (option (a) above).

**Updated 2026-10-08: the first dependency refresh through the ungated pipelines.** On 8 Oct, `package-update` PRs merged in all three backend repos: `beevia-admin-api` #21 (07:53 UTC, 3 min after its commit), `beevia-db-schema` #21 (07:58 UTC, 5 min) and `beevia-api` #63 (12:31 UTC). Each one only changes `package.json` and `pnpm-lock.yaml`. There are two major bumps, `dotenv` 17→18 (api, db-schema) and `unplugin-swc` 1→2 (all three), and `beevia-admin-api` moves from `beevia-db-schema` 0.0.36 to 0.0.39. Three observations:

- **`beevia-api` broke on the branch, and the break was caught before merge.** `5343364` explains that the bump installed two `socket.io` copies and `tsc` failed (TS2416/TS2345/TS2741). It pins `socket.io` to exactly `4.8.3` to match `@nestjs/platform-socket.io`. This is the PR-time check doing its job. It also shows what a direct push to `main` would have deployed.
- **`beevia-db-schema`'s Release did not complete.** Release bumps and tags a patch version on every push, and on 1 Oct the bump commit followed the merge within a minute. Six hours after #21 there is no `v0.0.40` tag and no bump commit on `main`. Sync only runs after a *successful* Release, so production was probably not migrated. Whether Release failed at build or at publish, and whether a package was published, cannot be seen from here.
- **Nothing gates deploys yet.** `beevia-api`'s `sync` still has no `needs: test`.

**`beevia-mobile` now has `code-scan.yml`** (`64637f1`, via PR #44), the same org reusable-workflow caller as `beevia-api` and `beevia-admin-api`. That closes the mobile half of 3b in §8. `beevia-admin` still has no `.github` directory.

**Updated 2026-10-09: a test failed on `main` and the deploy went ahead anyway, as the workflow is written to.** `beevia-api` `d9bb38b` (#67, 9 Oct) fixes an integration test in the new activity feed that, in its own words, *"passed on the PR and failed on main"*: a millisecond/microsecond race between a fixture's `joined_at` and a message's `sentAt`. In `release.yml`, `test` runs beside `sync` → `deploy`, not before them, so the failure on the `main` run could not stop the feed reaching production. It did reach production: #69's message reports `GET /activity` returning `500` there within a day. The 500 had a separate cause (a malformed `X-Device-Id`, now a `400`). The test failure was a fixture race, not a product bug, so nothing broken shipped because of it. But this is the first observed case where the gate mattered: a red test on `main` and a production deploy of the same commit. Restoring `needs: test` would have held the deploy until the flake was fixed, about 19 hours later (#66 merged 8 Oct 15:57 UTC, #67 on 9 Oct 10:48 UTC).

**`beevia-db-schema` v0.0.40 was released on 9 Oct 10:46 UTC**, about 27 hours after #21 merged. `release.yml` is unchanged and has a `workflow_dispatch` trigger, so this was most likely a manual re-run of a failed or stuck job. Why the first run did not complete is still not visible. Sync follows a successful Release, so the production migration step probably ran on 9 Oct, with nothing to migrate in a dependency-only change.

**Updated 2026-12-10: `beevia-admin` now has CI, and it is a deploy with no test beside it.** `d8c1aa6` (10 Dec 12:05 UTC, merged as #1, `c189638`, 12:30 UTC) adds `.github/workflows/vercel-deploy.yml`, the only file under `.github`. It runs on every push to `main` and on manual dispatch, and calls the organisation's reusable `Drumbell-Technologies/.github/.github/workflows/vercel-deploy.yml@main`, passing `VERCEL_TOKEN`, `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` by name (not `secrets: inherit`) with `permissions: contents: read`. The commit message says "to Vercel production". So the dashboard joins the three backends: a push to `main` reaches production, and the caller has no `test`, `lint` or `build` job of its own. The earlier "no `.github` directory" statements above are no longer true. **Not visible from here:** the reusable workflow itself (the GitHub API returns 404 for it from this workspace, so it may be private to the organisation), so whether it builds or tests before deploying is unknown; and the repository's branch protections. The reusable workflow is referenced at `@main`, a moving ref, so the organisation's `.github` repository can change what this deploy does without a commit in `beevia-admin`. Read from the code; nothing was run.

### 5.9 The backend's own Postman pass found a spec error §5.4 could not, and a "package update" deleted the integration docs (2026-09-22)

Two findings from the 18–21 September commits, both of the "label says one thing, content does another" kind.

**1. `GET /admin/users` has never matched its spec.** `e128cc6` (21 Sep, Postman docs only) probed every admin list route on a running service and reported **four** pagination envelopes, not the one its first pass assumed. Checked against `origin/main`: `users.service.ts:94` calls `buildResponse({ items, page, limit, total, totalPages }, 'Users')` with no `meta` argument, so the wire shape is `data.items` + `data.total_pages` with no `meta` at all. `openapi.admin.yaml` had described it as `data: AdminUserSummary[]` + `meta: PaginationMeta` since 4 August. The dashboard was never misled, because `beevia-admin` reads `data.data.items` and `data.data.total_pages` — it was written against the running service, not against the spec. **Corrected in `openapi.admin.yaml` on 2026-09-22.** This is the fifth contract-level drift the route-level audit could not see (§5.4), and the first one found by the backend team rather than by this pipeline. It is the same argument again: a document generated from the app, and diffed in CI (§5.8's `openapi-schema.spec.ts` is most of the way there), would have caught it on 4 August.

**2. `081441c chore: package update` (`beevia-api`, 18 Sep) deleted `docs/` in full.** Five files, 1,719 lines: `mobile-integration-handoff.md`, `chat-websocket-integration.md`, `encryption-model.md`, `calls-integration.md` and `tier-upgrade-integration.md`. The commit message says nothing about it, the diff also rewrites `package.json` and the lockfile, and nothing at `origin/main` replaces them — `README.md` and `deploy/README.md` are the only Markdown left. This is §5.7's pattern at a larger scale: the deletion may well be intended (the Postman collection is now the richer reference for the admin service), but `encryption-model.md` and `mobile-integration-handoff.md` were the consumer API's only written account of the E2EE contract and of what the Flutter client has to send — exactly what `BVA-I254` (the client half of the report flow) needs. Either restore them, move them somewhere named, or say in a commit that they were retired and why. They are recoverable with `git show 081441c^:docs/<file>`.

**Update 2026-10-09: two docs restored, five still gone.** `beevia-api` #68 (`e2dae1c`) brings back `docs/money-in-chat.md` and `docs/mobile-chat-integration.md`. Both had been written on feature branches after their PRs merged, so neither ever reached `main`. The commit re-checked their error codes and routes against `src/`, and it added a push-notification section (every payment event, its recipient and its preference switch, plus the new reminder schedule). Its message also flags the five files `081441c` deleted, and leaves them unrestored on purpose because they are three weeks stale and unverified. That is the right call, and now it is written down. `encryption-model.md` remains the gap that matters most to the client.

### 5.10 The client checks its contract against a vendored copy of the spec that is 27 operations stale (2026-09-25)

`beevia-mobile` carries its own copy of the consumer spec at `api-docs/openapi.yaml`, and `test/mock/spec_contract_test.dart` checks the mock server against **that file**, not against the spec this workspace maintains. The copy was last touched on 21 September (`eeaa2dc`).

Diffed against `openapi.yaml` at `origin/main` today, the vendored copy is missing **27 of 137 operations**, including every one of the thirteen `/cards/*` routes, all three `/topups` routes, `/wallets/banks`, `/wallets/resolve-account`, both `/wallets/transfers` reads, `GET /translate/languages` and the three per-conversation translation-preference routes. Its `LedgerEntry` also predates the transaction-naming work, so it has neither `name` nor `counterparty_name`.

Two consequences, and the second is the expensive one:

1. **The contract test passes while the client is coded against a seven-day-old API.** It is not a weak test — it has a `nowDeclared` guard that fails when an allowlisted drift entry reappears in the spec — but every check it makes is relative to a file that no longer describes the service.

2. **It produced a wrong claim in a merged PR.** `Deps updates 2026-09-22` (#36, merged 24 Sep) added `/wallets/banks`, `/wallets/resolve-account` and `/cards` to a `knownSpecDrift` allowlist on the stated grounds that they "aren't yet declared in openapi.yaml". All three **are** declared, and have been for weeks — they are absent only from the vendored copy. So three endpoints that the canonical spec describes are now on a list that suppresses drift warnings about them.

This is the same class as §5.4, one layer out: §5.4 asks the server to prove its spec matches its code, and this asks the client to read the spec the server publishes. The cheap fix is to stop vendoring — fetch `openapi.yaml` from the API repo in CI, or make `api-docs/openapi.yaml` a checked sync with a job that fails when it falls behind. The expensive version of not fixing it is a client written against endpoints and fields that the server has already moved past, which is precisely what `BVA-I262` is: the mobile half of a bug whose server half shipped on 24 September, against a vendored contract that does not contain the two fields the fix added.

**Update 2026-09-28 — the vendored copy has now been edited in the other direction.** The unmerged `beevia-mobile` branch `update-fixes` still does not sync the 27 missing operations, but it *adds* something to `api-docs/openapi.yaml` that the server does not implement: a `{ method: biometric }` body on `POST /auth/step-up` (§5.11). The mock server was taught the same body. So the vendored spec is no longer only stale; it now declares server behaviour that does not exist, and the contract test certifies the client against it.

### 5.11 The client asks for a biometric step-up the server does not offer — and should not offer in that shape (2026-09-28)

`beevia-mobile` `origin/update-fixes` (unmerged; last commit 27 Sep) adds `WalletService.requestBiometricStepUpToken()`, which posts `{ "method": "biometric" }` to `POST /auth/step-up` after a local `local_auth` prompt succeeds. It is offered next to the PIN on five confirmation sheets — both chat money flows, bank transfer, virtual-card request and a wallet sheet — i.e. on every money-moving action the client has. Its doc comment says "the server accepts this only for a biometric-enabled, registered device".

**The server accepts nothing of the kind.** `stepUpSchema` on `origin/main` is `z.object({ pin })`; there is no `method` field and no biometric path anywhere in `src/`. On the real API this request fails validation, so the biometric button will fail every time it is pressed outside mock mode. The client's mock server (`lib/mock/http/routes/auth_routes.dart`) *does* accept it, and the branch edits the vendored spec to match (§5.10), so no test in the client repo will notice.

**The more important point is that it should not simply be added as written.** The PRD asks for "biometric or PIN confirmation on every financial action" (§11 Phase 3), so the requirement is real. But a request that says "the user passed a biometric prompt" is a claim the server cannot check: anyone holding an access token can send the same body. Minting a step-up token for it would reduce ADR-0003's PIN gate to "has a session", which is precisely the guarantee step-up exists to exceed. The standard shape is a **device-bound key**: at enrolment the device generates a keypair inside the secure enclave/keystore, gated by biometrics, and registers the public key; at step-up the server issues a nonce and the device returns a signature that the enclave only produces after a successful biometric prompt. The server verifies the signature against the registered key. That needs a small design decision and two endpoints, and it is worth making before the client ships a button that implies it already exists.

Until then: either hide the biometric option outside mock mode, or keep the PIN as the only factor the client offers for step-up.

**Update 2026-10-01: it is on `main` now.** `update-fixes` merged as `beevia-mobile` PR #42 (`d51e3d1`, 30 Sep 15:45 UTC). `requestBiometricStepUpToken()` is at `wallet_service.dart:78` on `main`, and the server's `stepUpSchema` is still `z.object({ pin })` (`auth.dto.ts:77`). Every biometric press on a money sheet will fail against the real API, including the new escrowed chat send. The PIN path works. Hiding the biometric option outside mock mode is still the one-line interim fix.

**Update 2026-12-11: gated, not fixed.** `beevia-mobile` #73 (`7bd7047`) shows "Use Biometrics" only when the account's `biometrics_enabled` is true (`showBiometricsOption`, `user_provider.dart`). The server's `stepUpSchema` on `origin/main` is still `z.object({ pin })`, so for anyone who switched biometrics on at PIN creation the button still fails against the real API. The PIN path works. Read from both sides; not run.

### 5.12 A merge to `beevia-mobile` `main` committed unresolved conflict markers, and `pubspec.yaml` no longer parses (2026-10-01)

`update-fixes` was brought up to date with `main` by `21e042e` ("resolved some conflicts", 30 Sep 15:43 UTC) and merged as PR #42 77 seconds later. That commit left raw `<<<<<<< HEAD` / `=======` / `>>>>>>>` blocks in three files that are now on `main`:

| File | Conflict blocks | Effect |
|---|---:|---|
| `pubspec.yaml` | 1 (lines 41–66) | Not valid YAML. `flutter pub get` fails, so nothing builds or tests on any platform |
| `pubspec.lock` | 5 | Not valid YAML |
| `ios/Runner.xcodeproj/project.pbxproj` | 11 | Xcode cannot open the project |

The `pubspec.yaml` hunk is a real choice, not noise. `HEAD` (the branch) holds the old dependency floors plus `local_auth`, which the biometric step-up needs. The other side is the 24 Sep dependency upgrade (#36: `permission_handler` 13, `flutter_secure_storage` 11, `file_picker` 13, `google_mlkit_*` 0.15, `flutter_contacts` ^2.3.1), which lacks `local_auth`. Picking either side wholesale loses something: the upgrade, or a dependency the merged code imports.

The repository's own CI runs `flutter pub get` first (`.github/workflows/flutter-ci.yml`) and would have failed in seconds. The merge landed 77 seconds after the last commit, so either the check is not required or nobody waited for it. CI results are not visible from this workspace (the token gets `404` on the org's Actions API), so which of the two cannot be confirmed here. This is the client-side twin of §7.1: a required status check on `main` would have refused the merge.

The `android/app/.cxx/**/configure_fingerprint.bin` files have carried conflict markers since July. They are build artefacts that should not be tracked at all. They are a separate, older hygiene issue and do not affect builds.

**Fix:** resolve the three files on `main` (keep #36's versions and add `local_auth`), then make the Flutter CI check required on `main`. Add `android/app/.cxx/` to `.gitignore` while there.

**Update 2026-10-02: two of the three files are fixed on a branch, not on `main`.** `origin/BVA-I317` (`03a3035` "local changes", `Davidtariq96`, 2 Oct 13:10 UTC, 1 ahead / 0 behind) resolves `pubspec.yaml` exactly as above: #36's versions plus `local_auth`. Both `pubspec.yaml` and `pubspec.lock` parse on it. **`ios/Runner.xcodeproj/project.pbxproj` still has all 11 conflict blocks on the branch**, so iOS stays broken even after it merges. The fix also shares a commit with the Appearance feature work (theme, chat background, text size) and an Android `compileSdk` 36 → 37 bump. So `main` stays unbuildable until the theme feature is ready, unless the manifest fix is landed on its own. The same commit also adds `X-Device-Id` to `createConversation`, which `beevia-api` #60 requires (`api-rfc.md` §5.12). `main` itself is unchanged since `d51e3d1` and still carries all three conflicted files.

**Update 2026-10-07: resolved on `main`, by merging the feature rather than splitting the fix out.** `beevia-mobile` PR #43 (`01bcf2a`, 7 Oct 10:23 UTC, a true merge of `BVA-I317`) brought the whole branch in: the theme work, the `pubspec.yaml`/`pubspec.lock` resolution, and a new commit `1a1f39f` ("notification configuration", 7 Oct 08:50 UTC) that adds Firebase and also resolves `ios/Runner.xcodeproj/project.pbxproj` (+11/−57). `origin/main` now has **zero** conflict markers outside `android/app/.cxx/`, and `pubspec.yaml` and `pubspec.lock` both parse (`local_auth` and #36's versions present). Whether it *builds* is still unverified here: no `flutter` command ran, and CI results are not visible to this workspace. The second half of the fix — making Flutter CI a required check on `main` — cannot be confirmed either. `android/app/.cxx/` is still tracked.

**Update 2026-10-08: CI exists. Whether it is required is still unknown.** `beevia-mobile` already runs `flutter-ci.yml` (test, then Android release, Android mock and iOS builds) from `pr.yml` on every pull request and from `main.yml` on every push to `main`. PR #44 adds a step to all four jobs that writes the now-untracked Firebase config from three repository secrets (`FIREBASE_OPTIONS_DART`, `GOOGLE_SERVICES_JSON`, `GOOGLE_SERVICE_INFO_PLIST`). If a secret is missing, the step writes an empty file and the job fails to compile. So the run on PR #44 is the first real test of the secrets. Making the check *required* is the part that still cannot be confirmed from here.

### 5.13 The Firebase config was untracked, but not all of it, and it is still in history (2026-10-08)

`1a1f39f` (7 Oct) committed `lib/firebase_options.dart`, `android/app/google-services.json` and `ios/GoogleService-Info.plist`. A day later, `69770ff` (8 Oct, in PR #44) deleted the first two, added all four Firebase config paths to `.gitignore` with the note *"contains API keys"*, and moved CI to write them from secrets. Two loose ends remain:

- **`ios/GoogleService-Info.plist` is still tracked on `main`, and it holds an `API_KEY`.** The new `.gitignore` entry is `ios/Runner/GoogleService-Info.plist`, which is a different path. Whether Xcode uses the copy at `ios/` is unclear, since CI writes `ios/Runner/`. Either way, it is the one config file the commit meant to remove and did not.
- **Untracking does not remove anything from history.** All three files are reachable at `1a1f39f` on `main`.

Firebase client API keys are designed to ship inside the app, so this is not a credential leak in the §7.5 sense. The protection is key restriction. In Google Cloud, restrict each key to its Android package and signing SHA-1 and its iOS bundle ID, and limit it to the Firebase APIs the app uses. Then `git rm --cached ios/GoogleService-Info.plist`. A history rewrite is not worth it for restricted client keys.

**Update 2026-10-20: half done.** `8b267ed` (`git rm --cached ios/GoogleService-Info.plist`, plus that path in `.gitignore`) reached `main` through PR #49 on 19 Oct. No Firebase config file is tracked on `main` now. The file is still reachable in history at `1a1f39f`, and whether the keys have been restricted cannot be seen from here. Key restriction is still the part that protects anything.


### 5.14 The new wallet and card screens call five routes the server does not have (2026-10-28)

`beevia-mobile` `origin/BVA-I353` (unmerged, pushed 28 Oct) adds the statement, manage-card, card-details, limits and wallet-details screens, and their service methods in `wallet_service.dart`. Compared with `beevia-api` `origin/main`:

| Client call | Server | Result against the real API |
|---|---|---|
| `POST /wallets/statements`, `POST /cards/{id}/statements` with `start_date`, `end_date`, `format`, `email` | `POST /statements` with `type`, `walletId`/`cardId`, `startDate`, `endDate`, `format`; delivery is always to the account email | **404** |
| `DELETE /cards/{id}` with `X-Step-Up-Token` | `POST /cards/{id}/terminate` with the **card PIN** in the body | **404** |
| `POST /cards/{id}/reveal` with `X-Step-Up-Token`, no body | the **card PIN** in the body (`cardPinSchema`) | **400** |
| `POST /cards/{id}/unfreeze` with `X-Step-Up-Token`, no body | the **card PIN** in the body | **400** |
| `GET /wallets/limits` | proposed only (`openapi.proposed.yaml`) | **404** |
| `POST /cards/{id}/freeze` | same | ✅ |

The mock server was taught all seven routes in the same commit, and `spec_contract_test.dart` allowlists them with the comment *"limits and the card sub-routes are specified only in openapi.proposed.yaml so far; the statement routes are client placeholders with no spec at all yet."* Both halves of that comment are wrong. The card sub-routes are implemented, and the statement route shipped the day before (#84) under a different path and body. This is §5.10 again: the client's vendored spec does not contain `/statements`, `/cards/*` or the card-PIN model, so the contract test passes against an API that does not exist. Before merge: point the statement call at `POST /statements`, use the card-PIN sheet for reveal, unfreeze and terminate (the server deliberately gates them with the card's own PIN, not account step-up), and hide the limits screen until `GET /wallets/limits` ships.
**Update 2026-11-02.** `21fe490` (30 Oct, still unmerged) moves both statement calls to `POST /statements` with `type`, `walletId`/`cardId`, `startDate`, `endDate` and `format`, and drops `email`, which matches `src/statements/dto/statements.dto.ts`. That row is closed. `GET /wallets/limits` and the three card rows are unchanged. The statement screen still does not say the PDF's password is the phone number (§4.8).

### 5.15 `BVA-I353` now calls the real FAQ and dispute routes, and the card routes wait on a design decision (2026-10-29)

Commit `a444ec9` *dispute resolution* (29 Oct 10:18 UTC, `origin/BVA-I353`, unmerged) replaces the Help & Support placeholders with real calls: the five `/help/*` routes, `GET /disputes`, `GET /disputes/{id}`, `POST /disputes`, and `POST /upload/image` for the screenshot. Checked against `origin/main`, the paths, query (`q`), bodies (`helpful`; `transactionReference`, `reason`, `details`, `attachments[{url, filename, sizeBytes}]`) and response parsing all match, **with one exception**: the "I didn't make this transaction" reason is sent as `didnt_make_transaction`, and the server's enum value is `not_my_transaction`. That choice returns `400`, and it is the reason most likely to be used for fraud. The client's own comment flags that only `money_didnt_arrive` was confirmed (from Postman). The new contract-test allowlist entries say the help routes are "not yet in openapi.yaml", but they have been there since 28 Oct. The vendored copy (§5.10) is what lacks them.

Support chat is still placeholder data (`TODO(support-api)`, 5 left).

**§5.14's card rows need a decision, not just a client fix.** Sprint 1002's `BVA-I378` *"Verify It's You" Authentication*, started 29 Oct with `I379` (design), `I380` (mobile) and `I381` (backend), specifies one reusable PIN-or-biometrics sheet. It "return[s] a short-lived authorization that sensitive card endpoints require" for reveal, card details, delete, update limit and unfreeze. Freeze is exempt. That is the account step-up model the branch already uses (`X-Step-Up-Token`), not the server's per-card PIN in the body. So today there are three models: the server's (card PIN per card), the board's (account PIN or biometrics → token), and the client's (token, without the biometric path the server cannot verify, §5.11). Decide which one `I381` builds before either side changes. If it is the board's, the server's card routes change and the client's card calls become correct. The statement and `/wallets/limits` rows of §5.14 are unaffected and still need the client fix.


**Update 2026-11-02.** `21fe490` fixes `didnt_make_transaction` → `not_my_transaction`, so a fraud report no longer returns `400` from the branch's sheet. On 30 Oct 14:55 UTC the `BVA-I378` Story and its three children (`I379`, `I380`, `I381`) went to Done in the same millisecond, straight from In progress, which is what closing a parent looks like. That did not settle the model. On `origin/main`, `POST /auth/step-up` is still PIN-only with no failed-attempt limit (`assertPin` compares and throws), reveal, unfreeze and terminate still take the card PIN in the body, and `I381`'s lockout and biometric-backed credential exist nowhere. On the branch the sheet is `showConfirmPaymentSheet` with a new title, and it has no lockout message.

**Update 2026-11-03.** The fraud fix above is undone by the server, not the client. #89 renamed the enum to `didnt_make_this_transaction` and `amount_wrong`, so the branch's `not_my_transaction` and `wrong_amount` are rejected again (§5.17). `f6df54e` (3 Nov, unmerged) moves terminate to `POST /cards/{id}/terminate` and keeps the `X-Step-Up-Token` model, so reveal, unfreeze and terminate still send no card PIN and return `400`. `GET /cards/{id}/transactions` matches. `BVA-I383` and `I384` went Done with their parent `I382` on 2 Nov at 15:58:58 UTC, in the same way as `I378` above.

**Update 2026-11-04.** `f46641f` (unmerged) leaves this unresolved: reveal, unfreeze and terminate still send `X-Step-Up-Token` with no body, while the server takes the card PIN in the body on all three, so each returns `400`. The new fund and withdraw calls send `{amount, pin}` and match. `PATCH /cards/{cardId}/limits` is the first new card route behind step-up since this question was raised, so #94 adds to the mixed model and does not settle it.

### 5.16 The support inbox is built against a dispute contract the server does not have (2026-11-02)

`beevia-admin` `64304ef` (30 Oct, direct to `main`, 68 files, +10,750/−11) adds `/support/inbox` and `/support/triage-config`. They are real screens: queue, thread, claim and assign, reply, status, availability, live socket handlers, triage editor. Every call goes to an in-memory adapter unless `NEXT_PUBLIC_USE_MOCK_SUPPORT_API` is `false`. Its contract documents call themselves proposals, and `hs7` alone asks 17 open questions (12 backend, 5 product), so this is a fair way to start the conversation. Three things need settling first:

**1. Disputes already have an API, and the inbox does not use it.**

| | Inbox proposal (`hs7`) | `beevia-admin-api` / `beevia-api` today |
|---|---|---|
| Route | `/admin/support/conversations*` (9 operations) | `/admin/disputes*` (3 operations, #24) |
| Reasons | `amount_wrong`, `didnt_make_this_transaction` | `wrong_amount`, `not_my_transaction` (the other five match) |
| Status | `in_progress`, `resolved` | `submitted`, `under_review`, `resolved`, `rejected` |
| Closing | `PATCH …/status` with `{status}` only | `resolved` or `rejected` **requires a `note`** |
| Rejected disputes | no such state | a final state; the screen could not show one |
| Claiming | atomic, named holder, `409 already_claimed` | anonymous and unguarded (§4.11.5) |
| Search | user's full name | transaction reference |
| Replies | `POST …/messages` | none; dispute messaging is `BVA-I344`, In progress |

Decide whether the server adapts disputes behind one `/admin/support/conversations` queue (what `BVA-I350` describes) or the inbox reads `/admin/disputes` for that half. Either way, the two reason codes and the `rejected` state are mismatches regardless of the route. The mobile client made the same reason-code mistake and fixed it the same day this commit was written (§5.15).

**2. The mock is on unless someone turns it off.** `USE_MOCK_SUPPORT_API` is `process.env.NEXT_PUBLIC_USE_MOCK_SUPPORT_API !== "false"`, whereas the app's older flag is `NEXT_PUBLIC_USE_MOCKS === "true"`. The dev panels check `NODE_ENV`; the adapter and its 1,049 lines of seed conversations do not. A production build without the flag would show a working inbox where agents answer invented users while real disputes wait. Whether that build exists cannot be seen from here. Default it off in production, or show a banner while it is on.

**3. The server half has not started in any visible way.** No support-conversation table exists in `beevia-db-schema`, and no support controller in either API. `BVA-I347` has been In progress for 7 days with no matching commit on any remote, and `BVA-I350` is To do. The mobile chat screen is also on placeholders (`TODO(support-api)`, 5 left). Both clients are ahead of the server, each with its own assumed contract, so the agreement is best reached before `I347` is written. Also open: `BVA-I349`'s criterion that agents "view the current service status and post updates" is only a reserved slot in the inbox header (`TODO(HS9)`), and the contract does not cover it.

**Update 2026-11-03: the server half arrived, and adopted most of this contract.** Point 3 above was wrong within a day, and "not started in any visible way" should have read "nothing pushed". Point 1 is settled: `/admin/support/conversations` is the route, and `/admin/disputes` is gone. The reason codes are `hs7`'s, and `rejected` is gone. Point 2 is unchanged: the mock is still on by default. **The screen still cannot use the server.** Setting the flag to `false` fails as follows:

| | `beevia-admin` `api.ts` | `beevia-admin-api` |
|---|---|---|
| List response | `data.conversations`, `data.pagination.total_pages` | `data` array + `meta`. `data.pagination.page` throws |
| Filters | `assigned_to`, `reason_code`, `transaction_type` | `assignedTo`, `reasonCode`, no type filter. **Unknown keys are ignored**, so the default view shows every agent's queue while appearing filtered |
| Statuses | `waiting`, `active`, `closed`, `in_progress`, `resolved` | `with_assistant`, `queued`, `in_progress`, `resolved` |
| Closing | `{status}`, with `closed` for chats | `resolved` needs `resolutionNote`, else `422` |
| Triage panel | `triage_context` | `assistant_summary`, free text |
| Claim conflict | `assigned_to` at the top of the error | `details.assigned_to` |
| Linked transaction | typed object with `id`, `type`, `counterpart_name`, `internal_status` | the stored snapshot, without those fields |
| Message sender | includes `scripted` | `user`, `assistant`, `agent` |

The server's differences are deliberate and listed in its commit. They now need the screen to follow. `/support/triage-config` needs a decision of its own: its two routes were not built, and the assistant replaced what it configures, although `BVA-I348` still asks for it and now shows REVIEW/QA.


**Update 2026-11-04: the server moved towards the screen, and the screen has not moved.** `beevia-admin-api` #28 adds `unread_count` per agent, a `transactionType` filter (faulty, §4.13), the transaction beside its snapshot, and `/admin/support/hours`, the out-of-hours half of `hs6`. The triage half will not be built, since `support_flows` is gone, so `/support/triage-config` needs cutting down to hours. The table above otherwise still stands, and `beevia-admin` has had no commit since 30 Oct. The mock is still on by default.

### 5.17 The app's support code is on the old contract, and chat has no client (2026-11-03)

`origin/BVA-I353` (`f6df54e`, unmerged, no PR) was written against the routes #89 replaced.

- **Two of seven reasons are rejected.** `IssueReason` sends `wrong_amount` and `not_my_transaction`. The server takes `amount_wrong` and `didnt_make_this_transaction`, so those two return `400`. `not_my_transaction` is the fraud report. The branch's mock server still accepts the old values, so its tests cannot show this.
- **Dispute history shows the server's English title.** `GET /disputes` rows no longer carry `reason` or `details`, and the row uses `dispute.title` when present, ahead of the localized reason label. A report filed in another language now reads in English.
- **Attachments moved.** They are on each message now, not on the dispute.
- **The dispute thread is read-only on the client, and the server now accepts replies.** `SupportChatScreen` shows a dispute's report and note. `BVA-I343` asks for sending new messages and live status.
- **Chat is still placeholder data.** `support_service.dart` says "support chat has no endpoints yet", with 5 `TODO(support-api)` left. The routes and socket commands exist since today. `BVA-I346` shows REVIEW/QA because its parent moved, not because the screen is wired.
- **The socket is the primary transport**, so the client needs the `support.*` commands, the `with_assistant` typing state, `quick_replies`, and to filter `sender_kind: system`.


**Update 2026-11-04: most of this section is closed on the branch.** `f46641f` (10:13 UTC, unmerged, no PR) sends `amount_wrong` and `didnt_make_this_transaction` while still reading the old values, and its mock now matches. It adds a real chat client over the socket with a REST fallback, whose seven `support.*` command names match `messaging.gateway.ts`, plus `with_assistant`, `quick_replies`, a chat history screen and a composer on open threads. Two `TODO(support-api)` remain (support's email address and the mail link). **"Chat has no client" in this section's title should have read "nothing pushed".** The new gaps are in the card half:

- **Card history would come back empty.** `WalletTransactionsResponse.fromJson` takes rows only when `data` is a list, and `GET /cards/{cardId}/activity` returns `data: {items, spend_included, …}` (`CardActivity`, and #94's Postman samples, which its commit says were generated by running the services). The branch's mock returns a bare list, so its tests pass. A used card would look like one nobody has used.
- **Once rows parse, every one reads as money out.** The server sends `direction: in|out`, and `isCredit` tests for `credit`. The mock sends `credit`/`debit`.
- **`spend_included` is not read anywhere in `lib`.** When the partner call fails, the list silently omits every purchase, which is the exact case the server asks clients to flag.
- **"Load more" raises `limit`, which stops at 200**, so older history cannot be reached.
- **Nothing pushed calls `/cards/{cardId}/limits`.** `BVA-I386` shows REVIEW/QA because its parent moved. #94 landed an hour after this commit, so this is unsurprising.

### 5.18 A refused payment in chat shows the server's error code, not its sentence (2026-12-07)

`beevia-mobile` `lib/features/wallet/services/payment_events.dart:42` builds the socket result as `error: map['error'] ?? map['message']`. The server's `ackError` always sends both: `error` is a code and `message` is the translated sentence (`socket.types.ts`; the gateway comment reads "Apps show `message` as is"). So the app takes the code. `chat_send_money_flow.dart`, `chat_details.dart` and `request_money_screen.dart` put that value on screen, and `localizeUiText` passes unknown text through. A user who sends, requests or accepts money and is refused reads `kyc_required`, `recipient_cannot_receive`, `max_balance_exceeded`, `daily_outflow_limit_exceeded` or `insufficient_funds`. The HTTP screens (withdrawal, card, paying a request) read `message` and are fine.

The line is the same on `main` and on both feature branches. The test beside it covers only an acknowledgement with no `error` field, which the server never sends. Fix: prefer `message` and fall back to `error`; no payment screen compares the value. Add a test with both fields. Read from the code on both sides; not run.

## 8. Suggested order

1. ~~**§7.6** — delete or rebase the eight `beevia-admin-api` branches that still carry the payload.~~ **Done 2026-09-09**: seven deleted, one merged, and a full-ref sweep across all five repos finds the payload nowhere. What is left of §7 is items 2 and 3 below, which are the two nobody outside the team can verify.
2. **§7.1** — branch protection with force-push disabled, on all five repos. Minutes, and it is the control that failed. Cannot be verified from this workspace — the GitHub token available here has no access to the org's repositories — so confirm it in the GitHub UI rather than assuming it. **Escalated 2026-09-18 and it is no longer an engineering task:** the board item for it (`BVA-I269`) is BLOCKED because the person assigned does not hold GitHub org-admin access (§7.7). It now also gates §7.1's own value *and* Semgrep's — a scan that cannot be a required check cannot stop anything. Whoever holds org admin should either use it or delegate it; nothing else on this list is blocked on a single permission grant.
3. **§7.5** — rotate every credential reachable from the affected workstation and CI, if that has not already happened.
3a. **§7.7** — give `beevia-admin` a CI workflow at all. Listed here rather than further down because it is the prerequisite for items 2 and 3 having any effect on that repo, and because "add the two security workflows" — the ask carried for several editions — cannot be done meaningfully until there is a `.github/` to put them in.
3b. **§7.7 continued** — copy `secrets-scan.yml`, `supply-chain-guard.yml` and `semgrep.yml` into `beevia-mobile`, and merge or close its nine stale Dependabot branches. Promoted on 2026-09-18 because it is the largest piece of security work that needs **no** org permission, in the repo with the least CI coverage. **2026-09-29:** before the pending CI branches on `beevia-admin-api` and `beevia-db-schema` merge, keep a weekly scheduled scan and the `push` trigger on `main` (§7.7, last update). `beevia-api` has already dropped both. **2026-09-30:** `beevia-db-schema`'s branch merged as #19 and went further. Release, and therefore the production migration, now triggers on any push to `main` with no CI gate. Make Release run the verify job before publishing (§7.7, 2026-09-30 update).
   **2026-10-08:** `code-scan.yml` is now in `beevia-mobile` (PR #44). `beevia-admin` still has no `.github` directory.

3c. **§5.8** — extend the new `openapi-schema.spec.ts` to diff the generated document against the committed `openapi.yaml`. Promoted because the expensive half now exists: a green pipeline shipped an unbootable release on 18 September, the fix built the document in a test to stop it recurring, and turning that into §5.4's drift check is a few more lines in a file that is already there.

3d. **§5.10** — stop vendoring the spec in `beevia-mobile`, or add a CI job that fails when `api-docs/openapi.yaml` falls behind the API repo's. Grouped with 3c because they are the same instrument pointed in opposite directions, and because the client copy is currently 27 operations behind — including every field the open `BVA-I262` fix needs.

3e. **§5.11** — decide the biometric step-up design (device-bound key and signed nonce) before `beevia-mobile` `update-fixes` merges with a biometric button that the real API rejects. Added 2026-09-28. Paired with **§3.6**, which the same branch makes load-bearing: once it merges, every chat payment goes through the one unparsed phone field.
   **2026-10-01:** it merged with the button in (PR #42). Hide the biometric option outside mock mode now, and make the design decision separately. §3.6 is now load-bearing on `main`: every escrowed chat send passes through the unparsed phone field.

3f. **§5.12** — resolve the conflict markers on `beevia-mobile` `main` and make Flutter CI a required check. Added 2026-10-01. It is first among the mobile items because until it is done, no one can build `main`.
   **2026-10-02:** `pubspec.yaml`/`pubspec.lock` are fixed on `origin/BVA-I317`, bundled with the theme feature. `project.pbxproj` is not fixed anywhere. Land the manifest fix and the `createConversation` header on their own rather than waiting for the feature.
   **2026-10-07:** markers resolved on `main` via PR #43, which merged the whole feature branch (§5.12 update). What remains: make Flutter CI a required check on `main`, and untrack `android/app/.cxx/`.
   **2026-10-08:** Flutter CI already runs on every PR and every push to `main`, and PR #44 makes it depend on three Firebase secrets. Making it a *required* check is still unverified.

3h. **§5.13** — restrict the Firebase API keys (Android package + SHA-1, iOS bundle ID), then untrack `ios/GoogleService-Info.plist`, which the 8 Oct `.gitignore` change missed. Added 2026-10-08.

3g. **§7.7 (2026-10-02 update)** — **2026-10-09:** a test failed on `beevia-api` `main` (#67) while the same commit deployed; see §7.7's 9 Oct update. Restore `needs: test` on `beevia-api`'s `sync` job, and gate `beevia-db-schema` and `beevia-admin-api`'s production chains on a verify job. Added 2026-10-02. As of 1 Oct, all three backend repos reach production on any push to `main` with nothing waiting for a test. The stated reason for removing `beevia-api`'s gate (hosted runners unavailable) went away when #62 moved the deploy itself onto hosted runners.

4. **§4.7** — re-apply module scoping when a generated report is read, not only when it is generated. Cheapest now, and the only entry on this list that is a live access-control gap in shipped code. **Unchanged on 2026-09-18** — `reports.service.ts:133` re-verified at `origin/main`; ninth consecutive edition.
5. **§1.1** — malformed UUID → 500. Small fix, trivially reachable, currently generates false 500s in monitoring. **2026-10-09:** it happened in production on `GET /activity` through the `X-Device-Id` header, and #69 fixed that one header (`400 device_id_invalid`) on all seven routes that read it. Path parameters still have no `ParseUUIDPipe`. **2026-10-13:** #70 makes the `22P02` backstop a one-`case` change; before it, the mapping could not have matched (§1.6).
6. **§1.2** — enforce `OTP_ECHO` off in production at startup.
7. **§4.1** — rate limiting, especially PIN verification and `GET /keys/{userId}`.
8. **§7.2** — review config files as executable code; add a size/length check in CI.
9. **§2.1** — un-ignore the design documents, or make the references resolve.
10. **§4.4 / §4.5** — health probe and request ids, before public launch.
11. **§1.4 / §5.3** — reconcile Postman with the code and add a drift check.
12. **§4.2 / §4.3** — CORS allowlist and security headers.
13. **§7.3** — `ignore-scripts` in CI with an explicit allowlist.
14. **§5.1** — collapse the Zod/DTO duplication before it drifts further.
15. **§3.x** — status codes, phone validation, webhook grouping; batch into one consistency pass.
16. **§6** — the product gaps, sequenced in `api-rfc.md` §8.
17. **§4.21** — before any client ships Status: ~~grant `statuses` to a role~~ (corrected 2026-12-04: Super Admin holds it; what is missing is a second role, §4.22.15) and name who reviews (point 1), sweep or auto-close unreviewed cases (2), fix the content type on the evidence route (7), cap open uploads (8) and count the daily limit from something deletion does not lower (9). Added 2026-11-23. The other points are product decisions and can be taken in one sitting.
18. **§4.22** — before 6 Dec: decide what the end of the NIN grace does to a balance, and whether a bank withdrawal stays open at Tier 0 (point 1). Then, before the delete-account screens merge: put the PIN back on `DELETE /users/me` (6), make the code check atomic and keep it out of `OTP_ECHO` (7, 8), and review what deletion leaves in the clear (11). Seed a Compliance role so the two-person rules can work (15). Added 2026-12-04.
19. **§5.18 and the §4.22 update** — the NIN date has passed: find out how many accounts are at Tier 0 with a balance, decide whether withdrawal stays open, and make chat show the server's sentence (one line). Added 2026-12-07.
20. **§4.22, update of 2026-12-08** — warn people before their date, not only inside the app, and let the admin console show NIN status and the grace date so support can see why an account is frozen. Added 2026-12-08.
21. **§4.22, update of 2026-12-09** — before the web page goes live: put the PIN on the app's `DELETE /users/me` as the web path now has it (point 6), make the code check atomic (7), and decide whether a public "no account with this number" answer is acceptable. Added 2026-12-09.
22. **§4.22 and §4.21, updates of 2026-12-11** — the screens are on `main`: fix the two reason values and the blocker shape, handle a suspended account, put the PIN back on `DELETE /users/me`, and name who reviews Status reports. Added 2026-12-11.
23. **Admin queue defaults, 2026-12-18** — `beevia-admin`'s chat-report queue sends no `status` for its "All" tab (`reports-queue.tsx:43`, `status === "all" ? undefined : status`), and `beevia-admin-api` now reads a missing `status` as `pending` (`chats.service.ts`, merged as #36). Once the API is live, "All" shows what "Pending" shows. Send `status=all` from the tab. The same default change covers the status-case and appeal queues, which have no dashboard screen yet, so build those screens against `state=all` where they want history. Read from the code on `origin/main`; not run. Added 2026-12-18.
24. **Migrations 0060 and 0061, 2026-12-18** — `beevia-db-schema` releases then migrates the production database from `main` (`release.yml`, then `sync.yml`). 0060 adds 26 plain `CREATE INDEX` statements on 17 tables (not `CONCURRENTLY`, so each build blocks writes to its table) and 0061 runs `CREATE EXTENSION pg_trgm` and five GIN indexes on `users`. The author's own note says a large table's index can be built by hand first; whether anyone did, whether the extension right exists and whether the sync run succeeded are not visible from the repositories. Check the run for `v0.0.62`. Added 2026-12-18.

25. **Live captions, 2026-12-22** — the server (`beevia-api` #131 to #137) and the `feat-captions` branch of `beevia-mobile` were built to different contracts: different LiveKit topic and message shape, translation on the speaker versus the receiver, and none of the new routes called by the client, so the admin switch does not reach it (§4.23). Settle one message format before more client code; have the client read `GET /captions` first. Added 2026-12-22.
