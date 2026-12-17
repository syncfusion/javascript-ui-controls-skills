# Block Formatting in Syncfusion JavaScript Modern Rich Text Editor

Paragraph-level formatting for `RichTextEditorUI`: headings and paragraphs (`Formats`), blockquote, callouts, code blocks, collapsible blocks, text alignment, indent/outdent and horizontal lines. Each block feature is an extension; its toolbar item is dropped (with a console warning) when the extension is not loaded. Lists are covered in [lists.md](lists.md); line height in [text-formatting.md](text-formatting.md).

## Table of contents

- [Setup rules](#setup-rules)
- [Feature map](#feature-map)
- [Headings and paragraphs (Formats)](#headings-and-paragraphs-formats)
- [Blockquote](#blockquote)
- [Callout blocks](#callout-blocks)
- [Code blocks](#code-blocks)
- [Collapsible blocks](#collapsible-blocks)
- [Text alignment](#text-alignment)
- [Indent and outdent](#indent-and-outdent)
- [Horizontal line](#horizontal-line)
- [Slash command items for blocks](#slash-command-items-for-blocks)
- [Markdown auto-format triggers](#markdown-auto-format-triggers)
- [Block commands from code](#block-commands-from-code)
- [Intercepting block commands](#intercepting-block-commands)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Setup rules

- Import from `@syncfusion/ej2-richtexteditor-ui`; import the theme CSS once in your entry file:
  ```ts
  import '@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
  ```
- No `extensions` option (or `[]`) loads `basicExtension`. A non-empty `extensions` array **replaces** it, so always include `basicExtension` (or `standardExtension`) when you add individual extensions.
- Loading an extension does not add its toolbar item; add the item string to `toolbarSettings.items`.

## Feature map

| Feature | Toolbar item(s) | Extension | Preset | Command builder |
| --- | --- | --- | --- | --- |
| Headings / paragraph | `Formats` (dropdown), `Paragraph`, `Heading 1`..`Heading 4` | `formatsExtension` | basic | `paragraph()`, `heading1()`..`heading4()` |
| Blockquote | `Quote` | `quoteExtension` | basic | `blockQuote()` |
| Horizontal line | `HorizontalLine` | `horizontalRuleExtension` | basic | `horizontalRule()` |
| Callout | `Callout` (split button), `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, `CalloutNote` | `calloutExtension` | standard | `callout().callout(variant)` |
| Code block | `CodeBlock` | `codeBlockExtension` | standard | `codeBlock().language(lang)` |
| Collapsible | `Collapsible` (dropdown) | `collapsibleExtension` | standard | `collapsible().triggerType(...).level(...)` |
| Alignment | `Alignment` (dropdown), `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify` | `alignmentExtension` | standard | `setTextAlign().align(...)` |
| Indent / outdent | `Indent`, `Outdent` | `indentOutdentExtension` | standard | `indent()`, `outdent()` |

Heading levels stop at 4: there is no `Heading 5`/`Heading 6` item or `heading5()` command. Names that do not exist in this editor: `Blockquote` as a toolbar item (use `Quote`; `Blockquote` is the slash item), `Alignments`, `InsertCode`, `HorizontalRule` as a toolbar item (use `HorizontalLine`).

## Headings and paragraphs (Formats)

`Formats` is a dropdown that turns the current block into a paragraph or Heading 1-4. The single items `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` can be placed directly on the toolbar (note the space in `'Heading 1'`).

### format property

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string` | `null` | Width of the Formats dropdown |
| `items` | `ToolbarSubItem[]` | Paragraph, Heading 1, Heading 2, Heading 3, Heading 4 | Dropdown entries |

Each item: `{ id, text, command }` where `command` is `'paragraph' | 'heading1' | 'heading2' | 'heading3' | 'heading4'`. Default items:

```ts
[
    { id: 'Paragraph', text: 'Paragraph', command: 'paragraph' },
    { id: 'Heading 1', text: 'Heading 1', command: 'heading1' },
    { id: 'Heading 2', text: 'Heading 2', command: 'heading2' },
    { id: 'Heading 3', text: 'Heading 3', command: 'heading3' },
    { id: 'Heading 4', text: 'Heading 4', command: 'heading4' }
]
```

```ts
import { RichTextEditorUI, FormatModel, ToolbarSettingsModel } from '@syncfusion/ej2-richtexteditor-ui';

// Rename entries and limit to three levels.
const format: FormatModel = {
    width: '140px',
    items: [
        { id: 'Paragraph', text: 'Body text', command: 'paragraph' },
        { id: 'Heading 1', text: 'Title', command: 'heading1' },
        { id: 'Heading 2', text: 'Section', command: 'heading2' }
    ]
};

const toolbarSettings: ToolbarSettingsModel = { items: ['Formats', '|', 'Bold', 'Italic', '|', 'Heading 1', 'Heading 2'] };

const editor: RichTextEditorUI = new RichTextEditorUI({ format: format, toolbarSettings: toolbarSettings });
editor.appendTo('#editor');
```

Heading commands: `editor.commands().heading2().apply()`, `editor.commands().paragraph().apply()`.

## Blockquote

`Quote` (basic preset) toggles the current block between a blockquote and a paragraph. Command: `blockQuote()` (capital Q). Slash item: `Blockquote`. Auto-format: `> ` at the start of a paragraph. No default keyboard shortcut. See [block-quote.md](block-quote.md).

```ts
import { RichTextEditorUI, ToolbarSettingsModel } from '@syncfusion/ej2-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = { items: ['Formats', 'Quote', '|', 'Bold', 'Italic'] };

const editor: RichTextEditorUI = new RichTextEditorUI({
    toolbarSettings: toolbarSettings,
    value: '<blockquote><p>Simplicity is the soul of efficiency.</p></blockquote><p>Body text</p>'
});
editor.appendTo('#editor');
```

## Callout blocks

A callout is a highlighted block for tips, warnings and notes. Extension: `calloutExtension` (standard). See [callout.md](callout.md).

| Variant (`callout()` arg) | Toolbar item | Slash item |
| --- | --- | --- |
| `'info'` | `CalloutInfo` | `Info` |
| `'success'` | `CalloutSuccess` | `Success` |
| `'warning'` | `CalloutWarning` | `Warning` |
| `'error'` | `CalloutError` | `Error` |
| `'note'` | `CalloutNote` | `Note` |

`Callout` is a split button whose dropdown lists all five variants (Info, Warning, Error, Success, Note). There are no callout settings (no custom variants, colors or icons through the API); style variants with CSS if needed.

```ts
import { RichTextEditorUI, basicExtension, calloutExtension, ToolbarSettingsModel } from '@syncfusion/ej2-richtexteditor-ui';

// Either the dropdown, or individual variants (or both).
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Formats', '|', 'Callout', '|', 'CalloutInfo', 'CalloutWarning', 'CalloutNote']
};

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, calloutExtension],
    toolbarSettings: toolbarSettings
});
editor.appendTo('#editor');
```

From code: `editor.commands().callout().callout('warning').apply();` The builder defaults to `'info'` when `.callout()` is not chained.

## Code blocks

Multi-line code in a monospace block with a header holding a language dropdown and a copy button. Extension: `codeBlockExtension` (standard). Toolbar item: `CodeBlock`. Shortcut: Ctrl + Shift + B. Auto-format: three backticks at the start of a paragraph. There is no `CodeBlock` slash command item. See [codeblock.md](codeblock.md).

### codeBlockSettings (`CodeBlockSettingsModel`)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `defaultLanguage` | `string` | `'plaintext'` | Language of new code blocks. Existing blocks keep their language |
| `languages` | `CodeBlockLanguage[]` | `[]` (see note) | Options in each code block's language dropdown: `{ language: string; label: string }` |
| `languageChange` | `EmitType<CodeBlockLanguageChangeEventArgs>` | - | Raised once after a block's language changed (dropdown, API, undo/redo). Not cancelable; cancel via `beforeCommandExecute` |

Note: the model default of `languages` is `[]`, but the code block module falls back to the exported `codeBlockList` (15 languages: Plain text, C, C#, C++, CSS, Diff, HTML, Java, JavaScript, PHP, Python, Ruby, SQL, TypeScript, XML) when `languages` is empty. The user guide states that an empty list shows a read-only label without a dropdown; the source does not do that.

`codeBlockList` is exported so you can extend it: `languages: [...codeBlockList, { language: 'json', label: 'JSON' }]`. A language value in loaded content that is not in the list is kept.

`CodeBlockLanguageChangeEventArgs`:

| Field | Type | Description |
| --- | --- | --- |
| `language` | `string` | New language |
| `previousLanguage` | `string` | Previous language (`null` when the block had none) |
| `code` | `string` | Plain text of the block (whitespace preserved) |
| `codeBlock` | `HTMLElement` | The code block element |
| `isInteracted` | `boolean` (optional) | `true` for a dropdown selection, `false` for API/undo/redo/initial sync |

### Basic code block with selected languages

```ts
import {
    RichTextEditorUI, basicExtension, codeBlockExtension, codeBlockList,
    CodeBlockSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-richtexteditor-ui';

const codeBlockSettings: CodeBlockSettingsModel = {
    defaultLanguage: 'typescript',
    languages: [...codeBlockList, { language: 'json', label: 'JSON' }]
};

const toolbarSettings: ToolbarSettingsModel = { items: ['Formats', '|', 'InlineCode', 'CodeBlock'] };

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, codeBlockExtension],
    codeBlockSettings: codeBlockSettings,
    toolbarSettings: toolbarSettings
});
editor.appendTo('#editor');
```

### Syntax highlighting

The editor does not color code. Use `languageChange` to run a highlighter (Prism, highlight.js) or to tag the block. The editor owns the editable DOM, so markup you inject is not part of the document and is not saved; the safest patterns are decorating `args.codeBlock` (attributes/CSS classes) or highlighting a read-only preview of the saved HTML.

```ts
import {
    RichTextEditorUI, basicExtension, codeBlockExtension, codeBlockList,
    CodeBlockLanguageChangeEventArgs, CodeBlockSettingsModel
} from '@syncfusion/ej2-richtexteditor-ui';

const codeBlockSettings: CodeBlockSettingsModel = {
    languages: codeBlockList,
    languageChange: (args: CodeBlockLanguageChangeEventArgs) => {
        console.log(`Code block changed from ${args.previousLanguage} to ${args.language}`, args.isInteracted);
        args.codeBlock.setAttribute('data-highlight', args.language);
    }
};

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, codeBlockExtension],
    codeBlockSettings: codeBlockSettings,
    toolbarSettings: { items: ['CodeBlock'] }
});
editor.appendTo('#editor');
```

From code: `editor.commands().codeBlock().language('python').apply();` inserts a code block (or changes the language of the block at the cursor).

## Collapsible blocks

A toggle line (paragraph or heading) with a body that readers expand or collapse; useful for FAQs and optional details. Extension: `collapsibleExtension` (standard). Toolbar item: `Collapsible`, a dropdown with Collapsible Paragraph and Collapsible Heading 1-4. A new collapsible block starts collapsed; click the arrow to toggle. The toolbar icon reflects the type of the collapsible block at the cursor. No settings property. See [collapsible.md](collapsible.md).

Slash items: `Collapsible Paragraph`, `Collapsible Heading 1`, `Collapsible Heading 2`, `Collapsible Heading 3`, `Collapsible Heading 4`.

```ts
import { RichTextEditorUI, basicExtension, collapsibleExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, collapsibleExtension],
    toolbarSettings: { items: ['Formats', '|', 'Collapsible'] }
});
editor.appendTo('#editor');
```

From code:

```ts
editor.commands().collapsible().triggerType('heading').level(2).apply();   // level: 1 | 2 | 3 | 4
editor.commands().collapsible().apply();                                   // triggerType defaults to 'paragraph'
```

## Text alignment

Extension: `alignmentExtension` (standard). Toolbar items: `Alignment` (dropdown with Left, Center, Right, Justify) or the single items `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify`. No default keyboard shortcut (Ctrl+E is inline code).

```ts
import { RichTextEditorUI, basicExtension, alignmentExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, alignmentExtension],
    toolbarSettings: {
        items: ['Formats', '|', 'AlignLeft', 'AlignCenter', 'AlignRight', 'AlignJustify']
    }
});
editor.appendTo('#editor');
```

From code: `editor.commands().setTextAlign().align('center').apply();` (`'left' | 'center' | 'right' | 'justify'`; builder default `'left'`).

## Indent and outdent

Extension: `indentOutdentExtension` (standard). Toolbar items: `Indent`, `Outdent`. Shortcuts: Tab (`indents`) and Shift + Tab (`outdents`); in lists, Tab nests the item and Shift + Tab lifts it.

`interactionSettings.enableTabKeyIndent` (default `true`): Tab at the start of a supported block indents it, Tab in the middle of a block inserts tab spacing. Set `false` to let Tab move focus out of the editor. Per the user guide, Tab at the start of a list item still nests it when `enableTabKeyIndent` is `false` (list indentation uses the `indents`/`outdents` key bindings); to change that, rebind or clear `keyBindings.indents` / `keyBindings.outdents`.

```ts
import { RichTextEditorUI, basicExtension, indentOutdentExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, indentOutdentExtension],
    toolbarSettings: { items: ['NumberFormatList', 'BulletFormatList', '|', 'Indent', 'Outdent'] },
    interactionSettings: { enableTabKeyIndent: true }
});
editor.appendTo('#editor');
```

From code: `editor.commands().indent().apply();` / `editor.commands().outdent().apply();`

Changing `interactionSettings` at runtime rebuilds the editor (content kept, undo history restarts).

## Horizontal line

`HorizontalLine` (basic preset, in the default toolbar) inserts a divider. Extension: `horizontalRuleExtension`. Command: `horizontalRule()`. No slash item and no default shortcut.

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    toolbarSettings: { items: ['Formats', 'Quote', '|', 'HorizontalLine'] }
});
editor.appendTo('#editor');
// editor.commands().horizontalRule().apply();
```

## Slash command items for blocks

With `slashCommandExtension` loaded (standard), typing `/` opens a popup. Built-in block item strings for `slashCommandSettings.items`:

| Slash item | Needs extension |
| --- | --- |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | `formatsExtension` |
| `Blockquote` | `quoteExtension` |
| `Info`, `Warning`, `Error`, `Success`, `Note` | `calloutExtension` |
| `Collapsible Paragraph`, `Collapsible Heading 1`..`Collapsible Heading 4` | `collapsibleExtension` |
| `NumberedList`, `BulletList`, `Checklist` | `listExtension` (+ `checklistExtension`), see [lists.md](lists.md) |

There are no slash items for code block, alignment, indent or horizontal line; add a custom slash item that calls the command builder if you need them (see [features.md](features.md)).

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    slashCommandSettings: {
        items: ['Paragraph', 'Heading 1', 'Heading 2', 'Blockquote', 'Info', 'Warning', 'Collapsible Heading 2']
    }
});
editor.appendTo('#editor');
```

## Markdown auto-format triggers

With `interactionSettings.enableAutoFormat` (default `true`), typing at the start of a block:

| Typed | Result |
| --- | --- |
| `# `, `## `, `### `, `#### ` | Heading 1-4 |
| `> ` | Blockquote |
| three backticks | Code block (requires `codeBlockExtension`) |

Set `interactionSettings: { enableAutoFormat: false }` to keep these characters literal.

## Block commands from code

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({ extensions: [standardExtension] });
editor.appendTo('#editor');

const bind = (id: string, run: () => void): void => {
    const button: HTMLButtonElement = document.getElementById(id) as HTMLButtonElement;
    button.addEventListener('mousedown', (e: MouseEvent) => e.preventDefault()); // keep the editor selection
    button.addEventListener('click', run);
};

bind('h2', () => { editor.commands().heading2().apply(); });
bind('warning', () => { editor.commands().callout().callout('warning').apply(); });
bind('js-code', () => { editor.commands().codeBlock().language('javascript').apply(); });
bind('center', () => { editor.commands().setTextAlign().align('center').apply(); });
```

All block builder calls (verified in `command-builder.ts`):

```ts
editor.commands().paragraph().apply();
editor.commands().heading1().apply();   // heading2(), heading3(), heading4()
editor.commands().blockQuote().apply();
editor.commands().callout().callout('info').apply();           // 'info' | 'warning' | 'error' | 'success' | 'note'
editor.commands().codeBlock().language('python').apply();
editor.commands().collapsible().triggerType('heading').level(3).apply();
editor.commands().setTextAlign().align('justify').apply();
editor.commands().indent().apply();
editor.commands().outdent().apply();
editor.commands().horizontalRule().apply();
```

Each `apply()` returns `Promise<CommandExecutedEventArgs>`.

## Intercepting block commands

Command names in `beforeCommandExecute` / `commandExecuted`: `paragraph`, `heading1`..`heading4`, `blockQuote`, `callout` (value `{ callout }`), `codeBlock` (value `{ language }`), `collapsible` (value `{ triggerType, level? }`), `setTextAlign` (value `{ align }`), `indent`, `outdent`, `horizontalRule`.

```ts
import { RichTextEditorUI, standardExtension, BeforeCommandExecuteEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    beforeCommandExecute: (args: BeforeCommandExecuteEventArgs) => {
        // Disallow Heading 1 (reserved for the page title).
        if (args.command === 'heading1') {
            args.cancel = true;
        }
        // Force every new code block to TypeScript.
        if (args.command === 'codeBlock' && !args.value.language) {
            args.value = { language: 'typescript' };
        }
    }
});

editor.appendTo('#editor');
```

## Keyboard shortcuts

| `keyBindings` key | Default (Windows) | Action | Needs |
| --- | --- | --- | --- |
| `code-block` | Ctrl + Shift + B | Code block | `codeBlockExtension` |
| `indents` | Tab | Indent / nest list item | `indentOutdentExtension` |
| `outdents` | Shift + Tab | Outdent / lift list item | `indentOutdentExtension` |

Headings, blockquote, callouts, collapsible, alignment and horizontal line have no default editor key bindings. On macOS `ctrl` maps to Cmd. Rebind with `keyBindings: { 'code-block': 'ctrl+alt+c' }`; remove with an empty string.

## Common use cases

**Documentation editor**: `standardExtension`, toolbar `['Formats', '|', 'Bold', 'Italic', 'InlineCode', '|', 'CodeBlock', 'Callout', 'Collapsible', '|', 'NumberFormatList', 'BulletFormatList', '|', 'Link', 'HorizontalLine']`, `codeBlockSettings: { defaultLanguage: 'typescript', languages: codeBlockList }`.

**Only H2/H3 allowed (page already has an H1)**: `format: { items: [{ id: 'Paragraph', text: 'Paragraph', command: 'paragraph' }, { id: 'Heading 2', text: 'Heading', command: 'heading2' }, { id: 'Heading 3', text: 'Subheading', command: 'heading3' }] }` plus a `beforeCommandExecute` guard cancelling `heading1`/`heading4`. Markdown auto-format (`# `) is reported as a separate command, `autoFormat` (value `{ rule }`, source `'inputRule'`); set `interactionSettings: { enableAutoFormat: false }` if typed `# ` must not create headings (the exact `rule` strings were not verified).

**FAQ builder**: `collapsibleExtension` + toolbar `Collapsible`, slash items `Collapsible Heading 3`, and a "New question" button calling `editor.commands().collapsible().triggerType('heading').level(3).apply()`.

**Release notes with warnings**: toolbar `CalloutWarning`, `CalloutNote` only; slash items `Warning`, `Note`.

**Code snippets restricted to a few languages**: `languages: [{ language: 'bash', label: 'Bash' }, { language: 'javascript', label: 'JavaScript' }]`, `defaultLanguage: 'bash'`.

**Centered title button**: `heading1()` then `setTextAlign().align('center')`.

## Pitfalls and troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item silently missing / console warning `... extension is not loaded` | Add the extension (`calloutExtension`, `codeBlockExtension`, ...) to `extensions` |
| Basic items vanished after adding an extension | Include `basicExtension` or `standardExtension` in the array |
| `'Heading1'` or `'H1'` item not recognized | Item strings contain a space: `'Heading 1'` |
| Wanted Heading 5/6 | Not supported; only levels 1-4 |
| `commands().blockquote()` is undefined | The method is `blockQuote()` |
| `commands().alignCenter()` / `textAlign()` undefined | Use `setTextAlign().align('center')` |
| `commands().callout('info')` fails | Variant is set by chaining: `callout().callout('info')` |
| Empty `languages` still shows 15 languages | The module falls back to `codeBlockList` when the list is empty |
| Tab moves focus instead of indenting | `interactionSettings.enableTabKeyIndent` is `false`, or `indentOutdentExtension` is not loaded |
| Cancelling a language change in `languageChange` | Not cancelable; cancel the `codeBlock` command in `beforeCommandExecute` |
| Slash popup never opens | `slashCommandExtension` is not loaded (it is part of `standardExtension`) |
