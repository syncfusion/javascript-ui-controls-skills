# Step Templates in the TypeScript Workflow Designer

A step template replaces the built-in content of every workflow step with your own HTML. The Workflow Designer still owns the step node, its ports, connections, selection, dragging, and resizing.

## Define a step template

Set the `stepTemplate` property to one of:

* **A function** that receives the template arguments and returns an HTML string or an `HTMLElement`.
* **An HTML string.** It can include the `${step.label}` and `${state}` expressions, which are replaced with the step label and its execution state.

The function receives a `WorkflowStepTemplateArgs` object:

| Property | Type | Description |
|---|---|---|
| `step` | `WorkflowStep` | The step being rendered, with its latest `label`, `props`, `customProps`, size, and appearance. |
| `state` | `WorkflowStepState` | `'Idle'` before it runs, `'Running'` while it runs, and `'Completed'` or `'Failed'` after it runs. |

```ts
import { WorkflowDesigner, WorkflowStepTemplateArgs, WorkflowStep } from '@syncfusion/ej2-workflow-designer';

function stepTemplate(args: WorkflowStepTemplateArgs): HTMLElement {
    const statusText: { [state: string]: string } = {
        Idle: 'Not run yet', Running: 'Running', Completed: 'Completed', Failed: 'Failed'
    };
    const card: HTMLElement = document.createElement('div');
    card.className = 'step-card step-' + args.state.toLowerCase();
    const title: HTMLElement = document.createElement('strong');
    title.textContent = args.step.label;      // textContent keeps user-entered labels safe
    const type: HTMLElement = document.createElement('span');
    type.textContent = args.step.stepType;
    const status: HTMLElement = document.createElement('small');
    status.textContent = statusText[args.state];
    card.append(title, type, status);
    return card;
}

function applyStepDefaults(step: WorkflowStep): WorkflowStep {
    // Give every step room for the template content.
    step.size = { width: 220, height: 96 };
    return step;
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px',
    stepTemplate: stepTemplate,
    getStepDefaults: applyStepDefaults
});
designer.appendTo('#workflowDesigner');
```

The template content fills the step node. Style it with your own CSS classes (for example `.step-card`), and set the step size with [`getStepDefaults`](appearance.md#step-defaults).

> Build the content with `textContent`, or escape values before inserting them into an HTML string. Step labels and settings are entered by users and can contain HTML.

## Refresh the template

The template is rendered again automatically when a step's settings, size, or appearance change, and when its execution state changes. When the content depends on something the designer doesn't track, such as the selected step, call `refreshStepTemplate`. Pass a step identifier to refresh that step, or call it without arguments to refresh every step.

```ts
import { WorkflowDesigner, WorkflowStepTemplateArgs, WorkflowSelectionChangedEventArgs } from '@syncfusion/ej2-workflow-designer';

let selectedStepId: string = '';

function stepTemplate(args: WorkflowStepTemplateArgs): HTMLElement {
    const card: HTMLElement = document.createElement('div');
    card.className = 'step-card' + (args.step.id === selectedStepId ? ' is-selected' : '');
    card.textContent = args.step.label;
    return card;
}

function onSelectionChanged(args: WorkflowSelectionChangedEventArgs): void {
    const previous: string = selectedStepId;
    selectedStepId = args.selectedItem && (args.selectedItem as { stepType?: string }).stepType ? args.selectedItem.id : '';
    if (previous) { designer.refreshStepTemplate(previous); }
    if (selectedStepId) { designer.refreshStepTemplate(selectedStepId); }
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px',
    stepTemplate: stepTemplate,
    selectionChanged: onSelectionChanged
});
designer.appendTo('#workflowDesigner');
```

## Behavior and limitations

* **Applies to every step:** including triggers and custom steps. To vary the content, check `args.step.stepType` or `args.step.customStepId`.
* **Not saved:** The template is part of the designer configuration, not the workflow. It isn't included in the exported JSON.

## See also

* [Customize step appearance](appearance.md)
* [Custom steps](custom-steps.md)
