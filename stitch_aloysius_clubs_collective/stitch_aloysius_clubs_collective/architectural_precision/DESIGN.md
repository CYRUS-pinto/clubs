---
name: Architectural Precision
colors:
  surface: '#faf8ff'
  surface-dim: '#d2d9f4'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#eaedff'
  surface-container-high: '#e2e7ff'
  surface-container-highest: '#dae2fd'
  on-surface: '#131b2e'
  on-surface-variant: '#444653'
  inverse-surface: '#283044'
  inverse-on-surface: '#eef0ff'
  outline: '#757684'
  outline-variant: '#c4c5d5'
  surface-tint: '#3755c3'
  primary: '#00288e'
  on-primary: '#ffffff'
  primary-container: '#1e40af'
  on-primary-container: '#a8b8ff'
  inverse-primary: '#b8c4ff'
  secondary: '#5d5f5f'
  on-secondary: '#ffffff'
  secondary-container: '#dfe0e0'
  on-secondary-container: '#616363'
  tertiary: '#303539'
  on-tertiary: '#ffffff'
  tertiary-container: '#474c4f'
  on-tertiary-container: '#b8bcc0'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dde1ff'
  primary-fixed-dim: '#b8c4ff'
  on-primary-fixed: '#001453'
  on-primary-fixed-variant: '#173bab'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#dfe3e7'
  tertiary-fixed-dim: '#c3c7cb'
  on-tertiary-fixed: '#171c1f'
  on-tertiary-fixed-variant: '#43474b'
  background: '#faf8ff'
  on-background: '#131b2e'
  surface-variant: '#dae2fd'
typography:
  display-lg:
    fontFamily: Geist Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.05em
  display-lg-mobile:
    fontFamily: Geist Sans
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.04em
  headline-md:
    fontFamily: Geist Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
    letterSpacing: -0.02em
  meta-technical:
    fontFamily: Geist Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.15em
  body-base:
    fontFamily: Geist Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-sm:
    fontFamily: Geist Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-numeric:
    fontFamily: Geist Mono
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: '0'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-page: 40px
  container-max: 1280px
---

## Brand & Style
The design system embodies the rigor and prestige of a top-tier engineering institution. It leverages a "Lunar Ivory & Cobalt" palette to evoke clarity, authority, and intellectual heritage. The aesthetic is a fusion of **Modern Minimalism** and **Technical Editorial**, prioritizing architectural structure over decorative elements.

The UI should feel like a high-end physical blueprint or a premium technical journal. It communicates "Engineering Excellence" through white space, precise alignment, and high-contrast information density. The emotional response is one of focus, reliability, and academic distinction.

## Colors
The palette is dominated by **Ivory White** surfaces to maintain an expansive, airy feel. **Cobalt Blue** is reserved for primary actions, navigation headers, and authoritative branding elements. 

- **Surface**: #FAFAFA (Ivory) provides a warmer, more premium feel than pure white.
- **Surface-Container**: #F1F5F9 (Cool Gray) is used to differentiate functional zones and "Bento" sections.
- **Accent**: #F59E0B (Bright Amber) is strictly for micro-interactions, high-priority status alerts, or "Golden Thread" highlights.
- **Stroke/Border**: #E2E8F0 is the standard for architectural lines.

## Typography
The typography system relies on the **Geist** family to bridge the gap between human-centric design and technical precision.

- **Display & Headlines**: Use Geist Sans with ExtraBold weights and tight tracking to create a heavy, "stamped" editorial feel.
- **Metadata**: Use Geist Mono for all technical descriptors, IDs, and engineering specs. This creates a "blue-line" look that mimics technical documentation.
- **Narrative Numbering**: Large, low-opacity Mono numbers (e.g., 01, 02) should be used as background elements or section markers to guide the reader through the portal's narrative.

## Layout & Spacing
The layout follows a **Fixed Grid** model on desktop to maintain architectural integrity, transitioning to a fluid model for mobile.

- **Grid**: A 12-column grid with a strict 24px gutter.
- **Rhythm**: All vertical spacing must be a multiple of 4px. Use generous top-padding for sections (80px+) to emphasize the editorial "prestige" feel.
- **Bento Logic**: Group related technical data into "Bento Boxes"—contained modules with clear borders that snap to the grid.

## Elevation & Depth
This design system eschews soft blurs for **Hard Architectural Shadows**.

- **Shadows**: Use a 1px or 2px offset (Y-axis) with 100% opacity in a very light gray (#E2E8F0) or 10% Cobalt. This creates a "stamped" or "layered card" effect rather than floating elements.
- **Borders**: Primary depth is communicated via 1px solid strokes (#E2E8F0).
- **Active State**: When a card is hovered, the hard shadow should increase to 4px with a slight shift in background color to Ivory (#FAFAFA), creating a "raised blueprint" effect.

## Shapes
The shape language is primarily **Sharp**. A subtle 4px radius is permitted on buttons and primary containers to prevent the UI from feeling hostile, but all internal structural elements (inputs, dividers, badges) should remain at 0px for a "precision-cut" aesthetic.

## Components
- **Buttons**: Square corners (0px or 4px max). Primary buttons are Solid Cobalt with white text. Secondary buttons are Ghost-style with 1px Cobalt borders.
- **Stamped Badges**: High-contrast, small-scale labels using Geist Mono. They should look like ink stamps on a drawing.
- **Technical Status Indicators**: Small geometric shapes (squares or diamonds) in Cobalt, Amber, or Slate to indicate system status, avoiding standard rounded pips.
- **Inputs**: 1px Slate-200 borders, 0px radius. Labels must use the "Meta-Technical" type style above the field.
- **Cards**: Use the "Bento-box" style—background of Surface-Container (#F1F5F9), 1px stroke, and a 2px hard offset shadow.
- **Narrative Markers**: Large, 5% opacity Geist Mono digits (01, 02, etc.) placed at the top-right of major content sections.