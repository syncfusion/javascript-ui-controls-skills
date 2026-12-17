# Markdown

The `markdownExtension` enables Markdown import and export through `editor.getMarkdown()` and `editor.setMarkdown()`, and converts Markdown text pasted into the editor into formatted content.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Configure markdown options](#configure-markdown-options)
- [Import and export](#import-and-export)
- [Paste conversion](#paste-conversion)
- [API references](#api-references)
  - [MarkdownExtensionOptions](#markdownextensionoptions)

## Register the extension

The extension is not part of `basicExtensions`; register it explicitly. It adds no nodes, marks, commands, keyboard shortcuts, or input rules.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, markdownExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, markdownExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Configure markdown options

| Option | Description | Default |
|--------|-------------|---------|
| `allowHtml` | Parses raw HTML blocks inside Markdown (for example `<div data-type="callout">…</div>`) through the schema, so custom blocks survive a Markdown round trip. When `false`, raw HTML blocks are not imported. Inline HTML tags are never imported. Imported HTML is always sanitized. Export is unaffected. | `true` |
| `enablePasteConversion` | Converts pasted text that looks like Markdown into formatted content. When `false`, the Markdown markers stay as typed text. | `true` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, markdownExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        markdownExtension.configure({
            allowHtml: false,
            enablePasteConversion: false
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Import and export

| Method | Description |
|--------|-------------|
| `setMarkdown(markdown)` | Replaces the document with the parsed Markdown. Returns `true` on success. Returns `false` and keeps the previous content when the Markdown cannot be parsed, the extension is not registered, or the editor is destroyed. An empty or whitespace-only string resets the document to a single empty paragraph. |
| `getMarkdown()` | Returns the document as a Markdown string. Returns an empty string when the extension is not registered. A node with no Markdown representation is written as an HTML block so its content is not lost. |

```ts
editor.setMarkdown('# Getting Started\n\nThis is **bold** text.\n');

const markdown: string = editor.getMarkdown();
```

## Paste conversion

When `enablePasteConversion` is `true`, pasted plain text that looks like Markdown (a heading, list, table, code fence, and so on) is parsed and inserted as formatted nodes. This applies to clipboard paste only; `insertContent` and `insertContentAt` are not affected.

## API references

This section documents the Markdown-related public API surface — extension options and other types specific to this extension.

### MarkdownExtensionOptions

`MarkdownExtensionOptions` — options for the Markdown extension.

| Property | Type | Description |
|----------|------|-------------|
| `allowHtml` | `boolean` | Whether raw HTML blocks inside Markdown are parsed into editor content. Import only. |
| `enablePasteConversion` | `boolean` | Whether Markdown pasted into the editor is converted into rich content. |
