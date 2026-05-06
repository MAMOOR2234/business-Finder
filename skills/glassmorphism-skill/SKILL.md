---
name: design-glassmorphism
description: Frosted glass aesthetic — translucent panels with backdrop-filter blur floating over gradient or photo backgrounds. Premium, layered depth.
---

# Glassmorphism Design Skill

## Core Aesthetic
Glass panels float above a rich, blurred background. Translucency, refraction, and depth create a premium modern feel.
The background is ALWAYS dark/colorful — glass only works when there is depth behind it.

## CSS Fundamentals

Page background (mandatory dark gradient or dark photo):
  body {
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
    min-height: 100vh;
  }

Glass panel base (apply to cards, navbar, hero panel, modals):
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(16px) saturate(180%);
  -webkit-backdrop-filter: blur(16px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 16px;
  box-shadow:
    0 8px 32px rgba(0, 0, 0, 0.3),
    inset 0 1px 0 rgba(255, 255, 255, 0.1);   /* edge refraction — MANDATORY */

Card hover:
  transform: translateY(-4px);
  box-shadow: 0 16px 48px rgba(0,0,0,0.4), inset 0 1px 0 rgba(255,255,255,0.15);

Navbar (sticky glass bar):
  glass panel with border-radius: 0 and border-bottom instead of all borders.

Primary CTA button:
  background: rgba(var(--primary), 0.85);
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  backdrop-filter: blur(8px);

## Style Rules

- Body/page background: MUST be a dark gradient OR a dark photo with dark overlay — glass only reads on depth backgrounds
- ALL panels, cards, navbar, hero: use the glass class (rgba white + backdrop-filter)
- Text on glass panels: white or near-white — use rgba(255,255,255,0.85) for body text
- Primary color: tinted glass glow on CTAs — use as rgba overlay, not opaque fill
- Border: always thin translucent line (rgba(255,255,255,0.18)), never opaque
- NEVER use flat solid-color sections — maintain the gradient page background throughout
- The `inset 0 1px 0 rgba(255,255,255,0.1)` inner shadow is MANDATORY on all glass panels — it simulates physical edge light refraction
- Hero: large centered glass panel with business name, tagline, and CTA buttons inside
- Services: glass cards on the same dark background (no separate section background)
- Gallery: images with glass caption overlay at bottom (dark gradient, not glass — for readability)
- Testimonials: glass cards with avatar initial circles
- Forms: glass input fields with rgba(255,255,255,0.1) background and translucent border

## Depth Hierarchy
  Page background (darkest)
  → Section glass panels (rgba 0.05–0.10)
  → Card glass panels (rgba 0.08–0.15)
  → Modal / hero panel (rgba 0.12–0.20)
  → Tooltips / badges (rgba 0.25+)
