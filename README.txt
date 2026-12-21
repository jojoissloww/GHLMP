GHLMP V3.3 — task, goal and reflection refinement

Files included:
- index.html
- service-worker.js
- manifest.webmanifest
- icon.svg
- README.txt

V3.3 changes
- Rebuilt the Tasks and Goals pages with a shared, consistent card-and-control design.
- Added task deletion with a confirmation prompt.
- Added goal deletion with a confirmation prompt.
- Added task search, category filtering, and Active / Completed / All views.
- Added goal search, category filtering, and Active / Paused / Completed / All views.
- Added task priority and clearer task metadata.
- Added fixed-duration and varied-duration estimates (for example, 15 minutes or 10–20 minutes).
- Added validation so a time range cannot have a maximum below its minimum.
- Kept task creation and editing consistent when launched from category and calendar pages.
- Expanded goals with a success-criteria field, action plan, priority, status, deadline and editable milestones.
- Combined Weekly Review and Journal under one Reflection navigation page, with separate tabs. Existing review and journal entries are preserved.
- Added journal-entry deletion.
- Improved spacing, responsive layout, interactive states, details panels and visual consistency.
- Kept the existing localStorage key (`ghlmp`) and data structure migration so V3.2 data is retained.
- Updated the service-worker cache name to force the V3.3 app files to refresh.

UPDATE INSTRUCTIONS
1. Export a backup from GHLMP before replacing files.
2. Open your existing GitHub Pages repository.
3. Upload all five files from this ZIP to the repository ROOT, replacing files with matching names.
4. Commit the changes and wait for GitHub Pages to deploy.
5. Open the website in Safari and refresh it. Then close and reopen the Home Screen app if you use one.
6. If an older page remains cached, fully close Safari and reopen the site after deployment.

DATA & TESTING
- App data remains stored locally in this browser on this device; this update does not intentionally reset it.
- Keep regular JSON backups.
- JavaScript syntax validation passed. Test task creation/editing/deletion, goal milestones, calendar display, and Reflection on the iPhone after deploying. This is still a prototype, not an App Store-ready release.
