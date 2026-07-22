# ExtendScript Architecture for After Effects

## Principles
- Separate UI, project scanning, mutation, render setup, and utilities.
- Use `app.beginUndoGroup()` / `app.endUndoGroup()` around user-visible mutations.
- Prefer match names over display names for effects and properties.
- Validate selected items, active comp, layer types, property value types, dimensions, and plugin availability.
- Keep reusable functions pure where possible and pass comp/layer/property references explicitly.

## Suggested folder pattern
```text
src/
  main.jsx
  ui/
  ae/
  animation/
  expressions/
  render/
  vendor/README.md
```

## Error handling
Do not wrap imports. For runtime operations, catch at the command boundary, close undo groups, and display a concise alert plus console details.


## Reusable animation system pattern
A robust JSX generator should create: a named controller null, effect controls, clearly named precomps, source layers, expressions as strings, optional keyframes, render queue entries, and a dependency marker. Keep plugin-specific code isolated behind availability checks.

## Plugin availability check pattern
```jsx
function canAddEffect(layer, matchName) {
  var fx = layer.property("ADBE Effect Parade");
  try {
    var added = fx.addProperty(matchName);
    if (added) added.remove();
    return true;
  } catch (err) {
    return false;
  }
}
```
Use this only in a controlled test layer because adding/removing effects mutates the project.

## File organization advice
Keep shared helpers in plain `.jsxinc` files only when the deployment environment supports them. For single-file delivery, concatenate modules during build and keep the generated file readable.
