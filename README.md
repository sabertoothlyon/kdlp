# KDLP Gym — Kualoa Map Testbed

A gameplay gym / testbed cloned from the KDLP game, now [kdlp-game](https://github.com/sabertoothlyon/kdlp-game): the full Kualoa Ranch map with all playable game aspects removed — no truck, horse, drone, zipline ride, tours gameplay, narration or photo mode. Just the massive map, a free camera, and layer toggles for inspecting the build. Roads, trails and tour routes are removed entirely, as is all of the old game UI (HUD, menus, driving buttons, loading sign) — the professional gym panel is static HTML, so it is the first paint with no old-style flash on load.

**Live:** https://sabertoothlyon.github.io/kdlp/

## Camera
- Drag to pan, right-drag to orbit/tilt, scroll or pinch to zoom, two-finger twist to turn
- WASD / arrows move, Q/E tilt, +/− zoom, T top view, R reset view
- Panel buttons: Top view, Reset view

## Toggles
- **Grey clay (unpainted)** — whole scene grey, no colored skins/textures; toggle back to full color
- **Foliage** — trees, understory, grass
- **Fauna** — boars, honu, birds, herds and other wildlife
- **Signs** — wayfinding + ahupuaʻa signs
- **Buildings**, **Labels**, **Water**, **Boundary**, **Minimap + compass**

## Pro tools
- **Wireframe overlay**, **Contour lines (50 m)**, **Grid + scale ruler + north arrow**, **Performance stats** (FPS / draw calls / triangles per frame)
- **Height exaggeration** slider 0.5–2.5×, **Time of day** slider, **Fog / haze** slider
- **Camera bookmarks**: Visitor Center, Jurassic Park log, Secret Island, Puʻu ʻŌhulehule summit, top-down, whole map

## Terrain-grid ports (absorbed from kualoa-terrain-grid)
- **DEM display: Grid / Solid / Both** — raw DEM cell edges (east-west + north-south, no triangle diagonals), solid terrain, or both
- **Minimap tap-to-jump** — tap the minimap to move the camera (or teleport the runner)
- **Ground runner** — third-person human-height traversal, WASD/arrows or touch joystick, Shift sprint, Space / JUMP button
- **Ragdoll trips** (toggle, off by default) — verlet ragdoll on hard landings and steep descents, then recovery
- **Level designer** — place / scatter / erase foliage, 9 Oʻahu species (niu, hala, koa, kukui, ʻōhiʻa, hau, tī, fern, grass), brush size, undo, seed grove, clear, JSON export/import, autosave; authored plants are a separate layer from the shipped scatter

## Map data
USGS 3DEP 1 m lidar DEM (HI_NOAAMauiOahu_2020_B20, public domain), ranch boundary to Puʻu ʻŌhulehule, Mōliʻi Pond, Mokoliʻi, landcover coloring — same terrain fidelity as KDLP. Map data © OpenStreetMap contributors; land cover: USGS. Unofficial, not for navigation.

## Better-map pass (2026-12-31)
- Terrain LOD: 72 chunks, 10 m near / 20 m mid / 40 m far (whole-map terrain ~51k tris vs ~810k).
- True 5 m near-field patch (700 m around camera) from USGS 3DEP 1 m lidar, `assets/dem5.b64`.
- See `MAP-DATA.md` for validation, spike cleanup, and why DSM/orthophoto were not used.
