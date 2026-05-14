# Anthony Leo Paluzzi (1951–2024)

A tribute site to my dad, Anthony Leo Paluzzi.

Vietnam veteran. Bronze Star recipient. Father of four. The kind of man this country was built on.

Hosted at [anthonyleopaluzzi.com](https://anthonyleopaluzzi.com).

---

## Stack

Plain static HTML, CSS, and a touch of vanilla JS. No build step. No framework. No tracking. Designed to last.

## Deploying on GitHub Pages

1. Create a new public repo on GitHub (any name works, but `anthonyleopaluzzi.com` is clean).
2. Push the contents of this folder to the `main` branch.
3. In **Settings → Pages**, set:
   - Source: `Deploy from a branch`
   - Branch: `main` / `(root)`
4. The `CNAME` file is already in place, so under **Custom domain** enter `anthonyleopaluzzi.com` and check **Enforce HTTPS** once the cert provisions.
5. At your DNS provider, point the apex `A` records at GitHub's IPs:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
6. Add a `CNAME` record for `www` pointing to `<your-github-username>.github.io`.

DNS propagation usually finishes in under an hour, sometimes minutes.

## Editing

- `index.html` – all copy and structure
- `styles.css` – the bronze and navy theme
- `images/` – every photo from the original Notion page, optimized
- `sitemap.xml` – search engine map (update `lastmod` when you add content)

## What's in the SEO layer

- Title and meta description targeting "Anthony Paluzzi" and "Anthony Leo Paluzzi"
- Open Graph + Twitter cards for clean previews when shared
- JSON-LD `Person` schema for Google's Knowledge Graph
- Sitemap with image annotations
- Canonical URL pointing to the apex domain
- robots.txt allowing full crawl
- Semantic HTML5 with descriptive `alt` text on every image
