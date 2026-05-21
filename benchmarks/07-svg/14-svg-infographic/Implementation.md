# Benchmark #14 — Interactive SVG Infographic Dashboard

## Category: SVG
## Difficulty: Hard
## No API Required
## MANDATORY: Pure SVG + Vanilla JS — NO D3 or chart libraries

## Description
Data dashboard drawn entirely with SVG, with interaction and animation.

## Requirements

### Donut Chart
- Budget distribution across 5 categories
- Built with `<circle>` and `stroke-dasharray`
- Correct mathematical calculation of segments

### Bar Chart
- Monthly comparison data using `<rect>` elements
- Animate on scroll (bars grow upward)
- Labels on each bar

### Line Chart
- Growth trend using `<path>` SVG
- Gradient fill under the line
- Data points with hover tooltips

### World Map
- SVG world map (simplified, 5+ countries)
- Countries colored by value (choropleth)
- Tooltip on hover showing country name + value

### Tooltips
- Animated tooltip appears on hover for ALL chart elements
- Tooltip stays within viewport (edge detection)

### Interactive Legend
- Click legend item → hide/show corresponding data
- Visual toggle state (strikethrough or dimmed)

## Technical Stack
- Pure SVG + Vanilla JS (NO D3, NO Chart.js, NO libraries)
- `<animate>` or CSS animation for entry effects
- Accessible: `<title>` and `<desc>` inside each chart element
- Responsive: `viewBox` without fixed `width`/`height`

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 35% | All 4 chart types render, interactive legend works |
| SVG Math | 25% | stroke-dasharray calculated correctly for donut |
| Responsiveness | 15% | SVG scales without distortion |
| Tooltips | 15% | Edge detection works, tooltips don't overflow |
| Accessibility | 10% | title/desc present, keyboard navigable |

## Key Differentiators
- Does the model calculate `stroke-dasharray` correctly for the Donut?
- Does SVG scale without distortion on different screen sizes?
- Do tooltips handle edge cases (near viewport edges)?
