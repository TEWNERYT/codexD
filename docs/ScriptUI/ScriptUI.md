# ScriptUI for After Effects Panels

ScriptUI builds dialogs, palettes, and dockable panels in ExtendScript. Keep UI callbacks thin: collect settings, validate them, then call reusable AE functions. Use stable control names, default values, and clear labels. Avoid long renders in UI callbacks without progress feedback.


## Dockable panel skeleton
```jsx
function buildUI(thisObj) {
  var pal = (thisObj instanceof Panel) ? thisObj : new Window("palette", "AE Tools", undefined, {resizeable:true});
  var group = pal.add("group");
  group.orientation = "column";
  var btn = group.add("button", undefined, "Build");
  btn.onClick = function () {
    app.beginUndoGroup("Build from panel");
    try {
      // Call validated project mutation functions here.
    } finally {
      app.endUndoGroup();
    }
  };
  pal.layout.layout(true);
  return pal;
}
```

## UI best practices
- Keep ScriptUI labels short and controls grouped by task.
- Store defaults in one settings object.
- Validate all user input before touching the project.
- Do not perform long render/export work on a button click without progress feedback and cancellation guidance.
