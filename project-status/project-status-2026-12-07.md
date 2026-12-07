# Beevia — Project Status

**As of 2026-12-07** · Sprint **1002** (21 Oct → 5 Nov, **ended thirty-two days ago, day 48**): **63 items, 44 leaves: 1 To do · 2 In progress · 33 REVIEW/QA · 0 BLOCKED · 8 Done** · Sprint **0901-admin** (3 Sep → 22 Sep): closed, 12 of 12 items Done · Sprint **0902** (30 Sep → 15 Oct): swept 21 Oct, static · Sprint **0901** (3 Sep → 22 Sep): closed 30 Sep, static · Sprint **08-01** (11 Aug → 28 Aug): closed 3 Sep
Sources: **All three board exports completed today (15:02 UTC), and every audit trail is byte-identical to the 4 Dec one.** `sprint-board-exports/beevia-sprint-board-2026-12-07.csv` + `beevia-activity-2026-12-07.json` (64 items, sprint 08-01, frozen); `sprint-board-exports/admin/beevia-admin-sprint-board-2026-12-07.csv` + its activity sidecar (12 items, sprint 0901-admin); the read-only scratch export of sprint **1002 (63 items)** in `/tmp/beevia-scratch/1002/`. All five repos were read at `origin/main`, plus the remote branches and `refs/pull/*`. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were read through a `git archive` shadow, because their working trees are still `diverged`. Client behaviour was read from the code, not from commit messages.

Scope: five boards, kept separate and never summed. **Code and board window: 4 Dec 15:52 UTC → 7 Dec 15:06 UTC, 3.0 days, most of it a weekend.**

---

## Quick overview

> **The NIN grace period for existing users ran out yesterday, and no code changed before it did. As `main` stands, a user with a verified BVN and no NIN can now neither send, pay, fund a card, withdraw to their bank nor accept money, and nobody else can pay them. Their bank account number still takes deposits, and they cannot delete the account while it holds a balance. How many people that is, and whether anyone dealt with it directly in the database, cannot be seen from here. The next accounts reach the same point from Wednesday 9 Dec. Nothing else happened: no commit in any repository since 3 Dec and no action on any board since 18 Nov. Checking what a refused user sees corrects the 4 Dec edition and turns up a one-line bug: in chat, the app prints the server's error code (`kyc_required`) in place of its sentence. The API surface is 188 / 93 with no drift, and the MVP estimate is unchanged at 68.52 (≈69%).**

| Metric | 4 Dec | 7 Dec | Δ |
|---|---:|---:|---|
| NIN grace for existing users | ends about 6 Dec | **ended about 6 Dec, midday UTC** | inferred from the 6 Nov release time; no code or board change records a decision |
| Next accounts to reach their own 30 days | not reported | **from 9 Dec** | accounts opened without a NIN since 9 Nov (`beevia-api` #104) |
| Person-authored commits on any branch in the window | 22 (ten days) | **0** | last: `144a79d`, 3 Dec 21:15 UTC |
| Pull requests merged in the window | 9 (ten days) | **0** | highest PR numbers unchanged: api #124, admin-api #35, db-schema #41, mobile #70 |
| Board actions on 1002 since the previous export | 0 | **0** | last action 11 Nov 06:53 UTC, **26.3 days** ago |
| Board actions on 0901-admin since the previous export | 0 | **0** | last action 18 Nov 15:03 UTC, 19.0 days ago |
| Sprint 1002 items (leaves + parents) | 63 (44+19) | **63 (44+19)** | none added, none removed |
| Sprint 1002 leaves To do / In progress / REVIEW/QA / BLOCKED / Done | 1 / 2 / 33 / 0 / 8 | **1 / 2 / 33 / 0 / 8** | no change since 11 Nov |
| Transitions into REVIEW/QA, last 7 days (leaves) | 0 | **0** | ISO weeks 47, 48 and 49 closed with none (§6.5) |
| Items that left REVIEW/QA on 1002, ever | 0 | **0** | |
| 1002 REVIEW/QA leaves with matching **merged** code | 24 of 33 | **24 of 33** | carried; nothing merged |
| API surface (consumer / admin) | 188 / 93 | **188 / 93** | audit exit 0 on the first run; no spec change |
| Proposed operations (consumer / admin) | 32 / 18 | **32 / 18** | |
| Mobile branch furthest ahead of `main` | 5 commits, +25,363 / −1,150 (184 files) | **unchanged** | still no PR for either branch |
| iOS project version on `main` / on the branches | 1.1.1 (10) / 1.1.6 (15) | **unchanged** | |
| Open Dependabot PRs on `beevia-mobile` | 8 | **8** | |
| Backend repos that deploy or migrate production on push with no test gate | 3 of 3 | **3 of 3** | |
| `beevia-admin` days since a commit | 35.0 | **38.0** | |
| `beevia-mobile` days since `main` moved / since a person's commit on any branch | 24.0 / 0.8 | **27.0 / 3.7** | |
| `beevia-api` / `beevia-admin-api` / `beevia-db-schema` days since a person's commit | 0.9 / 1.8 / 0.9 | **3.8 / 4.7 / 3.9** | |
| Estimation points set (1002) | 0/63 | **0/63** | |
| MVP readiness (estimate) | ≈69% (68.52) | **≈69%** (68.52) | 0 |

**One correction to the 4 Dec edition: what a refused user sees.** That edition said an affected user "would see a generic failure", and that refusals for Tier 0, a limit or a restricted account all showed as a generic error. That was wrong. Three different things happen on `beevia-mobile` `main`:

- **Before and after the date, Home and Wallet carry a banner** with an "Add NIN" button: "Add your NIN by {date} to keep your limits.", then "Your limits are paused. Add your NIN to send money again." The 4 Dec edition noted the NIN screen and missed the banner. It reaches only people running a build from 10 Nov or later.
- **The screens that call the API over HTTP** (bank withdrawal, card actions, paying a request) show the server's own sentence, for example "Finish verifying your identity to move money."
- **Sending, requesting and accepting money in chat show the error code**: `kyc_required`, `max_balance_exceeded`, `recipient_cannot_receive`. This is the new bug (§3.2).

**Team, at a glance:**

| Person | Owns | Board leaves | Submissions (7d) | Median cycle | Open WIP | Commits (7d) | Flag |
|---|---|---|---:|---|---|---:|---|
| Ayomikun Araoye | backend + admin API | **1002: 18** (16 REVIEW/QA, 2 Done) · `I392` shared · 0901-admin: 4, all Done | **0** (last own: `I362`, 11 Nov) | 1.48 d (n=22) | none | **21**, all 1 to 3 Dec, under `Phoenixdadhev` | Nothing pushed since Thursday. The grace-period question is a backend one |
| David Samuel | mobile | **1002: 16** (1 To do, 2 In progress, 11 REVIEW/QA, 2 Done) · `I392` shared | **0** | 0.99 d (n=36) | 2: `I331` (**46.2 d**), `I361` (34.3 d). Both have code on `main` | **1**, 3 Dec, under `Davidtariq96` | Two stacked branches with no PR. Chat error text is a one-line fix |
| Philip Chidera | design | **1002: 7** (4 REVIEW/QA, 3 Done) · `I392` shared (Done) | 0 | 0.89 d (n=3) | none | n/a | No board action in 35.0 days |
| Promise Udo | admin dashboard | 0901-admin: 4, all Done · **1002: 0** | 0 | n/a | none | **0** (`beevia-admin`, last 30 Oct) | No commit in 38.0 days; no item open on any board |

**The three questions for standup:** (1) **How many accounts are at Tier 0 with money in them today, and is bank withdrawal meant to stay closed to them?** One database query answers the first half: users with a verified BVN, no `nin_verified_at` and a `kyc_grace_until` in the past, joined to their wallet balance. (2) **Who ships the chat error fix, and can it go to `main` on its own,** without waiting for the two branches? (3) **When do the two mobile branches become pull requests?**

**The three things worth knowing:**

1. **The date this report flagged has passed, and the effect is wider than it said.** A lapsed user is held to a maximum balance of zero. That blocks sending and withdrawing, and it also means nobody can pay them: a send or transfer to them is refused with "This user cannot receive money yet." A bank transfer into their account is still credited, with an internal alert, and then cannot leave. Deleting the account is blocked while it holds money. The only way out is adding a NIN. For a user whose NIN lookup fails, neither the API nor the admin API has a way to extend or lift the freeze (§3.1).

2. **In chat, a refused payment shows a code.** The server sends both a code and a translated sentence. The app takes the code. This affects every refusal on send, request and accept, including ordinary ones such as insufficient funds, and the line has been on `main` since 15 Sep. It matters more now that a whole group of users is being refused. The fix is to swap two operands on one line (§3.2).

3. **Nothing moved anywhere else.** No commit in five repositories since Thursday evening, no board action in nearly three weeks, no successor to a sprint that ended 32 days ago, and none of the 33 recommendations from 4 Dec met. Most of this window was a weekend, so that last figure says little about pace and the others say the same as before (§1, §7).

**If you read nothing else:** today, count the accounts at Tier 0 with a balance and decide what happens to their money; then make chat show the server's sentence. The next accounts lapse from Wednesday.

---

## 1. Board movement

### 1.1 All three boards read; none moved

| Board | Items | Last action | Since the 4 Dec export |
|---|---:|---|---|
| 1002 (live, scratch export) | 63 (44 leaves + 19 parents) | 11 Nov 06:53 UTC, 26.3 days ago | **0 actions.** Sidecar byte-identical; CSV identical apart from its export date |
| 0901-admin | 12 (8 leaves + 4 parents), all Done | 18 Nov 15:03 UTC, 19.0 days ago | **0 actions.** Sidecar byte-identical |
| 08-01 (the in-repo main export) | 64 (41 leaves + 23 parents), all Done | 3 Sep | **0 actions.** Sidecar byte-identical. The audit's `SINCE` block reports no change, as it must for a closed sprint |
| 0902, 0901 | closed | 21 Oct, 30 Sep | not re-exported; the 4 Dec copies were used for cycle times |

Zoho's sprint list, checked before the exports, is `['1002', '0902', '0901', '08-01', '0702', '0701']` for Beevia and `['0901-admin']` for the admin project: **no successor to 1002 on either board.** `ZOHO_SPRINT_FILTER` still points at 08-01.

### 1.2 Thirty-two days past 1002's end

36 of its 44 leaves are not Done: 33 in REVIEW/QA, 2 In progress (`I331`, `I361`) and 1 To do (`I373`). **No item on 1002 mentions the NIN, the BVN or the grace period,** in its name or its description. The limit items (`I359` to `I362`) cover the screen and the endpoint, not what happens when the 30 days run out. Status, account deletion, tier enforcement, message edit, Forgot PIN and both mobile branches are still on no board.

---

## 2. Sprint 1002: what is in review, and whether the code exists

Unchanged since 11 Nov, and no `main` moved, so the 4 Dec mapping is carried.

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

**Audit clean on the first run.** Against a `git archive` shadow of `origin/main` (`$BEEVIA_ROOT=/tmp/beevia-shadow-2026-12-07`): 188 routes in code and 188 in `openapi.yaml`, 93 and 93 in `openapi.admin.yaml`, proposed 32 / 18, exit 0. A parse of all four specs finds no null-valued key, so no description is cut at a comma. **No spec file was changed.** The in-repo audit still reports phantom lines from the three `diverged` working trees (2 / 59 / 59); they were not acted on.

| Repo | `origin/main` | Since 4 Dec |
|---|---|---|
| `beevia-api` | `8f8d364` | unchanged |
| `beevia-admin-api` | `d49641d` | unchanged |
| `beevia-db-schema` | `ddc2fdf` (v0.0.60) | unchanged |
| `beevia-admin` | `64304ef` (30 Oct) | unchanged |
| `beevia-mobile` | `e40116d` (10 Nov) | unchanged; `feat-status-delete-account` still `144a79d` |

With no new code, the time went into the one thing that changed by the calendar: what the server and the app now do to a lapsed account.

### 3.1 After the grace: what the code does

Read from `origin/main`; nothing was run, and no database was looked at.

- **When.** Migration 0051 gave every banking user (`kyc_level` 1 or higher) `kyc_grace_until = now() + 30 days`. It shipped in v0.0.51, released 6 Nov at 12:13 UTC, so for those users the date was about midday UTC on 6 Dec. If production ran the migration later, the date is later by the same amount.
- **What a lapsed account is.** `effectiveTier` returns 0, and Tier 0 sets the daily, monthly, single-transfer and maximum-balance limits all to zero.

| Action | Result for a lapsed user |
|---|---|
| Send, transfer, pay a request, fund a card, withdraw to a bank | refused, `403 kyc_required` |
| Accept a send, request money, start a top-up | refused, `400 max_balance_exceeded` (the limit shown is 0.00) |
| **Be sent or paid money by someone else** | refused to the sender, `400 recipient_cannot_receive` |
| **Receive a bank transfer to their account number** | **credited**, and an internal "over maximum balance" alert is raised |
| Move money from a card back to the wallet | allowed |
| Request a new card (it carries an issuance fee) | not checked against the tier, only the account status |
| Delete the account | blocked while a balance remains (`nonzero_balance`) |

- **A send already waiting for them** cannot be accepted; it returns to the sender when it expires.
- **The way out** is `POST /kyc/nin`, which needs the NIN's record to match the BVN's. For a user whose lookup fails (`nin_not_found`, `nin_mismatch`) or whose NIN is taken, nothing else lifts the freeze: no admin route clears or extends the grace. They can still reach support chat.
- **It can happen on any day from Wednesday.** `KYC_GRACE_DAYS` is 30 for every new account opened without a NIN, which has been possible since #104 merged on 9 Nov at 09:47 UTC.

### 3.2 What the app shows, and the chat bug

The banner is `NinBanner` (`lib/features/wallet/widgets/nin_banner.dart`), placed on Home and Wallet. It appears only when the NIN is the one step left for Tier 2, which should be the usual case. Its wording after the date says money cannot be sent; it does not say that withdrawing and receiving have stopped too.

**The bug.** `payment_events.dart:42` reads a socket reply as `error: map['error'] ?? map['message']`. The server's `ackError` always sends both, with the code in `error` and the sentence in `message`. `chat_send_money_flow.dart`, `chat_details.dart` and `request_money_screen.dart` print that value, and the app's text lookup passes unknown strings through unchanged. So the user reads `kyc_required` or `insufficient_funds`. The line is the same on `main` and on both branches. Its test covers only a reply with no `error` field, which the server never sends. No payment screen compares the value, so preferring `message` is a safe change (`suggestions.md` §5.18).

### 3.3 Standing checks and document changes

- **No change, because nothing merged:** the PIN lock gaps (`suggestions.md` §4.19), no HTTP rate limiting, the ungated deploy workflows, the two APIs on schema 0.0.60 and 0.0.59, `activeNgn()` (so FX is not started), `call.ended` unhandled, and the account-deletion and Status points in §4.22.
- **Documents changed today:** `suggestions.md` (an update under §4.22, new §5.18, one line in §8) and `api-rfc.md` (a dated note in §5.30). The four specs and `admin-api-rfc.md` are unchanged.

---

## 4. Risks

- **Live now: people may be unable to reach their own money.** Withdrawal is refused along with everything else, deposits keep arriving, and account closure is blocked. This is the part most likely to produce complaints and the part a regulator would ask about. Its size is unknown from here; it could be zero if there are no real users yet, or if the data was changed by hand.
- **New: the refusal is unreadable in chat,** which is where the product expects money to be sent. The sender to a lapsed user sees `recipient_cannot_receive` and has done nothing wrong.
- **The next group lapses from 9 Dec, and then on any day after.** Whatever is decided has to cover new accounts as well as the 6 Nov group.
- **An account can be deleted with an unlocked phone** since the PIN came off `DELETE /users/me`, and the texted code can be guessed in parallel.
- **Moderation rules one person cannot satisfy:** only Super Admin holds `statuses`, and suspensions and appeals each need a second admin.
- **Twenty-seven days of mobile work is on two stacked branches with no pull request,** including the only way out of the PIN lock.
- **Backend changes that decide who may move money reach production on push, with no test gate** and no visible second reader.
- **Status is outside the PRD, the boards and the readiness rubric,** with no recorded decision.
- **A review queue with code behind it and nobody accepting;** 1002 is 32 days past its end with no successor.
- **The dashboard has no open item and no commit for 38 days,** while 17 moderation routes and the support inbox wait for screens.
- Carried, unchanged: the limit and approval checks can be raced; deletion leaves personal data outside the encrypted record; unreviewed Status cases keep readable evidence; `KYC_RESET_ENABLED` has no production guard; BVN and NIN lookups send a consent flag with no consent record; the rest of the 4 Dec list.

---

## 5. PRD gap

**No change.** Nothing merged. The four structural gaps still carry 32 of the rubric's 100 points: international KYC (6), cross-currency FX (12), consent management (4) and, in part, multi-currency wallets and virtual cards. The PRD's tiered KYC assumes a tier caps what an account may do, and that now happens. Whether an unverified account should also be unable to withdraw its own balance is a product and compliance decision. The PRD file in this workspace has not changed since 7 Aug, and this report does not take a side.

---

## 6. Team performance: detail

All flow figures come from the activity sidecars (the `actiontime` of each transition), never from `Last Modified`. The 7-day window is 30 Nov 15:06 → 7 Dec 15:06 UTC. Commit counts are non-merge commits on all remote branches in that window, with each person's git identities summed and bots excluded. The two identity mappings (`Phoenixdadhev` → Ayomikun, `Davidtariq96` → David) are inferred, not confirmed. **No submission was made by anyone, so there is no actor split to report.**

Median cycle times are unchanged: Ayomikun 1.48 d (n=22), David 0.99 d (n=36), Philip 0.89 d (n=3).

### 6.1 Ayomikun Araoye: backend + admin API

21 commits in the window, all on 1 to 3 Dec (14 `beevia-api`, 5 `beevia-admin-api`, 2 `beevia-db-schema`), and nothing pushed since. No board submission; the last was `I362` on 11 Nov. No WIP on any board, and 16 leaves in REVIEW/QA that nobody has accepted or returned. The grace-period outcome comes from two changes a month apart, a migration on 6 Nov and enforcement on 1 Dec, with no board item where someone could have been asked to join them up. That is a process gap more than a code one.

### 6.2 David Samuel: mobile

1 commit in the window, on `feat-status-delete-account` (3 Dec). Two WIP items, both with code on `main`: `I331` at 46.2 days and `I361` at 34.3 days, against a median of 0.99 days; they read as items left in the wrong column. Last own submission `I286`, 14 Oct, **54.0 days** ago. The NIN banner and screen did reach `main` in time, on 10 Nov. The chat error line is small and independent of the branches.

### 6.3 Philip Chidera: design

No submission, no WIP, nothing To do. Last board action 2 Nov, **35.0 days** ago. Design files are not in git, so whether work is continuing cannot be read from here. If the withdrawal rule changes, or stays and needs explaining, the screen wording is design work.

### 6.4 Promise Udo: admin dashboard

No commits in the window; the last, `64304ef` on 30 Oct, is 38.0 days old. No open item on any board. The admin items on 1002 (`I348`, `I349`, `I351`) are unassigned. A quiet remote is not evidence that nothing is being done; the question is what the current work is and where it is tracked.

### 6.5 Weekly submission trend (leaves, transitions into REVIEW/QA)

| ISO week | 0901 | 0902 | 1002 | by the leaf's owner | by another team member | by board administration |
|---|---:|---:|---:|---:|---:|---:|
| 2026-W44 (26 Oct → 1 Nov) | — | — | **10** | 5 | 5 | 0 |
| 2026-W45 (2 → 8 Nov) | — | — | **16** | 8 | 6 | 2 |
| 2026-W46 (9 → 15 Nov) | — | — | **1** | 1 | 0 | 0 |
| 2026-W47 (16 → 22 Nov) | — | — | **0** | 0 | 0 | 0 |
| 2026-W48 (23 → 29 Nov) | — | — | **0** | 0 | 0 | 0 |
| 2026-W49 (30 Nov → 6 Dec) | — | — | **0** | 0 | 0 | 0 |
| 2026-W50 (7 Dec, to 15:06 UTC) | — | — | **0** | 0 | 0 | 0 |

**Three complete weeks with no transition into review,** and the third was the busiest backend week since October. Leaving aside the three bulk sweeps (3 Sep, 30 Sep, 21 Oct), nobody but its submitter has accepted an item from review since `BVA-I268` on 16 Sep. **The bottleneck is the board and review process, not the developers.**

### 6.6 What this does not measure

- **No estimation points on any board,** so item counts say nothing about workload.
- **Unpushed and untracked work.** Everything since 12 Nov is absent from every board.
- **A weekend.** Three days with no commit, mostly Saturday and Sunday, is not a signal.
- **Anything done outside git and Zoho,** including database changes, messages to users and decisions made in conversation.
- **Correctness.** No build, test or app run took place.

---

## 7. Previous recommendations: where they stand

Written on Friday 4 Dec, so most had one working half-day and a weekend.

| Recommendation from 4 Dec | Status on 7 Dec |
|---|---|
| **1. Before 6 Dec, decide what the end of the NIN grace does** | ❌ **No decision is recorded, and the date has passed.** The code's default applied |
| **2. Open PRs for the two mobile branches** | ❌ No. No new pull ref |
| **3. Bring both sides of account deletion level** | ❌ No commit on either side |
| **4. Decide on the record whether Status is in the MVP** | ❌ No record here |
| **5. Name two Status reviewers and give the second a role** | ❌ No role change in the seed. Whether people were named is not visible |
| **6. Review the 24 REVIEW/QA leaves; close 1002 deliberately** | ❌ No board action |
| **7. Put the untracked work on the board** | ❌ No |
| **8. Second reader on money and deletion changes; restore the test gate** | ❌ No workflow change. Nothing merged to test the habit |
| **9. Take the Status product decisions** | ❌ Not recorded |
| **10. Push local work to a branch** | Not visible. Nothing pushed over the weekend |
| **11. Give the dashboard current work on a board** | ❌ No |
| **12. Make the limit checks hold under concurrency; set the monthly limit** | ❌ No code. A hand-set monthly limit would not be visible |
| **13. Make the PIN check reserve its attempt** | ❌ No |
| **14. Add HTTP rate limiting** | ❌ No |
| **15. Handle what the server now says in the app** | ❌ No. Today adds the chat error line to it |
| **16. Give the Dependabot queue an owner** | ❌ Eight still open |
| **17. Two-device chat; one deletion end to end** | Not visible |
| **18. Confirm migrations 0055–0058 and the seed in production** | Not visible |
| **19. Check storage logs for the photo hole; backfill** | Not visible |
| **20. Startup check for `KYC_RESET_ENABLED` and `OTP_ECHO`** | ❌ No |
| **21. Seed a support role and name who is on duty** | ❌ No role seeded |
| **22. Put the NIN step and support screens on the board** | ❌ No |
| **23. Decide the seeded card default and what a card limit is** | ❌ No record |
| **24. Confirm `ANCHOR_POOL_ACCOUNT_ID`; one real funding and reveal** | Not visible |
| **25. Record the consent behind each BVN and NIN lookup** | ❌ No |
| **26. Take-over fallback metric; merchant disputes; the seams** | ❌ No |
| **27. One real chat and dispute through the assistant** | Not visible |
| **28. Bring the dashboard onto the real contract** | ❌ No commit in 38.0 days |
| **29. Reopen `I380`/`I384`; narrow `I381`** | ❌ All three still Done |
| **30. Assign `I359` and `I390`** | ❌ Both unassigned |
| **31. Retire `GET /cards/{id}/transactions`** | ❌ No |
| **32. Generate `openapi.yaml` from the running app** | ❌ No |
| **33. Carried items** | ❌ None moved |

**None of the 33 was met.** The one with a deadline was first asked for on 6 Nov.

---

## 8. What I would do this week

Points 1 to 3 are new or rewritten because the date has passed. The rest are carried and renumbered, in short form; the reasons are in the 4 Dec edition and `suggestions.md` §4.22.

1. **Today: find out who is affected.** Count users with a verified BVN, no `nin_verified_at` and `kyc_grace_until` in the past, and total their wallet balances. Count how many will reach that state in each of the next two weeks. If the numbers are zero or all test accounts, say so in writing and the rest of point 2 loses its urgency.
2. **Today: choose, and write the choice down.** Either extend `kyc_grace_until` (a data change, and it also needs the 30-day clock for new accounts considered); or keep bank withdrawal open at Tier 0, so nobody's own money is held (a small change in `payout.service.ts`'s check); or keep the freeze and tell the affected people directly, including that deposits still arrive. Check with whoever owns compliance which of these the tier rules allow.
3. **This week: make chat show the server's sentence** (one line in `payment_events.dart`, plus a test with both fields), on `main` and not on top of the branches. While there, widen the paused banner to say that withdrawing and receiving have stopped.
4. **Give a user whose NIN lookup fails somewhere to go:** a support path, and an admin way to review and extend.
5. **Open pull requests for the two mobile branches as they stand,** and say which build testers have.
6. **Before the delete-account screens merge:** PIN back on `DELETE /users/me`, the code counted before it is compared, the code kept out of `OTP_ECHO`, the client's reason values and blocker shape matched to the server, and a privacy read of what is kept.
7. Decide on the record whether Status is in the MVP.
8. Name two Status reviewers; seed a Compliance role; add a way to withdraw a suspension request.
9. Review the 24 REVIEW/QA leaves with merged code; return `I348` and `I372`; close 1002 and open a successor; set `ZOHO_SPRINT_FILTER`.
10. Put the untracked work on the board with owners.
11. A second reader before merge on money and deletion changes; `needs: test` back on `beevia-api`'s `sync`.
12. Take the Status product decisions (three reports, deleted statuses, the stored key, the reporter's wording).
13. Push local work to a branch as a habit.
14. Give the dashboard current work on a board, with Promise as owner.
15. Make the limit checks hold under concurrency; set the monthly limit.
16. Make the PIN check reserve its attempt; lengthen repeated locks.
17. Add HTTP rate limiting on PIN, OTP, deletion-code and lookup routes.
18. Handle the account statuses, limit codes, NIN codes, `call.ended` and Status notices in the app.
19. Give the Dependabot queue an owner.
20. Run a two-device chat and one deletion end to end.
21. Confirm migrations 0055–0058 and the seed in production.
22. Check storage logs for the photo hole; backfill uploader metadata.
23. Startup check that `KYC_RESET_ENABLED` and `OTP_ECHO` are off in production.
24. Seed a support role with `disputes` and `help_center`; name who is on duty.
25. Put the NIN step and support screens on the board.
26. Decide the seeded card default and what a card limit is.
27. Confirm `ANCHOR_POOL_ACCOUNT_ID`; one real funding and reveal.
28. Record the consent behind each BVN and NIN lookup.
29. Take-over fallback metric; merchant payment disputes; the seams.
30. One real chat and dispute through the assistant, and decide it on the record.
31. Bring the dashboard onto the real contract; default its mock off in production.
32. Reopen `I380` and `I384`; narrow `I381`.
33. Assign `I359` and `I390`.
34. Retire `GET /cards/{id}/transactions`.
35. Generate `openapi.yaml` from the running app and diff it in CI.
36. Carried: the biometric option in Chat Send, agent-reply push, `I392`, blocking on payments, the statement password, 0902's 15 leaves, the iOS ring test, the `messages.ref_id` index, Firebase key restriction, pre-12 Oct PII in logs, `22P02` to `400`, Flutter CI as a required check, production SSH, the §7 tables in `api-rfc.md`.

---

## Admin dashboard board

**Read today, and unchanged.** `0901-admin` has 12 of 12 items Done (8 leaves + 4 parents).

| Status | 4 Dec | 7 Dec |
|---|---:|---:|
| Leaves In progress | 0 | **0** |
| Leaves Done | 8 | **8** |
| Parents Done | 4 of 4 | **4 of 4** |
| Board actions since the previous export | 0 | **0** |
| Days since any activity | 16.0 | **19.0** |

The sprint ended 22 Sep and the project lists no other, so **the admin dashboard has no open sprint and no open item on its own board.** Its tracked work sits on the consumer board's 1002 (`I348` in REVIEW/QA, `I349` and `I351` To do, all unassigned). These figures are never added to the main board's.

---

## Appendix: method and readiness rubric

### MVP readiness: ≈69% (estimate; 68.52, unchanged)

**Target 2026-09-01 (provisional). The target date passed 97 days ago.** Weights are frozen and there is no methodology change. Scores measure build on `main`, not acceptance and not correctness. Nothing merged, so no score moves. The chat error bug is a defect in a flow already scored, and correctness is outside this rubric.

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
| 11 | Admin oversight | 6 | 0.97 | 0 | Unchanged |
| | **Weighted total** | **100** | **68.52** | **0** | **≈69%** |

### What this report cannot tell you

- **How many accounts have lapsed, what they hold, and whether there are real users among them at all.**
- **Whether anyone extended the dates in the database, messaged users or decided the outcome in conversation.** None of that would show in git or Zoho.
- **When production actually ran migration 0051,** and so the exact date.
- **Which build users are running,** and therefore whether they see the banner.
- **How the app behaves when run.** The banner and the error text are read from the code on both sides.
- **Whether the 1 to 3 Dec merges are deployed.** The workflows deploy and migrate on push; their results are not visible.
- **Whether anyone has unpushed work.**
- **What the tier rules require for a balance held by an unverified account.** That is a question for whoever owns compliance.
- **Velocity for any sprint.** Nothing is estimated.

### Method

**Pipeline.** The `beevia-refresh` steps ran in this order:

1. A sprint-name check on both projects, then three exports as separate background runs, all exit 0: the main board (step 1a, 64 items, sprint 08-01, `--modified --activity`); the admin board (step 1b, with `--sprint 0901-admin`, 12 items); and a read-only scratch export of 1002 (63 items). Each sidecar was byte-compared with its 4 Dec counterpart.
2. Fast-forward sync (step 2), exit 1. `beevia-admin` and `beevia-mobile` were already current on `main`, with no branch switch. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were refused as `diverged`, unchanged since 8 Sep. Nothing was fast-forwarded.
3. Audit (step 3): with the default `python3` (exit 2, no PyYAML); in-repo through `uv` (exit 1, phantom lines only); against a fresh `origin/main` shadow (exit 0).
4. Spec reconciliation (step 4): nothing to reconcile. The four specs were parse-checked.
5. Board analysis on today's 1002 export with the 4 Dec copies of 0901 and 0902: actions since 4 Dec (none), cycle medians, WIP ages, last own submissions, weekly trend. W41 and W42 are not shown because 0902's history can no longer be fully rebuilt.
6. Reading the grace-period path: the migration and release tag, `kyc-tier.ts`, `money-policy.service.ts`, `transaction-limits.service.ts`, the payment, payout, card-funding and deletion services, the socket acknowledgement, and on the app side the banner, the withdrawal and socket error paths, and their test.
7. This report and its web edition.
8. A recheck at 15:08 UTC: the 1002 audit trail re-exported unchanged, and every remote branch head in all five repos matched what had been read.

No subagents were used.

**A note on who appears here.** Only people whose work is tracked have rows. Board administration is done by a non-contributor and is not named.

**Nothing was executed from any sub-repo.** No build, test or package step ran, and no sub-repo file was edited. Beyond the sync's own `fetch`, git use was `ls-remote`, `archive` and read-only `log`/`diff`/`show`/`grep`. Nothing was committed, pushed or deployed.

**Files changed this cycle:** this report, `web-report/2026-12-07.html`, `web-report/index.html`, `suggestions.md`, `api-rfc.md`, and four new export files (`sprint-board-exports/beevia-sprint-board-2026-12-07.csv`, `beevia-activity-2026-12-07.json`, and the two `admin/` counterparts).

**Degraded inputs.**

- **Three repositories remain unsynced** (`diverged`). Every backend claim is made against `origin/main` through the shadow.
- **`ZOHO_SPRINT_FILTER` is still `08-01`,** so the in-repo main export is a frozen closed sprint and all 1002 figures come from a scratch copy outside the repository.
- **Step 1b needs `--sprint 0901-admin`,** which the skill's command omits.
- **The default `python3` has no PyYAML,** so `audit.py` exits 2 as documented; it ran through `uv run --no-project --with pyyaml`.
- **The export's "Epic … FIELD_MAP gap" warning appeared.** It is a known sampling artefact.
- **GitHub reviews, settings, CI results, build uploads, deploy state and the production database cannot be seen from here.**
- **The item-to-code mapping for the 24 REVIEW/QA leaves is carried** (backend from 11 Nov, mobile from 10 Nov).
