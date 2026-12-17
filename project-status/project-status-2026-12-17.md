# Beevia — Project Status

**As of 2026-12-17** · Sprint **1002** (21 Oct → 5 Nov, **ended forty-two days ago, day 58**): **63 items, 44 leaves: 1 To do · 2 In progress · 33 REVIEW/QA · 0 BLOCKED · 8 Done** · Sprint **0901-admin** (3 Sep → 22 Sep): closed, 12 of 12 items Done · Sprint **0902** (30 Sep → 15 Oct): swept 21 Oct, static · Sprint **0901** (3 Sep → 22 Sep): closed 30 Sep, static · Sprint **08-01** (11 Aug → 28 Aug): closed 3 Sep
Sources: **All three board exports completed today (about 15:00 UTC), one day after the last; every audit trail and every CSV row is identical to the 16 Dec one.** `sprint-board-exports/beevia-sprint-board-2026-12-17.csv` + `beevia-activity-2026-12-17.json` (64 items, sprint 08-01, frozen); `sprint-board-exports/admin/beevia-admin-sprint-board-2026-12-17.csv` + its activity sidecar (12 items, sprint 0901-admin); the read-only scratch export of sprint **1002 (63 items)** in `/tmp/beevia-scratch/dec17/1002/`. All five repos were read at `origin/main`, with their remote branches, after a fresh `fetch`. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were read through a `git archive` shadow, because their working trees are still `diverged`.

Scope: five boards, kept separate and never summed. **Code and board window: 16 Dec 15:02 UTC → 17 Dec 15:02 UTC, one day.**

---

## Quick overview

> **One thing moved, and it is on a branch: David pushed `feat-captions` to `beevia-mobile`, two commits (16 Dec 15:28 UTC and 17 Dec 14:38 UTC) that add live, translated captions to audio and video calls. It is not on `main`, has no pull request I can see and is on no board. Everything else is as it was: no merge since #73 on 11 Dec, no action on any board for 36 days, no recommendation newly met, API surface 192 / 93 with a clean audit on the first run. MVP estimate unchanged at 68.98 (≈69%) because branch work is not scored.**

| Metric | 16 Dec | 17 Dec | Δ |
|---|---:|---:|---|
| Person-authored commits on any remote branch, since the previous export | 0 | **2** | `f4d5020` "speech caption UI" and `5e49080` "update on voice captions", both `Davidtariq96`, both only on `feat-captions` |
| Commits on `main` of any repo | 0 | **0** | |
| Dependabot commits since the previous export | 2 | **0** | the eight Dependabot branches are all still open |
| `beevia-mobile` days since `main` moved | 5.3 | **6.3** | #73, 11 Dec 07:50 UTC |
| Pull requests merged since the previous export | 0 | **0** | |
| Person-authored commits (non-merge), last 7 days | 1 | **2** | **window effect plus new work:** Ayomikun's one commit (`d8c1aa6`, 10 Dec 12:05 UTC) aged out; David's two are the captions branch |
| Version on `main`: iOS / Android | 1.1.7 (16) / 1.0.1+2 | **1.1.7 (16) / 1.0.1+2** | unchanged; the branch changes neither |
| Delete-account reason values the server rejects | 2 (on `main`) | **2 (on `main`)** | `not_using`, `different_app` |
| App handling of a suspended or restricted account | none | **none** | |
| Recorded decision on what a lapsed (no-NIN) account may do | none | **none** | |
| Chat shows the error code on a refused payment | yes | **yes** | `payment_events.dart:42` unchanged |
| Board actions on 1002 since the previous export | 0 | **0** | last action 11 Nov 06:53 UTC, **36.3 days** ago |
| Board actions on 0901-admin since the previous export | 0 | **0** | last action 18 Nov 15:03 UTC, 29.0 days ago |
| Sprint 1002 leaves To do / In progress / REVIEW/QA / BLOCKED / Done | 1 / 2 / 33 / 0 / 8 | **1 / 2 / 33 / 0 / 8** | no change since 11 Nov |
| Transitions into REVIEW/QA, last 7 days (leaves) | 0 | **0** | |
| Items that left REVIEW/QA on 1002, ever | 0 | **0** | |
| 1002 REVIEW/QA leaves with matching **merged** code | 24 of 33 | **24 of 33** | carried |
| API surface (consumer / admin) | 192 / 93 | **192 / 93** | no route added or removed; the branch calls no Beevia route |
| Proposed operations (consumer / admin) | 32 / 18 | **32 / 18** | |
| Dependabot branches on the `beevia-mobile` remote | 8 | **8** | unchanged |
| Repos that deploy production on push with no test gate visible | 4 | **4** | unchanged |
| `beevia-admin` days since a commit by its owner | 47.0 | **48.0** | `64304ef`, 30 Oct |
| Estimation points set (1002) | 0/63 | **0/63** | |
| MVP readiness (estimate) | ≈69% (68.98) | **≈69%** (68.98) | **0** |

**Read this as a near-quiet edition.** Everything below the table is carried from 16 Dec (itself carried from 11 Dec) and re-checked against today's code and boards, except the captions branch, which is new (§3.7). Where a section says "unchanged", it was compared, not assumed. A day with no commits to `main` does not mean nobody worked: anything unpushed or untracked is invisible from here.

**Team, at a glance:**

| Person | Owns | Board leaves | Submissions (7d) | Median cycle | Open WIP | Commits (7d) | Flag |
|---|---|---|---:|---|---|---:|---|
| Ayomikun Araoye | backend + admin API | **1002: 18** (16 REVIEW/QA, 2 Done) · `I392` shared · 0901-admin: 4, all Done | **0** (last own: `I362`, 11 Nov, 36.3 d) | 1.48 d (n=22) | none | **0** (last `d8c1aa6`, `beevia-admin`, 10 Dec 12:05 UTC, aged out of the window), under `Phoenixdadhev` | No commit since 10 Dec. 16 leaves still waiting for review |
| David Samuel | mobile | **1002: 16** (1 To do, 2 In progress, 11 REVIEW/QA, 2 Done) · `I392` shared | **0** | 0.99 d (n=36) | 2: `I331` (**56.2 d**), `I361` (44.3 d). Both have code on `main` | **2**, both on `feat-captions` (16 Dec, 17 Dec), under `Davidtariq96` | First commits since #73 landed; call captions, on a branch and on no board. Neither #73's features nor the captions is a board item |
| Philip Chidera | design | **1002: 7** (4 REVIEW/QA, 3 Done) · `I392` shared (Done) | 0 | 0.89 d (n=3) | none | n/a | No board action in 45.0 days |
| Promise Udo | admin dashboard | 0901-admin: 4, all Done · **1002: 0** | 0 | n/a | none | **0** (`beevia-admin`, last 30 Oct) | No commit in 48.0 days; no item open on any board |

**The three questions for standup:** (1) **Who reviews Status reports, starting now?** The client is on `main`, and only Super Admin holds the permission; the dashboard has no screens for it. (2) **Which build do testers get from `7bd7047`, did its CI pass, and has anyone run it against the real server?** Still not visible from here, and asked since 11 Dec. New: **will captions go into the same build, and who transcribes the speech?** (§3.7). (3) **How many accounts are frozen for lack of a NIN?** One read-only query answers it (§3.5); it has been asked since 7 Dec and no answer is recorded.

**The three things worth knowing:**

1. **A new branch, `feat-captions`: live translated captions in calls.** The viewer taps Caption, the speaker's phone is asked, and if the speaker allows it the phone turns their own voice into text, translates it on the device and sends it over the call's data channel. It calls no Beevia route and changes no spec. It is unmerged, has no pull request I can see, and sits on no board. It does not move the MVP estimate. One thing to settle before it merges: the consent sheet tells the speaker "Beevia never receives your audio", but the branch does not ask the phone to keep the recognition on the device (§3.7).

2. **The known faults are still on `main`.** The delete-account screens send two reason values the server does not accept, drop blocker messages the server sends as codes, and still ask for no PIN. The app has no handling for a suspended account. "Use Biometrics" shows only to people who switched it on, and still fails for them (`suggestions.md` §4.22, §5.11).

3. **Neither the boards nor the NIN decision moved.** No board action for 36 days, 36 of 44 leaves on 1002 not Done, and nothing merged on 11 Dec appears on a board. Accounts without a NIN keep lapsing on a rolling basis with no recorded decision.

**If you read nothing else:** before this build reaches anyone outside the team, fix the two reason values, name a Status reviewer, and run the NIN query.

---

## 1. Board movement

### 1.1 All three boards read; none moved

| Board | Items | Last action | Since the 16 Dec export |
|---|---:|---|---|
| 1002 (live, scratch export) | 63 (44 leaves + 19 parents) | 11 Nov 06:53 UTC, 36.3 days ago | **0 actions.** Sidecar byte-identical; CSV rows identical |
| 0901-admin | 12 (8 leaves + 4 parents), all Done | 18 Nov 15:03 UTC, 29.0 days ago | **0 actions.** Same comparison, same result |
| 08-01 (the in-repo main export) | 64 (41 leaves + 23 parents), all Done | 3 Sep | **0 actions.** The audit's `SINCE` block reports "no net change; 0 left review, 0 newly done, 0 entered review" |
| 0902, 0901 | closed | 21 Oct, 30 Sep | not re-exported; the 4 Dec copies (re-made on 16 Dec) were used for cycle times |

Zoho's sprint list, read after the exports, is `['1002', '0902', '0901', '08-01', '0702', '0701']` for Beevia and `['0901-admin']` for the admin project: **no successor to 1002.** `ZOHO_SPRINT_FILTER` still points at 08-01.

### 1.2 Forty-two days past 1002's end

36 of its 44 leaves are not Done: 33 in REVIEW/QA, 2 In progress (`I331`, `I361`) and 1 To do (`I373`, card spending in the app; #73 adds nothing that covers it). Status, account deletion, tier enforcement, message edit, voice notes, Forgot PIN, the 11 Dec merge and the new captions branch are on no board.

---

## 2. Sprint 1002: what is in review, and whether the code exists

Unchanged since 11 Nov, and no code moved on `main` since 11 Dec. The mapping of items to code is carried from 4 Dec.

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

**No drift on `main`; one new branch.** After a fresh `fetch`, every `origin/main` is at the SHA recorded on 11 Dec. The only remote commits newer than 11 Dec are two on `beevia-mobile`'s new branch `feat-captions` (§3.7) and the two Dependabot branches of 16 Dec. The newest commit on any `main` is 11 Dec. Against a fresh `git archive` shadow of `origin/main` the audit's first run reported 192 routes in code and 192 in `openapi.yaml`, 93 and 93 in `openapi.admin.yaml`, proposed 32 / 18, all four specs healthy, exit 0. The in-repo audit exits 1 with the same phantom lines as before from the three `diverged` working trees; it was not acted on.

| Repo | `origin/main` | Since 16 Dec |
|---|---|---|
| `beevia-api` | `dc5767d` | unchanged |
| `beevia-admin-api` | `d49641d` | unchanged (pins schema 0.0.59) |
| `beevia-db-schema` | `b53bc3d` (v0.0.61) | unchanged |
| `beevia-admin` | `c189638` | unchanged |
| `beevia-mobile` | `7bd7047` (#73, 11 Dec) | unchanged (184 files, +25,442 / −1,150 in #73); new branch `feat-captions` (2 commits, 27 files, +1,174 / −4 against `7bd7047`), not on `main` |

The in-repo audit exits 1 with the same three phantom lines as every day (2 routes in code but not in spec, 63 and 59 in spec but not in code), from the three `diverged` working trees. Everything below, except §3.7, is carried from 11 Dec (and 14 to 16 Dec) and was re-read against today's `origin/main` shadow; no file it cites changed. Nothing was built or run.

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

None. No route, contract or claim on `main` changed, and the captions branch calls no Beevia route, so the four OpenAPI files, `api-rfc.md`, `admin-api-rfc.md` and `suggestions.md` were left as they were on 11 Dec.

### 3.7 On a branch only: live captions in calls (`feat-captions`)

Read from the branch's code with `git`; nothing was built or run. Two commits by `Davidtariq96` on top of `7bd7047`: `f4d5020` ("speech caption UI", 16 Dec 15:28 UTC) and `5e49080` ("update on voice captions", 17 Dec 14:38 UTC). 27 files, +1,174 / −4, a good part of it generated localisation files (English, Spanish, French, Chinese strings). No pull request is visible (details cannot be read from here, §Degraded inputs).

**What it does.**

1. The person who wants captions taps **Caption**. A request carrying their language goes to the other person over the call's LiveKit data channel (topic `beevia.captions`).
2. The other person sees "*name* wants to turn on Captions" and answers allow or deny; if they ignore it, the request gives up after 45 seconds.
3. On allow, the speaker's own phone turns their voice into text (new dependency `speech_to_text ^7.5.0`, with its iOS speech-recognition usage string and an Android recogniser query), translates it on the device with ML Kit (a new `translateBetween` method that skips language identification) and sends each finished utterance as a caption. Nothing is transcribed while the speaker is muted.

It touches the audio and video call screens, `call_provider.dart` and the chat widgets, and ends the captions when the call ends. It calls no Beevia HTTP route, so no spec changes and the audit could not see it.

**What I would check before it merges** (read, not run):

- **The consent sheet promises more than the code enforces.** It says "Beevia never receives your audio and does not store the text". That is true of Beevia's servers. But the recognition options set a language, partial results and punctuation, and **do not ask for on-device recognition** (`speech_caption_source.dart`, `SpeechListenOptions`); in the plugin that is an opt-in flag, and without it the phone's own recogniser may use the network under its vendor's rules. The sheet should say who transcribes, or the code should require the phone to do it.
- **"Peer to peer" is not quite what the data path is.** Caption messages are published as LiveKit data messages, so they pass through whichever LiveKit server the call uses. Who runs that server, and whether it logs data messages, is not visible from here.
- **A new permission and a new model download.** iOS now asks for speech recognition on top of the microphone; the translation models for both languages are fetched on first use. Neither is a fault; both belong in the release notes and the test plan.
- **It adds no iOS build number or Android version** (`pubspec.yaml` changes only by the dependency), so the release state in §3.4 is unchanged.

**Scoring.** Branch-only work scores nothing, as with the 11 Dec branches before #73. Once merged it would lift lines 2 (calling) and 3 (translation), the latter only a little: the server's `/translate` routes are still proposed and the chat translation still sits on its stub adapter.

---

## 4. Risks

- **A build from today's `main` exposes Status with nobody recorded to review it.** Three reports hide a status; a case then waits for a Super Admin with no dashboard screen. Unreviewed cases keep readable evidence without limit (`suggestions.md` §4.21).
- **A suspended user would stay on signed-in screens with every call failing.** Inferred from the missing handling; not run.
- **Money can be held with no way out for the person and no view of it for staff** (the NIN freeze), and more accounts can lapse each day. The size is unknown from here.
- **An unlocked phone is enough to delete an account in the app,** and the screens that do it are now merged.
- **Captions say more than they enforce, if merged as they are.** The speaker is told Beevia never receives their audio; the phone's own recogniser may. Branch only today (§3.7).
- **A 25,000-line merge in one step.** Whether anyone reviewed it, and whether its CI passed, cannot be seen from here.
- **Backend and dashboard changes reach production on push,** with no test gate visible.
- **The review queue has code behind it and nobody accepting;** 1002 is 40 days past its end and the work now happening is on no board.
- **The dashboard has no open item and no commit from its owner for 47 days,** while 17 moderation routes and the support inbox wait for screens.
- Carried, unchanged: the limit and approval checks can be raced; deletion leaves personal data outside the encrypted record; `KYC_RESET_ENABLED` has no production guard; BVN and NIN lookups send a consent flag with no consent record.

---

## 5. PRD gap

No rubric line moves: nothing changed on `main`. The captions branch would add to lines 2 and 3 once merged, and not before. The structural gaps are the same: international KYC (6 points), cross-currency FX (12), consent management (4) and, in part, multi-currency wallets and virtual cards. Account deletion (PRD Flow 8) has screens but no capability line, and Status is outside the PRD, so neither is scored.

---

## 6. Team performance: detail

All flow figures come from the activity sidecars (the `actiontime` of each transition), never from `Last Modified`. The 7-day window is 10 Dec 15:02 → 17 Dec 15:02 UTC. Commit counts are non-merge commits on all remote branches in that window, with each person's git identities summed and bots excluded. The two identity mappings (`Phoenixdadhev` → Ayomikun, `Davidtariq96` → David) are inferred, not confirmed. **No submission was made by anyone, so there is no actor split to report.** Median cycle times are unchanged. **The one commit left in the window yesterday (Ayomikun's, 10 Dec 12:05 UTC) aged out, and the two in it now are David's on `feat-captions`; the change in the counts is the window moving plus David's new branch, not anyone stopping.**

### 6.1 Ayomikun Araoye: backend + admin API

No commit in the window: his last, `d8c1aa6` in `beevia-admin` (the Vercel deploy workflow), is dated 10 Dec 12:05 UTC, about three hours before it begins, and nothing since. Last board submission `I362`, 36.3 days ago. No WIP on any board, and 16 leaves in REVIEW/QA that nobody has accepted or returned. That wait is a review-process matter, not a delivery one.

### 6.2 David Samuel: mobile

2 commits in the window, both on the unmerged `feat-captions` branch (16 Dec 15:28 UTC and 17 Dec 14:38 UTC, §3.7): the first since #73 put six commits of work from 11 Nov to 9 Dec on `main`. Captions are not a board item. Two WIP items, both with code on `main`: `I331` at 56.2 days and `I361` at 44.3 days, against a median of 0.99; they read as items left in the wrong column. Last own board submission `I286`, 64.0 days ago, while the code kept moving. The board is the stale record here.

### 6.3 Philip Chidera: design

No submission, no WIP, nothing To do. Last board action 2 Nov, 45.0 days ago. Design files are not in git, so whether work is continuing cannot be read from here.

### 6.4 Promise Udo: admin dashboard

No commits in the window; the last, `64304ef` on 30 Oct, is 48.0 days old. No open item on any board. The admin items on 1002 (`I348`, `I349`, `I351`) are unassigned. A quiet remote is not evidence that nothing is being done; the question is what the current work is and where it is tracked. Status moderation screens and NIN status are the two things users now depend on this surface for.

### 6.5 Weekly submission trend (leaves, transitions into REVIEW/QA)

| ISO week | 1002 | by the leaf's owner | by another team member | by board administration |
|---|---:|---:|---:|---:|
| 2026-W44 (26 Oct → 1 Nov) | **10** | 5 | 5 | 0 |
| 2026-W45 (2 → 8 Nov) | **16** | 8 | 6 | 2 |
| 2026-W46 (9 → 15 Nov) | **1** | 1 | 0 | 0 |
| 2026-W47 to W51 (16 Nov → 17 Dec) | **0** | 0 | 0 | 0 |

Leaving aside the three bulk sweeps (3 Sep, 30 Sep, 21 Oct), nobody but its submitter has accepted an item from review since `BVA-I268` on 16 Sep. **The bottleneck in acceptance is the review process, not the developers.**

### 6.6 What this does not measure

- **No estimation points on any board,** so item counts say nothing about workload.
- **Unpushed and untracked work.** Everything since 12 Nov, the 11 Dec merge and the captions branch included, is absent from every board.
- **Anything done outside git and Zoho,** including database changes, messages to users, device testing and decisions made in conversation.
- **Correctness.** No build, test or app run took place.

---

## 7. Previous recommendations: where they stand

Written on 16 Dec; one day has passed. **None of the 18 is newly met.**

| Recommendation from 16 Dec | Status on 17 Dec |
|---|---|
| **1. Fix the delete-account screens before any build leaves the team** | ❌ Not done. The delete-account screens are unchanged on `main` |
| **2. Name the Status reviewers; seed a Compliance role** | ❌ No record of a reviewer, no Compliance role seeded |
| **3. Handle a suspended or restricted account in the app** | ❌ No `account.status` listener, no `account_*` handling |
| **4. Run the NIN query (§3.5) and write down the result** | Not visible. No record in git or Zoho |
| **5. Choose and record the NIN rule** | ❌ No record |
| **6. Warn people before their date; let support see NIN status** | ❌ No reminder in code; no admin or support-assistant file changed |
| **7. Make chat show the server sentence** | ❌ `payment_events.dart:42` unchanged |
| **8. Check CI on `7bd7047`; run one build on two devices** | Not visible. No CI result, no build record |
| **9. Say which build testers get; Android version and signing** | ❌ No record of which build; Android still `1.0.1+2`, signed with the debug key |
| **10. Hide "Use Biometrics" outside mock mode** | ❌ The option is still shown to people who enabled it, and still fails for them |
| **11. Review the 24 leaves; close 1002 and open a successor** | ❌ No board action |
| **12. Put the 11 Dec work on the board** | ❌ No. The 11 Dec merge is untracked, and so is the new captions branch |
| **13. Second reader; test gate back; pin `vercel-deploy.yml`** | ❌ No change to any deploy workflow |
| **14. Decide whether Status is in the MVP** | ❌ No record |
| **15. Give the dashboard current work** | ❌ No commit in `beevia-admin` since 10 Dec; none from its owner for 48 days |
| **16. Concurrency on limit and PIN checks; wider rate limiting** | ❌ No code |
| **17. Give the Dependabot queue an owner** | ❌ Eight Dependabot branches still open; none opened today |
| **18. The carried list** | Mostly unmoved; the items that could be checked from the repositories did not change |

**Zero of the 18 moved.** The only person-authored commits in the interval are on the new captions branch, which none of the 18 covers.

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
12. Put the work merged on 11 Dec, and the captions branch, on the board, so the next sprint starts from what exists. **Before `feat-captions` merges:** decide whether speech recognition must stay on the phone, and make the consent sheet say who transcribes.
13. A second reader before merge on money and deletion changes; `needs: test` back on `beevia-api`'s `sync`; find out what `vercel-deploy.yml` runs and pin it.
14. Decide on the record whether Status is in the MVP, and take its open product decisions.
15. Give the dashboard current work, with Promise as owner: Status moderation and the NIN view first.
16. Make the limit checks and the PIN check hold under concurrency; add rate limiting beyond the web-deletion routes.
17. Give the Dependabot queue an owner.
18. Carried: confirm migrations 0055–0059, the seed and `ANCHOR_POOL_ACCOUNT_ID` in production; startup check for the two test flags; storage-log and uploader backfill; a support role and duty rota; consent records for BVN and NIN; card default and limit meaning; reopen `I380`/`I384`; assign `I359` and `I390`; generate `openapi.yaml` in CI; the rest of the 10 Dec list.

---

## Admin dashboard board

**Read today, and unchanged.** `0901-admin` has 12 of 12 items Done (8 leaves + 4 parents).

| Status | 16 Dec | 17 Dec |
|---|---:|---:|
| Leaves In progress | 0 | **0** |
| Leaves Done | 8 | **8** |
| Parents Done | 4 of 4 | **4 of 4** |
| Board actions since the previous export | 0 | **0** |
| Days since any activity | 28.0 | **29.0** |

The sprint ended 22 Sep, so **the admin dashboard has no open sprint and no open item on its own board.** Its tracked work sits on the consumer board's 1002 (`I348` in REVIEW/QA, `I349` and `I351` To do, all unassigned). These figures are never added to the main board's.

---

## Appendix: method and readiness rubric

### MVP readiness: ≈69% (estimate; 68.98, no change)

**Target 2026-09-01 (provisional). The target date passed 107 days ago.** Weights are frozen and there is no methodology change. No code changed on `main` since 11 Dec (today's only commits are on the unmerged `feat-captions` branch), so no score moves. Scores measure build on `main`, not acceptance and not correctness.

| # | Capability | Weight | Score | Δ | Evidence |
|---|---|---:|---:|---:|---|
| 1 | E2EE messaging | 15 | 0.92 | 0 | #73: forward (`forward_message_screen.dart`), starred, voice notes, edit; catch-up applies deletions (`ChatEvents.applyChange`) |
| 2 | Voice & video calling | 8 | 0.94 | 0 | #73: `call.ringing` handled and reported. `call.ended` unhandled. Live captions exist on `feat-captions` only, so they are not scored |
| 3 | Message translation | 7 | 0.60 | 0 | `StubTranslateAdapter` still bound. `translateBetween` for captions is on the branch only |
| 4 | Local KYC tier (BVN) | 8 | 0.95 | 0 | Tier limits enforced. Tier 3 and holds unbuilt |
| 5 | International KYC tier | 6 | 0.00 | 0 | Proposed only |
| 6 | Multi-currency wallets | 12 | 0.85 | 0 | `activeNgn()` unchanged. The new checkout replaces how NGN top-up is shown |
| 7 | Send / request / receive in chat | 12 | 0.92 | 0 | Biometric option gated but still rejected by the server |
| 8 | Cross-currency FX settlement | 12 | 0.00 | 0 | `/fx/*` proposed only |
| 9 | Virtual cards | 10 | 0.88 | 0 | Verification model undecided; limits cap funding only |
| 10 | Consent management | 4 | 0.00 | 0 | No endpoint, record or board item |
| 11 | Admin oversight | 6 | 0.97 | 0 | Unchanged. No dashboard screens for Status moderation |
| | **Weighted total** | **100** | **68.98** | **0** | **≈69%** |

### What this report cannot tell you

- **Whether the 11 Dec merge builds, passes its tests or works.** Nothing was run and CI results are not visible.
- **Whether anyone reviewed #73,** or when it was opened.
- **Which build users or testers have,** and whether one has been made from this `main`.
- **How many accounts are frozen, what they hold, and whether there are real users among them.**
- **Whether anyone changed dates in the database, messaged users or decided the outcome in conversation.**
- **What production runs** (migrations, seed, routes, settings, deploys).
- **Whether anyone has unpushed work.**
- **Velocity for any sprint.** Nothing is estimated.

### Method

**Pipeline.** The `beevia-refresh` steps ran in this order:

1. Three exports as separate background runs, all exit 0: the main board (step 1a, 64 items, `--modified --activity`); the admin board (step 1b, with `--sprint 0901-admin`, 12 items); and a read-only scratch export of 1002 (63 items). Each sidecar was byte-compared and each CSV compared after its preamble with its 16 Dec counterpart: all identical. Zoho's sprint list afterwards is unchanged (`1002` newest; admin `0901-admin`).
2. Fast-forward sync (step 2), exit 1. `beevia-admin` and `beevia-mobile` were already current; no branch switch, no file written. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were refused as `diverged` (one local commit each, unchanged since 8 Sep). A fresh `fetch` showed one new branch, `feat-captions`, on `beevia-mobile`, and nothing else; the branch was then read with `git diff` and `git show`.
3. Audit (step 3), through `uv run --no-project --with pyyaml --with markdown`: against a fresh `origin/main` shadow (exit 0, no drift) and in-repo (exit 1, the phantom lines; its `SINCE` block reports no change).
4. Spec reconciliation (step 4): no route changed, so no OpenAPI file or narrative document was edited.
5. Board analysis on today's 1002 export with the 4 Dec copies of 0901 and 0902 (still in `/tmp`): every figure reproduces the 16 Dec one, with ages advanced by one day, and the medians match (1.48 d, n=22; 0.99 d, n=36; 0.89 d, n=3).
6. Commit counts per repository and person over all remote branches. The 7-day window now starts at 10 Dec 15:02 UTC, which is why Ayomikun's 10 Dec 12:05 UTC commit no longer counts.
7. This report and its web edition.

No subagents were used.

**A note on who appears here.** Only people whose work is tracked have rows. Board administration is done by a non-contributor and is not named.

The library fact in §3.7 (that on-device recognition is an opt-in option of `speech_to_text`) was checked against the library's documentation. **Nothing was executed from any sub-repo.** No build, test or package step ran, and no sub-repo file was edited. Nothing was committed, pushed or deployed.

**Files changed this cycle:** this report, `web-report/2026-12-17.html`, `web-report/index.html`, and four new export files (`sprint-board-exports/beevia-sprint-board-2026-12-17.csv`, `beevia-activity-2026-12-17.json`, and the two `admin/` counterparts). No sub-repo working tree changed.

**Degraded inputs.**

- **Three repositories remain unsynced** (`diverged`). Every backend claim is made against `origin/main` through the shadow.
- **`ZOHO_SPRINT_FILTER` is still `08-01`,** so the in-repo main export is a frozen closed sprint and all 1002 figures come from a scratch copy outside the repository.
- **Step 1b needs `--sprint 0901-admin`,** which the skill's command omits.
- **The default `python3` has no PyYAML,** so `audit.py` needs `uv`.
- **The export's "Epic … FIELD_MAP gap" warning appeared.** It is a known sampling artefact.
- **`beevia-mobile` pull request details and CI results cannot be read** (`gh` cannot resolve the repository with the token here).
- **The item-to-code mapping for the 24 REVIEW/QA leaves is carried** (backend from 11 Nov, mobile from 10 Nov).
