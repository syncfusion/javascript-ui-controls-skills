# Code Block in Syncfusion JavaScript Modern Rich Text Editor

A code block inserts a `<pre>` element at the current selection and tags it with a language identifier for syntax highlighting. Code blocks are reached through the `CodeBlock` built-in toolbar identifier in the Modern Rich Text Editor. There is no slash-command entry for the code block; users reach it through the toolbar or through the `codeBlock` command.

## Table of contents

- [Commands support](#commands-support)
- [Configuring code block](#configuring-code-block)
- [Keyboard shortcut](#keyboard-shortcut)
- [API references](#api-references)

## Commands support

The `codeBlock` command accepts a `CodeBlockCommand` payload (`{ language: string }`). The `language` value is the language identifier applied to the block — common values include `"javascript"`, `"typescript"`, `"html"`, `"css"`, `"python"`, and `"plaintext"`. An empty string applies a plain code block with no specific language annotation.

| Command | Payload | Toolbar item | Keyboard shortcut |
| --- | --- | --- | --- |
| `codeBlock` | `CodeBlockCommand` (`{ language: string }`) | `CodeBlock` | `Ctrl+Shift+B` (Windows) / `⌘ ⇧ B` (macOS) |

Add the `CodeBlock` toolbar item next to the other block-format buttons to expose the command.

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: {
        items: [
            'Bold', 'Italic', 'Underline', '|',
            'Formats', 'Alignment', '|',
            'CodeBlock', 'Quote', 'HorizontalLine', '|',
            'Undo', 'Redo'
        ]
    },
    placeholder: 'Insert code snippets...'
});

editor.appendTo('#editor');
```

## Configuring code block

The following example adds `CodeBlock` alongside the other block-format toolbar identifiers (`Quote`, `HorizontalLine`) so the editor exposes the code block through the toolbar only.

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: {
        items: [
            'Bold', 'Italic', 'Underline', '|',
            'Formats', 'Alignment', '|',
            'CodeBlock', 'Quote', 'HorizontalLine', '|',
            'Undo', 'Redo'
        ]
    },
    placeholder: 'Insert code snippets...'
});

editor.appendTo('#editor');
```

`CodeBlock` needs `codeBlockExtension`, which is part of `standardExtension` but not `basicExtension`. Without it the toolbar item is dropped with a dev-mode warning. The `CodeBlock` item is also accepted in the Text Quick Toolbar array — see [toolbar.md](toolbar.md).

## Keyboard shortcut

| Action | Windows / Linux | macOS | Description |
| :--- | :--- | :--- | :--- |
| **Code Block** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | Converts the block into a preformatted code snippet. |

The default shortcut (`ctrl+shift+b`) can be overridden with the component-level `keyBindings` property:

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: {
        items: ['Bold', 'Italic', 'Link', 'Image', 'Table', 'CodeBlock', '|', 'Undo', 'Redo']
    },
    keyBindings: {
        link: 'ctrl+alt+k',
        image: 'ctrl+alt+i',
        'code-block': 'ctrl+shift+c'
    }
});
```

Modifiers and key values are separated with a `+` symbol. Supported modifier tokens are `ctrl`, `shift`, `alt`, and `meta`. The editor updates the corresponding toolbar button tooltips and accessibility attributes to match your custom key bindings. Shortcuts do nothing when the editor is disabled, `readOnly` is true, or the selection is outside the editor. See [toolbar.md](toolbar.md) for the full set of built-in shortcuts.

## Code block settings

`codeBlockSettings` configures the language dropdown and copy button shown on each code block header.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `defaultLanguage` | `string` | `'plaintext'` | Language applied to new code blocks without an explicit language. Existing language values are preserved. |
| `languages` | `CodeBlockLanguage[]` (`{ language, label }`) | `[]` | Dropdown options on each header. When the list is empty the module falls back to the exported `codeBlockList` (the docs describe a read-only label instead; the source does not do that). Unlisted language values in loaded content are preserved. |
| `languageChange` | `EmitType<CodeBlockLanguageChangeEventArgs>` | — | Raised once after a block's language changes (dropdown, API, undo/redo). Non-cancelable; cancel through `beforeCommandExecute`. |

`CodeBlockLanguageChangeEventArgs` has `language`, `previousLanguage`, `code` (plain text), `codeBlock` (the block element) and an optional `isInteracted` (`true` for a dropdown selection, `false` for API, undo/redo or initial sync). `codeBlockList` is an exported list of ready-made languages (plaintext, C, C#, C++, CSS, Diff, HTML, Java, JavaScript, PHP, Python, Ruby, SQL, TypeScript, XML).

```ts
import { RichTextEditorUI, standardExtension, codeBlockList } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: { items: ['CodeBlock', 'Quote', '|', 'Undo', 'Redo'] },
    codeBlockSettings: {
        defaultLanguage: 'typescript',
        languages: codeBlockList,
        languageChange: (args) => {
            console.log(args.previousLanguage, '->', args.language);
        }
    }
});

editor.appendTo('#editor');
```

The editor does not colour code itself; use `languageChange` to decorate `args.codeBlock` or to run a highlighter on a read-only preview. The `codeBlockLanguage` and `codeBlockCopy` commands back the dropdown and copy button.

For the other block formats see [block-quote.md](block-quote.md), [callout.md](callout.md), [collapsible.md](collapsible.md), and [toolbar.md](toolbar.md).

## API references

API types that back the code-block surface, sourced from the Syncfusion EJ2 TypeScript API reference for `@syncfusion/ej2-richtexteditor-ui`.

### `CodeBlockCommandBuilder`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/codeblockcommandbuilder>

Builder for code block command.

#### Methods

- `apply` — Execute the code block command with set options. Returns `void`.
- `language(lang)` — Set the code language.

  | Parameter | Type | Description |
  | --- | --- | --- |
  | `lang` | `string` | The language code to set |

  Returns `this`.