# {{TITLE}} // {{中文标题}}

Build a museum-grade, standalone interactive 3D {{scene type: architectural
cutaway diorama / city model / interior剖面}} (**{{scale, e.g. 1:150}}**) of
**{{subject}}** mounted on a {{plinth material, e.g. dark-walnut and
brushed-brass exhibition plinth}} (`Three.js` + `TypeScript` + `Vite` +
`vite-plugin-singlefile`, strictly offline single-file
`dist-wall/index.html` with **0 external network requests** and
**0 console errors/warnings**).

Work exclusively inside the current working directory. Initialize a clean
Vite + TypeScript + Three.js + `vite-plugin-singlefile` project
(`npm run build` and `npm run build:wall` producing `dist-wall/index.html`),
build all geometry, shaders, textures, lighting, animation, HUD, and audio
procedurally from scratch (zero external textures/models/fonts/CDNs), and
self-verify your rendered output in real headless Chrome
(`--use-gl=angle --use-angle=metal` if on macOS, else state the actual
backend used; `{{viewport, e.g. 1440×810}}`) before finishing.

---

## 1. {{N}}-Tier {{Vertical/Horizontal}} Architecture

<!-- Repeat per tier. Every landmark: name it, then decompose to prop level.
     Every hard element: pair the requirement with its anti-laziness clause. -->

### TIER {{+1}} (`{{height range}}` · {{tier name}})
- **{{Landmark A (`中文名`)}}**:
  - {{Structure/facade details, materials, weathering}}
  - {{Protruding/3D details — never flat decals}}
  - {{Signage text, exact wording: `……`}}
  - {{Anti-laziness clause: e.g. hollow tunnel punched through, zero clipping}}
- **{{Moving element B}}**:
  - {{Segments/cars, livery, lit interior details, destination display text}}
  - {{Motion: path, speed feel, articulation; clearance requirement}}

### TIER {{0}} (`{{height range}}` · {{tier name}})
- **{{Terrain / architecture}}**: {{materials, stairs/terraces, roof system
  (instanced tiles), eaves, lighting}}
- **Real 3D Recessed Interiors** (NEVER flat glowing rectangles):
  - **「{{Shop 1}}」**: {{furniture, signature props, menu/signage text,
    lighting, steam/atmosphere}}
  - **「{{Shop 2}}」**: {{…}}
- **{{Vegetation}}**: {{trunk/root sculpting}} + **{{count}}+ GPU-instanced
  alpha-cutout foliage clusters** (procedural texture + vertex sway —
  **strictly ZERO chunky low-poly spheres/icosahedrons**)
- **{{Vehicles / people / street props}}**: {{multi-section sculpted bodies,
  plates, lights, volumetric cones; articulated figures with props;
  drain grates, manholes, bollards, wires…}}
- **{{Ground shader}}**: {{bump, wetness channels, neon puddle reflections,
  ripple layers, Fresnel halos}}

### TIER {{-1}} (`{{depth}}` · {{underground / cutaway name}})
- Framed by a **crystal-clear anti-reflective Fresnel acrylic cutaway
  panel** (`transmission: 0`, `transparent: true`, `depthWrite: false`,
  thin rim sheen) on the plinth with engraved brass nameplate.
- **{{Space A}}**: {{unobstructed sightline clause — structure hugs back
  wall & ceiling only, NEVER slices across the subject; signage text;
  lighting coves calibrated, zero whiteout}}
- **{{Space B}}**: {{vault/ribs, string lights, tables + signature props,
  diners/figures, glow readable from the hero angle}}

---

## 2. Interactive Controls, {{N}} Climates & Explode CAD View
- **Top-left museum header**: `{{TITLE}} · {{scale}}` / `{{中文标题}}` +
  live tier status line ({{one status per tier}}).
- **Top-right pills**: {{N}} Climates (`Key 3` / clickable):
  1. `{{Mode 1}}` ({{description}} — default)
  2. `{{Mode 2}}` ({{sky/light description}})
  3. `{{Mode 3}}` ({{local effects on named surfaces only}}, strictly
     **ZERO bloom whiteout**!)
  Plus `[M] {{原声 label}}` WebAudio toggle.
- **Bottom control dock**:
  - `1 {{View 1 name}}` ({{framing: what must be visible, with margin}})
  - `2 {{View 2 name}}` ({{framing: signature elements in one frame}})
  - `4 {{Explode view name}}` ({{axis/guide description}} with
    **{{N}} crisp {{language}} CAD callout cards**, {{split left/right}},
    dynamic projection + collision avoidance guaranteeing **0 card
    overlaps, 0 HUD overlaps, 0 out-of-bounds**)
  - `Space {{Convergence event name}}` (synchronized peak convergence of
    {{list the moving elements that must coincide}})

---

## 3. Soundscape (`src/audio.ts`)
- Interactive WebAudio soundscape unlocked on click / `[M]`: {{ambient bed}}
  + {{melody: instrument/feel}} + {{mechanical layers}} + {{bell/chime}}
  (`RMS ~0.12–0.15`, `Peak <= 0.85`, strictly {{tone requirement}} — zero
  harsh hiss or eerie synthetic sweeps).

---

## 4. Chrome Metal Safety & Deterministic Automation Hooks (REQUIRED)
- **Chrome Metal ANGLE WebGL Safety**:
  - NEVER combine `MeshPhysicalMaterial` `transmission > 0` with MSAA
    `EffectComposer` (`HalfFloatType`) — use `transmission: 0` Fresnel
    acrylic glass.
  - Guard all GLSL `pow(max(x, 1e-5), y)` and divisions against
    `NaN`/`Inf` poisoning `UnrealBloomPass`.
  - Selective bloom threshold `>= 0.90`, emissive luminance calibrated
    across all weather modes.
  - Zero external CDN fonts/images/scripts — local system font stacks and
    Canvas2D textures only.
- **Deterministic Hooks on `window`** (automated QA & cinema capture):
  - `window.__setDioramaState(opts)`: `{ view?: '{{view ids}}',
    weather?: '{{weather ids}}', exploded?: boolean,
    convergence?: boolean, time?: number, autoOrbit?: boolean }`
  - `window.__advanceSimulation(dt)`: advances all animations
    deterministically by `dt` seconds and renders a frame.
  - `window.__setCameraPose(pos: [number, number, number],
    target: [number, number, number])`
  - `window.__getDioramaMetrics()`: returns `{ fps, triangles, drawCalls,
    weather, view, exploded, convergence, calloutCount, calloutOverlaps,
    calloutOutOfBounds }`.

Build, visually verify in headless Chrome (capture & inspect screenshots
across {{list the required shots: one per view × key weather modes +
explode}}), fix any visual/geometry/bloom/overlap imperfections you spot,
and make sure `dist-wall/index.html` is cleanly rebuilt and verified at
the end.
