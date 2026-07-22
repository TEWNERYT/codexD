# MotionGraphics Cheat Sheet

## Fast recipe
- Define the visual goal and reference.
- Build a built-in AE fallback first.
- Add plugins only when documented and available.
- Expose intensity, color, timing, and quality on a controller null.
- Test at phone and desktop sizes; check compression and render time.

## Practical values
- Start animation blocking at 12-15 fps for anime/social timing, then restore comp frame rate for final motion blur decisions.
- Keep glow/particle controls on sliders named `Intensity`, `Radius`, `Seed`, `Speed`, and `Quality` so scripts can target them safely.
- Use 16/32-bpc for glow-heavy comps and inspect a phone-sized export for compression artifacts.

## Script generation checklist
- Validate active comp and selection.
- Create one `CTRL_` null for user controls.
- Use expressions for lightweight procedural behavior and keyframes for baked delivery.
- Do not reference undocumented plugin parameters.
