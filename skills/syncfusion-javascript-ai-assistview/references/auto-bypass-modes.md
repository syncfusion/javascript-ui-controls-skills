# Auto and Bypass Permission Modes

Permission modes decide which tool actions run without asking. The mode is chosen by the user from the permission button, which is shown when `enablePermissionMode` is `true`.

**UG sources:** `ej2-javascript/ai-assistview/permission-modes.md` (Permission mode, Permission for each connector tool). Related: `ej2-javascript/ai-assistview/primitives/approval-card.md`.

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `enablePermissionMode` | `boolean` | `false` | Shows the permission button at the right end of the message composer's toolbar. |

The mode values are `auto`, `manual` and `bypass` (the `PermissionMode` type). The labels are Auto, Manual and Bypass.

---

## Mode Table

| Mode | Runs without asking | Asks before |
|---|---|---|
| Auto | Read and write actions. | Destructive actions. |
| Manual | Read actions. | Write and destructive actions. |
| Bypass | Read, write and destructive actions. | Nothing. |

Each tool has one effect: `read`, `write` or `destructive`. The mode applies to the effect of each tool call.

---

## Basic Usage

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    enablePermissionMode: true
});
aiAssistView.appendTo('#assistview');
```

---

## Behaviour and Edge Cases

- A tool's own permission (set in the Skills & connectors view: connector default, allow, ask or block) takes effect before the permission mode.
- Tools discovered on an MCP server ask for approval until the user allows them.
- With `enablePermissionMode` set to `false`, the button is hidden and the permission mode is not shown.

---

## Restrictions

- Bypass runs destructive actions without asking. Do not enable it for applications where destructive tool calls need review.
- The mode is a per-session choice made by the user; the source does not expose a property that sets the mode in code.

---

## Best Practices

- Keep the default `manual` behaviour for new users; allow Auto or Bypass only when the tools are trusted.
- Set each tool's permission to `ask` or `block` for destructive tools, so the mode cannot override it.
- Combine with [human-in-the-loop-approval.md](human-in-the-loop-approval.md) for approval of individual calls.

---

## Related

- [Human-in-the-Loop Approval](human-in-the-loop-approval.md)
- [Plans, Checkpoints and Tool Controls](plans-checkpoints-tool-controls.md)
