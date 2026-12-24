# JalCircle 💧
A water-saving challenge for schools, classes and neighbourhoods. Form a **circle**, log household water use, compete on **litres per person per day**, earn streaks and points, and generate a weekly report. Works offline, free, no sign-up.

Built for **Cosmo Hacks 2026** (theme: Tech for Student & Community Life), Middle/High School division — *(update to your division)*.

## Features
- **Just say it (voice and natural-language logging):** say or type "I took a 10 minute shower and washed clothes" and the app converts it to litres using transparent typical values (editable before adding). Works in English and Hinglish; Hindi speech is beta. Voice needs a browser with speech recognition (Chrome or Edge, with microphone permission); typing works everywhere
- **Water Autopilot (main feature):** a 14-day tank forecast that predicts your "Day Zero" (when the tank runs dry) from the live weather forecast, heat, roof rain, daily use and supply schedule, with a what-if slider and a calculated saving target
- Circles with members and household sizes
- Daily logging, leaderboard, streaks, points, weekly challenge (10% below benchmark)
- Daily chart vs benchmark, weekly report (copy or print/PDF)
- Live rain outlook via Open-Meteo (free, no key)
- Invite link / code to merge circles between devices (no server)
- Home tank tracker: days left, refill, usage auto-deducted when you log for today
- Rainwater harvest estimate, garden watering advice and soil moisture from live Open-Meteo data (saved copy used offline)
- Municipal supply schedule reminder and save-water actions
- Automation: location auto-detect, auto-refreshing weather and river data, auto-generated alerts (heat, heavy rain, low tank, supply due, streak reminder), tank that drains by daily use and refills at the saved supply time, one-tap "usual amount" logging
- Optional AI saving plan using the user's own free Gemini API key (stored only on their device; only a numbers summary is sent)
- Undo / redo (Ctrl+Z / Ctrl+Y), demo data, validation, responsive and accessible

## Screens
Autopilot (Day Zero forecast, alerts, live conditions) · Circle (gauge, standings, weekly report) · Log · Setup (tank, supply, circle, location, invite, data)

## Run
Open `index.html`, or host with GitHub Pages. No build step.

## Prior work disclosure
Before the event I built a personal single-user prototype called **JalSathi** (tank tracker with weather, undo and device sync). **JalCircle was written from scratch during Cosmo Hacks** as a new community product: circles, leaderboard, points/streaks, challenge, reports, invite/merge and a new interface. The tank, rainwater, garden, schedule and undo features were re-implemented from scratch inside JalCircle during the event and are integrated with circles and logging; no JalSathi file was copied in.

## AI use
Built with help from Claude (Anthropic) for planning and code generation. I reviewed, tested and understand the code and can explain it.

## Typical values used by Just say it
Shower 12 L/min, bucket bath 20 L, washing machine 60 L per load, toilet flush 6 L (half flush 3 L), dishes 15 L, brushing 3 L (0.5 L with a mug), hose 15 L/min, bucket 15 L. These are rounded mid-range figures from public water-use guides (for example CSE, Delhi Jal Board guidance and water-audit checklists); real use varies with fixtures.

## Limits (honest)
- Litres are self-reported; there is no sensor or municipal data.
- Circle sharing merges snapshots; there is no live cloud sync yet.
- The 135 L/person/day default is an editable planning benchmark.

## Credits
Weather & geocoding: Open-Meteo. License: MIT.
