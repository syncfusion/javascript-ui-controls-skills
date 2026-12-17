# Customize Step Appearance in the TypeScript Workflow Designer

Change how steps and connections look without changing the workflow logic. Both defaults are callbacks: each receives a copy of a step or connection and returns it with the defaults set.

## Step defaults

The `getStepDefaults` property assigns default `size` and `appearance` values. It's applied to steps that users add, steps loaded with `loadWorkflow`, and steps added with `addWorkflowItem`. Only the `size` and `appearance` values of the returned step are read.

```ts
import { WorkflowDesigner, WorkflowStep, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

function applyStepDefaults(step: WorkflowStep): WorkflowStep {
    step.size = { width: 180, height: 76 };
    if (step.stepType.indexOf('Trigger') !== -1) {
        step.appearance = { fill: '#ebf3fc', strokeColor: '#0f6cbd', strokeWidth: 2 };
    } else if (step.stepType === 'Condition' || step.stepType === 'Switch') {
        step.appearance = { fill: '#fff9f5', strokeColor: '#ca5010', strokeWidth: 2 };
    }
    return step;
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px',
    getStepDefaults: applyStepDefaults
});
designer.appendTo('#workflowDesigner');
// designer.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => { console.error(error.code, error.message); });
```

### Appearance properties

`appearance` (`WorkflowStepAppearance`). A property that isn't set keeps the built-in look.

| Property | Type | Default | Description |
|---|---|---|---|
| `fill` | `string` | `''` | Background color. |
| `strokeColor` | `string` | `''` | Border color. |
| `strokeWidth` | `number` | `1` | Border width, in pixels. |
| `textColor` | `string` | `''` | Step text color. |
| `iconCss` | `string` | `''` | CSS class of the step icon, which replaces the built-in icon of the step type. |

`size` (`WorkflowSize`) has a `width` and a `height` in pixels. Set a size when the content needs more room, for example with a [step template](step-templates.md).

## Connection defaults

`getConnectionDefaults` assigns default `type`, `style`, `sourceDecorator`, and `targetDecorator` values.

| Value | Description |
|---|---|
| `type` | `'Straight'`, `'Orthogonal'`, or `'Bezier'`. |
| `style` | Line colors with `strokeColor` and `strokeWidth`. |
| `sourceDecorator` | Shape where the connection starts: `'None'`, `'Arrow'`, `'OpenArrow'`, `'Circle'`, or `'Diamond'`. |
| `targetDecorator` | Shape where the connection ends, same values as `sourceDecorator`. |

```ts
import { WorkflowDesigner, WorkflowConnection } from '@syncfusion/ej2-workflow-designer';

function applyConnectionDefaults(connection: WorkflowConnection): WorkflowConnection {
    connection.type = 'Bezier';
    connection.targetDecorator = 'Arrow';
    if (connection.sourcePort === 'true') {
        connection.style = { strokeColor: '#107c10', strokeWidth: 2 };
    } else if (connection.sourcePort === 'false') {
        connection.style = { strokeColor: '#ca5010', strokeWidth: 2 };
    } else {
        connection.style = { strokeColor: '#8a8886', strokeWidth: 2 };
    }
    return connection;
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px',
    getConnectionDefaults: applyConnectionDefaults
});
designer.appendTo('#workflowDesigner');
```

> During a run, the connections the run follows are highlighted. This highlight takes priority while displayed, and the connection returns to its default style afterward.

## Default behavior

* **Precedence:** A value set on the step or connection itself wins over the default, and a default wins over the built-in value. A `type` saved on a connection isn't replaced by `getConnectionDefaults`.
* **Saved values:** Resolved step defaults are written to the steps, so they're included in the exported workflow. The callbacks themselves are never saved.
* **Changing the callbacks:** When you assign a new callback after the designer is rendered, values that came from the previous callback are evaluated again, and values set on the items themselves are kept.

Switch all connections to straight lines at run time:

```ts
designer.getConnectionDefaults = (connection: WorkflowConnection): WorkflowConnection => {
    connection.type = 'Straight';
    return connection;
};
designer.dataBind();
```

## Custom step appearance

Custom step definitions have their own `size` and `appearance` properties, which apply to new steps created from the definition. See [Custom steps](custom-steps.md#define-a-custom-step).

## See also

* [Step templates](step-templates.md)
* [Connections and ports](connections.md)
* [Customize the user interface](user-interface.md)
