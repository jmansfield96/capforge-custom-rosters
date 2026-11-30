# CapForge Rosters

Real-life NFL rosters for **[CapForge: Football GM](#loading-the-files-into-capforge)**, free to use.

I've been building rosters for custom games for a while, and for Madden for years, so I've got the process
down. These are real NFL rosters converted for CapForge, and a few pieces are still in progress (see
[Known gaps](#known-gaps-please-read)).

## Quick links: paste these into the app

In CapForge, go to **NEW GAME → IMPORT**, paste each link into its row, press **VALIDATE**, and start at
**Reg Season**. [Full steps below.](#loading-the-files-into-capforge)

**PLAYERS**
```
https://github.com/jmansfield96/capforge-custom-rosters/blob/main/player-files/madden-27-players.json
```

**TEAMS**
```
https://github.com/jmansfield96/capforge-custom-rosters/blob/main/teams-files/nfl-teams.json
```

**STAFF**
```
https://github.com/jmansfield96/capforge-custom-rosters/blob/main/staff-files/example-staff.json
```

### 2026 season after Week 10

The same 2026 league brought up to date through Week 10 (games through November 16, 2026): real trades, cuts and
signings, injured players on their teams, and **traded future draft picks** (the Jets hold three 2027 first-rounders).
You still start at Week 1, with every team at 0-0. Use it on its own or with the teams file above. Its coaches are
also inside the league pack (see below).

**PLAYERS**
```
https://github.com/jmansfield96/capforge-custom-rosters/blob/main/player-files/madden-27-week-10-players.json
```

**LEAGUE PACK** (players, teams, staff and logos in one file; NEW GAME → START FROM PACK FILE)
```
https://github.com/jmansfield96/capforge-custom-rosters/blob/main/season-2026-week-10.cfpack.json
```

### 2018 season (Madden 19)

The real 2018 NFL season: Week 1 rosters, Madden 19 ratings, real 2018 contracts, and 2018 team names and
stadiums (the Oakland Raiders, the Washington Redskins, the Rams at the Coliseum). Use all three files together,
and start at **Reg Season**.

**PLAYERS**
```
https://github.com/jmansfield96/capforge-custom-rosters/blob/main/player-files/madden-2018-players.json
```

**TEAMS**
```
https://github.com/jmansfield96/capforge-custom-rosters/blob/main/teams-files/2018-teams.json
```

**STAFF**
```
https://github.com/jmansfield96/capforge-custom-rosters/blob/main/staff-files/2018-staff.json
```

---

## What's in here

| Folder | File | What it is |
|---|---|---|
| `player-files/` | `madden-27-players.json` | **2,051 players** on all 32 clubs, with ratings, positions, ages, colleges, jersey numbers, draft info and real contracts. It also includes each club's 2026 dead money. |
| `teams-files/` | `nfl-teams.json` | **All 32 clubs** with real city, name, stadium, conference/division and team colors. |
| `staff-files/` | `example-staff.json` | **672 staff**: 7 chairs per club (HC, OC, DC, special teams, 2 scouts, team doctor) plus a free-agent pool. Head coaches and coordinators are the real 2026 ones. |
| `player-files/` | `madden-2018-players.json` | **2018 season: 2,514 players**, 1,663 on Week 1 rosters. Madden 19 ratings, real 2018 contracts scaled from the $177.2M cap to CapForge's $300M, draft history, potentials set from how each player actually developed (his best Madden 20-23 rating), and faces matched to each player's real headshot. |
| `teams-files/` | `2018-teams.json` | **2018 clubs:** Oakland Raiders, Washington Redskins, and 2018 stadiums and colors. Use it with the 2018 players file. |
| `staff-files/` | `2018-staff.json` | The real Week 1 2018 head coaches and coordinators, set up for the 2018 team file (Raiders as `OAK`). |
| `player-files/` | `madden-27-week-10-players.json` | **2026 after Week 10:** every club's Week-10 roster (bye-week clubs: Week 9), players on injured reserve kept on their club, practice-squad players in free agency, and 97 traded 2027-2029 draft picks. Contracts and dead money as of November 30, 2026. Players new since the start of the season get generated ratings. |
| (repo root) | `season-2026-week-10.cfpack.json` | The Week-10 league as one pack: the players file above, the 2026 teams and logos, and the 2026 staff with Carolina's in-season change (Todd Wash, interim defensive coordinator). |

You can use any of the three files on its own. Use only the ones you want.

---

## Known gaps (please read)

- **Staff:** real head coaches and coordinators as of the 2026 season (2018 file: Week 1 2018); every other staff
  member is fictional, as are the two chairs with no real holder (2018 Texans OC, 2026 Buccaneers DC).
- **Most player faces aren't right yet.** CapForge draws players from its own set of cartoon portraits, and
  there isn't one for every real player. Each player was given the closest match I could manage, so many of
  them won't look like the real guy. That only affects looks. Ratings and gameplay aren't touched by it.
- **Ratings are a translation.** CapForge rates players differently from Madden, so every Madden rating was
  converted into CapForge's attributes. The overall ratings should land close to Madden's. Individual
  attributes won't always match one for one.
- **Rosters are a snapshot.** The main 2026 files reflect roughly the start of the 2026 season, so later trades,
  cuts and injuries aren't in them. For those, use the Week-10 file.
- **The Week-10 file:**
  - **Traded picks need the latest CapForge.** Older versions load the file, but every team gets only its own picks.
  - **Injured players stay on their team, so teams drop healthy depth to fit.** The game has no injured-reserve list
    for imported players and allows 53 per team, so about 10 lower-rated healthy players per team were moved to free
    agency to make room. Those injured players start healthy, since your season starts at Week 1.
  - **Contracts are from November 30, 2026,** two weeks after Week 10.
  - **Players new since the start of the season have generated ratings and an approximate face.**
  - **Conditional picks** are placed at the round and original team most likely as of Week 10.
  - **No long snappers:** the game has no long snapper position, so they are left out.

If you spot something wrong, open an issue and I'll fix it when I can.

---

## Loading the files into CapForge

The game loads these files from a web link when you start a new save.

1. **Copy the links** from [Quick links](#quick-links-paste-these-into-the-app) at the top of this page.
   Any other GitHub file link works too, and so does the **Raw** link. The link must start with `https://`.
2. In CapForge, tap **NEW GAME** and choose the **IMPORT** roster type.
3. Paste each link into its row: **PLAYERS**, **TEAMS**, **STAFF**. Any row you leave blank uses the game's
   default league for that part.
4. Press **VALIDATE** on each row. The game checks the file and tells you if anything is wrong.
5. **For the start date, pick "Reg Season"** (it should already be selected).
   > ⚠️ **Don't pick "Draft Day".** These rosters already include the real 2026 rookie class. Starting at
   > Draft Day runs a fresh 2026 draft instead, and the real 2026 draftees get dropped from your league.
6. Tap continue, pick the team you want to run, and start your career. You begin at Week 1 of 2026.

**Already have a save?** You can apply the team file there too: **Settings → EDIT TEAMS → LOAD TEAMS**, then
paste the `nfl-teams.json` link. That only changes names, colors and stadiums. Players and staff can only be
imported when you start a new save.

**Tips**
- Use the players and teams files together. The players are assigned to clubs by team number (1–32), so
  loading the players on top of the default fictional team names still works, but it will look odd.
- The files are big (the players file is about 2.5 MB), so give the download a few seconds on a slow
  connection.

---

## Where the data came from

Credit to the sources that did the real work:

- **Player ratings:** [EA SPORTS Madden NFL 27](https://www.ea.com/games/madden-nfl/ratings) player
  ratings, converted into CapForge's rating system. 2018 season: Madden NFL 19 launch ratings, via
  [theedgepredictor/nfl-madden-data](https://github.com/theedgepredictor/nfl-madden-data).
- **2018 rosters and contracts:** Week 1 2018 rosters and OverTheCap contract history from
  [nflverse](https://github.com/nflverse/nflverse-data), licensed
  [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). Contracts are scaled by 300 / 177.2 to CapForge's cap;
  a few clubs over the cap after scaling were trimmed to fit.
- **Contracts and dead money:** [Spotrac](https://www.spotrac.com/nfl/) team cap pages (cap hits, guarantees,
  contract years, dead cap).
- **Draft year and pick number:** [nflverse](https://github.com/nflverse/nflverse-data)
  (`players` and `draft_picks` data), licensed
  [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
- **Portrait matching:** player headshots listed in nflverse were used only to pick the closest CapForge
  cartoon face. No photos are in this repo.
- **Team info:** public team names, stadiums and official color hex codes.
- **Built with:** [Claude](https://claude.ai) by Anthropic. It helped write the conversion scripts, check
  the data and fix mistakes.

---

## Coming later

At some point I'd like to add a guide to making these files yourself: the file format, how ratings are
converted, and how to edit or build your own league. For now this repo is just the finished files.

---

## Disclaimer

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by the NFL, the
NFLPA, any NFL club, Electronic Arts, Spotrac, or the makers of CapForge. Team and player names and all
trademarks belong to their owners. Ratings are derived from Madden NFL 27 and Madden NFL 19 and are © Electronic Arts.
If you own something here and want it removed, open an issue and it will be taken down.
