# Running Workflows in the TypeScript Workflow Designer

The Workflow Designer runs workflows in the browser. Users start a run from the toolbar, and your code can start, stop, and monitor runs with methods and events.

## Run a workflow

Users run the whole workflow with the **Execute** toolbar command or <kbd>Ctrl</kbd> + <kbd>Enter</kbd>. While it runs, **Execute** is replaced by **Stop**, and <kbd>Ctrl</kbd> + <kbd>Enter</kbd> stops the run.

Users can also execute a single selected step to check its settings. Only that step runs; the run doesn't continue to connected steps.

## Run methods

| Method | Description |
|---|---|
| `runWorkflow` | Validates the workflow and runs it from a trigger. Returns a promise that resolves with the `WorkflowExecutionResult` when the run ends. |
| `stopWorkflow` | Stops the run in progress. `executionCompleted` is then triggered with `result.status` set to `'Stopped'`. |
| `triggerWebhook` | Starts a run from a Webhook Trigger step with a webhook message your backend received. See [Webhook trigger](webhook-trigger.md). |

`runWorkflow` accepts optional arguments:

* `context`: input data for the run. See [Provide input data](expressions.md#provide-input-data).
* `triggerId`: the trigger to start from, when the workflow has more than one.

```ts
import { WorkflowExecutionResult, WorkflowStepResult } from '@syncfusion/ej2-workflow-designer';

designer.runWorkflow().then((result: WorkflowExecutionResult) => {
    console.log(result.status);              // 'Completed', 'Failed', 'Stopped', or 'Cancelled'
    result.stepResults.forEach((step: WorkflowStepResult) => {
        console.log(step.id, step.response); // Each step that ran, in run order
    });
});
```

When validation finds errors, the workflow doesn't run: the run ends with status `'Failed'`, and `result.error.type` is `'Validation'`. To check beforehand, call `validateWorkflow`. See [Validation](validation.md).

> Only one run can be active at a time. Calling `runWorkflow` while a run is in progress returns a rejected promise.

Example: load a workflow and start it from a button.

```ts
import { WorkflowDesigner, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

function runWorkflow(): void {
    designer.runWorkflow();
}

const designer: WorkflowDesigner = new WorkflowDesigner({ width: '100%', height: '600px' });
designer.appendTo('#workflowDesigner');
designer.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
    console.error(error.code, error.message);
});
document.getElementById('runWorkflow')!.addEventListener('click', runWorkflow);
```

(`workflowDefinition` is a workflow with a Manual Trigger, a Delay, and an End step; see [Getting started](getting-started.md) for the JSON shape.)

## Execution result

`WorkflowExecutionResult` is returned by `runWorkflow` and `triggerWebhook`, and passed to `executionCompleted`.

| Property | Description |
|---|---|
| `status` | `'Completed'`, `'Failed'`, `'Stopped'`, or `'Cancelled'`. |
| `stepResults` | The steps that ran, in run order, each with `id`, `stepType`, `label`, and `response`. A step that ran more than once, for example inside a loop, appears once for each run. |
| `visitedConnectionIds` | Identifiers of the connections the run followed, in order. |
| `lastStep` | Result of the last step that ran. |
| `error` | The error that ended a failed run, with `type`, `code`, `message`, and the related `stepId`. |

| Status | Description |
|---|---|
| `'Completed'` | Every path of the run finished. |
| `'Failed'` | A step failed, or the workflow didn't pass validation. For a validation failure, `result.error.type` is `'Validation'`, and `result.error.details` lists the messages. |
| `'Stopped'` | The user clicked **Stop**, or your code called `stopWorkflow`. |
| `'Cancelled'` | The run was canceled before one of its steps ran. |

## Execution events

| Event | Description |
|---|---|
| `executionStarted` | A run starts, after the workflow passes validation. Its `workflow` argument contains the workflow being run. |
| `executionStepStarted` | The run reaches a step, before it runs. Arguments: `step`, `stepResults` so far, `previousStepResult`, `incomingConnection`, `outgoingConnections`. |
| `executionStepCompleted` | After a step completes. `response` is the step's response, `outputPort` is the port the run continues from, and `followedConnection` is the connection selected from that port (`undefined` when there is none, such as for an End step). |
| `executionStepFailed` | A step fails. Its `error` argument contains the `code` and `message`. |
| `executionCompleted` | Once when a run ends, whatever the outcome, including a stopped run and a run that doesn't start because validation found errors. Its `result` argument contains the `WorkflowExecutionResult`. |

> The arguments of the step events are copies, so changing them doesn't change the run.

```ts
import {
    WorkflowDesigner, WorkflowExecutionStepFailedEventArgs, WorkflowExecutionCompletedEventArgs
} from '@syncfusion/ej2-workflow-designer';

function onExecutionStepFailed(args: WorkflowExecutionStepFailedEventArgs): void {
    console.warn(args.step.label, args.error.code, args.error.message);
}

function onExecutionCompleted(args: WorkflowExecutionCompletedEventArgs): void {
    console.log('Run finished:', args.result.status);
    if (args.result.error) {
        console.error(args.result.error.type, args.result.error.message);
    }
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px',
    executionStepFailed: onExecutionStepFailed,
    executionCompleted: onExecutionCompleted
});
designer.appendTo('#workflowDesigner');
```

## Execution speed

`executionSettings.stepDelay` sets the pause, in milliseconds, before each step runs. Default `550`.

* A higher value slows the run down (demos, training).
* A lower value shortens the pause.
* `0` runs steps without a pause, and Delay steps also complete without waiting (automated tests). Negative values are treated as `0`.

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    executionSettings: { stepDelay: 1000 }   // Pause for one second before each step
});
designer.appendTo('#workflowDesigner');
```

`executionSettings` also sets `aiConnectionMode`, which controls how AI steps and AI Assist reach the AI provider. See [AI connection mode](security.md#ai-connection-mode).

## Execution log

The execution log lists the status, input, and output of each step during a run. Users can select a row to inspect the data, and search or clear the log. To hide it, see [Execution log](user-interface.md#execution-log).

A condition that runs with a value of the wrong type fails its step with `CONDITION_TYPE_MISMATCH` or `CONDITION_INVALID_VALUE`; the error shows in the log. See [workflow-steps.md](workflow-steps.md#value-types).

## Limits

* **Step execution limit:** At most 10,000 step executions per run. It counts every time a step runs; for example, a Loop that runs three steps for each of 100 items adds 300. On reaching the limit the run ends with status `'Failed'` and `result.error.code` is `'STEP_LIMIT'`. For Recurring and Cron schedules, the count restarts at each occurrence. The limit can't be changed; set `maxIterations` on Loop steps to stay below it.
* **Browser lifetime:** Runs end when the page is closed or reloaded.
* **One run at a time.**

## See also

* [Host integration](host-integration.md)
* [Validation](validation.md)
* [Expressions and the variable picker](expressions.md)
