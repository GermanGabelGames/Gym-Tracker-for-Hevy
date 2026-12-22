<p align="center">
  <img src="./screenshots/banner-2.png" alt="Hevy for Garmin" width="760">
</p>

# Hevy for Garmin

An unofficial Garmin Connect IQ app that lets you run your [Hevy](https://hevy.com) routines from your watch, log sets and rest timers at the wrist, and sync completed workouts back to your Hevy account.

> Not affiliated with, endorsed by, or maintained by Hevy or Garmin.

### Modern design

<table>
  <tr>
    <td align="center"><img src="./screenshots/first.png" alt="Modern home menu" width="200"></td>
    <td align="center"><img src="./screenshots/second.png" alt="Modern routines" width="200"></td>
    <td align="center"><img src="./screenshots/third.png" alt="Modern active workout" width="200"></td>
    <td align="center"><img src="./screenshots/fourth.png" alt="Modern value editor" width="200"></td>
  </tr>
  <tr>
    <td align="center">Home menu</td>
    <td align="center">Routines</td>
    <td align="center">Active workout</td>
    <td align="center">Value editor</td>
  </tr>
</table>

### Simple design (Performance)

<table>
  <tr>
    <td align="center"><img src="./screenshots/simple-first.png" alt="Simple home menu" width="200"></td>
    <td align="center"><img src="./screenshots/simple-second.png" alt="Simple routines" width="200"></td>
    <td align="center"><img src="./screenshots/simple-third.png" alt="Simple active workout" width="200"></td>
    <td align="center"><img src="./screenshots/simple-fourth.png" alt="Simple value editor" width="200"></td>
  </tr>
  <tr>
    <td align="center">Home menu</td>
    <td align="center">Routines</td>
    <td align="center">Active workout</td>
    <td align="center">Value editor</td>
  </tr>
</table>

## Install

Download from the **[Garmin Connect IQ Store](<YOUR_CONNECT_IQ_STORE_URL>)**.

**Requirements:**
- A Garmin watch running Connect IQ API 3.1.0 or newer
- Garmin Connect installed and paired on your phone (for login and syncing)
- A Hevy account

## What it does

- Load your Hevy routines and recent workout history directly on the watch
- Start a free workout or pick from up to 5 automatically cached offline routines
- Log weight, reps, duration, distance, set types, and notes (tap metrics or use buttons)
- Automatic rest countdown with optional vibration and +30 s / skip
- Records heart rate and saves a Garmin FIT strength training activity alongside your Hevy upload
- Post-workout summary with active duration, completed sets, volume, and average heart rate
- Two UI styles: **Modern** (custom card UI with touch/drag) and **Simple** (native Garmin menus)
- English and German translations (including German exercise names)
- Keeps failed uploads stored locally so you can retry once you're back online

## Connecting your Hevy account

**Option 1: OAuth 2.0 (recommended)**
1. Open the app on your watch and pick **Connect with Hevy** (or go to **Settings → Hevy account**).
2. Finish signing in inside Garmin Connect on your phone.
3. The watch returns to the home menu showing `Connected as <username>`.

Tokens refresh automatically in the background. You never enter your Hevy password on the watch.

**Option 2: Personal API key (fallback)**
If you prefer using a personal API key — or use an older watch where OAuth isn't available — you can still enter a Hevy Pro API key (`https://hevy.com/settings?developer`) via the Connect IQ app settings or under **Settings → Hevy account → Hevy API key (fallback)**. If both are set, OAuth takes priority.

## Privacy & Terms

- [Privacy Policy](./PRIVACY.md)
- [Terms of Service](./TERMS.md)

Short version: your tokens and cached workouts stay on your watch. Normal API calls go straight from Garmin Connect to `https://api.hevyapp.com/v1`. A small stateless Cloudflare Worker is only used to exchange and refresh OAuth tokens without putting any `client_secret` inside the watch app. No ads, no analytics, no data selling.

## Support & contact

If you find the app useful and want to support development: [buymeacoffee.com/nixiii](https://buymeacoffee.com/nixiii).

Questions, bugs, or feedback: [germangabelgames@gmail.com](mailto:germangabelgames@gmail.com)
