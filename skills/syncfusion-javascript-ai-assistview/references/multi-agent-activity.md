# Multi-Agent Activity

The assistant can delegate work to sub-agents and show the progress of an agent run. This guide covers the `subAgents` property and the agent activity primitives.

**UG sources:** `ej2-javascript/ai-assistview/primitives/agent-activity.md` (run status, steps, pause, resume, stop, retry), `ej2-javascript/ai-assistview/primitives/agent-trace.md` (every operation of a run), `ej2-javascript/ai-assistview/primitives/agent-selector.md` (choosing an agent). The UG tree has no page that describes `subAgents` by name; that property is documented from the source.

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `subAgents` | `ProviderAgent[]` | `[]` | Agents the model can delegate tasks to (built-in `delegate_to_agent`). Their names and badges are added to `agents` for display. Replaces the provider `subAgents` option when set. |

---

## Events

| Event | Arguments | Fires when |
|---|---|---|
| `agentActivity` | `AssistEventArgs` | The activity of an agent run changes. |

---

## Basic Usage

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    subAgents: [
        { id: 'research', name: 'Research', description: 'Finds and summarises sources' }
    ]
});
aiAssistView.appendTo('#assistview');
```

---

## Behaviour and Edge Cases

- A delegated task is shown in the activity of the run. Use the Agent Activity primitive to show status, steps and controls in your own interface.
- An empty `subAgents` list (the default) means the model cannot delegate.

---

## Restrictions

- `subAgents` is used by providers that support sub-agents. Other providers do not delegate.
- The UG primitives (Agent Activity, Agent Trace) are standalone views. They do not change the AI AssistView by themselves.

---

## Best Practices

- Give each sub-agent a clear `name` and `description`, so the model picks the right one.
- Show the Agent Activity primitive for long runs, so users can pause, resume or stop them.

---

## Related

- [Agent Plan and Mode Settings](agent-plan-ask-modes.md)
- [Tool Activity Display](tool-activity-display.md)
