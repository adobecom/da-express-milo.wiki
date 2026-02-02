# Epic LOE (Level of Effort) Summary

**Last Updated:** 2026-02-02  
**Source:** `dev/01-planning/EPIC_BREAKDOWN_PRIORITIZED.md`

**MVP Scope Update:**
- ⚠️ **Epic 1.1 & 1.2 are NOT MVP** - Simplified versions sufficient for initial launch

**Phase 0 - Data Service (PLG Team):**
- 🔵 **Epic 1.0: Data Service & API Infrastructure** - 🔄 In Progress
- **Branch:** [`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer)
- **Blocks:** All frontend features (Epic 1.1-5.1)
- **LOE:** TBD by PLG Team

---

## 📊 Total LOE Breakdown by Phase

### 🔵 PHASE 0: Data Service (PLG Team)
| Epic | Description | LOE (Days) | Status |
|------|-------------|------------|--------|
| Epic 1.0 | Data Service & API Infrastructure | TBD | 🔄 In Progress |
| **Phase 0 Note** | | | [`color-service-layer`](https://github.com/adobecom/da-express-milo/tree/color-service-layer) |

**Note:** Phase 0 must be completed before frontend work (Phase 1-5) can be integrated with real data.

---

### 🔴 PHASE 1: Foundation Infrastructure
| Epic | Description | LOE (Days) | MVP Status |
|------|-------------|------------|------------|
| Epic 1.1 | Color Navigation System | 6 | ⚠️ **NOT MVP** |
| Epic 1.2 | Color Home / Landing Page | 6 | ⚠️ **NOT MVP** |
| Epic 1.3 | Color Sign In / Authentication | 7 | ✅ Required |
| **Phase 1 Subtotal** | | **19 days** | |

---

### 🔴 PHASE 2: Shared UI Components
| Epic | Description | LOE (Days) |
|------|-------------|------------|
| Epic 2.1 | Enhanced Modal/Drawer System | 9 |
| Epic 2.2 | Enhanced Filters Component | 5 |
| Epic 2.3 | Enhanced Search Component | 6 |
| Epic 2.4 | Image Upload Component | 5 |
| Epic 2.5 | CC Libraries Integration Service | 9 |
| Epic 2.6 | Share & Download Utilities | 7 |
| **Phase 2 Subtotal** | | **41 days** |

---

### 🟡 PHASE 3: Core Features
| Epic | Description | LOE (Days) |
|------|-------------|------------|
| Epic 3.1 | Explore Palette/Gradients Page | 14 |
| Epic 3.2 | Extract Palette Page | 13 |
| Epic 3.3 | Color Wheel Page | 12 |
| **Phase 3 Subtotal** | | **39 days** |

---

### 🟢 PHASE 4: Accessibility Tools
| Epic | Description | LOE (Days) |
|------|-------------|------------|
| Epic 4.1 | Contrast Checker | 7 |
| Epic 4.2 | Color Blindness Simulator | 9 |
| **Phase 4 Subtotal** | | **16 days** |

---

### 🔵 PHASE 5: Documentation
| Epic | Description | LOE (Days) |
|------|-------------|------------|
| Epic 5.1 | Global Variables Cheatsheet | 4 |
| **Phase 5 Subtotal** | | **4 days** |

---

## 🎯 GRAND TOTAL

**Total LOE: 119 days**

### 🎯 MVP-ONLY TOTAL

**MVP LOE: 107 days** (excluding Epic 1.1 & 1.2)

**Breakdown:**
- Phase 1: 7 days (Epic 1.3 only)
- Phase 2: 41 days (all required)
- Phase 3: 39 days (all required)
- Phase 4: 16 days (all required)
- Phase 5: 4 days (all required)

**Non-MVP LOE: 12 days** (Epic 1.1 + Epic 1.2)

---

## 📅 Breakdown by Sprint (Assuming 2-week sprints)

### Sprint 1-2: Foundation (Critical Path)
- Phase 1: Foundation Infrastructure
- **Total: 19 days** (12 days NOT MVP, 7 days MVP)
- ⚠️ **MVP-Only: 7 days** (Epic 1.3 only - Epic 1.1 & 1.2 are NOT MVP)

### Sprint 3-4: Shared Components (Critical Path)
- Phase 2: Shared UI Components
- **Total: 41 days**

### Sprint 5-7: Core Features
- Phase 3: Core Features
- **Total: 39 days**

### Sprint 8-9: Accessibility Tools
- Phase 4: Accessibility Tools
- **Total: 16 days**

### Sprint 10: Documentation
- Phase 5: Documentation
- **Total: 4 days**

---

## 📊 Summary by Priority

| Priority | Total LOE (Days) | MVP LOE (Days) | Epics |
|----------|------------------|----------------|-------|
| 🔴 Critical | 60 days | 48 days | Phase 1 (19 total, 7 MVP) + Phase 2 (41) |
| 🟡 High | 39 days | 39 days | Phase 3 (39) |
| 🟢 Medium | 16 days | 16 days | Phase 4 (16) |
| 🔵 Low | 4 days | 4 days | Phase 5 (4) |

**Note:** Phase 1 includes 12 days of non-MVP work (Epic 1.1 & 1.2)

---

## ⚠️ Notes

1. **MVP Scope:**
   - ⚠️ **Epic 1.1** (Color Navigation) - **NOT MVP** (6 days) - Simplified GNAV integration sufficient
   - ⚠️ **Epic 1.2** (Color Home) - **NOT MVP** (6 days) - Entire page not in MVP scope
   - **MVP-Only LOE: 107 days** (excludes Epic 1.1 & 1.2)

2. **Epic 2.2** (Filters Component) shows 5 days total, with 2 days remaining from MWPW-186594 (already in progress)

3. **Epic 2.5** (CC Libraries) depends on Epic 1.3 (Authentication) - must complete auth first

4. **External Dependencies** not included in LOE:
   - Color API availability (blocks Epic 3.1)
   - Color Extraction API (blocks Epic 3.2)
   - Search Marquee API (blocks Epic 2.3 search suggestions)

5. **Epic 2.7** (Palette Component System) is NOT included in this total - it's a new epic identified separately
   - Estimated: 9-13 days (from `dev/01-planning/EPIC_2_7_PALETTE_COMPONENT_SYSTEM.md`)
   - Should be added to Phase 2 if approved

---

## 🔄 Updated Total (Including Epic 2.7)

If Epic 2.7 (Palette Component System) is added to Phase 2:

| Phase | Original LOE | Epic 2.7 Addition | Updated LOE |
|-------|--------------|-------------------|-------------|
| Phase 2 | 41 days | +9-13 days | **50-54 days** |
| **Grand Total** | **119 days** | **+9-13 days** | **128-132 days** |

---

## 📈 Timeline Estimate

Assuming:
- 2-week sprints (10 working days)
- 1 developer working full-time
- No external blockers

### Full Scope (All Epics)
**Timeline:** 12 sprints (24 weeks / ~6 months)  
**With Epic 2.7:** 13-14 sprints (26-28 weeks / ~6.5-7 months)

### MVP Only (Excluding Epic 1.1 & 1.2)
**Timeline:** 11 sprints (22 weeks / ~5.5 months)  
**With Epic 2.7:** 12-13 sprints (24-26 weeks / ~6-6.5 months)

**Time Saved by Deferring Epic 1.1 & 1.2:** 1-2 weeks

---

**Last Updated:** 2025-01-27
