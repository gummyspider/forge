FORGE — HYBRID TRAINING | iPhone install guide

This is a progressive web app (PWA), not an App Store app or IPA. No subscription, server database, or account is required.

INSTALL ON IPHONE
1. Unzip FORGE-iPhone-App.zip on a computer.
2. Host index.html, manifest.webmanifest, sw.js, icon-192.png and icon-512.png together on an HTTPS static web host. One option: create a new GitHub repository, upload these files at its root, then enable Pages under repository Settings > Pages > Deploy from a branch > main > /(root). Use the HTTPS Pages URL when it becomes available.
3. On your iPhone open the resulting HTTPS URL in Safari, tap Share, select Add to Home Screen, and enable Open as Web App if presented. Tap Add.
4. Launch FORGE from your Home Screen. In Settings, set the program start date, then open Train and select your workout.

The standalone HTML file can be opened in a regular desktop browser as a local preview. iPhone Files preview may not run the app reliably. HTTPS hosting is necessary for reliable Home Screen installation and service-worker offline caching.

USING THE APP
- Start workout, enter weight and reps, tap the check mark. A rest timer starts automatically if enabled.
- Track assisted pull-ups using a negative weight, and bodyweight using zero. Dumbbell weights are per dumbbell as noted.
- Select the workout separately from its actual date to reschedule.
- Guided interval timers are visual. Keep the app visible for cues; iOS may suspend it when locked.
- Finish workout to mark the session complete. Logs are automatically stored as you go.
- Progress shows heaviest logged loads, recent cardio, and manually entered Garmin VO2 max. No Garmin connection is included.
- Settings: week 1–3 starts at reduced set volume; weeks 4 and 8 deload; turn off ramp for full volume. Existing sessions retain their original set counts.
- Use Export backup periodically. Logs stay in the browser/app on this device, can be cleared by OS/browser storage policies, and do not sync between devices. Restore replaces local data.

TESTING
Mobile-sized browser UI tests passed for set logging, rest timer, tab navigation, progress, VO2 entry, history, interval stage navigation, and weight conversion using an in-memory storage test shim. Syntax checks passed. Actual iPhone installation, persistent browser storage and offline caching require verification on the hosted site. No live site is deployed by this package.
