# 🟤 Thin Mint Announcer's View

[![Version 1.4.6](https://img.shields.io/badge/version-1.4.6-7FC251)](#whats-new-in-146)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE.txt)
[![Compatible with CRG](https://img.shields.io/badge/CRG%20ScoreBoard-v2025%2B-blue.svg)](https://github.com/rollerderby/crg)
[![HTML5](https://img.shields.io/badge/HTML5-pure--client-orange.svg)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Maintenance](https://img.shields.io/badge/maintained-yes-brightgreen.svg)](./)
![Trans Rights](https://pride-badges.pony.workers.dev/static/v1?label=trans%20rights&stripeWidth=6&stripeColors=5BCEFA,F5A9B8,FFFFFF,F5A9B8,5BCEFA)

**A live, read-only roller derby announcing companion for CRG ScoreBoard.**

Thin Mint Announcer's View (TMAV) puts the game information announcers, stream talent, and production crews need in one browser-based dashboard. See the score, clocks, lineups, penalties, jam history, and story angles without constantly switching between scoreboard views.

> Announcers should focus on the story, not the data.

<img src="assets/dashboard.png" width="960" alt="Announcer's View in dark mode showing the live clock, score, team lineups, penalty heat, recent jams, and period and game statistics." />

*Example dashboard with fictional teams and skaters.*

[Get started](#get-started) · [Explore the tools](#explore-the-tools) · [Documentation](#documentation) · [Controls](#controls) · [Support](#support-and-feedback)

## Get started

**Download the latest distribution ZIP from the Releases section of this repository.** Extract it to a folder on your device. No executable installer, additional JavaScript package, or separate Announcer's View server is required.

### Requirements

- [CRG ScoreBoard](https://github.com/rollerderby/crg) **2025 or newer**, with an active game.
- A current desktop or tablet browser with JavaScript, WebSocket, and local storage support.
- Access to a running scoreboard on the same computer or local network, or a provisioned CRG WSProxy connection for remote use.
- A landscape display, iPad mini class or larger. The standard landscape view requires at least **960 × 500 CSS pixels** of browser viewport. Phones are intentionally unsupported.

### Connect to a game

1. Ask the scoreboard operator for the CRG host/address and port.
2. Open [`announcers.html`](announcers.html) in your browser as a local file (not in a document preview).
3. Enter the host and port, then select **Connect**.
4. Check the teams, score, jam number, and clocks against the official scoreboard before going on mic.

| Connection | Example | How it works |
|---|---|---|
| Same computer | Host: `localhost`, port: `8000` | Direct connection to CRG running on your device. |
| Local network | Host: `192.168.1.25`, port: `8000` | Both devices must be able to reach the scoreboard over the network. Use the actual address and port provided by the operator. |
| CRG-hosted | URL supplied by the operator | When served from CRG's own web server, Announcer's View connects automatically. |
| Remote (WSProxy) | Open the app URL with `?mode=remote` | Enter your provisioned CRG WSProxy hostname. Uses secure WebSockets (normally port 443); a configured relay is required. |

You can paste a full CRG page address in the connection screen. **Remote mode is not a public relay service by itself**; work with your venue's technical or scoreboard team to arrange access.

See the [Getting Started guide](Documentation/TMAV%201.4.6%20Getting%20Started.pdf) for a walkthrough.

## Explore the tools

The numbered markers in the illustrations correspond to the keys in the [Quick Reference Guide](Documentation/TMAV%201.4.6%20Quick%20Reference.pdf). All examples below use fictional game data.

### Live dashboard

- Period, jam and lineup clocks, game state, and lead/score differential indicators.
- Team scores, current jam points, lineup, star passes, jammer trip and box status, and power jams.
- Timeouts and official reviews, penalty heat, recent jam history, and period/game totals.
- Click or tap a team name, jammer row, or penalty heat panel to open a focused breakout view.
- Light and dark modes for different announcing environments.
- Adaptive sizing keeps the full five-skater lineup visible on supported smaller displays and enlarges readouts on larger screens. In windows under about 600 pixels tall, the bottom row shows two recent jams instead of four and hides the summaries; press **J** for the complete history.
- Hover over an emoji, or tap it on a tablet, for a description. Long names and Inside Track notes adjust to fit.

<details>
<summary><strong>Annotated dashboard</strong></summary>

<img src="assets/dashboard-key.png" width="960" alt="Annotated main dashboard with 29 numbered feature markers covering clocks, scoring, penalties, lineup, Inside Track, history, summaries, and controls." />

</details>

### Inside Track — find the story

Inside Track is a rule-based context engine that surfaces relevant talking points from live game conditions and recorded jam history. It is intentionally quiet during jams, then provides useful context between jams, during timeouts and at halftime.

| Category | Example talking point |
|---|---|
| Risk | A skater has six penalties; a team has exhausted its timeouts. |
| Momentum | A team cuts a 24-point deficit to 12; the game changes leads. |
| Performance | The current jammers have faced each other three times, with a 20–16 points advantage. |
| Trivia | The teams have played a tight, low-scoring stretch over recent jams. |

These are illustrative examples, not predictions. The engine also identifies scoring runs, scoring and lead droughts, penalty kills, foul-outs, scoring milestones, team and game highs, power-jam performance, lineup impact and halftime insights.

<img src="assets/inside-track.png" width="850" alt="Inside Track History with category filters, export controls and a list of penalty, jammer performance, momentum and scoring-share talking points grouped by period and jam." />

**How to use it:** Press **T** to open the history, filter by category, and export notes for halftime or postgame preparation. Press **I** to mute or unmute the main strip; use **← / →** to revisit its displayed talking points.

History-based insights depend on available CRG records. Missing data can limit the notes; verify the official information before using it on air.

### Jam History — recap the game

Recent jams appear on the dashboard (four normally, two in very short windows). Press **J** for the full history, including:

- Period-separated jam results, cumulative score and differential, lead jammer and documented jam-ending status.
- Star-pass and power-jam annotations, NI (no initial pass), timeout and official review entries.
- Corrected results from CRG, including changes entered after the whistle.
- **Retrieve Missing Data** to recover completed jams still available from CRG after a late join or interruption.
- Plain-text game and period summaries, and all-jammer exports.

<img src="assets/jam-history.png" width="850" alt="Full jam history with retrieve missing data, export text, export jammers and clear controls, plus period-separated completed jams and timeout/review rows." />

**Example:** A red X on an early-ended jam means the ending reason wasn't recorded; it does not mean the jam was invalid. A stopwatch represents a full two-minute jam.

### Jammer statistics — compare matchups

Click any jammer row on the main dashboard, or a lead jammer's name in Jam History. The statistics view provides recorded jam counts, points for and against, average points per jam, lead percentage and net point differential.

<img src="assets/jammer-stats.png" width="690" alt="Ctrl Alt Defeat's individual game statistics, opponent filters and completed jam log." />

Select an opposing jammer to isolate their head-to-head matchup.

<img src="assets/jammer-matchup.png" width="690" alt="Head-to-head filter for Ctrl Alt Defeat versus Lady Lunge: three jams, 20 points for, 16 against, 6.7 average, 33 percent lead and plus four net differential." />

In this example, **Ctrl Alt Defeat has scored 20 points against Lady Lunge across three recorded jams, allowing 16 and holding a +4 net differential**. That gives an announcer useful context for the next time these two meet. Click **All** to restore the full game view. Export the displayed statistics as a text file.

### Penalty Detail — see the context behind the counts

The center panel's **Penalty heat** highlights skaters at risk of fouling out. Six penalties display a warning; seven display a danger indicator. Press **X**, or click/tap the panel, to open Penalty Detail.

<img src="assets/penalty-detail.png" width="850" alt="Penalty Detail grouped by team, showing skaters, counts, penalty codes, period and jam numbers, a six-penalty warning and a note about incomplete penalty details." />

CRG remains the source of truth. When CRG reports more penalties than it provides individual codes for, TMAV indicates the missing detail rather than guessing. Press **P** for the penalty code reference. Supported detected rulesets include WFTDA, IORDA (including legacy MRDA-named rulesets), JRDA and RDCL.

### Team rosters and officials — put names to the game

Click or tap either team name to view its roster, with numbers, derby names and pronouns where supplied by CRG.

<img src="assets/roster.png" width="850" alt="Team roster showing derby numbers, names and recorded pronouns for Neon City Rollers." />

Press **O** to view the officials crew, including referees, non-skating officials, head officials, assigned teams and available league/certification information. **T1 / T2** identifies an official's starting team; **⇄** indicates a team switch at halftime.

<img src="assets/officials.png" width="850" alt="Officials overlay showing referee and non-skating official assignments, head-official markers, roles, leagues and team assignment tags." />

## What's new in 1.4.6

- **Adaptive dashboard:** clocks, period/jam numbers, scores, team names, lineups, penalty heat, recent history and summaries scale with the available screen space.
- **Better visibility on smaller screens:** all five lineup positions stay visible on supported smaller laptops without zooming out; short windows show the two most recent jams and hide the summaries to preserve space.
- **More readable details:** long team names wrap, skater names and Inside Track notes shrink when needed, and long names no longer displace penalty counts. Pop-ups also scale to the screen.
- **Clearer indicators:** hover or tap emojis for explanations; the connected badge is a green dot that stays out of the jam-clock label.

### Recent additions in 1.4.5

- **Expanded Inside Track:** head-to-head matchups, power-jam scoring, foul-outs, comebacks, timeout/review warnings, and a dedicated halftime set.
- **Cleaner game transitions:** jammer and pivot positions return to their original spots when a star-pass jam ends; better handling of incomplete box-trip data.
- **Officials assignments:** T1/T2 and halftime switch indicators.
- **IORDA compatibility:** automatically recognizes rulesets with the former MRDA name.
- **Improved late-game and name handling:** more accurate timing of late-game notes, preservation of skater names, and refined six-penalty alerts.
- **Expanded documentation:** illustrated setup guide, indexed manual, and annotated quick reference.

For the full list of changes, see [CHANGELOG.md](CHANGELOG.md).

## Documentation

| Guide | Best for |
|---|---|
| [Getting Started](Documentation/TMAV%201.4.6%20Getting%20Started.pdf) | First-time users and game-day setup. |
| [User's Guide and Manual](Documentation/TMAV%201.4.6%20Users%20Guide%20and%20Manual.pdf) | Complete functionality, screen references, the Inside Track rule catalog, exports, recovery and troubleshooting. |
| [Quick Reference Guide](Documentation/TMAV%201.4.6%20Quick%20Reference.pdf) | Annotated dashboard and breakout modules for quick trackside lookup. |
| [Plain-text README](README.txt) | System requirements, connection instructions and support details included in the download. |

The complete documentation suite is included with the distribution.

## Controls

| Key | Action |
|---|---|
| **A** | About / Help |
| **J** | Jam History |
| **P** | Penalty Codes |
| **X** | Penalty Detail |
| **O** | Officials |
| **T** | Inside Track History |
| **I** | Mute/unmute Inside Track |
| **← / →** | Previous/next Inside Track talking point |
| **D** | Toggle light/dark mode |
| **W** | WebSocket Inspector (diagnostics) |
| **Esc** | Close open overlay |

**Touch controls:** The tablet dock includes About, History, Codes, Officials, Inside Track, Mute and Theme. Tap a team name for its roster, a jammer row for statistics, or the penalty heat panel for Penalty Detail.

## Game-day tips

- **Before the first whistle:** Confirm the active game and the live feed. Check the matchup and crew information; choose a theme appropriate for your workstation.
- **During a connection interruption:** The normal connected indicator is a green dot; a red badge and connection text return if the feed drops. The last known board remains visible but is not live. TMAV attempts to reconnect automatically. In manual connection mode, select the red connection badge to change the scoreboard if needed.
- **After reconnecting:** Verify the clock and score, then open **J → Retrieve Missing Data** to recover available completed jams.
- **At halftime or postgame:** Review **J** and **T** and export history, individual jammer stats and Inside Track notes.
- **Before switching games or clearing browser data:** Export anything you want to retain. Browser autosave is local to the device/profile, not a backup.

## Design philosophy

Thin Mint Announcer's View is built for the rhythm of live roller derby.

- **CRG is the source of truth.** TMAV reads the feed; it does not operate the scoreboard or make officiating decisions.
- **The game comes first.** Clock, score, lineups and immediate state should stay visible at a glance.
- **Context, not noise.** Insights support the commentary rather than dictate it; silence during jams is intentional.
- **Accessible knowledge.** Clear references and practical documentation help both new and experienced announcers use the same tools.

## Support and feedback

Bug reports, feature requests, usability feedback and suggestions are welcome. Open an issue in this repository or contact **[announcersview@thnmnt.com](mailto:announcersview@thnmnt.com)**.

For bug reports, please include:

- TMAV and CRG ScoreBoard version.
- Device, operating system and browser.
- Connection mode (direct, CRG-hosted or WSProxy).
- Steps to reproduce, expected behavior and what actually happened.
- Relevant screenshots or WebSocket Inspector logs (**W**), if available.

The WebSocket Inspector provides selected live CRG values, incoming updates and penalty properties for troubleshooting. Remove sensitive or personal information from screenshots or logs before sharing them.

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss the proposed change and how it supports the announcing workflow.

### A note on AI-assisted development

This project does not use or include LLM or generative AI features, and none will be added. Contributions must be human-authored and may not be wholly or substantially generated by AI.

## Credits

Designed and developed by:

- Haley "Thin Mint" Stelly
- Charlie "KO Belle" Humphreys
- Hannah Keyser

Special thanks to the following individuals and leagues for their inspiration and assistance:

- [**Michi-chan**](https://www.michichan.com/)
- **Texas Rollergirls**
- **Nashville Roller Derby**
- **Clarksville Roller Derby**

Built on top of [CRG ScoreBoard](https://github.com/rollerderby/crg) by the CRG project contributors.

## License

[GNU General Public License v3.0](LICENSE.txt) — free to use, modify and distribute in accordance with the license. See the license file for full terms.

This project is a derivative work of the [CRG Scoreboard overlay](https://github.com/rollerderby/scoreboard), which is also distributed under the GPL v3.
