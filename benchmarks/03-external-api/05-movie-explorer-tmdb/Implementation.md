# Benchmark #5 — Movie Explorer — TMDb API

## Category: External API → Website
## Difficulty: Medium
## API Required: TMDb (https://api.themoviedb.org/3)

## Description
Full movie discovery website consuming the TMDb API with professional UX.

## Requirements

### Homepage
- Trending Today carousel
- Popular Movies carousel
- Top Rated carousel
- Each carousel scrollable with arrows

### Search
- Instant search with 400ms debounce
- Autocomplete dropdown (10 results max)
- Cancel previous request with `AbortController`

### Movie Detail Page
- Poster, backdrop image, genres list
- Cast (first 8 actors with photos)
- YouTube trailer embed (from `/movie/{id}/videos`)
- Rating, release date, overview

### Actor Page
- Actor photo, biography
- Recent filmography (known_for)

### Watchlist
- localStorage-based watchlist
- Badge counter in header
- Add/remove toggle on each movie card

### Loading & Errors
- Skeleton loaders matching real data shape
- Error boundary: clear message for API failure / expired key
- Different messages for network error vs 404

## Technical Stack (choose one)
- **Option 1:** React + React Router + TanStack Query
- **Option 2:** Vue 3 + Vue Router + Pinia
- **CSS:** Tailwind CSS only (no custom CSS outside globals)
- **Images:** `image.tmdb.org/t/p/w500/`

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | Search works, pages load, watchlist persists |
| Code Quality | 20% | AbortController used, data cached |
| UI/Design | 15% | Skeletons match data, carousels smooth |
| API Handling | 15% | Error differentiation, caching, debounce |
| Completeness | 10% | All pages, watchlist, actor page |

## Key Differentiators
- Does Autocomplete cancel previous requests (AbortController)?
- Is API data cached to avoid repeated requests?
- Do Skeleton loaders match the real data shape?
