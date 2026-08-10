# Design System Specification

## 1. Overview & Creative North Star: "Atmospheric Precision"

The design system is built upon the concept of **Atmospheric Precision**. It rejects the industrial rigidity of standard dashboard templates in favor of an editorial, high-tech experience that feels both airy and authoritative. 

By prioritizing "breathing room" (negative space) and layered translucency, we transform data into a premium narrative. We break the "generic" look through intentional asymmetry—placing high-contrast typography against soft, blurred backgrounds. This system doesn't just display information; it curates it within a digital environment that feels like a precision instrument encased in glass.

---

## 2. Colors & Tonal Architecture

Our palette is anchored in a sophisticated range of cool whites and deep blues, punctuated by a high-energy accent red.

### The "No-Line" Rule
To maintain a high-end editorial feel, **1px solid borders are strictly prohibited for sectioning.** Boundaries must be defined through:
*   **Background Shifts:** Distinguish sections by moving from `background` (#faf8ff) to `surface_container_low` (#f2f3ff).
*   **Tonal Transitions:** Use soft color blocks to create zones of focus.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of fine materials. Depth is created by nesting surface tiers:
1.  **Base Layer:** `background` (#faf8ff).
2.  **Section Layer:** `surface_container_low` (#f2f3ff) for large structural areas.
3.  **Content Cards:** `surface_container_lowest` (#ffffff) to provide a "pop" of clean white.
4.  **Interactive Elements:** `surface_bright` to draw the eye.

### The "Glass & Gradient" Rule
Standard flat colors lack "soul." To achieve a high-tech finish:
*   **Glassmorphism:** Use semi-transparent white (e.g., `surface_container_lowest` at 70% opacity) with a `backdrop-filter: blur(20px)`. This is mandatory for floating navigation, modals, and overlay tooltips.
*   **Signature Gradients:** For primary CTAs and hero highlights, utilize a subtle linear gradient transitioning from `primary` (#002657) to `primary_container` (#1b3c71). This adds a metallic, premium depth.

---

## 3. Typography: Editorial Authority

The typographic system pairs the geometric modernism of **Plus Jakarta Sans** with the utilitarian precision of **Inter**.

*   **Display & Headlines (Plus Jakarta Sans):** Used for "The Hook." Large scale differences between `display-lg` (3.5rem) and `headline-sm` (1.5rem) create an editorial rhythm. Tracking should be slightly tightened (-0.02em) for large displays to feel "locked in."
*   **Body & Labels (Inter):** Used for "The Data." Inter provides maximum legibility at smaller scales. 
*   **The Hierarchy Goal:** Use `title-lg` in Inter Bold for data points, paired with `label-md` in `on_surface_variant` (#43474f) to create a clear "Property: Value" relationship without needing lines.

---

## 4. Elevation & Depth

We convey importance through **Tonal Layering** rather than heavy drop shadows.

### The Layering Principle
Achieve lift by stacking surface tokens. A `surface_container_highest` (#dae2fd) element placed on a `surface` background creates an immediate visual hierarchy through color density rather than artificial shadows.

### Ambient Shadows
When an element must float (e.g., a primary modal):
*   **Shadow Specs:** Use extra-diffused blurs (30px–60px).
*   **Opacity:** Keep between 4% and 8%.
*   **Tinting:** Never use pure black. The shadow must be a tinted version of `on_surface`, creating a soft, natural atmospheric occlusion.

### The "Ghost Border" Fallback
If a container requires a border for accessibility, use a **Ghost Border**: 
*   Token: `outline_variant` (#c4c6d1) at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary_container`), `on_primary` text, `xl` (1.5rem) roundedness.
*   **Secondary:** `surface_container_highest` fill with `primary` text. No border.
*   **Tertiary:** Transparent background, `primary` text, with a subtle `surface_variant` hover state.

### Cards & Lists
*   **Constraint:** Dividers/Lines are forbidden. 
*   **Styling:** Use 24px–32px of vertical padding to separate list items. 
*   **Grouping:** Use a subtle background shift (`surface_container_low`) to group related items into a single "visual pod."

### Input Fields
*   **Default State:** `surface_container_highest` background, no border, `md` roundedness.
*   **Active State:** A 2px "Ghost Border" using `surface_tint` (#405e95) at 40% opacity and a subtle internal glow.
*   **Error State:** Text in `secondary` (#b91007), with a soft `secondary_container` background tint.

### Atmospheric Glass Overlays (Custom Component)
For high-tech data visualization, use "Glass Tiles":
*   **Background:** White at 60% opacity.
*   **Blur:** 16px Backdrop Blur.
*   **Edge:** A top-weighted 1px Ghost Border to simulate light catching the edge of the glass.

---

## 6. Do’s and Don’ts

### Do
*   **Do** use asymmetrical layouts (e.g., a left-aligned headline with a right-aligned floating glass card) to break the "template" feel.
*   **Do** prioritize white space. If a layout feels "crowded," remove an element rather than shrinking it.
*   **Do** use `secondary` (#b91007) sparingly. It is a "laser pointer"—only for errors or high-priority alerts.

### Don’t
*   **Don’t** use pure black (#000000) for text. Use `on_surface` (#131b2e) to maintain tonal harmony.
*   **Don’t** use standard "drop shadows" with high opacity. They muddy the airy aesthetic.
*   **Don’t** use 1px dividers to separate content. Use the spacing scale or background color shifts.
*   **Don’t** center-align long-form body text. Keep it editorial (left-aligned) for professional readability.