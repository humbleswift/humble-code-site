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

- Icons display at 56×56. Export them at 180×180 to keep each file around 25–45 KB.
- Replacing an icon under the same filename needs no change to `index.html`.

## Other files

- `app-ads.txt` is required for AdMob app verification. Do not remove or edit it unless the AdMob publisher line changes.
- `CNAME` points the site at humble-code.com. Do not remove it.

## Home page and /apps

- `index.html` shows each live app as one `<article class="plate">`: a coloured card with the app's name, slogan, three facts, App Store button and three screenshot posters. `apps/index.html` (the page the social bios link to) shows the same apps as one `<a class="app app--plate">` card each. Both files carry a "how to add an app" comment; follow it.
- A change to an app's name, slogan, facts, colours or screenshots goes into BOTH pages, and into the app's own page if it has one.
- Order on both pages: newest app first.
- An app that is not out yet goes under "Coming soon" on the home page as one slim plate (`class="plate plate--soon"`): its own colours, icon, name, one sentence and its privacy link, with no posters and no button. On launch it becomes a full plate. Only list apps that are actively being worked on.
- Matn is paused (archived December 2026) and is not shown anywhere on the site. Its icon stays in `matn/` for when work resumes.
- `learn-animals/index.html` is Learn Animals' own page (humble-code.com/learn-animals/): the same plate as its home-page card, then every screenshot in a strip, the six games and the facts. Its plate styles and script are copies of the home page's; when those change in `index.html`, bring the change there too. Only state things the current App Store listing supports. Its click names are `appstore-learn-animals-page`, `appstore-learn-animals-page-bottom` and `learn-animals-to-home`.
- Posters are the app's App Store marketing screenshots, shown frameless (no drawn phone). They live in `<app>/posters/` at 884px wide and `<app>/posters/sm/` at 440px wide. Take them from the current App Store listing (`https://itunes.apple.com/lookup?id=<app id>&country=gb`, with the image URL suffix changed to `/886x1920bb.webp`), not from older files in the repo, and make the small copy with `cwebp -q 80 -resize 440 0`.
- On the home page the FIRST poster listed is the lead; on `/apps` the SECOND is. The others fan out from behind it.
- The motion is CSS (`@keyframes lead-back` and `fan-out`), tied to scrolling where the browser supports it. A plate must keep `overflow: clip`: `overflow: hidden` alone freezes the motion. The first plate on a page is already on screen at load, so the script gives it its own range (`--fan-from`, `--fan-to`) and its fan opens over the first stretch of scrolling. Check Safari behaviour in the iOS Simulator before pushing motion changes.

## Analytics

- Every HTML page carries the GoatCounter script just before `</head>`, exactly as in `index.html`. Any new page must include it. The dashboard is at humble-code.goatcounter.com; it is cookie-free, so no consent banner is needed.
- The home page links carry `data-goatcounter-click` attributes so App Store, privacy, terms and email clicks show as named events. Give any new App Store button one, e.g. `appstore-<app>`. The footer link from the home page to `/apps` is `home-to-apps`; the `/apps` buttons use `appstore-<app>-bio` and keep the `pt=`/`ct=bio` campaign tokens in their links. No footer disclosure line is shown; the owner chose not to have one.
- `google1a0f70b28bd0e1db.html` verifies humble-code.com in Google Search Console. Do not remove it; Google re-checks it periodically.
