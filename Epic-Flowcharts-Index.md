# Epic Flowcharts Index
## All 16 Epics - Visual Flowcharts

**Last Updated:** 2026-02-02  
**Figma Design:** [Final Color Expansion CCEX-221263](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5533-156861&p=f&m=dev)  
**Epic Dependencies Board:** [Epic Dependencies and Development Sequence](https://www.figma.com/board/09JHA8g1dyO0LR6Y6lBNlv/Epic-Dependencies-and-Development-Sequence?node-id=1-24&t=8VWvgv0rrtyfbSLU-0)

---

## 📊 Overview

This document provides links to visual flowcharts for all 16 epics in the Color Explorer project (including Epic 1.0 - Foundation Infrastructure by PLG Team). Each flowchart shows:
- User stories breakdown
- Task breakdown with dependencies
- Integration and testing steps
- Blockers and dependencies
- Completion criteria

---

## 🔵 PHASE 0: Foundation Infrastructure (PLG Team)

### Epic 1.0: Data Service & API Infrastructure Layer
**Priority:** 🔵 Foundation | **Effort:** TBD (PLG Team) | **Status:** 🔄 In Progress  
**Branch:** [`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer)  
**Figma Board:** [Epic Dependencies and Development Sequence](https://www.figma.com/board/09JHA8g1dyO0LR6Y6lBNlv/Epic-Dependencies-and-Development-Sequence?node-id=1-24&t=8VWvgv0rrtyfbSLU-0)

**Includes:**
- **Data Service API Layer:** RESTful endpoints for palettes, gradients, color data
- **API Contracts:** Data format specifications, authentication layer
- **Data Models & Schemas:** Palette, gradient, and color metadata structures
- **Backend Services:** Database, CDN configuration, deployment architecture
- **Infrastructure Foundation:** Service abstraction, error handling, performance optimization

**Owner:** PLG (Platform & Launch Growth) Team  
**Current Work:** Active development in [`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer) branch  
**Note:** This foundational work **blocks all frontend feature development** (Epic 1.1-5.1)

---

## 🔴 PHASE 1: Foundation Infrastructure

### Epic 1.1: Color Navigation System
**Priority:** 🟡 Medium (Non-MVP) | **Effort:** 6 days | **Status:** 📋 Not Started  
**MVP Status:** ⚠️ **NOT MVP** - Can be simple part of Global Navigation (GNAV)

**Flowchart:** [Epic 1.1 - Color Navigation System](https://www.figma.com/online-whiteboard/create-diagram/67742b74-972d-49d3-9a8c-154276b86c7d?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=e4c53f15-95e1-4057-9b6b-b1fb913fb31e)

**Shows:**
- Navigation component creation
- Routing system implementation
- Active states management
- Integration and testing flow

**Note:** For MVP, a simplified navigation integrated into GNAV is sufficient.

---

### Epic 1.2: Color Home / Landing Page
**Priority:** 🟡 Medium (Non-MVP) | **Effort:** 6 days | **Status:** 📋 Not Started  
**Jira Epic:** [MWPW-186752](https://jira.corp.adobe.com/browse/MWPW-186752) - JDI | Color Page Revamp | Color Home page (Integration)  
**MVP Status:** ⚠️ **NOT MVP** - Entire page not in MVP scope

**Flowchart:** [Epic 1.2 - Color Home Landing Page](https://www.figma.com/online-whiteboard/create-diagram/d740a2ee-e18c-47aa-a75d-d64e736efaa6?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=64e80b19-150e-45e9-8c2f-5366ec89bac2)

**Shows:**
- ~~Hero section component~~ (Not MVP)
- ~~Quick links component~~ (Not MVP)
- ~~Palette strips display~~ (Not MVP)
- ~~Page layout assembly~~ (Not MVP)

**MVP Scope:** ⚠️ **NONE** - Entire Color Home page is not in MVP

**Dependencies:**
- Epic 1.0: Foundation Infrastructure (API data from PLG Team)
- Palette Component (MWPW-185802) - For displaying palette strips in columns

---

### Epic 1.3: Color Sign In / Authentication
**Priority:** 🔴 Critical | **Effort:** 7 days | **Status:** 📋 Not Started

**Flowchart:** [Epic 1.3 - Color Sign In Authentication](https://www.figma.com/online-whiteboard/create-diagram/23a2cb79-f1a8-4f4a-9ae0-ace2fb071f29?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=47d2cd0f-e6e8-4088-8ea1-2dca60dc47c4)

**Shows:**
- Authentication service creation
- Sign in modal implementation
- Auth guard wrapper
- Unblocks CC Libraries integration

---

## 🔴 PHASE 2: Shared UI Components

### Epic 2.0: Floating Toolbar Component
**Priority:** 🔴 Critical | **Effort:** 5-7 days | **Status:** 📋 Not Started (MWPW-187074)

**Jira Ticket:** [MWPW-187074](https://jira.corp.adobe.com/browse/MWPW-187074)

**Flowchart:** [Floating Toolbar Flowchart](https://wiki.corp.adobe.com/display/~cano/FLOATING_TOOLBAR_FLOWCHART)

**Shows:**
- Floating toolbar component creation
- Modal-based and sticky variants
- Responsive sizes (XL, L, M, S)
- Content type support (Palette, Gradient)
- Libraries panel integration
- Five action buttons (Copy HEX, Share, Download, Save to CC Libraries, Open in Express)
- 10 subtasks with LOE breakdown
- Usage across 7+ pages
- Blocks Epic 2.1 (Modal/Drawer System)

---

### Epic 2.1: Enhanced Modal/Drawer System
**Priority:** 🔴 Critical | **Effort:** 8 days | **Status:** 🔄 Partially Complete (MWPW-185800)

**Flowchart:** [Epic 2.1 - Enhanced Modal Drawer System](https://www.figma.com/online-whiteboard/create-diagram/3e5594a3-ae73-4afa-832d-59004c8a503a?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=67ae75d3-55a6-45b3-aaa2-200163b50ae6)

**Component Flowchart:** [Modal/Drawer Component Flowchart](https://wiki.corp.adobe.com/display/~cano/MODAL_FLOWCHART) | [Figma Flowchart](https://www.figma.com/online-whiteboard/create-diagram/65a10438-8c86-47b3-951a-34fb33b8cfd4?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=c1a4dcb4-25a6-4669-91c4-c6439c60dfee)

**Shows:**
- Modal content system enhancement
- Floating Toolbar integration (depends on Epic 2.0)
- Drawer variant implementation
- Focus management system
- 9 subtasks with LOE breakdown (31h = 6 days)
- Unblocks all feature epics

**Dependencies:** Epic 2.0 (Floating Toolbar Component) - Must be completed first

---

### Epic 2.2: Enhanced Filters Component
**Priority:** 🔴 Critical | **Effort:** 5 days | **Status:** 🔄 In Progress (MWPW-186594)

**Flowchart:** [Epic 2.2 - Enhanced Filters Component](https://www.figma.com/online-whiteboard/create-diagram/a149e8f5-e1c6-473f-85b6-221f33692a4e?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=482561d3-2053-47f0-95d3-cedf3083459c)

**Shows:**
- Current state (component exists, needs integration)
- Renderer integration
- URL parameter sync
- Filter state persistence
- Unblocks Explore and Extract epics

---

### Epic 2.3: Enhanced Search Component
**Priority:** 🔴 Critical | **Effort:** 6 days | **Status:** ✅ Structure Exists

**Flowchart:** [Epic 2.3 - Enhanced Search Component](https://www.figma.com/online-whiteboard/create-diagram/39cb105c-4dd8-42a7-912e-4e23a1649763?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=3b00bdfb-ccf3-47cd-ba29-27487dbd618a)

**Shows:**
- Current state (structure exists, needs integration)
- Renderer integration
- Debouncing implementation
- Search suggestions (blocked by Search Marquee team)
- URL parameter sync
- Unblocks Explore and Extract epics

---

### Epic 2.4: Image Upload Component
**Priority:** 🔴 Critical | **Effort:** 5 days | **Status:** 📋 Not Started

**Flowchart:** [Epic 2.4 - Image Upload Component](https://www.figma.com/online-whiteboard/create-diagram/328a5818-8863-4255-acdf-ee35ef854c66?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=99822846-c955-4f87-9242-6efce2e60242)

**Shows:**
- Upload interface (file input, drag & drop)
- File validation (type, size)
- Image preview generation
- Accessibility support
- Unblocks Extract Palette and Color Blindness Simulator

---

### Epic 2.5: CC Libraries Integration Service
**Priority:** 🔴 Critical | **Effort:** 9 days | **Status:** 📋 Not Started

**Flowchart:** [Epic 2.5 - CC Libraries Integration Service](https://www.figma.com/online-whiteboard/create-diagram/5bdf3571-1623-408d-889b-486ee8aba3a4?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=00fb843c-f6be-43bf-aeb5-76039b9d5fba)

**Shows:**
- Dependency on Authentication (Epic 1.3)
- CC Libraries service creation
- Library selector UI
- Save actions (colors, gradients, palettes)
- Unblocks all save functionality

---

### Epic 2.6: Share & Download Utilities
**Priority:** 🟡 High | **Effort:** 7 days | **Status:** 📋 Not Started

**Flowchart:** [Epic 2.6 - Share and Download Utilities](https://www.figma.com/online-whiteboard/create-diagram/aa5b8444-cb61-4fab-a610-69f32bc8e7b6?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=534fec81-2de8-49d7-afab-a39303d44489)

**Shows:**
- Share service (copy link, social media)
- Download service (file generation, download trigger)
- Export utilities (PNG/SVG generation)
- Unblocks all share/download actions

---

## 🟡 PHASE 3: Core Features

### Epic 3.1: Explore Palette/Gradients Page
**Priority:** 🟡 High | **Effort:** 14 days | **Status:** 🔄 In Progress  
**Jira Epic:** [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634) - JDI | Color Page Revamp | Explore page (integration)

**Flowchart:** [Epic 3.1 - Explore Palette Gradients Page](https://www.figma.com/online-whiteboard/create-diagram/c6f84a26-f5e5-490e-91c1-514eaec401c4?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=869d21af-bab2-4633-a550-7ebfb53de4c3)

**Shows:**
- Current state (gradients renderer complete, filters in progress)
- Palettes renderer creation
- API integration (blocked by API team)
- Complete modal implementation (depends on Epic 2.1, 2.5)
- Search integration (depends on Epic 2.3)

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074)
- Epic 2.1: Modal/Drawer System (MWPW-185800)
- Epic 2.2: Filters Component (MWPW-186594)
- Epic 2.3: Search Component
- Epic 2.5: CC Libraries Service
- Epic 2.6: Share & Download Utilities
- Palette Component (MWPW-185802) - [Component Flowchart](https://wiki.corp.adobe.com/display/~cano/PALETTE_FLOWCHART) | [Figma Flowchart](https://www.figma.com/online-whiteboard/create-diagram/bd8ce168-0b3e-4793-b77f-7290ef355e8f?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=f40bc417-b690-40e2-bbb4-51dc88ad06d8)
- Gradient Component (MWPW-185804) - [Component Flowchart](https://wiki.corp.adobe.com/display/~cano/GRADIENT_FLOWCHART) | [Figma Flowchart](https://www.figma.com/online-whiteboard/create-diagram/fbe59f65-6785-477f-88b3-ba802bc40732?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=1684b7d4-4b71-4cdb-b359-4c9f589b2e32)

---

### Epic 3.2: Extract Palette Page
**Priority:** 🟡 High | **Effort:** 13 days | **Status:** 📋 Not Started  
**Jira Epic:** [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872) - JDI | Color Page Revamp | Extract page (Integration)

**Flowchart:** [Epic 3.2 - Extract Palette Page](https://www.figma.com/online-whiteboard/create-diagram/620562f1-7624-4e28-80e0-9323e820b2e5?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=5c2ccfa8-ff40-4991-a6bc-a7a7fda2be2d)

**Shows:**
- Extract renderer creation (depends on Epic 2.4: Upload Component)
- Extraction API integration (blocked by API team)
- Extracted palette display
- Save extracted palette (depends on Epic 2.5: CC Libraries)

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074)
- Epic 2.1: Modal/Drawer System (MWPW-185800)
- Epic 2.4: Image Upload Component
- Epic 2.5: CC Libraries Service
- Epic 2.6: Share & Download Utilities
- Gradient Component (MWPW-185804) - Gradient Editor
- Palette Component (MWPW-185802) - For extracted palettes

---

### Epic 3.3: Color Wheel Page
**Priority:** 🟡 High | **Effort:** 12 days | **Status:** 📋 Not Started  
**Jira Epic:** [MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674) - JDI | Color Page Revamp | Color Wheel Page (Integration)

**Flowchart:** [Epic 3.3 - Color Wheel Page](https://www.figma.com/online-whiteboard/create-diagram/fc3ada19-8f9c-4f66-a2dc-808860596cb2?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=21ab5163-927b-41ae-a55a-09e9ec4ba00c)

**Shows:**
- Color wheel component (standalone)
- Color selection & display
- Palette generation (depends on Epic 2.5: CC Libraries)
- Modal integration (depends on Epic 2.1, 2.5, 2.6)

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074)
- Epic 2.1: Modal/Drawer System (MWPW-185800)
- Epic 2.5: CC Libraries Service
- Epic 2.6: Share & Download Utilities
- Palette Component (MWPW-185802) - For displaying generated palettes

---

## 🟢 PHASE 4: Accessibility Tools

### Epic 4.1: Contrast Checker
**Priority:** 🟢 Medium | **Effort:** 7 days | **Status:** 📋 Not Started  
**Jira Epic:** [MWPW-186710](https://jira.corp.adobe.com/browse/MWPW-186710) - JDI | Color Page Revamp | Contrast Checker (Integration)

**Flowchart:** [Epic 4.1 - Contrast Checker](https://www.figma.com/online-whiteboard/create-diagram/af4301ff-04c7-4e85-9fd2-48a03425d457?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=bfd0cdf3-c8b3-4bc4-a3ec-a8fe0857c8b5)

**Shows:**
- Contrast calculator (standalone)
- WCAG validation (AA/AAA levels)
- Color input methods (HEX, RGB, color picker)

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074) - For actions (optional)

---

### Epic 4.2: Color Blindness Simulator
**Priority:** 🟢 Medium | **Effort:** 9 days | **Status:** 📋 Not Started  
**Jira Epic:** [MWPW-186751](https://jira.corp.adobe.com/browse/MWPW-186751) - JDI | Color Page Revamp | Color Blindness checker page (Integration)

**Flowchart:** [Epic 4.2 - Color Blindness Simulator](https://www.figma.com/online-whiteboard/create-diagram/eb6d6eef-c871-4070-ac15-4b00e47db93d?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=793ead1c-8756-4de0-9df5-4c737794b979)

**Shows:**
- Simulator component (standalone)
- Filter types (Protanopia, Deuteranopia, Tritanopia)
- Image upload & preview (depends on Epic 2.4: Upload Component)
- Comparison features

**Dependencies:**
- Epic 2.0: Floating Toolbar (MWPW-187074) - For actions
- Epic 2.4: Image Upload Component - For uploading images
- Palette Component (MWPW-185802) - For displaying palette strips

---

## 🔵 PHASE 5: Documentation

### Epic 5.1: Global Variables Cheatsheet
**Priority:** 🔵 Low | **Effort:** 4 days | **Status:** 📋 Not Started

**Flowchart:** [Epic 5.1 - Global Variables Cheatsheet](https://www.figma.com/online-whiteboard/create-diagram/d16dfcc2-9cca-409e-9903-298b0e19709d?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=65d47616-7fb7-46a3-ba77-116ac9900850)

**Shows:**
- Variables display (extract, organize, display)
- Interactive examples (code snippets, live preview)
- Dependency on Navigation (Epic 1.1) for page access

---

## 📋 Flowchart Features

Each flowchart includes:

1. **User Stories Breakdown**
   - Multiple user stories per epic
   - Clear acceptance criteria flow

2. **Task Breakdown**
   - Detailed tasks for each user story
   - Sequential task flow
   - Task dependencies

3. **Dependency Checks**
   - Visual dependency gates
   - Blocker indicators
   - Wait states for dependencies

4. **Integration & Testing**
   - Unit tests
   - E2E tests
   - Accessibility tests
   - Performance tests

5. **Completion Criteria**
   - Clear completion markers
   - Epic completion state
   - Unblocks indicators

---

## 🎯 How to Use These Flowcharts

1. **Planning:** Use flowcharts to understand task breakdown and dependencies
2. **Sprint Planning:** Identify which epics can run in parallel vs sequentially
3. **Risk Management:** Identify blockers early (API dependencies, component dependencies)
4. **Progress Tracking:** Track completion of individual tasks within epics
5. **Communication:** Share flowcharts with stakeholders to show development flow

---

## 🔗 Component Flowcharts

### Core Components
- **[Floating Toolbar Component](https://wiki.corp.adobe.com/display/~cano/FLOATING_TOOLBAR_FLOWCHART)** - [MWPW-187074](https://jira.corp.adobe.com/browse/MWPW-187074) | [Figma Flowchart](https://www.figma.com/online-whiteboard/create-diagram/0e93d627-aaa3-429b-9102-0888f21ee59c?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=491b762-bf80-423e-b231-acab25a54422)
- **[Modal/Drawer Component](https://wiki.corp.adobe.com/display/~cano/MODAL_FLOWCHART)** - [MWPW-185800](https://jira.corp.adobe.com/browse/MWPW-185800) | [Figma Flowchart](https://www.figma.com/online-whiteboard/create-diagram/65a10438-8c86-47b3-951a-34fb33b8cfd4?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=c1a4dcb4-25a6-4669-91c4-c6439c60dfee)
- **[Palette Component](https://wiki.corp.adobe.com/display/~cano/PALETTE_FLOWCHART)** - [MWPW-185802](https://jira.corp.adobe.com/browse/MWPW-185802) | [Figma Flowchart](https://www.figma.com/online-whiteboard/create-diagram/bd8ce168-0b3e-4793-b77f-7290ef355e8f?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=f40bc417-b690-40e2-bbb4-51dc88ad06d8)
- **[Gradient Component](https://wiki.corp.adobe.com/display/~cano/GRADIENT_FLOWCHART)** - [MWPW-185804](https://jira.corp.adobe.com/browse/MWPW-185804) | [Figma Flowchart](https://www.figma.com/online-whiteboard/create-diagram/fbe59f65-6785-477f-88b3-ba802bc40732?utm_source=other&utm_content=edit_in_figjam&oai_id=&request_id=1684b7d4-4b71-4cdb-b359-4c9f589b2e32)

---

## 🔗 Related Documents

- **[Epic Dependencies and Development Sequence Board](https://www.figma.com/board/09JHA8g1dyO0LR6Y6lBNlv/Epic-Dependencies-and-Development-Sequence?node-id=1-24&t=8VWvgv0rrtyfbSLU-0)** - Foundation Infrastructure & Epic sequencing (Updated 2026-02-02)
- [Epic Breakdown Prioritized](https://wiki.corp.adobe.com/display/~cano/EPIC_BREAKDOWN_PRIORITIZED) - Detailed epic breakdown with user stories
- [Color Explorer Combined Plan](https://wiki.corp.adobe.com/display/~cano/COLOR_EXPLORER_COMBINED_PLAN) - Implementation plan for gradients and palettes
- [Color Explorer Story Mapping](https://wiki.corp.adobe.com/display/~cano/COLOR_EXPLORER_STORY_MAPPING) - User journey and story mapping
- [Epic Dependencies Diagram](https://www.figma.com/online-whiteboard/create-diagram/ac814ffd-afdf-45f8-8d9b-6cf4e630d26e) - Overall dependency visualization
- [Component LOE Calculation](https://wiki.corp.adobe.com/display/~cano/COMPONENT_LOE_CALCULATION) - LOE breakdown for Modal, Palette, Gradient, and Toolbar

---

**Last Updated:** 2026-02-02  
**Total Epics:** 16 (includes Epic 1.0 - Foundation Infrastructure)  
**Total Epic Flowcharts:** 15 (Epic 1.0 owned by PLG Team)  
**Total Component Flowcharts:** 4  

**MVP Scope Changes:**
- Epic 1.1 (Color Navigation): NOT MVP - simplified GNAV integration sufficient
- Epic 1.2 (Color Home): NOT MVP - entire page not in MVP scope
