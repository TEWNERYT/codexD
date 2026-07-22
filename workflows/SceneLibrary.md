# After Effects Scene Library

## Anime edit scenes
Combine stepped timing (`posterizeTime`), impact frames, camera punch-ins, glow, displacement, speed lines, and beat markers. Common plugins: Sapphire, Saber, DeepGlow, Particular; built-in alternatives: Glow, CC Light Burst, Fractal Noise, Turbulent Displace, shape-layer lines.

## Glow and neon scenes
Use text/shape masks as sources, stack core glow plus outer bloom, and preserve readable highlights. Plugins: DeepGlow, Sapphire Glow, Saber, Optical Flares. Built-in alternatives: Glow, CC Radial Fast Blur, Add/Screen duplicates.

## Particle and magic scenes
Use Particular/Form for premium particle systems when licensed. Built-in alternatives: CC Particle World, CC Particle Systems II, Foam, shape repeaters. Script limitations: third-party particle parameters must be verified from installed property match names.

## Ribbon and light-streak scenes
Use paths, Trim Paths, Echo, Saber, Particular trails, or Form strings. Drive path offsets with expressions and expose color/width/speed controls.

## Reflections and floating objects
Use duplicated/precomped layers, flipped transforms, masks, blur, gradient fades, and environment maps for Element 3D where available.

## Camera fly-throughs and typography
Build camera rigs with controller nulls, depth layers, motion blur, and text boxes using `sourceRectAtTime()`. Keep social edits safe-framed for 9:16.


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
