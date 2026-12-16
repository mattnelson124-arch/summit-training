# Summit Training
A mobile-first progressive web app for a 12-week Monday–Friday strength, cardio and skiing program. No npm install, API, database, or build step is required.

## Deploy for iPhone using GitHub Pages
1. Extract the ZIP. Create a new GitHub repository (e.g. `summit-training`). GitHub Pages on a free personal account generally requires a public repository; the code and workout template are public, but local logs are not uploaded. Do not commit exported workout backups.
2. Upload **the files inside this folder** to the repository root (index.html, style.css, app.js, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, README.md). Commit to `main`.
3. In repository Settings → Pages, under Build and deployment choose Deploy from a branch, `main`, `/(root)`, then Save.
4. Open the actual URL shown on the Pages settings screen in iPhone Safari. After it loads, tap Share → Add to Home Screen → enable Open as Web App if offered → Add. Open from the new Summit icon. Visit once while online to cache the app.
5. Set the first Monday in Settings if needed. Export backups regularly using Settings.

## Local development
Run `python3 -m http.server 8000` in this folder, then visit http://localhost:8000. This supports service-worker testing on localhost. Editing files requires no compilation. Increment the service-worker cache version when publishing major changes.

## Features / limits
- Per-set values, completion, previous-week copy and rest timer; no automatic weight changes.
- 12 dated weeks, weekly completion, walks and ski-weekend adjustment. Wednesday steady-cardio option.
- Wednesday mobility circuit: nine individually logged hip, ankle and thoracic exercises, with technique notes and rep/time targets. No automatic rest timer for mobility. Existing local storage keys and prior workout logs are unchanged.
- Progress graphs for weight, waist, 2-mile time and heaviest completed lifting set; optional resting heart rate log.
- Local browser storage, JSON import/export; no cloud sync or Apple Health integration. Browser data may be cleared or evicted. Timer does not guarantee notification when the phone is locked. Keep backups. The app uses pounds and miles.
- If pain occurs, stop the movement; barbell bench is not part of the schedule. Warm up before lifting, leave 1–3 reps in reserve. Reduce Monday leg volume after demanding ski weekends if needed.
