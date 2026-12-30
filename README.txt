New in this version (v46): spacing
- Consistent 14px gaps between cards inside each Dashboard group, and more room under the period selector.

New in this version (v45): dashboard structure
- The Dashboard is grouped into Today, Goal, Trends, Review and Data. Tap a group heading to open or close it. Trends, Today and Goal start open; Review and Data start closed. Your choice is remembered.
- Import from clipboard stays at the top of the Dashboard, outside the groups.
- The period selector stays visible at the top as you scroll.
- Predicted 10K card has 5K, 10K and half marathon buttons.
- Heart rate vs pace uses the same chart drawing as the other trend cards.
- Slightly larger small text.

New in this version (v44): look and motion
- Each Dashboard card has its own accent colour (plan and week green, load orange, heart rate pink, stride teal, prediction blue, mix purple).
- Progress rings: This week shows plan completion (or distance against your usual), and Training load shows your 7-day ratio.
- Motion: cards rise in as you scroll, the weekly distance counts up, rings fill, and swiping between tabs slides the page. All of it turns off when Reduce Motion is on.

New in this version (v43): fitness trends
- Pace at a set heart rate: fitted from your easy and long runs, showing your pace at 140, 150 and 160 bpm. Needs 6 runs and a spread of at least 10 bpm.
- Stride length: metres per step over time, from distance, time and cadence.
- Predicted 10K over time: a weekly series of the Pace tab's prediction.
- Training load: minutes weighted by heart-rate reserve, with a weekly chart and a 7-day versus 28-day ratio. Set your resting and maximum heart rate under ⋯ → Heart-rate zones. The values are included in backups.

New in this version (v42): heart rate vs pace chart
- New Heart rate vs pace card on the Dashboard. Each dot is a run's efficiency (speed in metres per minute divided by average heart rate). A blue line averages the last four runs. Switch between Easy & long and All runs. The headline shows the change from the start to the end of the selected period. Higher means faster for the same heartbeats.

New in this version (v41): distance counts in the year recap
- Year recap has a Distances covered card: runs counted in the largest distance they reach (5K from 5 km, 10K from 10 km, Half marathon from 21.1 km, Marathon from 42.2 km). Only distances you have run are shown.

RunLedger updated dashboard — workout tracking in training plans

Replace index.html and service-worker.js in the root of your GitHub Pages repository.
Keep manifest.json and the icons/ folder unchanged.

New in this version (v40): quieter status messages and clearer buttons
- Status messages are neutral cards. Success messages hide after 5 seconds; warnings stay until replaced.
- Secondary text is a little lighter in dark mode.
- Edit target is a tinted text action, so blue stays for the main action.

v39 changes:
- Training signals: the four tiles are now a grouped list (label left, value right, hairline separators), with no tinted boxes.
- Shorter subtitle and insight text.

v38 changes:
- Restoring a backup now fills in run types that are missing in the app. Runs already tagged in the app keep their tag. Auto-tag markers are kept too.
- Restore message still reports duplicates matched; those runs are updated with any missing tags, shoes or splits.

v37 changes:
- Opening the Year recap hides the compact title bar and any status message, and scrolls to the top, so the recap header is no longer stuck under the bar.
- Pulling down while the recap is open no longer triggers a refresh.

v36 changes:
- Play your year (top of the Year recap): a full-screen, Wrapped-style story with about 10 slides for the selected year. Tap the right or left side, or swipe, to move; the bars at the top show progress.
- Slides cover: runs and start date, total distance (marathons and share of the Earth), time on your feet, biggest month, most common day and time of day, longest run, fastest pace over 5 km, longest run of consecutive weeks, running style (easy and long share), favourite shoe pair, and a closing slide with days to your goal.
- Share my year on the last slide (uses the share sheet where available).

v35 changes:
- This week card (replaces Training focus): distance so far, planned distance and sessions from the active plan, and the last 7 days against your 4-week average with a load flag.
- Training phase text comes from your active plan (plan name, week X of Y, this week's session).
- Goal readiness: predicted time against your goal range, and longest run against the goal distance. The duplicate longest-run row is gone.
- Easy-run HR: average heart rate across your last 8 easy and long runs (the all-run average is replaced).
- Aerobic efficiency card: pace and heart rate on your last 4 easy or long runs, compared with the 4 before.
- Intensity mix card: share of distance by run type for the selected period, with the easy-and-long share at the top.
- Training signals now show untagged runs and runs missing heart rate or cadence.

v34 changes:
- Fix: restoring a backup now keeps heart rate, cadence and elevation. Backups store these under short names (hr, cad, elev) that the importer did not recognise.
- Your existing backup file already contains these values, so restoring it again will bring them back.

v33 changes:
- Light mode: the active tab in the bottom bar is blue again.
- The area behind the status bar follows the theme colour, so no dark strip shows at the top in light mode.

v32 changes:
- Title row: the ⋯ button sits on the large-title line. The compact bar only appears once you scroll, so no empty strip at the top.
- Selected options (period, Appearance) are now highlighted in blue in both themes.
- Swipe left or right on a page to move between Dashboard, Plans, Pace and Shoes. Swipes on tables, charts, sheets, rows and the period control are ignored.

v31 changes:
- Fix: a leftover diagnostic line (triple-tap on the old title) crashed the script on startup, which stopped the ⋯ button wiring and the rest of startup. It now does nothing if the title is missing.

v30 changes:
- Fix: the personal-bests target storage was declared after the code that first draws the bests card, which stopped startup partway ("Cannot access 'TGT_KEY' before initialization"). Storage keys are now declared at the top, so startup completes and restores are complete.

v29 changes:
- Fix: the theme setting read browser storage without protection, which stopped the app starting in some previews. All storage reads at startup are now guarded, and a startup error shows as a message instead of an empty app.

v28 changes:
- Compact title bar: each tab has a large title that shrinks into the bar on scroll. Year recap, Export backup and last-upload info moved into the ⋯ menu.
- View period is a segmented control (28D / 90D / 12M / All).
- Run rows are list rows (date and distance left, pace and heart rate right). Swipe a run or plan session left for Edit and Delete (tap Delete twice to confirm).
- Light mode: System / Light / Dark in the ⋯ menu. Light colours are a first pass, so tell me any spots that look wrong.

v27 changes:
- iOS-style colours: system blue for buttons, links, active tab and charts; green kept for ticks, progress and 'ahead' status; grey section labels.
- Tab bar icons.
- Pop-up sheets: Cancel / title / Save top bar, grabber, red Delete button.

v26 changes:
- Everything refreshes after an import (Next session card, auto-match, Plans, shoes, predictions).
- Pull down from the top of any page to refresh and check for a new version.
- The app checks for updates each time you open it or come back to it; the page is fetched from the network first so a new version shows after one reopen, and the app reloads itself once a new version is ready (waiting until you close any open sheet).

v25 changes:
- Personal bests table no longer spills past its card. Each row shows 'Set target' (or 'Plan: 55:00 - tap to set' when your plan has a race session) so the target feature is easy to find.

v24 changes:
- Targets on the Personal bests card: tap a distance to set a target time (or use the time implied by a Race / time-trial session in your plan). Shows needed pace with km/h and mph, predicted vs target (on the line = within 1.5%), actual best gap, and an 8-week trend. Targets are included in backups.

v23 changes:
- Personal bests card now shows Actual best (fastest run within 3% of the distance, or the fastest whole-km stretch inside a longer run when the export has split data) next to Predicted now (Riegel from your best 3 runs in the last 8 weeks).
- Per-km splits are now kept from the Vitalina export when present. Re-import a file to add them to runs already saved.

v22 changes:
- Shoes: 'default pair' replaced by a Make active / Active toggle beside each pair (tap Active again to switch off). New imports and manual runs go to the active pair.
- Restoring a backup no longer assigns unassigned runs to the active pair.
- Shoe edit sheet: 'Unassign all' to clear a pair's runs, then reassign by date range.

v21 changes:
- Back to translucent status bar (no re-add needed). Restored the tab-bar offset that worked on the long pages, and every page is now slightly taller than the screen so short pages (Shoes) behave the same way.

v20 changes (superseded):
- Removed the dvh/lvh tab-bar offset (it pushed the bar off the drawable area).
- Status bar style changed to opaque black. iOS reads this when the app is added to the Home Screen, so re-add the app (after backing up) for it to take effect. This should make the web view fill the screen so the tab bar sits at the bottom.

v19 changes:
- Tab bar and pop-up sheets now sit flush with the bottom of the screen: iOS reports a layout height 62px shorter than the real screen in the home-screen app, so they are shifted down by the difference (100dvh - 100lvh).

v18 changes:
- Reverted to normal page scrolling with a fixed tab bar (header scrolls away). Adds a correction if iOS reports a smaller layout viewport than the visible area, and a hidden layout-info panel (triple-tap the RunLedger title) for debugging.

v17 changes:
- App layout rebuilt as a fixed screen: the page scrolls inside a container and the tab bar is a fixed part of the layout, so it stays at the bottom on every tab. The header now scrolls away with the content.

v16 changes:
- Switching tabs scrolls to the top and pages are at least screen height, so the bottom tab bar stays put on short tabs like Shoes.

v15 changes:
- Race predictor (Pace tab): Riegel estimate from the last N runs, or last N of a type; exclude runs; shows time range, pace, km/h and mph.
- Run types: tag a run (tap it on the Dashboard) or let it inherit the type of the plan session it matches (same day, at least 80% of planned distance). Race sessions use the Race type.
- Shoes: assign unassigned runs to a pair by date range (new or existing pair), pick shoes when logging a run manually, and see shoes/type under each run's distance.

v14 changes:
- Edit or delete any run (tap a row on the Dashboard). Deleted/edited runs are not re-added by later imports.
- Edit sessions in a plan, delete them from the edit sheet, shift unfinished sessions by N days; overdue sessions show in amber.
- Shoes tab: multiple pairs, mileage per pair, default pair for new runs, retirement warning at 90% and 100% of the limit. Included in backups.

v13 changes:
- Header is now solid black (no blur/transparency) and the extra top strip is removed, to fix blurring at the top in home-screen mode.

v12 changes:
- Performance overview and View period filter now show on the Dashboard tab only.
- Solid status-bar area at the top in home-screen mode (removes the blur/see-through effect).

v11 changes:
- Import from clipboard button (with a paste-box fallback) for Shortcut handoff.

v10 changes:
- Pace tab: convert between min/km, min/mile, km/h and mph (type in any box), see the nearest 0.1 treadmill settings, and tap a quick-reference row to load it.
- Plans and the next-session card now show mph as well as km/h.

v9 changes:
- Storage status line (protected / not protected) and a last-backup reminder (turns amber after 14 days). "Back up now" saves a full backup through the share sheet.

v7 changes:
- Demo data option removed.
- Apple-style look: system font, grouped cards, bottom tab bar, safe-area support for iPhone.
- "Add a workout" is collapsed by default in Training plans.
- Dashboard card shows your next session (with treadmill speed) and suggests "Mark done" for sessions that match an imported run (same day, at least 80% of planned distance).
- Log a run manually (date, minutes, distance or treadmill km/h).
- Add to Calendar: exports a plan as an .ics file.
- Export backup now includes plans (with completed ticks) and goal; import the backup file with the normal import control to restore.
- Backups and exports use the iOS share sheet when available (save to Files/iCloud).
- Fixed week labels shifting a day in some time zones; storage failures no longer break saving.

Previous version:
- Tick a workout as completed in the Training Plans tab; untick it if you tick one by mistake.
- Completion is stored on this device with the plan (runledger_plans_v1). Exported plans include it.
- Each plan shows a progress count, e.g. "8 of 12 sessions completed", with a progress bar.
- Where a session's pace target contains min/km values, the matching treadmill speed in km/h is shown
  (converted as 3600 / seconds per km, so 6:00/km = 10.0 km/h; a range such as 6:30-6:50 shows 8.8-9.2 km/h).
  Non-numeric targets such as "Comfortable" show no speed.

Earlier features:
- Select a 5K, 10K, half-marathon, marathon or custom-distance target.
- Set a target date, optional goal name and optional goal time.
- Goal settings are stored locally on this device.
- Training Plans tab: create plans, add sessions by week, upload plan JSON, export a plan, or download a JSON template.
- Plans are stored locally on this device.
- Existing running history remains in runledger_workouts_v1.
- Last upload records the local time a successful activity import completed.
- Export a JSON backup regularly; localStorage is per browser/device.

Plan upload format:
{
  "name": "My training plan",
  "startDate": "2027-01-10",
  "workouts": [
    {
      "week": 1,
      "date": "2027-01-11",
      "title": "Easy run",
      "type": "Easy",
      "distanceKm": 5,
      "pace": "Comfortable",
      "notes": "Keep it relaxed."
    }
  ]
}
