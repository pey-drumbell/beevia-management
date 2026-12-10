# Beevia — Project Status

**As of 2026-12-10** · Sprint **1002** (21 Oct → 5 Nov, **ended thirty-five days ago, day 51**): **63 items, 44 leaves: 1 To do · 2 In progress · 33 REVIEW/QA · 0 BLOCKED · 8 Done** · Sprint **0901-admin** (3 Sep → 22 Sep): closed, 12 of 12 items Done · Sprint **0902** (30 Sep → 15 Oct): swept 21 Oct, static · Sprint **0901** (3 Sep → 22 Sep): closed 30 Sep, static · Sprint **08-01** (11 Aug → 28 Aug): closed 3 Sep
Sources: **All three board exports completed today (about 15:00 UTC), and every audit trail, and every CSV, is identical to the 9 Dec one.** `sprint-board-exports/beevia-sprint-board-2026-12-10.csv` + `beevia-activity-2026-12-10.json` (64 items, sprint 08-01, frozen); `sprint-board-exports/admin/beevia-admin-sprint-board-2026-12-10.csv` + its activity sidecar (12 items, sprint 0901-admin); the read-only scratch export of sprint **1002 (63 items)** in `/tmp/beevia-scratch/dec10/1002/`. All five repos were read at `origin/main`, with their remote branches. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were read through a `git archive` shadow, because their working trees are still `diverged`.

Scope: five boards, kept separate and never summed. **Code and board window: 9 Dec 15:05 UTC → 10 Dec 15:03 UTC, one day.**

---

## Quick overview

> **Almost nothing moved: the only change in a day is a new `beevia-admin` workflow that deploys the dashboard to Vercel production on every push to `main`, with no test or build step in the repository's own workflow and a shared workflow this workspace cannot read. No board moved (29 days since 1002's last action), the NIN freeze's second wave is in its second day with no recorded decision, and none of yesterday's 37 recommendations became newly met. API surface unchanged at 192 / 93, audit clean on the first run; MVP estimate unchanged at 68.52 (≈69%).**

| Metric | 9 Dec | 10 Dec | Δ |
|---|---:|---:|---|
| Next accounts to reach their own 30 days | from about 09:47 UTC on 9 Dec | **under way since 09:47 UTC on 9 Dec** | accounts opened without a NIN since `beevia-api` #104 |
| Recorded decision on what a lapsed account may do | none | **none** | |
| Reminder sent outside the app before the date | none in the code | **none in the code** | unchanged |
| Admin API / support assistant read NIN status or grace date | neither | **neither** | no file touched |
| Public route that tells a frozen account to "withdraw in the app" to delete itself | `GET /account-deletion/account` | **`GET /account-deletion/account`** | unchanged, §3.2 |
| Chat shows the error code on a refused payment | yes | **yes** | `payment_events.dart:42` unchanged |
| Person-authored commits on any branch in the window (non-merge) | 4 (+3 merge commits) | **1** (+1 merge commit) | the dashboard's deploy workflow, §3.6 |
| Pull requests merged in the window | 3 | **1** | `beevia-admin` #1, the first pull request in that repository |
| Board actions on 1002 since the previous export | 0 | **0** | last action 11 Nov 06:53 UTC, **29.3 days** ago |
| Board actions on 0901-admin since the previous export | 0 | **0** | last action 18 Nov 15:03 UTC, 22.0 days ago |
| Sprint 1002 items (leaves + parents) | 63 (44+19) | **63 (44+19)** | none added, none removed |
| Sprint 1002 leaves To do / In progress / REVIEW/QA / BLOCKED / Done | 1 / 2 / 33 / 0 / 8 | **1 / 2 / 33 / 0 / 8** | no change since 11 Nov |
| Transitions into REVIEW/QA, last 7 days (leaves) | 0 | **0** | |
| Items that left REVIEW/QA on 1002, ever | 0 | **0** | |
| 1002 REVIEW/QA leaves with matching **merged** code | 24 of 33 | **24 of 33** | carried; nothing on 1002 merged |
| API surface (consumer / admin) | 192 / 93 | **192 / 93** | no route added or removed |
| Proposed operations (consumer / admin) | 32 / 18 | **32 / 18** | |
| Mobile branch furthest ahead of `main` | 6 commits | **6 commits** | `feat-status-delete-account` `f0fd045`; still no PR for either branch |
| iOS build number on the furthest branch / on `main` | 16 / 10 | **16 / 10** | 1.1.7 against 1.1.1 |
| Dependabot branches open on `beevia-mobile` | 8 | **8** | none updated today |
| Repos that deploy production on push with no test gate visible | 3 (the backends) | **4** | `beevia-admin` joins, §3.6 |
| `beevia-admin` days since a commit by its owner | 40.0 | **41.0** | the one commit today is the backend lead's |
| `beevia-mobile` days since `main` moved / since a person's commit on any branch | 29.0 / 0.0 | **30.0 / 1.0** | |
| `beevia-api` / `beevia-admin-api` / `beevia-db-schema` days since a person's commit | 0.0 / 6.7 / 0.1 | **1.0 / 7.7 / 1.1** | |
| Estimation points set (1002) | 0/63 | **0/63** | |
| MVP readiness (estimate) | ≈69% (68.52) | **≈69%** (68.52) | 0 |

**Nothing in the 9 Dec edition needed correcting.** Its spec and RFC changes still hold: the shadow audit was clean on the first run today (192 and 93, both specs healthy), and the `securitySchemes` block it added is still in `openapi.yaml`. The in-repo audit's three "problems" are the phantom lines from the three `diverged` working trees, as before, and were not acted on.

**Team, at a glance:**

| Person | Owns | Board leaves | Submissions (7d) | Median cycle | Open WIP | Commits (7d) | Flag |
|---|---|---|---:|---|---|---:|---|
| Ayomikun Araoye | backend + admin API | **1002: 18** (16 REVIEW/QA, 2 Done) · `I392` shared · 0901-admin: 4, all Done | **0** (last own: `I362`, 11 Nov) | 1.48 d (n=22) | none | **8** (5 `beevia-api`, 2 `beevia-db-schema`, 1 `beevia-admin`), under `Phoenixdadhev` | Today's one commit is the dashboard's deploy workflow. Yesterday's web page still has no board item |
| David Samuel | mobile | **1002: 16** (1 To do, 2 In progress, 11 REVIEW/QA, 2 Done) · `I392` shared | **0** | 0.99 d (n=36) | 2: `I331` (**49.2 d**), `I361` (37.3 d). Both have code on `main` | **2**, 3 Dec and 9 Dec, under `Davidtariq96` | No commit today. Status branch 6 ahead of `main`, build 16, no PR. Chat error text is still a one-line fix |
| Philip Chidera | design | **1002: 7** (4 REVIEW/QA, 3 Done) · `I392` shared (Done) | 0 | 0.89 d (n=3) | none | n/a | No board action in 38.0 days |
| Promise Udo | admin dashboard | 0901-admin: 4, all Done · **1002: 0** | 0 | n/a | none | **0** (`beevia-admin`, last 30 Oct) | No commit in 41.0 days; no item open on any board. The dashboard got deploy plumbing today, from the backend lead |

**The three questions for standup:** (1) **How many accounts are frozen today, and what do they hold?** One read-only query answers it (§3.3); the second wave is now in its second day. (2) **What does the shared Vercel workflow run before it deploys, and who may change it?** The dashboard now goes to production on every push to `main` through a workflow in the organisation's `.github` repository, referenced at `@main`, which this workspace cannot read (§3.6). (3) **What are you each working on that is not on the board?** The web delete-account page, the status work and today's deploy workflow have no item on any board. That is a question, not a finding about anyone.

**The three things worth knowing:**

1. **The freeze is rolling, and nothing about it changed overnight.** Every bank account opened without a NIN gets its own 30 days, counted from the day the account opens, and since 9 Dec accounts can lapse on any day. Nothing outside the app warns a person, neither the admin console nor the support assistant reads the NIN or the date, and the public delete-account page still sends a person holding a balance to "withdraw in the app", which a frozen account is refused. Whether any real account is affected cannot be seen from here.

2. **The dashboard now deploys itself to production, and nothing in its repository tests first.** `beevia-admin` #1 (10 Dec, 12:30 UTC) adds a workflow that calls an organisation-level `vercel-deploy.yml@main` on every push to `main`, and on manual dispatch. It is the first workflow and the first pull request in that repository. It is the fourth repository that reaches production on push; the other three are the backends, which still skip their own test gate. Read from the file; whether the shared workflow builds or tests first is not visible from here.

3. **The boards and the review queue did not move, for the 29th day.** No board action on any of the five boards, the same 36 non-Done leaves on 1002 (now 35 days past its end, with no successor), no pull request for either mobile branch, and 0 of the 37 recommendations newly met (§7). The work that is happening, the web page, the status branch and the deploy workflow, is on no board.

**If you read nothing else:** run the query in §3.3 today, and settle what a frozen account holding money is allowed to do before the web page goes live.

---

## 1. Board movement

### 1.1 All three boards read; none moved, again

| Board | Items | Last action | Since the 9 Dec export |
|---|---:|---|---|
| 1002 (live, scratch export) | 63 (44 leaves + 19 parents) | 11 Nov 06:53 UTC, 29.3 days ago | **0 actions.** Sidecar byte-identical; CSV identical apart from its export date |
| 0901-admin | 12 (8 leaves + 4 parents), all Done | 18 Nov 15:03 UTC, 22.0 days ago | **0 actions.** Same comparison, same result |
| 08-01 (the in-repo main export) | 64 (41 leaves + 23 parents), all Done | 3 Sep | **0 actions.** The audit's `SINCE` block reports no change, as it must for a closed sprint |
| 0902, 0901 | closed | 21 Oct, 30 Sep | not re-exported; the 4 Dec copies were used for cycle times |

Zoho's sprint list, checked after the exports (the exporter's "no sprint matches" message), is `['1002', '0902', '0901', '08-01', '0702', '0701']` for Beevia and `['0901-admin']` for the admin project: **no successor to 1002 on either board.** `ZOHO_SPRINT_FILTER` still points at 08-01.

### 1.2 Thirty-five days past 1002's end

36 of its 44 leaves are not Done: 33 in REVIEW/QA, 2 In progress (`I331`, `I361`) and 1 To do (`I373`). **No item on 1002 mentions the NIN, the grace period, account deletion or the web page.** Status, account deletion (both the app's and the web page), tier enforcement, message edit, Forgot PIN, the dashboard's deploy workflow and both mobile branches are still on no board.

---

## 2. Sprint 1002: what is in review, and whether the code exists

Unchanged since 11 Nov, and no 1002 item's code reached `main` today (the only merge was a CI file), so the 4 Dec mapping is carried.

| REVIEW/QA leaves (33) | Count | Items |
|---|---:|---|
| Backend, matching merged code | 12 | `I366`, `I335`, `I338`, `I341`, `I332`, `I344`, `I347`, `I350`, `I352`, `I387`, `I391`, `I362` |
| Mobile, matching merged code | 12 | `I334`, `I337`, `I340`, `I343`, `I346`, `I354`, `I357`, `I365`, `I369`, `I376`, `I390`, `I386` |
| Backend, already existed or no identifiable change | 3 | `I370`, `I377`, `I358` |
| Moved to review, no matching code | 2 | `I348` (dashboard screen is mock only), `I372` (no code, not buildable as written) |
| Design | 4 | `I364`, `I368`, `I375`, `I389` (design files are not in git) |

`I380`, `I384` and part of `I381` are Done without matching merged code. `I390` and `I359` are still unassigned.

---

## 3. Code, API surface and spec drift

**No drift today.** Against a fresh `git archive` shadow of `origin/main` the audit's first run reported 192 routes in code and 192 in `openapi.yaml`, 93 and 93 in `openapi.admin.yaml`, proposed 32 / 18, all four specs healthy, exit 0. No spec or RFC was edited. The in-repo audit exits 1 with the same phantom lines as yesterday from the three `diverged` working trees (2 undocumented and 63 documented-not-in-code for the consumer API, 59 for the admin API); it was not acted on. Its `SINCE 2026-12-09` block reports no net change and 0 items left review, 0 newly done, 0 entered review.

| Repo | `origin/main` | Since 9 Dec |
|---|---|---|
| `beevia-api` | `dc5767d` | unchanged |
| `beevia-admin-api` | `d49641d` | unchanged (pins schema 0.0.59) |
| `beevia-db-schema` | `b53bc3d` (v0.0.61) | unchanged |
| `beevia-admin` | **`c189638`** (was `64304ef`, 30 Oct) | **+2 commits, PR #1; one workflow file added** |
| `beevia-mobile` | `e40116d` (10 Nov) | `main` unchanged; `feat-status-delete-account` still `f0fd045` |

Everything below was read from the code; nothing was run and no database was looked at.

### 3.1 Carried from 9 Dec: the public delete-account web page (#126, #127, schema #42)

The commit names Google Play's rule that people can delete an account without installing the app. The four routes are public, under `/account-deletion`, one per screen of the web designs:

| Step | Route | What it does |
|---|---|---|
| 1 | `POST /account-deletion/start` | Texts a 6-digit code to the account's phone; returns the number masked. 404 `account_not_found` for an unknown or deleted number; 403 `account_<status>` for a suspended, deactivated or restricted account. 5 codes an hour per number, 10 per address |
| 2 | `POST /account-deletion/verify` | The right code buys a `deletion_token` (a JWT of its own type, 15 minutes). Returns `account_type` and `requires_pin`. 30 an hour per address |
| 3 | `GET /account-deletion/account` | Name, masked phone, wallets, cards, `pending_transactions`, `can_delete` and `blockers`, with the app's blocker codes |
| 4 | `POST /account-deletion/confirm` | Deletes. A banking account sends its PIN; a chat-only one sends none |

- **The deletion itself is the app's.** Same blockers, same closing of cards at the card partner, same encrypted 5-year record, now stamped `source: web` (schema 0.0.61, migration 0059, an additive enum and a defaulted column). The app's endpoints are unchanged.
- **The PIN changed mid-day.** #126 first confirmed a banking account with its date of birth and a Redis lock; #127 replaced it with the account PIN, through `AuthService.verifyPin`, so it shares the app's wrong-PIN lock and runs after the money checks. `verify-dob` never reached this workspace's spec.
- **Limits are Redis counters that fail open,** with a log line, because the code's own cooldown and attempt limits still hold. Express now trusts loopback (`trust proxy`), so the address-based limits count the caller only while nginx on the same host is the one proxy.
- **No front end for it is in any of the five repositories.** The page is somewhere else. Its origin has to be added to `CORS_ORIGIN`; whether that has been done is not visible.

### 3.2 Carried: how it meets the freeze, and the app's own deletion

- **A frozen account with money cannot use it.** `nonzero_balance` blocks deletion whatever the tier, and the page's guidance is to withdraw in the app. A Tier 0 account is refused `POST /wallets/withdraw` with `403 kyc_required`. So the only way out is `POST /kyc/nin`, and the page does not say so. The same dead end existed in the app's flow (7 Dec §3.4); a public page for Google Play reviewers and the public makes it easier to meet. Inferred from reading both paths; not run.
- **The web path asks for more than the app.** A banking account's web deletion needs its PIN. `DELETE /users/me` in the app takes the texted code only (`suggestions.md` §4.22.6). The guess-in-parallel shape (7) and the `OTP_ECHO` echo (8) are the same code the web path uses, now reachable with only a phone number.
- **The page reveals whether a number has an account** (`account_not_found`). It is what the design shows and the start route is rate limited; it is recorded as a decision for the owner (`suggestions.md`, update of 9 Dec).
- **The backend deployed on push with no test gate.** `release.yml` still says "Deliberately not `needs: test`", and `beevia-db-schema` runs `db:migrate` after each release. The merges were made under `Ayomikun Araoye` and the commits under `Phoenixdadhev`, which are one person by the inferred mapping; whether a second person reviewed them is not visible.

### 3.3 The query for the NIN freeze

This is written from the schema and **has not been run against any database**. It is read-only. It groups bank accounts without a NIN by the day their grace ends, for those already lapsed and those lapsing within 14 days.

```sql
SELECT (u.kyc_grace_until AT TIME ZONE 'UTC')::date AS grace_ends,
       coalesce(u.kyc_grace_until <= now(), true)   AS lapsed,
       count(DISTINCT u.id)                         AS users,
       sum(w.balance)                               AS balance
FROM users u
JOIN wallets w ON w.user_id = u.id AND w.wallet_type = 'user'
WHERE u.is_bvn_valid
  AND u.nin_verified_at IS NULL
  AND (u.kyc_grace_until IS NULL OR u.kyc_grace_until < now() + interval '14 days')
GROUP BY 1, 2
ORDER BY 1;
```

What a lapsed account can do (carried from 7 Dec; unchanged, no money-policy file changed today):

| Action | Result |
|---|---|
| Send, transfer, pay a request, fund a card, withdraw to a bank | refused, `403 kyc_required` |
| Accept a send, request money, start a top-up | refused, `400 max_balance_exceeded` |
| Be sent or paid money by someone else | refused to the sender, `400 recipient_cannot_receive` |
| Receive a bank transfer to their account number | **credited**, with an internal alert |
| Move money from a card back to the wallet | allowed |
| Delete the account, in the app or on the web page | blocked while a balance remains |

Before the date, the server sends no reminder (no scheduled job reads `kyc_grace_until`), and the app's banner is the only warning. After it, `beevia-admin-api` has no reference to `nin_verified_at` or `kyc_grace_until`, its verification view has five checks and no NIN check, and the support assistant's account lookup returns neither. None of those files changed today.

### 3.4 Documents changed today

- `suggestions.md`: an update under §7.7 recording the dashboard's deploy workflow and what could not be read.
- Not changed: `openapi.yaml`, `openapi.proposed.yaml`, `openapi.admin.yaml`, `openapi.admin.proposed.yaml`, `api-rfc.md`, `admin-api-rfc.md`. The audit found nothing to reconcile.

### 3.5 The mobile branch (unchanged)

`feat-status-delete-account` is still at `f0fd045` (9 Dec, 14:53 UTC), build 16, 6 commits ahead of `main`, with no PR. `main` is still at 1.1.1 (build 10) and `feat-forget-pin-fixes` at 1.1.6 (build 15). The branch does not touch the delete-account screens, so the three disagreements with the server recorded on 4 Dec (`suggestions.md` §4.22, points 26 to 28) are unchanged. No mobile commit landed today; the eight Dependabot branches are the same ones.

### 3.6 New today: the dashboard deploys to Vercel production on every push to `main`

`beevia-admin` had no `.github` directory until today. `d8c1aa6` (12:05 UTC, `Phoenixdadhev`) and its merge `c189638` (12:30 UTC, `Ayomikun Araoye`, PR #1) add one file, `.github/workflows/vercel-deploy.yml`:

- **Triggers:** every push to `main`, and manual dispatch.
- **What it runs:** one job that calls `Drumbell-Technologies/.github/.github/workflows/vercel-deploy.yml@main`, the organisation's reusable workflow. The commit message says "to Vercel production".
- **Secrets and permissions:** `VERCEL_TOKEN`, `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` are passed by name, not with `secrets: inherit`, under `permissions: contents: read`. That is the narrower choice.
- **What it does not have:** no test, lint, type-check or build job in this repository's own workflow, which is its only workflow. This puts the dashboard in the same position as the three backends (§4, `suggestions.md` §7.7).
- **What cannot be seen from here:** the reusable workflow. The GitHub API returns 404 for it from this workspace, so it is probably private to the organisation. Whether it builds or tests before it deploys is unknown. It is referenced at `@main`, a moving ref, so a change in the organisation's `.github` repository changes what this deploy does with no commit in `beevia-admin`. Nor is it visible whether the repository requires reviews before a push to `main` reaches the branch, or where the dashboard was hosted before today.
- **What a deploy would contain:** whatever `main` holds on each push. In `main`, the general API mock is opt-in (`NEXT_PUBLIC_USE_MOCKS === "true"`, `src/lib/api-client.ts:7`), but the support-triage feature serves an in-memory mock **unless `NEXT_PUBLIC_USE_MOCK_SUPPORT_API` is set to `false`** (`src/features/support-triage/constants.ts:15`). Whether the Vercel project sets it is not visible, so a deployed build may show staff mock triage data. Read from the code; no build output was seen.

Read from the file; nothing was run, deployed or fetched from Vercel.

---

## 4. Risks

- **Money can be held with no way out for the person and no view of it for staff.** Withdrawal is refused with everything else, deposits keep arriving, and account closure is blocked. **A public page now sends such a person to the app to withdraw.** The size is unknown from here; it could be zero if there are no real users yet, or if the data was changed by hand.
- **It repeats on a rolling basis,** and accounts can lapse on any day since about 09:47 UTC on 9 Dec, so a one-off data fix does not end it.
- **People may learn of it only by being refused,** if they do not open the app before the date. In chat the refusal is a code.
- **A deletion code can be requested for any phone number,** five an hour, on a public route, and an unlocked phone is still enough to delete an account in the app, which no longer asks for the PIN.
- **Moderation rules one person cannot satisfy:** only Super Admin holds `statuses`, and suspensions and appeals each need a second admin.
- **Thirty days of mobile work is on two stacked branches with no pull request,** including the only way out of the PIN lock.
- **Backend changes that decide who may move money, and who may delete an account, reach production on push, with no test gate** and no visible second reader. **From today the dashboard does too,** through a shared workflow that cannot be read from here (§3.6).
- **Status and the delete-account page are outside the PRD, the boards and the readiness rubric,** with no recorded decision.
- **A review queue with code behind it and nobody accepting;** 1002 is 35 days past its end.
- **The dashboard has no open item and no commit from its owner for 41 days,** while 17 moderation routes and the support inbox wait for screens. Today's only commit there is deploy plumbing.
- Carried, unchanged: the limit and approval checks can be raced; deletion leaves personal data outside the encrypted record; unreviewed Status cases keep readable evidence; `KYC_RESET_ENABLED` has no production guard; BVN and NIN lookups send a consent flag with no consent record.

---

## 5. PRD gap

**No change to any rubric line.** Nothing merged today that a capability line covers: a deploy workflow for the dashboard is delivery plumbing, not a built capability. The delete-account page (9 Dec) is a store requirement, not a PRD capability, so it is recorded and not scored. The structural gaps are the same: international KYC (6 points of the rubric), cross-currency FX (12), consent management (4) and, in part, multi-currency wallets and virtual cards. Whether an unverified account should be unable to withdraw its own balance is a product and compliance decision that the PRD file in this workspace does not settle, and this report does not take a side.

---

## 6. Team performance: detail

All flow figures come from the activity sidecars (the `actiontime` of each transition), never from `Last Modified`. The 7-day window is 3 Dec 15:05 → 10 Dec 15:03 UTC. Commit counts are non-merge commits on all remote branches in that window, with each person's git identities summed and bots excluded. The two identity mappings (`Phoenixdadhev` → Ayomikun, `Davidtariq96` → David) are inferred, not confirmed. **No submission was made by anyone, so there is no actor split to report.**

Median cycle times are unchanged: Ayomikun 1.48 d (n=22), David 0.99 d (n=36), Philip 0.89 d (n=3).

### 6.1 Ayomikun Araoye: backend + admin API

8 commits in the window (5 `beevia-api`, 2 `beevia-db-schema`, 1 `beevia-admin`, none in `beevia-admin-api`), plus one merge commit (`beevia-admin` #1). Only one is from the last 24 hours, the dashboard's deploy workflow; the other seven are 9 Dec and earlier. The figure will keep falling over the next days, because the 2 Dec commits have already left the window. Last board submission `I362` on 11 Nov, 29.3 days ago. No WIP on any board, and 16 leaves in REVIEW/QA that nobody has accepted or returned. The web page and the deploy workflow have no board item, which is a process gap rather than a finding about the work.

### 6.2 David Samuel: mobile

2 commits in the window, both on `feat-status-delete-account` (3 Dec and 9 Dec), none today. Two WIP items, both with code on `main`: `I331` at 49.2 days and `I361` at 37.3 days, against a median of 0.99 days; they read as items left in the wrong column. Last own submission `I286`, 14 Oct, **57.0 days** ago. The chat error line is small and independent of the branches.

### 6.3 Philip Chidera: design

No submission, no WIP, nothing To do. Last board action 2 Nov, **38.0 days** ago. Design files are not in git, so whether work is continuing cannot be read from here.

### 6.4 Promise Udo: admin dashboard

No commits in the window; the last, `64304ef` on 30 Oct, is 41.0 days old. The one commit in `beevia-admin` today was made by the backend lead and adds only a deploy workflow, so it is not evidence about the dashboard's screens either way. No open item on any board. The admin items on 1002 (`I348`, `I349`, `I351`) are unassigned. A quiet remote is not evidence that nothing is being done; the question is what the current work is and where it is tracked. Showing NIN status (§3.3) needs an API change first.

### 6.5 Weekly submission trend (leaves, transitions into REVIEW/QA)

| ISO week | 0901 | 0902 | 1002 | by the leaf's owner | by another team member | by board administration |
|---|---:|---:|---:|---:|---:|---:|
| 2026-W44 (26 Oct → 1 Nov) | — | — | **10** | 5 | 5 | 0 |
| 2026-W45 (2 → 8 Nov) | — | — | **16** | 8 | 6 | 2 |
| 2026-W46 (9 → 15 Nov) | — | — | **1** | 1 | 0 | 0 |
| 2026-W47 (16 → 22 Nov) | — | — | **0** | 0 | 0 | 0 |
| 2026-W48 (23 → 29 Nov) | — | — | **0** | 0 | 0 | 0 |
| 2026-W49 (30 Nov → 6 Dec) | — | — | **0** | 0 | 0 | 0 |
| 2026-W50 (7 → 10 Dec, to 15:03 UTC) | — | — | **0** | 0 | 0 | 0 |

Leaving aside the three bulk sweeps (3 Sep, 30 Sep, 21 Oct), nobody but its submitter has accepted an item from review since `BVA-I268` on 16 Sep. **The bottleneck in acceptance is the review process, not the developers.** Commits are resuming while board movement is not, so the board is now the stale instrument.

### 6.6 What this does not measure

- **No estimation points on any board,** so item counts say nothing about workload.
- **Unpushed and untracked work.** Everything since 12 Nov is absent from every board, and a developer can work for days before pushing.
- **Anything done outside git and Zoho,** including database changes, messages to users and decisions made in conversation.
- **Correctness.** No build, test or app run took place.

---

## 7. Previous recommendations: where they stand

Written yesterday, so one day has passed. No board moved and no pull request opened in that day.

| Recommendation from 9 Dec | Status on 10 Dec |
|---|---|
| **1. Run the query and write down the result** | Not visible. No record in git or Zoho |
| **2. Choose and record the rule** | ❌ No record. The web page is the second place the question shows up (§3.2) |
| **3. Tell people before their date** | ❌ No reminder in code |
| **4. Make chat show the server's sentence; widen the banner** | ❌ `payment_events.dart:42` unchanged |
| **5. Let support see and act** | ❌ No admin or support-assistant file changed |
| **6. Open PRs for the two mobile branches** | ❌ No PR. The status branch has not moved since yesterday |
| **7. Fix account deletion before its screens merge** | **Partly,** as yesterday. The web path asks for the PIN; `DELETE /users/me`, the code guess, `OTP_ECHO` and the client's reason values and blocker shape are unchanged |
| **8. Decide whether Status is in the MVP** | ❌ No record here |
| **9. Name two Status reviewers; seed a Compliance role** | ❌ No seed change |
| **10. Review the 24 leaves; close 1002** | ❌ No board action |
| **11. Put the untracked work on the board** | ❌ No. Today's deploy workflow is untracked too |
| **12. Second reader; restore the test gate** | ❌ `release.yml` still skips the test gate, and `beevia-admin` now deploys on push as well (§3.6) |
| **13. Take the Status product decisions** | ❌ Not recorded |
| **14. Push local work to a branch** | Met yesterday. **Today's only push was a CI file;** the mobile branch and the backend did not move |
| **15. Give the dashboard current work** | ❌ No. The dashboard's only commit today is deploy plumbing, from someone else |
| **16. Make limit checks hold under concurrency** | ❌ No code |
| **17. Make the PIN check reserve its attempt** | ❌ No. The web path calls the same check |
| **18. Add HTTP rate limiting** | **Partly.** Only the four new routes have limits, hourly and failing open. PIN, OTP and lookup routes elsewhere have none |
| **19. Handle the new server codes in the app** | ❌ No |
| **20. Give the Dependabot queue an owner** | ❌ Eight branches still open |
| **21. Two-device chat; one deletion end to end** | Not visible |
| **22. Confirm migrations 0055–0058 and the seed** | Not visible. There is a 0059 now, as well as 0055–0058 |
| **23. Check storage logs; backfill uploader metadata** | Not visible |
| **24. Startup check for the two test flags** | ❌ No |
| **25. Seed a support role; name who is on duty** | ❌ No role seeded |
| **26. Put the NIN step and support screens on the board** | ❌ No |
| **27. Decide the card default and what a card limit is** | ❌ No record |
| **28. Confirm `ANCHOR_POOL_ACCOUNT_ID`** | Not visible |
| **29. Record consent for each BVN and NIN lookup** | ❌ No |
| **30. Fallback metric, merchant disputes, the seams** | ❌ No |
| **31. One real chat and dispute through the assistant** | Not visible |
| **32. Bring the dashboard onto the real contract** | ❌ No commit from the dashboard's owner in 41.0 days |
| **33. Reopen `I380`/`I384`; narrow `I381`** | ❌ All three still Done |
| **34. Assign `I359` and `I390`** | ❌ Both unassigned |
| **35. Retire `GET /cards/{id}/transactions`** | ❌ No |
| **36. Generate `openapi.yaml` from the running app** | ❌ No |
| **37. Carried items** | ❌ None moved |

**None of the 37 is newly met today, and the same two carry their part-credit from yesterday (7, 18).** Point 14 was met yesterday and has no new evidence either way today. Several can only be done outside git and Zoho, where this report cannot see them.

---

## 8. What I would do this week

Points 1 to 5 are about the NIN freeze. The rest are carried and in short form; the reasons are in the 4, 7 and 8 Dec editions and `suggestions.md` §4.22.

1. **Today: run the query in §3.3** and write down the result. If it is zero or all test accounts, say so, and points 2 to 5 lose their urgency.
2. **Today: choose and record the rule,** including what the web delete-account page says to someone who holds a balance and cannot withdraw it. Extend the dates (a data change now, plus a release if new accounts should get longer); or keep bank withdrawal open at Tier 0 (a small change to `payout.service.ts`'s check); or keep the freeze and have the page point at the NIN step. Confirm with whoever owns compliance which of these the tier rules allow.
3. **Tell people before their date, not only inside the app.** For the next two weeks that can be a manual message to the list from point 1; a scheduled reminder can follow.
4. **Make chat show the server's sentence** (one line in `payment_events.dart`, plus a test with both fields), on `main`. Widen the paused banner to say withdrawing and receiving have stopped.
5. **Let support see and act:** NIN status and grace date in the admin verification view and in the support assistant's account lookup (with the NIN added to its instructions), and a reviewed, logged way to extend for someone whose lookup fails.
6. **Open pull requests for the two mobile branches as they stand,** and say which build testers have (10, 15 or 16).
7. Before the delete-account screens merge, **and before the web page goes live:** PIN back on `DELETE /users/me`, as the web path now has it; the code counted before it is compared; the code kept out of `OTP_ECHO`; the client's reason values and blocker shape matched to the server; a privacy read of what is kept; and a decision on whether "no account with this number" may be answered on a public route.
8. Decide on the record whether Status is in the MVP.
9. Name two Status reviewers; seed a Compliance role; add a way to withdraw a suspension request.
10. Review the 24 REVIEW/QA leaves with merged code; return `I348` and `I372`; close 1002 and open a successor; set `ZOHO_SPRINT_FILTER`.
11. Put the untracked work on the board with owners, starting with the web delete-account page.
12. A second reader before merge on money and deletion changes; `needs: test` back on `beevia-api`'s `sync`; and find out what the shared `vercel-deploy.yml` runs before it deploys the dashboard, and pin it to a tag or commit instead of `@main`.
13. Take the Status product decisions (three reports, deleted statuses, the stored key, the reporter's wording).
14. Keep pushing local work to a branch as a habit.
15. Give the dashboard current work on a board, with Promise as owner, and say who owns its deploy.
16. Make the limit checks hold under concurrency; set the monthly limit.
17. Make the PIN check reserve its attempt; lengthen repeated locks.
18. Add HTTP rate limiting on PIN, OTP, deletion-code and lookup routes beyond the four new ones.
19. Handle the account statuses, limit codes, NIN codes, `call.ended` and Status notices in the app.
20. Give the Dependabot queue an owner.
21. Run a two-device chat and one deletion end to end, on the app and on the web page.
22. Confirm migrations 0055–0059 and the seed in production.
23. Check storage logs for the photo hole; backfill uploader metadata.
24. Startup check that `KYC_RESET_ENABLED` and `OTP_ECHO` are off in production.
25. Seed a support role with `disputes` and `help_center`; name who is on duty.
26. Put the NIN step and support screens on the board.
27. Decide the seeded card default and what a card limit is.
28. Confirm `ANCHOR_POOL_ACCOUNT_ID`; one real funding and reveal.
29. Record the consent behind each BVN and NIN lookup.
30. Take-over fallback metric; merchant payment disputes; the seams.
31. One real chat and dispute through the assistant, and decide it on the record.
32. Bring the dashboard onto the real contract; default its mock off in production.
33. Reopen `I380` and `I384`; narrow `I381`.
34. Assign `I359` and `I390`.
35. Retire `GET /cards/{id}/transactions`.
36. Generate `openapi.yaml` from the running app and diff it in CI.
37. Carried: the biometric option in Chat Send, agent-reply push, `I392`, blocking on payments, the statement password, 0902's 15 leaves, the iOS ring test, the `messages.ref_id` index, Firebase key restriction, pre-12 Oct PII in logs, `22P02` to `400`, Flutter CI as a required check, production SSH, the §7 tables in `api-rfc.md`.

---

## Admin dashboard board

**Read today, and unchanged.** `0901-admin` has 12 of 12 items Done (8 leaves + 4 parents).

| Status | 9 Dec | 10 Dec |
|---|---:|---:|
| Leaves In progress | 0 | **0** |
| Leaves Done | 8 | **8** |
| Parents Done | 4 of 4 | **4 of 4** |
| Board actions since the previous export | 0 | **0** |
| Days since any activity | 21.0 | **22.0** |

The sprint ended 22 Sep and the project lists no other (`['0901-admin']`), so **the admin dashboard has no open sprint and no open item on its own board.** The deploy workflow added to `beevia-admin` today has no item here either. Its tracked work sits on the consumer board's 1002 (`I348` in REVIEW/QA, `I349` and `I351` To do, all unassigned). These figures are never added to the main board's.

---

## Appendix: method and readiness rubric

### MVP readiness: ≈69% (estimate; 68.52, unchanged)

**Target 2026-09-01 (provisional). The target date passed 100 days ago.** Weights are frozen and there is no methodology change. Scores measure build on `main`, not acceptance and not correctness. The only merged change today is a deploy workflow in `beevia-admin`, which no rubric line covers, so no score moves.

| # | Capability | Weight | Score | Δ | Evidence |
|---|---|---:|---:|---:|---|
| 1 | E2EE messaging | 15 | 0.90 | 0 | No change on `main`; edit, voice notes and Status are on branches |
| 2 | Voice & video calling | 8 | 0.92 | 0 | `call.ended` unhandled |
| 3 | Message translation | 7 | 0.60 | 0 | `StubTranslateAdapter` still bound |
| 4 | Local KYC tier (BVN) | 8 | 0.95 | 0 | Tier limits enforced (#120). Tier 3 and holds unbuilt |
| 5 | International KYC tier | 6 | 0.00 | 0 | Proposed only |
| 6 | Multi-currency wallets | 12 | 0.85 | 0 | `activeNgn()` unchanged |
| 7 | Send / request / receive in chat | 12 | 0.92 | 0 | Biometric option still on `main` |
| 8 | Cross-currency FX settlement | 12 | 0.00 | 0 | `/fx/*` proposed only |
| 9 | Virtual cards | 10 | 0.88 | 0 | Verification model undecided; limits cap funding only |
| 10 | Consent management | 4 | 0.00 | 0 | No endpoint, record or board item |
| 11 | Admin oversight | 6 | 0.97 | 0 | Unchanged. The NIN gap (§3.3) is recorded, not rescored. Today's change is a deploy workflow, not a module |
| | **Weighted total** | **100** | **68.52** | **0** | **≈69%** |

### What this report cannot tell you

- **How many accounts are frozen or about to be, what they hold, and whether there are real users among them at all.**
- **Whether anyone changed dates in the database, messaged users or decided the outcome in conversation.**
- **Whether a tool outside these repositories sends reminders.**
- **Where the delete-account web page lives, whether it is built, and whether production runs migration 0059 and the new routes yet.** Each backend merge deploys on push, so it probably does; the deploy state is not visible.
- **What the shared Vercel workflow runs, whether the dashboard has deployed, and what a deploy contains.** The reusable workflow cannot be read from here and no deploy log was seen.
- **Which build users are running,** and therefore whether they see the banner.
- **How the app, the dashboard or the web page behaves when run.** Everything in §3 is read from code.
- **Whether anyone has unpushed work.**
- **What the tier rules require for a balance held by an unverified account.**
- **Velocity for any sprint.** Nothing is estimated.

### Method

**Pipeline.** The `beevia-refresh` steps ran in this order:

1. Three exports as separate background runs, all exit 0: the main board (step 1a, 64 items, `--modified --activity`); the admin board (step 1b, with `--sprint 0901-admin`, 12 items); and a read-only scratch export of 1002 (63 items) in `/tmp/beevia-scratch/dec10/1002/`. Each sidecar was byte-compared, and each CSV compared row by row after its preamble, with its 9 Dec counterpart: all six are identical. The sprint list of both projects was read through the exporter's "no sprint matches" message (`['1002', '0902', '0901', '08-01', '0702', '0701']` and `['0901-admin']`).
2. Fast-forward sync (step 2), exit 1. `beevia-mobile` was already current on `main`; `beevia-admin` fast-forwarded by two commits (the one sanctioned write); no branch switch. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were refused as `diverged`, unchanged since 8 Sep (each has one local-only commit and is 1 ahead of, and 218, 74 and 116 behind, `origin/main`).
3. Audit (step 3): with the default `python3` it was not run (no PyYAML); through `uv run --no-project --with pyyaml --with markdown` against a fresh `origin/main` shadow (exit 0, no drift); and in-repo (exit 1, the phantom lines from the diverged trees; its `SINCE` block reports no change).
4. Spec reconciliation (step 4): nothing to reconcile, so no spec or RFC was edited. `suggestions.md` §7.7 gained one update. The new workflow file was read in full and its commit message read.
5. Board analysis on today's 1002 export with the 4 Dec copies of 0901 and 0902 (unchanged since; the 4 Dec copies are used for cycle times and the weekly trend).
6. Commit counts per repository and person over all remote branches, last-commit dates, the mobile ref list and the three `project.pbxproj` versions.
7. This report and its web edition.

No subagents were used.

**A note on who appears here.** Only people whose work is tracked have rows. Board administration is done by a non-contributor and is not named.

**Nothing was executed from any sub-repo.** No build, test or package step ran, and no sub-repo file was edited. Nothing was committed, pushed or deployed.

**Files changed this cycle:** this report, `web-report/2026-12-10.html`, `web-report/index.html`, `suggestions.md`, and four new export files (`sprint-board-exports/beevia-sprint-board-2026-12-10.csv`, `beevia-activity-2026-12-10.json`, and the two `admin/` counterparts). The `beevia-admin` working tree was fast-forwarded by two commits.

**Degraded inputs.**

- **Three repositories remain unsynced** (`diverged`). Every backend claim is made against `origin/main` through the shadow.
- **`ZOHO_SPRINT_FILTER` is still `08-01`,** so the in-repo main export is a frozen closed sprint and all 1002 figures come from a scratch copy outside the repository.
- **Step 1b needs `--sprint 0901-admin`,** which the skill's command omits.
- **The default `python3` has no PyYAML,** so `audit.py` needs `uv run --no-project --with pyyaml --with markdown`.
- **The export's "Epic … FIELD_MAP gap" warning appeared.** It is a known sampling artefact.
- **The shared `vercel-deploy.yml` in the organisation's `.github` repository cannot be read** (HTTP 404 through `gh`).
- **GitHub reviews, settings, CI results, build uploads, deploy state and the production database cannot be seen from here.**
- **The item-to-code mapping for the 24 REVIEW/QA leaves is carried** (backend from 11 Nov, mobile from 10 Nov).
