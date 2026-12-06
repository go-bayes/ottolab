# OTTO Lab Blog — Authoring Guide

Each blog post lives in its own dated folder inside `blog/`, so its prose, figures, and thumbnail stay together cleanly.

## Creating a new post

1. Copy `blog/_template/` to a new folder named `YYYY-MM-DD-short-slug`, for example:

   ```sh
   cp -r blog/_template blog/2026-12-my-post-title
   ```

   Use the publication date (or original date when back-dating a retrofitted report).

2. Edit `blog/YYYY-MM-DD-short-slug/index.qmd`:
   - Fill in `title`, `description` (1–2 sentences for the blog index and social previews), `author`, and `date` (`YYYY-MM-DD`).
   - Pick **1–3 categories** from the controlled list below.
   - Optionally add a thumbnail image (`image: thumbnail.png` plus `image-alt: "..."`) in the same folder. Posts without an image still render cleanly.
   - Remove `draft: true` (or set `draft: false`) when ready to publish.

3. Preview locally and render the site:

   ```sh
   quarto preview      # live preview in the browser
   quarto render       # builds docs/ for GitHub Pages
   ```

## Controlled categories

Stick to these nine one-word categories so filtering stays useful across the blog:

- `causality`
- `well-being`
- `religion`
- `society`
- `ai`
- `methods`
- `software`
- `policy`
- `evolution`

## Authorship and student-led posts

List the student first in `author:`, with co-authors underneath as needed:

```yaml
author:
  - name: "Student Name"
    affiliation: "OTTO Lab, Te Herenga Waka — Victoria University of Wellington"
    url: "../../team.qmd"
  - name: "Joseph A. Bulbulia"
    orcid: "0000-0002-5861-2056"
    affiliation: "OTTO Lab, Te Herenga Waka — Victoria University of Wellington"
```

## Thumbnails

- Preferred aspect ratio: **16:9** or **3:2** (around 1200×675 px or 1200×800 px), saved as `.webp`, `.png`, or `.jpg` inside the post folder.
- Diagrams, study figures, real photographs, or minimalist Kōwhai-palette graphics match the site best.
- Always include `image-alt` for accessibility.

## Embedding YouTube videos

Use YouTube's privacy-enhanced embed URL (`youtube-nocookie.com`) inside `.video-embed` (already styled at 16:9 in `styles.css`), or Quarto's `{{< video https://www.youtube.com/watch?v=VIDEO_ID >}}` shortcode. Pair video posts with a brief written summary and key links for readers who prefer text.

## Code chunks

`blog/_metadata.yml` sets `freeze: auto`. Posts containing executable R or Python code run once on the author's machine, store their rendered output in `_freeze/`, and will not fail when other lab members rebuild the site without those packages.
