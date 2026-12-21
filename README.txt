GHLMP V3.1 — category-based redesign and lifting XP

Files:
- index.html
- service-worker.js
- manifest.webmanifest
- icon.svg
- README.txt

Update:
1. In your GitHub Pages repository, upload all five files to the repository ROOT, replacing files with matching names.
2. Commit the changes.
3. Wait for GitHub Pages to deploy.
4. Open the website in Safari and refresh it, then reopen the home-screen app.
5. If the app still shows the previous version, close it fully, refresh the website in Safari, and reopen the home-screen app.

What changed:
- Main navigation is organized around Home, the five categories (Physical, Spiritual, Intelligence, Social, Work), and Calendar.
- Category pages contain their related tasks, goals, logs, and reviews. Physical includes lifting progression, stats, PRs, workout history, and weekly review.
- Calendar remains available, including tasks, events, goal deadlines, and scheduled workouts.
- Lifting XP is calculated from recorded training volume (sets × reps × weight), with kilograms converted to pounds for consistent scoring. Each workout is capped at 250 XP. No XP is awarded for testing unsafe maximums; use controlled, appropriate training loads.
- Lifting ranks now have 18 stages: Wood, Bronze, Silver, Gold, Platinum, and Diamond, each with I/II/III levels.
- Added smoother page transitions, category tiles, updated cards, and XP progress display.
- Existing local data continues using the same 'ghlmp' storage key. Existing completed lifting sessions receive calculated XP when V3.1 first loads.

Important:
- Export a backup before replacing files if you have data you want to keep.
- Data remains stored in the browser on this device. Keep backups.
- Cronometer is not connected; continue using it independently.
