# Format Painter

The `formatPainterExtension` copies the formatting (marks and block format) of the current selection and applies it to another selection, either once or repeatedly (sticky).

## Table of Contents

- [Register the extension](#register-the-extension)
- [Configure format painter options](#configure-format-painter-options)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [Events](#events)
- [Storage](#storage)
- [API references](#api-references)
  - [FormatPainterOptions](#formatpainteroptions)
  - [FormatPainterFilter](#formatpainterfilter)
  - [FormatPainterFilterItem](#formatpainterfilteritem)
  - [FormatPainterShortcuts](#formatpaintershortcuts)
  - [CopyFormatPayload](#copyformatpayload)
  - [FormatPainterStorage](#formatpainterstorage)
  - [CopiedFormat](#copiedformat)
  - [FormatPainterModeChangeEventArgs](#formatpaintermodechangeeventargs)
  - [FormatPaintedEventArgs](#formatpaintedeventargs)

## Register the extension

The extension adds no nodes or marks. It copies the formatting of the marks and blocks registered in the editor, so register it together with the formatting extensions.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, formatPainterExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, formatPainterExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

When the editor is mounted, the root element carries the attribute `data-format-painter="once"` or `data-format-painter="sticky"` while painting is active. The attribute is absent when idle.

## Configure format painter options

| Option | Description | Default |
|--------|-------------|---------|
| `include` | Narrows what can be copied and painted. | All eligible formats |
| `exclude` | Formats that are never copied or overwritten. | `{ marks: ['link', 'commentThread', 'trackedDeletion'] }` |
| `filter` | Final per-item decision, applied after `include` and `exclude`. | - |
| `shortcuts` | Key bindings for copy and paste. Use `false` to unbind a key. | `{ copy: 'Mod-Alt-c', paste: 'Mod-Alt-v' }` |
| `escape` | Behavior of <kbd>Escape</kbd> while painting: `'stop'`, `'clear'`, or `'none'`. | `'stop'` |
| `autoApplyOn` | `'pointerup'` paints automatically after a pointer selection while active. | `'none'` |
| `activeAttribute` | Root attribute set to `once` or `sticky` while active. `false` disables it. | `'data-format-painter'` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, formatPainterExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        formatPainterExtension.configure({
            exclude: { attributes: { textStyle: ['color'] } },
            autoApplyOn: 'pointerup'
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

To copy inline formats only, use `exclude: { blocks: ['*'] }`.

## Commands

| Command | Description |
|---------|-------------|
| `copyFormat({ mode? })` | Captures the format at the selection and starts painting. `mode` is `'once'` (default), `'sticky'`, or `'none'` (capture without starting). |
| `pasteFormat()` | Applies the copied format to the selection, including blockquote and code block formats. |
| `stopFormatPainter()` | Returns to idle and keeps the copied format. |
| `clearCopiedFormat()` | Returns to idle and discards the copied format. |

```ts
editor.commands.copyFormat({ mode: 'sticky' });
editor.commands.pasteFormat();
editor.commands.stopFormatPainter();
```

## Keyboard shortcut

| Action | Windows | Mac |
|--------|---------|-----|
| Copy format | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd> | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>C</kbd> |
| Paste format | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>V</kbd> |
| Stop or clear painting | <kbd>Escape</kbd> | <kbd>Escape</kbd> |

The copy shortcut runs `copyFormat({ mode: 'none' })`. <kbd>Escape</kbd> runs `stopFormatPainter()` (or `clearCopiedFormat()` when `escape` is `'clear'`) and is ignored while idle. Change the copy and paste keys with the `shortcuts` option.

## Input rules

The extension defines no input rules.

## Events

Subscribe with `editor.on()`.

| Event | Payload | When |
|-------|---------|------|
| `formatPainterModeChange` | `FormatPainterModeChangeEventArgs` | A command changes the stored mode. |
| `formatPainted` | `FormatPaintedEventArgs` | A paste applies a copied format, including a selection that already matches. |

```ts
editor.on('formatPainterModeChange', (args) => {
    console.log(args.previousMode, '->', args.mode);
});
```

## Storage

```ts
const mode: string = editor.storage.formatPainter.mode;      // 'idle' | 'once' | 'sticky'
const copied = editor.storage.formatPainter.copied;           // CopiedFormat | null
```

The copied format is local to the editor instance and is not synchronized in collaboration.

## API references

This section documents the format-painter-related public API surface — extension options, command payloads, events, and other types specific to this extension.

### FormatPainterOptions

`FormatPainterOptions` — options for the Format Painter extension.

| Property | Type | Description |
|----------|------|-------------|
| `include` | `FormatPainterFilter` | Narrows what can be copied and painted. |
| `exclude` | `FormatPainterFilter` | Formats that are never copied or overwritten. |
| `filter` | `(item: FormatPainterFilterItem) => boolean` | Final per-item decision. |
| `shortcuts` | `FormatPainterShortcuts` | Copy and paste key bindings. |
| `escape` | `'stop' \| 'clear' \| 'none'` | <kbd>Escape</kbd> behavior while painting. |
| `autoApplyOn` | `'pointerup' \| 'none'` | Automatic painting after a pointer selection. |
| `activeAttribute` | `string \| false` | Root attribute reflecting the active mode. |

### FormatPainterFilter

`FormatPainterFilter` — selects marks, blocks, and attributes.

| Property | Type | Description |
|----------|------|-------------|
| `marks` | `string[]` | Mark names, for example `['bold', 'textStyle']`. |
| `blocks` | `string[]` | Block node names, for example `['heading', 'blockquote', 'codeBlock']`. `'*'` means all blocks. |
| `attributes` | `Record<string, string[]>` | Attribute keys per mark or block name, for example `{ textStyle: ['color'] }`. |

### FormatPainterFilterItem

`FormatPainterFilterItem` — item passed to the `filter` callback.

| Property | Type | Description |
|----------|------|-------------|
| `kind` | `'mark' \| 'block'` | Whether the item is a mark or a block. |
| `type` | `string` | Mark or block name. |
| `attrs` | `Record<string, unknown>` | Attributes being copied or applied. |

### FormatPainterShortcuts

`FormatPainterShortcuts` — key bindings. `Mod` is <kbd>Ctrl</kbd> on Windows and <kbd>⌘</kbd> on Mac.

| Property | Type | Description |
|----------|------|-------------|
| `copy` | `string \| false` | Key for copying the format. `false` unbinds it. |
| `paste` | `string \| false` | Key for pasting the format. `false` unbinds it. |

### CopyFormatPayload

`CopyFormatPayload` — payload for `copyFormat`.

| Property | Type | Description |
|----------|------|-------------|
| `mode` | `'once' \| 'sticky' \| 'none'` | Painting mode started after copying. |

### FormatPainterStorage

`FormatPainterStorage` — read as `editor.storage.formatPainter`.

| Property | Type | Description |
|----------|------|-------------|
| `mode` | `FormatPainterMode` | `'idle'`, `'once'`, or `'sticky'`. |
| `copied` | `CopiedFormat \| null` | The copied format. |

### CopiedFormat

`CopiedFormat` — snapshot captured by `copyFormat`.

| Property | Type | Description |
|----------|------|-------------|
| `marks` | `CopiedMark[]` | Copied marks, each with `type` and `attrs`. |
| `block` | `CopiedBlockFormat \| null` | Copied block format. |

`CopiedBlockFormat` has `type` (`'paragraph'`, `'heading'`, or `'codeBlock'`), `level?`, `align`, `indent`, `lineHeight`, `list` (`CopiedListFormat \| null`, with `type` of `'bullet'`, `'ordered'`, or `'task'` and `listStyleType`), and `wrapper` (`'blockquote' \| null`).

### FormatPainterModeChangeEventArgs

`FormatPainterModeChangeEventArgs` — payload of `formatPainterModeChange`.

| Property | Type | Description |
|----------|------|-------------|
| `previousMode` | `FormatPainterMode` | Mode before the change. |
| `mode` | `FormatPainterMode` | Mode after the change. |
| `hasCopiedFormat` | `boolean` | Whether a copied format is stored. |

### FormatPaintedEventArgs

`FormatPaintedEventArgs` — payload of `formatPainted`.

| Property | Type | Description |
|----------|------|-------------|
| `ranges` | `Array<{ from: number; to: number }>` | Ranges the format was applied to. |
| `marks` | `string[]` | Names of the applied marks. |
| `blockApplied` | `boolean` | Whether a block format was applied. |
| `mode` | `FormatPainterMode` | Mode when the paste ran. |
