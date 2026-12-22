# RFC: Beevia API Surface

| | |
|---|---|
| **Status** | Draft — for review · **updated 2026-08-05** |
| **Scope** | The complete HTTP surface of `beevia-api` (the consumer API): what exists today, and what the PRD requires that does not exist yet |
| **Companion artifacts** | [`openapi.yaml`](./openapi.yaml) — implemented, **199 operations** · [`openapi.proposed.yaml`](./openapi.proposed.yaml) — designed but unbuilt, **32 operations** (29 net-new + 3 live-endpoint modifications) · [`suggestions.md`](./suggestions.md) · [`Beevia_PRD.md`](./Beevia_PRD.md) |
| **Sibling RFC** | [`admin-api-rfc.md`](./admin-api-rfc.md) — the `beevia-admin-api` back-office service |
| **Sources** | `beevia-api/src/**/*.controller.ts`, `beevia-api/src/**/dto/*.ts`, `beevia-db-schema/src/schema/*`, `beevia-api/postman/Beevia.postman_collection.json`, `Beevia_PRD.pdf` |
| **Base path** | `/api/v1` (global prefix set in `src/main.ts`; `/i/:code` is explicitly excluded) |

> **Paths in this document.** This RFC lives at the root of the `beevia-management` workspace. Unless prefixed otherwise, every `src/`, `postman/` and `docs/` path refers to the `beevia-api/` service directory — e.g. `src/main.ts` means `beevia-api/src/main.ts`. The service repositories are unmodified by this work.

---

## 0. What changed since the last revision

Re-derived from the code on 2026-08-05. The consumer API grew from **90 to 100 operations**; nothing was removed or renamed.

| Change | Detail |
|---|---|
| **New: `/upgrade/*` (6 ops)** | A second KYC ladder for `chat_only` users who later want banking. See §5.1 — it duplicates `/kyc/*` closely enough to be worth consolidating. |
| **New: `DELETE /messages/{id}`** | **Was proposed in the last revision; now shipped.** Moved out of `openapi.proposed.yaml`. Implemented sender-only in both modes, for a reason worth reading — see §5.2. |
| **New: `POST /conversations/{id}/clear`** | Per-user `cleared_seq` watermark. Distinct from the archive/delete bulk action. |
| **New: `POST /users/me/contact-change` + `/verify`** | Phone/email change, step-up gated on initiation. |
| **New: `GET /users/{id}` is now a contact profile** | Returns relationship-scoped `phone`, `joined_at`, shared `media_count` / `payment_count`. The scoping is deliberate anti-harvesting design — see §5.3. |
| **Database extracted to a package** | Schema and migrations now ship as `@drumbell-technologies/beevia-db-schema`, consumed by both services. This is what makes a separate admin service defensible — see §2.9. |
| **New service: `beevia-admin-api`** | 42 operations. Documented separately in [`admin-api-rfc.md`](./admin-api-rfc.md). |
| **Unchanged** | FX/multi-currency, virtual cards, international KYC tier and consent management remain entirely unbuilt. `PaymentService.activeNgn()` is still there at `payment.service.ts:63`. |

---

## 1. Summary

The consumer API is **100 HTTP operations** across 18 domains, plus a Socket.IO gateway with 30 client commands and 15 server events. Chat, calling, identity verification, NGN wallets and peer-to-peer payments are implemented and coherent. The engineering conventions remain unusually consistent: one response envelope, one error filter, one validation strategy, one guard model.

Measured against the PRD, three MVP capabilities are **still absent from the codebase entirely**, and one is present in name only:

| PRD capability | State |
|---|---|
| Virtual cards (§1.2, §8.2, §10.3, Phase 4) | **Shipped 2026-08-27** — 13 operations under `/cards` (16 since 2026-11-04), backed by `cards` + `card_transfers` tables and an Anchor issuance path. See §4.2 |
| Cross-currency conversion (§1.2, §5.2, §9 Flows 5–6) | **No code at all** — `PaymentService` hard-codes NGN via an `activeNgn()` helper |
| Two verification tiers (§1.2, §1.4) | **Local tier only** — BVN/Nigeria; no international path for USD/GBP/EUR |
| Consent management (§10.4) | **Listed as MVP, no endpoint or record** |

None of these moved in the last cycle. The ten endpoints that shipped are all chat, profile and onboarding refinements — valuable, but orthogonal to the four gaps that separate the product from its own PRD. That is the single most important thing this document says.

This RFC proposes **49 additional operations** to close those gaps and the smaller ones around them, specified to match the conventions already in use.

### How implemented and proposed are separated

**By file, not by marker.** Four spec files now cover two services:

| File | Contents | Use it for |
|---|---|---|
| [`openapi.yaml`](./openapi.yaml) | **100 operations that exist today** in `beevia-api`. No status markers. | Client generation, contract tests. Safe to trust. |
| [`openapi.proposed.yaml`](./openapi.proposed.yaml) | **52 operations that do not exist.** Every one 404s. | Design review and planning only. |
| [`openapi.admin.yaml`](./openapi.admin.yaml) | **42 operations that exist today** in `beevia-admin-api`. | Same, for the back office. |
| [`openapi.admin.proposed.yaml`](./openapi.admin.proposed.yaml) | **23 operations that do not exist.** | Design review only. |

The consumer proposed file's 52 operations are 49 new endpoints plus 3 restatements of live endpoints whose *request contract* needs to widen (`POST /payments/send`, `POST /payments/request`, `POST /payments/{id}/pay`) — OpenAPI has no way to express "add these fields", so the whole operation is restated in its target state under a clearly delimited **MODIFICATIONS TO LIVE ENDPOINTS** section.

An earlier draft used `x-beevia-status` / `x-beevia-prd` extensions inside a single merged file. That was dropped: the `x-` prefix that OpenAPI *requires* for extensions is visually indistinguishable from an HTTP header, and the merged file silently produced client SDKs containing 50 dead methods. Splitting removes both risks, and makes shipping an endpoint a visible file-to-file move in review rather than a one-word edit that is easy to forget. PRD traceability moved to `externalDocs`, which is first-class OpenAPI and unmistakably not a header.

The tables in §6 and §7 below are the human-readable view of the same split.

---

## 2. Conventions the API already follows

These are descriptive, not aspirational — they are enforced in code today, and every proposed endpoint in §7 conforms to them.

### 2.1 Response envelope

`ResponseInterceptor` wraps every non-webhook JSON response:

```jsonc
{ "success": true, "message": "Wallets", "data": [...], "meta": {...}, "timestamp": "2026-07-10T12:00:00.000Z" }
```

`AllExceptionsFilter` owns the error shape:

```jsonc
{ "success": false, "message": "Insufficient funds.", "error": "insufficient_funds", "timestamp": "..." }
```

Two routes opt out via `@SkipResponseInterceptor()` — partner webhooks (which return a bare `{ received: true }`) and the `/i/:code` HTML landing page.

### 2.2 Casing asymmetry

**Requests are camelCase; responses are snake_case.** The Zod schemas define camelCase inputs (`recipientPhone`, `signedPrekeySig`); `camelToSnake` converts only on the way out. This is deliberate and consistent, but it is a real footgun for client authors and is not stated anywhere outside the Swagger preamble — see `suggestions.md` §3.

### 2.3 Private-field stripping

`pin_hash`, `otp_hash`, `bvn`, `nin` and `password` are removed from anywhere in the response tree, with per-route additions available through `@PrivateFields([...])`.

### 2.4 Validation

Per-route Zod schemas via `ZodValidationPipe`, with parallel `@ApiProperty`-decorated classes existing solely so Swagger renders an accurate request schema. Validation failures return `400` with `error: "validation_error"` and a `details[]` array of `{ path, message }`.

The duplication between the Zod schema and the DTO class is a maintenance hazard — nothing enforces that they stay in sync. See `suggestions.md` §1.

### 2.5 Authentication and step-up

`JwtAuthGuard` is global; `@Public()` opts a route out. `StepUpGuard` demands `X-Step-Up-Token` and is applied to exactly four routes today:

- `POST /payments/send`
- `POST /payments/{id}/pay`
- `POST /wallets/withdraw`
- `DELETE /users/me`

The guard cross-checks the step-up token's `sub` against the session user, which correctly prevents token transplant.

> **Update 2026-12-04.** The list above is the 2026-08-05 count. On `origin/main` today `StepUpGuard` is on eight routes: `POST /payments/send`, `POST /payments/transfer`, `POST /payments/{id}/pay`, `POST /wallets/withdraw`, `POST /users/me/contact-change`, `POST /cards`, `POST /cards/{cardId}/reveal-pin` and `PATCH /cards/{cardId}/limits`. **`DELETE /users/me` is no longer one of them**: since `beevia-api` #124 (3 Dec) it is confirmed by a code texted to the account phone, and the PIN is not asked for (§5.30). `JwtAuthGuard` also reads the account's status on every request since #120 (1 Dec): a suspended, deactivated or deleted account gets `403` at once, where before it kept working until the access token expired.

Note the asymmetry: `accept` and `decline` are *not* step-up gated. That is defensible — accepting moves money toward the caller, declining returns it to the sender — but it is an implicit policy that should be written down rather than inferred.

### 2.6 Money

Major-unit decimal strings (`"2500.00"`), `numeric(20, 8)` in Postgres, `decimal.js` with `ROUND_HALF_EVEN` in code. Floats are never used. This is done well.

### 2.7 Pagination

`page` / `limit` query parameters; `meta` in the envelope. The shape emitted is:

```jsonc
{ "total": 42, "current_page": 1, "limit": 20, "total_pages": 3, "has_next_page": true, "has_prev_page": false }
```

**The Postman collection documents a different, stale shape** (`{ total, page, limit, pages }`). The code is correct; the examples are wrong.

Chat history does not use this scheme — it uses `afterSeq` / `beforeSeq` cursors with `has_more`, which is the right choice for an append-only log. The two schemes coexisting is fine, but the divergence is undocumented.

### 2.8 Transport duality

WebSocket is the primary chat transport; REST is the documented fallback. Every REST chat route wraps the same service the gateway calls — `ConversationsHttpController` and `MessagingGateway` share `ConversationsService`, `MessagesService`, `ReceiptsService`, `ReactionsService`. There is no parallel business path. This is the single best architectural decision in the codebase and should be protected: any new chat capability must land in the service, not in one transport.

The two transports are **not** at parity, though — see §6.9.

### 2.9 The database is now a shared package

Schema and migrations were extracted to `@drumbell-technologies/beevia-db-schema` and are consumed by both `beevia-api` and `beevia-admin-api`. Both services import the same table definitions and enums; neither owns a private copy.

This is the decision that makes a separate admin service defensible rather than reckless. The usual failure mode of splitting a fintech back office into its own deployment is two divergent definitions of the same money — and the package removes that for the *schema* layer. It does **not** remove it for the *service* layer: `ResponseInterceptor`, `AllExceptionsFilter`, `ZodValidationPipe` and the pagination helper are duplicated source files in both repositories. See `admin-api-rfc.md` §4.5.

---

## 3. Domain inventory

Consumer API only. The admin service is inventoried in [`admin-api-rfc.md`](./admin-api-rfc.md) §3.

| Domain | Implemented | Proposed | Notes |
|---|---:|---:|---|
| Platform | 1 | 2 | Only a static root route today; no real health probe |
| Auth & Onboarding | **16** | 3 | Session listing/revocation missing. **+3 (2026-11-12, §5.26):** Forgot PIN (`/auth/pin/reset/request`, `/verify`, `/auth/pin/reset`) |
| KYC | **8** | **2** | Local ladder only. **+1 (2026-11-10, §5.24):** `DELETE /kyc/nin`, a test-only reset that is a `404` unless `KYC_RESET_ENABLED` is on. **+2, −1 (2026-11-06, §5.22):** `POST /kyc/nin` and `GET /kyc/status` shipped, and the Entrust document check (`POST /kyc/id/start`) was removed. `GET /kyc/status` left the proposed file; the international tier is still unbuilt |
| **Upgrade** | **6** | 0 | **New.** Parallel KYC ladder for chat_only → chat_banking. `POST /upgrade/nin` was added 2026-11-06 and **removed 2026-11-09** (§5.23): the NIN is no longer part of the upgrade |
| Users | **16** | 7 | +2 contact-change. **+2 (2026-12-03, §5.30):** `GET /users/me/deletion-check` and `POST /users/me/deletion-code`; `DELETE /users/me` now takes a texted code instead of a step-up token. No consent, limits, deletion-status or export surface |
| **Delete account (web)** | **4** | 0 | **New 2026-12-09, §5.31.** The public delete-account page Google Play asks for: `POST /account-deletion/start`, `POST /account-deletion/verify`, `GET /account-deletion/account` and `POST /account-deletion/confirm`. A texted code buys a 15-minute token for these routes only; a banking account confirms with its PIN. Not a PRD line item |
| Contacts | 2 | **1** | **No longer complete.** `POST /contacts/sync` now accepts 25,000 entries but resolves only the first 500 inline, queueing the rest with **no completion signal** — proposed `GET /contacts/sync/status` |
| Devices & Keys | 6 | 0 | Complete |
| Invites | 3 | 0 | Complete (no dispatch, by design) |
| Currencies | 1 | 0 | Complete |
| Wallets | **14** | **4** | **+6:** bank list, account resolution, beneficiary rename/remove, and payout listing/status. Bank-transfer payouts are now observable end to end. **+1 (2026-11-06):** `GET /wallets/limits`, NGN only (§5.22); **the limits it reports are enforced since 2026-12-01** (§5.30) |
| **Top-ups** | **3** | 0 | **New.** Card funding of the NGN wallet via Paystack: initialize, list, status |
| FX | **0** | 3 | Does not exist |
| Payments | **9** | 4 | Direct transfer + recipient picker shipped 17 Aug. Still no read path — no `GET /payments`. (Plus the 3 live-endpoint modifications counted below.) |
| Cards | **16** | 0 | **New, and larger than proposed.** Issue, list, get, rename, reveal, reveal-PIN, freeze, unfreeze, terminate, fund, withdraw, transfers, transactions, plus **limits (read and change) and activity, 2026-11-03/04** (§5.20). Each card carries its **own 4-digit PIN**, a model the proposal did not anticipate |
| Chat (REST) | **20** | 0 | +2 clear, delete. Message deletion now shipped. **+1 (2026-11-16, §5.28):** `PATCH /messages/{id}` edits a text message; "delete for me" now works for any member |
| Calls | **8** | 0 | Complete. **+1 (2026-11-11, §5.25):** `POST /calls/{id}/ringing`, the callee's "my phone rang" report. **+2 (2026-12-22, §5.33):** `GET /calls/{id}` (the call as it stands, for a phone that missed events) and `POST /calls/{id}/switch` (voice ↔ video on a connected call) |
| **Live Captions** | **5** | 0 | **New 2026-12-22, not in the PRD, §5.33.** `GET /captions`, `PUT /captions/preferences`, `PUT /captions/sessions/{id}`, `GET /calls/{id}/captions` and `PUT /calls/{id}/captions`. The server holds the switch, the languages and each person's choice; the captions themselves travel between the phones through LiveKit and never reach it |
| Attachments | 2 | 1 | No single-attachment download presign |
| Upload | 5 | 0 | Public, permanent objects — distinct from Attachments (encrypted, presigned-only) |
| Translate | **7** | **1** | **+6 (2026-09-10):** the language-preference surface — `GET /translate/languages`, plus app-wide and per-conversation preferences with precedence. **−4 proposed:** `/translate/languages` moved, and all three proposed preference operations shipped under `/translate/preferences` instead. Only `/translate/batch` is left proposed, and it is probably obsolete (§5.5a). The engine itself is still a stub (§5.5) |
| Notifications | 5 | 0 | Complete |
| **Activity** | **3** | 0 | **New 2026-10-08.** Unified chats/calls/payments feed with keyset pagination, plus its badge count. **+1 (2026-11-09):** `POST /activity/seen` clears the badge (§5.23). Chat previews are per-device ciphertext, not server-read text (§5.14) |
| **Statements** | **2** | 0 | **New 2026-10-27.** `POST /statements` (202, emailed wallet or card statement, PDF password-protected) and `GET /statements` (request history). Not a PRD line item; see §5.16 |
| **Help & Support** | **5** | 0 | **New 2026-10-28.** FAQ only: categories, questions in a category, full-text search, an answer, and the "Was this helpful?" vote. Content is written through the admin API (`admin-api-rfc.md`). Disputes and the support chat have no server code yet (§5.17) |
| **Disputes** | **4** | 0 | **New 2026-10-28, rebuilt 2026-11-03.** "Report an issue" on a transaction (`POST /disputes`), the user's history, one report, and the open count for the badge. A dispute is now a support thread with a transaction attached. The snapshot of the transaction is built server-side from the reference. Shipped in place of the proposed `POST /payments/{id}/dispute` (§5.18, §5.19) |
| **Support** | **5** | 0 | **New 2026-11-03.** Chat with Support, availability, and the thread both chats and disputes run on. An AI assistant answers first. Shipped in place of the proposed `/support/tickets` (§5.19) |
| Webhooks | **3** | 1 | **+1:** `POST /webhooks/paystack` for card top-ups. **−1 (2026-11-06):** `POST /kyc/entrust/webhook` removed with the Entrust check. Card issuer callback still missing |
| **Statuses** | **20** | 0 | **New 2026-11-23, not in the PRD.** 24-hour posts to the people the poster has written to: resumable uploads, posting with one sealed key per viewer device, feed, viewer list and Seen by, mutes, and reports that hand over the status key (§5.29, §6.8a). **+3 (2026-12-02, §5.30):** the poster's notices, marking them read, and one appeal per removal. No client calls it yet |
| **Total** | **199** | **29** | +3 live-endpoint modifications = 32 operations in the proposed file |

---

## 4. The four structural gaps

### 4.1 Cross-currency movement does not exist

This is the most consequential finding.

`PaymentService.send()` and `PaymentService.request()` both begin by calling a private `activeNgn()` helper and use the returned currency row unconditionally:

```ts
const currency = await this.activeNgn();
const senderWallet = await this.requireWallet(initiatorId, currency.id);
await this.requireWallet(recipient.id, currency.id);   // recipient must be able to receive
```

There is no `sourceWalletId` in `sendMoneySchema`, no `currencyCode` in `requestMoneySchema`, no rate lookup, no quote, no conversion, and no FX column on `payments` or `ledger_entries`. A transfer can only ever be NGN → NGN.

The infrastructure *anticipates* this and then stops short. `provider_capability` already declares `exchange_rate`; `ProviderResolverService.getProviderForCapability()` can already route it; the `payment_provider` enum already reserves a second rail for USD/GBP/EUR; `currencies` already seeds all four codes with an `is_active` gate. Everything is in place except the feature.

Meanwhile the PRD treats multi-currency as *the* differentiator — "Multi-Currency by Design", "conversion happens automatically and transparently, with the exchange rate always confirmed before any money moves" — and Flows 5 and 6 spell out rate-lock semantics precisely enough to implement directly:

- The sender picks a source wallet at send time; the rate locks **at the sender's confirmation**.
- For requests, the requester names the amount and currency they want to *receive*; the payer picks their own source wallet, and the rate locks **at the payer's confirmation, not when the request was created**.
- The requester sees a *non-binding* preview of the payer's likely cost while composing.

Proposed: `GET /fx/rates`, `POST /fx/quotes`, `GET /fx/quotes/{id}`, plus `sourceWalletId`/`quoteId` on send, `currencyCode` on request, and a body on `POST /payments/{id}/pay`. The quote object is what makes "the rate the user saw is the rate the ledger applied" auditable rather than merely intended.

### 4.2 Virtual cards — shipped 2026-08-27, on a different security model

This gap is closed. Thirteen operations shipped under `/cards`, backed by `cards` and `card_transfers` tables and an Anchor issuance path: issue, list, get, rename, reveal, reveal-PIN, freeze, unfreeze, terminate, fund, withdraw, transfer history and spend history.

**The shipped design differs from what this RFC proposed, and the difference is the interesting part.** The proposal assumed cards would be gated by the account step-up token, like every other money-adjacent action. The implementation gives **each card its own 4-digit PIN**, set at issuance:

| Action | Proposed gate | Shipped gate |
|---|---|---|
| Issue a card | step-up | step-up (unchanged) |
| Reveal PAN/CVV | step-up | **the card's PIN** |
| Unfreeze | step-up | **the card's PIN** |
| Terminate | step-up | **the card's PIN**, and refused while the card holds a balance |
| Fund / withdraw | not proposed | **the card's PIN** |
| Recover a forgotten card PIN | not proposed | step-up — the account PIN recovers the card PIN |
| Freeze | no gate | no gate (unchanged) |

Both designs keep freeze ungated, for the reason the proposal gave: a user reacting to a suspected compromise should never be slowed by a prompt. The per-card PIN is a stronger model than proposed — compromise of the account step-up alone does not expose a card's PAN — at the cost of one more secret for the user to remember, which is what `POST /cards/{cardId}/reveal-pin` exists to handle.

Two proposal details did **not** ship and remain open:

- **`reveal_ttl_seconds` is absent.** The PRD requires automatic re-masking after a fixed window; the shipped `CardSecrets` response carries no TTL, so each client must invent that window itself.
- **No issuer webhook.** `POST /webhooks/cards` is still proposed; card state changes are read by polling the partner rather than pushed.

### 4.3 Only one verification tier exists

The PRD defines two independent tiers — local (NGN) and international (USD/GBP/EUR) — each unlocking the wallets relevant to it. The codebase implements the local tier thoroughly: email verification, BVN lookup, BVN ownership proof by face or record, a NIN matched to the BVN, and the KYC profile. (The document-verification workflow run and its webhook were removed on 2026-11-06, §5.22.)

There is no international path. **Update 2026-11-06:** the second half of that gap is half closed. `GET /kyc/status` now answers what tier the user has reached and what is outstanding, for the **local** ladder (tier 0, 2 or 3, the steps done, what the next tier needs). It says nothing about an international tier or about which currencies a tier unlocks, so a client still cannot tell the user why USD is greyed out, and still discovers the currency gate by calling `POST /wallets` and reading `bvn_required` / `nin_required` / `kyc_profile_required` / `provider_not_implemented` back as *errors*.

Proposed: `GET /kyc/requirements?currency=` (ordered outstanding steps) and `POST /kyc/international/start`. The proposed `GET /kyc/status` (per-tier state and unlocked currencies) shipped in a narrower form and left the proposed file; the per-currency unlock is not covered by it.

### 4.4 Payments have no read path

`POST /payments/send`, `POST /payments/transfer` and `POST /payments/request` return a payment object exactly once. After that, the only handles on it are the `{id}` action routes. There is no `GET /payments` and no `GET /payments/{id}`.

The August direct-transfer work made this worse rather than better: `POST /payments/transfer` settles immediately and is idempotent on `idempotencyKey`, but with no read path a client that loses the response cannot confirm whether the transfer landed — its only recovery is to replay the same key and rely on the idempotent return. That works, but it means correctness now depends on the client having persisted a key it may never see again.

The consequences are concrete:

- A client that cold-starts, reinstalls, or drops the response cannot rediscover its pending sends and requests.
- The countdown the PRD explicitly requires — *"a visible countdown shows how long I have to respond before funds return to the sender"*, with *"escalating visual urgency in the final hour of the 24-hour window"* — cannot be rendered after a restart, because `expires_at` is unreachable.
- The `payment_card` message type carries only a `ref_id`. Resolving that reference to a payment is impossible.
- Push notifications for payment events give the client an id and nowhere to take it.

This is a small amount of work relative to its impact and is the highest value-per-line item in this RFC.

---

## 5. Smaller gaps worth naming

**No preview before confirmation.** PRD Flow 5 requires insufficient funds to be *"blocked with clear message **before** confirmation"*, and the sender to *"see the converted amount and exchange rate before confirming"*. Today the only way to discover either is to submit the real send — which means the user has already been prompted for their PIN and issued a step-up token. `POST /payments/send/preview` fixes the ordering.

**No bank directory or account resolution.** `POST /wallets/withdraw` requires a `bankCode`, but nothing tells the client what codes exist, so the mobile client must hard-code a NIP bank list that drifts. Worse, `account_resolution` is a *declared provider capability with no endpoint*: the account name is returned only in the withdrawal receipt, i.e. after the debit. A user cannot confirm who they are paying before paying them, which sits awkwardly against the PRD's "increased risk of fraud and payment mistakes" framing.

**No withdrawal status.** `POST /wallets/withdraw` returns `status: "pending"` and a reference; settlement arrives asynchronously on the partner webhook. Nothing lets the client ask what happened. The error path already tells users to quote a reference number to support — there is nowhere to look it up.

**No transaction detail.** PRD Flow 4 ends with "tap any transaction to see full detail". The list row *is* the full representation. There is no counterparty, fee breakdown, provider reference, or status timeline — which is also exactly what a dispute needs.

**No limits anywhere.** The PRD names "inconsistent user control across platforms" as a gap Beevia solves: "users want to set limits, get alerts, and control who they transact with. Most apps treat these as afterthoughts." No limit is surfaced or settable, so the client cannot pre-empt a limit rejection.

**No consent record.** §10.4 lists Consent Management as an MVP feature — revoking location, biometrics and translation independently, with dependent features disabled until consent is restored — and Phase 4 calls for consent logging and audit trails. There is no consent table, endpoint, or log.

**No dispute or support surface.** §7.4 tracks "Dispute Resolution Time — 90% within 72 hours" and "Financial Partner Escalations" as compliance KPIs, and §8.3 commits that a user is never told to contact the partner directly. Neither the promise nor the metric was instrumentable until support threads shipped on 2026-11-03 (§5.19), and partner escalation still is not.

**No deletion status — and, since 2026-08-06, nothing left to build it on.** `DELETE /users/me` returns `{ deleted: true }` synchronously, but partner-side deletion is asynchronous. Flow 8 explicitly requires that a partner delay surface as *"deletion in progress"*, "not a silent failure", and §7.4 tracks completion within 5 days.

> **Correction.** Every previous edition of this RFC closed this item by noting that "the `user_status` enum already has a `deleting` state with nothing reading it" — i.e. that the hard part was already done. **That is no longer true, and has not been since migration `0027` on 2026-08-06**, which renamed the value to `deactivated` and reassigned it to the admin deactivate path. `AccountDeletionService` writes `deleted` directly, so an account is never observably mid-deletion. The gap is therefore one step wider than this document has been reporting for roughly four weeks: the status this feature was going to read no longer exists, and a deletion-request record is now the more likely design.

> **Update 2026-12-04.** A deletion record now exists: `account_deletions` (`beevia-db-schema` #41, v0.0.60), written by `DELETE /users/me` since `beevia-api` #124. It records that a deletion happened, why, and the identity details to keep for 5 years. It is written in the same transaction that tombstones the account, so it still carries no in-progress state, and the only partner step (closing the cards) runs before it. The gap as stated stands: there is no `GET /users/me/deletion`, and nothing closes the deposit account at the banking partner (§5.30).

**No health probe.** `GET /` returns a static `"Hello World!"` and stays 200 with Postgres down. There is nothing for a load balancer or orchestrator to key on, against a 99.9% uptime objective.

**Translation is stateless only — and does not translate.** §8.1 requires opt-in translation "set per conversation **or globally**". `POST /translate` is a one-shot call with the target language supplied every time, so the preference lives only in client storage and does not survive reinstall or follow the user to a new device. There is also no supported-language list (so no validated picker) and no batch endpoint (so opening a thread with auto-translate on means one HTTP round trip per visible message). **On top of all of that, no provider is connected at all — see §5.5.**

~~**Message deletion is modelled but unreachable.**~~ **Closed 2026-08.** `DELETE /messages/{id}` shipped — see §5.2 below.

---

## 5A. Notes on the work that shipped this cycle

Design decisions worth recording, because each one constrains what can be built next. The list started as three notes on the ten endpoints that shipped in the 2026-08-05 cycle and has grown as later cycles added their own; each subsection is dated where it was added or revised.

### 5.1 `/upgrade/*` duplicates `/kyc/*` and should converge

The upgrade ladder is a near-copy of the KYC ladder with different entry conditions:

| Step | KYC path | Upgrade path |
|---|---|---|
| Email code | `POST /kyc/email` | `POST /upgrade/email` |
| Verify email | `POST /kyc/email/verify` | `POST /upgrade/email/verify` |
| BVN lookup | `POST /kyc/bvn` | `POST /upgrade/bvn` |
| Verify BVN | `POST /kyc/bvn/verify-ownership` | `POST /upgrade/bvn/**verify**` |
| Profile | `POST /kyc/profile` | `POST /upgrade/profile` |
| Progress | *(none)* | `GET /upgrade/status` |

The separation is defensible — entry conditions, resumability and error codes genuinely differ (`onboarding_incomplete`, `already_upgraded`), and the upgrade profile omits `email` and makes `gender` optional. But three things are worth flagging:

1. **The verify step has a different path segment** (`/verify` vs `/verify-ownership`) for identical semantics and an identical request schema. That is a gratuitous difference a client author will trip on.
2. **`phone` as a BVN ownership method is still accepted by both schemas and implemented by neither**, returning `method_unavailable` at runtime. The same defect is now duplicated.
3. **`GET /upgrade/status` is the progress endpoint this RFC asked for** (§7.4, `GET /kyc/status`) — but scoped only to the upgrade path, so a user who chose `chat_banking` at signup still has no way to query verification progress. Two endpoints answering "how far through verification am I?" for two cohorts is worse than one answering it for both.

**Recommendation:** keep the distinct entry points, but converge the ladder onto one set of step routes and one status endpoint that reports for either cohort.

**Update 2026-09-01 — the ladders have now diverged further, in a way that argues the same point.** `POST /upgrade/profile` gained a precondition the KYC profile does not have: the BVN must already be verified, or the call fails `400 bvn_required`. The fix is correct — provisioning is enqueued from the profile step, so accepting a profile on an unverified BVN returned a 200 that looked like a completed upgrade while no account was ever opened. But it now exists on one of the two ladders only, and `POST /kyc/profile` still has no equivalent guard. Both schemas were also widened the same day to accept `gender` case-insensitively (`Male` → `male`), which is the second correction applied twice because the code is duplicated. Converging the ladder would have made both of these one change instead of two.

**Update 2026-09-02 — still one-sided, and the class of bug it fixed has reappeared one layer down.** `POST /kyc/profile` was checked again today and still accepts a profile on an unverified BVN, still returns 200, and still leaves `maybeProvision()` to no-op. Second consecutive edition reporting it; the fix is a five-line copy of a guard already written on the other ladder.

Separately, today's provisioning work introduced a *new* silent-success path of exactly the same shape, and it is worth understanding as a category rather than an incident. `WalletProvisioningService` now refuses to connect an Anchor customer that another Beevia user already holds, throwing `400 anchor_customer_claimed` — the right guard, and it protects a real invariant (two users sharing one Anchor deposit account would mix funds). But **it throws inside the queued provisioning job, not inside the request.** `maybeProvision()` only ever enqueues. So a user whose BVN is already linked to another account gets a `200` from `/upgrade/profile`, sees a completed upgrade, and never receives a wallet — and no client-visible error is produced at any point, because the failure happens after the response was sent.

This is not an argument against the guard. It is an argument that **the enqueue boundary is where this API keeps losing errors**: three distinct silent-200s have now been found on the same seam in two days. Nothing surfaces a failed provisioning job to the user. The durable fix is a readable provisioning state on the user — the `GET /upgrade/status` endpoint (§5.1.3) is the obvious place — carrying `failed` and a reason, so the client can say *"we could not open your account, and here is why"* rather than showing a finished upgrade with nothing behind it. That is more valuable than either individual guard.

One further note on today's changes: `anchor_customer_claimed` **replaces** `bvn_registered_elsewhere`, the code the 2026-09-01 report named. That code existed for one day and never appeared in any spec. The new guard also has different semantics — it gates on whether another *Beevia user* already claims the Anchor customer, not on whether the customer's name matches — which is the better invariant, since Anchor's own customer names are frequently test data.

### 5.2 Message deletion is sender-only in both modes — and the reason is a schema limit

The implementation notes it plainly: `deleted_for` is a *single scope on the message row*, not a per-user flag, so a recipient hiding a message has nowhere to record that. Rather than fake it, the route returns 403 to a non-sender in both modes.

That is the right call — a no-op that returns 200 would be worse. But it means **"delete for me" is unavailable to the person most likely to want it**: the recipient of an unwanted message. Making that work needs a per-user table (or a `deleted_for_user_ids` array), not a new endpoint. Worth deciding deliberately rather than inheriting the current shape by default.

Note also the query parameter is `?forEveryone=true`, whereas this RFC had proposed `?scope=sender|everyone`. The shipped form is fine; `openapi.yaml` documents the real one.

**Update 2026-11-16 — resolved the way this section suggested.** `beevia-db-schema` 0.0.55 added a per-user `message_hides` table and `beevia-api` #112 moved "delete for me" onto it: any member can now hide any message for themselves. "Delete for everyone" stays sender-only. See §5.28.

### 5.3 The contact profile's relationship-scoped `phone` is good design

`GET /users/{id}` now returns `phone` **only** when the caller and target already share a 1:1 conversation, or the caller is viewing themselves. The reasoning in the source is exactly right: any authenticated caller can pass an arbitrary id or handle, so returning it unconditionally would turn the endpoint into a number-harvesting tool.

This is the kind of thinking §4 of `suggestions.md` asks for elsewhere — worth naming because it should be the template for the proposed admin and support surfaces, where the same temptation exists at greater scale.

**Update 2026-09-03 — the same reasoning was applied again, correctly, and it changed a response shape.** `POST /contacts/sync` and `GET /contacts` now return the peer's `path` (`chat_only` | `chat_banking`) on the user object, so the client can grey out "send money" against a chat-only contact instead of discovering the restriction at submit time. The field was deliberately **not** added to the shared lean projection: search, phone lookup and the block list still return `PublicProfile` without it, because those routes accept an arbitrary handle or number and would otherwise let an enumerator harvest account attributes. A contact is a relationship the caller already had, so the disclosure is bounded by their own address book.

The spec now carries this as a distinct `ContactUserProfile` (`PublicProfile` + `path`), mirroring the code's own split rather than widening `PublicProfile` for every consumer. Note the name collision to watch: `ContactProfile` is the richer single-user shape from `GET /users/{id}`; `ContactUserProfile` is the peer inside a contact row.

**This is a contract change with no route change, which is the class of drift the daily audit cannot see** — the same class as the five `beevia-admin-api` corrections recorded on 2026-09-02. It was caught by reading the commit, not by the check. That remains the argument for having both services publish their generated OpenAPI documents.

### 5.5 `POST /translate` has never translated anything

**Recorded 2026-09-03, and it corrects an impression every previous revision of this document has left.** `TranslateModule` binds `TRANSLATE_PORT` unconditionally to `StubTranslateAdapter`, whose entire behaviour is to return the submitted text unchanged with `from` resolved to `auto`. No provider adapter exists anywhere in the repository, and there is no environment switch — the module has looked exactly like this since its only commit, `feat(translate): add translate module`, on 2026-07-10.

Contrast `NotificationsModule`, which uses the same port/adapter shape but selects a real FCM adapter when `FCM_SERVICE_ACCOUNT` parses and falls back to a stub otherwise. That is the pattern this module needs; connecting a provider here is currently a code change rather than configuration.

Nothing about the route is wrong: the contract, validation, envelope and the deliberate statelessness (ADR-0004) are all real and stable to build a client against. What is wrong is reading "`POST /translate` is live" — which this document, `openapi.yaml` and every status report have said since July — as "the product can translate a message". It cannot, and the distinction matters now because the sprint that started on 2026-09-03 is a translation sprint whose client-side stories assume a working engine underneath.

The implemented spec now states this plainly on the operation.

#### 5.5a Correction, 2026-09-08 — the sequencing conclusion above was wrong

**This section previously ended: "connecting a real provider is a prerequisite for the translation sprint, and it is not on the board."** It is not a prerequisite, and the reason is on the board — it was simply not read.

Sprint 0901's foundation story, `BVA-I228` *On-Device Translation Engine Integration*, states the design in its own acceptance criteria: *"a working on-device translation capability, so chat messages can be translated without any message content leaving the user's phone"*, integrating **iOS's native Translation framework and Android's ML Kit Translation behind one unified internal service**, for English (UK/US), French, Spanish and Mandarin, including on-device model download and offline fallback.

That is a different architecture from the one this document assumed, and it is the **right** one for this product. Server-side translation of chat requires plaintext at the server, which is precisely what E2EE forbids — the same constraint that makes the admin API's content-moderation module unbuildable (`admin-api-rfc.md` §5.1). A server-side translation provider would have been a hole in the product's central privacy claim. The team appears to have reached that conclusion; nothing in writing records it, which is why this document reached the opposite one.

Three consequences follow, and the third needs a decision rather than an edit:

1. **`POST /translate`'s stub is no longer on the critical path** for chat. It remains a live route returning its input unchanged, which is still a trap for any *other* caller, so §6.8's marker stays.
2. **Preference storage is unaffected and is now board-backed.** `BVA-I230`/`BVA-I231` (*Language Preference Storage, App-Wide & Per-Conversation*) is exactly §7.7's `/users/me/translation` and `/conversations/{id}/translation`. Those three proposed operations are still needed — a client-side engine still needs a server-side preference that survives reinstall.
3. **`GET /translate/languages` and `POST /translate/batch` are probably obsolete.** Both exist to serve a server-side engine: the language list is the provider's, and batching exists to avoid one HTTP round trip per visible message. On-device translation has no round trip to batch and its language list is the platform framework's, not the server's. They are **annotated, not deleted**, in `openapi.proposed.yaml` — nothing is built either way, no decision is recorded, and retiring a proposal on inference is how a spec starts lying in the other direction. **This is an open question for the owner**, not a finding.

Separately, `BVA-I244`/`BVA-I245` (*Static Backend-Originated Text Localization*) is a genuinely server-side translation requirement that no proposed operation covers: push-notification bodies, OTP and transaction messages rendered from per-user language preference. That is string bundles and template selection, not a translation API, and it should not be conflated with §7.7.

#### 5.5b Preference storage shipped, 2026-09-10 — and one requirement did not come with it

`BVA-I231` merged as `a08bf13`, with the schema in `beevia-db-schema` v0.0.30. Point 2 of §5.5a — "preference storage is unaffected and is now board-backed" — is now built, and it is the first code in this workstream: six operations under `/translate/preferences`, an app-wide language on `users`, and per-conversation overrides in their own table.

**Three things it does better than the proposal it replaces**, all worth keeping when the client is written against it:

1. **Precedence is returned, not recomputed.** Every conversation response carries `override`, `app_wide` and a `source` naming the winner. No client re-implements the rule, so no client can implement it differently.
2. **A derived default is never persisted.** With no explicit choice, the answer comes from `Accept-Language` (or `?deviceLanguage`, which wins), and reading it does not write it. `is_explicit` distinguishes "you chose this" from "we guessed", so a later OS language change is still honoured and a picker does not show a phantom selection. `es-MX` collapses to `es`, `en-AU` to `en-US`, and a quality-ordered header is walked in order — a device's second choice beats the fallback.
3. **Clearing an override is expressible.** `language: null`, or `DELETE`, and `language` is *required* — so an empty body is a `400` rather than a silent clear.

**What did not ship is the PRD's actual requirement.** §8.1 asks for translation that is *"opt-in, set per conversation or globally"*. What shipped stores a **target language**, and nothing else. There is no `enabled` flag at either scope — the proposal had one at both — so the server always resolves *some* language and there is no way to say "do not auto-translate this thread". `is_explicit` is not that flag; it says the user picked a language, not that they want translation on.

So the opt-in half of an opt-in feature still lives only in client storage, which is the exact problem `/users/me/translation` was proposed to solve. **The fix is small and the route now exists**: add `enabled` to `AppWideLanguage` and a nullable `enabled` to the conversation override, alongside `language`. Doing it before the mobile client is written against these routes costs a migration; doing it after costs a contract change.

The consent gate the proposal also described (`translation` scope) remains unbuildable — consent management is still entirely absent (§1).

### 5.6 `POST /webhooks/anchor` acknowledged every real delivery without processing it

**Recorded 2026-09-04, from the fix that landed on 2026-09-03** (`fix(webhooks): process real Anchor deliveries`). Anchor's real webhooks arrive as `{ id, type, attributes, relationships }` at the top level; its test probes wrap the same object under `data`. The handler read everything from `payload.data`, so a real delivery produced no `type`, hit the unknown-type guard, and returned `200` without doing anything. The commit message reports the event inbox confirming it: **only wrapped test probes were ever recorded.**

The window is the endpoint's whole life — introduced 2026-06-28, fixed 2026-09-03, roughly **sixty-seven days**. Everything downstream of the callback was affected: deposit crediting, payout settlement, virtual-account linking, and card events.

Three things make this worth more than a changelog line.

**It is the exact failure mode this document keeps naming, on the highest-stakes route in the API.** A `200` that means "received" and never "processed" cannot distinguish a handled event from a silently dropped one, and here the two were indistinguishable for two months. §4 already argues that failed provisioning surfaces nowhere; this is the same absence one layer down, on money settlement.

**Tests did not and could not catch it**, because the fixtures were built from the same wrapped shape the probes send. The bug lived in the gap between the provider's documented example and its actual delivery, which is precisely where integration tests written from the documentation cannot reach. The fix adds fixtures in both shapes.

**It bounds what the ledger can be trusted to contain.** Any reasoning about deposits or payouts settling before 2026-09-03 should assume the webhook path contributed nothing, and reconciliation runs over that period will surface it as real discrepancies rather than tooling noise — which is the correct outcome, and worth expecting rather than discovering.

### 5.7 Payouts now source from a pooled FBO account

`feat(treasury): sweep deposits to the pool + fund payouts from it` (2026-09-04) moves NGN payouts to draw on a pooled For-Benefit-Of account rather than the paying user's own virtual account, and sweeps each credited deposit from the user's VBA into that pool via an instant Anchor `BookTransfer`. The motivation is sound and specific: a user can withdraw money the ledger says they own even when it physically landed in another customer's VBA.

**No HTTP contract changes**, which is why the audit sees nothing — the whole change is behavioural, behind `POST /wallets/payout` and the deposit webhook.

Two properties worth recording:

- **It is off until configured.** Both behaviours are guarded on `ANCHOR_POOL_ACCOUNT_ID`; unset, payouts still draw on the VBA and no sweep runs. The rollout is therefore a config change, not a deploy, which also means the "before" and "after" states can coexist across environments.
- **A failed sweep is deliberately non-fatal.** The money is already safe in the VBA and the ledger is already credited, so a sweep failure alerts (`deposit_sweep_failed`) and defers to reconciliation rather than failing the deposit. That is the right trade, and it makes the aggregate reconciliation endpoint load-bearing rather than merely informational.

The interaction to watch is cross-service: the admin API's per-user reconciliation compares a user's wallet balance against the balance on *their own* Anchor account, which sweeping empties. See `admin-api-rfc.md` §3.10 — the two commits landed within half an hour of each other in different repositories.

### 5.8 The self view now carries `email`, and it is absent rather than null (2026-09-16)

`feat(auth): return the user's email when they have one` adds an optional `email` to `PublicUser`, the shape behind `GET /auth/me`, `POST /auth/otp/verify` and `POST /auth/pin`. **No operation was added or removed** — the surface stays at 137 — so the route-level audit sees nothing; `openapi.yaml`'s `User` schema was updated in place.

The one thing a client author has to know: **the key is omitted when there is no email, not set to `null`.** Every other optional field on this schema (`first_name`, `last_name`, `path`) is nullable, so `email` is the sole field on the self view where `'email' in user` and `user.email !== null` disagree. An empty stored value is folded into "none", so a blank string can never arrive as a value. Chat-only accounts routinely have no email, making the absent case the common one rather than an edge.

The choice itself is defensible — one less state to tell apart — but it is an inconsistency inside a single schema, and this API's main virtue so far has been that its conventions do not have exceptions. Worth either widening to the other blanks or narrowing this one, rather than leaving one field with its own rule.

---

### 5.9 Reporting a conversation now carries evidence and a block, and the client has not caught up (2026-09-17)

`feat(chat): carry disclosed messages and an optional block on a report` widens `POST /conversations/{id}/report` and the `conversation.report` socket command. **No operation was added or removed** — the surface stays at 137 — so the route-level audit sees nothing; `openapi.yaml`'s `ReportConversationRequest` was updated in place and a `ReportedMessage` schema added.

The body was `{ reason? }`. It is now `{ reason?, messages: ReportedMessage[] (≤20, default []), blockContact: boolean (default false) }`. Both new fields default, so **every existing caller keeps working unchanged** — which is the only reason this is a widening rather than a break.

**This is the consumer half of Option B in `admin-api-rfc.md` §5.1, and it does not weaken E2EE.** The messages arrive as plaintext the reporter can already read on their own device and chose to hand over; nothing is decrypted server-side, and nothing is captured from a conversation nobody reported. Four implementation choices do the load-bearing work:

- **Report, evidence and block commit in one transaction.** A block that outlived a failed report would leave someone silently muted with nothing written down to explain why; a report whose evidence half-landed is worse than one with none. The block is written inline rather than through `UsersService.block` specifically so it can share that transaction, with the same idempotent guard — so reporting the same person twice does not fail on a block that already exists.
- **`message_count` is stored on the report, not derived from the rows.** A message deleted later cannot quietly change what the reporter consented to disclose.
- **Ordinal is the submitted position, not `sentAt`.** `sentAt` is optional and several messages can share one, so it cannot order an exchange a moderator has to read.
- **`blockContact` on a group is refused (`block_requires_direct`)**, not guessed at and not silently dropped. There is no single contact to block, and ignoring the toggle would leave the reporter believing they had blocked someone they had not. Note the consequence for a client author: the *whole report* is rejected, so a group report must not send the flag at all rather than sending `true` and ignoring the error.

**The gap worth naming: the Flutter client has not shipped its half.** As of 2026-09-18 `chat_service.dart` still posts `data: {"reason": reason}` — no `messages`, no `blockContact` — on `main` and on the unmerged `BVA-I239` branch alike. The board item for the client side (`BVA-I254`, "Update Report Sheet, Add Message Count, Build Confirmation") is in REVIEW/QA. So the server accepts up to 20 disclosed messages, the admin queue is built to display them, and every report filed by today's app arrives with `message_count: 0` and an empty `messages` array. The capability exists end-to-end on the server and nowhere on the device that is supposed to originate the consent.

### 5.10 Phone numbers are now parsed rather than pattern-matched, and the inbox gained ordering rules (2026-09-25)

Two merges on 24 September — `feat/contact-sync-normalisation` (#56) and the two inbox fixes (#53, #54) — changed the contract of **nine operations without adding, removing or renaming one**. The surface stays at 137, so the route-level audit reports `beevia-api` clean; `openapi.yaml` was updated in place. Third consecutive cycle in which the most consequential change was invisible to a route diff (`suggestions.md` §5.4).

**1. A phone may now be typed the way people actually type it.** `POST /auth/register`, `/auth/otp/request`, `/auth/otp/verify`, `/auth/login`, `/users/lookup` and `/contacts/sync` previously required strict E.164. They now accept a local/national form (`08089421407`) alongside `+2348012345678`, and each grew an optional `countryCode` region hint; where it is omitted the caller's own account country is used. Normalisation happens in the schema, at object level, so a handler never sees an unnormalised number. A new `TypedPhone` schema models the input; responses continue to return the canonical `Phone`.

This is a data-integrity fix, not a convenience feature. The retired regex `^\+[1-9]\d{6,14}$` accepted `+23408089421407` — a national-format number with its trunk `0` pasted after the country code — which E.164 says is the same person as `+2348089421407`. A unique index on the string stored both. `src/common/phone.util.ts` now delegates to `libphonenumber-js` and repairs that specific shape explicitly. See `suggestions.md` §5.2, closed by this change.

**The one route left out is the one that moves money.** `payments.dto.ts` still declares its own `z.string().trim().min(6).max(20)` and imports nothing from `phone.util.ts`, so `POST /payments/send` and `POST /payments/request` are now the only phone inputs in the service that are neither validated nor normalised — and a payer who types a local number there gets no resolution. Both fields carry the looseness as a `description` in `openapi.yaml` so no client is misled. `suggestions.md` §3.6, escalated.

**2. `GET /conversations` has listing rules that were never written down.** A direct conversation is now listed only once a message has been sent in it — creating one does not put it in the inbox — while groups are listed from the moment the caller is added. A client must therefore navigate off the create response rather than waiting for the list to catch up. Rows are ordered by a new `last_message_at`, and `last_message` is `null` in three distinct cases: the previewed message was deleted for everyone, the caller deleted it for themselves, or it sits at or below the caller's `cleared_seq`. `last_message_at` deliberately survives that deletion so a row keeps its place rather than falling to the bottom of the inbox.

**3. Three response fields the server had always sent were missing from the spec.** `last_message_at` is new; `hidden_at` and `cleared_seq` are not — `conversations.service.ts` has been returning both on every conversation row, and `openapi.yaml`'s `Conversation` schema never listed them. All three are now documented. A client that generated its models from the spec has never had access to the clear-chat watermark the API was already sending it.

### 5.11 Escrowed send reaches the socket — and the client has been bypassing escrow (2026-09-28)

`beevia-api` #57 (`feat/ws-payment-send`, merged 25 September) added two socket commands, `payment.step_up` and `payment.send` (§6.9). **No REST route was added, removed or renamed**, so the route-level audit is clean for the fourth consecutive cycle in which the day's most consequential change was not a route. `openapi.yaml` was updated in its prose only — the Transports section, `POST /auth/step-up` and `POST /payments/send` — because the file does not model socket commands.

**1. The PIN gate now lives on the connection for socket spends.** ADR-0003's step-up token is an HTTP header; the gateway previously excluded every debiting command for that reason. The token is now presented once per socket and arms it until the token's *own* expiry — not refreshed by activity, not shared with a second connection. Verification moved into `TokenService.verifyStepUp`, which `StepUpGuard` also calls, so the header and socket paths cannot drift. This is a sound shape. One property to keep in mind: an armed socket may spend repeatedly until expiry (default 5 minutes), where the header path requires the token on every request — equivalent in practice while the TTL stays short.

**2. The reason for the change is a product finding, not a transport one.** The commit records that all six sends on production went through `POST /payments/transfer`, which credits the recipient immediately with no accept step and no 24-hour return. That is the endpoint the mobile client's in-chat Send posts to (`wallet_service.dart`, `walletTransferUrl`). The escrowed path — the PRD's *Transfer Acceptance & Escrow* (§10.2; Flow 5; §11 Phase 3, "universal transfer acceptance and escrow mechanic") — has existed on the server since the payments module shipped and **has never been used by a real payment**. Previous revisions of this RFC and the status reports described the client's use of `/payments/transfer` as expected; it is not what the PRD asks a chat send to do.

**3. The client work to use it exists, on an unmerged branch.** `beevia-mobile` `origin/update-fixes` (2 commits, 24 and 27 September) wires `payment.step_up` → `payment.send` from the chat send flow. Until it merges, `main` still bypasses escrow.

**4. The new door inherits the one unparsed phone field.** `payment.send` reuses `sendMoneySchema`, whose `recipientPhone` is still `z.string().trim().min(6).max(20)` rather than `phone.util.ts` (§5.10). The socket command that finally exposes escrow to the client is therefore also the newest caller of the only un-normalised phone input in the service. `suggestions.md` §3.6.

**5. The same client branch assumes a server feature that does not exist.** `update-fixes` posts `{ "method": "biometric" }` to `POST /auth/step-up` and edits its vendored `api-docs/openapi.yaml` to declare that body. The server's `stepUpSchema` is `z.object({ pin })`; the request fails validation. The client's mock server accepts it, so the client's contract test passes. See `suggestions.md` §5.11 — this is a design decision, not a missing line, because a step-up minted on a client's word that a biometric prompt succeeded carries no factor the server can verify.

### 5.12 `X-Device-Id` is now required on six chat routes — and the client does not send it on two (2026-09-30)

`beevia-api` #60 (`feat/require-device-id`, `f1d5a40`, merged 30 September 02:55 UTC) changed the contract of **six operations without adding, removing or renaming one**: `POST /conversations`, `GET /conversations`, `GET /conversations/{id}`, `GET` and `POST /conversations/{id}/messages`, and `POST /messages/{id}/receipts`. The surface stays at 137, so the route-level audit is clean for the fifth cycle running in which the most consequential change was not a route. `openapi.yaml` was updated in place: `DeviceIdHeader` is now `required: true`, the three reads that lacked it gained a `400`, and `MessageHistory` gained `unresolved`.

**1. The change is right.** Without the header the server fell back to a message's own `ciphertext`, which is `null` for every 1:1 envelope send, so a request succeeded with rows nobody could decrypt and rendered as an empty chat. Success and total failure looked identical. A new `@DeviceId()` decorator now rejects a missing or blank header with `400 device_id_required`, and `sync` reports how many returned messages it could not resolve an envelope for (`unresolved`), logging when it is non-zero. The commit says plainly that this is deliberately strict: a caller with no registered device now gets a `400` from the conversation list.

**2. The mobile client does not send the header on two of the six.** Checked at `beevia-mobile` `origin/main` and `origin/update-fixes`:

| Route | `main` | `update-fixes` |
|---|---|---|
| `GET /conversations/{id}/messages` | sends it | sends it |
| `GET /conversations` (the inbox) | **no header** | sends it when a device id is known (`edcadef`, 29 Sep) |
| `POST /conversations` (start a chat) | **no header** | **no header** |

Messages and receipts are sent over the socket, which carries `X-Device-Id` in its handshake. So once #60 is deployed, a `main` build's inbox fails with `400`, and **starting a new direct chat fails on both branches**. The client's mock server does not enforce the header, so no client test notices. The fix is one line in `chat_service.dart`'s `createConversation`, and merging `update-fixes` covers the inbox.

**Update 2026-10-02.** `update-fixes` merged as `beevia-mobile` PR #42 (30 Sep 15:45 UTC), so the inbox on `main` now sends the header when a device id is known (`chat_service.dart:34`). `createConversation` on `main` still sends none (`chat_service.dart:204–206`). A fix is on the unmerged `origin/BVA-I317` branch (`03a3035`, 2 Oct): it makes `deviceId` a required parameter on both `fetchConversations` and `createConversation`, and the provider resolves it before the call. One route of the six is still uncovered on `main`.

**Update 2026-10-07: closed on the client.** `BVA-I317` merged as `beevia-mobile` PR #43 (7 Oct 10:23 UTC). On `origin/main`, `createConversation` now takes a required `deviceId` and sends `X-Device-Id` (`chat_service.dart:212`), as do the inbox (`:34`) and the message-history fetch (`:69`); the socket handshake carries it too (`socket_manager.dart:76`). All six routes #60 guards are now covered by `main`. The mock server still does not enforce the header, so a regression would not be caught by the client's tests.

### 5.13 Push payloads are implemented but not documented, so the client opens Home on every tap (2026-10-08)

`beevia-mobile` PR #44 (`BVA-I306`, merged 8 Oct 10:38 UTC) wires the client to the push surface: FCM permission on first Home load, `POST /notifications/token` on every socket connect and on token refresh, and `DELETE /notifications/token` on logout. Both request bodies match `RegisterTokenRequest` and `ClearTokenRequest` exactly. On a tap, though, the client always opens Home. Its own comment says why: *"A push payload's `data` shape isn't documented anywhere in `api-docs/openapi.yaml`, so this deliberately doesn't try to deep-link."*

That is accurate. OpenAPI describes HTTP operations, and the push `data` map is not one, so it appears in neither spec. The server has a stable shape (`notification.service.ts`, `PushMessage.data` is `Record<string, string>`):

| `data.kind` | Other `data` keys | Preference category | Sent from |
|---|---|---|---|
| `chat.message` | `conversationId`, `messageId`, `type`, `senderUserId` | `messages` | `messages.service.ts`, `contact-change.service.ts` |
| `call.incoming` | `callId`, `conversationId`, `callKind` (`audio`/`video`); since #74 (19 Oct) also `callerName`, `callerAvatar` (`''` when none), and **silent** (no `notification` block) | `voiceCalls` / `videoCalls` | `calls.service.ts` |
| `payment.update` | `paymentId`, `event` (`received`, `transferred`, `accepted`, `declined`, `requested`, `paid`, `cancelled`, `returned`) | `moneyReceived` / `moneySent` / `moneyRequests` by event | `payment.service.ts` |
| `security.alert` | none | `securityAlerts` | `devices.service.ts` |
| `system.test` | none | `productUpdates` | `POST /notifications/test` |

Every push also carries a visible `notification` block. Chat pushes are content-free (*"New message"*), as E2EE requires. The transport is FCM only when `FCM_SERVICE_ACCOUNT` is set, and the stub otherwise. Whether production sets it cannot be seen from here. A second, older module (`messaging/push`, CH-19 wake-ups) is still hard-wired to `StubPushAdapter`.

Two gaps follow for sprint 0902:

- **`BVA-I307` (deep links) needs this table, not new server work.** It should be written down where the client reads its contract. That could be a `PushData` schema under `components` in `openapi.yaml`, which is valid OpenAPI without a path, or a page in `beevia-api/docs/`.
- **`BVA-I310`'s reminders have no `event` value.** The item asks for a pending-transfer reminder at +12 h and −1 h. No such event exists, and nothing schedules one. `returned` covers the auto-refund.

**Update 2026-10-09.** Both points moved on the server. `beevia-api` #65 (8 Oct) adds **`payment.update` with `event: reminder`**: two nudges inside the 24 h hold, at half the TTL and one hour before it ends, to whoever still has to act. They ride the escrow-expiry queue and stay silent once the payment is resolved. The two pushes are byte-identical; the stage reaches only the dedupe key. The preference category depends on the payment, not the event: `moneyReceived` for a send awaiting acceptance, `moneyRequests` for an unpaid request. #64 narrows new-message suppression from "user has any socket" to "user has *this* conversation's room joined", which was the cause of missed message pushes for a backgrounded app. #68 restores `beevia-api/docs/money-in-chat.md` with a push section listing every payment event, its recipient and its switch. That is the first place in the service repo where the client can read part of this contract. The `chat.message` and `call.incoming` keys are still documented only in the table above. The client handles none of the new event yet: every tap still opens Home.

**Update 2026-10-14.** `beevia-api` #71 (`feat/wallet-activity-notifications`, merged 13 Oct 17:43 UTC) adds a sixth kind:

| `data.kind` | Other `data` keys | Preference category | Sent from |
|---|---|---|---|
| `wallet.update` | `event` (`topupSucceeded`, `topupFailed`, `depositReceived`, `withdrawalCompleted`, `withdrawalFailed`, `cardFunded`, `cardFundingFailed`, `cardWithdrawn`, `cardWithdrawalFailed`), `reference` | `walletActivity` | `topup.service.ts`, `anchor-webhook.service.ts`, `bank-transfer.service.ts`, `card-funding.service.ts` |

The hooks sit where the webhook, the client's status poll and the reconciliation sweep converge, behind each row's existing terminal-state guard, and the push dedupe key is `reference:event`. A failure push ("the money is back in your wallet") is sent only when the ledger reversal succeeded. **`walletActivity` is off by default**, so a user who never opens the settings screen gets none of the nine, including a failed payout. That is a product decision worth making explicitly. Note also that the `amount` string is `NGN 2500.00` (`toFixed(2)`), not the `NGN 2,500.00` the code comment shows.

**Correction (2026-10-14): `NotificationPreferences` in `openapi.yaml` had been wrong since 5 Aug.** It listed five categories (`chat`, `calls`, `payments`, `security`, `system`) that the server dropped on 4 Aug, the day before the spec was written. The real contract is nine categories plus tone and feedback settings: camelCase on `PATCH`, snake_case in the response. The route-level audit cannot see a schema mismatch, so it stayed clean throughout. The spec now carries `NotificationPreferences` (response) and `UpdateNotificationPreferencesRequest` (request). `beevia-mobile` was never affected: its settings screen (`lib/features/settings/screens/notifications/notifications.dart`, on `main` since July) sends and reads exactly the server's fields.

**Update 2026-10-15: the client routes taps by `data.kind` on a branch.** `origin/BVA-I316` `d507fe4` (unmerged; sprint 0902 `BVA-I307`) replaces "always open Home" with a switch on the table above. `chat.message` opens the conversation named by `conversationId`, refetching the list once if it is not loaded. `payment.update` and `wallet.update` open Home on the Wallet tab. `security.alert` opens Settings, and anything else opens Home. Foreground pushes now carry their `data` as the local notification's payload, so those taps route too. The keys it reads match the server's exactly. It does not use `paymentId`, `event` or `reference`, so a payment push lands on the wallet rather than on that payment. On `main`, every tap still opens Home.

**Update 2026-10-16.** `beevia-api` #72 (`fix/call-push-reliability-and-end-signal`, merged 15 Oct 15:46 UTC) adds a seventh kind and changes when `call.incoming` is sent:

| `data.kind` | Other `data` keys | Preference category | Sent from |
|---|---|---|---|
| `call.ended` | `callId`, `conversationId`, `callKind`, `status` (`ended`, `declined`, `missed`) | **none**: sent even when `voiceCalls`/`videoCalls` is off | `calls.service.ts` (`decline`, `end`, `endFromProviderEvent`) |

`call.ended` is the first **silent** push: no `notification` block, so `FcmPushAdapter` sends it with `contentAvailable` on iOS (still at `apns-priority: 10`) and nothing is displayed. It goes to every member of the conversation, including whoever ended the call. `call.incoming` is no longer gated on `isUserOnline`, so a member with a live socket now gets the socket event **and** the push. The push dedupe keys are now `<callId>:incoming` and `<callId>:ended`. `beevia-api/docs/mobile-chat-integration.md` now documents both call pushes, so the `call.incoming` keys are no longer recorded only in this table. The client consequences are in §5.15.


### 5.14 The Activity feed shows how to preview E2EE content without reading it (2026-10-09)

`beevia-api` #66 (`feat/activity-feed`, merged 8 Oct 15:57 UTC) adds `GET /activity` and `GET /activity/unattended-count` for sprint 0902's `BVA-I315`. The feed merges conversations, calls and payments, newest first. Each row carries everything it renders: the counterpart (`PublicProfile`), a typed preview, `requires_attention` and a `conversation_id` to navigate to.

Three design choices are worth recording:

- **The chat preview is ciphertext for the calling device**, resolved through `X-Device-Id` exactly as `GET /conversations` does. The ticket asked for "last message text". The 6–8 Oct status reports read that as server-side plaintext, which E2EE rules out. The implementation meets it without the server reading anything: the client decrypts the preview it already holds keys for. `search` matches only the counterpart's name and a payment note, and the operation description says so.
- **Keyset pagination, not pages.** The feed merges three sources, so an offset would skip rows as activity arrives. `next_cursor` is an opaque `base64url(timestamp|id)`. A cursor that does not decode is a `400 invalid_cursor`. This is the first keyset-paginated list in the API; §2.7 still describes page/limit as the convention.
- **`unattended_count` ignores `filter`, `search` and the page.** It drives the bottom-nav badge and has its own cheap route.

Production showed the first defect within a day. A literal `{{device_id}}` (an unresolved Postman variable) reached the uuid cast and returned `500`. #69 (9 Oct) now rejects any non-UUID `X-Device-Id` with `400 device_id_invalid`, separate from `device_id_required`. That applies to all seven routes that take the header, not just the feed. `openapi.yaml`'s `DeviceIdHeader` was updated in place. No client calls either route yet. `beevia-mobile` has no Activity screen on `main`, and `BVA-I316` is In progress.

**Update 2026-10-13.** The client side exists on the unmerged `origin/BVA-I316` branch (`2aba47a`, 12 Oct). `ActivityService` calls `GET /activity` with `X-Device-Id` and `cursor`/`limit`, and its model reads the documented `ActivityFeed`/`ActivityItem` fields. Two differences from the contract are worth knowing. **`filter` and `search` run on the client** over pages already loaded, so a search cannot find anything older than the last page fetched. The server supports both parameters. **The unattended badge comes from the feed response,** not from `GET /activity/unattended-count`, so the badge refreshes only when the feed does.

**Update 2026-10-20.** Three changes, two server and one client. `beevia-api` #73 (`fa392e4`, 19 Oct) adds the **`activity.updated` socket event**, emitted to the user's own room on every chat, call or payment write the feed draws on. It carries `changedType` (`chat`/`call`/`payment`) and the recomputed `unattendedCount`, and deliberately not the `ActivityItem`, so the feed keeps one assembly path. It is skipped for users with no socket. `openapi.yaml`'s two Activity operations now say so. #73's second commit (`2646484`) fixes payment rows: every one was built with `conversation_id: null`, so the client had nowhere to route a money request. The row now carries the conversation its `payment_card` message was posted into, via an unindexed scan of `messages.ref_id` (a partial index is marked TODO for `beevia-db-schema`). The spec already described this behaviour, so it needed no edit. On the client, `BVA-I316` **merged to `main`** as `beevia-mobile` PR #49 (19 Oct 14:30 UTC). The two differences noted on 13 Oct (client-side `filter`/`search`, badge from the feed) are now on `main`. **No client code subscribes to `activity.updated`**, so the badge still refreshes only with the feed.

### 5.15 CallKit needs a push the server cannot send, and a second token slot the device row does not have (2026-10-13)

`beevia-mobile` `origin/BVA-I316` (`500cdc6`, 13 Oct 14:02 UTC, sprint 0902 `BVA-I309`) adds `flutter_callkit_incoming` and an iOS `PKPushRegistry`. Its `AppDelegate.swift` comment states the server contract it needs: incoming calls arrive as a raw **APNs VoIP push** (`apns-push-type: voip`, topic `<bundle-id>.voip`), shaped like `CallKitParams`, because *"FCM cannot deliver the `voip` push type"*. The client registers the PushKit token through the existing route: `POST /notifications/token` with `pushProvider: 'voip'`, for the same `deviceId` as its FCM token.

The server has neither half:

- **There is no VoIP sender.** `beevia-api` sends every push through `FcmPushAdapter`, which ignores the provider argument (`_provider`). `call.incoming` goes out as an ordinary FCM message. Nothing in `src/` mentions APNs, PushKit or `voip`.
- **A device has one push-token slot.** `registerToken()` calls `devices.setPushToken(id, token, provider)`, which overwrites `push_token` and `push_provider` on the device row. The second registration therefore replaces the first. On an iPhone, the FCM token and the VoIP token would take turns in one column. Whenever the VoIP token holds it, the FCM adapter sends every message, payment and security push to a VoIP token, and FCM rejects it.

That is a regression waiting on a merge. Before `BVA-I316` lands, the client should stop registering the VoIP token, or the server needs (a) a token per `(device, provider)` and (b) an APNs VoIP transport for `call.incoming`. Option (b) needs the APNs auth key in the backend, which FCM does not.

**Android does not match the server's payload either.** On Android, the branch rings from the FCM background handler. It expects a *data-only* message with `data.type == 'call.incoming'` and snake_case keys (`call_id`, `conversation_id`, `kind`, `initiator_user_id`, `caller_name`). `notifyIncomingCall()` (`notification.service.ts:125`) sends something different. It puts the discriminator in `data.kind`, uses camelCase keys (`callId`, `conversationId`, `callKind`), and includes a visible `notification` block, which makes FCM show its own banner rather than run the handler. As written, the native incoming-call screen never appears on either platform. The plain "Incoming call" banner still does. The §5.13 table is the server's actual contract. One side should adopt the other's keys before `BVA-I309` is reviewed.

The same branch also points the chat-background picker (`BVA-I324`) at **`PUT /users/me/appearance/chat-background`, which does not exist.** Its own `TODO(backend)` says the call 404s and is swallowed, and the setting stays on the device. Sprint 0902's `BVA-I325` (*Chat Background Preference Storage*, backend) was moved to REVIEW/QA on 12 Oct with no server change behind it. `GET`/`PATCH /users/me/settings` already exists for user preferences. Extending it would serve `I319`, `I325` and `I328` with no new route. Nothing is added to `openapi.proposed.yaml`, because appearance is outside the PRD.

**Update 2026-10-15: on Android, the client has adopted the server's keys. iOS is unchanged.** `origin/BVA-I316` gained `d507fe4` (14 Oct 16:10 UTC, still unmerged). The FCM handlers now match on `data.kind == 'call.incoming'` and read `callId`, `conversationId` and `callKind`, which is exactly what `notifyIncomingCall()` sends. `CallProvider` now derives the caller's user id from the conversation, because the push does not carry it. Three things are still open:

- **The VoIP token registration is unchanged.** `call_kit_manager.dart:80` still registers `pushProvider: 'voip'` for the FCM device id, so merging the branch as it stands would still overwrite iPhones' FCM token. Nothing on the server has changed either: one token per device, no APNs sender.
- **The native call screen shows "Beevia" as the caller.** The server puts `initiatorName` only in the visible `notification.body`, not in `data`. The client falls back to the app name. Adding `callerName` (and optionally `initiatorUserId`) to `call.incoming`'s `data` is a two-line server change.
- **The push still carries a visible `notification` block.** The branch's own comment now says FCM displays such pushes "without any app code running". Whether the background handler also runs, giving a banner *and* a ringing screen, or only the banner, depends on device state and cannot be told from the code. A data-only `call.incoming` would remove the ambiguity, at the cost of no banner where the handler fails.

**Update 2026-10-16: the server now always rings and sends a silent teardown; no client branch handles the teardown, and `main` shows a duplicate banner.** `beevia-api` #72 (15 Oct) fixes two real faults. A backgrounded app keeps its socket, so the old `!isUserOnline` gate dropped exactly the ring the app most needed. And nothing told an off-socket device that a call had ended. The server change is sound. Three client consequences follow:

- **On `beevia-mobile` `main`, a call received with the app open now produces two things**: the in-app ringing screen from the socket, and a local "Incoming audio call / *name* is calling…" banner. `_showForegroundNotification` displays every foreground push that has a `notification` block, and before #72 a user with a live socket never received this one. Nothing removes the banner when the call ends, and `main` registers no tap handler for local notifications. The server's own doc asks the client to "dedupe on `callId`"; `main` does not. If #72 is deployed (it ships on push, §7.7 of `suggestions.md`), this is live for every user on the current build.
- **`origin/BVA-I316` already copes with the always-on ring.** Its foreground handler swallows `call.incoming` on iOS and, on Android, skips the native screen when the socket's ring is already on screen (`_alreadyHandling`). The server emits the socket event before it queues the push, so the socket normally wins.
- **No branch handles `call.ended`.** On `main` and on `BVA-I316` the foreground handler ignores a push without a `notification` block, and the background handler acts only on `call.incoming`. The native ringing screen on Android is dismissed only by the socket's `call.update`, or by its own 30-second timeout. The fix is small: in both handlers, on `data.kind == 'call.ended'`, call `FlutterCallkitIncoming.endCall(callId)` (`CallKitManager.endNativeCall`).

Unchanged by #72: the VoIP token registration on `BVA-I316` (`call_kit_manager.dart:80`), one token slot per device, no APNs sender, and no caller name in `call.incoming`'s `data`. The adapter sends silent pushes at `apns-priority: 10`. Apple's documentation asks for priority 5 on content-available-only pushes, so iOS may throttle or drop them. That cannot be tested from here, and no iOS code consumes `call.ended` yet.

**Update 2026-10-20: CallKit is on `main` with the VoIP registration in it, and the server's ring is now silent.** Two merges on 19 Oct, about two hours apart, change this section from a branch risk into the live code path:

- **`beevia-mobile` PR #49 merged `BVA-I316` unchanged** (`31a77e8`, 19 Oct 14:30 UTC; the merged tree equals the branch tip `8b267ed`). `CallKitManager.syncVoipTokenIfAvailable` (`call_kit_manager.dart:67–85`) now runs on every socket connect on `main`, next to the FCM sync. It registers the PushKit token with `pushProvider: 'voip'` for the same device id. The server still keeps one token per device (`devices.setPushToken`) and sends every push through FCM. FCM rejects a PushKit token, and `messaging/invalid-argument` and `invalid-registration-token` are both in `DEAD_TOKEN_CODES`. So the likely outcome on an iPhone is that the processor prunes the token (`notification.processor.ts:27–31`), and the device then gets no pushes of any kind until the FCM token is re-registered. This is a code reading. Listener order, caching (`force: false`) and FCM's exact error code decide the details, and none of them was tested.
- **`beevia-api` #74 (`f346459`, 19 Oct 16:51 UTC) makes `call.incoming` silent and adds `callerName`/`callerAvatar` to its `data`.** This closes the "caller shows as Beevia" gap: `showIncomingCallFromPushData` already reads both keys (`call_kit_manager.dart:105–113`). On Android it also removes the banner-versus-handler ambiguity, so the data-only ring now reaches the background handler and raises the native screen. On iOS it removes the only thing a backgrounded iPhone used to get for a call, the visible banner. Both client handlers act on `call.incoming` only `if (Platform.isAndroid)`, and the server still has no APNs VoIP sender. **A backgrounded or killed iPhone therefore now gets nothing for an incoming call.** #75's commit message says production has sent the data-only ring since 19 Oct 16:52 UTC.
- **The foreground duplicate banner on `main` is gone.** `_handleForegroundMessage` now returns early for `call.incoming`, and #74 dropped the `notification` block anyway.
- **`call.ended` is still unhandled on `main`.** Neither push handler matches it, so the native ring is dismissed only by the socket's `call.update` or by the plugin's own 30-second `duration`. When that times out, it posts a "Missed Call" notification.
- **#74 also writes a `call_event` message** into the conversation on every terminal transition: `ciphertext: null`, facts in `content_meta`, last-message preview touched (`openapi.yaml` `endCall` now documents it). **The client discards it.** `_decryptAndPersist` special-cases only `payment_card` and returns `null` for any other message with no ciphertext. `decryptConversationPreviews` skips it too. A finished call therefore moves its conversation to the top of the inbox with the previous message still showing as the preview, and no card appears in the thread.
- **Open: `beevia-api` PR #76 (`fix/abandoned-ring-timeout`, `7200c55`, 20 Oct 14:07 UTC), which replaces PR #75 (`860443b`) with an identical tree.** It expires any call still `ringing` after 60 s, with a 15 s sweep, and runs it through the normal teardown. Its message reports 16 production calls stuck `ringing`, the oldest from 23 Sep, and the LiveKit `room_finished` webhook "demonstrably not arriving". It fixes server state. It is unlikely to clear what mobile reported (call UIs stacking up) on its own: the expiry fires 60–75 s in, after the client's own 30 s timeout, and the teardown it sends is the `call.ended` push no client consumes.

The fix list is shorter than it looks. On the client: stop registering the VoIP token, or keep it in a separate slot, and handle `call.ended` and `call_event`. On the server: a per-provider token slot plus an APNs VoIP sender before iOS can ring in the background, and `apns-priority: 5` for content-available pushes.

**Update 2026-10-27: the server side of this section is closed, and the client side is half closed.** Six `beevia-api` merges and one `beevia-db-schema` release between 20 and 24 Oct did the server half of the fix list above:

- **A second token slot.** `beevia-db-schema` #22 (v0.0.41, 23 Oct) adds `devices.voip_token`. `registerToken()` now stores `pushProvider: 'voip'` there through `setVoipToken` and leaves the FCM pair alone (#81, 24 Oct). `clearPushToken` clears both, and dead-token pruning now clears only the token that died. **Correction to the 2026-10-20 update:** #81's message says production held 9 tokens, *all* `fcm`, none `voip`. So the FCM sync was winning the race for the one column, and the predicted push blackout on iPhones (the VoIP token overwriting and then being pruned) did not show up in production. What did happen is that the VoIP token was never stored.
- **An APNs VoIP sender.** #79 (`314a71b`, 23 Oct) adds `ApnsVoipAdapter`, HTTP/2 straight to APNs with an ES256 provider token, `apns-id` = call id, `apns-expiration` 60 s, payload shaped like `CallKitParams` (with `initiatorUserId` in `extra`). It falls back to `StubVoipAdapter` when the four Apple settings are missing. #81 routes `notifyIncomingCall` to it: an iOS device with a VoIP token gets the VoIP ring *instead of* the FCM push; an iOS device without one still gets the FCM push. The commit states the credentials were validated against Apple (a signed request returned `BadDeviceToken` for a fake token). `call.ended` deliberately stays on FCM, since Apple restricts VoIP pushes to call setup.
- **Silent pushes now go out as `apns-push-type: background` at priority 5** (#79, `1da8a3e`). Visible pushes stay `alert` at 10.
- **Rings expire** (#76, merged 20 Oct 14:14 UTC): a call `ringing` for 60 s is ended through the normal teardown, every 15 s. `end`/`decline` on a finished call is a no-op.
- **One live call per conversation** (#78, 23 Oct), prompted by five calls in 23 s from one double-tap. **Real names on rings and chat pushes** (#77, 21 Oct): `resolveDisplayName` falls back from display name to first + last to username; chat pushes are now titled with the sender's name.

On the client, `beevia-mobile` `main` already had the iOS half: `AppDelegate.swift` registers a `PKPushRegistry` and hands the push to `flutter_callkit_incoming`, and `syncVoipTokenIfAvailable` registers the token on every socket connect (`bootstrap.dart:114`). That registration, the defect in the 2026-10-20 update, is now the correct call. PR #52 (`ccb4f63`, 22 Oct) renders `call_event` messages as call cards and inbox previews (`call_event_data.dart`, `conversation_provider.dart:426`), subscribes the Activity screen to `activity.updated`, falls back to the cached conversation list for a caller name, and drops the light-mode mic tint (`chat_widgets.dart:1108`).

**Still open:** neither push handler consumes `call.ended`, so a native ring on a device without a live socket is dismissed only by the plugin's own timeout. The client does not yet handle `403 blocked` or `400 call_already_in_progress` from `POST /conversations/{id}/calls` specially. All of this is a code reading plus the commit messages' own production claims. No device was tested here.

### 5.16 Statements, and blocks that now reach calls but not payments (2026-10-27)

**`POST /statements` / `GET /statements`** (`beevia-api` #84, `efa2dd0`, 27 Oct; table `statement_requests` in `beevia-db-schema` #23, v0.0.42). A wallet or card statement for an inclusive UTC date range, built in a BullMQ job and **emailed**, never returned. Refusals happen before queueing: `no_transactions`, `period_too_large` (> 5,000 rows, refused rather than truncated), `email_required`, `rate_limited` (3 per rolling day, failures counted). Card lines are read live from Anchor and windowed server-side. The table is an audit record (period, scope, `delivered_to` snapshot, status), and the file is deliberately not stored. Sprint 1002's `BVA-I366` tracks it. The client half (`BVA-I365`) has no code on any `beevia-mobile` branch. Two design points are worth a decision (`suggestions.md` §4.8):

- **The PDF password is the account's phone number.** A PDF encrypted with AES-256 is only as strong as its password, and a phone number is known to every contact and searchable by brute force from its country prefix.
- **Delivery is by email only.** The statement leaves the E2EE product boundary by design. That is a product choice, but the PRD does not record it.

**Block state** (`beevia-api` #83, `a2b843a`, 27 Oct). `ContactProfile.blocked` and each `Conversation.peers[].blocked` are now returned, **directional**: true only when the viewer did the blocking, so a block is never disclosed to the blocked user. `POST /conversations/{id}/calls` now refuses a blocked direct pair with `403 blocked`, as messaging and conversation creation already did. **Payments are deliberately untouched** ("Payments deliberately left alone for now"): a blocked user can still send money to, or request money from, the user who blocked them (`suggestions.md` §4.9).

### 5.17 Help & Support: the FAQ half shipped, disputes and support chat did not (2026-10-28)

**`/help/*`** (`beevia-api` #86, 28 Oct 12:40 UTC; tables in `beevia-db-schema` #25, v0.0.44; admin CRUD in `beevia-admin-api` #23). Five consumer operations: `GET /help/categories`, `GET /help/categories/{slug}`, `GET /help/search`, `GET /help/articles/{slug}` and `POST /help/articles/{slug}/feedback`. Content is split into structure (`faq_categories`, `faq_articles`: order, publish state) and per-locale text (`faq_*_translations`), so other languages need no migration. Reads resolve the caller's language and fall back to `en-US` in SQL. The answer body is Markdown, rendered natively by the client. The vote is one per user per article and can be changed. Sprint 1002's `BVA-I335` and `I338` track this work, and both went to REVIEW/QA 21 minutes after the merge.

Two design points (`suggestions.md` §4.10):

- **Search does not fall back.** *(Closed 2026-12-01 by `beevia-api` #120: search now matches the caller's language and `en-US` together and keeps one hit per answer; see §5.30.)* It searches the caller's language only, while every read falls back to `en-US`. So for a Spanish user, an untranslated article is readable by link but cannot be found by search. While only English content exists, **search returns nothing for every non-English user**. All tsvectors use the English dictionary regardless of locale; the db-schema commit makes that choice on purpose.
- **The permission exists, but no role holds it.** db-schema v0.0.44 adds `help_center` to `admin_module` and does not grant it to any role. Until a role is edited through the roles API, every admin gets `403` on all eleven `/admin/help/*` routes, and no FAQ content can be written. **Corrected 2026-12-04: `Super Admin` holds it. `beevia-db-schema`'s `sync.yml` runs the seed after every release, and the seed grants every module to that role; no other role holds it (`suggestions.md` §4.22, correction).**

**Not shipped (as of 28 Oct 14:05 UTC):** disputes and the support conversation (`I347`). Disputes shipped later the same day; see §5.18. #86's commit says so directly: "There is no support-chat backend to point it at." The mobile Help & Support screens (`origin/BVA-I330`, also inside `origin/BVA-I353`) still run on placeholder data (`TODO(support-api)`), including the FAQ screens whose API now exists.

### 5.18 Disputes shipped; support chat did not (2026-10-29)

**`/disputes`** (`beevia-api` #87, 28 Oct 16:05 UTC; tables in `beevia-db-schema` #26, v0.0.45; the admin queue in `beevia-admin-api` #24, 16:21 UTC). Three consumer operations: `POST /disputes`, `GET /disputes` and `GET /disputes/{id}`. This is the built form of the proposed `POST /payments/{id}/dispute`, which has been removed from `openapi.proposed.yaml`. It is built differently from that proposal: the subject is the **receipt reference**, not a payment id, so a dispute can name a ledger transaction or a peer payment. The **snapshot of the transaction is composed by the server** from the caller's own rows. Ownership is in the `where` clause, and the client cannot supply amounts. The reasons are a seven-value enum. One report can be open per transaction per user (a partial unique index), with `409 dispute_already_open` returning the existing id. Attachments are `POST /upload/image` URLs checked against Beevia's own storage origin. 10 integration tests run against real Postgres.

Four limits (`suggestions.md` §4.11):

- **No admin can answer one yet.** db-schema v0.0.45 adds `disputes` to `admin_module` and grants it to no role, the same as `help_center` a day earlier. Users can file disputes in production now, and every `/admin/disputes` call is `403` until a role is edited. **Corrected 2026-12-04: `Super Admin` holds it. `beevia-db-schema`'s `sync.yml` runs the seed after every release, and the seed grants every module to that role; no other role holds it (`suggestions.md` §4.22, correction).**
- **Card spending cannot be disputed.** It has no local row to resolve a reference against. The commit says so. It is likely the most disputed category.
- **No notification on an answer.** Resolving a dispute writes the note and the status. Nothing tells the user, so they see the answer only by reopening the history screen.
- **`GET /disputes/{id}` with a malformed id returns `500`** (§1.1, `22P02` still unmapped).

**Not shipped:** dispute *messaging* (`I344`'s "message send/fetch endpoints scoped to a dispute id"), the open-dispute count for the history badge (`I332`), and the general support conversation (`I347`). `/support/tickets` stays proposed for the general case. Its ticket model (`open`/`pending_partner`/`resolved`/`closed`) would need reconciling with the shipped dispute statuses (`submitted`/`under_review`/`resolved`/`rejected`).

### 5.19 Support threads replaced disputes, and an AI assistant answers first (2026-11-03)

**What shipped.** `beevia-db-schema` #27 and #28 (v0.0.46, v0.0.47), `beevia-api` #89, #90, #91 and `beevia-admin-api` #25, #26, #27, all merged 3 Nov between 11:27 and 14:40 UTC. Consumer operations go from 149 to 155 and admin from 63 to 69. A dispute and a support chat are now one `support_threads` row, so one send route serves both. The seven-value reason enum was renamed (`wrong_amount` → `amount_wrong`, `not_my_transaction` → `didnt_make_this_transaction`) and `rejected` no longer exists.

**The assistant.** `SupportAgentService` calls a model through `@ai-sdk/anthropic` (`SUPPORT_AI_MODEL`, default `claude-sonnet-5-5`). It has six read-only tools (account status, balances, recent transactions, one transaction, cards, existing disputes) and one handoff signal. The user id is a closure variable, not a tool input, so the model cannot be asked to read another account. A regex sends fraud, theft, legal and account-closure wording straight to a person. A missing key, a model error or the step limit also hands over. Every turn is logged to `support_agent_turns`.

**Built differently from the proposal.** `/support/tickets` is removed from `openapi.proposed.yaml`, as are its schemas. `POST`/`GET /support/chats` and `GET /support/threads/{id}` are its built form. **Still not built:** `pending_partner`, `partner_reference` and `sla_due_at`, which the proposal carried for PRD §7.4's partner-escalation KPI, have no equivalent on a thread.

Open points are in `suggestions.md` §4.12 (server) and §5.17 (clients). **PRD note:** the PRD does not mention an AI assistant, and the 11:27 UTC schema commit still called triage "rule-based by requirement". It was replaced 56 minutes later. The decision is recorded only in commit messages.

### 5.20 Card limits cap funding, and "card disputes" do not reach a merchant payment (2026-11-04)

**What shipped.** `beevia-api` #92 (3 Nov 15:47 UTC), #93 (3 Nov 16:25 UTC) and #94 (4 Nov 11:16 UTC), with `beevia-db-schema` #29 and #30 (v0.0.48, v0.0.49). Consumer operations go from 155 to 158: `GET`/`PATCH /cards/{cardId}/limits` and `GET /cards/{cardId}/activity`.

**Limits are funding caps, deliberately.** #94's commit says the provider offers no spend controls and no authorization hook, and the provider's public docs agree on what they show: the description is "the only card attribute that can be changed after creation", and the `cardPayment.*` events report what has already happened. So the limit is checked in `CardFundingService` before the wallet is touched, and the response carries `enforced_on: "funding"`. This is honest naming. It also means `BVA-I385`'s criterion ("the limits shown are the limits actually enforced on card spending"), `BVA-I387`'s "applying them at the provider" and all of `BVA-I372` (approve or decline card payments in real time) cannot be built on this provider as written. Whether a card product's configuration holds limits is not visible in the public docs. That is a product decision, not a code defect (`suggestions.md` §4.13).

**Activity merges two sources.** `card_transfers` plus a live partner read, with `spend_included: false` if the partner call fails. It is not paged and has no search or filter, so it is narrower than `BVA-I391` asks for, and it is a new query where that item asks to reuse the Activity tab's logic.

**#92's "card disputes" cover two of the three rails.** `POST /disputes` now resolves `card_transfers` (wallet↔card) and `card_topups` (funding the *wallet* by bank card). Its commit calls `card_transfers` "spending from a card", and the schema says otherwise. A merchant payment still has no local row, so it is still `404 transaction_not_found`, and the assistant's `getTransaction` has the same gap while its description says it covers card spending (`suggestions.md` §4.13).

**Availability** now reads its copy from `support_settings`, honours `general` mode, and quotes a reopening time only when the clock is the reason support is shut. `support_hours` is seeded by migration, which closes `suggestions.md` §4.12 item 2. `online` still needs an on-duty admin, and no role can go on duty until someone is granted `disputes`.

### 5.21 Cards: funding fixed at the provider, admin defaults, cardholder name (2026-11-05)

**What shipped.** `beevia-api` #95–#99 (5 Nov, 03:59–14:57 UTC) and `beevia-db-schema` #31 (v0.0.50), with `beevia-admin-api` #29 and #30 (§3.15 and §3.17 of `admin-api-rfc.md`). **Consumer operations stay at 158**: nothing was added, and eight existing operations changed contract.

- **Card funding was failing in production, and #97 says why.** Its commit states that every funding failed with "Insufficient balance", because customer money is pooled in the organisation's Anchor account and the card transfer drew on the user's own empty one; "all three fundings so far failed this way" while the wallet held NGN 25,600. Transfers now use `ANCHOR_POOL_ACCOUNT_ID`, falling back to the user's account when it is unset, as payouts already do. **Whether that variable is set in production cannot be seen from here.** This is the commit's own account and was not checked against production. The commit also says the sandbox was tried first.
- **Fund and withdraw now wait up to 5 s for the partner's verdict.** `status` is usually `completed`; a rejection is `400 card_transfer_failed` and the wallet is refunded; `pending` only when Anchor is slower. A client written to the earlier "always pending" behaviour still works.
- **Reveal called a route that does not exist, and #95 fixes it.** `fetchCardDetails` now calls `GET /api/v1/cards/details` with the reveal token, because the token identifies the card. A partner failure is now `503 card_reveal_unavailable` instead of an unhandled error. The commit says the old path is not a provider route, that **every reveal answered `401`** and reached the app as a bare internal error, and that it checked sandbox with a real token. That is the commit's account; nothing was run here.
- **Admin default card limits (#99, #31, admin #30).** A card with no limit of its own is now held to the admin default. `GET /cards/{id}/limits` reports each window's `limit` (the one in force), `source` (`card`, `default` or `none`) and `default_limit`. Sending `null` to `PATCH` now clears the card's own limit so the default applies again, rather than removing all limits. **Migration 0050 seeds NGN 500,000 a day and a month**, so from deploy every existing card is capped at that amount of funding per window unless its owner set otherwise, against a per-transfer maximum of 1,000,000. This is a behaviour change on deploy, not an opt-in.
- **`cardholder_name`** on every card view and on reveal: the verified legal name, else the display name. `BVA-I353`'s `virtual_card.dart` already reads it.
- **Top-ups (#98).** Paystack reports `abandoned` for any unpaid checkout, so the old code closed a top-up as unpaid the first time anyone looked at it, and a later payment was then ignored. Now a checkout is closed only after 30 minutes, a payment that lands afterwards is still credited, and a sweep every 10 minutes (`topup-reconcile`, BullMQ) settles ones nobody returned to. The sweep schedule is created at start-up and a failure there is logged, not fatal.
- **Statements (#96).** The PDF and CSV are redesigned: rows titled as the app's history titles them, the sender's note on its own line (a `Note` column in the CSV), amounts grouped, opening and closing balances, and the wallet's virtual account number. The account's opening day is now a valid start (it was refused as `period_before_opening`). `rate_limited` now carries the limit.
- **Message keys (#95).** 26 i18n keys that reached users as raw keys were added in four languages.

Open points are in `suggestions.md` §4.14.

---

### 5.22 KYC tiers: a NIN step, a tier model, and a limits route the app cannot yet read (2026-11-06)

> **Superseded in part on 2026-11-09 (§5.23).** The NIN is no longer required to open an account, `POST /upgrade/nin` is gone, and `POST /kyc/nin` now returns the KYC status. The bullets below about provisioning waiting for the NIN, `nin_required` on `POST /wallets` and `POST /upgrade/profile`, and the app being unable to complete onboarding describe the code as it was on 6 Nov. **The two limits routes described here also returned `500 database_error` for most users until 6 Nov 15:08 UTC** (§5.23).

**What shipped.** `beevia-api` #100 (5 Nov, 15:13 UTC; the kobo fix) and #101 (6 Nov, 12:58 UTC) and `beevia-db-schema` #32 and #33 (v0.0.51, v0.0.52). **Consumer operations go from 158 to 160**: four added (`POST /kyc/nin`, `POST /upgrade/nin`, `GET /kyc/status`, `GET /wallets/limits`) and two removed (`POST /kyc/id/start`, `POST /kyc/entrust/webhook`). Two proposals shipped, and both left `openapi.proposed.yaml`.

- **Banking now starts at Tier 2, and Tier 2 needs a NIN.** There is no Tier 1. `POST /kyc/nin` and `POST /upgrade/nin` look the NIN up with YouVerify and compare it to the BVN already verified: the same date of birth, and the BVN's first and last names among the NIN's names (any order; case and accents ignored). Five attempts an hour per user; a provider outage is `503 verification_unavailable` and alerts Slack. Onboarding and upgrade provisioning now wait for the NIN, `POST /upgrade/profile` refuses without it (`nin_required`), and `POST /wallets` refuses a **new** NGN account without it. Wallets that already exist are untouched.
- **Existing banking users are not cut off, for 30 days.** Migration 0051 puts every user with a verified BVN at `kyc_level` 1 with `kyc_grace_until` thirty days out (about 6 Dec, if it ran at the release). `GET /kyc/status` reports `tier` 0 and `limits_tier` 2 for them until the grace ends. Because nothing reads the limits yet (below), the end of the grace changes nothing today. *(Since 2026-12-01 it does: see §5.30.)*
- **The Entrust (Onfido) document check is gone.** `POST /kyc/id/start` and `POST /kyc/entrust/webhook` were removed, with the service, the env vars and the Postman requests. The Entrust columns stay in `users` until nothing reads them. This was the only document-verification path in the API, and `POST /kyc/international/start` (still proposed) described itself as mirroring it.
- **Card amounts were read as naira when the partner sends kobo (#100).** The commit says three NGN 100 fundings left NGN 300 on a card the app showed as NGN 30,000, and that the withdrawal pre-check passed NGN 2,000 and NGN 10,000 on to Anchor, which refused them. Card balance, activity spend rows and card statement lines now divide by 100, through one `fromMinorUnits`. A withdrawal above the card's balance now stops with "That is more than this card holds" before anything is sent. **`GET /cards/{id}/transactions` still passes the partner's payments through unchanged, so its `amount` is in kobo**, the only money field in the API that is. The commit says no card payment has happened yet. It also shows that three fundings reached a card after #97, in whichever environment the author used, which the 5 Nov edition could not say.
- **`GET /kyc/status` shipped, narrower than proposed.** It returns `tier` (0, 2 or 3), `limits_tier`, the five steps (`email`, `bvn`, `nin`, `profile`, `address`), `grace_until`, `next` (the next tier and what it still needs) and the limits in force. It carries no international tier and no unlocked currencies, which was most of what the proposal asked for (§4.3).
- **`GET /wallets/limits` shipped, in a different shape from the proposal.** The proposal returned a list of `CurrencyLimits` (`per_transaction_max`, `daily_max`, `daily_remaining`, ...). The route returns one NGN object: `daily` and `monthly` as `{ limit, used, remaining, percent_used }`, plus `single_transfer_limit`, `max_balance`, `tier`, `limits_tier`, `grace_until` and `next`. Amounts are naira strings. "Used" is money that left the wallet: P2P sends, requests the user paid, bank payouts without the fee, and card fundings whose wallet debit went through, per Lagos day and month. The monthly and single-transfer limits are new columns on `kyc_tier_limits` (migration 0052); the single-transfer limit is seeded at each tier's daily limit and the monthly one is **not seeded**, so it reads as no limit.
- **The tier limits are reported and not applied.** *(No longer true: enforced since 2026-12-01, `beevia-api` #120, §5.30. `kyc_holds`, Tier 3 and an admin route for the limits are still unbuilt.)* On `origin/main` only `GET /kyc/status` and `GET /wallets/limits` read `kyc_tier_limits`. No send, payout or card funding checks the daily, monthly, single-transfer or maximum-balance figure. `kyc_holds` (money received above a Tier 2 cap, parked until upgrade) has no code, and neither has Tier 3: there is no address-verification route or webhook behind `address_verifications`. The migration comment says an admin can change the limits, and `beevia-admin-api` has no route that does. The seeded Tier 2 figures (NGN 200,000 a day, NGN 500,000 held) are the commit's reading of the CBN figures.
- **The app cannot complete onboarding against this contract.** Neither `beevia-mobile` `main` nor `origin/BVA-I353` calls `POST /kyc/nin` or `POST /upgrade/nin`, or reads `nin_verified` or the `nin` next step. A new banking user who finishes the BVN and profile steps gets a `200` and no account is ever queued. The client only reads `GET /wallets`, so there is no `400` for it to show.
- **The Transaction Limits screen on the branch reads the old proposal.** `BVA-I353`'s `wallet_limits.dart` reads `per_transaction_max`, `daily_max`, `daily_remaining`, `monthly_max` and `monthly_remaining`, and takes the first item of a list. Against the shipped object every one of those is absent, so the parser yields zeros and the usage card would read 0 of 0. The screen's own header cites `openapi.proposed.yaml`. `BVA-I362` (the endpoint) is still In progress on the board while its code is merged, and `BVA-I361` (the screen) is still In progress.

Open points are in `suggestions.md` §4.15.

---

### 5.23 The NIN becomes optional, the limits routes get fixed, and two more routes (2026-11-09)

**What shipped.** `beevia-api` #102 (6 Nov, 15:08 UTC), #103 (7 Nov, 12:19 UTC), #104 (9 Nov, 09:47 UTC) and #105 (9 Nov, 14:13 UTC); `beevia-db-schema` #34 (9 Nov, 14:04 UTC, **v0.0.53**, migration 0053); `beevia-admin-api` #31 (§3.16 of `admin-api-rfc.md`). **Consumer operations stay at 160**: `POST /activity/seen` added, `POST /upgrade/nin` removed. The admin API goes from 75 to 76.

- **A banking account no longer waits for a NIN (#104).** Signup and the chat-to-banking upgrade stop asking for it. The account opens once the BVN and profile are in, and opening it without a NIN sets `kyc_grace_until` thirty days out, held to Tier 2 limits. A grace already set (the one migration 0051 put on existing users, due about 6 Dec) is never moved, and neither is one that has lapsed. After the 30 days without a NIN the limits drop to Tier 0 until the user adds one. Signup's BVN step now moves onboarding `profile_done → kyc_done`, and `POST /wallets` no longer refuses with `nin_required`. **This is the outcome the 6 Nov edition asked for (hold the requirement back until the app can send one), done by moving the NIN after account opening rather than behind a switch.**
- **`POST /upgrade/nin` is gone, and the upgrade status no longer reports a `nin` next step.** `next_step` runs `bvn → profile → provisioning`. `nin_verified` stays on the status.
- **`POST /kyc/nin` is the only NIN route, and it changed contract.** It checks the NIN against the BVN record, sets Tier 2, clears the grace, moves no onboarding step and provisions nothing, and works after the 30 days too. **It now returns the KYC status (the body of `GET /kyc/status`) instead of the user.** The app does not call it.
- **The limits routes were broken for most users from publication until 6 Nov 15:08 UTC (#102).** `GET /wallets/limits` and `GET /kyc/status` read the tier's row with the generic `findById`, but `kyc_tier_limits` is keyed by `tier` and has no `id` column, so the data layer threw before any query ran and the exception filter returned `500 database_error` for every user on Tier 2 or 3 and for BVN-only users in their grace period, which is every existing banking user. The unit specs mocked `findById`, so they could not see it; the fix adds a database-backed spec. **The 6 Nov edition described both routes from the code and the commit message and did not catch this.** It also said the branch's limits screen would read zeros; against the code as published it would have met a `500`.
- **`POST /activity/seen` (#105, with schema 0.0.53).** Sets `users.activity_seen_at` from the database clock and returns `{ count: 0, seen_at }`. From then on `unattended_count` (on `GET /activity`, `GET /activity/unattended-count` and `activity.updated`) counts only messages, missed calls and money awaiting the user that arrived **after** that mark; before a user's first visit it is unchanged. `requires_attention` on each row is unchanged. Every device of the user receives `activity.updated` with `changed_type: seen` and `unattended_count: 0`. **Nothing on `beevia-mobile` calls it**, so the badge behaves as before; the client's `activity.updated` handler already copies `unattended_count` into the badge, which is the half of the work that is in place.
- **The support assistant can be taken over (#103, with admin-api #31).** `POST /admin/support/conversations/{id}/take-over` moves a thread the assistant holds to the agent at once. The admin API queues a job on the Redis both services share (BullMQ `support-takeover`); a worker in `beevia-api` asks the assistant for a handover note and posts it as the system note the inbox already shows, or posts a plain note if the assistant is off or fails. The assistant's own reply is now applied under a row lock and only while the thread is still `with_assistant`; a reply that arrives after the takeover is dropped and logged as `superseded`. No consumer route changed.
- **Not touched, and still true from 6 Nov.** Nothing applies the tier limits (no send, payout or card funding reads them) *(enforced since 2026-12-01, §5.30)*. `kyc_holds`, Tier 3 and any admin route for the limits have no code. `isSubjectConsent` is still a constant. `GET /cards/{id}/transactions` still returns kobo.

Open points are in `suggestions.md` §4.16.

---

### 5.24 A test-only way back from a verified NIN, test identities, and the account name (2026-11-10)

**What shipped.** `beevia-api` #106 (9 Nov, 17:24 UTC) and #107 (9 Nov, 19:59 UTC), after the 9 Nov edition's cut-off. **Consumer operations go from 160 to 161**: `DELETE /kyc/nin` added. No other route changed.

- **`DELETE /kyc/nin` is a reset for testing on live data.** Once a NIN is verified it is unique to the account and the grace is cleared, so the no-NIN states cannot be tried again. The route clears the NIN, puts `kyc_level` back to 1 and, for an account that is open, restarts the 30 days (`grace=running`, the default) or ends them (`grace=expired`, every limit to zero). It returns the KYC status. **It is a `404` unless `KYC_RESET_ENABLED=true`, which defaults to false and has no startup check against production**; the only guard is the default and a comment in `env.ts`. See `suggestions.md` §4.17.
- **Test BVNs and NINs (`KYC_TEST_IDS_ENABLED`).** A number starting `0000`, then an outcome digit (1 found, 2 not found, 3 found but no selfie matches), is answered by the YouVerify adapter without a paid lookup. Everything after the lookup runs as usual. Unlike the reset, this switch **is** checked in code: it is ignored unless `ANCHOR_BASE_URL` is the sandbox. It adds no route.
- **The bank account is named as Anchor names it (#107).** Account opening and the `virtualNuban.created` webhook now store the deposit account's name from Anchor, falling back to the BVN name, not the display name the user typed at signup. No route or schema changed.

Open points are in `suggestions.md` §4.17.

---

### 5.25 Ringing, voice notes, and photos only their uploader can delete (2026-11-11)

**What shipped.** `beevia-api` #108 (11 Nov, 07:18 UTC) and #109 (11 Nov, 07:53 UTC). **Consumer operations go from 161 to 162**: `POST /calls/{id}/ringing` added. Three existing operations changed their contract.

- **`POST /calls/{id}/ringing` and the `call.ringing` socket command.** The callee's app reports that it is showing the incoming call; while the call is still `ringing`, the caller's devices get `call.ringing` `{ call_id, conversation_id, user_id, at }`. A late report tells nobody and returns the call's current status. The caller reporting their own call is `400 own_call`. Nothing is stored, and the 60-second ring timeout is unchanged. **`beevia-mobile` `main` neither sends the command nor handles the event.**
- **`DELETE /upload` deletes only the caller's own files** (`403 upload_not_yours`, `404 upload_not_found`). Before #108 it checked only the key's format, and public URLs carry the key, so **any signed-in user could delete any other user's profile or group photo.** That is closed. Files uploaded before uploads were attributed (object metadata, no schema change) can now be deleted by nobody through this route.
- **`PATCH /users/me` takes `avatarUrl: null`** to remove the photo. A removed or replaced photo that the user uploaded is deleted from storage once no profile or group shows it; account deletion does the same.
- **Voice notes (`type: audio` messages, #109)** need exactly one `audio/*` attachment of at most 10 MB (`VOICE_NOTE_MAX_BYTES`) and a whole-millisecond `contentMeta.durationMs` up to 10 minutes (`VOICE_NOTE_MAX_SECONDS`), each failure a distinct `400`. The audio stays end-to-end encrypted, so the server checks the declared length and bounds the real one only by size. An offline recipient's push now reads "🎤 Voice message". **It would break any client that sends `type: audio` without `durationMs`.** `beevia-mobile` `main` has no path that sends `type: audio` (its attachment picker never chooses it), so nothing breaks today, and the app has no voice-note recorder to send one.

Open points are in `suggestions.md` §4.18.

---

### 5.26 Forgot PIN and a wrong-PIN lock (2026-11-12)

**What shipped.** `beevia-db-schema` #35 (v0.0.54, 11 Nov 15:05 UTC: the `pin_reset` OTP purpose, `users.pin_failed_attempts`, `users.pin_locked_until`) and `beevia-api` #110 (12 Nov, 10:38 UTC). **Consumer operations go from 162 to 165.** Four existing operations changed their contract.

- **Forgot PIN, for a signed-in user, in three steps.** `POST /auth/pin/reset/request` sends a `pin_reset` code to the account phone and returns the number masked (`+234 812 *** 6789`). `POST /auth/pin/reset/verify` trades the code for a `reset_token` (JWT type `pin_reset`, `JWT_PIN_RESET_TTL`, default 5m) that can only set a PIN. `POST /auth/pin/reset` sets the new PIN with it, no old PIN needed, clears any lock and sends a "Your PIN was changed" security push. `pin_reset` is not accepted by the public `POST /auth/otp/request`.
- **A wrong-PIN lock on every PIN check.** `POST /auth/pin/verify`, `POST /auth/step-up` and `currentPin` on `POST /auth/pin` share one count, incremented with a single atomic `UPDATE`. Each wrong PIN is `pin_invalid` with `details.attempts_remaining`; the fifth (`PIN_MAX_ATTEMPTS`) locks PIN entry for 30 minutes (`PIN_LOCK_MINUTES`) as `403 pin_locked` with `details.locked_until`, even for the right PIN. A right PIN clears the count; a reset unlocks at once. **This is the first limit on step-up guesses**, which the 30 Oct close of `I381` assumed and which did not exist until now.
- **Every wrong phone code now reports the tries left** (`otp_invalid` with `details.attempts_remaining`), and the last allowed one is `otp_too_many_attempts`. This applies to every phone code the OTP service checks: sign-up, login, phone change and Forgot PIN. BVN and email codes are checked elsewhere and are unchanged.

**Read, not run, and three limits worth knowing** (`suggestions.md` §4.19): the lock is checked against the user row read *before* the PIN is compared, so requests sent together are all compared before the first lock lands; the count resets to zero when the lock is set, so the lock does not escalate (5 guesses per 30 minutes, indefinitely); and a `reset_token` is not single-use within its 5 minutes. `beevia-mobile` `main` still shows "coming soon" on Forgot PIN; the branch `feat-forget-pin-fixes` (12 Nov) has the client.

Open points are in `suggestions.md` §4.19.

### 5.27 Calls and payment cards no longer count as unreadable (2026-11-13)

**What shipped.** `beevia-api` #111 (`6806b42`, merged 12 Nov 15:53 UTC). **No operation added or removed; 165 stays 165.** The meaning of `unresolved` on `GET /conversations/{id}/messages` (and `sync.messages`) changed in place.

- **Before:** every returned row with no ciphertext for the device counted, including the ones the server writes in the clear by design: call entries, payment cards, system notices and messages deleted for everyone. The app shows "Some messages can't be shown on this device" whenever the count is above zero, so a chat of calls and payments showed the banner with nothing missing. The commit cites one dev chat where 34 of 112 counted rows were calls and payment cards.
- **Now:** only the encrypted types (`text`, `image`, `audio`, `file`, `location`, `contact`, `key_exchange`) that were not deleted for everyone count. `openapi.yaml`'s operation description and `MessageHistory.unresolved` were updated in place.
- **What it does not fix:** a device registered after a message was sent still has no envelope for it. The commit names that as history backfill, a separate piece of work. It is the multi-device gap from §5 and is unchanged.

### 5.28 Message editing, and deletion that reaches the other person (2026-11-16)

**What shipped.** `beevia-db-schema` #36 (v0.0.55, merged 16 Nov 11:47 UTC: a `message_hides` table and `messages.changed_seq`) and `beevia-api` #112 (`a5cf9b5`, merged 16 Nov 13:35 UTC). **Consumer operations go from 165 to 166**: `PATCH /messages/{id}` added. One operation changed its contract, and the message history gained a field. WebSocket commands go from 46 to 47 (`message.edit`).

- **Editing.** `PATCH /messages/{id}` and the `message.edit` socket command. The sender sends the new text encrypted like a send. It replaces the stored blob and every envelope, sets `edited_at`, and `message.edited` goes to each recipient device with its own ciphertext. Text only, own messages, within `MESSAGE_EDIT_WINDOW_MINUTES` (default 15). Errors: `403 not_message_sender`; `400 message_not_editable`, `message_deleted` or `edit_window_closed`. A retry of the same edit is a no-op. The server still sees no plaintext, only that an edit happened and when.
- **"Delete for me" works for recipients.** It was a `403` for anyone but the sender, because `deleted_for` was one scope on the row (§5.2). It is now a per-user hide: any member, any message, the caller's own devices only. The migration moves every old `sender`-scoped row into `message_hides`.
- **"Delete for everyone" now reaches the other person.** Per the commit, `message.deleted` went to the conversation room, which the app never joins, so nobody else's device was told. It now goes to every member's devices, and so does a payment card's `message.updated`, which had the same problem. The attached files are deleted, and calls, payment cards and notices cannot be deleted for everyone (`400 message_not_deletable`).
- **Catch-up carries edits and deletes.** History and `sync.messages` with `afterSeq` now return `changes`: each older message changed since the cursor, as the live event that announced it. An offline phone used to learn of neither.
- **Also:** hidden messages are left out of the viewer's pages and inbox preview; deleted and hidden messages no longer count as unread; the media gallery skips them; socket errors are sent as text in the user's language, not as catalogue keys.
- **Spec corrections that were wrong before today.** `Message.deleted_for` was documented as a list of user ids "always empty today". The server has sent a single string (`none` / `sender` / `everyone`) since deletion shipped, and now sends `none` or `everyone`. `DELETE /messages/{id}` returns `{ message_id, deleted_for }`, not `{ removed }`. Both are fixed in `openapi.yaml`.

**Client.** Read, not run. `beevia-mobile` `main` handles a live `message.deleted` by deleting the message by id, so delete for everyone should now reach the other person on an open socket. It has no edit action and does not handle `message.edited`, does not read `changes` on catch-up, and reads `deleted_for` as a list of user ids or a `deleted_for_everyone` flag, neither of which matches the string the server sends. Open points are in `suggestions.md` §4.20.

---

## 6. Implemented surface

Status legend: **✅ Complete** · **🟡 Partial** — works but materially narrower than the PRD describes · **🔴 Facade** — the route is real and the behaviour behind it is not.

Auth: 🔓 public · 🔑 access token · 🔐 access + step-up token.

### 6.1 Platform

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | GET | `/` | 🔓 | 🟡 Static string; not a real probe |

### 6.2 Auth & Onboarding

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | POST | `/auth/register` | 🔓 | ✅ |
| | POST | `/auth/login` | 🔓 | ✅ |
| | POST | `/auth/otp/request` | 🔓 | ✅ Cooldown enforced |
| | POST | `/auth/otp/verify` | 🔓 | ✅ Returns token pair + user; redeems invite code |
| | POST | `/auth/refresh` | 🔓 | ✅ Rotating; old session revoked |
| | GET | `/auth/me` | 🔑 | ✅ `email` present only when set — key absent, not null (§5.8) |
| | POST | `/auth/logout` | 🔑 | ✅ Idempotent |
| | POST | `/auth/pin` | 🔑 | ✅ `currentPin` required to change; a wrong one counts toward the PIN lock (2026-11-12) |
| | POST | `/auth/pin/verify` | 🔑 | ✅ Does not mint step-up. `pin_invalid` carries `attempts_remaining`; `403 pin_locked` after 5 (2026-11-12) |
| | POST | `/auth/pin/reset/request` | 🔑 | ✅ **New 2026-11-12.** Forgot PIN step 1: code to the account phone, number returned masked |
| | POST | `/auth/pin/reset/verify` | 🔑 | ✅ **New 2026-11-12.** Step 2: code → 5-minute `reset_token` |
| | POST | `/auth/pin/reset` | 🔑 | ✅ **New 2026-11-12.** Step 3: new PIN with the token; unlocks; security push |
| | POST | `/auth/step-up` | 🔑 | ✅ Shares the PIN lock (2026-11-12) |
| | GET | `/onboarding/state` | 🔑 | ✅ |
| | POST | `/onboarding/path` | 🔑 | ✅ |
| | POST | `/onboarding/profile` | 🔑 | ✅ Age ≥ 16 enforced |

### 6.3 KYC

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | POST | `/kyc/email` | 🔑 | ✅ |
| | POST | `/kyc/email/verify` | 🔑 | ✅ |
| | POST | `/kyc/bvn` | 🔑 | ✅ Lookup only. `400 nigerian_phone_required` for a phone that is not `+234` (2026-12-01) |
| | POST | `/kyc/bvn/verify-ownership` | 🔑 | 🟡 `face` + `record`; `phone` declared but unavailable. `nigerian_phone_required` as above |
| | POST | `/kyc/nin` | 🔑 | ✅ **New 2026-11-06.** Matched to the BVN's record; 5 attempts an hour |
| | DELETE | `/kyc/nin` | 🔑 | 🧪 **New 2026-11-10.** Test only: `404` unless `KYC_RESET_ENABLED=true` |
| | POST | `/kyc/profile` | 🔑 | ✅ |
| | GET | `/kyc/status` | 🔑 | 🟡 **New 2026-11-06.** Local ladder only; no international tier or unlocked currencies |

`POST /kyc/id/start` and `POST /kyc/entrust/webhook` were removed on 2026-11-06 (§5.22).

### 6.3a Upgrade (new)

Parallel ladder for `chat_only` users adopting banking. See §5.1 for why this should converge with §6.3.

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | GET | `/upgrade/status` | 🔑 | 🟡 Progress for the upgrade cohort only |
| | POST | `/upgrade/email` | 🔑 | ✅ Entry point; `onboarding_incomplete` / `already_upgraded` |
| | POST | `/upgrade/email/verify` | 🔑 | ✅ |
| | POST | `/upgrade/bvn` | 🔑 | ✅ Lookup only. `nigerian_phone_required` (2026-12-01); test BVNs are now answered locally, as on `/kyc/bvn` |
| | POST | `/upgrade/bvn/verify` | 🔑 | 🟡 Same `phone` gap as §6.3; path segment differs from KYC. `nigerian_phone_required` (2026-12-01) |
| | POST | `/upgrade/profile` | 🔑 | ✅ No `email`; `gender` optional. Requires a verified BVN (`bvn_required`). The NIN requirement added on 2026-11-06 was removed on 2026-11-09 (§5.23) |

### 6.4 Users

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | PATCH | `/users/me` | 🔑 | ✅ `avatarUrl: null` removes the photo (2026-11-11) |
| | DELETE | `/users/me` | 🔑 | 🟡 **Changed 2026-12-03.** Step 3/3: body `{ code, reason?, details? }`, **no step-up token**. Blocked by wallet or card money, money still settling, open sends/requests, pending payouts and top-ups. Keeps an encrypted identity record for 5 years. Synchronous ack; no progress surface (§5.30) |
| | GET | `/users/me/deletion-check` | 🔑 | ✅ **New 2026-12-03.** Step 1/3: `can_delete` and every blocker, with amounts; card balances read live |
| | POST | `/users/me/deletion-code` | 🔑 | 🟡 **New 2026-12-03.** Step 2/3: same check, then a 6-digit code by SMS; number returned masked. 60 s resend cooldown, no cap on codes; `503 deletion_unavailable` while `ACCOUNT_RECORDS_KEY` is unset |
| | POST | `/users/me/contact-change` | 🔐 | ✅ **New.** Step-up gated; sends a code to the new contact |
| | POST | `/users/me/contact-change/verify` | 🔑 | ✅ **New.** Commits the change |
| | POST | `/users/me/username` | 🔑 | ✅ Set-once |
| | GET | `/users/me/settings` | 🔑 | ✅ |
| | PATCH | `/users/me/settings` | 🔑 | ✅ |
| | POST | `/users/lookup` | 🔑 | ✅ |
| | GET | `/users/search` | 🔑 | ✅ |
| | GET | `/users/blocks` | 🔑 | ✅ |
| | POST | `/users/blocks` | 🔑 | ✅ |
| | DELETE | `/users/blocks/{userId}` | 🔑 | ✅ |
| | GET | `/users/by-username/{username}` | 🔑 | ✅ |
| | GET | `/users/{id}` | 🔑 | ✅ Now a **contact profile** — relationship-scoped `phone`, shared counts (§5.3). Declared last so static routes win |

### 6.4a Delete account (web) (4) — new 2026-12-09

Public routes, no app session. `🪪` marks the `deletion_token` (a bearer JWT of type `web_deletion`, 15 minutes) that steps 3 and 4 need; an app access token is refused with `401 deletion_token_invalid`.

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | POST | `/account-deletion/start` | public | ✅ **New 2026-12-09.** Step 1/4: texts a 6-digit `account_deletion` code; returns the phone masked. 404 `account_not_found`, 403 `account_<status>` for a suspended, deactivated or restricted account; 5 codes an hour per number and 10 per address (`429 too_many_requests`, fails open without Redis) |
| | POST | `/account-deletion/verify` | public | ✅ **New.** Step 2/4: the code buys `deletion_token`, `expires_at`, `account_type` (`chat_only` or `chat_banking`) and `requires_pin`. 30 an hour per address |
| | GET | `/account-deletion/account` | 🪪 | ✅ **New.** Step 3/4: name, masked phone, wallets, cards, `pending_transactions`, `can_delete` and `blockers` (the app's codes). Card balances read live |
| | POST | `/account-deletion/confirm` | 🪪 | ✅ **New.** Step 4/4: `{ pin?, reason?, details? }`, strict. A banking account needs `pin` (`400 pin_required`), checked under the app's wrong-PIN lock after the money checks. Same deletion as `DELETE /users/me`, recorded with source `web` |

### 6.5 Contacts · Devices & Keys · Invites · Currencies

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | POST | `/contacts/sync` | 🔑 | ✅ Max 500 entries resolved synchronously; peer carries `path` since 2026-09-03 — see §5.3 |
| | GET | `/contacts` | 🔑 | ✅ Peer carries `path` since 2026-09-03 — see §5.3 |
| | POST | `/devices` | 🔑 | ✅ |
| | GET | `/devices` | 🔑 | ✅ |
| | DELETE | `/devices/{id}` | 🔑 | ✅ |
| | POST | `/keys/prekeys` | 🔑 | ✅ |
| | GET | `/keys/by-username/{username}` | 🔑 | ✅ Consumes one OTP prekey per device |
| | GET | `/keys/{userId}` | 🔑 | ✅ Consumes one OTP prekey per device |
| | POST | `/invites` | 🔑 | 🟡 Returns share text; server dispatches nothing |
| | GET | `/invites/{code}` | 🔓 | ✅ |
| | GET | `/i/{code}` | 🔓 | ✅ HTML; outside the `/api/v1` prefix |
| | GET | `/currencies` | 🔑 | ✅ |

### 6.6 Wallets

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | GET | `/wallets` | 🔑 | ✅ |
| | POST | `/wallets` | 🔑 | 🟡 Idempotent, but only NGN succeeds; a new account opens without a NIN and starts a 30-day grace (§5.23). `400 nigerian_phone_required` for a phone that is not `+234` (2026-12-01) |
| | GET | `/wallets/limits` | 🔑 | ✅ **New 2026-11-06.** NGN only. **Enforced since 2026-12-01**: sends, transfers, paid requests, payouts and card fundings are refused over the single, daily or monthly figure, and money in over `max_balance` (§5.30) |
| | GET | `/wallets/payin-details` | 🔑 | ✅ Returns object with `?walletId`, array without |
| | GET | `/wallets/beneficiaries` | 🔑 | 🟡 Read-only; rows appear only after a withdrawal |
| | GET | `/wallets/transactions` | 🔑 | ✅ Paginated |
| | GET | `/wallets/{walletId}/transactions` | 🔑 | ✅ Paginated |
| | POST | `/wallets/withdraw` | 🔐 | 🟡 NGN only; optimistic debit; no status lookup. Held to the tier limits since 2026-12-01; `403 kyc_required` with no tier in force, `403 account_restricted` (§5.30) |

### 6.7 Payments

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | POST | `/payments/send` | 🔐 | 🟡 NGN-only; no source wallet, no preview. Tier limits and `recipient_cannot_receive` since 2026-12-01 (§5.30) |
| | POST | `/payments/transfer` | 🔐 | 🟡 **New.** Direct, non-escrow, idempotent on `idempotencyKey`; NGN-only, targets a user id. Tier limits and `recipient_cannot_receive` since 2026-12-01 |
| | GET | `/payments/recipients` | 🔑 | ✅ **New.** Banking-only search, 20 rows, no phone returned |
| | GET | `/payments/recent-recipients` | 🔑 | ✅ **New.** Distinct recent sends, 15 rows |
| | POST | `/payments/{id}/accept` | 🔑 | ✅ `400 max_balance_exceeded` / `403 account_restricted` since 2026-12-01 |
| | POST | `/payments/{id}/decline` | 🔑 | ✅ |
| | POST | `/payments/request` | 🔑 | 🟡 NGN-only; no currency selection. `400 max_balance_exceeded` / `403 account_restricted` since 2026-12-01 |
| | POST | `/payments/{id}/pay` | 🔐 | 🟡 Empty body; no wallet choice, no mismatch amount. Tier limits and `recipient_cannot_receive` since 2026-12-01 |
| | POST | `/payments/{id}/cancel` | 🔑 | ✅ |

Escrow mechanics themselves are sound: a 24-hour hold scheduled through BullMQ, hold-before-write ordering so a rejected send leaves no payment row behind, idempotent expiry, and auto-return on decline or timeout.

**But no production payment has used them.** Per the #57 commit (2026-09-25), all six sends on production went through `POST /payments/transfer` — the mobile client's in-chat Send posts there — and each completed in the same millisecond it was created. The PRD's *Transfer Acceptance & Escrow* feature (§10.2, MVP Phase 3) is built on the server and bypassed by the client. See §5.11.

### 5.29 Status: 24-hour posts, end to end encrypted, with reports that hand over the key (2026-11-23)

**What shipped.** `beevia-db-schema` #39 (v0.0.58, merged 23 Nov 08:08 UTC: migration `0056_statuses`, twelve tables, `users.status_seen_by_enabled`, the admin module `statuses`), `beevia-api` #115 (09:09 UTC, which carries #114's commit) and #118 (10:13 UTC, which carries #117's), and `beevia-admin-api` #33 (10:14 UTC). A package update went ahead of them in all three repos a few hours earlier (`beevia-api` #113, `beevia-admin-api` #32, `beevia-db-schema` #37 and #38; no major version changed, and `beevia-admin-api` moved from schema 0.0.50 to 0.0.58). **Consumer operations go from 166 to 183** and admin from 76 to 85. WebSocket commands are unchanged: Status has no socket command, only four server events.

Status is **not in the PRD**, is not an item on any board, and has no client: neither `beevia-mobile` (`main` or `feat-forget-pin-fixes`) nor `beevia-admin` calls any of the 26 routes. It does not touch the four structural gaps of §4. `activeNgn()` is unchanged.

- **Posting.** `POST /statuses` takes text, or a completed photo (5 MB) or video (16 MB, 30 s) upload. The phone seals the text or caption and the file with a key made for that status, and seals that key once per viewer device. The server stores all three and can open none of them. A status lives exactly 24 hours on the database clock; a sweep every minute deletes expired ones with their files. Thirty a day.
- **Uploads resume.** `POST /statuses/uploads` opens an S3 multipart upload and returns one URL per 5 MB part; `GET /statuses/uploads/{id}` says which parts are stored; complete joins them and measures the file. This is the first multipart upload in the API.
- **Audience.** Eligible viewers are the current members of any 1:1 or group chat the poster has sent a message in, minus blocks either way and accounts that cannot sign in. It is fixed at posting. Of those, only the people the phone sealed a key for become recipients, so the phone can narrow the audience and the server cannot widen it.
- **Feed and rings.** `GET /statuses/feed` groups by person: unseen, viewed, then muted. Every 1:1 row of `GET /conversations` and `GET /conversations/{id}` now carries a `status` block for the ring around the avatar. This is a change to two live operations.
- **Seen by.** `POST /statuses/{id}/view` always marks a status seen for the viewer. The poster gets a receipt only while both people have Seen by and read receipts on, and the viewer list applies those settings when it is read, not when the view happened. `statusSeenByEnabled` is a new field on `/users/me/settings`.
- **Reactions and replies** are ordinary encrypted chat messages to the poster's 1:1 chat, marked with `refId` and `contentMeta.kind`. The server records only who reacted.
- **Reports.** `POST /statuses/{id}/report` takes the status key from the reporter. The server checks the key opens the stored status, then keeps the sealed status, the key and a copy of the file as evidence. The third different reporter hides the status until review. Evidence is deleted a set number of days after the case closes (90 by default, changed from the admin API).

**Why the report design matters.** This is the third way this codebase has answered "how do you moderate what you cannot read" (`admin-api-rfc.md` §5.1). A conversation report carries plaintext the reporter typed in, which they could have made up. A status report carries a key the server can check against what it already stores, so the evidence cannot be fabricated and nothing is disclosed that the poster did not post. It is still a deliberate, per-report exception to "the server can read nothing": after a report, Beevia holds the key and the content of that one status. That is a product and privacy decision, and it is recorded only in the code.

**Spec corrections that were wrong before today.** `GET`/`PATCH /users/me/settings` were documented with `messageHistorySyncEnabled` only. `readReceiptsEnabled` has been accepted and returned since `ae348eb` (30 Jul). The spec now has all three fields, and `UpdateSettingsRequest` no longer marks one of them required. The audit compares routes, so it could not see this.

**Open points.** From reading the code; nothing was run. They are in `suggestions.md` §4.21: no role holds `statuses` (**corrected 2026-12-04: Super Admin does, through the seed; §5.30**); the review deadlines are as long as a status lives; a deleted status cannot be reported; the evidence key is stored in the clear; the evidence file is served with a content type the poster chose; upload size is enforced only at complete; and the daily limit can be reset by deleting.

---

### 5.30 Tier limits enforced, access that ends at once, status appeals, and a three-step account deletion (2026-12-04)

**What shipped.** `beevia-api` #120 (1 Dec, 16:06 UTC; eight commits, whose messages describe findings from a live test on `api.dev`), #121 (1 Dec, 16:28 UTC), #122 (2 Dec, 21:17 UTC) and #123 with #124 (3 Dec, 19:04 UTC); `beevia-db-schema` #40 (v0.0.59, migration `0057_status_moderation`) and #41 (v0.0.60, migration `0058_account_deletions`). `beevia-api` pins schema 0.0.60. **Consumer operations go from 183 to 188**: three under `/statuses/notices` and two under `/users/me`. None was a proposed operation, so `openapi.proposed.yaml` is unchanged. WebSocket commands stay at 47. Twenty-one existing operations were updated in place in `openapi.yaml`. Everything below was read from the code on `origin/main` unless it says "per the commit"; nothing was run.

- **The KYC tier limits are enforced (#120, `f10cc98`).** A new `MoneyPolicyService` is asked before money moves, by the HTTP routes and the socket payment commands alike. Paying out (`POST /payments/send`, `/payments/transfer`, `/payments/{id}/pay`, `POST /wallets/withdraw`, `POST /cards/{id}/fund`) needs an `active` account and a tier in force, and must fit the single-transfer limit and the day's and month's outflow: `403 kyc_required`, `400 single_transfer_limit_exceeded` (`details.limit`), `400 daily_outflow_limit_exceeded` / `monthly_outflow_limit_exceeded` (`details.limit`, `details.remaining`). Taking money in (`POST /payments/{id}/accept`, `POST /payments/request`, `POST /topups/initialize`) must keep wallet plus cached card balances under the tier's maximum: `400 max_balance_exceeded`. Paying someone who is not `active` or would pass their maximum is `400 recipient_cannot_receive`, which does not say which. Per the commit, the live test had sent NGN 250,000 over the 200,000 Tier 2 limit and held NGN 100,000,000 against a 500,000 maximum. This closes the "reported, not applied" finding of §5.22 and §5.23.
- **What the limits do not cover.** A bank deposit and an already-paid top-up are credited whatever the balance, with a Slack warning (`max_balance_exceeded`) when the account ends up over. Moving money from a card back to the wallet checks only that the account is active. The checks read and then act with no lock, so parallel requests can each pass; the commit says so and names serialising a user's outflows as a follow-up. The monthly limit is still unseeded (§5.22), so it reads as no limit unless someone has set it. `kyc_holds`, Tier 3 and an admin route for the limits still have no code.
- **The NIN grace now has a consequence.** `effectiveTier` treats a BVN-only account as Tier 2 until `kyc_grace_until` and as Tier 0 after it, and Tier 0 means every limit is zero. Migration 0051 gave every existing banking user 30 days from the day it ran (about 6 Dec, §5.22). From that moment such a user who has not added a NIN gets `403 kyc_required` on every send, paid request, card funding **and bank withdrawal**, and cannot accept a send, request money or start a top-up. Their balance stays, and the only way to move it is `POST /kyc/nin`. On 24 Nov the end of the grace changed nothing; since 1 Dec it stops money. **Note 2026-12-07:** that date has passed with no change in code. Tier 0 also has a maximum balance of zero, so nobody can pay such an account (`400 recipient_cannot_receive`), while a bank deposit is still credited to it, and `DELETE /users/me` is blocked by `nonzero_balance` while it holds money. Accounts opened without a NIN since #104 (9 Nov) reach their own 30 days from 9 Dec. `beevia-mobile` `main` does offer the NIN step and shows a banner before and after the date; its chat payment actions show the error code instead of `message` (`suggestions.md` §5.18).
- **A restricted account loses money and keeps chat (#120).** `403 account_restricted` on all of the above, on `POST /cards` and on `POST /cards/{id}/withdraw`. Before, the money code looked only at the wallet's status.
- **Access ends when the account's status changes (#120, `99011f9`).** `JwtAuthGuard` now reads the user row on every authenticated request. `suspended`, `deactivated` and `deleted` get `403 account_suspended` / `account_deactivated` / `account_deleted`, and a token whose account is gone gets `401`. The socket handshake applies the same rule (`auth_error`). Per the commit, a suspended user kept the whole API until the access token expired, 24 hours on `api.dev`, and an open socket outlived the suspension entirely. Open sockets are closed from two places: `beevia-api` closes them when a user deletes their own account (`RealtimeService.endUserSockets`), and `beevia-admin-api` closes them when an admin action ends access (`1386cb4`, 1 Dec: `accountStatusToUser`, through the shared Redis adapter). Both send `account.status` `{ status }` first. The guard costs one extra read of the `users` row on every authenticated request.
- **Card transfers settle without the webhook (#120 `2c28d01`, #121).** Per the commit, Anchor has never sent a `cardTransfer.*` webhook to `api.dev`, so a funding it rejected stayed pending with the wallet debited. Now a `FAILED`, `REJECTED` or `REVERSED` status in Anchor's reply fails the transfer at once and refunds the wallet; a sweep every 5 minutes (BullMQ `card-transfer-reconcile`) looks up each transfer still pending after 5 minutes and settles it through the existing idempotent path; a transfer with no partner id raises one critical Slack alert for a person rather than being reversed blind. `POST /cards/{id}/terminate` refuses with `409 card_transfer_pending` while a transfer is open, and fund and withdraw refuse a card Anchor has not activated yet (`400 card_not_ready`). #121 closes a funding whose wallet debit fails as `failed`, so it no longer counts toward the card's limits. Nothing here changes §5.20: card limits still cap funding and not spending, a merchant payment still cannot be disputed, and `GET /cards/{id}/transactions` still returns kobo.
- **Smaller fixes in #120.** `POST /upgrade/bvn` now answers test BVNs locally, as `/kyc/bvn` does: the two modules built separate YouVerify configs and the upgrade one left `testIds` out, so per the commit a test number went to the real provider as a billed lookup. The BVN lookup and ownership steps on both ladders and `POST /wallets` refuse a phone that is not `+234` with `400 nigerian_phone_required`, before any provider call; per the commit a non-Nigerian number failed five times at Anchor and left the user waiting for a wallet. `payment.updated` and `activity.updated` now go to both parties for a send or request made outside a chat, with `conversation_id` and `message_id` null. The five socket payment ACKs carry the payment itself in `data`, no longer the REST envelope. Help search falls back to `en-US` (§5.17, closed).
- **Status notices and appeals (#122).** `GET /statuses/notices` lists the last 50 decisions about the caller's own statuses (`status_removed`, `warning`, `posting_suspended`, `appeal_upheld`, `appeal_overturned`), each with a sentence in the caller's language. `POST /statuses/notices/read` marks the ids given, or all. `POST /statuses/notices/{id}/appeal` takes one appeal per removal (a unique index on the case) with an optional message of up to 1,000 characters, while the notice's `appealable_until` is ahead. **The 14-day window is set by `beevia-admin-api`** (`APPEAL_WINDOW_DAYS`) when it writes the notice; this API only compares the date. Compliance has a 72-hour target (`STATUS_APPEAL_HOURS`). Errors: `400 status_not_appealable`, `404 status_notice_not_found`, `409 status_appeal_window_closed`, `409 status_appeal_exists`.
- **Compliance alerts (#122).** The existing 60-second status sweep now also claims, each once by a conditional update, urgent cases (`status.case_urgent`), cases past their target (`status.case_overdue`) and appeals past theirs (`status.appeal_overdue`), and sends them to the `admin:statuses` socket room through the shared Redis adapter, with a row in `admin_activity`. They are alerts only: nothing closes or escalates an unreviewed case.
- **Evidence and reopening (#122).** The evidence clock now starts at `retention_starts_at` (the closing, or the appeal decision), and evidence is kept while an appeal is open or the removal can still be appealed. Each deletion is written to an append-only audit table. A new reporter on a case in review no longer sets it back to open; a closed case that reopens starts over.
- **Still open on Status (§5.29).** No migration from 0056 to 0058 grants the `statuses` module to a role. **`Super Admin` nevertheless holds it, which corrects §5.29 and earlier editions:** `beevia-db-schema`'s `sync.yml` runs `pnpm db:migrate` and then `pnpm db:seed` after every release, and the seed grants every module to that role. No other role holds it and no Compliance role is seeded, so the two-person rules in `beevia-admin-api` #35 (a second admin approves an account suspension; someone other than the original reviewer decides an appeal) cannot be met until a second role is given the module. Whether the Sync runs succeeded in production is not visible. The daily limit still counts only statuses that exist. Open uploads are still not capped per user. The admin API still serves evidence media with the content type from the poster's sealed JSON, with no `nosniff` (`beevia-admin-api` `status-moderation.controller.ts`). Still no client and no PRD line.
- **Account deletion in three steps (#123, #124).** `GET /users/me/deletion-check` returns `can_delete` and every blocker. `POST /users/me/deletion-code` runs the same check and texts a 6-digit code whose SMS says it deletes the account. `DELETE /users/me` takes `{ code, reason?, details? }`, checks again, verifies the code, closes every card at Anchor, purges the user's statuses, writes the `account_deletions` record and tombstones the account. Blockers: a nonzero wallet balance; per card a pending transfer, a balance the partner could not confirm (`503`), a nonzero balance, or money still settling; open sends or requests on either side; pending payouts; pending top-ups. **Open disputes, support threads and status appeals do not block.** A blocked request answers with the first blocker's error and all of them in `details.blockers`.
- **`DELETE /users/me` lost its step-up token.** It was 🔐 and is now 🔑 plus the texted code. The code is 6 digits, lasts 5 minutes, allows 5 wrong tries and can be re-requested after 60 seconds, without limit (all `OTP_*` defaults). The PIN is no longer asked for, so the second factor is a text to the same phone that usually holds the session. The SMS wording ("to delete your account ... Don't share it") is the mitigation the commit names. With `OTP_ECHO` on, the code is also in the response as `dev_otp`.
- **What is kept and what goes.** Kept: an AES-256-GCM blob under `ACCOUNT_RECORDS_KEY` holding name, phone, email, date of birth, gender, address, **BVN and NIN**, KYC results, partner ids and deposit account numbers, for 5 years, then cleared by a daily job together with the user's `verification_logs`, `kyc_checks` and `address_verifications`, which sit as they are until then. `reason` and the free-text `details` are stored in the clear and are not cleared by that job. Removed: the `users` row is scrubbed and the phone number freed for a new signup; sessions, devices, address book, blocks, notification preferences and conversation memberships are deleted. Wallets are closed, not deleted, and the ledger stays. Messages stay in their conversations. While `ACCOUNT_RECORDS_KEY` is unset, steps 2 and 3 answer `503 deletion_unavailable` and nothing changes.
- **Partners.** Only the cards are closed at Anchor. The deposit account is not: a transfer to a deleted user's account number is still credited to the closed wallet and raises a critical Slack alert so a person refunds the sender. `user_vbas` rows (account number and account name) are not touched by the deletion transaction. The PRD's "deletion in progress" surface (§5, Flow 8) still does not exist.
- **Client.** `beevia-mobile` `main` calls none of the five new routes, has no delete-account call at all, and handles none of the new error codes (`kyc_required`, the three limit codes, `account_restricted`, `account_suspended`, `recipient_cannot_receive`, `nigerian_phone_required`) or the `account.status` event. On the unmerged branch `feat-status-delete-account` (`144a79d`, 3 Dec 21:15 UTC) the app calls 17 of the 20 `/statuses` routes (not the three notice routes) and all three deletion routes; its deletion screens disagree with the server on two reason values, on the blocker shape and on the lost-answer check (`suggestions.md` §4.22, points 26 to 31). Read, not run.

**Not changed in this range.** `PaymentService.activeNgn()` is still there (`payment.service.ts:555`, three call sites: send, transfer, request). The wrong-PIN lock is as §5.26 left it. There is still no HTTP rate limiter. Payments between two users who blocked each other are still allowed (§5.16). `isSubjectConsent: true` is still a constant sent to YouVerify. `KYC_RESET_ENABLED` is still guarded only by its default. `release.yml` is unchanged and still runs `pnpm db:migrate` and deploys on push to `main` without `needs: test`.

**Open points.** They are in `suggestions.md` §4.22: the end of the NIN grace now freezes balances (point 1); the limit checks read and then act (2); deletion no longer asks for the PIN and its code can be guessed in parallel (6, 7); what deletion leaves in the clear (11); and the two-person moderation rules with one role holding `statuses` (15).

---

### 5.31 A public delete-account web page, with the PIN back for banking accounts (2026-12-09)

**What shipped.** `beevia-api` #126 (9 Dec, 13:34 UTC) and #127 (9 Dec, 14:51 UTC), and `beevia-db-schema` #42 (v0.0.61, 9 Dec, 12:32 UTC; adds `source` to `account_deletions`, `app` or `web`). **Consumer operations go from 188 to 192**: four new routes under `/account-deletion`. None was a proposed operation, so `openapi.proposed.yaml` is unchanged. Everything below was read from the code on `origin/main`; nothing was run.

- **Why.** The commit names Google Play's rule that people can delete an account without installing the app. The routes serve the web designs one screen at a time (§6.4a). They are `@Public()`; the identity is the phone number and a texted code.
- **Flow.** `start` texts the code, `verify` consumes it and signs a token of its own type (`web_deletion`, `JWT_WEB_DELETION_TTL`, 15 minutes), `account` shows the summary and blockers, `confirm` deletes. `TokenService.verifyWebDeletion` refuses any other token type, and the service refuses a token whose account is no longer `active`. The deletion is `AccountDeletionService`'s with the same blockers, card closing and kept record as `DELETE /users/me` (§5.30), recorded with `source: web`. The app's endpoints are unchanged.
- **The PIN is asked on the web path, and only there.** #126 first confirmed a banking account with its date of birth and a Redis lock; #127 replaced that with the account PIN, through `AuthService.verifyPin`, so it shares the app's wrong-PIN lock (§5.26) and runs after the money checks, so a blocked account spends no attempt. `POST /account-deletion/verify-dob` and the date-of-birth settings were removed within the same day and never reached this workspace's spec. A chat-only account sends no PIN. **`DELETE /users/me` in the app still asks for the code only** (§5.30; `suggestions.md` §4.22.6), so the web path now asks for more than the app path does.
- **Limits.** Per hour: 5 codes per phone and 10 per address on `start`, 30 per address on `verify`. They fail open if Redis errors, with a log line. Express now trusts loopback (`trust proxy`), so `req.ip` is the caller's address behind the local nginx; the address-based limits depend on that being the only proxy.
- **Not changed.** There is still no general HTTP rate limiter (§5.30). The code is still the shared `OtpService`, so the parallel-guess shape in `suggestions.md` §4.22.7 applies to the web path too. `OTP_ECHO` echoes `dev_otp` from `start`. The page's origin must be added to `CORS_ORIGIN`; whether it has been is not visible from the code.
- **Client.** None. The page is a separate web front end that is not in any of the five repositories, and `beevia-mobile` `main` still calls no deletion route.

### 5.32 The app on `main` now calls what the last month shipped (2026-12-11)

**What merged.** `beevia-mobile` #73 (`7bd7047`, 11 Dec 07:50 UTC) brings both feature branches to `main`: six commits from 11 Nov to 9 Dec, 184 files. No server route changed, so the surface stays at 192 operations. Read from the code; nothing was built or run.

- **Now called from `main`.** The three `/auth/pin/reset` routes (§5.26), `message.edit` / `message.edited` and the catch-up `changes` (§5.28), `POST /calls/{id}/ringing` and `call.ringing`, the `/statuses` routes except the notice and appeal ones (§5.29, §5.30), and the three app deletion routes (§5.30). `deleted_for` is now read as the string the server sends.
- **This replaces** the "on a branch" and "no client" statements in §5.26, §5.29 and §5.30, which are left as written for their dates.
- **Still not handled on `main`.** The `account.status` event, the `account_*`, `kyc_required` and limit codes by name, `/statuses/notices` and the appeal, and the `call.ended` push.
- **Still disagreeing.** The delete-account screens send two reason values the server does not accept (`not_using`, `different_app`) and read blockers in a shape it does not send (`suggestions.md` §4.22, point 26). The biometric step-up is now offered only to accounts with `biometrics_enabled`, and the server still takes only a PIN (§5.11 of `suggestions.md`).
- **Not part of this.** The web delete-account page (§5.31) still has no front end in these repositories.

### 5.33 Live captions, switching a call between voice and video, and LiveKit webhooks that were being refused (2026-12-22)

**What merged.** `beevia-api` #131 to #137 (22 Dec, 07:24 to 07:38 UTC; head `0f2264c`), with `beevia-db-schema` #45 and #46 (v0.0.64, v0.0.65) and `beevia-admin-api` #39 (§3.19 of `admin-api-rfc.md`). Consumer operations go from 192 to **199**: five for live captions, `GET /calls/{id}` and `POST /calls/{id}/switch`. Read from the code; nothing was built or run.

- **The server never sees a caption.** Each phone turns its own user's speech into text and sends it to the other phone through LiveKit, where the receiver translates it. The server keeps the switch, the language list, each person's choice on a call (in Redis, for the life of the call) and the numbers a phone reports. The report route accepts numbers only: any other field is a 400, and both languages must be on the server's list so that a language tag cannot spell words. This is consistent with the E2EE position in §5.1 of `admin-api-rfc.md`; whether on-device speech recognition is acceptable under the PRD's privacy language is a product question the code does not answer.
- **Who gets it.** An admin switch (`enabled`) and a rollout (`test_users` or `everyone`). A call has captions only if everyone in the conversation is allowed; one person outside the test list turns them off for the call. Turning them off reaches live calls through the `call.captions` event, which carries the same body as `GET /calls/{id}/captions` and an `as_of` the phone uses to drop stale copies.
- **Voice and video switching.** `POST /calls/{id}/switch` (and the `call.switch` socket command, which takes the gateway to 48 commands) changes a connected call's `kind` for everyone and emits `call.switched`. A call that is still ringing or over is a `400 call_not_active`. Asking for the kind it already has is a quiet success.
- **A stuck call no longer blocks the chat.** `POST /conversations/{id}/calls` now closes an `active` call whose media room no longer exists (status `ended`, no end time, no card, no push) and starts the new one; if the SFU cannot be asked, the old call stays.
- **LiveKit webhooks.** `fix/livekit-webhooks-refused` (#137) makes the JSON body parser accept `application/webhook+json`, which is what LiveKit posts. The change's own comment says that without it every LiveKit webhook was refused. Nothing in the repositories shows whether production had been refusing them; the effect would be that `room_finished` never closed a call, which is the case the new abandoned-call check also covers.
- **A failure alert.** `caption_failures_high` is a new Slack alert type, raised from the reported failure counts.
- **Account deletion** now removes the person's saved caption languages.
- **Postman and docs.** The repository gained `docs/live-captions.md`, a draft of the phone-to-phone caption message that both mobile developers are asked to approve before the apps are built, and a Postman folder. The mobile branch `feat-captions` (`f7e66f2`, not merged) is where the client work is.
- **Not covered.** Whether captions are accurate or fast enough is exactly what the new report route and the admin metrics measure once phones send them; none do yet.

### 6.8 Chat, Calls, Attachments, Translate, Notifications, Activity, Statements, Help & Support, Disputes, Webhooks

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | POST | `/conversations` | 🔑 | ✅ Direct or group |
| | GET | `/conversations` | 🔑 | ✅ |
| | GET | `/conversations/{id}` | 🔑 | ✅ |
| | PATCH | `/conversations/{id}` | 🔑 | ✅ Admin only |
| | POST | `/conversations/{id}/members` | 🔑 | ✅ Max 64 incl. creator |
| | DELETE | `/conversations/{id}/members/{userId}` | 🔑 | ✅ Remove or leave |
| | POST | `/conversations/bulk` | 🔑 | ✅ Max 100 ids |
| | POST | `/conversations/{id}/archive` | 🔑 | ✅ |
| | POST | `/conversations/{id}/clear` | 🔑 | ✅ **New.** Per-user `cleared_seq` watermark; not undone by new messages |
| | POST | `/conversations/{id}/mute` | 🔑 | ✅ `null` unmutes; omitted mutes forever |
| | POST | `/conversations/{id}/report` | 🔑 | 🟡 **Widened 2026-09-17.** Takes `messages` (≤20, reporter-disclosed plaintext) + `blockContact`. No server-side decryption — see §5.9 |
| | GET | `/conversations/{id}/media` | 🔑 | ✅ |
| | GET | `/conversations/{id}/messages` | 🔑 | ✅ Seq-cursored |
| | POST | `/conversations/{id}/messages` | 🔑 | ✅ |
| | POST | `/messages/backfill` | 🔑 | ✅ Gated by the history-sync setting |
| | PATCH | `/messages/{id}` | 🔑 | ✅ **New 2026-11-16.** Edit own text message within 15 minutes; `message.edited` per device (§5.28) |
| | DELETE | `/messages/{id}` | 🔑 | ✅ `?forEveryone` (sender only). **Since 2026-11-16** "delete for me" works for any member, and delete for everyone reaches every member's devices (§5.2, §5.28) |
| | POST | `/messages/{id}/receipts` | 🔑 | ✅ |
| | POST | `/messages/{id}/reactions` | 🔑 | ✅ |
| | DELETE | `/messages/{id}/reactions/{emoji}` | 🔑 | ✅ |
| | POST | `/conversations/{id}/calls` | 🔑 | ✅ **One live call per conversation** (2026-10-23): a repeat tap returns your own call, the other side's live call is `400 call_already_in_progress`. A blocked direct pair gets `403 blocked` (2026-10-27) |
| | GET | `/conversations/{id}/calls` | 🔑 | ✅ |
| | GET | `/calls/{id}` | 🔑 | ✅ **New 2026-12-22.** The call as it stands (`status`, `kind`), no token; for a phone that missed `call.switched` or `call.update` while its socket was down (§5.33) |
| | POST | `/calls/{id}/switch` | 🔑 | ✅ **New 2026-12-22.** Voice ↔ video on a connected call, for everyone; `call.switched`; `400 call_not_active` while ringing or over. Mirrors `call.switch` (§5.33) |
| | GET | `/captions` | 🔑 | ✅ **New 2026-12-22.** `enabled`, the language list in picker order and my saved defaults (§5.33) |
| | PUT | `/captions/preferences` | 🔑 | ✅ **New 2026-12-22.** My default spoken and display languages; not consent |
| | PUT | `/captions/sessions/{id}` | 🔑 | ✅ **New 2026-12-22.** Numbers only; running totals, idempotent on `id`; `409 caption_session_mismatch` |
| | GET | `/calls/{id}/captions` | 🔑 | ✅ **New 2026-12-22.** Caption state of a call; same body as the `call.captions` event |
| | PUT | `/calls/{id}/captions` | 🔑 | ✅ **New 2026-12-22.** My `enabled`, `consented` and languages on this call; `403 captions_unavailable`, `409 call_not_live`, `503 captions_not_saved` |
| | POST | `/calls/{id}/ringing` | 🔑 | ✅ **New 2026-11-11.** Tells the caller the callee's phone rang; `400 own_call` for the caller; nothing stored |
| | POST | `/calls/{id}/answer` | 🔑 | ✅ |
| | POST | `/calls/{id}/decline` | 🔑 | ✅ |
| | POST | `/calls/{id}/end` | 🔑 | ✅ |
| | POST | `/attachments/upload-url` | 🔑 | ✅ |
| | POST | `/attachments/{id}/finalize` | 🔑 | ✅ Size enforced from the stored object |
| | POST | `/translate` | 🔑 | 🔴 **Stub engine — returns the input unchanged.** Unchanged on 2026-09-10: `TranslateModule` still binds `TRANSLATE_PORT` to `StubTranslateAdapter`. See §5.5 |
| | GET | `/translate/languages` | 🔑 | ✅ **New 2026-09-10.** Five languages, hardcoded in `device-language.ts`. **`POST /translate` is not validated against this list** — its `to` still accepts any 2–10 character string |
| | GET | `/translate/preferences` | 🔑 | ✅ **New.** App-wide language. Falls back to `Accept-Language` / `?deviceLanguage` without persisting the derivation; `source` and `is_explicit` say which it was |
| | PUT | `/translate/preferences` | 🔑 | ✅ **New.** Leaves per-conversation overrides untouched — separate column, separate table |
| | GET | `/translate/preferences/conversations/{conversationId}` | 🔑 | ✅ **New.** Returns `override`, `app_wide` and `source`, so precedence needs no client-side rule. 403 if the caller is not a current participant |
| | PUT | `/translate/preferences/conversations/{conversationId}` | 🔑 | ✅ **New.** `language: null` clears the override — a required, explicit value, so an empty body is a 400 |
| | DELETE | `/translate/preferences/conversations/{conversationId}` | 🔑 | ✅ **New.** Identical to `PUT … null`; returns the resulting state rather than 204 |
| | POST | `/notifications/token` | 🔑 | ✅ `pushProvider: voip` now stored in its own column (2026-10-24, §5.15) |
| | DELETE | `/notifications/token` | 🔑 | ✅ Body-based, not path-based |
| | GET | `/notifications/preferences` | 🔑 | ✅ |
| | PATCH | `/notifications/preferences` | 🔑 | ✅ |
| | POST | `/notifications/test` | 🔑 | ✅ |
| | GET | `/activity` | 🔑 | ✅ **New 2026-10-08.** Unified feed, keyset `cursor`, `filter`, `search` (names and payment notes only). Requires `X-Device-Id` (§5.14) |
| | GET | `/activity/unattended-count` | 🔑 | ✅ **New 2026-10-08.** Badge number only; same value as the feed's `unattended_count` |
| | POST | `/statements` | 🔑 | ✅ **New 2026-10-27.** `202`; generated and emailed in the background. PDF encrypted with the phone number (§5.16) |
| | GET | `/statements` | 🔑 | ✅ **New 2026-10-27.** Last 50 requests, newest first; the audit record, not the file |
| | GET | `/help/categories` | 🔑 | ✅ **New 2026-10-28.** Published FAQ categories with `icon` name and published-question count; `en-US` fallback (§5.17) |
| | GET | `/help/categories/{slug}` | 🔑 | ✅ **New 2026-10-28.** One category's question titles |
| | GET | `/help/search` | 🔑 | ✅ **New 2026-10-28.** `websearch_to_tsquery`, retried with OR'd terms on a miss. **Since 2026-12-01** it searches the caller's language and `en-US` together, one hit per answer (§5.30) |
| | GET | `/help/articles/{slug}` | 🔑 | ✅ **New 2026-10-28.** Markdown body plus the caller's own vote |
| | POST | `/help/articles/{slug}/feedback` | 🔑 | ✅ **New 2026-10-28.** `{helpful}`; one changeable vote per user |
| | POST | `/disputes` | 🔑 | 🟡 **Rebuilt 2026-11-03.** Receipt reference + reason enum + optional details and up to 5 uploaded screenshot URLs; server-built snapshot; the assistant takes a turn before the response; `409 dispute_already_open`. **Not card spending** (§5.19) |
| | GET | `/disputes` | 🔑 | ✅ The caller's threads of `kind: dispute`, newest first, unpaginated. **No `reason` on the row since 2026-11-03**; `title` is derived from it |
| | GET | `/disputes/open-count` | 🔑 | ✅ **New 2026-11-03.** The badge number |
| | GET | `/disputes/{id}` | 🔑 | ✅ One report with its messages and `resolution_note`; someone else's is `404 thread_not_found` |
| | GET | `/support/availability` | 🔑 | 🟡 **New 2026-11-03.** Online needs an available admin and `support_hours`. Nothing seeds or writes that table, so it is offline until someone does (`suggestions.md` §4.12) |
| | POST | `/support/chats` | 🔑 | ✅ **New 2026-11-03.** Always a new thread, with greeting and chips |
| | GET | `/support/chats` | 🔑 | ✅ **New 2026-11-03.** Chat history, newest first, unpaginated |
| | GET | `/support/threads/{id}` | 🔑 | ✅ **New 2026-11-03.** A chat or a dispute with its messages; `can_reply` false once resolved |
| | POST | `/support/threads/{id}/messages` | 🔑 | ✅ **New 2026-11-03.** Body, attachments or both; the assistant's reply is in the response while it holds the thread; `409 thread_resolved` |
| | POST | `/webhooks/anchor` | 🔓 | ✅ HMAC over raw body; deduped. **Processed no real delivery until 2026-09-03** — envelope mismatch, see §5.6. Now also syncs card lifecycle events |
| | POST | `/webhooks/livekit` | 🔓 | ✅ JWT in `Authorization` |

### 6.8a Statuses (20) — new 2026-11-23, not in the PRD

| | Method | Path | Auth | Status |
|---|---|---|---|---|
| | POST | `/statuses/uploads` | 🔑 | ✅ Opens a multipart upload; one URL per 5 MB part. Photo 5 MB, video 16 MB, checked on the declared size |
| | GET | `/statuses/uploads/{id}` | 🔑 | ✅ Which parts are stored, fresh URLs for the rest |
| | POST | `/statuses/uploads/{id}/complete` | 🔑 | 🟡 Joins the parts and measures the file. **The only point the real size is enforced** (`suggestions.md` §4.21) |
| | DELETE | `/statuses/uploads/{id}` | 🔑 | ✅ Cancel |
| | GET | `/statuses/audience` | 🔑 + device | ✅ Who a new status would reach, with devices used in the last 30 days |
| | POST | `/statuses` | 🔑 + device | 🟡 Text, photo or video; one sealed key per device; up to 5 private mentions. `403` while posting is suspended, `429` at 30 a day. **The count drops when a status is deleted** |
| | GET | `/statuses/feed` | 🔑 + device | ✅ Grouped by person: unseen, viewed, muted. Cursor paged |
| | GET | `/statuses/mine` | 🔑 + device | ✅ Own live statuses with `hidden`, mentions and `view_count` |
| | GET | `/statuses/mutes` | 🔑 | ✅ |
| | POST | `/statuses/mutes` | 🔑 | ✅ Idempotent; the muted person is never told |
| | DELETE | `/statuses/mutes/{userId}` | 🔑 | ✅ Idempotent |
| | GET | `/statuses/reports` | 🔑 | ✅ The caller's last 50 reports, with the outcome in their language |
| | GET | `/statuses/notices` | 🔑 | ✅ **New 2026-12-02.** The last 50 decisions about the caller's own statuses: removal, warning, posting suspension, appeal decision. A removal carries `can_appeal` and `appealable_until` |
| | POST | `/statuses/notices/read` | 🔑 | ✅ **New 2026-12-02.** The ids given, or all; returns `{ marked }`; a bare POST is accepted |
| | POST | `/statuses/notices/{id}/appeal` | 🔑 | 🟡 **New 2026-12-02.** `201`. One appeal per removal, inside the window the admin API set (14 days), optional message; Compliance has a 72-hour target. Deciding it needs the `statuses` permission, which only `Super Admin` holds, through the seed (§5.30), and someone other than the original reviewer |
| | GET | `/statuses/{id}` | 🔑 + device | ✅ Poster or recipient; everything else is the same `404` |
| | DELETE | `/statuses/{id}` | 🔑 | ✅ File, keys and audience go at once. **A report's evidence copy stays** |
| | GET | `/statuses/{id}/viewers` | 🔑 | ✅ Poster only; settings applied at read time |
| | POST | `/statuses/{id}/view` | 🔑 | ✅ Private seen mark; a receipt only while both share views |
| | POST | `/statuses/{id}/report` | 🔑 | 🟡 Reason, note, **the status key**. Third reporter hides the status. **Only a live status can be reported.** Review needs `statuses`, held by `Super Admin` only (`suggestions.md` §4.22) |

"🔑 + device" means `X-Device-Id` is required, as on the chat routes (§5.12). The server pushes `status.posted`, `status.removed` (`deleted`, `expired`, `hidden`), `status.viewed` and, from the admin API, `status.report_reviewed` and (since 2026-12-02) `status.notice`. There are no push notifications for Status.

### 6.9 WebSocket surface

**48 client commands** (re-counted from `@SubscribeMessage` on `origin/main`, 2026-12-22, after `call.switch`; the 47 of 2026-11-16 followed `message.edit`; the list below was last itemised on 2026-09-28 at 38 and omits the commands added since, such as `call.ringing`).   Commands: `sync.bootstrap`, `sync.messages`, `number.lookup`, `conversation.{create,get,update,join,leave,archive,unarchive,mute,report,media,clear}`, `conversation.members.{add,remove}`, `conversations.{list,bulk}`, `message.{send,backfill,delete,edit}`, `receipt.send`, `reaction.{add,remove}`, `call.{start,answer,decline,end}`, `typing.{start,stop}`, `presence.ping`, `ping`, `payment.{request,accept,decline,cancel,step_up,send}`.

**`payment.step_up` and `payment.send` (2026-09-25, `beevia-api` #57).** Until this merge the gateway carried every money command *except* the ones that debit the caller, because the step-up credential is an HTTP header and a socket message has none. #57 moves the gate onto the connection: `payment.step_up { stepUpToken }` verifies the token `POST /auth/step-up` mints (same `TokenService.verifyStepUp` the header guard now calls — one implementation, not two) and records `stepUpUntil` on that socket, set to the token's own expiry and never extended. `payment.send` takes the `POST /payments/send` body and answers `step_up_required` until the socket is armed. The arming is per socket, so a second connection is not armed by the first. `payment.pay` does not exist; paying a request stays REST-only.

**The transports are not at parity in either direction**, which is worth stating explicitly because both docs and the Postman collection imply they are:

| Capability | REST | WS |
|---|---|---|
| Typing indicators | — | ✅ |
| Presence | — | ✅ |
| Bootstrap sync | — | ✅ |
| Join / leave a room | — | ✅ |
| Explicit unarchive command | via `{archived:false}` | ✅ dedicated |
| Attachments | ✅ | — (binary never over WS, by design) |
| Payments: send (escrow), request, accept, decline, cancel | ✅ | ✅ — send since 2026-09-25, armed per socket via `payment.step_up` |
| Payments: pay a request, direct transfer | ✅ | — |
| Wallets, KYC | ✅ | — |

**Changes on 2026-12-22 (§5.33).** One command was added, `call.switch` (`{ callId, kind }`, mirrors `POST /calls/{id}/switch`), taking the count to 48. Two events are new: `call.switched` `{ call_id, conversation_id, kind, user_id, at }` to every member's devices, and `call.captions`, the body of `GET /calls/{id}/captions`.

**Changes on 2026-12-01 (`beevia-api` #120, §5.30).** No command was added; the count stays 47. The ACKs of `payment.send`, `payment.request`, `payment.accept`, `payment.decline` and `payment.cancel` are now `{ ok, request_id, data: <payment> }`; before, `data` held the whole REST envelope and the payment sat at `data.data`, which per the commit the app parsed as an empty payment. `payment.updated` and `activity.updated` are emitted for payments made outside a chat as well, with `conversation_id` and `message_id` null. The handshake now refuses a suspended, deactivated or deleted account (`auth_error` with `account_suspended` / `account_deactivated` / `account_deleted`), and a new server event `account.status` `{ status }` is sent before the sockets of an account are closed, by this API when a user deletes their own account and by `beevia-admin-api` when an admin action ends access. The same tier-limit and account-status errors as the REST routes come back on the payment commands, since both call `PaymentService`. Since 2 Dec the API also emits `status.case_urgent`, `status.case_overdue`, `status.appeal_overdue` and `status.appeal_received` to the admin room `admin:statuses`; those go to `beevia-admin-api` clients, not to the app.

Typing and presence being WS-only is correct — they are ephemeral. `sync.bootstrap` having no REST equivalent is a genuine hole: a client that cannot open a socket has no single call to establish initial state.

**Parity was maintained on 2026-09-17** when reporting widened: `conversation.report` took the same `messages` / `blockContact` fields in the same commit as the REST route, by sharing one `reportFields` object between the two Zod schemas rather than copying it. That is the right shape for a dual-transport API and the first time in this file the two have been widened together (§5.9). It also caused the day's production incident — see `suggestions.md` — because `sentAt: z.coerce.date()` is a type the new Swagger version could not render.

---

## 7. Proposed surface

The file [`openapi.proposed.yaml`](./openapi.proposed.yaml) holds 29 net-new operations with full schemas, alongside the 3 live-endpoint modifications described in §7.1 — 32 operations in the file. **2026-11-06:** `GET /kyc/status` and `GET /wallets/limits` shipped and were removed from the file. **Note 2026-11-03: the tables below have drifted from the file and were not rewritten this cycle.** §7.3 and §7.5 still list 11 operations that have since shipped (eight under `/cards`, plus `GET /wallets/banks`, `POST /wallets/resolve-account` and `DELETE /wallets/beneficiaries/{beneficiaryId}`), and `GET /contacts/sync/status` is in the file but not listed. Treat the file as authoritative. Each conforms to the existing conventions: `/api/v1` prefix, standard envelope, snake_case responses, camelCase Zod-validated request bodies, `JwtAuthGuard` by default, `StepUpGuard` on anything that moves money or is irreversible.

### 7.1 FX (3) — closes §4.1

| Method | Path | Auth | PRD |
|---|---|---|---|
| GET | `/fx/rates` | 🔑 | §1.2, §5.2, Flows 5–6 |
| POST | `/fx/quotes` | 🔑 | §5.2, §10.2 |
| GET | `/fx/quotes/{quoteId}` | 🔑 | Flows 5–6 |

Plus three **modifications to live endpoints**, restated in their target state under the `MODIFICATIONS TO LIVE ENDPOINTS` section of `openapi.proposed.yaml`:

| Live endpoint | Widened by |
|---|---|
| `POST /payments/send` | `sourceWalletId`, `quoteId` |
| `POST /payments/request` | `currencyCode` (the currency to *receive*) |
| `POST /payments/{id}/pay` | a body at all — `sourceWalletId`, `quoteId`, `amount` |

When one of these ships, update the operation in `openapi.yaml` and **delete** it from the proposed file — do not move the block wholesale, or the live spec will advertise fields the API does not accept.

Quotes are single-use and short-lived. Expiry returns `quote_expired` and the client re-quotes — never extend a quote in place, or the rate the user confirmed stops being the rate that settles.

### 7.2 Payments (4) — closes §4.4

| Method | Path | Auth | PRD |
|---|---|---|---|
| GET | `/payments` | 🔑 | §8.2, §10.2 |
| GET | `/payments/{id}` | 🔑 | §10.2 |
| POST | `/payments/send/preview` | 🔑 | Flow 5 + edge cases |
| POST | `/payments/request/preview` | 🔑 | §8.2, Flow 6 |

*(`POST /payments/{id}/dispute` shipped on 2026-10-28 as `POST /disputes`, keyed by receipt reference rather than payment id. See §5.18. It now lives in `openapi.yaml`.)*

Previews deliberately require **no** step-up: they move no money, and requiring one would reintroduce the ordering problem they exist to fix. `request/preview` always returns `is_binding: false` and no quote id, keeping the PRD's non-binding-preview requirement enforceable in the UI.

### 7.3 Cards (8 + 1 webhook) — closes §4.2

| Method | Path | Auth |
|---|---|---|
| GET | `/cards` | 🔑 |
| POST | `/cards` | 🔐 |
| GET | `/cards/{cardId}` | 🔑 |
| DELETE | `/cards/{cardId}` | 🔐 |
| POST | `/cards/{cardId}/reveal` | 🔐 |
| POST | `/cards/{cardId}/freeze` | 🔑 |
| POST | `/cards/{cardId}/unfreeze` | 🔐 |
| GET | `/cards/{cardId}/transactions` | 🔑 |
| POST | `/webhooks/cards` | 🔓 |

Requires: a `cards` table, a `card_issuance` value on `provider_capability`, and an issuer adapter under `src/providers/`. No PAN or CVV is ever persisted — `reveal` proxies the issuer per call, and that route should be excluded from body logging.

### 7.4 KYC (2) — closes §4.3

| Method | Path | Auth |
|---|---|---|
| GET | `/kyc/requirements?currency=` | 🔑 |
| POST | `/kyc/international/start` | 🔑 |

`GET /kyc/status` shipped on 2026-11-06 for the local ladder and left this section (§5.22). What remains is the per-currency answer and the international start.

### 7.5 Wallets (7)

| Method | Path | Auth |
|---|---|---|
| GET | `/wallets/{walletId}` | 🔑 |
| GET | `/wallets/banks` | 🔑 |
| POST | `/wallets/resolve-account` | 🔑 |
| POST | `/wallets/beneficiaries` | 🔑 |
| DELETE | `/wallets/beneficiaries/{beneficiaryId}` | 🔑 |
| GET | `/wallets/transactions/{transactionId}` | 🔑 |
| GET | `/wallets/withdrawals/{reference}` | 🔑 |

`resolve-account` needs no new integration — `account_resolution` is already a routable capability.

### 7.6 Users, privacy & sessions (10)

| Method | Path | Auth | PRD |
|---|---|---|---|
| GET | `/users/me/consents` | 🔑 | §10.4 |
| PATCH | `/users/me/consents` | 🔑 | §10.4 |
| GET | `/users/me/limits` | 🔑 | §3.2 |
| PATCH | `/users/me/limits` | 🔐 | §3.2 |
| GET | `/users/me/deletion` | 🔑 | Flow 8, §7.4 |
| POST | `/users/me/exports` | 🔐 | §6.4 |
| GET | `/users/me/exports/{exportId}` | 🔑 | §6.4 |
| GET | `/auth/sessions` | 🔑 | §8.3 |
| DELETE | `/auth/sessions` | 🔐 | §8.3 |
| DELETE | `/auth/sessions/{sessionId}` | 🔐 | §8.3 |

Session listing is a projection of the existing `sessions` table — no new storage.

### 7.7 Translation (1)

| Method | Path | Auth |
|---|---|---|
| POST | `/translate/batch` | 🔑 |

Batch reports failures **per item** rather than failing the batch, so the PRD's fallback ("original message still shown, with a clear notice") stays renderable row by row.

**Four of this section's five operations shipped on 2026-09-10**, and none of them shipped at the path proposed here:

| Was proposed | Shipped as |
|---|---|
| `GET /translate/languages` | `GET /translate/languages` — same path, different shape: an object `{ languages: [{ value, label }] }`, not a bare array, and no detection flag |
| `GET`/`PATCH /users/me/translation` | `GET`/`PUT /translate/preferences` |
| `PATCH /conversations/{id}/translation` | `GET`/`PUT`/`DELETE /translate/preferences/conversations/{conversationId}` |

The shipped surface is better than what was proposed on precedence and on clearing an override, and **short of it on one thing that matters: there is no on/off flag.** See §5.5a. `POST /translate/batch` is the only survivor, and it is probably obsolete for the on-device design.

### 7.8 Attachments, platform (3)

| Method | Path | Auth |
|---|---|---|
| GET | `/attachments/{attachmentId}/download-url` | 🔑 |
| GET | `/health` | 🔓 |
| GET | `/status` | 🔑 |

*(`DELETE /messages/{id}` was proposed here in the last revision and has since shipped — see §5.2. It now lives in `openapi.yaml`.)*

`GET /status` returns user-facing banner copy per capability. That copy must never instruct the user to contact the partner — §8.3 is explicit that Beevia owns escalation.

*(`/support/tickets` shipped on 2026-11-03 as `/support/chats` and `/support/threads/{id}`, in a different shape. See §5.19. Partner escalation fields remain unbuilt.)*

---

## 8. Suggested sequencing

Ordered by unblocked value per unit of work, not by PRD section order.

**Phase A — read paths and state visibility.** No new integrations; unblocks client work immediately.
`GET /payments`, `GET /payments/{id}`, ~~`GET /kyc/status`~~ (shipped 2026-11-06, local ladder), `GET /kyc/requirements`, `GET /wallets/{walletId}`, `GET /wallets/transactions/{transactionId}`, `GET /wallets/withdrawals/{reference}`, `GET /auth/sessions` + revocation, `GET /health`.

**Phase B — pre-confirmation safety.** Removes the "submit and read the error" pattern from money flows.
`POST /payments/send/preview`, `GET /wallets/banks`, `POST /wallets/resolve-account`, ~~`GET /wallets/limits`~~ (shipped 2026-11-06; enforced since 2026-12-01), `GET /status`.

**Phase C — multi-currency.** The largest piece; needs a second rail, an FX provider, and ledger columns for applied conversions.
`/fx/*`, request/response extensions on send / request / pay, `POST /kyc/international/start`, `POST /payments/request/preview`.

**Phase D — cards.** Needs an issuer partner; self-contained once chosen. Maps to PRD Phase 4.
`/cards/*`, `POST /webhooks/cards`.

**Phase E — compliance and support.** Required before public launch per §11 Phase 4 and §12.4.
Consents, limits mutation, deletion status, data export, partner escalation. (Disputes shipped 2026-10-28, §5.18; support threads 2026-11-03, §5.19.)

**Ongoing, no phase:** translation preferences and batch, single-attachment presign, beneficiary CRUD, and converging `/upgrade/*` with `/kyc/*` (§5.1).

### 8.1 Sequencing note after this cycle

Nothing from Phases A–E shipped in the last cycle. The ten new endpoints were chat, profile and onboarding work, plus a second KYC ladder. That is a coherent product direction, but it means the distance between the implementation and the PRD has not narrowed — and two of the four structural gaps (**FX** and **cards**) are the long-lead items that need a partner selected before engineering can even start.

If public launch is still the goal on the PRD's timeline, **Phase C and Phase D need a partner decision now**, independently of whether any code is written this month. Everything else on this list is work the team can do unblocked; those two are not.

---

## 9. Open questions

0. **Is multi-currency still in MVP scope?** Two cycles have now passed with `activeNgn()` untouched while other work shipped. Either the PRD's multi-currency framing should be re-scoped to a post-launch phase, or FX needs to become the active workstream. The current state — documented as core, treated as later — is the expensive option, because it leaves the API shape unsettled for every client that touches money.

1. **Where does conversion happen?** Beevia's ledger is the source of truth for balances, and the partner moves cash. For a cross-currency send, does the ledger record two entries at a locked rate with the partner settling later, or does the partner quote and convert atomically? This determines whether `FxQuote` is a Beevia record or a partner reference, and whether a failed conversion is a ledger reversal or a partner-side rollback.

2. **Mismatched request payments.** Flow 6 permits the payer to pay an amount different from the request, after which the requester must accept or decline. Does the difference sit in the same escrow the exact-match case bypasses, and does an FX quote survive that second acceptance window or require a re-quote?

3. **What is `kyc_level`?** It is an integer with no documented mapping. Before `GET /kyc/status` can be built, the tier → level → unlocked-currency relationship needs to be written down.

4. **Non-Nigerian users.** `POST /auth/register` accepts any ISO country code and `bvn` is Nigeria-specific. What does onboarding look like for a UK or EU user today — is `chat_only` the only viable path until the international tier exists?

5. **Card issuance currency.** Cards link to a wallet, and only NGN wallets exist. Does the first card ship NGN-only, or does card issuance block on the second rail?

6. **Group payments.** Conversations support up to 64 members, but payments are strictly peer-to-peer against a phone number. The PRD scopes MVP payments to a "conversation partner", so this is presumably intentional — worth confirming rather than leaving implicit.

7. **`documents/` is gitignored.** Code comments cite `documents/api-surface.md`, `documents/chat-engine-plan.md`, `documents/ledger-wallets-payments-plan.md` and `documents/onboarding-flow.md` as canonical, and the Postman description names `documents/api-surface.md` as the full planned surface — but the directory is listed in `beevia-api/.gitignore`. No collaborator can read the documents the code treats as authoritative. See [`suggestions.md`](./suggestions.md) §2.1.
