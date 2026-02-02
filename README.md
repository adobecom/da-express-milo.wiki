# Wiki Documentation - Local Files

This folder contains wiki documentation files ready for upload to the GitHub wiki at:
https://github.com/adobecom/da-express-milo/wiki

---

## Files Created

### Core Pages
1. **Home.md** - Main wiki landing page with quick navigation
2. **Color-Master-Plan.md** - Complete project overview (condensed version from CONFLUENCE_MASTER_PLANNING_CONDENSED.md)

### Supporting Documentation
3. **WIKI_UPLOAD_INSTRUCTIONS.md** - Step-by-step guide for uploading to GitHub wiki
4. **README.md** - This file, documenting the wiki folder structure

---

## Additional Pages Needed

The following pages are referenced in the wiki but need to be created from existing planning documents:

### From `/dev/01-planning/` folder:
- **Epic-Breakdown-Prioritized.md** (from EPIC_BREAKDOWN_PRIORITIZED.md)
- **Epic-LOE-Summary.md** (from EPIC_LOE_SUMMARY.md)
- **Epic-Flowcharts-Index.md** (from EPIC_FLOWCHARTS_INDEX.md)
- **Color-Page-Revamp-Epics.md** (from COLOR_PAGE_REVAMP_EPICS.md)
- **Epic-Dependencies-With-Links.md** (from EPIC_DEPENDENCIES_WITH_LINKS.md)
- **Components-By-Figma-Pages.md** (from COMPONENTS_BY_FIGMA_PAGES.md)

---

## Naming Convention

All wiki files follow this pattern:
- ✅ **Filename:** `Camel-Case-With-Hyphens.md`
- ✅ **Wiki Page Title:** `Camel Case With Spaces` (no .md)
- ✅ **Wiki URL:** `.../wiki/Camel-Case-With-Hyphens`
- ✅ **Links:** `[Page Title](Camel-Case-With-Hyphens)` (no .md)

---

## Upload Process

See **WIKI_UPLOAD_INSTRUCTIONS.md** for detailed steps on how to:
1. Navigate to the GitHub wiki
2. Create/edit pages
3. Format links correctly
4. Verify uploads

---

## Auto-Conversion Script (Optional)

To automatically convert all planning `.md` files to wiki format:

```bash
# Convert underscores to hyphens and copy to wiki folder
for file in dev/01-planning/*.md; do
  filename=$(basename "$file" .md)
  wiki_name=$(echo "$filename" | sed 's/_/-/g')
  cp "$file" "dev/01-planning/wiki/${wiki_name}.md"
done
```

---

## Maintenance

- Keep wiki files in sync with planning documents in `/dev/01-planning/`
- Update **Home.md** when new pages are added
- Update **Color-Master-Plan.md** when epics or timelines change
- Verify all internal links after updates

---

**Created:** 2026-02-02  
**Last Updated:** 2026-02-02
