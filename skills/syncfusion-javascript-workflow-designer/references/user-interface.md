# Customize the User Interface in the TypeScript Workflow Designer

Show, hide, and configure each part of the UI: the top toolbar, the canvas toolbar, the step palette, the property panel, and the execution log. You can also configure canvas behavior, set the size, and display the designer right to left. The canvas itself is always displayed.

## Top toolbar

Use `toolbarSettings` to show or hide the toolbar and choose its commands.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the top toolbar is displayed. |
| `items` | `WorkflowToolbarItem[]` | `['Undo', 'Redo', 'Layout', 'Run', 'ReadOnly', 'Export', 'Import']` | The commands to display. |

Commands always appear in the order shown below, regardless of the order in the array.

| Command | Description |
|---|---|
| `'Run'` | Runs the workflow from its trigger. While running, it's replaced by **Stop**. |
| `'Layout'` | Arranges all steps automatically into a left-to-right layout. |
| `'ReadOnly'` | Switches between editable and read-only states. |
| `'Undo'` | Reverts the most recent change. |
| `'Redo'` | Reapplies the most recently undone change. |
| `'Import'` | Opens a JSON file and replaces the current workflow. |
| `'Export'` | Downloads the current workflow as a JSON file. |

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    toolbarSettings: { visible: true, items: ['Run', 'Undo', 'Redo', 'Export'] }
});
designer.appendTo('#workflowDesigner');
```

## Canvas toolbar

Floats at the bottom of the canvas. Use `canvasToolbarSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the canvas toolbar is displayed. |
| `items` | `WorkflowCanvasToolbarItem[]` | All commands | The commands to display. |

| Command | Description |
|---|---|
| `'AddStep'` | Opens the step palette. |
| `'AddStickyNote'` | Adds a sticky note. |
| `'Select'` | Selection tool, which selects and moves items. |
| `'Pan'` | Pan tool, which scrolls the canvas by dragging. |
| `'ZoomOut'` | Decreases the zoom level. |
| `'ZoomIn'` | Increases the zoom level. |
| `'FitToPage'` | Makes the whole workflow visible. |
| `'ResetZoom'` | Restores zoom to 100%. |
| `'Clear'` | Removes all steps, connections, and sticky notes after the user confirms. |

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    canvasToolbarSettings: { items: ['AddStep', 'ZoomOut', 'ZoomIn', 'FitToPage'] }
});
designer.appendTo('#workflowDesigner');
```

## Step palette

Opens when the user adds a step (the `AddStep` command or a step's add handle) and is collapsed otherwise. Use `stepPaletteSettings` to choose which steps are offered.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether users can add steps. When `false`, the palette isn't available and the `AddStep` command is disabled. |
| `triggerSteps` | `WorkflowTriggerStepType[]` | `undefined` | Trigger steps listed: `ManualTrigger`, `ScheduledTrigger`, `WebhookTrigger`, `FormInputTrigger`. When not set, all are listed. An empty array hides the category. |
| `actionSteps` | `WorkflowActionStepType[]` | `undefined` | `SetVariable`, `Filter`, `Sort`, `ApiRequest`. An empty array hides the category. |
| `flowSteps` | `WorkflowFlowStepType[]` | `undefined` | `Delay`, `Condition`, `Switch`, `Loop`. An empty array hides the category. |
| `humanSteps` | `WorkflowHumanStepType[]` | `undefined` | `Approve`, `Notify`. An empty array hides the category. |
| `aiSteps` | `WorkflowAIStepType[]` | `undefined` | `AI`. An empty array hides the category. |
| `outputSteps` | `WorkflowOutputStepType[]` | `undefined` | `Formatter`, `End`. An empty array hides the category. |
| `customSteps` | `WorkflowCustomStepDefinition[]` | empty array | Application-defined steps in the **Custom** category. Hidden when none is defined. |

See [Custom steps](custom-steps.md).

Offer only the manual and form triggers and hide the AI category:

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    stepPaletteSettings: {
        triggerSteps: ['ManualTrigger', 'FormInputTrigger'],
        aiSteps: []
    }
});
designer.appendTo('#workflowDesigner');
```

> The category settings only change what users can add. Steps of a hidden type already in a workflow, or loaded with `loadWorkflow`, are still displayed and run.

### Show the step palette from code

`toggleStepPalette` opens or closes the palette. Call it without an argument to switch, or pass `true` to open and `false` to close. Only the panel's visibility changes; workflow, selection, zoom, and scroll position are kept.

```ts
document.getElementById('addStep').addEventListener('click', () => {
    designer.toggleStepPalette(true);
});
```

Calling with the current state has no effect. Opening also has no effect while the workflow is read-only or running, or when `stepPaletteSettings.visible` is `false`.

## Property panel

Displays the editor of the selected step or connection. Use `propertyPanelSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the panel is available. When `false`, it never opens (suits a viewer). |
| `openOnStepSelection` | `boolean` | `false` | Whether the panel opens on a single click of a step. When `false`, the user double-clicks a step or connection, or presses <kbd>Enter</kbd>. Once open, it follows the selection. |

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    propertyPanelSettings: { openOnStepSelection: true }
});
designer.appendTo('#workflowDesigner');
```

> Selecting a sticky note doesn't open the property panel. Users edit a sticky note directly on the canvas.

## Execution log

Docked below the canvas; lists progress, status, input, and output of each step during a run. Collapsed initially; users can expand, search, and clear it. Use `executionLogSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the log is displayed. When `false`, runs still work and the [execution events](execution.md#execution-events) are still triggered. |

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    executionLogSettings: { visible: false }
});
designer.appendTo('#workflowDesigner');
```

> Changing `executionLogSettings` after render rebuilds the log, so entries from earlier runs are cleared.

## Canvas

Use `canvasSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `tool` | `WorkflowTool` | `'SingleSelect'` | Active tool. `'SingleSelect'` selects one item at a time, `'MultipleSelect'` allows several, `'ZoomPan'` scrolls by dragging. |
| `minZoom` | `number` | `0.2` | Smallest zoom level, where `1` is 100%. |
| `maxZoom` | `number` | `30` | Largest zoom level, where `1` is 100%. |
| `showGridLines` | `boolean` | `true` | Whether grid lines are drawn. |
| `readonly` | `boolean` | `false` | Users can't edit or import a workflow, but can still run and export it. Also locks the property panel and the editing commands of both toolbars. The `ReadOnly` toolbar command toggles it. |

A read-only viewer without grid lines, top toolbar, or step palette:

```ts
const viewer: WorkflowDesigner = new WorkflowDesigner({
    canvasSettings: { readonly: true, showGridLines: false },
    toolbarSettings: { visible: false },
    stepPaletteSettings: { visible: false }
});
viewer.appendTo('#workflowDesigner');
```

## Sticky notes

Document the canvas, such as the purpose of a branch. They are saved with the workflow and never run. Text supports basic Markdown: headings, bold, italic, inline code, and bulleted lists.

Users add one with the **Sticky Note** canvas command or <kbd>Shift</kbd> + <kbd>S</kbd>, and double-click a note to edit it. From code, see [Add workflow items](update-workflow.md#add-workflow-items).

## Dimensions

`width` and `height` default to `'100%'`.

* A number is pixels (`640` is `'640px'`).
* A string is a CSS length, such as `'800px'`, `'100%'`, or `'80vh'`.

> With a percentage height, make sure the parent element has a height.

## Right-to-left rendering

Set `enableRtl` to `true` to display the designer right to left. Toolbars, panels, and dialogs are mirrored. To translate the text as well, see [Localization](localization.md).

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    enableRtl: true
});
designer.appendTo('#workflowDesigner');
```

## See also

* [Customize step appearance](appearance.md)
* [Step templates](step-templates.md)
* [Custom steps](custom-steps.md)
