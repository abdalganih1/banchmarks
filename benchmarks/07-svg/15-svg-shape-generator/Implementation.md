# Benchmark #15 — SVG Shape Generator

## Category: SVG
## Difficulty: Medium
## No API Required

## Description
Interactive tool for generating and exporting complex SVG shapes.

## Requirements

### Shape Selection
- Choose shape: Triangle, Polygon, Star, Wave, Blob
- Each shape renders in real-time preview

### Control Sliders
- Size (width/height)
- Number of sides (for polygon/star)
- Rotation angle
- Color picker
- Opacity slider

### Real-time Preview
- SVG updates instantly as sliders change
- Smooth, no flickering

### Fill Styles (4 types)
- Solid color
- Linear/Radial Gradient
- Pattern fill
- Outline only (stroke, no fill)

### Export
- **"Export SVG"** button downloads `.svg` file
- **"Copy Code"** button copies SVG markup to clipboard
- Both produce clean, valid SVG with correct `viewBox`

## Technical Stack
- Vanilla JS + HTML/CSS
- SVG built programmatically with `document.createElementNS`
- Blob URL for file download
- No libraries

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | All shapes render, sliders work, export works |
| Math Accuracy | 20% | Polygon/star calculated with correct trigonometry |
| Export Quality | 15% | SVG file valid, viewBox correct, clean markup |
| UI/UX | 15% | Controls intuitive, preview responsive |
| Completeness | 10% | All fill styles, all shapes, copy + download |

## Key Differentiators
- Is the polygon calculated with correct trigonometry?
- Does Export produce clean SVG with correct `viewBox`?
- Are the UI controls logical and easy to use?
