# Approval Card Primitive

## Table of Contents
- [Overview](#overview)
- [Creating the Primitive](#creating-the-primitive)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Differences from the User Guide](#differences-from-the-user-guide)
- [Summary](#summary)

This guide covers the Approval Card primitive, which asks the user to approve, edit or reject an action that an agent wants to take. It shows a preview, the items the action affects, the file changes, and the fields the user can edit before approving.

---

## Overview

`ApprovalCardPrimitive` is exported from `@syncfusion/ej2-interactive-chat` and extends `PrimitiveBase`. Use it before an agent makes a change that the user should review, such as sending a message, deleting data or editing a file. Pair it with the [Tool Call](tool-call.md) primitive, which shows the call once it is approved.

---

## Creating the Primitive

```typescript
import { ApprovalCardPrimitive } from '@syncfusion/ej2-interactive-chat';

const card: ApprovalCardPrimitive = new ApprovalCardPrimitive({
    title: 'Send email',
    subtitle: 'Support agent',
    risk: 'Medium',
    approveText: 'Send',
    reason: 'The customer asked for a refund confirmation.',
    affectedItems: [{ id: 'ana', label: 'ana@contoso.com', description: 'Recipient' }],
    args: { to: 'ana@contoso.com', subject: 'Your refund', body: 'Your refund of $42.00 was issued today.' },
    preview: { type: 'Fields', fields: [{ label: 'To', key: 'to' }, { label: 'Subject', key: 'subject' }], bodyKey: 'body' },
    decision: (args: any): void => {
        card.setProperties({
            state: args.decision === 'Reject' ? 'Rejected' : 'Approved',
            resolution: { decision: args.decision, by: 'Ana Trujillo', at: Date.now(), reason: args.reason }
        });
    }
}, '#approval');

card.destroy();
```

---

## Properties

Defined on `ApprovalCardPrimitive` in `src/primitives/approval-card/approval-card.ts`.

| Property | Type | Default | Description |
|---|---|---|---|
| `title` / `subtitle` | `string` | `''` | Heading and subheading of the card. |
| `iconCss` | `string` | `''` | Icon CSS of the card. |
| `risk` | `RiskLevel` (`'Low'`, `'Medium'`, `'High'`, `'Critical'`) | `null` | Risk level shown on the card. |
| `reason` | `string` | `''` | Why the agent wants the action. |
| `affectedItems` | `ApprovalAffectedItem[]` | `[]` | Items the action affects. |
| `maxVisibleItems` | `number` | `5` | Affected items shown before the rest are collapsed. |
| `args` | `object` | `null` | The arguments of the action, used by the editor. |
| `preview` | `ApprovalPreview` | `{}` | Preview of the action: `type` (`'None'`, `'Command'`, `'Json'`, `'Text'`, `'Fields'`, `'Diff'`, default `'Json'`), `command`, `text`, `fields`, `bodyKey` and `files`. |
| `editMode` | `ApprovalEditMode` (`'None'`, `'Json'`, `'Fields'`, `'Selection'`) | `'Json'` | Built-in editor of the edit view. |
| `editableFields` | `ApprovalEditField[]` | `[]` | Fields the user can edit. |
| `state` | `ApprovalCardState` (`'Pending'`, `'Approved'`, `'Rejected'`, `'Expired'`, `'Cancelled'`) | `'Pending'` | State of the card. |
| `resolution` | `ApprovalResolution` | `{}` | The recorded decision: `decision`, `by`, `at`, `reason` and `edited`. |
| `busy` | `boolean` | `false` | Disables the buttons while the request runs. |
| `allowAlwaysAllow` | `boolean` | `false` | Shows the Always allow button. |
| `requireRejectReason` | `boolean` | `false` | Requires a reason before a reject. |
| `expiresAt` | `number` | `null` | Time at which the request expires. |
| `approveText` / `rejectText` / `alwaysAllowText` | `string` | `''` | Button labels. |
| `resolvedText` | `{ [state: string]: string }` | `null` | Text shown once the card is resolved. |
| `redactionSettings` | `RedactionSettings` | `null` | Redacts the preview and arguments. |
| `showReason` / `showAffectedItems` / `showPreview` / `showResolution` | `boolean` | `true` | Shows each part. |
| `editIconCss` / `itemIconCss` | `string` | `''` | Icon CSS of the edit button and items. |
| `stateIconCss` | `{ [state: string]: string }` | `null` | Icon CSS for each state. |
| `headerTemplate`, `affectedItemTemplate`, `previewTemplate`, `editTemplate`, `resolvedTemplate`, `footerTemplate` | `string \| Function` | `null` | Templates of the matching areas. |

### Preview and Items

| Type | Fields |
|---|---|
| `ApprovalAffectedItem` | `id`, `label`, `description`, `iconCss`, `url` (all `string`, `''`) |
| `ApprovalPreviewField` | `label`, `key`, `value` (all `string`, `''`) |
| `ApprovalDiffFile` | `itemId`, `path`, `before`, `after` (all `string`, `''`) |
| `ApprovalEditField` | `key`, `label`, `pattern`, `placeholder` (`string`, `''`); `type` (`'Text'`, `'MultilineText'`, `'Number'`, `'Boolean'`, default `'Text'`); `required` (`false`) |
| `ApprovalResolution` | `decision` (`'Approve'`, `'Reject'`, `'AlwaysAllow'`, default `null`), `by` (`''`), `at` (`null`), `reason` (`''`), `edited` (`false`) |

---

## Events

| Event | Arguments | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `decision` | `decision: ApprovalCardDecision` (`'Approve'`, `'Reject'`, `'AlwaysAllow'`), `args: object`, `edited: boolean`, `selectedItems: string[]`, `reason: string`, `cancel` | Yes | The user approves, always allows, or confirms a reject. The card does not change `state`. |
| `edit` | `action: 'Start' \| 'Apply' \| 'Cancel'`, `args: object`, `selectedItems: string[]`, `cancel` | Yes | The editor opens, applies changes, or discards the draft. |
| `expire` | `expiresAt: number` | No | The request expires. |

---

## Methods

| Method | Description |
|---|---|
| `approve()` | Approves the action. |
| `reject(reason?)` | Rejects the action. `reason` is optional unless `requireRejectReason` is `true`. |
| `alwaysAllow()` | Approves the action and records an always-allow decision. |
| `startEdit()` | Opens the editor. |
| `cancelEdit()` | Closes the editor without saving. |
| `destroy()` | Removes the primitive and its event handlers. |

---

## Templates

Each template receives `{ data, state, actions }`. `actions` raise the same cancelable events as the built-in buttons. `previewTemplate` gets the redacted preview; `affectedItemTemplate` gets each item.

---

## Default Behaviour

- `state` is `'Pending'`, and the Approve and Reject buttons are shown.
- Affected items show up to `maxVisibleItems` (5).
- The Always allow button is hidden (`allowAlwaysAllow` is `false`).
- `decision` does not change `state`. The application sets `state` and `resolution`, as the example does.

---

## Edge Cases

- `reject()` without a reason still works unless `requireRejectReason` is `true`.
- `approve()` and `reject()` are ignored while `busy` is `true` or `state` is no longer `'Pending'`.
- When `expiresAt` is reached, `expire` is raised once and the card disables its actions. The application sets `state` to `'Expired'`.

---

## Restrictions

- The card does not perform the action. The application runs it after `decision` reports `'Approve'` or `'AlwaysAllow'`.
- The card does not enforce the `pattern` of an editable field. Validate the values in the application.

---

## Best Practices

- Set `risk` and `reason` so the reviewer sees why the action is needed.
- Set `busy` to `true` while the application runs the action, so the user cannot decide twice.
- Store the decision from `resolution` in the application's audit log.
- Set `redactionSettings` when the arguments hold personal data.

---

## Differences from the User Guide

- The User Guide lists `preview`, `affectedItems`, `fields`, `files`, `editableFields`, `resolvedText` and `stateIconCss`. The source has no top-level `fields` or `files`; the preview's `fields` and `files` hold them. The User Guide's `fields` and `files` rows describe the preview's collections, so they are documented under `preview`.
- The User Guide's `reject(reason?)` matches the source. The User Guide does not mention `requireRejectReason`, `busy`, `expiresAt` or `resolution`; they are documented above from the source.
- The User Guide's `decision` and `expire` event descriptions match the source. The source adds the `edit` event, which the User Guide does not list.

---

## Summary

- Create with `new ApprovalCardPrimitive(options, host)`; release with `destroy()`.
- `decision`, `edit` and `expire` are the events; the application sets `state` and runs the action.
