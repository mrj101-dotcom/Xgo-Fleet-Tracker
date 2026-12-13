# Xgo Fleet Tracker — Demo

An original Xgo demo GPS fleet-tracking dashboard, inspired by fleet-tracking dashboards — with no third-party branding, logos, text or assets copied.

## What it does
- Clean hero: "Track your fleet, simply"
- Live-style map: **live Google Maps embed** (free `maps.google.com/maps?q=Coolum Beach, Queensland&output=embed`, no API key) centred on Coolum Beach, Sunshine Coast, as the map background, with 6 demo vehicle pins, depot marker and simulated route overlaid on top (transparent SVG overlay); if Google Maps does not load (offline), it falls back automatically after 6 s to a detailed original drawn street map, and a "Use drawn map / Use Google Maps" button switches manually
- Fleet list: 6 demo vehicles with driver, status (Active / Idle / Offline), speed, location, fuel bar and low-fuel flag — searchable, filterable by status, sortable by name/speed/fuel/km
- Vehicle detail panel: click any vehicle (list or map pin) for driver, status, speed, location, fuel, km today, odometer, fuel efficiency, next service and last trip
- Trip history table (demo trips): filter by vehicle, sort by distance/duration, live totals, export as CSV (demo)
- Alerts: speeding, idle and maintenance-due (demo only) — acknowledge/undo, filter Open/All/Acknowledged, clear acknowledged; open-alert count updates live
- Stats cards: vehicles active, km today, fuel used, open alerts, average speed (active), fleet utilisation
- Charts (demo): kilometres today by vehicle, and an invented demo-week daily total
- Simulation controls: pause/resume, step once, reset to demo start, 1×/2×/4× speed, demo clock and tick count
- Display: dark mode and km/miles toggle, saved only in this browser; Reset demo data restores everything

## Sample data
- Delivery Van 1 (XGO-001), driver Sam, Active, 62 km/h, Coolum Rd, Demo Town, fuel 68%, 142 km today
- Ute 2 — Works (XGO-002), driver Alex, Active, 48 km/h, Sunshine Mwy, fuel 54%
- Truck 3 — Heavy (XGO-003), driver Riley, Idle, depot yard, fuel 81%
- Van 4 — Courier (XGO-004), driver Jordan, Active, 55 km/h, Beach Rd, fuel 42% (low-fuel flag)
- Ute 5 — Service (XGO-005), driver Casey, Offline, last seen depot yard
- Truck 6 — Long haul (XGO-006), driver Taylor, Idle, fuel 90%

## Honest limits
Demo data only. No real GPS, no real vehicle tracking, no real location of any person or vehicle, no live data. The demo pins are invented positions overlaid on the map — they are not real locations. The Google Maps background is the one exception to "everything runs in the browser": when online, the map tiles load from Google (no API key, no location is sent to Google by this app); offline, the drawn fallback map is used instead and nothing external loads. Theme, units and acknowledged-alert choices are saved only in this browser (localStorage) and can be cleared with Reset demo data. Privacy: local-only — no account, no server, no tracking.

## Files
- `index.html` — single-file app, v100.0

## Changelog

### v100.0 — Google Maps live demo map (13 Dec 2026)
- Map background is now the real Google Maps embed (Coolum Beach, Sunshine Coast, zoom 13, free embed, no API key), with the 6 demo pins, Depot and simulated route overlaid in a transparent SVG on top — pins stay clickable and keep moving on the simulation.
- Fallback: if Google Maps does not load within 6 s (offline), the app switches automatically to the detailed original drawn street map (parks, water, main/side streets, buildings, street labels); a "Use drawn map / Use Google Maps" button switches manually at any time.
- Demo labelling kept: invented positions only, not real locations, no real GPS.

### v100.0 (13 Dec 2026) — milestone release, v1.3 → v100.0
Grouped by milestone; every group below is implemented in this build, not just a version-number change.

- **Milestones v2–v10 — Fleet operations:** search by name/driver/ID/place (Esc clears, with a no-match empty state); status filter chips All/Active/Idle/Offline with live counts; sort by name, speed ↓, fuel ↑ or km today ↓; fuel bars on every row with a LOW FUEL flag under 50%; map pins are clickable/keyboard-selectable and select the vehicle; depot marker and colour legend added to the map.
- **Milestones v11–v25 — Detail & trips:** detail panel gains odometer, fuel efficiency (km/L), next service in km and low-fuel warning; trip history gains a per-vehicle filter, distance/duration sorting (column buttons and select), live totals (159 km / 224 min for all demo trips) and a demo CSV export; kilometres-today bar chart by vehicle added.
- **Milestones v26–v40 — Alerts & safety:** alerts can be acknowledged/undone per alert, filtered Open/All/Acknowledged, and acknowledged alerts cleared in bulk; the open-alert stat counts only unacknowledged alerts (4 → 3 on acknowledge); acknowledged alerts are saved in this browser only and restored on reload.
- **Milestones v41–v55 — Simulation controls:** 1×/2×/4× speed (interval 4 s / 2 s / 1 s), Step once, Reset simulation (restores positions, km, speeds, tick 0 and demo time 9:00am), and a live status line (running/paused · speed · tick · demo time).
- **Milestones v56–v70 — Stats & insights:** two new stat cards — average speed of active vehicles (55 km/h at start) and fleet utilisation (50% at start); demo-week daily-kilometres chart (Mon–Sun, invented totals); trip totals and chart values update as the simulation ticks.
- **Milestones v71–v85 — Accessibility & display:** dark-mode toggle and km/miles toggle (converts km, km/h, totals and charts), both saved only in this browser; route and street-label toggles on the map; aria-live on stats and demo log, aria-pressed on chips/toggles, labelled pins and rows, and Escape to clear search.
- **Milestones v86–v100 — Polish, reliability & mobile:** 375px layout verified in CSS — stats go 2-column, detail list stacks to one column, trip table scrolls horizontally inside its wrapper instead of overflowing the page, map labels hide on small screens, buttons wrap; print stylesheet hides controls; Reset demo data clears saved theme/units/alerts and restores the demo; all storage reads/writes are guarded so blocked storage cannot crash the page.
- Earlier history: v1.3 Peak Performance (cached DOM refs, pins built once and moved in place, delegated listeners, timer stops when tab hidden, content-visibility, 44px rows); v1.2 2027-spec polish (glassy cards, tabular numbers, focus-visible, reduced-motion, capped demo log); v1.1 removed third-party brand name from the footer.

## Testing
jsdom tests: **37/37 pass, 0 JS errors** (13 Dec 2026, v100.0) — the original 26/26 plus 11 new Google Maps checks (embed present with no API key, centred Coolum Beach zoom 13, overlay pins/depot/route on top, drawn fallback present, Google→drawn→Google toggle, pins clickable and ticking after switching, demo labelling kept, version still v100.0). `node --check` on the script block: PASS. Phone/desktop alignment checked in CSS at 375px (2-column stats, stacked detail, scrolling table, hidden map labels) — no live-browser phone tap-through was done in this run; no file was published.

Suggested price if listed on Gumroad: US$19. Suggested GitHub repo (private, after approval): `Xgo-Fleet-Tracker`. Not published to GitHub, Drive or Gumroad in this upgrade.
