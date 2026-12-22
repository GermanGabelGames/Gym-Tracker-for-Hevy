# Privacy Policy

_Last updated: December 22, 2026_

This policy covers the **Hevy for Garmin** Connect IQ watch app and the small OAuth token broker it uses to sign you into Hevy.

## What data is processed

- **Account credentials & tokens:** If you connect via OAuth 2.0, the app stores your Hevy `access_token`, `refresh_token`, expiration timestamp, and `username`. If you use the manual fallback instead, it stores your personal Hevy API key. Your Hevy password is never seen by the watch app or the token broker — you only enter it on `hevy.com`.
- **Workout data:** Routines, exercise templates, workout history, completed sets, notes, duration, and heart rate samples recorded during a session.

## Where data is stored

Everything is stored locally on your Garmin watch:

- OAuth tokens and up to 5 cached offline routines are kept in Connect IQ `Application.Storage`.
- App preferences (rest timer, units, UI design, vibration, privacy flag) and the optional fallback API key are kept in Connect IQ `Application.Properties`.
- Completed workouts are saved locally only while waiting for an upload to succeed, plus as a standard Garmin FIT activity on your watch / Garmin Connect.

I do not run a user database and do not store your workouts, routines, or tokens on any server I control.

## How OAuth login works (token broker)

Garmin watch apps cannot safely hold an OAuth `client_secret`. To support Hevy OAuth 2.0, the app uses a stateless Cloudflare Worker with two endpoints:

- `POST /exchange`: forwards the one-time authorization `code` and `redirect_uri` to `https://hevy.com/api/token` and returns the tokens to your watch.
- `POST /refresh`: forwards your `refresh_token` to `https://hevy.com/api/token` and returns a new access token.

The worker does not save tokens, codes, usernames, or workout data, and does not log any sensitive values (`code`, `access_token`, `refresh_token`, or `client_secret`). Basic request metadata (such as HTTP status and whether a refresh succeeded) may appear briefly in standard Cloudflare Workers operational logs for debugging.

All regular requests — loading routines, browsing exercise templates, viewing history, and uploading workouts — go directly from your watch (via Garmin Connect on your phone) to `https://api.hevyapp.com/v1`.

## Third-party services

- **Hevy** (`hevy.com` / `api.hevyapp.com`) handles authentication and stores your workouts under [Hevy's privacy policy](https://hevy.com/privacy).
- **Garmin Connect / Connect IQ** relays network requests from your watch and handles FIT activity sync under [Garmin's privacy policy](https://www.garmin.com/en-US/privacy/).
- **Cloudflare Workers** hosts the stateless OAuth token broker under [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/).

## Ads, tracking, and sharing

There are no ads, no analytics SDKs, and no tracking. Your data is never sold or shared with third parties.

## Deleting your data & revoking access

- **On your watch:** open **Settings → Hevy account → Disconnect account** and confirm. This immediately deletes your stored OAuth tokens.
- **On Hevy:** you can revoke the app's access at any time in your Hevy account settings.
- **Full removal:** uninstalling the app from your Garmin watch removes all locally stored app data and cached routines.

## Contact

If you have questions about this policy, email [germangabelgames@gmail.com](mailto:germangabelgames@gmail.com).
