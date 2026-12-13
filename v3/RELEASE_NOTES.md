# AETHER FRONTIER — HELIOS 03

**Release:** 3.0.0  
**Entry point:** `/v3/`  
**Previous releases:** Version 1 remains at the repository root; HELIOS 02 remains at `/v2/`. Neither release is modified by this release.

## Visual changes

- Rebuilt the planetary material shader with multi-scale procedural terrain, ocean shelves, polar frost, moving cloud structures, ocean specular highlights, atmospheric edge light, and subtle night-side surface illumination.
- Rebuilt the full-screen nebula shader with domain-warped fractal gas, filaments, dark dust lanes, and several scales and colors of stars.
- Increased geometry tessellation for planets, small bodies, and orbital rings.
- Increased star density and asteroid population.
- Added a carrier-scale command bridge, armor spine, segmented radiator/solar wings, deck structure, and glowing multi-engine array.
- Added a gold-toned segmented orbital observatory ring as a visual landmark.
- Refined the glass instrument HUD, metallic/gold accents, contrast, and optical vignette.

## Technical notes

This is a self-contained procedural WebGL2 release using the existing controls and simulation. Its art direction is inspired by high-end space-science visualization and precision observatory hardware; it is not a reproduction of NASA Roman Space Telescope imagery and is not affiliated with NASA. The game remains interactive and local to the browser. The increased scene density may affect frame rate on older phones.

## Immutable release policy

Every published build is stored under a new versioned path. This release is `v3/index.html`; it does not replace Version 1 or HELIOS 02. Future edits must create a new numbered release path rather than update an existing release.
