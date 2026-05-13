---
name: Linen & Air
colors:
  surface: '#f6faff'
  surface-dim: '#d6dae0'
  surface-bright: '#f6faff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f4fa'
  surface-container: '#eaeef4'
  surface-container-high: '#e4e8ee'
  surface-container-highest: '#dee3e9'
  on-surface: '#171c20'
  on-surface-variant: '#3e4850'
  inverse-surface: '#2c3135'
  inverse-on-surface: '#edf1f7'
  outline: '#6e7881'
  outline-variant: '#bec8d2'
  surface-tint: '#006591'
  primary: '#006591'
  on-primary: '#ffffff'
  primary-container: '#0ea5e9'
  on-primary-container: '#003751'
  inverse-primary: '#89ceff'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#8a5100'
  on-tertiary: '#ffffff'
  tertiary-container: '#de8712'
  on-tertiary-container: '#4d2b00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c9e6ff'
  primary-fixed-dim: '#89ceff'
  on-primary-fixed: '#001e2f'
  on-primary-fixed-variant: '#004c6e'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffdcbd'
  tertiary-fixed-dim: '#ffb86e'
  on-tertiary-fixed: '#2c1600'
  on-tertiary-fixed-variant: '#693c00'
  background: '#f6faff'
  on-background: '#171c20'
  surface-variant: '#dee3e9'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  xs: 0.25rem
  sm: 0.5rem
  md: 1rem
  lg: 1.5rem
  xl: 2.5rem
  container-max: 1200px
  gutter: 24px
---

## Brand & Style

This design system is built on the philosophy of "Purity through Simplicity." It targets urban professionals and busy households who seek a frictionless, premium laundry experience. The UI must evoke feelings of cleanliness, freshness, and order.

The chosen style is **Minimalist** with a focus on high whitespace and breathable layouts. By removing unnecessary visual noise, the design system directs the user’s focus toward essential tasks—scheduling pickups and selecting services. The aesthetic leans into a "Soft Corporate" feel—reliable and professional, yet light and inviting. Every interaction should feel as airy as freshly folded linen.

## Colors

The palette is intentionally restrained to reinforce the "clean" brand narrative. 

- **Primary (#0EA5E9):** A crisp Sky Blue used for main actions, active states, and progress indicators. It represents water and trust.
- **Secondary (#10B981):** A Mint Green used for success states, eco-friendly service callouts, and secondary confirmations. It represents freshness.
- **Neutrals:** The background uses **#F9FAFB** to provide a canvas that feels brighter than pure white. **#F3F4F6** is used for subtle sectioning and input backgrounds.
- **Typography Colors:** High-contrast slate (**#111827**) is used for headlines to ensure legibility, while a softer gray (**#4B5563**) handles body text to keep the interface from feeling "heavy."

## Typography

This design system utilizes **Inter** for its modern, neutral, and highly legible characteristics. The type scale is designed to create a strong vertical rhythm and clear information hierarchy.

- **Headlines:** Use a tighter letter-spacing and heavier weights to anchor pages. 
- **Body Text:** Standard weight (400) with generous line heights to promote readability and "breathability."
- **Labels:** Used for small metadata or overlines, utilizing medium weights and subtle tracking to differentiate from body copy.
- **Hierarchy:** Primary information should always use the Headline-LG or MD, while supporting descriptions should never exceed Body-MD to maintain a minimalist density.

## Layout & Spacing

The layout follows a **Fluid Grid** model with strict adherence to an 8px spatial system. 

- **Desktop:** A 12-column grid with 24px gutters. Content is capped at a 1200px container to prevent line lengths from becoming unreadable on wide displays.
- **Mobile:** A 4-column grid with 16px margins. 
- **Spacing Philosophy:** Embrace "High Whitespace." Components should be separated by at least `xl` (40px) spacing on landing pages to create a premium, unhurried feel. Internal component padding should default to `lg` (24px) to ensure touch targets are comfortable and visual grouping is clear.

## Elevation & Depth

To maintain a clean and minimalist look, this design system avoids heavy shadows or complex gradients. Depth is communicated through:

1.  **Ambient Shadows:** Use extremely soft, diffused shadows with a large blur radius (e.g., `box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.04)`). These should only be applied to primary containers like cards or floating action buttons.
2.  **Tonal Layering:** Use the secondary neutral (`#F3F4F6`) to distinguish the background from the foreground surfaces (`#FFFFFF`).
3.  **Low-Contrast Outlines:** Subtle 1px borders in a shade just slightly darker than the surface can be used for form inputs and secondary cards to provide structure without adding visual weight.

## Shapes

The shape language is defined by **Soft Roundedness**. This approach removes the "sharpness" of a corporate tool and replaces it with a friendly, approachable aesthetic.

- **Standard Elements:** Buttons, input fields, and small cards use a **12px (0.75rem)** radius.
- **Large Containers:** Section containers and primary feature cards use a **24px (1.5rem)** radius.
- **Interactive Elements:** Active states or "chips" may use a fully rounded/pill shape to distinguish them from structural layout elements.

## Components

### Buttons
- **Primary:** Solid `#0EA5E9` with white text. High prominence, 12px rounded corners, and a subtle lift shadow on hover.
- **Secondary:** Transparent background with a 1px `#0EA5E9` border.
- **Tertiary:** Text-only with an icon, used for less frequent actions like "View Details."

### Cards
- Surfaces are always white (`#FFFFFF`) against the light gray background. They feature a 16px-24px corner radius and an ambient shadow. Content within cards should have at least 24px of internal padding.

### Input Fields
- Backgrounds use `#F3F4F6` with no border in their default state. Upon focus, they transition to a white background with a 2px `#0EA5E9` stroke.

### Chips & Tags
- Used for service types (e.g., "Dry Clean," "Wash & Fold"). These should be pill-shaped with a light tint of the primary or secondary color (10% opacity) and 500-weight text.

### Progress Indicators
- For the laundry lifecycle (e.g., "Cleaning," "Drying"), use a horizontal step indicator with thin lines and soft-colored nodes to maintain the "less is more" aesthetic.

### Icons
- Use thin-stroke (2px) linear icons. Avoid filled icons unless they represent an active state. Icons should always be accompanied by labels for maximum clarity.