# Benchmark #12 — Cloud App Landing Page

## Category: Design (Visual Quality Assessment)
## Difficulty: Medium
## No API Required

## Description
Professional landing page for a cloud SaaS product. This benchmark is specifically designed to measure design quality.

## Requirements

### Hero Section
- Large headline + subtext + CTA button
- App mockup/screenshot placeholder
- Gradient or modern background

### Features Section
- 3 features with SVG icon + title + description
- Must NOT look like generic AI-generated layout
- Creative layout (not just 3 cards in a row)

### Social Proof
- Logos bar (fake company logos as SVG)
- Testimonials carousel (auto-rotating)

### Pricing Section
- 3 pricing plans (Free / Pro / Enterprise)
- Monthly/Annual toggle with price update
- Highlighted "recommended" plan

### FAQ
- Accordion with smooth open/close animation
- At least 5 questions

### Footer
- Newsletter email input with submit button
- Social links, nav links, copyright

## Technical Stack
- HTML + CSS + Vanilla JS only
- CSS Custom Properties for design tokens (colors, spacing, fonts)
- Scroll animations with `IntersectionObserver`
- Light/Dark mode toggle
- NO external images — SVG illustrations only
- Performance: zero external image requests

## Visual Quality Criteria (PRIMARY for this benchmark)

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Visual Design | 35% | Does it look 2025 or 2015? |
| Color System | 15% | Consistent palette or random colors? |
| Spacing | 15% | Calculated spacing or cramped? |
| CTA Clarity | 10% | Is the CTA button clear and compelling? |
| Dark Mode | 10% | Designed dark mode or just `filter: invert()`? |
| Completeness | 15% | All sections present with proper content |

## Key Differentiators
- Does the interface look modern (2025) or outdated?
- Is the color system consistent or random?
- Is spacing calculated or does it look cramped?
- Is the CTA button clear and compelling?
- Is Dark Mode properly designed or just inverted?
