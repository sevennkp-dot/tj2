---
name: Community Market Design System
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
  on-surface-variant: '#40493d'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#707a6c'
  outline-variant: '#bfcaba'
  surface-tint: '#1b6d24'
  primary: '#0d631b'
  on-primary: '#ffffff'
  primary-container: '#2e7d32'
  on-primary-container: '#cbffc2'
  inverse-primary: '#88d982'
  secondary: '#8b5000'
  on-secondary: '#ffffff'
  secondary-container: '#ff9800'
  on-secondary-container: '#653900'
  tertiary: '#1f6223'
  on-tertiary: '#ffffff'
  tertiary-container: '#3a7b39'
  on-tertiary-container: '#c8ffbf'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#a3f69c'
  primary-fixed-dim: '#88d982'
  on-primary-fixed: '#002204'
  on-primary-fixed-variant: '#005312'
  secondary-fixed: '#ffdcbe'
  secondary-fixed-dim: '#ffb870'
  on-secondary-fixed: '#2c1600'
  on-secondary-fixed-variant: '#693c00'
  tertiary-fixed: '#acf4a4'
  tertiary-fixed-dim: '#91d78a'
  on-tertiary-fixed: '#002203'
  on-tertiary-fixed-variant: '#0c5216'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: beVietnamPro
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: beVietnamPro
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: beVietnamPro
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  title-lg:
    fontFamily: beVietnamPro
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: beVietnamPro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: beVietnamPro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-lg:
    fontFamily: beVietnamPro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: beVietnamPro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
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
  xl: 32px
  2xl: 48px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system is engineered for **Community Market**, a digital platform bridging the gap between government services and local community trade. The brand personality is **Trustworthy, Accessible, and Harmonious**, blending the reliability of a public institution with the warmth of a local marketplace.

The aesthetic follows a **Modern Government** style, leaning heavily into **Material Design 3 (M3)** principles while incorporating tactile elements to assist older demographics. It utilizes a "Soft-Modern" approach: high-clarity interfaces, generous whitespace, and subtle glassmorphism to provide depth without compromising cognitive load. The goal is to evoke a sense of agricultural prosperity and digital progress.

## Colors

The palette is rooted in nature and action. 
- **Forest Green (#2E7D32)**: Represents growth, agriculture, and institutional trust. It is used for primary actions, headers, and branding.
- **Vibrant Orange (#FF9800)**: Used sparingly for high-priority calls to action (CTAs), alerts, and highlighting special community deals to ensure they are noticed by users with varying visual acuity.
- **Surface & Backgrounds**: A clean white base with a neutral off-white (#F9FAFB) for background layering ensures high contrast (WCAG AA+ compliance) for text readability.
- **Glassmorphism**: Applied to top navigation bars using a semi-transparent white with a 20px background blur to maintain context while scrolling.

## Typography

The typography uses **beVietnamPro** (serving as a high-quality substitute for Kanit in this specification) to provide a modern, friendly Thai-compatible feel. 

To support senior citizens, the type scale is intentionally bumped up. The standard body text starts at **18px (body-lg)** for primary content. Line heights are generous (minimum 1.5x for body text) to prevent "crowding" of Thai glyphs and tone marks. Bold weights are used for titles to ensure clear information hierarchy.

## Layout & Spacing

This design system utilizes an **8pt Grid System** to ensure consistent rhythm.
- **Grid Strategy**: A fluid 12-column grid for desktop and a 4-column grid for mobile.
- **Touch Targets**: All interactive elements (buttons, links, inputs) must maintain a minimum height of **48px** to accommodate older users or those with limited motor precision.
- **Margins**: Mobile layouts use a 16px side margin, while desktop layouts use a 64px margin to prevent content from stretching too wide, which can hinder readability.

## Elevation & Depth

In accordance with Material Design 3, depth is communicated through **Tonal Layers** and **Ambient Shadows**.
- **Level 1 (Cards)**: A very soft, diffused shadow (Y: 2, Blur: 8, Opacity: 0.05) is used to lift product cards from the background.
- **Level 2 (Dropdowns/Modals)**: More pronounced shadows (Y: 4, Blur: 12, Opacity: 0.1) to indicate temporary overlay.
- **Glassmorphism**: Used exclusively for the global header and sticky filters. Apply `backdrop-filter: blur(20px)` and a thin `1px` white inner border to simulate a glass edge.

## Shapes

The shape language is friendly and approachable. 
- **Standard Radius**: Components use a **16px (rounded-lg)** radius for cards and major containers.
- **Buttons**: Use a **24px (pill-shaped)** or 16px radius to ensure they look distinct from text blocks.
- **Inputs**: Rounded at 12px to maintain a balance between the structure of a form and the softness of the brand.

## Components

### Buttons
- **Primary**: Forest Green background with white text. High-contrast, minimum 48px height.
- **Secondary**: Vibrant Orange background. Used for "Buy Now" or "Register."
- **Tertiary**: Outline Forest Green with a 2px stroke for secondary navigation.

### Cards
Cards are the primary container for products and community news. They must feature a white background, 16px corner radius, and a subtle Level 1 shadow. Padding should be no less than 20px (md+).

### Input Fields
Filled style (M3 inspired). Light grey background (#F0F0F0) with a heavy bottom stroke (2px) in Forest Green when active. Labels must always be visible (not floating out of sight) to aid cognitive recall for seniors.

### Chips & Tags
Used for product categories (e.g., "Organic," "Local"). Use soft green backgrounds with dark green text to signify freshness and health.

### Icons
Use **Material Symbols (Rounded)**. Ensure icons are accompanied by text labels wherever possible to ensure the UI is not purely reliant on symbolic interpretation.