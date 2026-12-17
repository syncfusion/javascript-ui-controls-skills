# Tool Call Primitive

## Table of Contents
- [Overview](#overview)
- [Creating the Primitive](#creating-the-primitive)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Differences from the User Guide](#differences-from-the-user-guide)
- [Summary](#summary)

This guide covers the Tool Call primitive, which shows one tool call made by an agent: the tool name, status, input, output, and any approval the user gave before it ran.

---

## Overview

`ToolCallPrimitive` is exported from `@syncfusion/ej2-interactive-chat` and extends `PrimitiveBase`. Use it to show a call next to the response it produced. For an action that needs approval before it runs, use the [Approval Card](approval-card.md). To show every call of a run, use the [Agent Trace](agent-trace.md).

---

## Creating the Primitive

```typescript
import { ToolCallPrimitive } from '@syncfusion/ej2-interactive-chat';

const call: ToolCallPrimitive = new ToolCallPrimitive({
    toolName: 'database_query',
    serverName: 'mcp-postgres',
    status: 'AwaitingApproval',
    input: { database: 'analytics', query: 'SELECT id, name FROM users LIMIT 3' },
    approval: { id: 'call-1', message: 'This tool runs a query on the production database.' },
    approvalResponse: (args: any): void => {
        call.setProperties({
            approval: { id: 'call-1', message: 'This tool runs a query on the production database.', approved: args.approved },
            status: args.approved ? 'Running' : 'Denied'
        });
    }
}, '#call');

call.destroy();
```

---

## Properties

Defined on `ToolCallPrimitive` in `src/primitives/tool-call/tool-call.ts`.

| Property | Type | Default | Description |
|---|---|---|---|
| `toolName` | `string` | `''` | Name of the tool. |
| `title` | `string` | `''` | Title shown for the call. |
| `status` | `ToolCallStatus` (`'Pending'`, `'AwaitingApproval'`, `'Responded'`, `'Running'`, `'Completed'`, `'Error'`, `'Denied'`, `'Cancelled'`) | `'Pending'` | Status of the call. |
| `input` | `object` | `null` | Input the tool received. |
| `output` | `object \| string \| number \| boolean` | `null` | Output the tool returned. |
| `errorText` | `string` | `''` | Error message of a failed call. |
| `approval` | `ToolCallApproval` | `{}` | The approval for the call. |
| `serverName` | `string` | `''` | Name of the server that provides the tool. |
| `untrusted` | `boolean` | `false` | Marks the tool as untrusted. |
| `resultSummary` | `string` | `''` | Short summary of the result. |
| `progress` | `number` | `null` | Progress of the call. |
| `progressText` | `string` | `''` | Text shown with the progress. |
| `startedAt` | `number` | `null` | Start time of the call. |
| `durationMs` | `number` | `null` | Duration of the call in milliseconds. |
| `expanded` | `boolean` | `false` | Whether the details are shown. |
| `expandOnApproval` | `boolean` | `true` | Expands the details when approval is requested. |
| `expandOnError` | `boolean` | `true` | Expands the details when the call fails. |
| `expandOnComplete` | `boolean` | `false` | Expands the details when the call completes. |
| `allowRetry` | `boolean` | `false` | Shows the retry button. |
| `allowCancel` | `boolean` | `false` | Shows the cancel button. |
| `redactionSettings` | `RedactionSettings` | `null` | Redacts the input and output before they are shown. |
| `showInput` / `showOutput` / `showApproval` / `showDuration` | `boolean` | `true` | Shows each part. |
| `toolIconCss` / `retryIconCss` / `cancelIconCss` | `string` | `''` | Icon CSS of the tool and buttons. |
| `statusIconCss` | `{ [status: string]: string }` | `null` | Icon CSS for each status. |
| `headerTemplate`, `inputTemplate`, `outputTemplate`, `errorTemplate`, `approvalTemplate`, `footerTemplate` | `string \| Function` | `null` | Templates of the matching areas. |

### Approval (`ToolCallApproval`)

| Field | Type | Default |
|---|---|---|
| `id`, `message`, `reason` | `string` | `''` |
| `approved` | `boolean` | `null` |

---

## Events

| Event | Arguments | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `approvalResponse` | `approved: boolean`, `approvalId`, `toolName`, `input`, `cancel` | Yes | The user accepts or rejects the call. The control does not change `status` or `approval`. |
| `retry` / `cancel` | `toolName`, `input`, `status: ToolCallStatus`, `cancel` | Yes | The user retries or cancels the call. |
| `expandedChange` | `expanded: boolean`, `cancel`, `isInteracted` | Yes | The details are expanded or collapsed. |
| `statusChange` | `previousStatus`, `status: ToolCallStatus` | No | The status changes. |

---

## Methods

| Method | Description |
|---|---|
| `expand()` / `collapse()` | Shows or hides the details. |
| `toggle()` | Switches between expanded and collapsed. |
| `destroy()` | Removes the primitive and its event handlers. |

---

## Templates

Each template receives `{ data, state, actions }`, where `data` is the redacted input or output. `approvalTemplate` gets `actions.accept()` and `actions.reject()`, which raise `approvalResponse`. `footerTemplate` gets `actions.retry()` and `actions.cancel()`, which raise their events. `headerTemplate` keeps the header button and its ARIA attributes.

---

## Default Behaviour

- `status` is `'Pending'` until the application sets it.
- The details expand when approval is requested or the call fails, and stay collapsed when it completes.
- Retry and Cancel are hidden (`allowRetry` and `allowCancel` are `false`).

---

## Edge Cases

- `approval.approved` stays `null` until the user responds.
- `approvalResponse` does not update the primitive. The application sets `approval` and `status`, as the example does.
- A cancelled event leaves the primitive state unchanged.

---

## Restrictions

- The primitive displays a call; it does not run the tool. The application runs the tool when `approvalResponse` reports `approved: true`.
- `redactionSettings` only hides what is shown. Do not pass credentials to the primitive.

---

## Best Practices

- Set `status` to `'AwaitingApproval'` while the user decides, then `'Running'` or `'Denied'`.
- Set `redactionSettings` when `input` or `output` may hold secrets or personal data.
- Use `statusChange` to update logs when the status changes.

---

## Differences from the User Guide

- The User Guide's `approval` fields (`id`, `message`, `approved`, `reason`) match the source.
- The User Guide does not list `redactionSettings`, the `show*` and `expandOn*` flags, or the icon properties. They are documented above from the source.

---

## Summary

- Create with `new ToolCallPrimitive(options, host)`; release with `destroy()`.
- Approval, retry and cancel events are cancelable; the application updates `status` and runs the tool.
