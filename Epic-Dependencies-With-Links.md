# Epic Dependencies and Development Sequence
## With Links to Individual Epic Flowcharts

**Last Updated:** 2026-02-03  
**Main Dependency Diagram:** [Epic Dependencies and Development Sequence](https://www.figma.com/board/09JHA8g1dyO0LR6Y6lBNlv/Epic-Dependencies-and-Development-Sequence?node-id=0-1&p=f&t=HXer3s29fRPzszRk-0)

**MVP Scope Update:**
- ⚠️ **Epic 1.1: Color Navigation** - **NOT MVP** (Simplified GNAV integration sufficient)
- ⚠️ **Epic 1.2: Color Home** - **NOT MVP** (Entire page not in MVP scope)

**Phase 0 - Data Service (PLG Team):**
- 🔵 **Epic 1.0: Data Service & API Infrastructure** - 🔄 In Progress
- **Branch:** [`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer)
- **Blocks:** All frontend features (Epic 1.1-5.1)

---

## 📊 Epic-to-Flowchart Mapping

This document maps each epic in the dependency diagram to its detailed flowchart. Click on any epic name below to view its detailed breakdown.

---

## 🔵 PHASE 0: Foundation Infrastructure (PLG Team)

### Epic 1.0: Data Service & API Infrastructure Layer
**In Dependency Diagram:** "Epic 1.0: Foundation Infrastructure"  
**Branch:** [`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer)  
**Status:** 🔄 In Progress  
**MVP Status:** ✅ **REQUIRED** - Blocks all frontend features

**Includes:**
- Data Service API Layer (RESTful endpoints for palettes, gradients, color data)
- API Contracts (data format specifications, authentication layer)
- Data Models & Schemas (palette, gradient, color metadata structures)
- Backend Services (database, CDN configuration, deployment architecture)
- Infrastructure Foundation (service abstraction, error handling, performance)

**Owner:** PLG (Platform & Launch Growth) Team

**Blocks:**
- All Epic 1.1-5.1 (Frontend features require data service layer)

---

## 🔴 PHASE 1: Foundation Infrastructure

### Epic 1.1: Color Navigation System
**In Dependency Diagram:** "Epic 1.1: Color Navigation"  
**Detailed Flowchart:** [Epic 1.1 - Color Navigation System](https://www.figma.com/online-whiteboard/create-diagram/67742b74-972d-49d3-9a8c-154276b86c7d?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=e4c53f15-95e1-4057-9b6b-b1fb913fb31e)  
**MVP Status:** ⚠️ **NOT MVP** - Simplified GNAV integration sufficient

**Shows:** Navigation component, routing system, active states

---

### Epic 1.2: Color Home / Landing Page
**In Dependency Diagram:** "Epic 1.2: Color Home"  
**Jira Epic:** [MWPW-186752](https://jira.corp.adobe.com/browse/MWPW-186752) - JDI | Color Page Revamp | Color Home page (Integration)  
**Status:** 📋 To Do  
**MVP Status:** ⚠️ **NOT MVP** - Entire page not in MVP scope  
**Detailed Flowchart:** [Epic 1.2 - Color Home Landing Page](https://www.figma.com/online-whiteboard/create-diagram/d740a2ee-e18c-47aa-a75d-d64e736efaa6?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=64e80b19-150e-45e9-8c2f-5366ec89bac2)

**Shows:** ~~Hero section, quick links, page layout~~ (Not MVP)

**Dependencies:**
- Epic 1.1: Color Navigation System
- Epic 2.0: Floating Toolbar (MWPW-187074) - For actions
- Palette Component (MWPW-185802) - For displaying palette strips in columns

---

### Epic 1.3: Color Sign In / Authentication
**In Dependency Diagram:** "Epic 1.3: Color Sign In"  
**Detailed Flowchart:** [Epic 1.3 - Color Sign In Authentication](https://www.figma.com/online-whiteboard/create-diagram/23a2cb79-f1a8-4f4a-9ae0-ace2fb071f29?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=47d2cd0f-e6e8-4088-8ea1-2dca60dc47c4)

**Shows:** Authentication service, sign in modal, auth guard

---

## 🔴 PHASE 2: Shared UI Components

### Epic 2.0: Floating Toolbar Component
**In Dependency Diagram:** "Epic 2.0: Floating Toolbar"  
**Jira Ticket:** MWPW-187074  
**Status:** 📋 Not Started

**Shows:** Floating toolbar component with modal-based and sticky variants, responsive sizes, content type support (palette/gradient), Libraries panel integration

**Dependencies:** None (can start immediately)

**Blocks:** Epic 2.1 (Enhanced Modal/Drawer System)

**Used By:** Epic 2.1 (Modal), Epic 3.1 (Explore), Epic 3.2 (Extract), Epic 3.3 (Color Wheel), and many other Color Explorer pages

---

### Epic 2.1: Enhanced Modal/Drawer System
**In Dependency Diagram:** "Epic 2.1: Enhanced Modal"  
**Jira Ticket:** MWPW-185800  
**Detailed Flowchart:** [Epic 2.1 - Enhanced Modal Drawer System](https://www.figma.com/online-whiteboard/create-diagram/3e5594a3-ae73-4afa-832d-59004c8a503a?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=67ae75d3-55a6-45b3-aaa2-200163b50ae6)

**Shows:** Modal content system, Floating Toolbar integration, drawer variant, focus management

**Dependencies:** Epic 2.0 (Floating Toolbar Component) - Must be completed first

---

### Epic 2.2: Enhanced Filters Component
**In Dependency Diagram:** "Epic 2.2: Enhanced Filters"  
**Detailed Flowchart:** [Epic 2.2 - Enhanced Filters Component](https://www.figma.com/online-whiteboard/create-diagram/a149e8f5-e1c6-473f-85b6-221f33692a4e?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=482561d3-2053-47f0-95d3-cedf3083459c)

**Shows:** Renderer integration, URL parameter sync, filter state persistence

---

### Epic 2.3: Enhanced Search Component
**In Dependency Diagram:** "Epic 2.3: Enhanced Search"  
**Detailed Flowchart:** [Epic 2.3 - Enhanced Search Component](https://www.figma.com/online-whiteboard/create-diagram/39cb105c-4dd8-42a7-912e-4e23a1649763?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=3b00bdfb-ccf3-47cd-ba29-27487dbd618a)

**Shows:** Renderer integration, debouncing, search suggestions, URL sync

---

### Epic 2.4: Image Upload Component
**In Dependency Diagram:** "Epic 2.4: Image Upload"  
**Detailed Flowchart:** [Epic 2.4 - Image Upload Component](https://www.figma.com/online-whiteboard/create-diagram/328a5818-8863-4255-acdf-ee35ef854c66?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=99822846-c955-4f87-9242-6efce2e60242)

**Shows:** Upload interface, file validation, image preview, accessibility

---

### Epic 2.5: CC Libraries Integration Service
**In Dependency Diagram:** "Epic 2.5: CC Libraries"  
**Detailed Flowchart:** [Epic 2.5 - CC Libraries Integration Service](https://www.figma.com/online-whiteboard/create-diagram/5bdf3571-1623-408d-889b-486ee8aba3a4?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=00fb843c-f6be-43bf-aeb5-76039b9d5fba)

**Shows:** CC Libraries service, library selector, save actions

---

### Epic 2.6: Share & Download Utilities
**In Dependency Diagram:** "Epic 2.6: Share & Download"  
**Detailed Flowchart:** [Epic 2.6 - Share and Download Utilities](https://www.figma.com/online-whiteboard/create-diagram/aa5b8444-cb61-4fab-a610-69f32bc8e7b6?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=534fec81-2de8-49d7-afab-a39303d44489)

**Shows:** Share service, download service, export utilities

---

### Epic 2.7: Palette & Gradient Renderers ⭐ NEW
**In Dependency Diagram:** "Epic 2.7: Renderers" (NEW - needs to be added)  
**Status:** 📋 Not Started  
**LOE:** 7 days  
**Priority:** 🔴 Critical

**Consolidates ALL palette and gradient rendering logic into shared, reusable components.**

**Components Created:**
1. `createStripsRenderer.js` - Palette strips (horizontal/vertical) - 3 days
2. `createGradientsRenderer.js` - Gradient cards renderer - 2 days
3. `createGradientEditor.js` - Gradient slider editor - 2 days

**Figma Pages:**
- [Explore Palettes](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263)
- [Explore Gradients](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5736-190107&m=dev)
- [Extract Gradient](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=6292-155757&m=dev)

**Used By:** Epic 3.1 (Explore), Epic 3.2 (Extract), Epic 3.3 (Color Wheel), Epic 3.5 (Color Blindness), Epic 2.1 (Modal)

**Dependencies:** Epic 2.0 (Floating Toolbar)

**Blocks:** Epic 3.1, 3.2, 3.3, 3.5 - All page epics require these renderers for content display

---

## 🟡 PHASE 3: Core Features

### Epic 3.1: Explore Palette/Gradients Page
**In Dependency Diagram:** "Epic 3.1: Explore Palette/Gradients"  
**Jira Epic:** [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634) - JDI | Color Page Revamp | Explore page (integration)  
**Status:** 🔄 In Progress  
**Detailed Flowchart:** [Epic 3.1 - Explore Palette Gradients Page](https://www.figma.com/online-whiteboard/create-diagram/c6f84a26-f5e5-490e-91c1-514eaec401c4?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=869d21af-bab2-4633-a550-7ebfb53de4c3)

**Shows:** **Integration only** - Palettes renderer (Epic 2.7), gradients renderer (Epic 2.7), API integration, complete modal, search integration

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074)
- Epic 2.1: Modal/Drawer System (MWPW-185800)
- Epic 2.2: Filters Component (MWPW-186594)
- Epic 2.3: Search Component
- Epic 2.5: CC Libraries Service
- Epic 2.6: Share & Download Utilities
- **Epic 2.7: Palette & Gradient Renderers (NEW - Critical)**

---

### Epic 3.2: Extract Palette Page
**In Dependency Diagram:** "Epic 3.2: Extract Palette"  
**Jira Epic:** [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872) - JDI | Color Page Revamp | Extract page (Integration)  
**Status:** 📋 To Do  
**Detailed Flowchart:** [Epic 3.2 - Extract Palette Page](https://www.figma.com/online-whiteboard/create-diagram/620562f1-7624-4e28-80e0-9323e820b2e5?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=5c2ccfa8-ff40-4991-a6bc-a7a7fda2be2d)

**Shows:** **Integration only** - Palette renderer (Epic 2.7), gradient slider editor (Epic 2.7), extraction API integration, save functionality

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074)
- Epic 2.1: Modal/Drawer System (MWPW-185800)
- Epic 2.4: Image Upload Component
- Epic 2.5: CC Libraries Service
- Epic 2.6: Share & Download Utilities
- **Epic 2.7: Palette & Gradient Renderers (NEW - Critical)**

---

### Epic 3.3: Color Wheel Page
**In Dependency Diagram:** "Epic 3.3: Color Wheel"  
**Jira Epic:** [MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674) - JDI | Color Page Revamp | Color Wheel Page (Integration)  
**Status:** 📋 To Do  
**Detailed Flowchart:** [Epic 3.3 - Color Wheel Page](https://www.figma.com/online-whiteboard/create-diagram/fc3ada19-8f9c-4f66-a2dc-808860596cb2?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=21ab5163-927b-41ae-a55a-09e9ec4ba00c)

**Shows:** **Integration only** - Color wheel component, color selection, palette generation (Epic 2.7), modal integration

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074)
- Epic 2.1: Modal/Drawer System (MWPW-185800)
- Epic 2.5: CC Libraries Service
- Epic 2.6: Share & Download Utilities
- **Epic 2.7: Palette & Gradient Renderers (NEW - Critical)**

---

### Epic 3.4: Contrast Checker
**In Dependency Diagram:** "Epic 3.4: Contrast Checker" (was Epic 4.1)  
**Jira Epic:** [MWPW-186710](https://jira.corp.adobe.com/browse/MWPW-186710) - JDI | Color Page Revamp | Contrast Checker (Integration)  
**Status:** 📋 To Do  
**Detailed Flowchart:** [Epic 3.4 - Contrast Checker](https://www.figma.com/online-whiteboard/create-diagram/af4301ff-04c7-4e85-9fd2-48a03425d457?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=bfd0cdf3-c8b3-4bc4-a3ec-a8fe0857c8b5)

**Shows:** Contrast calculator, WCAG validation, color input methods (standalone tool)

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074) - For actions (optional)
- No Epic 2.7 dependency (standalone tool)

---

### Epic 3.5: Color Blindness Simulator
**In Dependency Diagram:** "Epic 3.5: Color Blindness Simulator" (was Epic 4.2)  
**Jira Epic:** [MWPW-186751](https://jira.corp.adobe.com/browse/MWPW-186751) - JDI | Color Page Revamp | Color Blindness checker page (Integration)  
**Status:** 📋 To Do  
**Detailed Flowchart:** [Epic 3.5 - Color Blindness Simulator](https://www.figma.com/online-whiteboard/create-diagram/eb6d6eef-c871-4070-ac15-4b00e47db93d?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=793ead1c-8756-4de0-9df5-4c737794b979)

**Shows:** **Integration only** - Simulator component, filter types, palette strips renderer (Epic 2.7), image upload & preview

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074) - For actions
- Epic 2.4: Image Upload Component - For uploading images
- **Epic 2.7: Palette & Gradient Renderers (NEW - Critical)** - For displaying palette strips

---

## 🔵 PHASE 4: Documentation

### Epic 4.1: Global Variables Cheatsheet
**In Dependency Diagram:** "Epic 4.1: Global Variables" (was Epic 5.1)  
**Detailed Flowchart:** [Epic 4.1 - Global Variables Cheatsheet](https://www.figma.com/online-whiteboard/create-diagram/d16dfcc2-9cca-409e-9903-298b0e19709d?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=65d47616-7fb7-46a3-ba77-116ac9900850)

**Shows:** Variables display, interactive examples

---

## 🎯 Quick Reference

### How to Use This Mapping

1. **View Dependency Diagram:** Start with the [main dependency diagram](https://www.figma.com/board/09JHA8g1dyO0LR6Y6lBNlv/Epic-Dependencies-and-Development-Sequence?node-id=0-1&p=f&t=HXer3s29fRPzszRk-0) to see the overall flow

2. **Drill Down:** Click on any epic name above to see its detailed flowchart with:
   - User stories breakdown
   - Task breakdown
   - Dependencies and blockers
   - Integration and testing steps

3. **Plan Sprints:** Use the dependency diagram to understand sequencing, then use individual flowcharts for detailed task planning

---

## 📋 All Flowcharts Index

For a complete list of all flowcharts, see: [EPIC_FLOWCHARTS_INDEX.md](./EPIC_FLOWCHARTS_INDEX.md)

---

**Last Updated:** 2026-02-03  
**Total Epics:** 17 (includes Epic 0.1 Planning & Epic 2.7 Renderers)  
**All Flowcharts Linked:** ✅
