# Advanced Features & Patterns

## Table of Contents

- [Placeholder Configuration](#placeholder-configuration)
  - [Overview](#overview)
  - [Register the Extension](#register-the-extension)
  - [Configuration Options](#configuration-options)
  - [Configure Placeholder](#configure-placeholder)
  - [Dynamic Placeholders](#dynamic-placeholders)
  - [Update Placeholders at Runtime](#update-placeholders-at-runtime)
  - [API references](#api-references)
- [Text Alignment, Indentation, and History](#text-alignment-indentation-and-history)
- [Advanced Command Patterns](#advanced-command-patterns)
  - [Pattern 1: Command Availability Checking](#pattern-1-command-availability-checking)
  - [Pattern 2: Multi-Step Formatting](#pattern-2-multi-step-formatting)
  - [Pattern 3: Set and Move the Selection](#pattern-3-set-and-move-the-selection)

## Placeholder Configuration

### Overview

The `placeholderExtension` displays hint text inside empty editor nodes to guide users where content should be entered.

### Register the Extension

```ts
import { HeadlessEditor, basicExtensions, placeholderExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, placeholderExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `placeholder` | Hint text shown in empty nodes. Can be a static string or a function that returns text based on the node context. | `'Write something...'` |
| `emptyNodeClass` | CSS class applied to empty nodes. Can be a static class name or a function that returns a class name based on the node context. | `'e-placeholder-is-empty'` |
| `emptyEditorClass` | CSS class applied to the editor root element when the entire editor is empty. | `'e-placeholder-is-editor-empty'` |
| `dataAttribute` | HTML data attribute name used to store the placeholder text on DOM elements. The value can be read by CSS `::before` pseudo-elements. | `'data-placeholder'` |
| `showOnlyCurrent` | When `true`, the placeholder is shown only for the node containing the active cursor. | `true` |
| `showOnlyWhenEditable` | When `true`, the placeholder is displayed only when the editor is in editable mode. | `true` |
| `includeChildren` | When `true`, the placeholder is shown for parent nodes containing only empty child nodes. | `true` |
| `showOnlyWhenEditorEmpty` | When `true`, the placeholder is shown only when the entire editor is empty. | `true` |

### Configure Placeholder

```ts
import { HeadlessEditor, basicExtensions, placeholderExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        placeholderExtension.configure({
            placeholder: 'Start typing...',
            emptyNodeClass: 'is-empty',
            showOnlyCurrent: true
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

The `placeholder` and `emptyNodeClass` options accept either a string or a function that returns a string.

### Dynamic Placeholders

Use a function to render context-specific hints. The callback receives `{ nodeType }` and returns the text for that node type. Returning an empty string shows no placeholder for that node type.

```ts
import { HeadlessEditor, basicExtensions, placeholderExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        placeholderExtension.configure({
            placeholder: (context: { nodeType: string }): string => {
                const hints: Record<string, string> = {
                    paragraph: 'Write anything...',
                    heading1: 'Title'
                };
                return hints[context.nodeType] ?? '';
            }
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

Node types are the resolved type of an empty block: `paragraph`, `heading1`..`heading6`, `blockquote`, `callout`, `codeBlock`, `image`, `collapsibleHeader`, `collapsibleBody`, `bulletList`, `orderedList`, `taskList`, `tableCell`, and `tableHeader`. A list item resolves to its list.

### Update Placeholders at Runtime

`editor.storage.placeholder` (typed as `PlaceholderStorage`) changes placeholders without recreating the editor.

| Method | Description |
|--------|-------------|
| `setPlaceholder(value)` | Sets the global placeholder (`string`). `null` restores the initially configured string or callback. Node-specific placeholders are kept. |
| `setNodePlaceholder(map)` | Overrides the listed node types (`Record<string, string \| null>`). `null` removes that override. Other node types are unchanged. |
| `getPlaceholder()` | Returns the effective text for every node type as `Record<string, string>`. |

```ts
import type { PlaceholderStorage } from '@syncfusion/ej2-headless-editor';

const placeholders = editor.storage.placeholder as PlaceholderStorage;
placeholders.setNodePlaceholder({ heading1: 'Enter document title...' });
placeholders.setNodePlaceholder({ heading1: null }); // restore the global fallback
placeholders.setPlaceholder('Start typing...');
const effective = placeholders.getPlaceholder();
```

### API references

#### PlaceholderOptions

`PlaceholderOptions` — configuration options for the Placeholder extension. The Placeholder extension displays hint text in empty nodes or when the entire editor is empty, improving user experience by showing where content should be entered.

| Property | Type | Description |
|----------|------|-------------|
| `dataAttribute` | `string` | HTML data attribute name used to store the placeholder text on DOM elements. The placeholder value is stored as a data attribute for accessibility and CSS `::before` pseudo-element rendering. |
| `emptyEditorClass` | `string` | CSS class applied to the editor root element when the entire editor is empty. Applied at the document level, enabling distinct styling for the empty-editor state (e.g., larger placeholder text, different background color). |
| `emptyNodeClass` | `string \| Object` | CSS class applied to nodes that are empty and should display placeholder text. Can be a static class name string or a function that generates class names dynamically. Used for styling empty placeholders with CSS. |
| `htmlAttributes` | `Readonly<Record<string, string>>` | HTML attributes applied to the rendered DOM element (class, data-*, etc.). |
| `includeChildren` | `boolean` | When `true`, placeholder is shown for parent nodes containing only empty child nodes. When `false`, placeholders appear only on leaf-level empty nodes. |
| `placeholder` | `string \| Object` | The placeholder text to display in empty nodes or the editor. Can be a static string or a function that dynamically generates text based on the node context. Useful for displaying context-specific hints like "Write your intro…" for introduction sections. |
| `showOnlyCurrent` | `boolean` | When `true`, placeholder is shown only for the current (focused) node. Reduces visual clutter by hiding placeholders for all other empty nodes, showing only the placeholder for the node containing the active cursor. |
| `showOnlyWhenEditable` | `boolean` | When `true`, placeholder is displayed only when the editor is in editable mode. When `false`, placeholders appear even in read-only editors. |
| `showOnlyWhenEditorEmpty` | `boolean` | When `true`, placeholder is shown only when the entire editor is empty (no content at all). Useful for showing a global "Start typing here…" message only when the document has no content. |

---

## Text Alignment, Indentation, and History

These features have dedicated references:

- [text-align.md](text-align.md)
- [indent-outdent.md](indent-outdent.md)
- [undo-redo.md](undo-redo.md)

---

## Advanced Command Patterns

### Pattern 1: Command Availability Checking

Always check if a command is available before executing:

```ts
// Check if bold can be applied
if (editor.can().toggleBold()) {
    editor.commands.toggleBold();
}

// Dry-run a whole chain
if (editor.chain().setSelection({ from: 1, to: 5 }).canRun()) {
    // Safe to run the same chain
    editor.chain().setSelection({ from: 1, to: 5 }).run();
}
```

### Pattern 2: Multi-Step Formatting

Execute commands in sequence with chaining:

```ts
const result = editor.chain()
    .setSelection({ from: 1, to: 5 })
    .insertText({ text: 'Hi' })
    .run();

if (result.success) {
    // The chain ran and updated state
} else if (result.reason === 'aborted') {
    // A step's availability check failed; nothing changed
} else {
    // The chain was empty
}
```

### Pattern 3: Set and Move the Selection

Use `setSelection({ from, to })` to position the cursor or a range. The `from` and `to` values are document positions, not character indexes:

```ts
// Collapse to a cursor position
editor.commands.clearSelection();

// Select a range
editor.commands.setSelection({ from: 1, to: 5 });
```

> `setContent(html)` and `setDocument(doc)` both reset the selection to the start of the new document. Re-apply the selection with `setSelection` after a replace if you need to keep the user's position.
