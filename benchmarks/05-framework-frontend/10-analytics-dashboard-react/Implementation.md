# Benchmark #10 — Analytics Dashboard — React + Recharts

## Category: Frontend with Framework
## Difficulty: Hard
## No API Required (mock data)

## Description
Professional analytics dashboard with interactive charts and data tables.

## Requirements

### KPI Cards
- Total Sales, Orders, New Users, Conversion Rate
- Each card with icon, value, and percentage change indicator

### Charts (all using Recharts)
- **Line Chart:** Daily sales for last 30 days
- **Bar Chart:** Monthly sales compared to previous year
- **Pie Chart:** Sales distribution by category

### Data Table
- Sortable columns (click header to sort)
- Sort works for both numeric and text columns
- Search filter across all columns
- Pagination (10 rows per page)

### Date Range Picker
- Select date range
- ALL charts and KPIs update based on selection
- No unnecessary re-renders (use React.memo or useMemo)

### Sidebar
- Collapsible navigation sidebar with icons
- Mobile: transforms to bottom navigation bar

## Technical Stack
- React + Vite + TypeScript (mandatory)
- Recharts for all charts
- Tailwind CSS
- Mock data from local JSON file
- Responsive design

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | Charts render, table sorts, date filter updates all |
| Code Quality | 20% | TypeScript types clean, memoization used |
| UI/Design | 15% | Consistent color theme across charts, responsive |
| Performance | 15% | No unnecessary re-renders on date change |
| Completeness | 10% | All chart types, table features, sidebar |

## Key Differentiators
- Do all charts use the same color theme?
- Does table sort work correctly for numeric AND text data?
- Does Date Range update ALL charts without unnecessary re-render?
