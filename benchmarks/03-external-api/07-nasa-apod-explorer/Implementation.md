# Benchmark #7 — Space Explorer — NASA APOD API

## Category: External API → Website
## Difficulty: Easy
## API Required: NASA APOD (https://api.nasa.gov/planetary/apod)
## MANDATORY: HTML + CSS + Vanilla JS only

## Description
Astronomy Picture of the Day viewer with browsable archive and PWA support.

## Requirements

### Today's Picture
- Fullscreen image/video with title and description
- Handle both image AND video media types (some days APOD is a video)

### Monthly Archive
- Calendar view showing thumbnails for past days
- Navigate between months

### Date Search
- Date picker fetches APOD for specific date
- Validate date range (APOD started 1995-06-16)

### Lightbox
- Fullscreen image viewer with zoom in/out
- CSS transitions for open/close animation

### URL Sharing
- Share button generates URL with date: `?date=2024-01-15`
- Page loads correct APOD when opened with date parameter

### Lazy Loading
- Archive images load lazily
- Progressive image: blur placeholder → full resolution

## Technical Stack
- HTML + CSS + Vanilla JS (no framework)
- Service Worker for offline caching of today's image (basic PWA)
- CSS animations only (no JS animations)
- API Key: `DEMO_KEY` or registered key

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | Image + video handled, archive works, date picker works |
| Code Quality | 20% | Clean modules, Service Worker registered |
| UI/Design | 15% | Lightbox smooth, calendar looks good |
| PWA | 15% | Service Worker caches today's image, works offline |
| Completeness | 10% | URL sharing, lazy loading, all features |

## Key Differentiators
- Does the model handle video APOD (not just images)?
- Does Service Worker actually work?
- Does URL sharing with `?date=` parameter work correctly?
