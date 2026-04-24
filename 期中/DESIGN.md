---
name: Chongqing Modern
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#5b403c'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#8f706b'
  outline-variant: '#e3beb8'
  surface-tint: '#b62315'
  primary: '#8f0300'
  on-primary: '#ffffff'
  primary-container: '#b32113'
  on-primary-container: '#ffc8bf'
  inverse-primary: '#ffb4a8'
  secondary: '#a04100'
  on-secondary: '#ffffff'
  secondary-container: '#fe7f3a'
  on-secondary-container: '#652600'
  tertiary: '#474443'
  on-tertiary: '#ffffff'
  tertiary-container: '#5f5c5a'
  on-tertiary-container: '#dad5d2'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410100'
  on-primary-fixed-variant: '#930400'
  secondary-fixed: '#ffdbcc'
  secondary-fixed-dim: '#ffb693'
  on-secondary-fixed: '#351000'
  on-secondary-fixed-variant: '#7a3000'
  tertiary-fixed: '#e7e1de'
  tertiary-fixed-dim: '#cbc5c3'
  on-tertiary-fixed: '#1d1b1a'
  on-tertiary-fixed-variant: '#494644'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Work Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin: 64px
  container-max: 1280px
---

## Brand & Style

The brand personality of the design system is "Authentic Heat, Modern Simplicity." It captures the soul of Chongqing's vibrant culinary scene—characterized by intensity, spice, and bold flavors—and translates it into a sophisticated digital experience. The target audience includes food enthusiasts, urban professionals, and travelers seeking authentic cultural experiences through high-quality photography and clean information architecture.

The visual style is a blend of **Minimalism** and **Corporate/Modern**. It utilizes vast amounts of whitespace to let high-fidelity food photography act as the primary visual anchor. The interface is intentionally understated to ensure the richness of the deep reds and spicy oranges does not overwhelm the user, creating an "appetizing" environment that feels premium yet accessible.

## Colors

The palette is derived directly from the rich, layered tones of chili oil and Sichuan peppercorns found in the reference imagery.

- **Primary (Chili Red):** A deep, saturated red used for primary calls to action, brand iconography, and key accents.
- **Secondary (Spicy Orange):** A vibrant orange used for secondary buttons, status indicators (like "highly recommended"), and hover states to evoke the warmth of the broth.
- **Tertiary (Silk Cream):** A very soft, warm off-white used for subtle background sections to break up pure white and add a tactile quality.
- **Neutral (Charcoal):** A sophisticated grey-black used for all primary typography and thin borders to provide high contrast against the white canvas.

## Typography

This design system uses a dual-language typographic approach. **Noto Serif** is selected for headlines to provide an elegant, editorial feel that complements traditional Chinese characters. Its refined serifs evoke a sense of heritage and high-quality craftsmanship. 

For functional text and body copy, **Work Sans** provides a grounded and professional sans-serif foundation. It is highly legible at small sizes, ensuring that ingredient lists and restaurant details are easily scannable. Chinese text should always prioritize Noto Serif for titles and a system-standard sans-serif for body descriptions to maintain the clean, modern aesthetic.

## Layout & Spacing

The design system employs a **Fixed Grid** model for desktop views, centered with generous margins to create a focused, gallery-like reading experience. 

- **Grid:** A 12-column grid with 24px gutters.
- **Rhythm:** An 8px linear scale (8, 16, 24, 32, 48, 64) governs all padding and margin decisions. 
- **White Space:** Large vertical gaps (64px+) are used between major content sections to prevent visual clutter and emphasize the high-quality photography.
- **Image Treatment:** Photography should either span the full container width or 8 columns to establish clear visual hierarchy.

## Elevation & Depth

To maintain a "clean and appetizing" look, depth is used sparingly. This design system avoids heavy drop shadows in favor of:

1.  **Ambient Shadows:** Used only for interactive cards on hover. These are extremely soft, with a large blur radius (32px) and low opacity (8%) using the Charcoal neutral color.
2.  **Thin Borders:** 1px solid borders in a very light grey (#E0E0E0) define card boundaries and input fields without adding visual weight.
3.  **Tonal Layering:** The Silk Cream tertiary color is used to create "sunken" or "raised" sections without needing shadows, relying on color blocks to separate content.

## Shapes

The shape language is **Soft**. A subtle 4px (0.25rem) corner radius is applied to buttons and small UI elements to take the "edge" off the minimalism while maintaining a professional, structured look. 

Food photography containers may use a larger radius (8px or 12px) to feel more inviting, but the overall architecture remains governed by crisp, straight lines and subtle softening at the vertices.

## Components

- **Buttons:** Primary buttons use a solid Chili Red background with white Noto Serif text. Secondary buttons use a Charcoal border with Work Sans text. All buttons have a subtle 4px corner radius.
- **Food Cards:** Feature a top-heavy layout with a 4:3 aspect ratio image. The title is in Noto Serif directly below the image, followed by a short description in Work Sans. On hover, the card lifts slightly with an ambient shadow.
- **Chips/Tags:** Used for flavor profiles (e.g., "Extra Spicy"). These use the Spicy Orange color with 50% opacity backgrounds and dark text for high legibility without distracting from primary CTAs.
- **Input Fields:** Clean 1px Charcoal borders that thicken to 2px when focused. No shadows are applied to inputs.
- **Chinese Headline Accents:** A vertical Chili Red line (2px wide) should accompany major Chinese headings to reinforce the brand's authentic roots.
- **Iconography:** Thin-stroke (1.5pt) icons in Charcoal. Avoid filled icons to maintain the airy, minimalist aesthetic.