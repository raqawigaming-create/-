---
name: مصاريفي (Masarifi)
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#3d4a3d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#6d7b6c'
  outline-variant: '#bccbb9'
  surface-tint: '#006e2f'
  primary: '#006e2f'
  on-primary: '#ffffff'
  primary-container: '#22c55e'
  on-primary-container: '#004b1e'
  inverse-primary: '#4ae176'
  secondary: '#b61722'
  on-secondary: '#ffffff'
  secondary-container: '#da3437'
  on-secondary-container: '#fffbff'
  tertiary: '#005ac2'
  on-tertiary: '#ffffff'
  tertiary-container: '#82abff'
  on-tertiary-container: '#003d88'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#6bff8f'
  primary-fixed-dim: '#4ae176'
  on-primary-fixed: '#002109'
  on-primary-fixed-variant: '#005321'
  secondary-fixed: '#ffdad7'
  secondary-fixed-dim: '#ffb3ad'
  on-secondary-fixed: '#410004'
  on-secondary-fixed-variant: '#930013'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#adc6ff'
  on-tertiary-fixed: '#001a42'
  on-tertiary-fixed-variant: '#004395'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: plusJakartaSans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
  headline-lg:
    fontFamily: plusJakartaSans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: plusJakartaSans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: plusJakartaSans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: plusJakartaSans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: plusJakartaSans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-sm:
    fontFamily: plusJakartaSans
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
  unit: 4px
  container-margin: 20px
  gutter: 16px
  card-padding: 16px
  stack-gap: 12px
---

## Brand & Style

The design system is centered on financial clarity, trust, and ease of use for an Arabic-speaking audience. The personality is **Modern Minimalism**—it strips away unnecessary visual noise to help users focus on their financial health without feeling overwhelmed.

The target audience consists of individuals looking for a reliable, professional, yet approachable tool to track daily expenses. The UI evokes a sense of **stability and control** through a systematic layout, balanced white space, and a refined color palette. The aesthetic follows a "Clean Corporate" direction, utilizing subtle depth and high-quality typography to establish authority and reliability.

## Colors

The color strategy uses semantic reinforcement to provide immediate feedback on financial status.

- **Primary (#22C55E):** Represents growth, income, and positive balances. Used for CTA buttons, success states, and "Money In" indicators.
- **Secondary (#EF4444):** Reserved strictly for "Money Out," negative balances, and critical alerts.
- **Tertiary (#3B82F6):** A professional blue used for information, transfers, or neutral categories to avoid color fatigue.
- **Surface & Background:** In light mode, use a very soft gray (#F8FAFC) for backgrounds and pure white (#FFFFFF) for cards to create a clear separation.
- **Dark Mode Support:** In dark mode, use #0F172A as the primary background. Surfaces should be #1E293B. Borders should use a low-opacity white (10%) to maintain definition.

## Typography

The design system utilizes **Plus Jakarta Sans** for its geometric clarity and friendly proportions, which pairs exceptionally well with modern Arabic typefaces like Cairo or Tajawal (to be implemented via system-fallback).

- **Directionality:** All typography must strictly adhere to RTL (Right-to-Left) alignment.
- **Numbers:** Use high-legibility numerals. In financial contexts, ensure "Tabular Lining" figures are used so currency amounts align vertically in lists.
- **Weight Strategy:** Use Bold/700 for balance totals and Section headers. Use Medium/500 for labels and Regular/400 for secondary descriptions.

## Layout & Spacing

The design system follows a **8px soft grid** to ensure consistency across the Android ecosystem.

- **Layout Model:** A fluid grid system. For mobile, use a 4-column structure with 20px side margins. 
- **RTL Considerations:** Layouts must flip horizontally. Icons that indicate direction (arrows, chevrons) must be mirrored.
- **Touch Targets:** All interactive elements (buttons, list items) maintain a minimum height of 48dp to ensure ease of use.
- **Visual Rhythm:** Use generous vertical spacing (stack-gap) between transaction groups to reduce cognitive load.

## Elevation & Depth

This design system uses **Tonal Layers** supplemented by very soft, diffused shadows. 

- **Level 0 (Background):** Solid color (#F8FAFC), no shadow.
- **Level 1 (Cards/Surface):** Used for transaction items and main content blocks. Uses a very subtle shadow: `Y: 2, Blur: 8, Opacity: 0.05, Color: #000`.
- **Level 2 (Active States/Modals):** For bottom sheets and floating action buttons. Uses a more pronounced shadow: `Y: 4, Blur: 16, Opacity: 0.10, Color: #000`.
- **Interaction:** On press, cards should not lift; instead, apply a subtle inner-tint or "ripple" effect to maintain the flat, modern aesthetic.

## Shapes

The shape language is **Rounded**, reflecting a friendly and accessible personality while maintaining structural integrity.

- **Components:** Standard buttons, input fields, and small cards use a 0.5rem (8px) corner radius.
- **Large Surfaces:** Main dashboard cards and bottom sheets use the `rounded-xl` (1.5rem / 24px) setting to create a softer, more modern "app container" feel.
- **Status Indicators:** Chips for categories (e.g., "Food", "Rent") use pill-shapes (full rounding) to differentiate them from interactive buttons.

## Components

### Buttons
- **Primary:** Full width, high-contrast (#22C55E) with white text. 12px vertical padding.
- **Ghost:** Used for "Cancel" or "Secondary" actions. No fill, thin 1px border using the neutral-300 color.

### Cards (Transaction Item)
- White background (or #1E293B in dark mode).
- Leading element: Icon inside a soft-colored circle (e.g., Green for income).
- Center: Title (Bold) and Subtitle (Light).
- Trailing: Amount. If negative, use Secondary Red with a minus sign. If positive, use Primary Green with a plus sign.

### Input Fields
- Outlined style. The border turns Primary Green on focus.
- Labels are always right-aligned above the input field.
- Error states use a Secondary Red border and a small helper text below.

### Bottom Navigation
- Fixed at the bottom of the screen.
- Icons: Use a "Linear" style for inactive states and a "Filled" style for the active state.
- The active tab is tinted with the Primary color.

### Progress Bars
- Used for "Budgeting" views.
- Background: A light version of the neutral color.
- Fill: Changes from Green to Yellow to Red as the user approaches their spending limit.