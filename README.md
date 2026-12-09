# Enlist IQ marketing site

Static website for the iOS app **Enlist IQ: ASVAB & Boot Camp** (subtitle “Practice Test, Ranks & Jobs”), an unofficial study aid by Thomas Duong.

The pages are plain HTML, one CSS file, and optimized images. There is no build step, no framework, no server, and no analytics. Open `index.html` in a browser, or host the folder as-is.

Relative links are used for every on-site page, stylesheet, and image, so the same files work at a domain root or a subpath such as `https://username.github.io/enlist-iq/`.

## Before you publish: set the real URL

Absolute URLs are required in the sitemap, `robots.txt`, canonical links, Open Graph tags, and JSON-LD. They currently use the placeholder **`https://example.com`** (no trailing slash).

`base-url.txt` is the checklist. Static files cannot share one variable, so the same placeholder is copied into each file that needs an absolute URL. After the site has a public address, search the project for `https://example.com` and replace it in:

| File | What to update |
| --- | --- |
| `base-url.txt` | The URL on the last line |
| `robots.txt` | The `Sitemap:` line |
| `sitemap.xml` | Every `<loc>` |
| `index.html` | `canonical`, `og:url`, `og:image`, `twitter:image`, and the JSON-LD `url` / `image` / `screenshot` fields |
| `support.html` | `canonical`, `og:url`, `og:image`, `twitter:image`, and JSON-LD `url` fields |
| `privacy.html` | `canonical`, `og:url`, `og:image`, `twitter:image`, and JSON-LD `url` fields |

Rules:

- No trailing slash. Use `https://enlist-iq.pages.dev`, not `https://enlist-iq.pages.dev/`.
- If the host serves the site from a subpath, include that path: `https://username.github.io/enlist-iq`.
- Leave in-page links relative (`support.html`, `css/styles.css`, `images/icon.webp`). Do not switch them to root paths like `/support.html`, or a project-site subpath will break.
- Page paths in the sitemap stay as they are: `/`, `/support.html`, and `/privacy.html`, each prefixed with the base URL.

A custom domain can be added later at the host. When you do, replace `https://example.com` again with the new origin.

## Publish on GitHub Pages (free)

GitHub Pages is free for a **public** repository. A private user repository needs a paid plan, so use a public repo if the goal is $0.

1. Create a public GitHub repository and push this project, including the branch you want to publish (usually `main`).
2. On GitHub, open the repository **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set the branch to `main` and the folder to **`/ (root)`**. Save.
5. Wait for the Pages deployment to finish. GitHub shows the URL at the top of the Pages settings.
   - A repository named `username.github.io` is served at `https://username.github.io/`.
   - Any other repository name is served at `https://username.github.io/<repository>/`.
6. Copy that URL **without** a trailing slash and replace `https://example.com` as described above. Commit and push. Pages will redeploy.
7. `.nojekyll` is already in the root so Pages serves the files directly and does not run Jekyll.

Check `https://<your-url>/`, `support.html`, `privacy.html`, `llms.txt`, `robots.txt`, and `sitemap.xml`.

## Publish on Cloudflare Pages (free)

1. Create a free Cloudflare account.
2. In the dashboard, go to **Workers & Pages → Create → Pages**.
3. Either connect the Git repository or choose **Direct Upload** and upload this folder.
4. If you connect Git:
   - Framework preset: **None**
   - Build command: leave empty
   - Build output directory: `/` (the repository root)
5. Deploy. Cloudflare assigns an address like `https://<project>.pages.dev`.
6. Replace `https://example.com` with that address (no trailing slash), commit, and redeploy if the change is not already in the connected branch.

Direct Upload is a one-time copy: upload again after you edit the placeholder URL, or connect Git so the next push updates the site.

## Publish on Render (free static site)

Render static sites are a CDN. They are not the free web service that sleeps, and they do not need a server.

**From the dashboard**

1. In the [Render Dashboard](https://dashboard.render.com/), choose **New → Static Site**.
2. Connect the repository.
3. Build command: leave blank.
4. Publish directory: `.` (the repository root).
5. Create the site. The URL looks like `https://<name>.onrender.com`.
6. Replace `https://example.com` with that URL (no trailing slash) and push.

Do **not** add a rewrite that sends every path to `index.html`. `support.html`, `privacy.html`, `llms.txt`, and `sitemap.xml` are real files.

**From the Blueprint**

`render.yaml` in this repo describes the same static site (build command `true`, publish path `.`, a few security headers). In the Dashboard, **New → Blueprint**, select the repo, and apply it. You can rename the service if `enlist-iq` is already taken on the account.

## Publish on Vercel (free Hobby tier)

1. Import the repository at [vercel.com](https://vercel.com/).
2. Framework preset: **Other**.
3. Build command: leave empty.
4. Output directory: `.` (or leave the default if it already serves the repository root).
5. Deploy, then replace `https://example.com` with the `https://<project>.vercel.app` address and redeploy.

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
