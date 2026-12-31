# Beevia — Project Status

**As of 2026-12-31** · Sprint **1002** (21 Oct → 5 Nov, **ended fifty-six days ago, day 72**): **63 items, 44 leaves: 1 To do · 2 In progress · 33 REVIEW/QA · 0 BLOCKED · 8 Done** · Sprint **0901-admin** (3 Sep → 22 Sep): closed, 12 of 12 items Done · Sprint **0902** (30 Sep → 15 Oct): swept 21 Oct, static · Sprint **0901** (3 Sep → 22 Sep): closed 30 Sep, static · Sprint **08-01** (11 Aug → 28 Aug): closed 3 Sep
Sources: **All three board exports completed today (about 15:01 UTC), one day after the last edition (30 Dec); every audit trail and every CSV row is identical to the 30 Dec one.** `sprint-board-exports/beevia-sprint-board-2026-12-31.csv` + `beevia-activity-2026-12-31.json` (64 items, sprint 08-01, frozen); `sprint-board-exports/admin/beevia-admin-sprint-board-2026-12-31.csv` + its activity sidecar (12 items, sprint 0901-admin); the read-only scratch export of sprint **1002 (63 items)** in `/tmp/beevia-scratch/dec31/1002/`. The 4 Dec scratch copies of sprints 0901 and 0902 were still in `/tmp` and were used for the cycle times (§Method). All five repos were read at `origin/main`, with their remote branches, after a fresh `fetch`; `git ls-remote` agrees with the local remote-tracking refs on every branch of every repository (checked again today). `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were read through a `git archive` shadow, because their working trees are still `diverged`. All times are UTC.

Scope: five boards, kept separate and never summed. **Code and board window: 30 Dec 15:04 UTC → 31 Dec 15:03 UTC, one day (Wednesday afternoon to Thursday afternoon).**

---

## Quick overview

> **One person-authored commit landed since the last edition, 26 minutes after its cut-off: David's `814f902` on the unmerged `feat-captions` branch (Wednesday 30 Dec 15:30 UTC, titled "hyper link fix", 8 files, +422 / −86), the first from anyone in seven days. No `main` moved, no pull request merged, no board action on any of the three boards (50 days on 1002), the shadow audit was clean on its first run (199 / 104) so no spec was edited, and the MVP estimate is unchanged at 68.98 (≈69%). The title names only part of it: the commit also makes web addresses tappable in chat bubbles and keeps them out of on-device translation, drops the speaker's 700 ms wait so that every recogniser update is captioned (the server's draft says finished sentences only), and, on Android only, adds `EXTRA_PREFER_OFFLINE` to the speech recogniser. That narrows the open question of whether the voice stays on the phone and does not settle it: the code's own comment says the recogniser "still falls back online when it has none", iOS still sets nothing, and the consent sheet that says Beevia never receives the audio is unchanged. The commit also deletes the two raw `print` calls on the login path, but not `print(token)`, which writes the bearer token and is on `main` and on the branch.** A branch-only change scores nothing.

| Metric | 30 Dec | 31 Dec | Δ |
|---|---:|---:|---|
| Person-authored commits on any remote branch, since the previous export | 0 | **1** | `814f902` on `feat-captions` (David, under `Davidtariq96`; 30 Dec 15:30 UTC, 26 minutes after the 30 Dec edition's cut-off): 8 files, +422 / −86. The first person-authored commit in **7.0 days**; the one before it is `e3dd110`, 23 Dec 15:38 UTC |
| Release-bot commits since the previous export | 0 | **0** | `beevia-db-schema` is still v0.0.65 |
| Pull requests merged since the previous export | 0 | **0** |  |
| Dependabot commits since the previous export | 1 | **0** | none new; `23f4e2b` (30 Dec 04:07 UTC) is still the only Dependabot commit since 23 Dec, and `814f902` does not touch `pubspec.yaml` or `pubspec.lock` |
| `beevia-mobile` days since `main` moved | 19.3 | **20.3** | #73, 11 Dec 07:50 UTC |
| Person-authored commits (non-merge), last 7 days | 1 | **1** | Ayomikun 0 (his last, 22 Dec 07:23 UTC, is 9.3 days old), David 1 (`814f902`, `feat-captions`, 30 Dec 15:30; his 23 Dec commit left the window at 15:38 UTC yesterday). The same count as yesterday, but a different commit; **it leaves the window at 15:30 UTC on 6 Jan** |
| Operations added / existing operations whose contract changed | 0 / 0 | **0 / 0** | the audit's first run was clean; no controller, DTO or service changed on any `main` |
| Version on `main`: iOS / Android | 1.1.7 (16) / 1.0.1+2 | **1.1.7 (16) / 1.0.1+2** | unchanged on `main`. **`feat-captions` now carries iOS 1.1.8 (17)**; its Android version is still 1.0.1+2 |
| `beevia-db-schema` released / pinned by `beevia-api` / by `beevia-admin-api` | 0.0.65 / 0.0.65 / 0.0.64 | **0.0.65 / 0.0.65 / 0.0.64** | unchanged |
| Delete-account reason values the server rejects | 2 (on `main`) | **2 (on `main`)** | `not_using`, `different_app` |
| App handling of a suspended or restricted account | none | **none** |  |
| Recorded decision on what a lapsed (no-NIN) account may do | none | **none** |  |
| Chat shows the error code on a refused payment | yes | **yes** | `payment_events.dart:42` unchanged |
| Dashboard chat-report "All" tab shows every report | no, once the API change is live | **no, once the API change is live** | `reports-queue.tsx:43` unchanged; `beevia-admin` has no commit since 10 Dec |
| Client use of what the 22 Dec backend shipped | 1 of 8 contracts, branch only | **1 of 8 contracts, branch only** | unchanged: the socket command `call.switch` and the event `call.switched`; still none of the seven HTTP routes, no `call.captions` (§3.8); `814f902` calls no Beevia route |
| `feat-captions`: commits / files / lines ahead of `main` | 6 / 39 / +2,352 −60 | **7 / 42 / +2,711 −83** | `814f902` adds one commit and three files to the branch's change against `main` (one new, `text_links.dart`); not merged, no pull request visible, on no board |
| Speech recognition required to stay on the phone (branch) | no | **no, but Android now prefers it** | `814f902` sets `EXTRA_PREFER_OFFLINE` on Android (`CallSpeechRecognizer.kt:139`); its comment gives speed as the reason and says the recogniser "still falls back online when it has none". iOS: still no `requiresOnDeviceRecognition` or `supportsOnDeviceRecognition`. The consent sheet is unchanged (§3.8) |
| Raw `print` calls on the login path (branch) | 2 | **0** | `814f902` deletes both from `AuthService.login`. **`print(token)` is still there**: `auth_service.dart:90` on `main`, :92 on the branch (`setAccountType`) |
| Web addresses in a chat bubble (branch) | plain text | **tappable** | new `text_links.dart`; opens the external browser with no confirmation; addresses are kept out of on-device translation. On `main` they are plain text |
| Android versions that can make captions (branch) | 13 and newer only | **13 and newer only** | the app's `minSdk` is 29, so Android 10 to 12 can install it and cannot caption; the other phone is told so |
| Board actions on 1002 since the previous export | 0 | **0** | last action 11 Nov 06:53 UTC, **50.3 days** ago |
| Board actions on 0901-admin since the previous export | 0 | **0** | last action 18 Nov 15:03 UTC, 43.0 days ago |
| Sprint 1002 leaves To do / In progress / REVIEW/QA / BLOCKED / Done | 1 / 2 / 33 / 0 / 8 | **1 / 2 / 33 / 0 / 8** | no change since 11 Nov |
| Transitions into REVIEW/QA, last 7 days (leaves) | 0 | **0** |  |
| Items that left REVIEW/QA on 1002, ever | 0 | **0** |  |
| 1002 REVIEW/QA leaves with matching **merged** code | 24 of 33 | **24 of 33** | carried; no 1002 leaf mentions captions, call switching or the sign-up fixes |
| API surface (consumer / admin) | 199 / 104 | **199 / 104** | no change |
| Proposed operations (consumer / admin) | 32 / 18 | **32 / 18** |  |
| Dependabot branches on the `beevia-mobile` remote | 8 | **8** | unchanged; the grouped pub branch has not moved since 30 Dec 04:07 UTC |
| Repos that deploy production on push with no test gate visible | 4 | **4** | no workflow file changed in any repository; `beevia-api`'s `release.yml` still says "deliberately not `needs: test`" |
| `beevia-admin` days since a commit by its owner | 61.0 | **62.0** | `64304ef`, 30 Oct |
| Estimation points set (1002) | 0/63 | **0/63** |  |
| MVP readiness (estimate) | ≈69% (68.98) | **≈69%** (68.98) | **0** |

**Read this as a one-commit day.** `814f902` was read in full with `git show` (every file is named in §3.8); nothing was built or run, no pull-request review or CI result is visible from here, and what a phone does with Android's offline preference is not visible. The code claims about `e3dd110` are carried from the 24 Dec reading with the changes of 30 Dec applied. The open checks of 18, 22 and 23 Dec are carried (§7).

**Team, at a glance:**

| Person | Owns | Board leaves | Submissions (7d) | Median cycle | Open WIP | Commits (7d) | Flag |
|---|---|---|---:|---|---|---:|---|
| Ayomikun Araoye | backend + admin API | **1002: 18** (16 REVIEW/QA, 2 Done) · `I392` shared · 0901-admin: 4, all Done | **0** (last own: `I362`, 11 Nov, 50.3 d) | 1.48 d (n=22) | none | **0** in the window: his 13 of Tue 22 Dec (00:44 to 07:23 UTC, under `Phoenixdadhev`) left it on 29 Dec; **none since**, the last 9.3 days ago | Ten PRs of 22 Dec (captions, call switching, LiveKit webhooks) are on no board and the client has not caught up on captions. 16 leaves still waiting for review |
| David Samuel | mobile | **1002: 16** (1 To do, 2 In progress, 11 REVIEW/QA, 2 Done) · `I392` shared | **0** | 0.99 d (n=36) | 2: `I331` (**70.2 d**), `I361` (58.3 d). Both have code on `main` | **1**, `814f902` on `feat-captions` (30 Dec 15:30 UTC, about a day ago), under `Davidtariq96`; his 23 Dec commit left the window yesterday | One branch now holds captions, call switching, swipe-back navigation, native speech recognition, sign-up fixes, tappable chat links and a speed-up of the caption path, with no pull request visible and no board item (§3.8) |
| Philip Chidera | design | **1002: 7** (4 REVIEW/QA, 3 Done) · `I392` shared (Done) | 0 | 0.89 d (n=3) | none | n/a | No board action in 59.0 days |
| Promise Udo | admin dashboard | 0901-admin: 4, all Done · **1002: 0** | 0 | n/a | none | **0** (`beevia-admin`, last 30 Oct) | No commit in 62.0 days; no item open on any board. Eleven admin captions routes have no screen, and Friday's API change still needs a one-line dashboard fix (§3.9) |

**The six questions for standup:** (1) **Which caption message do the phones send: the server's draft (`beevia.caption`, finished sentences, receiver translates) or the branch's (`beevia.captions`, a partial caption on every recogniser update since 30 Dec, speaker translates)?** And **must the speech recognition stay on the phone?** The consent sheet says Beevia never receives the audio; Android now prefers offline recognition and falls back to the network, and iOS asks for nothing (§3.8). The draft's approval boxes for iOS and Android are still unticked. (2) **Who reviews Status reports, starting now?** The client is on `main`, and only Super Admin holds the permission; the dashboard has no screens for it. (3) **Did the `beevia-db-schema` migrations run cleanly on production: v0.0.62 (26 indexes, an extension) on Friday, and v0.0.64 and v0.0.65 (new captions tables) on Tuesday?** The sync runs by itself (§3.9); whether it succeeded is not visible from here, and it has been asked since Friday. (4) **Which build do testers get from `7bd7047`, did its CI pass, and has anyone run it against the real server?** Still not visible, asked since 11 Dec. (5) **How many accounts are frozen for lack of a NIN?** One read-only query answers it (§3.5); it has been asked since 7 Dec and no answer is recorded. (6) **Should the sign-up fixes in `e3dd110` (phone-number format, gender list) and the chat links of `814f902` go to `main` on their own, without captions and swipe-back, and when does `print(token)` come out?** The two login `print` calls are gone since 30 Dec (§3.8)

**The three things worth knowing:**

1. **The captions branch moved again, and the privacy question is half-answered.** On 30 Dec `814f902` deletes the 700 ms settle timer, so the speaker's phone now captions every update the recogniser makes (still the latest 18 words), in 50 ms audio chunks instead of 100 ms and with an Android restart delay of 50 ms instead of 250 ms; it translates them one at a time with one translator kept open per language pair, and re-sends the last words in the new language when the viewer switches. The server's draft says finished sentences only, so the two sides now differ in cadence as well as in who translates. On the privacy question, Android now asks for offline recognition (`EXTRA_PREFER_OFFLINE`, `CallSpeechRecognizer.kt:139`), but the comment beside it gives speed as the reason and expects an online fallback, and iOS still sets neither `requiresOnDeviceRecognition` nor anything like it. The sheet still tells the speaker "Beevia never receives your audio", which is true of Beevia's servers and silent about the vendor's.

2. **The branch is still where unrelated work collects, and it is a little cleaner.** The same commit makes web addresses in chat bubbles tappable (a new `text_links.dart`; a tap opens the external browser with no confirmation, and falls back to copying the address) and keeps addresses out of ML Kit translation so that they survive it. It deletes the two raw `print` calls on the login path (the phone number) that every edition since 24 Dec has flagged. `print(token)`, which writes the bearer token, is still at `auth_service.dart:90` on `main` and :92 on the branch. If captions are not ready, the sign-up fixes, the links and the iOS 1.1.8 bump reach `main` only if they are split out.

3. **Everything else is where it was, and every check from Friday and Tuesday is still open.** The Dependabot branch (`livekit_client` 2.13.2 → 2.16.0, §3.10) has not moved, and `814f902` does not touch `pubspec`, so the captions branch and that bump will still meet in `pubspec.lock` whichever merges second. No workflow changed: the backend repositories deploy on push with no test gate, and the schema repository migrates production from `main`. The dashboard's chat-report "All" tab (`reports-queue.tsx:43`) still sends no `status`; the delete-account screens still send two rejected reason values; no Status reviewer is recorded; no board moved for 50 days; and accounts without a NIN keep lapsing with no recorded decision.

**If you read nothing else:** settle one caption message format (what is sent, how often, who translates) and one answer to "does recognition stay on the phone" before more client code is written; if it must, add `requiresOnDeviceRecognition` on iOS and make Android's preference a requirement, otherwise change the sheet to say who transcribes. Take the sign-up fixes and the chat links out of the captions branch, and take `print(token)` out. Before the call-switch commit merges, have it read `GET /calls/{id}` when the socket reconnects mid-call. Then send `status=all` from the dashboard's "All" tab, check the migration runs (0.0.62, 0.0.64, 0.0.65), and before the mobile build reaches anyone outside the team fix the two reason values, name a Status reviewer and run the NIN query.

---

## 1. Board movement

### 1.1 All three boards read; none moved

| Board | Items | Last action | Since the 30 Dec export |
|---|---:|---|---|
| 1002 (live, scratch export) | 63 (44 leaves + 19 parents) | 11 Nov 06:53 UTC, 50.3 days ago | **0 actions.** Sidecar byte-identical; CSV rows identical |
| 0901-admin | 12 (8 leaves + 4 parents), all Done | 18 Nov 15:03 UTC, 43.0 days ago | **0 actions.** Same comparison, same result |
| 08-01 (the in-repo main export) | 64 (41 leaves + 23 parents), all Done | 3 Sep | **0 actions.** The audit's `SINCE` block reports "no net change; 0 left review, 0 newly done, 0 entered review" |
| 0902, 0901 | closed | 21 Oct, 30 Sep | not exported again; the 4 Dec scratch copies in `/tmp` were used for the cycle times; every leaf Done, no action since the last one named (0901: 30 Sep, 0902: 21 Oct) |

Zoho's sprint list was read today (a request for a nonexistent sprint prints it): `['1002', '0902', '0901', '08-01', '0702', '0701']` for Beevia and `['0901-admin']` for the admin project. **No successor to 1002 exists.** `ZOHO_SPRINT_FILTER` still points at 08-01.

### 1.2 Fifty-six days past 1002's end

36 of its 44 leaves are not Done: 33 in REVIEW/QA, 2 In progress (`I331`, `I361`) and 1 To do (`I373`, card spending in the app; #73 adds nothing that covers it). Status, account deletion, tier enforcement, message edit, voice notes, Forgot PIN, the 11 Dec merge, the captions branch with its call-switch, native-recogniser and sign-up commits, and the backend captions and call-switching work of 22 Dec and Friday's are on no board.

---

## 2. Sprint 1002: what is in review, and whether the code exists

Unchanged since 11 Nov. No `main` moved today; no 1002 leaf is about captions, call switching, links or translation of captions (checked by name and description), and I did not re-derive the mapping: it is carried from 4 Dec. Mobile `main` has not moved since 11 Dec.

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

**No `main` moved in any repository, and no pull request merged.** After a fresh `fetch`, all five `origin/main` heads are where the 30 Dec edition left them. **One person-authored commit on any remote branch is newer than 23 Dec 15:38 UTC: `814f902` on `feat-captions` (30 Dec 15:30 UTC, §3.8).** It landed 26 minutes after the 30 Dec edition's cut-off, so that edition's statement that there was none was right when written. Dependabot's `23f4e2b` (30 Dec 04:07 UTC, §3.10) is unchanged. Against a fresh `git archive` shadow of `origin/main`, the audit's **first run was clean: 199 routes in code against 199 in `openapi.yaml`, 104 against 104 in `openapi.admin.yaml`, proposed 32 / 18, exit 0**, all four specs healthy. No spec, RFC or `suggestions.md` was edited today.

| Repo | `origin/main` | Since 30 Dec |
|---|---|---|
| `beevia-api` | `0f2264c` (#137) | unchanged |
| `beevia-admin-api` | `a26db39` (#39) | unchanged; pins schema **0.0.64** |
| `beevia-db-schema` | `ad2df8b` (v0.0.65) | unchanged |
| `beevia-admin` | `c189638` | unchanged |
| `beevia-mobile` | `7bd7047` (#73, 11 Dec) | `main` unchanged; `feat-captions` now at **`814f902`**, 7 commits ahead of `main`, not merged; the Dependabot branch has not moved (§3.10) |

The in-repo audit exits 1 with the same three phantom lines as every day (2 routes in code but not in spec, 70 and 70 in spec but not in code), from the three `diverged` working trees (one local commit each, 86 to 258 behind); it was not acted on, and its `SINCE` block reports no change. Sections 3.1 to 3.5 are carried from 11 Dec (and 14 to 30 Dec); neither mobile `main` nor `beevia-admin` changed, so no file they cite did. Nothing was built or run.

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

iOS is at **1.1.7 (16)** on `main`. Android is still **1.0.1+2** from `pubspec.yaml`, and its release build is signed with the debug key (`android/app/build.gradle:53`), which Google Play does not accept. This is older than the 24 Dec edition and had not been recorded (`suggestions.md` §5.19). A build signed outside the repository would not show here. The captions branch raises iOS to 1.1.8 (17) and leaves Android at 1.0.1+2 (§3.8).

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

### 3.6 Documents changed (none today; the five of 22 Dec carried)

**None today.** The five files below are the ones changed on 22 Dec, and they are what the 199 / 104 now match.

- `openapi.yaml` (192 → 199 operations): a new **Live Captions** tag; `getCall`, `switchCall`, `getCaptionConfig`, `setCaptionPreferences`, `reportCaptionSession`, `getCallCaptions`, `setCallCaptions`; nine schemas; `startCall`'s description now says an answered call whose room is gone is closed; `livekitWebhook` accepts `application/webhook+json`. Request bodies are camelCase and responses snake_case, as the draft and the code do.
- `openapi.admin.yaml` (93 → 104): a **Live Captions** tag, eleven operations under `/admin/captions`, eleven schemas. Permissions are `system_settings:view|edit|delete` and `analytics:view` (metrics).
- `api-rfc.md`: header and §3 inventory (Calls 6 → 8, new Live Captions 5, total 199), a new §5.33, six rows in §6.8 and a "Changes on 2026-12-22" paragraph in §6.9 (one new command, `call.switch`: 48; two new events).
- `admin-api-rfc.md`: header (104 operations, seventeen controllers, confirmed by counting) and a new §3.19.
- `suggestions.md`: a new §4.23 and item 25 in §8.

The audit's second run, with the RFCs in the shadow, reports no drift. The specs describe what the code does and nothing more; the field shapes were read from the Zod schemas and services, not from a running server.

### 3.7 Backend, 22 Dec: live captions, voice/video switching and the LiveKit webhook (carried; nothing new)

Read from the controllers, DTOs, services and diffs against the 18 Dec `main`; nothing was built or run. Authored as `Phoenixdadhev`, merged under `Ayomikun Araoye` (inferred to be one person). `beevia-api` #131 to #137 touch 45 files (+3,264 / −21).

| PR | What it does | What a reader can see |
|---|---|---|
| `beevia-api` **#131** | `POST /calls/{id}/switch`, socket `call.switch` (the batch also adds `GET /calls/{id}`) | Turns a connected call into video or audio for everyone, any number of times; `call.switched` goes to every member's devices; asking for the current kind is a quiet success; a ringing or finished call is `400 call_not_active`. The later `at` wins when both sides switch at once |
| `beevia-api` **#132** | `GET /captions` | `enabled` (switch on, and either everyone or this person is a test user), the language list in picker order, and the person's saved defaults |
| `beevia-api` **#133** | `GET` and `PUT /calls/{id}/captions`, event `call.captions` | Each person's `enabled` / `consented` / languages on a call, kept in Redis for the call's life. `available` is false when the switch is off, **when anyone in the conversation is not allowed**, or when the call is over; an admin's off is pushed to live calls (each instance to its own sockets). `403 captions_unavailable`, `409 call_not_live`, `503 captions_not_saved` |
| `beevia-api` **#134** | `PUT /captions/sessions/{id}` | Numbers only: counts, delays, two language codes from the server's list; any other field is a 400, and logs redact `text`, `caption`, `sentence`, `transcript`. Running totals are idempotent on `id` (the larger wins). A new Slack alert type, `caption_failures_high`, is raised when failures rise |
| `beevia-api` **#135** | `PUT /captions/preferences` | The person's default spoken and display languages, stored per person and checked against the list (`caption_language_not_offered`); not consent. Account deletion now removes them (in this batch) |
| `beevia-api` **#136** | `docs/live-captions.md` | A **draft** of the phone-to-phone message, with unticked "Approved for iOS" and "Approved for Android" boxes |
| `beevia-api` **#137** | LiveKit webhooks; abandoned calls | The JSON parser also reads `application/webhook+json`; by its own comment, without it every LiveKit webhook was refused. `POST /conversations/{id}/calls` now closes an `active` call whose SFU room no longer exists (no card, no push, no end time) instead of returning `call_already_in_progress`. Also a test-database setting |
| `beevia-admin-api` **#39** | `/admin/captions/*` (11 routes) | The switch and rollout, test users, languages, history (every change audited in the same transaction) and metrics. No caption text reaches this service or its database |
| `beevia-db-schema` **#45**, **#46** | Tables | Settings, test users, languages, audit, per-session numbers, and per-person defaults; v0.0.64 and v0.0.65, migrated to production by `sync.yml` |

**What I would check, in order of how likely it is to matter:**

1. **Which message the phones send** (§3.8). The server is finished and the captions client is not built to it; the draft is the only place the topic and fields are written. Call switching is the exception: the branch now matches it.
2. **One person outside the test list switches captions off for the whole call.** With `rollout = test_users`, a test user calling someone who is not one gets `available: false`. By design, and a tester will not see why.
3. **The words still pass through LiveKit.** The server never sees them, but they are LiveKit data messages, so whoever runs that server can. Whether that is acceptable under the PRD's privacy language is a product question the code does not answer; the draft raises it for LiveKit's transcription streams too.
4. **Production migrations.** v0.0.64 and v0.0.65 create tables, which is gentler than Friday's index builds, but they ran from `main` on push all the same; success is not visible from here.
5. **The webhook fix.** If LiveKit's webhooks were refused until now, `room_finished` never closed a call in production, which is the same condition the new abandoned-call check covers. What production did is not visible.
6. **Ten PRs in under eight hours, five of them merged within two minutes of each other.** Whether anyone else read them is not visible (`gh` cannot read pull-request reviews here). No workflow file changed, and the test gate is still not in front of any production deploy.
7. **No dashboard screen and no merged client for any of it.** Eleven admin routes and seven consumer routes are called by nothing over HTTP; the one use is the branch's socket call switch (§3.8).

### 3.8 On a branch only: live captions and call switching in calls (`feat-captions`)

**One new commit since the 30 Dec report: `814f902` ("hyper link fix", 30 Dec 15:30 UTC), read in full today with `git show`. The one before it is `e3dd110` ("optimisation", 23 Dec 15:38 UTC), read on 24 Dec and carried below, updated where `814f902` changes it.** The branch has seven commits, all by `Davidtariq96` (16, 17, 18, 21, 22, 23 and 30 Dec), on top of `7bd7047`: 42 files, +2,711 / −83. `814f902` alone is 8 files, +422 / −86; `e3dd110` alone is 30 files, +767 / −239, and a good part of it is generated localisation files. They were read from their code with `git`; nothing was built or run. No pull request is visible (details cannot be read from here, §Degraded inputs). **Despite its title, `e3dd110` is the biggest change on the branch since `f4d5020`, and only part of it is about captions; `814f902`, whose title names only the links, is the same.**

**What `814f902` changes (new today).** Eight files: three on the caption path (`CallSpeechRecognizer.kt`, `call_captions.dart`, `speech_caption_source.dart`), three on links (`text_links.dart`, `chat_widgets.dart`, `chat_details.dart`), `on_device_translation_service.dart` for both, and `auth_service.dart` for login.

- **Captions go out on every recogniser update.** The 700 ms settle timer in `speech_caption_source.dart` is deleted, so a partial transcript is emitted as it arrives (still the latest 18 words); its comment says the wait had held every caption back by most of a second. Audio goes to the recogniser in 50 ms chunks (1.6 KB) instead of 100 ms, and Android restarts a finished recogniser session after 50 ms instead of 250 ms.
- **Translation is a queue of one.** The old rule, which dropped a result a newer partial had overtaken, is replaced by a loop in `call_captions.dart` that translates the newest words, sends them, then takes whatever is newest. Its comment gives the reason: the old rule sent nothing until the speaker paused. One ML Kit translator per language pair now stays open (`_pairTranslator`), is warmed while the other person reads the consent sheet, and is closed when captions end.
- **A viewer who switches language sees it at once.** The speaker's phone re-sends its last words in the new language, and the viewer's phone drops a caption still in the language it just left.
- **Android asks for offline recognition.** `EXTRA_PREFER_OFFLINE` is set (`CallSpeechRecognizer.kt:139`). The comment gives latency as the reason and says "the recognizer still falls back online when it has none". iOS is untouched: no `requiresOnDeviceRecognition` or `supportsOnDeviceRecognition` anywhere at the branch tip.
- **Web addresses in chat.** A new `lib/core/utils/text_links.dart` finds `https://` and `www.` addresses and bare domains on 21 top-level domains (`.co` and `.me` among them). The text bubble draws them underlined; a tap calls `launchUrl` in the external browser, with no confirmation, and copies the address with a "Link copied" message when nothing opens it (`chat_widgets.dart`, `_open`). `url_launcher` is already on `main`.
- **Translation keeps addresses out of ML Kit.** `OnDeviceTranslationService` translates the words between addresses and puts each address back unchanged; a saved translation that mangled an address is thrown away and redone (`chat_details.dart`).
- **Login.** The two `print` calls in `AuthService.login` are deleted. `print(token)` is not: `auth_service.dart:90` on `main`, :92 on the branch.

**What the captions feature does, as of today.**

1. The person who wants captions taps **Caption**, picks one of the app's four languages in a sheet, and a request carrying that language goes to the other person over the call's LiveKit data channel (topic `beevia.captions`).
2. The other person sees "*name* wants to turn on Captions" and answers allow or deny; if they ignore it, the request gives up after 45 seconds. *New on 23 Dec:* before asking, their phone checks that it can make captions at all (`isSupported`). If it cannot, it answers `unavailable` and the requester sees "*name*'s phone can't make captions. It needs Android 13 or newer, or speech recognition allowed." `unavailable` is a new message type in the branch's own protocol; the server's draft has no such message.
3. On allow, the speaker's own phone turns their voice into text, translates it on the device with ML Kit and sends each caption. *Changed on 23 Dec:* recognition no longer uses the `speech_to_text` plugin, which is removed from `pubspec.yaml` with its lockfile entries and generated plugin lists. It is now the app's own native code: `CallSpeechRecognizer.kt` on Android (256 new lines) and a `CallSpeechRecognizer` class in `AppDelegate.swift` on iOS (173 new lines). The Dart side takes the 16 kHz mono audio that LiveKit already captures from the call's own microphone track and passes it in chunks of about 50 ms (100 ms until 30 Dec) to the platform's recogniser: Android's `SpeechRecognizer`, and iOS's `SFSpeechAudioBufferRecognitionRequest`. The file's own comment gives the reason: during a call Android silences every other recorder, so a recogniser that opened the microphone itself heard only silence. On Android the audio is handed over through `EXTRA_AUDIO_SOURCE`, which the code documents as **Android 13 (API 33) or newer**; the app's `minSdk` is 29.
4. *Changed on 23 Dec and again on 30 Dec:* a caption is cut from the recogniser's partial results, trimmed to the latest 18 words. On 23 Dec a partial was sent once it had been stable for 700 ms; since 30 Dec it is sent on every update. The server's draft says finished sentences only.
5. While captions are on, the sheet switches language instead of starting over, and offers "Turn off captions". A phone already captioning answers `allow` and re-targets without asking again.

It touches the audio and video call screens, `call_provider.dart` and the chat widgets, and ends the captions when the call ends. The call provider no longer re-applies the call's speaker route after each recogniser session (that existed to repair what the plugin did to the audio session). **It calls no Beevia HTTP route, still**, which is the problem for captions: the server has captions routes of its own (§3.7).

**Against the server's contract.** The branch and the server's draft (`beevia-api` `docs/live-captions.md`) describe the same feature differently:

| | `feat-captions` | Server draft |
|---|---|---|
| LiveKit topic | `beevia.captions` (`call_captions.dart`, `topic`) | `beevia.caption` |
| Message | `{ type: 'caption', text, src, dst }`, plus `request` / `allow` / `deny` and, **new on 23 Dec**, `unavailable` | `{ v, call_id, speaker_id, stream_id, seq, language, text, age_ms }` |
| Who translates | the **speaker's** phone, before sending (`translateBetween`) | the **receiver**; `text` is sent untranslated |
| What is sent | a partial transcript on every recogniser update, the latest 18 words (**changed on 23 and 30 Dec**) | finished sentences only |
| Consent and on/off | a `request` / `allow` exchange over the call's data channel, 45-second timeout | `PUT /calls/{id}/captions`, held by the server, pushed as `call.captions` |
| Switch, languages, test users | none read from the server; four languages built in | `GET /captions` is the only list to offer; an admin's off must stop captions within about 2 seconds |
| Numbers back to the server | none | `PUT /captions/sessions/{id}` |
| Phones that can make captions | Android 13 or newer, iOS; anything else answers `unavailable` (**new on 23 Dec**) | not stated |
| Switching a voice call to video | the socket command `call.switch` and the event `call.switched`, to the server's fields (`62a8877`) | `call.switch` / `call.switched`, and `POST /calls/{id}/switch` as its HTTP twin; `GET /calls/{id}` re-reads the kind |

**Correction to the 23 Dec edition.** It said the consent sheet "promises more than the code enforces" because the recogniser options "do not ask for on-device recognition (`speech_caption_source.dart`, `SpeechListenOptions`)", and that on-device recognition is an opt-in flag of the `speech_to_text` plugin, and it listed "a new dependency `speech_to_text`". **Those lines no longer describe the branch:** the plugin and that file's recogniser code are gone. **The finding stands, in new code.** I searched the branch tip, in `ios/`, `android/` and `lib/`, for `requiresOnDeviceRecognition`, `supportsOnDeviceRecognition`, `EXTRA_PREFER_OFFLINE` and `createOnDeviceSpeechRecognizer` and found none of them. What the platforms' documentation says about that: Apple's page on asking permission says recognition through `SFSpeechRecognizer` involves sending the captured audio to Apple's servers, and `requiresOnDeviceRecognition` is the setting that stops a request sending audio over the network (honoured only where `supportsOnDeviceRecognition` is true). Android's documentation names `RecognizerIntent.EXTRA_PREFER_OFFLINE` with `createSpeechRecognizer` as the way to prefer offline recognition. The new code sets neither, so on a phone whose recogniser uses the network the speaker's voice leaves the phone, while the consent sheet says "Beevia never receives your audio and does not store the text". That sentence is about Beevia's servers and is still true of them; this commit does not change the string. Which recogniser a given phone runs, and whether it goes to the network, is not visible from here. **Update 31 Dec:** the search above no longer comes back empty. `814f902` sets `EXTRA_PREFER_OFFLINE` on Android (`CallSpeechRecognizer.kt:139`) and nothing on iOS, so the finding now stands for iOS and, in a weaker form, for Android: the code's own comment says the recogniser falls back online when it has no offline model, and the consent sheet is unchanged.

**The same commit, unrelated to captions (sign-up and login).** These ship with the branch if it merges:

- **Phone numbers.** A new `Formatter.toE164` builds the number from the dial code and what was typed, dropping spaces, dashes and the leading 0 ("0813 107 4640" becomes "+2348131074640", where the old code on `main` gave "+23408131074640"). It is used on the login and sign-up screens; sign-up passes the local part to `registerUser`, which prefixes the code. I did not check whether the server normalises a leading 0 itself.
- **Gender and date of birth.** A free-text gender field that had to match a word becomes a Male/Female list, and the date picker is calendar-only.
- **Login errors.** A failed login now logs its detail through `AppLogger`, which prints only in debug builds, and tells a person with no connection "Please Check your internet" instead of "Something went wrong".
- **Two raw `print` calls on the login path (removed on 30 Dec).** `e3dd110` had left two in `auth_service.dart`, `login`, one writing the request body (the phone number) and one the response. `814f902` deletes both. **`print(token)` is still there:** `auth_service.dart:90` on `main` (`setAccountType`) writes the stored bearer token, and the branch has it at :92. A bare `print` is not limited to debug builds in this code, unlike `AppLogger`. I did not run a release build to see where the output goes.

**Release state.** The commit raises iOS to **1.1.8 (17)** (`MARKETING_VERSION`, `CURRENT_PROJECT_VERSION` and the two Flutter build values in `project.pbxproj`; `main` has 1.1.7 (16)). Android is still 1.0.1+2 in `pubspec.yaml`. §3.4 describes `main`, which is unchanged.

**Switching a voice call to video (`62a8877`, 22 Dec, read on 23 Dec; carried).** The video button on the audio call screen, which did nothing, now emits `call.switch { requestId, callId, kind }`, waits up to 15 seconds for the acknowledgement, turns this phone's camera on and swaps to the video screen. The other phone follows `call.switched`, its camera stays off, and a toast tells the person to tap Video. The command's fields and its two kinds match `wsCallSwitchSchema`; the event is what `calls.service.ts` sends; asking for the kind the call already has is a quiet success on the server and a no-op on the phone. It is the first client code anywhere to use anything the 22 Dec backend shipped, and it uses the socket twin of `POST /calls/{id}/switch`. **The HTTP route and `GET /calls/{id}` are still called by nothing.**

**What I would check before the branch merges** (read, not run). The first four are carried from 23 Dec and the code has not changed on them; the rest are new today or reworded:

- **A missed `call.switched` is never repaired.** The server's own description of `GET /calls/{id}` is that a phone whose socket dropped during a call reads it after reconnecting. The client has no such read (its only call route is `POST /calls/{id}/ringing`), so after a reconnect the two phones could show different screens for the same call.
- **A screen swap pops everything above the call screen,** the captions consent sheet included (`popUntil` in `_swapCallScreen`). I did not check whether a running caption session, or a request waiting for an answer, survives the replaced route.
- **Permission comes first.** The phone asks for camera and microphone before the request, so a person who refuses never reaches the server. Both orders are reasonable; both belong in the test plan.
- **There is no way back to voice in the app.** The server accepts it any number of times, and the phone handles it when it arrives.
- **Whether recognition must stay on the phone is still a decision, and Android has half-made it.** `EXTRA_PREFER_OFFLINE` is a preference, and the comment beside it expects an online fallback; iOS asks for nothing. Either require it on both (`requiresOnDeviceRecognition` on iOS, and an answer for an Android phone with no offline model), accepting that on-device recognition is less accurate and unavailable for some languages, or have the consent sheet say that the phone's own speech service may use the network.
- **The recogniser is given the call's microphone track once, when captions start** (`_localAudioTrack` in `call_provider.dart`). I did not check whether that is still the same track after a voice-to-video switch, which publishes the camera on the same room.
- **Android 10 to 12 can install the app and cannot make captions.** The requester is told, after asking; the person with the old phone is never asked. That is a sensible fallback, and it should be in the release notes.
- **About 430 lines of new native code, none of it run here.** Two platform recognisers, an audio pipe on Android and a buffer request on iOS, are exactly the kind of code that behaves differently per device.
- **"Peer to peer" is not quite what the data path is.** Caption messages are published as LiveKit data messages, so they pass through whichever LiveKit server the call uses. Who runs that server, and whether it logs data messages, is not visible from here.
- **The language the speaker agreed to is not the language they end up captioning in.** A later language switch re-targets silently; the consent sheet names the person, not the language.
- **More messages, and nobody has measured them.** Every recogniser update is now translated and sent as a LiveKit data message (one at a time, newest first), where the 23 Dec code waited for 700 ms of stability. How many messages a minute that is, and whether the receiver's caption flickers, is not visible from here; no phone sends the server's `PUT /captions/sessions/{id}` numbers.
- **A link is now a tap target in a money app.** The browser opens with no confirmation or preview, and the pattern also matches bare domains such as `x.co` or `a.me`. Messages are end-to-end encrypted, so nothing server-side can screen them; whether a warning is wanted is a product decision.
- **Split the commit.** Captions, call switching, swipe-back navigation (`04c1702`, which changes navigation for every screen), the sign-up fixes, the chat links with their link-safe translation, and an iOS version bump now sit on one branch. The sign-up fixes, the links and the removal of `print(token)` can go to `main` on their own.

**Scoring.** Branch-only work scores nothing, as with the 11 Dec branches before #73, and server routes that no client calls score nothing either. The call switch, the native recognisers, the sign-up fixes and the chat links are branch-only, and line 2 already stands at 0.94. Once merged and wired to the server, captions would lift lines 2 (calling) and 3 (translation), the latter only a little: the server's `/translate` routes are still proposed and the chat translation still sits on its stub adapter.

### 3.9 Backend, 18 Dec: eight pull requests (carried)

Read on 18 Dec from the commit messages and the diffs; nothing was built or run. Carried unchanged except for item 3 below; Tuesday's backend work is §3.7. All eight were authored as `Phoenixdadhev` and merged under `Ayomikun Araoye` between 09:54 and 12:48 UTC (inferred to be the same person). The PR text refers to a "Dec 3 query audit"; I have not seen that document.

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
3. **The new pool limits and timeouts now reach both services, once deployed.** *Updated 22 Dec:* `beevia-api` pins schema 0.0.65 and `beevia-admin-api` 0.0.64 on `main` (they were 0.0.61 and 0.0.59), so the 10-connection pool and the 30 s statement timeout (in 0.0.62) are in what each builds. Whether either deploy succeeded is not visible from here. The indexes applied as soon as the migration ran, whichever version the services used.
4. **The three-character rule changes the app.** People search in chat, the recipient picker and the activity search return an empty list for one- and two-character terms. I have not read the mobile client's handling of an empty list or whether it waits for three characters.
5. **A payout that stays pending needs a person.** The change removes a double-pay risk (refund the customer while the bank may still pay), and replaces it with a manual step: someone has to read the Slack alert and look the payout up in Anchor by reference. Who that is is not recorded.
6. **Eight PRs in about three hours, merged by their author's other identity.** Whether anyone else read them is not visible (`gh` cannot read pull-request reviews here). The comment clean-ups touch hundreds of files, which is a lot for one reader to check as comment-only. The test gate is still not in front of any production deploy (`beevia-api`'s `sync` still does not `need` its test job); no workflow file changed.

### 3.10 A Dependabot bump on `beevia-mobile` (carried; nothing new)

`23f4e2b` ("deps(pub): bump the pub-minor-and-patch group across 1 directory with 16 updates", 30 Dec 04:07 UTC) was the only commit anywhere between 23 Dec and the 30 Dec edition's cut-off; `814f902` followed it by eleven hours (§3.8) and touches neither `pubspec.yaml` nor `pubspec.lock`. It sits alone on `dependabot/pub/pub-minor-and-patch-aee433d417`, one commit on top of `7bd7047` (`main`), and changes two files: `pubspec.yaml` (30 lines) and `pubspec.lock` (+129 / −121). Nothing in `lib/`, `ios/` or `android/` changes. Read with `git diff`; nothing was built or run.

The version ranges it raises in `pubspec.yaml`: `livekit_client` ^2.13.2 → ^2.16.0, `record` ^7.1.2 → ^7.2.0, `flutter_svg` ^2.3.2 → ^2.6.0, `file_picker` ^13.1.0 → ^13.6.3, `cached_network_image` ^4.0.6 → ^4.1.2, `build_runner` ^2.16.2 → ^2.17.2, `country_flags` ^4.1.2 → ^4.2.0 and `uuid` ^4.6.0 → ^4.7.0, and seven patch-level bumps (`provider`, `path_provider`, `permission_handler`, `local_auth`, `flutter_contacts`, `flutter_dotenv`, `image_picker_platform_interface`). That is fifteen changed ranges; the commit title says sixteen updates, so the sixteenth is presumably a lock-file-only package (not checked).

What a reader can see: (1) the count of Dependabot branches on the remote is still eight, so one older branch was removed in the same fetch; its name is not recorded. (2) `livekit_client` and `record` are the two packages the call screens, voice notes and, on `feat-captions`, the native recogniser's audio pipe depend on. A minor-version bump of the calls library is exactly what the captions branch should be tested against, and the branch removes `speech_to_text` from the same `pubspec.yaml` and `pubspec.lock`, so whichever merges second will conflict in the lock file. (3) Whether CI ran on the branch, and passed, is not visible from here (`gh` cannot read it). (4) Nobody owns this queue (recommendation 17 of 18 Dec).

---

## 4. Risks

- **The dashboard's chat-report "All" tab will hide reviewed reports** once the API change is live (§3.9); the API change deployed on Friday if its CI passed, and the screen has not changed. A moderator who opens "All" to see history sees only the pending queue and may not notice.
- **The production database is migrated by automation from `main`,** and Friday's migrations are non-concurrent index builds plus an extension (§3.9); Tuesday's two releases add captions tables (§3.7). Size and success are not visible from here.
- **A payout accepted without a transfer id now waits for a person,** with a critical Slack alert and no recorded owner (§3.9).
- **A build from `main` exposes Status with nobody recorded to review it.** Three reports hide a status; a case then waits for a Super Admin with no dashboard screen. Unreviewed cases keep readable evidence without limit (`suggestions.md` §4.21).
- **A suspended user would stay on signed-in screens with every call failing.** Inferred from the missing handling; not run.
- **Money can be held with no way out for the person and no view of it for staff** (the NIN freeze), and more accounts can lapse each day. The size is unknown from here.
- **An unlocked phone is enough to delete an account in the app,** and the screens that do it are now merged.
- **Captions say more than they enforce, if merged as they are.** The speaker is told Beevia never receives their audio; the phone's own recogniser may send it to its vendor, and the native code asks iOS for nothing and Android only to prefer offline recognition (30 Dec), with a network fallback that its own comment expects. Branch only (§3.8).
- **A release build would write the bearer token to the device log** (`print(token)`, `auth_service.dart:90` on `main`, :92 on the branch). The two login `print` calls that the branch added on 23 Dec were deleted on 30 Dec (§3.8).
- **The captions client and server disagree on the message, how often it is sent and who holds consent** (call switching is the exception, §3.8)**.** If the branch merges as it is, the admin switch, the test-user rollout and the failure alert do nothing for it, and two phones on different message formats show no captions to each other. The server's draft is unapproved (§3.8).
- **A tap on a link in a chat message opens the browser with no warning** (`814f902`), in an app that moves money; messages are encrypted, so only the client could warn. Branch only (§3.8).
- **Captions are limited by the weakest person on the call.** One participant who is not on the test list turns captions off for everyone; testers will see "unavailable" with no reason (§3.7).
- **A phone that misses `call.switched` is not corrected.** The branch has no `GET /calls/{id}` read, so after a reconnect the two phones may disagree about voice or video (§3.8). Branch only.
- **A navigation change for every screen is waiting on a calls branch.** If `feat-captions` merges as it is, the slide transition and swipe-back reach every screen at once (§3.8).
- **A minor-version bump of the calls library is waiting in a Dependabot branch while the captions branch is built on the old one.** `livekit_client` 2.13.2 → 2.16.0 (§3.10); untested here, and the two branches will conflict in `pubspec.lock`.
- **A 25,000-line merge in one step.** Whether anyone reviewed it, and whether its CI passed, cannot be seen from here.
- **Backend and dashboard changes reach production on push,** with no test gate visible: eight backend PRs did so on Friday and ten more on Tuesday, five of them merged within two minutes of each other.
- **The review queue has code behind it and nobody accepting;** 1002 is 56 days past its end and the work now happening, the captions and call-switching work, Friday's backend work and the captions branch included, is on no board.
- **The dashboard has no open item and no commit from its owner for 62 days,** while 17 moderation routes, 11 captions routes and the support inbox wait for screens, and one existing screen now needs a change.
- Carried, unchanged: the limit and approval checks can be raced; deletion leaves personal data outside the encrypted record; `KYC_RESET_ENABLED` has no production guard; BVN and NIN lookups send a consent flag with no consent record.

---

## 5. PRD gap

No rubric line moves. Nothing merged to `beevia-mobile` or `beevia-admin` since 11 Dec, and nothing merged anywhere since (the only person-authored commit since 23 Dec is `814f902` on `feat-captions`, and Dependabot's branch of 30 Dec is a dependency bump; neither scores). Tuesday's backend work is not a rubric item: live captions are not in the PRD's capability list, and the two call routes (`GET /calls/{id}`, `POST /calls/{id}/switch`) are called by no merged client, so line 2 (calling) keeps the 0.94 it earned from #73. The call-switch commit and the native-recogniser and sign-up commit (23 Dec) are on `feat-captions` only, and branch-only work scores nothing; the sign-up fixes would touch line 4's onboarding flow only slightly, once merged, and `814f902` (30 Dec: tappable links and link-safe on-device translation) would touch lines 1 and 3 only slightly. Line 11 (admin oversight) reads the dashboard spec's modules, and the eleven captions routes belong to no module of it. The captions branch would add to lines 2 and 3 once it is merged and wired to the server, and not before. The structural gaps are the same: international KYC (6 points), cross-currency FX (12), consent management (4) and, in part, multi-currency wallets and virtual cards. Account deletion (PRD Flow 8) has screens but no capability line, and Status and live captions are outside the PRD, so neither is scored.

---

## 6. Team performance: detail

All flow figures come from the activity sidecars (the `actiontime` of each transition), never from `Last Modified`. The 7-day window is 24 Dec 15:03 → 31 Dec 15:03 UTC. Commit counts are non-merge commits on all remote branches in that window, with each person's git identities summed and bots excluded. The two identity mappings (`Phoenixdadhev` → Ayomikun, `Davidtariq96` → David) are inferred, not confirmed. **No submission was made by anyone, so there is no actor split to report.** Median cycle times are unchanged. **Ayomikun has no commit in the window: his 13 of Tuesday 22 Dec (one burst, none since) left it on 29 Dec, as the 17 of Friday 18 Dec left on 25 Dec. David's 1 is `814f902` on the captions branch (30 Dec 15:30); his 23 Dec commit left the window yesterday. A commit count that stays at 1 because the window moved is not a trend.** Dependabot's commit is a bot and is not counted.

### 6.1 Ayomikun Araoye: backend + admin API

No commit in the window. His 13 under `Phoenixdadhev` were all **on Tuesday 22 Dec (00:44 to 07:23 UTC; nine in `beevia-api`, two in `beevia-admin-api`, two in `beevia-db-schema`, merged as ten PRs, §3.7)**. The 17 commits of Friday 18 Dec (09:41 to 11:18 UTC, merged as eight PRs, §3.9) left the window on 25 Dec; the 13 of Tuesday left it on 29 Dec. Last board submission `I362`, 50.3 days ago. No commit since Tuesday morning. No WIP on any board, and 16 leaves in REVIEW/QA that nobody has accepted or returned. That wait is a review-process matter, not a delivery one, and neither Friday's work nor Tuesday's is on a board.

### 6.2 David Samuel: mobile

1 commit in the window, `814f902` on the unmerged `feat-captions` branch (30 Dec 15:30 UTC, §3.8; the 23 Dec commit left the window yesterday, and the earlier ones before it). It speeds up the captions, adds chat links and an Android offline preference, and deletes two login `print` calls; the one before it replaced the speech plugin with native recognisers and carried sign-up fixes. Captions are not a board item, and for captions the server has a contract that the branch does not use. Two WIP items, both with code on `main`: `I331` at 70.2 days and `I361` at 58.3 days, against a median of 0.99; they read as items left in the wrong column. Last own board submission `I286`, 78.0 days ago, while the code kept moving. The board is the stale record here.

### 6.3 Philip Chidera: design

No submission, no WIP, nothing To do. Last board action 2 Nov, 59.0 days ago. Design files are not in git, so whether work is continuing cannot be read from here.

### 6.4 Promise Udo: admin dashboard

No commits in the window; the last, `64304ef` on 30 Oct, is 62.0 days old. No open item on any board. The admin items on 1002 (`I348`, `I349`, `I351`) are unassigned. A quiet remote is not evidence that nothing is being done; the question is what the current work is and where it is tracked. Status moderation screens and NIN status are the two things users now depend on this surface for, Friday's API change adds a third (the chat-report "All" tab, §3.9), and Tuesday's captions switch is a fourth: eleven routes with no screen (§3.7).

### 6.5 Weekly submission trend (leaves, transitions into REVIEW/QA)

| ISO week | 1002 | by the leaf's owner | by another team member | by board administration |
|---|---:|---:|---:|---:|
| 2026-W44 (26 Oct → 1 Nov) | **10** | 5 | 5 | 0 |
| 2026-W45 (2 → 8 Nov) | **16** | 8 | 6 | 2 |
| 2026-W46 (9 → 15 Nov) | **1** | 1 | 0 | 0 |
| 2026-W47 to W53 (16 Nov → 31 Dec) | **0** | 0 | 0 | 0 |

Leaving aside the three bulk sweeps (3 Sep, 30 Sep, 21 Oct), nobody but its submitter has accepted an item from review since `BVA-I268` on 16 Sep. **The bottleneck in acceptance is the review process, not the developers.**

### 6.6 What this does not measure

- **No estimation points on any board,** so item counts say nothing about workload.
- **Unpushed and untracked work.** Everything since 12 Nov, the 11 Dec merge, the captions branch, Friday's eight backend PRs and Tuesday's ten included, is absent from every board.
- **Anything done outside git and Zoho,** including database changes, messages to users, device testing and decisions made in conversation.
- **Correctness.** No build, test or app run took place. A commit count says nothing about the size or the value of the change.

---

## 7. Previous recommendations: where they stand

Written on 18 Dec; thirteen days have passed since (editions on 21, 22, 23, 24, 25, 28, 29 and 30 Dec). **One of the 19 is partly met** (the schema pins moved, on 22 Dec); nothing moved since. The only new work since then is the captions and call-switching backend and the branch's call-switch, native-recogniser, sign-up and chat-link commits, which none of them covers.

| Recommendation from 18 Dec | Status on 31 Dec |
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
| **12. Put the 11 Dec work on the board; decide where speech recognition runs before `feat-captions` merges** | ❌ No. The 11 Dec merge, the captions branch, Friday's eight PRs and Tuesday's ten are untracked, and so are the branch's call-switch, native-recogniser, sign-up and chat-link commits. Speech recognition is now the app's own native code (23 Dec); since 30 Dec Android asks to prefer offline recognition and iOS asks for nothing, and no decision is recorded |
| **13. Second reader; test gate back; pin `vercel-deploy.yml`** | ❌ No workflow changed |
| **14. Decide whether Status is in the MVP** | ❌ No record |
| **15. Give the dashboard current work; send `status=all` first** | ❌ No commit in `beevia-admin` since 10 Dec; none from its owner for 62 days. `reports-queue.tsx:43` unchanged |
| **16. Concurrency on limit and PIN checks; wider rate limiting** | ❌ No code |
| **17. Give the Dependabot queue an owner** | ❌ Still eight Dependabot branches, none moved since 30 Dec (§3.10); no owner recorded |
| **18. The carried list** | Unmoved |
| **19. Check the `v0.0.62` and `v0.0.63` sync runs; name who watches the payout alert; move both services to the new schema version** | **Partly.** Both services now pin a current schema on `main` (`beevia-api` 0.0.65, `beevia-admin-api` 0.0.64). The sync runs and the alert's owner are not visible |

**One of the 19 moved, in part, and not today.** The one new commit since 30 Dec is `814f902` on `feat-captions` (§3.8), which bears on 12 (an Android offline preference, no recorded decision) and on §8 items 20 and 23, and meets none of them. Nothing else changed.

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
12. Put the work merged on 11 Dec, the captions branch, Friday's backend work and Tuesday's captions and call-switching work on the board, so the next sprint starts from what exists. **Before `feat-captions` merges:** decide whether speech recognition must stay on the phone (the 23 Dec native rewrite did not change this, and on 30 Dec only Android got a preference for offline recognition), make the consent sheet say who transcribes, and either split out the swipe-back commit (`04c1702`, which changes navigation for every screen) or test every screen with it on both platforms.
13. A second reader before merge on money and deletion changes; `needs: test` back on `beevia-api`'s `sync`; find out what `vercel-deploy.yml` runs and pin it.
14. Decide on the record whether Status is in the MVP, and take its open product decisions.
15. Give the dashboard current work, with Promise as owner: **send `status=all` from the chat-report "All" tab first,** then Status moderation and the NIN view.
16. Make the limit checks and the PIN check hold under concurrency; add rate limiting beyond the web-deletion routes.
17. Give the Dependabot queue an owner.
18. Carried: confirm migrations 0055 to 0061, the seed and `ANCHOR_POOL_ACCOUNT_ID` in production; startup check for the two test flags; storage-log and uploader backfill; a support role and duty rota; consent records for BVN and NIN; card default and limit meaning; reopen `I380`/`I384`; assign `I359` and `I390`; generate `openapi.yaml` in CI; the rest of the 10 Dec list.
19. Check that the `v0.0.62`, `v0.0.63`, `v0.0.64` and `v0.0.65` sync runs succeeded, and say who watches the "payout accepted without a transfer id" alert. (The pins moved on 22 Dec, so the schema-version half of this item is done on `main`.)
20. **Settle one caption message format, then build both sides to it.** Tick or change the boxes in `docs/live-captions.md` with both mobile developers; have the client read `GET /captions` when the app opens and when a call starts, send its choices through `PUT /calls/{id}/captions`, listen for `call.captions`, and report numbers through `PUT /captions/sessions/{id}`. Decide before then whether translation happens on the speaker's or the receiver's phone, and whether one non-test user should switch captions off for a whole test call. The call-switch commit already shows the pattern: it was built to the server's fields. The branch's `unavailable` message (23 Dec) has no counterpart in the draft; either add it there or drop it. **Decide on-device recognition at the same time** (Android has `EXTRA_PREFER_OFFLINE` since 30 Dec; iOS has no `requiresOnDeviceRecognition`), or reword the consent sheet. Decide too how often a caption is sent: the draft says finished sentences, and the branch has sent every recogniser update since 30 Dec.
21. Give the eleven `/admin/captions/*` routes an owner on the dashboard, or leave them to be called by hand and say so; they are the switch that turns captions off for everyone.
22. **Before the call-switch commit merges:** have the client read `GET /calls/{id}` when the socket reconnects mid-call, check that a running caption session and a pending request survive the screen swap, and decide whether the video screen needs a way back to voice. Test it with two phones, one of them with the app in the background.
23. **Take the sign-up fixes and the chat links out of the captions branch, and delete `print(token)`.** Move `Formatter.toE164`, the gender list and the calendar-only picker to their own pull request into `main`, and `text_links.dart` with its bubble and translation changes to another; the two `print` calls in `login` are already gone (30 Dec), `print(token)` at `auth_service.dart:90` is not; make sure no other bare `print` writes a phone number, token or code in a release build. Check that the server accepts the number the new formatter builds.
24. **Decide whether a link tapped in a chat message needs a warning.** `814f902` opens the external browser at once, and the pattern also matches bare domains on 21 top-level domains. Messages are end-to-end encrypted, so only the client can add one.

---

## Admin dashboard board

**Read today, and unchanged.** `0901-admin` has 12 of 12 items Done (8 leaves + 4 parents).

| Status | 30 Dec | 31 Dec |
|---|---:|---:|
| Leaves In progress | 0 | **0** |
| Leaves Done | 8 | **8** |
| Parents Done | 4 of 4 | **4 of 4** |
| Board actions since the previous export | 0 | **0** |
| Days since any activity | 42.0 | **43.0** |

The sprint ended 22 Sep, so **the admin dashboard has no open sprint and no open item on its own board.** Its tracked work sits on the consumer board's 1002 (`I348` in REVIEW/QA, `I349` and `I351` To do, all unassigned). These figures are never added to the main board's.

---

## Appendix: method and readiness rubric

### MVP readiness: ≈69% (estimate; 68.98, no change)

**Target 2026-09-01 (provisional). The target date passed 121 days ago.** Weights are frozen and there is no methodology change. The only person-authored commit since 23 Dec (`814f902`, 30 Dec) is on `feat-captions`, and nothing merged to a client or the dashboard since 11 Dec, so no score moves; the captions branch, with its call-switch, native-recogniser, sign-up and chat-link commits, is not scored. Scores measure build on `main`, not acceptance and not correctness.

| # | Capability | Weight | Score | Δ | Evidence |
|---|---|---:|---:|---:|---|
| 1 | E2EE messaging | 15 | 0.92 | 0 | #73: forward (`forward_message_screen.dart`), starred, voice notes, edit; catch-up applies deletions (`ChatEvents.applyChange`). Tappable links in chat bubbles (`814f902`) are on `feat-captions` only |
| 2 | Voice & video calling | 8 | 0.94 | 0 | #73: `call.ringing` handled and reported. `call.ended` unhandled. **Server only (22 Dec):** `GET /calls/{id}` and `POST /calls/{id}/switch`; no merged client calls either, so nothing is added. Live captions, native speech recognition (`e3dd110`, 23 Dec), its 30 Dec speed-up and Android offline preference (`814f902`) and the call-switch client (`62a8877`, 22 Dec) exist on `feat-captions` only and are not scored |
| 3 | Message translation | 7 | 0.60 | 0 | `StubTranslateAdapter` still bound. `translateBetween` for captions and the link-safe on-device translation (`814f902`) are on the branch only |
| 4 | Local KYC tier (BVN) | 8 | 0.95 | 0 | Tier limits enforced. Tier 3 and holds unbuilt. The sign-up fixes (phone format, gender list) are on `feat-captions` only |
| 5 | International KYC tier | 6 | 0.00 | 0 | Proposed only |
| 6 | Multi-currency wallets | 12 | 0.85 | 0 | `activeNgn()` unchanged. The new checkout replaces how NGN top-up is shown |
| 7 | Send / request / receive in chat | 12 | 0.92 | 0 | Biometric option gated but still rejected by the server |
| 8 | Cross-currency FX settlement | 12 | 0.00 | 0 | `/fx/*` proposed only |
| 9 | Virtual cards | 10 | 0.88 | 0 | Verification model undecided; limits cap funding only |
| 10 | Consent management | 4 | 0.00 | 0 | No endpoint, record or board item |
| 11 | Admin oversight | 6 | 0.97 | 0 | The eleven `/admin/captions/*` routes (22 Dec, carried) belong to no module of the dashboard spec and have no screen, so nothing is added. Cursor paging and open-work defaults landed on 18 Dec: a contract change on existing modules. No dashboard screens for Status moderation; the chat-report "All" tab needs `status=all` |
| | **Weighted total** | **100** | **68.98** | **0** | **≈69%** |

### What this report cannot tell you

- **Whether the 11 Dec merge builds, passes its tests or works.** Nothing was run and CI results are not visible.
- **Whether anyone reviewed #73,** or when it was opened.
- **Which build users or testers have,** and whether one has been made from this `main`.
- **How many accounts are frozen, what they hold, and whether there are real users among them.**
- **Whether anyone changed dates in the database, messaged users or decided the outcome in conversation.**
- **What production runs** (migrations, seed, routes, settings, deploys), including whether Friday's migrations, the eight backend deploys and Tuesday's two schema releases and ten PRs succeeded, and whether LiveKit's webhooks were in fact being refused.
- **Whether Friday's and today's backend changes pass their tests,** and whether anyone but their author read them.
- **Whether switching a call to video works on two real phones,** or what the screen swap does to a running caption session. Nothing was run.
- **Whether the native recognisers work on a real phone,** on which Android versions and devices, or whether the recogniser a phone uses sends audio off the device (Android's offline preference of 30 Dec is a hint, and which phones have an offline model is not visible). Nothing was run; the platform facts in §3.8 come from Apple's and Android's published documentation.
- **Whether the faster caption path of 30 Dec is faster in a call,** or whether the receiver's caption flickers at the new send rate. Nothing was run.
- **Whether captions work at all, or are accurate or fast enough.** Nothing was run; the server's numbers and the admin metrics would measure it once phones send them, and none do.
- **Whether anyone has unpushed work,** or what was done off the remote.
- **Velocity for any sprint.** Nothing is estimated.

### Method

**Pipeline.** The `beevia-refresh` steps ran in this order:

1. Three exports, run as three separate background calls (main, admin, and the 1002 scratch copy), all exit 0: the main board (step 1a, 64 items, `--modified --activity`); the admin board (step 1b, with `--sprint 0901-admin`, 12 items); and a read-only scratch export of 1002 (63 items). Each sidecar was byte-compared and each CSV compared after its preamble with its 30 Dec counterpart: all identical. The 1002 export again printed the "FIELD_MAP gap" warning for `Epic`, which is the sampling warning noted before, not a token scope gap.
2. Fast-forward sync (step 2), exit 1 (same result as 30 Dec). `beevia-admin` and `beevia-mobile` were already current; no branch switch, no file written. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were refused as `diverged` (one local commit each, unchanged since early September), 258, 86 and 129 commits behind `origin/main`. The remote branches were read with `git log`, `git diff`, `git show` and `git grep` against `origin/main` and the remote branches, not by touching any working tree.
3. Audit (step 3), through `uv run --no-project --with pyyaml --with markdown`: against a fresh `origin/main` shadow it exited 0 on the first run, 199 / 104, proposed 32 / 18, all four specs healthy. In-repo it exits 1 with the same phantom lines as every day, and its `SINCE` block reports no change. The audit ran through `uv run --no-project --with pyyaml --with markdown` from the start, since the default `python3` has neither.
4. Spec reconciliation (step 4): none needed; no controller, DTO or service changed on any `main`, so no spec, RFC or `suggestions.md` was touched. The call-switch contract on the branch was compared with `wsCallSwitchSchema`, `calls.service.ts` and the gateway handler by reading on 23 Dec. No controller, DTO or service changed on any `main` today, and the one new commit (`814f902`) is client code that calls no Beevia route it did not call before, so no spec was touched. `814f902` was read in full with `git show`; the commit read on 24 Dec (`e3dd110`: its native recogniser calls, message types and sign-up changes, with the Apple and Android recogniser facts checked against the platforms' published documentation) is carried with `814f902`'s changes applied (§3.8).
5. Board analysis on today's 1002 export with the 4 Dec scratch copies of 0901 and 0902 (still in `/tmp`; both sprints are closed, so they do not change): every figure reproduces the 30 Dec one, with ages advanced by one day, and the medians match (1.48 d, n=22; 0.99 d, n=36; 0.89 d, n=3).
6. Commit counts per repository and person over all remote branches. The 7-day window now starts at 24 Dec 15:03 UTC. Merge times are normalised to UTC; `git` prints each committer's own zone.
7. This report and its web edition.

No subagents were used: the Agent tool accepts only the aliases `sonnet`, `opus`, `haiku` and `fable`, not the exact model ID `claude-sonnet-5-5` the skill requires, so the work was done directly.

**A note on who appears here.** Only people whose work is tracked have rows. Board administration is done by a non-contributor and is not named.

The `speech_to_text` fact carried since 17 Dec no longer applies, because the plugin is gone from the branch. The Apple and Android facts in §3.8 were checked against their published documentation on 24 Dec, not on a device; Android's `EXTRA_PREFER_OFFLINE` was not looked up again today, and what the report says of it rests on the code's own comment. **Nothing was executed from any sub-repo.** No build, test or package step ran, and no sub-repo file was edited. Nothing was committed, pushed or deployed.

**Files changed this cycle:** this report, `web-report/2026-12-31.html`, `web-report/index.html`, and four new export files (`sprint-board-exports/beevia-sprint-board-2026-12-31.csv`, `beevia-activity-2026-12-31.json`, and the two `admin/` counterparts). No spec, RFC or `suggestions.md` was edited. No sub-repo working tree changed.

**Degraded inputs.**

- **Three repositories remain unsynced** (`diverged`). Every backend claim is made against `origin/main` through the shadow.
- **`ZOHO_SPRINT_FILTER` is still `08-01`,** so the in-repo main export is a frozen closed sprint and all 1002 figures come from a scratch copy outside the repository.
- **Step 1b needs `--sprint 0901-admin`,** which the skill's command omits.
- **The default `python3` has no PyYAML or `markdown`,** so `audit.py` and the web-page generator run through `uv`.
- **The export's "Epic … FIELD_MAP gap" warning appeared.** It is a known sampling artefact.
- **Pull request details, reviews and CI results cannot be read** (`gh` cannot resolve the repositories with the token here), so who reviewed Friday's eight PRs and whether the production sync ran are unknown.
- **The item-to-code mapping for the 24 REVIEW/QA leaves is carried** (backend from 11 Nov, mobile from 10 Nov).
- **The Apple and Android speech-recognition facts come from published documentation,** not from a device, and what a given phone's recogniser does is not visible from here.
- **The captions and call-switch contracts in the specs are read from code, not from a running server,** and the caption message between phones is a draft that exists only in `docs/live-captions.md`.
