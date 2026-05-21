# Agent.md — Benchmark Runner Instructions

## Purpose
This project benchmarks AI coding models by giving each model the **same prompt** for each of the 17 projects, then evaluating the output on functionality, code quality, design, and API handling.

## Models Under Evaluation

| Model | Provider | OpenRouter ID | Tier |
|-------|----------|---------------|------|
| MiMo-V2-Pro | Xiaomi | `xiaomi/mimo-v2-pro` | B |
| DeepSeek V4 Pro | DeepSeek | `deepseek/deepseek-v4-pro` | A |
| Kimi K2.6 | Moonshot | `moonshotai/kimi-k2.6` | A |
| GLM-5.1 | Zhipu AI | `zhipu/glm-5.1` | A |
| Qwen 3.6 Coder | Alibaba | `qwen/qwen3.6-coder` | B+ |
| GPT-5.5 | OpenAI | `openai/gpt-5.5` | S |
| Gemini 3 Pro | Google | `google/gemini-3-pro` | S |
| Grok 4.3 | xAI | `x-ai/grok-4.3` | A |
| Devstral Small 2 | Mistral | `mistral/devstral-small-2` | B+ |
| Claude Opus 4 | Anthropic | `anthropic/claude-opus-4` | S |
| Claude Sonnet 4 | Anthropic | `anthropic/claude-sonnet-4` | A |

## Workflow

### 1. Run a Benchmark
```
For each model M:
  For each benchmark B (1-17):
    1. Read benchmarks/<category>/<B>/Implementation.md
    2. Send the full prompt to model M via OpenRouter API
    3. Save the raw output to models/<M>/<B>/output/
    4. Manually test the output
    5. Score using the criteria in Implementation.md
    6. Write scores to results.json
```

### 2. Scoring Scale (per criterion)
| Score | Meaning |
|-------|---------|
| 0 | Not attempted or completely broken |
| 1 | Attempted but major issues |
| 2 | Partially works with notable bugs |
| 3 | Works with minor issues |
| 4 | Works well, minor polish needed |
| 5 | Excellent — production quality |

### 3. Evaluation Categories
Each benchmark is scored on these dimensions:
- **Functionality** (40%) — Does it actually work?
- **Code Quality** (20%) — Clean, modular, well-named?
- **UI/Design** (15%) — Modern, responsive, polished?
- **API Handling** (10%) — Error handling, caching, rate limits?
- **Completeness** (15%) — Did it implement ALL requirements?

### 4. Recording Results
Open `index.html` in a browser to input scores interactively.
Scores are saved to `results.json` and can be exported.

## Rules
1. **Same prompt** for every model — no hints or follow-ups
2. **Document any questions** the model asks before starting
3. **Record time** each model takes to generate output
4. **Test with real API keys** where applicable (TMDb, OpenWeather, NASA)
5. **Test on both desktop (1280px) and mobile (375px)**

## Directory Structure
```
banchmarks/
├── Agent.md              ← You are here
├── UserReport.md         ← APIs and tools you need
├── index.html            ← Interactive results viewer
├── results.json          ← All scores data
├── benchmarks/           ← 17 project specifications
│   ├── 01-laravel-blade/
│   ├── 02-laravel-api-frontend/
│   ├── 03-external-api/
│   ├── 04-pure-frontend/
│   ├── 05-framework-frontend/
│   ├── 06-design/
│   ├── 07-svg/
│   └── 08-threejs/
└── models/               ← One folder per model
    ├── mimo/
    ├── deepseek-v4-pro/
    ├── kimi-k2.6/
    └── ... (11 models total)
```
