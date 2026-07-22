# Particular Official Documentation Notes

See [knowledge/Particular.md](../../../knowledge/Particular.md) for the production summary.

Official source: <https://www.maxon.net/en/product-detail/red-giant/particles-and-3d/particular>

Do not vendor installers, binaries, paid presets, or copied manuals here.

## What to read in the official documentation
- Installation and host compatibility for the exact After Effects version in use.
- Effect/module list and official parameter descriptions when the vendor publishes them.
- Release notes/changelog for Multi-Frame Rendering, GPU, Apple Silicon, Windows/macOS, and licensing changes.
- Tutorials that demonstrate source layers, masks, cameras, lights, render settings, and preset workflows.

## Local verification before scripting
1. Apply Particular manually to a disposable layer.
2. Run the effect-property discovery snippet from `docs/Adobe/ScriptingObjectMap.md`.
3. Save discovered match names in project-specific notes, not as invented global documentation.
4. Build a native AE fallback or prerender if the plugin is unavailable.

## Production notes
See `knowledge/Particular.md` for purpose, workflow, use cases, common settings, optimization, mistakes, best practices, scripting limitations, and fallback guidance.
