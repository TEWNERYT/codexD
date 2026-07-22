# Adobe After Effects 2026 Scripting Object Map


## Source policy
This page is a concise, original summary. It intentionally links to official or license-compatible sources and avoids redistributing installers, binaries, paid assets, templates, or long copyrighted text. If an official parameter/API detail is not public, this page says so instead of guessing.



## Canonical local reference links
Use these existing repository pages for exact object members; use this file for production guidance and guardrails.

| Topic | Canonical local reference | Production note |
|---|---|---|
| Application | `after-effects-scripting-guide-master/docs/general/application.md` | Use `app` for project access, undo groups, scheduling, dialogs, version checks, and global script coordination. |
| Project | `after-effects-scripting-guide-master/docs/general/project.md` | Validate open project, active item, selection, import paths, and save state before mutation. |
| CompItem | `after-effects-scripting-guide-master/docs/item/compitem.md` | Treat layer collections as 1-indexed and timing-sensitive; collect references before reordering/deleting. |
| Layer/AVLayer | `after-effects-scripting-guide-master/docs/layer/layer.md`, `after-effects-scripting-guide-master/docs/layer/avlayer.md` | Use source/type checks and match names; avoid relying on localized layer/effect display names. |
| Property/PropertyGroup | `after-effects-scripting-guide-master/docs/property/property.md`, `after-effects-scripting-guide-master/docs/property/propertygroup.md` | Validate `propertyValueType`, dimensions, keyframe counts, and expression-enabled state before writing. |
| TextDocument | `after-effects-scripting-guide-master/docs/text/textdocument.md` | Read-modify-write source text style data and test font behavior on the target AE version. |
| RenderQueue | `after-effects-scripting-guide-master/docs/renderqueue/renderqueue.md` | Verify render/output module templates because user template names are environment-specific. |
| MarkerValue | `after-effects-scripting-guide-master/docs/other/markervalue.md` | Use markers as non-destructive automation cues and dependency notes. |
| Preferences | `after-effects-scripting-guide-master/docs/other/preferences.md` | Avoid changing user preferences unless the script is explicitly a setup utility. |
| Built-in effect match names | `after-effects-scripting-guide-master/docs/matchnames/effects/firstparty.md` | Prefer verified match names over UI names; gracefully fail if unavailable. |

Primary references: Adobe Help scripting overview (<https://helpx.adobe.com/after-effects/desktop/automate-in-after-effects/automate-animation/scripts.html>) and the community-maintained After Effects Scripting Guide (<https://ae-scripting.docsforadobe.dev/>), which is mirrored in this repository under `after-effects-scripting-guide-master/`.

## Application
`app` is the root scripting object. Use it to access the active project, begin/end undo groups, open dialogs, schedule tasks, inspect version/build information, and coordinate script-level operations.

## Project
`app.project` stores items, active item, selection, render queue, project settings, import behavior, and save/open actions. Always validate that a project and selected items exist before mutating them.

## CompItem
A composition item contains layers, timing, dimensions, frame rate, work area, renderer settings, markers, and motion-graphics-template metadata. Scripts commonly create comps, add layers, set duration, and prepare render queue items.

## Layer / AVLayer
`Layer` is the base timeline object; `AVLayer` represents visual/audio layers sourced from footage, solids, precomps, text, shapes, cameras, and lights. Use layer indices carefully because reordering changes them. Prefer names plus validation for automation.

## Property / PropertyGroup
Properties hold animatable values, expressions, keyframes, interpolation, and dimensions. Property groups contain nested properties/effects/masks/transforms. Use match names for language-safe addressing when possible.

## MarkerValue
Marker values store comments, duration, chapter/link/cue metadata, and parameters. Use comp/layer markers as lightweight production notes and automation cues.

## Shape and Mask
Shape objects describe vertices, tangents, closed/open state, and paths. Masks are property groups on AVLayers and can be animated, feathered, inverted, and used for roto/mattes.

## Camera and Light
Camera and light layers expose transform and option properties. Use scripted rigs with controller nulls, expression links, and safe defaults for depth of field, point of interest, cone angle, intensity, and falloff.

## TextDocument
`TextDocument` stores source text style and paragraph data. Read-modify-write the whole text document, and test modern font APIs against the installed AE version.

## RenderQueue / RenderQueueItem
Render queue automation adds comps, applies render/output module templates, sets output paths, and starts renders. Validate templates and avoid overwriting files without confirmation in interactive scripts.

## Viewer
Viewer objects represent AE viewer panels. Use sparingly; render automation should not depend on UI focus unless absolutely necessary.

## Preferences
Preferences/settings APIs can read or write selected app settings. Treat them as user environment data; avoid changing preferences unless the tool is explicitly designed for setup.

## Footage / File / Folder
Footage items wrap imported files/solids/placeholders. ExtendScript `File` and `Folder` handle paths, existence checks, imports, exports, and data files. Normalize paths for cross-platform scripts.

## Undo Groups
Wrap mutating operations in `app.beginUndoGroup('Name')` and `app.endUndoGroup()` so users can revert a script in one step. Ensure all code paths end the group.

## Effects
Effects are property groups under `ADBE Effect Parade`. Add by match name when known; otherwise require manual setup or a discovery utility. Third-party effects require the plugin installed.


## Effect parameter discovery utility
Use a small local JSX probe to discover installed effect match names and exposed properties before automating third-party effects. This avoids inventing parameters and makes scripts resilient across localized After Effects installations.

```jsx
app.beginUndoGroup("Inspect selected effect");
var comp = app.project.activeItem;
if (comp && comp.selectedLayers.length) {
  var fx = comp.selectedLayers[0].property("ADBE Effect Parade");
  for (var i = 1; fx && i <= fx.numProperties; i++) {
    $.writeln(fx.property(i).name + " :: " + fx.property(i).matchName);
    for (var j = 1; j <= fx.property(i).numProperties; j++) {
      var prop = fx.property(i).property(j);
      $.writeln("  " + j + ": " + prop.name + " :: " + prop.matchName + " :: " + prop.propertyValueType);
    }
  }
}
app.endUndoGroup();
```

## Practical object-model cautions
- `CompItem.layers` is 1-indexed; deleting/reordering layers changes indices immediately. Collect references before destructive operations.
- `Property.setValue()` and `setValueAtTime()` require the correct value shape for the property's `propertyValueType`; validate dimensions before writing.
- Expressions and scripts are separate systems: scripts can assign expression strings, but expressions cannot call script variables/functions.
- File/network access requires the user preference that allows scripts to write files and access the network.
- Render Queue automation should verify output module templates and paths because template names are user/environment dependent.

## Built-in effects scripting notes
Adobe's effect list is the authority for built-in effect availability, color bit depth, GPU acceleration, and Multi-Frame Rendering support. Scripts can add built-in effects by match name when known, but production scripts should gracefully fail if the effect is missing or renamed in a localized UI.
