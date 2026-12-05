# RunLedger PWA

A personal running dashboard designed for GitHub Pages.

## Publish with GitHub Pages
1. Upload the contents of this folder to the **root** of a GitHub repository.
2. Ensure `index.html`, `manifest.json`, `service-worker.js`, and `icons/` are at the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Install on iPhone
1. Open the published HTTPS Pages URL in Safari.
2. Tap Share → Add to Home Screen.
3. Keep “Open as Web App” enabled if the option appears, then tap Add.

## Data and privacy
- Workout data is processed in the browser and stored in this browser's local storage.
- The app does not send workout data to GitHub or a server.
- Do not commit Apple Health exports or personal workout backups to this repository.
- Use the dashboard's Export cleaned data button to create a separate backup file.

## Import
- Supports Apple Health `export.xml` running workouts and common JSON workout arrays.
- Native Apple Health XML import currently extracts run date, distance and duration; heart rate is shown only when the export includes a readable average in workout statistics.
- JSON schemas differ between exporters. If a JSON file does not import, provide a small redacted sample to adapt the parser.
