# RechevLab (רכב לאב) – site

**RechevLab by RabieMan Labs — Interactive 3D Automotive Encyclopedia & Diagnostics**

Public website of the RechevLab Android app by [RabieMan Labs](https://rabiemanlabs.com/), served by GitHub Pages at https://rechevlab.rabiemanlabs.com/ (since 6.12.2026: `CNAME` file; Cloudflare CNAME `rechevlab` → `rabieman.github.io`, DNS only). The old address rabieman.github.io/rechevlab-site/ redirects here. The app does not load anything from this site (its legal pages are bundled), so the move needed no app version.

## Pages

| Page | URL |
|---|---|
| Landing page (he / ar / en, language switcher) | https://rechevlab.rabiemanlabs.com/ |
| Privacy policy (he / ar / en) | https://rechevlab.rabiemanlabs.com/privacy.html |
| Terms of use (he / ar / en) | https://rechevlab.rabiemanlabs.com/terms.html |
| Third-party notices | https://rechevlab.rabiemanlabs.com/licenses.html (linked only from the end of the terms) |

The privacy policy and terms can be opened in a single language with `?lang=he`, `?lang=ar` or `?lang=en`. The privacy policy URL is the one registered in Google Play and App Store Connect. Since 1.12.2026 the policy names no platform ("the RechevLab app"), because the same text is shown inside the iPhone app; the in-app copy (`rechevlab-app/www/privacy.html`) changed the same day.

## Content

- Language switcher (עברית · العربية · English) at the top, in the app's colour, like the studio home page: one language at a time, remembered with the same `rl_lang` key as the studio site (per domain); `?lang=he|ar|en` or `#ar` / `#en` open a language directly, and the footer's legal links carry the chosen language.
- Promo video (YouTube `BT1LMEmVNgE`, the launch version uploaded 7.12.2026 – ending "זמין עכשיו בשתי החנויות" with both store badges and rechevlab.rabiemanlabs.com; Unlisted until Google Play approves, then Public; the soon video `gUQXgRYEiNQ` stays Unlisted) under the hero in every language: click-to-load `youtube-nocookie` embed with a local poster `img/promo-poster.jpg` (= the launch YouTube thumbnail with both store badges, `rechevlab-app/store/promo/youtube-thumbnail-launch.jpg`), so the page does not contact YouTube until the visitor clicks.
- Features, the same 6-screenshot grid in every language, and a mention of loading your own GLB model in the 3D workshop.
- Contact: rechevlab@rabiemanlabs.com
- RabieMan Labs logo in the footer, privacy and terms.
- Share preview: Open Graph and Twitter tags on every page, with `img/og.jpg` (1200×630, Hebrew). After changing it, bump `?v=` in the tags and re-scrape in the Facebook Sharing Debugger.

## Status

The app is in Google Play closed testing. Testers join at https://play.google.com/apps/testing/com.rabieman.autopedia. From 3.12.2026 the landing page shows the official App Store and Google Play badges greyed out (not clickable) with "בקרוב" under each, in all three languages; the share image (`img/og.jpg`) still says "בקרוב ב-Google Play וב-App Store" (both stores approved, joint launch pending). When the app goes public: each badge becomes active with its store link (per-language App Store links `?l=he/ar/en`), and a new share image.

## Images

`img/` holds the screenshots – the same six in every language (`01-home`, `02-plate-report`, `03-pre-purchase`, `06-reminders`, `07-exploded`, `10-tag`, each `-he` / `-ar` / `-en`; Arabic and English are cut from the store screenshots), the app icon (also the browser-tab icon of every page: landing, privacy, terms, licenses), the RabieMan Labs logo and the share image. Screenshots use demo data.
