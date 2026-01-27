# Color Explorer Block - Technical Guide

## Overview

The Color Explorer block is a flexible, multi-variant block that displays color-related content (gradients, palettes, extracted colors) with filtering, search, and modal interactions.

**Current Status:** Gradients variant is fully implemented and production-ready.

## Architecture

### Functional Factory Pattern

The block uses a functional factory pattern with no classes (except imported libraries):

- **Entry Point** (`color-explorer.js`): Parses configuration from block authoring
- **Factory** (`factory/createColorRenderer.js`): Creates appropriate renderer based on variant
- **Renderers**: Variant-specific rendering logic (gradients, strips, extract)
- **Services**: Shared data and modal management
- **Components**: Reusable UI components (filters, search, load more)

### File Structure

```
express/code/blocks/color-explorer/
├── color-explorer.js                    # Main entry point
├── color-explorer.css                   # Styles
├── factory/
│   └── createColorRenderer.js          # Renderer factory
├── renderers/
│   ├── createBaseRenderer.js           # Shared base renderer
│   └── createGradientsRenderer.js      # Gradients variant renderer
├── components/
│   ├── createFiltersComponent.js       # Filter dropdowns (Spectrum Web Components)
│   ├── createLoadMoreComponent.js      # Load More button
│   └── createSearchComponent.js        # Search input
├── services/
│   └── createColorDataService.js      # Data fetching and caching
└── modal/
    ├── createColorModalManager.js      # Modal orchestration
    └── createGradientModal.js          # Gradient modal UI
```

## Gradients Variant

### Features

- **Grid Layout**: Responsive 1/2/3 column grid (mobile/tablet/desktop)
- **Pagination**: Initial display of 24 gradients, Load More increments by 12
- **Filters**: Type, Category, Time filters using Spectrum Web Components V2
- **Keyboard Navigation**: Full ARIA grid pattern with arrow keys, Home/End, PageUp/Down
- **Accessibility**: Screen reader announcements, proper ARIA attributes, focus management
- **Modal Interaction**: Click gradient card or action button to open modal

### Data Structure

Gradients are currently hardcoded (temporary for POC). Future API integration will replace this.

```javascript
{
  id: 'g1',
  name: 'Palette name lorem ipsum',
  gradient: 'linear-gradient(90deg, rgba(166, 160, 148, 1) 0%, ...)'
}
```

### Keyboard Navigation

**Grid Navigation:**
- `Tab`: Enter grid (focuses first card), then exits grid
- `Arrow Keys`: Navigate between gradient cards
- `Home/End`: Jump to first/last in row (Ctrl+Home/End for first/last overall)
- `PageUp/PageDown`: Navigate by rows
- `Enter`: Focus action button inside card
- `Escape`: Return to grid navigation from button

**Focus Management:**
- Only one card has `tabindex="0"` at a time (the focused card)
- All other cards have `tabindex="-1"`
- Action buttons have `tabindex="-1"` (not in Tab sequence)

### Responsive Breakpoints

- **Mobile** (≤768px): 1 column, 16px gap
- **Tablet** (769px-1199px): 2 columns, 24px gap
- **Desktop** (≥1200px): 3 columns, 24px gap

### Pagination

- **Initial Count**: 24 gradients displayed
- **Load More Increment**: 12 gradients per click
- **Load More Button**: Hides when all gradients are displayed, reappears on filter/search reset

## Components

### Filters Component

Uses Spectrum Web Components V2 (`sp-picker`, `sp-menu`, `sp-menu-item`) for dropdowns.

**Features:**
- Dynamic loading of Spectrum components via `esm.sh` CDN
- CSS import resolution and injection into Shadow DOM
- Results count display
- Filter change callbacks

**Public API:**
```javascript
{
  element: HTMLElement,
  getValues: () => Object,
  reset: () => void,
  updateCount: (count: number) => void,
  destroy: () => void
}
```

### Load More Component

Creates a "Load More" button with SVG icon.

**Features:**
- Shows/hides based on remaining gradients
- Displays count of additional gradients available
- Uses existing SVG icon system (`getIconElementDeprecated`, `convertToInlineSVG`)

## State Management

Uses `BlockMediator` for state management:

```javascript
BlockMediator.set(stateKey, {
  selectedItem: null,
  currentData: initialData,
  allData: initialData,
  searchQuery: '',
  totalCount: initialData.length,
});
```

## Testing

### Nala Tests (E2E)

Located in `nala/blocks/color-explorer/`:
- `color-explorer.page.cjs`: Page Object Model
- `color-explorer.test.cjs`: E2E tests with 404 graceful degradation
- `color-explorer.block.json`: Test specification

**Test Coverage:**
- Block rendering and structure
- Load More functionality
- Keyboard navigation
- Card interactions
- Accessibility validation
- SEO checks
- Responsive layout

### Unit Tests

Located in `test/blocks/color-explorer/`:
- `createGradientsRenderer.test.js`: Unit tests for renderer

**Test Coverage:**
- Initialization
- Rendering
- Gradient cards
- Pagination
- Keyboard navigation
- Update and refresh
- Cleanup

## Configuration

### Block Authoring

Add the block with variant class:

```html
<div class="color-explorer gradients">
  <!-- Optional: Table rows for config -->
  <div>
    <div>apiEndpoint</div>
    <div>/api/color/gradients</div>
  </div>
  <div>
    <div>limit</div>
    <div>24</div>
  </div>
</div>
```

### Configuration Options

- `variant`: 'gradients' | 'strips' | 'extract' (default: 'strips')
- `apiEndpoint`: API endpoint URL
- `limit`: Results limit
- `searchEnabled`: Enable search (default: true)
- `modalType`: 'drawer' | 'full-screen' (default: 'drawer')

## Future API Integration

When backend API is ready:

1. Replace `getMockData()` in `color-explorer.js` with actual API call
2. Update `createColorDataService.js` to fetch from API
3. Remove hardcoded gradients from `createGradientsRenderer.js`

**Expected API Response:**
```json
{
  "gradients": [
    {
      "id": "g1",
      "name": "Gradient Name",
      "gradient": "linear-gradient(...)",
      "type": "linear",
      "category": "nature"
    }
  ],
  "total": 36,
  "page": 1,
  "limit": 24
}
```

## Accessibility

### ARIA Attributes

- `role="grid"` on grid container
- `role="gridcell"` on each gradient card
- `aria-label`, `aria-posinset`, `aria-setsize`, `aria-rowindex`, `aria-colindex` on cards
- `aria-live="polite"` region for screen reader announcements
- `aria-roledescription="gradient grid"` for context

### Screen Reader Announcements

- Initial grid entry with instructions
- Navigation announcements (row/column position)
- Button focus announcements
- Escape announcements

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Spectrum Web Components V2 requires ES modules support
- Graceful degradation for older browsers (filters fallback to native selects)

## Performance Considerations

- Incremental DOM updates (no `innerHTML = ''`)
- Debounced resize handler (150ms)
- Lazy loading of Spectrum components
- Efficient keyboard navigation (Set-based key lookups)

## Known Limitations

1. **Hardcoded Data**: Gradients are currently hardcoded (temporary)
2. **Spectrum CSS**: Requires manual CSS import resolution (future: use bundled CSS)
3. **No Search**: Search component exists but not integrated yet
4. **Modal**: Modal opens but content is placeholder

## Maintenance

### Adding New Variants

1. Create renderer in `renderers/create[Variant]Renderer.js`
2. Register in `factory/createColorRenderer.js`
3. Add variant class handling in `color-explorer.js`

### Modifying Gradients Renderer

Key functions in `createGradientsRenderer.js`:
- `render()`: Main rendering function
- `updateCards()`: Updates displayed cards
- `handleArrowNavigation()`: Keyboard navigation logic
- `updateCardTabIndexes()`: Focus management
- `createLoadMoreButton()`: Load More button creation

## Related Documentation

- `STRUCTURE.md`: File structure and import chains
- `IMPLEMENTATION-PLANS.md`: Implementation approach decisions
- `GRADIENTS-POC-SUMMARY.md`: POC summary and testing instructions
