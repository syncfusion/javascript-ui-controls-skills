# Chain of Thoughts (Reasoning)

## Table of Contents

- [Overview](#overview)
- [Showing Reasoning](#showing-reasoning)
- [Providing Reasoning](#providing-reasoning)
- [Reasoning Effort](#reasoning-effort)
- [Showing Tool Calls](#showing-tool-calls)
- [Complete Example](#complete-example)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

Reasoning models think through a question before they answer. The AI AssistView can show a summary of that reasoning above the answer, so users can follow how the answer was reached. The reasoning is part of the response: it is passed with `addPromptResponse` or stored in a `PromptModel` of the `prompts` collection.

Related: [Telemetry](telemetry.md) describes the duration and token usage shown under each response.

---

## Showing Reasoning

The `showReasoning` property specifies whether the model's reasoning summary is shown above the answer.

| Property | Type | Default | Description |
|---|---|---|---|
| `showReasoning` | `boolean` | `true` | Shows the reasoning summary above the answer. |

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    showReasoning: false
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Providing Reasoning

Each response can carry its reasoning in the `reasoning` field, which holds the reasoning summary as Markdown. The reasoning duration is given in milliseconds.

| Field | Where | Type | Description |
|---|---|---|---|
| `reasoning` | `PromptModel`, `details` argument of `addPromptResponse` | `string` | Reasoning summary as Markdown. |
| `reasoningDuration` | `PromptModel` | `number` | How long the model reasoned, in milliseconds. |
| `reasoningDurationMs` | `details` argument of `addPromptResponse` | `number` | How long the model reasoned, in milliseconds. |

When the duration is not set, the reasoning reads "Thought".

```typescript
import { AIAssistView, PromptRequestEventArgs } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    promptRequest: (args: PromptRequestEventArgs) => {
        setTimeout(() => {
            aiAssistView.addPromptResponse('Ship the bug fix first, then refactor behind tests.', true, {
                reasoning: '- The bug fix is small and blocks users.\n- A refactor carries more risk before the fix is verified.',
                reasoningDurationMs: 3200
            });
        }, 1000);
    }
});
aiAssistView.appendTo('#aiAssistView');
```

Reasoning can also be stored with a prompt in the `prompts` collection:

```typescript
const aiAssistView: AIAssistView = new AIAssistView({
    prompts: [
        {
            prompt: 'What should I do first?',
            response: 'Ship the bug fix first.',
            reasoning: '- The bug fix is small and blocks users.',
            reasoningDuration: 3200
        }
    ]
});
```

---

## Reasoning Effort

The `reasoningEffort` property sets how much effort reasoning models spend.

| Property | Type | Default | Description |
|---|---|---|---|
| `reasoningEffort` | `string` | `null` | One of `minimal`, `low`, `medium` or `high`. Overrides the provider option `reasoningEffort`; `null` uses the provider option. |

```typescript
const aiAssistView: AIAssistView = new AIAssistView({
    reasoningEffort: 'medium'
});
```

---

## Showing Tool Calls

Tool calls, such as web search or function calls, are shown as cards in the response when `showToolCalls` is `true`. Use it together with `showReasoning` to show both the reasoning and the actions that led to the answer.

| Property | Type | Default | Description |
|---|---|---|---|
| `showToolCalls` | `boolean` | `true` | Shows tool calls as cards in the response. |

---

## Complete Example

```typescript
import { AIAssistView, PromptRequestEventArgs } from '@syncfusion/ej2-interactive-chat';
import { enableRipple } from '@syncfusion/ej2-base';

enableRipple(true);

const aiAssistView: AIAssistView = new AIAssistView({
    promptPlaceholder: 'Type a message...',
    showReasoning: true,
    showToolCalls: true,
    reasoningEffort: 'medium',
    promptRequest: (args: PromptRequestEventArgs) => {
        setTimeout(() => {
            aiAssistView.addPromptResponse('Ship the bug fix first. Confirm the corrected behavior, then refactor behind tests.', true, {
                reasoning: '- The bug fix is small and blocks users.\n- A refactor carries more risk before the fix is verified.',
                reasoningDurationMs: 3200
            });
        }, 1000);
    }
});

aiAssistView.appendTo('#aiAssistView');
```

---

## Default Behaviour

- `showReasoning` and `showToolCalls` are `true`.
- A response without `reasoning` shows no reasoning block.
- `reasoningEffort` is `null`, so the provider option decides.

## Edge Cases

- `reasoning` is Markdown, so lists and emphasis are rendered.
- Without a duration, the reasoning reads "Thought" instead of showing a time.
- Setting `showReasoning` to `false` hides the summary, but the `reasoning` value stays in the response data.

## Restrictions

- `reasoningEffort` takes effect only with models that support reasoning.
- The reasoning is shown above the answer; it is not a separate view.

## Best Practices

- Keep the reasoning a short summary, not the full chain of thought of the model.
- Pass the measured duration so users see how long the model reasoned.
- Combine `showReasoning` and `showToolCalls` when users need to see the actions behind an answer.

## Summary

Use `showReasoning` to show the reasoning summary, pass it with `reasoning` and `reasoningDurationMs` in the `details` argument of `addPromptResponse`, and tune it with `reasoningEffort`. `showToolCalls` shows the tool calls beside it.
