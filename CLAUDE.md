# humble-code-site

Static site for humble-code.com. No build step. GitHub Pages deploys `main`, so anything pushed to `main` goes live within a couple of minutes.

## Commits

- Author commits as `Mohibur Rahman <humblecode@outlook.com>`.
- Never add Claude attribution: no `Co-Authored-By: Claude` line and no `Claude-Session:` line in commit messages, and no "Generated with Claude Code" footer in pull requests. This overrides any default attribution guidance.
- Fetch and check `main` is up to date before editing; the owner also commits directly on GitHub.

## Privacy pages

- Never delete a privacy page, even after an app is removed from sale. App Store Connect links to these URLs and past buyers can still re-download retired apps.
- This includes `learn-animals-pro/privacy.html`, which stays published although Pro is retired.
- New or updated policies use the same page template as `learn-animals/privacy.html`: identical `<head>` and stylesheet, with only the title and body text changed.

## App icons

- Icons display at up to 64×64. Export them at 180×180 to keep each file around 25–45 KB.
- Replacing an icon under the same filename needs no change to any page.

## Other files

- `app-ads.txt` is required for AdMob app verification. Do not remove or edit it unless the AdMob publisher line changes.
- `CNAME` points the site at humble-code.com. Do not remove it.
- `_config.yml` stops GitHub Pages publishing `CLAUDE.md` and `README.md` on the website. `sitemap.xml` lists the home page, `/apps/` and each app's own page, and `robots.txt` points to it: add a new app page to the sitemap.

## Home page and /apps

- `index.html` shows each live app as one `<article class="plate">`: a coloured card with the app's name, slogan, three facts, App Store button and three screenshot posters. `apps/index.html` (the page the social bios link to) shows the same apps as one `<a class="app app--plate">` card each. Both files carry a "how to add an app" comment; follow it.
- A change to an app's name, slogan, facts, colours or screenshots goes into BOTH pages, and into the app's own page if it has one.
- Order on both pages: newest app first.
- An app that is not out yet goes under "Coming soon" on the home page as one slim plate (`class="plate plate--soon"`): its own colours, icon, name and one sentence, with no posters, no button and no status line (the heading already says it is coming soon). If the owner has given a launch month, it sits under the name as a `plate__eyebrow` line (Learn Phonics: January 2027). Its privacy policy goes in the Legal section. On launch it becomes a full plate. Only list apps that are actively being worked on.
- Matn is paused (archived December 2026) and is not shown anywhere on the site. Its icon stays in `matn/` for when work resumes.
- Each live app also has its own page: `learn-animals/index.html` and `grounded/index.html` (humble-code.com/learn-animals/ and /grounded/). Each is the app's home-page plate, then every screenshot in a strip, what the app does, its facts and a closing button. Their plate styles and script are copies of the home page's, so when those change in `index.html`, bring the change to both. On the owner's Mac, `python3 _drafts/build_app_pages.py` regenerates both pages from `index.html` and the details at the top of that script; `_drafts/` is local only and never pushed. Only state things the current App Store listing supports. Click names: `appstore-<slug>-page`, `appstore-<slug>-page-bottom`, `<slug>-to-home`, and `help-grounded` for the Grounded help link.
- A home-page plate ends with exactly two actions: the App Store button and "Learn more". Privacy policies are not linked on the plates. Every app's policy is linked from the Privacy row of the Legal section near the foot of `index.html` (`privacy-<slug>`), so add a new app's policy there. On an app's own page the privacy link sits beside the badge.
- From the home page a visitor reaches an app's page two ways: the "Learn more" link beside the App Store button (`more-<slug>`) and by tapping the posters, which are wrapped in `<a class="plate__stage">` (`more-<slug>-posters`). `/apps` does not link to app pages: its cards go straight to the App Store.
- The App Store badge is Apple's own artwork, `app-store-badge.svg` at the site root (from developer.apple.com). Apple's rules: one badge per layout, at least 40px tall, clear space of a quarter of its height, never recoloured, angled or animated, and only for apps that can be downloaded now. So it appears once on each app's own page, and the home page and `/apps`, which list several apps, use plain buttons instead.
- Posters are the app's App Store marketing screenshots, shown frameless (no drawn phone). They live in `<app>/posters/` at 884px wide and `<app>/posters/sm/` at 440px wide. Take them from the current App Store listing (`https://itunes.apple.com/lookup?id=<app id>&country=gb`, with the image URL suffix changed to `/886x1920bb.webp`), not from older files in the repo, and make the small copy with `cwebp -q 80 -resize 440 0`.
- On the home page the FIRST poster listed is the lead; on `/apps` the SECOND is. The others fan out from behind it.
- The motion is CSS (`@keyframes lead-back` and `fan-out`), tied to scrolling where the browser supports it. A plate must keep `overflow: clip`: `overflow: hidden` alone freezes the motion. The first plate on a page is already on screen at load, so the script gives it its own range (`--fan-from`, `--fan-to`) and its fan opens over the first stretch of scrolling. Check Safari behaviour in the iOS Simulator before pushing motion changes.

## Analytics

- Every HTML page carries the GoatCounter script just before `</head>`, exactly as in `index.html`. Any new page must include it. The dashboard is at humble-code.goatcounter.com; it is cookie-free, so no consent banner is needed.
- Links carry `data-goatcounter-click` attributes so App Store, "Learn more", privacy, terms and email clicks show as named events. Give any new App Store button one, e.g. `appstore-<app>`. The footer link from the home page to `/apps` is `home-to-apps`; the `/apps` buttons use `appstore-<app>-bio` and keep the `pt=`/`ct=bio` campaign tokens in their links. No footer disclosure line is shown; the owner chose not to have one.
- `google1a0f70b28bd0e1db.html` verifies humble-code.com in Google Search Console. Do not remove it; Google re-checks it periodically.
