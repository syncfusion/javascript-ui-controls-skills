# Plans, Checkpoints and Tool Controls

Checkpoints are restore points saved during a conversation. Users choose Restore to bring back the state recorded at that point. This guide also covers the review events for proposed changes.

**UG sources:** `ej2-javascript/ai-assistview/checkpoints.md` (showing, restoring and reviewing checkpoints), `ej2-javascript/ai-assistview/agent-and-model-settings.md` (agent plans), `ej2-javascript/ai-assistview/primitives/approval-card.md` (reviewing proposed changes).

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `showCheckpoints` | `boolean` | `false` | Shows checkpoints in responses with a Restore action. |
| `showPlanProgress` | `boolean` | `true` | Keeps the progress of the current plan visible above the prompt input. |

---

## Methods

| Method | Returns | Description |
|---|---|---|
| `restoreCheckpoint(checkpointId)` | `Promise<boolean>` | Restores a checkpoint by id. Resolves to `true` when restored, and `false` when no checkpoint has that id. |

---

## Events

| Event | Arguments | Fires when |
|---|---|---|
| `checkpointRestore` | `CheckpointRestoreEventArgs` | Before a checkpoint is restored. Set `cancel` to keep the current state. |
| `diffDecision` | `AssistEventArgs` | The user accepts or rejects a proposed change. Payload: `messageId`, `diffId`, `accepted`, `path`. |
| `planChanged` | `AssistEventArgs` | A plan is created, updated, approved, edited or rejected. |

---

## Basic Usage

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    showCheckpoints: true,
    showPlanProgress: true,
    checkpointRestore: (args: any): void => {
        // Undo your own changes here; set args.cancel to keep the current state.
        console.log('Restoring checkpoint', args);
    },
    diffDecision: (args: any): void => {
        console.log('Diff decision', args);
    }
});
aiAssistView.appendTo('#assistview');

aiAssistView.restoreCheckpoint('checkpoint-id').then((restored: boolean): void => {
    console.log('Restored:', restored);
});
```

---

## Behaviour and Edge Cases

- `restoreCheckpoint` looks for the checkpoint in the messages of the active thread. A checkpoint id from another thread resolves to `false`.
- Undo can be done in the `checkpointRestore` handler or in the provider's `restoreCheckpoint`.

---

## Restrictions

- Checkpoints are only shown when `showCheckpoints` is `true`.
- Plan progress is only shown when a plan exists.

---

## Best Practices

- Create a checkpoint before the assistant edits a document, so the user can undo the change.
- Use `diffDecision` to record accepted and rejected changes.

---

## Related

- [Human-in-the-Loop Approval](human-in-the-loop-approval.md)
- [Agent, Plan and Ask Modes](agent-plan-ask-modes.md)
