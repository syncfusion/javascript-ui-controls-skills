# Collaboration

The `collaborationExtension` binds the editor to a shared Yjs `Y.XmlFragment` for real-time multi-user editing, with optional remote cursors, collaborative comments, version-history integration and a schema compatibility guard.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Configure collaboration options](#configure-collaboration-options)
- [Remote cursors and awareness](#remote-cursors-and-awareness)
- [Schema compatibility guard](#schema-compatibility-guard)
- [Comments and version history](#comments-and-version-history)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [API references](#api-references)
  - [CollaborationOptions](#collaborationoptions)
  - [CollaborationCursorOptions](#collaborationcursoroptions)
  - [CollaborationUser](#collaborationuser)
  - [CollaborationAwareness](#collaborationawareness)
  - [CollaborationSchemaMismatch](#collaborationschemamismatch)

## Register the extension

Yjs is a peer dependency (`>=13.5.38 <14.0.0`); the editor does not import it. Pass your own `Y` namespace and a `Y.XmlFragment`. The extension is not part of `basicExtensions`.

```html
<div id="editor"></div>
```

```ts
import * as Y from 'yjs';
import { HeadlessEditor, basicExtensions, collaborationExtension } from '@syncfusion/ej2-headless-editor';

const ydoc = new Y.Doc();
const fragment = ydoc.getXmlFragment('prosemirror');

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, collaborationExtension.configure({ yjs: Y, fragment })]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

Create `fragment` from the same `Y` namespace passed as `yjs`; otherwise the extension throws.

## Configure collaboration options

| Option | Description | Default |
|--------|-------------|---------|
| `yjs` | Your Yjs namespace (`Doc`, `XmlFragment`, `UndoManager`). Required. | none |
| `fragment` | The shared `Y.XmlFragment` that is the source of truth. Required. | none |
| `awareness` | Awareness instance (for example from `y-protocols/awareness`). Enables remote cursors and selections. | none |
| `cursor` | Cursor and selection rendering options. Used only with `awareness`. | none |
| `synced` | Promise that resolves when your provider has synced. Version history and comments wait for it. | none |
| `comments` | Keeps comment threads and replies in the shared document. Requires `commentsExtension`. An explicit `CommentsOptions.provider` wins. | `false` |
| `schemaGuard` | Validates schema compatibility with the shared document. Set `false` to disable. | enabled |
| `onSchemaIncompatible` | Called when this editor's schema cannot represent the shared document. | console warning |

```ts
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';
import { Awareness } from 'y-protocols/awareness';
import { HeadlessEditor, basicExtensions, collaborationExtension } from '@syncfusion/ej2-headless-editor';

const ydoc = new Y.Doc();
const provider = new WebsocketProvider('wss://example.com', 'room-1', ydoc);

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        collaborationExtension.configure({
            yjs: Y,
            fragment: ydoc.getXmlFragment('prosemirror'),
            awareness: provider.awareness,
            cursor: { user: { id: 'u1', name: 'Alice', color: '#d13438' } },
            synced: new Promise<void>((resolve) => provider.once('sync', () => resolve()))
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Remote cursors and awareness

With `awareness` set, each client publishes its own `cursor.user` and sees other users' cursors and selections. `user.id` should be the stable application user id, not the Yjs client id. Awareness is presence only; it is not a member list or an authorization mechanism.

```ts
collaborationExtension.configure({
    yjs: Y,
    fragment,
    awareness,
    cursor: {
        user: { id: 'u1', name: 'Alice', color: '#d13438' },
        render: (user) => {
            const el = document.createElement('span');
            el.textContent = user.name || 'Anonymous';
            el.style.color = user.color || '#ffa500';
            return el;
        }
    }
});
```

## Schema compatibility guard

Compatible clients record the node and mark types that reached the shared document. A client whose schema lacks, or defines differently, a recorded type is not bound (it never writes), becomes read-only and receives `onSchemaIncompatible`. A bound client that meets such a type later unbinds itself the same way.

```ts
collaborationExtension.configure({
    yjs: Y,
    fragment,
    onSchemaIncompatible: (mismatch) => {
        console.warn(mismatch.missingNodes, mismatch.missingMarks, mismatch.changedNodes, mismatch.changedMarks);
    }
});
```

## Comments and version history

* Register `commentsExtension` and set `comments: true` to share threads through the document (see [comments.md](comments.md)). Comments cannot be written until `synced` resolves.
* Register `versionHistoryExtension` with a shared storage; the version list is then shared through the document and automatic snapshots elect one writer through `awareness` (see [version-history.md](version-history.md)).

```ts
import { basicExtensions, collaborationExtension, commentsExtension, versionHistoryExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        collaborationExtension.configure({ yjs: Y, fragment, awareness, comments: true }),
        commentsExtension.configure({ user: { id: 'u1', name: 'Alice' } }),
        versionHistoryExtension.configure({ storage: sharedStorage })
    ]
});
```

Undo and redo are handled by Yjs and only revert the local user's changes.

## Commands

None.

## Keyboard shortcut

None.

## Input rules

None.

## API references

This section documents the collaboration public API surface.

### CollaborationOptions

| Property | Type | Description |
|----------|------|-------------|
| `yjs` | `YjsNamespace` | Yjs namespace (`Doc`, `XmlFragment`, `UndoManager`). |
| `fragment` | `YjsXmlFragment` | Shared document fragment. |
| `awareness` | `CollaborationAwareness` | Presence and cursor source. |
| `cursor` | `CollaborationCursorOptions` | Cursor rendering. |
| `synced` | `Promise<void>` | Resolves when the provider has synced. |
| `comments` | `boolean` | Collaborative comments. |
| `schemaGuard` | `boolean` | Schema compatibility guard. |
| `onSchemaIncompatible` | `(mismatch: CollaborationSchemaMismatch) => void` | Incompatibility callback. |

### CollaborationCursorOptions

| Property | Type | Description |
|----------|------|-------------|
| `user` | `CollaborationUser` | Local user published through awareness. |
| `render` | `(user: CollaborationUser) => HTMLElement` | Builds the cursor element. |
| `selectionRender` | `(user: CollaborationUser) => Record<string, string>` | Returns the selection decoration attributes. |

### CollaborationUser

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Stable application user id. |
| `name` | `string` | Display name. |
| `color` | `string` | Cursor color. |

Additional custom fields are allowed.

### CollaborationAwareness

Structural interface satisfied by `Awareness` from `y-protocols/awareness`: `clientID?`, `getLocalState()`, `setLocalStateField(field, value)`, `getStates()`, and `on`/`off` for the `'change'` event (`AwarenessChange` is `{ added, updated, removed }` arrays of client ids).

### CollaborationSchemaMismatch

| Property | Type | Description |
|----------|------|-------------|
| `missingNodes` | `string[]` | Node types the document uses but this editor lacks. |
| `missingMarks` | `string[]` | Mark types the document uses but this editor lacks. |
| `changedNodes` | `string[]` | Node types defined differently from the document's. |
| `changedMarks` | `string[]` | Mark types defined differently from the document's. |

`SCHEMA_META_MAP` (`'sf-editor-schema'`) is the name of the shared `Y.Map` that stores the recorded types.
