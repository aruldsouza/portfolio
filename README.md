# Arul D Souza J — Portfolio

A single-page, fully responsive developer portfolio in a black / white / gray palette.

## Run it

Just open `index.html` in any browser. No build step, no dependencies to install.

## Files

```
portfolio/
├── index.html      All page content
├── css/style.css   Styles, palette variables, responsive rules
├── js/main.js      Scroll reveal, sticky nav, mobile menu, active-link tracking
└── README.md
```

## What's included

- Smooth scrolling between sections with sticky-header offset
- Fade-and-rise reveal animations as sections enter view
- Nav link highlights the section you're currently reading
- Hamburger menu below 860px
- Responsive down to 320px
- Keyboard focus outlines, skip-to-content link, `prefers-reduced-motion` respected
- Print stylesheet, so the page prints cleanly as a resume-style document

## Editing

**Colors** — all defined at the top of `css/style.css` under `:root`. Change `--ink`,
`--paper`, and the `--gray-*` values to reshade the whole site.

**Content** — everything lives in `index.html`, split into commented sections
(HERO, ABOUT, SKILLS, WORK, EXPERIENCE, EDUCATION, CONTACT).

**Adding a project** — copy an entire `<article class="project">` block, bump the
`project-index` number, and swap in the new details.

**Fonts** — Archivo (display) and JetBrains Mono (labels/data), loaded from Google Fonts
in the `<head>`.

## Deploying

Drag the folder into Netlify or Vercel, or push to a GitHub repo named
`aruldsouza.github.io` and enable GitHub Pages. It's static, so it works anywhere.

## Before you publish

- Add a real favicon
- Add an `og:image` meta tag for link previews
- Consider hosting a PDF of the resume and linking it from the hero
