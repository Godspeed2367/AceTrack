AceTrack - Personal Texas Hold'em Tracker

Deploy the contents of this folder to the root of your GitHub Pages repository.
Files: index.html, manifest.json, sw.js, icon.svg, README.txt

This update:
- Keeps the existing manual card selector and dashboard statistics unchanged.
- Keeps the A-/A+ interface controls and 65%-125% zoom range.
- Adds two-finger pinch scaling that adjusts the app interface from 65% to 125%.
- Displays recorded cards as compact visual card faces in Recent Hands and Hand History.
- Preserves the existing localStorage key: personalPokerTracker.
- Updates the service worker cache version and uses network-first loading for page navigations.

Note: Records remain stored in each browser/device separately unless exported and imported.
