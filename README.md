MY 2027 PLANNER — PHASE 1 STARTER

Files:
- index.html: app structure
- styles.css: responsive colourful interface
- app.js: interactive sections and local data
- manifest.webmanifest: installable web app metadata
- sw.js: basic offline cache

PHONE-ONLY FREE DEPLOYMENT USING GITHUB PAGES
1. Download and extract this ZIP on your Android phone.
2. Open Chrome and go to https://github.com/ and sign in or create a free account.
3. Create a new public repository named: my-2027-planner
4. Use the repository's Add file > Upload files option and upload the CONTENTS of this folder (not the ZIP itself). Commit the files to the main branch.
5. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
6. Wait for GitHub Pages to publish. Your address will look like:
   https://YOUR-USERNAME.github.io/my-2027-planner/
7. Open that address in Chrome on your phone. Chrome menu (three dots) > Add to Home screen or Install app.
8. Open the installed planner. Use Settings > Export regularly to save a backup.

IMPORTANT
- This is a Phase 1 starter, not the fully finished feature set from the design mockups.
- Data is saved in this browser/device using localStorage. Clearing browser site data can erase it; export backups.
- No account sync or cloud backup is included yet.
- A true Android home-screen widget requires a separate native Android implementation; installing this PWA alone does not create one.
- The current calendar is a basic month view; month navigation and richer event handling are planned for later.
- Sound effects are optional and require a user interaction; external fonts may need internet.
  
