# Benchmark #16 — 3D Earth Globe

## Category: Three.js (3D)
## Difficulty: Hard
## No API Required

## Description
Interactive 3D Earth globe with geographic markers and atmospheric effects.

## Requirements

### Globe
- Spherical Earth with drag rotation (OrbitControls)
- Earth texture from `threejs.org/examples/textures/` or explicit CDN URL
- Slow auto-rotation that stops on hover/drag

### City Markers
- 5 glowing markers on known cities (lat/lng → 3D position)
- Label appears on hover (Raycaster detection)
- Cities: New York, London, Tokyo, Dubai, Sydney

### Atmosphere
- Transparent blue glow around the globe
- Built with ShaderMaterial (not just a larger sphere)
- Realistic Fresnel-like effect

### Star Background
- Random star points as background
- Built with `BufferGeometry` + `Points`
- No image skybox

### Day/Night Toggle
- Button switches between day and night Earth textures
- Smooth transition (fade or crossfade)

### Mobile Support
- Touch events for rotation
- Responsive canvas sizing

## Technical Stack
- Three.js r165+ from CDN
- OrbitControls from `three/addons/`
- Raycaster for hover detection on markers
- Clear comments for texture URL replacement

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 35% | Globe rotates, markers show labels, toggle works |
| 3D Quality | 25% | Atmosphere shader realistic, stars look good |
| Raycaster | 15% | Hover detection accurate on spinning globe |
| Mobile | 15% | Touch events work, canvas responsive |
| Completeness | 10% | All 5 cities, day/night toggle, auto-rotation |

## Key Differentiators
- Does the Atmosphere shader look realistic?
- Does Raycaster work accurately on the rotating globe?
- Does the app work on mobile (touch events)?
