---
name: Chartered British Excellence
colors:
  surface: '#fbf8fa'
  surface-dim: '#dcd9db'
  surface-bright: '#fbf8fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f4'
  surface-container: '#f0edef'
  surface-container-high: '#eae7e9'
  surface-container-highest: '#e4e2e3'
  on-surface: '#1b1b1d'
  on-surface-variant: '#45474c'
  inverse-surface: '#303032'
  inverse-on-surface: '#f3f0f2'
  outline: '#75777d'
  outline-variant: '#c5c6cd'
  surface-tint: '#545f73'
  primary: '#091426'
  on-primary: '#ffffff'
  primary-container: '#1e293b'
  on-primary-container: '#8590a6'
  inverse-primary: '#bcc7de'
  secondary: '#9b4500'
  on-secondary: '#ffffff'
  secondary-container: '#fd8a42'
  on-secondary-container: '#682c00'
  tertiary: '#1e1200'
  on-tertiary: '#ffffff'
  tertiary-container: '#35260c'
  on-tertiary-container: '#a38c6a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e3fb'
  primary-fixed-dim: '#bcc7de'
  on-primary-fixed: '#111c2d'
  on-primary-fixed-variant: '#3c475a'
  secondary-fixed: '#ffdbca'
  secondary-fixed-dim: '#ffb68e'
  on-secondary-fixed: '#331200'
  on-secondary-fixed-variant: '#763300'
  tertiary-fixed: '#fadfb8'
  tertiary-fixed-dim: '#ddc39d'
  on-tertiary-fixed: '#271902'
  on-tertiary-fixed-variant: '#564427'
  background: '#fbf8fa'
  on-background: '#1b1b1d'
  surface-variant: '#e4e2e3'
typography:
  display-lg:
    fontFamily: Libre Caslon Text
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Libre Caslon Text
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  headline-lg-mobile:
    fontFamily: Libre Caslon Text
    fontSize: 28px
    fontWeight: '400'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Libre Caslon Text
    fontSize: 24px
    fontWeight: '400'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  unit-xs: 4px
  unit-sm: 8px
  unit-md: 16px
  unit-lg: 24px
  unit-xl: 48px
  unit-xxl: 80px
---

## Brand & Style
The design system is rooted in the "Aspirational & Authentic" narrative, specifically tailored for a high-end UK accounting context. It rejects the hyper-modern, disposable aesthetic of tech startups in favor of a "High-End London Firm" feel. The brand evokes professional rigor, historical stability, and financial clarity.

The visual style is **Corporate Modern with Editorial influence**. It utilizes generous whitespace to create "breathing room" for complex financial data, ensuring the user feels a sense of calm and control. The aesthetic is defined by crisp lines, high-quality typography, and a "Bone & Slate" palette that feels established and trustworthy.

## Colors
The palette is restrained and intentional, designed to mirror the interior of a modern Mayfair office.

- **Chartered Blue (#1E293B):** Used for primary headings, navigation, and core actions. It represents authority and depth.
- **Oxford Gold (#B45309):** A high-value accent used sparingly for final "Submit" actions or "Premium" feature highlights. It must never be the dominant color.
- **Bone Surface (#F9FAFB):** A soft, warm off-white that reduces eye strain and distinguishes the UI from generic "web white."
- **Warm Grey Borders (#E2E8F0):** Extremely subtle dividers that provide structure without creating visual noise.

## Typography
The typography strategy employs a "High-Contrast Pairing" to balance tradition with utility.

- **Headings:** Use *Libre Caslon Text*. This serif face provides an authoritative, literary, and distinctly British feel. It should be used for all page titles and section headers to establish the firm's heritage.
- **Body & Data:** Use *Inter*. For accounting and financial tables, legibility is paramount. Inter provides a clean, neutral, and highly functional experience for reading numbers and dense reports.
- **Labels:** Small labels and captions use Inter in a semi-bold weight with slight tracking (letter-spacing) to maintain a modern, organized structure.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to maintain a sense of "composed stability." 

- **Grid:** A 12-column grid with a maximum container width of 1280px.
- **Rhythm:** Spacing is "Generous." Use `unit-xl` (48px) and `unit-xxl` (80px) for vertical section padding to prevent the UI from feeling cluttered.
- **Mobile:** On mobile devices, margins shrink to 20px, and vertical spacing is reduced to `unit-lg` to ensure content remains accessible without excessive scrolling.

## Elevation & Depth
In this design system, depth is achieved through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Surfaces:** Use a two-tier surface system. The background is `#F9FAFB`. Main content "Cards" or containers are pure white `#FFFFFF`.
- **Borders:** Instead of shadows, use 1px borders in `#E2E8F0` to define boundaries. 
- **Subtle Elevation:** For interactive elements like dropdowns or modals, use a very soft, diffused shadow: `0px 10px 15px -3px rgba(0, 0, 0, 0.05)`. This keeps the UI looking light and sophisticated.

## Shapes
To maintain professional rigor and the "High-End Firm" aesthetic, shapes are kept **Soft but Disciplined**. 

- **Base Radius:** 4px (0.25rem). This subtle rounding takes the "edge" off the digital feel without appearing bubbly or overly friendly. 
- **Exceptions:** Form inputs and primary buttons follow this 4px rule. Small decorative elements like tags or chips can use a 2px radius for a sharper, more technical appearance.

## Components
- **Buttons:** Primary buttons use 'Chartered Blue' with white text. High-value CTAs (e.g., "Approve Audit") use 'Oxford Gold'. All buttons use a 4px corner radius and 16px horizontal padding.
- **Input Fields:** Use a white background with a `#E2E8F0` border. On focus, the border changes to 'Chartered Blue'. Labels are always placed above the field in Inter (14px, Medium).
- **Cards:** White background, 1px warm-grey border, no shadow. Use for grouping financial data or client details.
- **Data Tables:** These are the "Workhorse" of the system. Use light grey horizontal dividers only (no vertical lines). Row hover state should be a subtle `#F1F5F9`.
- **Status Indicators:** Use refined, muted versions of success (sage), error (crimson), and warning (amber) to maintain the premium feel. Avoid neon or overly bright "system" colors.