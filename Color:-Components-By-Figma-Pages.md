# Color: Components by Figma Pages
## Mapping Figma Design Pages to Implementation Components

**Last Updated:** 2026-02-03  
**Figma Design:** [Final Color Expansion CCEX-221263](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5533-156861&p=f&m=dev)

**MVP Scope Note:**
- ⚠️ **Color Home page** (MWPW-186752) - **NOT MVP** (Entire page not in MVP scope)

---

## 📊 Overview

This document maps Figma design pages to their corresponding implementation components, showing where each component appears and how it's reused across different pages.

---

## 🔴 Shared UI Components (Phase 2)

### Epic 2.0: Floating Toolbar Component
**Figma Page:** [Floating-toolbar](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6407-256597&m=dev)  
**Component:** `createFloatingToolbar.js`  
**Jira Ticket:** MWPW-187074  
**Status:** 📋 Not Started  
**LOE:** 5-7 days

**Appears On:**
- ✅ **Modal/Drawer pages** (Epic 2.1, MWPW-185800) - Modal-based variant
- ✅ **Explore page** (Epic 3.1, [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634)) - Sticky variant for palette/gradient cards
- ✅ **Extract page** (Epic 3.2, [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872)) - Sticky variant for gradient editing
- ✅ **Color Wheel page** (Epic 3.3, [MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674)) - Modal-based variant
- ✅ **Color Blindness Simulator** (Epic 3.5, [MWPW-186751](https://jira.corp.adobe.com/browse/MWPW-186751)) - Sticky variant
- ⚠️ **Color Home page** (Epic 1.2, [MWPW-186752](https://jira.corp.adobe.com/browse/MWPW-186752)) - Sticky variant **(NOT MVP)**
- ✅ **Contrast Checker** (Epic 3.4, [MWPW-186710](https://jira.corp.adobe.com/browse/MWPW-186710)) - Sticky variant

**Variants:**
- **Modal-based variant:** Positioned within modal container
- **Sticky variant:** Sticks to viewport when scrolling
- **Responsive sizes:** XL (Widescreen), L (Desktop), M (Tablet), S (Mobile)
- **Content types:** Color Palette toolbar, Gradient toolbar
- **Libraries panel:** Open/closed states

**Description:**  
Highly reusable floating toolbar component that displays action buttons (Copy HEX, Share, Download, Save to CC Libraries, Open in Adobe Express) for palette and gradient content. This toolbar appears across multiple pages in the Color Explorer, making it critical to build as a standalone, reusable component.

---

### Epic 2.1: Modal/Drawer System
**Figma Pages:**
- [Modal Design](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5525-252389&t=q9PMTEprt51jAaFV-0)
- [Gradient Modal](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5738-196384&m=dev)

**Component:** `createColorModalManager.js`, `createModalContent.js`  
**Jira Ticket:** MWPW-185800  
**Status:** 🔄 Partially Complete  
**LOE:** 8 days

**Appears On:**
- ✅ **Explore page** (Epic 3.1, [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634)) - Opens when clicking palette/gradient cards
- ✅ **Extract page** (Epic 3.2, [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872)) - Opens for extracted palette details
- ✅ **Color Wheel page** (Epic 3.3, [MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674)) - Opens for palette creation

**Dependencies:**
- Epic 2.0: Floating Toolbar Component (MWPW-187074) - Required
- Epic 2.7: Palette & Gradient Renderers - Required for content

**Description:**  
Modal/drawer system for displaying color details, palettes, and actions. Integrates Floating Toolbar component for action buttons. Responsive: drawer on mobile, modal on desktop.

---

### Epic 2.7: Palette & Gradient Renderers ⭐ NEW
**Figma Pages:**
- [Explore Palettes](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263) - Palette strips renderer
- [Explore Gradients D](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5736-190107&m=dev) - Gradient renderer
- [Extract Gradient](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6292-155757&m=dev) - Gradient with slider

**Components:**
- `createStripsRenderer.js` - Palette strips (horizontal/vertical layouts)
- `createGradientsRenderer.js` - Gradient cards with previews
- `createGradientEditor.js` - Gradient slider editor (Extract page)

**Jira Ticket:** TBD  
**Status:** 📋 Not Started  
**LOE:** 7 days  
**Priority:** 🔴 Critical

**Used By:**
- ✅ **Explore page** (Epic 3.1) - Palette strips renderer + Gradient cards renderer
- ✅ **Extract page** (Epic 3.2) - Palette strips renderer + Gradient editor with slider
- ✅ **Color Wheel page** (Epic 3.3) - Palette strips renderer for display
- ✅ **Color Blindness Simulator** (Epic 3.5) - Palette strips renderer (vertical layout)
- ✅ **Modal/Drawer** (Epic 2.1) - Both renderers for modal content
- ⚠️ **Color Home page** (Epic 1.2) - Palette strips renderer in columns **(NOT MVP)**

**Why Critical:**
This epic consolidates ALL palette and gradient rendering logic into shared, reusable components. Instead of implementing these renderers separately in each page epic, we build them ONCE here and integrate them everywhere. This prevents code duplication and ensures consistency.

**Breakdown:**
1. **Palette Strips Renderer** (3 days, ~200 LOC)
   - Horizontal strips layout (Explore, Color Wheel, Modal)
   - Vertical strips layout (Color Blindness, Color Home)
   - Variants: clickable (opens modal), static (display only)
   - Integration with Floating Toolbar

2. **Gradient Cards Renderer** (2 days, ~150 LOC)
   - Gradient card grid layout
   - Gradient previews with color handles
   - Click to open modal
   - Integration with Floating Toolbar

3. **Gradient Slider Editor** (2 days, ~200 LOC)
   - Interactive gradient editor (Extract page specific)
   - Color handle dragging/editing
   - Add/remove color stops
   - Real-time preview

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074) - Required for actions
- Epic 2.1: Modal/Drawer System (MWPW-185800) - For integration

**Blocks:**
- Epic 3.1: Explore Page (requires both renderers)
- Epic 3.2: Extract Page (requires gradient editor)
- Epic 3.3: Color Wheel Page (requires palette renderer)
- Epic 3.5: Color Blindness Simulator (requires palette renderer)

---

### Epic 2.8: Color Bento Component ⭐ NEW
**Figma Page:** [Color Bento Component](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6946-469481&m=dev)

**Components:**
- `createColorBento.js` - Main Color Bento component
- `svg-color-engine.js` - SVG color manipulation engine
- `svg-templates.js` - SVG template management
- `color-bento.css` - Gallery styles

**Jira Ticket:** [MWPW-186676](https://jira.corp.adobe.com/browse/MWPW-186676)  
**Status:** 📋 Not Started  
**LOE:** 6 days  
**Priority:** 🔴 Critical

**Used By:**
- ✅ **Color Wheel page** (Epic 3.3, MWPW-186674) - Live preview of generated palettes
- ✅ **Contrast Checker** (Epic 3.4, MWPW-186710) - Preview of contrast-adjusted colors
- ✅ **Color Blindness Simulator** (Epic 3.5, MWPW-186751) - Preview of color-blind filtered images

**Why Critical:**
Dynamic SVG Preview Gallery that displays marketing materials (posters, social graphics, flyers) that update in real-time as colors change. This component was identified as a critical planning gap on 2026-02-03. Like Epic 2.7, it's used across 3+ pages and must be built as a shared component to prevent 12-15 days of duplicate work.

**Features:**
- SVG color manipulation engine (parse and modify SVG DOM in real-time)
- Gallery layout (mobile: 1 column, tablet: 2 columns, desktop: 3-4 columns)
- Real-time color updates from parent pages
- SVG template management (posters, social media graphics, flyers)
- Performance optimized for multiple SVGs updating simultaneously

**Dependencies:**
- None (foundational component)

**Blocks:**
- Epic 3.3: Color Wheel Page
- Epic 3.4: Contrast Checker
- Epic 3.5: Color Blindness Simulator

---

## 🟡 Core Feature Components (Phase 3)

### Explore Page - Gradients
**Figma Page:** [Explore Gradients D](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5736-190107&m=dev)  
**Epic:** [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634) - JDI | Color Page Revamp | Explore page (integration)  
**Status:** ✅ Completed (Gradients variant)

**Shared Components Used:**
- Epic 2.7: Gradient Cards Renderer - `createGradientsRenderer.js`
- Epic 2.0: Floating Toolbar (sticky variant)
- Epic 2.1: Modal/Drawer System (opens on card click)
- Epic 2.2: Filters Component
- Epic 2.3: Search Component

---

### Explore Page - Palettes
**Figma Page:** [Explore Palettes]  
**Epic:** [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634) - JDI | Color Page Revamp | Explore page (integration)  
**Status:** 🔄 In Progress (Palettes variant)

**Shared Components Used:**
- Epic 2.7: Palette Strips Renderer - `createStripsRenderer.js`
- Epic 2.0: Floating Toolbar (MWPW-187074) - sticky variant
- Epic 2.1: Modal/Drawer System (MWPW-185800) - opens on card click
- Epic 2.2: Filters Component (MWPW-186594)
- Epic 2.3: Search Component

---

### Extract Page - Palette & Gradient Variants
**Figma Pages:**
- [Extract Palette](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6407-168182&m=dev)
- [Extract Gradient](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6292-155757&m=dev)

**Epic:** [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872) - JDI | Color Page Revamp | Extract page (Integration)  
**Status:** 📋 To Do

**Shared Components Used:**
- Epic 2.7: Palette Strips Renderer - `createStripsRenderer.js` (Palette variant)
- Epic 2.7: Gradient Slider Editor - `createGradientEditor.js` (Gradient variant)
- Epic 2.0: Floating Toolbar (MWPW-187074) - sticky variant for editing actions
- Epic 2.4: Image Upload Component

---

### Color Wheel Page
**Figma Page:** [Color Wheel](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263)  
**Epic:** [MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674) - JDI | Color Page Revamp | Color Wheel Page (Integration)  
**Status:** 📋 To Do  
**LOE:** 17 days (includes Palette Builder 6 days)

**Page-Specific Components:**

#### Palette Builder Component
**Figma Page:** [Palette Builder Component](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6946-473902&m=dev)  
**Jira Ticket:** [MWPW-186675](https://jira.corp.adobe.com/browse/MWPW-186675)  
**LOE:** 6 days  
**Built Into:** Epic 3.3 (Color Wheel page)

**Components:**
- `createPaletteBuilder.js` - Main palette builder component
- `createBaseColorTab.js` - Base color picker tab
- `createImageTab.js` - Image upload tab
- `createColorWheelTab.js` - Color wheel tab
- `palette-builder.css` - Palette builder styles

**Why Part of Epic 3.3:**
Only used on Color Wheel page (not a true shared component). Complex inline component that allows users to create color palettes using three different starting methods: **Base Color** (2D gradient picker + hue slider), **Image** (upload & extract), or **Color Wheel** (interactive wheel). Built modularly in `/components/palette-builder/` for future reusability if needed.

**Features:**
- **Base Color Tab:** 2D gradient picker, hue slider, hex input, RGB/HSL/HEX conversion, color lock
- **Image Tab:** Integration with Epic 2.4 (Image Upload), drag & drop, file validation, color extraction
- **Color Wheel Tab:** Interactive wheel with draggable selector, real-time preview
- Tab management with keyboard navigation (Arrow keys, Tab, Enter)
- ARIA attributes for full accessibility
- Mobile-first responsive design

**Dependencies:**
- Epic 2.4: Image Upload Component (for Image tab)

---

**Shared Components Used:**
- Epic 2.7: Palette Strips Renderer - `createStripsRenderer.js` (for palette display)
- Epic 2.8: Color Bento Component - `createColorBento.js` (for live preview)
- Epic 2.0: Floating Toolbar (MWPW-187074)
- Epic 2.1: Modal/Drawer System (MWPW-185800)
- Epic 2.4: Image Upload Component (for Palette Builder Image tab)

---

### Color Blindness Simulator
**Figma Page:** [Color Blindness Simulator](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263)  
**Epic:** [MWPW-186751](https://jira.corp.adobe.com/browse/MWPW-186751) - JDI | Color Page Revamp | Color Blindness checker page (Integration)  
**Status:** 📋 To Do

**Shared Components Used:**
- Epic 2.7: Palette Strips Renderer - `createStripsRenderer.js` (vertical layout variant)
- Epic 2.0: Floating Toolbar (MWPW-187074) - sticky variant
- Epic 2.4: Image Upload Component

---

## 📋 Component Reuse Summary

### Most Reused Components
1. **Floating Toolbar** (Epic 2.0, MWPW-187074) - 7+ pages
2. **Palette Strips Renderer** (Epic 2.7) - 5 pages (Explore, Extract, Color Wheel, Color Blindness, Modal)
3. **Gradient Renderers** (Epic 2.7) - 3 pages (Explore, Extract, Modal)
4. **Modal/Drawer System** (Epic 2.1, MWPW-185800) - 3 pages (Explore, Extract, Color Wheel)

### Component Dependencies
- **Epic 2.7** (Renderers) depends on **Epic 2.0** (Floating Toolbar) - Must complete Epic 2.0 first
- **Epic 2.1** (Modal) depends on **Epic 2.0** (Floating Toolbar) AND **Epic 2.7** (Renderers)
- **All feature pages** (Epics 3.1-3.5) depend on **Epic 2.7** (Renderers) for content display

### Build Order
```
Phase 2: Shared Components
  1. Epic 2.0: Floating Toolbar (5-7 days) ← START HERE
  2. Epic 2.7: Palette & Gradient Renderers (7 days) ← THEN THIS
  3. Epic 2.1: Modal/Drawer System (8 days) ← THEN THIS
  4. Epic 2.2-2.6: Other shared components (parallel)

Phase 3: Feature Pages (Integration Only)
  5. Epic 3.1: Explore Page (11 days) - Integrate renderers
  6. Epic 3.2: Extract Page (12 days) - Integrate renderers
  7. Epic 3.3: Color Wheel (11 days) - Integrate palette renderer
  8. Epic 3.5: Color Blindness (8 days) - Integrate palette renderer
```

---

**Last Updated:** 2026-02-03  
**Related Documentation:**
- [Color: Component Architecture](https://github.com/adobecom/da-express-milo/wiki/Color:-Component-Architecture) - Detailed component architecture
- [Epic Breakdown Prioritized](https://github.com/adobecom/da-express-milo/wiki/Epic-Breakdown-Prioritized) - Full epic breakdown with user stories
- [Epic Dependencies With Links](https://github.com/adobecom/da-express-milo/wiki/Epic-Dependencies-With-Links) - Epic dependencies and flowcharts
