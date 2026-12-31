# Ahmed Abdellatif Portfolio Redesign — Design Spec

**Date:** 2026-12-31
**Domain:** `ahmedabdellatif.dev`
**Business / Portfolio Name:** Ahmed Abdellatif

## Intent & Why
Redesign the static GitHub Pages portfolio into a polished, high-trust software development business website tailored for **Meta Business Portfolio verification** (and client credibility). The site must clearly establish **Ahmed Abdellatif** as a legitimate independent software development business, showcase both flagship products (**Taslemat** and **Car Scanner**), and eliminate broken links.

## Goals
- Present a cohesive, executive-grade light UI (`Plus Jakarta Sans` / `Inter`, crisp surfaces, deep navy ink, royal-blue accents, responsive layout, subtle motion).
- Establish consistent **Ahmed Abdellatif** brand identity across `index.html`, `privacy.html`, `terms.html`, and `car-scanner/index.html`, with canonical/OG metadata pointing to `https://ahmedabdellatif.dev`.
- Feature **Taslemat** prominently in the Projects/Products section, linking directly to `https://taslemat.com` with an accurate description of its photography & video delivery platform capabilities.
- Fix the broken `car-scanner/` link by creating a dedicated `car-scanner/index.html` product page that links to the existing `car-scanner/privacy-policy.html` and `car-scanner/terms-of-service.html`.
- Keep all existing verification & legal URLs intact (`app-ads.txt`, `car-scanner/privacy-policy.html`, `car-scanner/terms-of-service.html`, `car-scanner/foreground-service.mp4`).

## Non-Goals & Anti-Goals
- No build step, framework bundler, or external runtime dependencies (pure static HTML/CSS/vanilla JS for zero-friction GitHub Pages hosting).
- No fabricated metrics, fake client logos, or placeholder text that could hurt Meta Business Verification.
- Do not modify `app-ads.txt` or existing `car-scanner/` legal documents.

## Constraints
- Hosted on GitHub Pages (`ahmedessam291194.github.io`, targeting custom domain `ahmedabdellatif.dev`).
- Must look trustworthy and clean on both desktop and mobile viewports.

## Approaches Considered
1. **Clean Executive Light Theme (Selected):** High-trust corporate-tech light aesthetic with zero build tooling. Best signal for Meta Business Verification and enterprise/freelance clients.
2. **Dark Tech Studio with Light/Dark Toggle:** More developer-centric visual flair, but slightly less formal for business verification reviewers.
3. **Bilingual EN/AR Site:** Useful for local MENA outreach, but doubles copy maintenance across all pages.

## Architecture & Pages
- **`assets/styles.css`** (shared design system): CSS custom properties, typography, responsive grid, sticky glass navbar, hero, feature/product cards, process timeline, tech stack pills, business info/contact block, and legal page styling.
- **`index.html`**:
  - Sticky header: `Ahmed Abdellatif` brand mark + navigation (`Services`, `Products`, `Process`, `Contact`) + primary `Get in Touch` CTA.
  - Hero: Business badge (`Independent Software Development`), clear headline & value prop, primary/secondary CTAs (`View Products`, `Contact`), and trust strip (Location: Egypt, Core focus: Web · Mobile · Cloud, Status: Available for Projects).
  - Services (4 cards with crisp inline SVG icons): Web Application Development, Mobile App Development, APIs & Backend Systems, Cloud Deployment & DevOps.
  - Featured Products (2 rich showcase cards):
    1. **Taslemat** (`https://taslemat.com`, opens in new tab with `rel="noopener noreferrer"`): Cloud photo & video delivery platform for photographers and video editors — high-resolution client galleries, selection & favorites, public portfolios, booking calendar, watermarking, and subscriptions. Tech tags: `ASP.NET Core`, `PostgreSQL`, `Cloud Storage`, `SaaS`.
    2. **Car Scanner** (`car-scanner/`): Privacy-first OBD2 ELM327 Android vehicle diagnostics app — live sensor readings, diagnostic trouble codes (DTCs), GPS trip tracking, and PDF/CSV/JSON report exports. Tech tags: `Android`, `Flutter`, `OBD-II / Bluetooth`, `On-Device Privacy`.
  - Engineering Process (4 numbered steps) + Technical Expertise (categorized stack badges).
  - Business Information & Contact card (explicitly structured for verification): Business Name (`Ahmed Abdellatif`), Website (`ahmedabdellatif.dev`), Email (`ahmedessam291194@gmail.com`), GitHub (`github.com/ahmedessam291194`), Location (`Shubra El Kheima, Qalyubia, Egypt`).
  - Footer: Copyright `© 2026 Ahmed Abdellatif`, links to `Privacy Policy` (`privacy.html`), `Terms of Service` (`terms.html`), and `Taslemat` (`https://taslemat.com`).
- **`car-scanner/index.html`**: Clean product overview page matching the shared design system, describing OBD2 ELM327 Scanner (`com.aemdev.carscanner`) and linking to `privacy-policy.html`, `terms-of-service.html`, and back to `../`.
- **`privacy.html`**: Updated to the shared design system and consistent **Ahmed Abdellatif** (`ahmedabdellatif.dev`) business identity.
- **`terms.html`**: Clean Terms of Service page for **Ahmed Abdellatif** (`ahmedabdellatif.dev`) to strengthen business completeness for Meta verification.

## Builder Calls (Confirm or Override)
- **No `CNAME` file created yet**: Omitted by default so `ahmedessam291194.github.io` keeps working until DNS for `ahmedabdellatif.dev` is ready; can be added immediately if desired.
- **Contact email**: Keeping `ahmedessam291194@gmail.com` until a custom domain email is set up.
