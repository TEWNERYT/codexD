# Sapphire

**Vendor:** Boris FX
**Official URL:** <https://borisfx.com/documentation/sapphire/ae/intro/>
**Primary purpose:** Professional VFX suite with 250+ image-processing, synthesis, transitions, Builder tools, lens flares, glows, stylize, distort, lighting, and preset browser workflows.


## Source policy
This page is a concise, original summary. It intentionally links to official or license-compatible sources and avoids redistributing installers, binaries, paid assets, templates, or long copyrighted text. If an official parameter/API detail is not public, this page says so instead of guessing.


## Installation
Install only from the vendor's official installer, Creative Cloud/aescripts manager, or official GitHub release when applicable. Do not commit installers, `.aex` files, binaries, license files, paid presets, or copied project templates to this repository. Verify host compatibility with After Effects 2026 on the vendor page before production use.

## Workflow
1. Prototype with built-in AE layers/effects first so the comp remains understandable.
2. Add Sapphire only where it gives a clear quality or speed advantage.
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
After Effects scripts can generally add effects by match name and set exposed properties when the effect is installed and script-accessible. Public official scripting support for Sapphire may be limited; verify by inspecting installed effect match names/property groups in AE and checking vendor docs. Never hard-code undocumented parameter assumptions in reusable scripts.

## Limitations
Official docs state the AE docs correspond to Sapphire 2026.5 dated 2026-05-19. Offline renders require the plugin to be installed and licensed on render machines. If a collaborator does not own the plugin, provide a prerender or built-in-effect fallback.


## Official documentation details
Official Boris FX documentation describes Sapphire for AE as an image-processing and synthesis package with 250+ plug-ins and many animatable options. The public product page also describes 270+ effects/transitions and 3,000+ presets.

## Publicly documented parameter/effect concepts
Useful families: Glow/UltraGlow, LensFlare, FilmEffect/FilmBurn looks, Stylize, Distort, Lighting, Transitions, Builder, PixelChooser, and Mocha-assisted masking depending on host/version.

## Real production example
For glow/anime edits start with luma-driven glows, mask or PixelChooser the source, stack a small core glow with a broad low-intensity bloom, and avoid clipping in social encodes.

## ExtendScript limitation checklist
- Confirm the effect is installed before calling `addProperty()`.
- Discover the effect match name and property match names locally; do not rely on display names in localized AE installations.
- Avoid setting proprietary preset blobs or UI-only controls unless the vendor officially documents them.
- If the plugin provides no official scripting API, automate native AE layers/controls around the plugin and leave exact plugin tuning to a human or inspected property map.

## Built-in fallback recipe
Create a fallback precomp using native AE tools: Glow, Fractal Noise, Turbulent Displace, Displacement Map, CC Particle World/Systems II, shape layers, Trim Paths, Echo, Fast Box Blur/Gaussian Blur, track mattes, blending modes, cameras, lights, and render queue templates. Label the fallback `FALLBACK_Sapphire` and document visual differences.

## QA checklist
- Test preview at quarter/half resolution and final at project bit depth.
- Toggle plugin layer off to verify fallback/readability.
- Check render-machine plugin availability and license status.
- Render a short handle around the heaviest frame before committing a long queue.
