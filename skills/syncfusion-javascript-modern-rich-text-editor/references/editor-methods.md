# Methods in Syncfusion JavaScript Modern Rich Text Editor

The Syncfusion Essential JS 2 Rich Text Editor exposes a set of public methods on the component instance that let you programmatically interact with the editor from your application code. Use these methods to read content, control focus, persist the editor value, run commands, and update the toolbar state. For the full command builder API see [methods-and-commands.md](methods-and-commands.md).

All methods are invoked on the editor instance after the component has been initialized and rendered. The standard EJ2 instance pattern is used in the examples below:

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

let editor: RichTextEditorUI = new RichTextEditorUI({
    // editor configuration
});
editor.appendTo('#default');
```

## Table of contents

- [save](#save)
- [reset](#reset)
- [focusIn](#focusin)
- [focusOut](#focusout)
- [getDocument](#getdocument)
- [getHtml](#gethtml)
- [getMarkdown](#getmarkdown)
- [getText](#gettext)
- [commands](#commands)
- [selectRange](#selectrange)
- [closeDialog](#closedialog)
- [executeAIPrompt](#executeaiprompt)
- [destroy](#destroy)
- [updateToolbarItems](#updatetoolbaritems)
- [ui feature APIs](#ui-feature-apis)
- [Settings object property access](#settings-object-property-access)

## save

| Method | Description |
| --- | --- |
| `save` | Persists the current editor content into the component's `value` property (in the configured `valueFormat`) without raising `change`. |

```ts
editor.save();
```

## reset

| Method | Description |
| --- | --- |
| `reset` | Restores the initial `value` (an empty document when no initial value was given). |

```ts
editor.reset();
```

## focusIn

| Method | Description |
| --- | --- |
| `focusIn` | Moves focus into the editor's editable area and raises `focus` with `source: 'Method'`. |

```ts
editor.focusIn();
```

## focusOut

| Method | Description |
| --- | --- |
| `focusOut` | Removes focus from the editor's editable area, flushes a pending `change`, and raises `blur`. |

```ts
editor.focusOut();
```

## getDocument

| Method | Description |
| --- | --- |
| `getDocument` | Returns the current editor document as an `EditorDocument` JSON object (or `null`). |

```ts
let document = editor.getDocument();
```

## getHtml

| Method | Description |
| --- | --- |
| `getHtml` | Returns the current editor content as an HTML string. |

```ts
let html: string = editor.getHtml();
console.log('Rich Text Editor HTML: ', html);
```

## getMarkdown

| Method | Description |
| --- | --- |
| `getMarkdown` | Returns the current editor content as Markdown. Requires `markdownExtension`; otherwise it returns an empty string. |

```ts
let markdown: string = editor.getMarkdown();
```

## getText

| Method | Description |
| --- | --- |
| `getText` | Returns the current editor content as plain text. |

```ts
let text: string = editor.getText();
console.log('Rich Text Editor text: ', text);
```

## commands

| Method | Description |
| --- | --- |
| `commands` | Returns a new chainable command builder. End every chain with `apply()`, which returns a `Promise<CommandExecutedEventArgs>` and never rejects. |

```ts
editor.commands().bold().apply();
editor.commands().fontColor().color('#DC2626').apply();
editor.commands().numberedList().options({ listType: 'upper-alpha' }).apply();
```

The command builders are listed in [methods-and-commands.md](methods-and-commands.md). Commands run through the same `beforeCommandExecute` / `commandExecuted` pipeline as toolbar clicks and share the same cancellation and history behavior.

### Builder overview

Toggle commands carry no payload. Payload-taking commands chain a setter between the builder and `apply()`.

| Group | Builders |
| --- | --- |
| Inline marks | `bold()`, `italic()`, `underline()`, `strikethrough()`, `subscript()`, `superscript()`, `inlineCode()`, `uppercase()`, `lowercase()`, `clearFormat()` |
| Color | `fontColor().color(value)`, `backgroundColor().color(value)`. An empty string removes the mark |
| Typography | `fontSize().size('16px')`, `fontName().family('Georgia, serif')`, `lineHeight().lineHeight('1.5')`. An empty string removes the value |
| Blocks | `paragraph()`, `heading1()`-`heading4()`, `blockQuote()`, `horizontalRule()`, `codeBlock().language(lang)`, `callout().callout(variant)`, `collapsible().triggerType(type).level(n)`, `setTextAlign().align(value)`, `indent()`, `outdent()` |
| Lists | `numberedList()`, `bulletList()` (both accept `options({ listType })`), `setListStyle().listType(type)`, `toggleTaskList()` |

`listType` values: numbered `'decimal'`, `'lower-alpha'`, `'upper-alpha'`, `'lower-roman'`, `'upper-roman'`, `'lower-greek'`; bulleted `'disc'`, `'circle'`, `'square'`.

## selectRange

| Method | Description |
| --- | --- |
| `selectRange` | Selects a DOM `Range` inside the editable element. Ranges outside the editor are ignored. |

```ts
const paragraph: Element | null = editor.element.querySelector('p');
if (paragraph) {
    const range: Range = document.createRange();
    range.selectNodeContents(paragraph);
    editor.selectRange(range);
    editor.commands().bold().apply();
}
```

## closeDialog

| Method | Description |
| --- | --- |
| `closeDialog` | Closes the Insert Link, Image, Audio, Video or Table dialog. There is no public method to open these dialogs. |

```ts
import { DialogType } from '@syncfusion/ej2-richtexteditor-ui';

editor.closeDialog(DialogType.InsertImage);
```

## executeAIPrompt

| Method | Description |
| --- | --- |
| `executeAIPrompt` | Opens the AI Chat sidebar and sends a prompt. Requires `aiAssistExtension` and `aiAssistSettings.provider`. |

```ts
editor.executeAIPrompt('Summarize this document in three bullet points', 'Document');
```

## destroy

| Method | Description |
| --- | --- |
| `destroy` | Destroys the editor, releases its listeners and raises `destroyed`. To use the editor again, create a new `RichTextEditorUI` instance and call `appendTo()`. |

```ts
editor.destroy();
```

## updateToolbarItems

| Method | Description |
| --- | --- |
| `updateToolbarItems` | Applies a batch of toolbar item updates (add, remove, show, hide, enable, disable) without re-rendering the toolbar. |

```ts
editor.updateToolbarItems([
    { action: 'add', item: 'Italic', index: 1 },
    { action: 'disable', itemId: 'Bold' },
    { action: 'hide', itemId: 'Underline' }
]);
```

| `action` | Fields | Effect |
| --- | --- | --- |
| `'add'` | `index: number`, `item: ToolbarItem` | Inserts a built-in name or custom item at `index`. |
| `'remove'` | `index: number`, `itemId: string` | Removes the item. |
| `'show'` / `'hide'` | `itemId: string` | Shows or hides the item. |
| `'enable'` / `'disable'` | `itemId: string` | Enables or disables the item. |

`itemId` is the built-in item name (for example `'Bold'`) or the `id` / `actionId` of a custom item. An added item still needs its extension loaded.

## ui feature APIs

The `editor.ui` object groups the feature APIs. Each getter returns `undefined` when its extension is not loaded, so use optional chaining.

| API | Members |
| --- | --- |
| `ui.print()` | Prints the content. Throws if `printExtension` is not loaded. |
| `ui.sourceCode` | `show()`, `hide()`, `toggle()` |
| `ui.fullScreen` | `enter()`, `exit()`, `toggle()` |
| `ui.importExport` | `exportPdf()`, `exportWord()`, `exportHtml()`, `exportMarkdown()` |
| `ui.counter` | `getCharacterCount()`, `getWordCount()` |
| `ui.comment`, `ui.trackChanges`, `ui.versionHistory` | See [methods-and-commands.md](methods-and-commands.md#editorui-feature-apis) |

```ts
editor.ui.fullScreen?.toggle();
const words: number = editor.ui.counter?.getWordCount() ?? 0;
```

## Settings object property access

Settings properties can also be read and written on the instance. Call `refresh()` afterwards when the property needs a re-render.

| Property | Example |
| --- | --- |
| `toolbarSettings.type` | `editor.toolbarSettings.type = 'Expanded'; editor.refresh();` |
| `toolbarSettings.enableFloating` | `editor.toolbarSettings.enableFloating = false; editor.refresh();` |
| `listSettings.checklistType` | `editor.listSettings.checklistType = 'Square';` |
