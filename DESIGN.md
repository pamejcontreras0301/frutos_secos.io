---
name: Terra & Nuez
colors:
  surface: '#fdf9f3'
  surface-dim: '#dddad4'
  surface-bright: '#fdf9f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ed'
  surface-container: '#f1ede7'
  surface-container-high: '#ebe8e2'
  surface-container-highest: '#e6e2dc'
  on-surface: '#1c1c18'
  on-surface-variant: '#4f453e'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0ea'
  outline: '#81756d'
  outline-variant: '#d3c3bb'
  surface-tint: '#755846'
  primary: '#321d0f'
  on-primary: '#ffffff'
  primary-container: '#4a3222'
  on-primary-container: '#bc9a85'
  inverse-primary: '#e4bfa9'
  secondary: '#825500'
  on-secondary: '#ffffff'
  secondary-container: '#fdbe65'
  on-secondary-container: '#754c00'
  tertiary: '#092815'
  on-tertiary: '#ffffff'
  tertiary-container: '#203e29'
  on-tertiary-container: '#88a98e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcc7'
  primary-fixed-dim: '#e4bfa9'
  on-primary-fixed: '#2b1709'
  on-primary-fixed-variant: '#5b4130'
  secondary-fixed: '#ffddb4'
  secondary-fixed-dim: '#fabb62'
  on-secondary-fixed: '#291800'
  on-secondary-fixed-variant: '#633f00'
  tertiary-fixed: '#c8ebcd'
  tertiary-fixed-dim: '#adcfb2'
  on-tertiary-fixed: '#03210e'
  on-tertiary-fixed-variant: '#2f4d37'
  background: '#fdf9f3'
  on-background: '#1c1c18'
  surface-variant: '#e6e2dc'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  price-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '700'
    lineHeight: 24px
  price-md:
    fontFamily: DM Sans
    fontSize: 15px
    fontWeight: '700'
    lineHeight: 20px
  label-lg:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: DM Sans
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 0.75rem
  margin: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style

This design system embodies an artisanal, organic, and grounded personality tailored for a mobile e-commerce catalog of dried fruits and nuts (*frutos secos*). The target audience values provenance, natural ingredients, and unhurried quality—shoppers who appreciate small-batch roasting, transparent sourcing, and wholesome snacking.

The visual language blends **Warm Minimalism** with **Organic Tactility**:
- **Minimalism** provides generous creamy whitespace, uncluttered product grids, and clear typographic hierarchy so the natural textures and colors of the ingredients remain the hero.
- **Organic Tactility** softens the digital experience through rounded, pebble-like shapes, warm earth-toned surfaces, and subtle tonal layering that evokes kraft paper, raw linen, and roasted shells.

The UI should evoke a sense of warmth, freshness, and trust—feeling less like a sterile supermarket and more like a curated neighborhood pantry.

## Colors

The palette is drawn directly from roasted nuts, raw honey, natural parchment, and botanical foliage.

- **Primary (`#4A3222` — Rich Walnut Brown):** Used for primary text, high-emphasis headlines, primary action buttons (e.g., "Add to Cart"), and active navigation states. It provides strong contrast against the creamy background without the harshness of pure black.
- **Secondary (`#D49A45` — Warm Almond / Honey Gold):** Reserved for promotional highlights, star ratings, "Bestseller" or "Artisanal" badges, and subtle accent indicators.
- **Tertiary (`#2C4A34` — Deep Forest Green):** Used for organic/sustainability badges, stock availability indicators ("In Stock"), and secondary callouts that reinforce freshness and natural origin.
- **Neutral (`#FAF6F0` — Creamy Off-White):** The foundational canvas color. Surface containers step slightly warmer or lighter (e.g., `#FFFFFF` for elevated product cards or `#F3ECE1` for recessed filter bars) to create gentle separation without heavy lines.

## Typography

The typographic pairing balances approachable warmth with crisp, scannable legibility for mobile shopping.

- **Headlines (`Plus Jakarta Sans`):** Its subtly rounded terminals and open counters feel welcoming and organic, ideal for category headers, product titles, and editorial banners.
- **Body & Labels (`DM Sans`):** A clean, low-contrast geometric sans-serif that remains highly legible at small mobile sizes.
- **Pricing & Numerals:** `price-lg` and `price-md` should always use tabular numerals (`font-variant-numeric: tabular-nums`) so prices align cleanly across product cards, weight selectors, and cart summaries.
- **Badges:** `label-sm` is used in uppercase with `0.04em` letter-spacing for product badges (e.g., `RAW`, `ROASTED`, `ORGANIC`) to ensure instant scannability.

## Layout & Spacing

This design system uses a **Fluid Grid** optimized for mobile-first e-commerce browsing, ensuring product photography and pricing have ample breathing room.

- **Mobile (< 640px):** 4-column fluid grid with `1rem` (`16px`) outer margins and `0.75rem` (`12px`) gutters. Product catalogs default to a 2-column card layout (2 columns per card), while featured bundles or editorial banners span all 4 columns.
- **Tablet (640px – 1024px):** 8-column fluid grid with `1.5rem` margins and `1rem` gutters, expanding product grids to 3 or 4 cards per row.
- **Desktop (> 1024px):** 12-column fluid grid capped at a comfortable reading/browsing width (`1280px`), with `2rem` margins and `1.25rem` gutters.

Vertical rhythm relies on `space-md` (`1rem`) between related elements inside a card and `space-lg` (`1.5rem`) to `space-xl` (`2rem`) between distinct catalog sections.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layers** paired with **Warm Ambient Shadows** and **Low-Contrast Ghost Borders**.

- **Tonal Layers:** The base canvas sits at `#FAF6F0`. Interactive cards and product tiles sit on pure warm white (`#FFFFFF`) or soft parchment (`#F3ECE1`) to create natural, shadow-free separation.
- **Ambient Shadows:** Reserved strictly for floating or sticky elements—such as the sticky bottom cart summary bar, floating filter pills, and active modal sheets. Shadows use a warm walnut tint (`rgba(74, 50, 34, 0.08)`) with a soft `16px`–`24px` blur radius and `4px`–`8px` vertical offset.
- **Ghost Borders:** Product cards and input fields may use a subtle `1px` border in `#4A3222` at `8%`–`12%` opacity to define edges cleanly on light backgrounds without visual clutter.

## Shapes

A **Rounded** shape language (`roundedness: 2`) softens the grid and reinforces the organic, natural character of whole nuts and dried fruits.

- **Base (`0.5rem` / `8px`):** Used for input fields, checkboxes, and small quantity steppers.
- **Large (`1rem` / `16px`):** Applied to product cards, image containers, and category tiles.
- **Extra Large (`1.5rem` / `24px`):** Reserved for bottom sheets, promotional hero banners, and floating cart bars.
- **Pill (`9999px`):** Used for primary CTA buttons, filter chips, and product badges to give them a tactile, approachable feel.

## Components

- **Buttons:** Primary actions (e.g., "Add to Cart", "Checkout") use pill-shaped containers filled with Rich Walnut Brown (`#4A3222`) and `#FAF6F0` text. Secondary actions use a ghost border (`#4A3222` at 20% opacity) with walnut text. Quick-add "+" buttons on product cards are compact `32px` circular pills.
- **Chips:** Category filters (e.g., "Almonds", "Walnuts", "Dried Figs") and weight selectors (`100g`, `250g`, `500g`, `1kg`) use pill-shaped chips. Inactive chips sit on `#F3ECE1`; active chips invert to `#4A3222` with `#FAF6F0` text.
- **Product Cards:** Built on `#FFFFFF` with `1rem` (`rounded-lg`) corners and a subtle ghost border. Top-left corners house `label-sm` badges (e.g., Deep Forest Green `#2C4A34` for "Organic" or Honey Gold `#D49A45` for "Bestseller"). Below the 1:1 or 4:5 product image, display the title (`headline-sm` or `body-md` bold), origin/weight subtitle (`body-sm`), and `price-md` aligned opposite the quick-add button.
- **Lists:** Cart items and order summaries use clean horizontal rows separated by `1px` dividers (`#4A3222` at 8% opacity) with `space-md` vertical padding.
- **Checkboxes & Radio Buttons:** Use `0.5rem` rounded squares for checkboxes and circles for radios, with `#4A3222` fill when selected and a `2px` `#4A3222` (30% opacity) stroke when unselected.
- **Input Fields:** Search bars and checkout inputs use `0.5rem` (`8px`) roundedness, a `#FFFFFF` background, and a `1px` ghost border that transitions to `#4A3222` on focus.
- **Sticky Cart Bar:** A floating `rounded-xl` bar anchored above the mobile safe area, using `#4A3222` fill, `#FAF6F0` text, tabular item count/total, and a warm ambient shadow.