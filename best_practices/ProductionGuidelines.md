# After Effects Scripting and Animation Best Practices

- Large JSX architecture: modular files, clear namespaces, no global leaks, and a single entry point.
- Reusable code: small functions for comp creation, layer lookup, controller setup, expressions, and render queue setup.
- Error handling: validate early, fail clearly, close undo groups, and avoid try/catch around imports.
- Performance: cache property references, avoid per-frame expression layer scans, precompose heavy effects, and prerender approved looks.
- Memory: close unused footage, avoid creating thousands of layers unnecessarily, and clean temporary comps.
- Naming: prefix controllers (`CTRL_`), precomps (`PRE_`), mattes (`MATTE_`), and renders (`RQ_`).
- Project organization: folders for assets, precomps, renders, solids, references, and exports.
- Automation pipelines: write deterministic scripts, log output paths, verify dependencies, and include plugin fallbacks.
