# NEXUS — Smart Home & Music Dashboard

A pure-black, landscape-first dashboard designed for Android phones. It opens in a full-screen clock view, with corner buttons for Music, Bulb, Multi and Clock modes. Built with vanilla HTML, CSS and JavaScript.

## Files

- `index.html` — dashboard application
- `favicon.svg` — browser tab icon
- `manifest.webmanifest` — installable web app metadata (landscape preference)
- `sw.js` — basic offline caching for the dashboard shell
- `icons/` — Android/PWA app icons

## Run locally

Open `index.html` in a modern browser. Music file selection, clock, interface settings and browser-supported device information work locally.

For service-worker/PWA features, serve the project over HTTPS or localhost. GitHub Pages provides HTTPS.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload **all files and folders** from this project (keep the folder structure).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for the Pages deployment and open the published URL.

## Important feature limitations

- **Panasonic SmartWiFi:** The bulb controls remain locked until a compatible secure backend is configured. The dashboard expects:
  - `GET /api/bulb/status` → JSON containing a confirmed boolean `power` field, optionally `brightness` and `color`.
  - `POST /api/bulb/command` with JSON such as `{"power":true}`, `{"brightness":70}` or `{"color":"#42e8ff"}`; return the confirmed device state.
  - Configure the bridge URL in dashboard Settings. Do not put Panasonic passwords, access tokens or API keys in frontend files or GitHub.
- **Android Wi-Fi:** A normal web page cannot switch Android Wi-Fi on/off. The shortcut opens Android Wi-Fi settings where supported.
- **Battery/network details:** Browser support varies by device and browser.
- **Music:** Audio files are selected by the user from device storage. Background playback depends on Android/browser behavior.

## Security

Do not commit credentials, private keys, account tokens, or secrets. A public GitHub repository exposes all committed frontend code.
