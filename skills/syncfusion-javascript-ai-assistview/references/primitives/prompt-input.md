# Prompt Input Primitive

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

This guide covers the Prompt Input primitive, a standalone composer for writing and sending a prompt. It holds the text, file attachments, context items and toolbar items, supports dictation, and reports when a prompt is sent or a run is stopped.

---

## Overview

`PromptInputPrimitive` is exported from `@syncfusion/ej2-interactive-chat`. Use it when you build your own composer, or when you need the prompt editor without the rest of the AI AssistView. The AI AssistView prompt input is described in [Assist View Configuration](../assist-view-configuration.md) and [File Attachments](../file-attachments.md).

The class extends `PrimitiveBase`, which extends the ej2-base `Component`.

---

## Creating the Primitive

Create the primitive with an options object and a host element, and release it with `destroy()`.

```typescript
import { PromptInputPrimitive } from '@syncfusion/ej2-interactive-chat';

const prompt: PromptInputPrimitive = new PromptInputPrimitive({
    placeholder: 'Ask about this quarter\'s numbers',
    mode: 'Multi',
    minRows: 2,
    beforeSend: (args: any): void => {
        const thread: HTMLElement = document.getElementById('thread');
        const message: HTMLElement = document.createElement('p');
        message.textContent = args.payload.text;
        thread.appendChild(message);
        prompt.status = 'Submitted';
    }
}, '#composer');

prompt.destroy();
```

The second argument is a selector or an `HTMLElement`, and the constructor renders into it. The User Guide uses `appendTo` instead; see [Differences from the User Guide](#differences-from-the-user-guide).

---

## Properties

Defined on `PromptInputPrimitive` in `src/primitives/prompt-input/prompt-input.ts`.

| Property | Type | Default | Description |
|---|---|---|---|
| `value` | `string` | `''` | The prompt text. |
| `placeholder` | `string` | `''` | Text shown when the input is empty. |
| `mode` | `PromptInputMode` (`'Single'`, `'Multi'`, `'Auto'`) | `'Auto'` | Layout of the input. |
| `minRows` | `number` | `1` | Minimum number of visible rows. |
| `maxRows` | `number` | `8` | Maximum number of visible rows. |
| `maxLength` | `number` | `null` | Maximum number of characters. |
| `showCounter` | `boolean` | `true` | Shows the character counter. |
| `ariaLabel` | `string` | `''` | Accessible label of the input. |
| `status` | `PromptInputStatus` (`'Ready'`, `'Submitted'`, `'Streaming'`, `'Error'`) | `'Ready'` | Status of the prompt. |
| `errorText` | `string` | `''` | Error message shown with the `'Error'` status. |
| `showStop` | `boolean` | `true` | Shows the stop button while streaming. |
| `submitOnEnter` | `boolean` | `true` | Sends the prompt when Enter is pressed. |
| `clearOnSend` | `boolean` | `true` | Clears the text after a send. |
| `trimOnSend` | `boolean` | `true` | Trims the text before a send. |
| `allowEmptySend` | `boolean` | `false` | Allows a send with no text. |
| `payloadData` | `Object` | `null` | Application data added to the payload. |
| `allowAttachments` | `boolean` | `true` | Enables file attachments. |
| `allowedTypes` | `string` | `''` | Accepted file types. |
| `maxAttachments` | `number` | `10` | Maximum number of attachments. |
| `maxFileSize` | `number` | `20971520` | Maximum file size in bytes (20 MB). |
| `attachments` | `PromptInputAttachment[]` | `[]` | Attached files. |
| `dropTarget` | `string` | `'Self'` | Element that accepts dropped files. |
| `showDropzone` | `boolean` | `false` | Shows the drop zone. |
| `contextItems` | `PromptInputContextItem[]` | `[]` | Context shown with the prompt. |
| `allowDictation` | `boolean` | `true` | Enables dictation. |
| `dictationSettings` | `PromptInputDictationSettings` | `{}` | `lang` (`''`) and `provider` (`null`). |
| `toolbarItems` | `PromptInputToolbarItem[]` | `[]` | Toolbar items. |
| `disabled` | `boolean` | `false` | Disables the primitive. |
| `readonly` | `boolean` | `false` | Makes the text read-only. |
| `attachIconCss` / `micIconCss` / `sendIconCss` / `stopIconCss` / `removeIconCss` / `dropIconCss` | `string` | `''` | Icon CSS of each control. |
| `fileIconCss` | `{ [extension: string]: string }` | `null` | Icon CSS classes for file extensions. |
| `headerTemplate`, `footerTemplate`, `toolsTemplate`, `actionsTemplate` | `string \| Function` | `null` | Templates of the matching areas. |
| `attachmentTemplate`, `contextItemTemplate` | `string \| Function` | `null` | Templates of each attachment and context item. |

### Attachment (`PromptInputAttachment`)

| Field | Type | Default |
|---|---|---|
| `id`, `name`, `type`, `url`, `previewUrl`, `errorText` | `string` | `''` |
| `size` | `number` | `0` |
| `status` | `PromptInputAttachmentStatus` (`'Uploading'`, `'Ready'`, `'Error'`) | `'Ready'` |
| `progress` | `number` | `null` |
| `data` | `Object` | `null` |

### Context Item (`PromptInputContextItem`)

| Field | Type | Default |
|---|---|---|
| `id`, `kind`, `label`, `iconCss` | `string` | `''` |
| `value` | `Object \| string` | `null` |
| `removable` | `boolean` | `true` |
| `persistent` | `boolean` | `false` |

### Toolbar Item (`PromptInputToolbarItem`)

| Field | Type | Default |
|---|---|---|
| `id`, `text`, `iconCss`, `tooltip` | `string` | `''` |
| `align` | `'Start' \| 'End'` | `'Start'` |
| `toggle`, `pressed`, `disabled` | `boolean` | `false` |

---

## Events

| Event | Arguments | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `valueChange` | `value`, `previousValue`: `string`; `isInteracted`: `boolean` | No | The text changes. |
| `beforeSend` | `payload: PromptInputPayload`, `cancel` | Yes | A prompt is about to be sent. Set `cancel` to keep the draft. |
| `beforeStop` | `status: PromptInputStatus`, `cancel` | Yes | A stop is requested. Set `cancel` to keep the run going. |
| `attachmentAdd` / `attachmentRemove` / `attachmentPreview` | `attachment`, `file?: File`, `cancel` | Yes | A file is added, removed or previewed. |
| `attachmentRejected` | `file: File`, `reason: PromptInputRejectReason` (`'Count'`, `'Type'`, `'Size'`), `message: string` | No | A file is rejected. |
| `contextRemove` | `item`, `cancel` | Yes | A context item is removed. |
| `toolbarItemClick` | `item`, `cancel` | Yes | A toolbar item is clicked. |
| `dictationStart` | `transcript?`, `cancelled?`, `error?`, `cancel?` | Yes | Dictation starts. |
| `dictationEnd` | `transcript?`, `cancelled?`, `error?` | No | Dictation ends. `transcript` is the recognised text. |

`PromptInputPayload` has `text`, `attachments`, `context`, `data` and `inputMethod` (`'Keyboard'`, `'Voice'` or `'Mixed'`).

---

## Methods

| Method | Returns | Description |
|---|---|---|
| `send()` | `boolean` | Sends the prompt. Returns `false` when it is not sent, including when `beforeSend` cancels. |
| `stop()` | `void` | Requests a stop, as the submit button does during a run. It does not change `status`. |
| `clear()` | `void` | Clears the text. |
| `focusInput()` | `void` | Moves the focus to the text. |
| `addFiles(files)` | `void` | Adds `File[]` or a `FileList` to the attachments. |
| `updateAttachment(id, changes)` | `void` | Merges `changes` into the attachment with that `id`. Does nothing for an unknown `id`. |
| `removeAttachment(id)` | `void` | Removes the attachment with that `id`. |
| `getPayload()` | `PromptInputPayload` | Returns the current text, attachments, context and input method. |
| `startDictation()` | `void` | Starts dictation, as the microphone button does. |
| `stopDictation(insert = true)` | `void` | Stops dictation. With `insert` `false` the transcript is discarded. |
| `destroy()` | `void` | Stops active dictation, closes floating parts and removes the primitive and its handlers. |

---

## Templates

Each template is an HTML string or a function that receives `{ data, state, actions }`. Without a template, the built-in content renders.

| Template | Replaces |
|---|---|
| `headerTemplate` / `footerTemplate` | The header or footer area. |
| `toolsTemplate` / `actionsTemplate` | The tools or actions area. |
| `attachmentTemplate` | Each attachment. |
| `contextItemTemplate` | Each context item. |

---

## Default Behaviour

- Enter sends the prompt (`submitOnEnter` is `true`).
- The text is trimmed and cleared after a send (`trimOnSend` and `clearOnSend` are `true`).
- An empty send does not go ahead (`allowEmptySend` is `false`).
- Files over `maxFileSize` or beyond `maxAttachments` raise `attachmentRejected`.

---

## Edge Cases

- `send()` returns `false` when `beforeSend` cancels, and the draft stays in the input.
- `stop()` does not change `status`. The application sets it after the run ends.
- `updateAttachment` and `removeAttachment` with an unknown `id` do nothing.
- `destroy()` ends active dictation with `stopDictation(false)`, so no transcript is inserted.

---

## Restrictions

- The primitive holds the prompt state only. It does not call a model; the application sends the payload to its own service.
- Dictation needs a `provider` in `dictationSettings`. Without one, dictation does not run.
- Template strings are not sanitised by the primitive. Apply the `ej2-security-standards` rules to any HTML passed to a template.

---

## Best Practices

- Pass the host as the second constructor argument and call `destroy()` when the composer is removed.
- Set `status` to `'Submitted'` or `'Streaming'` while a request runs, and back to `'Ready'` or `'Error'` when it ends.
- In `beforeSend`, read `args.payload` and set `args.cancel` only when the request must not go ahead.
- Read the value with `getPayload()` rather than the DOM.

---

## Differences from the User Guide

- The User Guide shows `new PromptInputPrimitive(options)` followed by `prompt.appendTo('#placeholder')`. The source constructor takes `(options, element)` and renders into `element`, which the spec suite uses. Both forms work because the class extends the ej2-base `Component`.
- The User Guide's property table lists five properties. The source defines the full set above, including templates and icon properties.
- The User Guide says `stop()` stops the response. The source's `stop()` only requests a stop through `beforeStop`; the application ends the run.

---

## Summary

- Create with `new PromptInputPrimitive(options, host)`; release with `destroy()`.
- Cancelable events (`beforeSend`, `beforeStop`, attachment and context events) let the application keep a draft or keep a run going.
- The application owns the send and run logic; the primitive reports events and state.
