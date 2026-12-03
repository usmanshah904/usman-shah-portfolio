# PROJECT_CONTEXT.md: handover for a new Claude Code session

Written on 2026-12-03 for the move to a new laptop (updated the same day after the README rewrite and cleanup in §16). It summarises the whole history of this
project (October–November 2026) and the state of the code as checked on that date.

**Read this first, then `plan.md`.** `plan.md` is the project's standing rulebook (loaded
automatically through `CLAUDE.md`, which contains only `@plan.md`). This file adds the history,
the reasons behind decisions, what was tried and failed, what is still pending, and how to set up
a new machine. Where the two overlap they agree. If they ever disagree, the code is the source of
truth, then `plan.md`.

Status words used below:
- **Done (verified):** checked in the code or on the live site on 2026-12-03.
- **Done (reported):** completed in an earlier session but not re-checked on 2026-12-03.
- **Pending:** discussed but not implemented.
- **Declined:** offered and the owner said no or chose otherwise.

---

## 1. Project overview

| | |
| --- | --- |
| Owner | **Usman Shah**, Gen AI Engineer (currently at Mosaic AI) and Web Developer |
| What | One-page personal portfolio website |
| Live URL | **https://usmanshah.dev** (also served at `usman-shah-portfolio.vercel.app`; do not share that one) |
| Audience | Recruiters and freelance clients |
| Goals | Fast, professional, readable on phones; Gen AI engineering first, web development second; show real work (real screenshots, diagrams, GitHub repos), never invented content |
| Repo | https://github.com/usmanshah904/usman-shah-portfolio (public, branch `main`) |
| Local path (old laptop) | `C:\Users\hp\Desktop\Portfolio` |
| Git identity | `Usman Shah <sssusmanshah@gmail.com>` |
| First commit | 2026-10-14; 38 commits by 2026-12-03; last commit `ee4ba58` (2026-11-06) |
| State on 2026-12-03 | `main` clean, in sync with `origin/main`, build passes, live site matches the last commit |

The owner communicates briefly, often with annotated screenshots, and expects quick iteration. He
likes to **see changes in the local preview before they are published** (see §9).

---

## 2. Features (all done and live unless marked)

Page sections, top to bottom (order in `src/App.tsx`):

1. **Nav** (`Nav.tsx`): logo + name, links About · Projects · Services · Skills · Experience ·
   Contact with a drawn underline on hover, and a "Let's connect" pill button. Not sticky: it is
   positioned over the hero and scrolls away. Under 960px the links collapse into a menu button
   with an ink drop-down (Escape closes it). The CTA is hidden under 440px.
2. **Hero** (`Hero.tsx`):
   - **Left column:** the headline "Gen AI Engineer / & Web Developer" (second line in sage), the
     intro paragraph, the **GitHub Profile** and **View resume** buttons (equal width), and
     email, LinkedIn and WhatsApp icon links.
   - **Right column:** a showcase of **real project outputs** (A2A agent traces, the guardrail
     report, the task-manager dashboard). It cycles every 5 s, pauses on hover or focus, has
     clickable tabs "Traces / Report / Dashboard" with a progress fill, and a caption linking to
     `#projects`.
3. **Tech strip** (`TechStrip.tsx`): a slim ink band with an endless marquee of technology
   names (14px, small light-sage dots). It pauses on hover and wraps statically under reduced
   motion.
4. **About** (`About.tsx`): the heading "The craft behind the code", the about paragraph
   (justified), and four fact boxes (Focus, Works mostly in, Builds, Cares about). On hover a box
   turns sage with white text. Fact text is left-aligned.
5. **Projects** (`Projects.tsx` + `ProjectMedia.tsx`): heading "Things I've built", filter tabs
   **All / Gen AI / Software / Web** with counts, and **case-study rows** with media and text
   alternating sides.
   - **Media column:** tabs between the real output and a recoloured architecture diagram. Tall
     reports and live websites scroll inside the frame on hover. Web projects show a browser
     frame with the domain.
   - **Text column:** Challenge, What I built (bullets), Stack (tags), Output, then a **View on
     GitHub** button (or **Visit site** for the web projects).
   - **On phones and tablets (≤900px)** the order is title → text → media → button.
6. **Services** (`Services.tsx`): ink section, "What I can help with". Two columns (Gen AI, Web
   Development) of three services each, as large text rows. On hover a row turns sage.
7. **Skills** (`Skills.tsx`): "Tools and technologies". Six panels, each with a title, a tool
   count and pills. Gen AI and Web Development sit side by side on top; the other four panels sit
   below them. On hover a panel gets a sage outline. Phones keep the panels, slightly tighter.
8. **Experience** (`Experience.tsx`): "Where I've worked". A timeline with the dates and location
   on the left (location directly under the date, right-aligned), a rail, and cards.
   - The rail **fills with sage as you scroll** (`--progress`).
   - When the fill reaches a role, its marker pops and fills, and its dates turn sage.
   - The current role's marker pulses.
9. **Contact** (`Contact.tsx` + `ContactForm.tsx`): sage section, "Let's work together", and
   three channel cards (Email, WhatsApp, LinkedIn). On hover a card fills completely with sage,
   including the icon circle, and its icon and text turn white. Beside them is the contact form.
   - **Form fields:** Name, Email, optional Topic select, Message, plus a hidden honeypot.
   - **Validation:** inline, per field.
   - **Sending:** through **Web3Forms**, falling back to a `mailto:` link if no key is set.
   - **States:** success, mailto and error messages.
10. **Footer** (`Footer.tsx`): ink.
    - **Brand column:** logo (light variant) and justified tagline, with social icons for email,
      LinkedIn, GitHub and WhatsApp.
    - **Link columns:** Navigate, Services, Connect.
    - **Bottom bar:** © 2026 Usman Shah and "Back to top".

Cross-cutting:
- **Build-time prerender:** the whole page is rendered to static HTML at build time, then React
  hydrates it.
- **Motion:** staggered reveal-on-scroll entrances; everything respects `prefers-reduced-motion`.
- **Resume:** a PDF at `/Usman_Resume.pdf`, opened by the View resume buttons.
- **Security and caching:** headers set in `vercel.json` (see §6).
- **SEO:** title, meta description, canonical URL, Open Graph tags, `robots.txt` and
  `sitemap.xml`. Google Search Console is verified and the sitemap is submitted (reported).

---

## 3. Technology stack

| Area | Choice |
| --- | --- |
| Framework | React **19.3**, TypeScript (`typescript` ^7.0.2), Vite **8.3** with `@vitejs/plugin-react` ^6.1.2 |
| Styling | Plain **CSS Modules** (one `.module.css` per component) plus `src/styles/global.css`. No UI or CSS libraries, no Tailwind |
| Runtime deps | **Only `react` and `react-dom`.** Keep it that way unless the owner asks (GSAP was offered and declined in favour of CSS) |
| Font | **Montserrat** variable (latin subset), self-hosted `public/fonts/montserrat-latin.woff2` with OFL licence, preloaded in `index.html` |
| Rendering | Static prerender at build (`src/entry-server.tsx` + `scripts/prerender.mjs`), `hydrateRoot` in production, `createRoot` in dev (`src/main.tsx`) |
| Hosting | **Vercel Hobby** (free), project `usman-shah-portfolio`, auto-deploys every push to GitHub `main` (about 30–60 s) |
| Domain | `usmanshah.dev` at **Porkbun** (renews 2027-10-14). DNS: A `@` → Vercel, CNAME `www` → Vercel; `www` and `http` 308-redirect to `https://usmanshah.dev` |
| Contact | **Web3Forms** (`https://api.web3forms.com/submit`), access key in `src/data/content.ts` (public by design), delivers to sssusmanshah@gmail.com |
| Node | `engines: >=20.11` (the prerender script uses `import.meta.dirname`); the old laptop used Node **v24.20.0**, npm 11.19.0 |
| Database / API | **None.** Static site. The only network call is the contact form POST to Web3Forms |

`package.json` scripts:
```
dev      vite
build    tsc --noEmit && vite build && vite build --ssr src/entry-server.tsx --outDir dist-ssr && node scripts/prerender.mjs
preview  vite preview
```
There is no test suite, no linter config and no CI workflow in this repo (Vercel builds on push).

---

## 4. Folder structure (tracked files)

```
Portfolio/
├── CLAUDE.md                 # contains only "@plan.md"
├── plan.md                   # the standing project rules (design + content + process), keep updated
├── PROJECT_CONTEXT.md        # this handover
├── README.md                 # human-facing overview (rewritten 2026-12-03)
├── index.html                # title, meta, OG, canonical, font preload, color-scheme only light, noscript CSS, <!--app--> placeholder
├── package.json / package-lock.json
├── tsconfig.json             # strict, noUnusedLocals/Parameters, moduleResolution bundler, noEmit
├── vite.config.ts            # just the React plugin
├── vercel.json               # security headers + cache headers (see §6)
├── .gitattributes            # * text=auto eol=lf (Windows shows CRLF→LF warnings on commit; harmless)
├── .gitignore                # node_modules, dist, dist-ssr, *.log, .DS_Store, .claude, .taste-skill/
├── scripts/prerender.mjs     # replaces <!--app--> in dist/index.html with renderToString output, deletes dist-ssr
├── public/
│   ├── Usman_Resume.pdf      # the resume served by the site (see §8)
│   ├── favicon.svg           # same drawing as Logo.tsx
│   ├── robots.txt            # Allow all + sitemap link
│   ├── sitemap.xml           # single URL, <lastmod>2026-11-06</lastmod>
│   ├── fonts/montserrat-latin.woff2, fonts/OFL-Montserrat.txt
│   └── projects/             # real project media
│       ├── a2a-traces.webp (+ -640.webp)            ADK web UI trace screenshot (Task 6 repo)
│       ├── guardrails-blocked.webp (+ -640.webp)     HTML report, blocked run (Task 3 repo)
│       ├── guardrails-released.webp (+ -640.webp)    HTML report, released run
│       ├── task-dashboard.webp (+ -640.webp)         task manager dashboard (Task 5 repo)
│       ├── arch-a2a.svg / arch-guardrails.svg / arch-memory.svg / arch-spec.svg
│       │                                             animated SMIL architecture diagrams from each repo's docs/, recoloured to ink/sage
│       ├── vnetrix.webp       (720×1650)             full-page screenshot of vnetrix.com
│       └── usmananees.webp    (720×780)              full-page screenshot of usmananees.com (cropped above YouTube embeds)
└── src/
    ├── main.tsx              # imports global.css FIRST, then App; hydrateRoot if prerendered HTML exists
    ├── entry-server.tsx      # render() → renderToString(<App/>) for the prerender
    ├── App.tsx               # section order + project filter state
    ├── styles/global.css     # tokens, base, section grounds, .btn, .tag, .link-line, .reveal/.stagger, .justify, reduced motion
    ├── data/content.ts       # ALL text and data (see §5)
    └── components/
        ├── Nav.tsx / .module.css
        ├── Hero.tsx / .module.css           # showcase array is defined inside Hero.tsx (not content.ts)
        ├── TechStrip.tsx / .module.css
        ├── About.tsx / .module.css
        ├── Projects.tsx / .module.css       # Projects + ProjectRow (own useReveal per row)
        ├── ProjectMedia.tsx / .module.css   # media tabs, browser chrome for sites, srcset
        ├── imageSet.ts                      # srcSetFor(src, width): 640w + 1280w for 1280-wide webp
        ├── Services.tsx / .module.css
        ├── Skills.tsx / .module.css
        ├── Experience.tsx / .module.css     # scroll-linked rail (--progress) + reached state
        ├── Contact.tsx / .module.css
        ├── ContactForm.tsx / .module.css    # validation, Web3Forms fetch, mailto fallback, honeypot
        ├── Footer.tsx / .module.css
        ├── Section.tsx                      # Section wrapper + useReveal hook
        ├── Button.tsx                       # ButtonLink (the one button style)
        ├── Logo.tsx                         # SVG logo, `light` prop for ink backgrounds
        └── Icon.tsx                         # hand-drawn 24×24 stroke icons: mail, linkedin, whatsapp, github, arrowRight, arrowUpRight, file, send, check, alert, menu, close, mapPin (only the ones in use)
```

Local-only, not in git:
- `.claude/launch.json`: dev server configurations for Claude's preview tool:
  - `dev`: port 5173
  - `preview`: port 4173
  - `preview-lan`: port 4174
  - `task5`: points at `E:/Mosaic Training/Task 5/task-manager`, port 5175; machine-specific, fix
    or delete on the new laptop
- `.taste-skill/`: screenshots from the design checker.
- `dist/`: build output.
- `node_modules/`.

---

## 5. Architecture and implementation details

### Content model (`src/data/content.ts`)
All visible text lives here. Exports:
- `profile`: name, role, email, phone, WhatsApp URL, LinkedIn, GitHub `https://github.com/usmanshah904`, resume path.
- `navLinks`: 6 anchors, in the same order as the sections.
- `hero`: `headline`, `subtext`.
- `techStrip`: the strip's technology names.
- `sections`: `title` (and `intro` for Services and Projects) per section.
- `about` and `aboutFacts`.
- `services`: 2 groups × 3 services (`title`, `text`).
- `ProjectMedia` and `Project` interfaces, `githubNote`, and `projects` (6 entries, see below).
- `skills`: 6 groups.
- `experience`: 2 roles (`role`, `org`, `period`, `location`, `text`, `current`, `tags`).
- `contact`, `contactForm` (Web3Forms key, topics, status messages), `footer`.

Projects (in this order; the filter tabs and counts come from `category`):

| Title | Category | Media tabs | Link |
| --- | --- | --- | --- |
| Multi-Agent System with Google ADK and A2A | genai | Agent traces, Architecture | github `adk-a2a-multi-agent` |
| AI Agent with Reflection and Guardrails | genai | Blocked report, Released report, Architecture | github `reflection-guardrails-agent` |
| Spec-Driven Smart Task Manager | software | Dashboard, Architecture | github `spec-driven-task-manager` |
| Self-Improving Agent with Persistent Memory | genai | Architecture only (terminal project, no dashboard) | github `self-improving-memory-agent` |
| Vnetrix | web | Live site | https://vnetrix.com |
| Usman Anees | web | Live site | https://usmananees.com |

Each project has `challenge`, `built[]`, `stack[]`, `output`, `media[]` (`kind`: `shot` |
`diagram` | `site`), and `github` and/or `url`. The owner approved all project text. The Challenge
lines are written from a **neutral, problem-first** point of view.

**Word joiners:** hyphenated words in prose carry a word joiner written as `-\u2060` (for example
`LLM-\u2060powered`, `multi-\u2060agent`, `On-\u2060Page`, `high-\u2060performance`) so browsers
never break them at line ends. Keep this when editing those words. URLs and ids must not get it.

### Rendering and hydration
- `npm run build` runs `tsc`, then the client build, then the SSR build of `entry-server.tsx`, then
  `prerender.mjs`, which writes the HTML into `dist/index.html` at `<!--app-->`.
- Components must render identically on server and client. **Never read `window`, `document` or
  `matchMedia` during render**; do it in effects (Hero's timer, Experience's scroll code and
  `useReveal` all do this).
- `useReveal` (`Section.tsx`) keeps its stage in **React state** (0 → `is-visible` →
  `is-settled` after 1.6 s) using an IntersectionObserver. An earlier version toggled `classList`
  directly, which made re-renders hide sections again (fixed).
- React 19 adds a `<link rel="preload" as="image" … fetchPriority="high">` for the first hero
  image inside `#root`. That is expected.

### Styling system (`src/styles/global.css`)
- **Tokens:**
  - grounds: `--bg #eef0ea`, `--surface #f7f8f4`, `--surface-sage #dce2d8`, `--ink-bg #1c2321`
  - text: `--ink #1c2321`, `--muted #48524d`, `--on-ink #eef0ea`, `--on-ink-muted #b9c3bc`
  - accent: `--sage #3f6b55`, `--sage-deep #2f5442`, `--sage-light #9fc3ae`
  - shape: `--radius 18px`, `--radius-sm 12px`
  - easing: `--ease cubic-bezier(.2,.7,.1,1)`, `--ease-in-out`
  - layout: `--max-w 1200px`, `--nav-h 72px`
- **Section grounds:** `.ground-bg`, `.ground-surface`, `.ground-sage`, `.ground-ink`. Sections
  are separated by ground tone, never by lines or shadows.
- **`.btn`**, the one button (rendered by `ButtonLink`): an outline pill with an ink arrow badge
  (`.btn-badge`). On hover or focus, sage sweeps across left to right (`::before` scaleX), the text
  turns light, the badge turns sage and the arrow scales 1.3 with a little bounce. On `.ground-ink`
  it inverts.
- **`.link-line`:** an underline drawn with `::after` that scales in.
- **`.reveal` / `.stagger`:** entrance classes, triggered by `is-visible`. Stagger order comes
  from `--d` and `--i`.
- **Justified text:**
  - `p, dd, li` are justified with `hyphens: none` everywhere.
  - On phones (≤600px) they are left-aligned, **except `p.justify`**: the hero intro, About
    paragraph, Services text, Experience text and footer tagline. Those stay justified at 14px
    with `text-justify: inter-character`, which keeps word gaps under 10px.
  - Headings are always left-aligned.
- **`.section`** has `content-visibility: auto; contain-intrinsic-size: auto 1200px` (performance;
  the nav anchors were tested and land correctly).
- **Rules:**
  - every padding, margin and gap is a **multiple of 4px**
  - **font weights 400–600 only**
  - no negative letter-spacing
  - text 12px minimum

### Notable component logic
- **Hero showcase:** `showcase` is a local array in `Hero.tsx`. There is one `setTimeout` per
  slide (`SLIDE_MS = 5000`), paused on hover or focus and skipped under reduced motion. The first
  image is eager with `fetchPriority="high"`; the others are lazy. Images crossfade with opacity
  only (a 6 s zoom was removed for performance).
- **ProjectMedia:** stacked `<img>`s crossfade. `kind: 'site'` images scroll on hover with a
  `pageScroll` keyframe using `translateY(calc(-100% + 100cqh))`, which is why `.view` has
  `container-type: size`. All images are lazy with `srcSet` from `srcSetFor()`.
- **Projects mobile order:** under 900px, `.body { display: contents }` and CSS `order` place
  title → details → media → actions.
- **Experience:**
  - The rail is a pale track (`::before`) plus a sage fill (`::after`) scaled by `--progress`.
  - `--progress` is computed on scroll (rAF-throttled, first measurement deferred to rAF).
  - `reached` holds how many roles the fill has passed; reached roles get the pop, the filled
    marker and sage dates.
  - Under reduced motion the progress is fully filled.
- **ContactForm:**
  - Fields are validated on blur and submit, with errors linked by `aria-describedby`.
  - A honeypot `botcheck` checkbox catches bots.
  - With a key it POSTs JSON to Web3Forms; without one it builds a `mailto:` URL.
  - The status messages come from `contactForm` in content.

### Security (`vercel.json`, every route)
- **Content-Security-Policy:**
  `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; connect-src 'self' https://api.web3forms.com; form-action 'self'; frame-ancestors 'none'; base-uri 'self'; object-src 'none'; upgrade-insecure-requests`.
  `'unsafe-inline'` in `style-src` is needed for React style attributes and the noscript style.
  **Any new external service** (analytics, embeds, fonts, another form endpoint) must be added to
  the CSP or it will be blocked.
- **Other headers:** X-Content-Type-Options nosniff, X-Frame-Options DENY, Referrer-Policy
  strict-origin-when-cross-origin, Permissions-Policy (camera, microphone, geolocation, payment
  and usb all off), HSTS `max-age=63072000; includeSubDomains`.
- **No `Cross-Origin-Opener-Policy`.** It was added once, broke Lighthouse's mobile trace
  (`NO_NAVSTART`), and was removed.
- **Caching:** `/assets/*` and `/fonts/*` 1 year immutable; `/projects/*` 1 week with
  stale-while-revalidate.

---

## 6. Completed work, in order (chronological summary)

1. **First build (2026-10-14/15):** Vite + React + TS portfolio, Vercel deploy, custom domain,
   Web3Forms, sitemap and robots, Search Console (reported).
2. **Many design iterations on the first design:**
   - light only, Outfit font, compact sizes, logo option 2
   - no location in the hero, non-sticky nav, "Let's connect" CTA
   - content polish, "Mosaic AI" shown under the current role
3. **Publishing four training projects to GitHub** (from `E:\Mosaic Training\Task 6/3/4/5`). Each
   got:
   - code polish, offline tests, GitHub Actions CI, a README with badges and an MIT licence
   - a privacy check
   - an animated SMIL architecture diagram and a recorded demo (GIF + WebP)
   - its portfolio card linked to GitHub

   Task 5 was also upgraded into a dashboard: priorities, due dates, categories, charts, sample
   data and a theme toggle, with 43 tests. All four repos are public and CI-green (verified
   2026-12-03).
4. **Website project cards:** real full-page screenshots of the two client sites that scroll on
   hover.
5. **Hero:** "Get in touch" replaced by **GitHub Profile**; a GitHub icon added to the footer.
6. **Full redesign (2026-10-29), approved option by option:**
   - **Palette and font:** ink and sage, with Montserrat.
   - **Buttons:** the pill button with a sage sweep (exact behaviour chosen by the owner).
   - **Projects:** moved right after About, as case-study rows with media tabs and approved texts.
   - **Hero:** the real-output showcase.
   - **Removed:** gradients, glows, monospace, 01–06 numbering and uppercase labels.
7. **Owner-requested refinements:**
   - smaller type: hero 56px, section headings 38px, project titles 24px, body 15px
   - About heading "The craft behind the code"; Projects heading "Things I've built"
   - Skills in ordered panels; Experience scroll-filled timeline
   - justified text without hyphenation; no negative spacing
   - several mobile layout fixes; equal-width hero buttons
8. **Speed and security (2026-11-02):**
   - 640px image variants, high-priority hero image
   - removed the 6 s zoom, `content-visibility`
   - rAF-deferred measurements, security headers
9. **Resume** (`public/Usman_Resume.pdf`), changed in place in the PDF:
   - added a "LinkedIn | Portfolio: usmanshah.dev | GitHub" line with links
   - made email and phone clickable
   - replaced the task-manager "20/20 tests" bullet with a dashboard bullet (the owner asked for
     **no test counts anywhere** on the resume)
   - added clickable "(GitHub)" after each AI project title; made vnetrix.com and usmananees.com
     clickable
10. **unslop audit (2026-11-06):** items 1–7 applied:
    - weights capped at 600
    - no trailing period, no "seamless", no "!"
    - 4px spacing grid
    - hover is colour only
    - project media rise in one direction

    Follow-ups the owner asked for after reviewing in the preview:
    - Experience location under the date
    - all-green contact hover with matching icon circle
    - hero showcase beside the headline, with more top space
    - About boxes left-aligned with white labels on hover
11. **Final speed test, live (2026-11-06):** desktop 100/100/100/100 (LCP 0.5 s); mobile
    performance 95/99/98 with 100 for the rest (LCP 1.8–2.1 s, CLS 0).

---

## 7. Important decisions and why (do not undo without the owner)

| Decision | Reason |
| --- | --- |
| **Light design only**, `color-scheme: only light` | Owner removed dark mode early; it must stay light even when a phone is in dark mode |
| **Montserrat only**, self-hosted | The owner chose it and wants a sharp-apex "A". Space Grotesk and Sora were rejected (cut "A"). Outfit was used before the redesign. Self-hosted to avoid a Google Fonts round trip |
| **Weights ≤600** | unslop audit: 700–900 headings read as an AI template; owner approved |
| **Ink and sage palette** | Owner picked "2 · Ink and sage" from many options (palettes were shown as live previews) |
| **One button style**: outline pill, sage sweep, arrow grows (no rotation, no upward move) | Owner specified this exactly after previews |
| **Projects after About, case-study rows** | Owner wanted projects to get the most attention and detail |
| **Challenge text, neutral POV** | Owner asked about the POV and approved neutral, problem-first |
| **Real outputs only, no live demos** | The ADK web UI and agents use his API keys; recorded demos stay on GitHub |
| **No location in hero/about/contact** | Location only under Experience dates ("Remote, USA", "Islamabad, Pakistan") |
| **Never describe Mosaic AI's product or internal projects** | Employer confidentiality; the company name is shown at his request |
| **No prompt-engineering service** | Owner's choice |
| **No invented content** | No fake metrics, clients, testimonials or links |
| **Justified text, no hyphenation** | Owner's explicit preference; phone gaps solved with inter-character justification |
| **Nav not sticky, "Let's connect" CTA** | Owner's choice |
| **No large faded footer wordmark** | Removed on request |
| **No GSAP or other libraries** | Plain CSS and IntersectionObserver keep the page light |
| **Tech strip keeps scrolling; buttons stay pills** | unslop items 8 and 9 were offered and declined |
| **Offer options before adding content** | Owner wants to choose wording himself; explain technical steps in plain language |

---

## 8. The resume PDF

- Served file: `public/Usman_Resume.pdf` (about 165 KB, 2 pages). On the old laptop it is
  identical to `C:\Users\hp\Desktop\Usman_Resume.pdf` (the owner renamed the final file to that).
- The original was generated by Chromium from HTML. **The HTML source was never available.** The
  2026-11-02 edits were made directly in the PDF with Python **PyMuPDF**: old text redacted, new
  text inserted in **Carlito** (Regular and Bold downloaded from `google/fonts`, OFL), links added
  as annotations, fonts subset. The scripts lived in a temporary folder and are not in the repo.
- Contents (verified 2026-12-03 by text extraction during the edit session):
  - **Page 1:** header with LinkedIn | Portfolio | GitHub; summary; skills; experience.
  - **Page 2:**
    - AI & Agent projects with "(GitHub)" links: Multi-Agent; Agentic Analysis Tool with Reflection
      and Governance Guardrails; Spec-Driven Smart Task Manager
    - web projects: Vnetrix, Usman Anees
    - education, certifications, languages
  - No test counts anywhere.
- To update it later: get the new PDF from the owner and replace `public/Usman_Resume.pdf` (same
  name). Small edits can be done in the PDF the same way, which keeps the design identical.

---

## 9. Working process and conventions

- **Content edits go in `src/data/content.ts`.** Each component has one CSS Module; use the tokens
  from `global.css`; no inline colours.
- **Owner's review flow:**
  1. Build, then run the local preview (`npm run build`, then `npm run preview`, on port 4173).
  2. Check desktop and phone width (375 and 390px), with no horizontal scroll.
  3. Commit locally.
  4. **Wait for "publish it" / "push it"**, then `git push origin main`.
  5. Verify live with curl (grep the new text or the new CSS asset).

  He often reviews with annotated screenshots of the preview.
- **Commit messages:** imperative subject; end every commit with the co-author line the session
  asks for (it has been `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`).
- **Checks after big changes:**
  - **Design checker:**
    `node ~/.claude/skills/taste-skill/scripts/inspect.mjs http://localhost:4173/`. It saves
    screenshots in `.taste-skill/inspect/`. Currently **2 FAIL** that the owner accepted:
    - focal-point (he asked for the smaller hero headline)
    - shadow (the 2px divider under Skills panel heads, drawn with `box-shadow`)
  - **Lighthouse:** `npx lighthouse https://usmanshah.dev/ --chrome-flags="--headless=new"` and
    `--preset=desktop`. Run mobile 2–3 times, because mobile scores vary.
  - **Update `public/sitemap.xml` `<lastmod>`** after significant content changes.
- **Do not send test messages through the contact form** without asking the owner first.
- **Windows shell notes** (old laptop: Windows 10, Git Bash and PowerShell):
  - Bash heredocs that contain apostrophes or backticks failed several times. Write scripts with
    the Write tool and run them.
  - CRLF→LF warnings on commit are harmless.
  - Use `python -I` to run Python scripts.

---

## 10. Pending tasks, known issues and loose ends

Pending, not implemented (verified absent on 2026-12-03):
1. **The Self-Improving Agent with Persistent Memory is not on the resume.** It is on the site and
   GitHub. Adding it as a fourth AI project was offered, not answered.
2. **GitHub topics:**
   - `reflection-guardrails-agent` and `self-improving-memory-agent` lack the suggested `claude`
     topic.
   - The `usman-shah-portfolio` repo has a description but **no topics**.

   The owner adds these himself on GitHub; they were only suggested.
3. **No social share image.** `index.html` has no `og:image` (Twitter card is `summary`). Not
   discussed with the owner; a possible improvement.

Known limitations (accepted):
- **iPhone Safari** does not support `text-justify: inter-character`, so justified phone text can
  show wider word gaps there.
- **The design checker's 2 FAILs** (see §9) are the owner's choices.
- **Project screenshots are snapshots** from Oct and Nov 2026. Re-capture them if the live
  websites or projects change. For the client sites:
  - capture with headless Chrome at 1440px
  - for Vnetrix, hide the cookie banner with CSS rather than accepting it
  - crop Usman Anees above its YouTube embeds, which render black headless
  - resize to 720px wide WebP at quality 72
- **Web3Forms delivery** was reported working in an early session. It has not been re-tested
  since (the owner must approve any test message).

Declined or chosen otherwise (do not redo unless asked):
- unslop item 8: stop the tech strip marquee.
- unslop item 9: less pill-shaped tags and tabs.
- A theme toggle or dark mode for the portfolio. Dark mode exists only in the Task 5 app.
- GSAP.

---

## 11. Immediate next steps (when work resumes)

No task was in progress at handover: everything requested up to 2026-11-06 is live, and the last
request (the speed test) was answered. Sensible first actions on the new laptop:
1. Set up the machine (§12) and run `npm install`, `npm run build` and `npm run preview`. Confirm
   the page matches https://usmanshah.dev.
2. Ask the owner whether to add the memory-agent project to the resume (§10.1).
3. Then continue with whatever he asks, following the review flow in §9.

---

## 12. Setting up the new laptop

1. **Install:** Node 20.11+ (24 was used), Git, and Google Chrome (used by Lighthouse and the
   design checker).
2. **Clone:**
   ```bash
   git clone https://github.com/usmanshah904/usman-shah-portfolio.git
   cd usman-shah-portfolio
   npm install
   ```
3. **Set git identity:** `git config user.name "Usman Shah"` and
   `git config user.email sssusmanshah@gmail.com`. Pushing needs GitHub credentials for
   `usmanshah904` (HTTPS with a credential manager or a token, as on the old laptop).
4. **Run:**
   ```bash
   npm run dev        # http://localhost:5173 (no prerender; createRoot)
   npm run build      # must finish with "Prerendered dist/index.html" and no errors or warnings
   npm run preview    # serves dist/ on http://localhost:4173 (the real, prerendered page)
   ```
5. **Optional: Claude preview tool.** Create `.claude/launch.json` (gitignored) with `dev` (5173)
   and `preview` (4173) entries: `runtimeExecutable: "npm"`, `runtimeArgs: ["run","preview","--","--port","4173","--strictPort"]`.
6. **Claude skills used in this project** (install in `~/.claude/skills/` if you want the same
   checks):
   - **taste-skill:** design-generation checker with `scripts/inspect.mjs`, `lint.mjs` and
     `draw.mjs`. Its original install source is not recorded here.
   - **ui-ux-pro-max:** palette, font and UX search (`scripts/search.py`). Its source is not
     recorded here.
   - **unslop:** from `https://github.com/heydamir/unslop` (copy `skills/unslop`). CC BY 4.0, by
     Damir Sokolovsky.

   The 21st.dev MCP server was installed on the old laptop (env var `API_KEY_21ST`); it is
   optional and not needed for the site.
7. **Python tools (only for image or PDF work):** Python 3.13, Pillow and PyMuPDF were used for:
   - WebP conversion
   - demo GIF and WebP assembly
   - resume edits
8. **Nothing to set up for hosting.** Vercel deploys from GitHub `main`, and the DNS is at Porkbun.
   Access to the Vercel, Porkbun, Web3Forms and Google Search Console dashboards is through the
   owner's own accounts.

---

## 13. Related repositories and folders (outside this repo)

The portfolio links to four public repos. On the old laptop their working copies were under
`E:\Mosaic Training\` (all clean and in sync with GitHub on 2026-12-03):

| Folder | GitHub repo | What it is | Tests and CI |
| --- | --- | --- | --- |
| `Task 6\a2a_research_agents` | `usmanshah904/adk-a2a-multi-agent` | Google ADK summary agent delegating to a remote research agent over A2A (Gemini). Has `.env` with `GOOGLE_API_KEY`, never committed | pytest, CI green |
| `Task 3` | `usmanshah904/reflection-guardrails-agent` | Sales analysis by Claude (via the `claude -p` CLI) with reflection and guardrail gates, audit log and HTML report | 22 tests, CI green |
| `Task 4` | `usmanshah904/self-improving-memory-agent` | Agent with a JSON memory: keyword retrieval, same-category consolidation (Claude via CLI) | 21 tests, CI green |
| `Task 5\task-manager` | `usmanshah904/spec-driven-task-manager` | React + TS spec-driven task manager with dashboard; specs in `Task 5\specs` | 43 Vitest tests, lint and build in CI, green |

Each repo has a README with badges, `docs/architecture.svg` (animated), `docs/demo.gif` and
`docs/demo.webp`, and an MIT licence. They are training projects from the owner's Gen AI program
at Mosaic AI. The repos contain no Mosaic internal content; a privacy check was done before each
push. `E:\Mosaic Training` also holds Task 1, Task 2, daily-report folders and a week report; those
are not part of the portfolio.

---

## 14. Issues encountered and their solutions (for reference)

| Problem | Solution |
| --- | --- |
| Sections disappeared after re-render | `useReveal` moved from `classList` to React state |
| Component styles lost to globals | `global.css` imported **before** `App` in `main.tsx` |
| Hydration mismatches risk | No `window`/`matchMedia` in render; effects only |
| Heading font's "A" looked cut | Measured apex widths; Outfit then, Montserrat now |
| Mobile filter tabs wrapped / scrolled sideways | `flex-wrap: wrap` on `.filters` |
| Footer Services column ran off phone screens | Mobile grid `max-content minmax(0,1fr)` |
| Justified text left big gaps on phones | Left-align on phones except `.justify` prose at 14px with `text-justify: inter-character` (gaps ≤9px measured) |
| Hyphenated words split at line end ("LLM-" / "powered") | Word joiner `\u2060` after the hyphen in `content.ts` |
| Headings stretched when justified | `h1–h4 { text-align: left }` |
| Timeline dates lost right alignment under global justify | `.when` flex column `align-items: flex-end` |
| Mobile Lighthouse 86 | 640px images + srcset, `fetchPriority="high"`, removed 6 s hero zoom (Speed Index 5.7 s → ~3 s), `content-visibility: auto`, rAF-deferred measurements → 95–99 |
| Lighthouse mobile `NO_NAVSTART` errors | Caused by the `Cross-Origin-Opener-Policy` header; removed it |
| PageSpeed Insights API "Quota exceeded" | Run Lighthouse locally with `npx lighthouse@12` |
| Contact icon fade only animated one way | `transition` belongs on `.channelIcon`, not the hover rule |
| PDF text edit font mismatch (Calibri vs Carlito) | Downloaded full Carlito from google/fonts; subset on save (381 KB → 123 KB) |
| Preview pane showed stale page | Reload with a cache-busting query (`/?v=N`) |

---

## 15. What could not be verified when writing this file

- **Web3Forms delivery** and **Google Search Console** status: reported in earlier sessions, not
  re-checked (no dashboard access, and test messages need the owner's approval).
- **Vercel and Porkbun dashboard settings** (redirects, domain renewal date): taken from earlier
  sessions; the live redirects themselves were verified (`www` and `http` return 308 to the apex).
- **Install sources of `taste-skill` and `ui-ux-pro-max`:** both are installed in
  `~/.claude/skills/`, but where they were downloaded from is not recorded.
- **The resume's original HTML source:** never available; only the PDF exists.
- **Lighthouse scores** are from 2026-11-06 and vary between runs.

---

## 16. Update on 2026-12-03 (after this file was first written)

Done in the commit that added this file (verified: build passes; the built page's visible text and
all 30 inline icons are identical to the live site before the change, so visitors see no
difference):
- **`README.md` rewritten** for the current site: run, edit, resume, contact form, structure,
  design summary, speed notes, deploy. It points to `plan.md` and this file.
- **`public/sitemap.xml` `<lastmod>`** set to 2026-11-06, the last real content change.
- **Unused leftovers from the first design removed:**
  - `hero.label` and every `sections.*.label` in `content.ts`
  - the `icon` fields on services and experience entries, and the `IconName` import in
    `content.ts`
  - 12 icon drawings no component used: `phone`, `agent`, `search`, `workflow`, `code`,
    `layout`, `gauge`, `download`, `calendar`, `building`, `chat` and `sparkle` (`Icon.tsx`)
- **`plan.md`:** the "Where things live" table now lists `PROJECT_CONTEXT.md` and `README.md`.
