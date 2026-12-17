# Indent and Outdent

The `indentOutdentExtension` registers the `indent` and `outdent` commands and the <kbd>Tab</kbd>, <kbd>Shift</kbd> + <kbd>Tab</kbd>, and <kbd>Backspace</kbd> handling for structural indentation.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Block attributes](#block-attributes)
- [Configure the Tab key](#configure-the-tab-key)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)

## Register the extension

The editor registers `indentOutdentExtension` automatically when the `enableTabKey` configuration is `true` (the default). Register it manually only when `enableTabKey` is `false` and you still need to call `indent()` or `outdent()` programmatically.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, indentOutdentExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, indentOutdentExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Block attributes

| Attribute | Description |
|-----------|-------------|
| `indent` | Indentation level of the block. Defaults to `0` and is left out of the document JSON while at the default. |

## Configure the Tab key

The extension has no options of its own. The <kbd>Tab</kbd> behavior follows the editor `enableTabKey` configuration, which is read on every key press, so `editor.setOptions({ enableTabKey })` takes effect immediately.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, indentOutdentExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, indentOutdentExtension],
    enableTabKey: true
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

| Command | Description |
|---------|-------------|
| `indent()` | Increases the indentation of the current block or selection by one step. |
| `outdent()` | Decreases the indentation of the current block or selection by one step. Has no effect when the block is already at the root indent. |

```ts
editor.commands.indent();

editor.commands.outdent();
```

## Keyboard shortcut

<kbd>Tab</kbd> and <kbd>Shift</kbd> + <kbd>Tab</kbd> dispatch by the content under the cursor, in this priority:

1. List item: indents or outdents the list item, including inside table cells.
2. Table cell: moves to the next or previous cell. <kbd>Tab</kbd> in the last cell inserts a row.
3. Indentable block: runs `indent()` or `outdent()`.
4. Plain block: with `enableTabKey` set to `true`, <kbd>Tab</kbd> inserts 4 spaces and <kbd>Shift</kbd> + <kbd>Tab</kbd> removes 4 trailing spaces.

| Action | Windows | Mac |
|--------|---------|-----|
| Indent | <kbd>Tab</kbd> | <kbd>Tab</kbd> |
| Outdent | <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> |
| Outdent at the start of an indented block (not a list item) | <kbd>Backspace</kbd> | <kbd>Backspace</kbd> |
