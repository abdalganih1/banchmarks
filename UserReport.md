# UserReport.md — APIs & Tools Required

## API Keys Needed

### 1. TMDb (The Movie Database)
- **Used in:** Benchmark #5 — Movie Explorer
- **URL:** https://www.themoviedb.org/settings/api
- **Cost:** Free (requires account)
- **Rate Limit:** 40 requests/10 seconds
- **Key format:** `api_key=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`
- **Status:** [ ] Not obtained yet

### 2. OpenWeatherMap
- **Used in:** Benchmark #6 — Weather Dashboard
- **URL:** https://home.openweathermap.org/api_keys
- **Cost:** Free tier (60 calls/min, 1M calls/month)
- **Key format:** `appid=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`
- **Status:** [ ] Not obtained yet

### 3. NASA APOD
- **Used in:** Benchmark #7 — NASA Explorer
- **URL:** https://api.nasa.gov/
- **Cost:** Free (DEMO_KEY available, 30 req/hour)
- **Recommended:** Register for higher limits (1000 req/hour)
- **Key format:** `api_key=DEMO_KEY` or custom key
- **Status:** [x] DEMO_KEY works out of the box

### 4. OpenRouter API
- **Used in:** Running all model evaluations
- **URL:** https://openrouter.ai/keys
- **Cost:** Pay-per-token (varies by model)
- **Key format:** `Authorization: Bearer sk-or-XXXX`
- **Status:** [ ] Not obtained yet

---

## Tools & Software Required

### Development Environment
| Tool | Purpose | Required For |
|------|---------|-------------|
| PHP 8.2+ | Laravel runtime | Benchmarks 1-4 |
| Composer | PHP dependencies | Benchmarks 1-4 |
| Laravel 11+ | Framework | Benchmarks 1-4 |
| Node.js 20+ | JS runtime | Benchmarks 3, 5, 10, 11 |
| npm / bun | Package manager | Benchmarks 3, 5, 10, 11 |
| Python 3.11+ | Scripting / automation | Automation scripts |
| Git | Version control | All |

### Testing Tools
| Tool | Purpose |
|------|---------|
| Browser (Chrome) | Manual UI testing |
| DevTools | Console errors, network, responsive |
| Lighthouse | Performance audit |
| MailHog | Fake SMTP for Benchmark #2 |

### Benchmarks That Need NO API / Setup
These benchmarks are self-contained (HTML/CSS/JS only):
- #8 — Markdown Editor
- #9 — Quiz Game
- #12 — Cloud Landing Page
- #13 — Developer Portfolio
- #14 — SVG Infographic
- #15 — SVG Shape Generator
- #16 — 3D Earth Globe (Three.js CDN)
- #17 — 3D Geometry Museum (Three.js CDN)

---

## Estimated API Usage Per Full Run

| API | Calls per model | Total (11 models) |
|-----|----------------|-------------------|
| TMDb | ~50 test calls | ~550 |
| OpenWeather | ~30 test calls | ~330 |
| NASA APOD | ~20 test calls | ~220 |
| OpenRouter | 17 prompts | 187 prompts |

---

## Action Items
1. [ ] Register TMDb account and get API key
2. [ ] Register OpenWeatherMap account and get API key
3. [ ] (Optional) Register NASA API key for higher rate limits
4. [ ] Get OpenRouter API key with sufficient credits
5. [ ] Install PHP 8.2+ and Composer
6. [ ] Install Laravel globally: `composer global require laravel/installer`
7. [ ] Verify Node.js 20+ is installed
8. [ ] Install MailHog for email testing
