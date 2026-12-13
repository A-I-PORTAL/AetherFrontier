# AETHER FRONTIER — HELIOS 02

**Release:** 2.0.0  
**Entry point:** `/v2/`  
**Base release:** Version 1 remains preserved at the repository root.

## Visual direction

HELIOS 02 moves the scene toward a cinematic, science-instrument aesthetic: restrained metallic and warm mirror tones in the interface, deeper optical contrast, layered nebular structures, a denser multi-scale star field, higher tessellation on primary bodies, and more detailed planetary surface shading.

## In-scene additions

- Reworked the background nebula shader with layered fractal structures, dust lanes, and multiple star scales.
- Reworked planet shading with procedural continents, coast shelves, terrain variation, polar frost, cloud systems, ocean highlights, atmospheric rim light, and subtle night-side illumination.
- Increased mesh tessellation for smoother planets, small bodies, and rings.
- Increased star and asteroid field density.
- Added a more elaborate carrier silhouette with bridge, dorsal spine, segmented radiator wings, deck detail, and ion-drive illumination.
- Added a segmented gold-toned orbital observatory array as a visual landmark.

## Compatibility and performance

This remains a self-contained WebGL2/browser game with the existing flight controls and simulation. Higher scene detail may increase GPU load; mobile devices may render at lower resolution or frame rate. The scene is procedural and original; it does not use NASA imagery or imply NASA affiliation.

## Immutable release policy

This release lives at `v2/index.html`. Future changes must be published to a new versioned path (for example, `v3/index.html`), never by replacing this file or the Version 1 root entry point.
