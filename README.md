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
