# Usman Shah — Portfolio

The personal portfolio of **Usman Shah, Gen AI Engineer & Web Developer**, live at
**[usmanshah.dev](https://usmanshah.dev)**.

A one-page site built with Vite, React 19, TypeScript and plain CSS Modules, prerendered to static
HTML at build time and hosted on Vercel. Its only runtime dependencies are `react` and `react-dom`.

> **Working on this project with Claude Code?** Read [`plan.md`](plan.md) (the standing design and
> content rules, loaded automatically through `CLAUDE.md`) and
> [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) (full handover: history, decisions, pending work).

## Run it locally

You need [Node.js](https://nodejs.org) 20.11 or newer.

```bash
npm install
npm run dev        # http://localhost:5173 (development, no prerender)
```

To check the production version, which is what visitors get:

```bash
npm run build      # type-check, client build, server build, prerender into dist/
npm run preview    # serve dist/ on http://localhost:4173
```

`npm run build` must finish with `Prerendered dist/index.html` and no errors or warnings.

## Edit the content

All text, links, projects, skills and experience live in one file:

```
src/data/content.ts
```

- **Projects** are case studies: `challenge`, `built` (bullets), `stack`, `output`, `media` (tabs of
  real screenshots or diagrams from `public/projects/`), plus `github` and/or `url`. Add a `url`
  only when a public site exists; it shows a **Visit site** button.
- `category` is `'genai'`, `'software'` or `'web'` and drives the filter tabs.
- Section headings and intros are in `sections`.
- Hyphenated words carry a word joiner (written `-⁠`, for example `LLM-⁠powered`) so they
  never split at line ends. Keep it when editing those words.

The hero's rotating showcase of project outputs is defined in `src/components/Hero.tsx`. The page
title, description and share text are in `index.html`.

## Resume

`public/Usman_Resume.pdf` is opened by the **View resume** buttons. To update it, replace that
file with a new PDF of the same name.

## Contact form

The form sends through [Web3Forms](https://web3forms.com) to `sssusmanshah@gmail.com`. The access
key is in `contactForm.web3formsAccessKey` in `src/data/content.ts`; it is public by design (it can
only send messages to that inbox). If the key is removed, the form falls back to opening the
visitor's email app with the message filled in.

## Project structure

```
index.html                 title, meta and Open Graph tags, font preload, light-only colour scheme
plan.md                    design and content rules for anyone (or any agent) changing the site
PROJECT_CONTEXT.md         full handover: history, decisions, pending work, setup
vercel.json                security headers (CSP and others) and cache rules
public/
  Usman_Resume.pdf         the resume
  projects/                real project screenshots (WebP, with 640px phone versions) and
                           architecture diagrams (SVG) shown in the Projects section
  fonts/                   Montserrat (self-hosted) + OFL licence
  favicon.svg, robots.txt, sitemap.xml
scripts/prerender.mjs      writes the rendered page into dist/index.html after the build
src/
  data/content.ts          all website text and data
  styles/global.css        design tokens (ink and sage), base styles, the button, motion rules
  components/              one component + .module.css per section:
                           Nav, Hero, TechStrip, About, Projects (+ ProjectMedia), Services,
                           Skills, Experience, Contact (+ ContactForm), Footer,
                           plus Button, Section (wrapper + reveal hook), Logo, Icon, imageSet
  main.tsx                 loads global.css first, then hydrates the prerendered page
  entry-server.tsx         server render used by the prerender step
```

## Design in brief

Light design only; ink `#1C2321` and sage `#3F6B55` on soft neutral grounds; one font
(Montserrat, weights 400–600); one pill button style with a sage sweep; spacing on a 4px grid;
real project outputs instead of decoration; subtle motion that respects reduced-motion settings.
The full rules, and the reasons behind them, are in [`plan.md`](plan.md).

## How it stays fast

- The whole page is prerendered to HTML, so content shows before any JavaScript runs.
- Montserrat is self-hosted and preloaded; there is no Google Fonts request.
- Phones get 640px versions of the project screenshots; the first hero image loads with high
  priority, the rest lazily.
- Sections below the hero are laid out only when they come near the screen
  (`content-visibility: auto`).
- Hashed assets and fonts are cached for a year, project images for a week (`vercel.json`).

Lighthouse on the live site (November 2026): desktop 100 in every category; mobile 95–99
performance and 100 for accessibility, best practices and SEO.

## Deploy

Every push to `main` on GitHub
([usmanshah904/usman-shah-portfolio](https://github.com/usmanshah904/usman-shah-portfolio))
deploys automatically on Vercel in about a minute. The domain `usmanshah.dev` (registered at
Porkbun) points to Vercel; `www` and plain `http` redirect to `https://usmanshah.dev`.

After significant content changes, update `<lastmod>` in `public/sitemap.xml`.
