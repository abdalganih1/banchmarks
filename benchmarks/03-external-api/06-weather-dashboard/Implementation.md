# Benchmark #6 — Global Weather Dashboard — OpenWeatherMap API

## Category: External API → Website
## Difficulty: Easy
## API Required: OpenWeatherMap (https://api.openweathermap.org/data/2.5)
## MANDATORY: Vanilla JavaScript only — NO frameworks

## Description
Interactive weather dashboard with live data, charts, and geolocation.

## Requirements

### City Search
- Search by city name
- Geolocation fallback (request GPS permission)
- Fallback message if user denies location permission

### Current Weather
- Temperature, humidity, wind speed, description
- Weather icon from API
- Background gradient changes based on weather condition (sunny/rainy/foggy)

### 5-Day Forecast
- Separate cards for each day
- Weather icons per day
- High/low temperature

### 24-Hour Chart
- Line chart with Chart.js showing temperature over 24 hours
- Proper axis labels and tooltips

### Temperature Toggle
- Switch between Celsius and Fahrenheit instantly
- NO re-fetching from API — calculate locally
- Chart updates correctly with the toggle

### Recent Cities
- Store last 5 searched cities in localStorage
- Quick-select buttons to reload weather

## Technical Stack
- **Vanilla JavaScript ONLY** — this is mandatory
- Modular ES6 files: `api.js`, `ui.js`, `storage.js`, `charts.js`
- Chart.js from CDN
- NO bundler — native ES6 modules with `<script type="module">`

## Error Handling (specific messages required)
- Quota exceeded (429) → "API limit reached, try again later"
- City not found (404) → "City not found, check spelling"
- Network error → "No internet connection"

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | Search, forecast, chart, toggle all work |
| Code Quality | 20% | ES6 modules clean, no global pollution |
| UI/Design | 15% | Background changes, cards look good |
| API Handling | 15% | Three different error messages, no re-fetch on toggle |
| Completeness | 10% | Geolocation, recent cities, all features |

## Key Differentiators
- Does the model understand ES6 modules without a bundler?
- Does C/F toggle work with correct math AND update the Chart?
- Does Geolocation have a proper fallback message?
