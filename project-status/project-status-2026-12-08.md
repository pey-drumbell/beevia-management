# Beevia — Project Status

**As of 2026-12-08** · Sprint **1002** (21 Oct → 5 Nov, **ended thirty-three days ago, day 49**): **63 items, 44 leaves: 1 To do · 2 In progress · 33 REVIEW/QA · 0 BLOCKED · 8 Done** · Sprint **0901-admin** (3 Sep → 22 Sep): closed, 12 of 12 items Done · Sprint **0902** (30 Sep → 15 Oct): swept 21 Oct, static · Sprint **0901** (3 Sep → 22 Sep): closed 30 Sep, static · Sprint **08-01** (11 Aug → 28 Aug): closed 3 Sep
Sources: **All three board exports completed today (15:01 UTC), and every audit trail is byte-identical to the 7 Dec one.** `sprint-board-exports/beevia-sprint-board-2026-12-08.csv` + `beevia-activity-2026-12-08.json` (64 items, sprint 08-01, frozen); `sprint-board-exports/admin/beevia-admin-sprint-board-2026-12-08.csv` + its activity sidecar (12 items, sprint 0901-admin); the read-only scratch export of sprint **1002 (63 items)** in `/tmp/beevia-scratch/1002/`. All five repos were read at `origin/main`, with their remote branches and `refs/pull/*`. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were read through a `git archive` shadow, because their working trees are still `diverged`.

Scope: five boards, kept separate and never summed. **Code and board window: 7 Dec 15:06 UTC → 8 Dec 15:05 UTC, one day.**

---

## Quick overview

> **From tomorrow, Wednesday 9 Dec, the NIN freeze starts to reach newer bank accounts as well, and there is still no recorded decision about it. Nothing outside the app warns a person that their date is coming. Afterwards, neither the admin console nor the support assistant that answers first looks at the NIN, so a frozen account can even read as "verified" to staff. No code and no board moved. Nothing has been pushed to any repository since Thursday evening, which now covers Friday, Monday and today up to this reading. The API surface is 188 / 93 with no drift, and the MVP estimate is unchanged at 68.52 (≈69%).**

| Metric | 7 Dec | 8 Dec | Δ |
|---|---:|---:|---|
| Next accounts to reach their own 30 days | from 9 Dec | **from tomorrow, about 09:47 UTC at the earliest** | accounts opened without a NIN since `beevia-api` #104 |
| Recorded decision on what a lapsed account may do | none | **none** | |
| Reminder sent outside the app before the date | not checked | **none in the code** | new check (§3.1) |
| Admin API shows NIN status or the grace date | only "cannot extend" was reported | **shows neither** | new check (§3.2) |
| Support assistant reads NIN status or the grace date | not checked | **reads neither** | new check (§3.2) |
| Chat shows the error code on a refused payment | yes | **yes** | `payment_events.dart:42` unchanged |
| Person-authored commits on any branch in the window | 0 | **0** | last: `144a79d`, 3 Dec 21:15 UTC |
| Pull requests merged in the window | 0 | **0** | highest PR numbers unchanged: api #124, admin-api #35, db-schema #41, mobile #70 |
| Board actions on 1002 since the previous export | 0 | **0** | last action 11 Nov 06:53 UTC, **27.3 days** ago |
| Board actions on 0901-admin since the previous export | 0 | **0** | last action 18 Nov 15:03 UTC, 20.0 days ago |
| Sprint 1002 items (leaves + parents) | 63 (44+19) | **63 (44+19)** | none added, none removed |
| Sprint 1002 leaves To do / In progress / REVIEW/QA / BLOCKED / Done | 1 / 2 / 33 / 0 / 8 | **1 / 2 / 33 / 0 / 8** | no change since 11 Nov |
| Transitions into REVIEW/QA, last 7 days (leaves) | 0 | **0** | |
| Items that left REVIEW/QA on 1002, ever | 0 | **0** | |
| 1002 REVIEW/QA leaves with matching **merged** code | 24 of 33 | **24 of 33** | carried; nothing merged |
| API surface (consumer / admin) | 188 / 93 | **188 / 93** | audit exit 0; no spec change |
| Proposed operations (consumer / admin) | 32 / 18 | **32 / 18** | |
| Mobile branch furthest ahead of `main` | 5 commits | **5 commits** | still no PR for either branch |
| Dependabot branches open on `beevia-mobile` | 8 | **8** | |
| Backend repos that deploy or migrate production on push with no test gate | 3 of 3 | **3 of 3** | |
| `beevia-admin` days since a commit | 38.0 | **39.0** | |
| `beevia-mobile` days since `main` moved / since a person's commit on any branch | 27.0 / 3.7 | **28.0 / 4.7** | |
| `beevia-api` / `beevia-admin-api` / `beevia-db-schema` days since a person's commit | 3.8 / 4.7 / 3.9 | **4.8 / 5.7 / 4.9** | |
| Estimation points set (1002) | 0/63 | **0/63** | |
| MVP readiness (estimate) | ≈69% (68.52) | **≈69%** (68.52) | 0 |

**Nothing in the 7 Dec edition needed correcting** on what was rechecked today. It said the admin API could not extend a grace period. It cannot show one either, which that edition did not say.

**Team, at a glance:**

| Person | Owns | Board leaves | Submissions (7d) | Median cycle | Open WIP | Commits (7d) | Flag |
|---|---|---|---:|---|---|---:|---|
| Ayomikun Araoye | backend + admin API | **1002: 18** (16 REVIEW/QA, 2 Done) · `I392` shared · 0901-admin: 4, all Done | **0** (last own: `I362`, 11 Nov) | 1.48 d (n=22) | none | **21**, all 1 to 3 Dec, under `Phoenixdadhev` | Nothing pushed since Thursday. The grace-period question is a backend one |
| David Samuel | mobile | **1002: 16** (1 To do, 2 In progress, 11 REVIEW/QA, 2 Done) · `I392` shared | **0** | 0.99 d (n=36) | 2: `I331` (**47.2 d**), `I361` (35.3 d). Both have code on `main` | **1**, 3 Dec, under `Davidtariq96` | Two stacked branches with no PR. Chat error text is a one-line fix |
| Philip Chidera | design | **1002: 7** (4 REVIEW/QA, 3 Done) · `I392` shared (Done) | 0 | 0.89 d (n=3) | none | n/a | No board action in 36.0 days |
| Promise Udo | admin dashboard | 0901-admin: 4, all Done · **1002: 0** | 0 | n/a | none | **0** (`beevia-admin`, last 30 Oct) | No commit in 39.0 days; no item open on any board |

**The three questions for standup:** (1) **How many accounts are frozen today or will be within two weeks, and what do they hold?** One read-only query answers it (§3.3). (2) **Is bank withdrawal meant to stay closed to them?** Whoever owns compliance needs to be in that answer. (3) **What is each person working on this week?** Nothing has been pushed or moved since Thursday, so neither git nor the boards can say. That is a question, not a finding about anyone.

**The three things worth knowing:**

1. **The freeze is a rolling one, and the second wave can start tomorrow.** Every bank account opened without a NIN gets its own 30 days, counted from the day the account opens. Signup stopped asking for the NIN on 9 Nov, so from 9 Dec accounts can lapse on any day. Whether any real account is in either group cannot be seen from here.

2. **Neither the person nor the staff are told.** No server job, push, email or text mentions the date. The only warning is a banner inside the app. On the other side, neither the admin API nor the support assistant reads the NIN or the grace date. A person asking why they cannot send gets an assistant that does not know the reason, and a colleague whose console does not show it.

3. **Nothing moved.** No commit in five repositories since 3 Dec, no board action in nearly three weeks, no successor to a sprint that ended 33 days ago, and none of yesterday's 36 recommendations shows as met (§7).

**If you read nothing else:** run the query in §3.3 today, and decide what happens to a frozen balance before tomorrow's accounts join it.

---

## 1. Board movement

### 1.1 All three boards read; none moved

| Board | Items | Last action | Since the 7 Dec export |
|---|---:|---|---|
| 1002 (live, scratch export) | 63 (44 leaves + 19 parents) | 11 Nov 06:53 UTC, 27.3 days ago | **0 actions.** Sidecar byte-identical; CSV identical apart from its export date |
| 0901-admin | 12 (8 leaves + 4 parents), all Done | 18 Nov 15:03 UTC, 20.0 days ago | **0 actions.** Same comparison, same result |
| 08-01 (the in-repo main export) | 64 (41 leaves + 23 parents), all Done | 3 Sep | **0 actions.** The audit's `SINCE` block reports no change, as it must for a closed sprint |
| 0902, 0901 | closed | 21 Oct, 30 Sep | not re-exported; the 4 Dec copies were used for cycle times |

Zoho's sprint list, checked before the exports, is `['1002', '0902', '0901', '08-01', '0702', '0701']` for Beevia and `['0901-admin']` for the admin project: **no successor to 1002 on either board.** `ZOHO_SPRINT_FILTER` still points at 08-01.

### 1.2 Thirty-three days past 1002's end

36 of its 44 leaves are not Done: 33 in REVIEW/QA, 2 In progress (`I331`, `I361`) and 1 To do (`I373`). **No item on 1002 mentions the NIN or the grace period.** Status, account deletion, tier enforcement, message edit, Forgot PIN and both mobile branches are still on no board.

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

**Audit clean.** Against a `git archive` shadow of `origin/main`: 188 routes in code and 188 in `openapi.yaml`, 93 and 93 in `openapi.admin.yaml`, proposed 32 / 18, exit 0. A parse of all four specs finds no null-valued key. **No spec file was changed.** The in-repo audit still reports phantom lines from the three `diverged` working trees (2 / 59 / 59); they were not acted on.

| Repo | `origin/main` | Since 7 Dec |
|---|---|---|
| `beevia-api` | `8f8d364` | unchanged |
| `beevia-admin-api` | `d49641d` | unchanged |
| `beevia-db-schema` | `ddc2fdf` (v0.0.60) | unchanged |
| `beevia-admin` | `64304ef` (30 Oct) | unchanged |
| `beevia-mobile` | `e40116d` (10 Nov) | unchanged; `feat-status-delete-account` still `144a79d` |

With no new code, the time went into what the system does around tomorrow's date. Everything below was read from the code; nothing was run and no database was looked at.

### 3.1 Before the date: who is told

- **The clock starts when the NGN account opens**, not at signup (`wallet-provisioning.service.ts` → `startNinGrace`). A date already set is never moved by the server.
- **The server sends no reminder.** The scheduled jobs in `beevia-api` handle payouts, top-ups, card transfers, escrow expiry, status expiry, call ringing and deletion records. None looks at `kyc_grace_until`.
- **The app is the only warning.** A banner on Home and Wallet gives the date ("Add your NIN by {date} to keep your limits."). The NIN screen is also reachable from the upgrade screen and account information. All of it needs a build from 10 Nov or later, and needs the person to open the app.
- **The length is fixed in code** (`KYC_GRACE_DAYS = 30`). Giving more time to existing dates is a data change; giving new accounts longer needs a release.

### 3.2 After the date: what staff can see

- **`beevia-admin-api` has no reference to `nin_verified_at` or `kyc_grace_until`.**
- Its verification view has five checks: phone, email, BVN, liveness and address. **There is no NIN check.** An account whose five checks pass reads "verified" with an active wallet, even while every money action is refused.
- So the dashboard cannot answer "who is frozen?" or "why can't this person send?", and no route can extend or lift a freeze for someone whose NIN lookup fails.
- **The support assistant has the same blind spot.** Support chats are answered first by an assistant in `beevia-api`. Its account lookup returns `kyc_level` and the BVN, ID, phone and email flags (`support-agent.tools.ts`), not the NIN or the grace date, and its instructions name "BVN, ID, phone or email" as the steps that can be outstanding. Whether it is switched on in production is not visible, and nothing was asked of it.

### 3.3 The query for question 1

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

### 3.4 What a lapsed account can do (carried from 7 Dec)

| Action | Result |
|---|---|
| Send, transfer, pay a request, fund a card, withdraw to a bank | refused, `403 kyc_required` |
| Accept a send, request money, start a top-up | refused, `400 max_balance_exceeded` |
| Be sent or paid money by someone else | refused to the sender, `400 recipient_cannot_receive` |
| Receive a bank transfer to their account number | **credited**, with an internal alert |
| Move money from a card back to the wallet | allowed |
| Delete the account | blocked while a balance remains |

In chat, send, request and accept show the error code (`kyc_required`) where the server also sent a sentence (`suggestions.md` §5.18). The line is unchanged.

### 3.5 Documents changed today

`suggestions.md` (an update under §4.22 and one line in §8) and `admin-api-rfc.md` (a dated gap note in §3.5). The four specs and `api-rfc.md` are unchanged.

---

## 4. Risks

- **Money can be held with no way out for the person and no view of it for staff.** Withdrawal is refused with everything else, deposits keep arriving, and account closure is blocked. The size is unknown from here; it could be zero if there are no real users yet, or if the data was changed by hand.
- **It repeats on a rolling basis from tomorrow,** so a one-off data fix does not end it.
- **People may learn of it only by being refused,** if they do not open the app before the date. In chat the refusal is a code.
- **An account can be deleted with an unlocked phone** since the PIN came off `DELETE /users/me`, and the texted code can be guessed in parallel.
- **Moderation rules one person cannot satisfy:** only Super Admin holds `statuses`, and suspensions and appeals each need a second admin.
- **Twenty-eight days of mobile work is on two stacked branches with no pull request,** including the only way out of the PIN lock.
- **Backend changes that decide who may move money reach production on push, with no test gate** and no visible second reader.
- **Status is outside the PRD, the boards and the readiness rubric,** with no recorded decision.
- **A review queue with code behind it and nobody accepting;** 1002 is 33 days past its end with no successor.
- **The dashboard has no open item and no commit for 39 days,** while 17 moderation routes and the support inbox wait for screens.
- Carried, unchanged: the limit and approval checks can be raced; deletion leaves personal data outside the encrypted record; unreviewed Status cases keep readable evidence; `KYC_RESET_ENABLED` has no production guard; BVN and NIN lookups send a consent flag with no consent record.

---

## 5. PRD gap

**No change.** Nothing merged. The structural gaps are the same: international KYC (6 points of the rubric), cross-currency FX (12), consent management (4) and, in part, multi-currency wallets and virtual cards. Whether an unverified account should be unable to withdraw its own balance is a product and compliance decision that the PRD file in this workspace does not settle, and this report does not take a side.

---

## 6. Team performance: detail

All flow figures come from the activity sidecars (the `actiontime` of each transition), never from `Last Modified`. The 7-day window is 1 Dec 15:05 → 8 Dec 15:05 UTC. Commit counts are non-merge commits on all remote branches in that window, with each person's git identities summed and bots excluded. The two identity mappings (`Phoenixdadhev` → Ayomikun, `Davidtariq96` → David) are inferred, not confirmed. **No submission was made by anyone, so there is no actor split to report.**

Median cycle times are unchanged: Ayomikun 1.48 d (n=22), David 0.99 d (n=36), Philip 0.89 d (n=3).

### 6.1 Ayomikun Araoye: backend + admin API

21 commits in the window (14 `beevia-api`, 5 `beevia-admin-api`, 2 `beevia-db-schema`), all on 1 to 3 Dec, so this figure will fall sharply over the next two days without that meaning anything new. Last board submission `I362` on 11 Nov. No WIP on any board, and 16 leaves in REVIEW/QA that nobody has accepted or returned. The grace-period gaps in §3 come from work that has no board item, which is a process gap.

### 6.2 David Samuel: mobile

1 commit in the window, on `feat-status-delete-account` (3 Dec). Two WIP items, both with code on `main`: `I331` at 47.2 days and `I361` at 35.3 days, against a median of 0.99 days; they read as items left in the wrong column. Last own submission `I286`, 14 Oct, **55.0 days** ago. The chat error line is small and independent of the branches.

### 6.3 Philip Chidera: design

No submission, no WIP, nothing To do. Last board action 2 Nov, **36.0 days** ago. Design files are not in git, so whether work is continuing cannot be read from here. A frozen-account state, and a reminder before it, are likely to need wording and a screen.

### 6.4 Promise Udo: admin dashboard

No commits in the window; the last, `64304ef` on 30 Oct, is 39.0 days old. No open item on any board. The admin items on 1002 (`I348`, `I349`, `I351`) are unassigned. A quiet remote is not evidence that nothing is being done; the question is what the current work is and where it is tracked. Showing NIN status (§3.2) needs an API change first.

### 6.5 Weekly submission trend (leaves, transitions into REVIEW/QA)

| ISO week | 0901 | 0902 | 1002 | by the leaf's owner | by another team member | by board administration |
|---|---:|---:|---:|---:|---:|---:|
| 2026-W44 (26 Oct → 1 Nov) | — | — | **10** | 5 | 5 | 0 |
| 2026-W45 (2 → 8 Nov) | — | — | **16** | 8 | 6 | 2 |
| 2026-W46 (9 → 15 Nov) | — | — | **1** | 1 | 0 | 0 |
| 2026-W47 (16 → 22 Nov) | — | — | **0** | 0 | 0 | 0 |
| 2026-W48 (23 → 29 Nov) | — | — | **0** | 0 | 0 | 0 |
| 2026-W49 (30 Nov → 6 Dec) | — | — | **0** | 0 | 0 | 0 |
| 2026-W50 (7 → 8 Dec, to 15:05 UTC) | — | — | **0** | 0 | 0 | 0 |

Leaving aside the three bulk sweeps (3 Sep, 30 Sep, 21 Oct), nobody but its submitter has accepted an item from review since `BVA-I268` on 16 Sep. **The bottleneck in acceptance is the review process, not the developers.**

### 6.6 What this does not measure

- **No estimation points on any board,** so item counts say nothing about workload.
- **Unpushed and untracked work.** Everything since 12 Nov is absent from every board, and a developer can work for days before pushing.
- **Anything done outside git and Zoho,** including database changes, messages to users and decisions made in conversation.
- **Correctness.** No build, test or app run took place.

---

## 7. Previous recommendations: where they stand

Written yesterday, so one day has passed.

| Recommendation from 7 Dec | Status on 8 Dec |
|---|---|
| **1. Find out who is affected** | Not visible. No record in git or Zoho |
| **2. Choose what happens at Tier 0, and write it down** | ❌ No record |
| **3. Make chat show the server's sentence; widen the banner** | ❌ Both unchanged |
| **4. Give a failed NIN lookup somewhere to go** | ❌ No code |
| **5. Open PRs for the two mobile branches** | ❌ No new pull ref |
| **6. Fix account deletion before its screens merge** | ❌ No commit |
| **7. Decide whether Status is in the MVP** | ❌ No record here |
| **8. Name two Status reviewers; seed a Compliance role** | ❌ No seed change. Naming is not visible |
| **9. Review the 24 leaves; close 1002** | ❌ No board action |
| **10. Put the untracked work on the board** | ❌ No |
| **11. Second reader; restore the test gate** | ❌ No workflow change |
| **12. Take the Status product decisions** | ❌ Not recorded |
| **13. Push local work to a branch** | Not visible. Nothing pushed |
| **14. Give the dashboard current work** | ❌ No |
| **15. Make limit checks hold under concurrency** | ❌ No code. A hand-set monthly limit would not be visible |
| **16. Make the PIN check reserve its attempt** | ❌ No |
| **17. Add HTTP rate limiting** | ❌ No |
| **18. Handle the new server codes in the app** | ❌ No |
| **19. Give the Dependabot queue an owner** | ❌ Eight branches still open |
| **20. Two-device chat; one deletion end to end** | Not visible |
| **21. Confirm migrations 0055–0058 and the seed** | Not visible |
| **22. Check storage logs; backfill uploader metadata** | Not visible |
| **23. Startup check for the two test flags** | ❌ No |
| **24. Seed a support role; name who is on duty** | ❌ No role seeded |
| **25. Put the NIN step and support screens on the board** | ❌ No |
| **26. Decide the card default and what a card limit is** | ❌ No record |
| **27. Confirm `ANCHOR_POOL_ACCOUNT_ID`** | Not visible |
| **28. Record consent for each BVN and NIN lookup** | ❌ No |
| **29. Fallback metric, merchant disputes, the seams** | ❌ No |
| **30. One real chat and dispute through the assistant** | Not visible |
| **31. Bring the dashboard onto the real contract** | ❌ No commit in 39.0 days |
| **32. Reopen `I380`/`I384`; narrow `I381`** | ❌ All three still Done |
| **33. Assign `I359` and `I390`** | ❌ Both unassigned |
| **34. Retire `GET /cards/{id}/transactions`** | ❌ No |
| **35. Generate `openapi.yaml` from the running app** | ❌ No |
| **36. Carried items** | ❌ None moved |

**None of the 36 shows as met.** Several can only be done outside git and Zoho, where this report cannot see them.

---

## 8. What I would do this week

Points 1 to 5 are about the NIN freeze. The rest are carried and renumbered in short form; the reasons are in the 4 and 7 Dec editions and `suggestions.md` §4.22.

1. **Today: run the query in §3.3** and write down the result. If it is zero or all test accounts, say so, and points 2 to 5 lose their urgency.
2. **Today: choose and record the rule.** Extend the dates (a data change now, plus a release if new accounts should get longer); or keep bank withdrawal open at Tier 0 (a small change to `payout.service.ts`'s check); or keep the freeze. Confirm with whoever owns compliance which of these the tier rules allow.
3. **Tell people before their date, not only inside the app.** For the next two weeks that can be a manual message to the list from point 1; a scheduled reminder can follow.
4. **Make chat show the server's sentence** (one line in `payment_events.dart`, plus a test with both fields), on `main`. Widen the paused banner to say withdrawing and receiving have stopped.
5. **Let support see and act:** NIN status and grace date in the admin verification view and in the support assistant's account lookup (with the NIN added to its instructions), and a reviewed, logged way to extend for someone whose lookup fails.
6. **Open pull requests for the two mobile branches as they stand,** and say which build testers have.
7. Before the delete-account screens merge: PIN back on `DELETE /users/me`, the code counted before it is compared, the code kept out of `OTP_ECHO`, the client's reason values and blocker shape matched to the server, and a privacy read of what is kept.
8. Decide on the record whether Status is in the MVP.
9. Name two Status reviewers; seed a Compliance role; add a way to withdraw a suspension request.
10. Review the 24 REVIEW/QA leaves with merged code; return `I348` and `I372`; close 1002 and open a successor; set `ZOHO_SPRINT_FILTER`.
11. Put the untracked work on the board with owners.
12. A second reader before merge on money and deletion changes; `needs: test` back on `beevia-api`'s `sync`.
13. Take the Status product decisions (three reports, deleted statuses, the stored key, the reporter's wording).
14. Push local work to a branch as a habit.
15. Give the dashboard current work on a board, with Promise as owner.
16. Make the limit checks hold under concurrency; set the monthly limit.
17. Make the PIN check reserve its attempt; lengthen repeated locks.
18. Add HTTP rate limiting on PIN, OTP, deletion-code and lookup routes.
19. Handle the account statuses, limit codes, NIN codes, `call.ended` and Status notices in the app.
20. Give the Dependabot queue an owner.
21. Run a two-device chat and one deletion end to end.
22. Confirm migrations 0055–0058 and the seed in production.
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

| Status | 7 Dec | 8 Dec |
|---|---:|---:|
| Leaves In progress | 0 | **0** |
| Leaves Done | 8 | **8** |
| Parents Done | 4 of 4 | **4 of 4** |
| Board actions since the previous export | 0 | **0** |
| Days since any activity | 19.0 | **20.0** |

The sprint ended 22 Sep and the project lists no other, so **the admin dashboard has no open sprint and no open item on its own board.** Its tracked work sits on the consumer board's 1002 (`I348` in REVIEW/QA, `I349` and `I351` To do, all unassigned). These figures are never added to the main board's.

---

## Appendix: method and readiness rubric

### MVP readiness: ≈69% (estimate; 68.52, unchanged)

**Target 2026-09-01 (provisional). The target date passed 98 days ago.** Weights are frozen and there is no methodology change. Scores measure build on `main`, not acceptance and not correctness. Nothing merged, so no score moves.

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
| 11 | Admin oversight | 6 | 0.97 | 0 | Unchanged. The NIN gap (§3.2) is recorded, not rescored: no code changed |
| | **Weighted total** | **100** | **68.52** | **0** | **≈69%** |

### What this report cannot tell you

- **How many accounts are frozen or about to be, what they hold, and whether there are real users among them at all.**
- **Whether anyone changed dates in the database, messaged users or decided the outcome in conversation.**
- **Whether a tool outside these repositories sends reminders.**
- **When production ran migration 0051 and released #104,** and so the exact times.
- **Which build users are running,** and therefore whether they see the banner.
- **How the app or the dashboard behaves when run.** Everything in §3 is read from code.
- **Whether anyone has unpushed work.**
- **What the tier rules require for a balance held by an unverified account.**
- **Velocity for any sprint.** Nothing is estimated.

### Method

**Pipeline.** The `beevia-refresh` steps ran in this order:

1. A sprint-name check on both projects, then three exports as separate background runs, all exit 0: the main board (step 1a, 64 items, `--modified --activity`); the admin board (step 1b, with `--sprint 0901-admin`, 12 items); and a read-only scratch export of 1002 (63 items). Each sidecar was byte-compared with its 7 Dec counterpart.
2. Fast-forward sync (step 2), exit 1. `beevia-admin` and `beevia-mobile` were already current on `main`, with no branch switch. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were refused as `diverged`, unchanged since 8 Sep. A `git fetch` in all five brought no new commit.
3. Audit (step 3): with the default `python3` (exit 2, no PyYAML); in-repo through `uv` (exit 1, phantom lines only); against a fresh `origin/main` shadow (exit 0).
4. Spec reconciliation (step 4): nothing to reconcile. The four specs were parse-checked.
5. Board analysis on today's 1002 export with the 4 Dec copies of 0901 and 0902.
6. Reading around the grace date: the tier rules, wallet provisioning, the NIN service, the scheduled jobs, the support assistant's account lookup and instructions, the admin API's user and verification views, and the app's NIN banner and entry points.
7. This report and its web edition.
8. A recheck of the 1002 audit trail and every remote branch head before finishing.

No subagents were used.

**A note on who appears here.** Only people whose work is tracked have rows. Board administration is done by a non-contributor and is not named.

**Nothing was executed from any sub-repo.** No build, test or package step ran, and no sub-repo file was edited. Nothing was committed, pushed or deployed.

**Files changed this cycle:** this report, `web-report/2026-12-08.html`, `web-report/index.html`, `suggestions.md`, `admin-api-rfc.md`, and four new export files (`sprint-board-exports/beevia-sprint-board-2026-12-08.csv`, `beevia-activity-2026-12-08.json`, and the two `admin/` counterparts).

**Degraded inputs.**

- **Three repositories remain unsynced** (`diverged`). Every backend claim is made against `origin/main` through the shadow.
- **`ZOHO_SPRINT_FILTER` is still `08-01`,** so the in-repo main export is a frozen closed sprint and all 1002 figures come from a scratch copy outside the repository.
- **Step 1b needs `--sprint 0901-admin`,** which the skill's command omits.
- **The default `python3` has no PyYAML,** so `audit.py` exits 2 as documented; it ran through `uv run --no-project --with pyyaml`.
- **The export's "Epic … FIELD_MAP gap" warning appeared.** It is a known sampling artefact.
- **GitHub reviews, settings, CI results, build uploads, deploy state and the production database cannot be seen from here.**
- **The item-to-code mapping for the 24 REVIEW/QA leaves is carried** (backend from 11 Nov, mobile from 10 Nov).
