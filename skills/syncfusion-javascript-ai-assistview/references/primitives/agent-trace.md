# Agent Trace Primitive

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

This guide covers the Agent Trace primitive, which shows the operations of an agent run as a tree of spans. Each span records a step such as a model call, a tool call or a handoff, with its status, timing, tokens and cost.

---

## Overview

`AgentTracePrimitive` is exported from `@syncfusion/ej2-interactive-chat` and extends `PrimitiveBase`. Use it when developers or reviewers need to inspect how a run reached its result, for example to find a failed span. To show a run's progress to end users, use the [Agent Activity](agent-activity.md) primitive.

---

## Creating the Primitive

```typescript
import { AgentTracePrimitive } from '@syncfusion/ej2-interactive-chat';

const trace: AgentTracePrimitive = new AgentTracePrimitive({
    traceId: 'support-1',
    title: 'Support agent run',
    spans: [
        { id: 'run', name: 'Support agent', kind: 'Agent', agentName: 'Support', startTime: 0, endTime: 9200, status: 'Completed' },
        { id: 'plan', parentId: 'run', name: 'ChatCompletion', kind: 'Model', model: 'gpt-4o', provider: 'openai', startTime: 40, endTime: 1100,
            inputTokens: 812, outputTokens: 164, cost: 0.0042, output: { content: 'I will look the order up.' } },
        { id: 'lookup', parentId: 'run', name: 'lookup_order', kind: 'Tool', startTime: 1950, endTime: 3100,
            input: { orderId: 1042 }, output: { status: 'delayed', carrier: 'DHL' } },
        { id: 'reply', parentId: 'run', name: 'ChatCompletion', kind: 'Model', model: 'gpt-4o-mini', provider: 'openai', startTime: 6450,
            endTime: 9000, inputTokens: 1200, outputTokens: 310, cost: 0.0031, output: { content: 'Your order is delayed.' } }
    ]
}, '#trace');

trace.destroy();
```

---

## Properties

Defined on `AgentTracePrimitive` in `src/primitives/agent-trace/agent-trace.ts`.

| Property | Type | Default | Description |
|---|---|---|---|
| `traceId` | `string` | `''` | Id of the trace. |
| `title` | `string` | `''` | Title shown above the trace. |
| `spans` | `AgentTraceSpan[]` | `[]` | Spans of the trace. A child refers to its parent through `parentId`. |
| `selectedSpanId` | `string` | `''` | Id of the selected span. |
| `expandedSpanIds` | `string[]` | `null` | Ids of the expanded spans. |
| `kindFilter` | `AgentTraceSpanKind[]` | `null` | Span kinds shown. |
| `statusFilter` | `ExecutionStatus[]` | `null` | Span statuses shown. |
| `live` | `boolean` | `false` | The trace is updated while the run continues. |
| `followLive` | `boolean` | `true` | Scrolls to the newest span while `live` is `true`. |
| `loading` | `boolean` | `false` | Shows the loading state. |
| `currency` | `string` | `'USD'` | Currency shown with costs. |
| `virtualizationThreshold` | `number` | `200` | Span count from which the list is virtualised. |
| `redactionSettings` | `RedactionSettings` | `null` | Redacts span inputs and outputs. |
| `showHeader` / `showToolbar` / `showTimeline` / `showDetail` / `showTokens` / `showCost` | `boolean` | `true` | Shows each part. |
| `expanded` | `boolean` | `true` | Whether the tree is expanded. |
| `kindIconCss` / `statusIconCss` | `{ [key: string]: string }` | `null` | Icon CSS for span kinds and statuses. |
| `expandIconCss` | `string` | `''` | Icon CSS of the expand control. |
| `headerTemplate`, `spanTemplate`, `detailTemplate`, `emptyTemplate` | `string \| Function` | `null` | Templates of the matching areas. |

### Span (`AgentTraceSpan`)

| Field | Type | Default |
|---|---|---|
| `id`, `parentId`, `name`, `errorText`, `model`, `provider`, `agentName`, `targetAgentName`, `approvedBy` | `string` | `''` |
| `kind` | `AgentTraceSpanKind` (`'Model'`, `'Tool'`, `'Retrieval'`, `'Handoff'`, `'Approval'`, `'Agent'`, `'Custom'`) | `'Custom'` |
| `status` | `ExecutionStatus` | `'Completed'` |
| `startTime`, `endTime`, `inputTokens`, `outputTokens`, `cost` | `number` | `null` |
| `input`, `output` | `object \| string` | `null` |
| `approval` | `ApprovalState` | `null` |
| `attributes` | `object` | `null` |

---

## Events

| Event | Arguments | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `spanSelect` | `traceId`, `span: AgentTraceSpan`, `previousSpanId`, `isInteracted`, `cancel` | Yes | The user selects a span. |
| `spanExpand` | `traceId`, `spanId`, `expanded`, `expandedSpanIds: string[]`, `isInteracted`, `cancel` | Yes | A span is expanded or collapsed. |
| `filterChange` | `traceId`, `kindFilter`, `statusFilter`, `cancel` | Yes | The kind or status filter changes. |
| `traceStatusChange` | `traceId`, `previousStatus`, `status` (`ExecutionStatus`) | No | The status of the trace changes. |

---

## Methods

| Method | Description |
|---|---|
| `upsertSpans(spans)` | Adds spans, or updates spans with the same `id`. |
| `selectSpan(id)` | Selects the span with that `id`. |
| `expandAll()` / `collapseAll()` | Expands or collapses all spans. |
| `nextError()` | Moves the selection to the next span with an error. |
| `scrollToSpan(id)` | Scrolls the span with that `id` into view. |
| `destroy()` | Removes the primitive and its event handlers. |

---

## Templates

Each template receives `{ data, state, actions }`. `spanTemplate` renders each span; `detailTemplate` renders the detail of the selected span; `emptyTemplate` renders when there are no spans.

---

## Default Behaviour

- Spans are shown expanded, and all parts of the trace are visible.
- A trace with more than 200 spans is virtualised.
- `live` is `false`, so the trace does not follow new spans.

---

## Edge Cases

- A cancelled `spanSelect` or `spanExpand` leaves the selection or expansion unchanged.
- `upsertSpans` with an existing `id` replaces that span's data; the tree keeps its position.
- A span whose `parentId` does not match any span is not placed under a parent.
- `nextError()` does nothing when no span has an error.

---

## Restrictions

- The trace reads the spans it is given. It does not collect spans from a run; the application supplies them.
- `redactionSettings` only hides what is shown. Do not send credentials as span input or output.

---

## Best Practices

- Pass `parentId` for every child span so the tree is shown correctly.
- Set `live` to `true` and call `upsertSpans` as the run continues.
- Set `redactionSettings` when inputs or outputs may hold personal data.
- Use `nextError()` to find failures in a long trace.

---

## Differences from the User Guide

- The User Guide's property table lists `expandedSpanIds`, `kindFilter`, `statusFilter`, `selectedSpanId`, `live`, `loading`, `currency` and the icon properties. The source also defines `followLive`, `virtualizationThreshold`, `redactionSettings`, the `show*` flags and `expanded`, which are documented above.
- The User Guide's event table omits the `cancel` argument of `spanSelect`, `spanExpand` and `filterChange`; the source makes them cancelable.

---

## Summary

- Create with `new AgentTracePrimitive(options, host)`; release with `destroy()`.
- The spans are supplied by the application, and `upsertSpans` updates them while the run continues.
