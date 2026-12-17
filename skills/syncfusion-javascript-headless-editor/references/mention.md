# Mention

The `mentionExtension` registers the `mention` inline atom node for referencing users or other entities, rendered as `@Label`. The extension stores and inserts mentions only. Trigger detection and the suggestion popup are left to the application.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Node attributes](#node-attributes)
- [Configure mention options](#configure-mention-options)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [API references](#api-references)
  - [MentionOptions](#mentionoptions)
  - [InsertMentionPayload](#insertmentionpayload)
  - [MentionAttributes](#mentionattributes)
  - [MentionPastePolicy](#mentionpastepolicy)

## Register the extension

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, mentionExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, mentionExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Node attributes

| Attribute | Description |
|-----------|-------------|
| `id` | Stable application identity, for example a user ID. Required. |
| `label` | Display name snapshot, without the prefix character. Required. |
| `kind` | Kind of mention. Defaults to `user` and is omitted from JSON and HTML when it is the default. |

The node renders as `<span data-mention-id="user-123">@Manikandan</span>`. `data-mention-kind` is added only when `kind` is not `user`. Plain text output (`getText()`) is `@Manikandan`.

## Configure mention options

| Option | Description | Default |
|--------|-------------|---------|
| `char` | Prefix rendered before the label and used in plain text. | `'@'` |
| `maxIdLength` | Maximum length of `id`. | `256` |
| `maxLabelLength` | Maximum length of `label`. | `256` |
| `validateId` | Application policy for the `id` format. Checks syntax only, not authorization. | - |
| `pastePolicy` | How mention spans in pasted HTML are treated: `'text'` or `'trusted'`. | `'text'` |
| `isTrustedSource` | Decides per paste whether the HTML is trusted. Used with `pastePolicy: 'trusted'`. | - |
| `allowedMarks` | Marks that may wrap a mention. Other marks are removed. | `['trackedInsertion', 'trackedDeletion', 'commentThread']` |
| `ariaLabel` | Returns the text announced by screen readers. Use it to localize. | `(label) => 'Mention: ' + label` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, mentionExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        mentionExtension.configure({
            char: '#',
            validateId: (id: string): boolean => /^user-\d+$/.test(id),
            ariaLabel: (label: string): string => 'Erwähnung: ' + label
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

| Command | Description |
|---------|-------------|
| `insertMention(payload)` | Inserts a mention, replacing `range` (or the current selection). Returns `false` and changes nothing when the attributes are invalid, the range is out of bounds or spans blocks, `expectedText` no longer matches, or the position is in a code block, inline code, or a link. |

```ts
// The user typed "@mani" at positions 10-15. Replace it with a mention.
editor.commands.insertMention({
    id: 'user-123',
    label: 'Manikandan',
    range: { from: 10, to: 15 },
    expectedText: '@mani'
});

// Dry run
const allowed: boolean = editor.can().insertMention({ id: 'user-123', label: 'Manikandan' });
```

## Keyboard shortcut

| Action | Windows | Mac |
|--------|---------|-----|
| Remove the adjacent mention before the cursor | <kbd>Backspace</kbd> | <kbd>Backspace</kbd> |
| Remove the adjacent mention after the cursor | <kbd>Delete</kbd> | <kbd>Delete</kbd> |

The whole mention is removed in one step when the selection is empty and the cursor is next to it.

## Input rules

The extension defines no input rules.

## API references

This section documents the mention-related public API surface — extension options, command payloads, and other types specific to this node.

### MentionOptions

`MentionOptions` — options for the Mention extension.

| Property | Type | Description |
|----------|------|-------------|
| `char` | `string` | Prefix character. Never stored in `label`. |
| `maxIdLength` | `number` | Maximum `id` length. |
| `maxLabelLength` | `number` | Maximum `label` length. |
| `validateId` | `(id: string) => boolean` | Application ID syntax policy. |
| `pastePolicy` | `MentionPastePolicy` | Paste handling for mention spans. |
| `isTrustedSource` | `(html: string) => boolean` | Decides whether clipboard HTML is trusted. |
| `allowedMarks` | `string[]` | Marks allowed on a mention. |
| `ariaLabel` | `(label: string, kind: string) => string` | Accessible name of a rendered mention. |

### InsertMentionPayload

`InsertMentionPayload` — payload for `insertMention`.

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Stable application-defined identity. Required. |
| `label` | `string` | Display label without the prefix character. Required. |
| `kind` | `string` | Mention kind. Defaults to `'user'`. |
| `range` | `{ from: number; to: number }` | Range to replace, usually the typed query. `from` is inclusive and `to` is exclusive. Defaults to the current selection. |
| `expectedText` | `string` | Text the range must still contain, for example `'@mani'`. The command is rejected when the live text differs. |

### MentionAttributes

`MentionAttributes` — attributes of the `mention` node (`id`, `label`, and optional `kind`).

### MentionPastePolicy

`MentionPastePolicy` — `'text'` or `'trusted'`. With `'text'`, mention spans from other sources paste as plain text, while copies from an editor with the same schema keep their structure. With `'trusted'`, spans are kept only when `isTrustedSource` approves the HTML. Without `isTrustedSource`, nothing is trusted.
