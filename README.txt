GHLMP v3 — rebuilt from the uploaded GHLMP v2 ZIP

Files:
- index.html
- service-worker.js
- manifest.webmanifest
- icon.svg

Install/update:
1. Export a backup from your current GHLMP v2 Settings page before replacing files.
2. Upload all four files to the ROOT of your GitHub Pages repository, replacing the existing files.
3. Commit the changes and wait for GitHub Pages to deploy.
4. Open the site in Safari and refresh. If the installed app shows the old version, open the site in Safari first, refresh, then reopen the home-screen app.
5. Restore your JSON backup from Profile & Settings > Backup & restore.

Data:
- The app retains the same localStorage key ('ghlmp') and migrates existing task/goal entries into the v3 data shape where possible.
- Local browser data is not automatically transferred between devices or browsers. Keep a backup.
- Profile picture uploads are stored locally; use a reasonably small image.

Included:
- Redesigned colorful responsive interface, dashboard, task and goal pages, calendar, event scheduling, workout scheduling, lifting log, routines, exercise library, PR tracking, rank milestones, prayer catalog, Bible reading log, profile, theme settings, task history/timers, statistics, weekly reviews, journal, and JSON backup/restore.

Notes / current limitations:
- Liftoff is replaced by GHLMP's own manual lifting tracker.
- Cronometer is not connected; continue using it independently for nutrition.
- Browser-based GHLMP cannot directly read Apple Health data in this build.
- Calendar entries are stored locally. Browser push notifications and automatic background sync are not included.
- Lifting ranks reflect recorded session/PR milestones, not strength standards or comparison with other people.
