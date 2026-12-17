# Undo and Redo

The `undoRedoExtension` registers the `undo` and `redo` commands for navigating the editor history.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Configure undo and redo options](#configure-undo-and-redo-options)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [API references](#api-references)
  - [UndoRedoOptions](#undoredooptions)

## Register the extension

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, undoRedoExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, undoRedoExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Configure undo and redo options

| Option | Description | Default |
|--------|-------------|---------|
| `depth` | Number of history entries to retain. Older entries are dropped once the history overflows, so it can briefly hold more entries than this value. | `30` |
| `newGroupDelay` | Time in milliseconds after which new edits form a new history group. | `300` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, undoRedoExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        undoRedoExtension.configure({
            depth: 50,
            newGroupDelay: 500
        }),
        basicExtensions
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

Place the configured extension before `basicExtensions`; the first registration of an extension wins.

## Commands

| Command | Description |
|---------|-------------|
| `undo()` | Reverts the last change in the history. |
| `redo()` | Re-applies the most recently undone change. |

```ts
editor.commands.undo();

editor.commands.redo();
```

## Keyboard shortcut

| Action | Windows | Mac |
|--------|---------|-----|
| Undo | <kbd>Ctrl</kbd> + <kbd>Z</kbd> | <kbd>⌘</kbd> + <kbd>Z</kbd> |
| Redo | <kbd>Ctrl</kbd> + <kbd>Y</kbd> | <kbd>⌘</kbd> + <kbd>Y</kbd> |

## API references

### UndoRedoOptions

`UndoRedoOptions` — history plugin configuration options.

| Property | Type | Description |
|----------|------|-------------|
| `depth` | `number` | Number of history entries to retain. |
| `newGroupDelay` | `number` | Time in milliseconds after which new edits form a new history group. |
