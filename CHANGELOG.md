# Thin Mint Announcer's View — Changelog

Changes documented for versions 1.4.2 through 1.4.6, newest first.

## 1.4.6

- Fixed the sluggishness in long games. The board handles updates about 100 times faster than before, uses far less processor power, and no longer slows down as jams add up.
- Lineups, team names, scores, the score gap and Penalty Heat now size themselves to the screen: bigger on tablets and large monitors, and all five skaters stay visible on small laptops without zooming out.
- Period and Jam # are now the same size as the clocks beside them.
- Jam history, Period Summary and Game Totals grow with the screen.
- The clocks and Inside Track are bigger, and a long note shrinks to fit.
- Hover over an emoji to see what it means, or tap it on a tablet.
- Pop-ups grow with the screen too.
- In very short windows (under about 600 pixels tall), the bottom row shows the two most recent jams and hides the summary to make room. Press J for the full history.
- Long skater names shrink to fit beside the box timer, and long team names wrap to two lines.
- Long names no longer push the penalty count out of Penalty Heat.
- While connected, the badge is just a green dot, so it no longer covers the jam clock label. The words come back if the connection drops.

## 1.4.5

- MRDA is now IORDA (International Open Roller Derby Association).
- Scoreboards with a ruleset still named MRDA are recognized and shown as IORDA.
- After a star pass, the jammer and pivot go back to their own spots as soon as the jam ends, so the next lineup fills in correctly.
- Officials assigned to a team now show their T1 or T2 tag. ⇄ means they switch teams at halftime.
- The Inside Track six-penalty note shows just the skater's name, and appears once per skater instead of repeating.
- The board no longer stops updating when CRG has a skater marked in the box without a matching box trip.
- New Inside Track notes:
  - Matchups: how the two jammers on the line have done against each other.
  - Power jams: points scored and how many power jams it took.
  - Foul-outs.
  - Comebacks, once a team down 20 or more cuts it in half, then again at a quarter.
  - Out of timeouts and lost reviews, with a reminder under 5:00 in Period 2.
  - A halftime set: top jammers, lead percentage, biggest jam and penalties.
- Inside Track no longer shortens skater names with "Jam" or "Over" in them, and names with symbols show correctly in its history.
- The late-game notes start at exactly 5:00 and 3:00, only in Period 2, and stop at the final whistle.

## 1.4.4

- Lost Lead only shows when a jammer actually had lead and lost it, on the live board, in jam history, in exports and on retrieved jams.
- Jams that end without a call-off, injury or lost lead no longer show an outcome label, on screen or in exports.
- Full two-minute jams still get the ⏱️ stopwatch.
- Jams that stop early with no reason recorded get a ❌.
- A star pass without lead no longer shows Lost Lead.
- If lead is clicked by mistake and taken back, the jam no longer counts as a lead jam.
- Lead, lost lead, call-offs and injuries in saved jams stay in sync with CRG, even when recorded after the whistle.

## 1.4.3

- Each timeout is one row. Hitting Timeout and then the type updates that row instead of adding another.
- A timeout shows as "Timeout" until the NSO picks a type.
- Changing a timeout's type later updates the row, even after the timeout has ended.
- Undoing a timeout on the scoreboard removes its row. Un-ending one no longer duplicates it.
- Reloading the page during a timeout no longer duplicates it.
- The Retained badge follows CRG's own retained setting.
- The Jam History count no longer counts timeouts as jams.

## 1.4.2

### Connection
- A dropped connection keeps the last known board up, says so in Inside Track, and reconnects on its own.
- Click or tap the red badge to pick a different scoreboard.
- Pressing Enter twice no longer opens two connections.
- Wi-Fi that dies silently is now detected.
- Pasting a full CRG page address works.

### Jam history and scoring
- Points from missed jams no longer land on the last jam you saw.
- A jam that ended during a drop is left for Retrieve Missing Data instead of being credited to the wrong jammer.
- Inside Track says how many jams are missing after a drop or late join.
- Jam scores and jammer names stay in sync with CRG, including corrections made during timeouts.
- Undoing a jam start or end on the scoreboard no longer logs the jam twice.
- Raised the history limit from 60 to 300 rows. Retrieve reports only what it actually restored.
- Late joins in Period 2 show the right period penalties.
- Lead stays with the jammer who earned it on star pass jams, in backfill, jammer stats and Inside Track.
- If jam capture hits an error, the jam is still logged.

### Inside Track
- Fixed game highs, close-game notes, the hot-jammer note and the Period 2 1:00 warning.
- Notes now take turns. Before, two could trade places and block the rest.
- Left arrow goes back through what was on screen.
- Clearing for a new game also resets what has already been shown.

### Everything else
- New Game prompt only appears for an actual new game, and Keep Current History sticks.
- Games are recognized by CRG's game id, so renaming a team no longer looks like a new game.
- Light mode survives a reload.
- Autosave can't stall, and it saves when the tab closes.
- Errors show up in the WebSocket inspector (W).
- Skater names are escaped in penalty heat.
- Added Officials to the tablet dock.
- X opens Penalty Detail again.
