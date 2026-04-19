# Design System Document: The Sacred Editorial

## 1. Overview & Creative North Star
**Creative North Star: "The Digital Sanctuary"**
This design system moves away from the "corporate" look of traditional religious websites, leaning instead into a high-end, editorial experience. We are building a "Digital Sanctuary"—a space defined by intentional silence, architectural depth, and a reverence for content. 

The aesthetic is driven by **Atmospheric Asymmetry**. Rather than rigid, centered grids, we utilize wide margins, overlapping elements (where a serif headline might gently overlap a glass-textured image), and a hierarchy that favors white space as a functional element of worship. The goal is to make the user feel a sense of peace and professional excellence from the first pixel.

---

## 2. Colors & Surface Philosophy
The palette utilizes a foundation of deep, contemplative blues (`primary`), pure light (`surface`), and divine light (`tertiary` gold).

### The "No-Line" Rule
**Lines are a failure of layout.** To maintain a premium, spiritual feel, 1px solid borders for sectioning are strictly prohibited. Boundaries must be defined solely through background color shifts. Use `surface_container_low` for sections that need to sit subtly apart from the main `surface` background.

### Surface Hierarchy & Nesting
Think of the UI as layers of fine paper.
- **Base Layer:** `surface` (#f8f9fa)
- **Content Blocks:** Use `surface_container_low` (#f3f4f5) to create soft zones for different ministry areas.
- **Nested Focus:** Use `surface_container_highest` (#e1e3e4) for small inset elements like "Current Sermon" sidebars.

### The "Glass & Gradient" Rule
To elevate the "spiritual" aspect, main CTAs and Hero sections should utilize a **Signature Texture**:
- **Hero Backgrounds:** A subtle linear gradient from `primary` (#001e40) to `primary_container` (#003366) at a 135-degree angle.
- **Glassmorphism:** For floating navigation bars or "Prayer Request" modals, use `surface_container_lowest` at 80% opacity with a `24px` backdrop-blur. This ensures the "light" of the church shines through the UI.

---

## 3. Typography: The Voice of Faith
We pair the intellectual clarity of a modern sans-serif with the timeless elegance of a serif to represent the bridge between contemporary life and ancient scripture.

*   **Display & Headlines (Noto Serif):** Used for "The Big Idea." These should be set with tighter letter-spacing (-0.02em) to feel like a high-end magazine.
    *   *Scale:* `display-lg` (3.5rem) for hero statements; `headline-md` (1.75rem) for section titles.
*   **Body & Titles (Manrope):** Chosen for its exceptional readability and warmth. 
    *   *Scale:* `body-lg` (1rem) for general reading. Use `title-md` (1.125rem) for sub-headers within articles to maintain a professional, clean structure.
*   **Labels (Manrope):** `label-md` should always be set in uppercase with +0.1em letter spacing when used for "Categories" or "Small Metadata" to provide an authoritative, curated look.

---

## 4. Elevation & Depth
We eschew the "drop shadow" of the early web in favor of **Tonal Layering**.

*   **The Layering Principle:** A "Card" is not a box with a shadow; it is a `surface_container_lowest` (#ffffff) shape resting on a `surface_container_low` (#f3f4f5) background. The `0.25rem` (default) roundedness provides a modern, soft touch.
*   **Ambient Shadows:** If an element must float (e.g., a "Give" button or a "Join Live" notification), use an extra-diffused shadow: `box-shadow: 0 20px 40px rgba(25, 28, 29, 0.06)`. The tint is derived from `on_surface` to keep it natural.
*   **The "Ghost Border" Fallback:** If a border is required for accessibility on inputs, use `outline_variant` (#c3c6d1) at 20% opacity. 

---

## 5. Components

### Buttons: The Call to Action
*   **Primary:** `primary` (#001e40) background with `on_primary` text. Use `xl` (0.75rem) rounding for a modern, approachable feel.
*   **Tertiary (The "Gold" Action):** Use `tertiary_fixed` (#ffe088) for high-importance "Sacred" actions like *Request Prayer* or *Donate*. This color is reserved for moments of spiritual connection.

### Cards & Lists: The Editorial Feed
*   **Rules:** Forbid all divider lines.
*   **Styling:** Use vertical white space (32px - 48px) to separate list items. For cards, use a simple `surface_container_low` background with no border. 
*   **Imagery:** Images should use the `lg` (0.5rem) corner radius.

### Input Fields: The Welcome Mat
*   **Style:** Minimalist. No background fill. Only a bottom border using `outline_variant` at 40% opacity. Upon focus, the border transitions to `primary` and thickens to 2px.
*   **Error States:** Use `error` (#ba1a1a) for the border and `on_error_container` for the helper text.

### Church-Specific Components
*   **Sermon Player:** Use `surface_container_high` for the player bar with a `tertiary` (#735c00) progress indicator to represent "The Golden Thread" of the message.
*   **Scripture Callouts:** Large-scale `headline-sm` (Noto Serif) text, italicized, placed within a `surface_container_lowest` container with a wide `primary_fixed` left-border (4px) to act as a visual anchor.

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical layouts where the headline is offset from the body text.
*   **Do** use "Breathing Room." If you think there is enough padding, add 16px more.
*   **Do** use the `tertiary` (Gold) sparingly—it is an accent to draw the eye to "Light," not a primary UI color.

### Don't:
*   **Don't** use 100% black. Use `on_surface` (#191c1d) for all text to maintain a soft, premium feel.
*   **Don't** use standard "Boxy" grids. Allow images to bleed off the edge of the container or overlap slightly with text.
*   **Don't** use icons with heavy fills. Use light, "Outline" style icons that match the `outline` (#737780) token weight.

---

## 7. Accessibility
Ensure that all `on_primary` and `on_tertiary` text combinations pass WCAG AA standards. When using the `tertiary` (gold) on a white background, ensure it is the `tertiary` (#735c00) shade rather than the `tertiary_fixed` (#ffe088) highlight to maintain readability.