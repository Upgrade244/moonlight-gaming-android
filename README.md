# Moonlight Gaming — Android wrapper

Wraps `https://power.workflowpro.top` in a native Android shell (Capacitor),
and adds one feature the plain website can't do on its own: a device
notification when a timed station's session ends.

How it works: the app itself still just loads the live site in a WebView —
no copy of the web app lives in here. Whatever device has this app open
computes each timed station's end-time from the same `/api/stations` data
the dashboard already polls every few seconds, and schedules a local
Android notification for that moment. No push service, no Firebase,
no server changes — purely on-device.

## Getting the APK

Every push to `main` (or a manual run) builds a debug APK via GitHub Actions:

1. Go to this repo's **Actions** tab → **Build Android APK** → latest run
2. Download the `moonlight-gaming-debug-apk` artifact (a .zip containing `app-debug.apk`)
3. Unzip it, transfer `app-debug.apk` to the Android phone (e.g. via a messaging app, Google Drive, or a USB cable)
4. On the phone: open the file. Android will ask to allow installs from that source (Files / Chrome / etc.) the first time — allow it, then install
5. Open the app once and grant the notification permission when asked

## Making changes

- To change the app's **look or features**: edit the real site (`/Users/northwolf/Desktop/Power/public/`) and deploy it to the VPS as usual — this wrapper just reflects whatever's live there.
- To change the **native app itself** (icon, name, notification wording, permissions): edit files in this folder, then push to `main` to trigger a new build.
- `capacitor.config.json` → `server.url` is what site it loads. Change this if the domain ever changes.
- The notification scheduling logic itself actually lives in the real site's `public/app.js` (search for `syncStationNotifications`), not in this repo, since it needs the same live data the dashboard uses.
