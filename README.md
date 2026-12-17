# ClassBud 2.0

ClassBud is an offline-first timetable and study companion for the M.5 Innovative Multimedia Technology program, Semester 1/2569 (2026).

## Start using ClassBud

1. [Open ClassBud 2.0](https://dpine8302.github.io/ClassBud/v2/). In **Schedule**, switch between Day, Week and Month; choose a class for its room, teacher and notes.
2. Add an assignment in **Tasks** or open **Buddy** and ask a timetable question in Thai or English. The timetable is for M.5 IM, Semester 1/2569; it is not a school-wide live calendar.
3. Before moving devices, changing browser profiles, or clearing site data, go to **Settings → Export ClassBud data**. In the destination browser, **Import ClassBud data** validates the JSON, backs up the destination state and then replaces it. It does not merge the two sets of tasks. Keep the downloaded backup somewhere private.

Browser saves are local to the browser profile and site address. The GitHub Pages and Netlify versions do not automatically share saves. If you choose **Restore official timetable** instead of importing, existing tasks and custom subjects stay in place. Keep ClassBud open if you rely on reminders.

## Features

- Exact Tuesday–Friday timetable with Day, Week, and Month views
- Current-class timeline, upcoming classes, rooms, teachers, and learning mode
- Tasks and per-subject notes saved locally
- Bilingual Thai/English offline Buddy assistant with weekly, daypart, room, teacher, and task queries
- Safe v1 migration with downloadable legacy backup
- System, light, and dark themes with eight persistent app accents
- Installable PWA with offline app shell
- Responsive desktop inspector, tablet split view, and phone navigation

## Development

```bash
npm install
npm run dev
```

Quality gates:

```bash
npm run check       # Netlify gate: lint, types, unit tests, build, artifact checks
npm run check:full  # Local release gate: deploy gate plus cross-browser E2E
```

Production output is written to `dist/`. Netlify configuration includes the SPA rewrite, cache policy, and security headers.

## GitHub Pages

The [ClassBud 2.0 Pages build](https://dpine8302.github.io/ClassBud/v2/) is served alongside the existing classic site. Build it with `npm run build:pages`, then publish the contents of `dist/` under `v2/` on the Pages publishing branch. The GitHub Pages build uses hash URLs so direct links and refreshes work on a static host. Netlify keeps its existing root URLs.

## Data and privacy

ClassBud has no account, backend, analytics, or AI service. Schedule, tasks, notes, theme, and reminder preference stay in browser storage. Export creates a validated ClassBud v2 JSON backup.

Class reminders work while ClassBud is open. Closed-app delivery is not promised.

## Version

`2.0.0` · schedule schema `m5-im-s1-2569`

Created by [Win (Wiqnnc_)](https://github.com/DPINE8302).
