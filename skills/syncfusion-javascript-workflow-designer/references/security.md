# Security Considerations in the TypeScript Workflow Designer

Workflows run in the user's browser and make real network calls. Review the following before using the designer in production.

## Credentials

* Don't put production secrets in client-side code or workflow files. Workflows are designed to save credential names, such as the **Auth Reference** of an API Request step, instead of secrets.
* Add authentication to API requests in your application: in the `beforeRequestSend` event, or in a backend the requests are routed through. See [Intercept requests](host-integration.md#intercept-requests).
* AI step keys and the values of credential headers are removed on export. Other settings, such as the fields of custom steps, are exported as entered. See [Values removed on export](import-export.md#values-removed-on-export).
* Values whose names look like secrets, such as `password`, `token`, or `apiKey`, are masked in the execution log.

### AI connection mode

`executionSettings.aiConnectionMode` sets how AI steps and AI Assist reach the AI provider.

| Value | Description |
|---|---|
| `'Server'` (default) | AI steps send requests to the backend set in their **Server URL** setting, and AI Assist uses its Server mode. Your backend calls the provider and keeps the key. Use in production. |
| `'Direct'` | AI steps show the **Provider**, **Model**, and **API Key** settings, and AI Assist uses its Direct mode. The browser calls the provider with the key, so anyone who uses the page can read it. Development only. |

```ts
const designer: WorkflowDesigner = new WorkflowDesigner({
    executionSettings: { aiConnectionMode: 'Server' }
});
designer.appendTo('#workflowDesigner');
```

## Network requests

* API Request steps send requests with the Fetch API option `credentials: 'omit'`, so the browser never adds the page's cookies or HTTP authentication, and an imported or shared workflow can't act as the signed-in user. Headers you configure explicitly, such as `Authorization`, are still sent.
* Use `beforeRequestSend` as your policy point to allow only known hosts, route requests through a proxy, or block requests.
* Target servers must allow CORS from your page.

## Imported workflows

A workflow file can contain API Request steps that call any URL. Treat workflow files from unknown sources as untrusted, restrict hosts in `beforeRequestSend`, and review a workflow before you run it.

## Rendering

* Sticky-note Markdown is HTML-escaped before it's displayed.
* Expressions can't call functions or reach prototypes or global objects.
* Content returned by a [step template](step-templates.md) is inserted as you provide it. Escape step names and settings before adding them to an HTML string.
