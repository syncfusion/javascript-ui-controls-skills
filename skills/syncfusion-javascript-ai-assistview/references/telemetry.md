# Telemetry (Response Metrics)

## Table of Contents

- [Overview](#overview)
- [Showing Response Metrics](#showing-response-metrics)
- [Reporting Usage and Timing](#reporting-usage-and-timing)
- [Complete Example](#complete-example)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

The AI AssistView can show the response metrics under each response: the response duration and the token usage. The values come from your application. Pass them in the `details` argument of the `addPromptResponse` method, in the `usage` and `timing` fields.

Related: [Chain of Thoughts](chain-of-thoughts.md) describes the reasoning details of a response.

---

## Showing Response Metrics

The `showResponseMetrics` property controls whether the details are shown under each response. Set it to `false` to hide them.

| Property | Type | Default | Description |
|---|---|---|---|
| `showResponseMetrics` | `boolean` | `true` | Shows the response duration and token usage under each response. |

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    showResponseMetrics: false
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Reporting Usage and Timing

The `usage` field holds the token counts of the response:

| Field | Description |
|---|---|
| `inputTokens` | Input (prompt) tokens, including the cached ones. |
| `cachedInputTokens` | Part of `inputTokens` read from the provider's prompt cache. It is not added to `inputTokens`. |
| `outputTokens` | Tokens generated in the response. |
| `reasoningTokens` | Tokens used for reasoning by the model. |
| `toolCalls` | Number of tool calls made while generating the response. |
| `estimated` | `true` when the counts are estimates rather than values reported by the provider. |

The `timing` field holds the time of the response, in milliseconds:

| Field | Description |
|---|---|
| `durationMs` | Total time taken to generate the response. |
| `ttftMs` | Time to the first token. |
| `streamMs` | Time spent streaming the response. |
| `waitMs` | Time the response waited for the user, such as approvals, questions, plans, forms or actions. It is not included in the other values. |

---

## Complete Example

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';
import { enableRipple } from '@syncfusion/ej2-base';

enableRipple(true);

const aiAssistView: AIAssistView = new AIAssistView({
    promptPlaceholder: 'Type a message...',
    showResponseMetrics: true,
    promptRequest: () => {
        setTimeout(() => {
            const response: string = 'Response metrics show how long this answer took and how many tokens it used.';
            aiAssistView.addPromptResponse(response, true, {
                usage: { inputTokens: 120, cachedInputTokens: 0, outputTokens: 48, reasoningTokens: 0 },
                timing: { durationMs: 1250, ttftMs: 320, streamMs: 930 }
            });
        }, 1000);
    }
});

aiAssistView.appendTo('#aiAssistView');
```

---

## Default Behaviour

- `showResponseMetrics` is `true`.
- A response without `usage` and `timing` shows no metrics.

## Edge Cases

- `cachedInputTokens` is part of `inputTokens`; do not add it to the input count.
- `waitMs` is not included in `durationMs`, `ttftMs` or `streamMs`.
- Counts marked `estimated: true` are approximations.

## Restrictions

- The component does not measure usage; it shows only what the application passes.

## Best Practices

- Pass `usage` from the provider's response, and set `estimated` only when you computed the counts yourself.
- Send `timing` on the final `addPromptResponse` call of a streamed response.

## Summary

Use `showResponseMetrics` to show or hide the duration and token usage, and pass `usage` and `timing` in the `details` argument of `addPromptResponse`.
