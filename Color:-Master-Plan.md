# Color Master Plan

**Last Updated:** 2026-02-02  
**Status:** Epic 0.1 (Planning) Complete ✅ | Epic 0.2 (Data Service) In Progress 🔄 | Epic 3.1 (Explore) In Progress 🔄  
**Total Epics:** 18 | **MVP LOE:** 107 days (11 sprints) | **Full LOE:** 119 days (12 sprints)

---

## Quick Navigation

- [Quick Start](#quick-start)
- [MVP Scope Timeline](#mvp-scope-timeline)
- [Phase Structure](#phase-structure)
- [Phase 0 Foundation Planning](#phase-0-foundation-planning)
- [Phase 1 Foundation Infrastructure](#phase-1-foundation-infrastructure)
- [Phase 2 Shared Components](#phase-2-shared-components)
- [Phase 3 Feature Pages](#phase-3-feature-pages)
- [Phase 4 Documentation](#phase-4-documentation)
- [LOE Summary Timeline](#loe-summary-timeline)
- [Key Links](#key-links)

---

## Quick Start

| Step | Document | What You'll Find |
|------|----------|------------------|
| **1. Start Here** | This page | All 17 epics, status, LOE, dependencies |
| **2. Detailed Breakdown** | [Color: Epic Breakdown Prioritized](Color:-Epic-Breakdown-Prioritized) | User stories, tasks, sprint planning |
| **3. Visual Flowcharts** | [Figma: Epic Dependencies Board](https://www.figma.com/board/09JHA8g1dyO0LR6Y6lBNlv/Epic-Dependencies-and-Development-Sequence?node-id=1-24) | Visual dependency diagram |

---

## MVP Scope Timeline

**Phase 0:** Epic 0.1 Planning ✅ Complete | Epic 0.2 Data Service 🔄 In Progress ([`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer)) - **Blocks all features**

| Scope | Timeline | Sprints | What's Excluded |
|-------|----------|---------|-----------------|
| **Full Scope** | 120-121 days (~6 months) | 12 sprints | Everything included |
| **MVP Only** | 108-109 days (~5.5 months) | 11 sprints | ❌ Epic 1.1 (Nav) & 1.2 (Home) |

---

## Phase Structure

```
🔵 PHASE 0: Foundation & Planning
    ├─ Epic 0.1: Planning & Documentation (✅ Complete) - Frontend Team
    └─ Epic 0.2: Data Service & API (🔄 In Progress) - PLG Team → BLOCKS ALL ↓

🔴 PHASE 1: Foundation (20-21 days, 8-9 MVP)
    ├─ Epic 1.1: Navigation (6d) ⚠️ NOT MVP
    ├─ Epic 1.2: Home (6d) ⚠️ NOT MVP
    └─ Epic 1.3: Auth (8-9d) ✅ MVP

🔴 PHASE 2: Shared Components (41 days) ✅ MVP - CRITICAL PATH
    ├─ Epic 2.0: Toolbar (5-7d) → Blocks 2.1
    ├─ Epic 2.1: Modal (8d)
    ├─ Epic 2.2: Filters (5d) 🔄 In Progress
    ├─ Epic 2.3: Search (6d)
    ├─ Epic 2.4: Upload (5d)
    ├─ Epic 2.5: CC Libraries (9d)
    └─ Epic 2.6: Share/Download (7d)

🟡 PHASE 3: Feature Pages (55 days) ✅ MVP
    ├─ Epic 3.1: Explore (14d) 🔄 In Progress
    ├─ Epic 3.2: Extract (13d)
    ├─ Epic 3.3: Color Wheel (12d)
    ├─ Epic 3.4: Contrast Checker (7d)
    └─ Epic 3.5: Color Blindness Simulator (9d)

🔵 PHASE 4: Documentation (4 days) ✅ MVP
    └─ Epic 4.1: Variables Cheatsheet (4d)
```

---

## Phase 0 Foundation Planning

### Epic 0.1: Project Planning & Documentation
**Priority:** 🔵 Foundation | **Effort:** ~2 weeks | **Status:** ✅ Complete  
**Owner:** Frontend Team

**Deliverables:**
- **Epic Breakdown** - 18 epics, user stories, tasks, dependencies mapped
- **LOE Analysis** - 119 days total, 107 days MVP, sprint planning
- **Visual Flowcharts** - Figma dependency diagrams, component flowcharts
- **Documentation Structure** - GitHub docs, Confluence master docs, README organization
- **MVP Scope Definition** - Prioritization, phase structure, critical path identification

**Documentation:**
- [Color: Epic Breakdown Prioritized](Color:-Epic-Breakdown-Prioritized)
- [Color: Epic LOE Summary](Color:-Epic-LOE-Summary)
- [Color: Epic Flowcharts Index](Color:-Epic-Flowcharts-Index)
- [Figma Epic Dependencies Board](https://www.figma.com/board/09JHA8g1dyO0LR6Y6lBNlv/Epic-Dependencies-and-Development-Sequence?node-id=1-24)

---

### Epic 0.2: Data Service & API Infrastructure Layer
**Priority:** 🔵 Foundation | **Effort:** TBD | **Status:** 🔄 In Progress  
**Branch:** [`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer) | **Owner:** PLG Team

**Critical:** Blocks ALL Epic 1.1-4.1 (All frontend features)

**Includes:**
- **Data Service API Layer** - RESTful endpoints for palettes, gradients, color data
- **API Contracts** - Data format specifications, authentication layer
- **Data Models & Schemas** - Palette, gradient, color metadata structures
- **Backend Services** - Database, CDN configuration, deployment architecture
- **Infrastructure Foundation** - Service abstraction, error handling, performance optimization

---

## Phase 1 Foundation Infrastructure

| Epic | Priority | LOE | Status | MVP | Notes |
|------|----------|-----|--------|-----|-------|
| **1.1: Color Navigation** | 🟡 Medium | 6 days | 📋 Not Started | ⚠️ **NOT MVP** | Simplified GNAV sufficient. [Flowchart](https://www.figma.com/online-whiteboard/create-diagram/67742b74-972d-49d3-9a8c-154276b86c7d) |
| **1.2: Color Home** | 🟡 Medium | 6 days | 📋 Not Started | ⚠️ **NOT MVP** | Entire page deferred post-launch. [MWPW-186752](https://jira.corp.adobe.com/browse/MWPW-186752) |
| **1.3: Authentication** | 🔴 Critical | 8-9 days | 📋 Not Started | ✅ **REQUIRED** | Auth service, YOLO modal, auth guard, component states. [Flowchart](https://www.figma.com/online-whiteboard/create-diagram/23a2cb79-f1a8-4f4a-9ae0-ace2fb071f29) |
| **Phase 1 Total** | | **20-21 days** | | **8-9 days MVP** | |

---

## Phase 2 Shared Components

**Critical Path:** These components are reused across all features. Must complete before Phase 3.

### Epic 2.0: Floating Toolbar Component ⚠️ BLOCKS EPIC 2.1
**Priority:** 🔴 Critical | **Effort:** 5-7 days | **Status:** 📋 Not Started  
**Jira:** [MWPW-187074](https://jira.corp.adobe.com/browse/MWPW-187074)

**Why Critical:** Used by 7+ pages (Explore, Extract, Color Wheel, Modal, etc.)

**Features:**
- Modal-based & sticky variants | Responsive sizes (XL, L, M, S)
- 5 action buttons: Copy HEX, Share, Download, Save to CC Libraries, Open in Express
- Libraries panel integration (open/closed states)
- Content types: Palette toolbar, Gradient toolbar

**Blocks:** Epic 2.1 (Modal/Drawer System)

---

### Other Phase 2 Epics

| Epic | Priority | LOE | Status | Key Features |
|------|----------|-----|--------|--------------|
| **2.1: Modal/Drawer System** | 🔴 Critical | 8 days | 🔄 Partially Complete | Modal content, drawer variant, focus management |
| **2.2: Enhanced Filters** | 🔴 Critical | 5 days (2 remaining) | 🔄 In Progress | Renderer integration, URL sync, state persistence |
| **2.3: Search Component** | 🔴 Critical | 6 days | ✅ Structure Exists | Renderer integration, debouncing, search suggestions |
| **2.4: Image Upload** | 🔴 Critical | 5 days | 📋 Not Started | Upload interface, file validation, image preview |
| **2.5: CC Libraries Service** | 🔴 Critical | 9 days | 📋 Not Started | Depends on Epic 1.3 (Auth). Library selector, save actions |
| **2.6: Share & Download** | 🟡 High | 7 days | 📋 Not Started | Share service, download service, export utilities |

**Phase 2 Total:** 41 days (All MVP)

---

## Phase 3 Feature Pages

All pages are equal importance - 5 standalone pages with integrated toolbars and actions.

| Epic | Priority | LOE | Status | Jira | Dependencies | Key Features |
|------|----------|-----|--------|------|--------------|--------------|
| **3.1: Explore Page** | 🟡 High | 14 days | 🔄 **In Progress** | [MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634) | Epic 2.0, 2.1, 2.2, 2.3, 2.5, 2.6 | Gradients renderer (✅ complete), palettes renderer, API integration |
| **3.2: Extract Page** | 🟡 High | 13 days | 📋 Not Started | [MWPW-185872](https://jira.corp.adobe.com/browse/MWPW-185872) | Epic 2.0, 2.1, 2.4, 2.5, 2.6 | Extract renderer, extraction API, palette display |
| **3.3: Color Wheel** | 🟡 High | 12 days | 📋 Not Started | [MWPW-186674](https://jira.corp.adobe.com/browse/MWPW-186674) | Epic 2.0, 2.1, 2.5, 2.6 | Color wheel component, palette generation |
| **3.4: Contrast Checker** | 🟡 High | 7 days | 📋 Not Started | [MWPW-186710](https://jira.corp.adobe.com/browse/MWPW-186710) | Epic 2.0 (optional) | Contrast calculator, WCAG validation, color input methods |
| **3.5: Color Blindness Simulator** | 🟡 High | 9 days | 📋 Not Started | [MWPW-186751](https://jira.corp.adobe.com/browse/MWPW-186751) | Epic 2.0, 2.4 | Simulator component, filter types, image upload, before/after views |
| **Phase 3 Total** | | **55 days** | | | | **All MVP** |

---

## Phase 4 Documentation

| Epic | Priority | LOE | Status | Key Features |
|------|----------|-----|--------|--------------|
| **4.1: Variables Cheatsheet** | 🔵 Low | 4 days | 📋 Not Started | Variables display page, interactive examples, dependency on Epic 1.1 |

---

## LOE Summary Timeline

### All Phases Summary

| Phase | Description | Total LOE | MVP LOE | Status | Notes |
|-------|-------------|-----------|---------|--------|-------|
| **Phase 0** | Foundation & Planning | ~2 weeks (Epic 0.1) + TBD (Epic 0.2) | Required | Epic 0.1 ✅ Complete, Epic 0.2 🔄 In Progress | Planning complete, Data Service blocks all features |
| **Phase 1** | Foundation Infrastructure | 19 days | 7 days | Epic 1.3 only | Epic 1.1 & 1.2 NOT MVP |
| **Phase 2** | Shared UI Components | 41 days | 41 days | Partially started | Critical path |
| **Phase 3** | Feature Pages | 55 days | 55 days | Epic 3.1 in progress | All MVP - 5 pages |
| **Phase 4** | Documentation | 4 days | 4 days | Not started | All MVP |
| **TOTAL** | | **119 days** | **107 days** | | **12 days saved by deferring Epic 1.1 & 1.2** |

### Timeline Estimates

**Assumptions:** 2-week sprints (10 working days), 1 developer full-time, no external blockers

| Scope | Days | Sprints | Months |
|-------|------|---------|--------|
| **Full Scope** | 120-121 days | 12 sprints | ~6 months |
| **MVP Only** | 108-109 days | 11 sprints | ~5.5 months |

### Summary by Priority

| Priority | Total LOE | MVP LOE | Impact |
|----------|-----------|---------|--------|
| 🔴 **Critical** | 61-62 days | 49-50 days | Phase 1 (8-9 MVP) + Phase 2 (41) |
| 🟡 **High** | 55 days | 55 days | Phase 3 (All MVP - 5 pages) |
| 🔵 **Low** | 4 days | 4 days | Phase 4 (All MVP) |

### Key Notes

1. **Phase 0 (Foundation)** - Epic 0.1 Planning ✅ Complete (~2 weeks), Epic 0.2 Data Service 🔄 In Progress (LOE TBD by PLG Team, blocks ALL frontend features)
2. **MVP Excludes** - Epic 1.1 (Navigation, 6d) & Epic 1.2 (Home, 6d) = 12 days saved
3. **Critical Path** - Epic 0.2 → Phase 2 → Phase 3
4. **In Progress** - Epic 2.2 (Filters, 2d remaining), Epic 3.1 (Explore)
5. **External Dependencies** - Color API (blocks 3.1), Extraction API (blocks 3.2), Search API (blocks 2.3)

---

## Key Links

### Figma Design
- **[Design Spec](https://www.figma.com/design/mcJuQTxJdWsL0dMmqaecpn/Final-Color-Expansion-CCEX-221263?node-id=5533-156861)** - Final Color Expansion CCEX-221263
- **[Epic Dependencies Board](https://www.figma.com/board/09JHA8g1dyO0LR6Y6lBNlv/Epic-Dependencies-and-Development-Sequence?node-id=1-24)** - Visual dependency diagram

### Jira Epics (Top Priority)
- **[MWPW-187074](https://jira.corp.adobe.com/browse/MWPW-187074)** - Floating Toolbar (Epic 2.0) ⚠️ Blocks Epic 2.1
- **[MWPW-185800](https://jira.corp.adobe.com/browse/MWPW-185800)** - Modal/Drawer (Epic 2.1)
- **[MWPW-184634](https://jira.corp.adobe.com/browse/MWPW-184634)** - Explore Page (Epic 3.1) 🔄 In Progress
- **[MWPW-186594](https://jira.corp.adobe.com/browse/MWPW-186594)** - Filters (Epic 2.2) 🔄 In Progress
- **[Color: Page Revamp Epics](Color:-Page-Revamp-Epics)** - All Jira Epics

### Branches
- **[`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer)** - Epic 0.2 Data Service (PLG Team)

### Detailed Documentation
- **[Color: Epic Flowcharts Index](Color:-Epic-Flowcharts-Index)** - All epic flowcharts
- **[Color: Epic Breakdown Prioritized](Color:-Epic-Breakdown-Prioritized)** - Detailed user stories & tasks
- **[Color: Epic LOE Summary](Color:-Epic-LOE-Summary)** - Detailed LOE calculations
- **[Color: Components By Figma Pages](Color:-Components-By-Figma-Pages)** - Component mapping
- **[Color: Epic Dependencies With Links](Color:-Epic-Dependencies-With-Links)** - Dependency mapping

---

**Last Updated:** 2026-02-03  
**Maintained by:** Frontend Team  
**Current Status:** Epic 0.1 Complete ✅, Epic 0.2 (PLG) 🔄 In Progress, Epic 3.1 (Frontend) 🔄 In Progress
