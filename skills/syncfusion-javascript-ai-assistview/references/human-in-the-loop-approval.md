# Human-in-the-Loop Approval

Approval lets the user stay in control while the assistant acts. Tool calls can wait for the user's decision, the user can edit tool arguments before approving, and the model can ask the user a clarifying question.

**UG source:** `ej2-javascript/ai-assistview/permission-modes.md` (Tool approval, Editing tool arguments, Clarifying questions).

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `enablePermissionMode` | `boolean` | `false` | Shows the permission button in the prompt input. |
| `allowToolArgumentEditing` | `boolean` | `true` | Lets users edit tool arguments before they approve a call. |
| `askUser` | `boolean` | `null` | Lets the model ask clarifying questions (`ask_user`). `null` uses the provider `askUser` option. |

---

## Events

| Event | Arguments | Fires when |
|---|---|---|
| `toolApproval` | `AssistEventArgs` | A tool approval decision is made. |
| `questionAnswered` | `AssistEventArgs` | The user answers or skips a clarifying question. Its payload holds `questionId`, `selected`, `labels`, `text` and `skipped`. |

---

## Basic Usage

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    enablePermissionMode: true,
    allowToolArgumentEditing: true,
    askUser: true,
    toolApproval: (args: any): void => {
        console.log('Tool approval decision', args);
    },
    questionAnswered: (args: any): void => {
        console.log('Question answered', args);
    }
});
aiAssistView.appendTo('#assistview');
```

---

## Behaviour and Edge Cases

- Tool approval is asked for tools whose permission is `ask`. The permission of each tool is set in the Skills & connectors view and takes effect before the permission mode.
- A permission mode (`auto`, `manual`, `bypass`) decides which tool effects run without asking. See [auto-bypass-modes.md](auto-bypass-modes.md).
- Setting `askUser` overrides the provider option. Leaving it `null` keeps the provider behaviour.

---

## Restrictions

- The approval flow depends on the provider. Providers that do not call tools never ask for approval.
- `enablePermissionMode` only shows the permission button; the mode itself is chosen by the user in that button.

---

## Best Practices

- Keep `allowToolArgumentEditing` as `true` for tools that write or delete data, so users can correct arguments before they run.
- Record `toolApproval` decisions in your application when you need an audit trail.
- Use `questionAnswered` to log the answers the assistant depends on.

---

## Related

- [Tool Activity Display](tool-activity-display.md) shows tool calls and their status.
- [Plans, Checkpoints and Tool Controls](plans-checkpoints-tool-controls.md) covers checkpoints restored after a change.
