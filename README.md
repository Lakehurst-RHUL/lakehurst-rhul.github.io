# Apptastic Games website

The studio site Google Play and AdMob need: a home page, the **privacy policy** (`privacy.html`)
and **`app-ads.txt`**. Plain static files, no build step.

## Before publishing

1. Replace `CONTACT_EMAIL` in `index.html` and `privacy.html` with the email you want players to
   see. Google Play shows the same address on every listing, so a dedicated studio address is a
   good idea.
2. Replace `pub-PUBLISHER_ID` in `app-ads.txt` with your AdMob publisher ID. AdMob shows the exact
   line under **Apps → View all apps → app-ads.txt**. Delete the `#` comment line if you like.

## Publishing on GitHub Pages (free)

This repo is private, and free GitHub Pages needs a **public** repo, so the site gets one of its own:

1. On GitHub, create a new **public** repository named exactly `<your-username>.github.io`
   (for example `lakehurst-rhul.github.io`). That name gives the site the address
   `https://<your-username>.github.io/`, and `app-ads.txt` must sit at the root of a domain.
2. Copy everything in this `site/` folder into it (including `.nojekyll`) and push.
3. In that repo: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**.
4. After a minute or two, check:
   - `https://<your-username>.github.io/privacy.html` (the URL for Play's privacy policy field)
   - `https://<your-username>.github.io/app-ads.txt`
5. Use `https://<your-username>.github.io/` as the **Developer website** in Play Console, so
   AdMob can find `app-ads.txt`.

Keep this folder as the source: edit here, then copy the changes across.
