# TREFOIL

A real-time 3D trefoil knot sculpted from 5,320 ASCII glyphs.

**Live:** https://de-maspadio.github.io/ascii-trefoil/

![preview](preview.png)

## Controls

- **Move** — orbit the camera
- **Click / hold** — pulse the light
- **C** — cycle Ember / Ice / Ion palettes
- **H** — hide the interface
- **Space** — freeze time
- **F** — fullscreen

## How it works

- The knot is a `(2,3)` torus knot, sampled into a tube and reparameterized by arc length.
- Each surface point is an instanced glyph billboard, lit per-vertex and mapped to a character ramp by luminance.
- A 1,300-point starfield, an additive glow pass, and a vignette complete the scene.
- WebGL2, no dependencies, one self-contained `index.html`.
