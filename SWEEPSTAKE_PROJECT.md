# WC2026 Sweepstake Tracker — Project Documentation

## Overview

A web app tracking **multiple** FIFA World Cup 2026 sweepstake pools ("groups"),
deployed to GitHub Pages. Match data comes from football-data.org via a
Cloudflare Worker CORS proxy. Built with React 18 via Babel CDN — **no build
step, no node_modules**. It is a **PWA** (installable, offline-tolerant, with
web-push goal notifications).

The app is no longer a single file: scoring/data logic lives in `scoring.js`,
which is shared verbatim by the web app, the email digest worker, and the
service worker, so none of them can ever disagree on anyone's points.

> **Source-of-truth note:** `CLAUDE.md` designates *this* file as the source of
> truth. Keep it updated as the code changes.

---

## League Season Sweepstake (in progress)

A second sweepstake covering **Europe's five biggest leagues** — the
Premier League, La Liga, Serie A, Bundesliga and Ligue 1 — plus the
**Champions League** as an overlay gamble, is being built alongside the WC
app. (It started as PL + Championship; the four continental top flights were
added, then the Championship was dropped and the Champions League added.)

| File | Purpose |
|------|---------|
| `league.html` | The league app shell — **a structural clone of the WC app's UI**, adapted to the league format. **Bottom nav** — now **identical to the WC app**: Home · League · Scores · The Race · More, using the WC app's exact nav icon SVGs and active-pill styling. On **desktop (≥768px)** this bottom nav is replaced by a WC-style **left sidebar** (`Sidebar`/`SidebarBtn`) that carries **all** navigation: branded logo, a search pill, then Home · **Players · Teams · Leagues · UCL** (League's inline top-bar toggle is flattened into direct sidebar destinations, so no nav bar renders inside the content window) · Scores · The Race, with **Notifications** (bell + unread badge) and **More** pinned at the bottom. Unlike the WC desktop build, **search + notifications are kept** — moved into the sidebar rather than dropped. The content-column `Header` collapses to just the simulate-season scrubber on desktop. `App` tracks an `isDesktop` flag (resize-listener) and, while an in-league `App` is mounted, lifts the global 480px `#root` cap to a **centred** 1020px (sticky 260px sidebar + ~760px content column — centred like the CL edition since Dec 2026; fixed overlays (`.detail-backdrop`, `.info-backdrop`, `.notif-panel`, `.race-modal`, the search overlay) are offset by the CSS var `--sb-left`; the "swipe ‹ ›" hint is hidden on desktop); the group gate/lobby keep the narrow 480px column. The **League** tab carries an inline top-bar toggle (`leagueView`) with four destinations: **Players** (the sweeps standings), **Teams** (every owned team ranked by sweepstake points — `TeamsLeagueTab`/`TeamLeagueRow`, crest + sparkline + pts + 7-day position pill, tap → team card; single-select league pills mirroring the Leagues tab — All + the five domestic leagues, no CL — sharing the Leagues tab's selected league via `leaguesComp`; rank numbers stay overall), **Leagues** (`LeaguesTab` — a horizontally-scrollable pill row of the five **domestic** leagues from `LEAGUE_COMPETITIONS` (cup type filtered out), above the selected competition's table via `TablesTab comp={…}`), and **UCL** (`ChampionsLeagueTab`). The UCL tab has its own **League phase | Knockouts** sub-nav (mirroring the WC Groups/Bracket split): League phase = the 36-team CL table with **dotted cut-lines** after 8th (→ last 16) and 24th (→ eliminated) via `TablesTab`'s `thresholds` prop, then the knockout play-offs as a **vertical Scores-style fixture list below the table** (`CLPlayoffsRow` → `HomeMatchRow` per leg); Knockouts = the R16→final `CLBracket` only. `CLTie` is the shared tie box (crest + owner + aggregate, winner highlighted) used by both the bracket and the play-off row. `CLBracket` reuses the WC app's `KnockoutBracket` layout (round columns of absolute-positioned tie boxes spaced so the tree reads without connector lines) adapted to two-legged aggregate ties + club crests, fed by `deriveCLBracket`. (Summer qualifying rounds are out of scope — non-owned clubs, not in the tracked data.) **The Race** tab ports the WC `BumpChart` (positions over time) + a "Watch the Race" button opening the animated `BarRaceModal` (names + bars only, no crests), fed by `deriveLeagueHistory` (frames are calendar days; no knockout/elimination layers). **Home matches the Champions League edition's layout** (`HomeTab`): **Top Players ⇄ Top Teams ⇄ Families** (`SwipePanes`, ported from cl.html — top 3 each, crests + sparkline + 7-day move) → **Accolades** carousel (`AccoladeCarousel`: new in the last 7 days first with a NEW tag, then everyone's current accolades, `fairAccoladeOrder`) → **Gameweek** block (‹ › weeks via `lgWeeks`/`lgWeekIndexOf`, header shows the week, a LIVE tag and dates; one un-keyed `SwipePanes`: **Scores** (that week's league + CL games, `HomeMatchRow`) ⇄ **Table** (players ranked on that week's points from `lgGameweek`, crests of clubs that played, top 8 + Show all)) → CL bracket once knockouts exist. The FPL-style **pitch view / `GameweekTab` was retired** (Dec 2026), along with its "who are you" picker (`lsw_me`). **Pop-up cards**: `SnapSheet` (ported drag/snap bottom sheet, 50vh↔92vh, desktop windowed card) hosting `PlayerCardContent` (stat boxes, a team-card-style 🏆 Champions League strip above Teams summing the player's `clPts`, points-over-time sparkline, teams sorted highest points first, accolades, results with 🏅/⚠️ season-bonus milestone rows, upcoming) and `TeamCardContent` (owner card with `playerColor` initial circle, a **Live now / Next match** hero panel — live score + status, or kick-off time/date + countdown, competition, both clubs and owners — with that fixture removed from the Results/Upcoming lists below, points + season/position boxes, results with per-match pts). Cards swap in place (team↔owner) with **browser-history integration** (back button closes, Escape too). **Sweeps rows = WC PlayerRow anatomy** (rank circle, badges, crest row, sparkline, weekly pill); tapping opens the player card (no inline expansion). Rules & Info is a **pop-over via the More menu** (like the WC app), which also holds the replay toggle and group switch. **Player-first display rule** everywhere: owner name emphasised, club as muted context. Home `HomeMatchRow` matches the CL edition: banner rows get a **gold left edge**, points are a green **`PtsPill`** beside the owner's name (also on Scores' `LeagueMatchCard`), upcoming rows show a **`KickoffCountdown`**, live rows drop the header line (red score + ⚡ LIVE under it); the date stays on the right (a gameweek spans several days). Player and team card **Results / Upcoming rows lead with the opponent's owner** ("vs Auz" / "vs unowned", via `ownerNameOf` → `leagueOwnerOfTeamId`), clubs + date underneath; Upcoming rows show a ticking `KickoffCountdown` instead of the date (same as the CL edition). Replay scrubber sits under the header when active. **Top bar mirrors the WC app**: a search pill (`LeagueSearchOverlay` — searches players + teams, with recents, opens the card on select) and a notification bell (`LeagueNotificationsDrawer` — season-outcome milestones, leader changes and accolade awards; **deliberately no per-match results**, dropping from the top with an unread badge driven by a per-device last-seen timestamp). The feed is built by the shared `buildLeagueNotifItems(matches, ranked, badges, anchorIso)` helper — used by both the drawer and the App's unread-count `useMemo`, so the bell badge and the drawer always agree; accolades come from `computeNewLeagueBadges` (7-day diff) dated to the player's latest finished match for a stable timestamp. Loads `league-scoring.js?v=N` — same cache-bust rule as the WC pair (currently `?v=25`). `fetchMatches` requests one `/competitions/{code}/matches` per key in `LEAGUE_COMPETITIONS` (five leagues + the Champions League) in parallel, per-competition try/catch so one league failing doesn't blank the rest; a total outage still surfaces an error. The **Rules** pop-over lists all five pot tables, one shared match-points + season-bonus table (they're identical across leagues), and a **Champions League gamble** table; `TeamCardContent`/`PlayerCardContent` show a 🏆 CL line per club. `compLabel(code)` reads `LEAGUE_COMPETITIONS[code].label` (falls back to "League One" for the notional `L1`). `TablesTab`'s `teamName` falls back to the live API's own team names, so every league table renders correctly even for clubs absent from `LEAGUE_TEAMS`. The **Scores** tab uses the WC app's `DayPicker` — a horizontally-scrollable date strip (edge fades, desktop arrows, scroll-snap, auto-centres the selected day); the default day is `anchorIso` clamped to the loaded match range. Below the day strip, a **competition filter** pill row (All · Champions League · each league; multi-select, empty = All, remembered per device in `localStorage` key `lsw_scores_filter`) narrows that day's fixtures. Any team-vs-team card (`LeagueMatchCard` on Scores/CL play-offs — spaced, or `HomeMatchRow` on Home — compact) is **tappable → `LeagueHeadToHeadCard`** (same layout as the CL edition's H2H: a club stats card — crests + club (pot) + owner, tap a crest for the team card; stat rows Sweep rank · Total Pts · Record · Form — then **Results & fixtures**: this season's meetings between the two clubs as `LeagueMatchCard`s, next meeting with a ticking countdown, W-D-W tally; the old Teams/Players/Families toggle was dropped) and carries a **pot-gap result banner** (`lgResultBanner`: ⚠️ Upset Alert / 🔪 Giant Killer / 🦄 Fairytale, harsher 😱/🌋 for CL knockouts) with a gold border/glow. **Every club shows its pot** — `potTag(id)` → " (P1)" — after its name everywhere; in **CL contexts** (CL match cards, H2H, UCL table, bracket) `clubTag(id, m)`/`tierTag(id)` swap that for a **" (T1)"–" (T4)" CL-tier tag** styled identically to the pot tag, and the CL upset banners compare CL tiers. **All `TablesTab` tables (leagues + UCL) show just # · Team · P · Pts · Sw** (Team cell stacked like the CL edition's table: owner bold on top — "—" if unowned — with the outcome chip beside it, club + pot underneath; both lines ellipsise rather than wrap) (GD/W/D/L removed); **Sw** = sweepstake points the owned club has earned in that competition (leagues: `lgTeamMatchPts` + `leagueBonusPts`; UCL: `clTeamPts`; unowned = "–"). Tapping the **Pts / Sw headers** (▼ marks the active one; a "Tap Pts or Sw to sort" hint sits under each table) re-orders every table by Sw (unowned last; cut-lines hidden); default **Pts** (real table order) everywhere; remembered per device in `localStorage` keys `lsw_table_sort_league` / `lsw_table_sort_cl`. The player card's 🏆 line carries the tier tag too. The app is branded **Sweepstaker 26/27** with the logo (`LOGO_SRC`) in the header and on the Join/Create landing |
| `league-scoring.js` | Teams (~109, keyed by **numeric API id**, not TLA), pots (3-season weighted composite seeding — 50/30/20 over 2025-26/24-25/23-24 finishes, pyramid rank so second-tier seasons count as N+pos — applied identically to the PL and the four continental leagues; continental rosters are the real 2026-27 lineups, checked against football-data's 2026 standings; `scoreLeaguePlayers` and `liveGroupFromState` skip drafted ids no longer in `LEAGUE_TEAMS`), points matrices, `LEAGUE_COMPETITIONS` (`PL`, `PD`, `SA`, `BL1`, `FL1` + `CL`). Each domestic league has `games`/`size`/`relegated` (clinch maths) and `type: "top"` (awards WINNER/TOP_4/TOP_7/RELEGATED via `deriveSeasonOutcomes`). **Champions League** is `type: "cup"`: not a draft and not a domestic table — owning a club that's also in the CL adds `clPts` on top of its league points, all priced by **CL tier** (`CL_TIER` = UEFA's 2026-27 league-phase draw pot, refreshed per season; `clTierOf` falls back to domestic pot) — three layers summed by `clTeamPts`: (1) **every CL match** (`clMatchPtsFor`, `CL_MATCH_PTS`: win 3 + 5×gap, draw 1 + 3×gap, gap = tiers below the opponent; also feeds the per-match chips via `deriveLeagueMatchPts`), (2) **giant-killer bonus** (`clGiantKills`, +`CL_GIANT_KILL_PER_TIER`=25 per tier for knocking a higher tier out of a `deriveCLBracket` tie), (3) **stage reached** (`deriveCLProgress` → `CL_GAMBLE[stage][tier]`, softened early-exit penalties; deep runs credited on reach, early exits only once a later round has finished so nobody's scored "out" prematurely). CL flows through `scoreLeaguePlayers` **and both history passes** (invariant preserved: final sparkline frame == live total). `deriveCLBracket` groups knockout fixtures into two-legged aggregate ties (winner = whoever advanced, robust to away goals/penalties) for the UCL-tab bracket; the CL league phase renders as a table (`lgRegularSeason` treats a cup's non-knockout stages as its "regular season"). **The Championship (`ELC`) was removed** — its teams stay in `LEAGUE_TEAMS` but, with no `LEAGUE_MATCH_PTS`/`LEAGUE_BONUS` entry, fall out of the draw pool and scoring (like the `L1` sides); the history/table passes guard against their replay-only fixtures. **Continental leagues**: La Liga (20)/Serie A (20)/Bundesliga (18)/Ligue 1 (18) rosters are the **real 2025-26 final tables** (football-data.org numeric ids), full squads, with **pots = quartiles by finishing position** (derived from the real replay data — `tools/export-replay-2025.js` → `scratchpad/gen-rosters.js`). No `p25` overrides — keyed straight to 2025-26, so **refresh when flipping `LEAGUE_SEASON` to 2026**. Their `LEAGUE_MATCH_PTS`/`LEAGUE_BONUS` reuse the PL matrix (same competition shape; re-fit per league if desired). `lgIsSettled` counts `AWARDED` alongside `FINISHED`/`IN_PLAY`/`PAUSED`. `deriveLeagueTable` / `deriveSeasonOutcomes` / `scoreLeaguePlayers` / `computeLeagueBadges` / `deriveLeagueHistory` (per-day cumulative player totals for sparklines + The Race, incremental — invariant: final frame == live totals) / `deriveLeagueTeamHistory` (per-team twin of the above, for the Teams-view sparklines; same invariant per team) / `computeWeekRankChange` + `lgWeekWindow` (7-day movement, `anchorIso`-aware so replay works) / `deriveLeagueMatchPts` (per-match points attribution for +pts chips and cards) / `computeNewLeagueBadges` (7-day badge diff for Home). Prefixed `LEAGUE_`/`league`/`lg` — no globals shared with `scoring.js`. `LEAGUE_SEASON` is **2025 for testing; flip to 2026 at launch**. **Per-season pot/league**: the base `LEAGUE_TEAMS` entries are the 2026-27 lineup; the nine teams that changed division between seasons carry a `p25` override with their actual 2025-26 league + pot (West Ham/Wolves/Burnley were Premier League; Coventry/Ipswich/Hull were Championship; Cardiff/Bolton/Lincoln were League One → notional `L1`, never score in the replay). A load-time pass keyed on `LEAGUE_SEASON` applies `p25` so all scoring + UI read the season-correct `.league`/`.pot` — critical because match points are priced by the team's own pot (a wrong pot mis-scores the replay, e.g. Coventry's title run at PL-Pot-4 pricing). `lgTeamMatchPts` returns 0 for a team with no matrix (the `L1` teams). **Groups**: `LEAGUE_GROUPS` mirrors the WC app's five groups (Rodents, Silverstream, Cornwall, Macklins, Caversham; families/bots flattened to plain players). **The league has no Grim Reaper** — that was a World-Cup-only mechanic, removed here; every player (Josh included) is drafted a squad and scores normally. `RODENTS` is **drawn by the engine too** (its old hand-draft held Championship teams that left the pool); every group — and any league created in-app — is drawn by `lgEnsureTeams(group)`: deterministic per group code (mulberry32 seeded by the code), pot-balanced by dealing a pot-interleaved sequence with one continuous round-robin pointer (totals differ by ≤1, pots spread; the non-scoring `L1` teams are left out). The **group gate** (`GroupGate` in `league.html`) is a Join/Create landing: Join resolves a code to a built-in or created group; Create takes a name + player list, draws teams, and persists the group to `localStorage` (`lsw_created`) so its code works on reload |
| `league-data-2025.js` | **Real 2025-26 results for all six competitions** (1,941 matches: PL/PD/SA 380, BL1/FL1 306, CL 189) as a `LEAGUE_REPLAY_DATA` global, injected on demand by replay mode (a .js global, not .json, so it works on file:// previews). Regenerate with `tools/export-replay-2025.js` (browser-run, since the build sandbox can't reach the Worker) |

Club **crests** come from `crests.football-data.org/<id>.png` (public, no
auth) via `leagueCrest(teamId)`, in place of the WC app's flagcdn flags.
`CrestRow` orders best-news-first (champions/promoted → in play →
relegated) and dims + ✕-marks relegated crests; unlike the WC `FlagRow` it
draws **no gold outline** on won crests (that boxes non-rectangular crests
with orange — the outcome chips convey title/promotion instead). Teams use
the WC visual language otherwise (same `C` palette).

**Scoring is empirically calibrated, not copied from the WC app.** Match
points (win/draw by pot, per league: `LEAGUE_MATCH_PTS`) and season-outcome
bonus values (`LEAGUE_BONUS`) were fitted to the last three seasons' actual
per-pot W/D/L rates and outcome frequencies so the expected season total is
flat across pots (PL within 2.8%, ELC within 4.9%) — WC group-stage
multipliers would have let Pot 4 dominate over 38/46 games. Jackpot values
survive only for outcomes with zero cases in three seasons (e.g. P4 league
title). See the calibration comment block in `league-scoring.js`.

**Deliberately no league-strength multiplier.** Season bonuses are identical
across leagues (a Ligue 1 title scores the same base as a Premier League
title). Scaling by UEFA coefficient was built and reverted on purpose:
weighing which leagues are easier, how many games each plays, and who has
Champions League places is part of the strategic fun of picking, so that
judgement is left to the players rather than baked into the scoring.

Key facts: football-data.org free tier covers all six leagues (PL + ELC
incl. playoff fixtures; PD/SA/BL1/FL1) but **not the domestic cups** —
season-outcome bonuses (title / top 4 / promotion / playoffs / relegation)
are the flat "knockout drama" layer instead. The existing CORS Worker
forwards every `/competitions/{code}/…` request unchanged.
Free tier reaches back 3 seasons (2023–2025). Playoff stage labels vary by
season ("SEMI_FINALS"/"FINAL" vs flat "PLAYOFFS"), so the final is identified
structurally. Bonuses award only when **mathematically settled**
(conservative pairwise clinch maths — validated drift-free against daily
replay snapshots of 2025-26). UI (`league.html`) is built out — full
group-gated app (Home / Sweeps / Tables / Scores / More) verified rendering
end-to-end against the 2025-26 replay data.

### Editions

**World Cup Edition — replay (tournament over):** once the FINAL is FINISHED, every tab shows a gold `WcReplayBar` ("🏁 The World Cup is over · 🏆 <champion> — drag to replay it") with a slider from first kickoff to the final. Dragging sets `replayT`; App's `matches` becomes `wcReplayView(matchesRaw, replayT)` — results up to T, later games TIMED with no score, a knockout tie's teams TBD until the previous round's last game is done, with **real dates** — instead the app clock moves: `window.SWEEP_CLOCK = replayT` (scoring.js `sweepNow()`, index.html `appNow()`), used by every "now vs match time" check (live detection, countdowns, 24h windows, Scores' today/focus day, Home's matchday). Timers, animations, swipes and polling keep real `Date.now()`. "Final result" returns to the real data. The state holds `matchesRaw` (refresh merges via `matchesRef` use the real data, never the replay view). Fixed alongside (scoring.js): `isDefinitelyFourth` took "4th on today's table" as eliminated mid-group (8 nations "out" after Matchday 1); with the new optional `gamesMap` arg (passed by deriveStages and every history path) an unfinished group only eliminates a team when three rivals already have more points than it can reach; completed groups keep the GD/GF tie-break. Known (pre-existing): mid-knockout-round sparklines lag totals by the stage points until the tie is played.

**Flag fallback (WC + CL):** when a flag/crest image fails twice, `flagHandlers` swaps its `src` to an inline SVG badge with the code — it no longer replaces the `<img>` node (React owns it; replacing it made the next re-render throw `removeChild` and blank the app).

**World Cup Home = the CL/Original layout** (Dec 2026): 🌍 globe → **Top Players ⇄ Top Teams ⇄ Families** (`SwipePanes`) → **Accolades** carousel → **Matchday** block (‹ › rounds; Scores ⇄ Table). `HomeTab` and `HomeMatchRow` were ported from cl.html along with `SwipePanes`, `PtsPill`, `KickoffCountdown`/`fmtCountdown` and `SweepScore`; `clStageText` has a WC version ("Group A · MD2", Round of 32/16, Third place). Rounds: group matchdays (the feed's `matchday`, else each team's game number from kick-off order) then each knockout round. The live/next-match card (`MatchFocusCard`) is no longer on Home (CL dropped it too).

**World Cup Edition — 🌍 globe on Home** (`WorldGlobe`, index.html, under the live/next match card): a spinning orthographic globe on a `<canvas>` (d3 v7 + topojson-client + world-atlas 110m, **lazy-loaded from jsDelivr only when WC Home shows it**; if they fail to load the section renders nothing). Nations are shaded by state and points — 🟢 still in / 🔴 knocked out, each running dark → bright by sweepstake points across all nations (`colourOf`, sqrt-scaled), 🟡 champion; no dots (England/Scotland share the UK shape — it takes the better colour and a tap picks the nearer of the two by `GLOBE_POS`; Curaçao/Cape Verde aren't on the 110m map so don't appear). Tapping a nation flies it to the centre and zooms (×2.6, eased 700ms) and then opens its team card (opened from the canvas `onClick`, not pointer-up — see the tap bug); "↺ Zoom out" returns; idle drift only when zoomed out. **Pinch to zoom** (two pointers scale ×1–6; a pinch never counts as a tap) and trackpad pinch / Ctrl+scroll on desktop (plain scroll still scrolls the page). Drag to spin with inertia, gentle idle drift, `touch-action: pan-y` so vertical swipes still scroll the page; tap → nearest dot / tapped shape → team card. Animation pauses off-screen (IntersectionObserver) and in background tabs.

**Naming (Dec 2026):** `league.html` is the original **Sweepstaker** (small subtitle *Top 5 Leagues*, `EDITION_SUB`; edition pill "Original"); `cl.html` is the **Champions League Edition** and `index.html` the **World Cup Edition** (eyebrows "Champions League Edition · 26/27" / "World Cup Edition · 2026", big name "Sweepstaker"). editions.html lists the Original first. The installed app still opens the CL edition (option 1 — keep CL as the landing while the CL group is active). The WC `manifest.json` name ("Sweepstakes" / "WC Sweeps") was left alone so existing installs don't change.

**More menu (all editions, identical):** ❓ Rules & Info · 🔄 Switch group · 🧭 Other editions (→ editions.html); the World Cup app also keeps 🔔 Push notifications. **Owner-only** section (Simulate seasons in CL/Top 5, 🛠️ Developer mode in CL/WC) shows when `window.SWEEP_OWNER` is true — set per device by opening any edition with `?owner=1` (`?owner=0` clears it; the param is stripped from the URL). The flag lives in unprefixed `localStorage.sweep_owner`, read by an inline head script placed *before* the CL `cl_` key shim so every edition sees it. "⏹ Stop simulating" always shows while a simulation runs. "Retake the tour" was dropped from the menu (Top 5 has no tour; first-run tours still show).

**CL desktop + invite link.** `cl.html` on desktop (≥768px): the sidebar + content column (260 + 760px) is **centred** via the CSS var `--sb-left` (`max(0px, (100vw − 1020px)/2)`), used by the sidebar strip, nav, `#sidebar-header` brand, `#root` margin and the card/info pop-over backdrops. `SwipePanes`' "swipe ‹ ›" hint (`.swipe-hint`) is hidden on desktop. **Watch the Race** (`BarRaceModal`, `.race-modal`) is pinned to the content column on desktop in all three apps (not the full screen), so bars stay short enough to read name ↔ score; clicking any sidebar/nav item closes it (CL/WC: `setShowRace(false)` in the nav button handler; Top 5's race lives inside `RaceTab`, so leaving the tab closes it); in the CL race the club crests are 20×20 `contain` (whole badge, never cropped to a flag shape). Branding is **Sweepstaker** with the Sweepstaker logo (`sweepstaker-logo.svg`, decoded from league.html's `LOGO_SRC`) in the sidebar, mobile header, code gate and admin selector. **Invite link** `cl.html?g=SILVERSTREAM` (any group code, case-insensitive, never ADMIN) skips the code screen: `groupFromLink()` stores the group like a typed code and strips `?g=` from the address bar.

**Default landing = Champions League Edition.** The installed "Sweepstaker" app (`league.webmanifest`, now also linked from `cl.html` along with the Sweepstaker title/icon) has `start_url: cl.html`. Home-screen installs made earlier still start on `league.html` (iOS never refreshes it), so `league.html`'s head script redirects to `cl.html` when it is running standalone **and** is the session's first page (`sessionStorage.sw_app_landed`, also set by `cl.html`) **and** has no query/hash (invite links untouched). Switching to Top 5 from the menu mid-session is therefore not bounced; a normal browser tab on `league.html` is never redirected.

| Edition | Page | Notes |
|---|---|---|
| **World Cup Edition** | `index.html` + `scoring.js` | WC 2026 (unchanged) |
| **Sweepstaker Top 5** | `league.html` (`window.SWEEP_MODE = "top5"`) | Five domestic leagues, **no Champions League**: `league-scoring.js` drops `CL` from `LEAGUE_COMPETITIONS` (never fetched/scored/drawn on), the page strips CL fixtures from replay data, and the UI hides everything CL (`lgHasCL()`): UCL tab/sidebar, player-card CL strip, gameweek "From CL" (→ "Season total") and CL column, Rules CL section. |
| **Champions League Edition** | `cl.html` + `cl-scoring.js` | Fork of the WC app: same rules/look, CL league phase + two-legged knockouts — see below |

Hub page: **`editions.html`** links all three. In-app switching: **Edition pills** (Top 5 · Champions League · World Cup) in the league switcher sheet (tap header logo / league name) and on the league landing/join screens; More → Other editions; WC app More menu links Top 5, Champions League and All editions; CL app More menu links World Cup, Top 5 and All editions (plus links under its group-code screen).

### Champions League Edition

**`cl.html` + `cl-scoring.js`** — modelled on the World Cup app (same tabs,
look, scoring structure, Grim Reaper, badges, race, win %), not the league
app. `ucl.html` and `league.html?ed=cl` always redirect to `cl.html` (old
league-app CL share links included).

- **`cl-scoring.js`** is generated from `scoring.js` (build script kept out of
  the repo; edit `cl-scoring.js` directly now) with CL pieces swapped in:
  - `CL_CLUBS` (code → football-data id, name, UEFA pot) / `CL_CODE_BY_ID`.
    Codes are pinned per id at ingest — the feed's TLAs collide (Bayern and
    Barcelona are both `FCB`). `POT` derives from `CL_CLUBS`.
  - `GROUPS` = the same five groups, **frozen** from the league app's fair CL
    draw (Rodents 4 each = one per pot, Macklins 5, Cornwall/Caversham 2,
    Silverstream's 21 × 1 → 15 clubs unowned). Josh is a real player in every
    group, so each group's **Grim Reaper is anonymous**.
  - `clNormalizeMatches` (ingest): `LEAGUE_STAGE` → `GROUP_STAGE`,
    `PLAYOFFS` → `LAST_32`, club codes by id, leg tags (`_leg`, and
    `_tieWinner/_tieLoser` on a finished 2nd leg). `clUnknownClubs` lists feed
    clubs missing from `CL_CLUBS` — shown as a warning above the league table.
  - **League phase** (`lpResolve`): one 36-club table, 8 games. Top 8 →
    `LAST_16`, 9–24 → `LAST_32` (play-off), 25–36 → `GROUP_ELIM`. Credited only
    when mathematically certain (pessimistic on ties; final table on pts → GD →
    GF once all 8 are played). Replaces the WC group/4th/best-third logic in
    every derive function.
  - **Two-legged ties** (`clScoringView`): all match-taking scoring functions
    are wrapped so they see leg 1 as SCHEDULED and leg 2 carrying the
    **aggregate** (+ shoot-out / feed winner). W/D/L records use the raw legs.
  - Win sim plays out the league phase (pot-weighted) then each knockout rung.
  - Crests (`crests.football-data.org/{id}.png`) instead of flags; broadcast
    tag defaults to TNT; `MOCK_MATCHES` empty (dev mode has no mock season).
- **Points:** knockout `PTS_INC` and league-phase-exit penalty identical to
  the WC. League-phase per game (8 games vs WC's 3, so ~halved):
  win **1 / 2 / 4 / 6**, draw **0 / 1 / 2 / 3** (Pot 1–4).
- **`cl.html`** = `index.html` with: `cl-scoring.js`; every localStorage key
  prefixed `cl_` (head shim; the WC group choice carries over once); CL ingest
  in `fetchMatches` (pre-penalty score = regular + extra time); crests
  `objectFit:contain`; **Table & KO** view = `LeaguePhaseTable` (cut lines at 8
  and 24) + a two-legged `KnockoutBracket` (Play-offs 8 · Last 16 8 · QF · SF ·
  Final; aggregate on the card, legs underneath); Home "Table & Knockouts"
  card shows the top 10 until the play-off draw. **Home order:** (no live / next-game banner at the top — live games show in
  the Matchday block's Scores pane, which opens on the live round; the
  `AccoladeCarousel` `renderItem`/`edge` props from that experiment remain) → **Top Players ⇄ Top Teams ⇄ Families** (`SwipePanes`: swipe or tap a
  title; dots; no auto-advance; strip height follows the visible pane; Families
  pane only in family groups — Caversham; no separate Leading Family card) →
  **accolades carousel** (`AccoladeCarousel`: auto-advances every 4s, swipeable,
  touch pauses 8s; new-in-24h first with a NEW tag, then everyone's current
  accolades; each group ordered by `fairAccoladeOrder` — players shuffled per
  page visit (stable while on the page), then dealt round-robin so everyone's
  1st accolade comes before anyone's 2nd and the leaders don't hog the opening
  slides; same helper in the WC and Top 5 carousels) → **Matchday** block (replaced Recent Results ⇄ Up Next): one round at a
  time — league phase = each matchday (`m.matchday`), knockouts = each round
  with both legs together; opens on the round with a live game, else the latest
  round that has kicked off, else the first; ‹ › steps rounds (header shows the
  round, a LIVE tag and its date span). `SwipePanes` (**Scores first**, swipe for the Table — every round; one un-keyed instance, so the pane you're on is kept as ‹ › change the round): **Table** (every real
  player ranked by points from that round's games = sum of their clubs'
  `matchPtsById`, ties share a rank, crests of their clubs that played, top 8 +
  "Show all") ⇄ **Scores** (that round's games, `HomeMatchRow`, live/results/
  upcoming countdown). `SwipePanes` with one pane hides its swipe hint and dots (no Currently Leading /
  Leading Team / Top Teams / Table & Knockouts — those live under League); 1st legs never trigger exit
  banners; CL rules/tour copy; **push alerts hidden** (the alert Worker and
  `sw.js` are World Cup only) and no service-worker registration.
- Verified on the 2025-26 CL replay (clubs remapped onto 2026-27 ids) at 9
  cut-off dates: sparkline / team-history / bump endpoints = scored totals,
  race frames aligned; tie logic unit-tested (aggregate, shoot-out, live 2nd
  leg, unplayed 2nd leg).
- The old league-app CL mode (`SWEEP_MODE = "cl"`, `CL_TIER`, `clTeamPts`)
  is still in `league.html`/`league-scoring.js` but unreachable (every
  `?ed=cl` redirects) — dead code, safe to delete later.

### Accolades carousel (all three editions)

`AccoladeCarousel` — full-width cards (normal card background + 3px green/red
edge), auto-advance every 4s, swipe, touch pauses 8s. CL and WC: under the next-match card,
new-in-24h first (NEW tag) then everyone's current accolades (Grim Reaper / bot
flavour badges skipped). Top 5: under the gameweek pitch, last 7 days' new ones.

### Head-to-head card (CL)

Clubs only: no Players or Family views. Top to bottom:
1. The clubs card (emblems, owners, no score) with the **sweepstake stats** underneath: status, stage, total points, record.
2. **Results & fixtures** (`H2HMeetings`): the Scores tab's own `MatchCard` for every meeting between the two clubs.
   - The next meeting comes first, under a "Next meeting" label with a countdown ticking every second.
   - Results follow, newest first, with a win–draw–win tally.
   - Played games show "+N pts" plus the `PtsBits` breakdown; upcoming games have the 📊 Stakes toggle.
3. Tap either club (badge, name, owner) in the top card to open its team card. There are no separate club buttons.

`clScoringView` tags an unplayed 2nd leg `_leg: 2` as a display hint ("2nd leg").

### CL score bonuses + extra accolades

**Bonuses** (league phase, on top of W/D; `groupBonusPts`, folded into `groupGamePts(code, result, gf, ga)`
so every replay / table / match-points path includes them; pot-scaled like the win points):

| Bonus | Pot 1 | Pot 2 | Pot 3 | Pot 4 | 2025-26 rate |
|---|---|---|---|---|---|
| 🧱 Clean sheet (`CLEAN_SHEET_PTS`) | 1 | 1 | 2 | 3 | ~25% of team-games, every pot |
| 🎆 Goal Fest — scored 4+, any result (`GOAL_FEST_PTS`, `GOAL_FEST_GOALS`) | 1 | 2 | 4 | 6 | 12% of team-games |

Goal Fest = the Six Nations try bonus idea (4+ whatever the result). A losing bonus (lost by 1,
0/1/1/2) was added and dropped the same evening — not in the rules.
Goal Fest replaced the old 💥 Thrashing bonus (won by 3+) from MD7 of 2026-27, applied
retroactively to every game (user's call). `THRASHING_PTS`/`THRASHING_MARGIN` remain as aliases
for a cached older cl.html. Because a LOSS can now score, the history paths (sparkline, race,
team history, race eliminations/stages) count losses too and push a frame when a win/draw OR a
bonus-earning loss happens — keep those triggers in step or the race frames misalign.

Knockout legs don't pay them: the scoring engine reads ties on aggregate (a 1st leg isn't scored as a
game), so per-leg bonuses would need a separate path. Replay invariants still hold at all 9 dates.

**Accolades** (badges only, `computeBadges`, from real per-leg results): **Ties → most recent:** every "most / biggest / fewest" accolade breaks a level tie in favour of whoever triggered it most recently (`beats()` + `lastAt(name)` = latest settled game of their clubs; Fortress/Road Warriors/Draw Specialist use the date of the qualifying result itself; Giant Killer/Rollercoaster/Hot & Cold Streak the most recent game) — never table order. (👯 Double Trouble and 📸 Photo Finish were removed Dec 2026 as dull.) 🎯 Penalty Kings = owners of the **most recent** shoot-out winner only. Players who share a club (Silverstream duplicates) both keep that club's accolade — same event. 🌟 Matchday MVP (was 🎯, clashed with Penalty Kings). **Season movement & rivalry** (positions rebuilt from each player's per-game `p.hist`, the bar-race frames; ranks = 1 + players strictly ahead; counting starts once ¾ of players have scored, so the all-on-0 start doesn't create fake highs/jumps; rounds = runs of the same `deriveRaceStages` label): 🛗 Comeback Kid (season low → now, 3+ places), 🪂 Freefall (season high → now, 3+), 🐸 Leapfrog (most places gained in one matchday/round, 2+), 👰 Bridesmaid (most games in 2nd, 3+), 🪀 Yo-Yo (most total places moved, 10+), 🅿️ Parked Bus (longest unbroken spell in one position other than 1st/2nd, 5+ games) — **at most one of these six per player** (priority in that order; a taken player passes it to the next best); plus 🌟 Matchday MVP (most points in the latest round), 🗡️ Kingslayer (most recent win by your club over a club owned by the current leader). 🎢 Rollercoaster / 🤢 Motion Sickness (season's
highest-scoring game, 5+ — winner's owners get Rollercoaster, loser's get Motion Sickness; a draw gives both sides Rollercoaster), 🏠 Fortress / ✈️ Road Warriors / 🤝 Draw Specialist (most home wins / away
wins / draws, 2+), 🔥 Hot Streak / 🧊 Cold Streak (longest current win / winless run, 3+), 🍼 Bottler /
😜 Spoilsport (Pot 1 beaten by / held by a Pot 3–4 side, most recent), 🎯 Penalty Kings (won a shoot-out), 💔 Nearly Men (out of a two-legged tie by one
goal or on pens), 🧘 Steady Eddie (highest share of club games that earned points, 6+ games).

### Points breakdown on scores (CL)

`clMatchBreakdown(m, side, matchPts)` turns a club's points from one match into labelled parts:
- League phase: Win / Draw (by pot) + Clean sheet + Win by 3+.
- Knockouts: "Reached <next round>", or "Champions" for the final winner. A 1st leg gets the note that the tie pays out on the 2nd leg.

Where it shows: every played or live match row (Scores `MatchCard`, Home `HomeMatchRow`, the head-to-head lists).
- **Centre:** the football score stays the big number (`SweepScore` in its plain mode).
- **Each side:** if the club scored, the owner gets a **green "+N pts" pill** (`SidePts`). Home rows are slimmer and laid out like Up Next: a small "+N" `PtsPill` inline beside the owner, no breakdown line, no date in the header (just the stage and any banner). The full breakdown is in Scores and in the head-to-head card.
- **Breakdown:** the `PtsBits` line ("Win 6 · Clean sheet 3 · Win by 3+ 6") sits under the pill whenever more than one part contributed.

### Player-first fixtures on cards (CL)

- **Results rows** on the player card (W/D/L badge, sweepstake points, score) lead with the opponent *player*:
  "vs Toby", or "vs unowned", with "Sporting CP (P2) v Fenerbahçe · date" underneath.
- **Upcoming rows** (`UpcomingMatchRow`, on player, team and family cards) show the owner on each side with their club
  underneath, and a ticking countdown instead of the date.

### Simulate a past season (both CL and Top 5)

`sim-seasons.js` (shared). More → **🎬 Simulate 2025-26 / 2024-25** stores the
season in sessionStorage (`sweepSim`) and reloads; **⏹ Stop simulating** clears
it. A simulation is a **fresh fair draw over that season's real clubs**
(deterministic per group + season), not your live squads.

| | Champions League (`cl.html`) | Top 5 (`league.html`) |
|---|---|---|
| Data | 2025-26 bundled; 2024-25 fetched | 2025-26 bundled; 2024-25 + the previous season fetched |
| Pots | UEFA's real pots (`CL_SIM_POTS`, by id then name; unmatched → Pot 4, listed on the sim bar) | Quartiles of the previous season's final table (`lgBuildSimTeams`); promoted clubs bottom |
| Draw | `clUseSeason` → `simFairDeal` (Silverstream: `clTwoEach`) | `LEAGUE_TEAMS` swapped at boot; `App` clears + `lgEnsureTeams` |
| Time | Floating sim bar slider; `clSimView` cuts results at the slider date and shifts every kickoff so it reads as "now" | Existing header scrubber (`REPLAY_START/END` from `SIM_SEASONS`) |

Fetches go through the proxy one competition at a time, ≥6.5s apart (free tier
10/min, 429 → wait and retry), then cache in localStorage (`simdata_CODE_SEASON`)
— first 2024-25 Top 5 load ≈ 1 min, instant after. Only 2024-25 onwards: the
free API stops at 2023-24 (needed for 2024-25 Top 5 pots), and the CL's 36-club
format started in 2024-25.

### Silverstream in the CL Edition — two clubs each

21 players × 2 = 42 slots for 36 clubs (`twoEach: true`, `clTwoEach`): everyone
keeps their original club and gets a second from the other half of the pots
(Pots 1–2 ↔ 3–4). All 36 owned, 6 shared (INT, POR, COM, RCL, LOS, BVB) — the
second owner is `lateB` (the WC app's "B" badge) and both score in full.

### Preset groups (teaser) — fair auto-draw + share links

The five WC groups (Rodents, Silverstream, Cornwall, Macklins, Caversham — same
people, minus the Grim Reaper) exist as preset league groups in `LEAGUE_GROUPS`.
Squads are dealt by `lgEnsureTeams`' **fair draw** (seeded by group code). Squad
size = `lgDraftPerPlayer` (same as the live draft): the largest **equal** split
per league every league can supply (10 = 2 per league for Rodents/Macklins, 5 =
1 per league for Cornwall/Caversham); with too many players for one-each
(Silverstream, 21 → 4) each player misses one league in rotation. Per-player
league quotas are fixed up front so nobody comes up short; pots / CL clubs are
within ±1 across players; spare clubs are each league's weakest non-CL sides. **Share link:** `league.html#g=CODE` drops straight into a group
(adds it to "Your leagues"). Squads are re-dealt whenever pots/rosters change
until they're frozen (hard-coded `teamIds`).

### Families (Caversham) — ported from the WC app

`LEAGUE_GROUPS.CAVERSHAM.families` (Hampson, Campbell, Macklin, Baldwin-Renton,
Rukin — same as the WC app). `App` sets the `LEAGUE_FAMILIES` global from
`group.families` (null elsewhere). `lgFamilyStandings(ranked, families,
weekWindow, hist)` ranks families by **average** member points (with total,
7-day pts, 7-day family-rank move, averaged sparkline); `lgFamilyOf(name)`.
UI: League → **Families** view (`FamilyLeagueTab`, also in the desktop
sidebar), **family card** (`FamilyCardContent`: avg/total/week, sparkline,
members with share %; `lgModal: "family"` history state), **Top Families** on
Home, a family chip on the player card, **Families** toggle in the H2H card,
families in search, and **"New top family"** notifications (own filter).
`computeLeagueBadges` adds **🍞 Bread Winner / 🐑 Black Sheep** (highest/lowest
share of a family's points across all families). Groups without families are
unchanged.

### Organising many leagues — compact list + in-app switcher

Landing (`GroupGate` menu): one compact card listing every league on the
device (hosted sessions + groups), **most recently opened first** (per-device
`localStorage` `lsw_recent`), with an **Edit** toggle that reveals "Remove"
(takes it off this phone only); Join / Create sit side by side below. With no
leagues it falls back to the original big Join/Create buttons.
**In-app switcher** (`LeagueSwitcherSheet`): GroupGate publishes the same list
each render via the `LEAGUE_SWITCHER` global; `App` opens it from the header
logo, the desktop
sidebar's group label, and More → Switch league. "Join or create a league…"
returns to the landing screen. Each `App`/`LiveLeague` is keyed by league id so
switching resets tab/card state.

### Gameweek (FPL-style weekly view)

The gameweek view is **embedded near the top of Home**, under the live / next-match card (`GameweekTab embedded`;
Team of the Week and the week standings lists were removed — highest scorer
and week rank remain in the stat block);
The Race is back in the bottom nav. The **pitch has one row per league**, each
labelled with that league's points for the week. FPL-style, a club **yet to play** shows its fixture instead of a score (e.g. `HUL (A)`; every remaining fixture listed comma-separated, wrapping, e.g. `VFB (H), JUV (A)`; List view adds date/time); `–` = no game that week. Gameweeks are built from **calendar weeks, Mon–Sun UTC**, identical for every
league (`lgWeeks`, `lgWeekIndexOf`); weeks with fewer than `LG_GW_MIN_FIXTURES` (5)
fixtures — **international breaks** — are folded into the next gameweek (ranges stay
contiguous, so no points are lost), GW numbers only count real football weeks, the
label shows actual fixture dates, and during a break the view opens on the last
gameweek played. `lgGameweek(matches, ranked, teamHist,
matchPtsById, week)` gives each player's week: per-club pts = cumulative
sweepstake total (`deriveLeagueTeamHistory`) at week end minus week start, so
season bonuses / CL stage payouts / giant kills land in the week they're
confirmed and **weeks sum exactly to season totals** (verified on the replay);
plus CL pts, bonus pts, results, week rank, league avg, highest, and Team of the
Week (top 10 clubs). `GameweekTab`: ‹ week › header, whose-week picker with a
one-time **"Who are you?"** prompt (per league, per device: `localStorage`
`lsw_me`; "Just browsing" allowed), FPL-style stat block, **Pitch** (club tiles
with week pts, 🏆 for CL) / **List** (results + bonuses), Team of the Week, week
standings. On Home, tapping a name (week table, "Highest") opens that player's card (`onPlayerClick`); the name picker switches whose week is shown.

### Sweepstaker Fantasy (separate game mode, beta)

`fantasy.html` + `fantasy-scoring.js` — FPL with clubs instead of players
(15 clubs, 3 per league, £100m, captain/vice, auto-subs, transfers & hits,
chips, form-driven prices). Practice mode plays the real 2025-26 season week by
week; live mode is phone-only until the server-side deadline lock (phase 2).
Full rules, price model and calibration in **[FANTASY.md](FANTASY.md)**. Hidden
for now (no menu link) — reachable directly at `fantasy.html`.

### Live multiplayer draft (hosted leagues)

**Balanced draft:** a player can't take a second club from a league until they
hold one from every league that still has clubs (`lgDraftAllowedLeagues`;
picks per player = league count × the most every league can give everyone,
`lgDraftPerPlayer`). The client sends `poolLeagues` {teamId: league} at create;
the Worker enforces it on `/pick` (409 `league_quota`) and in the autopick
robot, and sizes `perPlayer` the same way. Leagues created before this have no
`poolLeagues` and draft unrestricted. The Draft board greys out locked leagues
with a banner; the local `#demo` draft follows the same rule. **Needs a Worker
redeploy** to be enforced server-side.

Anyone can create a league and invite others to **draft teams together in
real time** (e.g. everyone on a call watching the roster shrink). This
replaces the old local-only "Create" path — the previous local draw
(`lsw_created`) is kept **only so codes created before this feature still
resolve on Join**; new leagues go through the hosted flow below.

- **Backend** (`worker/`): a **separate** Cloudflare Worker
  (`sweepstaker-league`) + **Durable Object** — one instance per league
  code holds authoritative state (`lobby → drafting → complete`) and pushes
  live updates to every client over a **WebSocket**. It is independent of
  `football-proxy`, so deploying it can't affect the match/push service.
  Deploy from `worker/` with `npx wrangler deploy` (SQLite-backed DO, free
  plan). API: `POST /league` (create), `GET /league/:code` (+ `…/ws`
  upgrade), `POST …/join`, `…/start`, `…/pick`. It stores only **opaque
  team ids** — the football data stays in `league-scoring.js`.
- **Config / helpers** (`league-scoring.js`): `LEAGUE_API_URL` (the Worker
  URL), `lgDraftableCompetitions()` (the five domestic top flights — CL is a
  gamble layer, not a draw pool), and `lgPoolTeamIds(comps)` (the eligible
  id pool for the chosen competitions; the same function runs on every
  client so all render an identical board without the Worker echoing teams).
- **Client** (`league.html`, in `GroupGate`): Create collects league name +
  the host's own name + a **competitions multi-select**, then `POST`s and
  drops into the lobby. `JoinByLink` handles invite links
  (`league.html#j=CODE`) — set a name, join. `LiveLeague` owns the
  WebSocket (auto-reconnect, GET-seeded) and renders by status; `Lobby`
  shows the live player list + host-only invite/Share + **Start** (2+
  players, randomises snake order, closes the invite) + a **Preview app**
  button (any player, 1+ in lobby). Preview deals everyone currently in the
  lobby a random pot-fair squad via `lgPreviewDraw(names, comps, seed)`
  (league-scoring.js — same pot-balancing as `lgEnsureTeams` but restricted
  to the lobby's chosen competitions, re-seeded each press so it re-rolls),
  then hands off to `App` in **preview mode** (`previewMode`/`onExitPreview`
  props): it auto-toggles the last-season replay simulation on mount and
  shows a dismissable "Preview" banner. Nothing is sent to the Worker — the
  real draft state is untouched; **Exit preview** (banner or More → Switch
  group) returns to the live lobby. Lets mates trial the scoring on last
  season's games before the real draft begins. `Draft` is the live
  board (turn banner from the server's `currentPlayerId`, available teams by
  competition/pot, tap-to-pick with `expectedTurnNo` guard, live squads,
  and **Unassigned** leftovers on completion). **Multi-league memberships**:
  a device can belong to many leagues at once. `GroupGate` stores a **list**
  of hosted sessions (`lsw_sessions`: each `code`/`name`/`playerId`/`token`,
  plus `hostToken` for the host) and a list of entered built-in/created group
  keys (`lsw_mygroups`), with an `lsw_active` pointer (`{ kind:"session"|
  "group", id }`) marking the one currently open. A one-time
  `migrateMemberships()` folds the old single `lsw_session`/`lsw_group` keys
  into the lists so nobody loses their league. **Switching is
  non-destructive** — "Switch league" (More menu / lobby "‹ My leagues")
  just clears the active pointer and returns to the **"Your leagues"**
  chooser on the landing screen (tap a row to open, ✕ to forget); only
  "Leave league" (lobby) tells the server and drops the membership. On
  completion, **Enter the league →** converts
  the picks to the standard group shape (`liveGroupFromState` → players with
  `teamIds`), sets `LEAGUE_PLAYERS`, and hands off to the existing `App` —
  so a drafted league scores through `scoreLeaguePlayers` like any other.

---

## Infrastructure

| Item | Value |
|------|-------|
| **Live app** | https://joshmacklin1.github.io/sweepstake/ |
| **GitHub repo** | joshmacklin1/sweepstake |
| **CORS / API proxy Worker** | https://football-proxy.joshmacklin7.workers.dev |
| **League draft Worker** | `sweepstaker-league` (see `worker/`) — Durable Object + WebSocket for hosted live drafts; `LEAGUE_API_URL` in `league-scoring.js` |
| **Email digest Worker** | `worker-email.js` (imports `scoring.js` as ES module) |
| **API** | football-data.org free tier, competition `WC`, season `2026` |
| **API key** | held as a Worker secret (not in the client); legacy key `d06d96f284d244ad9f4f190b6273300a` |
| **Push (VAPID public key)** | `BBuhMJuFwH_TG-NwDHP8JE5iEi5rPfWnv3Qa6gcFNxW7fID5B_N5IYa3KAwZSfr94qrEk0KryC7QcjSxcLtH_vU` (private key = Worker secret) |
| **Stack** | React 18 + Babel via CDN, `index.html` + `scoring.js` |
| **Deploy** | Local clone → feature branch → PR/review → merge to `main` → Pages auto-deploys (~30s) |

### Files

| File | Purpose |
|------|---------|
| `index.html` | The app shell + all React components (Babel-compiled inline) |
| `scoring.js` | **Single source of truth** for rosters, pots, scoring rules, and all `derive*`/`score*`/`compute*` functions. Loaded as a plain `<script>` before the app script |
| `cl.html` / `cl-scoring.js` | Champions League Edition — the WC app forked for the CL (see Editions). Deploy together, same guard pattern |
| `sw.js` | Service worker — registers push, shows goal notifications (uses `GROUPS`/`ownerOfTeamCode` via `importScripts('./scoring.js')`), passthrough fetch |
| `worker-email.js` | Cloudflare Worker for the daily digest email — `import`s `scoring.js` so the email scores identically to the app *(not in this repo snapshot; lives in the Worker)* |
| `manifest.json` | PWA manifest (name, theme `#0d1f12`, icons) |
| `icon-192/512(.maskable).png` | PWA icons |
| `punditry/` | Round-by-round Teams-chat write-ups: house style + workflow (`README.md`), per-player callbacks (`players.md`), archives (`wc2026.md`, `cl2026.md`). Not loaded by the app — it's Claude's memory between chats |
| `CLAUDE.md` | Claude Code working instructions (stack constraints, git workflow, preview gotchas) |
| `README.md` | One-paragraph repo intro |
| `SWEEPSTAKE_PROJECT.md` | This document |

### Coupling & guard pattern

`index.html` and `scoring.js` **must deploy together**. `index.html` guards
calls to newer `scoring.js` functions with `typeof fn === "function"` checks
(e.g. `compute24hPtsChange`, `deriveRaceEliminations`, `deriveMatchPts`) so a
version mismatch degrades gracefully instead of blanking the app. **Preserve
this pattern** when adding new `scoring.js` functions that the app calls.

---

## Multi-Group System

The app serves several independent friend groups from one codebase. Each group
has its own roster; **the World Cup data, pots, and scoring rules are shared**.

```javascript
var GROUPS = {
  SILVERSTREAM: { code:"SILVERSTREAM", label:"Silverstream", players:[…] },
  RODENTS:      { code:"RODENTS",      label:"Rodents",      players:[…] },
  CORNWALL:     { code:"CORNWALL",     label:"Cornwall",     players:[…] },
  MACKLINS:     { code:"MACKLINS",     label:"Macklins",     players:[…] },
  CAVERSHAM:    { code:"CAVERSHAM",    label:"Caversham",    players:[…] },
};
var PLAYERS = GROUPS.SILVERSTREAM.players;   // default; reassigned at runtime
```

| Group | Code | Real players | Teams each | Grim Reaper | Notes |
|-------|------|-------------|-----------|-------------|-------|
| Silverstream | `SILVERSTREAM` | 26 | 2 | Josh | Default roster. Includes **late-B** players (`lateB:true`) who **share** team codes with an existing owner → a team can be co-owned |
| Rodents | `RODENTS` | 8 | 6 | Josh | The original pool. Draw was predetermined, not randomised |
| Cornwall | `CORNWALL` | 16 | 3 | Josh | Randomised, balanced — each player gets 3 of the 4 pots (misses exactly 1) |
| Macklins | `MACKLINS` | 7 + MACK-BOT | 6 | **anonymous "Grim Reaper"** | Family pool. **Josh is a real player here.** `MACK-BOT` (`isBot:true`) plays normally (can win) — bot flag only drives a flavour badge |
| Caversham | `CAVERSHAM` | 16 | 3 | Josh | Randomised, balanced like Cornwall |

### The group gate (entry flow)

`ReactDOM.createRoot(...).render(<GroupGate />)` — `GroupGate` is the root, **not** `App`.

```
GroupGate
 ├─ reads localStorage["sw_group"] (GROUP_STORAGE_KEY)
 ├─ if valid stored key →
 │     PLAYERS = GROUPS[key].players            ← global reassigned, idempotent, on render
 │     PLAYER_NAME_ORDER = PLAYERS.map(p=>p.name)
 │     render <App onSwitchGroup={…} />
 └─ else → show code-entry form
        matchGroupCode(input): case-insensitive match of input → GROUPS[key].code
        on match → store key, render App
```

- **`PLAYERS` is a mutable global.** Every `scoring.js` function and every
  component reads it live. The gate reassigns it *before* `App`'s first render,
  so no effect/refresh is needed.
- `onSwitchGroup` clears `localStorage["sw_group"]` and returns to the gate
  (reachable from the **More** menu → "Switch group").
- Adding a group = add a `GROUPS` entry by hand with a unique `code`. No other
  wiring needed.
- **Admin quick-switch** (`isAdmin` only): tapping the header logo opens
  `GroupSwitcherMenu`, a popover listing every `GROUPS` key. Picking one calls
  `onQuickSwitchGroup(key, openTarget?)`, which updates
  `localStorage["sw_admin_sim"]` (`ADMIN_SIM_KEY`) and `simGroup` directly —
  no detour through `AdminGroupSelector`. `<App>` is given `key={simGroup}`
  so React fully remounts it on switch (fresh fetch, no stale memoized
  standings from the previous group). The full-screen `AdminGroupSelector`
  (and MoreMenu → "Switch group", which returns to it) still exist as the
  sign-out-capable entry point.
- **Admin cross-group search**: `SearchOverlay` normally only searches the
  active group's `ranked` players/teams. When `isAdmin`, `App` also computes
  `crossGroupRanked` via `scoreAllGroups(matches)` (scoring.js — temporarily
  swaps `PLAYERS`/`POT_OVERRIDES`/`KNOCKOUT_ONLY` per group and restores them
  before returning) and passes it down, so results from every group are
  listed too — tagged with their group name since teams/names duplicate
  across groups — plus family results (any group's `GROUPS[key].families`).
  Picking a result from a **different** group than the one currently active
  calls `onQuickSwitchGroup(key, {type, id})` — the `openTarget` param
  mentioned above. Since the switch remounts `<App>`, GroupGate holds the
  pending target in its own `pendingOpen` state (survives the remount) and
  passes it in as `initialOpen`; the freshly-mounted `App` opens that
  player/team/family modal itself in a mount-only effect, then clears it via
  `onInitialOpenHandled`.

### Player object shape

```javascript
{ name, teams:[…names], codes:[…TLAs], lateB:[…bool],
  grimReaper?:true, isBot?:true }
```

`lateB[i] === true` marks a team the player co-owns as a late addition; owner-
lookup helpers (`ownerOf`, `ownerOfTeamCode`) prefer the **non-lateB** owner
when a code is shared.

---

## Scoring System

> ⚠️ **The single biggest correction vs. the old docs.** Knockout points are
> **FLAT — the value for the highest stage a team reaches**, *not* a cumulative
> sum of every stage. The matrix variable is named `PTS_INC` ("incremental")
> and its header comment describes summing stages — **both are misleading**. In
> the actual code, `scorePlayers` uses `pts()` → `ptsTotal()`, which returns the
> single flat value for the highest stage. A Pot 4 team reaching the SF scores
> **500, not 1000**; a Pot 1 winner scores **100, not 195**.

A player's total = **flat knockout value (highest stage reached)** **+** **group-stage W/D/L points**, summed across their teams. The Grim Reaper scores separately (see below).

### Group stage (per game, per team)

| Result | Pot 1 | Pot 2 | Pot 3 | Pot 4 |
|--------|-------|-------|-------|-------|
| Win    | +2    | +4    | +8    | +12   |
| Draw   | +1    | +2    | +3    | +5    |
| Loss   | 0     | 0     | 0     | 0     |

`GROUP_WIN_PTS = [2,4,8,12]`, `GROUP_DRAW_PTS = [1,2,3,5]`.

**Live vs confirmed split.** A live match's points move the **displayed totals
and table positions** in real time — `scorePlayers`/`deriveStages`/
`deriveGroupPts` use `isSettled()` (which treats `IN_PLAY`/`PAUSED` as
finished). But the **sparklines and the knockout bracket are confirmed-only**:
they only redraw/resolve when a match is `FINISHED`. So during a live game the
big number rises while the sparkline stays flat and the bracket doesn't advance
or eliminate — everything snaps to the confirmed state at the final whistle.
Implemented by: `deriveSparklineHistory` replays FINISHED-only (no live point
appended); `deriveTeamHistory` reconciles its endpoint against a "confirmed
view" (live matches downgraded to `SCHEDULED` first, keeping qualification
credit but dropping live scores); `KnockoutBracket` computes `winner`/✕ only
when `status === "FINISHED"`.

### Knockout stage — FLAT value for highest stage reached (`PTS_INC`)

| Stage (`PTS_INC` key) | Pot 1 | Pot 2 | Pot 3 | Pot 4 |
|-----------------------|-------|-------|-------|-------|
| `LAST_32`        | 0   | 15  | 25   | 50   |
| `LAST_16`        | 5   | 25  | 50   | 150  |
| `QUARTER_FINALS` | 15  | 50  | 100  | 300  |
| `SEMI_FINALS`    | 25  | 100 | 200  | 500  |
| `FINALIST`       | 50  | 250 | 500  | 1000 |
| `WINNER` 🏆      | 100 | 500 | 1000 | 2000 |

A team is awarded **only** the row for its highest stage (e.g. a winner gets the
`WINNER` row, full stop). These numbers are effectively the cumulative totals —
they're just applied flat, not summed.

### Group stage penalty (`PTS_INC.GROUP_ELIM`)

| | Pot 1 | Pot 2 | Pot 3 | Pot 4 |
|---|---|---|---|---|
| Group elim | -50 | -15 | 0 | 0 |

### Tiebreak & sort order

`scorePlayers` sorts by: **total desc → Grim Reaper last → tiebreak desc**,
where `tiebreak = W×3 + D − L` across all the player's games. The reaper always
loses ties to real players (note: the reaper isn't always named "Josh" — Macklins
uses an anonymous "Grim Reaper").

Display ranks **share** on exact ties (same total *and* tiebreak) via
`_displayRank`.

---

## The Grim Reaper

One entry per group with `grimReaper:true` (named "Josh" in most groups, an
anonymous "Grim Reaper" in Macklins/Caversham). No teams; scores from:

1. **Group-stage upsets** — earns the absolute value of the owner penalty when a
   favourite goes out in the groups: **Pot 1 elim → +50**, **Pot 2 elim → +15**,
   Pot 3/4 → 0 (`reaperBountyForCode`).
2. **Goal-drought curse** — **+3** for every **0-0** finished group game
   (`goalDroughtPts`).

Calibrated to finish 7th–8th in a typical tournament; can spike mid-table in a
freak-upset year but **cannot win**. Dark-red card theme (see Visual Design →
danger palette). The win-probability sim keeps the reaper's total fixed (no
future upside once the group stage is done).

---

## Architecture — `scoring.js` functions

### Config / data
| Name | Purpose |
|------|---------|
| `GROUPS`, `PLAYERS`, `PLAYER_NAME_ORDER` | Rosters; active roster (runtime global) |
| `POT` | Team → pot (1–4). Includes **`COD` alias for `DRC`** (real API uses FIFA's "COD") |
| `GROUP_ASSIGNMENTS` | WC groups A–L → team codes (for elimination maths) |
| `PTS_INC`, `GROUP_WIN_PTS`, `GROUP_DRAW_PTS` | Points matrices (see Scoring) |
| `FLAG_ISO`, `flag()` | Team → flagcdn.com ISO code / URL |
| `BROADCAST`, `getBroadcast()` | Fixture → UK broadcaster (BBC/ITV); defaults to BBC |
| `STAGE_ORDER/LABEL/COLOR`, `fmt()` | Stage ordering, display labels/colours, date formatting |
| `MOCK_MATCHES` | Dev-mode fixture set (full group stage + knockouts through a simulated Final) |

### Pure derive / score functions
| Name | Returns / role |
|------|----------------|
| `deriveStages(matches)` | `{ eliminated, winners, stageReached }` — highest stage per team, who's out, who won. Group-elim only flags **unambiguous 4th** (`isDefinitelyFourth`, FINISHED group games only). Also credits teams that have **clinched** a top-2 group spot (`clinchedR32`) as having reached `LAST_32` *before* the real R32 fixtures exist (definite-only). **Knockout rounds (Last 32 → Semis) are live-projected**: whoever's currently ahead in an `IN_PLAY`/`PAUSED` match provisionally advances/is eliminated, same as `deriveMatchPts`'s live "+Npts" and how group matches already score live — self-corrects instantly if the live score (or final result) changes, since this recomputes from scratch every call. The FINAL is the one exception: only `winner && fin` crowns the actual World Cup champion; a live final's loser is still marked `FINALIST`/eliminated in real time, just not "champion" |
| `clinchedR32(matches)` | Set of team codes that have **mathematically** clinched top-2 in their group. Per-group brute force over every remaining-result combo (≤ 3⁶); a team clinches only if top-2 in **every** scenario, ties broken pessimistically. Best-3rd qualifiers deliberately not inferred (credited when real fixtures publish) |
| `deriveWDL(matches)` | Per-team `{w,d,l}` across all settled games |
| `deriveGroupPts(matches)` | Per-team group W/D/L points |
| `scorePlayers(matches)` | **Main scorer.** Ranked array: `total, teams[], w/d/l, tiebreak, hist, lastChange, pctChange` (+ `_eliminated`/`_matches` for reaper). Sort described above |
| `ptsTotal(code, stageKey)` / `pts()` | Flat points for a team at a stage (the real knockout-scoring path) |
| `compute24hRankChange(matches, ranked)` | Map name → **table-position delta over a rolling 24h window** (replaces old "% change"). +ve = moved up |
| `compute24hPtsChange(matches, ranked)` | Map name → points gained in the same 24h window |
| `simulateWinProbability(ranked, matches, N=5000)` | **Now used.** Monte-Carlo, pot-weighted KO matchups, handles shared codes, reaper fixed. Returns `{ players:{name→win%}, teams:{code→%}, predicted:{name→{rank,confidence,field}} }`. `predicted` = modal finishing position across sims among the **real** field (reaper excluded) + % of sims at that position; drives the player card's "Predicted finish (Nth of M) · X% confidence" stat |
| `computeBadges(ranked, matches, rank24hChange, winPctPlayers)` | Per-player badge arrays (see Badges); sorted rarest-first |
| `computeNewBadges24h(badgesNow, matches)` | Badges newly assigned in the last 24h (for the notifications drawer) |
| `deriveHistory(matches)` | **Bucketed** (MD1/MD2/MD3 then stage names) → `{ history, bucketLabels }`. BumpChart only |
| `deriveSparklineHistory(matches)` | **Per-match** (one frame per scoring event). Sparklines + bar race. Credits the **Last 32 clinch bonus** at the frame a team mathematically clinches (computed as-of-that-frame, awarded *silently* so it rides an existing frame and never spawns a new one — keeps overlays frame-aligned). **Best-3rd resolution (`resolveThirds`)** — the top-8 thirds' Last 32 bonus and the 4 non-qualifying thirds' GROUP_ELIM penalty — fires **in-loop the instant every group finishes**, so a group-stage penalty lands chronologically at the end of the group stage, not deferred to a post-loop frame at the very end of the timeline. This also brings its frame count into exact alignment with `deriveRaceEliminations`/`deriveRaceStages` |
| `deriveMatchPts(matches)` | Points attributable to each match id (TeamModal / match detail) |
| `deriveTeamHistory(matches)` | **Per-team** cumulative sweepstake-points history (Teams-table sparklines). Forward-replay of **confirmed events only** — same model as `deriveSparklineHistory`, keyed by team code: group W/D points as earned; the Last-32 qualification (+) via pessimistic `clinchedR32` (top-2) or `resolveThirds` at group completion (best-3rds), and the group-elim penalty (−) for 4th / non-qualifying-3rd; each knockout round reached (winner advances = banks next round). Using confirmed (never "as it stands") states is what avoids phantom rise-then-drop lines — e.g. a team that briefly sat in the provisional top-8 thirds is not credited a bonus it loses. A final reconciliation pins each endpoint to the exact displayed swPts. All series share one timeline; memoized in `TeamsLeagueTab`. *(Earlier "as-of-`deriveStages`" + running-max-clamp approach was replaced — the clamp couldn't undo provisional **over**-crediting that settles back down.)* |
| `deriveRaceEliminations(matches)` | Per-frame elimination snapshots aligned 1:1 with `deriveSparklineHistory` frames (bar-race crosses). **Keep frame-advance gating in sync with that function** |
| `deriveRaceStages(matches)` | Per-frame **tournament-stage label** (Group Stage Game 1–3, Last 32/16, Quarter/Semi Finals, Finals), aligned 1:1 with `deriveSparklineHistory` frames (same change-trigger as `deriveRaceEliminations`). Drives the bar-race stage overlay. **Keep frame-aligned** |
| `goalDroughtPts(m)` | 3 if a finished match is 0-0, else 0 (reaper) |
| `ownerOf(tla, ranked)` / `ownerOfTeamCode(tla, players)` | Owner lookup; prefer non-lateB. The `*TeamCode` form takes a raw roster (used by `sw.js`) |
| `isDefinitelyFourth`, `isSettled`, `groupGamePts`, `reaperBountyForCode`, `teamPts_sim` | Helpers |

---

## UI Components (`index.html`)

### Navigation & tabs

State: `tab` (`home`·`table`·`scores`·`race`) and `leagueView`
(`league`·`teams`·`knockout`). Bottom nav hides on scroll down.

| | Mobile nav (5) | Desktop nav (7) |
|---|---|---|
| Tabs | Home · League · Scores · The Race · More | Home · Players · Teams · Knockouts · Scores · The Race · More |
| League | one tab, inline Players/Teams/Knockouts toggle | flattened into 3 direct destinations |

- **Home** (`HomeTab`/`HomeMatchRow`) — dashboard: Top of the Table, Recent Results, Risers & Fallers, Up Next, each linking into the relevant tab.
- **League → Players** (`leagueView==="league"`) — the `PlayerRow` standings.
- **League → Teams** (`leagueView==="teams"`) — `TeamsLeagueTab`: every team in one list ranked by sweepstake points, styled like the Players table (flag + `Sparkline` + points; pot + owning player as subtitle). Row → team card. Sparkline history from `deriveTeamHistory` (per-team cumulative sweepstake points, endpoint reconciled to the **confirmed** swPts — a live match doesn't move the line, see "Live vs confirmed split").
- **League → Knockouts** — `TeamsTab` (knockout **bracket** via `BracketSlot`/`BracketMatch`/`BracketRound`). `TeamsTab` still contains a dormant `view==="groups"` group-tables block, no longer surfaced by the nav.
- **Scores** (`DayPicker`) — combined day-by-day schedule **+** results, BBC-style day strip. **The day strip lists only days that have matches** (`matchDaysOf`; Top 5 also respects the competition filter), each showing weekday · date · month so jumps between matchdays read clearly; Scores opens on — and the strip permanently tints + labels — the **focus day**: a live game's day ("Live"), else today if it has games ("Today"), else the next match day ("Next"), else the last ("Last") (`defaultMatchDay`; `DayPicker` `focus`/`focusLabel` props; Top 5 uses `anchorIso` as today). Selecting a day centres it by scrolling the strip itself (`strip.scrollTo`, not `scrollIntoView`, which could scroll the page on desktop); half-strip spacers at both ends let even the first/last match day — e.g. the last known date before the knockout fixtures are drawn — reach the centre). **Swipe left/right on the match list itself** (`DaySwipe` wrapper, all three apps) steps to the next/previous match day; only quick, clearly horizontal swipes count (|dx| ≥ 50px, ≥ 1.5× |dy|, < 800ms) so vertical scroll is unaffected; a short slide-in animation shows direction. **League tab sub-tabs swipe the same way** (`TabSwipe`, all three apps): left/right anywhere on the League content moves through the toggle's tabs in order (e.g. CL: Players · Families · Teams · Table & KO). Both wrappers share `useHSwipe`; a swipe that starts inside a sideways scroller (knockout bracket, pill rows, carousels) scrolls that instead, and only hands over to tab/day switching once the scroller is already at that edge (left end + swipe right = previous tab, right end + swipe left = next).
- **The Race** (`BarRaceModal`) — full-screen animated bar race.
- **More** (`MoreMenu`) — dev toggle, take the tour, view rules, subscribe to notifications, switch group.
- **Header logo** — admin-only: tap opens `GroupSwitcherMenu` to jump directly to another group (see GroupGate section above).

Desktop vs mobile is responsive (`isDesktop`): on desktop, Rules/Info is a tab and nav is a sidebar; on mobile they're bottom sheets.

### Key components
| Component | Notes |
|-----------|-------|
| `PlayerRow` | Collapsed card: rank, name + badges, 2-row flags (winner→alive→eliminated), sparkline, pts, **24h position-change pill**, chevron. Expanded: per-team breakdown; reaper gets a **Bounty Board** |
| `PlayerModal` / `SnapSheet` | Player detail bottom sheet — win %, full badge list, team breakdown |
| `TeamModal` | Per-team detail — results, points earned (`matchPtsById`) |
| `MatchCard` | Fixture/result card. **Rivalry tags** on upcoming first meetings only: 👑 **Title Showdown** (1st v 2nd), 🥊 **Grudge Match** (adjacent table positions); green border when active |
| `BumpChart` | SVG bump chart, **bucketed** history, RTL-scroll trick (starts at "now"), tap to highlight |
| `BarRaceModal` | Per-match history, stable alphabetical DOM order so CSS `top` transitions fire up *and* down; scrubber; elimination crosses from `deriveRaceEliminations` |
| `Sparkline` | 90×28 (default) SVG; green +ve, red reaper/-ve, grey zero |
| `Flag` / `FlagRow` | flagcdn images; `snail` variant flags late-B teams |
| `PushNotificationsSection` / `PushSettingsModal` | Subscribe flow; POSTs `{subscription, prefs, groupKey}` to the Worker |
| `NotificationsDrawer` | Bell — recent match events / new badges |
| `TourOverlay` | First-visit walkthrough (once per device via `localStorage["sw_tour_seen"]`); replayable from More |
| `InfoContent` | Rules: points matrix, Grim Reaper mechanic, team assignments |
| `App` | Root app (mounted by `GroupGate`); `GroupGate` | code entry / group switch |

### Badges (`computeBadges`)

Always-on flavour: 💀 **Grim Reaper**, 🤖 **Definitely Not Human** (MACK-BOT).
Performance: 🏆 Top Dog · 🥄 Wooden Spoon (bottom real player) · 🔮 The Prophecy
(highest win %) · 🚀 Climber / 📉 Sliding (24h table moves) · ⚡ On Fire (biggest
pts last round) · 🔪 Giant Killer (single biggest group upset) · 🐶 Underdog
(first Pot 4 team to reach the knockouts) · 👠 Cinderella (owns the **last**
Pot 4 team still alive — a live current-state badge like Top Dog, not a
"first to..." one; disappears once the last Pot 4 team is itself knocked
out) · 🥚 Early Bird · 🤡 Big Flop (first
Pot 1 favourite eliminated, group **or** knockout) · 🦆 Still Quacking (last
yet to score) · 🎸 One Man Band
(biggest gap between own teams) · 💥 Firepower / 💨 Firing Blanks (most / fewest
goals) · 🧱 Brick Wall / 🚰 Leaky (fewest / most conceded) · 🩸 First Casualty ·
⚰️ Wiped Out (first to have **all** their teams eliminated) · 🍞 Bread Winner /
🐑 Black Sheep — **family groups only** (`FAMILIES` global, set by GroupGate
like `POT_OVERRIDES`/`KNOCKOUT_ONLY`, null otherwise). Single-winner across
the whole group, like every other performance badge: each family's
top/bottom contributor by SHARE of their own family's combined points is a
candidate, but only the single highest share (Bread Winner) and single
lowest share (Black Sheep) across ALL families actually gets the badge. The
Grim Reaper's points DO count toward the family total when he's listed as a
member (e.g. Caversham's Macklin family includes "Josh") — excluding them
shrinks the total and inflates everyone else's share — but he isn't himself
eligible to win either badge.

Most performance badges are **single-winner** (exactly one holder). The full
badge list is sorted **rarest-first**, but the collapsed league row instead
shows the player's two most RECENTLY achieved badges (see "recent badge
ordering" below) — the two aren't the same thing any more.
*(Old `Clean Sheet`/`Rough Night` are gone — Clean Sheet → Brick Wall; 💎 → 🐶.)*

**Recent badge ordering:** most badges have no historical "achieved at" date
— they're just "is this true right now" checks (Top Dog, Firepower, etc.).
`App` tracks first-seen timestamps per `(player, badge label)` in
`localStorage["sw_badge_achieved_<groupKey>"]`, starting from whenever this
shipped — a badge lost and later re-earned gets a fresh timestamp. The
collapsed row (`PlayerRow`) is given the top 2 by that timestamp
(`mostRecentBadges` in `App`) instead of the full rarest-first list.

---

## Visual Design

### Colour palette (dark forest green) — `C` object in `index.html`
```javascript
bg:"#0d1f12"  surface:"#122018"  card:"#162a1c"  border:"#1e3d28"
muted:"#6b9e7a"  dim:"#8fba9a"  text:"#f0faf3"
accent:"#22c55e"  red:"#ef4444"  gold:"#f59e0b"
dangerText:"#f87171"  dangerTextBright:"#fca5a5"   // Grim Reaper / negative
```

### Player colours (fixed by roster index via `PLAYER_NAME_ORDER` → `PLAYER_COLORS`)
Assigned by position in the active roster, not by rank. (The original Rodents
mapping — Auz amber, George indigo, Toby orange, Sam pink, Paul violet, Elliott
red, Christoph emerald, Dollie blue, Josh green — only applies to that group;
other groups index into the same `PLAYER_COLORS` array.)

Cards: 14px radius, 10px bottom margin, no special 1st-place treatment.

---

## Data Flow

```
football-data.org  → Cloudflare Worker (CORS proxy)
  → fetchMatches()  GET /competitions/WC/matches?season=2026   (every 60s, 20s while any match is
     IN_PLAY/PAUSED — self-rescheduling setTimeout, not setInterval, so the cadence can change
     between polls; skipped in devMode)
     ├─ normalize COD → DRC at ingest (single choke point)
     └─ MERGE with existing state (API intermittently drops finished matches → flicker)
  → setMatches()
  → scorePlayers(matches) → ranked[]
  → compute24hRankChange / compute24hPtsChange → position & pts deltas
  → deriveHistory → bump chart;  (deriveSparklineHistory inside scorePlayers → p.hist)
  → deriveRaceEliminations / deriveMatchPts (guarded by typeof checks)
  → simulateWinProbability(ranked, matches, 5000) → winPct  (memoised on [matches])
  → computeBadges(ranked, matches, rank24hChange, winPct.players) → badges
  → goal-detection effect → goalFlash + push (via Worker → sw.js)
```

Most derivations run **unmemoised each render** (`scorePlayers(matches)` is called
directly); the heavier `winPct`, `badges`, `raceElim`, `matchPtsById` are
`useMemo`'d on `[matches]`.

---

## App State (selected)
```javascript
matches, loading, error, lastUpdated, refreshing
tab ("home"|"table"|"scores"|"race")        leagueView ("league"|"teams"|"knockout")
selectedPlayer, selectedTeam, scrollPlayerToBadges
showRace, showInfo, showTour, showMore, showNotifications, showPushSettings
devMode (+ devModeRef), copied, goalFlash, goalInfo (+ prevScoresRef)
barsVisible (+ lastScrollY, barLockRef), countdown, selectedDay
matchesRef, tabRef     // refs to read latest inside intervals/handlers
```
Browser **history integration**: modals/tabs push state so the device back
button closes them; Escape also dismisses the topmost overlay.

---

## PWA & Push Notifications

- `manifest.json` + `sw.js` (registered at the end of `index.html`).
- `sw.js` `importScripts('./scoring.js')` to reuse `GROUPS` + `ownerOfTeamCode`,
  so a goal push reads e.g. **"Henry's Netherlands scores!"** — roster data is
  never duplicated server-side.
- Push payload `{type:'goal', code, scoringTeam, home, away, hs, as, groupKey, tag}`
  → `buildGoalNotification` resolves the owner for that group.
- Subscribe flow (`PushNotificationsSection`) POSTs `{subscription, prefs, groupKey}`
  to the Worker; VAPID public key in `scoring.js`, private key = Worker secret.
- `notificationclick` focuses an existing window or opens the app.

---

## Dev Mode

Toggle from **More** (shows `DEV` when active). Uses `MOCK_MATCHES` (full group
stage + knockouts through a simulated Final). Auto-refresh is suppressed via
`devModeRef`; toggling resets to the League tab.

---

## Goal Flash Animation

`prevScoresRef` compares total goals per live match id between refreshes; an
increase sets `goalFlash` for ~2.5s — the page background pulses green and a
**⚽ GOAL!** overlay fades in/out. (Distinct from the push notification path,
which is server-driven via the Worker + `sw.js`.)

---

## Known Issues / Gotchas

- **`PTS_INC` is a misnomer** — points are flat (highest stage), not summed. See Scoring.
- **`PLAYERS` is a runtime-mutated global** — reassigned by `GroupGate`. Anything
  reading rosters reads it live; don't cache it across a group switch.
- **Shared team codes** (Silverstream late-B players) — a code can have multiple
  owners; `simulateWinProbability`, `deriveHistory`, and owner-lookups all credit
  all owners but prefer non-lateB for single-owner display.
- **COD vs DRC** — DR Congo is `COD` in the live API, `DRC` everywhere in our data.
  Normalised once at fetch ingest; `POT`/`FLAG_ISO` carry both keys as a backstop.
- **Partial API responses** — football-data.org intermittently omits finished
  matches; `fetchMatches` merges with existing state so points don't flicker.
- **Group-stage elimination** needs 3 games played, not in any knockout fixture,
  **and** unambiguous 4th (`isDefinitelyFourth` / `elimDate` h2h logic) — avoids
  false-flagging when a group finishes before the knockouts begin.
- **A group-stage exit isn't always literal 4th place.** A team finishing 3rd
  is only actually out if it misses the best-8-of-12 wildcard cutoff
  (`qualifiedThirdPlacers`) — that can only be known once **every** group has
  played all 3 games (FINISHED, not just `isSettled`/live), since it ranks
  3rd-placed teams against each other across all 12 groups. `computeBadges`'s
  local `elimDate` tracking (for First Casualty/Wiped Out) mirrors
  `deriveStages`'s own bottom-4-thirds pass for this — missing it meant a
  non-qualifying-3rd team (e.g. Uzbekistan finishing 3rd in Group K without
  making the wildcard cutoff) never got an `elimDate` at all, so Wiped Out
  could never fire for whoever owned it, and First Casualty could
  misattribute to a later, unrelated elimination instead.
- **Bar race / race eliminations must stay frame-aligned** — keep the
  frame-advance conditions in `deriveRaceEliminations` (and `deriveRaceStages`)
  in sync with `deriveSparklineHistory`. The clinch bonus is awarded *silently*
  precisely so it doesn't break this.
- **Orphaned Last-32 bonus** — the L32 qualification bonus is earned by finishing
  top-2, so it's the one points source **not tied to a single match** and has no
  natural Results row. Surfaced as a 🎟️ "milestone" row (pinned top of Results in
  player + team cards) via `stageBonusFor(tla, total, matches, matchPtsById)` =
  `team total − Σ(its per-match points)`. Shows only while **> 0**, so it
  **self-heals**: once the real L32 fixture plays, `deriveMatchPts` attaches the
  points to that game, the gap closes to 0, and the row disappears. P1 teams get
  no row (L32 bonus = 0). Group **penalties** (negative orphans) are not surfaced.
- API key + VAPID private key live as **Worker secrets**, not in the client.

---

## Deployment

GitHub Pages serves from `main`. Workflow (per `CLAUDE.md`):

1. Branch off `main`, make the change.
2. Validate logic changes with a Babel parse (headless-screenshot tooling is
   unreliable on this app — see `CLAUDE.md`); for visual changes, hand a throwaway
   copy of `index.html` to the user to preview.
3. Get the diff reviewed/approved, then commit (one commit per approved change).
4. Merge to `main` → Pages rebuilds automatically (~30s).

`index.html` + `scoring.js` deploy **together**. The CORS Worker only needs
redeploying if the API key/endpoint changes; the email Worker only if scoring
logic it imports changes.

> ⚠️ **Cache-bust rule (critical).** `index.html` loads scoring via
> `<script src="scoring.js?v=N">`. The browser caches per-URL, so re-uploading
> `scoring.js` alone does **nothing** until the query string changes — the old
> file keeps being served. **Every `scoring.js` change must bump `?v=N` in
> `index.html`, and both files must be deployed.** (The service worker is
> pass-through / no-cache, so it's not involved — this is plain HTTP caching.)
> Symptom when forgotten: "deployed but no change." Currently at `?v=4`.
