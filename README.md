# Fresh Coast RF, LLC: app pages

Overview, privacy policy and support pages for every Fresh Coast RF app (iOS and Android), in one branded site.
**This repo is public. It holds only these HTML pages: no app code, no drafts of unreleased apps, no secrets.**

- Live at <https://apps.freshcoastrf.com/> (Cloudflare Pages, deploys from `main` on every push)
- Still served by GitHub Pages too: <https://markoverhuel-ios.github.io/policies/>
- Contact on every page: `support@freshcoastrf.com`

## Status (checked 2026-12-20)

Live. Every app's code links its Privacy and Support pages here (`https://apps.freshcoastrf.com/<slug>/privacy` and
`/support`). Listed on the home page: Spectrum Scout, FRN Dashboard, Fresh Coast Dashboard (Android name), HAMTrainer,
GROL Trainer, Tower Roster, Shack Tools: Ham Radio (live on both stores 2026-12-19). Unlisted (noindex) until release: IM Check, Interop Guide, Path Check, Morse
Trainer. HAMDashboard was taken off the list and sitemap (being dropped); its pages are still here.

Older app versions and App Store Connect may still point at the first apps' old GitHub Pages repos (ULS-Dashboard,
grol-trainer, HAMTrainer, spectrum-scout). Not done yet: check the Privacy and Support URLs in App Store Connect for each
live app, change any old ones to the URLs here, then point the old pages at the new ones.

## Add a new app

```sh
./new-app.sh <slug> "<App Name>" support@freshcoastrf.com   # creates <slug>/ from template/, marked noindex
# edit the TODOs in <slug>/index.html, privacy.html and support.html so they are true for the app
./check.sh <slug>                                           # fails while TODO / placeholders remain
git add -A && git commit -m "Add <App Name> pages" && git push
# when the app is released:
./list-app.sh <slug> "<App Name>"                           # checks, un-hides, adds a card to the home page
git commit -am "List <App Name>" && git push
```

App Store links (2026-11-06): the home page card and the Overview page of each live app link its App Store listing. Spectrum Scout was released 2026-11-11 and links its listing the same way. `list-app.sh` does not add store links.

Rules for what goes in a policy page:
- It must be true. List every server the app talks to and what is sent.
- Use the role email (support@freshcoastrf.com), not a personal address: it is public.

CI runs `./check.sh` on every push and fails if a listed app still has placeholders.

## Layout

- `index.html`: home page (app cards sit between the `apps:` markers; edited by `list-app.sh`)
- `<slug>/index.html`, `privacy.html`, `support.html`: each app's three pages
- `assets/style.css`: shared branded styles (Navy #0B2946, Lake Blue #168BBD), light and dark
- `assets/icons/<slug>.png`: 256 px app icons, resized from each app's AppIcon
- `assets/logo.svg`, `favicon.*`: from Company/assets/logo-suite (FCRF_LLC_Horizontal_White, FCRF_Favicon_512)
- `template/`: starting pages for a new app
- `new-app.sh`, `list-app.sh`, `check.sh`: the scripts above
- `seo.py`: adds canonical and social-preview tags to every page not marked noindex and rebuilds `sitemap.xml` (run by `list-app.sh`; safe to re-run). `robots.txt` points search engines at the sitemap
