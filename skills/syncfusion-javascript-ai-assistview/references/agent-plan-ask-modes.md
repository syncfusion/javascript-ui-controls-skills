# Agent, Plan and Ask Modes

Agent modes let the user choose how the assistant handles a prompt. The built-in modes are `Ask`, `Plan` and `Agent`. Plans let the model keep a step list for multi-step work.

**UG source:** `ej2-javascript/ai-assistview/agent-and-model-settings.md` (Agent modes, Agent plans).

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `agentModeSettings` | `AgentModeSettingsModel` | see below | Mode settings. Its `enable` option shows the mode button, its `selectedMode` option holds the selected mode, and its `customAgents` option adds custom agents. |
| `planning` | `boolean \| { approval?: boolean }` | `null` | Turns on the plan function (`update_plan`). `{ approval: true }` makes the assistant wait until the user approves the first plan. `null` uses the provider `planning` option. |
| `showPlanProgress` | `boolean` | `true` | Keeps the progress of the current plan visible above the prompt input. |

`agentModeSettings.selectedMode` accepts an `InteractionMode` value (`Ask`, `Plan`, `Agent`) or the name of a custom agent. Names match without regard to case. The default is `InteractionMode.Agent`.

---

## Events

| Event | Arguments | Fires when |
|---|---|---|
| `agentModeChange` | `AssistEventArgs` | The selected mode changes. |
| `planChanged` | `AssistEventArgs` | A plan is created, updated, approved, edited or rejected. Its `eventName` is `planUpdated` or `planDecision`. |

---

## Basic Usage

```typescript
import { AIAssistView, InteractionMode } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    agentModeSettings: {
        enable: true,
        selectedMode: InteractionMode.Plan,
        customAgents: [
            {
                id: 'reviewer',
                name: 'Reviewer',
                description: 'Reviews text before it is sent',
                tools: [],
                instructions: 'Check the text for clarity.'
            }
        ]
    },
    planning: { approval: true },
    showPlanProgress: true
});
aiAssistView.appendTo('#assistview');
```

---

## Behaviour and Edge Cases

- When `agentModeSettings.enable` is `false`, the mode button is hidden and the assistant stays in its default behaviour. The plan function stays available in the Agent and Plan modes.
- A custom agent named `Agent`, `Ask` or `Plan` replaces that built-in item.
- An agent `id` is not accepted by `selectedMode`; use the name.

---

## Restrictions

- Custom agent `tools` lists tool ids. An empty list means the agent has no tools.
- Plan approval depends on the provider's plan support.

---

## Best Practices

- Use `Ask` for questions that do not change anything, and `Agent` when the assistant should act.
- Set `planning: { approval: true }` when users should review the plan before the first step runs.
- Listen to `planChanged` to store plan decisions.

---

## Related

- [Human-in-the-Loop Approval](human-in-the-loop-approval.md)
- [Multi-Agent Activity](multi-agent-activity.md)
