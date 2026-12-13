# FCHL league site (HLM27 sim league)

Zachary is GM of the Chicago Blackhawks (CHI) in the FCHL, an online Hockey Legacy Manager 27 league that uses real player names. This repo publishes the league site on GitHub Pages: https://zacharymichaud.github.io/fchl-hml27/. It has six tabs: the GM trade report cards, plus team value, the cap board, standings, player stats and progression. It is the PHL site's build (`../phl-hml27`) pointed at this league.

Zachary is a developer. Keep answers short and decision-ready. The page is public to the whole league: only league-wide facts any GM could look up in the game go on it. Chicago's plans and notes live in Zachary's private workspace, not here.

Status: first published Nov 12, 2026 and rebuilt the same day from the four saves through Nov 2, 2026 (repo github.com/ZacharyMichaud/fchl-hml27; Pages serves the `main` branch). Rebuilt Nov 13, 2026 to show the overall the game shows, with the temporary streak or injury modifier (see Ratings in the PHL file); five players in NHL organizations carry one on the Nov 2 save. Rebuilt again the same day so Team value prices rating changes (see Team value). Rebuilt Nov 15, 2026 on the Dec 2, 2026 save, Nov 17 on the Jan 2, 2027 save and Nov 18 on the Feb 2, 2027 save. Rebuilt Nov 21 on the Feb 28, 2027 save and Nov 22 on the Apr 12, 2027 save (the regular season's last day), pushed together. Rebuilt Nov 26, 2026 on the Jun 22, 2027 save (after the playoffs, on draft day), with Player stats now keeping the lines of players who left the save (see below). Rebuilt again the same day with the rest of the PHL's fix of that day (phl-hml27 98d90bf): retirees come from the save's retired file with their playoff lines, departed players keep their lines in every season, the goals check covers the playoffs, and Standings shows the lottery winner. Rebuilt Dec 1, 2026 on the Jun 26, 2027 save (after the draft) with the PHL's contract-season fix of that day (see Cap in the PHL file): contracts roll at the draft, so the Cap tab starts at 2027-28 and lists 2028's free agents, where the calendar rule had every contract a season early. Its "On pace for" no longer adds a full new season to last season's charge, which had put all 32 teams over the cap. Rebuilt Dec 2, 2026 with Team value split into the 2026-27 season and the 2027 draft (see Team value), and pushed with the Jun 22 port above. Rebuilt Dec 12, 2026 on the Jul 2, 2027 save (#3966 and #3967), with the PHL's fix of that day (phl-hml27 d3cab80): the shown overall puts the modifier on Offense and Defense before they round, as the game does (see Ratings in the PHL file), which moved one player in an NHL organization (Zachary Nyman, 65 to 66).

## How it relates to the PHL site

- The scripts are copies of the PHL site's, with every league fact moved into `league.py`: the name, the home team, the saves folder, team names (Quebec plays in Colorado's place) and the trade lists.
- `../phl-hml27/CLAUDE.md` documents the save format, values, ratings, the grading rules and the page conventions. All of it applies here except what this file says.
- Differences from the PHL scripts, to keep in mind when porting a change either way:
  - Edge divides by the value moved counted at its size, |in| + |out| per trade, not by in + out. A contract with negative value made Seattle's Edge −574% under the PHL formula (it is −46.1% here). Quebec is the only grade it changes (B+ to B).
  - The trades lede says "on Sep 1, 2026" when every trade is on one game day.
  - Team value: with a single period the table shows one grade column, not the period and an identical Overall. The value tool is found one or two folders above the saves and is called with `--league fchl`.
  - Standings: "Under the hood" is hidden until a game is played. The race constants are the PHL's fit (same game, same roster file); refit with `fit_race_model.py` after this league's first season.
  - Player stats: the preseason gets a table until the regular season's first game, so the tab isn't empty on opening day.
  - Player stats: `retired()` reads every batch of the retired file. The game writes retirees up to 100 to a gzip member, each its own JSON list, and this league had 130 after 2026-27 (100, then 30). The PHL's `retired()` reads the file as one JSON document, which fails on a second batch and finds nobody; its files have held one batch so far (75 and 83). A file that won't parse stops the build instead of passing for an empty one.
  - Progression: a short note stands in until a league's first tick (this one's came on Nov 2, 2026).

## Files

- `league.py`: the league's facts and trade lists. The first place to look.
- `build_report_cards.py`: builds `report.html` from the saves, then runs `site_pages.py` for the other tabs. `python build_report_cards.py`, about a minute.
- `site_shell.py`, `site_pages.py`, `site_value.py`, `site_cap.py`, `site_standings.py`, `site_stats.py`, `site_progression.py`, `fit_race_model.py`: as in the PHL repo.
- `index.html` (the loader) and `report.html`, `value.html`, `cap.html`, `standings.html`, `stats.html`, `progression.html`: generated.
- `../fchl/saves/`: the official league saves, outside this folder. Never commit saves.
- `../tools/value_grades.py`: the value tool, shared with the PHL. Its `LEAGUES["fchl"]` phase list needs a new entry as each season unfolds.

## After each sim block

1. The new save zip goes in `../fchl/saves/`.
2. `python build_report_cards.py`, check the output (counts, a few cards, every tab in a browser), commit the six pages plus any script changes, push. Pages deploys on push.
   - A `CHECK:` line is a move entered like a waiver claim or an offer sheet. Ask Zachary which it was and add its ids to the matching list in `league.py`.
   - A new "combined" group in the output needs the same question (see Trades).
   - The Player stats `CHECK:` (players' goals don't add up to a team's, in this season's regular season or its playoffs) is a different thing: a player who scored for that team is missing from the save.

From the eleven saves through Jun 26, 2027 (the 2027 draft and the contract roll are done; three trades on draft day) the build gives 6 combined deals, 121 deals and 243 ledger rows; 32 teams over 2 periods; 886 contracts through 2034-35 (the contract season is 2027-28 now; on Jun 22 the whole organization sat on the NHL roster, 1,506 contracts); 1,344 games played and 0 to play; 689 skaters and 71 goalies in the NHL, 1,611 players in other leagues and 3 tables (the playoffs have one now), with goals matching the standings for 30 of 32 teams and the playoffs for 16 of 16, and 35 NHL lines kept for players who left the save this season; 1,302 rating changes over 5 monthly ticks. Carolina won the 2027 lottery.

Players who left the save keep their lines (`departed`, see Player stats in the PHL file). 21 come from the 13 who retired after the playoffs (Kreider, Benn and Palmieri among them), read from the newest save's retired file with their playoff lines, and 14 from players gone by Jun 22 who aren't among the retired (8 goals between them), read from the last save that held them. Before Nov 26, 2026 this save put 11 teams' goals out of line. The first port of `departed` that day read the retirees from the Apr 12 save, before the playoffs, so the playoffs table lacked their lines (Benn's 6 goals for DAL among them) until the second.

The build still prints `CHECK: players' goals don't add up to the team's for FLA, PIT`. Neither is a trade, so nothing goes in `league.py`. Florida's players have 285 goals against the team's 286: the team's 69 goals between the Feb 28 and Apr 12 saves match its games, but its players gained 68, and none of them left in between. Pittsburgh's have 322 against 324, 2 short since the Feb 2 save: the team's 66 goals since the Jan 2 save match its games, but its players gained 64, and none of them left. Each missing goal belongs to a player in no save and no retired file, most likely a depth player the game generated and dropped between the two saves. `departed` can't recover them, so the line stays until the season's lines reset in September; earlier seasons aren't checked. Zachary's call (Dec 2, 2026): not trades, push with the line standing.

## Trades

- 129 trades (#3832 to #3960). #3958 to #3960 are dated Jun 24, 2027, draft day, and first appear in the Jun 26 save: Makar QUE to NYI (#3958, for Eklund, Eiserman and three 1sts), Fiala LAK to MIN and Karlsson NYI to NSH. None combine and none is flagged. #3945 to #3957 are dated Feb 28, 2027, the trade deadline, and first appear in the Apr 12 save. #3935 and #3936 are dated Jan 2, 2027 and first appear in the Feb 2 save. #3832 to #3907 are all dated Sept 1, 2026: the league dealt through the whole preseason on one game day. The first save holds #3832 to #3857, the second up to #3906, the Oct 6 save adds #3907. #3908 to #3915 are dated Oct 6, 2026 and first appear in the Nov 2 save; none of them combine. #3916 to #3927 are dated Nov 2, 2026 and first appear in the Dec 2 save. #3928 to #3934 are dated Dec 2, 2026 and first appear in the Jan 2, 2027 save.
- The same-day rule (same two teams, one part at 5 assets) therefore also catches deals made weeks apart. Until Zachary says otherwise, only back-to-back trade numbers count as one deal:
  - Combined: BUF–SJS 3832+3833 (Celebrini), PIT–WPG 3849+3850+3851 (Connor; T. Hayes rides on a 7th-round swap that is swapped straight back) and NSH–QUE 3896+3897 (Marchment for Marchessault, with a swap of 2028 1sts). NJD–DET 3926+3927 (Nov 2, 2026): Faulk to New Jersey, Detroit keeping half his salary, for Gashilov, Rodrigues and three 3rds, then all of it back the same day with a different set of 3rds; one deal, confirmed by Zachary Nov 15, 2026. WSH–EDM 3950+3951 (Feb 28, 2027: Hutson and Leonard, then Sourdif for a 2nd) and WSH–DET 3954+3955+3957 (Wallinder, Seider, then Gibson for Nedeljkovic), both by the same-day rule. 3957 comes after PIT–VGK 3956, not straight after 3955, but Zachary said combine all three (Nov 22, 2026).
  - Left split (`KEEP_SEPARATE`, by the later trade): SJS–PHI 3881 (Bunting), CHI–SJS 3872 (Comrie), QUE–PHI 3882 (Moser), QUE–VGK 3885 (Burns), QUE–SEA 3886 (Landeskog), NSH–VGK 3901 (O'Reilly), NSH–QUE 3903 (Josi), NYI–NSH 3932 (back-to-back with 3931, Dowd for Stjernberg; Zachary said keep them separate, Nov 17, 2026).
- `CHECKED_TRADES` holds 3850, 3851, 3903, 3926 and 3927: flagged as claim-like (a pick goes out and comes back), kept as trades.
- No waiver claims or offer sheets yet. One three-team trade: #3869 (QUE, NYR, with NJD keeping half of Svechkov's salary).
- Player values in the Sept 1 saves are live in this league (2,124 of 2,174 NHL-owned players carry one, and they agree across the two saves), unlike the PHL's opening save, so nothing is marked stale. All three saves hold pick values.

## Team value

- Two periods since Dec 2, 2026 (Zachary's call), split as the PHL's 2027 is: "2026-27 season" (the preseason, the regular season, the playoffs and the contract-year rollover at the draft) and "2027 draft" (players drafted against the picks used, draft-day trades and re-signings). Both run to the latest save, so the page marks them "so far", until free agency's first save lands; then end them there and add free agency and the summer as in the PHL's list. The totals are the same either way: before the split the one open season phase took the draft too. Chicago is 1st on the Jun 26 save (season A+, draft B+).
- Until the Jun 22 save there was one period, "2026-27 season": the preseason and the regular season to date. The Nov 2 save caches only 74 of 2,190 player values, so most of that save's values are copied or estimated, as the page's own table shows.
- The first save already holds trades #3832 to #3857, so they sit outside the value grades; the trade report cards cover them.
- A player whose rating changed since his last stored value keeps that value, moved by the game's value per overall point at his level. The value tool measures that rate from players stored at two overalls on the same contract. This league's saves can't measure it yet (9 such pairs after the Nov 2 tick), so since Nov 13, 2026 the tool uses the PHL's measurement at every level this league can't measure (same game). Before that, the 289 players under NHL contract whose rating changed by the Nov 2 save kept their old value, so development since Oct 6 was missing from every grade (prospects without an NHL contract are valued by potential, not rating, so theirs don't move). Chicago went from C+ to B and Buffalo from B- to A; moves-only grades didn't change.

## Open

- Zachary to confirm the combined and split groups above, and that 3850 and 3851 are the Connor trade's overflow rather than a waiver claim.
- Whether the PHL site should take the same Edge rule.
- GM names (`GM_NAMES` in `league.py`) if they should show on the cards.
