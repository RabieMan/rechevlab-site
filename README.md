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

Since 10.12.2026 the policy also says (in "Camera", all three languages) that Google ML Kit sends technical diagnostic data during plate scanning – matching the store declarations (Play Data safety: analytics + device ID, collected, not shared; App Store: Diagnostics). The in-app copy follows in 1.1.1.

Since 23.12.2026 the policy also says that the cars saved in "My cars" are checked at data.gov.il automatically when the app is opened, and the "My cars" card says that new-recall alerts come when the app is opened. The copy inside the app follows in its next version.

`robots.txt` (26.12.2026) points search engines to the brand sitemap at https://rabiemanlabs.com/sitemap.xml, where this site is listed; the landing page carries a `canonical` link to its own address.

## Content

- Language switcher (עברית · العربية · English) at the top, in the app's colour, like the studio home page: one language at a time, remembered with the same `rl_lang` key as the studio site (per domain); `?lang=he|ar|en` or `#ar` / `#en` open a language directly, and the footer's legal links carry the chosen language.
- Promo video (YouTube `BT1LMEmVNgE`, the launch version uploaded 7.12.2026 – ending "זמין עכשיו בשתי החנויות" with both store badges and rechevlab.rabiemanlabs.com; Unlisted until Google Play approves, then Public; the soon video `gUQXgRYEiNQ` stays Unlisted) under the hero in every language: click-to-load `youtube-nocookie` embed with a local poster `img/promo-poster.jpg` (= the launch YouTube thumbnail with both store badges, `rechevlab-app/store/promo/youtube-thumbnail-launch.jpg`), so the page does not contact YouTube until the visitor clicks.
- Features, the same 6-screenshot grid in every language, and a mention of loading your own GLB model in the 3D workshop. From 1.2.0 (14.12.2026): feature cards for the tyre checker (age from the DOT code, typed in) and the SOS button, in all three languages. 23.12.2026: the note under the features no longer says "no personal data collected" (it contradicted the store privacy forms); it now reads "No sign-up, no ads" in all three languages.
- Contact: rechevlab@rabiemanlabs.com
- RabieMan Labs logo in the footer, privacy and terms.
- Share preview: Open Graph and Twitter tags on every page, with `img/og.jpg` (1200×630, Hebrew). After changing it, bump `?v=` in the tags and re-scrape in the Facebook Sharing Debugger.

## Status

The app is live in both stores in Israel: App Store since 7.12.2026 (1.1.0, https://apps.apple.com/il/app/id6839630559) and Google Play since 10.12.2026 (https://play.google.com/store/apps/details?id=com.rabieman.rechevlab). The landing page shows both official badges as active links per language (App Store `?l=he/ar/en`, Google Play `&hl=iw/ar/en`); the page descriptions say "זמינה ב-Google Play וב-App Store", and the share image (`img/og.jpg?v=4`) says the same.

## Images

`img/` holds the screenshots – the same six in every language (`01-home`, `02-plate-report`, `03-pre-purchase`, `06-reminders`, `07-exploded`, `10-tag`, each `-he` / `-ar` / `-en`; Arabic and English are cut from the store screenshots), the app icon (also the browser-tab icon of every page: landing, privacy, terms, licenses), the RabieMan Labs logo and the share image. Screenshots use demo data.

The "recent searches" row in `06-reminders-*` shows clearly invented plate numbers (11-222-33, 123-45-678) since 10.12.2026, the same as the store screenshots; no real car number appears on the site.
