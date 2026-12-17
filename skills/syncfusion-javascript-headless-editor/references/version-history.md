# Version History

The `versionHistoryExtension` saves, lists, restores, renames, protects, deletes, exports and imports document snapshots through an async API on `editor.storage.versionHistory`, with optional automatic snapshots and retention.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Configure version history options](#configure-version-history-options)
- [API methods](#api-methods)
- [Storage adapters](#storage-adapters)
- [Events](#events)
- [Collaboration](#collaboration)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [API references](#api-references)
  - [VersionHistoryOptions](#versionhistoryoptions)
  - [AutoSnapshotOptions](#autosnapshotoptions)
  - [RetentionOptions](#retentionoptions)
  - [VersionSnapshotMetadata](#versionsnapshotmetadata)
  - [VersionSnapshot](#versionsnapshot)
  - [Query and operation options](#query-and-operation-options)
  - [Results](#results)
  - [Event payloads](#event-payloads)
  - [Errors](#errors)
  - [Storage options](#storage-options)

## Register the extension

The extension is not part of `basicExtensions`. A `storage` adapter is required.

```html
<div id="editor"></div>
```

```ts
import {
    HeadlessEditor,
    basicExtensions,
    versionHistoryExtension,
    IndexedDbVersionHistoryStorage
} from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        versionHistoryExtension.configure({
            storage: new IndexedDbVersionHistoryStorage()
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);

const history = editor.storage.versionHistory;
await history.whenReady();
```

A snapshot stores the editor document only. Comments, awareness and other extension stores are not included.

## Configure version history options

| Option | Description | Default |
|--------|-------------|---------|
| `storage` | Storage adapter (required). | none |
| `documentId` | Selects which document's history the storage serves. | `'default'` |
| `getCurrentUser` | Returns the `VersionHistoryUser` recorded as snapshot author. | none |
| `autoSnapshot.enable` | Enables automatic snapshots. | `true` |
| `autoSnapshot.debounceMs` | Quiet time after an edit before a snapshot is taken. | `3000` |
| `autoSnapshot.maxIntervalMs` | Longest time between snapshots while editing continues. | `60000` |
| `autoSnapshot.actions` | Document change actions that trigger a snapshot. | `['Insertion', 'Deletion', 'Moved', 'Replaced', 'Update', 'Formatting']` |
| `autoSnapshot.writer` | `'auto'` elects one writer among collaborators; `'off'` disables automatic writes for this client. | `'auto'` |
| `autoSnapshot.isWriter` | Custom writer election `() => boolean`. | none |
| `retention.enable` | Enables pruning of old snapshots. | `false` |
| `retention.runAfterSnapshot` | Prunes after each automatic snapshot. | `true` |
| `retention.maxAgeMs` | Maximum snapshot age. | `2592000000` (30 days) |
| `retention.maxCount` | Maximum number of snapshots kept. | none |
| `backupBeforeRestore` | Saves a backup snapshot before a restore. | `true` |
| `onSnapshotCreated`, `onSnapshotRestored`, `onSnapshotDeleted`, `onSnapshotUpdated`, `onHistoryChanged`, `onPruned`, `onError` | Callbacks for the events below. | none |

Protected snapshots are never pruned.

```ts
versionHistoryExtension.configure({
    storage: new IndexedDbVersionHistoryStorage('my-history'),
    documentId: 'doc-1',
    getCurrentUser: () => ({ id: 'u1', name: 'Alice' }),
    autoSnapshot: { debounceMs: 5000 },
    retention: { enable: true, maxCount: 50 },
    onError: (payload) => console.error(payload.operation, payload.error)
});
```

## API methods

`editor.storage.versionHistory` (`VersionHistoryApi`) — all methods return promises and reject until the editor is ready:

| Method | Description |
|--------|-------------|
| `whenReady()` | Resolves when the service is ready. |
| `createSnapshot({ label?, protected? })` | Saves the current document as a manual snapshot. |
| `getSnapshots({ limit?, offset?, labeledOnly?, protectedOnly? })` | Returns a page of snapshot metadata. |
| `getSnapshot(id)` | Returns the snapshot with its document, or `null`. |
| `restoreSnapshot(id, { backup?, backupLabel? })` | Replaces the document with the snapshot. Saves a backup first unless disabled. |
| `renameSnapshot(id, label)` | Changes the label. |
| `setProtected(id, isProtected)` | Protects or unprotects a snapshot from pruning. |
| `deleteSnapshot(id)` / `deleteSnapshots(ids)` | Deletes one or many snapshots. |
| `prune(now?)` | Applies the retention rules and returns a `PruneResult`. |
| `exportSnapshot(id)` | Returns a `VersionExport`, or `null`. |
| `importSnapshot(data, { keepId?, protected? })` | Imports an exported snapshot. |

```ts
const snapshot = await history.createSnapshot({ label: 'Before review', protected: true });

const page = await history.getSnapshots({ limit: 20 });
page.items.forEach((item) => console.log(item.label, new Date(item.createdAt)));

const { restored, backup } = await history.restoreSnapshot(snapshot.id);
```

## Storage adapters

A custom storage needs `load`, `loadById`, `save` and `delete`; `connect`, `disconnect` and `deleteMany` are optional. `load` returns metadata only. There is no in-memory storage in the package.

| Storage | Use it for |
|---------|------------|
| `IndexedDbVersionHistoryStorage(databaseName?)` | History that survives a reload in one browser. |
| `RemoteVersionHistoryStorage({ baseUrl, headers?, fetchImpl?, watch? })` | A REST backend (`GET /snapshots`, `GET`/`PUT`/`DELETE /snapshots/{id}`, all with `?documentId=`). `headers` may be a function. |
| `OfflineQueueVersionHistoryStorage({ remote, onSync?, retry? })` | Wraps a remote storage; queues writes while offline and replays them in order. Exposes `pendingCount()` and `replay()`. |

```ts
import {
    versionHistoryExtension,
    RemoteVersionHistoryStorage,
    OfflineQueueVersionHistoryStorage
} from '@syncfusion/ej2-headless-editor';

versionHistoryExtension.configure({
    storage: new OfflineQueueVersionHistoryStorage({
        remote: new RemoteVersionHistoryStorage({ baseUrl: '/api/versions', headers: () => ({ Authorization: token }) }),
        onSync: (state) => console.log(state.sent, state.pending, state.error)
    })
});
```

## Events

Subscribe with `editor.on(name, handler)` or use the matching option callback.

| Event | Option callback | Payload |
|-------|-----------------|---------|
| `versionSnapshotCreated` | `onSnapshotCreated` | `VersionSnapshotCreatedPayload` |
| `versionSnapshotRestored` | `onSnapshotRestored` | `VersionSnapshotRestoredPayload` |
| `versionSnapshotDeleted` | `onSnapshotDeleted` | `VersionSnapshotDeletedPayload` |
| `versionSnapshotUpdated` | `onSnapshotUpdated` | `VersionSnapshotUpdatedPayload` |
| `versionHistoryPruned` | `onPruned` | `VersionHistoryPrunedPayload` |
| `versionHistoryError` | `onError` | `VersionHistoryErrorPayload` |
| `versionHistoryChanged` | `onHistoryChanged` | `VersionHistoryChangedPayload` |

The constants `VERSION_SNAPSHOT_CREATED`, `VERSION_SNAPSHOT_RESTORED`, `VERSION_SNAPSHOT_DELETED`, `VERSION_SNAPSHOT_UPDATED`, `VERSION_HISTORY_PRUNED`, `VERSION_HISTORY_ERROR` and `VERSION_HISTORY_CHANGED` are exported.

## Collaboration

The same API is used with [collaboration](collaboration.md). A collaborative editor needs a storage that every collaborator reads (for example `OfflineQueueVersionHistoryStorage` over `RemoteVersionHistoryStorage`); the version list is then shared through the collaborative document, and changes from peers arrive as `versionHistoryChanged` with `origin: 'peer'`. A browser-local storage such as `IndexedDbVersionHistoryStorage` (`sharing: 'local'`) is refused: `whenReady()` and every API call reject with `VersionHistoryConfigurationError`.

## Commands

None. Use the API on `editor.storage.versionHistory`.

## Keyboard shortcut

None.

## Input rules

None.

## API references

This section documents the version-history public API surface.

### VersionHistoryOptions

| Property | Type | Description |
|----------|------|-------------|
| `storage` | `VersionHistoryStorage` | Storage adapter. |
| `documentId` | `string` | Document id. |
| `getCurrentUser` | `() => VersionHistoryUser \| undefined` | Snapshot author provider. |
| `autoSnapshot` | `AutoSnapshotOptions` | Automatic snapshot settings. |
| `retention` | `RetentionOptions` | Pruning settings. |
| `backupBeforeRestore` | `boolean` | Back up before a restore. |

The seven `on…` callbacks take the payload types listed in [Events](#events).

### AutoSnapshotOptions

| Property | Type | Description |
|----------|------|-------------|
| `enable` | `boolean` | Enable automatic snapshots. |
| `writer` | `'auto' \| 'off'` | Writer election mode. |
| `debounceMs` | `number` | Quiet time before a snapshot. |
| `maxIntervalMs` | `number` | Longest interval between snapshots. |
| `actions` | `readonly DocumentChangeAction[]` | Triggering change actions. |
| `isWriter` | `() => boolean` | Custom writer election. |

### RetentionOptions

| Property | Type | Description |
|----------|------|-------------|
| `enable` | `boolean` | Enable pruning. |
| `runAfterSnapshot` | `boolean` | Prune after each automatic snapshot. |
| `maxAgeMs` | `number` | Maximum age. |
| `maxCount` | `number` | Maximum count. |

### VersionSnapshotMetadata

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Snapshot id. |
| `createdAt` / `updatedAt` | `number` | Timestamps. |
| `createdBy` | `VersionHistoryUser` | Optional author (`{ id, name? }`). |
| `label` | `string` | Label. |
| `source` | `SnapshotSource` | `'manual'`, `'auto'`, `'safety'`, `'backup'` or `'import'`. |
| `protected` | `boolean` | Excluded from pruning. |
| `schemaVersion` | `number` | Schema version. |
| `pending` | `boolean` | Optional. Set while a snapshot is not yet readable by collaborators. |

### VersionSnapshot

`VersionSnapshot` extends `VersionSnapshotMetadata` with `document: DocumentRoot`.

### Query and operation options

| Type | Fields |
|------|--------|
| `SnapshotQuery` | `limit?`, `offset?`, `labeledOnly?`, `protectedOnly?` |
| `SnapshotCreateOptions` | `label?`, `protected?` |
| `SnapshotRestoreOptions` | `backup?`, `backupLabel?` |
| `SnapshotImportOptions` | `keepId?`, `protected?` |

### Results

| Type | Fields |
|------|--------|
| `VersionSnapshotPage<T>` | `items: T[]`, `total: number` |
| `RestoreSnapshotResult` | `restored: VersionSnapshot`, `backup?: VersionSnapshot` |
| `PruneResult` | `deletedIds: readonly string[]`, `failedId?: string` |
| `VersionExport` | `format: 'headless-document'`, `version: 1`, `snapshot: VersionSnapshot` |

### Event payloads

| Type | Fields |
|------|--------|
| `VersionSnapshotCreatedPayload` | `snapshot: VersionSnapshotMetadata` |
| `VersionSnapshotRestoredPayload` | `restored: VersionSnapshot`, `backup?: VersionSnapshot` |
| `VersionSnapshotDeletedPayload` | `id: string` |
| `VersionSnapshotUpdatedPayload` | `snapshot: VersionSnapshotMetadata`, `changes: readonly VersionSnapshotChange[]` (`'label'`, `'protected'`) |
| `VersionHistoryPrunedPayload` | `deletedIds`, `failedId?` |
| `VersionHistoryErrorPayload` | `operation: 'init' \| 'autoSnapshot' \| 'prune' \| 'publish'`, `error: unknown`, `willRetry: boolean` |
| `VersionHistoryChangedPayload` | `origin: VersionHistoryChangeOrigin` (`'local'`, `'peer'`, `'storage'`), `changes: readonly VersionHistoryChange[]`, `gap?: boolean` |

`VersionHistoryChange` is `{ type: 'created' \| 'updated' \| 'deleted', id, snapshot? }`.

### Errors

| Class | Description |
|-------|-------------|
| `RestoreConflictError` | The document changed while the backup was being saved; the restore was not applied. |
| `VersionUnavailableError` | Snapshot cannot be read. Has `id` and `reason: VersionUnavailableReason` (`'pending'` or `'missing'`). |
| `VersionHistoryConfigurationError` | Invalid setup, such as a local storage in a collaborative editor. |

### Storage options

| Type | Property | Type | Description |
|------|----------|------|-------------|
| `RemoteVersionHistoryStorageOptions` | `baseUrl` | `string` | Base URL of the REST backend. |
| | `headers` | `Record<string, string> \| (() => Record<string, string>)` | Request headers. |
| | `fetchImpl` | `typeof fetch` | Custom `fetch`. |
| | `watch` | function | Server push listener registration. |
| `OfflineQueueVersionHistoryStorageOptions` | `remote` | `VersionHistoryStorage` | Remote storage. |
| | `onSync` | `(state: OfflineSyncState) => void` | Called when a replay settles. |
| | `retry` | `{ initialMs?: number; maxMs?: number }` | Retry delays. |

`OfflineSyncState` has `sent`, `pending`, optional `error` and an authentication flag when the server rejects credentials (`401`/`403`).
