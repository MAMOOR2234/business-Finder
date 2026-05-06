---
name: design-neumorphism
description: Soft UI / Neumorphism style — raised and inset elements on light neutral backgrounds using layered box-shadows. Clay-like tactile feel.
---

# Neumorphism Design Skill

## Core Aesthetic
Soft, physical, clay-like UI. Elements appear pushed out from or pressed into the background surface.
Minimal color. Maximum texture through shadow. Everything on the SAME neutral background — depth is created only through shadows.

## CSS Fundamentals

Background must be a soft neutral (NOT white — white looks flat):
  --neu-bg: #e0e5ec;          /* page and card background — same color */
  --neu-light: #ffffff;        /* bright shadow direction */
  --neu-dark: #a3b1c6;         /* dark shadow direction */

Raised element (cards, buttons, panels):
  box-shadow: 6px 6px 12px var(--neu-dark), -6px -6px 12px var(--neu-light);
  border-radius: 16px;
  background: var(--neu-bg);

Inset element (inputs, pressed state):
  box-shadow: inset 4px 4px 8px var(--neu-dark), inset -4px -4px 8px var(--neu-light);

Button states:
  default  → raised shadow (6px)
  hover    → slightly reduced raised shadow (4px) with transition 0.2s ease
  active   → inset shadow (pressed feel)
  primary  → flat primary-color bg with no shadow (stands out from neumorphic surface)

Form inputs: use inset shadow to appear "dug into" the surface.

Icon circles: neumorphic raised circles (border-radius: 50%) with icon centered.

## Style Rules

- Page background AND card background MUST be the SAME neutral color — depth comes only from shadow
- Use var(--primary) sparingly: icon fill, active labels, CTA button background ONLY
- Border-radius: 12–20px for all cards and panels — soft, friendly, rounded
- Typography: clean sans-serif, medium weight (400–500), charcoal text (#3d4a5c) — NOT pure black
- No sharp edges, no harsh border lines, no neon colors, no gradients in the main layout
- Hero: large neumorphic panel/card containing business name and CTAs, centered or left-aligned
- Section headers: differentiated via weight and spacing only — no underlines, no dividers
- Gallery images: inside neumorphic inset frames (inset shadow)
- Primary CTA button: solid var(--primary) background (flat), white text — breaks the neumorphic pattern intentionally to draw attention

## Section Feel

Every section sits on the same --neu-bg background. Cards and interactive elements float above.
Avoid harsh section separations — use generous padding to create rhythm instead.
Navigation bar: neumorphic raised bar (not transparent, not solid dark).
Footer: flat, minimal, same background with muted text.
