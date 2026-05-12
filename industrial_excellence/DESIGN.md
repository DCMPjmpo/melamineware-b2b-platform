---
name: Industrial Excellence
colors:
  surface: '#fcf8fa'
  surface-dim: '#dcd9db'
  surface-bright: '#fcf8fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f5'
  surface-container: '#f0edef'
  surface-container-high: '#eae7e9'
  surface-container-highest: '#e4e2e4'
  on-surface: '#1b1b1d'
  on-surface-variant: '#45464d'
  inverse-surface: '#303032'
  inverse-on-surface: '#f3f0f2'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#006d30'
  on-secondary: '#ffffff'
  secondary-container: '#92f5a4'
  on-secondary-container: '#007233'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#271901'
  on-tertiary-container: '#98805d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#95f8a7'
  secondary-fixed-dim: '#79db8d'
  on-secondary-fixed: '#00210a'
  on-secondary-fixed-variant: '#005323'
  tertiary-fixed: '#fcdeb5'
  tertiary-fixed-dim: '#dec29a'
  on-tertiary-fixed: '#271901'
  on-tertiary-fixed-variant: '#574425'
  background: '#fcf8fa'
  on-background: '#1b1b1d'
  surface-variant: '#e4e2e4'
typography:
  display-lg:
    fontFamily: Work Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Work Sans
    fontSize: 30px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: Work Sans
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
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  data-tabular:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style

The brand personality is anchored in the concept of "Industrial Trust." As a global B2B exporter, the visual language must communicate durability, compliance, and manufacturing precision. The design system adopts a **Minimalist-Corporate** style that prioritizes clarity over decoration, ensuring that the physical product—Kuoxing Melamineware—remains the focal point.

The target audience consists of bulk buyers, procurement officers, and hospitality distributors. The UI evokes a sense of "Institutional Reliability" through structured layouts, high-contrast clarity, and an uncompromising focus on technical specifications and certifications. 

Key visual principles:
- **Product-First:** Use expansive white space to frame high-resolution photography of melamine textures.
- **Verification-Centric:** Prominent placement of FDA and EEC badges to satisfy safety concerns immediately.
- **Structural Integrity:** Heavy use of vertical and horizontal lines to mimic the precision of industrial molds.

## Colors

The palette is restricted to colors that evoke food safety, cleanliness, and corporate authority.

- **Primary (Navy Blue):** Used for navigation, primary calls to action, and structural headers to instill trust and global scale.
- **Secondary (Forest Green):** Reserved for "Food Grade" certifications, safety status indicators, and eco-friendly manufacturing highlights.
- **Neutrals:** A "Pure White" foundation ensures the melamine products appear clean and sanitary. "Light Gray" (#F8F9FA) is used exclusively for alternating background sections to create subtle hierarchy without visual clutter.
- **Borders:** A crisp, low-contrast slate gray (#E2E8F0) is used to define product cards and table structures, reinforcing the industrial feel.

## Typography

This design system utilizes a dual-font strategy to balance character with utility. 

- **Work Sans** is used for headlines. Its slightly wider stance and geometric foundations provide a grounded, architectural feel suitable for a manufacturing giant.
- **Inter** is used for all functional UI elements, body copy, and technical data. It is chosen for its exceptional legibility in dense B2B contexts like order forms and specification sheets.
- **Data Display:** For product dimensions and SKU numbers, use the `data-tabular` setting to ensure numbers align vertically in tables.
- **Information Hierarchy:** Use `label-caps` for technical metadata (e.g., MATERIAL: MELAMINE A5) to differentiate it from descriptive body text.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model to maintain a controlled, professional presentation on desktop screens, which is the primary device for B2B procurement.

- **Grid:** A 12-column grid with a 24px gutter. 
- **Section Spacing:** Large vertical gaps (`xl`) are used between product categories to prevent the interface from feeling "crowded," reinforcing a premium brand position.
- **Data Density:** Within product tables and spec sheets, a tighter spacing rhythm (`xs` to `sm`) is permitted to ensure all technical information is visible without excessive scrolling.

## Elevation & Depth

To maintain the "Industrial-Trustworthy" aesthetic, this design system avoids soft shadows and "fuzzy" depth.

- **Low-Contrast Outlines:** Depth is primarily communicated through 1px borders (#E2E8F0) rather than shadows. 
- **Tonal Layering:** Distinct areas (like sidebar filters or technical spec panels) are defined by the light gray background (#F8F9FA) instead of being "lifted" off the page.
- **Hard Shadows (Optional):** If depth is required for interactive elements (like a dropdown or modal), use a sharp, 2px offset shadow with high transparency (10% black) and no blur, mimicking a physical edge.

## Shapes

The design system utilizes **Sharp (0px)** corners for all primary UI elements. 

- **Rationale:** Right angles evoke precision, engineering, and architectural stability. This distinguishes the brand from consumer-facing "soft" lifestyle brands and aligns it with industrial manufacturing equipment.
- **Application:** Product images, buttons, input fields, and containers must maintain strict 90-degree corners. 
- **Exceptions:** Only the circular certification seals (FDA/EEC) may use rounded forms to maintain their official, stamped identity.

## Components

### Buttons
- **Primary:** Solid Navy (#0F172A) background with white text. Sharp corners.
- **Secondary:** Transparent background with 1px Navy border.
- **Tertiary:** Pure text with an underline on hover, used for "Download Specs."

### Product Cards
- **Structure:** No shadow. 1px border (#E2E8F0). The product image should occupy the top 70% of the card on a Pure White background. 
- **Metadata:** SKU and MOQ (Minimum Order Quantity) should be displayed in `label-caps` for quick scanning.

### Input Fields & Selects
- 1px border. Focus state uses a 2px Navy border. No glow or outer shadow.
- Placeholder text in `text-muted_hex`.

### Certification Badges
- These should be presented in a dedicated "Trust Bar" on product pages.
- Standardized heights (e.g., 32px) to ensure uniform visual weight.

### Technical Specification Tables
- Alternating row stripes using #F8F9FA.
- High-contrast headers with Navy text to separate technical data from general descriptions.

### Inventory Labels
- Use Forest Green (#15803D) for "In Stock" and "Certified" labels to provide a quick, positive visual signal.