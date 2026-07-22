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
