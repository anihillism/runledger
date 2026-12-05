RunLedger updated dashboard — goal settings and training plans

Replace index.html and service-worker.js in the root of your GitHub Pages repository.
Keep manifest.json and the icons/ folder unchanged.

New features:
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
