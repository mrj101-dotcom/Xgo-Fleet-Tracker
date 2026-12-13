# Xgo Fleet Tracker — Demo

An original Xgo demo GPS fleet-tracking dashboard, inspired by fleet-tracking dashboards — with no third-party branding, logos, text or assets copied.

## What it does
- Clean hero: "Track your fleet, simply"
- Live-style map: original SVG map with 6 demo vehicle pins moving on a simulated route (pausable)
- Fleet list: 6 demo vehicles with driver, status (Active / Idle / Offline), speed, location and fuel
- Vehicle detail panel: click any vehicle for driver, status, speed, location, fuel, km today and last trip
- Trip history table (demo trips)
- Alerts: speeding, idle and maintenance-due (demo only)
- Stats cards: vehicles active, km today, fuel used, alerts

## Sample data
- Delivery Van 1 (XGO-001), driver Sam, Active, 62 km/h, Coolum Rd, Demo Town, fuel 68%, 142 km today
- Ute 2 — Works (XGO-002), driver Alex, Active, 48 km/h, Sunshine Mwy, fuel 54%
- Truck 3 — Heavy (XGO-003), driver Riley, Idle, depot yard, fuel 81%
- Van 4 — Courier (XGO-004), driver Jordan, Active, 55 km/h, Beach Rd, fuel 42%
- Ute 5 — Service (XGO-005), driver Casey, Offline, last seen depot yard
- Truck 6 — Long haul (XGO-006), driver Taylor, Idle, fuel 90%

## Honest limits
Demo data only. No real GPS, no real vehicle tracking, no real location of any person or vehicle, no live data. Nothing is sent anywhere; everything runs in the browser. Privacy: local-only — no account, no server, no tracking. Privacy: local-only — no account, no server, no tracking.

## Files
- `index.html` — single-file app, v1.2

## Changelog
- v1.2 (13 Dec 2026): 2027-spec polish — glassy rounded cards with soft shadows, tighter header with version and SVG icon, tabular numbers, 44px touch targets and focus-visible outlines, responsive layout, reduced-motion support, and a capped (8) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging vehicle views and pause/resume. Demo warnings and honest limits unchanged; no price change; nothing published.
- v1.1 (13 Dec 2026): removed the third-party brand name from the footer disclaimer — the app now names no outside brand anywhere.

## Testing
jsdom tests: 20/20 pass, 0 JS errors (13 Dec 2026 re-test after v1.1 footer fix). `node --check` on the script block: PASS. Re-tested after v1.2 (13 Dec 2026): 21/21 pass, 0 errors — including demo-log start/cap/clear, pause/resume logging, vehicle-detail logging and tick movement.

Suggested price if listed on Gumroad: US$19. Suggested GitHub repo (private, after approval): `Xgo-Fleet-Tracker`.
