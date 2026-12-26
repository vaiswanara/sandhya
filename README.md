# Sandhya Kaala 🪔

**Pratah, Madhyahnikam and Sayam Sandhyavandana times — with a live countdown, place search, and alerts.**

- **Live app:** https://kaala.pages.dev
- **Repository:** https://github.com/vaiswanara/sandhya
- **Current build:** 2026.12.26-24
- **Languages:** English (default) · ಕನ್ನಡ · తెలుగు

Sandhya Kaala (ಸಂಧ್ಯಾ ಕಾಲ / సంధ్యా కాలం) is a free, simple Progressive Web App (PWA) that shows the three daily Sandhya windows for any place in the world, counts down to the next phase, and can alert you **10 minutes before** each Sandhya begins — by app push notification and/or by calendar subscription (Apple Calendar / Google Calendar).

It was made for students and practitioners of Sandhyavandana, in the spirit of free sharing of knowledge. There is no login, no account, no advertisement, and no personal data collection.

---

## Contents

- [What it does](#what-it-does)
- [How the times are calculated](#how-the-times-are-calculated)
- [How to use](#how-to-use)
- [Install as an app (PWA)](#install-as-an-app-pwa)
- [Alerts](#alerts)
  - [App push notifications](#1-app-push-notifications)
  - [Calendar subscription (Apple / Google)](#2-calendar-subscription-apple--google)
- [Place search and time zones](#place-search-and-time-zones)
- [Offline use](#offline-use)
- [Architecture](#architecture)
- [Privacy](#privacy)
- [Development and deployment](#development-and-deployment)
- [Database schema](#database-schema)
- [Project files](#project-files)
- [Credits and data sources](#credits-and-data-sources)
- [Build history](#build-history)
- [Future ideas](#future-ideas)
- [A note on tradition](#a-note-on-tradition)

---

## What it does

For the selected place, Sandhya Kaala shows:

- **Pratah Sandhya** (morning), **Madhyahnikam** (midday) and **Sayam Sandhya** (evening) windows for today and tomorrow.
- A **live countdown** to the next phase:
  1. time remaining until the Sandhya **begins**,
  2. then time remaining until **sunrise / solar noon / sunset**,
  3. then time remaining until the Sandhya window **ends**,
  4. then it automatically moves to the next Sandhya (Pratah → Madhyahnikam → Sayam → next day's Pratah).
- For the current/next Sandhya: **Alert Time \***, **Sandhya Starts**, **Sunrise / Solar noon / Sunset**, and **Sandhya Ends**.
  - \* Alert time is **10 minutes before** the Sandhya begins.
- Date in `DD-MMM-YYYY` format with the current time beside it, and the place's time zone (for example `Asia/Kolkata (IST)`) in the top-right corner of the Sandhya card.
- A clean, uncluttered page: logo and title in one row, a globe icon linking to [vaiswanara.com](https://vaiswanara.com) and a bell icon for alerts at the top right, and Location / Language buttons below. Tapping the logo does a hard refresh (alerts, place and language are kept).
- A **Sankalpa** button opening the day's Sankalpam for Sandhyavandana, as in e-Jataka: samvatsara, ayana, ritu, masa, paksha, tithi, vara, nakshatra, yoga and karana for the selected place, in the app language, with the variable names highlighted and a **Copy** button. Tithi, nakshatra, yoga and karana are those prevailing at the present moment (yoga is the standard value from the sidereal Sun+Moon sum divided by 13°20′); the calculation uses the Lahiri ayanamsa.

### Languages

The full interface is available in three languages, chosen from the Language button and remembered on the device:

- **English** (default for a first-time visitor)
- **ಕನ್ನಡ** (Kannada, in Kannada script)
- **తెలుగు** (Telugu, in Telugu script)

Digits 0–9 are used in all languages.

---

## How the times are calculated

All calculations happen **inside the app** — no external website is contacted to compute the times.

1. **Sunrise and sunset** are computed from the selected place's latitude, longitude and date using a low-precision solar algorithm (Meeus), finding the moment the Sun's altitude crosses the standard depression of **−0.833°** (accounting for atmospheric refraction and the Sun's upper limb). Times are rounded to the nearest minute, matching the display in [e-Jataka](https://ejataka.pages.dev).
2. **Solar noon** is the midpoint between sunrise and sunset.
3. The Sandhya windows follow the **Traditional Ghati Method** used in e-Jataka (1 ghati = 24 minutes):

   | Sandhya | Window |
   |---|---|
   | **Pratah** | Sunrise − 2 ghatis (48 min) → Sunrise + 1 ghati (24 min) |
   | **Madhyahnikam** | Solar noon − 1.5 ghatis (36 min) → Solar noon + 1.5 ghatis (36 min) |
   | **Sayam** | Sunset − 1 ghati (24 min) → Sunset + 2 ghatis (48 min) |

4. **Alert time** = Sandhya start − **10 minutes**, for all three Sandhyas.

Example — Bengaluru, 20 December 2026:

| Sandhya | Alert | Starts | Sunrise / Solar noon / Sunset | Ends |
|---|---|---|---|---|
| Pratah | 5:38 AM | 5:48 AM | Sunrise 6:36 AM | 7:00 AM |
| Madhyahnikam | 11:31 AM | 11:41 AM | Solar noon 12:17 PM | 12:53 PM |
| Sayam | 5:24 PM | 5:34 PM | Sunset 5:58 PM | 6:46 PM |

The same method is used in the notification Worker, so the app display and the alerts always agree.

> Note: the Madhyahnikam window above is the selected traditional convention (solar noon ± 1.5 ghatis); it is not presented as a direct numerical prescription from the Ashvalayana Grihya Sutra. Please follow your own tradition and guru's guidance for practice.

---

## How to use

1. Open https://kaala.pages.dev
2. **Location** — tap the place button (default: Bengaluru) and pick your place:
   - type at least **5 letters** to see suggestions,
   - or tap **Use my current location**,
   - or choose a popular place,
   - or enter latitude/longitude manually.
3. **Language** — tap the language button and choose English / ಕನ್ನಡ / తెలుగు.
4. Read the countdown and the three Sandhya windows. Scroll down for tomorrow's times and the calculation note.
5. **Sankalpa** — tap the Sankalpa button below Location / Language to see (and copy) the Sankalpam for the selected place and language.
6. **Alerts** — tap the bell icon at the top right (see [Alerts](#alerts)).

Your place and language choices are remembered on your device.

---

## Install as an app (PWA)

Sandhya Kaala is a Progressive Web App. Installing it gives you a Home Screen icon, full-screen use, offline support, and — importantly — push notifications.

### iPhone / iPad (iOS 16.4 or later for notifications)

1. Open https://kaala.pages.dev in **Safari**.
2. Tap **Share**.
3. Tap **Add to Home Screen**, keep the name *Sandhya Kaala*, tap **Add**.
4. Open the app from the new Home Screen icon.

> On iPhone, notifications work only when the app is opened from the Home Screen icon, not from a Safari tab.

### Android

1. Open https://kaala.pages.dev in **Chrome**.
2. Tap the **Install app** prompt, or ⋮ menu → **Install app / Add to Home screen**.
3. Open the app from the installed icon.

### Desktop

Open the site in Chrome/Edge and use the install icon in the address bar, if shown.

---

## Alerts

There are two independent alert routes. You can use either or both. Both alert **10 minutes before Pratah, Madhyahnikam and Sayam** begin, for the selected place.

### 1. App push notifications

1. Install the app (above) and open it from the Home Screen icon.
2. Tap the **bell icon** at the top right.
3. Tap **Enable alerts** and allow notifications when asked.
4. Optionally tap **Send test** to verify immediately.

Notes:

- If you later change the place or language, your alert subscription is updated automatically.
- Tap the bell again any time to send a test or **disable** alerts.
- A small dot on the bell shows alerts are on.
- Delivery uses the `sandhya-alerts` Cloudflare Worker (see [Architecture](#architecture)). Only your push subscription, place coordinates, time zone and language are sent to it — no name, email or phone number.

### 2. Calendar subscription (Apple / Google)

Useful as an alternate/backup, and it works even without installing the PWA.

1. Tap the **bell icon** → **Calendar alerts** section.
2. **Apple Calendar:** tap **Subscribe in Apple Calendar** and confirm *Subscribe*. No Mac is needed.
3. **Google Calendar:** tap **Copy Google Calendar link**, then in Google Calendar go to **Settings → Add calendar → From URL** and paste the link.

The subscription provides the next 365 days of Pratah/Madhyahnikam/Sayam events, each with a 10-minute-before alert, and refreshes daily. If you change place, subscribe again from the app to get a link for the new place (and remove the old calendar if you wish).

---

## Place search and time zones

- **Offline place list built into the app:** 108,311 places —
  - 96,975 populated places in India (detailed coverage of Karnataka, Andhra Pradesh, Telangana and Tamil Nadu, plus larger places and state capitals elsewhere in India), so even small villages such as Baireddipalle are found without internet;
  - 11,336 world cities (population 50,000+ and capitals).
- **Online search** (OpenStreetMap data via Photon) can add further results when internet is available; offline suggestions always appear first and are never replaced by an error.
- **Current location** uses the browser's geolocation only when you tap the button. A map preview and “find place name” (reverse geocoding) are available inside the place popup; the main page stays clean.
- **Time zone:** every place is shown in **its own local time zone**, resolved offline from its coordinates — for example New York shows `America/New_York (EST)` with its own sunrise/sunset, even if your device is in India. Indian places show `Asia/Kolkata (IST)`.

---

## Offline use

After the first successful load, the app shell, calculations and the offline place list are cached by the service worker, so Sandhya Kaala works without internet. Push notifications and calendar subscription naturally need internet for delivery/refresh.

---

## Architecture

No dedicated server (no cPanel) is needed. Everything runs on Cloudflare's free-tier friendly services:

```
GitHub repo (vaiswanara/sandhya)
        │  push
        ▼
Cloudflare Pages ── serves the PWA ── https://kaala.pages.dev
        │
        │  subscribe / test / calendar.ics
        ▼
Cloudflare Worker (sandhya-alerts)
   ├─ Cron trigger (every minute): checks whose alert is due
   ├─ Web Push sending (VAPID, RFC 8291/8188, WebCrypto — no dependencies)
   ├─ GET /calendar.ics — calendar subscription feed
   └─ Cloudflare D1 database (sandhya-alerts) — subscriptions
```

- **Cloudflare Pages** hosts the static PWA from this GitHub repository. Every push to `main` deploys automatically.
- **Cloudflare Worker `sandhya-alerts`** (`https://sandhya-alerts.vaiswanara.workers.dev`):
  - `GET /health` — health check
  - `GET /vapid-public-key` — public key for push subscription
  - `POST /subscribe` / `POST /unsubscribe` — manage a push subscription
  - `POST /test` — send a test notification (rate-limited)
  - `GET /calendar.ics?lat=&lon=&tz=&lang=&place=` — 365 days of Sandhya events with 10-minute alarms
  - **Cron trigger `* * * * *`** (every minute): computes each subscriber's Sandhya times for their place/time zone and sends the push 10 minutes before start, with per-day de-duplication so nobody gets the same alert twice.
  - CORS is restricted to `https://kaala.pages.dev`.
- **Cloudflare D1** stores subscriptions (schema below).
- **VAPID keys** identify the push sender. The private key exists only as an encrypted Cloudflare secret; it is never in this repository or in chat.

The solar calculation in the Worker is the same as in the app, so displayed times and alert times match.

---

## Privacy

- No login, no account, no analytics, no advertisements.
- Place and language preferences stay in your browser's local storage.
- Location permission is requested only when you tap *Use my current location*.
- If you enable push alerts, the server stores only: the push subscription endpoint/keys, place coordinates and name, time zone, language, and the dates alerts were last sent (to avoid duplicates). No name, email, phone number or device identity.
- Calendar subscription links contain only place coordinates, time zone, language and place name.
- Disabling alerts in the app removes the subscription from the server; expired subscriptions are deleted automatically.

---

## Development and deployment

### App (Cloudflare Pages)

The app is plain HTML/CSS/JavaScript in a single `index.html` (including the embedded offline place list), plus `manifest.webmanifest`, `sw.js` (service worker) and icons. There is no build step.

1. Edit the files.
2. Bump the build number (footer in `index.html`, cache name in `sw.js`, and this README) — format `YYYY.MM.DD-N`.
3. Commit and push to `main`:
   ```bash
   git add index.html sw.js README.md manifest.webmanifest icon.svg
   git commit -m "Sandhya Kaala Build YYYY.MM.DD-N"
   git push
   ```
4. Cloudflare Pages deploys automatically to https://kaala.pages.dev. Installed PWAs pick up the new version on next launch (service worker cache is versioned by build).

To host elsewhere, upload all files together to any HTTPS static host, keeping them in the same folder/root.

### Worker (alerts + calendar)

The Worker source (`worker.js`) is maintained alongside the project and deployed by pasting it into the Cloudflare dashboard:

1. Cloudflare dashboard → **Workers & Pages → sandhya-alerts → Edit code**.
2. Make sure the **latest version** is selected (older versions are read-only).
3. Replace the code with the new `worker.js` and **Deploy**.
4. Required bindings/settings (one-time setup):
   - D1 binding: variable name `DB` → database `sandhya-alerts`
   - Variables/secrets: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` (secret/encrypted), `VAPID_SUBJECT` (for example `mailto:you@example.com`)
   - Cron trigger: `* * * * *`

VAPID keys are generated locally (for example with a small Node script using WebCrypto: an EC P-256 key pair; public key = base64url uncompressed point, private key = base64url raw 32-byte scalar). **Never commit or share the private key.**

### Database (Cloudflare D1)

One-time: create D1 database `sandhya-alerts`, bind it to the Worker as `DB`, and create the table (schema below). Later schema additions are applied in **D1 → sandhya-alerts → Console**.

---

## Database schema

```sql
CREATE TABLE IF NOT EXISTS subscriptions (
  id TEXT PRIMARY KEY,
  endpoint TEXT NOT NULL UNIQUE,
  p256dh TEXT NOT NULL,
  auth TEXT NOT NULL,
  latitude REAL NOT NULL,
  longitude REAL NOT NULL,
  timezone TEXT NOT NULL,
  language TEXT NOT NULL DEFAULT 'en',
  place_name TEXT,
  enabled INTEGER NOT NULL DEFAULT 1,
  last_pratah_date TEXT,
  last_sayam_date TEXT,
  last_madhyahnikam_date TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);
```

The `last_*_date` columns record the local date an alert was last sent for each Sandhya, preventing duplicate alerts. (`last_madhyahnikam_date` was added with Build 2026.12.20-14 via `ALTER TABLE subscriptions ADD COLUMN last_madhyahnikam_date TEXT;`.)

---

## Project files

| File | Purpose |
|---|---|
| `index.html` | The whole app: UI, trilingual text, solar calculation, offline place list (108,311 places), alerts UI |
| `manifest.webmanifest` | PWA manifest (name, icons, display, colours) |
| `sw.js` | Service worker: offline cache, push notification display, notification click |
| `icon.svg` | App icon (new golden Sandhya icon, embedded image) |
| `README.md` | This file |

The alerts Worker (`worker.js`) and its helper snippets are maintained with the project source; the deployed Worker is `sandhya-alerts` on Cloudflare.

---

## Credits and data sources

- **Place data:** [GeoNames](https://www.geonames.org) (CC BY 4.0) — offline place list.
- **Online place search / reverse geocoding:** [OpenStreetMap](https://www.openstreetmap.org) data via [Photon](https://photon.komoot.io).
- **Timing method:** Traditional Ghati Method as used in [e-Jataka](https://ejataka.pages.dev), the author's Vedic astrology application.
- **Hosting:** Cloudflare Pages, Workers and D1.

Sandhya Kaala is part of the author's free educational service (e-PATA / e-Jataka), offered without charge and without donation pressure.

---

## Build history

All builds below are from **20 December 2026**, the day the app was created, refined with the author's feedback, and released:

| Build | Highlights |
|---|---|
| 2026.12.20-2 | Professional UI: title in one row, uniform Location/Language buttons, language popup, build number |
| 2026.12.20-3 | Automatic time zone handling |
| 2026.12.20-4 | Every place shown in its own local time zone (offline time-zone lookup) |
| 2026.12.20-5 | World cities added to offline search (108,311 places total) |
| 2026.12.20-6 | App push alerts (bell button, Worker + D1 + cron), test notification verified on iPhone |
| 2026.12.20-7 | New golden Sandhya icon |
| 2026.12.20-8 | Header redesign: logo + title + bell icon only; full Location/Language names |
| 2026.12.20-9 | UI refinements: larger logo, `DD-MMM-YYYY` date with time, cleaner countdown and times grid, “Sayam Sandhya” titles |
| 2026.12.20-10 | Alerts support-check fix and diagnostics for installed iPhone PWA |
| 2026.12.20-11 | New icon for Android install |
| 2026.12.20-12 | Android icon fix, timezone as normal text, centred countdown |
| 2026.12.20-13 | Alert time changed from 5 to **10 minutes** before; timezone in card top-right |
| 2026.12.20-14 | **Madhyahnikam alerts** added — all three Sandhyas now alert |
| 2026.12.20-15 | **Calendar subscription** for Apple Calendar and Google Calendar |
| 2026.12.20-16 | Logo tap = hard refresh (alerts/place/language kept); detailed README.md |
| 2026.12.20-17 | **Sankalpa** button and popup (trilingual, highlighted names, Copy), like e-Jataka Daily Sankalpam; old icon PNGs and README.txt removed |
| 2026.12.20-18 | Sankalpa popup centered vertically, Sankalpa text 15% larger |
| 2026.12.20-19 | Sankalpa title centered, standard current Yoga, sunrise-based Vaara |
| 2026.12.25-21 | Sankalpa ayana from sidereal Sun (Dakshinayana until Makara Sankranti) |
| 2026.12.26-22 | Globe icon in header linking to vaiswanara.com (opens in a new tab); compact mobile header |
| 2026.12.26-23 | Open Graph / Twitter preview tags with 1200×630 logo image (`og-image.jpg`) for WhatsApp/Twitter link previews |
| 2026.12.26-24 | OG preview image is now logo only, centred on white (no repeated title text), so WhatsApp thumbnail does not crop text |
| 2026.12.20-20 | Splash screen on app open (white background, logo, “Sandhya Kaala”, ~1.5 s fade) |

Earlier the same day, the app began as a Muse Space (“Sandhyavandana”), gained the phased countdown and Madhyahnikam display, trilingual tabs, the name **Sandhya Kaala** with English default, place picker, OpenStreetMap search/map, a clean popup UI, and an offline place list — then became a standalone installable PWA at kaala.pages.dev.

---

## Future ideas

- Optional alert lead-time choices (for example 5 / 10 / 15 minutes).
- A native app (for example via Capacitor, reusing this code) if ever needed for stronger alarm behaviour.
- Deeper integration with e-Jataka / e-PATA (for example a direct Daily Panchanga link).
- More languages, if students request them.

Suggestions and corrections are welcome — especially from practitioners about traditional conventions.

---

## A note on tradition

Sandhya Kaala is a helper for remembering the time; the practice itself — mantra, kriya, contemplation — remains personal and guided by one's tradition and guru. Times are computed astronomically and rounded to the minute; for any ritual decision where exactness matters, please also consult a traditional panchanga.

**Om Namo Narayanaya** 🪔
