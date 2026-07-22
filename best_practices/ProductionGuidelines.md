# After Effects Scripting and Animation Best Practices

- Large JSX architecture: modular files, clear namespaces, no global leaks, and a single entry point.
- Reusable code: small functions for comp creation, layer lookup, controller setup, expressions, and render queue setup.
- Error handling: validate early, fail clearly, close undo groups, and avoid try/catch around imports.
- Performance: cache property references, avoid per-frame expression layer scans, precompose heavy effects, and prerender approved looks.
- Memory: close unused footage, avoid creating thousands of layers unnecessarily, and clean temporary comps.
- Naming: prefix controllers (`CTRL_`), precomps (`PRE_`), mattes (`MATTE_`), and renders (`RQ_`).
- Project organization: folders for assets, precomps, renders, solids, references, and exports.
- Automation pipelines: write deterministic scripts, log output paths, verify dependencies, and include plugin fallbacks.


## JSX module template
```jsx
(function main(thisObj) {
  function requireComp() {
    var item = app.project && app.project.activeItem;
    if (!item || !(item instanceof CompItem)) throw new Error("Select or open a composition.");
    return item;
  }
  app.beginUndoGroup("Build animation system");
  try {
    var comp = requireComp();
    // Build controllers, layers, expressions, and render setup here.
  } catch (err) {
    alert(err.message);
  } finally {
    app.endUndoGroup();
  }
})(this);
```

## Dependency manifest fields
For every reusable project, document: AE version, required fonts, footage, expressions used, plugins and versions, plugin-free fallback, render settings, output modules, and known limitations.

## Expression optimization examples
Prefer `thisComp.layer("CTRL")` over scanning layer names. Cache repeated values in variables inside the expression. Use markers for sparse timing events and precomputed keyframes for dense audio-reactive animation.
