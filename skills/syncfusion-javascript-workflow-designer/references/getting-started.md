# Getting Started with the TypeScript Workflow Designer

How to create a Workflow Designer in a TypeScript (ES module) application, load a workflow into it, and run the workflow.

## Prerequisites

* [Git](https://git-scm.com/downloads)
* [Node.js](https://nodejs.org/en) (latest LTS recommended)
* [Visual Studio Code](https://code.visualstudio.com)

## Dependencies

The Workflow Designer package depends on the following packages. They are installed automatically with it.

```
|-- @syncfusion/ej2-workflow-designer
    |-- @syncfusion/ej2-base
    |-- @syncfusion/ej2-diagrams
    |-- @syncfusion/ej2-buttons
    |-- @syncfusion/ej2-inputs
    |-- @syncfusion/ej2-dropdowns
    |-- @syncfusion/ej2-calendars
    |-- @syncfusion/ej2-navigations
    |-- @syncfusion/ej2-popups
    |-- @syncfusion/ej2-interactive-chat
```

## Set up the development environment

Clone the Syncfusion TypeScript (Essential JS 2) quickstart project, open its folder, and install its packages.

```bash
git clone https://github.com/SyncfusionExamples/ej2-quickstart-webpack ej2-quickstart
cd ej2-quickstart
npm install
```

## Add the Workflow Designer package

```bash
npm install @syncfusion/ej2-workflow-designer --save
```

## Import the CSS styles

The Workflow Designer needs a Syncfusion theme to display correctly. Install the Tailwind 3 theme package:

```bash
npm install @syncfusion/ej2-tailwind3-theme --save
```

Then add the following reference to `src/styles/styles.css`.

```css
@import "../../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
```

> The `workflow-designer/index.css` file includes the styles of the Workflow Designer and of every control it uses, so a separate import for each dependency isn't needed. To use another theme, replace the theme package name in the path, for example with `ej2-fluent2-theme`. For available themes, see https://ej2.syncfusion.com/documentation/appearance/theme.

## Add the HTML element

Replace the contents of `src/index.html`. The `div` with the `workflowDesigner` ID is where the Workflow Designer is rendered.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Essential JS 2 Workflow Designer</title>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
</head>
<body>
    <!-- The element that renders as the Workflow Designer -->
    <div id="workflowDesigner"></div>
</body>
</html>
```

## Create the Workflow Designer

Add the following code to `src/app/app.ts`.

```ts
import { WorkflowDesigner } from '@syncfusion/ej2-workflow-designer';

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '640px'
});
designer.appendTo('#workflowDesigner');
```

* `width` and `height` set the size. Both accept a number of pixels or any CSS length, and both default to `'100%'`.
* `appendTo` renders the Workflow Designer in the element that matches the given selector.

> Make sure the application entry point, for example `src/index.ts`, imports `src/app/app.ts`, so the designer is created when the application loads.

## Load a workflow

A workflow is a JSON object that contains steps, the connections between them, and optional sticky notes. Use the `loadWorkflow` method to load a workflow definition. The following example loads an order-check workflow that reads an order from an API and branches on whether it's paid.

```ts
import { WorkflowDesigner, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesigner['loadWorkflow']>[0];

const paidExpression: string = '{' + '{$.previousStep.response.body.paid}' + '}';

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0',
    id: 'order-check',
    name: 'Order check',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 200 } },
        {
            id: 'getOrder', stepType: 'ApiRequest', label: 'Get order', position: { x: 340, y: 200 },
            props: { method: 'GET', url: 'https://example.com/api/orders/1' }
        },
        {
            id: 'isPaid', stepType: 'Condition', label: 'Is paid?', position: { x: 580, y: 200 },
            props: {
                conditions: [{ field: paidExpression, valueType: 'Boolean', operator: 'IsTrue' }]
            }
        },
        { id: 'done', stepType: 'End', label: 'Done', position: { x: 820, y: 120 } },
        {
            id: 'remind', stepType: 'Notify', label: 'Send reminder', position: { x: 820, y: 280 },
            props: { channel: 'Email', to: 'customer@example.com', message: 'Your order is awaiting payment.' }
        }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'getOrder' },
        { id: 'c2', sourceStepId: 'getOrder', targetStepId: 'isPaid' },
        { id: 'c3', sourceStepId: 'isPaid', sourcePort: 'true', targetStepId: 'done' },
        { id: 'c4', sourceStepId: 'isPaid', sourcePort: 'false', targetStepId: 'remind' }
    ]
};

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '640px'
});
designer.appendTo('#workflowDesigner');
designer.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
    console.error(error.code, error.message);
});
```

* `schemaVersion` identifies the format of the workflow JSON. Keep it `'1.0'`, the value the **Export** command writes. A workflow without a supported schema version isn't imported.
* `workflowSteps` defines the steps. Each has an `id`, a `stepType`, a display `label`, and a `position`. See [Workflow steps](workflow-steps.md).
* `props` holds the settings of a step, such as the request `method` and `url` of the `ApiRequest` step.
* The `Condition` step reads the API response with the expression `{{$.previousStep.response.body.paid}}`. See [Expressions](expressions.md).
* `workflowConnections` links the steps. `sourcePort` selects the output port a connection leaves from; on `Condition` it selects the `true` or `false` branch. When not set, the `output` port is used. See [Connections](connections.md).

## Run the application

```bash
npm start
```

Open the local URL shown in the terminal. To run the workflow, click **Execute** in the top toolbar or press <kbd>Ctrl</kbd> + <kbd>Enter</kbd>. The execution log then shows the result of each step.

> The sample uses a placeholder URL, so the **Get order** step fails and the execution log shows the error. For a complete run, replace the URL with an API that returns a JSON object with a `paid` field and allows CORS from your page.

If `npm start` fails, run `npm install` again. If the default port is in use, stop the other process or change the port in the webpack configuration.

## Destroy the Workflow Designer

Call `destroy` when the designer is no longer needed, for example when the user leaves the page in a single-page application. It stops any active run, removes the designer from the page, and releases its resources. To keep the current workflow, call `saveWorkflow` before you destroy the designer.

```ts
const json: string = designer.saveWorkflow();
designer.destroy();
```

## See also

* [Workflow steps](workflow-steps.md)
* [Connections and ports](connections.md)
* [Running workflows](execution.md)
* [Customize the user interface](user-interface.md)
