# Grayling Group website: UI/UX redesign

A single-page site for Grayling Group, with regional and office pages, redesigned for consistency, accessibility and motion.

**Live site:** add your GitHub Pages link here

## Pages to view
- Global: `index.html`
- UK regional page: `index.html?region=uk`
- An office page: `index.html?office=grayling-group-paris-france`

## What was done
- **Design system:**
  - one type scale
  - one style each for labels, links and buttons
  - two greys
  - two corner sizes
  - consistent section spacing
- **Accessibility:** contrast fixes, a 13px minimum text size, a pause control for motion, and labels on links that open a new tab.
- **Motion:**
  - scroll-led About and Agencies sections
  - the Group mark travelling into Expertise and filling step by step with a soft edge
  - parallax hero
  - running logo strips
- **New sections:** Awards, plus agency figures that count up.
- **Stage 2:** all 84 office pages filled. Some copy is draft and marked `data-draft` in the code.

Full change log: [docs/CHANGES.md](docs/CHANGES.md). Original audit: [docs/AUDIT.md](docs/AUDIT.md).

## How it's built
`index.html` is self-contained: styles, scripts, data and most images are inside it. There's no build step. Some photos and client logos load from grayling.com.
