# 🐰 Binnie Clinic

A cute, STAY-coded period & cycle diary — made for Stray Kids fans, named after Seo Changbin.

**Live app:** [binnie-clinic.vercel.app](https://binnie-clinic.vercel.app/)

---

## What it does

Binnie Clinic is a lightweight period-tracking web app with a Stray Kids twist. The cycle diary stays on the user's device; optional community features use a separate backend only after it is configured.

- 📅 **Log entries** — period start date, period length, cycle length, mood, symptoms, and notes
- 🔮 **Cycle prediction** — estimates your next period based on your last logged entry
- 📊 **Stats** — entries logged, average cycle length, most common mood
- 🩺 **Dr. Binnie's Corner** — a rotating deck of gentle, SKZ-flavored self-care tips
- 🌸 **Self-care tips** — period comfort tips with a Stray Kids spin
- 💌 **Ship Match mini-game** — drag member bubbles together and see who's meant to be
- 🌓 **Light/dark mode**
- 🎨 **Background picker** — choose from Classic, Piggy, Bunny, Binnie, or Puppy wallpapers
- 👋 **Personal greeting** — the app takes your name and greets you around the site
- 📖 **Help modal** — a no-pressure explainer on periods, cycles, and when to see a doctor
- 📲 **Installable PWA** — works offline once installed, with automatic update prompts when a new version ships
- 🌷 **STAY Garden** — seasonal ornament world with eight SKZOO collections, private gifts, opt-in display names, reporting, blocks, and a Supabase RLS setup

## Tech stack

One HTML file, a CSS block, and vanilla JS — no build step or framework. Garden is an optional connected module; it is preview-only until its separate Supabase project is configured.

- HTML / CSS / JavaScript
- `localStorage` for cycle entries and preferences
- Optional Supabase Auth and Postgres for Garden only
- Service worker for offline support + PWA installability
- Hosted on [Vercel](https://vercel.com)

## Running it locally

Since there's no build step, serve the folder:

```bash
npx serve .
```

Then open the local URL. Opening `index.html` directly as a `file://` won't register the service worker.

## Versioning & updates

Every deploy bumps the cache version in `sw.js` (`CACHE_NAME`) and the version tag in `index.html` (`APP_VERSION`). When an older cached version is open and a new one ships, users see an update banner.

Current version in this creator build: **v2.2.0**

### v2.2.0 — Home Calendar & Fluffy STAY Tree
- 🏠 Removed Calendar from bottom navigation and placed the cycle calendar on Home immediately above “What’s bothering you today?”.
- 🎄 Added a large layered fluffy tree, eight transparent SKZOO wreath ornaments, a color wheel, and four selectable winter room backgrounds.
- 💾 Tree color and background save on the device and can sync to the anonymous Garden profile after applying the updated SQL migration.
- 📷 Added the supplied winter scene and ornament artwork as local assets for offline use.

### v2.1.0 — STAY Garden
- 🌷 Added a permanent Garden tab with seasonal scenes, shared ornament display, and eight SKZOO collections.
- 💌 Private recipient gifts with moderation-before-delivery, anonymous STAY codes, opt-in public attribution, reports, and blocking.
- 🔒 Supabase migration applies server-side RLS, contact-info filters, submission limits, and moderator-only queue actions.
- 🧪 Garden remains preview-only until a separate Supabase project and Turnstile CAPTCHA are configured. See `STAY-Garden-SETUP.md`; moderator review means notes are not end-to-end encrypted.

### v2.0.0 — Period Care Upgrade
- 🧭 Five-tab navigation for Home, Calendar, Log, Learn, and More; STAY ID and extras live under More.
- 📅 Monthly calendar with logged bleeding days, saved diary entries, and clearly approximate cycle estimates.
- 🩸 Daily flow levels, symptoms, mood, notes, and custom symptoms.
- 📚 Searchable Health Library with teen-friendly answers, sources, safety guidance, and cycle education.
- 📊 On-device symptom insights, prep checklist, diary search/edit/delete, JSON export/import, and print-ready visit summary.
- ♿ Larger text, higher contrast, reduced motion, and offline status controls.
- 🔒 Health entries and preferences remain in local browser storage.

See `Binnie-Clinic-2.0-Research.md` for the evidence and search-volume limitations behind the health update.

### v1.9.0 — The STAY ID & Install Update
- 🪪 STAY ID Card — fictional Binnie Clinic ID with name, photo & bias, front + back design, save as PNG or share
- 📲 Install Binnie Clinic — native prompt and iOS Add to Home Screen instructions

### v1.8.0 — The Little Reminder Update
- 🔔 Smart Reminders — optional period / self-care / daily check-in notifications
- 🐰 Dwaekki Reactions — reactions to visits, time, entries, and reminder settings
- 🍓 Connect Corners — creator info, socials, and changelog

## Disclaimer

This is a fan-made project and is **not affiliated with, endorsed by, or connected to JYP Entertainment or Stray Kids**. Health information is general guidance, not medical advice.

## Credits

Created by **Tulika Soni** ([@minberrydiary](https://instagram.com/minberrydiary)) 🌷 × STAY project 💗

© 2026 Binnie Clinic
