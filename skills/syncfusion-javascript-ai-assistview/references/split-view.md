# Multiple-Chat Split View

## Table of Contents

- [Overview](#overview)
- [Opening a Conversation in a Pane](#opening-a-conversation-in-a-pane)
- [Pane Limit](#pane-limit)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

Split view arranges several open conversations in panes so they can be compared. A single conversation uses the normal layout; the split grid appears when a second pane is opened. Each pane has its own header, prompt input and responses.

Split view has no property of its own. It works with the conversation history panel, so enable that first with `showConversationHistory: true` (see [conversation-history.md](conversation-history.md)). Source: `src/ai-assistview/ai-assistview.ts` and `src/ai-assistview/views/shell.ts`; UG page `ej2-javascript/ai-assistview/conversation-history.md`.

```ts
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    showConversationHistory: true,
    conversationHistory: [
        { id: 'c1', title: 'Sales report', prompts: [] },
        { id: 'c2', title: 'Support tickets', prompts: [] }
    ],
    activeConversationId: 'c1'
});
assistView.appendTo('#assistview');
```

## Opening a Conversation in a Pane

- Users open a conversation in a pane from the conversation menu ("Split view") or by dragging it from the history panel onto the chat area. The drag handler is on the history list in the source.
- The menu item is offered only when another conversation exists and the pane limit has not been reached.
- A conversation that is already open in a pane cannot be opened in another pane.

## Pane Limit

- The limit is six panes, arranged in rows. The limit is internal: the runtime state `maxPanes` is set to `6` and is not exposed as a component property.
- When six panes are open, the split action is unavailable. Trying to split shows the toast "Split view is full".

## Events

Split view has no dedicated event. Pane changes are reported through the conversation and view events:

| Event | Arguments | Fires when |
|---|---|---|
| `conversationChanged` | `ConversationEventArgs` (`action`, `conversationId`, `title`, `isPinned`, `isArchived`, `conversation`) | A conversation is selected, created or changed. Selecting a conversation in a pane uses `action: 'selected'`. |
| `viewChange` | `ViewChangeEventArgs` (`activeView`, `previousActiveView`) | Another view is shown, including selecting a conversation from the history panel. |

```ts
import { AIAssistView, ConversationEventArgs } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    showConversationHistory: true,
    conversationChanged: (args: ConversationEventArgs): void => {
        console.log(args.action, args.conversationId);
    }
});
```

## Default Behaviour

- Split view is off until a second conversation is opened in a pane. A single conversation shows the normal layout.
- Each pane keeps its own prompt input and responses.

## Edge Cases

- A temporary chat replaces the focused pane when split view is open. It is not saved and is not passed to `persistenceAdapter`.
- Empty conversations that were opened stay in the history after their pane closes.

## Restrictions

- The pane limit of six cannot be changed through a property.
- Split view needs `showConversationHistory: true`; the history panel is the only entry point besides the conversation menu.

## Best Practices

- Set `activeConversationId` only to an id that exists in `conversationHistory`.
- Keep the number of conversations you preload small; the history panel lists all of them.
- Use `conversationChanged` to keep a server-side list of conversations in step with panes.

## Summary

Split view compares up to six conversations side by side. Enable `showConversationHistory`, open a conversation in a pane from the menu or by dragging it, and listen to `conversationChanged` and `viewChange` to follow pane changes.
