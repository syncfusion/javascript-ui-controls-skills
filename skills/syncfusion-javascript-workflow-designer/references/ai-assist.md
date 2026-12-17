# AI Assist in the TypeScript Workflow Designer

AI Assist generates a workflow, or changes the current one, from a natural-language prompt typed in the AI Assist panel, such as "Send a Slack message when a new order arrives". It is disabled by default; set `aiAssistSettings.enabled` to `true` to display its panel.

## Configure AI Assist

Use `aiAssistSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `enabled` | `boolean` | `false` | Whether AI Assist is available. When `false`, the AI Assist button isn't displayed and no requests are made. |
| `promptSuggestions` | `string[]` | `null` | Example prompts displayed in the panel. |
| `server.url` | `string` | `''` | Your backend endpoint, which AI Assist posts requests to in Server mode. |
| `direct.provider` | `WorkflowAIAssistProvider` | `null` | Provider in Direct mode: `'Gemini'`, `'OpenAI'`, or `'Claude'`. |
| `direct.model` | `string` | `''` | Model name in Direct mode. |
| `direct.apiKey` | `string` | `''` | Provider key in Direct mode. It's exposed to everyone who uses the page. |

Users can also change these settings with the settings button in the AI Assist panel.

The mode depends on `executionSettings.aiConnectionMode`:

| `aiConnectionMode` | Description |
|---|---|
| `'Server'` (default) | The designer posts each request to your backend at `server.url`. Your backend calls the provider and keeps the API key. Use in production. |
| `'Direct'` | The browser calls the provider set in `direct`. Development only. |

## Server mode

Use `beforeRequestSend` to add your application's authentication header to these requests.

```ts
import { WorkflowDesigner, WorkflowBeforeRequestSendEventArgs } from '@syncfusion/ej2-workflow-designer';

const designer: WorkflowDesigner = new WorkflowDesigner({
    aiAssistSettings: {
        enabled: true,
        server: { url: 'https://api.mycompany.com/workflow-ai' },
        promptSuggestions: ['Send a Slack message when a new order arrives']
    },
    beforeRequestSend: (args: WorkflowBeforeRequestSendEventArgs) => {
        if (args.requestType === 'AIAssist') {
            // getUserToken stands for your application's sign-in code.
            args.request.headers = [{ key: 'Authorization', value: 'Bearer ' + getUserToken() }];
        }
    }
});
designer.appendTo('#workflowDesigner');
```

Your endpoint receives a JSON request and returns a JSON response.

Request:

```json
{
  "promptQuery": "System: ...\n\nUser: ...",
  "responseFormat": "JSON",
  "desiredFields": [],
  "memoryMessages": []
}
```

Response:

```json
{
  "text": "...",
  "content": {},
  "provider": "OpenAI",
  "model": "gpt-4o"
}
```

* `promptQuery` holds the system instructions and the user's prompt. `responseFormat` is `'Text'`, `'JSON'`, or `'Markdown'`. `memoryMessages` holds earlier messages, each with a `role` and `content`.
* Return the structured answer in `content`, the text answer in `text`, or both. `provider` and `model` are optional and are displayed in the designer.
* On failure, return a non-2xx status with `{ "error": "message" }`.

> AI steps with a **Server URL** post the same request format to their own endpoint, so one backend can serve both AI steps and AI Assist.

## Direct mode

Set `executionSettings.aiConnectionMode` to `'Direct'` and configure `aiAssistSettings.direct`.

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    executionSettings: { aiConnectionMode: 'Direct' },
    aiAssistSettings: {
        enabled: true,
        direct: { provider: 'Gemini', model: 'gemini-2.5-flash', apiKey: 'YOUR_DEVELOPMENT_KEY' }
    }
});
designer.appendTo('#workflowDesigner');
```

> **Warning:** A key used in Direct mode is exposed to everyone who uses the page. Use Direct mode only for development. Many providers also block direct browser calls through CORS.

## AI Assist events

| Event | Description |
|---|---|
| `aiAssistCompleted` | After AI Assist generates a workflow, validates it, and applies it to the canvas. Its `workflow` argument contains the applied workflow. |
| `aiAssistFailed` | When a request fails and won't be retried. Its `error` argument describes the failure, and the current workflow is left unchanged. |

```ts
import { WorkflowDesigner, WorkflowAIAssistCompletedEventArgs, WorkflowAIAssistFailedEventArgs } from '@syncfusion/ej2-workflow-designer';

const designer: WorkflowDesigner = new WorkflowDesigner({
    aiAssistSettings: { enabled: true, server: { url: 'https://api.mycompany.com/workflow-ai' } },
    aiAssistCompleted: (args: WorkflowAIAssistCompletedEventArgs) => {
        console.log('Generated workflow with', args.workflow.workflowSteps.length, 'steps');
    },
    aiAssistFailed: (args: WorkflowAIAssistFailedEventArgs) => {
        console.error('AI Assist failed:', args.error);
    }
});
designer.appendTo('#workflowDesigner');
```

## See also

* [Intercept requests](host-integration.md#intercept-requests)
* [Security considerations](security.md)
