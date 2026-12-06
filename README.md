# ASCII FIELDS — TREFOIL / SWARM / AURORA

Three real-time ASCII fields in one self-contained page: a 3D trefoil knot, a
morphing particle swarm, and a flowing aurora curtain.

**Live:** https://de-maspadio.github.io/ascii-trefoil/

![preview](preview.png)

## Scenes

- **Trefoil** — a `(2,3)` torus knot built from 5,320 instanced glyphs.
- **Swarm** — 8,000 particles morphing between four forms: sphere, knot, helix,
  galaxy. Picks a new shape automatically, or click a form.
- **Aurora** — a 6,144-glyph curtain flowing through a wave field.

## Controls

- **1 / 2 / 3** or the top tabs — switch scene
- **Drag** — orbit the camera a full 360°, top to bottom
- **Click / hold** — pulse the light
- **C** — palettes: Ember / Ion / Tide / RGB / B&W
- **Swarm forms** — Sphere / Knot / Helix / Galaxy
- **R** — reset the view
- **Space** — freeze time
- **H** — hide the interface
- **F** — fullscreen

## How it works

- Instanced glyph billboards, lit per-vertex and mapped to a 13-character
  luminance ramp.
- A custom arc-length tube for the knot, parametric morph targets for the
  swarm, and a GPU wave field for the aurora.
- A 1,300-glyph starfield, palette-aware glow passes, and additive halos.
- WebGL2, no dependencies, one self-contained `index.html`.
