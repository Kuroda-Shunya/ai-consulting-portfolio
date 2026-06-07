---
name: Luminal Strategy
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#424753'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#727784'
  outline-variant: '#c1c6d6'
  surface-tint: '#005bbf'
  primary: '#004492'
  on-primary: '#ffffff'
  primary-container: '#1a73e8'
  on-primary-container: '#ffffff'
  inverse-primary: '#acc7ff'
  secondary: '#015ac1'
  on-secondary: '#ffffff'
  secondary-container: '#5994fe'
  on-secondary-container: '#002c66'
  tertiary: '#43474c'
  on-tertiary: '#ffffff'
  tertiary-container: '#5b5f64'
  on-tertiary-container: '#d6d9df'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#acc7ff'
  on-primary-fixed: '#001a40'
  on-primary-fixed-variant: '#004492'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a41'
  on-secondary-fixed-variant: '#004494'
  tertiary-fixed: '#dfe3e8'
  tertiary-fixed-dim: '#c3c7cc'
  on-tertiary-fixed: '#181c20'
  on-tertiary-fixed-variant: '#43474c'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 64px
    fontWeight: '600'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-mobile: 20px
  container-max: 1200px
  section-padding-desktop: 120px
  section-padding-mobile: 80px
---

## Brand & Style
The brand identity is rooted in "Luminous Professionalism"—a blend of high-end corporate consulting and cutting-edge AI technology. The aesthetic is **Minimalist-Corporate**, utilizing expansive whitespace, high-key lighting, and a refined monochromatic base with singular pops of "Precision Blue."

The emotional response is one of clarity, authority, and future-readiness. It avoids the cluttered "tech-bro" aesthetic in favor of a sophisticated, gallery-like presentation that appeals to enterprise executives and strategic decision-makers. Visuals should emphasize transparency (glass metaphors) and structural integrity.

## Colors
The palette is dominated by a "Clinical White" and "Soft Slate" foundation. 

- **Primary & Secondary:** These are reserved for high-impact actions and brand signifiers. The blues are deep and saturated, ensuring high contrast against the light backgrounds.
- **Surface Tiers:** Use a sophisticated "Fidelity" variant of neutral tones. Backgrounds transition from `#f8f9fa` (Base) to `#f3f4f5` (Sections) and `#ffffff` (Cards) to create a subtle hierarchy of information without relying on heavy shadows.
- **Functional Accents:** Outlines and dividers use a muted `outline-variant` to maintain structure while remaining unobtrusive.

## Typography
The typographic system utilizes a "Tri-Font Strategy" to differentiate between intent:

1.  **Hanken Grotesk (Display/Headline):** Used for brand expression and primary messaging. Its sharp, contemporary geometry feels both professional and modern.
2.  **Inter (Body):** The workhorse for all long-form content. Its neutral, utilitarian nature ensures maximum legibility and zero friction during reading.
3.  **JetBrains Mono (Label/UI):** Used for overlines, tags, and buttons. The monospaced nature signals technical precision and "AI-driven" logic.

**Scalability Note:** Large display type should aggressively downscale on mobile (64px to 40px) to maintain a single-screen impact without excessive scrolling.

## Layout & Spacing
The system follows a **Fixed Grid with Fluid Breathing Room**. The central content container is capped at 1200px to ensure line lengths remain readable on ultrawide monitors.

- **Vertical Rhythm:** Sections are separated by generous 120px padding (80px on mobile) to create a distinct "breath" between different topics. 
- **Grid:** A standard 12-column grid is used for desktop, collapsing to a single column on mobile. 
- **Gutters:** 24px consistent spacing between grid items ensures that even with heavy borders, the content doesn't feel cramped.

## Elevation & Depth
Depth is communicated through **Low-Contrast Outlines** and **Tonal Layering** rather than traditional drop shadows.

- **Surface Levels:** The background uses `surface-container-low` (#f3f4f5), while interactive cards use `surface-container-lowest` (#ffffff). This "inset" vs "outset" feel is achieved purely through color.
- **Hover States:** Interactive elements (Cards) should utilize a very subtle, high-diffusion shadow (`0_8px_30px_rgb(0,0,0,0.04)`) and a border-color shift to the `primary` blue to signal engagement.
- **Glass Accents:** For hero images or primary overlays, a 20px-40px backdrop blur with 80% opacity can be used to simulate depth within the "Studio" environment.

## Shapes
The shape language is "Calculated Softness."

- **Cards/Containers:** Use 12px (0.75rem) to 16px (1rem) radii to soften the professional tone.
- **Buttons/Pills:** Fully rounded (pill-shaped) for high-level call-to-actions and tags. This creates a distinct visual contrast against the more structured grid-based containers.
- **Dividers:** Horizontal lines should be exactly 1px, using the `outline-variant` color to maintain the minimalist structure.

## Components
- **Primary Button:** Pill-shaped, `primary-container` background with `on-primary-container` text. On hover, transitions to `primary` blue. Use `label-sm` (uppercase) for text.
- **Secondary Card:** White background, 1px `outline-variant` border. On hover, the border shifts to `primary` and an icon-background (rounded-full) shifts to a tinted version of the brand blue.
- **Status Chips:** High-contrast background (e.g., `surface-container-high`) with `label-sm` typography and extra letter spacing (0.1em) for an "industrial tag" look.
- **Timeline:** A 1px vertical line in `outline-variant`. Active/Recent points use the `primary` color, while historical points use `outline-variant`.
- **Navigation:** Sticky top bar with a 1px bottom border. Links use `body-md` and transition from `on-surface-variant` to `primary` on hover.