# BeatSynchronization Workflow

## Goal
Create a repeatable beatsynchronization system for After Effects 2026 projects using built-in tools first and documented plugins only when available.

## Built-in AE approach
Use shape layers, masks, track mattes, blending modes, expressions, native effects, cameras, lights, precomps, render queue templates, and Essential Graphics controls. Keep all controls on a named controller null.

## Plugin-enhanced approach
Common professional plugins may include Sapphire, DeepGlow, Saber, Trapcode Particular/Form, Optical Flares, Element 3D, Newton, RubberHose, Overlord, and Motion. Use only official documentation and inspect installed effect properties before scripting.

## Recommended controls
Expose intensity, color, opacity, speed, frequency, seed, blur, falloff, sample/quality, start/end time, and blend mode notes where applicable.

## Scripting notes
Scripts may build layers, expressions, markers, controllers, masks, render queue entries, and add installed effects by match name. Do not assume unpublished plugin parameters.


## Real-world build pattern
1. Block timing with solids, text, masks, and markers.
2. Add controller nulls and expression controls.
3. Build a native AE fallback.
4. Add optional plugin enhancement only after the shot reads without it.
5. Precompose heavy systems and cache/prerender approved passes.
6. Document dependencies in comp markers and README notes.

## Quality checks
- Review at final aspect ratio, especially 9:16 for TikTok/Reels/Shorts.
- Toggle motion blur, depth of field, and high-quality plugin sampling only for final checks.
- Verify no layer depends on missing fonts, footage, or unlicensed plugins.
