# Budgets and Usage

## Table of Contents
- [Overview](#overview)
- [Setting Limits](#setting-limits)
- [Cost Calculation](#cost-calculation)
- [Budget Events](#budget-events)
- [Reading Conversation Usage](#reading-conversation-usage)
- [Showing Response Metrics](#showing-response-metrics)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

This guide covers token and cost limits on responses and conversations in the AI AssistView, and how usage is read.

---

## Overview

Budgets limit the tokens and cost that the assistant can use. They protect an application from long or expensive responses. Users see a warning when a limit is close, and the component blocks or stops work when a limit is reached.

---

## Setting Limits

The `budgetSettings` property sets the limits. A value of `0` means no limit.

| Property | Type | Default | Description |
|---|---|---|---|
| `maxResponseTokens` | `number` | `0` | Output plus reasoning tokens of one response. The response stops when it reaches this value. |
| `maxResponseCost` | `number` | `0` | Cost of one response. The response stops when it reaches this value. |
| `maxConversationTokens` | `number` | `0` | Tokens of a conversation. Sending is blocked when it reaches this value. |
| `maxConversationCost` | `number` | `0` | Cost of a conversation. Sending is blocked when it reaches this value. |
| `warnAt` | `number` | `0.8` | Share of a limit (0 to 1) at which a warning shows. |
| `currency` | `string` | `'$'` | Currency symbol shown with costs. |

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    budgetSettings: {
        maxResponseTokens: 2000,
        maxResponseCost: 0.05,
        maxConversationTokens: 50000,
        maxConversationCost: 2,
        warnAt: 0.8,
        currency: '$'
    }
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Cost Calculation

Costs need the `pricing` of the selected model, set in the `models` property. Without `pricing`, a cost limit is not enforced and the conversation cost is `null`.

```typescript
import { AIAssistView, ModelInfo } from '@syncfusion/ej2-interactive-chat';

let models: ModelInfo[] = [
    {
        id: 'model-a',
        name: 'Model A',
        pricing: { input: 3, output: 15 }
    }
];

let aiAssistView: AIAssistView = new AIAssistView({
    models: models,
    budgetSettings: { maxConversationCost: 2 }
});
aiAssistView.appendTo('#aiAssistView');
```

The `pricing` values are per million tokens.

---

## Budget Events

The `budgetExceeded` event fires when a token or cost limit is reached. It uses `AssistEventArgs`, and its `payload` has these fields.

| Field | Type | Description |
|---|---|---|
| `scope` | `string` | `'response'` or `'conversation'`. |
| `kind` | `string` | The limit that was reached: tokens or cost. |
| `used` | `number` | The amount used. |
| `limit` | `number` | The configured limit. |

```typescript
import { AIAssistView, AssistEventArgs } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    budgetSettings: { maxConversationCost: 2 },
    budgetExceeded: (args: AssistEventArgs): void => {
        console.log(args.payload.scope, args.payload.used, args.payload.limit);
    }
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Reading Conversation Usage

The `getConversationUsage` method returns the usage of the open conversation.

| Field | Type | Description |
|---|---|---|
| `inputTokens` | `number` | Input tokens. |
| `outputTokens` | `number` | Output tokens. |
| `totalTokens` | `number` | Input plus output tokens. |
| `cost` | `number` or `null` | Cost, or `null` when a model of the conversation has no pricing. |
| `responses` | `number` | Number of responses. |

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({});
aiAssistView.appendTo('#aiAssistView');

let usage = aiAssistView.getConversationUsage();
console.log(usage.totalTokens, usage.cost, usage.responses);
```

---

## Showing Response Metrics

The `showResponseMetrics` property shows the response duration and token usage under each response. It is `true` by default.

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    showResponseMetrics: false
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Edge Cases and Restrictions

- A limit of `0` is not enforced.
- A conversation limit that is reached blocks sending. A response limit stops the response.
- A cost limit needs `pricing` on the model. Without it, the cost of a conversation is `null`.
- `budgetExceeded` is raised for both response and conversation limits.

---

## Best Practices

- Set `warnAt` below `1` so users see the warning before a limit blocks them.
- Set cost limits only when every model you use has `pricing`.
- Read `getConversationUsage` after each response to show usage in your own UI.
- Log `budgetExceeded` so that you can tune the limits.

---

## Summary

**Key Concepts:**
- `budgetSettings` sets token and cost limits per response and per conversation; `0` means no limit
- `warnAt` (default `0.8`) sets the warning threshold; `currency` (default `$`) sets the symbol
- Cost needs `pricing` on the models
- `budgetExceeded` reports `scope`, `kind`, `used` and `limit`
- `getConversationUsage()` returns the usage of the open conversation
