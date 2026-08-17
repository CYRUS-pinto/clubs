---
name: Obsidian & Amber Editorial
colors:
  surface: '#081425'
  surface-dim: '#081425'
  surface-bright: '#2f3a4c'
  surface-container-lowest: '#040e1f'
  surface-container-low: '#111c2d'
  surface-container: '#152031'
  surface-container-high: '#1f2a3c'
  surface-container-highest: '#2a3548'
  on-surface: '#d8e3fb'
  on-surface-variant: '#d8c3ad'
  inverse-surface: '#d8e3fb'
  inverse-on-surface: '#263143'
  outline: '#a08e7a'
  outline-variant: '#534434'
  surface-tint: '#ffb95f'
  primary: '#ffc174'
  on-primary: '#472a00'
  primary-container: '#f59e0b'
  on-primary-container: '#613b00'
  inverse-primary: '#855300'
  secondary: '#c3c6d2'
  on-secondary: '#2c3039'
  secondary-container: '#454953'
  on-secondary-container: '#b5b8c3'
  tertiary: '#8fd5ff'
  on-tertiary: '#00344a'
  tertiary-container: '#1abdff'
  on-tertiary-container: '#004966'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffddb8'
  primary-fixed-dim: '#ffb95f'
  on-primary-fixed: '#2a1700'
  on-primary-fixed-variant: '#653e00'
  secondary-fixed: '#dfe2ee'
  secondary-fixed-dim: '#c3c6d2'
  on-secondary-fixed: '#181c24'
  on-secondary-fixed-variant: '#434750'
  tertiary-fixed: '#c5e7ff'
  tertiary-fixed-dim: '#7fd0ff'
  on-tertiary-fixed: '#001e2d'
  on-tertiary-fixed-variant: '#004c6a'
  background: '#081425'
  on-background: '#d8e3fb'
  surface-variant: '#2a3548'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  meta-label:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  status-code:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.2'
spacing:
  unit: 8px
  container_max_width: 1152px
  gutter: 24px
  margin_mobile: 16px
  stack_sm: 8px
  stack_md: 24px
  stack_lg: 48px
  section_gap: 80px
---

## Brand & Style

The design system is engineered for the St Aloysius Clubs Portal, projecting an image of academic prestige, technical rigor, and exclusive membership. The brand personality is authoritative, quiet, and premium, mirroring the atmosphere of a top-tier School of Engineering.

The visual style is **Cinematic Editorial**. It leverages deep, light-absorbing backgrounds to make content feel like artifacts on a high-end display. The aesthetic combines the structural discipline of **Modern Minimalism** with the technical precision of **Developer-Centric** layouts. It utilizes high-contrast accents and generous negative space to ensure that every club, event, and status update feels significant.

## Colors

The palette is strictly curated to maintain a focused, high-end environment. 

- **Primary (Amber):** Used sparingly as a high-visibility accent for calls to action, active states, and structural highlight lines.
- **Surface (Deep Obsidian):** The foundational base. This color should consume the majority of the screen real estate to provide a cinematic, low-glare experience.
- **Neutral (Slate):** Used for borders, inactive states, and secondary surfaces.

All text should default to high-contrast whites and muted grays to ensure perfect legibility against the dark void of the background.

## Typography

This design system employs a dual-font strategy to differentiate between narrative content and technical data.

- **Geist (Sans):** Used for all headings and body copy. It provides a clean, modern, and highly legible experience that feels contemporary and refined.
- **JetBrains Mono (Monospace):** Reserved for metadata, status bars, labels, and system-generated information. This font injects an engineering "code" aesthetic into the portal, reinforcing the technical identity of the school.

Strict adherence to the uppercase treatment for `meta-label` is required to achieve the "stamped" editorial look.

## Layout & Spacing

The layout is built on a rigid 8px spacing scale, ensuring mathematical harmony across all components. 

- **Grid:** A 12-column fixed grid with a maximum width of 1152px. This maintains readability and focus on desktop screens, preventing line lengths from becoming too long.
- **Negative Space:** Use generous vertical gaps (`section_gap`) between major content blocks to create a "breathable" editorial feel.
- **Reflow:** On mobile devices, the 12-column grid collapses to a single column with 16px side margins. 

Containers should be centered within the viewport, with the deep obsidian background extending to the screen edges.

## Elevation & Depth

Depth is conveyed through **Object-Float** mechanics combined with **Hard Offset Shadows**. 

1. **Surfaces:** Floating cards use a slightly lighter shade of obsidian than the background to create subtle tonal separation.
2. **Shadows:** Avoid soft, diffused ambient shadows. Instead, use sharp, hard-edged shadows (e.g., `8px 8px 0px rgba(0,0,0,1)`) to give elements a physical, "stamped" presence on the grid.
3. **Interactive Depth:** Upon hover, elements should translate -2px on the Y-axis and increase their hard shadow offset to simulate physical lifting.

## Shapes

The shape language is strictly **Sharp (0px)**. 

Every UI element—cards, buttons, inputs, and badges—must have 90-degree corners. This evokes a sense of architectural precision and engineering discipline. Avoid any rounding or "softness" to maintain the authoritative, premium tone of the portal.

## Components

### Cards
Cards are the primary container. Every card must feature a **3px solid Amber (#F59E0B) top border**. The background is a flat dark slate, and the bottom-right shadow is a hard, black offset.

### Stamped Badges
Used for categories and status. Badges are uppercase **JetBrains Mono**, wrapped in a 1px solid border matching the text color. They should look like physical stamps on the page.

### Mono Status Headers
At the top of major sections or cards, use a status bar containing technical metadata (e.g., [SYSTEM_OK], [CLUBS_COUNT: 42]). Use **JetBrains Mono** with a subtle background tint.

### Buttons
- **Primary:** Solid Amber background with black text. Hard black shadow.
- **Secondary:** Transparent background with 1px white border. 
- **Active State:** On click, buttons should shift +2px visually to "press" into the page, hiding the shadow.

### Inputs
Rectangular, 1px border. Focus state changes the border to Amber. Placeholder text uses the Monospace font to signal technical input.