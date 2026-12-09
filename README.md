# Enlist IQ marketing site

Static website for the iOS app **Enlist IQ: ASVAB & Boot Camp** (subtitle “Practice Test, Ranks & Jobs”), an unofficial study aid by Thomas Duong.

The pages are plain HTML, one CSS file, and optimized images. There is no build step, no framework, no server, and no analytics. Open `index.html` in a browser, or host the folder as-is.

Relative links are used for every on-site page, stylesheet, and image, so they resolve under the GitHub Pages project path `/enlist-iq/`.

The live site is **https://thmsdng.github.io/enlist-iq/** from the public repo [thmsdng/enlist-iq](https://github.com/thmsdng/enlist-iq).

## Base URL

Absolute URLs (sitemap, `robots.txt`, canonical links, Open Graph, JSON-LD, and `llms.txt`) use **`https://thmsdng.github.io/enlist-iq`** with no trailing slash. The homepage itself is `https://thmsdng.github.io/enlist-iq/` because GitHub Pages serves the project folder with a trailing slash.

`base-url.txt` is the checklist. Static files cannot share one variable, so that origin is copied into:

| File | What to update |
| --- | --- |
| `base-url.txt` | The URL on the last line |
| `robots.txt` | The `Sitemap:` line |
| `sitemap.xml` | Every `<loc>` |
| `index.html` | `canonical`, `og:url`, `og:image`, `twitter:image`, and the JSON-LD `url` / `image` / `screenshot` fields |
| `support.html` | `canonical`, `og:url`, `og:image`, `twitter:image`, and JSON-LD `url` fields |
| `privacy.html` | `canonical`, `og:url`, `og:image`, `twitter:image`, and JSON-LD `url` fields |
| `llms.txt` | On-site links |

In-page links stay relative (`support.html`, `css/styles.css`, `images/icon.webp`). Do not switch them to root paths like `/support.html`, or the `/enlist-iq/` subpath will break.

A custom domain can be added later. When you do, replace `https://thmsdng.github.io/enlist-iq` in the files above. Do not add a trailing slash to the base.

## GitHub Pages

This site is published from [thmsdng/enlist-iq](https://github.com/thmsdng/enlist-iq), branch `main`, folder `/` (root). `.nojekyll` is in the root so Pages serves the files directly and does not run Jekyll.

Pages settings, if you need to turn the site on again:

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set the branch to `main` and the folder to **`/ (root)`**. Save.

The site is `https://thmsdng.github.io/enlist-iq/`. Also check `support.html`, `privacy.html`, `llms.txt`, `robots.txt`, and `sitemap.xml` under that path.

## Publish on Cloudflare Pages (free)

1. Create a free Cloudflare account.
2. In the dashboard, go to **Workers & Pages → Create → Pages**.
3. Either connect the Git repository or choose **Direct Upload** and upload this folder.
4. If you connect Git:
   - Framework preset: **None**
   - Build command: leave empty
   - Build output directory: `/` (the repository root)
5. Deploy. Cloudflare assigns an address like `https://<project>.pages.dev`.
6. Replace `https://thmsdng.github.io/enlist-iq` with that address (no trailing slash), commit, and redeploy if the change is not already in the connected branch.

Direct Upload is a one-time copy: upload again after you edit the placeholder URL, or connect Git so the next push updates the site.

## Publish on Render (free static site)

Render static sites are a CDN. They are not the free web service that sleeps, and they do not need a server.

**From the dashboard**

1. In the [Render Dashboard](https://dashboard.render.com/), choose **New → Static Site**.
2. Connect the repository.
3. Build command: leave blank.
4. Publish directory: `.` (the repository root).
5. Create the site. The URL looks like `https://<name>.onrender.com`.
6. Replace `https://thmsdng.github.io/enlist-iq` with that URL (no trailing slash) and push.

Do **not** add a rewrite that sends every path to `index.html`. `support.html`, `privacy.html`, `llms.txt`, and `sitemap.xml` are real files.

**From the Blueprint**

`render.yaml` in this repo describes the same static site (build command `true`, publish path `.`, a few security headers). In the Dashboard, **New → Blueprint**, select the repo, and apply it. You can rename the service if `enlist-iq` is already taken on the account.

## Publish on Vercel (free Hobby tier)

1. Import the repository at [vercel.com](https://vercel.com/).
2. Framework preset: **Other**.
3. Build command: leave empty.
4. Output directory: `.` (or leave the default if it already serves the repository root).
5. Deploy, then replace `https://thmsdng.github.io/enlist-iq` with the `https://<project>.vercel.app` address and redeploy.

## What’s in the folder

| Path | Purpose |
| --- | --- |
| `index.html` | Landing page |
| `support.html` | Contact and subscription help |
| `privacy.html` | Short privacy summary, with a link to the full policy |
| `404.html` | Not-found page (`noindex`) |
| `css/styles.css` | All styling |
| `images/` | Resized WebP, PNG icons, and the JPEG used for link previews |
| `favicon.ico` | Tab icon |
| `llms.txt` | Short summary for AI crawlers ([llmstxt.org](https://llmstxt.org/)) |
| `llms-full.txt` | Longer feature list and FAQ, taken from the App Store listing |
| `robots.txt` | Allows all crawlers and points at the sitemap |
| `sitemap.xml` | The three public HTML pages |
| `base-url.txt` | Where the public URL is recorded |
| `render.yaml` | Optional Render Blueprint |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll |

The App Store button points at `https://apps.apple.com/us/app/enlist-iq/id6825486673`.

The full privacy policy stays on Notion: `https://flowery-phalange-d2d.notion.site/Enlist-IQ-Privacy-Policy-4006d487b7fb80fea09bd32980e77abb`.

Terms of Use are Apple’s standard EULA: `https://www.apple.com/legal/internet-services/itunes/dev/stdeula/`.

Support email: `appdev.supportteam@gmail.com`.

## Images

Screenshots and marketing art are resized WebP (the link-preview image is JPEG, which more social sites accept). Originals are not in this repository. Below-the-fold screenshots use `loading="lazy"`.

## Claims on the page

Copy follows the App Store listing: 565 questions, 9 sections, 6 branches, 286 jobs, 79 Before You Ship topics, 363 quick checks, free tier, and Premium at $4.99/month. The site does not state ratings, reviews, download counts, or testimonials. Practice scores are not described as a prediction of an official ASVAB or AFQT score. The footer disclaimer matches the listing.
