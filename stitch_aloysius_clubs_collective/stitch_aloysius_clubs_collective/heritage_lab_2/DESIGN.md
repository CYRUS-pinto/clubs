---
name: Heritage Lab
colors:
  surface: '#f9f9ff'
  surface-dim: '#cfdaf2'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eeff'
  surface-container-high: '#dee8ff'
  surface-container-highest: '#d8e3fb'
  on-surface: '#111c2d'
  on-surface-variant: '#45464d'
  inverse-surface: '#263143'
  inverse-on-surface: '#ecf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#745a2d'
  on-secondary: '#ffffff'
  secondary-container: '#fedba2'
  on-secondary-container: '#795e31'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1c1c19'
  on-tertiary-container: '#858480'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#e4c28b'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5a4318'
  tertiary-fixed: '#e5e2dd'
  tertiary-fixed-dim: '#c9c6c2'
  on-tertiary-fixed: '#1c1c19'
  on-tertiary-fixed-variant: '#474743'
  background: '#f9f9ff'
  on-background: '#111c2d'
  surface-variant: '#d8e3fb'
typography:
  display-lg:
    fontFamily: Libre Caslon Text
    fontSize: 64px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Libre Caslon Text
    fontSize: 40px
    fontWeight: '400'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Libre Caslon Text
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Libre Caslon Text
    fontSize: 24px
    fontWeight: '400'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Source Serif 4
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Source Serif 4
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  metadata-code:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.02em
  label-caps:
    fontFamily: Geist Mono
    fontSize: 11px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 64px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 80px
---

## Brand & Style
The design system embodies the intersection of deep historical tradition and cutting-edge research. It is built for a prestigious academic institution where the weight of the past meets the precision of the future. 

The aesthetic is **Sophisticated High-Contrast Editorial**. It leverages expansive whitespace to create a sense of intellectual breathing room, paired with razor-sharp architectural lines that suggest rigor and structural integrity. The interface should feel less like a software application and more like a curated digital archive or a high-end academic journal.

Visual hallmarks include:
- **Architectural Framing:** Use of thin, high-contrast dividers and borders to structure information.
- **Material Honesty:** Subtle grain and paper textures applied to "sandstone" surfaces to evoke a tactile, physical presence.
- **Precision Detailing:** Metadata and technical data points are presented with an engineering-grade clarity, contrasting the flowing, authoritative serif headings.

## Colors
The palette is rooted in the physical materials of a historic campus: stone, ink, and metal.

- **Primary (St Aloysius Navy):** Used for primary typography, navigational elements, and heavy structural blocks. It provides the "ink" that anchors the design.
- **Secondary (Brushed Bronze):** A metallic accent used sparingly for interactive highlights, active states, and ceremonial ornamentation.
- **Tertiary (Bleached Sandstone):** The primary background color. It is warmer and softer than pure white, reducing eye strain and providing a "paper" feel.
- **Ivory (#FFFFFF):** Reserved for high-elevation surfaces, such as cards or content containers, to create subtle depth against the sandstone base.

## Typography
The typography is a deliberate dialogue between two eras. 

1.  **Libre Caslon Text** handles the "Heritage"—it is used for headlines and titles to provide an authoritative, literary voice. It should be typeset with generous leading and slight negative tracking in larger sizes.
2.  **Source Serif 4** provides a highly legible, academic reading experience for long-form body copy.
3.  **Geist Mono** represents the "Lab"—it is used for all technical data, labels, timestamps, and UI controls. This monospaced font brings a sense of modern engineering and precision to the system. 

Always use **Label-Caps** for category headers and small navigation elements to emphasize the systematic, archived nature of the content.

## Layout & Spacing
The layout philosophy is based on a **Fixed Grid** with high editorial margins. The goal is to avoid information density in favor of clarity and prestige.

- **Desktop:** 12-column grid with an 80px outer margin. Large "hero" content should often be offset to the right, leaving the first 3 columns for metadata or section titles.
- **Mobile:** 4-column grid with a 20px margin.
- **Rhythm:** Use a strict 4px baseline grid. Components should be spaced in multiples of 16px (md) or 32px (lg) to maintain an airy, intentional feel.
- **Borders:** Instead of heavy shadows, use 1px solid borders in the Primary color at 15% opacity to define zones.

## Elevation & Depth
This design system rejects deep, fuzzy shadows in favor of **Tonal Layering** and **Crisp Offsets**.

- **Level 0 (Base):** Sandstone (#F5F2ED) with a subtle 5% noise texture to simulate high-quality paper.
- **Level 1 (Surface):** Ivory (#FFFFFF) panels. These do not use shadows; they are defined by their contrast against the sandstone and a 1px hair-line border in Bronze (#A88A58) at low opacity.
- **Level 2 (Interactive):** When an element is lifted (e.g., a card on hover), use a "hard" shadow: a 4px offset with 0 blur in a transparent navy, mimicking the look of a physical document stacked on a desk.
- **Dividers:** Use 1px vertical and horizontal lines to create a sense of a blueprint or an organized ledger.

## Shapes
The shape language is **Strictly Geometric and Sharp**. 

The design system utilizes 0px border-radii across all components—buttons, input fields, cards, and images. This mimics architectural drawings and traditional printing presses. Every element should feel as though it was cut precisely with a blade. 

The only exception to the "sharp" rule is the use of circular "seal" elements for iconography or stamps of authenticity, which should be used sparingly as a brand accent.

## Components
- **Buttons:** Rectangular with no radius. Primary buttons are solid Navy with Bronze text. Secondary buttons are outlined in Navy with Navy text. On hover, buttons shift to a solid Bronze fill.
- **Metadata Chips:** Small, monospaced text within a thin Navy border. Use Geist Mono to ensure technical data looks distinct from narrative content.
- **Input Fields:** Bottom-border only (underline style) to maintain the "ledger" aesthetic. Labels should be in the `label-caps` style, positioned above the line.
- **Cards:** Ivory background, sharp corners, 1px sandstone border. Content within cards should follow a strict vertical stack: Category (Mono), Title (Serif), Snippet (Serif), Metadata (Mono).
- **Navigation:** Top-level navigation uses uppercase monospaced labels. Active states are indicated by a 2px Bronze underline.
- **Technical Lists:** Used for research data. Alternating rows of Sandstone and Ivory with 1px Navy dividers at 10% opacity. All numerical data must be right-aligned in Geist Mono.