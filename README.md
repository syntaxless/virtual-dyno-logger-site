# dynologger.turboloser.co

Static support site for the iOS app: landing page (`/`), `/support/`, `/privacy/` and `404.html`. No build step;
edit the HTML directly. Styling copies the Virtual Dyno's tokens, window and banner (`style.css`), and VT323 is
self-hosted in `fonts/` with its licence. `CNAME` is for GitHub Pages.

App Store Connect URLs: Privacy Policy `https://dynologger.turboloser.co/privacy/`,
Support `https://dynologger.turboloser.co/support/`, Marketing `https://dynologger.turboloser.co/`.

The app is live (2026-12-05): the `.store` element in `index.html` links to the listing,
https://apps.apple.com/us/app/virtual-dyno-logger/id6836195189 . It is styled text, not Apple's badge artwork; to use the
official badge, download it from Apple's marketing tools and wrap it in the same link. Android visitors use the Dyno Logger's web version, `record/index.html` (https://dynologger.turboloser.co/record/), until there
is a Play Store app. It is self-contained (inline CSS and JS, the site's tokens, `/fonts/`), records ELM327 OBD-II adapters (Web
Bluetooth or classic Bluetooth through Web Serial), a RaceBox or NMEA GPS, the phone's GPS and a GoPro, and writes the iPhone app's
CSV and GPX (keep them in step with the app's `EngineLog.csv` and `GPX.document`). "Open in Virtual Dyno" opens
`https://dyno.turboloser.co/#r=<deflated base64url JSON {v:1, csv, csvName, gpx, gpxName}>`, which the dyno's `openRun()` loads.
dyno.turboloser.co/record/ forwards here. Its check is `tools/recorder.py` in syntaxless/virtual-dyno (simulated devices).
Not yet tried on a real Android phone.

Icons: `icons/` are the app's icon, which is the Virtual Dyno's (copied from syntaxless/virtual-dyno `icons/`, including the 512
and maskable 512 the web logger's `record/manifest.webmanifest` uses so Chrome on Android can install it as "Dyno Logger").
`og.png` (1200x630, the link preview for `/` and `/record/`) is the app icon beside "Dyno Logger" in VT323 on the site's green
screen look, rendered once in a browser from a throwaway HTML card; redo it the same way if the look or name changes.
