---
name: Stealth Terminal
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c8c6c5'
  primary: '#c8c6c5'
  on-primary: '#313030'
  primary-container: '#1a1a1a'
  on-primary-container: '#848282'
  inverse-primary: '#5f5e5e'
  secondary: '#ffb4ab'
  on-secondary: '#690005'
  secondary-container: '#bb0112'
  on-secondary-container: '#ffc8c1'
  tertiary: '#cac6c4'
  on-tertiary: '#31302f'
  tertiary-container: '#1b1a19'
  on-tertiary-container: '#858281'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb4ab'
  on-secondary-fixed: '#410002'
  on-secondary-fixed-variant: '#93000b'
  tertiary-fixed: '#e6e2df'
  tertiary-fixed-dim: '#cac6c4'
  on-tertiary-fixed: '#1c1b1a'
  on-tertiary-fixed-variant: '#484645'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  headline-lg:
    fontFamily: Geist Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.04em
  headline-md:
    fontFamily: Geist Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Geist Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: 0em
  body-sm:
    fontFamily: Geist Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.4'
    letterSpacing: 0em
  mono-lg:
    fontFamily: Geist Mono
    fontSize: 16px
    fontWeight: '500'
    lineHeight: '1.5'
    letterSpacing: 0em
  mono-sm:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.02em
  label-caps:
    fontFamily: Geist Mono
    fontSize: 11px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
spacing:
  unit: 4px
  gutter: 16px
  margin: 24px
  container-max: 1440px
---

## Brand & Style
The design system is an ultra-minimalist, industrial framework engineered for high-performance environments. It draws inspiration from aerospace telemetry and stealth military interfaces, prioritizing raw utility and information density over decorative elements.

The aesthetic is characterized by a "Dark Mode Only" philosophy, utilizing a flat, layered architecture that mimics physical hardware consoles. The UI avoids all organic shapes, shadows, or gradients, relying instead on 1px technical grids, high-precision strokes, and monochromatic depth to establish hierarchy. The emotional response is one of absolute control, precision, and mission-critical reliability.

## Colors
The palette is strictly monochromatic, rooted in Matte Black (`#0F0F0F`) and Graphite (`#1A1A1A`). This creates a low-light "stealth" environment that minimizes eye fatigue during long engineering sessions.

Crimson (`#DC2626`) is the only permitted accent color. It must be used sparingly and exclusively for critical alerts, high-visibility data points, and active "Destroy" or "Execute" actions. Backgrounds are solid and flat; depth is achieved via 1px solid borders in a slightly lighter charcoal shade rather than shadows.

## Typography
The typography utilizes the Geist family to balance technical precision with modern legibility. Geist Sans is reserved for headlines and structural navigation, while Geist Mono is the primary font for data display, status readouts, and engineering logs.

All labels should be displayed in uppercase Geist Mono with increased letter spacing to evoke the feeling of stamped industrial plates. Typography should never use "light" weights; stick to Regular, Medium, and Bold to maintain high contrast against the dark surfaces.

## Layout & Spacing
The layout is governed by a strict 4px technical grid. All components and containers must snap to this grid. This design system uses a fluid-width column model for internal dashboards but maintains a rigid 1px border between all primary sections (Sidebar, Header, Content).

Margins and gutters are kept tight (16px/24px) to maximize data density. Content should be grouped into modular "cells" that fill the available viewport, creating a cockpit-like interface where every pixel of screen real estate is utilized.

## Elevation & Depth
In this design system, depth is purely structural and non-illusionistic. 

1.  **Level 0 (Base):** Matte Black (`#0F0F0F`). Used for the main background.
2.  **Level 1 (Panels):** Graphite (`#1A1A1A`). Used for sidebars and primary containers, separated by 1px solid borders (`#333333`).
3.  **Level 2 (Interactive):** Surface Charcoal (`#262626`). Used for input fields and hover states.

Do not use shadows. To indicate that a panel is "above" another, use a high-contrast 1px border or a slight color shift. All overlays (modals) must have a solid 1px border in Crimson or White to clearly define their boundaries against the dark base.

## Shapes
The shape language is strictly geometric and uncompromising. Every element—buttons, inputs, cards, and tags—must have 0px corner radii. 

Angled "clipped" corners (45-degree cuts) may be used for decorative technical accents or high-priority buttons to reinforce the aerospace aesthetic. Progress bars and indicators must be rectangular, avoiding rounded caps.

## Components

### Buttons
Buttons are solid blocks. Primary buttons use the primary text color (`#EDEDED`) with black text. Critical buttons use Crimson (`#DC2626`). Ghost buttons use a 1px border with no fill. On hover, buttons should invert colors instantly with no transition easing.

### Input Fields
Inputs are Graphite (`#1A1A1A`) with a bottom-only 1px border. When focused, the border becomes Crimson. Use Geist Mono for all user-entered data.

### Status Indicators
Small 8px x 8px square "LED" indicators. Use Crimson for critical errors, and a muted Slate for inactive states. Avoid green; use white or bright grey for "Active/OK" to maintain the monochromatic aesthetic.

### Data Grids
Tables must use 1px vertical and horizontal lines to create a "blueprint" look. Header rows should be in `label-caps` with a Graphite background.

### Technical Tags
Small, rectangular boxes with `mono-sm` text. Tags should resemble serialized equipment labels, occasionally including a small "hash" or ID prefix to add technical flavor.