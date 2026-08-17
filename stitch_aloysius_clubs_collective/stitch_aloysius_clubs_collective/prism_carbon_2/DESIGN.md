---
name: Prism & Carbon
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
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#849495'
  outline-variant: '#3b494b'
  surface-tint: '#00dbe9'
  primary: '#dbfcff'
  on-primary: '#00363a'
  primary-container: '#00f0ff'
  on-primary-container: '#006970'
  inverse-primary: '#006970'
  secondary: '#d0bcff'
  on-secondary: '#3c0091'
  secondary-container: '#571bc1'
  on-secondary-container: '#c4abff'
  tertiary: '#f4f6f8'
  on-tertiary: '#2d3133'
  tertiary-container: '#d8dadc'
  on-tertiary-container: '#5c5f61'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#7df4ff'
  primary-fixed-dim: '#00dbe9'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#e9ddff'
  secondary-fixed-dim: '#d0bcff'
  on-secondary-fixed: '#23005c'
  on-secondary-fixed-variant: '#5516be'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#444749'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Geist Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Geist Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Geist Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Geist Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Geist Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  meta-mono:
    fontFamily: Geist Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  code-snippet:
    fontFamily: Geist Mono
    fontSize: 14px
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
  max-width: 1440px
---

## Brand & Style

This design system is engineered for elite technical environments, merging the structural density of carbon-fiber engineering with the ethereal clarity of light refraction. It targets high-performance users who require maximum information density without sacrificing aesthetic sophistication.

The visual style is a fusion of **Glassmorphism** and **High-Tech Futurism**. It utilizes deep, dark-mode surfaces to create a sense of infinite depth, contrasted by iridescent, razor-thin borders that mimic light passing through a prism. The interface should feel like a high-end heads-up display (HUD)—precise, reactive, and unapologetically advanced.

## Colors

The palette is anchored in **Deep Carbon Black** (#0A0A0A) for primary backgrounds and **Midnight Navy** (#0F172A) for elevated surface layers. 

Accent colors are used to represent "Data Flow":
- **Electric Cyan (#00F0FF):** Used for primary actions, active states, and critical telemetry data.
- **Prism Violet (#8B5CF6):** Used for secondary highlights, decorative gradients, and complex data categorization.
- **Ghost White (#F8FAFC):** Used for high-contrast typography and iconography.

Implement "Prism Strokes" using linear gradients (Cyan to Violet) at 1px widths to define component boundaries. Use carbon-fiber patterns (subtle diagonal micro-textures) at 2% opacity on the base background layer.

## Typography

This system prioritizes legibility in high-density data environments. **Geist Sans** serves as the primary typeface for its balance of geometric precision and modern readability. **Geist Mono** is strictly reserved for metadata, status codes, coordinates, and technical readouts.

All headings should use tighter letter-spacing to emphasize the "engineered" feel. Metadata should be uppercase when used in labels or status indicators to distinguish it from instructional body text. On mobile devices, `display-lg` scales down to 36px to maintain structural integrity.

## Layout & Spacing

The layout follows a **Rigid Technical Grid** based on a 4px baseline. Use a 12-column fluid grid for desktop and a 4-column grid for mobile.

- **Desktop (1280px+):** 12 columns, 16px gutters, 32px side margins.
- **Tablet (768px - 1279px):** 8 columns, 16px gutters, 24px side margins.
- **Mobile (<767px):** 4 columns, 12px gutters, 16px side margins.

Information density is high; use tight padding (8px - 12px) within components to maximize visible data. Use "Data Dividers"—1px lines with 10% opacity—to separate list items instead of excessive whitespace.

## Elevation & Depth

Depth is achieved through **Luminous Stratification** rather than traditional shadows.

1.  **Level 0 (Base):** Solid #0A0A0A with a faint diagonal carbon texture.
2.  **Level 1 (Surface):** Midnight Navy (#0F172A) at 60% opacity with a 20px backdrop blur.
3.  **Level 2 (Active/Hover):** Increase backdrop blur to 40px and add a 1px "Prism Stroke" (Cyan-to-Violet gradient) around the perimeter.
4.  **Glow FX:** For critical alerts or active states, use an outer "Neon Bloom"—a subtle, 8px blurred shadow matching the accent color at 30% opacity.

Avoid drop shadows. Use transparency and blur to indicate that the UI is composed of layered glass panels floating over the carbon core.

## Shapes

The shape language is **Precise and Technical**. UI elements utilize a "Soft" 4px radius (0.25rem) to maintain a modern look while remaining structurally sharp. 

- **Standard Elements:** 4px radius.
- **Interactive Containers:** 8px radius for larger cards and modals.
- **Terminal/Code Blocks:** 0px radius (Sharp) to evoke a legacy engineering feel.

Internal elements like checkboxes and progress bars should remain sharp (0-2px) to emphasize technical accuracy.

## Components

### Buttons
Primary buttons use a solid Electric Cyan fill with black text. Secondary buttons are Ghost White outlines with 10% Cyan hover fills. Ghost buttons use Geist Mono for text and no border until hovered.

### Input Fields
Inputs are Midnight Navy with a 1px Ghost White (20% opacity) border. On focus, the border transitions to a Prism Gradient, and a faint Cyan glow appears behind the text. Use Geist Mono for input text to signify data entry.

### Cards & Panels
Cards must use backdrop blur (20px). The top border should be slightly brighter than the side borders to simulate a top-down light source reflecting off the glass edge.

### Data Chips
Small, rectangular tags with Geist Mono text. Use background tints: 10% Cyan for "Active," 10% Violet for "Processing," and 10% Red for "Critical."

### Progress & Telemetry
Use "Data-Flow" accents—continuous horizontal lines that pulse with a Cyan-to-Transparent gradient animation. Progress bars should be thin (4px) and segmented into 5% increments.

### Navigation
The sidebar should be semi-transparent Midnight Navy, docked to the left with a 1px vertical Prism Stroke separating it from the main workspace. Icons should be thin-stroke (1.5px) and monochrome until active.