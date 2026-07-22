# After Effects Expressions Reference for Production


## Source policy
This page is a concise, original summary. It intentionally links to official or license-compatible sources and avoids redistributing installers, binaries, paid assets, templates, or long copyrighted text. If an official parameter/API detail is not public, this page says so instead of guessing.



## Canonical local expression references
Use this file for production recipes; use these existing pages for exact signatures and details.

| Expression topic | Canonical local reference | Production note |
|---|---|---|
| `wiggle()`, `loopIn()`, `loopOut()`, `valueAtTime()` | `after-effects-expression-reference-master/docs/objects/property.md` | Excellent for procedural motion, loops, trails, and offsets; keep parameters exposed on controls. |
| `linear()`, `ease()`, `easeIn()`, `easeOut()` | `after-effects-expression-reference-master/docs/general/interpolation.md` | Use for controller remapping and safe value normalization. |
| `seedRandom()`, `random()` | `after-effects-expression-reference-master/docs/general/random-numbers.md` | Seed deterministic templates to avoid frame-to-frame surprises. |
| `time` and globals | `after-effects-expression-reference-master/docs/general/global.md` | Prefer explicit timing controls and markers for reusable templates. |
| Text/source rectangles | `after-effects-expression-reference-master/docs/text/sourcetext.md` and text docs | Useful for responsive boxes, captions, and social typography. |
| Camera/layer space | `after-effects-expression-reference-master/docs/layer/layer-space-transforms.md` and camera docs | Use for look-at rigs, parallax, and 2D/3D conversions. |

Primary references: Adobe expression examples (<https://helpx.adobe.com/after-effects/desktop/work-with-expressions/expression-examples/expression-examples.html>) and the community expression reference mirrored under `after-effects-expression-reference-master/`.

## Core functions
- `wiggle(freq, amp)`: procedural variation; use low frequency for drift and higher frequency for shake.
- `loopOut(type)`, `loopIn(type)`: repeat keyframed animation; common types include cycle, pingpong, offset, and continue.
- `valueAtTime(t)`: sample a property at another time for delays, trails, and follow-through.
- `linear()`, `ease()`, `easeIn()`, `easeOut()`: remap values for controllers and interpolation.
- `seedRandom(seed, timeless)`, `random()`: deterministic randomization when seeded; use `timeless=true` for stable per-layer variation.
- `posterizeTime(fps)`: quantize expression evaluation for stop-motion or anime-stepped looks.
- `sourceRectAtTime(t, includeExtents)`: measure text/shape layer bounds for responsive boxes and anchors.

## Globals and common values
- `time`: current comp time in seconds.
- `velocity`: property velocity at current time where available.
- `thisComp`, `thisLayer`, `thisProperty`: context anchors for maintainable expressions.

## Text expressions
Use source text, style, and `sourceRectAtTime()` to drive lower thirds, captions, TikTok hooks, and responsive panels. Keep text expressions lightweight because they may evaluate often.

## Camera expressions
Use controller nulls, look-at calculations, `valueAtTime()` delays, and damped wiggles for handheld, parallax, and beat-synced moves. Avoid excessive per-frame layer scanning.


## Production examples

### Beat-synced scale pulse
```js
amp = effect("Pulse Amount")("Slider");
decay = effect("Decay")("Slider");
t = time - marker.key(1).time;
value + [amp, amp] * Math.exp(-decay * Math.max(t, 0));
```
Use markers for edit beats and expose amplitude/decay on sliders. For many beats, generate markers with a script rather than scanning audio in every expression.

### Responsive text box size
```js
r = thisComp.layer("TITLE").sourceRectAtTime(time, false);
pad = effect("Padding")("Slider");
[r.width + pad * 2, r.height + pad * 2];
```
Place this on a rectangle path size and keep the source text layer name stable.

### Deterministic per-layer random offset
```js
seedRandom(index, true);
value + [random(-40, 40), random(-20, 20)];
```
Use `timeless=true` for static randomization and avoid flicker unless animated randomness is intentional.

## Optimization rules
- Avoid `for` loops over many layers on every frame; precompute with scripts or use explicit controller layers.
- Prefer slider/color/checkbox controls over parsing layer names in expressions.
- Use `posterizeTime()` for stylized stepping and to reduce evaluation frequency only when the visual cadence allows it.
- Keep text expressions simple; text bounds and style reads can become expensive in large templates.

## ExtendScript interaction
Scripts can write expressions as strings, create controls, and keyframe fallback values. Expressions cannot import libraries, write files, access arbitrary network resources, or call ExtendScript functions.
