RunLedger updated dashboard
- Replace index.html and service-worker.js in the root of your GitHub Pages repository.
- Keep manifest.json and the icons/ folder unchanged.
- The dashboard keeps workout history in this browser using localStorage (runledger_workouts_v1).
- Last upload records the local time a successful file import completed.
- Year recap is calculated from saved activities for the selected year.
- Export a JSON backup regularly; localStorage is per browser/device.
