# Tool Activity Display

Tool calls made by the assistant (web search, functions, MCP tools) are shown as cards in the response. This guide covers the properties that control that display.

**UG sources:** `ej2-javascript/ai-assistview/primitives/tool-call.md` (the Tool Call primitive), `ej2-javascript/ai-assistview/primitives/agent-trace.md` (every tool call of a run). The UG tree has no page named only for tool activity in AI AssistView; the properties below come from the source.

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `showToolCalls` | `boolean` | `true` | Shows tool calls (web search, functions) as cards in the response. |

---

## Events

| Event | Arguments | Fires when |
|---|---|---|
| `toolApproval` | `AssistEventArgs` | A tool call is approved or rejected. |

---

## Basic Usage

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    showToolCalls: true
});
aiAssistView.appendTo('#assistview');
```

---

## Behaviour and Edge Cases

- With `showToolCalls` set to `false`, tool cards are not rendered in the response. The tool calls still run.
- The Tool Call primitive is a standalone view. Use it when you need the tool card outside the AI AssistView.

---

## Restrictions

- `showToolCalls` only controls display. It does not block or approve a tool call. Use [human-in-the-loop-approval.md](human-in-the-loop-approval.md) for approval.

---

## Best Practices

- Keep `showToolCalls` as `true` when users need to see what the assistant did.
- Use the Agent Trace primitive to show every operation of a run in one place.

---

## Related

- [Human-in-the-Loop Approval](human-in-the-loop-approval.md)
- [Multi-Agent Activity](multi-agent-activity.md)
