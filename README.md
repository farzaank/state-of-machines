# State of Machines

A static site about AI, politics, safety, and public life, hosted at https://stateofmachines.com/.

## Preview locally

From the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit http://localhost:8000/ for the homepage and http://localhost:8000/blog/ for the archive.

## Source and editing

- `index.html`: homepage, including featured article cards.
- `blog/index.html`: archive of articles.
- `blog/*.html`: individual article pages, body text, sources, and metadata.
- `assets/site.css`: shared typography, layout, and responsive styles.
- `assets/site.js`: mobile navigation.
- Artwork is inline SVG. No package dependencies, build command, or backend is required.

### Add an article

1. Copy an existing article HTML file in `blog/` to a new descriptive filename.
2. Update its title, meta description, Open Graph tags, canonical URL, topic, reading time, article content and sources.
3. Add a linked card to `blog/index.html`; add or replace a featured card in `index.html` if desired.
4. Update related article links where useful. Keep links relative so the pages also work under a GitHub Pages project URL.
5. Keep the editorial draft label until the article is reviewed. When ready, remove the label from the article and its cards, and add a publication date or byline as appropriate.

## Deployment

GitHub Pages serves the repository as a static site. Commit and push changes to the configured publishing branch. The canonical domain is `https://stateofmachines.com/`. Preserve the existing custom domain and DNS configuration when editing the site.

The original ChatGPT Site is separate from this repository.
