---
name: design-typography-driven
description: Typography-driven / editorial style — premium Google Fonts, oversized expressive headings, extreme white space, minimal decoration. Type IS the design.
---

# Typography-Driven Design Skill

## Core Aesthetic
Typography IS the design. Scale, weight, and spacing communicate everything.
Decoration is removed. Only type, white space, and restrained color remain.
This is a premium editorial aesthetic — like a luxury magazine or high-end brand site.

## CSS Fundamentals

Font imports (pick ONE pairing — do not mix styles):

Classic editorial (serif display + clean sans):
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Inter:wght@300;400;500&display=swap');
  --font-display: 'Playfair Display', Georgia, serif;
  --font-body: 'Inter', system-ui, sans-serif;

Modern editorial (humanist serif + geometric sans):
  @import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Sans:wght@300;400;500&display=swap');
  --font-display: 'DM Serif Display', Georgia, serif;
  --font-body: 'DM Sans', system-ui, sans-serif;

Contemporary (variable weight sans):
  @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@200;400;700;900&family=Source+Serif+4:ital,wght@0,300;1,300&display=swap');
  --font-display: 'Outfit', system-ui, sans-serif;
  --font-body: 'Source Serif 4', Georgia, serif;

Display headings — massive and expressive:
  h1 { font-family: var(--font-display); font-weight: 700; letter-spacing: -0.03em; line-height: 1.05; }
  h2 { font-family: var(--font-display); font-weight: 600; letter-spacing: -0.02em; line-height: 1.1; }

Body text — light, airy:
  body { font-family: var(--font-body); font-weight: 300; line-height: 1.75; }

Decorative elements (type-only):
  section label: font-size: 0.7rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--primary); font-weight: 500;
  divider line: width: 60px; height: 2px; background: var(--primary); — simple rule as accent
  pull quote: font-family: var(--font-display); font-size: clamp(1.5rem, 3vw, 2.5rem); font-style: italic; font-weight: 400;

Watermark number (optional section accent):
  .section-num { font-family: var(--font-display); font-size: clamp(5rem, 15vw, 12rem); font-weight: 900; opacity: 0.05; line-height: 1; position: absolute; }

## Section Design

Hero: typographic only — no background image, no gradient
  - Giant H1 (font-size: clamp(3.5rem, 9vw, 8rem))
  - Short italic subheading in display font
  - Generous padding (15vh top and bottom)
  - Light or dark background per theme — nothing else

Services: numbered typographic list OR minimal card (no icon box, just a bold number + name + description)
  - Each service: large number (opacity 0.15), service name bold, description in light weight
  - Grid: 2 columns on desktop, 1 on mobile — NO card borders

Testimonials: pull quote style
  - Giant opening quotation mark (font-size: 8rem, opacity: 0.08, var(--font-display))
  - Quote text in italic display font
  - Name + role in small caps or uppercase label style

## Style Rules

- Import exactly 2 Google Fonts — display font (headings) + body font (paragraphs)
- Section padding: EXTREME — clamp(5rem, 12vw, 10rem) top/bottom — let type breathe
- No decorative images in the hero — H1 stands alone
- Primary color: used ONLY for small accents (underline on one word, section labels, CTA buttons) — never as large background areas
- NO gradients, NO glassmorphism, NO neumorphic shadows
- Cards: borderless — only padding and typography separate content blocks
- Gallery (if included): asymmetric grid with lots of white space between images, clean captions in small type
- Maximum 1 accent color in addition to black and white
- Footer: minimal — just business name in display font + copyright
- ALL decorative work is done through typographic choices, not imagery or effects
