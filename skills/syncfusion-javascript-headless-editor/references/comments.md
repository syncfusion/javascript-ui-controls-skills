# Comments

The `commentsExtension` registers the `commentThread` mark and a block-level `commentThreads` attribute that anchor comment threads to text or to nodes, and manages threads, replies, status and persistence.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Mark and attribute](#mark-and-attribute)
- [Configure comments options](#configure-comments-options)
- [Commands](#commands)
- [Storage queries](#storage-queries)
- [Events](#events)
- [Persistence providers](#persistence-providers)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [API references](#api-references)
  - [CommentsOptions](#commentsoptions)
  - [CommentUser](#commentuser)
  - [CommentOrphanPolicy](#commentorphanpolicy)
  - [CommentsStorage](#commentsstorage)
  - [CommentThread](#commentthread)
  - [CommentMessage](#commentmessage)
  - [CommentContent](#commentcontent)
  - [ThreadAnchor](#threadanchor)
  - [Command payloads](#command-payloads)
  - [Event payloads](#event-payloads)
  - [CommentProvider](#commentprovider)
  - [Provider options](#provider-options)

## Register the extension

The extension is not part of `basicExtensions`; register it explicitly.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, commentsExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, commentsExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

Without a `provider`, comments live in the editor for the session and are not persisted.

## Mark and attribute

| Name | Description |
|------|-------------|
| `commentThread` mark | Anchors a thread to a text range. Carries the thread id. |
| `commentThreads` attribute | Anchors a thread to a node that cannot hold a text highlight (images, code blocks, rules, line breaks). Allowed on every node by default. |

## Configure comments options

All options are optional:

| Option | Description | Default |
|--------|-------------|---------|
| `documentId` | Logical document id used by the persistence layer. | `'default'` |
| `user` | Identity of the local user. | `{ id: 'anonymous', name: 'Anonymous' }` |
| `provider` | A `CommentProvider` that persists threads. | none (session only) |
| `shortcut` | Keyboard shortcut that raises `commentShortcutPressed`. An empty string disables it. | `''` |
| `orphanPolicy` | What happens to a thread when an edit removes its anchor: `'keep'`, `'resolve'` or `'delete'`. | `'delete'` |
| `canPerform` | Permission hook `(action, actor) => boolean`. Return `false` to refuse `'create'`, `'edit'`, `'delete'`, `'resolve'` or `'reopen'`. A read-only editor does not block comment commands by itself. | none |
| `onThreadsChanged` | Called after any comment state change. | none |
| `onSyncStateChanged` | Called when the synchronization state changes. | none |
| `onShortcutPressed` | Called when `shortcut` is pressed. | none |
| `onBeforeThreadDelete` | Called before a thread is deleted. Set `event.cancel = true` to stop it. | none |

```ts
import { HeadlessEditor, basicExtensions, commentsExtension, IndexedDbCommentProvider } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        commentsExtension.configure({
            documentId: 'doc-1',
            user: { id: 'u1', name: 'Alice', color: '#d13438' },
            provider: new IndexedDbCommentProvider(),
            orphanPolicy: 'resolve',
            canPerform: (action, actor) => action !== 'delete' || actor.id === 'u1',
            onBeforeThreadDelete: (payload, event) => {
                event.cancel = payload.deleteReason === 'user' && !confirm('Delete thread?');
            }
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

| Command | Description |
|---------|-------------|
| `createThread({ content })` | Adds the `commentThread` mark to the current selection (or the block attribute for a node selection) and creates a thread with `content` as its first message. Undoable. |
| `createComment({ threadId, content })` | Adds a reply to a thread. |
| `updateComment({ threadId, messageId, content })` | Edits a message. |
| `removeComment({ threadId, messageId })` | Deletes a message. |
| `resolveThread({ id })` | Marks a thread as resolved. |
| `reopenThread({ id })` | Reopens a resolved thread. |
| `deleteThread({ id })` | Deletes a thread and removes its anchors. Raises `beforeCommentThreadDelete` first. |
| `selectThread({ id, setSelection? })` | Makes a thread active. With `setSelection: true`, moves the editor selection to its first anchor. |
| `unselectThread()` | Clears the active thread. |

```ts
editor.commands.createThread({ content: { format: 'text', value: 'Please check this.' } });

const threadId: string = editor.storage.comments.getThreads()[0].thread.id;
editor.commands.createComment({ threadId, content: { format: 'text', value: 'Done.' } });
editor.commands.resolveThread({ id: threadId });
editor.commands.selectThread({ id: threadId, setSelection: true });
```

Commands return `false` from `canExecute` when `canPerform` refuses the action.

## Storage queries

`editor.storage.comments` is read-only:

```ts
const threads = editor.storage.comments.getThreads();       // newest first
const activeId = editor.storage.comments.getActiveThreadId(); // string | null
const me = editor.storage.comments.getCurrentUser();
```

## Events

Subscribe with `editor.on(name, handler)` or use the matching option callback.

| Event | Option callback | Payload |
|-------|-----------------|---------|
| `commentThreadsChanged` | `onThreadsChanged` | `CommentThreadsChangedPayload` |
| `commentSyncStateChanged` | `onSyncStateChanged` | `CommentSyncStatePayload` |
| `commentShortcutPressed` | `onShortcutPressed` | `CommentShortcutPayload` |
| `beforeCommentThreadDelete` | `onBeforeThreadDelete` | `CommentBeforeDeletePayload` |

The event name constants `COMMENT_THREADS_CHANGED`, `COMMENT_SYNC_STATE_CHANGED`, `COMMENT_SHORTCUT_PRESSED` and `BEFORE_COMMENT_THREAD_DELETE` are exported.

```ts
editor.on('commentThreadsChanged', (payload) => {
    renderPanel(payload.threads, payload.activeThreadId);
});
```

## Persistence providers

| Provider | Use it for |
|----------|------------|
| `IndexedDbCommentProvider(databaseName?)` | Threads that survive a reload in one browser. Database name defaults to `'ej2-headless-comments'`. |
| `RemoteCommentProvider({ baseUrl, headers?, fetchImpl? })` | A REST backend. `headers` may be an object or a function called per request. |
| `OfflineQueueProvider({ remote, onSync? })` | Wraps a remote provider; queues mutations while offline and replays them. |

```ts
import { commentsExtension, RemoteCommentProvider, OfflineQueueProvider } from '@syncfusion/ej2-headless-editor';

commentsExtension.configure({
    provider: new OfflineQueueProvider({
        remote: new RemoteCommentProvider({ baseUrl: '/api/comments', headers: () => ({ Authorization: token }) }),
        onSync: (state) => console.log(state.sent, state.pending)
    })
});
```

For real-time shared comments see [collaboration.md](collaboration.md) (`comments: true`).

## Keyboard shortcut

No default shortcut. Set the `shortcut` option; pressing it raises `commentShortcutPressed` (and `onShortcutPressed`) so the host can open its comment UI.

## Input rules

None.

## API references

This section documents the comments-related public API surface.

### CommentsOptions

`CommentsOptions` — options for the Comments extension. See [Configure comments options](#configure-comments-options) for the defaults.

| Property | Type | Description |
|----------|------|-------------|
| `documentId` | `string` | Logical document id used by the persistence layer. |
| `user` | `CommentUser` | Identity of the local user. |
| `provider` | `CommentProvider` | Persistence provider. |
| `shortcut` | `string` | Shortcut that raises `commentShortcutPressed`. |
| `orphanPolicy` | `CommentOrphanPolicy` | Behaviour when an edit removes an anchor. |
| `canPerform` | `(action: 'create' \| 'edit' \| 'delete' \| 'resolve' \| 'reopen', actor: { id: string }) => boolean` | Permission hook. |
| `onThreadsChanged` | `(payload: CommentThreadsChangedPayload) => void` | Threads-changed callback. |
| `onSyncStateChanged` | `(payload: CommentSyncStatePayload) => void` | Sync-state callback. |
| `onShortcutPressed` | `(payload: CommentShortcutPayload) => void` | Shortcut callback. |
| `onBeforeThreadDelete` | `(payload: CommentBeforeDeletePayload, event: { cancel: boolean }) => void` | Cancelable delete callback. |

### CommentUser

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Stable user identifier used for ownership and permission checks. |
| `name` | `string` | Display name. |
| `avatarUrl` | `string` | Optional avatar image URL. |
| `color` | `string` | Optional color used to render the user. |

### CommentOrphanPolicy

`CommentOrphanPolicy` — orphan handling when an edit removes a thread anchor.

Enum values: `keep`, `resolve`, `delete`.

### CommentsStorage

| Member | Type | Description |
|--------|------|-------------|
| `getThreads()` | `readonly StoredThread[]` | Every visible thread (open and resolved), newest first. |
| `getActiveThreadId()` | `string \| null` | Id of the selected thread. |
| `getCurrentUser()` | `CommentUser \| undefined` | The configured local user. |

`StoredThread` is `{ thread: CommentThread, anchor: ThreadAnchor | null }`.

### CommentThread

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Thread id. |
| `documentId` | `string` | Owning document id. |
| `anchorKind` | `'content'` | Anchor kind. |
| `quote` | `string` | Optional quoted text. |
| `status` | `ThreadStatus` | `'open'` or `'resolved'`. |
| `resolvedBy` / `resolvedAt` | `CommentAuthor` / `string` | Who resolved it and when (ISO). |
| `createdBy` | `CommentAuthor` | Thread author. |
| `createdAt` / `updatedAt` / `deletedAt` | `string` | ISO timestamps. |
| `messages` | `readonly CommentMessage[]` | Root comment and replies. |
| `version` | `number` | Version used for optimistic updates. |
| `data` | `Record<string, unknown>` | Optional host data. |

`CommentAuthor` has `id`, `name`, optional `avatarUrl` and `color`.

### CommentMessage

| Property | Type | Description |
|----------|------|-------------|
| `id` / `threadId` | `string` | Message and thread ids. |
| `author` | `CommentAuthor` | Message author. |
| `content` | `CommentContent` | Message body. |
| `createdAt` / `updatedAt` / `deletedAt` | `string` | ISO timestamps (`updatedAt`, `deletedAt` optional). |
| `data` | `Record<string, unknown>` | Optional host data. |

### CommentContent

| Property | Type | Description |
|----------|------|-------------|
| `format` | `CommentContentFormat` | `'text'` or `'html'`. |
| `value` | `string` | The content. |

### ThreadAnchor

| Property | Type | Description |
|----------|------|-------------|
| `threadId` | `string` | Thread id. |
| `kind` | `'content' \| 'document'` | Anchor kind. |
| `segments` | `readonly AnchorSegment[]` | `{ kind: 'inline', from, to }` or `{ kind: 'block', pos, nodeType }`. |
| `quote` | `string` | Optional quoted text. |
| `state` | `AnchorState` | `'attached'`, `'orphaned'`, `'undone'`, `'dangling'` or `'pending'`. |

### Command payloads

| Type | Fields |
|------|--------|
| `SetThreadPayload` | `content: CommentContent` |
| `CreateCommentPayload` | `threadId: string`, `content: CommentContent` |
| `UpdateCommentPayload` | `threadId: string`, `messageId: string`, `content: CommentContent` |
| `RemoveCommentPayload` | `threadId: string`, `messageId: string` |
| `ResolveThreadPayload` | `id: string` (used by `resolveThread`, `reopenThread`, `deleteThread`) |
| `SelectThreadPayload` | `id: string`, `setSelection?: boolean` |

### Event payloads

| Type | Fields |
|------|--------|
| `CommentThreadsChangedPayload` | `threads`, `activeThreadId`, `action: CommentAction`, `threadId?`, `messageId?`, `changes: CommentChange[]` |
| `CommentSyncStatePayload` | `status`, `previousState`, `currentState` (`CommentSyncStatus`), `reason: CommentSyncReason`, `threadId?`, `error?` |
| `CommentShortcutPayload` | `source: 'shortcut'`, `shortcut`, `selection: { from, to, empty }`, `activeThreadId` |
| `CommentBeforeDeletePayload` | `threadId`, `thread?`, `deleteReason: CommentDeleteReason` |

`CommentChange` is `{ action, threadId, messageId? }`.

Enum values:

* `CommentAction`: `threadCreated`, `threadUpdated`, `threadDeleted`, `threadRestored`, `threadResolved`, `threadReopened`, `threadSelected`, `threadsLoaded`, `replyCreated`, `replyUpdated`, `replyDeleted`
* `CommentSyncStatus`: `idle`, `loading`, `ready`, `error`
* `CommentSyncReason`: `load`, `loadFailed`, `providerError`, `providerRecovered`
* `CommentDeleteReason`: `user`, `orphanPolicy`

### CommentProvider

Implement this interface to persist threads in your own backend. Members marked optional can be omitted.

| Member | Description |
|--------|-------------|
| `id` | Provider id. |
| `capabilities?` | `{ realtime: boolean, offline: boolean }`. |
| `connect?(context)` / `disconnect?()` | Lifecycle. `context` is `{ documentId, user? }`. |
| `loadThreads(documentId)` | Returns the stored threads. |
| `createThread(thread)` / `updateThread(thread, baseVersion?)` | Create or update a thread. |
| `deleteThread(threadId)` / `purgeThread(threadId)` | Delete or permanently remove a thread. |
| `createComment?` / `updateComment?` / `deleteComment?` | Optional per-message operations. |
| `subscribe(listener)` | Registers a change listener and returns an unsubscribe function. Changes are `{ type: 'threadUpserted', thread }` or `{ type: 'threadDeleted', threadId }`. |

### Provider options

| Type | Property | Type | Description |
|------|----------|------|-------------|
| `RemoteCommentProviderOptions` | `baseUrl` | `string` | Base URL of the comments API. |
| | `headers` | `Record<string, string> \| (() => Record<string, string>)` | Request headers. |
| | `fetchImpl` | `typeof fetch` | Custom `fetch`. |
| `OfflineQueueOptions` | `remote` | `CommentProvider` | Provider that talks to the server. |
| | `onSync` | `(state: { sent: number; pending: number; error?: string }) => void` | Called when a replay settles. |
