# File Preview

## Table of Contents
- [Overview](#overview)
- [Opening a File Preview](#opening-a-file-preview)
- [Supported File Types](#supported-file-types)
- [Files the Assistant Can Create](#files-the-assistant-can-create)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

This guide covers how generated files appear in the AI AssistView and how the preview pane opens them.

---

## Overview

When the assistant generates a file, the response shows a file card. Clicking the card opens the file in a preview pane beside the conversation, when the file type can be previewed. The preview depends on the file's extension and MIME type. No property sets it.

The preview pane is part of the component. The file is sent to the response with the `sink.file()` call of the provider, as shown in the example below.

---

## Opening a File Preview

A file card shows the file name and its kind. Clicking the card opens the file in the preview pane. The close button of the pane removes it.

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    promptRequest: (args: any): void => {
        // The provider adds the generated files to the response with sink.file().
        // Each file card opens the preview pane when clicked.
    }
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Supported File Types

A file is matched by its extension first, then by its MIME type.

| Handling | File types | Behavior |
|---|---|---|
| Preview in the pane: PDF | `.pdf`, `application/pdf` | Shown in the pane in a frame. |
| Preview in the pane: image | `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, and `image/*` | Shown in the pane. SVG files are rendered as an image. |
| Preview in the pane: Markdown | `.md`, `.markdown`, `text/markdown` | Shown as rendered Markdown. A **Code** tab shows the source, and a **Preview** tab returns to the rendered view. |
| Preview in the pane: HTML | `.html`, `.htm`, `text/html` | Shown as a rendered page. A **Code** tab shows the source, and a **Preview** tab returns to the rendered view. |
| Preview in the pane: CSV | `.csv` | Shown as text. A tab switches between the table and the source. |
| Preview in the pane: text | `.txt`, `.log`, `.json`, `.xml`, and other `text/*` types | Shown as plain text. |
| Document types: DOCX | `.docx` | The pane shows a zoom control and the note that the file cannot be previewed. |
| Not previewed: XLSX, PPTX, ZIP, BIN | `.xlsx`, `.pptx`, `.zip`, `.bin` | The pane shows the note that the file cannot be previewed. Download the file instead. |
| Download only | Any other type | The pane shows the message "This file type cannot be previewed. Download it to open it." |

If a file cannot be loaded, the pane shows a preview failure message, and the file can still be downloaded.

---

## Files the Assistant Can Create

The built-in create-file tool can create files in these formats: `md`, `txt`, `csv`, `json`, `xml`, `html` and `svg`. Each has a preview type in the table above.

---

## Edge Cases and Restrictions

- Preview is decided by the file. You cannot turn it on or off with a property.
- The file types marked as not previewed open only the download action; the pane does not open them in a new browser tab.
- A file whose link has expired cannot be previewed; the pane shows a failure message.
- A file type that is not in the table is download-only.

---

## Best Practices

- Give generated files a clear name and the right extension, since the extension decides the preview.
- Use Markdown, HTML, CSV or SVG for output that users need to read in the pane.
- Provide a download path for types that cannot be previewed.
- For attachments that users send to the assistant, see [file-attachments.md](file-attachments.md).

---

## Summary

**Key Concepts:**
- A file card opens the file in a preview pane when its type can be previewed
- The extension is checked first, then the MIME type
- Markdown and HTML have Code and Preview tabs; CSV has a table and source view
- Types that cannot be previewed show a message and can be downloaded
