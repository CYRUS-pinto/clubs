---
name: Heritage Lab
colors:
  surface: '#f9f9f8'
  surface-dim: '#dadad9'
  surface-bright: '#f9f9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f4f3'
  surface-container: '#eeeeed'
  surface-container-high: '#e8e8e7'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#444651'
  inverse-surface: '#2f3130'
  inverse-on-surface: '#f1f1f0'
  outline: '#757682'
  outline-variant: '#c5c5d3'
  surface-tint: '#4059aa'
  primary: '#00236f'
  on-primary: '#ffffff'
  primary-container: '#1e3a8a'
  on-primary-container: '#90a8ff'
  inverse-primary: '#b6c4ff'
  secondary: '#9b4500'
  on-secondary: '#ffffff'
  secondary-container: '#fd8a42'
  on-secondary-container: '#682c00'
  tertiary: '#4b1c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#6e2c00'
  on-tertiary-container: '#f39461'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b6c4ff'
  on-primary-fixed: '#00164e'
  on-primary-fixed-variant: '#264191'
  secondary-fixed: '#ffdbca'
  secondary-fixed-dim: '#ffb68e'
  on-secondary-fixed: '#331200'
  on-secondary-fixed-variant: '#763300'
  tertiary-fixed: '#ffdbcb'
  tertiary-fixed-dim: '#ffb691'
  on-tertiary-fixed: '#341100'
  on-tertiary-fixed-variant: '#773205'
  background: '#f9f9f8'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 60px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Source Serif 4
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Source Serif 4
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  technical-md:
    fontFamily: Geist Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: -0.01em
  label-sm:
    fontFamily: Geist Mono
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 32px
  margin-desktop: 64px
  margin-mobile: 24px
---

## Brand & Style
The design system is built upon the visual language of high-end editorial publishing and architectural blueprinting. It targets researchers, curators, and analysts who require a high-density information environment that feels prestigious and stable rather than clinical.

The style is **Architectural Minimalism**. It prioritizes extreme structural clarity through a rigorous grid, balanced by the warmth of a paper-like foundation. It evokes the feeling of a physical archive—structured, permanent, and authoritative. Emotional responses should center on intellectual focus, historical continuity, and precision.

## Colors
The palette is grounded in **Sandstone White (#F5F5F4)**, which serves as the primary surface color to mimic premium heavy-stock paper. **Deep Navy (#1E3A8A)** is utilized for primary structural elements, navigation, and high-level headers to provide institutional weight. 

**Muted Gold (#B45309)** is used sparingly as an accent for "illuminated" details: active states, text highlights, or call-to-action indicators. For technical data and code-like strings, the palette shifts toward a "Mixed Mode" where data containers may adopt a subtly darker, desaturated navy background to differentiate from the editorial narrative sections.

## Typography
The typography system creates a tension between historical elegance and modern technicality. 

- **Playfair Display** is used for large headlines to establish an editorial hierarchy. 
- **Source Serif 4** provides the high-readability necessary for long-form research and body copy, maintaining the academic tone.
- **Geist Mono** is the functional workhorse for all metadata, labels, and technical data points, ensuring that quantitative information feels distinct from qualitative narrative.

Large headlines should use tight letter spacing, while mono-spaced labels should use slightly increased tracking for clarity at small sizes.

## Layout & Spacing
This design system employs a **Rigid 12-Column Grid** with generous "Editorial Whitespace." Content should rarely span the full width of the screen; instead, utilize offsets to create asymmetrical balance reminiscent of modern museum catalogs.

- **Desktop:** 64px outer margins with 32px gutters. Use the first 3 columns for metadata or navigation, leaving the center 6 for primary content.
- **Mobile:** Transition to a 4-column fluid grid with 24px margins. 
- **Vertical Rhythm:** Built on an 8px baseline. Large sections of text should be separated by massive gaps (80px+) to allow the eye to rest.

## Elevation & Depth
In alignment with the architectural theme, this design system avoids soft ambient shadows. Depth is communicated through **Tonal Layering** and **Structural Outlines**.

- **Level 0 (Base):** Sandstone White.
- **Level 1 (Containers):** Defined by 1px solid borders in a slightly darker tint of the neutral base or a very thin Navy.
- **Level 2 (Overlays):** Used for menus or modals, these feature a sharp 4px offset shadow (non-diffused) in Deep Navy at low opacity, creating a "stacked paper" effect.
- **Glassmorphism:** Occasionally used for navigation bars using a high-diffusion backdrop blur on the Sandstone color to maintain the texture while scrolling.

## Shapes
The shape language is strictly **Sharp (0px)**. To maintain the architectural and premium print aesthetic, rounded corners are avoided. Every element—from buttons to input fields to image containers—must feature crisp 90-degree angles. This reinforces the precision and "built" nature of the lab environment.

## Components
- **Buttons:** Rectangular with 1px Navy borders. Primary buttons use a solid Navy fill with White text. Secondary buttons use a transparent background with a Navy outline. Hover states shift the background to Gold or a light Sandstone tint.
- **Technical Chips:** Using Geist Mono, these are styled as small, bordered boxes. They should look like physical labels or library call numbers.
- **Input Fields:** Bottom-border only for a cleaner, "form-fill" look, or fully enclosed 1px boxes for technical data entry.
- **Cards:** Defined by their grid position rather than shadows. Use a subtle background color shift (e.g., a very light grey-blue) to differentiate card-based content from the page background.
- **Data Tables:** High-density, using 1px horizontal dividers only. Header rows should be in Geist Mono with a Navy background and Gold text.
- **Dividers:** Use thin, horizontal lines to separate sections, occasionally punctuated by a small geometric glyph or a line-weight change to signify hierarchy.