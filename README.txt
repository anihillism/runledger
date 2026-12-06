RunLedger updated dashboard — workout tracking in training plans

Replace index.html and service-worker.js in the root of your GitHub Pages repository.
Keep manifest.json and the icons/ folder unchanged.

New in this version:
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
