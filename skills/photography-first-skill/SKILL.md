---
name: design-photography-first
description: Photography-first style — images are the hero. Large background photos, gallery-centric layout, dark overlays for text readability, generous white space.
---

# Photography-First Design Skill

## Core Aesthetic
The images ARE the design. Every layout decision serves the photography.
Typography is clean and minimal — it must never compete with images.
White space is generous. The business's real photos are featured prominently.

## CSS Fundamentals

Hero (full-screen background image):
  .hero {
    position: relative;
    min-height: 100svh;
    background-image: url('images/photo1.jpg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;   /* parallax — remove on mobile for performance */
    display: flex;
    align-items: center;
  }

Dark overlay (MANDATORY — text MUST be readable):
  .hero::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(
      to right,
      rgba(0,0,0,0.75) 0%,
      rgba(0,0,0,0.35) 60%,
      rgba(0,0,0,0.05) 100%
    );
    z-index: 0;
  }
  .hero-content { position: relative; z-index: 1; color: white; }

Mobile parallax: remove background-attachment: fixed at ≤768px (iOS bug):
  @media (max-width: 768px) {
    .hero { background-attachment: scroll; }
  }

Gallery (CSS columns / masonry-style):
  .gallery-grid {
    columns: 3;
    column-gap: 1rem;
  }
  .gallery-grid img {
    width: 100%;
    margin-bottom: 1rem;
    display: block;
    border-radius: 6px;
    transition: transform 0.4s ease, box-shadow 0.4s ease;
  }
  .gallery-grid img:hover {
    transform: scale(1.03);
    box-shadow: 0 16px 40px rgba(0,0,0,0.3);
  }

About section: full-height photo on right:
  .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0; }
  .about-image { width: 100%; height: 100%; min-height: 500px; object-fit: cover; }

## Style Rules

- Hero: ALWAYS use the first available photo as background — NEVER use a gradient-only hero for this style
- Dark overlay on hero is MANDATORY — white heading text must pass contrast check at all image areas
- background-attachment: fixed for parallax on desktop; set to scroll on mobile (performance)
- Gallery section: PROMINENT — use CSS columns for masonry (not uniform squares)
- About section: photo takes 50% of the width — full height, object-fit: cover
- Services section: image top (object-fit: cover, fixed height), text below — photo-card style
- Color palette: neutral throughout — white, off-white, charcoal (#2d2d2d) — primary color only for CTAs and links
- Typography: clean simple sans-serif (no decorative fonts) — images provide the decoration
- Lots of vertical white space between sections (section padding-y: min 6rem)
- Cards over images: semi-transparent dark overlay background rgba(0,0,0,0.45) for readability
- NO decorative gradients in body sections — let photos provide the color
- All images: loading="lazy", max-width:100%, height:auto, meaningful alt text

## Overlay Intensity Guide
  Indoor/studio photos: rgba(0,0,0,0.55) — darker needed
  Outdoor/daylight photos: rgba(0,0,0,0.40)
  Dark/moody photos: rgba(0,0,0,0.25)
  Always test: white H1 text must be clearly readable
