---
name: "Yusuf'tan Ela'ya"
description: "A character-grid bouquet and a quiet Turkish dedication."
colors:
  neutral-bg: "#050505"
  neutral-text: "#f0e7e8"
components:
  signature-artwork:
    backgroundColor: "{colors.neutral-bg}"
    size: "100vw x 100dvh"
---
# Design System: Yusuf'tan Ela'ya

## Overview
**Creative North Star: "The Living Glyph Bouquet"**

The page is a quiet, near-black field for the supplied character-grid bouquet. The animated artwork carries the color, texture, motion, and dedication; the surrounding page stays nearly invisible so the original Pygame composition remains the gift.

Keep the portrait artwork intact across phone and desktop sizes. The dedication belongs to the source render, not to an added interface layer.

**Key Characteristics:**
- Original glyph-rendered flowers, wrapping, ribbon, and butterfly lead the experience.
- A near-black surround preserves the artwork's contrast.
- The dedication stays within the supplied visual treatment.
- No navigation, controls, or decorative chrome.

## Colors
The page shell uses only its two existing CSS colors; the artwork's richer palette remains embedded in the supplied render.

### Neutral
- **Night Field** (#050505): Page and media background, including the letterbox around the portrait artwork.
- **Soft Petal Text** (#f0e7e8): Root foreground fallback; the visible dedication is part of the rendered artwork.

### Named Rules
**The Artwork Owns the Color Rule.** Keep interface color out of the bouquet; do not add accent panels or overlays.

## Typography
The page has no visible CSS-set type. Its glyphs and dedication are baked into the video and still poster; do not typeset over them. The visually hidden heading supplies the dedication as accessible page text.

## Layout
Use one full-viewport stage. The portrait media is 540 × 960 and scales to the viewport with `object-fit: contain`; preserve the complete composition rather than cropping it. The page has no scrollable content or breakpoint-specific rearrangement.

## Elevation & Depth
There are no interface shadows or layered surfaces. All depth belongs to the original animated artwork; the page shell remains flat.

## Shapes
The media stays rectangular with no border, radius, or clipping. Its natural portrait ratio is preserved inside the viewport.

## Components
**Signature Artwork — Living Bouquet.** A single portrait video sits centered on the near-black stage, with its dedication and source-rendered colors intact. It autoplays muted and loops without controls; the poster replaces it for reduced-motion preferences. The video is artwork, not an interactive control.

**Accessible Dedication.** A visually hidden heading exposes “Yusuf'tan Ela'ya — Seni çok özledim.” to assistive technology without adding a second visible text treatment.

## Do's and Don'ts
### Do:
- **Do** preserve the supplied character-grid artwork and its Turkish dedication.
- **Do** contain the complete portrait composition within the viewport.
- **Do** use the still poster when reduced motion is requested.
- **Do** keep the page shell near-black (#050505).

### Don't:
- **Don't** redraw the bouquet as clip art or replace its source-rendered palette.
- **Don't** add navigation, controls, overlays, audio, or benchmark text.
- **Don't** crop, stretch, or cover the portrait artwork.
- **Don't** add external libraries or decorative interface layers.
