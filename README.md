# garrettmichae1.github.io

The personal portfolio of Garrett Woodside, live at **[garrettmichae1.github.io](https://garrettmichae1.github.io)**.

A small static site with no framework and no build step: hand written HTML and CSS, two Google Fonts (Bricolage Grotesque and Newsreader), and app icons pulled from the real projects. It is responsive down to phone width, respects reduced motion settings, and keeps keyboard focus visible.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Structure

| Path | Purpose |
| --- | --- |
| `index.html` | The portfolio, with styles inline |
| `services.html` | Click-through slide deck of AI services for businesses (slides in `assets/services/`) |
| `assets/` | App icons for Edsger, Caffeine Curfew, Imagine, Find 9, and lilC, plus `Garrett-Woodside-Resume.pdf` and the services brochure `Garrett-Woodside-AI-Services.pdf` |
