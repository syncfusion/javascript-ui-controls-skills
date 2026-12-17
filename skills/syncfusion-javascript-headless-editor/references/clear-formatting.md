# Clear Formatting

The `clearFormattingExtension` registers the `clearFormatting` command for removing marks and, optionally, resetting block formatting in the current selection.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [API references](#api-references)
  - [ClearFormattingPayload](#clearformattingpayload)

## Register the extension

The extension adds no nodes, marks, options, or input rules.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, clearFormattingExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, clearFormattingExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

| Command | Description |
|---------|-------------|
| `clearFormatting({ clearMarks?, clearNodes?, ignoreClearable? }?)` | Clears formatting in the selection. By default only inline marks are removed. Set `clearNodes` to also normalize eligible block nodes. |

```ts
// Clear marks
editor.commands.clearFormatting();

// Clear marks and block formatting
editor.commands.clearFormatting({ clearNodes: true });

// Clear block formatting only
editor.commands.clearFormatting({ clearMarks: false, clearNodes: true });
```

## Keyboard shortcut

| Action | Windows | Mac |
|--------|---------|-----|
| Clear formatting | <kbd>Ctrl</kbd> + <kbd>\\</kbd> | <kbd>⌘</kbd> + <kbd>\\</kbd> |

## API references

This section documents the clear-formatting-related public API surface — command payloads.

### ClearFormattingPayload

`ClearFormattingPayload` — optional payload accepted by the `clearFormatting` command.

| Property | Type | Description |
|----------|------|-------------|
| `clearMarks` | `boolean` | Remove inline marks. Defaults to `true`. |
| `clearNodes` | `boolean` | Normalize eligible block nodes. Defaults to `false`. |
| `ignoreClearable` | `boolean` | Whether to remove links that are normally preserved by clear formatting. Defaults to `false`. |
