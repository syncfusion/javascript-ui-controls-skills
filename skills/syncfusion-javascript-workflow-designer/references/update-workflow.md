# Update Workflow Items in the TypeScript Workflow Designer

Methods that change the workflow from code, without exporting and importing it. They work on steps, connections, and sticky notes, identified by their unique `id`.

| Method | Description |
|---|---|
| `addWorkflowItem` | Adds a step, connection, or sticky note and returns `true` when it's added. |
| `updateWorkflowItem` | Changes the properties of an existing item and returns `true` when it's updated. |
| `removeWorkflowItem` | Removes an item, and the connections of a removed step, and returns `true` when it's removed. |

Each successful call triggers the `workflowChanged` event, whose `changeType` identifies the change, such as `StepAdded` or `ConnectionRemoved`. See [Edit-time events](host-integration.md#edit-time-events).

## Add workflow items

`addWorkflowItem` adds one item. The item type is detected from its properties:

* An object with a `stepType` is added as a step.
* An object with a `sourceStepId` and a `targetStepId` is added as a connection.
* Any other object is added as a sticky note.

Adds a Notify step after an existing step `approve`, connects it, and documents it with a sticky note:

```ts
const added: boolean = designer.addWorkflowItem({
    id: 'notifyRequester',
    stepType: 'Notify',
    label: 'Notify requester',
    position: { x: 760, y: 200 },
    props: { channel: 'Email', to: 'requester@contoso.com', subject: 'Request approved', message: 'Your request was approved.' }
});

if (added) {
    designer.addWorkflowItem({ id: 'toNotify', sourceStepId: 'approve', sourcePort: 'approved', targetStepId: 'notifyRequester' });
    designer.addWorkflowItem({ id: 'notifyNote', content: 'Sends the approval email.', position: { x: 760, y: 80 } });
}
```

Add a step before the connections that use it, because a connection is added only when both steps exist. New steps receive the values of [`getStepDefaults`](appearance.md#step-defaults), and new connections those of [`getConnectionDefaults`](appearance.md#connection-defaults).

The method ignores the item and returns `false` when:

* The workflow is read-only.
* The `id` is missing, already used, or contains characters other than letters, digits, `_`, and `-`. See [Identifier rules](workflow-steps.md#identifier-rules).
* A connection can't be added, for example because its source or target step doesn't exist.

> The method checks identifiers and connection endpoints only. Call `validateWorkflow` afterward to check the rest. See [Validation](validation.md).

## Update workflow items

`updateWorkflowItem` arguments:

| Argument | Type | Description |
|---|---|---|
| `id` | `string` | Identifier of the item to update. |
| `changes` | `Partial<WorkflowStep>`, `Partial<WorkflowConnection>`, or `Partial<WorkflowStickyNote>` | Properties to change. Properties not included keep their values. |
| `silent` | `boolean` | Optional. When `true`, `workflowChanged` isn't triggered. The item is still updated. |

### Update a step

```ts
document.getElementById('updateOrder').addEventListener('click', () => {
    const updated: boolean = designer.updateWorkflowItem('getOrder', {
        label: 'Get order details',
        props: { method: 'GET', url: 'https://api.mycompany.com/orders/1' }
    });
    if (!updated) {
        console.error('The workflow item could not be updated.');
    }
});
```

> The update is shallow. A nested object, such as `props` or `position`, replaces the existing value instead of being merged. Include every nested value you want to keep. Above, the step's whole `props` is replaced with the given `method` and `url`.

### Update a connection

```ts
designer.updateWorkflowItem('toApproved', { label: 'Approved', type: 'Straight' });
```

### Update a sticky note

```ts
designer.updateWorkflowItem('orderNote', {
    content: 'Orders are processed by the fulfillment team.',
    position: { x: 420, y: 180 }
});
```

### Update behavior

* **Return value:** `true` when updated; `false` when no item has the identifier or the workflow is read-only.
* **Identifiers:** The `id` can't be changed. An `id` in `changes` is ignored.
* **Switch branches:** Renaming a branch of a Switch step while the workflow is idle also updates the connections leaving through that branch.
* **During a run:** Updates are allowed, for example to change settings of a step that hasn't run yet; the new settings are used when the run reaches the step. The structure can't change during a run, so `stepType` on a step and `sourceStepId`, `targetStepId`, and `sourcePort` on a connection are ignored. Updates made during a run aren't added to the undo history.

## Remove workflow items

`removeWorkflowItem` removes the step, connection, or sticky note with the given identifier. Removing a step also removes every attached connection.

```ts
const removed: boolean = designer.removeWorkflowItem('notifyRequester');
```

Returns `false`, leaving the workflow unchanged, when the workflow is read-only, no item has the identifier, or the removal is canceled.

## Respond to changes

Unless `silent` is set for an update, every successful call triggers `workflowChanged`:

* `changeType`: the kind of change, such as `StepAdded`, `StepModified`, or `ConnectionRemoved`.
* `affectedItem`: the item that was added, changed, or removed.
* `changedProperties`: the changed properties with previous and new values, for updates.
* `workflow`: a snapshot of the whole workflow after the change.

See [Edit-time events](host-integration.md#edit-time-events).

## See also

* [Workflow steps](workflow-steps.md)
* [Connections and ports](connections.md)
* [Import and export](import-export.md)
