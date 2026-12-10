# gridnflow.github.io

This is the public developer website for **Gridnflow**, the publisher name I use on the Google Play Store for my mobile apps. It's hosted via GitHub Pages at the repo's default domain and exists mainly to satisfy Play Store policy requirements, not as a marketing site.

## Why this exists

Google Play requires every developer account to link to a working website, and ad networks like AdMob require a verifiable `app-ads.txt` file to confirm you own the domain serving ads in your apps. Rather than pay for hosting, a static GitHub Pages site is the simplest way to check both boxes for free. This repo is that site.

## How it works

It's deliberately minimal — just static files served directly by GitHub Pages, no build step or framework:

- **`app-ads.txt`** — declares the authorized ad-serving relationship for AdMob (`google.com, pub-6139362725426823, DIRECT, f08c47fec0942fa0`), so ad networks can verify ad requests from my apps are legitimate.
- **`google4de304b0b8d82a19.html`** — a Google Search Console site-verification file, proving domain ownership to Google.

The history shows an earlier attempt at a proper landing page: an `index.html` with app cards linking out to Play Store listings, plus a `privacy-policy.html` for Play Store's privacy policy requirement. Both were added and then removed in the same session, leaving the site as just the verification/ads files it needs today. The index page and privacy policy are the natural next things to bring back as more apps under this developer account go live (see [real_time_translation](https://github.com/gridnflow/real_time_translation) and [invite](https://github.com/gridnflow/invite) for apps published under this account).

## Setup

No build process — any file committed here is served as-is at the GitHub Pages URL for this repo. To add a new app listing or restore the landing page, add an `index.html` back and link it to the relevant Play Store entries.
