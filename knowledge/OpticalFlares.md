# OpticalFlares

**Vendor:** Video Copilot
**Official URL:** <https://www.videocopilot.net/products/opticalflares/>
**Primary purpose:** 3D lens flare creation studio for custom flare elements, light-linked flares, sci-fi streaks, and cinematic highlights.


## Source policy
This page is a concise, original summary. It intentionally links to official or license-compatible sources and avoids redistributing installers, binaries, paid assets, templates, or long copyrighted text. If an official parameter/API detail is not public, this page says so instead of guessing.


## Installation
Install only from the vendor's official installer, Creative Cloud/aescripts manager, or official GitHub release when applicable. Do not commit installers, `.aex` files, binaries, license files, paid presets, or copied project templates to this repository. Verify host compatibility with After Effects 2026 on the vendor page before production use.

## Workflow
1. Prototype with built-in AE layers/effects first so the comp remains understandable.
2. Add OpticalFlares only where it gives a clear quality or speed advantage.
3. Keep plugin-heavy shots precomposed, named, color-labeled, and documented with a marker listing important controls.
4. Render tests at half/quarter resolution before committing to high sample counts, high particle counts, or motion blur.

## Typical use cases
- Anime-style edits: stylized highlights, impacts, speed lines, glows, camera accents, and transition energy.
- TikTok edits: fast hooks, beat-synced flashes, text entrances, punch-in transitions, and loopable effects.
- Professional motion graphics: brand-safe reusable systems, procedural controllers, renderable precomps, and editable templates.

## Effect descriptions and common settings
Use the official documentation for exact parameter names and ranges. This repository does not invent unpublished parameters. Common production controls to document per shot include intensity/opacity, color, blend mode, source layer, timing, quality/sample settings, motion blur, and precomp resolution.

## Recommended values
Start conservative: 8-bit previews only for timing, 16/32-bpc for final glow/compositing tests, lower preview quality while animating, and final-quality settings only on approved shots. For social edits, check legibility on a phone-sized preview and avoid overexposed highlights that destroy compression.

## Optimization and performance
- Isolate heavy effects in precomps and cache approved passes.
- Disable expensive preview options until timing is approved.
- Use proxies/prerenders for repeated background effects.
- Keep expression controls on a single controller null and label plugin layers clearly.

## Common mistakes
- Treating plugin presets as final art instead of starting points.
- Leaving undocumented third-party dependencies in a template.
- Using very high particle/glow/sample counts before layout approval.
- Assuming plugin parameters are scriptable without checking match names and official docs.

## Best practices
Pair plugin looks with built-in AE alternatives: Glow, CC Particle World, shape layers, Trim Paths, Fractal Noise, Displacement Map, Turbulent Displace, Camera Lens Blur, blending modes, track mattes, and expressions. Keep a dependency manifest for every deliverable.

## ExtendScript / scripting support
After Effects scripts can generally add effects by match name and set exposed properties when the effect is installed and script-accessible. Public official scripting support for OpticalFlares may be limited; verify by inspecting installed effect match names/property groups in AE and checking vendor docs. Never hard-code undocumented parameter assumptions in reusable scripts.

## Limitations
Video Copilot support pages provide installation and compatibility notes; full parameter docs are limited publicly. Offline renders require the plugin to be installed and licensed on render machines. If a collaborator does not own the plugin, provide a prerender or built-in-effect fallback.


## Official documentation details
Official Video Copilot product page describes Optical Flares as an AE plug-in for designing/animating realistic lens flares with AE lights, live visual preset library, real textures, dynamic triggering, chromatic aberration, and up to 32-bpc support.

## Publicly documented parameter/effect concepts
Publicly documented concepts: custom flare editor, preset library, 3D lens flares linked to AE lights, texture-based elements, triggering animations, and color-depth support.

## Real production example
For cinematic edits, link flare position to practical lights/nulls, mask against foreground elements, animate brightness on cuts, and keep intensity below compression-destroying white.

## ExtendScript limitation checklist
- Confirm the effect is installed before calling `addProperty()`.
- Discover the effect match name and property match names locally; do not rely on display names in localized AE installations.
- Avoid setting proprietary preset blobs or UI-only controls unless the vendor officially documents them.
- If the plugin provides no official scripting API, automate native AE layers/controls around the plugin and leave exact plugin tuning to a human or inspected property map.

## Built-in fallback recipe
Create a fallback precomp using native AE tools: Glow, Fractal Noise, Turbulent Displace, Displacement Map, CC Particle World/Systems II, shape layers, Trim Paths, Echo, Fast Box Blur/Gaussian Blur, track mattes, blending modes, cameras, lights, and render queue templates. Label the fallback `FALLBACK_OpticalFlares` and document visual differences.

## QA checklist
- Test preview at quarter/half resolution and final at project bit depth.
- Toggle plugin layer off to verify fallback/readability.
- Check render-machine plugin availability and license status.
- Render a short handle around the heaviest frame before committing a long queue.
