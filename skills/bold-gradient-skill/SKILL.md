---
name: design-bold-gradient
description: Bold gradient style — large diagonal or radial gradients dominate the hero, gradient text for headlines, strong contrast CTAs. Energetic and confident.
---

# Bold Gradient Design Skill

## Core Aesthetic
Energy and confidence through bold color. Gradients dominate the hero. Everything is high-contrast and vibrant — but not neon.
Body sections are calm and neutral; the hero gradient is the star.

## CSS Fundamentals

Hero gradient (diagonal):
  background: linear-gradient(135deg, var(--primary) 0%, [secondary-color] 100%);

Hero gradient (radial option):
  background: radial-gradient(ellipse at 30% 50%, var(--primary) 0%, [secondary-color] 70%, #0f0f1a 100%);

Gradient text (H1 in hero):
  background: linear-gradient(90deg, #ffffff 0%, rgba(255,255,255,0.75) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;

Animated gradient (USE ONLY when motion level is HIGH):
  background-size: 200% 200%;
  animation: gradientShift 8s ease infinite;

  @keyframes gradientShift {
    0%   { background-position: 0% 50%; }
    50%  { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }

Secondary gradient color: derive from primary — shift hue by 30–60 degrees or mix with purple/deep blue.
Example: if primary is #3b82f6 (blue), secondary could be #7c3aed (violet) or #1d4ed8 (deeper blue).

CTA buttons inside hero:
  Primary: white background, primary-color text, font-weight: 700
  Secondary: transparent, white border (2px solid rgba(255,255,255,0.7)), white text

## Style Rules

- Hero: ALWAYS a gradient background — never plain white, never photo-only
- H1 in hero: gradient-clipped text (white to semi-transparent white) OR plain bold white
- The gradient is ONLY in the hero (and optionally small section accents) — body sections are neutral
- Body/content sections: white or light neutral background — the hero gradient should feel special
- Cards and service tiles: flat or very subtle tint — never competing with hero gradient
- Typography: bold (700–900) display headings, clean sans-serif body
- NO neon outer glows, NO oversaturated combinations (keep saturation tasteful)
- NO gradient text on body copy — only large hero H1
- Accent: use primary color for buttons, links, underlines in body sections
- Section dividers: subtle — a light gray line or just spacing, not a gradient stripe

## Gradient Color Selection by Theme
- light theme: hero gradient is bold primary → lighter variant; body sections white/near-white
- dark theme: hero gradient is deep primary → very dark color; body sections #0f0f0f
- warm theme: gradient shifts toward orange/amber secondary; body off-white warm
- cool theme: gradient shifts toward teal/cyan secondary; body cool light gray
