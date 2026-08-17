---
name: Stealth Terminal
colors:
  surface: '#12131a'
  surface-dim: '#12131a'
  surface-bright: '#383940'
  surface-container-lowest: '#0c0e14'
  surface-container-low: '#1a1b22'
  surface-container: '#1e1f26'
  surface-container-high: '#282a31'
  surface-container-highest: '#33343c'
  on-surface: '#e2e1eb'
  on-surface-variant: '#e6bdb8'
  inverse-surface: '#e2e1eb'
  inverse-on-surface: '#2f3037'
  outline: '#ac8884'
  outline-variant: '#5c403c'
  surface-tint: '#ffb4ab'
  primary: '#ffb4ab'
  on-primary: '#690005'
  primary-container: '#dc2626'
  on-primary-container: '#fff6f5'
  inverse-primary: '#bf0715'
  secondary: '#c8c5ca'
  on-secondary: '#303033'
  secondary-container: '#47464a'
  on-secondary-container: '#b6b4b8'
  tertiary: '#c6c6c6'
  on-tertiary: '#303030'
  tertiary-container: '#727272'
  on-tertiary-container: '#f8f8f8'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad6'
  primary-fixed-dim: '#ffb4ab'
  on-primary-fixed: '#410002'
  on-primary-fixed-variant: '#93000b'
  secondary-fixed: '#e4e1e6'
  secondary-fixed-dim: '#c8c5ca'
  on-secondary-fixed: '#1b1b1e'
  on-secondary-fixed-variant: '#47464a'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#12131a'
  on-background: '#e2e1eb'
  surface-variant: '#33343c'
typography:
  display-2xl:
    fontFamily: Geist Sans
    fontSize: 72px
    fontWeight: '900'
    lineHeight: '1.1'
    letterSpacing: -0.05em
  headline-lg:
    fontFamily: Geist Sans
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist Sans
    fontSize: 24px
    fontWeight: '800'
    lineHeight: '1.2'
  body-md:
    fontFamily: Geist Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  code-sm:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1.5'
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
  margin-mobile: 16px
  margin-desktop: 40px
  stack-sm: 8px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style
The design system is engineered for high-performance environments, drawing inspiration from aerospace stealth technology and terminal-based command centers. The aesthetic is aggressive, precise, and uncompromising. It targets power users who prioritize speed, technical density, and a focused "lights-out" workspace.

The style is a hybrid of **Minimalism** and **High-Contrast Brutalism**. It utilizes deep blacks to create infinite depth, punctuated by sharp, vibrant accents that signal status and urgency. Every interface element must feel like a deliberate instrument rather than a decorative flourish. The emotional response should be one of total control, professional focus, and tactical readiness.

## Colors
The palette is restricted to a high-tension "Stealth" scheme to maintain visual hierarchy through value rather than hue.

*   **Matte Graphite (#18181B):** Used as the primary surface color for containers and UI chrome. It provides a subtle lift against the void.
*   **Pure Black (#000000):** The foundation. Used for the base background to create an expansive, infinite feel.
*   **Vibrant Crimson (#DC2626):** The singular action and status color. Used for primary calls to action, critical alerts, and active state indicators.
*   **Neutral Zinc (#A1A1AA):** Used for secondary text and low-priority iconography to prevent visual clutter.

Avoid gradients or soft transitions. Color application must be binary and impactful.

## Typography
The typography system relies on the technical precision of Geist. 

**Headlines** utilize "Geist Sans" at extreme weights (Black/900) and tight tracking to mimic military stencil aesthetics and technical documentation headers. **Metadata and Status Indicators** use "Geist Mono" to reinforce the "Terminal" feel, ensuring that data points remain legible and structurally aligned.

For mobile, headlines must scale aggressively to maintain the "oversized" impact without breaking layout containers. All labels should be uppercase with increased letter spacing to ensure readability at small sizes against dark backgrounds.

## Layout & Spacing
This design system employs a **Fixed Grid** model on a strict 4px baseline. 

*   **Desktop:** 12-column grid with heavy 40px outer margins. Content is often centered or pinned to corners to evoke a cockpit display.
*   **Mobile:** 4-column grid with 16px margins. 

Layouts should favor vertical stacks with generous "dead space" to allow the red accents to pop. Use "Stack-LG" (48px) to separate distinct functional blocks, creating a rhythmic, scanned reading experience. Avoid fluid stretches; prefer fixed-width technical panels that feel like modular hardware.

## Elevation & Depth
Depth is created through **Tonal Layers** and **Hard Shadows**. 

Instead of soft ambient lighting, use "Matte Graphite" surfaces on "Pure Black" backgrounds. To denote elevation, use a singular, heavy shadow: `black, 40% opacity, 0px offset, 20px blur`. 

**Status Indicators:** Use 1px solid borders in Crimson (#DC2626) for active or elevated states rather than glows. This maintains the sharp, technical "Stealth" feel. High-priority elements may use a 2px "inner stroke" to appear recessed into the interface.

## Shapes
The shape language is strictly **Sharp (0px)**. 

All buttons, inputs, cards, and containers must have 90-degree corners. This evokes structural engineering and military hardware. Any deviation toward rounded corners is prohibited as it softens the "Stealth" brand persona. For interactive hover states, use a simple background color shift or the appearance of a 1px border.

## Components
Consistent styling across components reinforces the technical narrative:

*   **Buttons:** Primary buttons are solid Crimson (#DC2626) with White or Black text. Secondary buttons are Ghost style: 1px Graphite border, no fill, transitioning to a solid Graphite fill on hover.
*   **Input Fields:** Strictly rectangular. Background is Pure Black, border is Graphite. On focus, the border turns Crimson. Use Geist Mono for input text.
*   **Status Chips:** Small, rectangular blocks using Geist Mono. Success is Neutral Zinc, Warning/Critical is Crimson. Include a leading "indicator" dot (e.g., `[ • ACTIVE ]`).
*   **Cards:** No background fill; use a 1px Graphite top-border only to separate content sections, or a full Graphite border for floating modules.
*   **Status-Code Indicators:** Use a dedicated "Monospaced Bar" at the bottom of panels for real-time telemetry or system logs.
*   **Lists:** Items are separated by subtle 1px Graphite lines. Hover states should trigger a full-row Crimson "indicator notch" (2px wide) on the far left of the item.