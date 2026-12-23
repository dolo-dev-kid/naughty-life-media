# Naughty Life Media

Legendary Legacy app for Big Nati G. Shop/merch + booking/custom requests + Google Play tester signup (12 testers / 14 days) merged, PIN admin panel at /admin.

Deploy: Render Web Service, build `npm install`, start `node server.js`, env `MONGODB_URI`, `MONGODB_DB=naughty_life_media`, generated `ADMIN_PIN` (Render only, never repo/chat). Health: /health

Sister app: Raw Element 3D https://raw-element-3d-q027.onrender.com


## Tracked tester links (12 unique, Tap In pattern)

Pattern: `https://naughty-life-media.onrender.com/tester.html?ref=CODE` — visits POST `/api/tester-visit`, signups carry `ref`, admin `/admin` shows per-ref visits/signups (Mongo `visits` + `testers`).

1. `NLM-01` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-01
2. `NLM-02` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-02
3. `NLM-03` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-03
4. `NLM-04` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-04
5. `NLM-05` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-05
6. `NLM-06` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-06
7. `NLM-07` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-07
8. `NLM-08` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-08
9. `NLM-09` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-09
10. `NLM-10` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-10
11. `NLM-11` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-11
12. `NLM-12` — https://naughty-life-media.onrender.com/tester.html?ref=NLM-12


## In-app features (not a website wrapper)
- ❤️ Favorites saved on device (localStorage), visible on home screen
- 🔔 New Drop Inbox (`GET /api/drops`, read/unread saved on device)
- 🔎 In-app search + category filter (Merch / Shows / Bookings) + favorites-only
- 📴 Offline cache via service worker (`/sw.js`) + web app manifest; favorites/drops work offline
- 📅 Booking/order/tester forms save to MongoDB (`bookings`/`orders`/`testers` collections) via `/api/bookings` etc.

## Store listing copy
Title: **Naughty Life Media** (clean title — no store/trademark wording in title, subtitle, or keywords)

Description: Naughty Life Media by Legendary Legacy — media, shows, bookings and merch for adults 18+. Save favorites on your device, search and filter the catalog, get new drops in the in-app inbox, book media/shows in-app, and keep using your favorites offline.

This app was not created or endorsed by Amazon.
