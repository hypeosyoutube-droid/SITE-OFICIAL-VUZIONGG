---
name: Luminous Clarity
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#3e4a3d'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#6e7b6c'
  outline-variant: '#bdcaba'
  surface-tint: '#006e2d'
  primary: '#006b2c'
  on-primary: '#ffffff'
  primary-container: '#00873a'
  on-primary-container: '#f7fff2'
  inverse-primary: '#62df7d'
  secondary: '#006780'
  on-secondary: '#ffffff'
  secondary-container: '#76dcff'
  on-secondary-container: '#006077'
  tertiary: '#545c72'
  on-tertiary: '#ffffff'
  tertiary-container: '#6c748b'
  on-tertiary-container: '#fefcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#7ffc97'
  primary-fixed-dim: '#62df7d'
  on-primary-fixed: '#002109'
  on-primary-fixed-variant: '#005320'
  secondary-fixed: '#b7eaff'
  secondary-fixed-dim: '#6cd3f7'
  on-secondary-fixed: '#001f28'
  on-secondary-fixed-variant: '#004e61'
  tertiary-fixed: '#dae2fd'
  tertiary-fixed-dim: '#bec6e0'
  on-tertiary-fixed: '#131b2e'
  on-tertiary-fixed-variant: '#3f465c'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
---

## Brand & Style
The design system is anchored in a **Corporate/Modern** aesthetic that emphasizes professional reliability through high-contrast clarity and energetic accents. The brand personality is efficient, transparent, and forward-thinking. 

By utilizing a pristine white foundation paired with vibrant cyan and light green, the UI evokes a sense of freshness and technical precision. The style focuses on "functional vibrancy"—where color is not just decorative but serves as a clear signpost for interaction and hierarchy. It avoids unnecessary ornamentation, leaning into a structured, grid-based layout that feels organized and trustworthy for data-heavy or task-oriented environments.

## Colors
This palette is optimized for maximum legibility in a light environment. 

- **Primary (Light Green):** Used for main action triggers, success states, and primary navigation highlights. The green is tuned to a slightly deeper "Emerald" hue (#16A34A) to ensure WCAG AA compliance against white backgrounds.
- **Secondary (Cyan):** Used for secondary accents, info-badges, and interactive elements that require distinction without the weight of the primary action color.
- **Neutral:** A pure white (#FFFFFF) is used for primary card and container surfaces, while a very light cool-grey (#F8FAFC) serves as the canvas background to provide subtle contrast for nested elements.
- **Typography/Stroke:** A deep slate (#0F172A) is utilized for all body text and borders to maintain a sharp, high-contrast profile.

## Typography
The system relies exclusively on **Inter** to project a systematic and utilitarian feel. 

Typography is scaled for high readability. Headlines use a bold weight and tight letter-spacing to create a strong visual anchor. Body text is set with generous line heights to prevent fatigue during long reading sessions. To ensure accessibility, the minimum size for functional labels is 12px, and the primary body size is 16px. All text colors must adhere to a minimum 4.5:1 contrast ratio against their respective backgrounds.

## Layout & Spacing
The design system employs a **fluid grid** model based on an 8px square rhythm. 

- **Desktop:** 12-column grid with 24px gutters and 48px side margins. Content containers max out at 1280px.
- **Tablet:** 8-column grid with 16px gutters and 24px side margins.
- **Mobile:** 4-column grid with 16px gutters and 16px side margins.

Horizontal spacing is strictly managed via the 8px base unit. Components should use `md` (16px) for internal padding and `lg` (24px) for section-level separation to maintain an airy, uncluttered feel.

## Elevation & Depth
In this light-themed system, depth is conveyed through **low-contrast outlines** and **ambient shadows**.

- **Level 0 (Canvas):** Background color (#F8FAFC).
- **Level 1 (Cards/Surfaces):** Pure white background with a 1px stroke in a light neutral grey (#E2E8F0). No shadow.
- **Level 2 (Interactive/Floating):** Pure white background with a soft, diffused shadow (Offset: 0, 4px; Blur: 12px; Color: rgba(15, 23, 42, 0.08)).
- **Level 3 (Modals/Overlays):** Pure white background with a more pronounced shadow (Offset: 0, 10px; Blur: 25px; Color: rgba(15, 23, 42, 0.12)).

This approach ensures that surfaces feel lifted without appearing heavy or dated.

## Shapes
The design system follows the **Rounded** (Level 2) philosophy to balance modern friendliness with professional structure.

- **Standard Components:** Buttons, input fields, and chips use a 0.5rem (8px) corner radius.
- **Large Containers:** Cards and modals use a 1rem (16px) corner radius.
- **Small Elements:** Checkboxes use a 4px radius to maintain a crisp look.

Iconography should follow a similar language, utilizing a 2px stroke width and rounded joins to harmonize with the UI's geometry.

## Components

### Buttons
- **Primary:** Solid Light Green (#16A34A) background with White text. High-contrast, bold weight.
- **Secondary:** Outlined with a 2px Cyan (#0891B2) stroke and Cyan text.
- **Ghost:** No background or border; Cyan text. Used for low-priority actions.

### Input Fields
- **Default State:** 1px solid Slate (#CBD5E1) border with White background.
- **Focus State:** 2px solid Cyan (#0891B2) border with a soft cyan outer glow.
- **Labels:** Always visible, positioned above the field in Label-MD (Slate #0F172A).

### Chips & Tags
- **Informational:** Light Cyan background (10% opacity) with solid Cyan text.
- **Interactive:** Solid White background with a 1px Cyan border.

### Cards
- **Structure:** White background, 1px border (#E2E8F0), and 16px internal padding. 
- **Interaction:** On hover, cards transition to Elevation Level 2 (ambient shadow).

### Checkboxes & Radios
- **Active:** Primary Green (#16A34A) fill with White checkmark.
- **Inactive:** 2px Slate (#CBD5E1) border.