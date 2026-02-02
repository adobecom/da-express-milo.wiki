# Components by Figma Pages
## Mapping Figma Design Pages to Implementation Components

**Last Updated:** 2026-02-02  
**Figma Design:** [Final Color Expansion CCEX-221263](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5533-156861&p=f&m=dev)

**MVP Scope Note:**
- ⚠️ **Color Home page** (MWPW-186752) - **NOT MVP** (Entire page not in MVP scope)

---

## 📊 Overview

This document maps Figma design pages to their corresponding implementation components, showing where each component appears and how it's reused across different pages.

---

## 🔴 Shared UI Components (Phase 2)

### Floating Toolbar Component
**Figma Page:** [Floating-toolbar](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6407-256597&m=dev)  
**Component:** `createFloatingToolbar.js`  
**Jira Ticket:** MWPW-187074  
**Status:** 📋 Not Started

**Appears On:**
- ✅ **Modal/Drawer pages** (Epic 2.1, MWPW-185800) - Modal-based variant
- ✅ **Explore page** (Epic 3.1, [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634)) - Sticky variant for palette/gradient cards
- ✅ **Extract page** (Epic 3.2, [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872)) - Sticky variant for gradient editing
- ✅ **Color Wheel page** (Epic 3.3, [MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674)) - Modal-based variant
- ✅ **Color Blindness Simulator** (Epic 4.2, [MWPW-186751](https://jira.corp.adobe.com/browse/MWPW-186751)) - Sticky variant
- ⚠️ **Color Home page** (Epic 1.2, [MWPW-186752](https://jira.corp.adobe.com/browse/MWPW-186752)) - Sticky variant **(NOT MVP)**
- ✅ **Contrast Checker** (Epic 4.1, [MWPW-186710](https://jira.corp.adobe.com/browse/MWPW-186710)) - Sticky variant
- ✅ **Many other Color Explorer pages** - Various variants

**Variants:**
- **Modal-based variant:** Positioned within modal container
- **Sticky variant:** Sticks to viewport when scrolling
- **Responsive sizes:** XL (Widescreen), L (Desktop), M (Tablet), S (Mobile)
- **Content types:** Color Palette toolbar, Gradient toolbar
- **Libraries panel:** Open/closed states

**Description:**  
Highly reusable floating toolbar component that displays action buttons (Copy HEX, Share, Download, Save to CC Libraries, Open in Adobe Express) for palette and gradient content. This toolbar appears across multiple pages in the Color Explorer, making it critical to build as a standalone, reusable component.

---

### Modal/Drawer System
**Figma Pages:**
- [Modal Design](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5525-252389&t=q9PMTEprt51jAaFV-0)
- [Gradient Modal](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5738-196384&m=dev)

**Component:** `createColorModalManager.js`, `createModalContent.js`  
**Jira Ticket:** MWPW-185800  
**Status:** 🔄 Partially Complete

**Appears On:**
- ✅ **Explore page** (Epic 3.1, [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634)) - Opens when clicking palette/gradient cards
- ✅ **Extract page** (Epic 3.2, [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872)) - Opens for extracted palette details
- ✅ **Color Wheel page** (Epic 3.3, [MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674)) - Opens for palette creation

**Integrates:**
- Floating Toolbar Component (Epic 2.0) - Required dependency

**Description:**  
Modal/drawer system for displaying color details, palettes, and actions. Integrates Floating Toolbar component for action buttons. Responsive: drawer on mobile, modal on desktop.

---

## 🟡 Core Feature Components (Phase 3)

### Explore Page - Gradients
**Figma Page:** [Explore Gradients D](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5736-190107&m=dev)  
**Component:** `createGradientsRenderer.js`  
**Jira Ticket:** MWPW-185804  
**Status:** ✅ Completed

**Components Used:**
- Floating Toolbar (sticky variant)
- Modal/Drawer System (opens on card click)
- Filters Component
- Search Component

---

### Explore Page - Palettes
**Figma Page:** [Explore Palettes]  
**Component:** `createStripsRenderer.js`  
**Jira Ticket:** MWPW-185802  
**Status:** 🔄 In Progress

**Components Used:**
- Floating Toolbar (MWPW-187074) - sticky variant
- Modal/Drawer System (MWPW-185800) - opens on card click
- Filters Component (MWPW-186594)
- Search Component
- **Epic:** [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634) - JDI | Color Page Revamp | Explore page (integration)

**Also Reused By:**
- Color Wheel page ([MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674)) - palette display
- Color Blindness Simulator ([MWPW-186751](https://jira.corp.adobe.com/browse/MWPW-186751)) - vertical strips
- Color Home page ([MWPW-186752](https://jira.corp.adobe.com/browse/MWPW-186752)) - vertical strips in columns **(NOT MVP)**

---

### Extract Page - Gradient Editor
**Figma Page:** [Extract-color-gradient d](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6198-370556&m=dev)  
**Component:** Gradient Editor (editing with slider)  
**Jira Ticket:** MWPW-185804 (subtasks)  
**Status:** 🔄 In Progress

**Components Used:**
- Floating Toolbar (MWPW-187074) - sticky variant for editing actions
- Image Upload Component (Epic 2.4)
- Gradient Editor slider component
- **Epic:** [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872) - JDI | Color Page Revamp | Extract page (Integration)

---

## 📋 Component Reuse Summary

### Most Reused Components
1. **Floating Toolbar** (MWPW-187074) - Appears on Modal, Explore ([MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634)), Extract ([MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872)), Color Wheel ([MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674)), and many other pages
2. **Palette Strips Renderer** (`createStripsRenderer.js`, MWPW-185802) - Used by Explore ([MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634)), Color Wheel ([MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674)), Color Blindness ([MWPW-186751](https://jira.corp.adobe.com/browse/MWPW-186751)), Color Home ([MWPW-186752](https://jira.corp.adobe.com/browse/MWPW-186752))
3. **Modal/Drawer System** (MWPW-185800) - Used by Explore ([MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634)), Extract ([MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872)), Color Wheel ([MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674))

### Component Dependencies
- **Modal/Drawer** (MWPW-185800) depends on **Floating Toolbar** (MWPW-187074) - Epic 2.0 → Epic 2.1
- **All feature pages** depend on **Modal/Drawer** and **Floating Toolbar**
  - Explore Page ([MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634))
  - Extract Page ([MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872))
  - Color Wheel Page ([MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674))

---

**Last Updated:** 2026-01-30  
**Related Documents:**
- `dev/SHARED_COMPONENTS_USAGE.md` - Detailed component usage across epics
- `dev/EPIC_BREAKDOWN_PRIORITIZED.md` - Full epic breakdown
- `dev/EPIC_DEPENDENCIES_WITH_LINKS.md` - Epic dependencies and flowcharts
