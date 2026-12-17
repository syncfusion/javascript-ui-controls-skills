# Conversation History and Split View

## Table of Contents
- [Overview](#overview)
- [Showing the History Panel](#showing-the-history-panel)
- [Providing and Tracking Conversations](#providing-and-tracking-conversations)
- [Storage](#storage)
- [Managing Conversations](#managing-conversations)
- [Branching Conversations](#branching-conversations)
- [Split View](#split-view)
- [Events](#events)
- [Summary](#summary)

## Overview

The conversation history panel lists earlier conversations so users can start a new chat, return to a previous one, or search for it. Split view opens several conversations side by side in panes. Both features are configured on the `AIAssistView` component. Source: `src/ai-assistview/ai-assistview.ts`; UG page `ej2-javascript/ai-assistview/conversation-history.md`.

## Showing the History Panel

| Property | Type | Default | Description |
|---|---|---|---|
| `showConversationHistory` | `boolean` | `false` | Shows the history panel (new chat, search and conversation list). |

```ts
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    showConversationHistory: true
});
assistView.appendTo('#assistview');
```

## Providing and Tracking Conversations

| Property | Type | Default | Description |
|---|---|---|---|
| `conversationHistory` | `ConversationModel[]` | `[]` | Earlier conversations shown in the panel. |
| `activeConversationId` | `string` | `''` | Id of the open conversation. Updated when the user opens another one. |

```ts
import { AIAssistView, ConversationModel } from '@syncfusion/ej2-interactive-chat';

const history: ConversationModel[] = [
    { id: 'c1', title: 'Release notes', time: '2025-01-10' },
    { id: 'c2', title: 'Budget review', time: '2025-01-12', isPinned: true }
];
const assistView: AIAssistView = new AIAssistView({
    showConversationHistory: true,
    conversationHistory: history,
    activeConversationId: 'c1'
});
```

## Storage

| Property | Type | Default | Description |
|---|---|---|---|
| `conversationStorage` | `ConversationStorage \| string` | `'Auto'` | Where conversations are kept. `Memory` is cleared on reload, `LocalStorage` keeps them in this browser, `Auto` uses `LocalStorage`. |
| `persistenceAdapter` | `PersistenceAdapter` | `null` | Your own storage (for example IndexedDB or a server). It implements `loadThreads`, `saveThread`, `deleteThread`, `deleteAll`, `loadPreferences`, `savePreferences`, `loadDraft` and `saveDraft`. When set, `conversationStorage` is ignored. |

Temporary chats are never passed to `persistenceAdapter`.

```ts
import { AIAssistView, ConversationStorage } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    conversationStorage: ConversationStorage.Memory
});
```

## Managing Conversations

| Member | Signature | Description |
|---|---|---|
| `createConversation` | `createConversation(): string` | Starts a new conversation and returns its id. |
| `selectConversation` | `selectConversation(id: string): void` | Opens the conversation with that id. |
| `deleteConversation` | `deleteConversation(id: string): boolean` | Deletes one conversation. |
| `deleteAllConversations` | `deleteAllConversations(): void` | Deletes all conversations. |
| `exportConversation` | `exportConversation(format: string): string` | Exports the open conversation as `'md'` (Markdown) or `'json'`. Returns `''` for an empty conversation. |

| Property | Type | Default | Description |
|---|---|---|---|
| `allowConversationExport` | `boolean` | `true` | Lets users export a conversation as Markdown or JSON from the header. |
| `allowTemporaryChat` | `boolean` | `true` | Lets users start a temporary conversation that is not saved. |

```ts
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({});
assistView.appendTo('#assistview');
const newId: string = assistView.createConversation();
assistView.selectConversation(newId);
const markdown: string = assistView.exportConversation('md');
```

## Branching Conversations

| Property | Type | Default | Description |
|---|---|---|---|
| `allowConversationBranching` | `boolean` | `true` | Lets users branch a conversation into a new one ("Branch in new chat") and list its branches. |

| Member | Signature | Description |
|---|---|---|
| `forkConversation` | `forkConversation(messageId?: string): string` | Branches the open conversation and returns the new id. |
| `getBranches` | `getBranches(): BranchInfo[]` | Returns the branches of the open conversation. |

## Split View

Split view, which compares several open conversations side by side, is documented in [split-view.md](split-view.md).

## Events

| Event | Arguments | Fires when |
|---|---|---|
| `conversationChanged` | `ConversationEventArgs` (`action`, `conversationId`, `title`, `isPinned`, `isArchived`, `conversation`) | A conversation is created, selected, deleted, renamed, pinned or archived. `action` is `'created'`, `'selected'`, `'deleted'`, `'renamed'`, `'pinned'` or `'archived'`. |
| `conversationSave` | `ConversationEventArgs` | A conversation is saved. |
| `conversationsCleared` | `Object` | All conversations are cleared. |
| `conversationForked` | `ConversationEventArgs` | A conversation is branched into a new one. |
| `viewChange` | `ViewChangeEventArgs` (`activeView`, `previousActiveView`) | Another view is shown, including selecting a conversation from the history panel, starting a new chat, or changing `activeView`. |

```ts
import { AIAssistView, ConversationEventArgs } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    showConversationHistory: true,
    conversationChanged: (args: ConversationEventArgs): void => {
        if (args.action === 'deleted') {
            console.log('Deleted', args.conversationId);
        }
    }
});
```

## Default Behaviour

- The history panel is hidden and conversations are stored in `LocalStorage`.
- Export, temporary chat and branching are enabled.
- Split view is offered from the conversation menu when another conversation exists.

## Edge Cases

- `conversationStorage: 'Memory'` loses conversations on reload. Use `persistenceAdapter` to keep them across sessions.
- A temporary chat replaces the focused pane when split view is open. It is not saved and is not passed to `persistenceAdapter`.
- Empty conversations that were opened stay available in the history after their pane closes.

## Restrictions

- The pane limit of six cannot be changed through a property.

## Best Practices

- Set `activeConversationId` only to an id that exists in `conversationHistory`.
- Persist conversations in your own store with `persistenceAdapter` when they must survive a browser change.
- Listen to `conversationChanged` to sync a server-side list of conversations.

## Summary

Use `showConversationHistory` and `conversationHistory` to show the panel, `conversationStorage` or `persistenceAdapter` for storage, and the conversation methods and events to manage them. Split view needs no configuration beyond the history panel; it holds up to six panes.

Related: [methods-and-events.md](methods-and-events.md), [assist-view-configuration.md](assist-view-configuration.md), [custom-views.md](custom-views.md).
