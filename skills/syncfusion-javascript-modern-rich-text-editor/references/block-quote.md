# Block Quote in Syncfusion JavaScript Modern Rich Text Editor

A block quote wraps the current block in a `<blockquote>` element to visually set it apart from surrounding text. The Modern Rich Text Editor exposes the block quote through the `Quote` built-in toolbar identifier and through the `Blockquote` slash-command entry.

## Table of contents

- [Overview](#overview)
- [Commands support](#commands-support)
- [Configuring block quote](#configuring-block-quote)
- [Exposing block quote through the slash command](#exposing-block-quote-through-the-slash-command)

## Overview

| Public surface | Identifier | Dispatched command |
| --- | --- | --- |
| Toolbar item | `Quote` | `blockQuote` |
| Slash command | `Blockquote` | `blockQuote` |

`Quote` belongs to `quoteExtension`, which is part of `basicExtension` (the default when `extensions` is omitted). The slash-command popup needs `slashCommandExtension`, which is part of `standardExtension`.

## Commands support

The `blockQuote` command does not require a payload. It toggles a blockquote on the current selection: invoking it on a plain paragraph wraps it in a blockquote, and invoking it again on the resulting blockquote unwraps it.

| Command | Payload | Toolbar item | Slash-command entry |
| --- | --- | --- | --- |
| `blockQuote` | — | `Quote` | `Blockquote` |

## Configuring block quote

Add the `Quote` toolbar item alongside the other block-format buttons, and add `Blockquote` to `slashCommandSettings.items` if you want to expose it through the slash-command popup as well.

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: {
        items: [
            'Bold', 'Italic', 'Underline', '|',
            'Formats', 'Alignment', '|',
            'Quote', 'CodeBlock', '|',
            'Undo', 'Redo'
        ]
    },
    slashCommandSettings: {
        items: ['Blockquote']
    },
    placeholder: 'Quote a passage...'
});

editor.appendTo('#editor');
```

## Exposing block quote through the slash command

To expose the same block formats through the slash-command popup, load `slashCommandExtension` and list the matching entries in `slashCommandSettings.items`. The popup reuses the toolbar identifiers for formats that share a name and adds dedicated entries for the callout variants and collapsible headings.

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: {
        items: ['Formats', 'Alignment', 'Quote', 'CodeBlock', 'HorizontalLine', 'Callout']
    },
    slashCommandSettings: {
        items: [
            'Paragraph',
            'Heading 1', 'Heading 2', 'Heading 3', 'Heading 4',
            'Blockquote',
            'Info', 'Success', 'Warning', 'Error', 'Note',
            'Collapsible Paragraph',
            'Collapsible Heading 1', 'Collapsible Heading 2',
            'Collapsible Heading 3', 'Collapsible Heading 4'
        ]
    },
    placeholder: 'Type something...'
});

editor.appendTo('#editor');
```

Slash command is an extension. If `slashCommandExtension` is not loaded, the popup is not available even when `slashCommandSettings.items` is set. Slash items whose own extension is missing are dropped with a dev-mode warning. See [features.md](features.md) for the full slash command setup and its `itemSelect` event.

For the other block formats see [codeblock.md](codeblock.md), [callout.md](callout.md), [collapsible.md](collapsible.md), and [toolbar.md](toolbar.md).