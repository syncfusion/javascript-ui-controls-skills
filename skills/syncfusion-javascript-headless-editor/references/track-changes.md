# Track Changes

The `trackChangesExtension` records user edits as pending changes inside the document (insertions, deletions, replacements, format, attribute and structure changes) so they can be reviewed, accepted or rejected.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Marks and attributes](#marks-and-attributes)
- [Configure track changes options](#configure-track-changes-options)
- [Commands](#commands)
- [Storage](#storage)
- [Events](#events)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [API references](#api-references)
  - [TrackChangesOptions](#trackchangesoptions)
  - [TrackChangesStorage](#trackchangesstorage)
  - [ResolveTrackedChangePayload](#resolvetrackedchangepayload)
  - [TrackingResolutionResult](#trackingresolutionresult)
  - [Event payloads](#event-payloads)
  - [ChangeOperation](#changeoperation)

## Register the extension

The extension is not part of `basicExtensions`. Tracking is off by default; set `enabled: true` to record edits from the start.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, trackChangesExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, trackChangesExtension.configure({ author: 'alice', enabled: true })]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Marks and attributes

Pending changes live in the document, so collaborators receive content and tracking data together. There is no separate store.

| Change | Stored as |
|--------|-----------|
| Insert | `trackedInsertion` mark on the new text |
| Delete | `trackedDeletion` mark; the text stays in the document |
| Replace | struck original (`trackedDeletion`) plus new text (`trackedInsertion`) sharing one `groupId` |
| Format | `trackedFormat` mark |
| Attribute | `trackedAttr_<name>` node attribute |
| Block insert, delete, split, merge | `trackedBlock` node attribute |
| Node-type change | `trackedNodeType` node attribute (opt-in through `nodeTypeChanges`) |

Pasted or imported HTML carries no tracking data.

## Configure track changes options

| Option | Description | Default |
|--------|-------------|---------|
| `author` | Author id stamped on new changes. Display names come from the host. | `'unknown'` |
| `enabled` | Whether user edits are recorded. Read once at start; change it later with the enable and disable commands. | `false` |
| `nodeTypeChanges` | Text block types that may change type as one pending change (source and target type must both be listed). | `[]` |
| `trackedAttributes` | Node attributes whose changes are tracked. | built-in list (`align`, `indent`, `lineHeight`, `level`, `listStyleType`, `order`, `start`, `checked`, `collapsed`, `language`, `variant`, `width`, `height`, `alt`, `title`, `caption`, `display`, `wrap`, `backgroundColor`, `color`, `fontSize`, `fontFamily`, `colspan`, `rowspan`) |
| `ignoredMarks` | Marks never tracked as format changes. | `['commentThread']` |
| `resolutionSettleMs` | Delay before a resolution is applied while collaboration is active. | `100` |
| `onTrackingChangeRecorded` | Called when changes are recorded. | none |
| `onTrackingChangeResolved` | Called when changes are accepted or rejected. | none |

```ts
import { HeadlessEditor, basicExtensions, trackChangesExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        trackChangesExtension.configure({
            author: 'alice',
            enabled: true,
            nodeTypeChanges: ['paragraph', 'heading'],
            onTrackingChangeResolved: (result) => console.log(result.action, result.resolvedChangeIds)
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

| Command | Description |
|---------|-------------|
| `acceptTrackedChanges({ ids })` | Accepts the listed pending changes in one transaction (one undo step, one event). |
| `rejectTrackedChanges({ ids })` | Rejects the listed pending changes in one transaction. |
| `acceptAllTrackChanges()` | Accepts every pending change. |
| `rejectAllTrackChanges()` | Rejects every pending change. |
| `enableTrackChanges()` | Starts recording edits. Adds no undo entry; pending changes are kept. |
| `disableTrackChanges()` | Stops recording edits. Edits apply untracked; accepting and rejecting still work. |

```ts
editor.commands.enableTrackChanges();

const [first] = editor.storage.trackChanges.getTrackedChanges();
editor.commands.acceptTrackedChanges({ ids: [first.id] });
editor.commands.rejectAllTrackChanges();
```

Ids that are not pending (unknown, already resolved) are ignored. `acceptTrackedChanges` and `rejectTrackedChanges` do nothing when no id is pending, and `canExecute` is `false` for a missing or empty `ids` list.

## Storage

`editor.storage.trackChanges` is derived from the document:

| Member | Description |
|--------|-------------|
| `pending` | All pending `ChangeOperation` items. |
| `enabled` | Current tracking state. Change it with the enable and disable commands. |
| `lastResult` | Latest `TrackingResolutionResult`. |
| `getTrackedChanges()` | Copy of all pending changes. |
| `getTrackedChange(id)` | The change with that id, or `undefined`. |
| `getTrackedChangesByAuthor(author)` | Changes whose `metadata.author` equals `author` (exact match). |
| `getTrackedChangesByType(type)` | Changes of one operation type. Throws for an unknown type. |

```ts
const byAlice = editor.storage.trackChanges.getTrackedChangesByAuthor('alice');
const inserts = editor.storage.trackChanges.getTrackedChangesByType('insert');
```

## Events

| Event | Option callback | Payload |
|-------|-----------------|---------|
| `trackingChangeRecorded` | `onTrackingChangeRecorded` | `TrackingChangeRecordedPayload` |
| `trackingChangeResolved` | `onTrackingChangeResolved` | `TrackingResolutionResult` |
| `trackingUnsupported` | none | `TrackingUnsupportedPayload` |
| `trackingConflict` | none | `TrackingConflictPayload` |

The constants `TRACKING_CHANGE_RECORDED`, `TRACKING_CHANGE_RESOLVED`, `TRACKING_UNSUPPORTED` and `TRACKING_CONFLICT` are exported.

```ts
editor.on('trackingChangeRecorded', (payload) => {
    console.log(payload.author, payload.operations.length);
});
```

## Keyboard shortcut

None.

## Input rules

None.

## API references

This section documents the track-changes public API surface.

### TrackChangesOptions

| Property | Type | Description |
|----------|------|-------------|
| `author` | `string` | Author id stamped on new changes. |
| `enabled` | `boolean` | Whether edits are recorded from the start. |
| `nodeTypeChanges` | `readonly string[]` | Text block types tracked as type changes. |
| `trackedAttributes` | `readonly string[]` | Node attributes tracked. |
| `ignoredMarks` | `readonly string[]` | Marks excluded from format tracking. |
| `resolutionSettleMs` | `number` | Delay before applying a resolution during collaboration. |
| `onTrackingChangeRecorded` | `(payload: TrackingChangeRecordedPayload) => void` | Recorded callback. |
| `onTrackingChangeResolved` | `(payload: TrackingResolutionResult) => void` | Resolved callback. |

### TrackChangesStorage

| Member | Type | Description |
|--------|------|-------------|
| `pending` | `ChangeOperation[]` | Pending changes. |
| `author` | `string` | Optional current author. |
| `enabled` | `boolean` | Tracking state. |
| `lastResult` | `TrackingResolutionResult` | Latest resolution outcome. |
| `getTrackedChanges()` | `ChangeOperation[]` | All pending changes. |
| `getTrackedChange(id)` | `ChangeOperation \| undefined` | One change by id. |
| `getTrackedChangesByAuthor(author)` | `ChangeOperation[]` | Changes by author. |
| `getTrackedChangesByType(type)` | `ChangeOperation[]` | Changes by operation type. |

### ResolveTrackedChangePayload

| Property | Type | Description |
|----------|------|-------------|
| `ids` | `string[]` | Change ids to resolve together. One change is a one-item list. |

### TrackingResolutionResult

| Property | Type | Description |
|----------|------|-------------|
| `action` | `TrackingResolutionAction` | `'accept'` or `'reject'`. |
| `applied` | `boolean` | `true` when every requested pending change was resolved. |
| `resolvedChangeIds` | `string[]` | Ids that were resolved. |
| `failures` | `{ changeId: string; reason: string }[]` | Pending changes that could not be resolved. |
| `droppedChangeIds` | `string[]` | Inner changes by other authors removed with a rejected outer change. |

### Event payloads

| Type | Fields |
|------|--------|
| `TrackingChangeRecordedPayload` | `operations: ChangeOperation[]`, `author?: string`, `capturedAt: number` |
| `TrackingUnsupportedPayload` | `kind: string` |
| `TrackingConflictPayload` | `changeId: string`, `reason: string` |

### ChangeOperation

`ChangeOperation` — union of the operation types that appear in `pending` and in the recorded payload, discriminated by `type`.

| Type | Extra fields |
|------|--------------|
| `InsertOperation` (`'insert'`) | `range`, `proposed: SerializedSlice` |
| `DeleteOperation` (`'delete'`) | `range`, `original: SerializedSlice` |
| `ReplaceOperation` (`'replace'`) | `range`, `original`, `proposed` |
| `MarkOperation` (`'mark'`) | `range`, `markType`, `action: 'added' \| 'removed'`, `originalAttrs?`, `proposedAttrs?` |
| `AttributeOperation` (`'attribute'`) | `nodeType`, `nodePos`, `attrs: AttributeChange[]` (`{ name, original?, proposed? }`) |
| `StructureOperation` (`'structure'`) | `range?`, `original?`, `proposed?` |

Every operation has `id`, optional `groupId` and optional `metadata`. `ChangeRange` is `{ from: number; to: number }`; `SerializedSlice` is `{ content: EditorNode[] }`. `OperationFailure` is `{ operationId, code: OperationFailureCode, message }`.

Enum values for `OperationFailureCode`: `stale`, `deleted-range`, `content-mismatch`, `node-mismatch`, `attribute-mismatch`, `mark-mismatch`, `schema-mismatch`, `not-invertible`, `invalid-operation`.
