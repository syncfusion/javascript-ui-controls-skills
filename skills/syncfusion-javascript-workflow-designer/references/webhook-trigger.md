# Webhook Trigger in the TypeScript Workflow Designer

A Webhook Trigger step starts the workflow when an external system calls your backend. The designer runs in the browser and doesn't receive HTTP requests itself. Your backend verifies the request and forwards it to the page, for example over SignalR or WebSockets, and the page passes it to `triggerWebhook`.

## Configure the trigger

The settings of the `WebhookTrigger` step describe the request your backend expects and the response it returns.

| Setting | Description |
|---|---|
| `method` | Expected HTTP method, such as `'POST'`, for your backend endpoint. |
| `path` | Expected request path, such as `'orders/created'`. |
| `authMode` | How your backend authenticates the request: `'None'`, `'Basic'`, `'ApiKeyHeader'`, `'Bearer'`, `'HmacSha256'`, or `'Custom'`. |
| `authRef`, `authHeaderName`, `authSignatureHeaderName` | Details your backend uses to verify the request: the credential name (**Credential Reference**), the API key header name, and the signature header name. The designer doesn't verify requests itself. |
| `responseMode`, `responseCode`, `responseBody` | The response your backend returns to the caller. Set `responseMode` to `'Immediate'` to respond as soon as the webhook is accepted. |
| `payloadSchema` | Fields the payload is expected to contain, displayed as **Payload Schema**. They appear in the variable picker before the first run. |

## Forward a webhook to the designer

Pass the message to `triggerWebhook`. It returns a promise that resolves with the `WorkflowExecutionResult` when the run ends.

```ts
import {
    WorkflowWebhookTriggerMessage, WorkflowExecutionResult, WorkflowError
} from '@syncfusion/ej2-workflow-designer';

// connection is your application's SignalR hub connection.
connection.on('WorkflowWebhookTriggered', async (message: WorkflowWebhookTriggerMessage) => {
    try {
        const result: WorkflowExecutionResult = await designer.triggerWebhook(message);
        console.log('Run finished:', result.status);
    } catch (error) {
        console.error((error as WorkflowError).code);
    }
});
```

`WorkflowWebhookTriggerMessage`:

| Property | Description |
|---|---|
| `workflowId` | Required. The `id` of the loaded workflow, which guards against starting the wrong workflow. |
| `triggerId` | Required. The identifier of the Webhook Trigger step to start from. |
| `payload` | Data your backend passes for the run. Steps can read it through `$.input.response`. |
| `authenticated` | Whether your backend has verified the request. Required when the trigger's `authMode` isn't `'None'`. |

The payload becomes the response of the Webhook Trigger step. For example, the `orderId` field of a trigger with the identifier `orderCreated` is read with `{{$.nodes["orderCreated"].response.orderId}}`.

## Errors

When a webhook can't start a run, the promise rejects with a `WorkflowError` whose `code` is:

| Code | Description |
|---|---|
| `WEBHOOK_INVALID_MESSAGE` | The message, its `workflowId`, or its `triggerId` is missing. |
| `WEBHOOK_IDS_REQUIRED` | The `workflowId` or `triggerId` is empty. |
| `WEBHOOK_WORKFLOW_MISMATCH` | The `workflowId` doesn't match the loaded workflow. |
| `RUN_IN_PROGRESS` | Another run is active. |
| `WEBHOOK_TRIGGER_NOT_FOUND` | No Webhook Trigger step has the given identifier. |
| `WEBHOOK_AUTH_REQUIRED` | The trigger requires authentication, and `authenticated` isn't `true`. |

> **Important:** The designer trusts the `authenticated` flag, so verify the signature or credentials on your backend before setting it. Webhooks that arrive during a run are rejected with `RUN_IN_PROGRESS`; if every event must run, queue the webhooks on your backend.
