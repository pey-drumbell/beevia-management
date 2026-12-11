# Beevia — Project Status

**As of 2026-12-11** · Sprint **1002** (21 Oct → 5 Nov, **ended thirty-six days ago, day 52**): **63 items, 44 leaves: 1 To do · 2 In progress · 33 REVIEW/QA · 0 BLOCKED · 8 Done** · Sprint **0901-admin** (3 Sep → 22 Sep): closed, 12 of 12 items Done · Sprint **0902** (30 Sep → 15 Oct): swept 21 Oct, static · Sprint **0901** (3 Sep → 22 Sep): closed 30 Sep, static · Sprint **08-01** (11 Aug → 28 Aug): closed 3 Sep
Sources: **All three board exports completed today (about 15:00 UTC); every audit trail is identical to the 10 Dec one, and so is every CSV row.** `sprint-board-exports/beevia-sprint-board-2026-12-11.csv` + `beevia-activity-2026-12-11.json` (64 items, sprint 08-01, frozen); `sprint-board-exports/admin/beevia-admin-sprint-board-2026-12-11.csv` + its activity sidecar (12 items, sprint 0901-admin); the read-only scratch export of sprint **1002 (63 items)** in `/tmp/beevia-scratch/dec11/1002/`. All five repos were read at `origin/main`, with their remote branches. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were read through a `git archive` shadow, because their working trees are still `diverged`.

Scope: five boards, kept separate and never summed. **Code and board window: 10 Dec 15:03 UTC → 11 Dec 15:04 UTC, one day.**

---

## Quick overview

> **A month of mobile work reached `main` this morning: `beevia-mobile` #73 (07:50 UTC, 184 files) brings message edit, forward, starred messages, voice notes, call ringing, Forgot PIN, Status and in-app account deletion. It also brings the faults recorded against that code: the delete-account screens send two reason values the server rejects, the app still does not react to a suspended account, and Status is now in the app with no recorded reviewer for its reports. No board moved (30 days since 1002's last action). API surface unchanged at 192 / 93, audit clean on the first run; MVP estimate 68.52 → 68.98 (still ≈69%).**

| Metric | 10 Dec | 11 Dec | Δ |
|---|---:|---:|---|
| `beevia-mobile` days since `main` moved | 30.0 | **0** | #73 merged 07:50 UTC |
| Mobile feature work on branches only | 6 commits, no PR seen | **0 commits** | both feature branches are contained in `main`; an old `App-bundle` branch keeps one "WIP" commit from 9 Nov |
| Pull requests merged in the window | 1 | **1** | `beevia-mobile` #73 |
| New person-authored commits (non-merge) in the window | 1 | **0** (+1 merge commit) | the merged commits date from 11 Nov to 9 Dec |
| Version on `main`: iOS / Android | 1.1.1 (10) / 1.0.1+2 | **1.1.7 (16) / 1.0.1+2** | Android unchanged, §3.4 |
| Delete-account reason values the server rejects | 2 (on a branch) | **2 (on `main`)** | `not_using`, `different_app` |
| App handling of a suspended or restricted account | none | **none** | now with Status in the app |
| Recorded decision on what a lapsed (no-NIN) account may do | none | **none** | |
| Chat shows the error code on a refused payment | yes | **yes** | `payment_events.dart:42` unchanged |
| Board actions on 1002 since the previous export | 0 | **0** | last action 11 Nov 06:53 UTC, **30.3 days** ago |
| Board actions on 0901-admin since the previous export | 0 | **0** | last action 18 Nov 15:03 UTC, 23.0 days ago |
| Sprint 1002 leaves To do / In progress / REVIEW/QA / BLOCKED / Done | 1 / 2 / 33 / 0 / 8 | **1 / 2 / 33 / 0 / 8** | no change since 11 Nov |
| Transitions into REVIEW/QA, last 7 days (leaves) | 0 | **0** | |
| Items that left REVIEW/QA on 1002, ever | 0 | **0** | |
| 1002 REVIEW/QA leaves with matching **merged** code | 24 of 33 | **24 of 33** | #73's new features are not 1002 items |
| API surface (consumer / admin) | 192 / 93 | **192 / 93** | no route added or removed |
| Proposed operations (consumer / admin) | 32 / 18 | **32 / 18** | |
| Dependabot branches open on `beevia-mobile` | 8 | **8** | the pub group was re-cut on the new `main` (10 updates) |
| Repos that deploy production on push with no test gate visible | 4 | **4** | unchanged |
| `beevia-admin` days since a commit by its owner | 41.0 | **42.0** | |
| Estimation points set (1002) | 0/63 | **0/63** | |
| MVP readiness (estimate) | ≈69% (68.52) | **≈69%** (68.98) | **+0.46** |

**One possible correction.** The 9 and 10 Dec editions said neither mobile branch had a pull request. #73's number falls between a Dependabot request from 9 Dec 04:00 UTC and one from today, so it was opened somewhere in that window and may already have been open when those editions were written. Its opening time cannot be read from here.

**Team, at a glance:**

| Person | Owns | Board leaves | Submissions (7d) | Median cycle | Open WIP | Commits (7d) | Flag |
|---|---|---|---:|---|---|---:|---|
| Ayomikun Araoye | backend + admin API | **1002: 18** (16 REVIEW/QA, 2 Done) · `I392` shared · 0901-admin: 4, all Done | **0** (last own: `I362`, 11 Nov) | 1.48 d (n=22) | none | **4** (2 `beevia-api`, 1 `beevia-db-schema`, 1 `beevia-admin`), under `Phoenixdadhev` | No commit since 10 Dec. 16 leaves still waiting for review |
| David Samuel | mobile | **1002: 16** (1 To do, 2 In progress, 11 REVIEW/QA, 2 Done) · `I392` shared | **0** | 0.99 d (n=36) | 2: `I331` (**50.2 d**), `I361` (38.3 d). Both have code on `main` | **1**, 9 Dec, under `Davidtariq96`; plus the #73 merge today | Merged the month's mobile work. None of its new features is a board item |
| Philip Chidera | design | **1002: 7** (4 REVIEW/QA, 3 Done) · `I392` shared (Done) | 0 | 0.89 d (n=3) | none | n/a | No board action in 39.0 days |
| Promise Udo | admin dashboard | 0901-admin: 4, all Done · **1002: 0** | 0 | n/a | none | **0** (`beevia-admin`, last 30 Oct) | No commit in 42.0 days; no item open on any board |

**The three questions for standup:** (1) **Who reviews Status reports, starting now?** The client is on `main`, so the next build lets people post and report. Only Super Admin holds the permission and the dashboard has no screens for it. (2) **Which build do testers get from this `main`, did its CI pass, and has anyone run it against the real server?** The CI result is not visible from here, and nothing in this report was run. (3) **How many accounts are frozen for lack of a NIN?** One read-only query answers it (§3.5); it has been asked since 7 Dec and no answer is recorded.

**The three things worth knowing:**

1. **The app on `main` has caught up with the server.** Forgot PIN (the only way out of the PIN lock), message edit, delete reaching offline phones, forward, voice notes, ringing, Status and account deletion are all merged. That closes the oldest open recommendation, to get the mobile branches reviewed or merged. Two rubric lines move by a little; the structural gaps do not.

2. **Known faults came with it.** The delete-account screens send two reason values the server does not accept, drop blocker messages the server sends as codes, and still ask for no PIN. The app has no handling for a suspended account. "Use Biometrics" now shows only to people who switched it on, and still fails for them. All were recorded while the code was on a branch (`suggestions.md` §4.22, §5.11).

3. **Neither the boards nor the NIN decision moved.** No action on any board for 30 days, 36 of 44 leaves on 1002 not Done, and nothing merged today appears on a board. Accounts without a NIN keep lapsing on a rolling basis with no recorded decision.

**If you read nothing else:** before this build reaches anyone outside the team, fix the two reason values, name a Status reviewer, and run the NIN query.

---

## 1. Board movement

### 1.1 All three boards read; none moved

| Board | Items | Last action | Since the 10 Dec export |
|---|---:|---|---|
| 1002 (live, scratch export) | 63 (44 leaves + 19 parents) | 11 Nov 06:53 UTC, 30.3 days ago | **0 actions.** Sidecar byte-identical; CSV rows identical |
| 0901-admin | 12 (8 leaves + 4 parents), all Done | 18 Nov 15:03 UTC, 23.0 days ago | **0 actions.** Same comparison, same result |
| 08-01 (the in-repo main export) | 64 (41 leaves + 23 parents), all Done | 3 Sep | **0 actions.** The audit's `SINCE` block reports no change, as it must for a closed sprint |
| 0902, 0901 | closed | 21 Oct, 30 Sep | not re-exported; the 4 Dec copies were used for cycle times |

Zoho's sprint list, read after the exports, is `['1002', '0902', '0901', '08-01', '0702', '0701']` for Beevia and `['0901-admin']` for the admin project: **no successor to 1002.** `ZOHO_SPRINT_FILTER` still points at 08-01.

### 1.2 Thirty-six days past 1002's end

36 of its 44 leaves are not Done: 33 in REVIEW/QA, 2 In progress (`I331`, `I361`) and 1 To do (`I373`, card spending in the app; #73 adds nothing that covers it). Status, account deletion, tier enforcement, message edit, voice notes, Forgot PIN and today's merge are on no board.

---

## 2. Sprint 1002: what is in review, and whether the code exists

Unchanged since 11 Nov. #73 carries work that is mostly outside this sprint, so the mapping of items to code is carried from 4 Dec.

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

**No drift.** Against a fresh `git archive` shadow of `origin/main` the audit's first run reported 192 routes in code and 192 in `openapi.yaml`, 93 and 93 in `openapi.admin.yaml`, proposed 32 / 18, all four specs healthy, exit 0. The in-repo audit exits 1 with the same phantom lines as before from the three `diverged` working trees; it was not acted on.

| Repo | `origin/main` | Since 10 Dec |
|---|---|---|
| `beevia-api` | `dc5767d` | unchanged |
| `beevia-admin-api` | `d49641d` | unchanged (pins schema 0.0.59) |
| `beevia-db-schema` | `b53bc3d` (v0.0.61) | unchanged |
| `beevia-admin` | `c189638` | unchanged |
| `beevia-mobile` | **`7bd7047`** (was `e40116d`, 10 Nov) | **#73: 7 commits including the merge, 184 files, +25,442 / −1,150** |

Everything below was read from the code. Nothing was built or run.

### 3.1 What is now on `main`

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

Nothing on the server changed. This query is written from the schema and **has not been run against any database**. It is read-only and groups bank accounts without a NIN by the day their grace ends.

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

- `api-rfc.md`: new §5.32, which replaces the "on a branch" statements about the app.
- `admin-api-rfc.md`: one line on the missing `account.status` handler.
- `suggestions.md`: updates under §4.20 (points 1 to 3 closed), §4.22 (points 26 to 31) and §5.11, a new §5.19 on Android release signing, and §8 point 22.
- The four OpenAPI files were not changed.

---

## 4. Risks

- **A build from today's `main` exposes Status with nobody recorded to review it.** Three reports hide a status; a case then waits for a Super Admin with no dashboard screen. Unreviewed cases keep readable evidence without limit (`suggestions.md` §4.21).
- **A suspended user would stay on signed-in screens with every call failing.** Inferred from the missing handling; not run.
- **Money can be held with no way out for the person and no view of it for staff** (the NIN freeze), and more accounts can lapse each day. The size is unknown from here.
- **An unlocked phone is enough to delete an account in the app,** and the screens that do it are now merged.
- **A 25,000-line merge in one step.** Whether anyone reviewed it, and whether its CI passed, cannot be seen from here.
- **Backend and dashboard changes reach production on push,** with no test gate visible.
- **The review queue has code behind it and nobody accepting;** 1002 is 36 days past its end and the work now happening is on no board.
- **The dashboard has no open item and no commit from its owner for 42 days,** while 17 moderation routes and the support inbox wait for screens.
- Carried, unchanged: the limit and approval checks can be raced; deletion leaves personal data outside the encrypted record; `KYC_RESET_ENABLED` has no production guard; BVN and NIN lookups send a consent flag with no consent record.

---

## 5. PRD gap

Two rubric lines move. Forward, which the PRD's messaging flow names, and deletions reaching an offline phone are now built (line 1, 0.90 → 0.92). The caller now sees "ringing" (line 2, 0.92 → 0.94). Account deletion (PRD Flow 8) now has screens, but no capability line covers it, and Status is outside the PRD, so neither is scored. The structural gaps are the same: international KYC (6 points), cross-currency FX (12), consent management (4) and, in part, multi-currency wallets and virtual cards.

---

## 6. Team performance: detail

All flow figures come from the activity sidecars (the `actiontime` of each transition), never from `Last Modified`. The 7-day window is 4 Dec 15:04 → 11 Dec 15:04 UTC. Commit counts are non-merge commits on all remote branches in that window, with each person's git identities summed and bots excluded. The two identity mappings (`Phoenixdadhev` → Ayomikun, `Davidtariq96` → David) are inferred, not confirmed. **No submission was made by anyone, so there is no actor split to report.** Median cycle times are unchanged.

### 6.1 Ayomikun Araoye: backend + admin API

4 commits in the window (2 `beevia-api`, 1 `beevia-db-schema`, 1 `beevia-admin`), all 9 or 10 Dec, none since the last edition. Last board submission `I362`, 30.3 days ago. No WIP on any board, and 16 leaves in REVIEW/QA that nobody has accepted or returned. That wait is a review-process matter, not a delivery one.

### 6.2 David Samuel: mobile

1 commit in the window (`f0fd045`, 9 Dec), and the #73 merge today, which put the work of the six commits from 11 Nov to 9 Dec on `main`. Two WIP items, both with code on `main`: `I331` at 50.2 days and `I361` at 38.3 days, against a median of 0.99; they read as items left in the wrong column. Last own board submission `I286`, 58.0 days ago, while the code kept moving. The board is the stale record here.

### 6.3 Philip Chidera: design

No submission, no WIP, nothing To do. Last board action 2 Nov, 39.0 days ago. Design files are not in git, so whether work is continuing cannot be read from here.

### 6.4 Promise Udo: admin dashboard

No commits in the window; the last, `64304ef` on 30 Oct, is 42.0 days old. No open item on any board. The admin items on 1002 (`I348`, `I349`, `I351`) are unassigned. A quiet remote is not evidence that nothing is being done; the question is what the current work is and where it is tracked. Status moderation screens and NIN status are the two things users now depend on this surface for.

### 6.5 Weekly submission trend (leaves, transitions into REVIEW/QA)

| ISO week | 1002 | by the leaf's owner | by another team member | by board administration |
|---|---:|---:|---:|---:|
| 2026-W44 (26 Oct → 1 Nov) | **10** | 5 | 5 | 0 |
| 2026-W45 (2 → 8 Nov) | **16** | 8 | 6 | 2 |
| 2026-W46 (9 → 15 Nov) | **1** | 1 | 0 | 0 |
| 2026-W47 to W50 (16 Nov → 11 Dec) | **0** | 0 | 0 | 0 |

Leaving aside the three bulk sweeps (3 Sep, 30 Sep, 21 Oct), nobody but its submitter has accepted an item from review since `BVA-I268` on 16 Sep. **The bottleneck in acceptance is the review process, not the developers.**

### 6.6 What this does not measure

- **No estimation points on any board,** so item counts say nothing about workload.
- **Unpushed and untracked work.** Everything since 12 Nov is absent from every board.
- **Anything done outside git and Zoho,** including database changes, messages to users, device testing and decisions made in conversation.
- **Correctness.** No build, test or app run took place.

---

## 7. Previous recommendations: where they stand

Written yesterday, so one day has passed.

| Recommendation from 10 Dec | Status on 11 Dec |
|---|---|
| **1. Run the query and write down the result** | Not visible. No record in git or Zoho |
| **2. Choose and record the rule** | ❌ No record |
| **3. Tell people before their date** | ❌ No reminder in code |
| **4. Make chat show the server's sentence; widen the banner** | ❌ `payment_events.dart:42` unchanged, though the app merged |
| **5. Let support see and act** | ❌ No admin or support-assistant file changed |
| **6. Open PRs for the two mobile branches** | ✅ **Done and merged** (#73, both branches). Which build testers have is still not stated |
| **7. Fix account deletion before its screens merge** | ❌ **Missed: the screens merged without it** (§3.3). Only the web path has the PIN |
| **8. Decide whether Status is in the MVP** | ❌ No record, and the client is now on `main` |
| **9. Name two Status reviewers; seed a Compliance role** | ❌ No seed change. Now urgent |
| **10. Review the 24 leaves; close 1002** | ❌ No board action |
| **11. Put the untracked work on the board** | ❌ No. Today's merge is untracked too |
| **12. Second reader; restore the test gate** | ❌ No change to the deploy workflows |
| **13. Take the Status product decisions** | ❌ Not recorded |
| **14. Push local work to a branch** | Nothing new pushed today; the pushed work is now on `main` |
| **15. Give the dashboard current work** | ❌ No |
| **16. Make limit checks hold under concurrency** | ❌ No code |
| **17. Make the PIN check reserve its attempt** | ❌ No |
| **18. Add HTTP rate limiting** | **Partly,** as before: the four web-deletion routes only |
| **19. Handle the new server codes in the app** | ❌ No: statuses, limit codes, `call.ended`, Status notices all still absent |
| **20. Give the Dependabot queue an owner** | ❌ Eight branches still open |
| **21. Two-device chat; one deletion end to end** | Not visible. Both are now possible from `main` |
| **22. Confirm migrations 0055–0059 and the seed** | Not visible |
| **23. Check storage logs; backfill uploader metadata** | Not visible |
| **24. Startup check for the two test flags** | ❌ No |
| **25. Seed a support role; name who is on duty** | ❌ No role seeded |
| **26. Put the NIN step and support screens on the board** | ❌ No |
| **27. Decide the card default and what a card limit is** | ❌ No record |
| **28. Confirm `ANCHOR_POOL_ACCOUNT_ID`** | Not visible |
| **29. Record consent for each BVN and NIN lookup** | ❌ No |
| **30. Fallback metric, merchant disputes, the seams** | ❌ No |
| **31. One real chat and dispute through the assistant** | Not visible |
| **32. Bring the dashboard onto the real contract** | ❌ No commit |
| **33. Reopen `I380`/`I384`; narrow `I381`** | ❌ All three still Done |
| **34. Assign `I359` and `I390`** | ❌ Both unassigned |
| **35. Retire `GET /cards/{id}/transactions`** | ❌ No |
| **36. Generate `openapi.yaml` from the running app** | ❌ No |
| **37. Carried items** | Mostly unmoved. The biometric option is now gated (§3.3) |

**One of the 37 is newly met (6), and one was overtaken the wrong way (7).**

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
12. Put the work merged today on the board, so the next sprint starts from what exists.
13. A second reader before merge on money and deletion changes; `needs: test` back on `beevia-api`'s `sync`; find out what `vercel-deploy.yml` runs and pin it.
14. Decide on the record whether Status is in the MVP, and take its open product decisions.
15. Give the dashboard current work, with Promise as owner: Status moderation and the NIN view first.
16. Make the limit checks and the PIN check hold under concurrency; add rate limiting beyond the web-deletion routes.
17. Give the Dependabot queue an owner.
18. Carried: confirm migrations 0055–0059, the seed and `ANCHOR_POOL_ACCOUNT_ID` in production; startup check for the two test flags; storage-log and uploader backfill; a support role and duty rota; consent records for BVN and NIN; card default and limit meaning; reopen `I380`/`I384`; assign `I359` and `I390`; generate `openapi.yaml` in CI; the rest of the 10 Dec list.

---

## Admin dashboard board

**Read today, and unchanged.** `0901-admin` has 12 of 12 items Done (8 leaves + 4 parents).

| Status | 10 Dec | 11 Dec |
|---|---:|---:|
| Leaves In progress | 0 | **0** |
| Leaves Done | 8 | **8** |
| Parents Done | 4 of 4 | **4 of 4** |
| Board actions since the previous export | 0 | **0** |
| Days since any activity | 22.0 | **23.0** |

The sprint ended 22 Sep, so **the admin dashboard has no open sprint and no open item on its own board.** Its tracked work sits on the consumer board's 1002 (`I348` in REVIEW/QA, `I349` and `I351` To do, all unassigned). These figures are never added to the main board's.

---

## Appendix: method and readiness rubric

### MVP readiness: ≈69% (estimate; 68.98, +0.46)

**Target 2026-09-01 (provisional). The target date passed 101 days ago.** Weights are frozen and there is no methodology change. Scores measure build on `main`, not acceptance and not correctness.

| # | Capability | Weight | Score | Δ | Evidence |
|---|---|---:|---:|---:|---|
| 1 | E2EE messaging | 15 | 0.92 | **+0.02** | #73: forward (`forward_message_screen.dart`), starred, voice notes, edit; catch-up applies deletions (`ChatEvents.applyChange`) |
| 2 | Voice & video calling | 8 | 0.94 | **+0.02** | #73: `call.ringing` handled and reported. `call.ended` unhandled |
| 3 | Message translation | 7 | 0.60 | 0 | `StubTranslateAdapter` still bound |
| 4 | Local KYC tier (BVN) | 8 | 0.95 | 0 | Tier limits enforced. Tier 3 and holds unbuilt |
| 5 | International KYC tier | 6 | 0.00 | 0 | Proposed only |
| 6 | Multi-currency wallets | 12 | 0.85 | 0 | `activeNgn()` unchanged. The new checkout replaces how NGN top-up is shown |
| 7 | Send / request / receive in chat | 12 | 0.92 | 0 | Biometric option gated but still rejected by the server |
| 8 | Cross-currency FX settlement | 12 | 0.00 | 0 | `/fx/*` proposed only |
| 9 | Virtual cards | 10 | 0.88 | 0 | Verification model undecided; limits cap funding only |
| 10 | Consent management | 4 | 0.00 | 0 | No endpoint, record or board item |
| 11 | Admin oversight | 6 | 0.97 | 0 | Unchanged. No dashboard screens for Status moderation |
| | **Weighted total** | **100** | **68.98** | **+0.46** | **≈69%** |

### What this report cannot tell you

- **Whether today's merge builds, passes its tests or works.** Nothing was run and CI results are not visible.
- **Whether anyone reviewed #73,** or when it was opened.
- **Which build users or testers have,** and whether one has been made from this `main`.
- **How many accounts are frozen, what they hold, and whether there are real users among them.**
- **Whether anyone changed dates in the database, messaged users or decided the outcome in conversation.**
- **What production runs** (migrations, seed, routes, settings, deploys).
- **Whether anyone has unpushed work.**
- **Velocity for any sprint.** Nothing is estimated.

### Method

**Pipeline.** The `beevia-refresh` steps ran in this order:

1. Three exports as separate background runs, all exit 0: the main board (step 1a, 64 items, `--modified --activity`); the admin board (step 1b, with `--sprint 0901-admin`, 12 items); and a read-only scratch export of 1002 (63 items). Each sidecar was byte-compared and each CSV compared after its preamble with its 10 Dec counterpart: all identical.
2. Fast-forward sync (step 2), exit 1. `beevia-mobile` fast-forwarded by seven commits (the one sanctioned write); `beevia-admin` was already current; no branch switch. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were refused as `diverged`, unchanged since 8 Sep.
3. Audit (step 3), through `uv run --no-project --with pyyaml --with markdown`: against a fresh `origin/main` shadow (exit 0, no drift) and in-repo (exit 1, the phantom lines; its `SINCE` block reports no change).
4. Spec reconciliation (step 4): no route changed, so no OpenAPI file was edited. The merge was read for the claims the narrative documents make about the app, which are updated (§3.6).
5. Board analysis on today's 1002 export with the 4 Dec copies of 0901 and 0902.
6. Commit counts per repository and person over all remote branches.
7. This report and its web edition.

No subagents were used.

**A note on who appears here.** Only people whose work is tracked have rows. Board administration is done by a non-contributor and is not named.

**Nothing was executed from any sub-repo.** No build, test or package step ran, and no sub-repo file was edited. Nothing was committed, pushed or deployed.

**Files changed this cycle:** this report, `web-report/2026-12-11.html`, `web-report/index.html`, `api-rfc.md`, `admin-api-rfc.md`, `suggestions.md`, and four new export files (`sprint-board-exports/beevia-sprint-board-2026-12-11.csv`, `beevia-activity-2026-12-11.json`, and the two `admin/` counterparts). The `beevia-mobile` working tree was fast-forwarded by seven commits.

**Degraded inputs.**

- **Three repositories remain unsynced** (`diverged`). Every backend claim is made against `origin/main` through the shadow.
- **`ZOHO_SPRINT_FILTER` is still `08-01`,** so the in-repo main export is a frozen closed sprint and all 1002 figures come from a scratch copy outside the repository.
- **Step 1b needs `--sprint 0901-admin`,** which the skill's command omits.
- **The default `python3` has no PyYAML,** so `audit.py` needs `uv`.
- **The export's "Epic … FIELD_MAP gap" warning appeared.** It is a known sampling artefact.
- **`beevia-mobile` pull request details and CI results cannot be read** (`gh` cannot resolve the repository with the token here).
- **The item-to-code mapping for the 24 REVIEW/QA leaves is carried** (backend from 11 Nov, mobile from 10 Nov).
