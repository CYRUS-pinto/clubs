---
name: Academic Prestige
colors:
  surface: '#0b1322'
  surface-dim: '#0b1322'
  surface-bright: '#31394a'
  surface-container-lowest: '#060e1d'
  surface-container-low: '#141c2b'
  surface-container: '#18202f'
  surface-container-high: '#222a3a'
  surface-container-highest: '#2d3545'
  on-surface: '#dbe2f8'
  on-surface-variant: '#bfc9c3'
  inverse-surface: '#dbe2f8'
  inverse-on-surface: '#293041'
  outline: '#89938d'
  outline-variant: '#404944'
  surface-tint: '#95d3ba'
  primary: '#95d3ba'
  on-primary: '#003829'
  primary-container: '#064e3b'
  on-primary-container: '#80bea6'
  inverse-primary: '#2b6954'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#c8c6c3'
  on-tertiary: '#30312e'
  tertiary-container: '#444442'
  on-tertiary-container: '#b2b1ae'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b0f0d6'
  primary-fixed-dim: '#95d3ba'
  on-primary-fixed: '#002117'
  on-primary-fixed-variant: '#0b513d'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e4e2de'
  tertiary-fixed-dim: '#c8c6c3'
  on-tertiary-fixed: '#1b1c1a'
  on-tertiary-fixed-variant: '#474744'
  background: '#0b1322'
  on-background: '#dbe2f8'
  surface-variant: '#2d3545'
typography:
  display-lg:
    fontFamily: Geist Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Geist Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Geist Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Geist Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-mono:
    fontFamily: Geist Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  caption-mono:
    fontFamily: Geist Mono
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.2'
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  max-width: 1440px
---

## Brand & Style

This design system is built for a prestigious academic institution, balancing the weight of tradition with the precision of modern scholarship. The aesthetic is **Academic Minimalism**—a blend of high-contrast editorial layouts and technical precision. 

The UI should evoke a sense of permanence and intellectual authority. It utilizes deep, saturated surfaces and metallic accents to create a "digital campus" feel that is both stately and technologically advanced. The style relies on rigorous grid alignment, ample negative space, and a deliberate absence of soft edges, favoring sharp, architectural lines.

## Colors

The palette is anchored by **Deep Forest Emerald**, used primarily for large surfaces and backgrounds to establish an authoritative tone. **Warm Metallic Gold** is reserved for high-value accents, active states, and decorative structural elements (like thin borders or dividers). 

**Parchment** serves as the primary ink color, providing a softer, more readable contrast than pure white. 

- **Primary:** #064E3B (Emerald) - Main background and core brand containers.
- **Secondary:** #D4AF37 (Gold) - Primary buttons, links, and highlights.
- **Surface High:** #FDFBF7 (Parchment) - High-contrast text and iconography.
- **Technical Neutral:** #101827 (Deep Navy/Black) - For depth layers and code/technical blocks.

## Typography

Typography is the primary driver of the system's "modern-technical" feel. 

- **Geist Sans** is used for all narrative and structural text. Headlines should use tight tracking and bold weights to command attention.
- **Geist Mono** is used for metadata, labels, identifiers, and any data-heavy interfaces. It should be typeset in uppercase when used for section labels to enhance the "archival" feel.
- **Contrast:** Ensure all secondary text uses a slightly reduced opacity of the Parchment color (approx 80%) to maintain a clear hierarchy against the primary headers.

## Layout & Spacing

The layout follows a **Rigid Grid** philosophy. Content should be aligned to a 12-column grid on desktop with generous outer margins to simulate the feel of a printed academic journal.

- **Vertical Rhythm:** Use increments of 8px for spacing between components.
- **Responsive Behavior:** On mobile, margins shrink to 16px, and the grid collapses to 4 columns.
- **Density:** Maintain high density in data-rich areas (using Geist Mono) but allow for significant "breathing room" in editorial or landing sections.

## Elevation & Depth

This system avoids traditional shadows to maintain its sharp, modernist aesthetic. Depth is instead communicated through:

1.  **Tonal Layering:** Using variations of the Emerald base. A slightly lighter or darker Emerald is used to distinguish "raised" surfaces like cards.
2.  **Gold Outlines:** A 1px solid border in Gold (#D4AF37) is used to define active elements or high-priority containers.
3.  **Inert Containers:** Secondary containers use a subtle semi-transparent overlay (5-10% Parchment) on top of the Emerald background to create a "recessed" look.

## Shapes

The design system employs **Absolute Sharpness**. All corners for buttons, input fields, cards, and images must have a 0px border radius. This reinforces the architectural and institutional nature of the portal.

Thin, 1px lines are used extensively to separate content, replacing the need for rounded containers or shadows.

## Components

- **Buttons:** Primary buttons are solid Gold (#D4AF37) with Deep Emerald text. Secondary buttons are Emerald with a 1px Gold border and Parchment text. All are sharp-edged.
- **Input Fields:** Outlined by 1px Parchment borders (50% opacity). On focus, the border becomes solid Gold. Labels use Geist Mono.
- **Cards:** Defined by a 1px border of either Gold (high priority) or a darker shade of Emerald (secondary). No shadows.
- **Lists:** Separated by 1px Parchment lines at 10% opacity. Bullet points are replaced by small Gold squares.
- **Status Indicators:** Use Geist Mono for labels. Success is shown in a brighter, mint-tinted green; errors in a high-contrast ochre-red that complements the gold.
- **Data Tables:** Highly technical. Use Geist Mono for all cell content. Header rows should have a Gold bottom border.