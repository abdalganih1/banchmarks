# Benchmark #17 — 3D Geometry Museum

## Category: Three.js (3D)
## Difficulty: Hard
## No API Required

## Description
Interactive 3D scene showcasing geometric shapes with full controls and post-processing.

## Requirements

### 8 Geometric Shapes
- Box, Sphere, Torus, Cylinder, Cone, Icosahedron, TorusKnot, Tetrahedron
- Distributed in 3D space (not stacked)
- Each with different color MeshStandardMaterial

### Material Controls
- metalness and roughness sliders per shape
- Wireframe toggle per shape

### Lighting
- DirectionalLight + AmbientLight + HemisphereLight
- Proper shadows

### Click Interaction
- Click a shape → camera animates to focus on it (GSAP tween)
- Side panel opens with shape information
- OrbitControls resume after animation

### Info Panel
- Shape name, face count
- Color picker to change shape color
- Size slider
- Wireframe toggle

### Post-processing
- Bloom effect (UnrealBloomPass) on selected shape only
- Uses EffectComposer pipeline

### Screenshot
- Button exports canvas as PNG file
- Captures actual Three.js render (not DOM screenshot)

## Technical Stack
- Three.js from CDN
- GSAP for camera transitions
- EffectComposer + UnrealBloomPass for post-processing
- Pointer events for 3D object click detection

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 35% | Click → focus works, panel controls work, screenshot works |
| 3D Quality | 25% | Shapes look good, lighting correct, bloom visible |
| GSAP Integration | 15% | Camera animation smooth, OrbitControls resume after |
| Post-processing | 15% | Bloom on selected shape ONLY, not entire scene |
| Completeness | 10% | All 8 shapes, panel controls, screenshot export |

## Key Differentiators
- Is GSAP camera animation smooth? Do OrbitControls resume after?
- Does Bloom Effect apply to selected shape ONLY?
- Does Screenshot capture the actual Three.js canvas?
