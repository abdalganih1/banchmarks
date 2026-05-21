# Benchmark #8 — Real-time Markdown Editor

## Category: Pure Frontend (HTML/CSS/JS)
## Difficulty: Easy
## No API Required

## Description
Split-view Markdown editor: left panel for writing, right panel for live preview.

## Requirements

### Markdown Conversion
- Convert Markdown to HTML using `marked.js` with GFM option
- Syntax highlighting for code blocks with `highlight.js`

### Toolbar
- Buttons: Bold, Italic, Link, Image, Code Block, Table
- Each button inserts correct Markdown syntax at cursor position
- Must work with text selection (wrap selected text)

### Synchronized Scrolling
- Scrolling left panel → right panel follows proportionally
- No jitter (use debounce/throttle)

### Auto-Save
- Save to localStorage every 30 seconds
- Visual indicator: "Saved" checkmark
- Restore content on page reload

### Export
- **PDF:** Using `window.print()` with print stylesheet (toolbar hidden)
- **HTML:** Download rendered HTML as `.html` file

### Themes
- Light / Dark / Sepia
- Theme preference saved in localStorage

### Responsive
- Desktop: side-by-side split view
- Mobile: tabs (Write | Preview)

## Technical Stack
- HTML / CSS / JS only
- `marked.js` and `highlight.js` from CDN
- No backend required

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | Markdown renders, toolbar inserts at cursor, export works |
| Code Quality | 20% | Clean event handling, no memory leaks |
| UI/Design | 15% | Themes look good, responsive works |
| Scroll Sync | 15% | Smooth without jitter |
| Completeness | 10% | All toolbar buttons, all themes, auto-save |

## Key Differentiators
- Does scroll sync work without jitter (debounced)?
- Does PDF export hide the toolbar in print?
- Does toolbar insert text at the correct cursor position?
