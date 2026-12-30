# equinox. rule history

The reasons and history behind the rules in `operating-manual.md`. The manual has the rules in force; this file
says why each is as it is, what was built from the decision list, and which rules were retired. Text moved from the
manual is kept word for word.

---

## 21 Oct 2026: the manual split, and wording aligned
*Gitesh, 21 Oct (document review, items 6 and 9, option A each).* The manual now holds the rules in force only; their
reasons, the built decision items and the retired rules moved here word for word. A rule change replaces the old
sentence in the manual and logs it here. A document check runs first every Saturday (§7) · why: stale copies of the
rules in the playbook, the project files and memory led to the 21 Oct contradictions.
Wording aligned in the split, no rule changed:
- "Decided, not yet built" no longer lists profit per aircraft hour, built 17 Oct (§3).
- §7: the evening capture also runs the world scan when one is due (it had said "nothing else").
- §4: until 31 Oct the new-routes-only rule wins over §1 and §3's frequency rules.
- §3: the A350 where range demands it, or on trunks where the A350-900 sells out, as the default line says.
- The E190-E2 note, the cabin charge check and the weekly report's three competitors were built 21 Oct (written as 22 Oct).
- §4: the Saturday 12-hour list and Tails' 10-hour mark are flags, not floors.
- §4: service codes by distance written in (Gitesh, 21 Oct, option A); they had been in the planner's `service_profiles`
  and the playbook since 10 Oct, with no line in the manual.
- The playbook gives steps only and points here for every rule (Gitesh, 21 Oct, item 7, option A).

## Why each rule is as it is

### The manual's opening line (before the split, 21 Oct)
Every rule in force for the equinox. group, with the date it started and why. Decision #4, 8 Oct 2026.

### How to use it (wording before the split, 21 Oct)
- This manual is the rulebook. Where it and memory disagree, **the manual wins**; memory is background only.
- When a rule changes in any chat, that chat updates this file (and the copy in the Equinox project's files) **in the
  same turn**, and moves the old rule to *Retired rules* at the bottom with the date it ended.
- Rule changes Gitesh agrees in chat are committed directly. Code changes still go through pull requests.
- Numbers that change often (fare levels, cabins, bank times, interline status) live in the planner;
  this manual says where. Foundation decisions are logged in `decisions.md`.
- `playbook.md`, the handover guide, puts these rules in the order we use them (the growth loop, daily, Saturday,
  monthly, every check and what to do when one fails). Where it and
  this manual differ, the manual wins and the playbook is corrected in the same turn.

### equinox. closed: 30 Dec
*Gitesh, 30 Dec 2026, 00:20 Chicago time (Main chat): "lets shut this down", then option B of three (A pause and keep
everything, B close it for good, C something smaller; the Main chat recommended A first, as B could follow).* The
manual gained its closing lines under the title; no sentence was replaced, and the rules are left as they stood · why:
he gave no reason beyond those words. What came before: the game put every page behind sign-in and changed its look in
late November, the salaries page stopped reading on 27 Nov, he asked on 2 Dec to play hands off with only high-level
decisions, and nothing was ordered or filed after 5 Nov. Done the same day: the unattended capture, the nightly backup
and the nightly rehearsal switched off, after one final backup whose restore was proven (release `backup-2026-12` in
`equinox-backups`). The closing note is `docs/handovers/2026-12-30-main.md`.

### One fare-ladder step and cap for every airline again: decided 22 Nov
*Gitesh, 22 Nov (Main chat, on to-do 220, "ask Gitesh whether he wants a faster fare ladder"): "i think we should move
pan am and china eastern back to normal speeds as well", then option B of three (A the normal step and their cap kept,
B fully normal: step 5 and cap 20 points, C leave as is). So no faster ladder for anyone, and Pan Am and China Eastern
lose their own step and cap. He gave no reason beyond those words. The Main chat's brief
(`docs/briefs/2026-11-22-fare-ladder-one-speed.md`) recommended C on the one piece of evidence there was: the
Scheduling note of 4 Nov, that the 26 Oct step-ups (5 to 7 points) kept loads at 99 to 100% and raised profit a flight
by 7 to 11%.* Sentences changed, word for word:
- the up line read: "**up 5 points** (Pan Am and China Eastern 7) when every flight sold out (at least 5 departures
  that way in the 7 days), then that direction holds the next Saturday (`settings.fare_ladder_up_hold_weeks`, 1);"
- the down line read: "**down 5 points** (Pan Am and China Eastern 7) when under 90% sold out, then that direction
  holds for 2 weeks before climbing again."
- the cap read: "**For now it goes at most 20 points above launch** (120%, Ryanair 105%; **Pan Am and China Eastern
  28 points, 128%**, since 22 Oct); the cap is lifted only once loads and image show it's safe, and the fares script's
  limit (below) moves in the same rule change when the cap or floor would reach it (a check turns red until it does).
  Their step and cap are their own `settings` rows."
- the planner guide read: "goes **up** a step (5 points; Pan Am and China Eastern 7, manual §5)".

The `settings` rows removed on 22 Nov, so both airlines read the world's rows (step 5, cap 20): Pan Am's and China
Eastern's `fare_ladder_step_pts` (7) and `fare_ladder_cap_pts` (28), all four since 22 Oct (why they were set: below,
§5, "Pan Am's step 7 points" and "China Eastern given the same step"). Nothing was stranded: on 22 Nov almost every
direction of the two stood at 107% (167 of 170 and 240 of 246 in the fare plan's latest rows), none above 120%; from
107% the next steps are 112%, 117% and 120%. The fares script's limit stays at 55% to 135%.

### Salaries stored, and the salary table: 16 Nov
*Gitesh, 15 Nov (Main chat; brief `docs/briefs/2026-11-15-salaries-unattended.md`, Outcome: "Capture sets the salaries
like it normally does but stores what the salary [is] for each employee for each airline. The capture also reads the
average salaries from country page. Then we have a table or something which compares both and if numbers differ by
[more] than 1% on either direction it [shows] in the [planner]"; our salary against the country page's average plus 5%;
no lowering by the capture yet, "A1"), and 16 Nov (the spec's choices, 08:59 to 09:04 India time: the table on Systems
with one Today item, A; the unattended run reads and stores, never sets, B; next week's salary compared and no-staff
positions never flagged, A; Ryanair's country Ireland; spec `docs/specs/2026-11-16-salary-table.md`, to-do 245) · why:
nothing showed where each salary stood against the average, so neither the capture's raises nor a salary above target
could be checked; the capture still doesn't lower, because our staff are part of each country's average and always
moving to the average plus 5% feeds itself where we are a big employer.* Two sentences changed, word for word.
§7's salary rule read "A salary page that doesn't read is said in the panel and skipped: it never stops the capture or
counts as a failed page. Nothing about salaries is stored. There is no separate salary script." and now says what each
capture that reads salaries stores, that the planner's salary table flags a position more than
`settings.salary_flag_pct` (1%) off its target (no-staff positions never), and that Gitesh lowers by hand.
§7's capture paragraph read "…for its key it never sets salaries (`settings.unattended_salaries`, false;
`unattended_scan` and `unattended_market` true) and is refused by the fares and the aircraft evaluation." and now adds
that it reads and stores them for the salary table (`settings.unattended_salary_read`, true).

### The scripts update themselves on the Mac, and the fares script has its own limit: 15 Nov
*Gitesh, 15 Nov (Main chat; to-do 247, option B of two, "the scripts update themselves"; the limit from to-do 218 step
3, option B; the spec's choices decided 08:46 to 08:51 India time; spec `docs/specs/2026-11-15-self-updating-scripts.md`)
· why: the capture reached version 1.16 in about five weeks, each a paste with the key on the Mac and the iPhone, and an
old copy left on a device ran old code on his own presses (salaries, Apply fare plan). He moves to Tampermonkey on the
Mac ("Tampermonkey worked ok with our scripts on windows"), whose automatic installation takes each version by itself,
with a guard as the net; no scripts on the iPhone ("I'll only do it on Mac since captures run automatically anyways").
The limit is a last check that doesn't trust the ladder: just outside what it can produce today (floor 60%; cap 120%,
Pan Am and China Eastern 128%).* Three sentences changed, word for word.
§7 read "**Gitesh's own press** works as before and is what sets salaries (below);" and now says his press is on his
Mac only, in Tampermonkey, and that the scripts there (the capture, the fares and, Gitesh 15 Nov 09:09 India time, "Yes
it should be the same method no ?", the aircraft evaluation) update themselves from `main`, keep the key in
Tampermonkey's storage and stop when out of date.
§5's fares paragraph read "…and stops at the first problem, saying which change and why; run again, it reads only
what's still unseen." and now adds the limit (`settings.fares_script_min_pct` 55, `fares_script_max_pct` 135) before
"run again".
§5's cap read "…the cap is lifted only once loads and image show it's safe." and now adds that the fares script's limit
moves in the same rule change when the cap or floor would reach it (`database/tests/fares_script_limit_test.sql` turns
red until it does).

### Statement lines kept 3 days, the scheduler's log 7: 19 Nov
*Gitesh, 19 Nov, 16:34 India time (Main chat, brief `docs/briefs/2026-11-18-database-growth.md`: "keep statement lines
3 days, trim the scheduler's log, then compact once", the brief's B + D with A once, to-do 252's option C; spec
`docs/specs/2026-11-19-statement-keep.md`) · why: the database was 246.8 MB (amber 245, trigger 350); the statement's
primary-key index was 30.4 MB against an 18 MB table of about 110,000 lines and grew 1.9 MB in a day, with about 10,300
lines a day coming in; the scheduler's log had 11,757 rows and nothing trimmed it. Nothing reads a line once it is in
`game_flights` or `game_payments`, so 3 days loses nothing any screen, report or job reads; the raw pages keep 14 days
and the backups 30. Given up: re-linking a flight's money from the table after 3 days.* One sentence of §7's *The
clean-ups* replaced, word for word: "Statement lines older than 14 days are deleted only while
`settings.statement_cleanup_enabled` is true, and only once every one is in `game_flights` or `game_payments`.
Switched on 5 Nov, after the Building chat checked the per-flight backfill on live (every line older than 14 days was
in one of them)." It now reads 3 days from `settings.statement_keep_days` and adds the scheduler's log, 7 days from
`settings.cron_log_keep_days`. The note's last sentence adds "and the days used". Built in to-do 252.

### The world scans' connections and summaries cleaned after 14 days: 15 Nov
*Gitesh, 15 Nov (Main chat, brief `docs/briefs/2026-11-15-scan-connections-growth.md`, option C of four: A leave as is,
B the monthly archive thins the summaries, C a nightly clean-up, D store less; spec `docs/specs/2026-11-15-scan-cleanup.md`)
· why: each evening's scan added about 3 MB to these three tables, with the database at 218 MB and 350 MB bringing the
paid-plan brief (§1). Nothing reads their history beyond the latest scan and the week-before scan, so after 14 days
only the week's kept scan's summaries are worth keeping, as `scan_pair_airlines` already does for rivals by pair. On
the brief's model the database stays under 350 MB through March.* Two sentences changed in §7, word for word. *The
clean-ups* ended "…Switched on 5 Nov, after the Building chat checked the per-flight backfill on live (every line older
than 14 days was in one of them)." and now goes on with the world scans' clean-up (14 days, `settings.scan_keep_days`).
*The monthly archive* read "The daily history (`airline_days`, `route_days`) and the scan summaries stay for good, and
so do each week's rivals by pair:" and now keeps for good only the week's kept scan's summaries. The archive's list is
unchanged: it still names the connection detail, which the clean-up now empties first. Built in to-do 240.

### The newsroom roundups by a scheduled task: kept 15 Nov
*Gitesh, 15 Nov (Main chat), after the first six went out on Sat 14 Nov, 03:44 UTC: "keep it with the fix".* On trial
since 11 Nov (to-do 227). §8's *What the newsroom posts* read, word for word: "one roundup per airline each Saturday,
covering its new routes and extra flights since the last one (Saturday review chat). No post for an airline with
nothing new. No posts for new aircraft." §7's Saturday list had the step "one newsroom roundup per airline of its new
routes and extra flights (§8);", and §1's chat table gave the Saturday review "the airlines' newsroom roundups". The
task now writes and publishes them, §7 has a line of its own for it, and the Saturday list and the chat table no longer
name them · why: the Saturday work was done on a Saturday once in five weeks (below), and the roundups waited with it.
The first six passed the newsroom rule, and all 33 new routes they named were flying (first flights 4 to 11 Nov,
`game_flights`; the extra flights they named were not checked). The fix: two headlines overclaimed. "Pan Am opens
Dallas-Fort Worth with six new routes" had three of the six from Dallas, and "Kingfisher opens Kolkata and Hyderabad
with 10 new routes" had six of the ten from those two; Pan Am had flown to Dallas since 17 Oct and Kingfisher to both
cities since 7 Oct, so each was new only as a base. §8 now says a headline's number counts only the routes from the
city it names, and that a city already flown to is never "opened". The task's prompt says the same, and asks for
wording that varies between airlines and weeks (all six followed one pattern). The task runs on Sonnet 5.5 (its own
setting, read on 15 Nov), not on the model of the chat that made it, as the 11 Nov handover said.

### A failed nightly rehearsal shows on Today: 15 Nov
*Gitesh, 15 Nov (Main chat, brief `docs/briefs/2026-11-15-nightly-rehearsal-failure.md`, option B of three: A leave as
is, B a failed night shows on Today, C start it from the database too; spec `docs/specs/2026-11-15-rehearsal-on-today.md`)
· why: a failed night reached only GitHub's email, which can be missed, while manual §7 says every job writes a row to
`job_runs` and Today warns when any job's last run failed. The timer stays GitHub's (to-do 234 step 11: late but
daily). The database reads the result from GitHub's public API every hour, so Gitesh adds no key and nobody can post a
result.* Three sentences were replaced, word for word. In §1 *Automatic checks*: "Every night the whole rehearsal, every
part, runs on `main` on the latest backup, and GitHub emails when it fails. *(since 11 Nov; history: rule-history.md)*"
In §7 *Every job writes a row to `job_runs`*: "the month's archive hasn't run by the 3rd, or any job's last run failed.
*(since 11 Oct; history: rule-history.md)*" became the same with "the nightly database rehearsal on `main` has no result
for 36 hours" before "or any job's last run failed" (36 hours: the timer starts it 6 to 9 hours late, so a day's
variation never warns, and a missed night does). In §7 *The Systems board*: "the clean-ups, the world scan's age" became
the same with the nightly rehearsal's line between them. Built in to-do 239.

### The glass look for everyone, its checks in their final form: 12 Nov
*Gitesh, 11 Nov (Main chat, brief `docs/briefs/2026-11-11-glass-look.md`, decision 1, option A: the last step switches
the look on for everyone and removes the old one; spec `docs/specs/2026-11-11-glass-look.md`, step 6) · why: with one
look there is no switch to run the screens with, and every colour is a named one, so the ceiling becomes a rule.* In §1
*Automatic checks* two clauses were replaced, word for word: "the planner's glass look, its text against the glass over
the brightest part of each backdrop picture, and its typed-in colours never more than their ceiling *(since 11 Nov;
history: rule-history.md)*;" became "the planner's glass look, its text against the glass over the brightest part of
each backdrop picture, and no colour typed into the planner outside its named colours but the globe's and the network
map's *(since 11 Nov, final since 12 Nov; history: rule-history.md)*;"; and "open every screen at a frozen moment at
1280 and 380 px wide with no errors and no sideways scroll, and again at 1280 and 380 px with the glass look's switch on
(its period, the airline rail and every screen's link in the header checked; *since 11 Nov; history:
rule-history.md*), and save through every" became "open every screen at a frozen moment at 1280 and 380 px wide, in the
glass look, with no errors and no sideways scroll (its period, the airline rail and every screen's link in the header
checked, and an address naming an airline opening it where the rail picks one; *since 11 Nov, one run since 12 Nov;
history: rule-history.md*), and save through every". Built in the glass look's step 6 (to-do 225).

### The glass look's checks: 11 Nov
*Gitesh, 11 Nov (Main chat, brief `docs/briefs/2026-11-11-glass-look.md`, decisions 1 and 2, option A each; spec
`docs/specs/2026-11-11-glass-look.md`, step 1) · why: the glass look is built behind a switch in six pull requests, so
every screen must still open with it off and on; text must keep 4.5:1 against the glass on every backdrop, the light Day
one included; and each step replaces typed-in colours with named ones, so their count must only fall.* In §1 *Automatic
checks* two clauses were replaced, word for word: "the planner's screen figures (Home, Tails, the planning library's
schedule checks) on a dated sample against saved answers; the planning library's cases" became the same with the glass
look's two checks after the saved answers; and "open every screen at a frozen moment at 1280 and 380 px wide with no
errors and no sideways scroll, and save through every kind of save" became the same with the second, glass, run at 1280
and 380 px before "and save". Built in the glass look's step 1 (to-do 225).

### The database rehearsal runs only what a change can affect, and every night on main: 11 Nov
*Gitesh, 11 Nov (Main chat, brief `docs/briefs/2026-11-11-faster-checks.md`, option E of five: A leave as is, B only the
parts a change can affect, C B with the slow parts side by side, D B with the whole rehearsal every night on `main`, E C
and D together, in two pull requests) · why: "I heard from a software engineer friend that they dont run all these
database rehearsel and stuff and do different type of testing that is much much faster". Measured on four runs of 11
Nov: 20 to 31 minutes on every pull request, documents ones included, half of it database tests that a planner change
can't affect; the glass look's six look-only pull requests were waiting on it. Built in E's first pull request (to-do
233); the side by side split is the second.* In §1 *Automatic checks* this sentence was replaced, word for word: "When
the database, the planner or the library changes, the *Database rehearsal* also generates the planner's types again from
the copy (they must match the committed `app/planner/src/db/types.ts`), has the planner sign in, read and save on the
copy, open every screen at a frozen moment at 1280 and 380 px wide with no errors and no sideways scroll, and save
through every kind of save each screen has, each checked against the rows recorded for it; reads a saved evening of each
capture page kind and replays every kept capture page, each evening judged ok (#21); and when there are database
changes, it backs the copy up and restores it as the nightly job does." The new wording also names the airline briefing
and the map's guide, which the rehearsal has run since #24 without the manual saying so; no rule changed by that. The
nightly run's sentence is new; where a failed night shows is GitHub's failure email for now, since a row in `job_runs`
(§7) would need a new key in this repository.

### The planner's figures stored after every capture: built 11 Nov (#150, #151)
*Built by the Building chat with Gitesh's go-ahead to build and merge without checking in (11 Nov: "Start building and
merging when done. Don't disturb and complete."). #150, the database, applied to live at 10:52 UTC: the first set, 87
figures in 31.4 s, every stored answer equal to the live function; all 419 route pages stored within the hour. #151, the
planner: on the rehearsal's copy the first opening took 2.3 s and screen changes 0.04 to 0.87 s, with no stored figure
asked of the database after the landing page.* The item moved from *Decided, not yet built* into §1 (the planner reads
stored figures) and §7 (the job). The item as it stood, word for word: "**The planner's figures stored after every capture (decided 11 Nov, to-do 223):** after each capture (the unattended runs and Gitesh's press) the database works every figure out once and stores it; opening the planner shows a landing page while it loads them all, and then no screen asks the database to work anything out until the next capture. **While a capture runs and until its new answers are stored and loaded, the planner shows the landing page** (about 3 minutes at the 09:30 UTC run, about 8 with the world scan, up to about 20 with the market pages), never for good: a run that stalls or a refresh that fails lets the planner open on the last answers. A save that changes figures still updates its board at once. Until it's built, the planner works its figures out on each screen as now. *(brief `docs/briefs/2026-11-11-instant-planner.md`, option B; history: rule-history.md)*"

### The planner's figures stored after every capture: decided 11 Nov
*Gitesh, 11 Nov (Building chat, brief `docs/briefs/2026-11-11-instant-planner.md`, option B of four: A the landing page
only while the new answers load, B for the whole capture, C everything loaded live at opening, D only the duplicate
fetches fixed) · why: "I just want it to be superfast when actually using it" (Audit chat, to-do 223). Every figure was
worked out each time a screen asked, a screen sent 30 to 50 requests at once, and on 11 Nov 16 calls failed in one
minute; a full refresh measured 30.1 s. B over the recommended A: the planner is shut while a capture reads, as he first
asked ("a landing page after a capture while it's still reading / calculating").* New item in *Decided, not yet built*;
no rule replaced.

### The Main chat trial extended to 28 Nov: 18 Nov
*Gitesh, 18 Nov (Main chat, to-do 229; option B of three: A keep it and make it the rule, B keep it and judge again on
28 Nov, C back to three chats): "Usage looks fine but still b".* §1's trial line began, word for word: "**On trial from
11 Nov, judged on 18 Nov** (brief `docs/briefs/2026-11-11-main-chat.md`; to-do 229): one **Main**"; it now says judged
on 28 Nov, to-do 251. Nothing else in §1 changed: "Opus for everything" and the three chats still stand until the trial
is judged · why: from 11 to 18 Nov the Main chat carried building only. No scheduling job and
no Saturday review ran through it, and Fable as a scheduling worker's model is still untested, so two of the three kinds
of work it is meant to carry had not been seen. The week's four things, as told to him: he opened another chat once
(11 Nov); nothing was lost between jobs, with three slips (the scan clean-up's two tests that pass only on some dates,
fixed in #166 and #167; a worker standing still for three hours; the capture key not copied before the old scripts were
removed); the workers used about 1.8 million tokens, all on Opus, and his plan's usage looked fine to him; and each Main
chat was long after three to four days.

### One Main chat with workers: on trial from 11 Nov
*Gitesh, 11 Nov (Audit chat): "Rather than me having separate conversations with 3 chats. I was thinking we have a
main chat with fable and other chats which do the actual work on opus but so decision making stay with main."* Brief:
`docs/briefs/2026-11-11-main-chat.md`, option B. Nothing in §1 is replaced yet: a dated trial line sits under *One chat
per kind of work*, and "Opus for everything" and the three chats stand until the trial is judged on 18 Nov (to-do 229)
· why: Gitesh carried things between the chats, each chat read the rulebook before it started, and the Building chat
already gave its builds to helpers. On Fable: "We stopped using fable before because of usage because we were building
everything fresh. I know we are still rebuilding again but i have s few resets now." Added the same day: "i think new
schedules should come from fable too", so a scheduling job goes to a worker on Fable, and builds and review jobs to
workers on Opus. If it is kept, §1's *One chat per
kind of work* and *Opus for everything*, the project instructions and the handover notes are rewritten then, with
their old wording logged here. If not, the trial line comes out.

### The fare plan first and on its own: decided 11 Nov
*Gitesh, 11 Nov (Audit chat, on the Saturday routine: "Yes").* §7's Saturday list began, word for word: "first, the
document check (about 5 minutes)", and its last bullet began: "the weekly review together: the fare ladder's moves
(§5), aircraft under 12 block hours a day (§4), orders and hubs first". The fare plan now leads the list as a step of
its own, the document check follows it, and the weekly review no longer names it · why: the fare plan sat fifth in a
morning's work, so it waited whenever the session slipped. In five weeks the Saturday work was done on a Saturday once.
The plan was put on two days late on 26 Oct and on 2 Nov, and not at all for 7 Nov: on 11 Nov the ladder listed 157
changes across the six airlines. Fares are the part that earns: the 26 Oct step-ups kept loads at 99 to 100% and
raised profit a flight by 7 to 11%. Putting the plan on took 20 minutes on 2 Nov. Set aside: the report, newsroom and
connection audit every two weeks (the audit's option C), because Gitesh wants the report weekly, written from scratch
(below), and the newsroom roundups are on trial as a scheduled task (to-do 227).

### The weekly report written from scratch each week: decided 11 Nov
*Gitesh, 11 Nov (Audit chat, on the Saturday routine): "In the reports they feel very mechanical right now due to
everything being in the same format and same tables. I think you should just write one from scratch every week based
on what's important for that week."* §7's bullet, word for word, was: "the weekly report: a PDF briefing written for a
CEO, no fixed template. It covers competition by market (for the group and each airline), risks, opportunities, our
plan and progress, route profit, growth signals and fare-plan results (Performance's Fare results board, from
`fare_results()`), each airline's net cash a day (flight profit less leases and salaries) against the price of one
aircraft, the pace towards an aircraft a day per airline, and each of our airlines against its three biggest
competitors: the three outside airlines with the most weekly departures on its own city pairs in the latest scan, each
with its size and growth against the week-before scan beside our airline's, read from `competition()` (its
`competitors` and `self`, in the figures the report pulls; the scans run every evening, so growth is against the
week-before scan, not the previous one). It is the only investor report: on the first Saturday of the month it adds a
page on the month just ended (month-on-month figures and the month's decisions). *(since 5–8 Oct; history:
rule-history.md)*" · why: the rule already said no fixed template, but its list of what the report covers had become
the template. `scripts/report/build.py` lays out the same ten sections and tables every week and leaves slots for the
week's words (`notes.json`). On 2 Nov Gitesh had called that report "ok for now but way too much tables and data". The
list stays, as what a report may draw on. To-do 219 (offer a report with fewer tables) is replaced by to-do 226: what
becomes of the builder.

### The To-do board as the one list of open work: decided 11 Nov
*Gitesh, 11 Nov (Audit chat: the audit's "one backlog", option B of four).* §1's bullet, word for word, was:
"**To-do board:** anything Gitesh needs to check or do goes on the planner's To-do board (on Today); Claude marks it
resolved when he reports back. *(since 30 Sep; on Today since 20 Oct)*" · why: open work sat in whichever handover note
found it. On 11 Nov the board held 8 open to-dos, and the Building, Review and Scheduling notes held about 15 more open
items with none. The Review chat noted the fare plan's double save on 2 Nov as "a planner fix for the Building chat",
in a note the Building chat doesn't read; the audit found it again on 10 Nov. Four of the Building chat's items had
been copied through five notes or more since 28 to 30 Oct. Every chat already reads the board when it starts.
Set aside: an owner on each to-do, with the board folding the chats' items away (option C, a small build; worth raising
only if the longer board bothers Gitesh), and a backlog file in the repository (option D: a second list, and more
reading for every chat). Moved across the same day: to-dos 211 to 221, and the three current handover notes point to
them. Dropped as settled: the Review note's database size (the statement table was rebuilt on 10 Nov) and its Ryanair
set-backs (the default price, #135; to-do 211 checks what is left); the shared pairs' limit of 6, which ends by itself
on 19 Nov (§2).

### The whole bank statement, judged on its parts together: built 10 Nov
*Gitesh, 10 Nov (Audit chat, part 1 of to-do 203; brief `docs/briefs/2026-11-10-unattended-capture.md`, "The 1,500"),
spec `docs/specs/2026-11-10-whole-statement.md` · why: the game shows the bank statement's whole last 24 hours (Ryanair's
ran to page 24 on 10 Nov), but the capture stopped at 15 pages, 1,500 lines. On 9 Nov Ryanair, Virgin and China Eastern
all stopped at exactly 1,500, so their oldest hours never reached the database: from 27 Oct to 8 Nov, 362 flights have
loads but no money (Ryanair 267, Virgin 45, China Eastern 39). One `capture_ingest()` call for 2,400 lines would come
near its 30 s limit, and the statement grows with every aircraft, so it goes in parts of at most 500 lines, cut between
minutes, and the database judges the run once, on its last part. The note says when the run's oldest line is more than
15 minutes after the airline's previous capture, because those hours can't be captured again; the verdict stays as it
is, since capturing again can't bring them back and Today already says when an evening is missed.* Built with the
spec's pull request (capture 1.16, migration 20261110010000). §7's page-check sentence replaced. Its statement part
before, word for word: "a bank statement is short with no lines, or below half the median of the airline's recent
nights (`capture_statement_min_share`);"

### The unattended capture built and running: 11 Nov
*Built in `Equinox` #146 and `equinox-backups` #8; set up by Gitesh on 11 Nov (its key, the game sign-in and the GitHub
token); first run 05:54 UTC, 11 Nov: six airlines all good in 2 min 10 s, and Gitesh's Safari stayed signed in on the
airline he had open.* The *Decided, not yet built* entry went, and §7's first bullet, word for word, was: "**Every
evening:** Gitesh presses "Capture all airlines" in the game. It captures loads, finances and payments straight into the
tables, then runs the world scan when one is due (below) (`game_flights` and the rest); a day's loads count as complete
once every active airline has been captured for it. Loads are typed in by hand (Systems → Manual entry) only if a
capture fails."

### The unattended capture twice a day, with the world scan and the market pages: decided 10 Nov
*Gitesh, 10 Nov evening (Building chat, on the spec `docs/specs/2026-11-10-unattended-capture.md`): "Why cant this one do
the scan and market pages alteast? I think twice a day is ok", then "b" (brief
`docs/briefs/2026-11-10-unattended-capture-scope.md`) · why: the first brief kept the unattended run to our own pages
only to keep it small, not because the job couldn't do more. Twice a day still leaves 12 hours to capture again after a
failed run, the scan and market pages read no page his press doesn't read now, and the job's GitHub minutes stay about
550 of the private repository's 2,000. Salaries stay with his press (a setting) until the salary step has been seen
working.* The *Decided, not yet built* entry as it stood, word for word: "**The unattended capture (§7, decided
10 Nov):** a GitHub job in `equinox-backups` runs the capture every 6 hours with its own capture key, reading only (no
salaries, no world scan, no market pages), each run started by the database's scheduler and not by GitHub's timer.
Brief `docs/briefs/2026-11-10-unattended-capture.md`, option C. **Until it's built, Gitesh's own press is the only
capture and §7's every evening stands as it is.** Once built, his press stays for the world scan, the market pages and
the salaries."

### The unattended capture: decided 10 Nov
*Gitesh, 10 Nov (Audit chat, brief `docs/briefs/2026-11-10-unattended-capture.md`, option C): "I love C. But i think it
deserves a deeper look into why scheduled jobs are running late", then "Yes" to C with its runs started by the
database's scheduler · why: the game keeps the loads and the bank statement for 24 hours only (#21's brief assumed 3
days for the money), so one capture a day has no slack. (The capture script also stopped at 15 pages of the statement, 1,500
lines, which Ryanair fills in 16 hours; first taken for the game's limit, it is the script's own: Gitesh checked on
10 Nov that Ryanair's statement runs to page 24. The same build lifts it.) 5 to 7 Nov went uncaptured (about 2,700 flights with no loads and no money), and from 27 Oct to
8 Nov 362 captured flights have loads but no money, 267 of them Ryanair's. GitHub's own timer started the nightly
backup 4.3 to 10.2 hours late on every one of 32 nights since 9 Oct (its run history), while runs started any other
way began at once and the database's scheduler was never more than a quarter of a second late, so the database
starts the runs.* New item in *Decided, not yet built*; §7's sentence is replaced when it's built. It changes two
foundation decisions (`decisions.md`): #21's "no alert outside the planner" (GitHub emails a failed run) and #22's
"nothing new on a schedule". §7's sentence as it stands, word for word: "**Every evening:** Gitesh presses "Capture all
airlines" in the game. It captures loads, finances and payments straight into the tables, then runs the world scan
when one is due (below) (`game_flights` and the rest); a day's loads count as complete once every active airline has
been captured for it."

### The second jump under launch needs the load cut-off: decided 2 Nov
*Gitesh, 2 Nov (Review chat): "that should also have the 80% cut-off" · why: since 26 Oct the second jump (80% to 60%)
reads only the sold-out share, so a cabin nearly full but not selling out every flight still drops to 60%. KUL–TRV's
business cabin, 89–94% full at 80% but sold out on 4 of 6 and 5 of 7, would have jumped on 13 Nov. The first jump has
always needed under 80% full; the 60% step now needs the same.* New item in *Decided, not yet built*; §5's sentence is
replaced when it's built. The old load test for the step at 80%, `fare_under_launch_decide_load_pct` (60), has not been
read since 26 Oct and is not what this decision brings back. §5's sentence as it stands, word for word: "Then the
ladder judges it on its loads like any direction: sold out, it climbs a step (and holds the next Saturday), on through
launch to the cap; 90–99% sold out, it holds; under 90% sold out, it **jumps to 60%** and holds 2 weeks the same way."
Built 2 Nov (#132, migration 20261102240000): `private.fig_fare_ladder()` judges a cabin due at a jump level on its last 14 days since the jump (`under_launch.judged_load`); 80% full or more holds ("... but 88% full over 14 days: holds at 80%, judged again next Saturday"). §5's sentence replaced. The item as it stood in *Decided, not yet built*: "- **The second jump under launch needs the same load cut-off as the first** (§5, decided 2 Nov, Gitesh): after its 2 weeks at 80% (Ryanair 75%), a cabin jumps to 60% only when it is under 90% sold out **and** averaging under 80% full (`fare_under_launch_load_pct`) over the 14 days since the captures saw the jump; under 90% sold out but 80% full or more, it holds at 80% and is judged again the next Saturday. At 60% the cut-or-keep test is unchanged. Until it's built, the planner still jumps a cabin under 90% sold out to 60% whatever its loads: check each 80%-to-60% jump's loads at the Saturday review and leave one 80% full or more off the fare plan. *(since 2 Nov; history: rule-history.md)*"

### The fare ladder measured against the game's default price: decided 4 Nov
*Gitesh, 4 Nov (Scheduling chat), spec `docs/specs/2026-11-04-fare-default-from-market.md` · why: see §5, "The fare
ladder, every Saturday".* Built with the spec's pull request (capture 1.11, migration 20261104000000): the market pages
also keep each class's default and current price (`market_prices`), `default_prices()` gives them by route, direction
and cabin, and the fare ladder measures each direction against its default where read. §5's set-back sentence and §7's
market-pages line replaced. §7's line before, word for word: "It keeps the figures only (`market_reads`,
`market_fares`, `market_shares`, `market_weeks`: each airline's fares by class, the game's passenger share, our service
profile on the pair, the pair's weekly seats and price), and more than 10% of pages failed leaves the run unfinished,
as the scan. The route page, Competition (the game's share beside the scan's), the weekly report and the Systems
board's market line read them; nothing in the fare ladder or the openings does." (its opening read "(since 30 Oct,
capture 1.9)").

### Route profit's sold-out marks and the fare ladder: decided 30 Oct
*Gitesh, 30 Oct (Building chat, brief `docs/briefs/2026-10-30-route-profit-and-fare-ladder.md`, option B) · why: since
21 Oct the fare ladder raises every sold-out direction each Saturday, so route profit's "raise fares" repeated it and
"add a flight" read as "don't raise", two answers on price where the ladder gives the only one acted on. 315 of 344
routes sold out on 30 Oct. Holding fares on add-a-flight routes (option C) was set aside: about −5.5M a week per step
not taken on 164 routes waiting for aircraft.* New item in *Decided, not yet built*; §3's sentence is replaced when it's
built.
Built 30 Oct (#129, migration 20261031140000): route_profit()'s `raise` is `sold_out`, growth_signals()' `raise_fares` is
`sold_out`. §3's sentence before, word for word: "- **Add a flight or raise fares, by profit per aircraft hour:** a sold-out route is marked **add a flight** when its profit per aircraft hour is at or above its airline's middle route, and **raise fares** when it's below. An aircraft hour is the flight's block time plus the type's turnaround (`aircraft_types.min_turn_min`) and the turn margin (`settings.turn_margin_min`, 10 minutes): the hours the aircraft can't fly anything else. A route with no legs on record has no aircraft hours and is still compared by profit per flight. The fix, losing-money and cash rules don't change. Worked out by `route_profit()`, which gives each route's `aircraft_hours` and `profit_per_aircraft_hour`. *(since 17 Oct; history: rule-history.md)*" The item as it stood in *Decided, not yet built*: "- **Route profit shows the ladder's move, not its own "raise fares"** (§3, decided 30 Oct): a sold-out route below its airline's middle route per aircraft hour is marked **sold out · fares climbing**, with the fare ladder's move for each direction beside it, instead of **raise fares**; **add a flight** stays as it is. The fare ladder (§5) doesn't change. Until it's built, read route profit's "raise fares" as the ladder's job. *(since 30 Oct, brief `docs/briefs/2026-10-30-route-profit-and-fare-ladder.md`; history: rule-history.md)*"

### The market pages, once a week: decided 30 Oct
*Gitesh, 30 Oct (Building chat, brief `docs/briefs/2026-10-29-market-pages.md`, option C, run every 7 capture days
when due rather than on a fixed weekday, as the world scan) · why: the fare ladder moved on our own loads with no view
of rivals' fares, and Competition's share was worked out from the scan's departures; the game's Market Analysis page
gives both per pair and direction. Once a week matches the Saturday fare moves; raw pages (about 290 KB each) aren't
kept, to stay well under the 350 MB trigger.* New item in *Decided, not yet built*; no rule replaced. The same night
(Gitesh): the capture sets the page's listing filters itself instead of stopping; the item said before "checking the
page's filters (stopping if one differs) and never submitting a form".
Built 30 Oct (#122 capture 1.9 and the database, #123 the route page, the service check, Competition and the report): the
item moved to §7, with the weekly service check in §4. The item as it stood in *Decided, not yet built*, word for word:
"- **The market pages, once a week** (§7, decided 30 Oct): when the latest finished read is at least
  `settings.market_every_days` (7) capture days old, the evening capture also reads the game's Market Analysis page for
  both directions of every pair we fly (about 686 pages, 10 to 12 minutes), switching to each pair's airline first,
  setting the page's listing filters to our setup when one differs (never the Pricing or settings forms); it keeps the figures only (each
  airline's fares by class, the game's passenger share, the pair's weekly seats and price). The route page,
  Competition and the weekly report show rivals' fares and that share. Nothing in the fare ladder or the openings uses
  them. Until it's built, Competition's share stays the scan's. *(since 30 Oct, brief
  `docs/briefs/2026-10-29-market-pages.md`; history: rule-history.md)*"

### Long haul in 7-day lines: built 28 Oct (#118 to #121)
*Decided 27 Oct (Gitesh, option B) · why: beyond about 7,750 km a round trip with turns and maintenance takes more than
24 hours, so one aircraft can't fly the route daily and a pair gives only 6 a week; a 7-aircraft rotating line flies
every route daily at the same time and in the banks (players in Gander do the same: "7 planes for 5–6 routes daily").
Short and medium haul stay on 24-hour days (under 2% to gain). Built fully first because Gitesh wants nothing done by
hand.*
The item as it stood in *Decided, not yet built*, word for word: "- **Long haul in 7-day lines** (§4, decided 27 Oct): routes beyond about 7,750 km, whose round trip doesn't fit in a day (nearly every A321XLR route and every A350 route), fly in 7-day rotating lines of 7 aircraft of one type at one airline, each a day apart, so every route on the line flies daily at the same time. XLR lines first; A350 lines wait for the narrowbody-against-A350 question. Shorter routes keep the 24-hour day. Until it's built (spec `docs/specs/2026-10-27-long-haul-lines.md`), no routes beyond about 7,750 km are ordered. *(since 27 Oct, brief `docs/briefs/2026-10-27-long-haul-lines.md`; history: rule-history.md)*"
Built 28 Oct in four pull requests: #118 the line optimiser (`optimise-line`), the maintenance spacing on every card and
the card check across a line, with the settings `line_min_km`, `maintenance_max_gap_h` and `line_aircraft`; #119 the
lines in the planner (`plan_lines`, `plan_line_legs`, `plan_cards.line_id` and `line_day_offset`, Tails' slots and
Write the next card, each type's reach in `rules_input()`); #120 filing, Game check and the offset save day by day;
#121 the open lines on Today → Orders. The rule moved to §4, and "no routes beyond about 7,750 km are ordered" ended
with it. §4's maintenance rule before: "- **Maintenance at or above 100% is firm** (aim for 105%;
`settings.maintenance_min_pct` and `maintenance_target_pct`). *(since 28 Sep)*" The 40 hours · why (Gitesh, 27 Oct):
condition can fall below 50% with only one long stop a week (the first hand-built A350 line had a 78-hour stretch).
§3's "Order every evening" ended before with "Gitesh orders that evening. *(since 18 Oct; history: rule-history.md)*".

### Decided, not yet built

#### The default line's reach in the openings: built 28 Oct (#116)
The item as it stood, word for word: "- **The default line's reach in the openings** (§3, since 27 Oct): `competition()` reads each variant's reach from `aircraft_types.range_km` (updated 27 Oct) and the types each airline may buy, but its -900/-1000 cut-over is still fixed at 15,000 km in its code (now 14,200), and its note "or the E190-E2 if thin" on a 1-star city still names a type that's off the line. Until it's built, the Scheduling chat applies 14,200 km and ignores that note. *(since 27 Oct; history: rule-history.md)*" Built 28 Oct (pull request #116, to-do 178): the cut-over is the setting `a350_1000_from_km`, and the E190-E2 note is gone from `competition()`, the Competition screen and the briefing. The §3 sentence before: "The cut-over between the -900 and the -1000 is fixed in `competition()` (not yet a setting)."

#### Report PDFs stay in the database until a trigger
*Since 12 Oct · why (Gitesh): 1.5 MB today and about 50 MB a year; moving them now needs two new programs in Supabase and the backup copying private files, for no gain yet.*

#### Cloudflare's cache waits for a trigger
*Since 12 Oct · why (Gitesh): the call is small and the traffic light; splitting or caching it now gains nothing yet.*

#### A frequency taken away isn't tracked yet
From the built item "New frequencies and the fare ladder are built" (below, *Built from the decision list*).

### 1. How we work

#### Game changes are made in the planner at /planner/
The old planner, its way back at `/planner/old/` (which now goes to `/planner/`) and its code freeze went with the clean-up. *Since 14 Oct (#18, build pull requests 13 and 14) · why (Gitesh): the trial of the new planner passed ("all looks good"), and the clean-up was asked for the same day, so there is one planner, one way of saving and no copies to keep in step.*

#### Say first when something will take more than 5 minutes
*Since 12 Oct (Gitesh).*

#### One item at a time
*Since 7 Oct · why: keeps every build approved.*

#### Code changes are pull requests
*Since 8 Oct (decision #2) · why: the code's only copy was the live site, and a workspace reset wiped the working copy.*

*The new look's exception since 22 Oct (Gitesh: "keep merging if all is good") · why: the redesign runs in four steps over several days, and waiting for a "merge" between each added days for no review he needed beyond the checks and the screenshots. It ended with step 4: the four steps were merged on 22 Oct (#71 to #74), and the exception was taken out of the manual the same day.*

*The glass look's exception since 12 Nov (Gitesh, Main chat, with #154's checks running: "Keep building and merging
if you can? Can you get the entire planner done in like 6-7 hours?") · why: the glass look is six pull requests behind a
switch that is off for everyone until the last (brief `docs/briefs/2026-11-11-glass-look.md`, decision 1, option A), he
had seen step 1's preview ("Previews looks good"), and waiting for a "merge" between steps added hours for no review he
needed beyond the checks. Before it, every pull request needed his "merge" (#153 was merged on his word the same
morning). It ends with step 6, when the sentence comes out of the manual.*

*The glass look's exception ended with step 6's merge (12 Nov): its pull request took the sentence out of the manual.
The sentence was, word for word: "**The glass look's steps are the exception** (to-do 225; Gitesh, 12 Nov: "Keep
building and merging if you can"): the Main chat merges each of its pull requests (#154 and steps 3 to 6) without asking,
once every check is green and it reads right against the spec. It ends with step 6. *(since 12 Nov; history:
rule-history.md)*"*

#### Hosting
*Since 8 Oct (#7) · why: free, with unlimited deploys and previews; our own address survives any future change of host.*

#### The build
Served under `/app/` with its page at `/planner/` (since the switch, 14 Oct; `web/_redirects`). *Since 12 Oct (#18, build pull request 1) · why: the planner is a React app that has to be built; the checks run the same build.*

#### Supabase stays on the free plan
*Since 9 Oct (#17) · why: our own backups, #16's small database, daily activity and the local test copy already cover what the paid plan adds, and it's over the $10-a-month limit.*

#### Preview before live
*Since 9 Oct · why: the loads fix's two removed access rules were cancelled three times from the chat.* (On removals applied in Supabase's SQL editor.)

*Since 12 Oct · why: `planner_save()`, which only adds a function, was cancelled twice.* (On trying once more after "cancelled".)

*Since 8 Oct (#8) · why: previews used the live database, so testing one could save into the live planner; database changes were tried first on live.*

#### Automatic checks
The checks' dates: the fares userscript on the saved fares form and answer (since 21 Oct); the capture's world scan against `gscan.py` on the same saved pages (since 21 Oct).

*Since 14 Oct (the clean-up, build pull request 14) these replace the side by sides with the old planner.*

*Since 8 Oct (#9) · why: nothing ran by itself, and 9 of 11 tests couldn't run.*

#### Documentation stays current
*Since 8 Oct (#10) · why: nothing explained how the parts connect, so every new chat rediscovered it.*

*Each part's detail in its own file since 11 Nov (to-do 209; Gitesh, Audit chat, the reading load, option C) · why:
every Building chat and every build helper reads the map first, and it had grown to 155,000 characters (about 44,000
tokens), 98,000 of them the parts table, the Planner row alone 46,000. Each part's detail moved word for word to
`docs/map/<part>.md`, the map keeps a short row with a link, and `tests/map_size_test.py` caps it (70,000 characters,
1,200 a row). The map's line in the list was:* "the map, `docs/architecture.md` (and its project copy,
`claude/architecture.md`);"

#### A new table grants its own access
*Since 20 Oct · why (Gitesh, agreed): Supabase stops granting new tables to the Data API by default on 30 Oct; we already worked that way, but the rule wasn't written down.*

#### Big builds go to a fresh helper
*Since 8 Oct (#26) · why: the old Building chat lost detail as it filled; a clean memory per build fixes that with no extra steps.*

*No polling since 22 Oct (Gitesh: "stop the polling") · why: helpers checked the pull request's checks every minute or so while the database rehearsal ran (20–40 minutes a round), which used most of a build's Claude usage and time. Earlier wording: the helper "runs the checks and opens the pull request", and watched them until green. The checks themselves are unchanged.*

#### Data-only changes go straight in, to the tables
*Since 8 Oct (#2); to the tables since 10 Oct (#13, pull request 9); through `planner_save()` or plain SQL since 14 Oct (the clean-up removed `planner_item_put()` and `planner_item_delete()` with the adapter) · why: the planner reads and saves the tables directly.*

#### Rule numbers have one source
*Since 10 Oct (#13, pull request 9; design §11, choice 3); the old planner's copies in its code, and the cross-check that kept them in step, went with it on 14 Oct (the clean-up) · why: the same number lived in the manual, the planner and the scripts, and drifted (the connection buffer, 9 Oct).*

#### No one-week aircraft checks
*Since 15 Oct · why: Gitesh no longer wants them.*

#### Every decision gets the full brief
*Since 8 Oct (#5) · why: almost every decision spends cash or opportunity, so each deserves full attention.*

#### A new aircraft's routes get a full brief only when the choice is a real trade-off
*Since 16 Oct · why (Gitesh): a brief for every aircraft was heavy, and the real weighing was over new routes.*

#### No one can sign up
*Since 8 Oct (#11) · why: there will never be other staff; a stray account could read every route's profit.*

#### Test samples are the one exception
*Since 8 Oct (#9) · why: checks need fixed data to compare exact answers.*

#### One chat per kind of work
*Since 8 Oct (#3) · why: each chat keeps its own thread of context.*

### 2. Group strategy

#### Shared pairs in force
*Since 5 Nov (built in #137 and #138, Building chat; decided 4 Nov, Gitesh).* Until then the manual listed them under
*Decided, not yet built* ("**Until it's merged, one airline per city pair stands as before:** no joiner flies, and the
openings, the trunk month and the ladder work per airline"), §2 said "in force once built", §3 "on a shared pair, once
built, the owner comes first", §4 "A trunk between two airlines' bases is the owner's (§2's country rule) until shared
pairs are built; then its next flight goes to the owner…", §5 "(§2, once built)" and §7 "once built, the shared
pairs". Now in force with its settings, `join_pair()` and the Join this pair button. Why: the build merged and its
database changes are live (migrations `20261105000000`, `20261105010000`).

#### One airline per city pair
*Shared pairs decided 4 Nov (Gitesh, Scheduling chat, brief `docs/briefs/2026-11-04-shared-pairs.md`, option B with
Ryanair out: "I want b tomorrow i think. It seems like how a real consortium would operate"; in force once built, spec
`docs/specs/2026-11-05-shared-pairs.md`).* Earlier wording, unchanged until the build merges: "**One airline per city
pair.** No two of our airlines fly the same pair." · why: a consortium puts whichever partner's aircraft is free on a
shared trunk at one price. In the game which of our airlines flies a pair makes no difference to passengers (bookings
split by flight, which Gitesh confirmed; the handbook says interline transfers follow the same rules as an airline's
own), profit an aircraft hour was the same on cross trunks, own trunks and spokes (5–6.5k on 4 Nov), and cash can't
move between our holdings, so sharing shares access, not profit: the gain is both airlines' cash on a trunk, and later
somewhere to grow once a region stops selling out. Ryanair out (Gitesh: "Ryan will not fly virgins routes"): its
product and ladder (85% launch, 105% cap) don't match a Virgin pair.

*Since 21 Oct · why (Gitesh): applying the country rule literally removed 53 pairs no other airline could fly; they were restored the same night.* (On the base exception.)

*Since 23 and 26 Sep · why: our airlines shouldn't compete with each other.*

*US and Canada to China since 22 Oct (Gitesh, review chat, option C of three).* Where Pan Am has no base at either
end, the base exception would have given these pairs to China Eastern. The only record against that was the earlier
removal of Shanghai–Toronto, Vancouver and Detroit from China Eastern's list. The options were: A, keep them off for
good; B, give the 10 pairs the Chinese model airlines fly (Shanghai to Boston, Portland, Toronto, Vancouver, Atlanta,
Houston, Las Vegas and Detroit; Daxing to Portland and Vancouver) to China Eastern; C, Pan Am flies them as stations
once those are built · why C: US–China is Pan Am's flow, and China Eastern needs no widebodies before Shanghai's short
haul is full. Before, the manual said nothing about these pairs; the base exception sentence ended at "so no market
drops off the map."

#### Malaysia
*Since 29 Sep · why: long-haul would have no loads without the feed.*

*The long-haul trigger since 21 Oct (Gitesh, review chat): long-haul starts once every 4- and 5-star opening within the
A320neo's reach is flown. Asked whether that meant the A320neo alone (about 4,700 km) or the whole A320 family with the
A321XLR (about 6,900 km), he chose the A320neo. Before, the manual said only "build the Asian feeder network before
any long-haul", with no point at which feeder-first ended · why: base-case growth gives Malaysia about 58 more aircraft
by 31 Dec, more than its short and medium openings can take, so the end of feeder-first needed a test. On 21 Oct, 27
such openings were unflown (Bali and Taipei on a plan card). Openings beyond 4,708 km (Tokyo Narita, Melbourne, the
Gulf, Brisbane, Adelaide) count as long-haul for this rule. November's trunks keep their exception (§4).*

*9M-ABA's exception since 26 Oct (Gitesh, Scheduling chat, brief `docs/briefs/2026-10-26-malaysia-a321lr-dubai.md`,
option B of three: A keep the rule, B one route as an exception, C change the trigger).* Gitesh ordered an A321LR on
25 Oct; under the trigger it could fly only openings within 4,708 km, with 49 of them still unflown. Earlier wording:
"November's trunks (§4) are the one exception." · why: the aircraft was bought for its range; Dubai (5,548 km, no
rival) flies 15.5 hours a day with Pekanbaru, against 15.4 for Chengdu Tianfu and Guiyang under the rule. The trigger
itself is unchanged for every other aircraft.
Old wording: "**Malaysia:** make KUL a world transfer hub; build the Asian feeder network before any long-haul. **Long-haul starts
once every 4- and 5-star opening on Malaysia's route list within the A320neo's reach (the A320neo Heavy, 4,708 km,
§3) is flown.** November's trunks (§4) are the one exception. *(since 29 Sep; the trigger since 21 Oct; history:
rule-history.md)*"

#### No new airlines before January 2027
*Since 15 Oct (Gitesh).*

#### Bases
*Base roles from 29 Sep, Kingfisher from 2 Oct, holds from 5 Oct; Ryanair's Barcelona decided 14 Oct (brief `docs/briefs/2026-10-14-ryanair-order.md`); Ryanair's CDG and Amsterdam made focus in the data 15 Oct (Gitesh: none less important than another, point to point rather than hubs).*

#### Stations
*Decided 22 Oct (Gitesh, review chat) · why: Kingfisher's list now holds Inter Connect's network in Ellinikon (the
manual's scale model), about 214 of whose pairs touch none of our bases; every route on our lists is filed under a base
(`routes.hub_code`), so those pairs can't be listed. Gitesh: build it now, fly it after Delhi reaches 750 (hubs first
unchanged). Bases at secondary cities (Lucknow, Ahmedabad, Pune and others) stay a question for a full brief.*

*Every airline since the same day (Gitesh, review chat), not Kingfisher alone · why: the Airbus world's AirAsia flies 52
routes from Kota Kinabalu that don't touch Kuala Lumpur, and Subang is its own market (Tigerair Singapore–Subang 78 a
week, AirAsia Kota Kinabalu–Subang 56) that only pairs away from KUL can serve. The station role is per airline, so the
build already covers it. Earlier wording: "Point-to-point routes away from our bases (Kingfisher first)".*

#### No Subang station for the foreseeable future
*Since 26 Oct (Gitesh, Building chat).* The document audit found §2 naming Subang among Malaysia's stations while none
was set up. Gitesh: "we won't be using Subang, most likely, in the distant future". The wording replaced: "Malaysia's
include Subang, its own market 30 km from KUL, and Kota Kinabalu's pairs away from KUL;" · why: Subang was an example
from 22 Oct (AirAsia's network in the Airbus world), never a plan.

### 3. Fleet and orders

#### The E195 at a 5-star city when nothing else fits
*Since 2 Nov (Gitesh, Scheduling chat).* Earlier wording: "5-star the A320neo, A321neo, LR or XLR (the LR and XLR
beyond the A321neo LIGHT's reach)", with no E195 at 5-star cities · why (Gitesh): "e195 then allowed if no other fit".
Found replanning China Eastern's E195: in the trunk month its only E195 trunks were Kolkata's (KMG–CCU, PKX–CCU; of our
bases only Kolkata and Edinburgh are 4-star, and Edinburgh is Virgin's pair), and China Eastern's PVG–CCU ran at 24%
load and 0.9k an aircraft hour, so its E-jet line would have stood idle until December.

#### Kingfisher's deposits: six for Mumbai, the rest to Delhi
*Since 29 Oct (Gitesh, with the trunk month's early start).* Earlier wording: "**One exception: Kingfisher's eight
aircraft paid for by the A350 deposits** (four A320neo SHARPs and four E195-E2s, to be ordered 28–29 Oct) go to Mumbai,
on any route, contested or not; Kingfisher's other orders still go to Delhi until it reaches the 750", and the bases
table's "starts with the eight deposit aircraft" · why (Gitesh): "Mumbai gets 6 aircraft and Delhi gets remaining
cash". The six are the top six of the eight proposed 29 Oct (Hong Kong's on an A320neo LIGHT, the default line for
4,272 km); the two lowest-ranked E195s (Colombo and Tehran; Kathmandu and Almaty) were dropped.

#### Long haul waits for cash
*Since 28 Oct (Gitesh, Scheduling chat, brief `docs/briefs/2026-10-28-long-haul-cash-trigger.md`, option B with its
four details).* An airline starts a long-haul line (A321XLR or A350) only once its net cash a day, 7-day average,
covers one deposit of that type; a started line is finished · why (Gitesh): start long haul only once an airline makes
enough money to cover that aircraft's deposit in a day. A line commits 7 aircraft (an XLR line about 20M of deposits,
an A350 line about 49M), XLRs take A320-family delivery slots, and narrowbodies earn about 3 times as much per unit of
lease; at the test a day's earnings pay a day's line aircraft. On 28 Oct the best airline earned 1.77M a day (62% of
the XLR test, 25% of the A350-900's). It also answers the narrowbody-against-A350 question the A350 lines waited for.
Wording changed with it:
- §3 fleet types: "and the A350 where range demands it or, per the default line, on trunks where the A350-900 sells
  out." gained ", once the airline passes long haul's cash test (below)".
- §3 openings, November: "with hubs first not applied to them and no distance leaving one out (the A350s beyond the
  A321XLR)" became: only trunks within the A321LR's reach count that month; `competition()` still lists the longer
  ones, and the Scheduling chat skips them (no tool change asked).

#### Kingfisher's A350s handed back
*Since 23 Oct (Gitesh, review chat, brief `docs/briefs/2026-10-23-kingfisher-a350s.md`, option C).* Earlier wording:
"Kingfisher's two Delhi–JFK A350s stay as they are." · why: Delhi–JFK earned about its two leases (1.45M of flight profit
a week against 1.44M) while the pair held 14.39M of security deposits, which come back on return. That money buys about
six A321neo Lights for Delhi's sold-out network, about +2.5 to +3.1M a week after leases, and about 250 more departures
a week towards Delhi's 750. The cost is Kingfisher's only US route until long-haul's turn. The 28 Nov Delhi–JFK review
(to-do #3) is no longer needed.
The sentence was then taken out of the manual the same night (Gitesh): a decision about two aircraft isn't a rule; the
decision lives in its brief. Wording removed: "Kingfisher's two Delhi–JFK A350s (VT-AAA and VT-AAB, DEL) are handed back
and their security deposits go into narrowbodies for Delhi (brief `docs/briefs/2026-10-23-kingfisher-a350s.md`, option
C); Kingfisher's US flying waits for long-haul's turn."

#### Used aircraft: at least a year left
*Since 22 Oct (Gitesh, Scheduling chat).* A used aircraft is taken only with at least a year to fly before its
replacement at 10 years, so 9 years old at most · why: Gitesh: "it's fine as long as it can fly at least 1 year".
Before, the used-market rule set no age ("on the default line").

#### Replacement by age
*Since 22 Oct (Gitesh, Scheduling chat), replacing the 3.5-year limit set an hour earlier.* Aircraft ordered new are
replaced at 3 years; aircraft taken from the used market, at 10 years. N023AW (3.6 years) and 5Y-AAC (7.2 years, a
bid that couldn't be withdrawn) are kept under it · why: used aircraft are taken because they're cheaper, and Gitesh
chose to fly them longer than new ones. The wording it replaced, in §3:
"- **No leased aircraft older than 3.5 years:** an aircraft is replaced when it reaches 3.5 years, and a used aircraft
is taken only under that age." The used-market rule's "on the default line, under 3.5 years old" went back to "on
the default line".

The earlier rule it replaced, set the same day (it read "No leased aircraft older than 3.5 years"):
*Since 22 Oct (Gitesh, Scheduling chat).* Leased aircraft fly until they are 3.5 years old and are then replaced; a
used aircraft is taken only under that age. Before, the manual set no age limit, and the evening of 22 Oct took
N023AW (3.6 years) and bid for 5Y-AAC (7.2 years) and proposed VH-AGP (9.0 years) under the used-market rule as first
written · why: Gitesh doesn't want old aircraft flying (he had meant to say so with the used-market rule). The used
market rule's "on the default line" became "on the default line, under 3.5 years old".

#### The used aircraft market in each evening's proposal
*Since 22 Oct (Gitesh, Scheduling chat).* The first used aircraft, 5Y-AAD (A320neo Light, 3.6 years), was bid for as
Pan Am's aircraft at the opening bid instead of a new A320neo SHARP: the same routes, 12% less a week and 0.24M less
down (brief `docs/briefs/2026-10-22-used-aircraft.md`, option B). Gitesh then asked for the used offers to be checked
every day · why: at the opening bid used aircraft lease for 8–37% less than new, few players bid, and a used aircraft
leaves the airline's delivery line free. Before, the manual said nothing about the used market. The ceiling (the new
aircraft's own price) is the brief's; how much age adds to maintenance is still to be seen in the captures.

#### Stars from the game's passenger demand
*Since 22 Oct (Gitesh, review chat).* Every airport on our lists was read from its page in Gander (1,346 of 1,364; 18
codes had no match: AYN, BFU, BIH, BKB, BSL, DAX, IXK, IXV, IXX, JLG, NMB, PAB, PBI, PNH, REW, RUP, SDW, SSE, mostly
closed airports or codes the game spells differently). Gitesh chose the scale (9–10 five stars, 7–8 four, 5–6 three,
3–4 two, 0–2 one) and overrides rather than a new column, since demand doesn't change. 2,405 of the 5,307 routes on
the lists changed: 1,578 up, 827 down · why: the research's ratings were often far off the game's demand (Shanghai
Hongqiao 2 stars at demand 10, Seoul Gimpo 1 at 9, Madurai 3 at 4); the airport-size label was set aside because it
doesn't follow demand (Kyiv "small" at demand 8). Before, the manual had no source for stars; `routes.stars` was the
research's rating.

#### Fleet types, as the route needs
*(Wording aligned 21 Oct: "the A321neo by default" had been left standing after size by stars, 18 Oct, and smaller wins, 20 Oct, replaced it.)*

*Since 17 Oct · why (Gitesh): types are chosen per route, not fixed per airline; three maintenance families are free, a fourth costs 15% more maintenance (28 Sep).*

#### Size by city stars
Within a band, the smaller type wins, heavy routes included: a busy pair gets more flights on more aircraft, not a bigger aircraft, since bookings are divided among the flights on offer and more flights give more connections. The game's markets point the same way (its secondary and small markets default to the E195's cabin).

*Since 18 Oct · why (Gitesh): bookings are divided among the flights on offer (§9), so more, smaller flights take more of a market than fewer big ones; the bigger types go where a city's demand is big enough to fill them.*

#### The default line
Tested 21 Oct (same cabin, the game's route evaluation): up to about 14,200 km every A350 keeps its full cabin and the -900 is the cheapest per seat (LA–Gatwick 334 against the ULR's 337 and the -1000's 342; Mumbai–LA 527, 535, 543); beyond about 15,000 km the -900 loses seats fastest and the -1000 is the cheapest (Dallas–KL 566 against 618 and 680; Sydney–JFK 623, 671, 744). The ULR is never the cheapest, so it is off the line. *Since 21 Oct (Gitesh).*

Left out because another variant beats them: the A350-900ULR (above), the A319neo (more per seat than the A320neo SHARP at every reach), the A321neo Medium, the A321XLR LIGHT and Heavy.

*Since 18 Oct · why (Gitesh, agreed): the LIGHT variants reach only 4,192 km (A321) and 3,690 km (A320); the LR reaches 5,809 km for 3M less than the XLR, and the SHARP is the cheapest 189-seater.*

#### The A350 cut-over stays in the code
*Since 26 Oct (Gitesh, Building chat, option B of two: A make it a setting, B leave it as noted in §3).* The document
audit found the 15,000 km cut-over between the A350-900 and the -1000 written into `competition()`, against §1's one
source for rule numbers; §3 now says so · why: it follows from the aircraft's range (tested 21 Oct), not a figure we
tune, and moving it needs a large `competition()` migration.

#### Turnaround of a new variant; reach checked by the Scheduling chat
Both rules came from the built item "#18 and #19 ... Decided 18 Oct, for the Building chat: the planner learns the default line's variants" (below, *Built from the decision list*): "The game shows no turnaround, so a new variant takes its family's (A320 family 66 minutes, E-jet E2 67, A350 90). Reach is checked by the Scheduling chat when it picks the variant for a route (§3), not by the plan card (dropped 19 Oct, Gitesh: the routes are decided before the card)."

*Asking first since 26 Oct (Gitesh, Scheduling chat): "since we know ranges are a bit flexible ask if needed for each
where you want to push slightly".* Earlier wording ended at "not by the plan card." · why: the listed range is with a
full load and not a limit (the default line, §3), so a route a little beyond it can fly the aircraft longer at the cost
of some seats; Gitesh decides each case. Raised by G-AAFK (LGW) on Tel Aviv (3,557 km against the SHARP's 3,355).

#### Order across both delivery lines
*Since 18 Oct · why (Gitesh, agreed): under market share first, an E195 buys about a third more departures for the money (about 310 a week per 10M against 235) and comes sooner on its own line, while the A321neo buys more seats (about 1,000 per 10M against 810); cash, not the lines, limits orders (an aircraft every 2 to 2.5 days per airline against a line delivering every 15 or 21 hours).*

#### When cash doesn't cover the aircraft the top openings need, cash decides
*Since 21 Oct · why (Gitesh, option B): keeping the order queues full comes first; on 21 Oct Pan Am's top openings were 5-star cities needing an A320neo, cash covered only an E195, and it took the best 4-star openings instead.*

#### Route first, then the airline, then the aircraft
*Since 19 Oct · why (Gitesh): the variant can't be chosen without knowing where the aircraft will fly, so the routes are decided first.*

#### Order every evening the forecast allows
*Since 18 Oct (option C); the order queues first and the choice by route since 19 Oct; one airline at a time since 21 Oct · why (Gitesh): the group's cash supports about two aircraft a day; weekly batches left it waiting, and an empty line is an aircraft lost; one airline at a time keeps each decision in view.*

#### When an airline can order: the cash forecast
*Since 7 Oct · why: the old surplus rule ignored flight income during the week; on 7 Oct it said Kingfisher couldn't afford an A321neo when its real lowest point was 6.29M.*

The order's own lease counts: *Since 8 Oct · why: the cushion alone covered only one order's lease.*

The forecast: the planner's Performance screen shows it, and Today's Orders the types safe now (#19, build pull request 3).

#### The order queues
A new order joins the end of its line: on an idle line its first aircraft arrives one interval after the order (the 18 Oct orders: A321neos 21 hours later, E195s 15), on a busy line one interval after the last aircraft already queued (EI-ABU, 21 hours after EI-ABT). *Since 17 Oct · why (Gitesh): plan future orders with the order queue in mind.*

#### The delivery intervals are information only
*Since 26 Oct (Gitesh, Building chat, option B of two: A store them as `world_rules` game rows, B mark them as
information).* The document audit found §1's one-source rule covering §3's 21, 15 and 30 hours, with no row holding them
and nothing reading them. Words added after "an A350 every 30 hours": "(the game's pace, for planning by eye: no
calculation uses these three, since the queues read each order's own arrival time from the game)" · why: rows read by
nothing could drift from the game unseen.

#### Market share first, profit second
Capturing the demand and holding the departures leaves new competition little room to move in. *Since 18 Oct · why (Gitesh): market share first; if we capture the demand and block more slots, new competition can't move in.*

#### The openings, ranked: competition()
Each comes with the variant from the default line (below: the smallest size its stars allow, bigger only for reach, the cheapest per seat whose range covers it, among the types the airline may buy; an opening no type reaches is left out). *Since 21 Oct (spec `docs/specs/2026-10-21-competition-analysis.md`) · why (Gitesh): route first, then the airline: each evening's proposal needs a ranked list.*

#### Rivals' connections are shown, never counted
*Decided 23 Oct (Gitesh: raised in the review chat, option A of `docs/briefs/2026-10-23-rival-connections.md` chosen in
the Building chat with a 1.5 detour limit).* Why: `competition()` counted a rival only where it flies our pair direct,
so connections through a rival's hub (Icelandair via Keflavik) were invisible. In the 23 Oct scan rivals flew 123 of
our 302 flown pairs direct, while one-stop options within 1.5 times the direct distance reached 190. Each connecting
flight counts once so the figure sits on the same scale as direct departures; the detour limit keeps routings far off
the way out (with none, 270 pairs "had" one). Display only until Gitesh decides whether connections count in the
openings, the contested test or the fare pause.

*Rivals' connecting options built 23 Oct (`Equinox` #94, spec `docs/specs/2026-10-23-rival-connections.md`) and moved
into §3.* The *Decided, not yet built* entry, retired with the build: "- **To build: rivals' connecting options** (brief `docs/briefs/2026-10-23-rival-connections.md`, option A, Gitesh 23 Oct). When the evening's scan finishes, the database works out each rival's one-stop connections on our pairs (flown and on our route lists) from that scan's schedules: same airline, the second flight leaving from the airport's minimum connection time to 8 hours after the first lands, both legs together at most 1.5 times the direct distance (`rival_connection_detour_max`). Each rival flight that connects counts once, as departures a week, shown beside direct departures and never added to them, on Competition, a route's page and the weekly report. Display only: the openings, the contested test, hubs first, the three biggest competitors and the fare pause don't read it. *(decided 23 Oct; history: rule-history.md)*"

#### Add a flight or raise fares, by profit per aircraft hour
*Since 17 Oct; built 17 Oct · why (Gitesh): profit per flight favours long routes because they take longer; per block hour alone would over-reward short hops, whose turns tie the aircraft up for nearly as long as they fly. Brief: `docs/briefs/2026-10-17-add-or-raise.md`.*

#### New routes aren't judged for a week
*Since 16 Oct · why (Gitesh): PVG–CCU and KUL–TRV were marked losing after one round trip, on the day they launched; the losing mark needed only 2 departures.*

#### Hubs first
*Since 5 Oct, confirmed 8 Oct as the only test for opening a new base; extended to bases already open 11 Oct · why: Gitesh: grow the main hub before any other base. G-AADU was nearly planned at Manchester on uncontested routes, which the old wording allowed.*

*Stations open nothing until the main hub reaches the 750, contested or not: since 22 Oct (Gitesh, with the station role, brief `docs/briefs/2026-10-22-point-to-point-routes.md`) · why: under the contested test a station would count as "any other base", so a rival at a station airport would open point-to-point flying before the 7 Nov strategy session decides on it. None of Kingfisher's likely stations is contested in Gander today (21 Oct scan: Ahmedabad 28 rival departures a week, the others none).*

*Kingfisher's Mumbai exception: since 26 Oct (Gitesh, option B with eight aircraft, brief `docs/briefs/2026-10-26-kingfisher-deposits-new-base.md`). Before it, the paragraph ended "Ryanair is exempt." with no exception, and the §2 bases table had Kingfisher's hubs as Delhi only, with Mumbai under Next · why: Gitesh wanted the 14.39M from returning VT-AAA (DEL) and VT-AAB (DEL) to start a second base's network rather than add to Delhi (the 23 Oct plan). Mumbai has the most openings after Delhi (159, 41 five-star) and the most rival flying on its pairs (224 departures a week); under hubs first it could fly only its Gulf routes, already covered by VT-ABF (BOM) and VT-ABH (BOM). The exception covers only these eight aircraft; Delhi was at 279 of 750 departures a week.*

*Applied by hand, 26 Oct evening (Gitesh, Building chat, option B of two: A build the exception into `competition()`
with a setting, B the Scheduling chat applies it).* The document audit found `competition()` marks Mumbai's openings
"hubs first: DEL at … of 750" and lists them last. The sentence added: "`competition()` doesn't know this exception: it
marks Mumbai's openings "hubs first" and lists them after the rest, so for these eight aircraft the Scheduling chat ranks
Mumbai's openings itself, by the openings' order, ignoring that mark." Before, the paragraph ended at the brief's
reference · why: an exception for eight aircraft over two evenings isn't worth a build.

### 4. Scheduling

#### Maintenance: no 105% aim
*Since 4 Nov (Gitesh, Building chat).* The old wording: "**Maintenance at or above 100% is firm** (aim for 105%;
`settings.maintenance_min_pct` and `maintenance_target_pct`), **and no stretch longer than 40 hours** …" ·
`settings.maintenance_target_pct` 105 → 100 · why (Gitesh): "since now we check maintenance every day we only care about
maintenance under 100"; he checks each aircraft's maintenance in the game when he files it. Since 23 Oct Tails, the
pop-up and Today's Fleet group read the game's own figure each night; on 4 Nov 9 aircraft sat at 100–104% (none under
100%), flagged for nothing, and the planner's estimate matched the game within 1–3 points for the main types (brief
`docs/briefs/2026-11-04-maintenance-fit.md`).

#### Flight numbers ascend through the aircraft's day
*Since 2 Nov (Gitesh, Scheduling chat).* New rule, no earlier wording · why (Gitesh): "on plan cards make sure flight
numbers are always in ascending order". Raised by the three cards retimed on 28 Oct (VT-ABH, 9M-ABB, G-AAFL), which
kept their numbers in a new order; they were already filed, so they keep them.

#### Trunk month: a filler can be anything, the filler list first
*Since 29 Oct (Gitesh, Review chat, going through Needs attention).* Earlier wording: "**Fillers:** where a trunk
aircraft's day needs more to make sense (hours, maintenance), it may also fly filler routes from the same base to
cities that aren't our bases, contested or not; hubs first doesn't apply to them. A base doesn't open non-trunk routes
on their own: a filler only rides on a trunk aircraft's day, taken from the base's openings in their order. One airline
per city pair (§2) still applies, and so does the cash forecast's cushion. *(fillers since 29 Oct)*" · why (Gitesh):
"filler can be anything"; keep a list of sold-out routes we can add as fillers "so scheduling chat prioritizes those
whenever it needs a feeder". Raised by the 29 Oct rival moves on sold-out non-trunk routes (ORD–EWR, EDI–ZRH, JFK–IAH,
JFK–MCO); the list starts with those four, JFK–IAH and JFK–MCO only once their loads hold after the new rivals.

#### Trunk month: fillers on a trunk aircraft's day
*Since 29 Oct (Gitesh, Scheduling chat).* Earlier wording: "**Hubs first is suspended for trunks in November:** any
base can take an aircraft for a trunk route. One airline per city pair (§2) still applies, and so does the cash
forecast's cushion." · why (Gitesh): "what the rule for Nov is, is that we want to connect all the hubs and focus cities
and fortify them. Reason for this is that they are the most enticing high powered routes probably for most players, so
if we fortify them now we will have control. In order to do that, if some routes need to have filler routes (which are
not to another hub) in addition to those to make sense, that's ok." Raised by China Eastern's Daxing aircraft, whose two
trunks gave only 11.1 hours.

#### The trunk month starts 29 Oct
*Since 29 Oct (Gitesh, Scheduling chat, brief `docs/briefs/2026-10-29-trunk-month-today.md`, option C with six for
Mumbai).* Earlier wording: "**From 1 to 30 November, every new order fortifies the trunk routes:** … *(from 1 Nov to 30
Nov …)*", `settings.trunk_month_from` 2026-11-01, and in §3's openings "**In November** (… 1 to 30 Nov, §4)" · why
(Gitesh): start the trunks now for every airline instead of three more evenings on other openings. The end stays 30 Nov.

#### November's trunks: the A321LR's reach
*Since 28 Oct (Gitesh, Scheduling chat, with long haul's cash test).* November covers only trunks the A321LR or a
smaller type can fly (7,700 km); longer trunks wait for the cash test like any long-haul route · why (Gitesh): "Under
Nov time we will only consider the trunks which can be covered by LR and lower." Earlier wording: "(within reach of the
default line, §3)" in flown and unflown trunks, and "within reach of the default line" in only trunks that make sense,
both now the A321LR's reach; "This puts the narrowbody trunks first and the A350 trunks last." taken out of shortest to
longest; and the two bullets in Retired rules (28 Oct).

#### Long haul in 7-day lines: which line first
*Since 28 Oct.* "XLR lines first; A350 lines wait for the narrowbody-against-A350 question." became "An airline starts a
line only once it passes long haul's cash test for the line's type (§3)." · why: the cash test (§3) decides when each
type starts, by each airline's earnings.

#### How it runs: every evening, from the order queues
The cabin charge check: Systems → Cabin charges, with one item on Today when one doesn't match, since 22 Oct.

*Since 19 Oct (each evening's proposal from the order queues, the card with the order: route first, then airline, Gitesh); daily orders since 18 Oct (option C) · why (Gitesh): to add aircraft every day. Cash supports about two a day; deciding each aircraft on its own, and aircraft waiting days to be filed, were the limit. Brief: `docs/briefs/2026-10-18-accelerate.md`. The briefing since 15 Oct (#24).*

#### Fly each aircraft as much as it fits
Ryanair's and Virgin's first (11.0 and 11.2 hours a day on 17 Oct, against Malaysia's 13.3). *Since 18 Oct (option C) · why: more flying from aircraft already paid for raises profit per aircraft, and so the pace of orders.*

#### Every aircraft is named by its tail number and base
*Since 19 Oct · why (Gitesh): so each aircraft can be found in the game at once.*

#### Until 31 October, only new routes (retired 27 Oct)
*From 18 Oct to 27 Oct, planned to 31 Oct · why: Gitesh, 18 Oct. Retired early on 27 Oct (Gitesh: "it's time for the
new routes only plan to retire"); its last wording is in Retired rules below.*

*Pan Am exempt since 22 Oct (Gitesh, review chat, brief `docs/briefs/2026-10-22-pan-am-speed.md`, option C) · why: Pan
Am needs to move quickly; 19 of its routes sell out and are marked add a flight while United and American add hundreds
of flights a week on its pairs. Earlier wording: "Until 31 October, only new routes:" with no exemption.*

*China Eastern exempt too, the same day (Gitesh: "apply same exemptions as Pan Am") · why: JAL and ANA started
Shanghai–Haneda (70 a week against our 14) and Air China is moving onto its domestic pairs.*

#### From 1 to 30 November, every new order fortifies the trunk routes
*From 1 Nov to 30 Nov · why (Gitesh, 20 Oct): fortify the routes that connect our bases completely.*

Short-haul trunks first: *since 4 Nov (Gitesh, Scheduling chat, on Kingfisher's and Pan Am's next orders: "Long haul is
not yet that competitive. I think need to fortify the domestic shuttles first" / "Same for panam").* Earlier wording:
"**Flown and unflown trunks weigh equally:** adding to the trunks we fly and opening those we don't (within the A321LR's
reach, below) are chosen together, by profit per aircraft hour where flown and by market size where not." · why: on
3 Nov 64 of 65 flown trunks were 95% or more full, the domestic shuttles contested by each airline's #1 competitor
(AirAsia India on Delhi–Mumbai and Mumbai's spokes, United on JFK–Chicago), so the push goes there before opening
transatlantic and India–Europe pairs.

Only trunks that make sense: no base is on hold (Gitesh, 20 Oct).

Long-haul trunks are in too: for November's trunks this sets aside reach first (below) and Malaysia's feeder-first order (§2). *Since 20 Oct (Gitesh): "for this plan, everything which makes sense."*

Shortest to longest: *Since 20 Oct (Gitesh).*

Narrowbody trunks first: *Since 20 Oct (Gitesh).*

*Details agreed 20 Oct (Gitesh).*

#### Maximise connections at both ends
*Since 6 Oct, updated 7 Oct; margin dropped 9 Oct · why: Gitesh: as long as it's over the minimum connection time, it's good.*

*The 4-hour planning target since 27 Oct (Gitesh, option B of `docs/briefs/2026-10-27-connection-waits.md`, planning
only; spec `docs/specs/2026-10-27-planning-connection-target.md`) · why:* only about a third of our flights sat in their
hub's banks, and 58% of our 5,447 connections waited more than 4 hours (average about 4.5 h). Passengers choose on
price, time, cabin and service (Gitesh, from the game), so long waits lose bookings. The optimiser scored every
connection up to 8 hours alike, so nearly any departure time collected connections and nothing pulled flights into
the banks. A flight in its bank connects in the minimum connection time to about two hours more (1.3 to 3.5 h), so
4 hours means "in a bank, or close". The 8 hours stays for counting everywhere else (Routes, hub readiness, the banks,
rivals' connections, the website's trip search, the audit's counts, the weekly report). The old sentence, word for
word: "and departures leave within 8 hours of the arrivals they collect (`connection_max_wait_h`)", with every
connection up to 8 hours scored alike by the optimiser.

#### Night slots are fine
*Since 27 Sep · why: the game's demand ignores time of day, and captures show night departures sell as well as daytime ones.*

#### Turns
*Since 25 Sep · why: room for delays and slot availability.*

#### A second daily
*Since 15 Oct · why: Gitesh, the 3 hours had no business case; we maximise connections within the world's rule.*

#### London: new Virgin Heathrow routes
*Since 21 Oct (Gitesh).*

### 5. Cabins and fares

#### The cabin is chosen with each order
**Changed 26 Oct (Gitesh): by distance.** The old rule read: "The cabin is chosen with each order, recorded on its plan card and fitted in the game when the aircraft arrives, among the layouts set up for its variant: if one route takes more than 65% of the aircraft's block time (`settings.cabin_route_share_pct`), the layout that route's market calls for (`markets.layout`: Standard, Leisure, Leisure Plus or Comfort, in Reference → Markets; a route's own cabin choice wins over it); otherwise the layout with the most seats." Why: the layouts differ in the economy seat (comfort against seat count), not in business, so they are a question of flight length like service codes; demand is met by the fare ladder. Our flights 12–25 Oct: Leisure earned as much or more a flight than Leisure Plus in every distance band both flew, and on the A321XLR Leisure Plus outsold Comfort; long haul beyond about 7,000 km is untested, so Comfort stays there. Gitesh set the bands at 3,500 and 6,500 km (brief `docs/briefs/2026-10-26-cabin-layout-by-distance.md`).
**Changed the same day (Gitesh, Building chat): the 65% test by distance band, and no route override.** The wording
it replaced: "by the distance of the aircraft's main route (the one taking most of its block time), Leisure under
3,500 km, Leisure Plus from 3,500 to under 6,500 km, Comfort from 6,500 km". Why: Gitesh, "65% rule still applies for
aircraft which fly multiple ranges": an aircraft flying several ranges about evenly takes the most seats, as before;
the block time is grouped by band, so many short routes together still make a Leisure aircraft. A route's own cabin
choice (`routes.cabin_choice`), which used to win, no longer overrides distance (Gitesh).

"The most seats" for them is Leisure (clarified 21 Oct, Gitesh).

Wording clarified 22 Oct (Gitesh): the old sentence read "The cabin is chosen with each order", which a chat took to mean the cabin is set on the game's order screen. It isn't: the game takes only the aircraft; the cabin is recorded on the plan card and fitted when the aircraft arrives and is filed. The rule itself did not change.

*Since 20 Oct · why (Gitesh): the new layouts aren't captured by the defaults. Built 21 Oct (spec `docs/specs/2026-10-21-cabins-new-rule.md`): the Cabins board and its refit settings went, and each market keeps only its layout.*

*The planner's cabin suggestion by distance built 26 Oct (`Equinox` #101).* The *Decided, not yet built* entry, retired
with the build: "- **The planner's cabin suggestion by distance** (§5, since 26 Oct): until it's built, the plan card's suggestion and
  card check still follow the old market rule, so the Scheduling chat sets each new card's cabin by distance and a
  card flagged as differing is expected. *(since 26 Oct; history: rule-history.md)*"

#### Fares
*The frequency's Price % is a record only, since 26 Oct (Gitesh, Building chat, option C of three: A fill it with the
route's level, B remove the box, C leave it and say so).* The document audit found Routes and Tails' filing store the
launch level on every new frequency, even on a route already flown at another level; nothing reads it (the database
never does; only the frequency's box and the data export show it). The sentence added after "not at launch fare.":
"The planner's **Price %** on a frequency (Routes, and filing on Tails) is a record only: it stores the launch level,
nothing calculates from it, and the fare actually charged is the route's level, set in the game by the fares script."
· why: the plan card and Performance already show each direction's real level; a second copy would need keeping in
step.

*Since 20–21 Sep · why: every lane ran full at lower fares, and launching low then raising across 50 routes is too much work. The new flight's rule since 21 Oct (Gitesh).* As of 21 Oct every route is at its launch level: legacy airlines 100% of the default price, Ryanair 85% (Gitesh); the fare ladder's first moves start from there.

#### The fare ladder, every Saturday
*Measured against the game's default price since 4 Nov (Gitesh, Scheduling chat: "on the market analysis sheet, there
is a market default rate and our highest current price for that route. we would still need to step back incorrect
fares as this would only tell us the highest one for that route" — "do it"; built with spec
`docs/specs/2026-11-04-fare-default-from-market.md`).* Why: the ladder never saw the game's default price. It took each
direction's first captured fare (its fare on 21 Oct, or a later route's first fare) to be at the launch level, so a
direction first captured at another price (a route opened mid-change, a new flight started at another price) had every
level after it wrong, and the set-back check moved its fares towards the wrong number. On 4 Nov Ryanair's CDG–Hamburg
economy, first fare 118 and today 100, read "captured fare at 72%, level 85%": if 118 was the default, the fare is
exactly at its 85% level and the set-back would have raised it. The same pattern showed on CDG–Menorca, CDG–Thessaloniki,
Seville–CDG, Malta–CDG and Budapest–Barcelona. Where the old reading held, the market page agreed (Kingfisher's DEL–BOM:
default 143, current 150, 105%). The market page's current price is only the highest of our flights, so the per-flight
check still uses the nightly capture. A direction the market pages haven't read yet is read as before. The levels and
the moves didn't change. The wording replaced, word for word: "Every plan card shows the fare level of each route it
flies, each leg its own direction's, so a new flight is priced like the rest of its route that way. **A direction whose
captured fares don't match its level is set back to it:** when any flight of its latest captured day that way is more
than a point off (against that direction's fare on 21 Oct, when every route was at its launch level), the planner lists
a change for that direction at its level, first, and the fares userscript makes it with the week's changes; not for a
direction on the fare plan this week, a new route, or one not captured since its route's newest flight launched."

*Per direction since 26 Oct (Gitesh, option A of `docs/briefs/2026-10-26-fare-ladder-per-direction.md`; built with spec
`docs/specs/2026-10-26-fare-ladder-per-direction.md`).* Why: passengers book each direction separately (§9) and the
game's Ticket price adjustment already changes one direction at a time, but the ladder judged both directions' flights
together, so a direction that sold out every flight was held by a weaker way back. In the week to 26 Oct, 24 of 266
routes had one direction sell out every economy flight while the route as a whole held. A new route, the capacity hold
after a new frequency, the rival pause and the 60% floor stay the whole route's: a new flight, a rival or another
player on the pair changes both directions at once. Each direction started from its route's level: a fare plan row
without a direction (every row before then) counts for both until a direction has a later row of its own, so nothing
moved on day one. The wording replaced, word for word:
- "Each cabin of each route has a **level**: its fare as a % of the game's default price (launch: 100%, Ryanair 85%).
  At the Saturday review, from the week's captured flights in that cabin:" and its three moves, "up 5 points (Pan Am and
  China Eastern 7) when every flight sold out (at least 5 departures in the 7 days); hold when 90–99% sold out; down 5
  points (Pan Am and China Eastern 7) when under 90% sold out, then hold for 2 weeks before climbing again."
- "New routes start after their first 7 days (§3), and **a route that gained a frequency in the last 7 days holds**
  for that week (`settings.fare_ladder_capacity_hold_days`, 7: its newest rotation under 7 days old, its first older),
  so the ladder judges it at its new size, not on the drop the extra seats cause. Every plan card shows the fare level of each route it flies, so a new flight is priced like the
  rest of its route. **A route whose captured fares don't match its level is set back to it:** when any flight of its
  latest captured day is more than a point off (against the route's fare on 21 Oct, when every route was at its launch
  level), the planner lists a change each way at its level, first, and the fares userscript makes it with the week's
  changes; not for a route on the fare plan this week, a new route, or one not captured since its newest flight
  launched."
- The under-launch sentence opened "**Under launch, two jumps** (since 23 Oct): a cabin at launch that the ladder would
  hold there"; the rest of it is unchanged, now read for each direction on its own.
- "The planner works out each route's level and Saturday's moves, and lists the fewest changes to make in the game:
  **Ticket price adjustment** with the calculation baseline **default price**, so each change sets the level itself,
  **route by route only** (From A to B, and From B to A): never a whole base, so routes under 7 days old are never
  touched. The fare plan records them and the next capture ticks each off."
- The *Decided, not yet built* entry, retired with the build: "- **The fare ladder per direction** (§5): each direction
  of each cabin of each route (A→B and B→A apart) gets its own level, judged on its own flights (up, hold, down, the
  hold after a step down, under launch's jumps and the set-back each per direction); the capacity hold and the rival
  pause stay the whole route's; each direction starts from the route's level when it's built. Until it is built and
  merged, §5 stands as it is. *(decided 26 Oct, Gitesh; brief `docs/briefs/2026-10-26-fare-ladder-per-direction.md`,
  spec `docs/specs/2026-10-26-fare-ladder-per-direction.md`)*"

*Under launch, decided 23 Oct, not yet built (Gitesh, review chat, brief
`docs/briefs/2026-10-23-fare-ladder-under-launch.md`, option C with the revenue check and 2-point steps instead of the
brief's 10).* Why: a cabin that doesn't sell out held at launch for ever, so a weak route's only path was a cut; a
lower fare is tried first. The 80% load limit keeps cuts off nearly full cabins, where they lose revenue; the 60%
floor is the house rule's (§9). The rule in force until it's built: "The level never goes under launch, nor under the
60% floor where another player flies the route."

*Changed 23 Oct, before any build (Gitesh, Building chat): two jumps, to 80% then 60%, each held 2 weeks, in place of
2-point steps.* The wording replaced: "A cabin averaging under 80% full may go under launch, **2 points a step**,
judged each Saturday, down to a 60% floor. A step that lowers the cabin's revenue a flight is undone. A cabin at the
floor and still under 60% full goes to Gitesh as a cut-or-keep decision." Why: a 2-point step moves revenue a flight
by about 2%, while on the cabins it touches revenue a flight swings 23–43% from flight to flight and a week's average
by a median 13% from the week before (`route_days`, 9–22 Oct), so no per-step check could tell a real fall from
noise. A 20-point jump moves revenue by up to 20%, which two weeks can show, and reaches the floor in 4 weeks instead
of about 20. "Paid off" is revenue a flight not falling, not just higher loads (a 32% cabin needs about 40% full at
80% to break even). Under launch the ladder only climbs or holds, so its 5-point cuts don't add to the jumps; each
judgement needs 10 flights so thin routes aren't judged on a handful.

*Judged by loads since 26 Oct (Gitesh, Building chat, option A of `docs/briefs/2026-10-26-under-launch-by-loads.md`:
"it's not about more money, it's about keeping flights full while making the most we can").* The wording replaced, word
for word: "**Under launch, two jumps** (since 23 Oct; each direction on its own since 26 Oct: its window, its launch baseline and its judgement from that direction's flights only): a cabin at launch that the ladder would hold there (under 90% sold out), averaging under 80% full over 14 days with at least 10 flights, all at launch, **jumps to 80%** of the default price (Ryanair, launching at 85%, to **75%**) and holds 2 weeks from the day the captures see it. Then it is judged on revenue a flight against the 14 days before its first jump: not lower, it stays and the ladder goes on from there; lower, it **jumps to 60%** and is judged the same way. At 60%, lower, it goes back to launch; at 60% and still under 60% full, it holds. Either way it is marked **cut or keep?** for Gitesh at the Saturday review, and it never jumps again. Under launch the ladder only climbs or holds (no 5-point cuts). The numbers are the `fare_under_launch_*` settings (Ryanair's levels its own row)." · why: the revenue test sent a cabin full at 60% that earned less than at launch straight back to launch,
often half empty, giving up full flights for money; judged by loads, it climbs a step at a time while it keeps selling
out, so flights stay full and the fare rises to the most the route will bear. With no reverts, the question of a hold
after a revert (raised the same evening) falls away. At 60% and still not filling, Gitesh decides; a route that isn't
losing money is most likely kept (Gitesh).

*Judged by loads built 26 Oct (`Equinox` #114, spec `docs/specs/2026-10-26-under-launch-by-loads.md`).* The *Decided, not yet built* entry, retired with the build: "- **The fare ladder under launch, judged by loads** (§5, since 26 Oct): until it's built, `fare_ladder()` still judges a cabin under launch on revenue a flight and may revert it to launch, so at the Saturday review the review chat overrides any revert or second jump the ladder proposes against the loads rule: removes those rows before **Put on the fare plan** and, where a cabin under launch sold out, adds its step up by hand. *(since 26 Oct; history: rule-history.md)*"

*Ryanair's first jump to 75%, 23 Oct (Gitesh, Building chat).* The entry had said 80% for every airline. Why: Ryanair
launches at 85%, so a jump to 80% would be only 5 points, too small for two weeks to show; 75% then 60%.

*Built 23 Oct (`Equinox` #92, spec `docs/specs/2026-10-23-fare-ladder-under-launch.md`) and moved into §5.* The §5
sentence it replaced: "The level never goes under launch, nor under the 60% floor where another player flies the
route." (now the rule's "otherwise"). The *Decided, not yet built* entry, retired with the build: "- **To build: the fare ladder under launch** (brief `docs/briefs/2026-10-23-fare-ladder-under-launch.md`, Gitesh 23 Oct, its steps changed the same day). A cabin under 80% full over 2 weeks at launch goes to **80%** of the default price (Ryanair, launching at 85%, to **75%**) and holds 2 weeks. If its revenue a flight didn't fall, the normal ladder carries on from there; if it fell, the cabin goes to **60%** and holds 2 weeks the same way. A cabin at 60% still under 60% full, or whose revenue a flight fell, goes back to the last level that paid and to Gitesh as a cut-or-keep decision. Each 2-week judgement needs at least 10 flights, else it waits a week. Under launch the ladder only climbs or holds (no 5-point cuts). The numbers become `settings` rows (`fare_under_launch_*`, Ryanair's levels its own row). Until it's built, §5's 'never under launch' stands. *(decided 23 Oct, these steps the same day, Ryanair's 75% the same day; history: rule-history.md)*"

A route that gained a frequency in the last 7 days holds for that week, so the ladder judges it at its new size, not on the drop the extra seats cause (Gitesh, 21 Oct).

A route whose captured fares don't match its level is set back to it: not for a route on the fare plan this week, a new route, or one not captured since its newest flight launched (since 21 Oct).

**For now it goes at most 20 points above launch** (120%, Ryanair 105%): the game's passengers are price-sensitive and higher fares may hurt the airline's image, so the cap is lifted only once loads and image show it's safe.

*Pan Am's step 7 points and cap 28 points (128%) since 22 Oct (Gitesh, review chat, brief
`docs/briefs/2026-10-22-pan-am-speed.md`, option B with 7 points and a 28-point cap instead of the brief's 10 and 40) ·
why: cash is Pan Am's limit (about 1.27M a day to order with on 22 Oct) and every route sells out at the default fare;
fares are the one lever that adds cash. Earlier wording: "up 5 points", "down 5 points", "at most 20 points above
launch (120%, Ryanair 105%)", for every airline.*

*China Eastern given the same step (7) and cap (28 points, 128%) the same day (Gitesh, review chat: "apply same
exemptions as Pan Am") · why: the group's best cash earner (about 1.75M a day to order with) and nearly every route sells
out. Earlier wording: "(Pan Am 7)", "Pan Am 28 points, 128%".*

A rival starting on the pair pauses that route for a week: Today lists the latest scan's (built 21 Oct with competition analysis).

Route by route only (From A to B, and From B to A): never a whole base, so routes under 7 days old are never touched (Gitesh, 21 Oct: loads are high because the world is young).

*Since 21 Oct · why (Gitesh): the route-by-route changes are a few hundred on a Saturday; his decision. The simulogics terms (§4 II) forbid scripts in general, but Gander is an exclusive world whose owner sets the rules (§9): the capture, the salary script and the scanner are allowed there; the fares script is to be recorded the same way once Gitesh confirms it with the owner (spec `docs/specs/2026-10-21-fares-userscript.md`).*

*Changed 21 Oct (Gitesh: "no need to speak to owner"): the manual used to say the fares script "is to be recorded the same way once Gitesh confirms it with the owner". It is now allowed in Gander like the capture, the salary script and the scanner, with no confirmation step.*

The numbers are settings (step, up, down, hold weeks, cap, and since 21 Oct the hold after a new flight, `fare_ladder_capacity_hold_days`).

*Since 21 Oct · why (Gitesh, option A of `docs/briefs/2026-10-21-fare-ladder.md`): 88–98% of economy flights and 98–100% of business flights sell out at launch fares, no fare had ever been raised, and each 5% step that holds is worth about 5M a week.*

**The hold after a step up, since 26 Oct (Gitesh, brief `docs/briefs/2026-10-26-fare-ladder-hold-after-step-up.md`).**
The up line read, word for word: "**up 5 points** (Pan Am and China Eastern 7) when every flight sold out (at least 5
departures that way in the 7 days);". Why: bookings open 3 days ahead and a fare change applies only to flights not
yet booked (§9, from the game's documentation, 26 Oct), so the Saturday after a change judges a week flown mostly at
the old price, and a route could climb a second step on evidence from the first. Holding one week after a step up means
the next judgement reads a full week at the new level. Directions that didn't move stay weekly, since their week is all
at one price. Chosen over judging only flights flown at the current level (faster, but as few as 4 days of evidence and
a larger build) and over a two-weekly review for every direction (slower for routes that held). The cost: a route that
keeps selling out climbs every 2 weeks, reaching the cap in about 8 weeks instead of 4.

*The hold after a step up built 26 Oct (`Equinox` #110, spec `docs/specs/2026-10-26-fare-ladder-hold-after-step-up.md`).*
The entry retired with it: "- **The fare ladder's hold after a step up** (§5, since 26 Oct): until it's built, `fare_ladder()` still lists a
  direction that went up the Saturday before as free to move, so the review chat holds those by hand (on 31 Oct, every
  direction moved on 26 Oct) and removes their rows before **Put on the fare plan**. *(since 26 Oct; history:
  rule-history.md)*"

### 6. Interline

#### One outside partner per foreign airport, never a competitor
*Since 2 Nov (Gitesh, Scheduling chat, brief `docs/briefs/2026-11-02-interline-rules.md`, option B with Ryanair in:
"agreed with your recommendations").* Earlier wording, since 25, 26 and 28 Sep:
- "**Outside partners:** for each major airport the group flies to that isn't our base, an interline with that
  country's major airline, but only in countries with a real domestic market or that are the gateway to a region we
  can't fly to directly."
- "**Where not to:** nowhere in Ryanair's Europe zone; for Pan Am, not in Canada, Mexico, the Caribbean or Central
  America; each airline has its own skip list (in the planner's Interline tab)."
- "**Gulf hub carriers are rivals:** decline their requests." (kept, widened to the hub carriers)

Why (Gitesh: "very strict right now"): the old rules allowed a partner at 16 of our ~115 foreign airports, so ~85
carried local passengers only, while most routes sell out and the missing feed costs fare level. A connection always
rates below a direct flight, so a partner never takes passengers off our own direct flights. But interlining is mutual,
so partners are limited to non-competitors: signing with everyone (option C, ~228 contracts) would feed Air China
against China Eastern, British Caledonian against Virgin, and Air France and KLM against Ryanair; adding the hub
carriers (option D) would feed Dubai, Doha and Singapore against Kuala Lumpur and Delhi. Ryanair is included because
Gander rewards connections and it gains the most. The 2 Nov requests to all three Aeroflot-group airlines for Virgin
(Rossiya, Aeroflot, Pobeda) were sent before the rule and stand.

#### Incoming requests: accept unless it works against us; our hubs come first
*Since 2 Nov (Gitesh, Scheduling chat, on Kingfisher's five waiting requests).* Earlier wording the same day:
"Incoming requests are accepted from an airline that adds 3 or more onward places at one of our airports and isn't
excluded above; the rest are declined." · why (Gitesh): "if we deny they might not want to sign with us in future.
having something useless costs nothing in money almost. we should only deny if it works against us". So ANA (one
Saigon–Tokyo link) and Etihad Cargo (freight only) were accepted; Asiana and Singapore Airlines denied as hub
carriers. "Our hubs come first" came from the same evening: Thai (Bangkok) and Qantas (Singapore–Sydney) would carry
Kingfisher's passengers round KUL, which §2 reserves for India–Oceania, though neither is Kingfisher's own top-3
competitor; Thai and Qantas were declined and the old Virgin Australia contract terminated.

#### Places counted beyond signed partners; hub carrier judged from the scan; two-week check on requests
*Since 3 Nov (Gitesh, Scheduling chat, during the country-by-country rollout).* Earlier wording the day before:
- "that adds the most onward places it doesn't fly from there, at least 3" · why (Gitesh, on China Airlines for China
  Eastern: "regional japan is covered by ANA?"): its six "new" places were all reached via ANA from Tokyo at higher
  frequency, so the count must leave out what a signed partner already gives.
- "none of the hub carriers (Emirates, Qatar Airways, Etihad, Turkish Airlines, Singapore Airlines, Cathay Pacific,
  Asiana, Korean Air, Oman Air, Saudia, Riyadh Air)" · why (Gitesh: "why is aer lingus not a hub carrier?"): the fixed
  list missed Aer Lingus, which already sells Dublin connections on Virgin's Atlantic pairs; a hub carrier is one whose
  hub takes our transfers, read from the scan's connections. Aer Lingus deferred for Virgin, kept for Pan Am (Dublin
  feed, no Atlantic overlap with Pan Am's New York flights).
- No two-week check before · why: Air Canada's player showed no change in four weeks; a request left hanging blocks
  the airport's next-best partner.

#### Gulf hub carriers are rivals
*Since 5 Oct · why: they would carry our passengers through Dubai against Kingfisher and Malaysia.*

### 7. Recurring work

#### Every evening: the capture
*Since 7–8 Oct; salaries taken out 10 Oct; into the tables only since 10 Oct (#13, pull request 9).*

#### Then the world scan, when one is due
*Since 21 Oct (spec `docs/specs/2026-10-21-scan-in-capture.md`) · why (Gitesh): competition analysis and the evening order proposal need fresh rivals, and the scan in the capture costs no extra work; raise `scan_every_days` to 3 (about twice a week) if the evening gets long.*

#### Rivals' fleets, with every scan
*Decided 23 Oct (Gitesh: raised in the review chat, option A of `docs/briefs/2026-10-23-rival-fleets.md` chosen in
the Building chat).* Why: the scan read schedules only, so Icelandair's 99 aircraft and 44 on order showed nowhere.
Every evening rather than weekly (the brief recommended weekly): the earliest warning, for about 3 minutes more an
evening. The 25% flag: a quarter more aircraft on the way; at least 5 keeps a small start-up's single order off it.

*Built 23 Oct (`Equinox` #93, spec `docs/specs/2026-10-23-rival-fleets.md`) and moved into §7.* The *Decided, not yet
built* entry, retired with the build: "- **To build: rivals' fleets in the world scan** (brief `docs/briefs/2026-10-23-rival-fleets.md`, option A, Gitesh 23 Oct). Each evening's scan also reads every enterprise's overview page (its Fleet table, about 171 pages, about 3 minutes more) and keeps each rival's fleet and aircraft on order by type with the scan. Competition and the weekly report's three competitors show them with the change since the week-before scan, and flag a rival whose aircraft on order reach 25% of its fleet with at least 5 on order (`rival_orders_flag_pct`, `rival_orders_flag_min`), and one with aircraft on order and no flights yet. Until it's built, §7's scan reads schedules and airports only. *(decided 23 Oct; history: rule-history.md)*"

#### Each page is checked as it arrives
*Since 14 Oct (#21) · why: 11 and 12 Oct were missed and nothing said so for two days; loads for about 780 flights were lost.*

#### The fleet pages: aircraft not delivered yet are left out
*Since 26 Oct (#103) · why: on 24 Oct EI-ACF, ordered new, showed as "looks used (24.1 years)" from the factory's meaningless
age (Retired rules, 26 Oct).*

#### Salaries
*In the evening capture since 5 Nov (capture 1.12, migration 20261105020000) · why: Gitesh, 4 Nov, option A of
`docs/briefs/2026-11-04-salaries-in-capture.md`: between presses of the separate script a position could sit below its
country average unseen; a check every evening closes that, and raising only the ones below to 5% above (never lowering)
saves up to about 4–5% of a position's pay against the script's 10% above for every position.* §7's line before, word
for word: "- **Salaries:** a separate script, "Salaries: this airline", which Gitesh runs by hand when he chooses. It
changes only the airline he's on, setting each position to 10% above the country average. *(since 10 Oct; history:
rule-history.md)*" The *Decided, not yet built* entry, retired with the build: "- **Salaries inside the evening capture
(§7, decided 4 Nov):** the capture checks each position of each airline against its country average every evening: at
or above the average it is left alone; below it, set to 5% above the average (a setting). The "Salaries: this airline"
button goes. Brief `docs/briefs/2026-11-04-salaries-in-capture.md`; built after shared pairs. **Until then §7's salary
script stands as it is.** *(since 4 Nov)*" §9's list of scripts named "the salary script" until 5 Nov.

*The separate script, 10 Oct to 5 Nov · why: Gitesh suspected the nightly adjustment of all six airlines was inflating
salaries.* (That adjustment set every position to 10% above the average, lowering some; the capture's since 5 Nov never
lowers.)

#### Every Saturday: the world scan
*Since 21 Oct (spec `docs/specs/2026-10-21-scan-in-capture.md`); a Saturday step since 14 Oct (#22) · why (Gitesh): only one scan had been taken by 14 Oct, because no step called for it; since 21 Oct the capture takes it.*

#### Every Saturday: the connection audit
*Retimes of 30 minutes or less since 27 Oct (Gitesh, `docs/briefs/2026-10-27-connection-waits.md`) · why:* most of
our connections wait more than 4 hours and only a third of our flights sit in their banks; moves of 10 minutes or
less rarely pull a flight into its bank. The old wording, word for word: "the connection audit across all hubs (valid
connections, near misses, and retimes of 10 minutes or less);"

#### Every Saturday: the weekly report
The pace towards an aircraft a day per airline (*since 20 Oct, Gitesh*).

Each of our airlines against its three biggest competitors (*since 18 Oct; built 22 Oct, spec `docs/specs/2026-10-21-report-three-competitors.md` · why (Gitesh): to see whether each airline is gaining on its rivals*).

The only investor report: *The separate monthly report was dropped 15 Oct · why: Gitesh, it repeated what four weekly reports already say;*

#### Every night, after the capture: the backup
*Copies in R2 since 9 Oct (#16) · why: the single backup file would pass GitHub's 50 MB warning around late November and its 100 MB limit around December or January.* *Since 8 Oct (#6) · why: there were no backups, and the planner is one row.*

#### Each week's rivals by pair, kept for good
*Decided 23 Oct (Gitesh, Building chat, option C of `docs/briefs/2026-10-23-rival-pairs-history.md`).* Why: the
monthly archive deletes the scans' full schedules after a full calendar month, and the route page's rival line reads
them, so it would reach back only one to two months. Every pair, so a pair added to a route list later already has its
history; one scan a week, about 20 MB a year against about 155 MB for every scan.

*Each week's rivals by pair built 23 Oct (`Equinox` #95, spec `docs/specs/2026-10-23-rival-pairs-history.md`) and moved
into §7.* The *Decided, not yet built* entry, retired with the build: "- **To build: each week's rivals by pair, kept for good** (brief `docs/briefs/2026-10-23-rival-pairs-history.md`, option C, Gitesh 23 Oct). From the first finished scan on or after each Saturday, each airline's weekly departures on every pair in the world are kept for good (`scan_pair_airlines`), so a route's *Rivals on the pair* reaches back past the monthly archive: every evening's scan for the last month, weekly points before. Built after the rival connections. *(decided 23 Oct; history: rule-history.md)*"

#### Every job writes a row to job_runs
*Since 11 Oct (#13 pull request 7, the jobs brief) · why: the daily record needs a fallback, the capture tables their clean-ups, #16 its archive before 1 Dec, and a job that fails must be seen.*

#### The Systems board
The Systems board, at the top of Systems (#23; of Check until 20 Oct). The world scan's age (amber over 8 days, red over 15; it runs with the evening capture since 21 Oct).

*Since 14 Oct (#23) · why: Home showed problems only, and deploys and usage nowhere.*

#### First Saturday of the month
*Since 8 Oct; no separate monthly report since 15 Oct.* *Since 14 Oct (#23) · why: the board measures the rest every time Systems opens.*

### 8. Writing, website and newsroom

#### What the newsroom posts
*Roundups per airline since 17 Oct · why (Gitesh): one post per airline reads like each airline's own news. No delivery posts since 20 Oct (Gitesh). Written by the scheduled task since 15 Nov (above).*

### 9. Game rules and mechanics (Gander)

#### Everything Gitesh chooses to do in Gander is allowed
*Since 27 Oct (Gitesh, Building chat: "agreed on 9, all things I want to do are allowed"), with the aircraft
evaluation script (spec `docs/specs/2026-10-27-aircraft-evaluation-script.md`).* The list of allowed scripts became a
general permission, so a new script needs no rule change. The §9 wording before: "That's why the interlines between our
six airlines, the capture, the salary script, the fares script and the world scanner are fine here (#12; the
`permission` rows `interline_own_airlines`, `capture_salary_step`, `world_scanner`, `schedule_check`; the fares script
has no row of its own, its permission is this sentence and §5)." §5's before: "the capture, the salary script, the
fares script and the scanner are allowed there; no need to ask the owner." · why: Gander is an exclusive world whose
owner sets the rules, and Gitesh says everything he wants to do there is allowed.

#### The fares script's permission is text only
*Since 26 Oct (Gitesh, Building chat, option B of two: A add a `world_rules` permission row `fares_script`, B leave it
as text).* The document audit found every script allowed in Gander has a `permission` row except the fares script. The
words added to §9's list of rows: "the fares script has no row of its own, its permission is this sentence and §5" ·
why: nothing reads the rows today; they matter only when copying this setup to another world, and the manual names it.

#### Used aircraft auctions
How the auction ends, the 110% immediate purchase and the cost of age are from AirlineSim's documentation (the 2012
aircraft market announcement and the Handbook's building your fleet); that a used aircraft gets cheaper the longer it
stays unsold, and that the ferry from the factory costs nothing, are from Gitesh, from playing the game (22 Oct).

#### Bookings are divided among the flights on offer
Bookings on a route are divided among the flights on offer, so more departures win more of a market than fewer, bigger flights (Gitesh, from playing the game, 18 Oct).

#### Bookings open 3 days ahead; a fare change applies only to flights not yet booked
*Since 26 Oct (Gitesh, from the game's documentation; brief `docs/briefs/2026-10-26-fare-ladder-hold-after-step-up.md`,
background).* Flights already selling fly at the old price.

---

## Built from the decision list
Moved from the manual's *Decided, not yet built* on 21 Oct, word for word.

- **#13 to #17 are built** (9 to 11 Oct): the planner's data in proper tables; every row keyed by world and airline,
  with each world's rules as data; the change log and the daily history; one row per flight, a month of detail, then
  the monthly archive; backups and archives in Cloudflare R2; the planner tested on a local copy of last night's backup.
  The automatic jobs are in §7.
- **#18 and #19 are built** (12 to 14 Oct). #18: the planner rebuilt in React with TypeScript, screen by screen, each
  checked against the old screen's numbers; `/planner/` switched to it on 14 Oct (build pull request 13), and the old
  planner, its adapter and its documents went the same day (the clean-up, build pull request 14). #19: one home for
  each calculation, the planning rules (block times, turns, connections, maintenance) in one TypeScript library
  (`lib/rules/`) and the figures from the capture (cash forecast, route profit, growth signals, hub progress) in the
  database; the planner, the website's trip search, the optimiser and the weekly report all use them (the report's
  money from the captured figures since 13 Oct, with no surplus figure and no group totals). *Built 14 Oct.*
- **#21 and #23 are built** (14 Oct): each capture page is checked as it arrives, with its verdict in the capture panel,
  on Today the same night (Home until 20 Oct) and on Systems; and the Systems board at the top of Systems (of Check
  until 20 Oct) shows the capture, the jobs, the backups, the planner's own build and the database's usage against their
  triggers, each green, amber or red. Both are in §7. *Built 14 Oct.*
- **#24 is built** (15 Oct): the airline briefing (`python3 scripts/briefing/brief.py <airline>`: one airline's
  figures, planning figures, rivals from the latest scan, deliveries, plan cards with their check, to-dos and fare plan,
  in one step), and the map's guide to which call answers which question (`docs/architecture.md`), every example
  tested on the copy. The scheduling background (§4) starts from the briefing. *Built 15 Oct.*
- **Decided 18 Oct, for the Building chat:** the planner learns the default line's variants (§3). *Built 19 Oct:* each
  variant is in `aircraft_types` with its seats, cruise speed, deposit (`price`) and range with a full load (`range_km`),
  from Gitesh's sheet of the game's pages, every airline may buy each (Ryanair no A350), so the cash forecast tests them,
  and their cabin layouts are in `cabin_configs`. The game shows no turnaround, so a new variant takes its family's (A320
  family 66 minutes, E-jet E2 67, A350 90). Reach is checked by the Scheduling chat when it picks the variant for a
  route (§3), not by the plan card (dropped 19 Oct, Gitesh: the routes are decided before the card).
- **The fare ladder is built** (21 Oct, pull request #56): `fare_ladder()` works out each route's level and Saturday's
  moves, and Performance lists the fewest game actions with **Put on the fare plan** (§5). A rival's pause is built
  with competition analysis (below).
- **New frequencies and the fare ladder are built** (21 Oct, pull request #60; spec
  `docs/specs/2026-10-21-frequencies-and-fares.md`, §5): a route that gained a frequency in the last 7 days holds
  (`settings.fare_ladder_capacity_hold_days`); every plan card shows each route's fare level (Tails → Deliveries, the
  card check's `fares`, the airline briefing); and a route whose captured fares don't match its level gets a change
  that sets it back, first in Performance's fare ladder and made by the fares userscript (which also shows whether the
  game prices a new flight number at the default price, as Gitesh thinks). The fare index reads each flight of the
  latest captured day against its route's fare on 21 Oct 2026. A frequency taken away isn't tracked yet.
- **Competition analysis is built** (21 Oct, pull request #62; spec `docs/specs/2026-10-21-competition-analysis.md`,
  brief `docs/briefs/2026-10-21-competition-analysis.md`): `competition()` gives each airline's market share by market,
  the rivals' threats, its openings ranked (§3) and the rival profiles from the world scans; the planner's
  **Competition** screen shows them, Today lists the latest scan's threats, the fare ladder's rival pause works (§5),
  and the airline briefing carries the top 20 openings for the evening proposal.
- **The route page is built** (21 Oct, pull request #65; spec `docs/specs/2026-10-21-route-page.md`): `route_story()`
  tells a route's story since launch (loads and fares by cabin, profit an aircraft hour, the events on it: fare moves,
  frequencies, cabin changes and rivals, who else flies the pair), shown at `/planner/performance/<code>/<route>` and
  linked from Routes, Performance, Today and Competition. The daily history (`route_days`) now keeps each cabin's
  passengers, seats and fares and the hours flown. With it the four steps of the 20 Oct planner work are done.
- **The tidy-ups are built** (21 Oct, pull request #64; spec `docs/specs/2026-10-21-tidy-ups.md`): a world scan that
  stops part-way is marked stopped and Systems says so; a 1-star opening on the E195-E2 also names the E190-E2 "if
  thin" (the evening proposal decides, §3); and Systems → **Cabin charges** checks each first cabin fit logged since
  18 Oct against the game's charge, with one Today item when any doesn't match (§4).
- **Stations are built** (22 Oct; spec `docs/specs/2026-10-22-station-role.md`, brief
  `docs/briefs/2026-10-22-point-to-point-routes.md`, option A). The manual's *Decided, not yet built* entry, word for
  word, before it moved into §2 as built: "**Point-to-point routes away from our bases, for every airline (Kingfisher
  and Malaysia first):** stations, a third role in the airline's bases beside hubs and focus cities, for airports we fly
  to and from without making them a base (for example Lucknow for Lucknow–Patna): no banks, and flight numbers in 3
  digits from one pool per airline, 100 to 999 (Gander's flights use up to 4 digits; the 21 Oct scan shows none with 5).
  Stations are never treated as hubs or focus cities (trunks, the website, reports). Malaysia's include Subang (its own
  market, 30 km from KUL) and Kota Kinabalu's pairs away from KUL. Brief `docs/briefs/2026-10-22-point-to-point-routes.md`,
  option A. Building now. *(decided 22 Oct; every airline since the same day; history: rule-history.md)*"

---

## Retired rules
Kept so they don't come back. Newest first.

| Ended | Old rule | Replaced by |
|---|---|---|
| 30 Dec | Every rule in the manual | Nothing: equinox. was closed for good on 30 Dec 2026 (Gitesh, option B). The closing note: `docs/handovers/2026-12-30-main.md` |
| 22 Nov | Pan Am and China Eastern on a faster fare ladder: steps of 7 points up and down and a cap 28 points above launch (128%), their own `settings` rows since 22 Oct | One step (5 points) and one cap (20 points above launch: 120%, Ryanair 105%) for every airline (§5). Why: Gitesh, 22 Nov, "move pan am and china eastern back to normal speeds as well", option B (brief `docs/briefs/2026-11-22-fare-ladder-one-speed.md`); no faster ladder for anyone |
| 19 Nov | Statement lines kept 14 days (the clean-up's fixed figure, while `statement_cleanup_enabled` is true); the scheduler's log (`cron.job_run_details`) never trimmed | Statement lines kept `settings.statement_keep_days` (3) days, the scheduler's log `settings.cron_log_keep_days` (7) (§7). Why: the database at 246.8 MB with the statement's index growing about 2 MB a day; nothing reads a folded line (brief `docs/briefs/2026-11-18-database-growth.md`, Gitesh 19 Nov) |
| 15 Nov | The scan summaries (`scan_airline_airports`, `scan_rival_connections_week`) stay for good, every scan; the rivals' connections (`scan_rival_connections`) go only with the monthly archive, after a full calendar month | Every scan kept in full 14 days (`settings.scan_keep_days`); after that the 10:20 UTC clean-ups delete its connections, and its summaries unless it is the week's kept scan; the latest finished scan never (§7). Why: about 3 MB a night that nothing reads (brief `docs/briefs/2026-11-15-scan-connections-growth.md`, option C) |
| 15 Nov | The Saturday review chat writes each airline's newsroom roundup, as a step of the Saturday session | A scheduled task writes and publishes them by itself every Saturday at 03:43 UTC (§7, §8). Why: Gitesh, 15 Nov, after the trial's first six; the Saturday session often slipped and the roundups waited with it |
| 5 Nov | A separate salary script, "Salaries: this airline" (`capture/salary_adjust.user.js`), run by hand on one airline at a time, setting every position to 10% above the country average | The evening capture checks every position of each airline: below its country average it is set to `salary_above_average_pct` (5%) above it, at or above it is left alone, never lowered (§7). Why: Gitesh, 4 Nov, positions could sit below the average between presses; brief `docs/briefs/2026-11-04-salaries-in-capture.md` |
| 4 Nov | A direction's captured fares read against its fare on 21 Oct (or a later route's first fare), taken as its launch level, for the fare index and the set-back; the market pages read by nothing in the fare ladder | Against the game's default price where the market pages have read the direction (each week), the first captured fare only where they haven't yet; the levels and moves unchanged (§5, §7). Why: Gitesh, a direction first captured at another price had every level after it wrong (Ryanair's CDG–Hamburg read 72% against 85%); spec `docs/specs/2026-11-04-fare-default-from-market.md` |
| 29 Oct | The trunk month from 1 to 30 November (`trunk_month_from` 2026-11-01) | From 29 Oct to 30 Nov (§4). Why: Gitesh, start the trunks now; brief `docs/briefs/2026-10-29-trunk-month-today.md` |
| 29 Oct | Kingfisher's eight deposit aircraft (four SHARPs, four E195-E2s) go to Mumbai | Six go to Mumbai, the rest of the deposits to Delhi (§3). Why: Gitesh, with the trunk month's early start |
| 28 Oct | **Long-haul trunks are in too:** any trunk that makes sense, at any distance, on the default line's A350s where beyond the A321XLR. For November's trunks this sets aside reach first (§3) and Malaysia's feeder-first order (§2) | Only trunks the A321LR or smaller can fly (7,700 km) are part of November; longer ones wait for long haul's cash test (§3, §4). Why: Gitesh, with the cash test; brief `docs/briefs/2026-10-28-long-haul-cash-trigger.md` |
| 28 Oct | **Narrowbody trunks first:** each evening's orders fill the short and medium trunks first (more departures per dollar); A350 trunks follow | Nothing: every November trunk is a narrowbody trunk now (§4). Why: as above |
| 28 Oct | XLR lines first; A350 lines wait for the narrowbody-against-A350 question | Each line starts once its airline passes long haul's cash test for its type (§3, §4). Why: as above |
| 27 Oct | Departures leave within 8 hours of the arrivals they collect (`connection_max_wait_h`), every connection up to 8 hours scored alike by the optimiser | Plans and retimes aim for connections within 4 hours (`plan_connection_target_h`), which the optimiser counts first and the card check reports; a connection still counts up to 8 hours everywhere (§4). Why: 58% of our connections waited over 4 hours, and long waits lose bookings; brief `docs/briefs/2026-10-27-connection-waits.md` |
| 27 Oct | The connection audit's retimes of 10 minutes or less | Retimes of 30 minutes or less (§7). Why: small moves rarely pull a flight into its bank; brief `docs/briefs/2026-10-27-connection-waits.md` |
| 27 Oct | The default line's reach was each variant's range with a full load, from the game's aircraft pages (18 Oct): E195-E2 3,542 km, E190-E2 4,065 (3,542–4,065 km, or the thinnest 1-star city), A320neo SHARP 3,355, A320neo LIGHT 3,690, A320neo 4,045, A320neo Heavy 4,708, A321neo LIGHT 4,192, A321neo 4,742, A321LR 5,809, A321XLR 6,939, A350-900 to about 15,000 km, A350-1000 beyond 15,000; a route past a variant's full-load range asked first | Reach is the full-cabin distance in our seat type for the distance, from the game's evaluation tool: E195 5,700, SHARP 4,100, LIGHT 5,200, Heavy 6,750, A321neo LIGHT 5,250, LR 7,700, XLR 8,600, A350-900 14,200, A350-1000 15,200; the E190-E2, A320neo and A321neo off the line (§3). Why: our cabins carry 19–41% fewer seats than the full load, and the game cuts seats gradually instead of stopping at a range (9M-AAY (KUL), a 147-seat LIGHT, flew KUL–Beijing, 4,414 km, full); the evaluation of 675 routes, two route sets that agree within about 100 km and 9 hand checks by Gitesh, all matching (brief `docs/briefs/2026-10-27-real-aircraft-reach.md`) |
| 27 Oct | Until 31 October, only new routes (Pan Am and China Eastern exempt since 22 Oct): every flight planned from 18 to 31 Oct opens a route the airline doesn't fly yet: no second dailies or extra frequency on existing routes, whatever the growth signals say; until 31 Oct this wins over §1 and §3's frequency rules. Plan cards made before 18 Oct stay as they are, filed or not (EI-ABS and EI-ABT keep their second dailies) | Nothing: every airline's orders follow §3 again (add a flight or raise fares by profit per aircraft hour, the growth signals, market share first), and from 1 Nov the trunk month (§4). Why: Gitesh, 27 Oct, ending it four days early |
| 26 Oct | Reach checked by the Scheduling chat with no ask: a route past a variant's full-load range proposed without asking | Asked each time (§3). Why: Gitesh, ranges are a bit flexible, so he decides each route pushed slightly past a variant's full-load range (raised by G-AAFK (LGW) on Tel Aviv) |
| 26 Oct | The fare ladder by route and cabin: one level for both directions, judged on both directions' flights together; set back, under launch and the game changes (both ways at once) the same | Each direction of each cabin of each route its own level, judged on that direction's flights (up, hold, down, the hold after a step down, under launch, set back); one game change per direction; a new route, the capacity hold, the rival pause and the 60% floor stay the whole route's (§5). Why: Gitesh, option A of the per-direction brief; passengers book each direction separately |
| 26 Oct | The cabin by market: the layout of the market of a route taking over 65% of block time (`cabin_route_share_pct`, `markets.layout`), else the layout with the most seats | The cabin by distance of the main route: Leisure under 3,500 km, Leisure Plus to 6,500 km, Comfort beyond (§5). Why: Gitesh, the layouts trade seat comfort for seats, a question of flight length; demand is met by fares (brief `docs/briefs/2026-10-26-cabin-layout-by-distance.md`) |
| 26 Oct | An aircraft logged without saying new or used was taken as new (`aircraft.acquired` defaulted to new) | Every aircraft logged must say new or used: no default (§3). Why: Gitesh; on 23 Oct VT-ABE, bought used, was logged without it and marked new, which would have set its replacement at 3 years instead of 10 |
| 26 Oct | The fleet checks counted every aircraft on the night's fleet pages | An aircraft not delivered yet (on order in the planner, or at the factory with no seats and no pilots) is left out until it arrives (§7). Why: Gitesh; on 24 Oct EI-ACF, ordered new, showed as "looks used (24.1 years)" from the factory's meaningless age |
| 26 Oct | The cabin by distance of the main route | The distance band taking over 65% of block time decides, else the most seats; no route override (§5). Why: Gitesh, the 65% rule still applies to aircraft flying several ranges |
| 22 Oct | No leased aircraft older than 3.5 years | Replacement by age: 3 years new, 10 used (§3). Why: Gitesh, used aircraft are taken because they're cheaper, and he chose to fly them longer than new ones |
| 22 Oct | Stars from the route research's ratings | Stars from the game's passenger demand (§3). Why: the research's ratings were often far off the game's demand (Shanghai Hongqiao 2 stars at demand 10) |
| 22 Oct | The new look's merge exception ("keep merging if all is good") | Ended with step 4 of the redesign; every pull request needs "merge" again (§1). Why: the four steps were merged on 22 Oct (#71 to #74) |
| 21 Oct | Every Saturday, first the world scan: `gscan.py`, run from the Saturday chat (since 14 Oct, #22) | The world scan runs with the evening capture when one is due (`scan_every_days`, 1: every evening); `gscan.py` by hand only when the Systems board shows it old (§7). Why: Gitesh, competition analysis and the evening order proposal need fresh rivals (brief `docs/briefs/2026-10-21-competition-analysis.md`) |
| 21 Oct | The evening proposal shows every airline that can order at once | One airline at a time, each decided, ordered and logged before the next (§3). Why: Gitesh |
| 21 Oct | The fare ladder's game changes: whole bases first, then single routes | Route by route only, so new routes are never touched (§5). Why: Gitesh, loads are high because the world is young; a base change moved new routes too |
| 21 Oct | Refits: a refit costs about 0.2M (`settings.cabin_refit_cost`) with no time out of service; Systems' Cabins board listed each aircraft whose cabin differed from what most of its flying wanted (a refit paying from 70%, `cabin_refit_share_pct`), with Refitted to, Keep as is and Show again; each market kept a default aircraft, default cabin and fares (Reference → market defaults), used only to tell which layout it called for | We don't refit: the cabin is chosen with each order, and the plan card suggests it by the 65% rule (`cabin_route_share_pct`), warning when the chosen one differs; each market keeps only its layout (`markets.layout`) (§5). Why: Gitesh, 21 Oct; the defaults didn't capture the new layouts |
| 21 Oct | Fare changes are occasional tests through the fare plan, reviewed on Saturdays | The fare ladder: each Saturday, up 5 points on every route and cabin that sold out all week, hold at 90–99%, down under 90%; at most 20 points above launch for now (§5). Why: Gitesh, option A of the fare ladder brief; almost every flight sells out and no fare had been raised |
| 20 Oct | Order rotation: each airline's orders rotate big market → more frequency → smaller feeders (Check → Growth → Next move, Log an order as) | Route first, then the airline: each evening's proposal picks by the route we most want to fly (§3). Why: Gitesh, 20 Oct; the board goes with the Today, Performance and Systems build |
| 20 Oct | Within a star band, the bigger type goes where a heavy rival flies the pair or the sector is long | The smaller type wins, heavy routes included: more flights on more aircraft; a bigger variant only for reach (§3). Why: Gitesh, bookings are divided among flights and more flights give more connections |
| 20 Oct | Cabin follows the market default, whatever the aircraft | The cabin is chosen with each order: the layout of the route flying over 65% of block time, else the layout with the most seats (§5). Why: Gitesh, the defaults don't capture the new layouts |
| 20 Oct | A newsroom post per airline on each day it takes delivery of aircraft (Scheduling chat) | No posts for new aircraft; the Saturday roundups of new routes stay (§8). Why: Gitesh, 20 Oct |
| 19 Oct | An order is just the aircraft: base, routes and cabin decided when it arrives, no plan card at order time | Route first, then the airline, then the aircraft: the plan card with routes, variant and cabin is written when it's ordered (§3). Why: Gitesh, the variant depends on where the aircraft flies |
| 19 Oct | A route list per airline agreed each Saturday; the card written when the aircraft arrives and checked against the list | Each evening the Scheduling chat proposes, from the order queues and the cash forecast, the aircraft to order and their routes; between options the route we most want to fly wins; the card is written with the order and stands on arrival (§3, §4). Why: Gitesh, route first, then airline; keeping the queues full comes first |
| 19 Oct | Plan cards to check each leg against the aircraft's reach (decided 18 Oct, not built) | The Scheduling chat checks reach when it picks the variant (§3). Why: Gitesh, the routes are decided before the card |
| 18 Oct | Size by city, as a guide: 4- and 5-star the A321neo; 3-star the A320neo (or A321neo where long or strong); 2-star and short thin routes the E195 | By stars: 1–2 E195; 3 E195 or A320neo; 4 any of the three; 5 A320neo, A321neo or XLR (§3). Why: Gitesh, bookings are divided among the flights on offer |
| 18 Oct | Order the type that earns most (the A321neo first), waiting for its cash rather than ordering an E195 sooner | Order across both lines: A321neos on big sold-out routes, E195s on short, thin and new markets when cash covers one but not an A321neo (§3). Why: Gitesh, market share first: more departures per dollar, sooner |
| 18 Oct | Growth matters as much as profit: every airline's batch includes new markets, not only more flights on proven routes | Market share first, profit second: the biggest markets and rivals' pairs lead the route lists (§3). Why: Gitesh, capturing the demand and holding the slots keeps new competition out |
| 18 Oct | One aircraft at a time, each decided and carded before the next; orders in batches | A route list per airline agreed each Saturday; arriving aircraft take its next routes and are filed within a day; orders every evening the forecast allows (§3, §4). Why: Gitesh, to add aircraft every day (option C) |
| 18 Oct | An order is just the aircraft: routes and cabin are decided when it arrives (the base was taken from the order) | Base, routes and cabin all decided when it arrives; the order's airport is a placeholder (§3). Why: Gitesh, 18 Oct |
| 18 Oct | Scheduling runs one airline at a time once aircraft have arrived | One aircraft at a time, each decided and carded before the next (§4). Why: Gitesh, 18 Oct |
| 17 Oct | A sold-out route is marked add a flight when its profit per flight is at or above its airline's middle route, raise fares when below | Profit per aircraft hour (block time, turnaround and turn margin) against the middle route (§3). Why: Gitesh, profit per flight favoured long routes (brief `docs/briefs/2026-10-17-add-or-raise.md`) |
| 17 Oct | One weekly newsroom roundup for the whole group, no delivery posts | A roundup per airline each Saturday, and a delivery post per airline on each day it takes aircraft (§8). Why: Gitesh |
| 17 Oct | Fleet families: the five legacy airlines fly the A320 family, the A350 only where range demands and the E195; Ryanair the A321neo and E195 only | Any of our types where the route needs it, every airline; Ryanair no A350; still three families at most (§3). Why: Gitesh, the old line read as a fixed list per airline that didn't match the fleets |
| 16 Oct | Every new aircraft's route choice gets a full brief | A brief only when the choice is a real trade-off (new city, new base, moving an aircraft, options beyond timing); frequency on sold-out routes is recorded on the plan card (§1). Why: Gitesh, a brief per aircraft was heavy |
| 15 Oct | Two investor reports: the weekly report every Saturday and a monthly report on the first Saturday, both published to the investor library | The weekly report only, with a page on the month just ended on the first Saturday (§7). Why: Gitesh, the monthly report repeated what four weekly reports already say |
| 15 Oct | A second daily on a route sits at least 3 hours from the existing flight (`second_daily_gap_h` 3) | Wherever it makes the most connections, at least Gander's 5 minutes from the other flight (house rule), spread further only with a business case; the setting is 0 (§4). Why: Gitesh, 15 Oct |
| 15 Oct | Four chats: Scheduling, Saturday review, Monthly (monthly report, gander monthly, strategy) and Building | Three: the Saturday review chat also does the first Saturday's monthly work (§1). Why: Gitesh, 15 Oct, one review chat for weekly and monthly |
| 15 Oct | One-week aircraft checks are Gitesh's, done in the game a week after an aircraft is scheduled or changed (the flights really run as scheduled, no issues); Claude never marks them checked | No one-week checks: the planner's check of each card when it's filed and the nightly capture checks cover it (§1). Why: Gitesh, 15 Oct, no longer wants to do them |
| 15 Oct | The scheduling background (loads, money, network, competition) is gathered by hand for each airline from the captured figures, the planning library, the world scan and the planner's tables | The airline briefing, one command per airline, and the map's guide for anything more (§4). Why: #24, about six calls and wrong column guesses each time |
| 14 Oct | First Saturday of the month: a look at Supabase's usage page (database size, egress, the report PDFs' size) against §1's triggers, and the size of `site_public()` and the website's calls a day against #20's | The look keeps only egress and the website's calls a day; the rest is on Check's Systems board (§7). Why: #23 built the board, which measures them itself |
| 14 Oct | The capture panel lists each page's rows without judging them, and Home warns only after 26 hours | Each page is checked as it arrives, with a verdict in the panel, on Home the same night and on Check (§7). Why: #21, after 11 and 12 Oct were missed unseen |
| 14 Oct | Game changes are made in the new planner at `/planner/`; the old planner at `/planner/old/` is the way back only, nothing is saved in it, and its code is frozen | One planner at `/planner/`; the old one, the way back and the freeze went with the clean-up (§1). Why: Gitesh asked for the clean-up after the switch (#18, build pull request 14) |
| 14 Oct | Data-only changes through `planner_item_put()` / `planner_item_delete()` in the planner's JSON shape, or plain SQL after the `equinox.actor` line | `planner_save()` or plain SQL after the `equinox.actor` line (§1). Why: the clean-up removed the adapter, those functions with it |
| 14 Oct | Until #18 the old planner keeps copies of the rule numbers in its code, and the rule-number cross-check (`tests/rule_numbers_test.py`) fails if they differ from `settings` and `world_rules` | A rule number changes in its setting and this manual together; nothing else holds a copy (§1). Why: the old planner's code went with the clean-up |
| 14 Oct | Until the switch, game changes are made in the old planner only; the new one at `/planner/next/` is for building and review, so the two never save over each other | Game changes are made in the new planner at `/planner/`; the old planner at `/planner/old/` is the way back only, and nothing is saved in it (§1). Why: Gitesh, the trial passed; the switch (#18, build pull request 13) |
| 14 Oct | The game is paused until the new planner is done: the evening capture is the only game task (no scheduling, orders, retimes, fare changes, interline actions or salary runs), the Saturday review and monthly work wait, and Claude makes no data-only changes | The game runs again; game changes go through the old planner only until the switch, and its code stays frozen (§1). Why: Gitesh, once the 15 A321neos were flying, and with waiting costing growth at little risk |
| 11 Oct | Hubs first covers only opening a new hub; a base already open can grow on any route | Every new aircraft goes to the main hub until it reaches 750 weekly departures; other bases, open or new, only for contested routes (§3). Why: Gitesh, when G-AADU was nearly planned at Manchester on uncontested routes |
| 10 Oct | Data-only changes (plan cards, to-dos, notes, logs) go into `planner_state` | Into the tables, through `planner_item_put()` or plain SQL after the `equinox.actor` line (§1). Why: the switch-over (#13, pull request 9) froze `planner_state`; the planner reads the tables |
| 10 Oct | Rule numbers live in the planner (Reference, growth rules) and in this manual | One source: `settings` and `world_rules`, checked against the old planner's code (§1). Why: copies drifted |
| 10 Oct | The nightly capture sets every airline's salaries to 10% above the country average | A separate salary script, run by hand on one airline at a time (§7). Why: Gitesh suspects the nightly run on all six was inflating salaries |
| 9 Oct | A connection needs the minimum connection time + 10 minutes | The minimum connection time alone (§4). Why: the extra 10 minutes isn't needed; the planner already counted without it, while the manual and the optimiser added it |
| 9 Oct | Backups are kept as commits in the private repository `equinox-backups`, and the rehearsal reads them there with a GitHub key | Copies in Cloudflare R2: nightly for 30 days, monthly for good, plus a monthly GitHub release (§7, #16). Why: the single backup file was heading for GitHub's size limits |
| 8 Oct | No game data at all in the code repository | Small dated test samples allowed in `tests/fixtures/` (#9) |
| 8 Oct | Ask before every Netlify deploy | Pull requests; "merge" makes it live |
| 8 Oct | Fable for business decisions | Opus for everything |
| 8 Oct | Weekly report and roundup on Mondays | Saturdays |
| 8 Oct | Monthly staff-salary review | The nightly capture sets salaries to 10% above the country average |
| 8 Oct | Monthly Netlify credits check | The site moved to Cloudflare's free plan (#7) |
| 8 Oct | A new base waits until there's money for 2–3 aircraft | Hubs first: the main hub reaches 750 weekly departures (§3) |
| 7 Oct | Surplus = cash − fixed costs due in the next 7 days | The cash forecast (§3) |
| 7 Oct | Every aircraft flies at least 10 hours a day | As much as possible, no floor (§4) |
| 7 Oct | A newsroom post per aircraft | One weekly roundup |
| 7 Oct | Daily load screenshots typed in by Claude | The nightly capture |
| 2 Oct | The spending order and fill-before-spread | Order rotation (§3), then hubs first (5 Oct) |
| 1 Oct | Keep a 15% reserve of fleet value | The surplus rule, itself retired 7 Oct |
| 28 Sep | CRJ 700, A319 and 787 in the fleet plans | Three families, no CRJ, A319 or 787 (§3) |
| 26 Sep | Concentrate on hub airports | Demand is per airport (§9) |
| 26 Sep | Move Pan Am's and Kingfisher's Heathrow flights to Gatwick | Heathrow stays; new London routes go to Gatwick first |
| 25 Sep | A fixed 4-hour maintenance gap | Maintenance depends on flights as well as hours (§9) |
| 20 Sep | Contested and uncontested fare tiers | One flat fare per market (§5) |
| 20 Sep | Tag routes using freedom slots | Everything direct (§4) |
| Sep | One aircraft per route | Several aircraft and rotations where demand needs them |
