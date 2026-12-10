# Punditry

Round-by-round write-ups for the Silverstream Teams chat. Claude doesn't remember
past chats, so **this folder is the memory**. Read all of it before writing a new post.

| File | What it is |
|---|---|
| `README.md` | This file: workflow and house style |
| `players.md` | Running notes per player: callbacks, recurring jokes, history. **Update after every post.** |
| `wc2026.md` | World Cup 2026 archive (the posts as sent) |
| `wc2026-results.md` | WC rosters, every recorded result with date, top-3 history, how it ended: the fact base for callbacks |
| `cl2026.md` | Champions League archive: append each post as it's sent |

## Workflow (per round)

1. Get the facts: results for the round, points per player, place changes,
   accolades. Source: the app (`cl.html` / `cl-scoring.js`), or the digest email,
   or what Josh pastes in. **Never invent a score, minute or scorer.** If unsure, ask.
2. **Lead with the labelled results.** The app flags them on the Matchday scores: 🦄 FAIRYTALE, ⚠️ UPSET ALERT.
   Those are the headline; biggest +pts haul next. Everything else is a one-liner.
3. Read `players.md` and `wc2026-results.md` for anyone who features, and look for a callback.
   **WC callbacks only when standout or funny**, usually 0–2 per post. Best kind: the **same two people met at the
   World Cup** (revenge, or "done it to you twice"). Check every pairing in the night's fixtures against
   `wc2026-results.md` (grep both names). If you use a day count, compute it from the dated results, never estimate.
   Chat banter Josh passes on (screenshots) is gold; tie it to the night's results.
4. Write the post (style below). Josh reviews and edits before sending.
5. Once it's sent, append the final version to `cl2026.md` and add any new
   running jokes or notable moments to `players.md`.

## House style (from the WC posts)

**Structure**
- Header: `🏆 SWEEPSTAKE DIGEST — <DAY DATE> 🏆` (one-off specials get their own header,
  e.g. `🚨 STORY OF THE NIGHT 🚨`, `🏆 THE FINAL CHASE 🏆`, `📌 CORRECTION / LATE ADDITION`)
- Lead with the **headline story**: the biggest swing, a late winner, a new leader
- Then the notable results, written as `<Player>'s <Team>`, with +pts and places moved
- 🏆 top of the table, 📉 fallers, 🤝 shared/clash fixtures, 💀 the absurd
- Close with `Next up:` fixtures and `Full table 👉 https://joshmacklin1.github.io/sweepstake/`
  (for the CL, point to the CL page instead)

**Voice**
- Dry, deadpan, mock-serious. Treat a tiny office sweepstake like a governing body scandal.
- Quick punchlines that land a paragraph, e.g. "Sweepstake inception." / "Punching above indeed."
- Escalate absurd situations straight-faced: corruption allegations against the
  commissioner, "spite was a valid tactic", "collecting the prize money from her sofa".
- Self-deprecating about the writer's own mistakes ("unlike whoever wrote that last digest 🙋").
- Numbers carry the story: pts gained, places moved, ties at the top.
- Gentle ribbing, never nasty. Everyone gets their moment, good or bad.
- **Humour first, a sprinkling of nostalgia.** Facts and scoring maths only when the joke needs them;
  it shouldn't read like a stats sheet.
- **Commentary, not a results readout.** Every line needs an angle: a pun, a mock-serious ruling, a dig.
  A bare "X beat Y 2–1" is a wasted line; cut it or give it a joke.
- **Speculative revenge:** frame WC head-to-heads as gossip: "Could it be revenge for Henry's Norway knocking out
  Ben's Brazil in the summer? We can only speculate." Never repeat the same phrasing twice in one post: vary it (e.g. a deadpan "Henry hasn't mentioned it. He doesn't need to.").
- **Short.** ~150–250 words; 3–4 sections is plenty. Cut weak sections ("Quick ones" lists, mild filler) rather than keeping everyone in.
- **Section titles feature a club or a person**, ideally alliterative ("COMO, CONTINUED", "LENS LANDS THE LOT", "THE WESLEY FILES").
- Don't reuse a section title or metaphor across posts too soon (e.g. "timeshare" belongs to Como). One headline story, a few people, then one-liners. Leave stuff out.
- **About the people, each mentioned once.** Organise by person, not by fixture. If someone is the headline, fold
  everything about them (result, maths, accolades, callback) into that one spot; no second appearance later.
  An opponent can be named in someone else's line, but don't then give them their own line too.
- **No direct quotes from the Teams chat.** Paraphrase the banter ("tried to trade Slavia for PSG").
- **Every block gets its own section title** on its own line (e.g. `🦄 THE TRADE THAT WASN'T`, `🍼 BOTTLE JOB`,
  `⚡ QUICK ONES`, `👀 THE CHASE`), so nothing reads as sitting under the headline.
- **WC callbacks name the owners of both teams**: "Ahmet's Croatia 1–0 Stephen's Panama", not "Croatia 1–0 Panama".
- No separate matchday table block: it repeats names. Put "top of the Matchday table" in the person's line.
- **Explain the maths when it's the story** ("6 for a Pot 4 win + 6 Goal Fest = +12"). People enjoy
  seeing why. Reference the **Matchday table**, not just the overall table.
- **Accolades:** name the *new* ones the night's results trigger, where it's funny: a "trophy cabinet" for the hero,
  a pile-up of bad ones for the victim (e.g. 🍼 Bottler + 🤢 Motion Sickness on the same night). Triggers are in
  `computeBadges` in `cl-scoring.js`; many are "most recent" (Bottler, Spoilsport, Giant Killer ties), so the
  latest night usually moves them. Round-level ones (🌟 Matchday MVP, ⚡ On Fire) aren't final until the round ends:
  say "pending". Don't claim one you can't derive from the results or see in the app.

## Learning from Josh's edits

Josh edits before posting. The sent version goes in the archive verbatim; compare it with the draft and adapt.
From MD6:
- **Names in the post are friendly first names**, not app display names: Wesley/Wes, William/Will A, Dr Ahmet,
  Alexander (= Alex B), Peter (= Peter H), Luke, Nick, Ollie. Full name or title on first mention, short after.
  (Keep using display names in notes and logs: they're unambiguous.)
- Softens claims he can't vouch for into a wink: "the commission which we presume is still chaired by Ben?".
- Adds a twist to badge mentions: "Bottler and Motion Sickness badges to make him feel better".

- Callbacks to the *previous* digest within the same matchday land well ("Craig, pillaged by Vikings on Monday, is feeling much better").

## Across the season

It's the whole year's experience, not every idea every week. Vary the angle between digests:
some weeks lean on callbacks, some on accolades, some on the table race or the chat banter.
Before writing, skim the last two posts in `cl2026.md` so the same joke or angle isn't reused too soon.

## CL scoring cheat sheet (from `cl-scoring.js`; re-check there if rules change)

League phase, per game, by the club's pot:

| | P1 | P2 | P3 | P4 |
|---|---|---|---|---|
| Win | 1 | 2 | 4 | 6 |
| Draw | **0** | 1 | 2 | 3 |
| Clean sheet bonus (conceded 0) | 1 | 1 | 2 | 3 |
| Goal Fest bonus (scored 4+, any result) | 1 | 2 | 4 | 6 |

- Max for one game: P4 win with 4+ goals and a clean sheet = 15.
- Fixture labels in the app = pot gap of the winner over the loser: ⚠️ Upset Alert (1), 🔪 Giant Killer (2), 🦄 Fairytale (3).
- 💀 Grim Reaper: an extra entry with no clubs that feeds on upsets and 0-0s; can't win.
- Knockouts: flat points for the furthest stage reached (higher for lower pots); see `PTS_INC` in `cl-scoring.js`.

**Names**: use the app's display names (Alex DL, Luke DF, Nick S, Will A/B, Peter H/W, Ollie P).
No surnames in this repo; it's public.
