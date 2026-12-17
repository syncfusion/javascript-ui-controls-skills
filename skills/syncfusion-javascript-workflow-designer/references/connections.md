# Connections and Ports in the TypeScript Workflow Designer

A connection links an output port of one step to the input port of another step. Connections define the order in which steps run. Each connection is a `WorkflowConnection` object in the `workflowConnections` array of the workflow.

| Property | Type | Description |
|---|---|---|
| `id` | `string` | The unique identifier of the connection. See [Identifier rules](workflow-steps.md#identifier-rules). |
| `sourceStepId` | `string` | The identifier of the step that the connection starts from. |
| `targetStepId` | `string` | The identifier of the step that the connection ends at. |
| `sourcePort` | `string` | The output port that the connection leaves from, such as `'true'` on a Condition step. Defaults to `'output'`. |
| `label` | `string` | The text displayed on the connection, for example to describe a branch. |
| `type` | `WorkflowConnectionType` | The line shape: `'Straight'`, `'Orthogonal'`, or `'Bezier'`. Defaults to `'Orthogonal'`. |

To set colors and arrowheads, see [Connection defaults](appearance.md#connection-defaults).

## Input port

Every step except a trigger has exactly one input port. A connection always enters its target step through it, so you choose only the target with `targetStepId`. Triggers have no input port.

## Output ports

The `sourcePort` property selects one of the step's output ports.

| Step type | Output ports |
|---|---|
| `Condition` | `true` and `false`. |
| `Switch` | One port for each branch name, plus the port named by `defaultBranch` (`default` unless changed). |
| `Loop` | `loop` (once for each item) and `done` (after the last item). |
| `Approve` | `approved` and `declined`. |
| `End` | None. |
| All other steps | `output`. |

Example connecting the `true` and `false` ports of a Condition step to different End steps:

```ts
import { WorkflowDesigner, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesigner['loadWorkflow']>[0];

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'condition-workflow', name: 'Condition branches',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 220 } },
        { id: 'check', stepType: 'Condition', label: 'Check value', position: { x: 350, y: 220 }, props: { conditions: [{ field: 10, valueType: 'Number', operator: 'GreaterThan', value: 5 }] } },
        { id: 'yes', stepType: 'End', label: 'True', position: { x: 620, y: 120 } },
        { id: 'no', stepType: 'End', label: 'False', position: { x: 620, y: 320 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'check' },
        { id: 'c2', sourceStepId: 'check', sourcePort: 'true', targetStepId: 'yes' },
        { id: 'c3', sourceStepId: 'check', sourcePort: 'false', targetStepId: 'no' }
    ]
};

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px'
});
designer.appendTo('#workflowDesigner');
designer.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
    console.error(error.code, error.message);
});
```

## Create connections interactively

Users don't draw connections by hand. They use the add handle of a step's output port, or the insert handle of an existing connection, to add a step from the step palette; the designer adds the new step with its connections. To add connections from code, use [`addWorkflowItem`](update-workflow.md#add-workflow-items).

## Connection rules

* **One connection for each output port:** An output port can lead to only one step. To do several things after a step, connect steps one after another.
* **No connections into triggers.**
* **No self-connections or duplicates.**
* **Valid endpoints and ports:** Both ends must be existing steps, and the connection must use an output port the source step supports.
* **No cycles:** To repeat steps, use a [Loop](workflow-steps.md#loop) step.

A workflow that breaks these rules can't run. [Validation](validation.md) lists each problem.

> On import, self-connections, duplicates, missing endpoints, invalid ports, cycles, and connections into triggers reject the file. A second connection from the same output port doesn't reject the file; the workflow loads, and validation reports the problem.
