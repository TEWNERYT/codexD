# After Effects Expressions Reference for Production


## Source policy
This page is a concise, original summary. It intentionally links to official or license-compatible sources and avoids redistributing installers, binaries, paid assets, templates, or long copyrighted text. If an official parameter/API detail is not public, this page says so instead of guessing.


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
