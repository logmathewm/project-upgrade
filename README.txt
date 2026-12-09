PROJECT UPGRADE 2.0 — THE AWAKENING
==================================

Files:
- index.html: the complete app
- manifest.webmanifest: Home Screen app settings
- sw.js: offline cache
- icon.svg: app icon

DEPLOYMENT
1. Keep your existing GitHub Pages site unchanged until you are ready.
2. Extract this ZIP.
3. Upload the four files (index.html, manifest.webmanifest, sw.js, icon.svg) to the ROOT of your project-upgrade repository.
4. If GitHub asks, confirm replacement of the existing files.
5. Wait for GitHub Pages to publish, then open your existing site in Safari.
6. On iPhone, refresh the site. If the Home Screen version still shows the old app, close it fully and reopen; if needed remove the old Home Screen shortcut and add it again from Safari.

PROGRESS / DATA
This version stores progress in this browser on this device using localStorage under a new key:
projectUpgradeAwakening_v2
It does NOT import or overwrite data from the first version. The old version's data key is left untouched. Use History > Export backup periodically. Clearing Safari website data can erase progress.

STREAK RULE
A discipline streak increases on the first completed mission of a new calendar day. Multiple missions on the same day count once. If a day is missed, the current streak restarts at 1 on the next active day; best streak and XP remain. Recovery Protocol can count as a meaningful rest-day mission. This prototype uses the device's local calendar date.

NOTE
This is a first polished prototype. It is designed for one device/browser profile and does not yet sync across devices.
