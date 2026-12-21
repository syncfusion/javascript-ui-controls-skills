---
name: syncfusion-javascript-modern-rich-text-editor
description: "Implement the Syncfusion JavaScript Modern Rich Text Editor (RichTextEditorUI) in a Vite-based TypeScript project. Covers setup, extensions and presets, toolbar configuration, inline formatting, lists and checklists, tables, images, video and audio, links, block formats, slash commands, emoji and mentions, editor tools (find and replace, print, source code, import and export), AI Assist, comments, track changes, version history, real-time collaboration, events, methods, commands, localization, and accessibility."
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "File Viewers & Editors"
---

# Syncfusion JavaScript Modern Rich Text Editor

The Syncfusion JavaScript Modern Rich Text Editor (`RichTextEditorUI` from `@syncfusion/ej2-richtexteditor-ui`) is a WYSIWYG control for creating, editing, and formatting rich text content in a Vite-based TypeScript project. This skill documents every public surface the component exposes — toolbar configuration, inline and block formatting, lists, tables, images, links, slash commands, events, methods, and accessibility — and points to dedicated reference files for each topic.

## Overview

Use this skill when you need to:

- Add the Modern Rich Text Editor to a Vite-based TypeScript application.
- Configure the toolbar layout, floating behavior, custom toolbar items, and keyboard shortcuts.
- Apply inline formatting (bold, italic, underline, font family/size, color, highlight, case transforms, inline code).
- Insert and configure block formats (paragraph, headings, quote, code block, callout, collapsible, horizontal line).
- Build bullet, numbered, and checklist lists with custom formatting.
- Insert images with upload, dimension, display, alignment, caption, and alt-text controls.
- Configure links — paste-as-link, target, protocol allow-list, and link quick toolbar.
- Insert and configure tables with row, column, header, alignment, and quick-toolbar actions.
- Enable the slash-command popup, restrict its items, or add custom items.
- Load features through the `extensions` option (`basicExtension`, `standardExtension`, optional and custom extensions).
- Insert video and audio, and configure emoji picker and `@` mentions.
- Use editor tools: find and replace, print, source code view, word count, full screen, resize, and Word/PDF/HTML/Markdown import and export.
- Add AI Assist, comments, track changes, version history, and Yjs real-time collaboration.
- Wire up editor events (`change`, `created`, `destroyed`, `focus`, `blur`, `beforeCommandExecute`, `commandExecuted`, `beforeKeyAction`, `selectionChanged`, and more).
- Read and manipulate content through the public methods (`save`, `reset`, `focusIn`, `focusOut`, `getDocument`, `getHtml`, `getMarkdown`, `getText`, `commands`, `selectRange`, `closeDialog`, `executeAIPrompt`, `updateToolbarItems`).
- Configure interaction settings, undo and redo, dialogs, the sidebar, key bindings, localization, and right-to-left layout.
- Apply accessibility roles, ARIA attributes, and keyboard-navigation conformance.

## Documentation and Navigation Guide

### Getting Started

📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Prerequisites (Node.js `24.13.0` or higher)
- Create a Vite TypeScript application (`npm create vite@latest my-app -- --template vanilla-ts`)
- Install `@syncfusion/ej2-richtexteditor-ui` and a theme package
- Apply the CSS reference (`@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';`)
- Add the editor: `new RichTextEditorUI({}).appendTo('#editor')`
- Run with `npm run dev`
- Set editor content (`value`), content format (`valueFormat: 'html' | 'json' | 'markdown'`)
- Load features with the `extensions` option (`basicExtension`, `standardExtension`, individual extensions)
- Configure `toolbarSettings.items` and `imageSettings`
- Set placeholder text
- Basic properties (`readOnly`, `enabled`, `width`, `height`, `cssClass`, `htmlAttributes`, `locale`, `enableRtl`), imperative access, and migration from the classic editor
- Accessibility compliance, ARIA attributes, keyboard navigation, axe-core validation
- **API references**: `ValueFormat`, `InteractionSettings`, `InteractionSettingsModel`, `RichTextEditorUIModel`, `EditorDocument`, `BlockNode`, `InlineNode`, `EditorMark`, `CustomNodeAttributeType`, `CustomNodeContent`, `CustomNodeGroup`, `CustomNodeName`, `DialogType`, `EditorComponentEventArgs` (under the `## API references` section of this file)

### Toolbar

📄 **Read:** [references/toolbar.md](references/toolbar.md)
- `toolbarSettings.items` (built-in identifiers and `'|'` separators)
- Available toolbar items by category (History, Text formatting, Font and color, Structure, Alignment, Lists, Insert)
- Layout configuration: `toolbarSettings.type` (`'Auto'`, `'Expanded'`, `'Scrollable'`, `'MultiRow'`) and `toolbarSettings.position` (`'Top'`, `'Bottom'`)
- Floating toolbar (`toolbarSettings.enableFloating`, `toolbarSettings.floatingOffset`)
- Block-format toolbar identifiers (`Paragraph`, `Heading 1`–`Heading 4`, `Quote`, `CodeBlock`, `HorizontalLine`, `Callout`) wired through `toolbarSettings.items` and `slashCommandSettings.items`
- Custom toolbar items with `actionId`, presentation fields, and routing through `toolbarSettings.itemClicked`
- `toolbarSettings.itemClicked` and `toolbarSettings.updatedToolbarStatus` events
- Configuring keyboard shortcuts via the top-level `keyBindings` option
- Updating toolbar items at runtime with `editor.updateToolbarItems(updates)`
- The extension each built-in toolbar item needs, and toolbar and quick toolbar pitfalls
- **API references**: `AlignmentCommandBuilder`, `HorizontalRuleCommandBuilder`, `FormattingStateService`, `EditorKeyBindingAction`, `QuickToolbarSettings`, `QuickToolbarSettingsModel`, `ToolbarSettings`, `ToolbarItemClickedEventArgs`, `ToolbarSettingsModel`, `AddToolbarItem`, `BuiltInToolbarItemConfig`, `CustomToolbarItem`, `BuiltInToolbarItem`, `ToolbarItem`, `ToolbarItemUpdate`, `ToolbarPosition`, `ToolbarType`, `DisableToolbarItem`, `EnableToolbarItem`, `HideToolbarItem`, `ShowToolbarItem`, `RemoveToolbarItem`, `StaticFunctions` (under the `## API references` section of this file)

### Inline Formatting

📄 **Read:** [references/formatting.md](references/formatting.md)
- Available inline formats (Bold, Italic, Underline, StrikeThrough, SubScript, SuperScript, LowerCase, UpperCase, InlineCode, FontName, FontSize, FontColor, BackgroundColor, ClearFormat)
- Toggle text styles
- Font and styling (dropdown-bound toolbar items)
- Color commands (`fontColor`, `backgroundColor`) with `ColorCommand { color: string }` payload; empty string removes the mark
- Typography commands (`fontSize().size(string)`, `fontName().family(string)`)
- Font family: built-in and custom via `fontFamily.items`; Google font support
- Font size: built-in and custom via `fontSize.items`
- Font and background color with `Picker` / `Palette` modes, `columns`, `default`, and `modeSwitcher`
- `ClearFormat` toolbar item and `clearFormat` fluent command
- Programmatic end-to-end example wiring external buttons to `editor.commands().<builder>().apply()`
- Keyboard shortcuts for every text-formatting action (Bold, Italic, Underline, Strikethrough, Subscript, Superscript, Inline Code, Clear Format, Uppercase, Lowercase)
- **API references**: `ColorCommandBuilder`, `CommandExecutor`, `FontFamilyCommandBuilder`, `FontSizeCommandBuilder`, `ToggleCommandBuilder`, `BackgroundColor`, `FontColor`, `BackgroundColorModel`, `FontColorModel`, `ColorModeType`, `ColorPickerType`, `FontFamily`, `FontSize`, `Format`, `FontFamilyModel`, `FontSizeModel`, `FormatModel`, `FontFamilyItem`, `FontSizeItem`, `TextAlignment` (under the `## API references` section of this file)

📄 **Read:** [references/text-formatting.md](references/text-formatting.md)
- Setup rules and the feature map for text formatting extensions
- Bold, Italic, Underline, Strikethrough, and Inline Code, including Markdown-style auto-format
- Subscript, Superscript, Uppercase, Lowercase, font family, font size, font color, background color, and line height
- Clear formatting
- Format Painter with `formatPainterSettings`, once and sticky modes, and `Alt+Shift+C` / `Alt+Shift+V`

### Block Formats — Block Quote

📄 **Read:** [references/block-quote.md](references/block-quote.md)
- `blockQuote` command — toggles a `<blockquote>` on the current selection (no payload)
- Toolbar identifier `Quote`
- Slash-command entry `Blockquote`
- Configuring block quote through `toolbarSettings.items` and `slashCommandSettings.items`

### Block Formats — Callout

📄 **Read:** [references/callout.md](references/callout.md)
- Five callout variants: `Info`, `Success`, `Warning`, `Error`, `Note`
- `Callout` split-button toolbar item (exposes all five variants together)
- Slash-command entries for each variant (`Info`, `Success`, `Warning`, `Error`, `Note`)
- Variants cannot be wired as separate top-level toolbar buttons
- `callout` command with `CalloutCommand` payload (`{ callout: 'info' | 'success' | 'warning' | 'error' | 'note' }`)
- Surface-to-payload dispatch table
- **API references**: `CalloutCommandBuilder` (under the `## API references` section of this file)

### Block Formats — Code Block

📄 **Read:** [references/codeblock.md](references/codeblock.md)
- `codeBlock` command — inserts a `<pre>` block with optional language annotation
- `CodeBlockCommand` payload (`{ language: string }`)
- Toolbar identifier `CodeBlock`
- No slash-command entry for code block
- `Ctrl+Shift+B` (Windows) / `⌘ ⇧ B` (macOS) keyboard shortcut
- **API references**: `CodeBlockCommandBuilder` (under the `## API references` section of this file)

### Block Formats — Collapsible Sections

📄 **Read:** [references/collapsible.md](references/collapsible.md)
- Five collapsible variants: `Collapsible Paragraph`, `Collapsible Heading 1`–`Collapsible Heading 4`
- Reachable **only** through the slash-command popup (no dedicated public toolbar item)
- **API references**: `CollapsibleCommandBuilder` (under the `## API references` section of this file)
- `collapsible` command with `ToggleCollapsiblePayload` (`{ triggerType: 'paragraph' | 'heading', level?: 1 | 2 | 3 | 4 }`)
- Slash-command entries to payload mapping table

### Block Formats — Overview

📄 **Read:** [references/block-formatting.md](references/block-formatting.md)
- Setup rules and the feature map for block-level extensions
- Headings and paragraphs through the `format` property
- Blockquote, callout, code block (`codeBlockSettings`, languages, syntax highlighting), and collapsible blocks
- Text alignment
- Indent and outdent with `indentOutdentExtension` and `interactionSettings.enableTabKeyIndent`
- Horizontal line (`HorizontalLine`) and the `horizontalRule()` command

### Block Formats — Tables

📄 **Read:** [references/tables.md](references/tables.md)
- Required extension, toolbar items, and `tableSettings` reference
- Table quick toolbar, rows and columns, header row and header column
- Merge and split cells, cell background color, and cell alignment
- Table styles, table properties and cell properties dialogs, and column resize

📄 **Read:** [references/table.md](references/table.md)
- Table insertion (toolbar `Table`, slash command `/table`, shortcut `Ctrl+Shift+E`)
- Interactive Table Popup Grid (3×10) and Insert Table Dialog (rows 1–100, columns 1–50, optional header)
- Row operations (Insert Before/After, Delete)
- Column operations (Insert Left/Right, Delete)
- Header management (Toggle Header Row)
- Cell formatting (Cell Background Color, Horizontal Alignment, Vertical Alignment)
- Table deletion (Remove)
- `tableSettings.resize`
- Quick toolbar items: `Header`, `Row`, `Column`, `CellBackgroundColor`, `Align`, `VerticalAlign`, `Remove`
- Keyboard shortcuts (Ctrl+Shift+E to open the Insert Table popup/dialog; Arrow Keys, Enter, Escape inside the popup)
- **API references**: `TableSettings`, `TableSettingsModel`, `TableQuickToolbarItem` (under the `## API references` section of this file)

### Block Formats — Images

📄 **Read:** [references/image.md](references/image.md)
- Insert from local storage (file dialog) and web URLs (URL input)
- `imageSettings.allowedTypes`, `imageSettings.maxFileSize`, `imageSettings.saveFormat` (`'Blob'` or `'Base64'`)
- Limitations of Base64 and Blob formats
- `imageSettings.dimension` (`width`, `height`, `minWidth`, `maxWidth`, `minHeight`, `maxHeight`)
- Display modes (`'inline'` default, `'break'` block)
- Image resizing (`resize` default `true`)
- Image quick toolbar items: `AltText`, `Caption`, `Align`, `Display`, `WrapText`, `Dimension`, `Replace`, `Remove`
- Caption HTML output (`<figure>` + `<figcaption>`)
- Wrap text modes (`'left'`, `'right'`, `'none'`) and alignment options (`'left'`, `'center'`, `'right'`, `'none'`)
- Remote upload with `uploadUrl`, `imageUrl`, `removeUrl`; the `UploadFiles` form field name
- `Ctrl+Shift+I` (Windows) / `⌘ ⇧ I` (macOS) keyboard shortcut
- **API references**: `ImageSettings`, `ImageDisplayMode`, `ImageSaveFormat`, `ImageSettingsModel`, `ImageQuickToolbarItem` (under the `## API references` section of this file)

### Media

📄 **Read:** [references/media.md](references/media.md)
- Images, video, and audio with `imageSettings`, `videoSettings`, and `audioSettings`
- Image, video, and audio quick toolbars and the `commands().image()`, `video()`, and `audio()` builders
- Upload paths, request format, expected response, `removeUrl`, and file events
- Authenticated uploads, extra form fields, and upload restrictions

### File upload

📄 **Read:** [references/file-upload.md](references/file-upload.md)
- File drop event: `beforeFileDrop` (`BeforeFileDropEventArgs`)
- File selection event: `fileSelected` (`FileSelectedEventArgs`)
- Upload lifecycle: `beforeFileUpload` (`BeforeFileUploadEventArgs`), `fileUploading` (`FileUploadingEventArgs`), `fileUploadSuccess` (`FileUploadSuccessEventArgs`), `fileUploadFailed` (`FileUploadFailedEventArgs`)
- File removal: `fileRemoving` (`FileRemovingEventArgs`)
- All 7 event-arg types carry `source: 'Image'`; the `source` discriminant identifies the editor feature the upload is for
- Settings referenced by the upload workflow (`uploadUrl`, `imageUrl`, `removeUrl`, `UploadFiles`, `saveFormat: 'Blob' | 'Base64'`) live under [image.md](image.md) → `ImageSettings`
- **API references**: `BeforeFileDropEventArgs`, `BeforeFileUploadEventArgs`, `FileRemovingEventArgs`, `FileSelectedEventArgs`, `FileUploadFailedEventArgs`, `FileUploadSuccessEventArgs`, `FileUploadingEventArgs` (under the `## API references` section of this file)

### Block Formats — Links

📄 **Read:** [references/links.md](references/links.md)
- `linkSettings.linkOnPaste`, `linkSettings.defaultTarget`, `linkSettings.autoPrependProtocol`, `linkSettings.defaultProtocol`, `linkSettings.allowedProtocols`
- Default protocol allow-list: `['http', 'https', 'mailto', 'tel']`
- Default `defaultTarget: '_blank'` and supported target values (`''`, `'_self'`, `'_blank'`, `'_parent'`, `'_top'`)
- URL validation in the Insert-Link dialog and `linkOnPaste` flow
- Adding protocols (`sms`, `ftp`) and restricting to a single protocol
- Link quick toolbar (`quickToolbarSettings.link`) with `Open`, `Copy`, `Edit`, `Remove`, separator, and `CustomToolbarItem`
- Default-link toolbar surface and trigger/close behavior
- Customizing the link quick toolbar with custom items routed through `toolbarSettings.itemClicked`
- `Ctrl+K` (Windows) / `⌘ K` (macOS) keyboard shortcut
- **API references**: `LinkCommandBuilder`, `LinkSettings`, `LinkSettingsModel`, `LinkQuickToolbarItem` (under the `## API references` section of this file)

### Block Formats — Lists

📄 **Read:** [references/lists.md](references/lists.md)
- Three list types: NumberFormat, BulletFormat, Checklist
- `listSettings.numberFormatListItems` and `listSettings.bulletFormatListItems`
- `listSettings.checklistType` (`'Square'` default, `'Circle'`)
- NumberFormat list types (`'decimal'`, `'lower-alpha'`, `'upper-alpha'`, `'lower-roman'`, `'upper-roman'`, `'lower-greek'`)
- BulletFormat list styles (`'disc'`, `'circle'`, `'square'`)
- Commands: `numberedList`, `bulletList`, `toggleTaskList`, `setListStyle`
- Keyboard shortcuts (Ordered List, Unordered List, Checklist, Indent, Outdent)
- **API references**: `ListCommandBuilder`, `ListStyleCommandBuilder`, `ChecklistCommandBuilder`, `CustomFormatListItem`, `ListSettings`, `BulletFormatList`, `NumberFormatList`, `BulletFormatListItem`, `NumberFormatListItem`, `ListSettingsModel` (under the `## API references` section of this file)

### Slash Commands

📄 **Read:** [references/features.md](references/features.md)
- Enabled by loading `slashCommandExtension` (part of `standardExtension`, not `basicExtension`) in the `extensions` option
- Built-in items: `Paragraph`, `Heading 1`–`Heading 4`, `NumberedList`, `BulletList`, `Checklist`, `Blockquote`, `Info`, `Warning`, `Error`, `Success`, `Note`, `Collapsible Paragraph`, `Collapsible Heading 1`–`Collapsible Heading 4`, `Link`, `Image`, `Table`, and `Emoji` (needs `emojiExtension`)
- `items` array: restrict, reorder, add custom items
- `popupWidth`, `popupHeight`
- Custom items via `ISlashCommandItem` (`text`, `command`, `iconCss`, `description`, `type`)
- `itemSelect` event with `SlashCommandItemSelectArgs` (`isInteracted`, `item`, `itemData`, `originalEvent`, `cancel`)
- Caret restoration, filtering, read-only/disabled behavior, destroy lifecycle
- **API references**: `ISlashCommandItem`, `SlashCommandItemSelectArgs`, `SlashCommandItems`, `SlashCommandSettings`, `SlashCommandType`, `SlashCommandSettingsModel` (under the `## API references` section of this file)

### Smart Editing

📄 **Read:** [references/smart-editing.md](references/smart-editing.md)
- Required extensions for slash commands, emoji, and mentions
- `slashCommandSettings`, built-in slash items, and custom items with `itemSelect`
- `emojiSettings`, toolbar, slash, and colon entry points, and custom emoji sets
- `mentionSettings`, local data source and fields, templates, remote search, and mention events

### Editor Tools

📄 **Read:** [references/tools.md](references/tools.md)
- Find and Replace, Print, and Source Code view
- Word and character count with `counterSettings`
- Full-screen mode and the resizable editor with `resizeSettings`
- Import and export with `importExportSettings`, the Word/PDF service contract, and programmatic export

### AI Assist

📄 **Read:** [references/ai-assist.md](references/ai-assist.md)
- Extension, toolbar items, and provider setup
- `aiAssistSettings` reference and secure backend proxy patterns
- Quick actions, models, skills, connectors, prompt suggestions, chat history, and attachments
- `executeAIPrompt` and AI Assist events

### Collaboration

📄 **Read:** [references/collaboration.md](references/collaboration.md)
- Comments with `commentSettings`, providers, permissions, and `editor.ui.comment`
- Track changes with `trackChangesSettings` and `editor.ui.trackChanges`
- Version history with storages, auto snapshots, retention, and `editor.ui.versionHistory`
- Real-time editing with Yjs and `collaborationSettings`, remote cursors, and per-document rooms

### Editor Value and Configuration

📄 **Read:** [references/editor-value.md](references/editor-value.md)
- `valueFormat` (HTML, JSON, Markdown), the `EditorDocument` JSON shape, setting and reading content
- `save()`, `selectionChanged`, and uncontrolled state patterns
- Form submission with `enableFormSupport`, `enablePersistence`, security and sanitization
- Paste cleanup with `pasteCleanupSettings`

📄 **Read:** [references/editor-configuration.md](references/editor-configuration.md)
- `interactionSettings`, undo and redo, `dialogSettings`, and `sidebarSettings`
- `keyBindings`, fixed keys, intercepting shortcut commands, and `beforeKeyAction`
- Accessibility, localization with `L10n.load`, and right-to-left support

### Extensions

📄 **Read:** [references/extensions.md](references/extensions.md)
- How the `extensions` option works, `basicExtension` and `standardExtension` presets
- Optional extensions, always-on core, and the built-in extensions reference
- Toolbar item, slash menu item, and quick toolbar to extension maps
- Custom extensions with `editorDefineExtension` and `editorDefineUIExtension`

### Events

📄 **Read:** [references/events.md](references/events.md)
- `beforeCommandExecute`, `commandExecuted`, and `beforeKeyAction`
- Dialog, file upload, paste cleanup, import and export, resize, sidebar, AI Assist, and format painter events
- Settings-level events for emoji, code block, mention, comment, track changes, and version history

📄 **Read:** [references/editor-events.md](references/editor-events.md)
- `change` event with `ChangeEventArgs` (`action`, `affectedNodes`)
- `created` event
- `destroyed` event
- `focus` and `blur` events
- `beforeCommandExecute` event
- `commandExecuted` event
- Settings-level events and image upload events
- **API references**: `ChangeEventArgs`, `UpdatedToolbarStatusEventArgs`, `itemClickEventArgs`, `BeforeDialogCloseEventArgs`, `BeforeDialogOpenEventArgs`, `BeforePopupCloseEventArgs`, `BeforePopupOpenEventArgs` (under the `## API references` section of this file)

### Methods

📄 **Read:** [references/editor-methods.md](references/editor-methods.md)
- `save` — persist current editor content into the `value` property
- `reset` — restore the initial value
- `focusIn` — move focus into the editable area
- `focusOut` — remove focus from the editable area
- `getDocument` — return the current editor document
- `getHtml` — return the current editor content as an HTML string
- `getMarkdown` — return the current editor content as Markdown
- `getText` — return the current editor content as plain text
- `commands` — fluent command builder
- `selectRange`, `closeDialog`, `executeAIPrompt`, and `destroy`
- `updateToolbarItems` — apply a batch of toolbar item updates
- `editor.ui` feature APIs and settings object property access

📄 **Read:** [references/methods-and-commands.md](references/methods-and-commands.md)
- Method reference and `commands()` builders by feature, including link, table, image, video, audio, and insert content
- Builder method to reported command name mapping
- `editor.ui` feature APIs, `getHtml`, `getDocument`, `getMarkdown`, `save`, `reset`, `focusIn`, `selectRange`, and `closeDialog`

### Use-Case Recipes

📄 **Read:** [references/use-case-recipes.md](references/use-case-recipes.md)
- Comment input, blog or CMS editor, email composer, and notes app with Markdown and auto-save
- Full document editor, collaborative review, Yjs real-time editor, and AI writing assistant
- Read-only viewer, form field with validation, custom toolbar button, slash item, and command
- Restricted editor, localized RTL editor, editor inside a modal or tab, and migrating a classic RichTextEditor screen

## Quick Start Example

### Minimal Editor Setup

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    value: '<p>Getting started with the Rich Text Editor UI.</p>',
    valueFormat: 'html',
    toolbarSettings: {
        items: ['Bold', 'Italic', 'Underline', '|', 'Formats', 'Alignment', '|', 'Link', 'Image', 'Table', '|', 'Undo', 'Redo']
    },
    imageSettings: {
        allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
        maxFileSize: 30000000,
        uploadUrl: 'https://services.syncfusion.com/js/production/api/RichTextEditor/SaveFile',
        imageUrl: 'https://services.syncfusion.com/js/production/RichTextEditor/'
    },
    placeholder: 'Type something.'
});

editor.appendTo('#editor');
```

### HTML Template (`src/index.html`)

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <link rel="icon" type="image/svg+xml" href="/vite.svg" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Syncfusion JavaScript Modern Rich Text Editor</title>
</head>
<body>
  <div id="editor"></div>
  <script type="module" src="/src/main.ts"></script>
</body>
</html>
```

### CSS Reference (`src/style.css`)

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

## Common Patterns

### Pattern 1: Read content in different formats

**Get the structured document:**

```ts
const doc = editor.getDocument();
```

**Serialize to HTML:**

```ts
const html: string = editor.getHtml();
```

**Get plain text:**

```ts
const text: string = editor.getText();
```

**Persist the current content into `value`:**

```ts
editor.save();
```

### Pattern 2: Configure the toolbar

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: {
        items: ['Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'Formats', 'Alignment', 'BulletList', 'NumberedList', '|', 'Link', 'Image', 'Table', '|', 'Undo', 'Redo'],
        type: 'MultiRow',
        position: 'Top',
        enableFloating: true,
        floatingOffset: 0
    }
});

editor.appendTo('#editor');
```

### Pattern 3: Apply inline formatting through the fluent builder

```ts
editor.commands().bold().apply();
editor.commands().italic().apply();
editor.commands().fontColor().color('#DC2626').apply();
editor.commands().fontSize().size('16px').apply();
editor.commands().clearFormat().apply();
```

### Pattern 4: Configure keyboard shortcuts

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: {
        items: ['Bold', 'Italic', 'Underline', '|', 'Link', 'Image', 'Table', 'CodeBlock', '|', 'Undo', 'Redo']
    },
    keyBindings: {
        link: 'ctrl+alt+k',
        image: 'ctrl+alt+i',
        'code-block': 'ctrl+shift+c'
    }
});

editor.appendTo('#editor');
```

### Pattern 5: Enable the Slash command popup

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    slashCommandSettings: {
        items: ['Paragraph', 'Heading 1', 'Heading 2', 'Heading 3', 'BulletList', 'NumberedList']
    }
});

editor.appendTo('#editor');
```

### Pattern 6: Wire up an event

```ts
import { RichTextEditorUI, ChangeEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    change: (args: ChangeEventArgs) => {
        console.log('Action:', args.action);
    }
});

editor.appendTo('#editor');
```

## Key Concepts

### Editor lifecycle

1. **Create** — instantiate with `new RichTextEditorUI({...})`.
2. **Mount** — attach to a DOM element with `editor.appendTo('#editor')`.
3. **Interact** — read content, dispatch commands, handle events.
4. **Destroy** — clean up with `editor.destroy()` (safe to call more than once).

### Document model

- `valueFormat: 'json'` is the default — the editor stores content using its structured document model.
- `valueFormat: 'html'` stores content as an HTML string.
- `valueFormat: 'markdown'` stores content as a Markdown string and requires `markdownExtension`.
- `editor.getDocument()` returns the structured document; `editor.getHtml()` returns the HTML string.

### Toolbar surfaces

- **Main toolbar** — `toolbarSettings.items` configures the buttons that sit at the top or bottom of the editor.
- **Quick toolbar** — `quickToolbarSettings` configures the contextual popups for `text`, `image`, `link`, and `table` selections.
- **Slash command popup** — `slashCommandSettings.items` configures the `/`-triggered popup.

### Command pipeline

- Inline format commands run through `editor.commands().<builder>().<setter>().apply()`.
- The pipeline converges on the same `beforeCommandExecute` / `commandExecuted` events for any source — toolbar click, slash command, or programmatic invocation.

### Extensions

Every feature ships as an extension that is listed in the `extensions` option:

- Omitting `extensions` loads `basicExtension`; listing anything loads only what you list (plus the always-on core).
- `standardExtension` adds the slash command, tables, images, media, callouts, and other common features.
- Optional extensions that are not in any preset (`commentsExtension`, `trackChangesExtension`, `versionHistoryExtension`, `collaborationExtension`) are added individually.
- `extensions` is read once when the editor is created; to change it, destroy the editor and create it again.

## Configuration Options

| Option | Type | Default | Purpose |
| --- | --- | --- | --- |
| `value` | `string` | — | Initial HTML content. Use with `valueFormat: 'html'`. |
| `valueFormat` | `'json' \| 'html' \| 'markdown'` | `'json'` | Storage format for `value`. `'markdown'` requires `markdownExtension`. |
| `extensions` | `EditorExtension[]` | `[]` (loads `basicExtension`) | Features to load: presets, individual extensions, and custom extensions. |
| `width` | `string \| number` | — | Editor width (CSS string or numeric pixels). |
| `placeholder` | `string` | — | Instructional text shown when the editor is empty. |
| `readOnly` / `enabled` | `boolean` | `false` / `true` | Read-only mode (content-changing toolbar items disabled) and enabling or disabling the editor. |
| `height` / `cssClass` / `htmlAttributes` | `string \| number` / `string` / `{ [key: string]: string }` | — | Editor height, root CSS classes, and attributes set on the root element. |
| `locale` / `enableRtl` | `string` / `boolean` | — / `false` | Culture for localized strings and right-to-left layout. |
| `undoRedoSteps` / `undoRedoTimer` | `number` | `30` / `300` | History depth and the idle time (ms) that groups edits into one undo step. |
| `keyBindings` | `RichTextEditorUIModel['keyBindings']` | — | Custom keyboard shortcuts for editor actions. |
| `allowedCssProperties` | `string[]` | built-in allow-list | Inline CSS properties kept when parsing `value`, `insertContent`, and pasted content. |
| `toolbarSettings` | `ToolbarSettings` | — | Toolbar items, layout, floating behavior, and click handlers. |
| `quickToolbarSettings` | `QuickToolbarSettings` | — | Quick-toolbar popups for text, image, link, and table selections. |
| `slashCommandSettings` | `SlashCommandSettings` | — | Slash-command popup items, size, and selection handler (requires `slashCommandExtension`). |
| `fontFamily` | `FontFamilySettings` | — | `items` array of `{ text, value }` for the font-family dropdown. |
| `fontSize` | `FontSizeSettings` | — | `items` array of `{ text, value }` for the font-size dropdown. |
| `fontColor` | `ColorSettings` | — | `default`, `mode`, `columns`, `modeSwitcher`. |
| `backgroundColor` | `ColorSettings` | — | `default`, `mode`, `columns`, `modeSwitcher`. |
| `imageSettings` | `ImageSettings` | — | `allowedTypes`, `maxFileSize`, `saveFormat`, `uploadUrl`, `imageUrl`, `removeUrl`, `dimension`, `resize`. |
| `linkSettings` | `LinkSettings` | — | `linkOnPaste`, `defaultTarget`, `autoPrependProtocol`, `defaultProtocol`, `allowedProtocols`. |
| `tableSettings` | `TableSettings` | — | `resize` toggle. |
| `listSettings` | `ListSettings` | — | `numberFormatListItems`, `bulletFormatListItems`, `checklistType`. |

### Lifecycle / Event Callbacks

| Event | Purpose |
| --- | --- |
| `change` | Called when editor content changes (insertion, deletion, formatting). |
| `created` | Called when the editor is fully initialized and rendered. |
| `destroyed` | Called when the editor is destroyed. |
| `focus` | Called when the editor receives focus. |
| `blur` | Called when the editor loses focus. |
| `beforeCommandExecute` | Called before a command runs, from any source; set `args.cancel = true` to stop it. |
| `commandExecuted` | Called after a command ran, with the outcome in `args.status`. |
| `beforeKeyAction` | Called before Enter, Backspace, or Delete is handled. |
| `selectionChanged` | Called when the selection changes. |
| `toolbarSettings.itemClicked` | Called whenever any toolbar button is clicked (main or quick toolbar). |
| `toolbarSettings.updatedToolbarStatus` | Called after the toolbar syncs its visual state with the current selection. |
| `slashCommandSettings.itemSelect` | Called when the user picks an item from the slash-command popup. |