# Beevia — Project Status

**As of 2026-12-21** · Sprint **1002** (21 Oct → 5 Nov, **ended forty-six days ago, day 62**): **63 items, 44 leaves: 1 To do · 2 In progress · 33 REVIEW/QA · 0 BLOCKED · 8 Done** · Sprint **0901-admin** (3 Sep → 22 Sep): closed, 12 of 12 items Done · Sprint **0902** (30 Sep → 15 Oct): swept 21 Oct, static · Sprint **0901** (3 Sep → 22 Sep): closed 30 Sep, static · Sprint **08-01** (11 Aug → 28 Aug): closed 3 Sep
Sources: **All three board exports completed today (about 15:00 UTC), three days after the last (the weekend lay between); every audit trail and every CSV row is identical to the 18 Dec one.** `sprint-board-exports/beevia-sprint-board-2026-12-21.csv` + `beevia-activity-2026-12-21.json` (64 items, sprint 08-01, frozen); `sprint-board-exports/admin/beevia-admin-sprint-board-2026-12-21.csv` + its activity sidecar (12 items, sprint 0901-admin); the read-only scratch export of sprint **1002 (63 items)** in `/tmp/beevia-scratch/dec21/1002/`. All five repos were read at `origin/main`, with their remote branches, after a fresh `fetch`. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were read through a `git archive` shadow, because their working trees are still `diverged`.

Scope: five boards, kept separate and never summed. **Code and board window: 18 Dec 15:04 UTC → 21 Dec 15:03 UTC, three days (Friday afternoon to Monday afternoon).**

---

## Quick overview

> **A quiet weekend, with one thing moving: David pushed two more commits to the unmerged `feat-captions` branch (a language picker for call captions, and a change that gives every screen in the app a slide transition and the swipe-from-the-edge back gesture). Nothing was merged anywhere: `main` is where it was on 18 Dec in all five repositories, no board moved (40 days), the audit is clean (192 / 93, no spec edited), and none of last Friday's open items (the dashboard "All" tab, the production migration check, the delete-account values) has been touched. MVP estimate unchanged at 68.98 (≈69%).**

| Metric | 18 Dec | 21 Dec | Δ |
|---|---:|---:|---|
| Person-authored commits on any remote branch, since the previous export | 17 | **2** | both David, both on `feat-captions`: `04c1702` (Fri 18 Dec 15:30 UTC) and `f7e66f2` (today, 14:32 UTC); 0 in the five `main` branches |
| Release-bot commits since the previous export | 2 | **0** | `beevia-db-schema` is still v0.0.63 |
| Pull requests merged since the previous export | 8 | **0** | |
| Dependabot commits since the previous export | 0 | **0** | the eight Dependabot branches are all still open |
| `beevia-mobile` days since `main` moved | 7.3 | **10.3** | #73, 11 Dec 07:50 UTC |
| Person-authored commits (non-merge), last 7 days | 19 | **21** | Ayomikun 17 (all 18 Dec), David 4 (`feat-captions`, 16, 17, 18 and 21 Dec) |
| Operations whose contract changed, with the route count unchanged | 9 | **0** | no backend commit since 18 Dec |
| Version on `main`: iOS / Android | 1.1.7 (16) / 1.0.1+2 | **1.1.7 (16) / 1.0.1+2** | unchanged; `feat-captions` changes neither |
| `beevia-db-schema` released / pinned by `beevia-api` / by `beevia-admin-api` | 0.0.63 / 0.0.61 / 0.0.59 | **0.0.63 / 0.0.61 / 0.0.59** | the pool limits and timeouts (0.0.62) reach neither service until it moves its pin |
| Delete-account reason values the server rejects | 2 (on `main`) | **2 (on `main`)** | `not_using`, `different_app` |
| App handling of a suspended or restricted account | none | **none** | |
| Recorded decision on what a lapsed (no-NIN) account may do | none | **none** | |
| Chat shows the error code on a refused payment | yes | **yes** | `payment_events.dart:42` unchanged |
| Dashboard chat-report "All" tab shows every report | no, once the API change is live | **no, once the API change is live** | `reports-queue.tsx:43` unchanged; `beevia-admin` has no commit since 10 Dec |
| `feat-captions`: commits / files / lines ahead of `main` | 2 / 27 / +1,174 −4 | **4 / 29 / +1,459 −5** | not merged, no pull request visible, on no board |
| Board actions on 1002 since the previous export | 0 | **0** | last action 11 Nov 06:53 UTC, **40.3 days** ago |
| Board actions on 0901-admin since the previous export | 0 | **0** | last action 18 Nov 15:03 UTC, 33.0 days ago |
| Sprint 1002 leaves To do / In progress / REVIEW/QA / BLOCKED / Done | 1 / 2 / 33 / 0 / 8 | **1 / 2 / 33 / 0 / 8** | no change since 11 Nov |
| Transitions into REVIEW/QA, last 7 days (leaves) | 0 | **0** | |
| Items that left REVIEW/QA on 1002, ever | 0 | **0** | |
| 1002 REVIEW/QA leaves with matching **merged** code | 24 of 33 | **24 of 33** | carried |
| API surface (consumer / admin) | 192 / 93 | **192 / 93** | no route added or removed |
| Proposed operations (consumer / admin) | 32 / 18 | **32 / 18** | |
| Dependabot branches on the `beevia-mobile` remote | 8 | **8** | unchanged |
| Repos that deploy production on push with no test gate visible | 4 | **4** | no workflow file changed |
| `beevia-admin` days since a commit by its owner | 49.0 | **52.0** | `64304ef`, 30 Oct |
| Estimation points set (1002) | 0/63 | **0/63** | |
| MVP readiness (estimate) | ≈69% (68.98) | **≈69%** (68.98) | **0** |

**Read this as a quiet interval.** Over the weekend nothing was merged, released, deployed from `main`, or moved on a board; the only pushes are David's two commits on `feat-captions`, read from the branch's code with `git` (nothing was built or run). A quiet remote is not evidence that nobody worked: anything unpushed or untracked is invisible from here. Friday's eight backend pull requests, read on 18 Dec, are still the last backend change, and §3.8 is carried unchanged.

**Team, at a glance:**

| Person | Owns | Board leaves | Submissions (7d) | Median cycle | Open WIP | Commits (7d) | Flag |
|---|---|---|---:|---|---|---:|---|
| Ayomikun Araoye | backend + admin API | **1002: 18** (16 REVIEW/QA, 2 Done) · `I392` shared · 0901-admin: 4, all Done | **0** (last own: `I362`, 11 Nov, 40.3 d) | 1.48 d (n=22) | none | **17**, all on Fri 18 Dec 09:41 to 11:18 UTC, under `Phoenixdadhev`; **0 since** | Nothing pushed since Friday's eight PRs. None of that is on a board. 16 leaves still waiting for review |
| David Samuel | mobile | **1002: 16** (1 To do, 2 In progress, 11 REVIEW/QA, 2 Done) · `I392` shared | **0** | 0.99 d (n=36) | 2: `I331` (**60.2 d**), `I361` (48.3 d). Both have code on `main` | **4**, all on `feat-captions` (16, 17, 18 and 21 Dec), under `Davidtariq96` | The only person pushing this weekend. Captions are on a branch and on no board; the latest commit also changes navigation for the whole app (§3.7) |
| Philip Chidera | design | **1002: 7** (4 REVIEW/QA, 3 Done) · `I392` shared (Done) | 0 | 0.89 d (n=3) | none | n/a | No board action in 49.0 days |
| Promise Udo | admin dashboard | 0901-admin: 4, all Done · **1002: 0** | 0 | n/a | none | **0** (`beevia-admin`, last 30 Oct) | No commit in 52.0 days; no item open on any board. Friday's API change still needs a one-line dashboard fix (§3.8) |

**The four questions for standup:** (1) **Who reviews Status reports, starting now?** The client is on `main`, and only Super Admin holds the permission; the dashboard has no screens for it. (2) **Did the `beevia-db-schema` v0.0.62 release migrate production cleanly on Friday?** It adds 26 plain indexes and an extension, and the sync runs by itself (§3.8); whether it succeeded is not visible from here, and it has been asked since Friday. (3) **Which build do testers get from `7bd7047`, did its CI pass, and has anyone run it against the real server?** Still not visible, asked since 11 Dec. (4) **How many accounts are frozen for lack of a NIN?** One read-only query answers it (§3.5); it has been asked since 7 Dec and no answer is recorded.

**The three things worth knowing:**

1. **The captions branch grew by two commits, and one of them is not about captions.** `f7e66f2` (today) adds a "Translate captions to" sheet listing the app's four languages; picking one asks the other person for captions in it, and while captions are on, picking another switches language without asking again (the other phone just re-targets its translation). `04c1702` (Friday) changes the app theme so that **every** pushed screen on both platforms gets the iOS slide and the swipe-from-the-left-edge back gesture; until then every named route in the app (`CustomRoute`) appeared with no transition at all. It is a navigation change for the whole app, riding on a calls branch, and worth its own test pass (§3.7). Still not merged, no pull request visible, on no board.

2. **Friday's two open checks are still open.** The dashboard's chat-report "All" tab (`reports-queue.tsx:43`) still sends no `status`, which the API now reads as `pending`; and nobody has recorded whether `beevia-db-schema` v0.0.62's migrations (26 plain index builds and `pg_trgm`) ran cleanly on production. Both are read from code, not run, and neither has a commit, a board item or a reply visible from here.

3. **Everything else is where 18 Dec left it.** The delete-account screens still send two reason values the server rejects, the app still has no handling for a suspended account, no Status reviewer is recorded, no board moved for 40 days, and accounts without a NIN keep lapsing with no recorded decision. Nothing since Friday closes any of these.

**If you read nothing else:** send `status=all` from the dashboard's "All" tab, check the `v0.0.62` migration run, and before the mobile build reaches anyone outside the team fix the two reason values, name a Status reviewer and run the NIN query. If `feat-captions` is going to merge, decide first whether speech recognition must stay on the phone, and test navigation on every screen, not only the call.

---

## 1. Board movement

### 1.1 All three boards read; none moved

| Board | Items | Last action | Since the 18 Dec export |
|---|---:|---|---|
| 1002 (live, scratch export) | 63 (44 leaves + 19 parents) | 11 Nov 06:53 UTC, 40.3 days ago | **0 actions.** Sidecar byte-identical; CSV rows identical |
| 0901-admin | 12 (8 leaves + 4 parents), all Done | 18 Nov 15:03 UTC, 33.0 days ago | **0 actions.** Same comparison, same result |
| 08-01 (the in-repo main export) | 64 (41 leaves + 23 parents), all Done | 3 Sep | **0 actions.** The audit's `SINCE` block reports "no net change; 0 left review, 0 newly done, 0 entered review" |
| 0902, 0901 | closed | 21 Oct, 30 Sep | not re-exported; the 4 Dec copies were used for cycle times |

Zoho's sprint list, read after the exports, is `['1002', '0902', '0901', '08-01', '0702', '0701']` for Beevia and `['0901-admin']` for the admin project: **no successor to 1002.** `ZOHO_SPRINT_FILTER` still points at 08-01.

### 1.2 Forty-six days past 1002's end

36 of its 44 leaves are not Done: 33 in REVIEW/QA, 2 In progress (`I331`, `I361`) and 1 To do (`I373`, card spending in the app; #73 adds nothing that covers it). Status, account deletion, tier enforcement, message edit, voice notes, Forgot PIN, the 11 Dec merge, the captions branch and Friday's backend work are on no board.

---

## 2. Sprint 1002: what is in review, and whether the code exists

Unchanged since 11 Nov. No code merged since Friday, and I did not re-derive the mapping: it is carried from 4 Dec. Mobile `main` has not moved since 11 Dec.

| REVIEW/QA leaves (33) | Count | Items |
|---|---:|---|
| Backend, matching merged code | 12 | `I366`, `I335`, `I338`, `I341`, `I332`, `I344`, `I347`, `I350`, `I352`, `I387`, `I391`, `I362` |
| Mobile, matching merged code | 12 | `I334`, `I337`, `I340`, `I343`, `I346`, `I354`, `I357`, `I365`, `I369`, `I376`, `I390`, `I386` |
| Backend, already existed or no identifiable change | 3 | `I370`, `I377`, `I358` |
| Moved to review, no matching code | 2 | `I348` (dashboard screen is mock only), `I372` (no code, not buildable as written) |
| Design | 4 | `I364`, `I368`, `I375`, `I389` (design files are not in git) |

`I380`, `I384` and part of `I381` are Done without matching merged code. `I390` and `I359` are still unassigned.

---

## 3. Code, API surface and the merge

**No `main` moved; one branch did.** After a fresh `fetch`, all five repositories are at the SHAs recorded on 18 Dec, and the only new commits anywhere are two on `beevia-mobile`'s `feat-captions`. Against a fresh `git archive` shadow of `origin/main` the audit's first run reported 192 routes in code and 192 in `openapi.yaml`, 93 and 93 in `openapi.admin.yaml`, proposed 32 / 18, all four specs healthy, exit 0, so **no spec, RFC or suggestions file was edited today.**

| Repo | `origin/main` | Since 18 Dec |
|---|---|---|
| `beevia-api` | `128c183` (#130) | unchanged |
| `beevia-admin-api` | `5e8bd5e` (#38) | unchanged; still pins schema 0.0.59 |
| `beevia-db-schema` | `2269b04` (v0.0.63) | unchanged |
| `beevia-admin` | `c189638` | unchanged |
| `beevia-mobile` | `7bd7047` (#73, 11 Dec) | `main` unchanged (184 files, +25,442 / −1,150 in #73); branch `feat-captions` now at `f7e66f2` (was `5e49080`), 4 commits ahead of `main`, not merged |

The in-repo audit exits 1 with the same three phantom lines as every day (2 routes in code but not in spec, 63 and 59 in spec but not in code), from the three `diverged` working trees (one local commit each, 83 to 231 behind); it was not acted on, and its `SINCE` block reports no change. Sections 3.1 to 3.5 are carried from 11 Dec (and 14 to 18 Dec); no `main` changed since, so no file they cite did. Nothing was built or run.

### 3.1 What is on `main` (since 11 Dec)

| Feature | Evidence on `main` |
|---|---|
| Forgot PIN (`/auth/pin/reset/*`) | `wallet_service.dart`, `reset_pin_code.dart`, a "forgot PIN" link on the PIN sheets |
| Message edit; catch-up applies edits and deletions | `chat_details.dart`, `ChatEvents.applyChange`; `deleted_for` read as a string |
| Forward and starred messages | `forward_message_screen.dart`, `starred_messages_screen.dart`, opened from the chat |
| Voice notes | recorder and composer, sent through the attachment path |
| Call ringing | `call.ringing` handled; the app reports `POST /calls/{id}/ringing` |
| Status | a Status tab on Home; every `/statuses` area except notices and appeals |
| Account deletion | three screens over `deletion-check`, `deletion-code`, `DELETE /users/me` |
| Wallet top-up by card | Paystack's hosted checkout in an in-app web view |

No path written in the new client code is missing from `openapi.yaml`. The merge also adds a large set of tests; whether they pass is not visible from here. `main.yml` runs tests and builds on every push to `main`.

### 3.2 What is still not handled

- **Suspended or restricted accounts.** No `account.status` listener and no `account_*` code anywhere in `lib/`. Status moderation can suspend an account.
- **Status notices and appeals.** A poster whose status is removed cannot see why, or appeal, from the app.
- **`call.ended`.** The server pushes it; the app has no case for it. The late-ring check covers part of the gap.
- **`kyc_required` and the limit codes** by name. In chat the code itself is shown (`payment_events.dart:42`).

### 3.3 Faults that moved from a branch to `main`

- **Delete account.** The app sends `not_using` and `different_app`; the server accepts `no_longer_using` and `using_another_app`. On a `validation_error` it retries without the survey, so the account is deleted and the reason is lost. Blockers that arrive as bare codes are dropped, leaving a generic explanation. Step 1 lists "Your chats and messages" as deleted, which the server does not do. `DELETE /users/me` still takes only the texted code.
- **Status.** The report screen does not say that reporting hands Beevia the key. A viewed video is written decrypted to a temp file that nothing removes when the viewer closes (the account wipe does).
- **Biometrics.** The button now shows only when `biometrics_enabled` is true. The server's step-up still accepts only a PIN, so it fails for exactly those people.
- **Edit window.** The app hard-codes 15 minutes; the server's setting is configurable.

### 3.4 Release state

iOS is at **1.1.7 (16)** on `main`. Android is still **1.0.1+2** from `pubspec.yaml`, and its release build is signed with the debug key (`android/app/build.gradle:53`), which Google Play does not accept. This is older than today and had not been recorded (`suggestions.md` §5.19). A build signed outside the repository would not show here.

### 3.5 The query for the NIN freeze

No NIN or tier code changed since 18 Dec (on 18 Dec `kyc.service.ts` and `upgrade.service.ts` changed by one comment each). This query is written from the schema and **has not been run against any database**. It is read-only and groups bank accounts without a NIN by the day their grace ends.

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

A lapsed account cannot send, pay, fund a card, withdraw or be paid by another user; bank deposits are still credited, and deletion is blocked while a balance remains (7 Dec §3.4). No reminder is sent, and neither the admin API nor the support assistant reads the NIN or the date.

### 3.6 Documents changed today

**None.** The audit found no drift and no backend commit exists since the contract corrections of 18 Dec (carried: both OpenAPI files, `admin-api-rfc.md`'s pagination row and two entries in `suggestions.md`). The captions branch calls no Beevia HTTP route, so it cannot change a spec.

### 3.7 On a branch only: live captions in calls (`feat-captions`)

**Two new commits since 18 Dec (`04c1702`, Fri 18 Dec 15:30 UTC; `f7e66f2`, today 14:32 UTC), both by `Davidtariq96`.** Read from the branch's code with `git`; nothing was built or run. The branch is four commits on top of `7bd7047` (`f4d5020` and `5e49080` were read on 17 Dec): 29 files, +1,459 / −5, a good part of it generated localisation files (English, Spanish, French, Chinese strings). No pull request is visible (details cannot be read from here, §Degraded inputs).

**What it does.**

1. The person who wants captions taps **Caption**. *New today:* a "Translate captions to" sheet opens, listing the app's four languages (English, Chinese, Spanish, French); picking one sends a request carrying that language to the other person over the call's LiveKit data channel (topic `beevia.captions`). Before, the request carried the viewer's app language with no choice.
2. The other person sees "*name* wants to turn on Captions" and answers allow or deny; if they ignore it, the request gives up after 45 seconds.
3. On allow, the speaker's own phone turns their voice into text (new dependency `speech_to_text ^7.5.0`, with its iOS speech-recognition usage string and an Android recogniser query), translates it on the device with ML Kit and sends each finished utterance as a caption. Nothing is transcribed while the speaker is muted.
4. *New today:* while captions are on, the sheet switches language instead of starting over, and offers "Turn off captions". A switch sends the same `request` message, and a phone that is already captioning answers `allow` and re-targets without asking again (`call_captions.dart`, the `request` case).

It touches the audio and video call screens, `call_provider.dart` and the chat widgets, and ends the captions when the call ends. It calls no Beevia HTTP route, so no spec changes and the audit could not see it.

**The Friday commit is not about calls.** `04c1702` ("swipe gestures", 2 files, +15 / −1) sets the app theme's page transitions to Cupertino's slide on both Android and iOS, and changes `CustomRoute.buildTransitions` (`lib/core/routes.dart`) from returning the bare screen to calling the framework's transition. The result, per the commit's own comments, is that every pushed screen slides in and can be dismissed by swiping from the left edge, except full-screen dialogs and screens that block popping. Until now no named route animated at all. That is a good change, and it affects every screen in the app; it is tested by nobody visible from here, and a screen that handles its own back button or sits behind a PIN lock is where a swipe-back is most likely to surprise. It belongs in its own pull request or at least its own line in the test plan.

**What I would check before it merges** (read, not run; the first three are carried from 17 Dec and the code has not changed on them):

- **The consent sheet promises more than the code enforces.** It says "Beevia never receives your audio and does not store the text". That is true of Beevia's servers. But the recognition options set a language, partial results and punctuation, and **do not ask for on-device recognition** (`speech_caption_source.dart`, `SpeechListenOptions`); in the plugin that is an opt-in flag, and without it the phone's own recogniser may use the network under its vendor's rules. The sheet should say who transcribes, or the code should require the phone to do it.
- **"Peer to peer" is not quite what the data path is.** Caption messages are published as LiveKit data messages, so they pass through whichever LiveKit server the call uses. Who runs that server, and whether it logs data messages, is not visible from here.
- **A new permission and a new model download.** iOS now asks for speech recognition on top of the microphone; the translation models for both languages are fetched on first use. Neither is a fault; both belong in the release notes and the test plan.
- **The language the speaker agreed to is not the language they end up captioning in.** The speaker's allow covers "captions for this person"; a later language switch re-targets silently. With four languages this is low risk, but the consent sheet names the person, not the language.
- **It adds no iOS build number or Android version** (`pubspec.yaml` changes only by the dependency), so the release state in §3.4 is unchanged.

**Scoring.** Branch-only work scores nothing, as with the 11 Dec branches before #73. Once merged it would lift lines 2 (calling) and 3 (translation), the latter only a little: the server's `/translate` routes are still proposed and the chat translation still sits on its stub adapter.

### 3.8 Backend, 18 Dec: eight pull requests (carried; nothing new since)

Read on 18 Dec from the commit messages and the diffs; nothing was built or run, and no backend commit has landed since. All eight were authored as `Phoenixdadhev` and merged under `Ayomikun Araoye` between 09:54 and 12:48 UTC (inferred to be the same person). The PR text refers to a "Dec 3 query audit"; I have not seen that document.

| PR | What it does | Contract or behaviour a reader can see |
|---|---|---|
| `beevia-api` **#128** | Payouts, OTPs, invites and queries | A payout Anchor accepts **without a transfer id** is no longer failed and refunded by the next poll or reconcile: it stays pending, raises a critical Slack alert, and alerts again after 30 minutes for a person to settle by reference. OTP delivery (signup, resend, account deletion) happens outside the database transaction; a hard SMS failure deletes the stored code and removes a signup created by the same request; the Slack client times out at 5 s with one retry, Twilio at 10 s. The invite lookup retries inside a savepoint. The inbox (`GET /conversations`, bootstrap) is built in a fixed number of queries. The activity badge counts once per fan-out. **People search (users, recipients, activity) returns nothing under three characters** |
| `beevia-api` **#130** | Push tokens, query booleans, statements | A dead FCM token now clears only the push token and provider; it used to clear the **VoIP token** too, so an iPhone stopped ringing for calls until the app registered again. `?archived=false` is read as false (it was read as true; the app omits the parameter when false, so it did not hit this client). A sweep every 10 minutes marks `failed` any statement request still queued or generating after 30 minutes whose job will not run again |
| `beevia-api` **#129** | Comment clean-up | Comments that restate the code deleted across the repository. The three `beevia-api` PRs together change 334 files (+1,489 / −2,480). The PR says comments that are the only record of a decision were kept. Not verified line by line |
| `beevia-admin-api` **#36** | Cursor paging and queue defaults | `GET /admin/users` and `/admin/wallets` return `next_cursor` and accept `cursor`; page numbers are capped at 500; the users export walks by cursor. The status-case, appeal and chat-report queues default to open work, with `all` for everything. A support-queue filter bug is fixed: an unparenthesised `OR` split the whole `WHERE`, so filtering by transaction type read every thread |
| `beevia-admin-api` **#38** | Errors and booleans | Postgres errors wrapped by Drizzle are found through their cause chain, so a duplicate returns 409 instead of 500 (and a foreign-key or not-null error 400). `reportedOnly` and `includeEnded` read the word `false` as false (they read it as true) |
| `beevia-admin-api` **#37** | Comment clean-up | As #129 |
| `beevia-db-schema` **#43** | Indexes, pool | Migration **0060** adds 26 plain `CREATE INDEX` statements on 17 tables; **0061** adds `pg_trgm` and five trigram indexes on `users`. The pool is set to 10 connections with a 30 s statement timeout, a 60 s idle-in-transaction timeout and a 10 s connect timeout; the migrator keeps its own pool with no timeout. Released as v0.0.62 |
| `beevia-db-schema` **#44** | Comment clean-up | Released as v0.0.63 |

**What I would check, in order of how likely it is to matter:**

1. **The dashboard's chat-report "All" tab.** `reports-queue.tsx:43` sends `status: undefined` for "All"; `chats.service.ts` now reads that as `pending`. Once `beevia-admin-api` is deployed (it deploys on a successful CI run on `main`, `deploy.yml`), "All" shows what "Pending" shows. The fix is one value. The status-case and appeal queues have no dashboard screen yet, so they are not affected today.
2. **Production migrations ran, or are about to.** `beevia-db-schema`'s `release.yml` publishes on every push to `main` and `sync.yml` then migrates the production database from `main`. Plain `CREATE INDEX` takes a lock that blocks writes to its table while it builds; on small tables that is seconds, on a large one it is not, and the author's own note says a large table's index can be built by hand with `CONCURRENTLY` first. `CREATE EXTENSION pg_trgm` needs a privilege the migration user may not have; the PR put it in its own migration for that reason. Whether the sync for v0.0.62 succeeded is not visible from here (`suggestions.md` entry 24).
3. **The new pool limits and timeouts reach neither service yet.** `beevia-api` pins schema 0.0.61 and `beevia-admin-api` pins 0.0.59, so the 10-connection pool and the 30 s statement timeout (in 0.0.62) apply to a service only after it moves its pin. The indexes apply as soon as the migration runs, whichever version the services use.
4. **The three-character rule changes the app.** People search in chat, the recipient picker and the activity search return an empty list for one- and two-character terms. I have not read the mobile client's handling of an empty list or whether it waits for three characters.
5. **A payout that stays pending needs a person.** The change removes a double-pay risk (refund the customer while the bank may still pay), and replaces it with a manual step: someone has to read the Slack alert and look the payout up in Anchor by reference. Who that is is not recorded.
6. **Eight PRs in about three hours, merged by their author's other identity.** Whether anyone else read them is not visible (`gh` cannot read pull-request reviews here). The comment clean-ups touch hundreds of files, which is a lot for one reader to check as comment-only. The test gate is still not in front of any production deploy (`beevia-api`'s `sync` still does not `need` its test job); no workflow file changed.

---

## 4. Risks

- **The dashboard's chat-report "All" tab will hide reviewed reports** once the API change is live (§3.8); the API change deployed on Friday if its CI passed, and the screen has not changed. A moderator who opens "All" to see history sees only the pending queue and may not notice.
- **The production database is migrated by automation from `main`,** and Friday's migrations are non-concurrent index builds plus an extension (§3.8). Size and success are not visible from here.
- **A payout accepted without a transfer id now waits for a person,** with a critical Slack alert and no recorded owner (§3.8).
- **A build from `main` exposes Status with nobody recorded to review it.** Three reports hide a status; a case then waits for a Super Admin with no dashboard screen. Unreviewed cases keep readable evidence without limit (`suggestions.md` §4.21).
- **A suspended user would stay on signed-in screens with every call failing.** Inferred from the missing handling; not run.
- **Money can be held with no way out for the person and no view of it for staff** (the NIN freeze), and more accounts can lapse each day. The size is unknown from here.
- **An unlocked phone is enough to delete an account in the app,** and the screens that do it are now merged.
- **Captions say more than they enforce, if merged as they are.** The speaker is told Beevia never receives their audio; the phone's own recogniser may. Branch only today (§3.7).
- **A navigation change for every screen is waiting on a calls branch.** If `feat-captions` merges as it is, the slide transition and swipe-back reach every screen at once (§3.7).
- **A 25,000-line merge in one step.** Whether anyone reviewed it, and whether its CI passed, cannot be seen from here.
- **Backend and dashboard changes reach production on push,** with no test gate visible: eight backend PRs did so on Friday.
- **The review queue has code behind it and nobody accepting;** 1002 is 46 days past its end and the work now happening, Friday's backend work and the captions branch included, is on no board.
- **The dashboard has no open item and no commit from its owner for 52 days,** while 17 moderation routes and the support inbox wait for screens, and one existing screen now needs a change.
- Carried, unchanged: the limit and approval checks can be raced; deletion leaves personal data outside the encrypted record; `KYC_RESET_ENABLED` has no production guard; BVN and NIN lookups send a consent flag with no consent record.

---

## 5. PRD gap

No rubric line moves. Nothing merged since 18 Dec, so no code on `main` changed and no score has a new reason to. The captions branch (now with a language picker) would add to lines 2 and 3 once merged, and not before. The structural gaps are the same: international KYC (6 points), cross-currency FX (12), consent management (4) and, in part, multi-currency wallets and virtual cards. Account deletion (PRD Flow 8) has screens but no capability line, and Status is outside the PRD, so neither is scored.

---

## 6. Team performance: detail

All flow figures come from the activity sidecars (the `actiontime` of each transition), never from `Last Modified`. The 7-day window is 14 Dec 15:03 → 21 Dec 15:03 UTC. Commit counts are non-merge commits on all remote branches in that window, with each person's git identities summed and bots excluded. The two identity mappings (`Phoenixdadhev` → Ayomikun, `Davidtariq96` → David) are inferred, not confirmed. **No submission was made by anyone, so there is no actor split to report.** Median cycle times are unchanged. **Ayomikun's 17 commits are all from Friday morning (09:41 to 11:18 UTC) and none since; David's 4 are the other half of the window. Neither is a trend.**

### 6.1 Ayomikun Araoye: backend + admin API

17 commits in the window, all on Friday 18 Dec (09:41 to 11:18 UTC), under `Phoenixdadhev`: nine in `beevia-api`, five in `beevia-admin-api`, three in `beevia-db-schema`, merged as eight PRs (§3.8). None since, which over a weekend says nothing. Last board submission `I362`, 40.3 days ago. No WIP on any board, and 16 leaves in REVIEW/QA that nobody has accepted or returned. That wait is a review-process matter, not a delivery one, and Friday's work is on no board either.

### 6.2 David Samuel: mobile

4 commits in the window, all on the unmerged `feat-captions` branch (16 Dec 15:28, 17 Dec 14:38, 18 Dec 15:30 and 21 Dec 14:32 UTC, §3.7): the only person-authored pushes since Friday morning. Captions are not a board item. Two WIP items, both with code on `main`: `I331` at 60.2 days and `I361` at 48.3 days, against a median of 0.99; they read as items left in the wrong column. Last own board submission `I286`, 68.0 days ago, while the code kept moving. The board is the stale record here.

### 6.3 Philip Chidera: design

No submission, no WIP, nothing To do. Last board action 2 Nov, 49.0 days ago. Design files are not in git, so whether work is continuing cannot be read from here.

### 6.4 Promise Udo: admin dashboard

No commits in the window; the last, `64304ef` on 30 Oct, is 52.0 days old. No open item on any board. The admin items on 1002 (`I348`, `I349`, `I351`) are unassigned. A quiet remote is not evidence that nothing is being done; the question is what the current work is and where it is tracked. Status moderation screens and NIN status are the two things users now depend on this surface for, and Friday's API change adds a third: the chat-report "All" tab (§3.8).

### 6.5 Weekly submission trend (leaves, transitions into REVIEW/QA)

| ISO week | 1002 | by the leaf's owner | by another team member | by board administration |
|---|---:|---:|---:|---:|
| 2026-W44 (26 Oct → 1 Nov) | **10** | 5 | 5 | 0 |
| 2026-W45 (2 → 8 Nov) | **16** | 8 | 6 | 2 |
| 2026-W46 (9 → 15 Nov) | **1** | 1 | 0 | 0 |
| 2026-W47 to W52 (16 Nov → 21 Dec) | **0** | 0 | 0 | 0 |

Leaving aside the three bulk sweeps (3 Sep, 30 Sep, 21 Oct), nobody but its submitter has accepted an item from review since `BVA-I268` on 16 Sep. **The bottleneck in acceptance is the review process, not the developers.**

### 6.6 What this does not measure

- **No estimation points on any board,** so item counts say nothing about workload.
- **Unpushed and untracked work.** Everything since 12 Nov, the 11 Dec merge, the captions branch and Friday's eight backend PRs included, is absent from every board.
- **Anything done outside git and Zoho,** including database changes, messages to users, device testing and decisions made in conversation.
- **Correctness.** No build, test or app run took place. A commit count says nothing about the size or the value of the change.

---

## 7. Previous recommendations: where they stand

Written on 18 Dec; one weekend has passed (three calendar days, one working day). **None of the 19 is newly met.** The only new work is on the captions branch, which none of them covers.

| Recommendation from 18 Dec | Status on 21 Dec |
|---|---|
| **1. Fix the delete-account screens before any build leaves the team** | ❌ Not done. Mobile `main` is unchanged |
| **2. Name the Status reviewers; seed a Compliance role** | ❌ No record of a reviewer, no Compliance role seeded |
| **3. Handle a suspended or restricted account in the app** | ❌ No `account.status` listener, no `account_*` handling |
| **4. Run the NIN query (§3.5) and write down the result** | Not visible. No record in git or Zoho |
| **5. Choose and record the NIN rule** | ❌ No record |
| **6. Warn people before their date; let support see NIN status** | ❌ No reminder in code; nothing reads the NIN or the date in the admin API |
| **7. Make chat show the server sentence** | ❌ `payment_events.dart:42` unchanged |
| **8. Check CI on `7bd7047`; run one build on two devices** | Not visible. No CI result, no build record |
| **9. Say which build testers get; Android version and signing** | ❌ No record of which build; Android still `1.0.1+2`, signed with the debug key |
| **10. Hide "Use Biometrics" outside mock mode** | ❌ Still shown to people who enabled it, and still fails for them |
| **11. Review the 24 leaves; close 1002 and open a successor** | ❌ No board action; no successor sprint in Zoho |
| **12. Put the 11 Dec work on the board; decide where speech recognition runs before `feat-captions` merges** | ❌ No. The 11 Dec merge, the captions branch and Friday's eight PRs are untracked. The branch grew by two commits and still does not request on-device recognition |
| **13. Second reader; test gate back; pin `vercel-deploy.yml`** | ❌ No workflow changed |
| **14. Decide whether Status is in the MVP** | ❌ No record |
| **15. Give the dashboard current work; send `status=all` first** | ❌ No commit in `beevia-admin` since 10 Dec; none from its owner for 52 days. `reports-queue.tsx:43` unchanged |
| **16. Concurrency on limit and PIN checks; wider rate limiting** | ❌ No code |
| **17. Give the Dependabot queue an owner** | ❌ Eight Dependabot branches still open |
| **18. The carried list** | Unmoved |
| **19. Check the `v0.0.62` and `v0.0.63` sync runs; name who watches the payout alert; move both services to the new schema version** | Not visible. `beevia-api` still pins 0.0.61 and `beevia-admin-api` 0.0.59 |

**Zero of the 19 moved.** The only person-authored commits in the interval are on the captions branch, and none of the 19 covers them.

---

## 8. What I would do this week

1. **Before any build leaves the team: fix the delete-account screens.** Send `no_longer_using` and `using_another_app`; show the server's blocker codes as sentences; correct the "chats and messages" line; put the PIN back on `DELETE /users/me`.
2. **Name who reviews Status reports,** and seed a Compliance role so the two-person rules can work. If nobody can yet, hide the Status tab in release builds.
3. **Handle a suspended or restricted account in the app:** listen for `account.status` and the `account_*` refusals and show a screen that says what happened.
4. **Run the query in §3.5** and write down the result. If it is zero or all test accounts, say so.
5. **Choose and record the NIN rule,** including what a person holding a balance can do and what the web delete page tells them.
6. **Warn people before their date,** and let support see NIN status and the grace date.
7. **Make chat show the server's sentence** (one line in `payment_events.dart`, plus a test).
8. **Check that CI passed on `7bd7047`,** then run one build from it on two devices against the real server: edit, delete while offline, voice note, ringing, a status, one deletion.
9. **Say which build testers get,** set the Android version, and configure release signing before any Play submission.
10. Hide "Use Biometrics" outside mock mode until the server has a biometric step-up.
11. Review the 24 REVIEW/QA leaves with merged code; return `I348` and `I372`; close 1002, open a successor and set `ZOHO_SPRINT_FILTER`.
12. Put the work merged on 11 Dec, the captions branch and Friday's backend work on the board, so the next sprint starts from what exists. **Before `feat-captions` merges:** decide whether speech recognition must stay on the phone, make the consent sheet say who transcribes, and either split out the swipe-back commit (`04c1702`, which changes navigation for every screen) or test every screen with it on both platforms.
13. A second reader before merge on money and deletion changes; `needs: test` back on `beevia-api`'s `sync`; find out what `vercel-deploy.yml` runs and pin it.
14. Decide on the record whether Status is in the MVP, and take its open product decisions.
15. Give the dashboard current work, with Promise as owner: **send `status=all` from the chat-report "All" tab first,** then Status moderation and the NIN view.
16. Make the limit checks and the PIN check hold under concurrency; add rate limiting beyond the web-deletion routes.
17. Give the Dependabot queue an owner.
18. Carried: confirm migrations 0055 to 0061, the seed and `ANCHOR_POOL_ACCOUNT_ID` in production; startup check for the two test flags; storage-log and uploader backfill; a support role and duty rota; consent records for BVN and NIN; card default and limit meaning; reopen `I380`/`I384`; assign `I359` and `I390`; generate `openapi.yaml` in CI; the rest of the 10 Dec list.
19. Check that the `v0.0.62` and `v0.0.63` sync runs succeeded, say who watches the "payout accepted without a transfer id" alert, and move `beevia-api` and `beevia-admin-api` to the new schema version so the pool limits apply.

---

## Admin dashboard board

**Read today, and unchanged.** `0901-admin` has 12 of 12 items Done (8 leaves + 4 parents).

| Status | 18 Dec | 21 Dec |
|---|---:|---:|
| Leaves In progress | 0 | **0** |
| Leaves Done | 8 | **8** |
| Parents Done | 4 of 4 | **4 of 4** |
| Board actions since the previous export | 0 | **0** |
| Days since any activity | 30.0 | **33.0** |

The sprint ended 22 Sep, so **the admin dashboard has no open sprint and no open item on its own board.** Its tracked work sits on the consumer board's 1002 (`I348` in REVIEW/QA, `I349` and `I351` To do, all unassigned). These figures are never added to the main board's.

---

## Appendix: method and readiness rubric

### MVP readiness: ≈69% (estimate; 68.98, no change)

**Target 2026-09-01 (provisional). The target date passed 111 days ago.** Weights are frozen and there is no methodology change. Nothing merged since 18 Dec, so no score moves; the captions branch is not scored. Scores measure build on `main`, not acceptance and not correctness.

| # | Capability | Weight | Score | Δ | Evidence |
|---|---|---:|---:|---:|---|
| 1 | E2EE messaging | 15 | 0.92 | 0 | #73: forward (`forward_message_screen.dart`), starred, voice notes, edit; catch-up applies deletions (`ChatEvents.applyChange`) |
| 2 | Voice & video calling | 8 | 0.94 | 0 | #73: `call.ringing` handled and reported. `call.ended` unhandled. Live captions (now with a language picker) exist on `feat-captions` only, so they are not scored |
| 3 | Message translation | 7 | 0.60 | 0 | `StubTranslateAdapter` still bound. `translateBetween` for captions is on the branch only |
| 4 | Local KYC tier (BVN) | 8 | 0.95 | 0 | Tier limits enforced. Tier 3 and holds unbuilt |
| 5 | International KYC tier | 6 | 0.00 | 0 | Proposed only |
| 6 | Multi-currency wallets | 12 | 0.85 | 0 | `activeNgn()` unchanged. The new checkout replaces how NGN top-up is shown |
| 7 | Send / request / receive in chat | 12 | 0.92 | 0 | Biometric option gated but still rejected by the server |
| 8 | Cross-currency FX settlement | 12 | 0.00 | 0 | `/fx/*` proposed only |
| 9 | Virtual cards | 10 | 0.88 | 0 | Verification model undecided; limits cap funding only |
| 10 | Consent management | 4 | 0.00 | 0 | No endpoint, record or board item |
| 11 | Admin oversight | 6 | 0.97 | 0 | Unchanged since 18 Dec, when cursor paging and open-work defaults landed: a contract change on existing modules, not a new one. No dashboard screens for Status moderation; the chat-report "All" tab needs `status=all` |
| | **Weighted total** | **100** | **68.98** | **0** | **≈69%** |

### What this report cannot tell you

- **Whether the 11 Dec merge builds, passes its tests or works.** Nothing was run and CI results are not visible.
- **Whether anyone reviewed #73,** or when it was opened.
- **Which build users or testers have,** and whether one has been made from this `main`.
- **How many accounts are frozen, what they hold, and whether there are real users among them.**
- **Whether anyone changed dates in the database, messaged users or decided the outcome in conversation.**
- **What production runs** (migrations, seed, routes, settings, deploys), including whether Friday's migrations and the eight backend deploys succeeded.
- **Whether Friday's backend changes pass their tests,** and whether anyone but their author read them.
- **Whether anyone has unpushed work,** or what was done over the weekend off the remote.
- **Velocity for any sprint.** Nothing is estimated.

### Method

**Pipeline.** The `beevia-refresh` steps ran in this order:

1. Three exports run one after another in a background script (they share one token cache), all exit 0: the main board (step 1a, 64 items, `--modified --activity`); the admin board (step 1b, with `--sprint 0901-admin`, 12 items); and a read-only scratch export of 1002 (63 items). Each sidecar was byte-compared and each CSV compared after its preamble with its 18 Dec counterpart: all identical. Zoho's sprint list afterwards is unchanged (`1002` newest; admin `0901-admin`).
2. Fast-forward sync (step 2), exit 1. `beevia-admin` and `beevia-mobile` were already current; no branch switch, no file written. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were refused as `diverged` (one local commit each, unchanged since early September). A fresh `fetch` found no new commit on any `main`; the two new `feat-captions` commits were read with `git log`, `git diff` and `git show` against `origin/main`, not by touching any working tree.
3. Audit (step 3), through `uv run --no-project --with pyyaml`: against a fresh `origin/main` shadow (exit 0, no drift) and in-repo (exit 1, the same three phantom lines; its `SINCE` block reports no change).
4. Spec reconciliation (step 4): the audit found no drift and no backend commit exists since 18 Dec, so no spec, RFC or suggestions file was edited.
5. Board analysis on today's 1002 export with the 4 Dec copies of 0901 and 0902 (still in `/tmp`): every figure reproduces the 18 Dec one, with ages advanced by three days, and the medians match (1.48 d, n=22; 0.99 d, n=36; 0.89 d, n=3).
6. Commit counts per repository and person over all remote branches. The 7-day window now starts at 14 Dec 15:03 UTC.
7. This report and its web edition.

No subagents were used.

**A note on who appears here.** Only people whose work is tracked have rows. Board administration is done by a non-contributor and is not named.

The library fact in §3.7 (that on-device recognition is an opt-in option of `speech_to_text`) was carried from 17 Dec, when it was checked against the library's documentation; the branch's `SpeechListenOptions` call was re-read today and still sets no such flag. **Nothing was executed from any sub-repo.** No build, test or package step ran, and no sub-repo file was edited. Nothing was committed, pushed or deployed.

**Files changed this cycle:** this report, `web-report/2026-12-21.html`, `web-report/index.html`, and four new export files (`sprint-board-exports/beevia-sprint-board-2026-12-21.csv`, `beevia-activity-2026-12-21.json`, and the two `admin/` counterparts). No spec, RFC or suggestions file changed, and no sub-repo working tree changed.

**Degraded inputs.**

- **Three repositories remain unsynced** (`diverged`). Every backend claim is made against `origin/main` through the shadow.
- **`ZOHO_SPRINT_FILTER` is still `08-01`,** so the in-repo main export is a frozen closed sprint and all 1002 figures come from a scratch copy outside the repository.
- **Step 1b needs `--sprint 0901-admin`,** which the skill's command omits.
- **The default `python3` has no PyYAML or `markdown`,** so `audit.py` and the web-page generator run through `uv`.
- **The export's "Epic … FIELD_MAP gap" warning appeared.** It is a known sampling artefact.
- **Pull request details, reviews and CI results cannot be read** (`gh` cannot resolve the repositories with the token here), so who reviewed Friday's eight PRs and whether the production sync ran are unknown.
- **The item-to-code mapping for the 24 REVIEW/QA leaves is carried** (backend from 11 Nov, mobile from 10 Nov).
