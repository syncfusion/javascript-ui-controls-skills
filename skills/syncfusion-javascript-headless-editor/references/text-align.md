# Text Align

The `textAlignExtension` registers the `setTextAlign` and `unsetTextAlign` commands for applying and removing block-level text alignment.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Block attributes](#block-attributes)
- [Configure text align options](#configure-text-align-options)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [API references](#api-references)
  - [TextAlignOptions](#textalignoptions)
  - [SetTextAlignPayload](#settextalignpayload)

## Register the extension

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, textAlignExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, textAlignExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Block attributes

| Attribute | Description |
|-----------|-------------|
| `align` | Alignment of the block: `left`, `center`, `right`, or `justify`. Defaults to `null` and is left out of the document JSON while unset. |

## Configure text align options

| Option | Description | Default |
|--------|-------------|---------|
| `types` | Block node types where text alignment is allowed. | `['paragraph', 'heading', 'listItem', 'taskItem']` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, textAlignExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        textAlignExtension.configure({
            types: ['paragraph', 'heading']
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

| Command | Description |
|---------|-------------|
| `setTextAlign({ align })` | Applies the alignment to the alignable blocks in the selection. Accepts `left`, `center`, `right`, or `justify`. |
| `unsetTextAlign()` | Removes the alignment from the alignable blocks in the selection. |

```ts
editor.commands.setTextAlign({ align: 'center' });

editor.commands.unsetTextAlign();
```

## Keyboard shortcut

| Action | Windows | Mac |
|--------|---------|-----|
| Align left | <kbd>Ctrl</kbd> + <kbd>L</kbd> | <kbd>⌘</kbd> + <kbd>L</kbd> |
| Align center | <kbd>Ctrl</kbd> + <kbd>E</kbd> | <kbd>⌘</kbd> + <kbd>E</kbd> |
| Align right | <kbd>Ctrl</kbd> + <kbd>R</kbd> | <kbd>⌘</kbd> + <kbd>R</kbd> |
| Justify | <kbd>Ctrl</kbd> + <kbd>J</kbd> | <kbd>⌘</kbd> + <kbd>J</kbd> |

## API references

This section documents the text-align-related public API surface — extension options and command payloads.

### TextAlignOptions

`TextAlignOptions` — options for the Text Align extension.

| Property | Type | Description |
|----------|------|-------------|
| `types` | `string[]` | Block node types where text alignment is allowed. Override it to limit alignment to a subset of blocks or to add custom blocks, for example a `callout` node. |

### SetTextAlignPayload

`SetTextAlignPayload` — payload for the `setTextAlign` command.

| Property | Type | Description |
|----------|------|-------------|
| `align` | `'left' \| 'center' \| 'right' \| 'justify'` | The alignment to apply. |
