# Host Integration in the TypeScript Workflow Designer

Some steps need work only your application can do, such as sending an email or updating an internal system. For these steps the designer triggers an event, and the step waits until your handler finishes it. Your application can also inspect every outgoing request and respond to changes users make.

## Complete a step from your application

The `notificationRequested` and `customStepRequested` events pause the step until your handler reports the outcome. Their arguments contain:

| Member | Description |
|---|---|
| `complete(result)` | Finishes the step successfully. The value you pass becomes the step's response, which later steps can read. |
| `fail(error)` | Fails the step with the given `Error`. The step is reported as failed in the execution log and in `executionStepFailed`. |
| `signal` | An `AbortSignal` aborted when the run is stopped or the step times out. Pass it to your own requests so they're canceled too. |

Only the first call to `complete` or `fail` takes effect. The step waits until one is called, the step times out, or the run is stopped.

## Notifications

Handle `notificationRequested` to deliver the notifications Notify steps send. When no handler is bound, Notify steps fail.

```ts
import { WorkflowDesigner, WorkflowNotificationRequestedEventArgs } from '@syncfusion/ej2-workflow-designer';

function onNotificationRequested(args: WorkflowNotificationRequestedEventArgs): void {
    // '/api/notify' stands for your application's notification endpoint.
    fetch('/api/notify', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ stepId: args.step.id, notification: args.notification }),
        signal: args.signal
    })
        .then((response: Response) => {
            if (!response.ok) {
                // fetch resolves for HTTP 4xx and 5xx responses, so fail the step explicitly.
                args.fail(new Error('Notification failed with HTTP ' + response.status));
                return;
            }
            args.complete({ sent: true });
        })
        .catch((error: Error) => args.fail(error));
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px',
    notificationRequested: onNotificationRequested
});
designer.appendTo('#workflowDesigner');
```

`WorkflowNotificationRequestedEventArgs` also contains:

| Property | Description |
|---|---|
| `step` | The Notify step that's running. |
| `notification` | The notification settings (`WorkflowNotification`), with expressions already resolved. `channel` and `message` are always set; other fields depend on the channel. See [Notify](workflow-steps.md#notify). |
| `stepResults` | Results of the steps that ran so far, in run order. |
| `previousStepResult` | Result of the step that ran just before, if any. |

> Values from earlier steps are inserted into `args.notification` as they are. Escape them before using them in HTML, such as an email body. Call `fail` for every unsuccessful outcome, including HTTP error responses, so the run reports the failure.

## Custom steps

Handle `customStepRequested` to perform the work of Custom steps. When no handler is bound, Custom steps fail. `WorkflowCustomStepRequestedEventArgs` contains, besides `complete`, `fail`, and `signal`:

| Property | Description |
|---|---|
| `step` | The Custom step that's running. `step.customStepId` identifies a custom step definition, and `step.props` contains the configured values with expressions resolved. |
| `stepResults` | Results of the steps that ran so far, in run order. |
| `previousStepResult` | Result of the step that ran just before, if any. |

Handling a built-in Custom step that creates an invoice:

```ts
import { WorkflowDesigner, WorkflowCustomStepRequestedEventArgs } from '@syncfusion/ej2-workflow-designer';

function onCustomStepRequested(args: WorkflowCustomStepRequestedEventArgs): void {
    const props: { actionType: string; input: { orderId: string } } = args.step.props as {
        actionType: string;
        input: { orderId: string };
    };
    if (props.actionType !== 'createInvoice') {
        args.fail(new Error('Unsupported action: ' + props.actionType));
        return;
    }
    args.complete({ invoiceId: 'INV-1001', orderId: props.input.orderId });
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px',
    customStepRequested: onCustomStepRequested
});
designer.appendTo('#workflowDesigner');
```

To offer custom steps with their own fields in the step palette, see [Custom steps](custom-steps.md).

## Credentials

Keep production secrets on your server. Workflows save only credential names, never secrets.

* For API Request steps, add the authentication header in `beforeRequestSend`, or route the request through your backend.
* For AI steps and AI Assist, use the default `'Server'` mode with a backend endpoint that holds the provider key. See [AI connection mode](security.md#ai-connection-mode).

## Intercept requests

`beforeRequestSend` triggers before every request that an API Request step, an AI step, or AI Assist sends. Use it as a single policy point for outgoing traffic.

| Property | Description |
|---|---|
| `requestType` | `'ApiRequest'`, `'AI'`, or `'AIAssist'`. |
| `request` | The request about to be sent. Change it in place, for example to route the URL through your proxy or add headers as `{ key, value }` pairs. |
| `response` | A response you supply yourself, as a value or a promise. When set, no request is sent. |
| `cancel` | When `true`, the request is blocked and the step fails with the code `REQUEST_CANCELLED`. |
| `step` | The step that sends the request. Not set for AI Assist requests. |

Block API requests to any host other than your own API, and add an authorization header to allowed requests:

```ts
import {
    WorkflowDesigner, WorkflowBeforeRequestSendEventArgs, WorkflowApiRequest
} from '@syncfusion/ej2-workflow-designer';

const designer: WorkflowDesigner = new WorkflowDesigner({
    beforeRequestSend: (args: WorkflowBeforeRequestSendEventArgs) => {
        if (args.requestType === 'ApiRequest') {
            const request: WorkflowApiRequest = args.request as WorkflowApiRequest;
            if (!request.url.startsWith('https://api.mycompany.com/')) {
                args.cancel = true;
                return;
            }
            // getUserToken stands for your application's sign-in code.
            request.headers = (request.headers || []).concat([
                { key: 'Authorization', value: 'Bearer ' + getUserToken() }
            ]);
        }
    }
});
designer.appendTo('#workflowDesigner');
```

## Edit-time events

| Event | Description |
|---|---|
| `created` | Triggers once after the designer has finished rendering. Use it to load the first workflow or call other methods safely. |
| `workflowChanged` | Triggers after the workflow changes, whether in the UI, through `loadWorkflow`, or with the add, update, and remove methods. Arguments: `workflow` snapshot, `changeType`, `affectedItem`, `changedProperties`. |
| `selectionChanged` | Triggers when the canvas selection changes. `selectedItem` is the selected step, connection, or sticky note, or `null` when cleared. |

`changeType` values:

| Value | Description |
|---|---|
| `StepAdded`, `StepRemoved`, `StepModified` | A step was added, removed, or changed. |
| `ConnectionAdded`, `ConnectionRemoved`, `ConnectionModified` | A connection was added, removed, or changed. |
| `StickyNoteAdded`, `StickyNoteRemoved`, `StickyNoteModified` | A sticky note was added, removed, or changed. |
| `WorkflowImported` | The whole workflow was replaced by `loadWorkflow` or the **Import** command. |
| `WorkflowModified` | The workflow changed in a way that doesn't belong to a single item. |

Load a workflow when the designer is ready and save a draft whenever it changes:

```ts
import { WorkflowDesigner, WorkflowChangedEventArgs } from '@syncfusion/ej2-workflow-designer';

const designer: WorkflowDesigner = new WorkflowDesigner({
    created: () => {
        // loadDraft stands for your application's load code.
        designer.loadWorkflow(loadDraft());
    },
    workflowChanged: (args: WorkflowChangedEventArgs) => {
        console.log('Workflow changed:', args.changeType);
        // saveDraft stands for your application's save code.
        saveDraft(designer.saveWorkflow());
    }
});
designer.appendTo('#workflowDesigner');
```

## See also

* [Custom steps](custom-steps.md)
* [Running workflows](execution.md)
* [Security considerations](security.md)
