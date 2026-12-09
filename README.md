# Project Upgrade — iPhone RPG Fitness Tracker

This is a first working prototype of a personal quest-based fitness tracker.

## What's included
- Daily quests with one-time-per-day XP rewards
- An 8-day expedition cycle for strength, cardio, meal preparation, and comfort-zone challenges
- Character level, attribute XP, achievements, and an adventure log
- Local browser storage (progress stays in the same browser on the same device)
- iPhone-friendly layout and PWA files for Add to Home Screen

## Important notes
- This version stores progress locally in Safari. It does not sync between devices and clearing Safari website data can erase progress.
- The 8-day cycle begins on the date you first open the app. A cycle rolls over automatically after eight days.
- This is a prototype: quest rules and XP values can be tuned before treating it as your long-term tracker.

## Put it on your iPhone
1. Upload the contents of this folder to a static HTTPS host (for example, a GitHub Pages repository).
2. Open the resulting HTTPS site in Safari on your iPhone.
3. Tap Share → Add to Home Screen.
4. Launch Project Upgrade from the Home Screen.

The site needs to be hosted over HTTPS for installable PWA behavior and offline caching. Do not open index.html as a local file and expect the full Home Screen app experience.
