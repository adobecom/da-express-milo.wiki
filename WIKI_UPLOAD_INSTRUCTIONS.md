# Wiki Upload Instructions

## How to Upload to GitHub Wiki

### Prerequisites
- Access to the GitHub repository: https://github.com/adobecom/da-express-milo
- Permission to edit the wiki

---

## Upload Steps

### 1. Navigate to the Wiki
Go to: https://github.com/adobecom/da-express-milo/wiki

### 2. Create/Edit Pages

For each `.md` file in this `wiki/` folder:

1. Click **"New Page"** or edit existing page
2. **Page Title:** Use the filename WITHOUT `.md` extension
   - Example: `Color-Master-Plan.md` → Page title: `Color Master Plan`
   - GitHub will automatically create the URL-friendly slug
3. **Content:** Copy and paste the entire content from the `.md` file
4. Click **"Save Page"**

---

## Pages to Create/Update

### Core Planning Documentation
1. **Home** (Home.md) - Main landing page
2. **Color Master Plan** (Color-Master-Plan.md) - Complete overview
3. **Epic Breakdown Prioritized** (Epic-Breakdown-Prioritized.md) - Detailed breakdown
4. **Epic LOE Summary** (Epic-LOE-Summary.md) - Effort estimates
5. **Epic Flowcharts Index** (Epic-Flowcharts-Index.md) - Flowchart links
6. **Color Page Revamp Epics** (Color-Page-Revamp-Epics.md) - Jira tickets
7. **Epic Dependencies With Links** (Epic-Dependencies-With-Links.md) - Dependencies
8. **Components By Figma Pages** (Components-By-Figma-Pages.md) - Component mapping

---

## Wiki Page Naming Convention

✅ **Correct:**
- Page Title: `Color Master Plan`
- Wiki URL: `.../wiki/Color-Master-Plan`
- Link in markdown: `[Color Master Plan](Color-Master-Plan)`

❌ **Incorrect:**
- `Color-Master-Plan.md` (no .md extension)
- `Color_Master_Plan` (no underscores)
- `color-master-plan` (use Camel Case)

---

## Link Format

### Internal Wiki Links
```markdown
[Color Master Plan](Color-Master-Plan)
[Epic LOE Summary](Epic-LOE-Summary)
```

### External Links (GitHub, Figma, Jira)
```markdown
[GitHub Branch](https://github.com/adobecom/da-express-milo/tree/color-service-layer)
[Figma Design](https://www.figma.com/design/...)
[Jira Ticket](https://jira.corp.adobe.com/browse/MWPW-xxxxx)
```

---

## Updating Existing Pages

1. Navigate to the wiki page
2. Click **"Edit"** button (top right)
3. Update content
4. Click **"Save Page"**

---

## Sidebar (Optional)

To create a custom sidebar:
1. Create a page named `_Sidebar`
2. Add navigation links in the order you want them to appear
3. GitHub will automatically use this as the sidebar for all pages

Example `_Sidebar` content:
```markdown
## Planning Docs
* [Home](Home)
* [Color Master Plan](Color-Master-Plan)

## Epics
* [Epic Breakdown](Epic-Breakdown-Prioritized)
* [Epic LOE Summary](Epic-LOE-Summary)
* [Epic Flowcharts](Epic-Flowcharts-Index)

## Technical
* [General Architecture](Color:-General-Architecture)
* [Component Architecture](Color:-Component-Architecture)
```

---

## Notes

- GitHub wiki automatically creates page history (version control)
- Wiki pages support GitHub Flavored Markdown
- Tables, links, and emojis are fully supported
- Internal links are case-sensitive
- No need to manually create anchor links - GitHub auto-generates them from headings

---

## Verification

After uploading, verify:
1. ✅ All internal links work (no 404s)
2. ✅ Tables render correctly
3. ✅ External links open in new tabs
4. ✅ Emojis display properly
5. ✅ Code blocks have syntax highlighting

---

**Last Updated:** 2026-02-02
