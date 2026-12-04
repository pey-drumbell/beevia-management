# Beevia — Project Status

**As of 2026-12-04** · Sprint **1002** (21 Oct → 5 Nov, **ended twenty-nine days ago, day 45**): **63 items, 44 leaves: 1 To do · 2 In progress · 33 REVIEW/QA · 0 BLOCKED · 8 Done** · Sprint **0901-admin** (3 Sep → 22 Sep): closed, 12 of 12 items Done · Sprint **0902** (30 Sep → 15 Oct): swept 21 Oct, static · Sprint **0901** (3 Sep → 22 Sep): closed 30 Sep, static · Sprint **08-01** (11 Aug → 28 Aug): closed 3 Sep
Sources: **All three board exports completed today (15:35 UTC) and were run again at 19:45 UTC; every audit trail from the second run is byte-identical to the first. This is the first edition since 24 Nov, so it covers ten days.** `sprint-board-exports/beevia-sprint-board-2026-12-04.csv` + `beevia-activity-2026-12-04.json` (64 items, sprint 08-01, frozen); `sprint-board-exports/admin/beevia-admin-sprint-board-2026-12-04.csv` + its activity sidecar (12 items, sprint 0901-admin); the read-only scratch export of sprint **1002 (63 items)** in `/tmp/beevia-scratch/1002/`. The two in-repo exports were compared with their 24 Nov counterparts; 1002 was compared through its audit trail. All five repos were read at `origin/main`, plus every remote branch and `refs/pull/*`. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were read through a `git archive` shadow, because their working trees are still `diverged`. Client progress was read from the code, not from commit messages.

Scope: five boards, kept separate and never summed. **Code and board window: 24 Nov 15:02 UTC → 4 Dec 15:52 UTC, 10.0 days. No edition was written between those dates.**

---

## Quick overview

> **After a week with no person's commit anywhere, the backend merged nine pull requests in three days (1 to 3 Dec), and the one with a deadline is this: the KYC tier limits are now enforced, and the 30-day grace that existing users were given to add a NIN ends about Sunday 6 Dec. From then, a user with a BVN and no NIN cannot send, pay, fund a card or withdraw their own balance, and nothing in this workspace records that anyone decided that. The same three days added instant cut-off for suspended accounts, card-funding settlement, Status notices, appeals and two-person moderation, and a three-step account deletion that no longer asks for the PIN. Mobile wrote the Status and delete-account screens last night, on a second unmerged branch stacked on the first; `main` has not moved since 10 Nov and is now 25,400 lines behind. No board was touched: sprint 1002 has had no action for 23.4 days and ended 29 days ago. One standing claim of this report was wrong and is corrected below: Super Admin can review Status reports, disputes and help content. The API surface is 188 / 93 and the specs were brought level. The MVP estimate moves from 68.36 to 68.52 (≈69%).**

| Metric | 24 Nov | 4 Dec | Δ |
|---|---:|---:|---|
| Days covered by this edition | 1.0 (code) | **10.0** | no edition between 24 Nov and today |
| Board actions on 1002 since the previous export | 0 | **0** | last action 11 Nov 06:53 UTC, **23.4 days** ago. No audit entry and no `Last Modified` date after 11 Nov |
| Board actions on 0901-admin since the previous export | 0 | **0** | sidecar byte-identical. Last action 18 Nov 15:03 UTC, 16.0 days ago |
| Sprint 1002 items (leaves + parents) | 63 (44+19) | **63 (44+19)** | none added, none removed |
| Sprint 1002 leaves To do / In progress / REVIEW/QA / BLOCKED / Done | 1 / 2 / 33 / 0 / 8 | **1 / 2 / 33 / 0 / 8** | no change since 11 Nov |
| Transitions into REVIEW/QA, last 7 days (leaves) | 0 | **0** | ISO weeks 47, 48 and 49 have none (§6.5) |
| Owners' last submission of their *own* leaf | 11 Nov 06:53 UTC | **11 Nov 06:53 UTC (Ayomikun, `I362`)** | David's last own submission is still 14 Oct, **51.0 days** ago |
| Items that left REVIEW/QA on 1002, ever | 0 | **0** | |
| 1002 REVIEW/QA leaves with matching **merged** code | 24 of 33 | **24 of 33** | mobile `main` did not move; no backend merge changes the mapping |
| Board items that name Status, appeals or account deletion | none | **none** | 0 of 63 on 1002, 0 of 12 on 0901-admin |
| Pull requests merged in the window | 0 | **9** | `beevia-api` #120–#124, `beevia-admin-api` #34–#35, `beevia-db-schema` #40–#41, all 1 to 3 Dec |
| Person-authored commits on any branch in the window | 1 | **22** | 21 backend (1 to 3 Dec), 1 mobile (3 Dec 21:15 UTC). None from 24 to 30 Nov |
| API surface (consumer / admin) | 183 / 85 | **188 / 93** | +5 consumer; +9 and −1 admin |
| Routes in code but not in the spec (consumer / admin) | 0 / 0 | **5 / 9 found, 0 / 0 after edits** | audit exit 0 on the final run; 21 consumer operations also changed in place (§3.5) |
| Proposed operations (consumer / admin) | 32 / 18 | **32 / 18** | none of the new routes was a proposed one |
| KYC tier limits enforced | no | **yes, since 1 Dec** | `beevia-api` #120. Grace for existing BVN-only users ends about **6 Dec, two days from now** |
| Roles that can review a Status report | reported as 0 | **1 (Super Admin)** | **correction 1**: the earlier 0 was wrong. No second role exists, and the new rules need two people |
| Status routes (consumer + admin) | 17 + 9 | **20 + 17** | notices and appeals; review, actions, approvals, appeals, audit log |
| Status routes called by an app on `main` / on a branch | 0 / 0 | **0 / 17 of 20** | new branch `feat-status-delete-account`; the three notice routes are not called |
| Mobile branch furthest ahead of `main` | 4 commits, +8,896 / −1,093 (111 files) | **5 commits, +25,363 / −1,150 (184 files)** | a second branch stacked on the first; still no PR for either |
| iOS project version on `main` / on the branches | 1.1.1 (10) / 1.1.6 (15) | **1.1.1 (10) / 1.1.6 (15)** | last night's commit did not raise it |
| Open Dependabot PRs on `beevia-mobile` | 8 | **8** | #64 and #65 gave way to #69 and #70 (25 Nov) |
| Limit on wrong PINs at `/auth/pin/verify` and `/auth/step-up` | 5, then a 30-minute lock | **unchanged** | the gaps in `suggestions.md` §4.19 remain; the new deletion code has the same gap |
| Backend repos that deploy or migrate production on push with no test gate | 3 of 3 | **3 of 3** | no workflow file changed; nine PRs went out this way |
| `beevia-admin` days since a commit | 25.0 | **35.0** | |
| `beevia-mobile` days since a person's commit on `main` / on any branch | 14.0 / 0.7 | **24.0 / 0.8** | |
| `beevia-api` / `beevia-admin-api` / `beevia-db-schema` days since a person's commit | 1.2 / 1.2 / 1.3 | **0.9 / 1.8 / 0.9** | |
| Admin board: open sprint / days since any activity | none / 6.0 | **none / 16.0** | |
| Estimation points set (1002) | 0/63 | **0/63** | |
| MVP readiness (estimate) | ≈68% (68.36) | **≈69%** (68.52) | **+0.16**: line 4, tier limits enforced. The rounded figure changes on a small move (appendix) |

**Two corrections to earlier editions.**

1. **Super Admin can review Status reports, disputes and help content. This report has said otherwise since 28 Oct.** Editions from 28 Oct (help content), 29 Oct (disputes) and 23 Nov (Status) said that no role holds the `help_center`, `disputes` or `statuses` permission, because no migration grants them and "no workflow runs the seed". The first half is true and the second is not. `beevia-db-schema`'s `sync.yml` runs `pnpm db:migrate` and then `pnpm db:seed` after every release, and has since 2 Aug; the seed grants every module to Super Admin each time it runs. The earlier reading looked at the migrations and at `beevia-api`'s release workflow and never opened the schema repo's second workflow. So the 23 and 24 Nov sentences "no role can review a report" and "nobody can open the case" were wrong, and so was the recommendation to "grant `statuses` to a role". What stands: no *other* role holds these modules, no Support or Compliance role is seeded, and whether the seed runs succeeded in production is not visible from here. The correction matters more today than it would have last week, because the new moderation rules need two different people (§3.2). `suggestions.md`, `api-rfc.md` and `admin-api-rfc.md` carry the correction.
2. **"Status has 26 routes" counted two APIs together.** The 23 and 24 Nov editions wrote "26 routes" and "0 of 26 called by an app". That was 17 consumer routes plus 9 admin routes. An app would only ever call the consumer ones. Today the figures are kept apart: 20 consumer and 17 admin.

**Team, at a glance:**

| Person | Owns | Board leaves | Submissions (7d) | Median cycle | Open WIP | Commits (7d) | Flag |
|---|---|---|---:|---|---|---:|---|
| Ayomikun Araoye | backend + admin API | **1002: 18** (16 REVIEW/QA, 2 Done) · `I392` shared · 0901-admin: 4, all Done | **0** (last own: `I362`, 11 Nov) | 1.48 d (n=22) | none on any board | **21**, all 1 to 3 Dec (14 `beevia-api`, 5 `beevia-admin-api`, 2 `beevia-db-schema`), under `Phoenixdadhev` | Nine PRs in three days and none is a board item. Several fix findings from a live test on `api.dev` |
| David Samuel | mobile | **1002: 16** (1 To do, 2 In progress, 11 REVIEW/QA, 2 Done) · `I392` shared | **0** | 0.99 d (n=36) | 2: `I331` (**43.2 d**), `I361` (31.3 d). Both have code on `main` | **1**, on `feat-status-delete-account` (3 Dec 21:15 UTC), under `Davidtariq96` | Two stacked branches, 25,400 lines ahead of `main`, no PR. Last own submission 51 days ago |
| Philip Chidera | design | **1002: 7** (4 REVIEW/QA, 3 Done) · `I392` shared (Done) | 0 | 0.89 d (n=3) | none | n/a | No board action in 32.0 days. The new Status and delete-account screens cite Figma frames, so design work continues that no board shows |
| Promise Udo | admin dashboard | 0901-admin: 4, all Done · **1002: 0** | 0 | n/a | none | **0** (`beevia-admin`, last 30 Oct) | No commit in 35.0 days; no item open on any board; 17 admin routes for Status with no screen |

**The three questions for standup:** (1) **What happens on Sunday to a user who has a BVN and no NIN, and did anyone decide it?** As the code stands they lose every way to move money, including withdrawing their balance. If that is intended, they need to be told before it happens; if not, the change is a small one and has two days. (2) **When do the two mobile branches become pull requests, and which code are testers running?** Twenty-four days of mobile work, including Forgot PIN, message edit, Status and account deletion, is on branches nobody can review. (3) **Who are the two people who will review Status reports?** The rules merged on 2 Dec need a second admin to approve an account suspension and a different admin to decide an appeal, and only one role can do either.

**The three things worth knowing:**

1. **The tier limits went live on 1 Dec and the NIN grace runs out about 6 Dec.** `beevia-api` #120 put a check in front of every movement of money: sends, paid requests, bank withdrawals, card fundings and top-ups now respect the single, daily and monthly limits and the maximum balance. That closes a gap this report has listed since 6 Nov. It also turns the end of the grace period from a change in what a screen says into a freeze. A user with a verified BVN and no NIN is treated as Tier 2 until their grace date and as Tier 0 after it, and Tier 0 is refused with `kyc_required` on every outgoing route, bank withdrawal included. The migration that set the date ran with the 6 Nov release. The app on `main` has the NIN screen, and does not recognise `kyc_required`, so the user would see a generic failure. How many users are affected, and whether the build with the NIN screen has reached them, cannot be seen from here (§3.1, §4).

2. **A second large feature now exists on both sides and on no board, and the app half is unmerged.** The server gained what Status lacked for moderation: the poster is told when a status is removed and can appeal for 14 days; a reviewer takes a case, acts with a written reason, and needs a second admin to suspend an account; every read of evidence is logged. Last night `beevia-mobile` gained a branch with the whole Status client (eleven screens, 17 of the 20 routes wired, content sealed on the phone) and the delete-account flow. It is real work and it is careful in places. It is also 16,476 lines in one commit on top of an unmerged branch, and the deletion screens were written against a contract that changed two hours earlier: two reason values, the blocker format and the lost-answer check do not match the server (§3.2, §3.3, §3.4).

3. **The boards have now been still for more than three weeks while the busiest three days since October went by.** Sprint 1002 ended on 5 Nov. Its last action was on 11 Nov. Nothing has ever left its review queue, 24 of the 33 leaves in it have merged code, and no successor sprint exists. None of the last month's work (Status, Forgot PIN, message edit, tier enforcement, account deletion) is an item anywhere. For three ISO weeks no item has entered review. That is not a slowdown in the work; it is the board no longer describing it (§1, §6.5).

**If you read nothing else:** decide before Sunday what the end of the NIN grace does to a user's balance, open pull requests for the two mobile branches, and name two people to review Status reports.

---

## 1. Board movement

### 1.1 All three boards read; none moved in ten days

**Every export completed today.** The previous exports are from 24 Nov, so this section covers ten days.

| Board | Items | Last action | Since the 24 Nov export |
|---|---:|---|---|
| 1002 (live, scratch export) | 63 (44 leaves + 19 parents) | 11 Nov 06:53 UTC, 23.4 days ago | **0 actions.** Same items and status counts; no audit entry after 11 Nov; latest `Last Modified` date is 11 Nov |
| 0901-admin | 12 (8 leaves + 4 parents), all Done | 18 Nov 15:03 UTC, 16.0 days ago | **0 actions.** Sidecar byte-identical |
| 08-01 (the in-repo main export) | 64 (41 leaves + 23 parents), all Done | 3 Sep | **0 actions.** Sidecar byte-identical. The audit's `SINCE` block reports no change, as it must for a closed sprint |
| 0902, 0901 | closed | 21 Oct, 30 Sep | re-exported today for cycle times only |

The 24 Nov scratch copy of 1002 was not kept (the temporary directory was cleared), so 1002 could not be compared file against file. Its audit trail is complete and has no entry after 11 Nov, the item and status counts are the same, and no row carries a later modified date, so a bulk edit is ruled out as well.

1002's board actions per day:

| 27 Oct | 28 Oct | 29 Oct | 30 Oct | 31 Oct–1 Nov | 2 Nov | 3 Nov | 4 Nov | 5–10 Nov | 11 Nov | 12 Nov–4 Dec (to 15:35) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 17 | 16 | 6 | 6 | 0 | 5 | **23** | **4** | 0 | **1** | **0** |

There are no comments on 1002 and nothing has ever left REVIEW/QA on it. Zoho's sprint list, checked before the exports, is `['1002', '0902', '0901', '08-01', '0702', '0701']` for Beevia and `['0901-admin']` for the admin project: **no successor to 1002 on either board.** `ZOHO_SPRINT_FILTER` still points at 08-01.

### 1.2 Twenty-nine days past 1002's end

1002 ended **Thursday 5 Nov**. 36 of its 44 leaves are not Done: 33 in REVIEW/QA, 2 In progress (`I331`, `I361`) and 1 To do (`I373`). 0902 was swept six days after its end; 1002 is twenty-three days beyond that. A sweep would mark `I348` (mock only) and `I372` (no code, not buildable as written) Done, and it would say nothing about review.

**Work that is not on the board,** now a month of it: Status in all three backend repos and on a mobile branch; account deletion on the server and on the same branch; tier-limit enforcement, the cut-off for suspended accounts and the card-funding fixes (#120, #121); message edit and delete (#112); Forgot PIN and the PIN lock (#110); both mobile feature branches whole; eight open Dependabot PRs. That is a gap in the board, not a judgement on the work.

---

## 2. Sprint 1002: what is in review, and whether the code exists

From today's export, which is unchanged since 11 Nov. Mobile `main` has not moved, and none of this window's backend merges adds or removes a route that an item in review maps to, so the table is carried.

| REVIEW/QA leaves (33) | Count | Items | Evidence |
|---|---:|---|---|
| Backend, matching merged code | 12 | `I366`, `I335`, `I338`, `I341`, `I332`, `I344`, `I347`, `I350`, `I352`, `I387`, `I391`, `I362` | Routes on `origin/main`. `I387` caps funding, not spending. `I391` lacks the pagination, search and filter it asks for. **`I362`'s limits are now enforced as well as reported (#120)** |
| Mobile, matching merged code | 12 | `I334`, `I337`, `I340`, `I343`, `I346`, `I354`, `I357`, `I365`, `I369`, `I376`, `I390`, `I386` | On `main` since #58 (10 Nov). `I390` is still unassigned |
| Backend, already existed or no identifiable change | 3 | `I370`, `I377`, `I358` | Unchanged |
| Moved to review, no matching code | 2 | `I348`, `I372` | `I348`: the dashboard screen is mock only. `I372`: no code, and not buildable as written |
| Design | 4 | `I364`, `I368`, `I375`, `I389` | Design files are not in git |

- **In progress, with merged code:** `I331` (Help & Support home) and `I361` (limits screen). WIP ages 43.2 d and 31.3 d.
- **Done without matching merged code:** `I380`, `I384`, and **`I381` in part** (the wrong-PIN lock exists since #110; the biometric credential does not).
- **Stories out of step with their children:** `I371` (To do, unassigned; `I372` in review), `BVA-I349` and `BVA-I351` (To do, unassigned; `I350`/`I352` in review), `I359` (To do, unassigned; `I360` Done, `I362` in review). Unchanged.
- **`I373`** (*Reflect card spending in the app*) is To do. Unchanged.
- **Nothing on 1002 or 0901-admin mentions Status, appeals, moderation or account deletion.** Searched in today's exports, item names and descriptions.

---

## 3. Code, API surface and spec drift

**Audit: 14 undocumented routes and one removed route found, all reconciled; clean on the final run.** Against a `git archive` shadow of `origin/main` (`$BEEVIA_ROOT=/tmp/beevia-shadow-2026-12-04`) the first run reported 188 routes in code against 183 in `openapi.yaml`, and 93 against 85 in `openapi.admin.yaml`. After the edits in §3.5 it reports 188/188 and 93/93, proposed 32/18, clean spec health and no `x-beevia-*` (exit 0). The in-repo audit still reports phantom lines from the three `diverged` working trees (2 / 59 / 59); they were not acted on.

| Repo | `origin/main` | What |
|---|---|---|
| `beevia-api` | `8ebaf0c` → **`8f8d364`** | #120 and #121 (1 Dec), #122 (2 Dec), #123 and #124 (3 Dec 19:04 UTC). 91 files, +4,606 / −338. Pins schema 0.0.60. Two merged branches are still on the remote |
| `beevia-admin-api` | `e83e86f` → **`d49641d`** | #34 (1 Dec), #35 (2 Dec 21:17 UTC). 19 files, +1,870 / −182. Pins schema 0.0.59 |
| `beevia-db-schema` | `92b034b` → **`ddc2fdf`** (v0.0.60) | #40 (v0.0.59, migration 0057), #41 (v0.0.60, migration 0058) |
| `beevia-admin` | `64304ef` (30 Oct) | Unchanged. No branch besides `main`, no pull ref |
| `beevia-mobile` | `e40116d` | `main` unchanged since 10 Nov. **New branch `feat-status-delete-account` at `144a79d`** (3 Dec 21:15 UTC), on top of `feat-forget-pin-fixes` (`ad2c0ed`, unchanged). No PR for either. Dependabot #69 and #70 on 25 Nov |

Most of the nine PRs were merged within ten minutes of their last commit, and all three backend repos deploy or migrate on push, so the plain reading is that all of this is in production. Whether any of it was reviewed by a second person, and whether the deploys and migrations 0057 and 0058 completed, is not visible from here.

### 3.1 Money: limits enforced, access that ends at once, card fundings that settle (`beevia-api` #120, #121)

Read from the code. Where a sentence says "per the commit", it rests on the commit message alone.

- **The tier limits are applied.** A new `MoneyPolicyService` is asked before money moves, by the HTTP routes and the socket payment commands alike. Paying out (send, transfer, paying a request, bank withdrawal, card funding) needs an active account and a tier in force, and must fit the single-transfer limit and the day's and month's outflow. Taking money in (accepting a send, requesting money, a top-up) must stay under the maximum balance. The refusals are named: `kyc_required`, `single_transfer_limit_exceeded`, `daily_outflow_limit_exceeded`, `monthly_outflow_limit_exceeded`, `max_balance_exceeded`, `recipient_cannot_receive`. Per the commit, a live test had sent NGN 250,000 over a 200,000 limit and held 100,000,000 against a 500,000 maximum.
- **The NIN grace now has a consequence.** A user with a BVN and no NIN counts as Tier 2 until `kyc_grace_until` and as Tier 0 afterwards. Migration 0051 set that date to 30 days after it ran for every existing banking user, and v0.0.51 was released on 6 Nov at 12:13 UTC. New accounts get 30 days from opening. At Tier 0 every outgoing route answers `403 kyc_required`, including `POST /wallets/withdraw`. The balance stays; the only way to move it is to add a NIN. On 24 Nov this report said the end of the grace "changes only what the screen says". Since 1 Dec that is no longer so.
- **What the limits do not cover.** A bank deposit or an already-paid top-up is credited whatever the balance, with a Slack alert. The checks read and then act with no lock, so requests sent together can each pass; the commit says so. The monthly limit is unset unless someone set it by hand. `kyc_holds`, Tier 3 and an admin route for the limits still have no code.
- **A restricted account keeps chat and loses money,** on every route above and on card issue and card withdrawal.
- **Suspended, deactivated and deleted accounts are cut off on the next request.** The auth guard now reads the account's status each time, and the socket handshake applies the same rule. `beevia-admin-api` #34 also closes the user's open sockets when an admin suspends or deactivates them. Per the commit, a suspended user previously kept working until the token expired, 24 hours on `api.dev`, and an open socket outlived the suspension.
- **Card fundings settle without the partner's webhook.** A funding the partner rejects is refunded at once, a sweep every five minutes settles ones still pending, and a funding whose wallet debit fails is closed as failed (#121). Per the commit, the partner has never sent a card-transfer webhook to `api.dev`, so a rejected funding stayed pending with the wallet debited.
- **Smaller fixes.** FAQ search now falls back to the default language, which closes a point carried since 28 Oct. A payment made outside a chat now sends its live events. `/upgrade/bvn` answers test BVNs locally, where per the commit a test number had been sent to the provider as a billed lookup. A phone that is not Nigerian is refused before the banking path.

**The live test is news in itself.** Several of these commits describe findings from an end-to-end pass against `api.dev`. That is the first evidence in this workspace of the server being exercised as a whole, and it found real faults. Who ran it and on which app build is not recorded.

### 3.2 Status: notices, appeals and two-person moderation (`beevia-api` #122, `beevia-admin-api` #35, `beevia-db-schema` #40)

- **The poster is told, and can appeal.** `GET /statuses/notices` lists what was decided about the caller's statuses; a removal can be appealed once, within 14 days, with an optional message.
- **A reviewer's work has shape.** A case is open, in review or closed. The single "close" route is replaced by five actions (dismiss, remove the status, warn the poster, suspend posting, suspend the account), each with a written reason. Suspending an account is a request that a second admin approves or rejects. Appeals have their own queue, and the admin who reviewed the case cannot decide its appeal.
- **Reading evidence is logged.** Each case read and each media fetch writes a row to an audit table that the database refuses to update or delete. This closes the "reading evidence leaves no trace" point from 23 Nov.
- **Evidence waits for appeals.** The retention clock starts at the decision and does not run while an appeal is open or still possible.
- **Compliance gets alerts** for urgent cases, overdue cases and overdue appeals, over a socket room. They are alerts only: nothing closes or escalates an unreviewed case.

The checks this report repeats each edition:

| Check | 24 Nov | 4 Dec |
|---|---|---|
| A role holds `statuses` | reported as no | **Yes, Super Admin, through the seed (correction 1).** No second role, and no Compliance role is seeded |
| The two-person rules can be met | n/a | **Not with one role.** A suspension request needs a different approver, has no expiry and no withdrawal, and blocks every other action on the case |
| Unreviewed cases are swept or auto-closed | No | **No.** Open and in-review cases keep readable evidence without limit; overdue raises one alert |
| Reading evidence is logged | No | **Yes** (#35) |
| Evidence media is served with a checked content type and `nosniff` | No | **No** |
| Open uploads are capped per user | No | **No** |
| The daily limit survives deletion | No | **No** |
| `beevia-mobile` calls `/statuses` | No | **On a branch: 17 of 20 routes.** Not on `main`. Notices and appeals have no client anywhere |
| `beevia-admin` has a moderation screen | No | **No.** 17 admin routes, no screen, no commit since 30 Oct |
| A board item exists | No | **No**, on either board |
| The owner's decision is written down | Not in this workspace | **Not in this workspace.** `Beevia_PRD.md` and `PRODUCT.md` are unchanged |

Three things in the new rules are worth a look before anyone relies on them. The appeal rule excludes the admin who approved a suspension, not the one who asked for it. A suspended account is refused on every route, so its owner cannot read the notice or appeal, and overturning an appeal does not reactivate an account. And the approve and decide steps read and then write, so two admins acting together can each succeed (`suggestions.md` §4.22, points 15 to 18).

### 3.3 Account deletion in three steps (`beevia-api` #123, #124, `beevia-db-schema` #41)

- **The flow.** `GET /users/me/deletion-check` says whether the account can be deleted and lists what stands in the way. `POST /users/me/deletion-code` texts a six-digit code. `DELETE /users/me` takes the code and an optional reason.
- **What blocks it.** Money in a wallet or on a card, money still settling, an open send or request on either side, a pending payout or top-up. Open disputes, support threads and status appeals do not.
- **What is kept.** An encrypted record of the person's identity (name, phone, email, date of birth, address, BVN, NIN, KYC results, partner ids, account numbers) for five years. The account row is scrubbed and the phone number freed; wallets are closed and the ledger kept; cards are closed at the partner; sessions and sockets end. Messages the person sent stay in other people's chats.
- **The PIN is no longer asked for.** Before #124 this route needed a step-up token. Now the second factor is a text to the phone that usually holds the session, so an unlocked phone is enough to delete an account. The code check also counts attempts after comparing, the same shape as the PIN lock, and codes can be re-requested without a daily cap.
- **What it leaves in the clear.** The person's free-text reason, the deposit account name and number, and the KYC log tables are not inside the encrypted record. The deposit account is not closed at the partner, so a later transfer lands in a closed wallet and waits for a manual refund.

The detail and nine numbered points are in `suggestions.md` §4.22 (6 to 14). This is the kind of feature a privacy review normally sees before it ships; whether one happened is not visible.

### 3.4 The mobile branch (`feat-status-delete-account`, `144a79d`, unmerged)

Read from the code on the remote branch; nothing was built or run. One commit, 111 files, +16,476 / −66, under `Davidtariq96`, on top of `feat-forget-pin-fixes`. About 9,700 of the lines are hand-written app code; the rest is translations (four languages), mock routes and tests.

- **Status is a real client, not a stub.** Eleven screens: the Status tab, text and media composers with crop, draw and trim, the viewer with replies and reactions, the poster's own list with viewers, report, and settings. All calls go to the live routes: 17 of the server's 20, with no path or body mismatch found. The three it does not call are the notices and the appeal. Content is sealed on the phone with a fresh key per status before anything is uploaded, and the key is sent to each viewer's device through the existing chat sessions. Nothing is behind a mock or a flag in the production entry point.
- **Navigation changed.** The bottom bar is now Home, Status, Wallet, Activity; Profile moved into the top-bar menu.
- **Delete account is wired, and disagrees with the server in three places.** The three routes and the body shape are right. Two of the six reason values are not ones the server accepts, so the client retries without the survey and the reason is lost. The server sends blockers as codes with amounts and the client shows only blockers that carry text, so the user sees a generic sentence with no amount or card. And if the final answer is lost, the client waits for a `401` to conclude it worked, where the server would send `403` (inferred from the guard). The branch's mock uses the client's shapes, so its tests pass either way. The server's version merged at 19:04 UTC and this commit is from 21:15 UTC the same evening.
- **Two wording points.** The deletion screen lists "Your chats and messages" under what gets deleted, and the server keeps messages. The report screen says the status "will be sent to Beevia for review" and does not say that the report hands over the means to read it.
- **Still missing on every ref:** `call.ended`; the three NIN error codes; any handling of `kyc_required`, the limit codes, `account_restricted` or a suspended account; the Status notices and appeal.
- **Tests:** 12 new test files; 145 files under `test/` against 129 on `main`. They run against fakes and the in-process mock.
- **iOS version:** unchanged at 1.1.6 (15) on both branches, against 1.1.1 (10) on `main`. A new native plugin (`pro_video_editor`) was added with no change to `ios/Podfile.lock`; whether the branch builds on iOS as committed was not tested.

**The two branches together** are 5 commits and 184 files ahead of `main` (+25,363 / −1,150; 123 of the files are under `lib`). The first was recommended for a pull request on 12 Nov. `main` is the code of 10 Nov.

### 3.5 The standing checks, and document changes this cycle

- **PIN lock (#110):** no change. The gaps in `suggestions.md` §4.19 stand.
- **HTTP rate limiting:** none in either API. The new deletion-code and notice routes sit behind nothing.
- **`release.yml` and `sync.yml` in all three backend repos:** unchanged. `beevia-api`'s `sync` still has no `needs: test` and runs `pnpm db:migrate` on push to `main`.
- **Schema pin:** the two APIs are apart again, 0.0.60 and 0.0.59. Harmless today: 0.0.60 adds only the deletion record, which the admin API does not read.
- **`activeNgn()`** is unchanged at three call sites in `payment.service.ts`, so FX is not started.
- **`KYC_RESET_ENABLED`**, the consent flag sent with every BVN and NIN lookup, payments between people who blocked each other, and `GET /cards/{id}/transactions` in kobo: all unchanged.
- **Dependabot:** #60, #62, #63, #66, #67, #68 unchanged; #69 (Gradle group) and #70 (pub group) opened 25 Nov in place of #64 and #65.
- **Branch protection, PR reviews and CI results:** cannot be seen from here.

**Documents changed today:**

| File | Change |
|---|---|
| `openapi.yaml` | 183 → 188 operations: three under `/statuses/notices`, two under `/users/me`. 21 existing operations updated in place (the delete route's new body and errors; limit and account-status errors on the money routes; `nigerian_phone_required`; FAQ fallback) |
| `openapi.admin.yaml` | 85 → 93: nine added (review, actions, audit, approvals, appeals), `…/reports/{caseId}/close` removed with its orphaned schema. Case and queue fields updated. One old error fixed: the user action routes send `status_unchanged`, not `user_status_unchanged` |
| `openapi.yaml`, `openapi.admin.yaml` | **24 field descriptions quoted so they parse as written** (15 consumer, 9 admin). Each was an unquoted description containing a comma inside a `{ … }` mapping, so YAML cut the text at the comma and turned the rest into a stray property with no schema (`StatusAppealDecisionRequest.reason`, for one, gained a property named `not this text.`). 14 had been in the committed specs for earlier editions; 10 came with this cycle's additions. The audit compares routes and cannot see this; a parse of all four specs now finds no null-valued key. Only quotation marks changed |
| `openapi.proposed.yaml` | A dated note on `GET /users/me/deletion`, which is still unbuilt. Count unchanged at 32 |
| `api-rfc.md` | New §5.30; totals and inventories to 188; the "no role holds" passages corrected |
| `admin-api-rfc.md` | Totals to 93; §3.18 rewritten for 17 routes; §5.1c marks which open questions #35 answers; the seeding correction |
| `suggestions.md` | New §4.22 (31 points and the correction); correction notes on §4.10, §4.11, §4.12 and §4.21; one new line in §8 |

`openapi.admin.proposed.yaml` is unchanged.

---

## 4. Risks

Four are new or sharply changed and are listed first. The rest are carried, in the order they bite.

- **New, and dated: on about 6 Dec, existing users without a NIN lose every way to move their money.** Enforcement arrived on 1 Dec; the grace was set on 6 Nov. Nothing recorded here says the two were meant to meet. The app on `main` can collect a NIN and does not recognise the refusal. Withdrawal to the user's own bank is refused too, which is the part most likely to produce complaints and the part a regulator would ask about. If the date in production differs from 6 Dec, the risk moves with it; it does not go away.
- **New: an account can be deleted with an unlocked phone.** The PIN was removed from the delete route, the texted code can be guessed in parallel, and where `OTP_ECHO` is on the code comes back in the response. Deletion is irreversible and closes cards at the partner before its own transaction completes.
- **New: moderation rules that one person cannot satisfy.** Only Super Admin holds `statuses`. A suspension request by that admin can never be approved and blocks the case; an appeal against their decision can never be decided. Reports keep arriving regardless.
- **Changed: twenty-four days of mobile work is on two stacked branches with no pull request.** They hold the only way out of the PIN lock, the offline-delete fix, message edit, voice notes, Status and account deletion. Each addition makes review harder, and the iOS build numbers suggest the branch is what testers run (an inference, unchanged from 24 Nov).
- **Nine backend PRs reached production through an ungated path in three days,** including the change that decides who may move money and two schema migrations. Most were merged within minutes of the last commit. Whether tests ran first, and whether anyone else read them, is not visible.
- **The largest piece of work this quarter is outside the PRD, and the record does not say why.** Status now has 37 routes, a client and a moderation process, and no line in the PRD, no board item and no place in the readiness rubric.
- **A locked-out user has no way out on `main`.** The wrong-PIN lock has been on the API since 12 Nov and Forgot PIN on the app's `main` is still a stub.
- **Unreviewed Status cases keep readable evidence without limit,** and the file is served with a content type the poster chose.
- **A review queue with code behind it and nobody accepting.** 24 REVIEW/QA leaves have merged code. If review does not start, the next sweep will mark them Done unseen, as on 21 Oct.
- **1002 ended twenty-nine days ago with no successor sprint, and the board has been still for twenty-three.** A board nobody updates stops being a source for anything, including this report's flow figures.
- **The app does not handle what the server now says.** A suspended or restricted user, a user over a limit and a user at Tier 0 all get refusals the app shows as a generic error, on `main` and on both branches.
- **The limit checks and the two-person checks can be raced,** and there is no rate limit behind any of them (`suggestions.md` §4.19, §4.22).
- **Deletion leaves personal data outside the encrypted record,** and the record itself has no reader and no key version.
- **Work may still be sitting unpushed** in the dashboard and design. Backend and mobile both surfaced after days of quiet, again.
- **The admin dashboard has no open board item anywhere** and no commit for 35 days, while 17 moderation routes, the support inbox and three unassigned items on 1002 wait for it.
- **Done on the admin board means "closed by the story's owner", never "reviewed".**
- **A reset route with no production guard.** `KYC_RESET_ENABLED` is still a default and a comment.
- **`isSubjectConsent: true` is sent to a third party for every BVN and NIN lookup** with no consent record.
- **Major dependency bumps waiting on a reviewer** (#66, #67, #68, #60).
- Carried, unchanged: the photo-hole check and the undeletable old photos; `call.ended` unconsumed; statement PDF password; 0902's 15 removed leaves (not visible); the dashboard inbox's mock on by default; wallet-failure notices off by default; possible pre-12 Oct PII in logs; malformed path ids return `500`; production SSH (unverified); biometric step-up on `main`; Firebase keys in history; three diverged local working trees; `ANCHOR_POOL_ACCOUNT_ID` unseen; blocking does not reach payments; merchant payments cannot be disputed; a deleted message survives on a phone that was offline (`main`). **Closed this cycle:** the FAQ search fallback, and the unlogged evidence reads.

---

## 5. PRD gap

**One step toward the PRD, none on the four structural gaps.** Enforcing the tier limits completes a piece of the local KYC tier that the PRD assumes: a tier that caps what an account can do. That is the only merged change this window that moves a rubric line (appendix).

The four structural gaps still carry 32 of the rubric's 100 points: international KYC, multi-currency and FX settlement, consent management, and virtual cards beyond what is wired. `activeNgn()` is unchanged, so FX is not started. Account deletion is in the PRD (the deletion right, Flow 8), and it existed before this window; the three-step version is a redesign of it, with the PRD's "deletion in progress" status still unbuilt. Deletion is not consent management, so line 10 stays at 0.

Status still sits outside the PRD. It has grown from a server feature into one with a moderation process and a client, across four of the five repos, in eleven days. Whether it belongs in the MVP is the owner's call, and this report takes no side. It notes that the cost of leaving the question open is rising: backend and mobile time is going to it while FX, the international tier and consent have no commits at all.

---

## 6. Team performance: detail

All flow figures come from the activity sidecars (the `actiontime` of each transition), never from `Last Modified`. The 7-day window is 27 Nov 15:35 → 4 Dec 15:35 UTC. Commit counts are non-merge commits on all remote branches in that window. Each person's git identities are summed (`Phoenixdadhev` + `Ayomikun Araoye`; `Davidtariq96` + `David Samuel`), and bots are excluded. The two identity mappings are inferred, not confirmed. WIP ages run from each item's last entry into In progress. **Submissions are split by who made the move.**

**Median cycle times** were recomputed from today's exports of 1002, 0901 and 0902, and are unchanged: Ayomikun 1.48 d (n=22), David 0.99 d (n=36), Philip 0.89 d (n=3). No item has entered review since 11 Nov, so there is nothing new for them to include.

### 6.1 Ayomikun Araoye: backend + admin API

**21 commits in 7 days**, all under `Phoenixdadhev` and all between 1 Dec 15:27 and 3 Dec 18:56 UTC: 14 in `beevia-api`, 5 in `beevia-admin-api`, 2 in `beevia-db-schema`, merged as nine PRs. Nothing in the eight days before that. **No board submission in 7 days;** the last was `I362` on 11 Nov. Ayomikun has **no WIP on any board**, and 16 leaves waiting in REVIEW/QA that nobody has accepted or returned. The board therefore shows three quiet weeks for the person who merged tier enforcement, account deletion and the moderation process. That is a board gap, not a judgement. The pattern of the last two bursts is the same: several quiet days, then a large amount of finished work in one sitting, which suggests the work is done locally and pushed complete. Two things would help more than pace: a second reader before merge, given what these changes touch, and an item on the board for each.

### 6.2 David Samuel: mobile

**1 commit** in 7 days, `144a79d` on the new branch `feat-status-delete-account` (3 Dec 21:15 UTC), ten days after the previous push. It is large (+16,476 lines) and reads as about ten days of work arriving at once. **No board submission in 7 days.** The last own submission was `I286` on 14 Oct, **51.0 days** ago. A branch with no PR cannot meaningfully be moved to review, and none of this work has an item, so this still reads as a board gap rather than idle time. **WIP: 2 items, both with code on `main`**: `I331` at 43.2 days and `I361` at 31.3 days, against a median cycle of 0.99 days. These read as items left in the wrong column rather than stuck work; that is for David to say. The question worth asking is what stands in the way of a pull request, since the stack is now five commits deep and the newest part already needs changes to match the server.

### 6.3 Philip Chidera: design

**No submission, no WIP, nothing To do.** The last board action by Philip was on 2 Nov 15:59 UTC, **32.0 days** ago. Design work is plainly continuing somewhere: the Status and delete-account screens cite Figma frames in their comments, as the chat bubbles and voice-note composer did on 23 Nov. None of it is an item on any board, and whose it is cannot be seen. Philip may be finished with what the board holds, blocked, or working untracked; worth a question, not an assumption. Design files are not in git.

### 6.4 Promise Udo: admin dashboard

**No commits in the window.** The last, `64304ef` on 30 Oct, is **35.0 days** old, and `beevia-admin` has no other branch or pull ref. **Promise has no open item on any board,** and the admin items on 1002 (`I348` in REVIEW/QA, `I349` and `I351` To do) are unassigned. The admin API now has 17 Status moderation routes with no screen, on top of the support inbox that still runs on its mock. This report does not read a quiet remote as nothing having been done; backend and mobile both showed again this week that work can sit unpushed for days. The question is what the current work is and where it is tracked.

### 6.5 Weekly submission trend (leaves, transitions into REVIEW/QA)

| ISO week | 0901 | 0902 | 1002 | by the leaf's owner | by another team member | by board administration |
|---|---:|---:|---:|---:|---:|---:|
| 2026-W39 | **42** | — | — | 15 | 0 | 27 |
| 2026-W40 (28 Sep → 4 Oct) | 1 | 0 | — | 1 | 0 | 0 |
| 2026-W41 (5 → 11 Oct) | — | **10** | — | 4 | 1 | 5 |
| 2026-W42 (12 → 18 Oct) | — | **8** | — | 2 | 1 | 5 |
| 2026-W43 (19 → 25 Oct) | — | 0 | **6** | 2 | 4 | 0 |
| 2026-W44 (26 Oct → 1 Nov) | — | — | **10** | 5 | 5 | 0 |
| 2026-W45 (2 → 8 Nov) | — | — | **16** | 8 | 6 | 2 |
| 2026-W46 (9 → 15 Nov) | — | — | **1** | 1 | 0 | 0 |
| 2026-W47 (16 → 22 Nov) | — | — | **0** | 0 | 0 | 0 |
| 2026-W48 (23 → 29 Nov) | — | — | **0** | 0 | 0 | 0 |
| 2026-W49 (30 Nov, to 4 Dec 15:35 UTC) | — | — | **0** | 0 | 0 | 0 |

The 0901 and 1002 rows were recomputed today and match. The W41 and W42 rows are carried from earlier editions: 15 of 0902's leaves were removed from that sprint on 21 Oct and their history is no longer in any export.

**Three weeks in a row with no transition into review.** W49 is also the week with the most merged backend work since October. The two facts sit together because the work had no item to move (backend) or no pull request to point an item at (mobile). **Nothing has left REVIEW/QA on 1002.** Leaving aside the three bulk sweeps (3 Sep, 30 Sep, 21 Oct), nobody but its submitter has accepted an item from review since `BVA-I268` on 16 Sep. **The bottleneck is the board and review process, not the developers.**

### 6.6 What this does not measure

- **No estimation points on any item on any board.** A 16,000-line feature and a one-line fix count the same.
- **Unpushed work.** A quiet remote says nothing about local work. Both active workstreams showed it again this window.
- **Untracked work.** Everything merged or pushed since 12 Nov is absent from every board.
- **When work was done.** Commit timestamps record when it was committed.
- **Who moved an item is not whether it is done.**
- **Commit counts reward small commits.** One commit of 16,000 lines and fourteen in two days are not comparable, and neither measures a week.
- **Nothing here measures correctness.** No build, test, lint or app run took place in any repository. The new tests were read by name, not run.

---

## 7. Previous recommendations: where they stand

Ten days have passed since these were written, so "no" carries more weight than it did on 24 Nov.

| Recommendation from 24 Nov | Status on 4 Dec |
|---|---|
| **1. Open a PR for `feat-forget-pin-fixes`, and say which build testers have** | ❌ **No, and a second branch was stacked on it** (+16,476 lines). Still no PR for either. First asked 12 Nov |
| **2. Decide on the record whether Status is in the MVP** | ❌ **No record.** Meanwhile the server gained moderation and appeals and a client was written |
| **3. Grant `statuses` to a role, name a reviewer, close the four server points** | 🟡 **The grant was never missing (correction 1).** Of the server points, evidence reads are now logged and retention waits for appeals; the sweep of unreviewed cases, the content type, the upload cap and the daily limit are unchanged. No reviewer is named anywhere visible |
| **4. Take the Status product decisions in one sitting** | 🟡 **Partly answered in code:** notices, appeals and logged evidence views are built. What three reports should do, reporting a deleted status and the stored key are not visibly decided |
| **5. Review the 24 REVIEW/QA leaves with merged code** | ❌ **No.** Nothing has left REVIEW/QA; no board action since 11 Nov |
| **6. Close 1002 deliberately** | ❌ **No.** Twenty-nine days late; no successor sprint; not swept either |
| **7. Put the untracked work on the board with an owner and a design item** | ❌ **No.** 1002 still has 63 items; the untracked list grew by nine PRs and a branch |
| **8. Push what is local to a branch, as a habit** | 🟡 **In part.** Backend pushed on 1 to 3 Dec after eight quiet days, mobile on 3 Dec after ten. Nothing from the dashboard |
| **9. Give the admin dashboard current work on a board, with Promise as owner** | ❌ **No.** No admin sprint; `I348`, `I349` and `I351` still unassigned |
| **10. Decide whether the tier limits are enforced, and what the end of the grace does** | 🟡 **Half.** Enforcement was built and merged (#120). What the end of the grace does was not decided on any record, and the default is a freeze in two days |
| **11. Give the Dependabot queue an owner** | ❌ **Not visible.** Eight PRs open; two were replaced by newer grouped ones |
| **12. Make the PIN check reserve its attempt before comparing** | ❌ **No.** The new deletion code repeats the pattern |
| **13. HTTP rate limiting on PIN, OTP and lookup routes, then Status** | ❌ **No** |
| **14. Two-device chat on a build of the branch** | ❌ **Not visible.** A live test against `api.dev` did happen and found server faults; what it covered on the client is not recorded |
| **15. Confirm migrations 0055 and 0056 ran cleanly in production** | ❌ **Not visible.** Two more have gone out since (0057, 0058) |
| **16. Check storage logs for the photo hole; backfill uploader metadata** | ❌ **Not visible** |
| **17. Startup check for `KYC_RESET_ENABLED` in production** | ❌ **No** |
| **18. Grant `disputes` and `help_center`; name who goes on duty** | 🟡 **The grant was never missing for Super Admin (correction 1).** No support role exists, and who is on duty is not visible |
| **19. Handle `call.ended` in the app** | ❌ **No**, on `main` or on either branch |
| **20. NIN step and support screens on the board** | ❌ **No** |
| **21. Decide the seeded card default and what a card limit is** | ❌ **No** |
| **22. Confirm `ANCHOR_POOL_ACCOUNT_ID`; one real funding and reveal** | ❌ **Not visible.** The live test did exercise card funding on `api.dev` and led to #120 and #121 |
| **23. Record the consent behind each lookup** | ❌ **No** |
| **24. Take-over fallback metric; merchant payment disputes; the seams** | ❌ **No** |
| **25. Run one real chat and dispute through the assistant; decide it on the record** | ❌ **Not visible** |
| **26. Bring the dashboard onto the real contract** | ❌ **No commit in 35.0 days** |
| **27. Reopen `I380`/`I384`; narrow `I381` to the biometric credential** | ❌ **No.** All three still Done |
| **28. Assign `I359` and `I390`** | ❌ **No.** Both still unassigned |
| **29. Retire `GET /cards/{id}/transactions`** | ❌ **No.** Still the one route in kobo |
| **30. `needs: test` on `sync`; verify jobs on the other two** | ❌ **No.** No workflow file changed |
| **31. Generate `openapi.yaml` from the running app and diff it in CI** | ❌ **No.** Today's hand reconciliation was 14 routes and 21 changed operations |
| **32. Carried items** | 🟡 **One closed:** FAQ search now falls back to the default language (#120). The rest have not moved |

**None of the 32 was met in full; six moved in part (3, 4, 8, 10, 18, 32), two of them only because this report had the facts wrong.** The three oldest are unchanged and are still what the rest waits on: the pull request (first asked for on 12 Nov), the review of the queue, and the close of 1002 (which ended on 5 Nov). "Not visible" marks the ones that could have happened without leaving a trace in git or on a board; the rest would have.

---

## 8. What I would do this week

Points 1, 3 and 12 are new, and 5, 8 and 15 are rewritten; the rest are carried and renumbered. Thirty-three items is too many to act on, so the first six are the ones that unblock the rest, and the first has a date.

1. **Before Sunday 6 Dec: decide what the end of the NIN grace does, and write it down (new as a dated item; the decision was first asked for on 6 Nov).** The choices are small ones in code. Leave it as it is and tell the affected users today, in the app and by message, that they need to add a NIN. Or extend `kyc_grace_until`. Or keep bank withdrawal open at Tier 0 so nobody's own money is locked. Whichever it is, find out first how many users have a BVN and no NIN, and whether the build with the NIN screen has reached them. Then make the app say what `kyc_required` means.
2. **Open pull requests for `feat-forget-pin-fixes` and `feat-status-delete-account` today, as they stand (carried from 12 Nov).** Two PRs, the second on top of the first, are reviewable; a third branch on top would not be. Say which build testers have. In the review of the first, settle the 15-minute edit window, the in-app Paystack WebView and the tapped voice note on the other platform.
3. **Before the delete-account screens merge, bring both sides level (new).** On the app: the two reason values, the blocker codes with their amounts, the `403` after a lost answer, and the wording about chats and messages. On the server: ask for the PIN again as well as the code, make the code check count before it compares, keep the deletion code out of `OTP_ECHO`, and have someone responsible for privacy read the list of what is kept and what is left in the clear (`suggestions.md` §4.22, points 6 to 14 and 26 to 28).
4. **Decide on the record whether Status is in the MVP (carried).** One paragraph in the PRD or the plan: who it is for, whether it ships at launch, and where it sits against FX, the international tier and consent. If it is in, it needs board items, an owner on the dashboard, and a line in the readiness rubric (a methodology change this report would then make and call out). If it is not, say so before the branch merges.
5. **Name two people who review Status reports, and give the second one a role (replaces "grant `statuses`", which was this report's error).** Seed a Compliance role with `statuses`, add a way to withdraw a suspension request, exclude the requester as well as the approver from the appeal, and decide how a suspended person appeals. Then close the server points that need no product decision: close or sweep unreviewed cases, allow only image and video types on the evidence route and send `nosniff`, cap open uploads, and count the daily limit from something deletion does not lower.
6. **Review the 24 REVIEW/QA leaves that have merged code, and accept or return each one (carried).** Return `I348` and `I372`, which have no code. **Then close 1002 deliberately** (twenty-nine days late): move `I331` and `I361` to review if David agrees, create the successor, carry over `I373` and anything returned, do not sweep, and set `ZOHO_SPRINT_FILTER`.
7. **Put the untracked work on the board with an owner and a design item (carried):** Status on all four repos, account deletion, the tier enforcement and its client messages, the two mobile branches' pieces, and #110–#112.
8. **Have a second person read backend changes that decide who may move money or delete an account, before they merge (new wording of the test-gate point).** And put `needs: test` back on `beevia-api`'s `sync`, with a verify job on the other two (carried).
9. **Take the remaining Status product decisions in one sitting (carried):** what three reports should do given a 24-hour life; whether a deleted status can be reported; whether storing the report key as received is acceptable; and what the report screen tells the reporter.
10. **Push what is local to a branch, as a habit (carried).** Both bursts this window arrived whole after a week or more.
11. **Give the admin dashboard current work on a board, with Promise as owner (carried).** Either open an admin sprint, or assign `I348`, `I349` and `I351` on 1002. The moderation screens are now the largest unstarted piece.
12. **Make the limit checks hold under concurrent requests, and set the monthly limit (new, from #120's own note).**
13. **Make the PIN check reserve its attempt before comparing (carried),** then lengthen repeated locks and make `reset_token` single-use (`suggestions.md` §4.19).
14. **Add HTTP rate limiting, starting with the PIN, OTP, deletion-code and lookup routes, then the Status uploads and posts (carried, `suggestions.md` §4.1).**
15. **Handle what the server now says in the app (was "handle `call.ended`"):** `account.status` and the `account_*` refusals, `kyc_required` and the limit codes, the three NIN codes, `call.ended`, and the Status notices and appeal.
16. **Give the Dependabot queue an owner (carried).** Merge #69 and #70 after a build. Merge #66 and #67 together, after one on-device translation run. Merge #68 after a push test on a device. Close #60, #62 and #63 or merge them with the rest.
17. **Run one two-device chat on a build of the branch (carried),** and one deletion end to end against the sandbox with money on a card.
18. **Confirm migrations 0055 to 0058 ran cleanly in production, and that the seed left Super Admin with every module (carried, widened).** One query on `admin_role_permissions` settles correction 1 for production.
19. **Check the storage logs for the photo hole, and backfill uploader metadata for old photos (carried).**
20. **Add a startup check that `KYC_RESET_ENABLED` and `OTP_ECHO` are off in production (carried).**
21. **Seed a support role with `disputes` and `help_center`, and name who goes on duty (carried, reworded after correction 1).**
22. **Put the NIN step and the support screens on the board with a design and an owner (carried).**
23. **Decide the seeded card default and what a card limit is, on the record (carried).** Add: whether funding your own card should count against the transfer limit.
24. **Confirm `ANCHOR_POOL_ACCOUNT_ID` in production and run one real funding and one reveal (carried).** Ask the partner why no card-transfer webhook reaches `api.dev`.
25. **Record the consent behind each BVN and NIN lookup (carried).**
26. **Put a log line or metric on the take-over fallback; let a merchant payment be disputed; fix the seams (carried).**
27. **Run one real chat and one real dispute through the assistant, and decide the assistant on the record (carried).**
28. **Bring the dashboard onto the real contract (carried)**, default the mock off in production builds, and add the agent side of support chat, take-over and the card-limit default.
29. **Reopen `I380` and `I384` if those closes were not meant for them, and narrow `I381` to the biometric credential (carried).**
30. **Assign `I359` and `I390` (carried).**
31. **Retire `GET /cards/{id}/transactions` (carried).**
32. **Generate `openapi.yaml` from the running app and diff it in CI (carried).**
33. **Carried:** remove the biometric option in Chat Send; send a push when an agent replies; reopen `I392`; close the payments half of blocking; decide the statement password; account for 0902's 15 leaves; test the iOS ring on a device; add the `messages.ref_id` index; restrict the Firebase API keys; check production logs for pre-12 Oct PII; map `22P02` to `400`; make Flutter CI a required check; check the production host's SSH settings; prune the §7 tables in `api-rfc.md`.

---

## Admin dashboard board

**Read today, and unchanged.** `0901-admin` has 12 of 12 items Done (8 leaves + 4 parents). Its export and activity sidecar are identical to 24 Nov; the last action is still the close of the story `BVA-I7` and its children `I8` and `I9` on 18 Nov at 15:03 UTC.

| Status | 24 Nov | 4 Dec |
|---|---:|---:|
| Leaves In progress | 0 | **0** |
| Leaves Done | 8 | **8** |
| Parents Done | 4 of 4 | **4 of 4** |
| Board actions since the previous export | 0 | **0** |
| Days since any activity | 6.0 | **16.0** |

The sprint ended 22 Sep, and Zoho's sprint list still shows only `0901-admin` for this project, so **the admin dashboard has no open sprint and no open item on its own board.** None of its 12 items passed through REVIEW/QA; Done here means closed by the story's owner. Admin-dashboard work that is tracked at all sits on the consumer board's 1002: `I349` Support Inbox (To do, unassigned; screen on mock; API child `I350` in review), `I348` Triage Flow Configuration (REVIEW/QA, unassigned; screen on mock) and `I351` FAQ CMS (To do, unassigned; API only). The 17 status-moderation routes have no item on this board or on 1002, and no screen. `beevia-admin` last moved 35.0 days ago. These figures are never added to the main board's.

---

## Appendix: method and readiness rubric

### MVP readiness: ≈69% (estimate; 68.52, +0.16)

**Target 2026-09-01 (provisional). The target date passed 94 days ago.** Weights are frozen, and **this edition makes no methodology change.** Scores measure build on `main`, not acceptance, and not correctness.

**One line moves.** Line 4 (local KYC tier) goes from 0.93 to 0.95 on named evidence: `beevia-api` #120 (`f10cc98`, merged 1 Dec) added `MoneyPolicyService` and calls it from sends, transfers, paid requests, bank withdrawals, card fundings and top-ups, so the tier limits that were only reported are now applied. "Limits unenforced" was one of the three gaps holding the line down; Tier 3 and holds are still unbuilt, and the app does not yet name the refusals. The move is 0.02 × 8 = 0.16 points. **The headline changes from ≈68% to ≈69% only because 68.36 rounded down and 68.52 rounds up; it should not be read as a point gained.**

**Nothing else moves, and the reasons are worth stating.** Status has no line, so its notices, appeals and moderation routes score nothing, as on 23 Nov. The mobile Status and delete-account screens are on an unmerged branch, and the rubric scores merged code. The card-funding and cut-off fixes are corrections to things already scored. Account deletion is not consent management, so line 10 stays at 0. Line 11 already counts the admin API's moderation routes as outside the dashboard spec's modules, and the dashboard has no screen for them.

| # | Capability | Weight | Score | Δ | Evidence |
|---|---|---:|---:|---:|---|
| 1 | E2EE messaging | 15 | 0.90 | 0 | No change on `main`. Edit, catch-up `changes`, voice notes and Status are on unmerged branches |
| 2 | Voice & video calling | 8 | 0.92 | 0 | Ringing client on a branch; `call.ended` unhandled |
| 3 | Message translation | 7 | 0.60 | 0 | `StubTranslateAdapter` still bound. ML Kit bumps (#66, #67) unmerged |
| 4 | Local KYC tier (BVN) | 8 | **0.95** | **+0.02** | **Tier limits enforced on `main` (`beevia-api` #120, `MoneyPolicyService`).** Tier 3 and holds unbuilt; the app does not name the refusals |
| 5 | International KYC tier | 6 | 0.00 | 0 | Proposed only |
| 6 | Multi-currency wallets | 12 | 0.85 | 0 | `activeNgn()` unchanged |
| 7 | Send / request / receive in chat | 12 | 0.92 | 0 | Biometric option still on `main`. Live events for no-chat payments are a fix, not a new flow |
| 8 | Cross-currency FX settlement | 12 | 0.00 | 0 | `/fx/*` proposed only |
| 9 | Virtual cards | 10 | 0.88 | 0 | Funding settlement fixed (#120, #121). Verification model undecided; limits cap funding only |
| 10 | Consent management | 4 | 0.00 | 0 | No endpoint, record or board item |
| 11 | Admin oversight | 6 | 0.97 | 0 | Unchanged. Status moderation is outside the spec's modules and has no screen |
| | **Weighted total** | **100** | **68.52** | **+0.16** | **≈69%** |

### What this report cannot tell you

- **How many users have a BVN and no NIN, when their grace actually ends in production, and whether the app build with the NIN screen has reached them.** The date rests on migration 0051 having run with the 6 Nov release.
- **Whether anyone decided that the end of the grace should stop withdrawals.** No document, board item or PR description readable from here says.
- **Whether the nine PRs are deployed, and whether migrations 0057 and 0058 ran cleanly.** The workflows deploy and migrate on push; their results are not visible.
- **Whether the seed runs succeeded, and what production's role table holds.** Correction 1 is a reading of the workflow and the seed script, not of the database.
- **Whether `ACCOUNT_RECORDS_KEY` is set in production** (without it deletion answers `503`), and whether `OTP_ECHO` is on anywhere real.
- **Who ran the live test on `api.dev`, on which app build, and what else it found.**
- **Whether any of the new server code works.** Nothing was run. The same holds for the mobile branch: whether it builds, on either platform, passes its tests, or behaves as read.
- **Whether a privacy or legal review saw account deletion, the retained identity record or Status reports.**
- **Whether any iOS build was made or distributed from the branches, to whom, and whether Android builds exist.**
- **Who asked for Status, and whether it is meant for launch.**
- **Whether anyone else has unpushed work, and how much.** Only remotes are visible.
- **Whether any pull request was reviewed or approved by a second person,** and whether branch protection requires CI on any `main`.
- **Whether `KYC_RESET_ENABLED` or `KYC_TEST_IDS_ENABLED` is on anywhere.**
- **What the design items contain,** and where the Status and delete-account designs are tracked. Design files are not in git.
- **Where 0902's 15 leaves went**, or what will happen to 1002's open items.
- **Velocity for any sprint.** Nothing on any board is estimated.

### Method

**Pipeline.** The `beevia-refresh` steps ran in this order:

1. A sprint-name check on both projects, then the exports (step 1) as three separate background runs, **all exit 0**, written at 15:35 UTC: the main board (step 1a, 64 items, sprint 08-01, with `--modified --activity`); the admin board (step 1b, with `--sprint 0901-admin`, 12 items); and a read-only scratch export of 1002 (63 items) to `/tmp/beevia-scratch/1002/`. The two in-repo sidecars were byte-compared with their 24 Nov counterparts. 0901 and 0902 were re-exported to the scratch directory for cycle times.
2. Fast-forward sync (step 2), exit 1. `beevia-admin` and `beevia-mobile` were already current on `main`, with no branch switch. `beevia-api`, `beevia-admin-api` and `beevia-db-schema` were refused as `diverged`, unchanged since 8 Sep. Nothing was fast-forwarded; the sync's `fetch` brought in nine merged PRs and the new mobile branch.
3. Audit (step 3) against a `git archive` shadow at `$BEEVIA_ROOT=/tmp/beevia-shadow-2026-12-04`: exit 1 on the first run (5 + 9 undocumented, 1 removed), exit 0 after step 4. The in-repo audit also ran, for the board section and its `SINCE` block (exit 1, phantom lines only). Both ran through `uv run --no-project --with pyyaml`.
4. Spec reconciliation (step 4). Three readers worked in parallel from the shadow, one each on the consumer API, the admin API and the mobile branch; the first two edited the two implemented specs and the two RFCs. Their headline findings were then checked directly against the code: the seed step in `sync.yml` and the seed script, the money policy and tier code, the grace migration and its release time, the delete route before and after, and the account-state check. `suggestions.md`, the corrections in `api-rfc.md` and the note in `openapi.proposed.yaml` were written afterwards.
5. Board analysis on today's exports: every action since 24 Nov (none), submissions split by actor, cycle medians, WIP ages and the weekly trend.
6. Content checks. `ls-remote` of heads and `refs/pull/*` in all five repos; a `git log` of every remote ref since 24 Nov; item states for the carried recommendations read from today's 1002 export. A last `ls-remote` at 15:52 UTC found no `main` changed since the sync.
7. This report and its web edition.
8. **A completion pass, from 19:45 UTC.** The three exports ran again: step 1a exit 0 (64 items); step 1b exactly as the skill writes it exit **3** (`No sprint matches '08-01' … Available: ['0901-admin']`), then with `--sprint 0901-admin` exit 0 (12 items); the 1002 scratch export exit 0 (63 items, to `/tmp/beevia-scratch/1002pm/`). All three audit trails are byte-identical to the 15:35 UTC run, and Zoho's sprint lists are unchanged. The sync ran again (exit 1, the same three `diverged`, nothing fast-forwarded, no branch switched), and no remote ref in any repo gained a commit after 15:30 UTC. The audit ran three ways: with the default `python3` (exit 2, no PyYAML), in-repo through `uv` (exit 1, phantom lines 2 / 59 / 59) and against a fresh `origin/main` shadow (exit 0, 188/188 and 93/93). A parse of the four specs then found the 24 split descriptions listed in §3.5; they were quoted and the shadow audit was run once more (exit 0). This pass delegated nothing. It re-checked directly: the new consumer and admin request schemas against their Zod definitions, the seed step and its history, the tier gate on every money route including bank withdrawals, the grace migration, the mobile branch's size, Status routes and deletion reasons, and the MVP arithmetic. All matched what is written here.

**A note on who appears here.** Only people whose work is tracked have rows. Board administration is done by a non-contributor, and their actions are reported without naming the actor. Commits under the project owner's identity on `beevia-mobile` are not a row.

**Nothing was executed from any sub-repo.** No `npm`, `node`, `flutter` or build step ran. No repository was reset, rebased or cleaned, and no sub-repo file was edited. The sync's `--ff-only` limit was not overridden. Beyond the sync's own `fetch` and fast-forward, the only git operations were `fetch`, `ls-remote`, `git archive`, and read-only `log`/`diff`/`show`/`grep`/`ls-tree`. Nothing was committed, pushed or deployed.

**Files changed this cycle:** this report (completed in the 19:45 UTC pass), `web-report/2026-12-04.html`, `web-report/index.html`, `openapi.yaml`, `openapi.admin.yaml`, `openapi.proposed.yaml`, `api-rfc.md`, `admin-api-rfc.md`, `suggestions.md`, and four new export files (`sprint-board-exports/beevia-sprint-board-2026-12-04.csv`, `beevia-activity-2026-12-04.json`, and the two `admin/` counterparts).

**Degraded inputs.**

- **Ten days without an edition.** No exports exist for 25 Nov to 3 Dec. For the boards the gap hides nothing, since the audit trails are complete and empty. For code, everything is in git; what is lost is the day-by-day reading, so nine PRs were read in one pass.
- **The 24 Nov scratch export of 1002 was not kept,** so 1002 was compared through its audit trail, its counts and its `Last Modified` dates and not file against file.
- **`ZOHO_SPRINT_FILTER` is still `08-01`.** The in-repo main export is a frozen closed sprint, and the audit's `SINCE` block compares two identical snapshots. All 1002 figures come from the scratch export, which is outside the repository and is not kept.
- **The default `python3` has no PyYAML**, so `audit.py` exits 2 when run exactly as the skill documents. Both audits ran through `uv run --no-project --with pyyaml`.
- **Three repositories remain unsynced.** `beevia-api`, `beevia-admin-api` and `beevia-db-schema` are `diverged`. Every backend claim is made against `origin/main` through the shadow.
- **Most of the morning's code reading was delegated and summarised**, and which model those readers ran on is not recorded in any artifact. The points this report leads with were re-checked against the code, again in the completion pass (step 8) without delegation; the long tail in `suggestions.md` §4.22 was not re-read line by line, and each point there names the file it rests on.
- **The export's "Epic … FIELD_MAP gap" warning appeared on the runs.** It is a sampling artefact recorded on 17 Sep, not a missing column.
- **GitHub PR metadata, reviews, settings, CI results, build uploads and deploy state cannot be seen from here.** PR numbers and merge times come from merge commits and pull refs.
- **The W41 and W42 rows of the weekly trend are carried, not recomputed.** A fresh 0902 export holds 8 items.
- **The item-to-code mapping for the 24 REVIEW/QA leaves was carried** (backend from 11 Nov, mobile from 10 Nov).

**Window.** Code and boards: 24 Nov 15:02 UTC → 4 Dec 15:52 UTC; ages and day counts are computed at that cut-off. The 19:45 UTC recheck found no board action and no new commit after it, so no figure changes. All `actiontime` and board figures are in UTC. `git log` timestamps were converted from their local offsets.
