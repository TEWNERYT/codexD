# After Effects 2026 Scripting & Motion Graphics Knowledge Base

A production-grade reference for Adobe After Effects 2026 scripting, expressions, ScriptUI panels, reusable animation systems, anime-style edits, TikTok/social edits, professional motion graphics, and plugin-aware workflows.

## What is included
- Adobe scripting object summaries for `Application`, `Project`, `CompItem`, layers, properties, markers, masks, cameras, lights, text, render queue, viewers, preferences, files/folders, undo groups, and effects.
- Expression reference notes for `wiggle()`, `loopOut()`, `loopIn()`, `valueAtTime()`, interpolation, randomization, `posterizeTime()`, `sourceRectAtTime()`, text, and camera expressions.
- Plugin knowledge pages for official/documented tools such as Sapphire, Trapcode, Particular, Form, DeepGlow, Saber, Element 3D, Optical Flares, Motion, Flow, Newton, RubberHose, Overlord, BAO Bones, Animation Composer, FX Console, Mocha Pro, Continuum, and Duik.
- Scene recipes, workflow guides, cheat sheets, open-source repository references, and reusable prompt templates.

## Structure
```text
docs/             Adobe, Expressions, ExtendScript, ScriptUI, and plugin documentation notes
knowledge/        Per-plugin and topic knowledge base pages
workflows/        Practical production workflows and scene library
cheatsheets/      Concise quick-reference pages
best_practices/   Architecture, optimization, naming, and pipeline guidance
references/       Official and license-compatible reference links
prompts/          Prompt templates for generating JSX, expressions, UI, and animation systems
examples/         Original examples and snippets only
tutorials/        Original tutorials and official-source summaries
```

## How to use this repository
1. Start with [INDEX.md](INDEX.md).
2. Use `docs/Adobe/ScriptingObjectMap.md` when designing JSX automation.
3. Use `docs/Expressions/CoreExpressions.md` for expression behavior and patterns.
4. Check `knowledge/PluginName.md` before using a third-party plugin.
5. Use built-in AE fallbacks when collaborators or render machines may not have plugins installed.

## Coding standards
- Never invent APIs or plugin parameters.
- Prefer official Adobe documentation and official vendor documentation.
- Use match names for effects/properties when verified.
- Wrap project mutations in undo groups.
- Keep scripts modular, validated, and dependency-aware.
- Do not commit installers, binaries, `.aex` files, commercial plugins, paid templates, or copyrighted assets.

## Documentation standards
All pages are original summaries with source links. Large official documentation should be summarized by topic, not copied. If public information is unavailable, document that limitation explicitly.


## Official-source research status
This repository deliberately distinguishes verified public documentation from production heuristics. Adobe pages are summarized from Adobe Help and the local `docsforadobe` mirrors already present in this repository. Plugin pages link to official vendor pages and avoid parameter tables when vendors do not publish stable public parameter references. When a plugin exposes parameters only inside After Effects, the recommended workflow is to inspect the installed effect's match name and property tree with a local JSX discovery script before generating automation.

## Safe dependency policy
Do not store commercial installers, `.aex` binaries, cracked software, paid templates, license files, or copied manuals. For every project that depends on a third-party plugin, add a shot-level dependency note, render-machine requirement, and built-in/prerender fallback.


## Repository rescan and canonical-topic policy
Before this rebuild, the repository contained two large canonical mirrors: `after-effects-scripting-guide-master/` for scripting/object-model details and `after-effects-expression-reference-master/` for expression details. This knowledge-base layer does not replace those mirrors. It summarizes production usage and links back to canonical references so the repository keeps one canonical source per detailed API topic.

Canonical ownership:
- Detailed scripting API signatures: `after-effects-scripting-guide-master/docs/`.
- Detailed expression signatures: `after-effects-expression-reference-master/docs/`.
- Production summaries, plugin policies, workflow recipes, and prompt templates: the top-level `docs/`, `knowledge/`, `workflows/`, `cheatsheets/`, `best_practices/`, `references/`, `examples/`, `tutorials/`, and `prompts/` folders.
