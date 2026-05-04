---
name: Currency Precision System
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
  on-surface-variant: '#414754'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#727785'
  outline-variant: '#c1c6d6'
  surface-tint: '#005bbf'
  primary: '#0054b2'
  on-primary: '#ffffff'
  primary-container: '#006ce0'
  on-primary-container: '#f3f4ff'
  inverse-primary: '#acc7ff'
  secondary: '#3d5ca2'
  on-secondary: '#ffffff'
  secondary-container: '#94b2fe'
  on-secondary-container: '#204287'
  tertiary: '#47577c'
  on-tertiary: '#ffffff'
  tertiary-container: '#606f95'
  on-tertiary-container: '#f3f4ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#acc7ff'
  on-primary-fixed: '#001a40'
  on-primary-fixed-variant: '#004492'
  secondary-fixed: '#dae2ff'
  secondary-fixed-dim: '#b1c5ff'
  on-secondary-fixed: '#001946'
  on-secondary-fixed-variant: '#224489'
  tertiary-fixed: '#d9e2ff'
  tertiary-fixed-dim: '#b6c6f1'
  on-tertiary-fixed: '#081a3c'
  on-tertiary-fixed-variant: '#37466a'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Work Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  xl: 64px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style

This design system is anchored in **Corporate Modernism**, prioritizing utility, speed, and perceived security. It is tailored for high-stakes financial environments where clarity is the primary driver of trust. The brand personality is clinical yet accessible, moving away from decorative flourishes in favor of structural integrity and data density.

The target audience ranges from casual travelers to professional treasury managers. The UI evokes a sense of "quiet authority" through a disciplined use of whitespace and a cold, professional color temperature. It avoids visual noise to ensure that complex numerical data—such as exchange rates and historical trends—is absorbed without cognitive friction.

## Colors

The color strategy utilizes a hierarchical blue scale to guide the eye from action to information. 

- **Primary (#006CE0):** An energetic "Action Blue" used for call-to-actions, active states, and critical conversion buttons.
- **Secondary (#002D72):** A deep "Deep Sea Blue" used for navigation headers and primary section titles, providing a stable anchor for the interface.
- **Tertiary (#001133):** "Midnight Blue" reserved for high-contrast typography and brand-critical iconography.
- **Neutral (#F7F8F9):** A "Cool Slate" background that reduces eye strain and distinguishes the canvas from white content containers.

The palette is strictly functional; color is never used decoratively, only to indicate interactivity or information hierarchy.

## Typography

The typography system relies on **Inter** for its exceptional legibility in digital interfaces and tabular data. For specialized labeling and metadata, **Work Sans** is introduced to provide a subtle stylistic distinction, signaling "utility" or "instructional" text.

- **Numerics:** Use tabular lining for all currency values to ensure decimal points align vertically in lists.
- **Headlines:** Use tighter letter-spacing for large titles to maintain a compact, professional feel.
- **Hierarchy:** High contrast between headline weights and body text ensures users can scan rates and conversion tools rapidly.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop, centered on a 12-column layout with a 1200px maximum width. This maintains the "tool-like" feel of a financial dashboard. 

The spacing rhythm is built on a 4px baseline, ensuring all components align to a predictable vertical and horizontal cadence. 
- Use `md` (24px) for standard margins between distinct UI widgets.
- Use `sm` (16px) for internal padding within cards and input groups.
- Heavy use of whitespace between disparate sections (e.g., the converter tool vs. the news feed) is encouraged to prevent the interface from feeling cluttered despite high data density.

## Elevation & Depth

Hierarchy is established primarily through **Tonal Layering** and **Low-Contrast Outlines**.

- **Level 0 (Background):** #F7F8F9.
- **Level 1 (Cards/Containers):** #FFFFFF with a 1px solid border in a 10% opacity version of the Secondary color. 
- **Level 2 (Active/Floating):** For elements like dropdown menus or tooltips, use a very soft, diffused shadow (0px 8px 24px rgba(0, 17, 51, 0.08)) to indicate they are "above" the tool layer.

Avoid heavy shadows or skeuomorphic gradients. The "depth" should feel like stacked sheets of paper—flat, clean, and structured.

## Shapes

The shape language is **Soft (0.25rem base)**. This provides a modern touch without sacrificing the precision associated with finance. 

- **Inputs & Small Buttons:** 4px (rounded-sm) for a crisp, professional look.
- **Cards & Primary Widgets:** 8px (rounded-lg) to subtly soften the layout containers.
- **Currency Icons/Flags:** Circular (fully rounded) to contrast against the otherwise rectilinear grid.

## Components

### Buttons
- **Primary:** Solid #006CE0 with white text. 4px border-radius.
- **Secondary:** Transparent with #006CE0 border and text.
- **States:** On hover, primary buttons darken by 10%. On click, they shift slightly down (1px) to provide tactile feedback.

### Input Fields
- **Currency Inputs:** Large, bold font sizes (18px+) with a fixed currency symbol prefix. 1px border using Secondary color at 20% opacity.
- **Focus State:** 2px solid #006CE0 outline with a 0px offset.

### Cards
- White background, 1px subtle border, 8px corner radius. Used to group the conversion tool, chart, and historical data.

### Chips
- Used for "Quick Select" currencies. Light blue background (#E6F0FC) with #006CE0 text. No border.

### Tabular Data (Rate Lists)
- Alternate row shading using the Neutral color (#F7F8F9) at 50% opacity to improve horizontal scanning. High-contrast Midnight Blue for currency codes (e.g., USD, EUR).

### Conversion Widget
- This is the hero component. It should use a larger elevation than standard cards to stand out against the background. Includes a "Swap" button using the Primary color as a circular floating action button between input rows.