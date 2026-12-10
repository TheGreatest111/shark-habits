# shark-habits
# Shark Habits 🦈

A mobile-first habit tracker that works offline and keeps your data on your own device. No account, no ads, no tracking.

**Open the app:** https://thegreatest111.github.io/shark-habits/

## Features

- **Today:** completion ring and a checklist of today's habits
- **Dashboard:** weekly habit matrix, 30-day completion chart and top habits
- **Progress:** consistency, weekday pattern, habit performance and monthly history
- **Habits:** add, edit, pause and delete habits
- **Backup:** copy your data as text and restore it later

## Install on your phone

Open the link above while online, then:

- **iPhone (Safari):** Share → Add to Home Screen
- **Android (Chrome):** ⋮ → Add to Home screen or Install app

Open it once from the new icon while online. After that it works offline.

## How to use

1. Tick habits on the **Today** tab.
2. To fix a past day, open **Dashboard** and tap its square.
3. To change your habits, open the **Habits** tab.

Percentages count only the scheduled days of active habits.

## Default habits

| Habit | Days |
|---|---|
| Pray Fajr on time | Every day |
| Study CS 1 hour | Every day |
| HSK 20 minutes | Every day |
| Gym or boxing | Mon, Tue, Thu, Sat |
| In bed by 12:00 | Every day |

## Your data

Data is saved in your browser's local storage and is not uploaded anywhere. Clearing site data erases it, so use **Habits → Copy backup** now and then.

## Built with

HTML, CSS and JavaScript, with a service worker for offline use. No build step.

| File | Purpose |
|---|---|
| `index.html` | The app |
| `sw.js` | Offline caching |
| `manifest.webmanifest` | Install settings |
| `icon-192.png`, `icon-512.png` | App icons |
