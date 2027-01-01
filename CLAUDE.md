# rassssd.github.io

Personal academic site, built by GitHub Pages (Jekyll 3, kramdown, theme minima). No local Jekyll here: changes are verified on the live site after pushing to `main`. See `ROADMAP.md` for history and known issues.

kramdown, not Pandoc: no `:::` fenced divs. Use plain HTML tags for layout.

## Adding or editing a research project

Do not edit `pages/research.md` by hand for this. Each project is one file in `_research/`:

1. Copy `_research/_TEMPLATE.md.txt` to `_research/<short-name>.md` (the `.md` ending is required).
2. Fill in the front matter. `section` is `working` or `older`. Order within a section is by `started` (newest first), so use it to control position.
3. The body below the front matter is the description shown on the card (Markdown). Keep it to one or two sentences, about two lines; it can be left empty.
4. Put the figure in `resources/images/` and PDFs in `resources/papers/`, and point `image` / `pdf` / `links` at them. Files placed inside `_research/` are not published.

Rendering: `pages/research.md` loops over `site.research` per section and calls `_includes/paper.html` for each card. Card styles are the `.paper*` rules in `assets/css/styles.css`. The collection is declared in `_config.yml` with `output: false`, so projects get no pages of their own.

## Site-wide settings

`_config.yml` holds the site `description` and `preview_image`, used by the link-preview (Open Graph) tags in `_layouts/default.html`; a page can override the description with its own `description:` front matter. The tab icon is `favicon.ico` plus `images/favicon-32.png` and `images/apple-touch-icon.png` ("RD" in white on navy #1a365d).

## Layout

The site column is 800px. A page with `wide: true` in its front matter (currently only `pages/research.md`) gets 1040px, nav included, via `body.wide` in `assets/css/styles.css`. Research cards show only badge, title, co-authors (`coauthors`, shown as "with ..."; never list Rasmus himself), year, the short description and link chips. The abstract and figure sit in one fold-out panel (abstract beside figure, 45/55, stacked under 700px). Only add a figure when it shows a real result. Buttons are small lowercase outline chips (styled after marcobellifemine.com); the abstract panel opens via a hidden checkbox + label, no JavaScript. The homepage's "Current work" list is generated from the `working` projects and links to each card's anchor (`#<file name>`). Figures look best exported at about 3:2.
