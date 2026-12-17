# Editor Value, Content Safety and Paste Cleanup

How to load, read, save and submit content in the TypeScript Modern Rich Text Editor (`RichTextEditorUI`), how the `change` event works, how to keep your own application state in sync without breaking the caret, and how content is sanitized on load, paste and source edit.

## Table of Contents
- [Value Formats (valueFormat)](#value-formats-valueformat)
- [The EditorDocument JSON Shape](#the-editordocument-json-shape)
- [Setting the Value](#setting-the-value)
- [Reading the Content](#reading-the-content)
- [The change Event and saveInterval](#the-change-event-and-saveinterval)
- [save()](#save)
- [selectionChanged Event](#selectionchanged-event)
- [State Patterns (Uncontrolled Editor)](#state-patterns-uncontrolled-editor)
- [HTML Form Submission (enableFormSupport, reset)](#html-form-submission-enableformsupport-reset)
- [Persistence Across Reloads (enablePersistence)](#persistence-across-reloads-enablepersistence)
- [Placeholder, readOnly, enabled](#placeholder-readonly-enabled)
- [Security and Sanitization](#security-and-sanitization)
- [Paste Cleanup](#paste-cleanup)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

---

## Value Formats (valueFormat)

`valueFormat` decides the type of the `value` property, of `args.value` in the `change` event, and what `save()` writes.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `string \| EditorDocument` | `undefined` | Editor content in the format named by `valueFormat` |
| `valueFormat` | `'html' \| 'json' \| 'markdown'` (`ValueFormat`) | `'json'` | Format of `value`. Any other string throws `EditorConfigurationError` |
| `saveInterval` | `number` | `10000` | Milliseconds of inactivity after the latest edit before `change` fires. `0`, negative or `null` falls back to `10000` |
| `placeholder` | `string` | `''` | Hint text shown while the editor is empty |
| `enableFormSupport` | `boolean` | `false` | Renders a hidden `<textarea>` that carries the value for native form submit/reset |
| `enablePersistence` | `boolean` | `false` | Persists the editor state in `localStorage` (keyed by the host `id`) and restores it on reload |
| `allowedCssProperties` | `string[]` | long allowlist (see [Security](#security-and-sanitization)) | Inline CSS properties kept when parsing `value`, `insertContent` and pasted content |

| `valueFormat` | Type of `value` | Extension required |
| --- | --- | --- |
| `'json'` (default) | `EditorDocument` object | none |
| `'html'` | HTML string | none |
| `'markdown'` | Markdown string | `markdownExtension` (also included in `standardExtension`) |

Important: the default is `'json'`, not `'html'`. If you pass an HTML string, you must set `valueFormat: 'html'`.

Changing `valueFormat` at runtime converts the current `value` to the new format.

### HTML

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    valueFormat: 'html',
    value: '<h2>Release notes</h2><p>The editor stores content as <strong>HTML</strong>.</p>'
});
editor.appendTo('#editor');
```

### Markdown

When you set `extensions`, list every extension you need. `basicExtension` keeps the default formatting tools; `markdownExtension` enables Markdown parsing and serialization.

```ts
import { RichTextEditorUI, basicExtension, markdownExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, markdownExtension],
    valueFormat: 'markdown',
    value: '## Release notes\n\nThe editor stores content as **Markdown**.'
});
editor.appendTo('#editor');
```

With `markdownExtension` loaded, Markdown text pasted into the editor is also converted to formatted content.

---

## The EditorDocument JSON Shape

`EditorDocument` (exported type) is the editor's structured document. With `valueFormat: 'json'` it is what `value`, `args.value` and `getDocument()` hold.

```ts
interface EditorDocument {
    type: 'document';
    attrs: Record<string, unknown>;
    marks: EditorMark[];
    schemaVersion: number;   // currently 1
    children: BlockNode[];
}
```

Built-in node and mark types in the typed definition (`src/richtexteditor-ui/types/editor-document.ts`):

| Kind | `type` values | Notes |
| --- | --- | --- |
| Block nodes | `paragraph`, `heading` (`attrs.level` 1-4), `blockquote`, `codeBlock` (`attrs.language`), `orderedList` (`attrs.start`), `bulletList`, `listItem` | Text blocks accept `attrs.align` (`'left' \| 'center' \| 'right' \| 'justify'`), `attrs.indent`, `attrs.lineHeight` |
| Inline nodes | `text` (`text`, `marks`), `hardBreak` | |
| Marks | `bold`, `italic`, `underline`, `strike`, `subscript`, `superscript`, `code`, `link` (`attrs.href`, `target`, `rel`), `textColor` (`attrs.color`), `backgroundColor` (`attrs.color`) | |

Extensions (tables, images, callouts, checklists, etc.) register more node types at runtime. Do not hand-write those: generate them.

```ts
import { RichTextEditorUI, EditorDocument } from '@syncfusion/ej2-richtexteditor-ui';

const content: EditorDocument = {
    type: 'document',
    schemaVersion: 1,
    attrs: {},
    marks: [],
    children: [
        { type: 'heading', attrs: { level: 2 }, children: [{ type: 'text', text: 'Release notes' }] },
        {
            type: 'paragraph',
            children: [
                { type: 'text', text: 'The editor stores content as a ' },
                { type: 'text', text: 'JSON document', marks: [{ type: 'bold' }] },
                { type: 'text', text: '.' }
            ]
        }
    ]
};

const editor: RichTextEditorUI = new RichTextEditorUI({ valueFormat: 'json', value: content });
editor.appendTo('#editor');
```

Tip: to obtain valid JSON for existing content, load it once with `valueFormat: 'html'` and read it back with `getDocument()`.

---

## Setting the Value

- Initial content: the `value` option.
- Replace content later: assign `editor.value = ...`. The editor replaces the whole document (caret and selection are reset).

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({ valueFormat: 'html' });
editor.appendTo('#editor');

document.getElementById('load-btn')!.addEventListener('click', async (): Promise<void> => {
    const res: Response = await fetch('/api/article/42');
    const html: string = await res.text();
    editor.value = html; // valueFormat is 'html'
});
```

To insert content at the caret instead of replacing everything, use the command API: `editor.commands().insertContent().content('<p>Snippet</p>').apply()` (`content()` accepts a string or an object). Inserted HTML is parsed with the same schema and CSS allowlist as `value`.

---

## Reading the Content

All getters read the live document. They do not depend on `valueFormat` and include edits that have not yet raised `change`.

| Method | Returns |
| --- | --- |
| `getDocument()` | `EditorDocument \| null` (`null` before the editor is mounted) |
| `getHtml()` | HTML string (`''` before mount) |
| `getText()` | Plain text without markup (`''` before mount) |
| `getMarkdown()` | Markdown string. Requires `markdownExtension`; returns `''` without it |
| `value` (property) | Last committed value in `valueFormat`. Updated only by `change` or `save()` |

```ts
document.getElementById('get-btn')!.addEventListener('click', (): void => {
    console.log(editor.getHtml());
    console.log(editor.getText());
    console.log(editor.getDocument());
});
```

Rule of thumb: when the user clicks Save, read `getHtml()` / `getDocument()` / `getMarkdown()` directly rather than relying on `value`, which may lag by up to `saveInterval`.

---

## The change Event and saveInterval

`change` is debounced:

- It fires `saveInterval` ms (default `10000`) after the latest document edit. Every new edit restarts the timer, so a burst of typing raises one event.
- When the editor loses focus (blur), a pending change is raised immediately.
- A new `saveInterval` applies from the next edit; an already scheduled change keeps its delay.
- Before firing, the editor writes the content to `value` (and to the hidden textarea when `enableFormSupport` is on).

`ChangeEventArgs`:

| Field | Type | Description |
| --- | --- | --- |
| `name` | `'change'` | Event name |
| `value` | `string \| EditorDocument` | Current content in `valueFormat`; identical to `editor.value` at that moment |
| `action` | `'Insertion' \| 'Deletion' \| 'Moved' \| 'Replaced' \| 'Update' \| 'Unknown'` | Kind of the latest change |
| `affectedNodes` | `EditorNode[]` | Headless-editor nodes touched by the latest change |

```ts
import { RichTextEditorUI, ChangeEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    valueFormat: 'html',
    saveInterval: 2000,
    change: (args: ChangeEventArgs): void => {
        console.log(args.action, args.value);
    }
});
editor.appendTo('#editor');
```

Related: `focus` / `blur` events (`FocusEventArgs` / `BlurEventArgs` with `isInteracted`, `event`, `source: 'Event' | 'Method'`), and `focusIn()` / `focusOut()` methods.

---

## save()

`save()` writes the current content into `value` immediately, in the configured format, without raising `change`.

```ts
editor.save();
console.log(editor.value);
```

Use it before reading `value` (for example before a manual submit) when you do not want to wait for the `change` timer. `save()` writes `value` for the `'json'` and `'html'` formats; for `'markdown'` read `getMarkdown()` instead.

---

## selectionChanged Event

Fires on every selection move, including caret moves without edits and in read-only mode.

| Field | Type | Description |
| --- | --- | --- |
| `from`, `to` | `number` | Flat document offsets (meaningful for text selections) |
| `empty` | `boolean` | `true` for a collapsed caret |
| `text` | `string` | Selected text, `''` for a caret |
| `selection` | `Selection` | Full model selection; check `selection.type` (text, node, cell, all) before using offsets |
| `docChanged` | `boolean` | `true` when the same transaction also edited the document |

```ts
import { RichTextEditorUI, SelectionChangedEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    selectionChanged: (args: SelectionChangedEventArgs): void => {
        if (!args.empty) {
            console.log(`Selected: "${args.text}" (${args.from}-${args.to})`);
        }
    }
});
editor.appendTo('#editor');
```

---

## State Patterns (Uncontrolled Editor)

The editor owns its document. Treat `value` as the initial / replacement content, not as a two-way bound input that you echo back on every keystroke.

### Recommended: mirror the committed value

```ts
import { RichTextEditorUI, ChangeEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const initialHtml: string = '<p>Draft</p>';
let savedHtml: string = initialHtml;
let dirty: boolean = false;

const editor: RichTextEditorUI = new RichTextEditorUI({
    valueFormat: 'html',
    value: initialHtml,
    saveInterval: 1000,
    // Mirror the committed value into your state. Do NOT assign it back to `editor.value`.
    change: (args: ChangeEventArgs): void => {
        savedHtml = args.value as string;
        dirty = true;
    }
});
editor.appendTo('#editor');

document.getElementById('save-btn')!.addEventListener('click', async (): Promise<void> => {
    // Read the live content: `change` may not have fired yet.
    await fetch('/api/article', { method: 'PUT', body: editor.getHtml() });
    dirty = false;
});
```

### Loading a different document (switching records)

Either assign `value`, or destroy and re-create the editor:

```ts
// Option A: replace the content (keeps the same editor instance)
editor.value = doc.html;

// Option B: re-create per record (clean undo history, clean state)
editor.destroy();
editor = new RichTextEditorUI({ valueFormat: 'html', value: doc.html });
editor.appendTo('#editor');
```

For Option B declare the variable with `let editor: RichTextEditorUI`.

### Pitfalls of feeding value back on every change

```ts
// Anti-pattern
const editor: RichTextEditorUI = new RichTextEditorUI({
    valueFormat: 'html',
    change: (a: ChangeEventArgs): void => { editor.value = a.value as string; }
});
```

- Setting `value` replaces the whole document, so the caret jumps and the selection is lost.
- `change` is debounced (`saveInterval`, default 10 s). Your stored copy is stale between edits, so writing it back can overwrite newer typing.
- In JSON format the value is an object; a new object identity looks like a new value.
- If you must accept external updates (for example from another source), compare first and only assign when the content really differs: `if (incoming !== editor.getHtml()) { editor.value = incoming; }`.

---

## HTML Form Submission (enableFormSupport, reset)

With `enableFormSupport: true` the editor appends a hidden `<textarea>` to its host element:

- The textarea `name` comes from `htmlAttributes.name`, else the host `name` attribute, else the host `id`.
- It is updated on every `change`. Clicking a submit button blurs the editor, which flushes the pending change before the form posts.
- In JSON format the textarea contains `JSON.stringify(document)`.
- A native form `reset` restores the editor to its initial `value`.

```html
<form id="articleForm" action="/save" method="post">
    <div id="editor"></div>
    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
</form>
```

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    htmlAttributes: { name: 'article' },
    enableFormSupport: true,
    valueFormat: 'html',
    value: '<p>Draft article</p>'
});
editor.appendTo('#editor');
```

`reset()` method: restores the initial `value` from code (works with or without form support). If no initial value was set, it clears the editor.

```ts
document.getElementById('discard-btn')!.addEventListener('click', (): void => {
    editor.reset();
});
```

For SPA submits (`fetch`), you do not need `enableFormSupport`; read `getHtml()` in the submit handler. For validation such as "required", check `getText().trim() === ''`.

```ts
document.getElementById('articleForm')!.addEventListener('submit', (e: Event): void => {
    e.preventDefault();
    if (editor.getText().trim() === '') {
        showError('Body is required');
        return;
    }
    submit({ body: editor.getHtml() });
});
```

---

## Persistence Across Reloads (enablePersistence)

`enablePersistence: true` stores the editor state in `localStorage` and restores it on reload. Give each editor a unique, stable `id` on its host element, because the storage key is derived from it.

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({ enablePersistence: true });
editor.appendTo('#articleEditor');
```

For drafts you control (per user, per record, server-side), prefer your own storage from `change`.

---

## Placeholder, readOnly, enabled

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `placeholder` | `string` | `''` | Hint shown while empty; hidden once the user types |
| `readOnly` | `boolean` | `false` | Content cannot be modified; toolbar items are disabled; selection and `selectionChanged` still work |
| `enabled` | `boolean` | `true` | `false` disables the whole editor (no input, toolbar disabled) |

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({ placeholder: 'Start typing your release notes...' });
editor.appendTo('#editor');
```

---

## Security and Sanitization

The editor protects content in the browser, but a client can send anything. Always validate and sanitize on the server too.

### 1. Schema-limited content

Content is stored as a structured document. Only the nodes, marks and attributes defined by the loaded extensions are kept. Unknown elements and attributes in loaded, inserted or pasted HTML are dropped. Content edited in the source code view is parsed the same way: `<script>` tags, `on*` event attributes and `javascript:` links are removed and the user sees a notice.

Consequence: if an extension is not loaded, its content type cannot survive a load. For example, loading HTML containing `<table>` without `tableExtension` (or `standardExtension`) drops the table structure.

### 2. allowedCssProperties

Controls which inline `style` properties survive parsing of `value`, `commands().insertContent()` and pasted content.

| Value | Effect |
| --- | --- |
| not set / `null` | Default allowlist (below) |
| array | Replaces the default allowlist |
| `[]` | Keeps only the structural `list-style-type` / `list-style` properties |

Default allowlist: `background`, `background-color`, `border` (and all `border-*` side/width/style/color variants, `border-radius`, `border-collapse`, `border-spacing`), `clear`, `color`, `direction`, `font`, `font-family`, `font-size`, `font-weight`, `font-style`, `font-variant`, `font-variant-caps`, `height`, `letter-spacing`, `word-spacing`, `line-height`, `list-style-type`, `margin` (+ sides), `max-height`, `max-width`, `min-height`, `min-width`, `padding` (+ sides), `table-layout`, `text-align`, `text-decoration`, `text-decoration-line`, `text-transform`, `text-indent`, `vertical-align`, `white-space`, `width`.

Do not add layout properties such as `position`, `top`, `left`, `right`, `overflow`, `visibility`, `display` or `flex-direction` unless required: they can let content escape or alter the editing surface.

```ts
import { RichTextEditorUI, standardExtension } from '@syncfusion/ej2-richtexteditor-ui';

// Keep only colors and alignment from incoming HTML.
const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    valueFormat: 'html',
    allowedCssProperties: ['color', 'background-color', 'text-align'],
    value: '<p style="color:red; position:fixed; top:0">Only the color survives</p>'
});
editor.appendTo('#editor');
```

### 3. Link protocols

`linkSettings.allowedProtocols` (default `['http', 'https', 'mailto', 'tel']`) rejects other schemes such as `javascript:`.

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    linkSettings: { allowedProtocols: ['https'] }
});
```

Video and audio URLs are validated by the editor before insertion.

### 4. Paste filtering

`pasteCleanupSettings.deniedTags` / `deniedAttrs` remove extra markup from pasted content (see [Paste Cleanup](#paste-cleanup)).

### 5. Uploads

Restrict `allowedTypes` and `maxFileSize` in `imageSettings`, `videoSettings` and `audioSettings`; re-check type and size on the upload endpoint; send auth tokens from `fileUploading`. See the media references.

### 6. XSS guidance

- Never assign stored editor HTML to `innerHTML` without sanitizing it on the server (or with a trusted sanitizer) first; the editor's client-side schema is not a security boundary for content that did not pass through it.
- Storing `json` (`EditorDocument`) gives you a structured tree that is easier to validate server-side (allowed node types, `link` `href` schemes) than free-form HTML. Validate it anyway.
- Keep AI service keys on your server (AI Assist should point to your own endpoint).
- The editor's own `<script>` / `on*` / `javascript:` stripping applies to source-code edits and schema parsing; do not rely on it to clean data coming from other clients.

---

## Paste Cleanup

Paste cleanup detects the source (Word, Excel, PowerPoint, Outlook, OneNote, Google Docs/Sheets, Apple apps, IDEs, Markdown, plain text, web pages), removes unsupported or unsafe markup and keeps the formatting the editor supports.

Required extension: `pasteCleanupExtension` (included in `standardExtension`, not in `basicExtension`). No toolbar item.

### pasteCleanupSettings

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `boolean` | `false` | Shows a dialog on each paste: Keep formatting / Clean formatting / Plain text. A pasted web address is still inserted as a link |
| `plainText` | `boolean` | `false` | Always paste as plain text. Takes precedence over `keepFormat` |
| `keepFormat` | `boolean` | `true` | Keep supported formatting. `false` removes font, color, size and other appearance styles but keeps paragraphs, headings, lists, tables, links, images, bold/italic. Ignored when `plainText` is `true` |
| `deniedTags` | `string[]` | `null` | Tags removed from pasted content (the text inside is kept). Supports `a[href]` (only links with href) and `a[!href]`. `b`/`strong` and `i`/`em` are treated as the same tag |
| `deniedAttrs` | `string[]` | `null` | Attributes removed from pasted elements, such as `'style'`, `'class'`, `'id'` |

Keyboard: Ctrl+Shift+V (Cmd+Shift+V on macOS) pastes as plain text once, without the prompt.

```ts
import { RichTextEditorUI, basicExtension, pasteCleanupExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, pasteCleanupExtension],
    pasteCleanupSettings: {
        prompt: true,
        deniedTags: ['iframe', 'object', 'form'],
        deniedAttrs: ['class', 'id', 'title']
    }
});
editor.appendTo('#editor');
```

### Paste events

| Event | When | Args (`PasteCleanupArgs`) |
| --- | --- | --- |
| `beforePasteCleanup` | Before cleanup. Assign `args.value` to replace the raw clipboard HTML | `value`, `pasteSource`, `mode` |
| `afterPasteCleanup` | After cleanup, before insertion. Assign `args.value` to replace what is inserted | `value`, `pasteSource`, `mode`, `images`, `filesData` |

- `pasteSource`: `'word' | 'excel' | 'googleDocs' | 'googleSheets' | 'outlook' | 'oneNote' | 'apple' | 'ide' | 'markdown' | 'plainText' | 'browser' | 'generic' | 'internal'` (typed as `string`).
- `mode`: `'keepFormat' | 'cleanFormat' | 'plainText'`.
- `images` (`PastedImageInfo[]`): `kind` (`'hosted' | 'local' | 'unresolved' | 'rejected'`), `src`, `action` (`'kept' | 'preview' | 'uploadQueued' | 'removed'`), `reason?`.
- `filesData`: local image `File[]` that will be uploaded or stored.
- Both events fire only for HTML pastes; a plain-text paste raises neither. There is no `cancel` field; to block content, set `args.value = ''`.

```ts
import {
    RichTextEditorUI, basicExtension, pasteCleanupExtension, PasteCleanupArgs
} from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, pasteCleanupExtension],
    afterPasteCleanup: (args: PasteCleanupArgs): void => {
        console.log(`Pasted from ${args.pasteSource} as ${args.mode}`);
        args.value = args.value.replace(/Confidential/g, '');
        (args.images || [])
            .filter((img) => img.action === 'removed')
            .forEach((img) => console.warn('Image removed:', img.src, img.reason));
    }
});
editor.appendTo('#editor');
```

### Pasted images

Web-hosted images (`http:` / `https:`) are kept. Local images (for example from Word) are uploaded to `imageSettings.uploadUrl` or stored in the format set by `imageSettings.saveFormat`. Pasting a URL over selected text creates a link.

---

## Common Use Cases

### Autosave to the server while typing

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    valueFormat: 'json',
    saveInterval: 3000,
    change: (args: ChangeEventArgs): void => {
        fetch('/api/drafts/42', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ doc: args.value })   // EditorDocument in json format
        });
    }
});
editor.appendTo('#editor');
```

### Store JSON, render HTML elsewhere

Keep `valueFormat: 'json'` for storage, and call `getHtml()` when you need HTML for email or preview. Load stored JSON back by passing it to `value`.

### Store Markdown

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],   // includes markdownExtension
    valueFormat: 'markdown',
    value: md
});
editor.appendTo('#editor');
// read: editor.getMarkdown()
```

### Dirty flag and "unsaved changes" prompt

Set `dirty` in `change`; also compare `getHtml()` with the last saved HTML on `beforeunload` since `change` can lag by `saveInterval`.

### Empty-content check

`editor.getText().trim().length === 0` (HTML of an empty editor is not an empty string).

### Paste only plain text in a comment box

`pasteCleanupSettings: { plainText: true }` with `pasteCleanupExtension` loaded.

### Strip all inline styles from pasted Word content but keep structure

`pasteCleanupSettings: { keepFormat: false }`, or `deniedAttrs: ['style', 'class']`.

### Remove links from pasted content

`pasteCleanupSettings: { deniedTags: ['a[href]'] }` (the link text is kept).

---

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| HTML string shows as raw text or fails to load | Default `valueFormat` is `'json'`. Set `valueFormat: 'html'` |
| `getMarkdown()` returns `''`, or `valueFormat: 'markdown'` content is not parsed | Load `markdownExtension` (or `standardExtension`) |
| `value` / `args.value` lags behind typing | `change` is debounced by `saveInterval` (10 s default). Lower it, call `save()`, or read `getHtml()` |
| Caret jumps to start while typing | You are assigning `args.value` back to `editor.value`. Keep the editor uncontrolled |
| Tables / images / callouts vanish after loading HTML | Their extensions are not loaded, so the schema drops them. Load the extension or `standardExtension` |
| Inline styles disappear on load or paste | Not in `allowedCssProperties`. Add the property (avoid layout properties) |
| `beforePasteCleanup` / `afterPasteCleanup` never fire | `pasteCleanupExtension` not loaded, or the paste was plain text |
| Form posts empty or stale content | `enableFormSupport` not set, or no `name` (`htmlAttributes.name` / host `name` / `id`) |
| Persistence does not restore | Missing or changing host `id`; `enablePersistence` must be `true` |
| `EditorConfigurationError: Invalid valueFormat` | `valueFormat` must be exactly `'html'`, `'json'` or `'markdown'` |
