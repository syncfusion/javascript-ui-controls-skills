# Counter

The `counterExtension` reports live character and word counts for the document and can enforce optional character and word limits. It adds no nodes, marks, or commands.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Read counts](#read-counts)
- [Configure counter options](#configure-counter-options)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [API references](#api-references)
  - [CounterExtensionOptions](#counterextensionoptions)
  - [CountUnitOptions](#countunitoptions)
  - [CountReadOptions](#countreadoptions)
  - [CounterStorage](#counterstorage)
  - [CountMode](#countmode)

## Register the extension

The counter extension is not part of the basic preset.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, counterExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, counterExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Read counts

Counts are computed when read, so they are always current. They are not stored in the document.

```ts
const characters: number = editor.storage.counter.characters();
const words: number = editor.storage.counter.words();

// Measure by ProseMirror node size instead of text
const nodeSize: number = editor.storage.counter.characters({ mode: 'nodeSize' });
```

## Configure counter options

| Option | Description | Default |
|--------|-------------|---------|
| `mode` | How characters are measured: `'textSize'` or `'nodeSize'`. Also used for limit enforcement. | `'textSize'` |
| `characters` | Character limit, as [`CountUnitOptions`](#countunitoptions). | No limit |
| `words` | Word limit, as [`CountUnitOptions`](#countunitoptions). | No limit |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, counterExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        counterExtension.configure({
            characters: { limit: 500 },
            words: { limit: 100, autoTrim: false }
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

Typing, paste, and other insertions are blocked once a configured limit is reached. A transaction that replaces the whole document with more content than allowed is trimmed to fit, unless `autoTrim` is `false`.

## Commands

The extension registers no commands. Read counts through `editor.storage.counter`.

## Keyboard shortcut

The extension defines no keyboard shortcuts.

## Input rules

The extension defines no input rules.

## API references

This section documents the counter-related public API surface — extension options, read options, and storage.

### CounterExtensionOptions

`CounterExtensionOptions` — options for the Counter extension.

| Property | Type | Description |
|----------|------|-------------|
| `mode` | `CountMode` | Measurement used when a count is read without an explicit mode. |
| `characters` | `CountUnitOptions` | Character limit. |
| `words` | `CountUnitOptions` | Word limit. |

### CountUnitOptions

`CountUnitOptions` — limit for one count unit.

| Property | Type | Description |
|----------|------|-------------|
| `limit` | `number` | Maximum size. Omit it or use a value below `0` for no limit. `0` allows no content. |
| `autoTrim` | `boolean` | Trims content set programmatically back to the limit. Defaults to `true`. When `false`, such a transaction is left unchanged. |

### CountReadOptions

`CountReadOptions` — arguments for one count read.

| Property | Type | Description |
|----------|------|-------------|
| `mode` | `CountMode` | Overrides the configured mode for this read. |
| `node` | `EditorNode` | Node to measure instead of the whole document. |

### CounterStorage

`CounterStorage` — read as `editor.storage.counter`.

| Method | Description | Returns |
|--------|-------------|---------|
| `characters(options?)` | Characters in the document or in `options.node`. In `textSize` mode every code point counts, including spaces, and a newline between blocks counts as one. In `nodeSize` mode it returns the node size. | `number` |
| `words(options?)` | Words in the document or in `options.node`. A word is a run of letters or numbers, in both modes. | `number` |

Both methods return `0` when the editor has no document.

### CountMode

`CountMode` — `'textSize'` counts characters in plain text and ignores document structure. `'nodeSize'` counts the node size, including structural nodes. The mode affects character counts only.
