---
name: Modern Editorial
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
  on-surface-variant: '#444748'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#5e5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e1dfdf'
  on-secondary-container: '#626262'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1a1c1b'
  on-tertiary-container: '#838483'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#e4e2e2'
  secondary-fixed-dim: '#c7c6c6'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#464747'
  tertiary-fixed: '#e2e3e1'
  tertiary-fixed-dim: '#c6c7c5'
  on-tertiary-fixed: '#1a1c1b'
  on-tertiary-fixed-variant: '#454746'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Lora
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Lora
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Lora
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Lora
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Lora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.15em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 32px
  margin-mobile: 20px
  margin-desktop: 64px
  section-gap: 120px
---

## Brand & Style
The design system is rooted in the "Premium Digital Journal" aesthetic. It targets a sophisticated, intellectually curious audience that values clarity, intentionality, and high-quality content. 

The style is a fusion of **Minimalism** and **Modern Editorial**. It leverages heavy whitespace to create a sense of calm and "room to breathe," allowing the content to serve as the primary visual driver. The emotional response should be one of quiet authority—avoiding the "loudness" of traditional SaaS products in favor of a curated, gallery-like experience. Expect precise alignments, subtle transitions, and an unwavering focus on typographic hierarchy.

## Colors
The palette is intentionally restrained to maintain a scholarly and premium atmosphere. 

- **Primary (#1A1A1A):** Used for headlines, primary actions, and deep structural elements. It is an "off-black" to reduce eye strain while maintaining high contrast.
- **Secondary (#6B6B6B):** A muted slate for body text and secondary metadata.
- **Tertiary (#F9F9F7):** A warm, paper-like neutral used for background layering and container fills to distinguish from the pure white base.
- **Neutral (#FFFFFF):** The canvas color, providing the "white space" essential for the minimalist aesthetic.

Accent colors should be used sparingly, reserved only for critical feedback states (Success/Error), keeping the primary interface monochromatic.

## Typography
The typography system is the core of the design system's identity. It relies on a high-contrast pairing of a sophisticated Serif and a functional Sans-Serif.

- **Serif (Lora):** Reserved for display and headline levels. It provides the "editorial" voice. Use tighter tracking for large display sizes to emphasize its elegant strokes.
- **Sans-Serif (Plus Jakarta Sans):** Used for all functional text. 
- **Tracking:** All-caps labels (`label-caps`) must utilize wide letter-spacing (0.15em) to denote hierarchy and premium branding.
- **Scale:** Maintain generous line-heights (1.6) for body text to ensure a comfortable reading experience, mimicking a physical journal.

## Layout & Spacing
This design system utilizes a **Fixed Grid** model for desktop to maintain the "columnar" feel of traditional publishing, transitioning to a fluid model for smaller breakpoints.

- **Grid:** 12-column layout on desktop with generous 32px gutters.
- **Vertical Rhythm:** A strict 8px baseline grid ensures alignment. Use large "Section Gaps" (120px+) between major content blocks to heighten the minimalist feel.
- **Margins:** Desktop views should feature wide margins (64px) to center the focus and prevent content from feeling crowded. 
- **Reflow:** On mobile, collapse to a single column, reduce margins to 20px, and prioritize the `display-lg-mobile` typography to maintain impact without overflowing the viewport.

## Elevation & Depth
In keeping with the minimalist journal aesthetic, depth is created through **Tonal Layers** rather than heavy shadows.

- **Surface Tiers:** Use the Tertiary color (#F9F9F7) to define container surfaces against the white background.
- **Outlines:** Use ultra-thin (1px), low-contrast borders (#E0E0E0) to define structural boundaries like input fields or card edges.
- **Shadows:** Avoid shadows for standard UI components. If necessary for temporary overlays (modals), use a single, highly diffused "Ambient Shadow" with 4% opacity and a 40px blur, creating a subtle lift rather than a harsh edge.

## Shapes
The design system employs **Sharp** (0px) roundedness for all primary UI elements. 

The 90-degree corners evoke the edges of paper, architectural precision, and a high-fashion editorial feel. This applies to buttons, input fields, images, and cards. Avoid any rounding unless it is a specific icon or brand mark, as it would conflict with the authoritative and structured nature of the typography.

## Components
- **Buttons:** Use the "ghost" style or solid "off-black" fills. All labels must be `label-caps` with wide tracking. No rounded corners. High-contrast hover states (invert color).
- **Input Fields:** Bottom-border only (journal style) or full sharp-edged boxes with 1px light gray strokes. Labels should always sit above the field in `label-caps`.
- **Cards:** Minimalist containers using the Tertiary background color. No shadows. Use generous internal padding (min 32px).
- **Lists:** Clean, horizontal rules (1px) between items. Use `headline-md` for list item titles to maintain the editorial hierarchy.
- **Chips/Tags:** Sharp-edged boxes with a light gray border. Use `label-caps` for the text content.
- **Navigation:** Top-tier navigation should be text-only, emphasizing the `label-caps` style. No heavy background blocks; use a subtle underline for the active state.