GHLMP V3.2 — unified life-management and lifting routines

Files included:
- index.html
- service-worker.js
- manifest.webmanifest
- icon.svg
- README.txt

V3.2 changes
- Fixed task completion tracking and live completion percentages. Recurring daily, weekly and monthly tasks track completion by date, so completing today's instance does not mark every future instance complete.
- Added one Categories hub containing Physical, Spiritual, Intelligence, Social and Work. These categories are no longer separate top-level navigation tabs.
- Added dedicated Tasks and Goals navigation pages.
- Expanded goal management with descriptions, achievement instructions, priorities, statuses, deadlines, checkable milestones and progress tracking.
- Improved task creation and editing with recurrence, scheduling, descriptions, action guides and optional timers.
- Connected scheduled and recurring tasks to the calendar, alongside events, goal deadlines and workouts.
- Made Lifting a standalone main section.
- Added reusable workout routine builders using the exercise library. Each exercise in a routine can have multiple sets, and every set has its own reps and weight.
- Workout logging can start from a saved routine and retains per-set values in workout history. Supports lb and kg.
- Lifting XP is calculated from recorded training volume, with a per-session cap. Use controlled, appropriate training loads; no bonus is awarded for testing unsafe maximums.
- Updated the visual system with richer gradients, typography, card styling and the existing accent-color / light-dark appearance controls.
- Preserves the existing localStorage key (`ghlmp`) so existing data is migrated rather than intentionally reset.

UPDATE INSTRUCTIONS
1. Export a backup from GHLMP before replacing files.
2. Open your GitHub Pages repository.
3. Upload all five files from this ZIP to the repository ROOT, replacing files with matching names.
4. Commit the changes and wait for GitHub Pages to deploy.
5. Open the website in Safari and refresh it. Then close and reopen the Home Screen app if you use one.
6. If the old version remains, refresh the website in Safari again; V3.2 uses a new service-worker cache name to replace the older cached app files.

DATA
- Your app data remains stored locally in this browser on this device.
- Keep regular JSON backups. This version does not sync data across devices or connect directly to Liftoff / Cronometer.
