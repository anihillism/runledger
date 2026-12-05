RunLedger redesign replacement files

Upload index.html and service-worker.js to the ROOT of your existing GitHub Pages repository,
replacing the existing files. Keep manifest.json and the icons/ folder unchanged.

Important:
- The redesigned dashboard retains localStorage key runledger_workouts_v1.
- It merges imports and deduplicates matching workouts; it does not clear saved activity history.
- Export a backup from the current dashboard before replacing files as a precaution.
- After uploading, allow GitHub Pages to publish, then open the site in Safari and refresh.
  The service worker cache is bumped to v3 to trigger the new app shell.
- If the iPhone still shows the old version, close the installed web app, open the site in Safari,
  reload it, then reopen the home-screen app.
- Browser storage remains local to each device/browser. Keep exported backups.
