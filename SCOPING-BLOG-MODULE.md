# SCOPING.md — Content Module for andrewisherwood.com

**Project:** Blog + Case Studies for andrewisherwood.com
**Date:** February 2026
**Status:** Ready for Build
**Priority:** Urgent — Post 1 ("The Spec Is the Prompt") needs to publish before spec density dev begins
**Constraint:** Minimal tooling. One build script. No framework.

---

## 1. Context

andrewisherwood.com is a single `index.html` file served by Netlify. No framework. No build step. No `package.json`. Dark terminal aesthetic: DM Serif Display headings, IBM Plex Mono / Space Grotesk body, orange (#e8643a) accent, scanline overlay, terminal-window chrome.

The site needs two content types:

**Blog posts** — long-form writing about specification density, AI product development, elicitation design, persona testing. 7 posts planned, timed to BirthBuild milestones. Post 1 already drafted.

**Case studies** — deeper write-ups of the work shown on the homepage cards (Suppertime, MAI, Adaptive Coach, BirthBuild). The homepage cards currently link nowhere. Each needs a full page with problem, approach, architecture, outcomes.

Both are the same thing structurally: markdown content with frontmatter, rendered into an HTML shell with nav, footer, OG tags, and structured data. The only differences are URL path, template variant, and a few extra frontmatter fields for case studies (tech stack, metrics).

---

## 2. The Build Script

### 2.1 Why Now (Not Later)

With blog posts AND case studies, you're immediately looking at 5+ content pages. Copy-pasting nav, footer, meta tags, and structured data across all of them is a maintenance nightmare from day one. One typo in the nav and you're editing 6 files.

The script is ~100 lines of Node. One dependency (`marked` for markdown-to-HTML). Adds a `package.json` and a `node build.js` build command to Netlify. That's the only complexity cost. Worth it.

### 2.2 How It Works

```
1. Read all .md files from content/blog/ and content/work/
2. Parse frontmatter (title, date, description, slug, type, etc.)
3. Convert markdown body to HTML via marked
4. Inject into the appropriate template (blog or case study)
5. Write to blog/{slug}/index.html or work/{slug}/index.html
6. Generate blog/index.html (listing page)
7. Generate blog/feed.xml (RSS)
8. Inject latest 3 posts into homepage writing section
```

### 2.3 Content Authoring Flow

```bash
# Write a post
vim content/blog/the-spec-is-the-prompt.md

# Preview locally
node build.js
open blog/the-spec-is-the-prompt/index.html

# Publish
git add . && git commit -m "post: the spec is the prompt" && git push
# Netlify runs build.js automatically, site updates
```

Write markdown. Push. Live.

---

## 3. Content Structure

### 3.1 Directory Layout

```
andrewisherwood.com/
├── index.html                              ← Homepage (manually maintained, except writing section)
├── styles/
│   ├── base.css                            ← Shared: nav, footer, fonts, colours, terminal chrome
│   ├── home.css                            ← Homepage-specific
│   └── content.css                         ← Blog posts + case studies (reading typography)
├── content/                                ← SOURCE markdown (author writes here)
│   ├── blog/
│   │   ├── the-spec-is-the-prompt.md
│   │   └── ...
│   └── work/
│       ├── suppertime.md
│       ├── mai.md
│       ├── adaptive-coach.md
│       └── birthbuild.md
├── templates/
│   ├── blog-post.html                      ← Blog post template
│   ├── case-study.html                     ← Case study template
│   ├── blog-index.html                     ← Blog listing page template
│   └── partials/
│       ├── nav.html                        ← Shared nav
│       └── footer.html                     ← Shared footer
├── blog/                                   ← GENERATED (by build.js)
│   ├── index.html
│   ├── feed.xml
│   └── the-spec-is-the-prompt/
│       ├── index.html
│       └── og.png                          ← Manually created per post
├── work/                                   ← GENERATED (by build.js)
│   ├── suppertime/
│   │   └── index.html
│   └── ...
├── build.js                                ← The build script (~100 lines)
├── package.json                            ← Just `marked`
├── netlify.toml
├── netlify/
│   └── edge-functions/
│       └── chat.js
└── README.md
```

### 3.2 What's Generated vs Manual

| File | Source | Notes |
|------|--------|-------|
| `index.html` | Manual | Homepage. "Latest writing" section updated by hand (or by build.js injecting into a marker comment) |
| `blog/{slug}/index.html` | Generated | From `content/blog/{slug}.md` + `templates/blog-post.html` |
| `work/{slug}/index.html` | Generated | From `content/work/{slug}.md` + `templates/case-study.html` |
| `blog/index.html` | Generated | Listing page from all blog post frontmatter |
| `blog/feed.xml` | Generated | RSS from all blog post frontmatter |
| `blog/{slug}/og.png` | Manual | Created per post (~5 mins each) |
| `styles/*.css` | Manual | Design system |

---

## 4. Frontmatter Schema

### 4.1 Blog Post

```yaml
---
title: "The Spec Is the Prompt"
slug: the-spec-is-the-prompt
date: 2026-02-18
description: "The quality of LLM output is a direct function of specification density."
tags: [ai, specification-density, product]
og_image: og.png
---
```

### 4.2 Case Study

```yaml
---
title: "Suppertime"
slug: suppertime
date: 2026-01-15
description: "A family meal planning app that closes the daily 'what's for dinner?' decision."
tags: [Product, Full-Stack, Shipped]
stack: [Next.js, TypeScript, Supabase, Tailwind, shadcn/ui, Netlify]
metrics:
  - label: "Beta users"
    value: "100"
  - label: "Platform"
    value: "iOS"
status: Shipped
og_image: og.png
---
```

### 4.3 Fields

| Field | Blog | Case Study | Required |
|-------|------|------------|----------|
| title | ✓ | ✓ | Yes |
| slug | ✓ | ✓ | Yes |
| date | ✓ | ✓ | Yes |
| description | ✓ | ✓ | Yes |
| tags | ✓ | ✓ | Yes |
| og_image | ✓ | ✓ | No (fallback to default) |
| stack | — | ✓ | Yes for case studies |
| metrics | — | ✓ | No |
| status | — | ✓ | No (default: "In Progress") |

---

## 5. Templates

### 5.1 Blog Post Template

Terminal window chrome wrapping the content. Title bar reads `cat ~/writing/{slug}.md`. Inside:

- H1 title in DM Serif Display
- Date + reading time in monospace, muted
- Post body in Space Grotesk, 18px, max-width 680px, line-height 1.75
- Subheadings in DM Serif Display
- Code blocks in IBM Plex Mono with dark background
- Blockquotes with accent orange left border
- Links in accent orange

Below terminal window: "← Back to writing" link + optional next/prev nav.

**Structured data:** `@type: BlogPosting` with headline, description, datePublished, author.

**Open Graph:** Full set — og:title, og:description, og:type (article), og:url, og:image, article:published_time, article:author. Twitter card: summary_large_image.

**Canonical URL:** `https://andrewisherwood.com/blog/{slug}/`

### 5.2 Case Study Template

Same terminal chrome, same reading typography. Different header:

- Tag line: `> Product · Full-Stack · Shipped` (monospace, accent orange)
- H1 title
- Description paragraph
- Tech stack tags (bordered pills, monospace)
- Metrics row (value in green mono, label below)
- Then the post body (same styles as blog)

Title bar reads `cat ~/work/{slug}.md`.

**Structured data:** `@type: CreativeWork`.

### 5.3 Shared Partials

**Nav** — same across all pages:
```
AI█    > work    > about    > writing    [get in touch]
```

On blog pages, "writing" gets an active state. On case study pages, "work" gets active. Links use `/#work`, `/#about`, `/blog/`, `/#contact`.

**Footer:**
```
© 2026 Andrew Isherwood · Wimbledon, UK
```

### 5.4 Blog Index Page

```
// WRITING

Writing

18 Feb 2026    The Spec Is the Prompt
               The quality of LLM output is a direct function of specification density.
```

Date in mono muted, title in Space Grotesk white (hover → accent), description below in muted. No cards, no images. Just a list.

---

## 6. CSS Architecture

Extract styles from the current monolithic `index.html`:

```
styles/
├── base.css          ← Reset, fonts, CSS custom properties, nav, footer, terminal chrome, scanline
├── home.css          ← Hero, case study cards, timeline, about, interactive terminal, contact
└── content.css       ← Reading typography, post header, case study header, blog index, post nav
```

**CSS custom properties (in base.css):**

```css
:root {
  --bg: #0a0a0a;
  --bg-terminal: #1a1a2e;
  --text: #a0a0a0;
  --text-bright: #d1d1d1;
  --text-heading: #f5f0eb;
  --accent: #e8643a;
  --green: #3ae87a;
  --mono: 'IBM Plex Mono', monospace;
  --sans: 'Space Grotesk', sans-serif;
  --serif: 'DM Serif Display', serif;
  --content-width: 680px;
  --terminal-width: 800px;
}
```

Homepage loads `base.css` + `home.css`. Content pages load `base.css` + `content.css`.

---

## 7. Homepage Updates

1. **Nav:** Add `> writing` link between `> about` and `[get in touch]`
2. **Latest writing section:** Add between about and terminal sections. Just the 3 most recent post titles with dates. Links to `/blog/`.
3. **Case study cards:** Link each card to `/work/{slug}/`
4. **Footer:** Change "Folkestone" to "Wimbledon"

---

## 8. Case Study Content

Bodies can be skeletal for Phase 1. The important thing is that clicking a card goes somewhere real.

**Suppertime** — the strongest story. 100 beta users, personal pain point, full product arc. Write this one properly.

**MAI** — the most technically interesting. 9 agents, 73.7% token reduction, git worktree hooks. This is the one developer audiences will share.

**Adaptive Coach** — honest about the state. In progress. Show the thinking, the architecture, what's working and what isn't.

**BirthBuild** — the newest and most strategically important. This case study grows as the blog series progresses. Start skeletal, flesh out as spec density and agentic SEO modules ship. Eventually this becomes the richest case study on the site because it has the blog series as supporting evidence.

---

## 9. OG Images

1200×630, terminal aesthetic. Title in DM Serif Display on dark background with terminal chrome. "andrewisherwood.com" in mono at bottom. Manual creation (~5 mins each). Stored alongside each post at `blog/{slug}/og.png` or `work/{slug}/og.png`.

Fallback to `/og-default.png` if not specified.

---

## 10. RSS Feed

Auto-generated at `/blog/feed.xml`. Blog posts only. Added to `<head>` of all pages via the nav partial.

---

## 11. Build Script Dependencies

```json
{
  "name": "andrewisherwood.com",
  "private": true,
  "scripts": {
    "build": "node build.js"
  },
  "dependencies": {
    "marked": "^15.0.0"
  }
}
```

One dependency. Frontmatter parsing is custom (split on `---`, parse key-value pairs). No `gray-matter`, no `front-matter`, no yaml parser. Keep it lean.

### Netlify Config

```toml
[build]
  command = "npm install && node build.js"
  publish = "."
```

---

## 12. Implementation Plan

### Phase 1: Infrastructure
**Effort:** 2-3 hours
- Extract styles from `index.html` into `base.css` + `home.css`
- Create `content.css`
- Create templates (blog-post, case-study, blog-index, partials)
- Write `build.js`
- Create `package.json`
- Update `netlify.toml`
- Update homepage: nav, writing section, card links, footer
- Verify homepage still renders identically after CSS extraction

### Phase 2: Content
**Effort:** 2-3 hours
- Create `content/blog/the-spec-is-the-prompt.md` (paste existing draft)
- Create 4 case study markdown files (Suppertime full, others skeletal)
- Create OG image for Post 1
- Run `build.js`, verify all output
- Test responsive reading experience
- Test OG tags and structured data

### Phase 3: Deploy
**Effort:** 30 mins
- Push to repo
- Verify Netlify build succeeds
- Verify all URLs work
- Verify social sharing previews

**Total: 4.5-6.5 hours**

---

## 13. Launch Checklist

- [ ] `build.js` generates blog posts and case studies from markdown
- [ ] CSS extracted: `base.css` + `home.css` + `content.css`
- [ ] Templates created with shared partials (nav, footer)
- [ ] Nav updated with "writing" link on all pages
- [ ] "Latest writing" section on homepage
- [ ] Case study cards link to `/work/{slug}/`
- [ ] `blog/index.html` listing page generated
- [ ] `blog/the-spec-is-the-prompt/index.html` generated
- [ ] 4 case study pages generated
- [ ] OG image for Post 1
- [ ] Open Graph meta tags correct on all generated pages
- [ ] BlogPosting structured data on posts
- [ ] CreativeWork structured data on case studies
- [ ] RSS feed at `/blog/feed.xml`
- [ ] RSS `<link>` in `<head>` of all pages
- [ ] Footer: Wimbledon not Folkestone
- [ ] Mobile responsive tested (especially reading width/font size)
- [ ] `netlify.toml` build command set
- [ ] `package.json` with `marked`
- [ ] Deployed and live

---

*SCOPING-BLOG-MODULE.md — andrewisherwood.com Content System*
*February 2026*
