# MANDATE — Government Simulator v3

A flat-file browser political simulation. Upload every file in this ZIP to the root of a GitHub Pages repository. No folders are required.

## New v3 game flow

1. Create your leader and original political party.
2. Fight a mandatory two-week general election campaign.
3. Run election night across a 640-seat Parliament.
4. Name your own Cabinet.
5. Begin the premiership with legislation, the economy, Cabinet Meetings, weekly PMQs, crises, media, polling, snap elections and resignation timetables.

## Files

- `index.html` — app shell
- `styles.css` — blue responsive game UI
- `app.js` — complete simulation
- `config.js` — Supabase public connection settings
- `schema.sql` — Supabase tables, RLS and triggers
- `seed.sql` — optional seed reference data

## Supabase

The included `config.js` contains a Supabase **publishable** browser key. Keep Row Level Security enabled. Do not put a service-role key or other secret key in these client-side files.

Run `schema.sql` in the Supabase SQL editor. For frictionless cloud saves, enable Anonymous Sign-Ins in Supabase Authentication. If cloud auth is unavailable, the game still auto-saves locally in the browser.

## Cabinet & PMQs

Cabinet Meetings can be held once per government week and are recorded in a meeting history. PMQs can also be completed once per week, with response style affecting approval and authority. Both reset when a new government week begins.

## Constitutional flows

Snap election: Seek Cabinet → Meet the King/Queen → Announce election → Polling day.

Resignation: Announce resignation → Make timetable → Announce timetable → Reach final date → Meet the King/Queen and resign.
