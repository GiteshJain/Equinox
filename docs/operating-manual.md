# equinox. operating manual

Every rule in force for the equinox. group, with the date it started. Decision #4, 8 Oct 2026.

**Closed on 30 Dec 2026.** Gitesh shut equinox. down for good ("lets shut this down", option B). Nothing below is in
force any more: no captures, orders, schedules, fare plans, reports or builds. What was kept, what was stopped and how
to start again are in `docs/handovers/2026-12-30-main.md`. The rules below are left as they stood on that day.
*(since 30 Dec; history: rule-history.md)*

**How to use it**
- This manual is the rulebook. It wins over memory and over every other document; memory is background only.
- It holds the rules in force only. Why each rule is as it is, its history and the retired rules are in
  `rule-history.md`, beside this file.
- When a rule changes in any chat, that chat **replaces** the old sentence here; it never adds the new rule beside the
  old one. In the same turn it moves the old wording and the why into `rule-history.md` with the date, and updates the
  copies in the Equinox project's files.
- Rule changes Gitesh agrees in chat are committed directly. Code changes still go through pull requests.
- Numbers that change often (fare levels, cabins, bank times, interline status) live in the planner; this manual says
  where. Foundation decisions are logged in `decisions.md`.
- `playbook.md`, the handover guide, gives the steps in the order we use them (the growth loop, daily, Saturday,
  monthly, every check and what to do when one fails) and points here for the rules; it never restates them. Where it
  and this manual differ, the manual wins and the playbook is corrected in the same turn.

---

## Decided, not yet built
Until each is built and merged, the rules below stand as they are.
- **Deferred, on a trigger:** moving the report PDFs out of the database (#16). They stay in `site_reports` until
  they reach 50 MB or the database passes 350 MB (§1). *(since 12 Oct; history: rule-history.md)*
- **Deferred, on a trigger:** Cloudflare's cache in front of the website's data (#20, option C). A brief in the
  Building chat when `site_public()` passes 500 KB (109 KB on 12 Oct), the website's calls pass 1,000 a day (about 40),
  or Supabase's egress passes 4 GB in a month with the website a large part of it. *(since 12 Oct; history:
  rule-history.md)*
- **The Interline screen still works by country:** only the countries in `settings.interline_rules.countries` get rows
  (since 2 Nov every country where §6 gives a partner; the Europe zone, the skip lists and Ryanair's group-only emptied;
  the hub-rival countries kept). Until it's rebuilt for §6 (a row per airport so a country can have several partners,
  each airport's pick from the world scan, top-3 competitors and hub carriers flagged), the Scheduling chat picks
  partners by §6 and adds a country to that list when it first gets one. *(since 2 Nov)*
- **Not tracked yet:** a frequency taken away (the fare ladder's capacity hold, §5, covers frequencies gained).
  *(since 21 Oct; history: rule-history.md)*

Details and open points: `docs/decisions.md`.

## 1. How we work
- **Game changes are made in the planner at `/planner/`,** the only planner. Orders, scheduling, retimes and the rest
  go on as normal, and so do the Saturday review and the monthly work. Claude's data-only changes go in as below.
  *(since 14 Oct; history: rule-history.md)*
- **Say first when something will take more than 5 minutes,** with roughly how long, before starting it (a helper's
  build, a long check run, a big data job). *(since 12 Oct; history: rule-history.md)*
- **One item at a time.** Discuss a development or decision, Gitesh decides, then finish it (decided and set up)
  before raising the next. No building on Claude's initiative. *(since 7 Oct; history: rule-history.md)*
- **Code changes are pull requests.** Each on its own branch, saying what changed, why and how it was tested. Gitesh
  approves by saying "merge"; merging is what makes it live. *(since 8 Oct; history: rule-history.md)*
- **Hosting:** the website and planner are on Cloudflare Pages (free plan) at `equinox-alliance.com`, our own domain,
  registered at Cloudflare at cost and renewing automatically each October. `equinox-alliance.pages.dev` also works.
  Merging to `main` publishes them, and Cloudflare builds a preview of every pull request at a `pages.dev` address.
  The schedule check is a Pages Function (`functions/api/game-schedule.js`). *(since 8 Oct; history: rule-history.md)*
  - **The build:** Cloudflare runs `if [ -f package.json ]; then npm ci && npm run build; fi` before it publishes,
    output folder `web`, Node 22 (`.nvmrc`). It builds the planner (`app/planner/`) into `web/app/`, served under
    `/app/` with its page at `/planner/` (`web/_redirects`). A build that fails leaves the last good version live.
    *(since 12 Oct; history: rule-history.md)*
- **Supabase stays on the free plan.** We move to the paid plan ($25 a month) only on a trigger, and each trigger means a
  brief at the next weekly review, not an automatic upgrade:
  - the database passes 350 MB;
  - egress passes 4 GB in a month;
  - the free plan gets paused or limited despite daily activity;
  - a feature we decide we need is paid-only.

  The report PDFs move out of the database into private file storage when they reach 50 MB, or with the 350 MB
  trigger, whichever comes first (#16, deferred 12 Oct). The monthly usage check (§7) looks at their size too.
  *(since 9 Oct; history: rule-history.md)*
- **Preview before live:** previews are look-only. They show the live data, but saving works only on
  `equinox-alliance.com`; anywhere else the planner says "preview · not saved". Every pull request that changes the
  database is rehearsed by the *Database rehearsal* check on a copy of last night's backup, which posts the result on
  the pull request. Claude asks for "merge" only once it passes. After the merge, Claude applies the change to live and
  sets the live migration record to the file's version, so the repository and live keep the same list. A change that
  removes something (dropping a table, rule or column) can't be applied from the chat, because Supabase's approval
  never reaches Gitesh. He runs that file in Supabase's SQL editor, and Claude then records and checks it. *(since
  8 Oct; removals since 9 Oct; history: rule-history.md)*
  **If applying any change from the chat comes back "cancelled", Claude tries once more, then gives Gitesh the file's
  link to run in the SQL editor the same way.** *(since 12 Oct; history: rule-history.md)*
- **Automatic checks:** every pull request runs *Checks* (no keys or passwords; the schedule check on a saved game page;
  the fares userscript on the saved fares form and answer; the aircraft evaluation userscript on the tool's saved pages; the capture's world scan against `gscan.py` on the same
  saved pages; the capture's fleet pages on a saved fleet page; the planner's install, type check, lint, unit tests and build; the planner's screen figures (Home, Tails,
  the planning library's schedule checks) on a dated sample against saved answers; the planner's glass look, its text
  against the glass over the brightest part of each backdrop picture, and no colour typed into the planner outside its
  named colours but the globe's and the network map's *(since 11 Nov, final since 12 Nov; history: rule-history.md)*; the planning library's cases and its
  optimiser against plan.py's saved answer; the weekly report end to end on a small sample, its money from the figures;
  every website page, the planner's sign-in at `/planner/` and the planner's addresses). On a pull request the
  *Database rehearsal* runs only the parts its change can affect. When the planner or the library changes, it
  generates the planner's types again from the copy (they must match the committed `app/planner/src/db/types.ts`), has
  the planner sign in, read and save on the copy, open every screen at a frozen moment at 1280 and 380 px wide, in the glass
  look, with no errors and no sideways scroll (its period, the airline rail and every screen's link in the header
  checked, and an address naming an airline opening it where the rail picks one; *since 11 Nov, one run since 12 Nov;
  history: rule-history.md*), and save through every
  kind of save each screen has, each checked against the rows
  recorded for it; when the library or the airline briefing changes, it runs the briefing for every airline and every
  example in the map's guide on the copy; when the database changes, it does all of that, runs the database tests,
  reads a saved evening of each capture page kind and replays every kept capture page, each evening judged ok (#21),
  and when there are changes to apply it backs the copy up and restores it as the nightly job does; a change to
  documents only runs none of it. *(since 11 Nov; history: rule-history.md)* Every night the whole rehearsal, every
  part, runs on `main` on the latest backup; the database reads each night's result from GitHub every hour into
  `job_runs`, so a failed night shows on Today and the Systems board (§7), and GitHub also emails when it fails.
  *(since 11 Nov; on Today since 15 Nov; history: rule-history.md)*
  **Claude never asks for, or makes, a merge while any check is red.** Every bug fixed gets a test. When a change is
  meant to move a number, the pull request updates the saved answers and says which moved and why. How to run and
  update them: `tests/README.md`. *(since 8 Oct; history: rule-history.md)*
- **Documentation stays current:** every pull request that changes how something works updates the documents in the
  same pull request:
  - the map, `docs/architecture.md` (and its project copy, `claude/architecture.md`), with each part's detail and
    dated notes in its own file, `docs/map/<part>.md`, never in the map, whose size a check caps;
  - the planner guide, `docs/planner-guide.md`;
  - the playbook, `docs/playbook.md` (and its project copy, `claude/playbook.md`), when a recurring step changes;
  - `scripts/README.md`;
  - `database/current/`, for a changed function or view;
  - the README.

  Every new table, view or function gets a description in its migration. The database rehearsal fails without one, and
  regenerates and checks the table guide, `docs/data.md`. A new chat or session starts from the map.
  *(since 8 Oct; history: rule-history.md)*
- **A new table grants its own access.** Tables created in `public` get no access for the website (`anon`) or staff
  (`authenticated`) by default, on live and on the rehearsal's copy, so each new table's migration grants exactly what
  the planner or website needs (`airline_order_cabins`: staff read and write), and nothing for a table only the
  database's own functions use (`capture_keys`). The rehearsal's checks fail on a table the planner can't reach.
  *(since 20 Oct; history: rule-history.md)*
- **Big builds go to a fresh helper.** Decisions and reviews stay in the Building chat. Each sizeable build gets a
  written spec (what, why, which files, what the checks should show) and goes to a helper that starts with a fresh
  memory: it reads `CLAUDE.md`, the map and the manual, writes the code, runs the checks locally, opens the pull
  request and stops. **Nobody polls the automatic checks:** the Building chat waits on them with one background wait
  that wakes it once they finish (no Claude usage while waiting); a red check goes to a helper to fix. Claude reviews
  the pull request against the spec and the checks before asking for "merge". Small fixes can be made directly in the
  chat. A new Building chat starts at each step of the decision list, once anything worth carrying is in the
  repository or the project files. *(since 8 Oct; no polling since 22 Oct; history: rule-history.md)*
- **Data-only changes go straight in, to the tables:** plan cards, to-dos, notes, logs. Either through
  `planner_save(changes, client)`, the planner's own way of saving (one call of row changes, each from the
  `updated_at` it was read at; logged as actor planner with the client named, e.g. `claude <chat>`), or plain SQL on
  the tables, starting with `select set_config('equinox.actor', 'claude', true), set_config('equinox.actor_detail',
  '<chat>', true);` so the change log names the chat (design §6). Times on the tables are UTC (flight legs and
  plan-card legs); the planner shows a change the next time it reads the table. *(since 8 Oct; this way since 14 Oct;
  history: rule-history.md)*
- **Rule numbers have one source:** the database's `settings` (our own choices, with an airline's override where it
  has one) and `world_rules` (Gander's house rules, game settings and #12's permissions). The figures in §3, §4, §5 and
  §9 name their row; a rule change updates the row and this manual together, and nothing else holds a copy (the
  planner and the library read the tables). *(since 10 Oct; history: rule-history.md)*
- **The planner reads stored figures:** after every capture (the unattended runs and Gitesh's press, with their world
  scan and market pages) the database works out every figure the planner shows once and stores it (`planner_figures`,
  the job below, §7). While a capture runs, and until its new answers are stored and loaded, the planner shows its
  landing page (about 3 minutes at the 09:30 UTC run, about 8 with the world scan, up to about 20 with the market
  pages); opening it shows the same page while it loads every stored answer, and then no screen asks the database to
  work a figure out until the next capture. It never stays there for good: a capture running over
  `settings.figures_landing_max_min` (30) minutes, no new set 10 minutes after a capture ends, or three failed status
  calls open the planner on the last answers with a line saying why. A save that changes figures still updates its
  board at once (read live until the next set). *(since 11 Nov, #150 and #151; brief
  `docs/briefs/2026-11-11-instant-planner.md`, option B; history: rule-history.md)*
- **To-do board, the one list of open work:** anything Gitesh needs to check or do goes on the planner's To-do board
  (on Today); Claude marks it resolved when he reports back. Anything a chat leaves open goes there too, whichever chat
  found it: a bug, something to watch, something to raise with Gitesh. Its title starts with the chat that owns it
  ("Building chat:", "Scheduling chat:", "Review chat:"). It has a date only when it has a real one, and small ones
  that wait on the same kind of trigger can share one to-do as its steps. A handover note says what the next chat does
  first and names the open to-dos by number; it lists no open items of its own. Something to fix in a pull request's
  "Outside the spec" note gets a to-do when the pull request merges. *(since 30 Sep; on Today since 20 Oct; the one
  list since 11 Nov; history: rule-history.md)*
- **No one-week aircraft checks.** A new schedule is checked once, when it's filed (the planner checks each card
  against the game, §4), and the capture's page checks show each night whether it flies (§7). *(since 15 Oct; history:
  rule-history.md)*
- **Every decision gets the full brief** (format in `docs/briefs/README.md`): decision and recommendation first; then
  an options table with growth, profit a week, cash at the lowest point, opportunity cost, risk and whether it's easy to
  undo; then the background with sources and competition, scenarios and the risk of waiting, and what would change the
  recommendation. Save it in `docs/briefs/`. Applying an existing rule is not a decision and gets no brief.
  *(since 8 Oct; history: rule-history.md)*
  - **A new aircraft's routes get a full brief only when the choice is a real trade-off:** a new city, a new base,
    moving an aircraft off a route, or options that differ in more than timing. Adding frequency to routes that already
    sell out applies the growth rule (§3): its record is the plan card's note (the routes, connections, maintenance and
    hours, and the options set aside), shown to Gitesh in chat before he schedules. *(since 16 Oct; history:
    rule-history.md)*
- **Facts first.** Pull the numbers from the database and captures before advising, and say where they came from.
  Never guess a current fact. *(since 8 Oct)*
- **No keys or passwords** in the repository, files or chat. Keys live in the database or as GitHub secrets.
  *(since 8 Oct)*
- **No one can sign up:** sign-ups are off in Supabase, and the only account is Gitesh's. Giving someone access means
  turning them on briefly, or inviting from Supabase's dashboard, and then proper roles (see #11's brief).
  *(since 8 Oct; history: rule-history.md)*
- **Test samples are the one exception to "no game data in the code repository":** small, dated samples of game data
  in `tests/fixtures/` for the automatic checks. Never the database, keys or sign-in data. *(since 8 Oct; history:
  rule-history.md)*
- **Opus for everything,** business decisions included. *(since 8 Oct)*
- **One chat per kind of work,** all inside the Equinox project. If Gitesh asks a question that belongs to another
  chat, say which chat in one line and don't answer it there. *(since 8 Oct; history: rule-history.md)*

  | Chat | Covers |
  |---|---|
  | Scheduling | Aircraft that have arrived, plan cards, retimes, route choices, what and when to order, interline requests |
  | Saturday review | Every Saturday: the world scan's age (the scan runs with the evening capture; `gscan.py` by hand if it's old), weekly report, connection audit, fare plan and the weekly review. On the first Saturday of the month also the weekly report's month page, gander monthly and strategy (bases, focus cities, holdings, long-term direction). One review chat for both since 15 Oct (Gitesh) |
  | Building | Planner, website, database, capture, repository, foundation decisions, how the tools calculate things |

  **On trial from 11 Nov, judged on 28 Nov** (brief `docs/briefs/2026-11-11-main-chat.md`; to-do 251; extended on
  18 Nov, history: rule-history.md): one **Main**
  chat, on Fable, is the only chat Gitesh talks to. It holds the decisions, the To-do board, rule changes and "merge",
  and gives each sizeable job to a worker with a written brief: a scheduling job (a new aircraft's schedule, a plan
  card, a retime) to a worker on Fable, a build or a review job to a worker on Opus. A worker never decides and never
  talks to Gitesh. While the trial runs, the Main chat answers any question itself or through a worker, and the three chats
  above stay as they are for going back to.
- **Each airline is its own business:** no group totals; finance looks at each airline's profit and growth.
  *(since early Oct)*

## 2. Group strategy
- **Roles:** each airline owns its home region, and one airline owns each intercontinental flow. Oceania goes via KUL,
  except China–Oceania (China Eastern direct) and US–Oceania (Pan Am). *(since 29 Sep)*
- **One airline per city pair.** No two of our airlines fly the same pair. Pairs within one airline go under the
  first-listed hub (DEL–BOM under DEL). Across airlines, by country pair: US/UK–India → Kingfisher; US–UK, Europe or
  China → Pan Am; UK–Europe, China or Malaysia → Virgin; Europe or India–China → China Eastern; Malaysia → Malaysia.
  Virgin doesn't fly JFK or Delhi. When merging Gitesh's route lists, add missing lanes only; never change ownership.
  **The country rule applies where the rightful airline can fly the pair from one of its own bases.** Where it can't
  (Gatwick–Atlanta: Pan Am has no base at either end), the airline that has the pair on its list keeps it, so no market
  drops off the map. One exception to the exception: **US and Canada to China where Pan Am has no base at either end**
  (Shanghai–Boston, Daxing–Vancouver) is on no list. China Eastern doesn't fly North America; Pan Am flies these later
  as stations (point-to-point, §2 Stations). *(since 23 and 26 Sep; the base exception since 21 Oct;
  US and Canada to China since 22 Oct; history: rule-history.md)*
  - **Shared pairs, the exception** (since 5 Nov, decided 4 Nov; brief `docs/briefs/2026-11-04-shared-pairs.md`,
    option B; spec `docs/specs/2026-11-05-shared-pairs.md`, built in #137 and #138): a pair whose
    two airports are bases (hub or focus city, never a station) of two different airlines of ours, neither Ryanair, may
    be flown by both. The airline the country rule gives it is the pair's **owner**; the other is the **joiner**. Every
    flight on the pair sells at the pair's one price, the owner's level (§5). A joiner adds a flight only while the pair
    sells out, and the next flight goes to the owner when it can fund it that evening, otherwise to the joiner (§3,
    §4). Ryanair neither joins nor is joined: UK–Europe stays Virgin's, Ryanair's base pairs stay Ryanair's
    (`settings.shared_pairs_excluded_airlines`). For the first two Saturdays after the build, at most 6 pairs have a
    joiner (`shared_pairs_limit` 6, for `shared_pairs_limit_days` 14 from `shared_pairs_from`, 5 Nov). A pair is joined
    with **Join this pair** (Routes, or the owner's route page) or `join_pair()`, which writes the joiner's route
    (`routes.shares_route_id`); the planner's `shared_pairs` view lists every pair. Why: a consortium puts whichever partner's
    aircraft is free on a shared trunk at one price; in the game which of our airlines flies a pair makes no difference
    to passengers (bookings split by flight, connections across our airlines rate as within one), and profit an
    aircraft hour is the same on a trunk as on a spoke, so a joiner loses nothing and the trunk gets both airlines'
    cash. Cash never moves between our airlines (each is its own holding), so sharing shares access, not profit.
- **Destination shape:** in time, fly every route a real airline flies from each hub and focus city. Plan as if money
  isn't the limit, and grow at the group's own pace. *(since 23 and 29 Sep)*
- **Scale models** (each airline's counterpart in the Airbus world): Virgin → British Airways, Pan Am → Pan Am,
  China Eastern → China Eastern, Malaysia → Singapore Airlines; Kingfisher → Inter Connect (Ellinikon world). Ryanair
  covers the Europe the others can't, with no model: the other worlds don't allow low-cost airlines; it competes on
  price. *(since 29 Sep; the reason written in 22 Oct)*
- **Malaysia:** make KUL a world transfer hub; build the Asian feeder network before any long-haul. **Long-haul starts
  once every 4- and 5-star opening on Malaysia's route list within the A320neo's reach (the A320neo Heavy, 4,708 km,
  §3) is flown.** The exceptions: November's trunks (§4), and 9M-ABA (KUL), an A321LR on KUL–Dubai since 26 Oct.
  *(since 29 Sep; the trigger since 21 Oct; 9M-ABA since 26 Oct; history: rule-history.md)*
- **Kingfisher:** India is open; aim to capture all of it. *(since 2 Oct)*
- **No new airlines before January 2027:** the two low-demand holdings the house rules allow (§9) wait until then.
  *(since 15 Oct; history: rule-history.md)*

**Bases** (main hub first):

| Airline | Hubs | Focus cities | Next |
|---|---|---|---|
| Pan Am | JFK, Los Angeles, Dallas | ORD, SFO, SEA | — (LAX and Dallas off hold 20 Oct; they open with November's trunks) |
| Kingfisher | Delhi, Mumbai (its network starts with the six deposit aircraft, §3 hubs first) | Hyderabad, Bengaluru, Chennai, Kolkata (all four wait for Delhi's 750 under hubs first, §3) | — |
| Ryanair | — (all bases are equal focus cities, point to point) | Paris CDG, Amsterdam, Barcelona, Milan Malpensa, Munich | — (no eastern base for now) |
| Virgin Atlantic | Gatwick, Manchester | Edinburgh | — |
| China Eastern | Shanghai PVG, Xi'an, Kunming | Beijing Daxing, Shenzhen | — |
| Malaysia | KUL | — | — |

*(base roles since 29 Sep; history: rule-history.md)*

- **Stations**, for every airline, are airports it flies point-to-point routes from without making them a base (Lucknow
  for Lucknow–Patna; Malaysia's include Kota Kinabalu's pairs away from KUL, but not Subang, for the foreseeable future; Pan Am's include US and Canada to China away from its bases):
  `airline_bases` rows with role station, no banks, flight numbers in 3 digits from one pool per airline
  (`settings.station_flight_no_from` 100 to `station_flight_no_to` 999), and never treated as hubs or focus cities
  (trunks, hubs first, the website, the briefing and the report). *(decided 22 Oct, every airline since the same day,
  built 22 Oct; history: rule-history.md)*

## 3. Fleet and orders
- **Fleet types, as the route needs:** every airline may fly any of our types where a route calls for it, sized by the
  city's stars and picked from the default line (both below), and the A350 where range demands it or, per the default line, on trunks where the A350-900 sells out, once the airline passes long haul's cash test (below). Ryanair flies
  the A320 family and the E195, no A350. The three families (A320 family, E195, A350) are the most any airline has; no
  787, CRJ or A319. Each family is its own delivery line (the order queues, below). *(since 17 Oct; history:
  rule-history.md)*
  - **Stars are the game's passenger demand** for the airport (the bar on its page in the game, 0 to 10): 9–10 is 5
    stars, 7–8 is 4, 5–6 is 3, 3–4 is 2, 0–2 is 1. Demand doesn't change, so it's read once: written as each route's
    stars override, with the research's rating kept underneath, and read for every new airport when it joins a list.
    *(since 22 Oct; history: rule-history.md)*
  - **Size by city stars:** 1- and 2-star cities get the E195; 3-star the E195 or the A320neo; 4-star any of the
    E195, A320neo and A321neo; 5-star the A320neo, A321neo, LR or XLR (the LR and XLR beyond the A321neo LIGHT's reach),
    or the E195 only when none of the routes its stars allow for an E195 makes sense for the airline, so its E-jet line
    would otherwise stand idle (`competition()` doesn't know this: the Scheduling chat picks the 5-star route for it). Within a band,
    the smaller type wins, heavy routes included: a busy pair gets more flights on more aircraft, not a bigger
    aircraft. A bigger variant only where the route needs its reach. The A320neo shares the A320-family line, the E195
    has its own. A cabin layout takes a couple of minutes to set up in the game, so a missing layout is never a reason
    to pick a type. *(since 18 Oct; the E195 at 5-star cities since 2 Nov; history: rule-history.md)*
- **The default line: the cheapest variant that seats the market and reaches the city.** Stars set the size (above),
  smaller wins within the band, and distance picks the variant. List prices; reach is the distance each variant keeps
  its full cabin in the seat type the cabin rule gives that distance (§5: Leisure under 3,500 km, Leisure Plus to
  6,500, Comfort beyond), from the game's aircraft evaluation tool on 675 routes and 9 hand checks, 27 Oct. The current
  fleet stays as it is; new orders pick from this line.

  | Size | Variant | Seats | Reach (full cabin) | List price | Use |
  |---|---|---|---|---|---|
  | Small | E195-E2 | 146 | 5,700 km | 35.4M | the default small aircraft |
  | Mid | A320neo SHARP | 189 | 4,100 km | 41.2M | the default 189-seater |
  | Mid | A320neo LIGHT | 189 | 5,200 km | 42.9M | 4,100–5,200 km |
  | Mid | A320neo Heavy | 189 | 6,750 km | 44.8M | 5,200–6,750 km |
  | Large | A321neo LIGHT | 240 | 5,250 km | 48.0M | the default 240-seater, cheapest per seat |
  | Large | A321LR | 240 | 7,700 km | 54.2M | 5,250–7,700 km |
  | Large | A321XLR | 240 | 8,600 km | 57.2M | 7,700–8,600 km |
  | Wide | A350-900 | 440 | 14,200 km | 140.1M | every long-haul route from 8,600 to 14,200 km |
  | Wide | A350-1000 | 480 | 15,200 km (90% of its seats to 16,000) | 157.1M | beyond 14,200 km, and trunks where the -900 sells out |

  Under 3,500 km every variant keeps its full cabin. The game never stops an aircraft at a range: past its reach it
  takes seats off gradually, until none are left (airports can cut seats too: London City, and the E190-E2 between two
  size-10 airports). **Ryanair** (Standard seats): the SHARP keeps its full cabin to 3,600 km, past Ryanair's longest
  listed route. Left out because another variant beats them: the E190-E2 (the lowest earnings per unit of lease; the
  E195 now reaches further), the A320neo (the LIGHT and the Heavy cover its distances, and the Heavy earns more beyond
  5,000 km), the A321neo (80 km more than the LIGHT and lower earnings at every distance), the A350-900ULR (keeps more
  seats only beyond about 16,500 km, longer than any route on our lists), the A319neo, the A321neo Medium and Heavy, and
  the A321XLR LIGHT and Heavy. Still three families: the A320 family, the E-jet E2 and the A350. The cut-over between
  the -900 and the -1000 is `settings.a350_1000_from_km` (14,200 km), which `competition()` reads (since 28 Oct, #116). *(since 18 Oct; the A350 rows since 21 Oct;
  reach from the evaluation since 27 Oct, brief `docs/briefs/2026-10-27-real-aircraft-reach.md`; history:
  rule-history.md)*
  - **Turnaround of a new variant:** the game shows none, so a new variant takes its family's (A320 family 66 minutes,
    E-jet E2 67, A350 90). *(since 19 Oct; history: rule-history.md)*
  - **Reach is checked by the Scheduling chat** when it picks the variant for a route (§3), not by the plan card. A
    route slightly past a variant's reach (the default line's full-cabin distance) is proposed only after asking
    Gitesh, each time: the game flies it with fewer seats. *(since 19 Oct; asking first since 26 Oct; at the full-cabin
    reach since 27 Oct; history: rule-history.md)*
- **Order across both delivery lines:** A321neos go on the big routes that sell out, where seats absorb the demand;
  E195s go on short, thin and new markets, where departures count most. An E195 is ordered on an evening when the cash
  forecast covers an E195 (1.8M) but not yet an A321neo (2.4M), rather than waiting a day for the A321neo, so both
  lines keep delivering. Each evening's proposal (§4) says which type each route takes. *(since 18 Oct; history:
  rule-history.md)*
- **When cash doesn't cover the aircraft the top openings need, cash decides:** that evening the airline orders the
  biggest type the cash forecast allows, and it takes the best openings that type can fly (by the openings' order, among
  those its size band allows: an E195 takes the top 1- to 4-star openings). The openings that need a bigger type wait for
  an evening when cash covers it. A line is never left idle to wait for cash. *(since 21 Oct; history: rule-history.md)*
- **Replacement by age:** an aircraft we ordered new is replaced when it reaches 3 years; one we took from the used
  market, when it reaches 10 years. The numbers are `settings.replace_new_years`, `replace_used_years` and
  `replace_warn_days`; each aircraft's `aircraft.acquired` says new or used (every aircraft logged must say which: no default since
  26 Oct), and Today's Fleet group warns from 60 days
  before, by the game's age. *(since 22 Oct; history: rule-history.md)*
- **Reach first:** new aircraft go into the short and medium-haul narrowbody network; long-haul comes later.
  *(since 28 Sep; history: rule-history.md)*
- **Long haul waits for cash:** an airline starts a long-haul line (routes flown in 7-day lines, §4: the A321XLR and
  the A350) only once its net cash a day covers one deposit of that type. Net cash a day is the 7-day average of flight
  profit less leases and salaries, the weekly report's figure (`airline_days`); the deposit is the type's price paid up
  front at order (`aircraft_types.price`: A321XLR 2.86M, A350-900 7.01M, A350-1000 7.85M on 28 Oct). Once a line's
  first aircraft is ordered, its other six follow as the cash forecast allows, even if net cash later dips under the
  test, so no day of the line goes unflown. The cash forecast's cushion still applies to every order. The long-haul
  fleet already flying stays as it is, and the A321LR (routes under 7,750 km, in the normal day) isn't long haul for
  this rule. The Scheduling chat checks the test in each evening's proposal. *(since 28 Oct, brief
  `docs/briefs/2026-10-28-long-haul-cash-trigger.md`; history: rule-history.md)*
- **Route first, then the airline, then the aircraft.** The Scheduling chat picks the routes the group should open
  next, then the airline that flies them (hubs first and one airline per city pair, below and §2), then the variant
  that seats the market and reaches the city (the default line, above) and its cabin. That is what gets ordered: the
  plan card, with its routes, variant and cabin (`plan_cards.config_id`), is written when the aircraft is ordered.
  *(since 19 Oct; history: rule-history.md)*
- **Who orders:** Claude recommends what to order; Gitesh orders in the game and says so; Claude logs it. *(since 2 Oct)*
- **Order every evening the forecast allows, not in batches; keeping the order queues full comes first:** after each
  evening's capture, the Scheduling chat looks at each airline's order queues (three delivery lines each, Ryanair two)
  and its cash forecast, and proposes the aircraft that can be ordered and the routes for each, with variant and
  cabin. Where cash allows more than one option, the route we most want to fly decides (market share first, below).
  The proposal goes one airline at a time: each airline's order is decided, ordered and logged before the next is
  shown. Gitesh orders that evening. A line's aircraft (§4) are proposed and ordered the same way, one at a time;
  Today → Orders shows each open line's progress ("XLR line, Pan Am: 3 of 7 ordered (2 arrived)") and when its next
  aircraft can be ordered. *(since 18 Oct; lines since 28 Oct; history: rule-history.md)*
  - **The used market too:** each evening's proposal also looks at the game's used aircraft offers (Aircraft
    Market) and proposes a bid where one on the default line, with at least a year to fly before its replacement at
    10 years (9 years old at most), flies the airline's chosen routes for less than a new order. The most we bid is
    the new aircraft's own price (its factory price's deposit and weekly lease); above that, or when outbid, the airline orders new. Gitesh places the bid and says when the auction closes; Claude logs it, sets
    `aircraft.acquired` to `used`, and writes the plan card as for a new order. *(since 22 Oct; history:
    rule-history.md)*
- **When an airline can order: the cash forecast.** Planner → Today → Orders says who can order now or from when, and
  the safe types; the detail is Performance → the airline → "Cash, next 14 days": captured cash, plus flight
  profit from the last day's bank statement, minus every scheduled lease payment and week-end closing (the weekly salary
  payment). An order is safe when **0.5M stays in hand at the lowest point** after it (`settings.order_cushion`).
  Prices include the cabin. *(since 7 Oct; history: rule-history.md)*
  - **The order's own lease counts:** weekly, from 7 days after it arrives, taken as arriving the day it's ordered (the
    most it could cost inside the 14 days). Its income and its crew's pay are left out; the profit it makes over its
    crew pay is extra buffer. Several orders are tested together, each with its lease. A type never leased yet is
    taken at 10% of its price a week (`settings.lease_estimate_pct`). *(since 8 Oct; history: rule-history.md)*
  - If an airline hasn't been captured, get the capture first. Never use the surplus figure.
  - The forecast is worked out by `cash_forecast()` in the database (several orders tested together with `p_orders`);
    the planner's Performance screen shows it, and Today's Orders the types safe now.
- **The order queues:** each airline has one delivery line per family, and the aircraft on a line arrive one after
  another: an A320-family aircraft (A320neo, A321neo and XLR share the line) every 21 hours, an E195 every 15 hours, an
  A350 every 30 hours (the game's pace, for planning by eye: no calculation uses these three, since the queues read
  each order's own arrival time from the game). Order planning keeps the queues in mind (Today → Orders, each airline's delivery lines): what
  each airline still has to arrive on each line, when each line runs dry, and when a new order's aircraft would arrive.
  An empty line is a line standing idle. A new order joins the end of its line: on an idle line its first aircraft
  arrives one interval after the order, on a busy line one interval after the last aircraft already queued. *(since
  17 Oct; history: rule-history.md)*
- **Market share first, profit second:** every airline grows to take and hold the biggest markets, rivals' included.
  Route choices lead with the largest city pairs (5-star, and the pairs rivals fly most) and prefer shorter sectors where
  they give an aircraft more departures a day; going head to head with a rival is welcome. Profit still has to be
  there: the cash forecast and its cushion, the fare floor, the fix and losing-money marks, hubs first and one airline
  per city pair don't change. *(since 18 Oct; history: rule-history.md)*
- **The openings, ranked: `competition()`.** The routes we most want to fly next are each airline's openings: the pairs on
  its route list that no airline of ours flies (either way), ranked by the city's stars, then the rivals' departures a
  week on the pair (the latest world scan), then the shorter distance, then the pair's code. Each comes with the variant
  from the default line (the smallest size its stars allow, bigger only for reach, the cheapest per seat whose range
  covers it, among the types the airline may buy; an opening no type reaches is left out) and whether hubs first
  allows it (below), with the reason when it doesn't; those it doesn't are listed after the rest. The evening proposal
  (§4) takes its routes from the top of this list: the airline briefing carries the top 20, the planner's Competition
  screen shows them with the market share and the rivals' moves, and `select public.competition(<airline id>);` gives
  them all (`p_limit`). One airline per city pair (§2) still decides between airlines (an opening says which other
  airlines of ours have the pair on their list); on a shared pair the owner comes first and the joiner's
  opening shows only when the owner can't order that evening, marked "owner can't fund tonight" (§2). **In the trunk month** (`settings.trunk_month_from` to `trunk_month_to`, 29 Oct
  to 30 Nov, §4) the trunks come first, shortest first, marked, with hubs first not applied to them; only trunks within
  the A321LR's reach (7,700 km) count that month (§4), and the list still shows the longer ones, which the Scheduling
  chat skips; the other openings follow as always. The list marks trunks; whether
  each makes sense stays the Scheduling chat's judgment. Freighters are no one's rivals: market share, threats and the
  openings' rivals count passenger flights only, by the weekly report's rule.
  **Rivals' connections are shown, never counted** (since 23 Oct): when the evening's scan finishes, the database works
  out each rival's one-stop connections on our pairs (flown and on our route lists): same airline, from the connecting
  airport's minimum connection time to 8 hours, both legs together at most 1.5 times the direct distance
  (`rival_connection_detour_max`), each connecting flight counted once as departures a week. Competition, a route's
  page and the weekly report show them beside direct departures, never added; the openings, the contested test, hubs
  first, the three biggest competitors and the fare pause read direct departures only. *(since 21 Oct; history:
  rule-history.md)*
- **Add a flight, or sold out with fares climbing, by profit per aircraft hour:** a sold-out route is marked **add a
  flight** when its profit per aircraft hour is at or above its airline's middle route, and **sold out · fares climbing**
  when it's below: its price is the fare ladder's (§5), and the airline's page shows the ladder's move for each direction
  beside it. An aircraft hour is the flight's block time plus the type's turnaround (`aircraft_types.min_turn_min`) and
  the turn margin (`settings.turn_margin_min`, 10 minutes): the hours the aircraft can't fly anything else. A route with
  no legs on record has no aircraft hours and is still compared by profit per flight. The fix, losing-money and cash
  rules don't change. Worked out by `route_profit()`, which gives each route's `aircraft_hours` and
  `profit_per_aircraft_hour`. *(since 17 Oct; sold out · fares climbing since 30 Oct, brief
  `docs/briefs/2026-10-30-route-profit-and-fare-ladder.md`; history: rule-history.md)*
- **New routes aren't judged for a week:** a route launched fewer than **7 days** ago gets none of the problem marks
  (losing, fix or reduce), so Today's routes to fix and Performance's Fix or reduce skip it. Its launch day is its
  earliest rotation's (a second daily added later doesn't make an old route new). Sold-out marks (add a flight, sold out
  · fares climbing) apply at any age. The number is `settings.growth_new_route_days` (7). *(since 16 Oct; history:
  rule-history.md)*
- **Hubs first:** until an airline's main hub reaches **750 weekly departures**, every new aircraft goes to the main hub.
  Any other base, whether new or already open (second hubs and focus cities alike), gets an aircraft only to fly
  contested routes: a rival with over 250 departures a week at that base, or over 2 a day on the route itself. A base
  that is contested for one route (Manchester for Amsterdam, say) doesn't open its other routes. **Stations open
  nothing** until the main hub reaches the 750, contested or not (since 22 Oct). Ryanair is exempt. **One exception:
  Kingfisher's six aircraft paid for by the A350 deposits** (three A320neo SHARPs, an A320neo LIGHT for Hong Kong and two
  E195-E2s, ordered 29 Oct) go to Mumbai, on any route, contested or not; the rest of the deposits and Kingfisher's
  other orders go to Delhi until it reaches the 750 (since 26 Oct, six since 29 Oct; briefs
  `docs/briefs/2026-10-26-kingfisher-deposits-new-base.md`, `docs/briefs/2026-10-29-trunk-month-today.md`).
  `competition()` doesn't know this exception: it marks Mumbai's openings "hubs first" and lists them after the rest,
  so for these six aircraft the Scheduling chat ranks Mumbai's openings itself, by the openings' order, ignoring that mark.
  Which bases and routes are contested is worked out from the latest world scan (`hub_progress()`, `competition()`).
  The numbers are `settings.hub_first_departures` (750),
  `contested_rival_weekly` (250), `contested_rival_daily` (2) and Ryanair's `hub_first_exempt`; the growth signals'
  thresholds are the `growth_*` and `pattern_*` settings. *(since 5 Oct; stations since 22 Oct; Kingfisher's Mumbai
  exception since 26 Oct; history: rule-history.md)*

## 4. Scheduling
- **How it runs: every evening, from the order queues; a card with each order.** After the capture the Scheduling
  chat proposes the aircraft to order and the routes for each (§3, "Order every evening"). When Gitesh orders, Claude
  writes the plan card with its routes and cabin (`plan_cards.config_id`: filing fits it and logs its first fit at its
  price, and the planner checks the game's charge against that first fit: Systems → Cabin charges, with one item on
  Today when one doesn't match), checked at both ends. The card stands: when the aircraft arrives, Gitesh schedules it
  in the game as the card says and **files it within a day of arrival**, and the planner checks each card against the
  game. **The background starts from the airline's briefing** (`python3 scripts/briefing/brief.py <airline>`,
  `scripts/README.md`), which gathers its money, fleet, routes, hubs, deliveries and plan cards with their check,
  to-dos, fare plan, rivals from the latest scan (with its date) and the capture's state in one step; anything more
  comes from the call the map's guide names (`docs/architecture.md`, "Which call answers which question"), not from
  guessing at tables. *(since 19 Oct; the cabin charge check since 21 Oct; history: rule-history.md)*
- **Fly each aircraft as much as it fits:** the Saturday review lists every aircraft under **12 block hours a day** and
  whether one more short rotation fits it, Ryanair's and Virgin's first. Tails' own flag stays at
  `settings.aircraft_block_target_h` (10). *(since 18 Oct; history: rule-history.md)*
- **Flight numbers ascend through the aircraft's day:** on every plan card the first departure of the day (local time at
  the base) takes the lowest number, and each later flight the next, the way out odd and the way back the next even.
  A card that is retimed is renumbered to keep that order if it isn't filed yet; filed aircraft keep their numbers.
  *(since 2 Nov, Gitesh)*
- **Every aircraft is named by its tail number and base:** whenever any chat mentions an aircraft or one of its
  flights (an order, a plan card, an arrival, a retime, the connection audit, a proposal), it gives the registration and
  the base it flies from, e.g. "N019AW (JFK)". For an order not yet registered, the airline, variant and base.
  *(since 19 Oct; history: rule-history.md)*
- **The planner mirrors the game.** Routes and aircraft enter the planner only once they're in the game; plans live on
  plan cards. *(since Sep)*
- **From 29 October to 30 November, every new order fortifies the trunk routes:** a trunk route is any route between two of our
  bases (hubs and focus cities, any of our airlines). Orders that month add flights on trunk routes we fly, and open
  trunk routes we don't, until each is fortified. *(from 29 Oct to 30 Nov, started early on 29 Oct; within the A321LR's reach since 28 Oct;
  brief `docs/briefs/2026-10-29-trunk-month-today.md`; history: rule-history.md)*
  - **Fortified** means it no longer sells out: flights are added while a trunk runs at 95% or more
    (`settings.growth_ready_full_share`), and stop once its loads fall below that.
  - **Short-haul trunks first, long-haul after:** domestic and in-region trunks (the shuttles between an airline's own
    bases, and Europe's and China's short pairs) are fortified first, contested pairs against a top-3 competitor
    ahead of the rest; long-haul trunks (transatlantic, India–Europe, India–China) wait until those no longer sell
    out. Within each group, adding to the trunks we fly and opening those we don't (within the A321LR's reach, below)
    are chosen together, by profit per aircraft hour where flown and by market size where not. On a trunk between two
    airlines' bases (a shared pair, §2) the next flight goes to the owner when it can fund it that evening, otherwise
    to the joiner. *(short-haul first since 4 Nov, Gitesh: "long haul is not yet that competitive"; shared pairs since
    5 Nov; history: rule-history.md)*
  - **Hubs first is suspended for trunks in the trunk month:** any base can take an aircraft for a trunk route. The aim
    is to connect every pair of our bases and fortify them first, before other players take these strongest routes.
    **Fillers:** where a trunk aircraft's day needs more to make sense (hours, maintenance), it may also fly fillers
    from the same base, contested or not; hubs first doesn't apply to them. A filler can be anything that isn't a
    trunk: an added flight on a route we fly, or a new route to a city that isn't our base. The Scheduling chat takes
    fillers from the **filler list** first (non-trunk routes that sell out, each with any condition, kept as a to-do on
    the planner's board and added to at each review), then from the base's openings in their order. A base doesn't add
    non-trunk flights or routes on their own: a filler only rides on a trunk aircraft's day. One airline per city pair
    (§2) still applies, and so does the cash forecast's cushion. *(fillers since 29 Oct; added flights and the filler
    list since 29 Oct)*
  - **Only trunks that make sense:** a pair is opened only where the market is there and the route makes business sense
    (no Kolkata–US direct, say), within the A321LR's reach (below). Munich, Milan Malpensa, Mumbai, Los Angeles
    and Dallas count as bases; no base is on hold.
  - **Only trunks the A321LR or smaller can fly:** November covers trunks within the A321LR's reach (7,700 km, the
    default line, §3). A longer trunk (A321XLR or A350 distance) isn't part of the month; it waits for long haul's cash
    test (§3) like any long-haul route. For November's trunks within that reach, reach first (§3) and Malaysia's
    feeder-first order (§2) are set aside.
  - **Shortest to longest:** new trunks open in order of distance, shortest first, while keeping every delivery line
    filled (an idle line takes the shortest trunk its family can fly). `competition()` lists them so from 29 Oct to
    30 Nov (`settings.trunk_month_from`, `trunk_month_to`), the trunks beyond the A321LR's reach included, which the
    Scheduling chat skips. The plan: `docs/briefs/2026-10-20-november-trunks.md` (its A350 trunks set aside 28 Oct).
- **Maximise connections at both ends:** an arrival lands at least the airport's minimum connection time
  (`world_airports.mct_min`) before the departures it feeds, with no extra margin (`settings.connection_buffer_min`,
  0). Plans and retimes aim for connections within 4 hours of the arrival (`settings.plan_connection_target_h`): the
  optimiser counts those first, and the plan card's check shows how many fall within it. A connection still counts up
  to 8 hours (`connection_max_wait_h`), everywhere. Every new plan card and every retime is checked at both ends.
  *(since 6 Oct; the 4-hour target since 27 Oct, brief `docs/briefs/2026-10-27-connection-waits.md`; history:
  rule-history.md)*
- **Use each aircraft as much as possible.** No fixed floor on flying hours (the Saturday 12-hour list and Tails' 10-hour mark are flags, not floors); options show hours a day next to
  connections, and check whether one more short rotation fits. *(since 7 Oct)*
- **Night slots are fine.** *(since 27 Sep; history: rule-history.md)*
- **Maintenance at or above 100% is firm** (`settings.maintenance_min_pct`; `maintenance_target_pct` is also 100, so
  nothing is flagged at 100% or more), **and no stretch longer than 40 hours** (`settings.maintenance_max_gap_h`)
  between two ground stops that count for maintenance: the plan card's check and Tails flag a longer one. Gitesh checks
  each aircraft's maintenance in the game when he files it. *(since 28 Sep; the 40 hours since 28 Oct; no 105% aim
  since 4 Nov; history: rule-history.md)*
- **Long haul flies in 7-day lines:** routes at or beyond 7,750 km (`settings.line_min_km`), whose round trip with
  turns and a maintenance stop doesn't fit in a day (nearly every A321XLR route and every A350 route), fly in 7-day
  rotating lines of 7 aircraft (`settings.line_aircraft`) of one type at one airline, each a day apart, so every route
  on the line flies daily at the same time. Shorter routes keep the 24-hour day. An airline starts a line only once it
  passes long haul's cash test for the line's type (§3). The Scheduling chat plans a line with the planning library's `optimise-line`
  and adds it to the planner (`plan_lines`, `scripts/README.md`); each of its aircraft is ordered as any order (§3),
  with its plan card written from the line at the next free place, and Gitesh sets it up in the game with the schedule
  editor's copy and offset. *(decided 27 Oct, built 28 Oct, #118 to #121; the cash test since 28 Oct; brief
  `docs/briefs/2026-10-27-long-haul-lines.md`; history: rule-history.md)*
- **Turns:** the game's turnaround plus a 10–15 minute margin (`settings.turn_margin_min`, 10); 5 minutes is tolerated
  only on the busiest aircraft where 15 won't fit. *(since 25 Sep; history: rule-history.md)*
- **A second daily** goes wherever it makes the most connections, with no spread of our own: at least 5 minutes
  from the other flight on the route, Gander's house rule (`world_rules.same_route_gap_min`, §9), and further apart
  only when there's a business case. `settings.second_daily_gap_h` is 0, so the optimiser and Routes check only the
  house rule. *(since 15 Oct; history: rule-history.md)*
- **Service codes by distance:** every leg carries the service profile its route's distance calls for: S1 under 800 km,
  S2 from 800 to 1,500 km, S3 over 1,500 km; Ryanair R on every route (`service_profiles`, Reference → service
  profiles). The plan card's service check marks a wrong code in red, and it's fixed before the card is filed.
  Each weekly market read also checks the game: a pair whose service profile in the game differs from its distance's
  code or from the planner's legs is an item on Today (Service in the game) until it's fixed in the game (since 30 Oct;
  `market_service_checks()`). *(since 10 Oct; written into the manual 21 Oct)*
- **Block time** = 25 minutes (`settings.block_allowance_min`) + distance ÷ speed: A320 family 840 km/h, E-jets 830,
  A350 910 (`aircraft_types.cruise_kmh`).
- **Three banks per hub;** bank times are in `airline_bases.bank_times` (the planner's Reference → hubs), the bank
  windows in `settings.bank_arrival_window_min` and `bank_departure_window_min`. Connections come first; an unbanked
  flight still earns. *(since 23 Sep)*
- **New airlines launch short-haul,** one daily rotation per route, breadth first. *(since 26 Sep)*
- **Everything flies direct:** no tag (fifth or eighth freedom) flights. *(since 20 Sep)*
- **Ryanair stays inside the game's EU zone:** EU-27, the UK, Norway, Switzerland and Iceland. Turkey, Morocco, the
  Balkans and long-haul are out. *(since 25 Sep)*
- **London:** for airlines other than Virgin, new London routes go to Gatwick before Heathrow; existing Heathrow flights
  stay. *(since 26 and 28 Sep)*
  New Virgin Heathrow routes (Manchester and Edinburgh to Heathrow, as feeders for the group's long-haul there) are a
  late-game step, once the other hubs are built out. *(since 21 Oct; history: rule-history.md)*

## 5. Cabins and fares
- **The cabin is chosen by distance with each order, recorded on its plan card and fitted in the game when the
  aircraft arrives:** each route is in a distance band, **Leisure under 3,500 km, Leisure Plus from 3,500 to under
  6,500 km, Comfort from 6,500 km** (`settings.cabin_leisure_max_km`, `cabin_leisure_plus_max_km`), and the band
  taking more than **65% of the aircraft's block time** (`settings.cabin_route_share_pct`) decides; with no band over
  65% (an aircraft flying several ranges about evenly), the layout with the most seats (Leisure). Distance alone
  decides: no market or route choice overrides it. Demand differences are met by the fare ladder, not the layout. A
  layout the variant doesn't have yet is set up in the game (§3). Ryanair flies Standard (economy only) everywhere. We
  don't refit: the current fleet keeps its cabins. *(since 26 Oct, brief `docs/briefs/2026-10-26-cabin-layout-by-distance.md`;
  the 65% band test and no route override since the same day; history: rule-history.md)*
- **Fares:** new routes launch at 100% of the standard fare in both cabins; Ryanair 85%, economy only
  (`settings.fare_launch_pct`, with Ryanair's override). Weak routes get cut rather than launched cheap. **A new
  flight on a route already flown launches at that route's level** (the plan card shows it), not at launch fare. The
  planner's **Price %** on a frequency (Routes, and filing on Tails) is a record only: it stores the launch level, nothing
  calculates from it, and the fare actually charged is the route's level, set in the game by the fares script.
  *(since 20–21 Sep; the new flight's rule since 21 Oct; history: rule-history.md)*
- **The fare ladder, every Saturday.** Each direction of each cabin of each route has a **level** (A→B and B→A apart:
  "out" from the route's hub, "back" to it): its fare as a % of the game's default price (launch: 100%, Ryanair 85%).
  At the Saturday review, from the week's captured flights in that cabin and direction only:
  - **up 5 points** when every flight sold out (at least 5 departures that way in the 7
    days), then that direction holds the next Saturday (`settings.fare_ladder_up_hold_weeks`, 1);
  - **hold** when 90–99% sold out;
  - **down 5 points** when under 90% sold out, then that direction holds for 2 weeks
    before climbing again.

  The hold after a step up is there because bookings open 3 days ahead (§9): the week after a change mostly flies at
  the old price, so a direction is next judged two Saturdays on, on a full week at its new level. A direction that
  didn't move is judged every Saturday. *(the hold after a step up since 26 Oct, brief
  `docs/briefs/2026-10-26-fare-ladder-hold-after-step-up.md`)*

  Passengers book each direction separately (§9), so one direction can sell out while the other doesn't. **The whole
  route, both directions together,** decides four things: new routes start after their first 7 days (§3); **a route
  that gained a frequency in the last 7 days holds** for that week (`settings.fare_ladder_capacity_hold_days`, 7: its
  newest rotation under 7 days old, its first older), so the ladder judges it at its new size, not on the drop the
  extra seats cause; the rival pause (below); and whether another player flies the pair (the 60% floor). Each
  direction's level is its own latest fare plan row, or a row for both directions if that is later; the rows written
  before 26 Oct are for both, so each direction started from its route's level. Every plan card shows the fare level
  of each route it flies, each leg its own direction's, so a new flight is priced like the rest of its route that way;
  in AS$ too where the market pages have read that direction's default price (since 4 Nov).
  **A direction whose captured fares don't match its level is set back to it:** when any flight of its latest captured
  day that way is more than a point off, the planner lists a change for that direction at its level, first, and the
  fares userscript makes it with the week's changes; not for a direction on the fare plan this week, a new route, or one
  not captured since its route's newest flight launched. **The level is measured against the game's default price**,
  read each week from the Market Analysis page (§7): a flight's fare ÷ that direction's default price; where the market
  pages haven't read the pair yet, against the direction's first captured fare as before (its fare on 21 Oct, when
  every route was at its launch level, or a later route's first fare, taken as its launch level). The market page's
  current price is only the highest of our flights, so each flight's fare still comes from the nightly capture. *(the
  default price since 4 Nov, spec `docs/specs/2026-11-04-fare-default-from-market.md`; history: rule-history.md)*
  **Under launch, two jumps** (since 23 Oct; each direction on its own since 26 Oct: its window and its judgement from
  that direction's flights only; judged by loads since 26 Oct): a cabin at launch that the ladder would hold there (under
  90% sold out), averaging under 80% full over 14 days with at least 10 flights, all at launch, **jumps to 80%** of the
  default price (Ryanair, launching at 85%, to **75%**) and holds 2 weeks from the day the captures see it. Then the
  ladder judges it on its loads like any direction: sold out, it climbs a step (and holds the next Saturday), on through
  launch to the cap; 90–99% sold out, it holds; under 90% sold out **and** averaging under 80% full
  (`fare_under_launch_load_pct`) over the 14 days since the captures saw the jump, it **jumps to 60%** and holds 2 weeks
  the same way; under 90% sold out but 80% full or more, it holds at 80% and is judged again the next Saturday (since
  2 Nov).
  At 60% and still under 90% sold out, it holds there and is marked **cut or keep?** for Gitesh at the Saturday review
  (a route that isn't losing money is most likely kept), and it never jumps again. Under launch the ladder only climbs
  or holds (no 5-point cuts). The numbers are the `fare_under_launch_*` settings (Ryanair's levels its own row).
  Otherwise the level never goes under launch, nor under the 60% floor where another player flies
  the route. **For now it goes
  at most 20 points above launch** (120%, Ryanair 105%), with one step and one cap for every airline *(Pan Am and China
  Eastern back to them since 22 Nov; history: rule-history.md)*; the cap is lifted
  only once loads and image show it's safe, and the fares script's limit (below) moves in the same rule change when the
  cap or floor would reach it (a check turns red until it does).
  **A rival starting on the pair pauses that route for a week:** when a world scan of the last 7 days shows a rival
  that started on the pair (none in the scan before it) or added at least `settings.competition_threat_min_weekly` (7)
  departures a week, the route holds until 7 days after that scan ("rival Air China started here on 22 Oct: paused
  until 29 Oct"), checked after a new route, too few departures, the hold after a step down and a new frequency, and
  before the sold-out share; the threats are `competition()`'s (passenger flights only: a freighter never pauses a
  route), and Today lists the latest scan's.
  The planner works out each direction's level and Saturday's moves, and lists the fewest changes to make in the
  game: **Ticket price adjustment** with the calculation baseline **default price**, so each change sets the level
  itself, **route by route only**, one change per direction that moves (From A to B, or From B to A; both classes
  ticked where its two cabins go to the same level): never a whole base, so routes under 7 days old are never touched.
  The fare plan records each with its direction and the next capture ticks each off by that direction's fares.
  **The fares userscript makes them** (`capture/fares_apply.user.js`): after **Put on the fare plan** in Performance,
  Gitesh presses **Apply fare plan** in the game and watches. It reads this week's planned changes the captures haven't
  seen yet (`capture_fare_actions_by_airline()`, one airline at a time, with the capture key), shows each airline's count and asks once, then makes them
  for every airline, one at a time, 2 seconds apart, changing prices only, and stops at the first problem, saying which
  change and why; **before making anything it refuses every change whose level is under `settings.fares_script_min_pct`
  (55) or over `fares_script_max_pct` (135) % of the default price**, its own limit just outside what the ladder can
  reach, saying which change and why; run again, it reads only what's still unseen. *(the limit since 15 Nov, to-do 218
  step 3, option B, and to-do 247; spec `docs/specs/2026-11-15-self-updating-scripts.md`)* Never on a schedule or without him watching. The
  simulogics terms (§5.3) forbid scripts in general, but Gander is an exclusive world whose owner sets the rules (§9):
  every script Gitesh chooses to use is allowed there; no need to ask the owner.
  **Shared pairs have one ladder** (§2): the owner's ladder judges each direction and cabin on both
  airlines' flights together, with the owner's step, cap and launch level, and a frequency added by either airline
  holds the pair for the week; the joiner's directions follow the owner's level and list only set-backs to it, applied
  by the fares script like any set-back, so the joiner's price follows the owner's plan within a day. The review
  presses Put on the fare plan for the owner before the joiner. *(since 5 Nov, decided 4 Nov)*
  Fare moves never appear in Needs attention. The numbers are settings (step, up, down, hold weeks, cap, and the hold
  after a new flight, `fare_ladder_capacity_hold_days`). *(since 21 Oct; per direction since 26 Oct, brief
  `docs/briefs/2026-10-26-fare-ladder-per-direction.md`; history: rule-history.md)*
  **What the ladder did:** Performance's Fare results board (each airline's page, under its fare ladder) and the weekly
  report show each repriced direction's level now and its loads and profit a flight before and after, against the rest
  of the airline. *(since 3 Nov, spec `docs/specs/2026-11-03-fare-results.md`)*

## 6. Interline
- **Our airlines interline with each other.**
- **One outside partner per foreign airport, the one that feeds us most:** at every airport an airline of ours flies to
  outside our base countries (the countries of our hubs and focus cities), that airline signs the one local airline
  that adds the most onward places, at least 3, in the latest world scan. A place counts only if neither that airline
  nor one of its signed partners already reaches it (regional Japan is ANA's, so it doesn't count for China Airlines).
  Any country, Europe and the Americas included, and Ryanair too. A country can have more than one partner when they
  serve different airports. *(since 2 Nov, brief `docs/briefs/2026-11-02-interline-rules.md`; places beyond signed
  partners since 3 Nov; history: rule-history.md)*
- **Never a competitor or a hub carrier:** no partner that is one of that airline's three biggest competitors (the
  weekly report's, `competition()`); none whose hub would take our transfer passengers, that is, one that already sells
  connections over its hub between our airports or on our long-haul flows (the Gulf and Turkish carriers, Singapore
  Airlines, Cathay Pacific, Asiana and Korean Air today; Aer Lingus at Dublin for Virgin's Atlantic flows; judged from
  the scan's connections, `scan_rival_connections`, not a fixed list); and none based in one of our base countries,
  where the partner is our own airline. Their requests are declined. *(the Gulf carriers since 5 Oct; the rest since
  2 Nov; hub carrier judged from the scan since 3 Nov; history: rule-history.md)*
- **Incoming requests are accepted unless the airline works against us:** a hub carrier, a top-3 competitor of one of
  our airlines, one based in our base countries, or one whose contract would route our passengers round one of our
  hubs (an Australian carrier for Kingfisher, say: India–Oceania goes via KUL, §2). A harmless request is accepted
  even when it adds little, since a denial is remembered by the player and a contract costs a few staff. The 3-place
  test applies only to the requests we send. *(since 2 Nov, Gitesh)*
- **Our hubs come first:** no partner, requested or accepted, whose hub competes with another of our airlines' hubs
  for the same flow (Bangkok or Singapore against KUL for India–Asia, say), even when it isn't that airline's own
  competitor. *(since 2 Nov, Gitesh: Thai and Qantas declined for Kingfisher)*
- **The partner follows the network:** the plan card that opens a foreign airport names its partner, Gitesh sends the
  request when he sets the aircraft up, and the Scheduling chat records it on the Interline screen. The Saturday review
  lists partners that have become a top-3 competitor or a hub carrier (cancelled: the contract ends with that
  accounting week), airports still without one, and requests unanswered for two weeks (the player may be inactive:
  withdraw and ask the next-best airline at that airport, or leave it if there is none). Results are reviewed at the
  5 Dec monthly session: routes to partnered airports should climb the fare ladder faster; if not, keep only partners
  adding 10 or more places. Deferred to that session: SWISS (Ryanair, Virgin), Aer Lingus (Virgin), Garuda (Malaysia's
  #3 competitor, signed). *(since 2 Nov; two-week check since 3 Nov)*

## 7. Recurring work
- **The capture, twice a day by itself and whenever Gitesh presses:** at **09:30 and 21:30 UTC** (15:00 and 03:00 in
  India) the database's scheduler asks GitHub to start the **unattended capture** in `equinox-backups`
  (`private.capture_dispatch()`), which signs in to the game in a hidden browser (Gander's own **Play** button only,
  never a world that costs credits), presses "Capture all airlines" with its own capture key, and signs out. It
  captures loads, finances and payments straight into the tables, then the world scan and the market pages when they're
  due (below) (`game_flights` and the rest); for its key it never sets salaries (`settings.unattended_salaries`, false;
  `unattended_scan` and `unattended_market` true), but reads and stores them for the salary table (below;
  `unattended_salary_read`, true), and is refused by the fares and the aircraft evaluation. A run that
  doesn't end with every airline "all good" fails, and GitHub emails Gitesh; Today warns when there has been no good
  run for `settings.capture_unattended_warn_h` (14) hours, and the Systems board has its line. A run is skipped while a
  capture is running. **Gitesh's own press**, on his Mac only (Tampermonkey in Safari; no scripts on the iPhone since
  15 Nov), is what sets salaries (below); whichever capture comes first after the scan or the market pages fall due
  does them. The capture, fares and aircraft evaluation scripts on the Mac take each new version from the raw file on `main` by themselves,
  so a merge reaches the Mac without him looking; each keeps the capture key in Tampermonkey's own storage (typed
  once), and stops before doing anything when a newer version is out (since 15 Nov, to-do 247, spec
  `docs/specs/2026-11-15-self-updating-scripts.md`). A day's loads count as complete once every active
  airline has been captured for it. Loads are typed in by hand (Systems → Manual entry) only if a capture fails.
  *(the press since 7–8 Oct; the unattended capture since 11 Nov, decided 10 Nov, briefs
  `docs/briefs/2026-11-10-unattended-capture.md`, option C, and `docs/briefs/2026-11-10-unattended-capture-scope.md`,
  option B, spec `docs/specs/2026-11-10-unattended-capture.md`; history: rule-history.md)*
  - **Then the world scan, when one is due:** after the last airline, the capture scans the world if the latest finished
    scan is at least `settings.scan_every_days` capture days old (1: every evening). It reads the same pages as
    `gscan.py`, at its pace (every airline in Gander with its schedule, then the airport pages for our bases, the big
    rival hubs and the latest scan's 20 busiest airports), and sends them with the capture key (`capture_scan()`). It
    takes a few minutes more (about 5); keep the tab open. The panel shows "World scan: 120 of 163 airlines…", then
    "World scan done", with a Stop button throughout; a page reload carries on where it was. No scan if a capture page
    failed that evening; a failed scan page is logged and skipped, and with more than 10% of the airlines failed the
    scan isn't finished, so the Systems board keeps the last finished one. Raise `scan_every_days` to 3 (about twice a
    week) if the evening gets long. *(since 21 Oct; history: rule-history.md)*
  - **Then the market pages, once a week** (since 30 Oct, capture 1.9; the Pricing panel since 4 Nov, capture 1.11): after the world scan, when the latest finished
    market run is at least `settings.market_every_days` (7) capture days old, the capture reads the game's Market
    Analysis page for both directions of every pair we fly (about 686 pages, 10 to 12 minutes; keep the tab open),
    switching to each pair's airline first. If a listing filter differs from our setup (every class and status, own
    flights shown, grouped by flight) it sets it back; it never submits the Pricing or settings forms. It keeps the
    figures only (`market_reads`, `market_fares`, `market_shares`, `market_weeks`, `market_prices`: each airline's fares
    by class, the game's passenger share, our service profile on the pair, the pair's weekly seats and price, and since
    4 Nov each class's default and current price from the page's Pricing panel, read only), and more than 10% of
    pages failed leaves the run unfinished, as the scan. The route page, Competition (the game's share beside the
    scan's), the weekly report and the Systems board's market line read them, and since 4 Nov the fare ladder reads the
    default price (§5); nothing in the openings does. *(since 30 Oct, brief `docs/briefs/2026-10-29-market-pages.md`;
    the default and current price since 4 Nov, spec `docs/specs/2026-11-04-fare-default-from-market.md`; history:
    rule-history.md)*
  - **Rivals' fleets, with every scan** (since 23 Oct, capture 1.8): after each airline's schedule the scan reads its
    overview page (its Fleet table and general figures; about 171 more pages, about 3 minutes) and keeps each rival's
    fleet and aircraft on order by type (`scan_airline_fleet`, `scan_airline_profile`, kept for good). A failed overview
    page is logged and skipped and never counts towards the 10% that leave a scan unfinished. Competition and the weekly
    report's three competitors show each rival's fleet with the change since the week-before scan, and flag a rival whose
    aircraft on order reach 25% of its fleet with at least 5 on order (`rival_orders_flag_pct`, `rival_orders_flag_min`),
    and one with aircraft on order and no flights yet; the flags feed nothing else. *(since 23 Oct; history:
    rule-history.md)*
  - **Each page is checked as it arrives** (#21): ok, short or broken. Loads are short below 90% of the airline's
    flights scheduled in the page's window (the 24 hours before the capture, a new rotation counting from the day after
    it launched, and a new aircraft only once a capture has shown it flying; setting `capture_loads_min_share`); a bank
    statement (the game's whole last 24 hours, sent in parts of at most 500 lines since capture 1.16) is judged once, on
    all its parts together: short with no lines, or below half the median of the airline's recent nights
    (`capture_statement_min_share`), and broken when a part is missing; when its oldest line is more than 15 minutes after
    the airline's previous statement capture, the note says which hours no capture read, and the verdict is unchanged;
    events or an income statement with no rows are short; a balance sheet without the cash account (2800), or a page that
    doesn't read, is broken. The capture's panel ends each airline with "all good"
    or what came in short or broken ("loads 12 of 78 flights"); Today's capture line and needs attention show a short or
    broken page the same night, and the Systems board shows each airline's verdict. **If a page comes in short or
    broken, capture that airline again** while the game's last 24 hours still hold the loads. A saved evening of each
    page kind is tested on every pull request. No alert outside the planner: a missed evening still shows on Today after
    26 hours. *(since 14 Oct; the statement in parts since 10 Nov; history: rule-history.md)*
  - **The fleet pages:** after each airline's other pages, the capture reads every fleet of the airline (the fleet list
    and each fleet with aircraft) and checks each page as it arrives: short with no aircraft rows, broken when it
    doesn't read; Today's Fleet group then lists the game's maintenance under `settings.maintenance_min_pct`, no
    pilots, seats that don't match the planner's cabin, and an aircraft in the game but not the planner or in service
    in the planner but missing from that night's fleet pages (only when every fleet page of its airline came in ok),
    an aircraft within 60 days of its replacement age or past it (§3, replacement by age), and one marked new that is
    older in the game than its time with us by more than 0.2 years (looks used). An aircraft not delivered yet (on order
    in the planner, or listed by the game at the factory with no seats and no pilots) is left out of these until its
    first fleet capture after it arrives. *(since 22 Oct; undelivered left out since 26 Oct)*
- **Salaries, in the evening capture:** for each of our airlines, after its fleet pages, the capture (since 1.12) reads
  the game's Employee overview page. A position at or above its country average is left alone; one below it is set to
  the average plus `settings.salary_above_average_pct` (5%), rounded to a whole AS$, with the page's own adjust, one
  position at a time. **A salary is never lowered.** The panel says per airline "salaries: 3 raised to 5% above the
  country average" or "salaries: all at or above the average". A salary page that doesn't read is said in the panel and
  skipped: it never stops the capture or counts as a failed page. Every capture that reads salaries (each press, and
  the unattended runs while `settings.unattended_salary_read` is true, which read but never set) stores each airline's
  positions from the Employee overview page and its country page's averages (the airline's `game_country_id`), and the
  planner's salary table (Systems → Salaries, and one item on Today) flags a position whose next week's salary is more
  than `settings.salary_flag_pct` (1%) under or over its target, the country page's average plus 5%; a position with
  no staff is never flagged. The capture never lowers a salary: Gitesh lowers the ones over target by hand. There is no
  separate salary script. *(since 5 Nov, brief `docs/briefs/2026-11-04-salaries-in-capture.md`; the salary table since
  16 Nov, brief `docs/briefs/2026-11-15-salaries-unattended.md`, Outcome, spec `docs/specs/2026-11-16-salary-table.md`;
  history: rule-history.md)*
- **Every Saturday:**
  - first, and on its own, the fare plan: the week's moves on the fare ladder (§5), reviewed together and put on. It
    never waits for the rest of this list. When the Saturday session slips, the fare plan is still done on Saturday or
    as soon after as Gitesh can, because each day late is a day at last week's fares.
    *(first and on its own since 11 Nov; history: rule-history.md)*
  - then the document check (about 5 minutes): the project's copies of the manual, playbook, map and decisions
    match the repository; no document states a retired rule; the playbook refers to rules rather than stating them; and
    memory holds no game rules. Facts are fixed on the spot; anything needing a ruling goes to Gitesh one at a time.
    *(since 21 Oct; history: rule-history.md)*
  - the world scan runs with the evening capture (`scan_every_days`, above), so the report and gander monthly read
    this week's rivals; if the Systems board shows it old (amber over 8 days), run `scripts/scanner/gscan.py` by hand
    first (the Saturday chat; about 5 to 10 minutes). *(since 21 Oct; history: rule-history.md)*
  - the weekly report: a PDF briefing written for a CEO, written from scratch each week around what mattered that
    week. It has no fixed sections and no standing tables: Claude reads the week's figures first, picks the few things
    a CEO should know, and writes the report around them, with a table or chart only where it makes one of those
    points. Every figure comes from the database. It draws on whatever the week calls for: competition by market (for
    the group and each airline), risks, opportunities, our plan and progress, route profit, growth signals and
    fare-plan results (Performance's Fare results board, from `fare_results()`), each airline's net cash a day (flight
    profit less leases and salaries) against the price of one aircraft, the pace towards an aircraft a day per
    airline, and each of our airlines against its three biggest competitors (the three outside airlines with the most
    weekly departures on its own city pairs in the latest scan, each with its size and growth against the week-before
    scan beside our airline's, read from `competition()`: its `competitors` and `self`). It is the only investor
    report: on the first Saturday of the month it adds a page on the month just ended (month-on-month figures and the
    month's decisions). *(since 5–8 Oct; from scratch each week since 11 Nov; history: rule-history.md)*
  - the connection audit across all hubs (valid connections, near misses, and retimes of 30 minutes or less;
    *since 27 Oct, brief `docs/briefs/2026-10-27-connection-waits.md`*);
  - the weekly review together: aircraft under 12 block hours a day (§4), orders and
    hubs first, interline partners (§6: any that became a top-3 competitor or hub carrier, airports without one), and
    the shared pairs (§2; Performance's Shared pairs row): both airlines' flights, loads and level together, and a joiner whose flights
    don't fill while the owner's do is a frequency to take away, not a price to cut.

  *(since 5–8 Oct)*
- **Every Saturday at 03:43 UTC (09:13 in India), the newsroom roundups, by themselves:** a scheduled task in Gitesh's
  Claude account ("Newsroom roundups"; not in the database or on GitHub) reads what each airline has added since its
  last roundup, writes one post per airline by the newsroom rules (§8) and publishes it (`site_admin()`; `site_posts`
  with `auto` true), with nobody watching. It changes nothing else. A Saturday it misses is made up by the next run,
  which takes everything since the airline's last roundup. Its instructions are the task's own prompt, so a change to
  the newsroom rules is made there too. *(on trial 14 Nov, kept 15 Nov, Gitesh; history: rule-history.md)*
- **Every minute, the stored figures** (`pg_cron` job `equinox-figures`, `private.figures_refresh()`): when no capture
  is running and a capture, world scan or market run has landed (or a planner save is over a minute old), every figure
  the planner shows is worked out again at one moment and stored as a new set (about 30 s; one `job_runs` row, job
  `figures`); then the route pages, a few each minute (419 in about 30 minutes). A figure that fails keeps its previous
  answer. *(since 11 Nov; spec `docs/specs/2026-11-11-stored-figures.md`)*
- **Every night, after the capture:** an automatic backup copies the database and the site's files, restores the copy
  to prove it works, uploads it to Cloudflare R2 and reports the result. Each night's copy is kept 30 days. The
  month's first is kept for good, in R2 and as a file on a GitHub release in the private repository `equinox-backups`,
  where the backup job lives. Copies no longer go into git. Each run's R2 key is recorded in `backup_runs`. The
  database rehearsal reads last night's copy from R2 with a read-only key. Live data never goes into the
  code repository (small test samples aside, see §1). The planner warns on Today if there's no good copy from the last
  30 hours. To recover, see the README in `equinox-backups`. *(since 8 Oct; history: rule-history.md)*
- **Every day, inside the database (Supabase's scheduler, `pg_cron`; no key leaves the database):**
  - **10:00 UTC, the snapshot fallback:** if no complete capture took the daily snapshot for the evening just ended, the
    job takes it anyway, marked incomplete, with each airline's cash from its latest balance; it also fills any day
    since the history began that has none.
  - **10:20 UTC, the clean-ups:** raw capture pages older than 14 days are deleted. Statement lines older than
    `settings.statement_keep_days` (3) days are deleted only while `settings.statement_cleanup_enabled` is true, and
    only once every one is in `game_flights` or `game_payments`; the raw pages (14 days) and the nightly backups (30)
    still hold them. The scheduler's own log (`cron.job_run_details`) is kept `settings.cron_log_keep_days` (7) days.
    Since 15 Nov the world scans too: a scan older than
    `settings.scan_keep_days` (14) days loses its rivals' connections (`scan_rival_connections`), and its rows in the
    two summary tables (`scan_rival_connections_week`, `scan_airline_airports`) unless it is the week's kept scan (the
    first finished scan on or after each Saturday). The latest finished scan is never touched, whatever its age. The
    note gives each count and the days used. *(since 15 Nov; statement lines 3 days and the scheduler's log since 19 Nov;
    history: rule-history.md)*
- **Every night, after the backup: the monthly archive.** Detail more than one full calendar month old (each flight,
  payments ahead, world-scan schedules and airport pages; the change log after 12 months) is exported to R2 and to
  that month's release in `equinox-backups`, both copies are read back and checked, and only then deleted, through a
  guarded database function that refuses anything else. Only the first night on or after the 1st has work to do
  (October leaves on 1 December); a month that fails is tried again the next night. The daily history (`airline_days`,
  `route_days`) stays for good, and so do the week's kept scan's summaries (the clean-ups above) and each week's
  rivals by pair: from the first finished scan
  on or after each Saturday, every airline's weekly departures on every pair (`scan_pair_airlines`, since 23 Oct), so a
  route's *Rivals on the pair* reaches back past the archive (every evening's scan for the last month, weekly points
  before).
- **Every job writes a row to `job_runs`,** and the planner's Today warns when the last good backup is more than 30 hours
  old, the latest snapshot is more than 30 hours old (or the 10:00 UTC job hasn't run for 30 hours: the scheduler may
  have stopped; restart it from Supabase's settings), the month's archive hasn't run by the 3rd, the nightly database
  rehearsal on `main` has no result for 36 hours, or any job's last run failed. *(since 11 Oct; the rehearsal since
  15 Nov; history: rule-history.md)*
- **The Systems board, at the top of Systems** (#23), is where "all good" shows: one line each, green, amber or red, for
  each airline's evening capture (when, and its verdict), the daily snapshot (taken by the capture, or by the fallback
  and so incomplete), the nightly backup (last good copy, restore check, size), the monthly archive (this month's
  state, due by the 3rd), the clean-ups, the nightly database rehearsal on `main` (green under 36 hours, amber to 60,
  red beyond or when it failed; *since 15 Nov*), the world scan's age (amber over 8 days, red over 15), the planner's own build
  (the time and change it was built from: after a merge, a time that hasn't moved means the deploy failed), and the
  usage the database can measure against its triggers (§1): database size (350 MB), the report PDFs in `site_reports`
  (50 MB) and the size of `site_public()` (500 KB), amber from 70%, red at the trigger. The marks use needs attention's
  limits above (capture 26 and 48 hours, backup and snapshot 30 hours). Today's needs attention keeps listing the
  problems. *(since 14 Oct; history: rule-history.md)*
- **First Saturday of the month:** gander monthly and the monthly strategy session, and the weekly report adds its
  page on the month (above). Also a look at Supabase's usage page for what the database can't see: egress against §1's
  4 GB and the website's calls a day against #20's 1,000 (*Decided, not yet built*). The database's size, the report
  PDFs and the size of `site_public()` are on the Systems board. *(since 8 Oct; history: rule-history.md)*

## 8. Writing, website and newsroom
- **Writing for Gitesh:** he mostly reads on his phone. Lead with the answer, keep it short, and use tables for options
  and comparisons.
- **Newsroom posts read like a real airline's:** no cabins, bank timings or other internal detail, and no references to
  the game. *(since 5 Oct)*
- **What the newsroom posts:** one roundup per airline each Saturday, covering its new routes and extra flights since
  the last one, written and published by the scheduled task (§7). A number in a headline counts only the routes from
  the city it names. A city the airline already flew to is never "opened": when it starts routes from there, it opens
  a base in the city. No post for an airline with nothing new. No posts for new aircraft. *(since 17 Oct; by the
  scheduled task, and the two headline rules, since 15 Nov; history: rule-history.md)*
- **gander monthly** covers the whole Gander world impartially, without claiming to be impartial. It is marked as made
  by AI and published openly on the website. *(since 5–6 Oct)*
- **Brand:** "equinox." — lowercase, with the full stop. Real airline names and logos, with a fan-project disclaimer in
  the first-visit window, the footer and the About page.
- **Investor relations** is locked behind an investor password (separate from staff login); reports download freely
  once inside. *(since 6 Oct)*

## 9. Game rules and mechanics (Gander)
Each figure here is a `world_rules` row for Gander (§1, one source): the house rules (kind `house`), the mechanics
(kind `game`) and #12's permissions (kind `permission`).

**House rules**
- Up to 8 holdings per player: 6, plus 2 in low-demand countries. At most 1 US, 1 China, 2 EU and 1 LCC. Holdings fly
  from their founding country (LCCs exempt); hubs can move within it. 45M starting capital per holding.
  (`holdings_max`, `low_demand_holdings`, `holdings_per_country`, `lcc_holdings_max`, `starting_capital`.)
- 5,000 departures a week per player per airport, rising to 8,000 after three months (`departures_per_airport_week`).
- At least 5 minutes between departures on the same route (`same_route_gap_min`).
- Fare floor: 60% of standard wherever another player flies the route, including our own airlines (`fare_floor_pct`).
- At most 30 fifth/eighth-freedom routes per airline; alliances capped at 30 (`freedom_routes_max`, `alliance_max`).
- A newly claimed brand must have a route flying within 14 days (`new_brand_route_days`).

**Mechanics** (`demand_model`, `time_zones`, `subsidiaries_work`; the world's traffic rights, `treaties`, are still to
be copied from the game's settings page)
- Demand is per airport, not per city: Heathrow, Gatwick and Stansted are separate markets.
- Bookings on a route are divided among the flights on offer, so more departures win more of a market than fewer,
  bigger flights. *(since 18 Oct; history: rule-history.md)*
- Departure time of day doesn't affect demand; it matters only for connections.
- Passengers book each direction separately; no location-based demand.
- **Bookings open 3 days ahead, and a fare change applies only to flights not yet booked:** flights already selling
  fly at the old price, so a change shows in the captured flights about 3 days after it's made (the fare plan's ticks,
  the set-backs and the next Saturday's ladder all see it then). *(since 26 Oct, from the game's documentation)*
- Maintenance need depends on take-offs and landings as well as hours, and can be done at any airport with a long
  enough ground gap.
- **Used aircraft are sold by auction:** it ends once an hour passes with no new bid, each bid restarting the hour,
  and the money bid stays committed until it ends. Immediate purchase is 110% of the factory price. An aircraft gets
  cheaper the longer it stays unsold. Older aircraft cost more to maintain. A new aircraft also ferries in from the
  factory, free, so where a used one is parked doesn't matter. *(since 22 Oct; history: rule-history.md)*
- An aircraft's first lease payment falls 7 days after it arrives, then weekly; an order needs only its price up front.
  Weekly leases seen in the captures: A321neo about 0.24M, XLR 0.29M, E195 0.18M, A350 0.72M.
- The week-end closing is the airline's weekly salary payment. The game's advance figure can lag when staff are added:
  Virgin's 8 Oct closing was listed at 0.56M and paid at 0.71M.
- Aircraft fly to their first departure automatically once scheduled.
- The game runs standard time all year: JFK −5, London 0, Paris and Amsterdam +1, Delhi +5:30.
- Subsidiaries don't work with the game's demand model, so we don't use them.
- **Gander is an exclusive world:** its owner sets the rules, and AirlineSim only enforces the limits built into the
  game. **Everything Gitesh chooses to do there is allowed** (since 27 Oct): the interlines between our six airlines and
  every script he uses, today the capture (which also sets salaries, §7), the fares script, the world scanner and the
  aircraft evaluation script; a new script needs no rule change (#12; the `permission` rows `interline_own_airlines`,
  `capture_salary_step` (the capture's salary step again since 5 Nov), `world_scanner`, `schedule_check` are kept, and
  the scripts since have no row of their own).
  In a public world they wouldn't be: rule 2.3 forbids co-operation between one player's holdings, and terms §5.3
  forbids automated use. Read #12's brief before copying any of this to another world.

---

Retired rules, and why each rule is as it is: `rule-history.md`.
