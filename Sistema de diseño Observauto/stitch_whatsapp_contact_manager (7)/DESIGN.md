# Design System Strategy: High-End Editorial Desktop

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Editorial Architect."** 

We are moving away from the standard "dashboard" feel and into a space that feels curated, authoritative, and spacious. By leveraging high-contrast typography scales and sophisticated tonal layering, we transform a utility tool into a premium professional experience. The system breaks the traditional rigid grid through intentional asymmetry—using generous white space to allow the vibrant primary blue and red accents to function as navigational beacons rather than just decoration.

## 2. Colors
Our palette is rooted in a deep, authoritative blue and a vibrant, action-oriented red. However, the sophistication lies in the neutral "Surface" ecosystem that supports these colors.

### The Foundation
- **Primary:** `#002657` (Deep Authority)
- **Primary Container:** `#1B3C71` (Active Brand)
- **Tertiary (Accent):** `#E43524` (Urgency & Action - derived from brand red)
- **Background:** `#F7F9FB` (Cool, clean canvas)

### The "No-Line" Rule
To achieve a high-end editorial feel, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined solely through background color shifts or tonal transitions. Use `surface_container_low` sections to house content against a `surface` background. 

### Surface Hierarchy & Nesting
Treat the UI as physical layers. Depth is achieved by nesting surface tiers:
- **Level 0 (Base):** `surface` (`#F7F9FB`)
- **Level 1 (Sectioning):** `surface_container_low` (`#F2F4F6`)
- **Level 2 (Cards):** `surface_container_lowest` (`#FFFFFF`)

### The "Glass & Gradient" Rule
For the top navigation and floating utility menus (like the profile dropdown), use **Subtle Glassmorphism**. Use a semi-transparent `surface` color with a `20px` backdrop-blur. 
*Note: Use a subtle linear gradient from `primary` to `primary_container` for hero CTA buttons to provide a "soul" that flat colors lack.*

## 3. Typography
We utilize a pairing of **Plus Jakarta Sans** for structure and **Inter** for utility.

| Level | Token | Font | Size | Character |
| :--- | :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | Plus Jakarta Sans | 3.5rem | Bold, Editorial impact |
| **Headline** | `headline-md` | Plus Jakarta Sans | 1.75rem | Clear section headers |
| **Title** | `title-lg` | Inter | 1.375rem | Strong card titles |
| **Body** | `body-md` | Inter | 0.875rem | Optimized for legibility |
| **Label** | `label-sm` | Inter | 0.6875rem | Metadata and captions |

The typography hierarchy conveys brand identity by keeping headers "Grand" and body text "Functional." Always use `on_surface_variant` (`#43474F`) for secondary body text to reduce visual noise.

## 4. Elevation & Depth
In this system, depth is a feeling, not a structure.

- **The Layering Principle:** Place a `surface_container_lowest` (White) card on top of a `surface_container_low` (Light Grey) background. This creates a natural "lift" without the need for heavy shadows.
- **Ambient Shadows:** When a card requires a floating effect, use an extra-diffused shadow. 
    - *Spec:* `0px 12px 32px rgba(25, 28, 30, 0.06)`
    - This mimics natural light rather than a digital drop shadow.
- **The "Ghost Border" Fallback:** If a container requires definition against an identical background color, use a "Ghost Border": `outline_variant` at **15% opacity**. Never use a 100% opaque border.

## 5. Components

### Navigation Bar
- **Style:** Glassmorphic background (80% opacity `surface_container_lowest`).
- **Layout:** Logo left-aligned; Utility/Profile menu right-aligned. No bottom border; use a subtle ambient shadow.

### Primary Actions (Buttons)
- **Primary:** Gradient fill (`primary` to `primary_container`), `xl` roundedness (1.5rem), `on_primary` text.
- **Secondary:** Ghost style. No fill, `outline` token at 20% opacity.
- **Action Chips:** Use `secondary_container` for the background and `on_secondary_container` for text. Roundedness: `full`.

### Input Fields
- **Style:** `surface_container_low` background with a `sm` (0.25rem) corner radius.
- **Interaction:** On focus, transition background to `surface_container_lowest` and apply a 1px `primary` ghost border (20% opacity).

### Cards & Lists
- **Rule:** Forbid divider lines.
- **Spacing:** Use vertical white space (32px or 48px) to separate content blocks. 
- **Lists:** Use alternating tonal shifts (zebra striping) between `surface` and `surface_container_low` for high-density data tables.

### Tooltips & Overlays
- **Style:** Dark mode contrast. Use `inverse_surface` with `inverse_on_surface` text. Apply `md` (0.75rem) roundedness.

## 6. Do's and Don'ts

### Do
- **Do** use `Plus Jakarta Sans` for all numbers in dashboards to give them an "executive" feel.
- **Do** use the `tertiary` (Red) color sparingly—only for destructive actions or critical alerts.
- **Do** maximize white space. If a layout feels "tight," double the padding.

### Don't
- **Don't** use black (`#000000`) for text. Use `on_surface` (`#191C1E`) for maximum premium readability.
- **Don't** use standard "Box Shadows." Always use the Ambient Shadow spec mentioned in Section 4.
- **Don't** use 1px dividers to separate items in a list. Use a 12px-16px gap and subtle background hover states instead.
- **Don't** use sharp corners. The minimum roundedness should be `DEFAULT` (0.5rem) to maintain the "Soft Minimalism" aesthetic.