---
name: Command Center
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#37393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c5c9ac'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8f9378'
  outline-variant: '#454932'
  surface-tint: '#b4d400'
  primary: '#ffffff'
  on-primary: '#2b3400'
  primary-container: '#cdf200'
  on-primary-container: '#5a6b00'
  inverse-primary: '#556500'
  secondary: '#bbc7de'
  on-secondary: '#263143'
  secondary-container: '#3e495d'
  on-secondary-container: '#adb9d0'
  tertiary: '#ffffff'
  on-tertiary: '#263142'
  tertiary-container: '#d8e3fa'
  on-tertiary-container: '#5a6579'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#cdf200'
  primary-fixed-dim: '#b4d400'
  on-primary-fixed: '#181e00'
  on-primary-fixed-variant: '#3f4c00'
  secondary-fixed: '#d7e3fb'
  secondary-fixed-dim: '#bbc7de'
  on-secondary-fixed: '#101c2d'
  on-secondary-fixed-variant: '#3c475a'
  tertiary-fixed: '#d8e3fa'
  tertiary-fixed-dim: '#bcc7de'
  on-tertiary-fixed: '#111c2d'
  on-tertiary-fixed-variant: '#3c475a'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
  cyber-lime: '#D9FF00'
  midnight-surface: '#081425'
  panel-border: '#1F2A3C'
  coordinate-line: rgba(217, 255, 0, 0.05)
  status-critical: '#FF3B3B'
  status-nominal: '#D9FF00'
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
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.02em
  body-lg:
    fontFamily: JetBrains Mono
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.08em
  code-snippet:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.4'
spacing:
  unit: 4px
  gutter: 16px
  margin-desktop: 32px
  margin-mobile: 16px
  panel-gap: 1px
  sidebar-width: 240px
---

## Brand & Style

The design system is engineered for an elite engineering school, projecting an environment of absolute technical authority and high-stakes precision. The brand personality is cold, disciplined, and uncompromising, designed for users who operate at the intersection of architectural complexity and mission-critical hardware.

The visual style is **Industrial Precision**, a fusion of **Modern Minimalism** and **Brutalist** efficiency. It takes inspiration from NASA mission control consoles and high-end CAD software, utilizing a "Dark UI" first approach. The aesthetic is defined by high-density information displays, modular panelization, and a "Cyber Lime" accent that cuts through the darkness to highlight critical data points. Visual flair is eschewed in favor of functional indicators, micro-borders, and structural integrity.

## Colors

The color palette is optimized for low-light, high-focus environments, prioritizing contrast and semantic signaling.

- **Primary (Cyber Lime):** This is the high-visibility tactical accent. It is used exclusively for technical focus, active states, progress indicators, and "nominal" status alerts.
- **Secondary (Midnight Surface):** The foundational base color. A deep, light-absorbing blue that minimizes eye strain and provides a void-like backdrop for data.
- **Neutral (High-Contrast White):** Used for primary text and structural headers to ensure maximum legibility against the dark background.
- **Tonal Tiers:** Tertiary and Container colors (Slate/Navy) are used to differentiate modular panels and nested structural elements.

Use the `status-critical` red sparingly for errors or system warnings that require immediate engineering intervention.

## Typography

This system employs a strict typographic hierarchy to separate structural navigation from technical data.

- **Geist Sans (Structural):** Reserved for high-level headers and section titles. It provides the architectural "bones" of the interface. Use heavy weights for Display levels to anchor the layout.
- **JetBrains Mono (Data/Body):** Used for all functional content, body copy, and metadata. This font reinforces the engineering ethos and ensures that data tables and status readouts align with mathematical precision.

All labels and technical metadata should be set in Uppercase to emulate stamped serial numbers and industrial labeling.

## Layout & Spacing

The layout is governed by a **12-column Fluid Grid** that features visible but faint coordinate lines. 

- **Grid Coordinates:** Horizontal and vertical lines (1px width, `coordinate-line` color) should be visible in the background, with alphanumeric labels (A1, B2, C3) positioned at the intersections or top-left of major grid cells.
- **Modular Panels:** Content is housed in modular "blocks" separated by 1px borders. These panels should snap to the grid lines.
- **Sidebar:** A persistent, narrow navigation bar is docked to the left, containing system-level controls and school-wide directories.
- **Rhythm:** A 4px base unit ensures tight, dense information density, appropriate for expert users who need to see maximum data with minimal scrolling.

## Elevation & Depth

This system rejects soft shadows and organic depth in favor of **Tonal Layering** and **Micro-Borders**.

- **Tonal Layers:** Depth is achieved by shifting the darkness of the midnight blue. The further "back" an element is, the darker it is. Background is the darkest tier; floating panels are one step lighter.
- **Micro-Borders:** Every interactive or distinct surface is defined by a 1px solid border. Use `panel-border` for inactive states and `cyber-lime` for active or focused states.
- **Status Indicators:** Depth is further communicated through luminosity. Glowing "blinking dots" and high-contrast progress bars create a "Mission Control" layer that sits above the static grid.
- **Backdrop Blur:** Use 4px of blur on overlaying dialogs (e.g., command palettes) to simulate a frosted technical display, while maintaining the underlying grid structure.

## Shapes

The shape language is strictly **Sharp (0px)**. 

Every UI element—from buttons and input fields to large container panels—must have hard 90-degree corners. This evokes architectural drafting and the physical construction of hardware components. There is no "softness" in this system; the sharp edges reflect the rigor and precision required of an elite engineering environment.

## Components

### Buttons & Controls
Buttons are rectangular with 1px borders. 
- **Primary:** Outline in `cyber-lime` with `cyber-lime` text. On hover, the button fills with `cyber-lime` and text becomes `midnight-surface`.
- **Ghost:** White borders with white text.

### Modular Panels
Panels must include a "Header Strip" containing the panel name in `label-sm` (uppercase) and a unique system ID (e.g., `MOD-042`).

### Status Indicators
- **Blinking Dots:** Small 8x8px squares that pulse between 50% and 100% opacity to indicate "LIVE" data streams.
- **Progress Bars:** Thin 2px or 4px bars. The "track" is a dark navy, while the "fill" is a solid, non-gradient `cyber-lime`.

### Input Fields
Inputs are simple rectangles with 1px `panel-border`. Upon focus, the entire border glows in `cyber-lime`. Use JetBrains Mono for all typed text.

### Sidebar Navigation
The sidebar is a high-density list of icons and labels. Active items are highlighted with a vertical `cyber-lime` "light-bar" (2px wide) on the far left edge of the sidebar.

### Data Grids
Tables should use minimal padding and visible row separators. Header rows should be slightly lighter in tone than the data rows, with text in bold JetBrains Mono.