# Block Container

The `blockContainerExtension` registers the `blockContainer` node, a generic structural wrapper that preserves HTML block wrappers (`div`, `section`, `article`, `header`, `footer`, `main`, `nav`, `aside`, or custom wrappers) holding block content.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Node attributes](#node-attributes)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [API references](#api-references)

## Register the extension

The extension is not part of `basicExtensions`; register it explicitly alongside the extensions that provide its block children. An editor that loads or edits a document containing a `blockContainer` node must register it. A wrapper that holds only inline content becomes a paragraph instead.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, blockContainerExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, blockContainerExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Node attributes

| Attribute | Description |
|-----------|-------------|
| `dir` | Text direction of the original wrapper. Defaults to `null` and is left out of the document JSON while unset. |
| `lang` | Language of the original wrapper. Defaults to `null` and is left out of the document JSON while unset. |

The node renders as a `<div>` and is parsed from `div[data-block-container="true"]`. The extension has no configurable options.

## Commands

This extension registers no commands or input rules.

## Keyboard shortcut

| Action | Windows | Mac |
|--------|---------|-----|
| Join with the previous container, or lift the block out of the container (cursor at the start of its first block) | <kbd>Backspace</kbd> | <kbd>Backspace</kbd> |
| Join with the next container (cursor at the end of its last block) | <kbd>Delete</kbd> | <kbd>Delete</kbd> |

Pressing <kbd>Enter</kbd> in an empty last block leaves the container.

## API references

`blockContainerExtension` is the only export. It is an `ExtensionDefinition` with no options.
