# MAISON ÉLYSÉE

> An exclusive residential offering — a 680 m² duplex penthouse & sky residence in Paris' Golden Triangle.

A single-page, editorial-style luxury real estate showcase built with **vanilla HTML, CSS, and JavaScript** on top of **Vite**. Designed around contemporary European warm minimalism: generous typography, honest materiality, and quiet, purposeful motion.

**Live site → [maison-lys-e.netlify.app](https://maison-lys-e.netlify.app/)**

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Build & Deployment](#build--deployment)
- [Site Sections](#site-sections)
- [Interactive Behaviour](#interactive-behaviour)
- [Design System](#design-system)
- [Accessibility & Performance](#accessibility--performance)
- [Customisation Guide](#customisation-guide)
- [Disclaimer](#disclaimer)

---

## Overview

MAISON ÉLYSÉE is a demonstration property microsite for a fictional private residence in the 8th Arrondissement of Paris. It pairs a magazine-grade visual language with a genuinely interactive experience: filterable galleries, a fullscreen lightbox, switchable floor plans with a live room inspector, regional currency/unit preferences, and a private viewing request flow that generates a calendar invitation.

The project is intentionally dependency-light — there is no UI framework, no CSS preprocessor, and no runtime libraries. Everything ships as static assets, which keeps the bundle small and the deployment trivial.

---

## Features

### Experience

- **Cinematic hero** with subtle slow zoom, staggered fade-ins, and an editorial bottom bar of key specifications
- **Scroll progress indicator** and a sticky header that transitions on scroll
- **Scroll-reveal animations** driven by `IntersectionObserver`, with automatic fallback when unsupported
- **Full-screen mobile navigation drawer** with numbered section links

### Gallery

- 12-image masonry-style editorial grid with mixed card sizes
- **Category filtering** — All / Architecture / Living & Dining / Private Suites / Terraces & Grounds
- **Fullscreen lightbox** with previous/next controls, thumbnail strip, captions, keyboard arrows, and touch-swipe navigation

### Floor Plans

- Two switchable levels (Reception & Guest Suites / Master Penthouse & Sky Terrace)
- **Live room inspector** — selecting a plan region updates finishes, ceiling height, glazing, key features, and exposure
- **Architectural dossier modal** with a full material schedule and a print / save-as-PDF action

### Location

- Filterable neighbourhood directory (Culture / Dining / Couture / Parks & Transit)
- Walking and chauffeured travel times, coordinates, and an atmospheric streetscape image

### Viewing Request

- Fully validated form: name, email, phone with country-code selector, visitor count, date, time slot, and GDPR consent
- Inline error states, loading spinner, and a **confirmation ticket** with a generated reference code
- **`.ics` calendar export** generated client-side via a `Blob`
- Dedicated privacy policy modal

### Regional Preferences

- Currency switcher — **EUR / USD / GBP** — updates every price on the page, including the dossier
- Unit switcher — **m² / sq ft** — updates interior area and terrace figures across all sections
- Preferences persist in `localStorage`

---

## Tech Stack

| Layer | Choice |
| --- | --- |
| Markup | Semantic HTML5, ARIA landmarks, JSON-LD `RealEstateListing` structured data |
| Styling | Hand-written CSS with custom properties (no framework, no preprocessor) |
| Behaviour | Vanilla ES modules (`src/main.js`) |
| Build tool | [Vite](https://vite.dev/) `^8.3.4` |
| Hosting | [Netlify](https://www.netlify.com/) (static publish from `dist/`) |
| Fonts | Cormorant Garamond, Plus Jakarta Sans, JetBrains Mono (Google Fonts) |

No runtime dependencies. `vite` is the only dev dependency.

---

## Project Structure

```
MAISON-LYS-E/
├── index.html                 # Full single-page document (all sections + modals)
├── netlify.toml               # Netlify build config (command, publish dir, Node 22)
├── package.json
├── public/
│   ├── favicon.svg
│   └── images/
│       ├── hero.jpg
│       ├── editorial-story-1.jpg / editorial-story-2.jpg
│       ├── gallery-*.jpg      # facade, living, kitchen, bedroom, bathroom,
│       │                      # terrace, dining, details, garden
│       ├── location-neighborhood.jpg
│       ├── cta-closing.jpg
│       └── floorplan-level1.svg / floorplan-level2.svg
└── src/
    ├── main.js                # All interactive logic (12 modules)
    └── style.css              # Design tokens, layout, components, responsive rules
```

---

## Getting Started

**Requirements:** Node.js 20.19+ or 22.12+ (Netlify builds with Node 22)

```bash
# Clone
git clone https://github.com/Friizor/MAISON-LYS-E.git
cd MAISON-LYS-E

# Install
npm install

# Start dev server (http://localhost:5173)
npm run dev
```

### Available Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start Vite dev server with hot module replacement |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Serve the built `dist/` output locally |

---

## Build & Deployment

The project deploys as a static site. `netlify.toml` already contains the required configuration:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "22"
```

**Netlify:** connect the repository, and the settings above are picked up automatically — no manual configuration needed.

**Any other static host:** run `npm run build` and upload the contents of `dist/`. Because the site is a single page using in-page anchors only, no SPA redirect rule is required.

---

## Site Sections

| # | Section | Anchor | Purpose |
| --- | --- | --- | --- |
| — | Hero | `#hero` | First impression, key specs, primary CTAs |
| 01 | The Residence | `#overview` | Editorial overview, pull quote, property information strip |
| 02 | Architectural Philosophy | `#architecture` | Magazine-style story grid with figure captions and metrics |
| 03 | Curated Gallery | `#gallery` | Filterable photo grid + lightbox |
| 04 | Specifications | `#amenities` | Eight distinguishing features and technical amenities |
| 05 | Environs | `#location` | Neighbourhood directory and lifestyle context |
| 06 | Plans & Layouts | `#floorplans` | Interactive blueprints and room inspector |
| 07 | Private Appointment | `#viewing` | Advisor card, viewing protocols, request form |
| — | Final Invitation | — | Closing full-bleed call to action |
| — | Footer | — | Navigation, private client desk, legal links |

Supporting modals: **gallery lightbox**, **architectural dossier**, and **privacy policy**.

---

## Interactive Behaviour

All logic lives in `src/main.js`, organised into clearly commented blocks that initialise on `DOMContentLoaded`:

1. Scroll progress bar & sticky header
2. Mobile navigation drawer
3. Currency & unit preferences
4. Photo gallery & fullscreen lightbox
5. Interactive floor plans & blueprint inspector
6. Architectural dossier modal
7. Neighbourhood directory filters
8. Viewing request form & submission flow
9. Privacy policy modal
10. Back-to-top button
11. Scroll reveal observer
12. Global keyboard accessibility (`Esc`, `←`, `→`)

**State storage:** the only persisted state is `maison_elysee_curr` and `maison_elysee_unit` in `localStorage`, both wrapped in `try/catch` so the site still works in restricted contexts.

**Form submissions:** there is no backend. Validation and the success ticket are handled entirely client-side, and the calendar file is built in memory — nothing leaves the browser.

---

## Design System

Tokens are declared once in `:root` inside `src/style.css` and referenced throughout.

**Palette**

| Token | Value | Role |
| --- | --- | --- |
| `--bg-primary` | `#F8F6F1` | Warm ivory page background |
| `--bg-secondary` | `#EFE9DF` | Soft beige surfaces |
| `--bg-sandstone` | `#E5DCD0` | Sandstone tint |
| `--text-charcoal` | `#24231F` | Primary text |
| `--accent-bronze` | `#A58B69` | Accent, hairlines, hover states |
| `--dark-charcoal` | `#1B1A17` | Footer and full-bleed dark sections |

**Typography**

- Display / headlines — `Cormorant Garamond` (serif, light weights, tight leading)
- Body / UI — `Plus Jakarta Sans` (sans-serif)
- Metadata, labels, counters — `JetBrains Mono` (uppercase, letter-spaced)

**Layout**

- Max content width `1440px`, fluid gutters via `clamp(1.25rem, 5vw, 4rem)`
- Section rhythm via `clamp(5rem, 10vw, 9.5rem)`
- Editorial easing curve `cubic-bezier(0.16, 1, 0.3, 1)` for all transitions
- Breakpoints at `1080px`, `1024px`, `960px`, `900px`, `768px`, `640px`, `600px`

---

## Accessibility & Performance

- Semantic landmarks (`header`, `nav`, `main`, `section`, `footer`) with `aria-label` / `aria-labelledby`
- "Skip to main content" link for keyboard users
- All modals use `role="dialog"`, `aria-modal`, and `aria-hidden` toggling
- Keyboard support: `Esc` closes overlays, arrow keys navigate the lightbox
- Form inputs paired with labels, `aria-pressed` on toggle buttons, `aria-live` on the success card
- Images carry descriptive `alt` text, explicit `width`/`height`, and `loading="lazy"` below the fold (hero uses `fetchpriority="high"`)
- `prefers-reduced-motion` media query disables non-essential animation
- Zero runtime JS dependencies; Vite hashes and minifies assets for production
- `RealEstateListing` JSON-LD plus Open Graph and Twitter card metadata for rich sharing

---

## Customisation Guide

| Goal | Where |
| --- | --- |
| Change copy, headings, specs | `index.html` — sections are marked with numbered comment banners |
| Update gallery items & captions | `src/main.js` → `galleryItems` array **and** the matching cards in `index.html` |
| Add or edit rooms in the inspector | `src/main.js` → `roomSpecs` object |
| Change prices per currency | `src/main.js` → `currencyData` |
| Change area conversions | `src/main.js` → `unitData` |
| Swap images | Replace files in `public/images/` (keep filenames, or update references) |
| Recolour the site | `src/style.css` → `:root` custom properties |
| Update SEO / social metadata | `index.html` `<head>` (title, description, OG, Twitter, JSON-LD) |
| Change contact details | `index.html` footer, advisor card, and `src/main.js` `.ics` description |

---

## Disclaimer

This is a **demonstration portfolio project**. All property details, prices, addresses, advisors, photography, floor plans, and metrics are fictional and presented for design and development showcase purposes only. The viewing form does not transmit data to any server, and no real listings, transactions, or appointments are involved.

---

<p align="center">
  <sub>MAISON ÉLYSÉE — Résidence Privée · Paris VIII</sub>
</p>
