# dynologger.turboloser.co

Static support site for the iOS app: landing page (`/`), `/support/`, `/privacy/` and `404.html`. No build step;
edit the HTML directly. Styling copies the Virtual Dyno's tokens, window and banner (`style.css`), and VT323 is
self-hosted in `fonts/` with its licence. `CNAME` is for GitHub Pages.

App Store Connect URLs: Privacy Policy `https://dynologger.turboloser.co/privacy/`,
Support `https://dynologger.turboloser.co/support/`, Marketing `https://dynologger.turboloser.co/`.

The app is live (2026-12-05): the `.store` element in `index.html` links to the listing,
https://apps.apple.com/us/app/virtual-dyno-logger/id6836195189 . It is styled text, not Apple's badge artwork; to use the
official badge, download it from Apple's marketing tools and wrap it in the same link. Android visitors are sent to the
web logger at https://dynologger.turboloser.co/record/ (`record/index.html`, a redirect to https://dyno.turboloser.co/record/, where it lives so "Open in Virtual Dyno" can hand runs over on the same site) until there is a Play Store app.
