---
name: Prism & Carbon
colors:
  surface: '#111317'
  surface-dim: '#111317'
  surface-bright: '#37393e'
  surface-container-lowest: '#0c0e12'
  surface-container-low: '#1a1c20'
  surface-container: '#1e2024'
  surface-container-high: '#282a2e'
  surface-container-highest: '#333539'
  on-surface: '#e2e2e8'
  on-surface-variant: '#c7c4d7'
  inverse-surface: '#e2e2e8'
  inverse-on-surface: '#2f3035'
  outline: '#908fa0'
  outline-variant: '#464554'
  surface-tint: '#c0c1ff'
  primary: '#c0c1ff'
  on-primary: '#1000a9'
  primary-container: '#8083ff'
  on-primary-container: '#0d0096'
  inverse-primary: '#494bd6'
  secondary: '#5de6ff'
  on-secondary: '#00363e'
  secondary-container: '#00cbe6'
  on-secondary-container: '#00515d'
  tertiary: '#ffafd3'
  on-tertiary: '#620040'
  tertiary-container: '#e364a7'
  on-tertiary-container: '#560038'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#a2eeff'
  secondary-fixed-dim: '#2fd9f4'
  on-secondary-fixed: '#001f25'
  on-secondary-fixed-variant: '#004e5a'
  tertiary-fixed: '#ffd8e7'
  tertiary-fixed-dim: '#ffafd3'
  on-tertiary-fixed: '#3d0026'
  on-tertiary-fixed-variant: '#85145a'
  background: '#111317'
  on-background: '#e2e2e8'
  surface-variant: '#333539'
typography:
  display-lg:
    fontFamily: Geist Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Geist Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-md:
    fontFamily: Geist Sans
    fontSize: 18px
    fontWeight: '500'
    lineHeight: 24px
  body-md:
    fontFamily: Geist Sans
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  label-mono-lg:
    fontFamily: Geist Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-mono-sm:
    fontFamily: Geist Mono
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
    letterSpacing: 0.05em
  code-snippet:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
  container-max: 1440px
---

## Brand & Style

The design system is engineered for high-performance computing environments, developer tools, and advanced data visualization platforms. It prioritizes technical precision over decorative flourishes, evoking the feel of a sophisticated terminal interface or a satellite command module.

The aesthetic is rooted in **Glassmorphism** and **High-Tech Minimalism**. It utilizes deep obsidian layers, semi-transparent surfaces, and 1px "micro-borders" to define structure. The UI is designed to feel like a multi-layered light-table where data is projected onto panes of carbon-tinted glass. Visual hierarchy is established through "light-leak" highlights and varying levels of background blur rather than traditional shadows.

The target audience consists of engineers, data scientists, and power users who value information density, speed of recognition, and a professional "pro-tool" environment.

## Colors

This design system uses a restricted palette optimized for low-light environments and long-duration focus.

- **Primary (Iridescent Indigo):** Used for primary actions, focus states, and active navigation indicators. It represents "logic" and "flow."
- **Secondary (Neon Cyan):** Reserved for data highlights, success states, and telemetry. It provides high-visibility contrast against the dark base.
- **Surface (Carbon Charcoal):** The foundation. It is never pure black, but a deep charcoal that allows for 1px borders to remain visible.
- **Accents:** Use a "prism" logic for status—Indigo for info, Cyan for success, and a muted Magenta (#F472B6) for warnings or critical errors.

Surface colors should be applied with varying opacities (80-95%) when used over background patterns to maintain the glass effect.

## Typography

Typography in this design system is split between **Geist Sans** for human-readable content and **Geist Mono** for machine-generated data or technical labels.

- **Headlines:** Use Geist Sans with tight letter spacing for a compact, modern feel.
- **Metadata & Data Points:** Always use Geist Mono. This ensures numeric data aligns vertically and maintains a "terminal" aesthetic.
- **Readability:** All labels smaller than 13px should be in uppercase Geist Mono with increased letter spacing (0.05em) to ensure legibility on high-resolution screens.
- **Hierarchy:** Use font weight (SemiBold to Regular) rather than drastic size changes to maintain information density.

## Layout & Spacing

This design system employs a **strict 4px grid system** to achieve high-density layouts.

- **Grid:** A 12-column fluid grid for desktop and a 4-column grid for mobile.
- **Margins:** 32px on desktop to allow the UI to "breathe" against the edge of the display; 16px on mobile.
- **Density:** Components should favor `px` values over `rem` for padding to ensure alignment with the 1px border philosophy.
- **Sections:** Vertical spacing between major modules should follow a 16 / 32 / 64 progression.

## Elevation & Depth

Depth is not communicated via shadows, but through **Tonal Stacking** and **Backdrop Blurs**.

1.  **Level 0 (Background):** Deepest layer, #0F1115.
2.  **Level 1 (Panels):** Carbon Charcoal at 80% opacity with a 12px `backdrop-filter: blur()`. Defined by a 1px border (#FFFFFF, 10% opacity).
3.  **Level 2 (Modals/Popovers):** Higher opacity (90%) and a slightly brighter 1px border (#FFFFFF, 20% opacity).
4.  **The "Inner Glow":** Active or hovered elements utilize a subtle `box-shadow: inset 0 1px 0 0 rgba(255,255,255,0.1)` to simulate light hitting the edge of a glass pane.

## Shapes

The shape language is **precise and geometric**. While not fully sharp, the 4px (Soft) base radius is used to maintain a technical feel while preventing the UI from feeling aggressive.

- **Base Components:** 4px (Buttons, Inputs, Cards).
- **Large Containers:** 8px (Main Dashboards, Sidebar containers).
- **Pills:** Used only for status tags and badges to differentiate them from interactive buttons.
- **Interactive States:** On hover, borders should transition from neutral grey to the primary Indigo or Secondary Cyan.

## Components

- **Buttons:** 
    - *Primary:* Solid Indigo background with a subtle Cyan top-border highlight.
    - *Ghost:* 1px border (#FFFFFF, 15% opacity), text in Geist Mono. Background becomes 5% white on hover.
- **Input Fields:** 
    - Darker than the panel color (#050505). 1px bottom-border highlight in Indigo when focused. Label positioned above in Geist Mono (uppercase).
- **Status Chips:** 
    - Small, Geist Mono font. Background is 10% opacity of the status color (Cyan/Indigo/Magenta) with a solid 1px left-edge border accent.
- **Cards:** 
    - No shadows. Define structure via the 1px border. Header areas of cards should be separated by a 1px horizontal rule.
- **Telemetry Indicators:** 
    - Small sparking line charts or sparklines should use the Secondary Cyan color with a faint outer glow (`drop-shadow`).
- **Data Tables:** 
    - Zebra striping is discouraged. Use 1px horizontal dividers. Header cells should have a slightly darker background than body cells.