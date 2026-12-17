# Inline Styles

The `inlineStylesExtension` keeps the CSS found in pasted or loaded HTML `style` attributes by storing it in an `inlineStyles` attribute on nodes and marks, and writes it back when rendering. The companion `inlineStylesExportExtension` exports HTML with the content styles inlined.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Attributes](#attributes)
- [Configure inline styles options](#configure-inline-styles-options)
- [Export HTML with inline styles](#export-html-with-inline-styles)
- [Configure export options](#configure-export-options)
- [API references](#api-references)
  - [InlineStylesOptions](#inlinestylesoptions)
  - [HtmlWithInlineStylesOptions](#htmlwithinlinestylesoptions)

## Register the extension

The extension is not part of `basicExtensions`; register it explicitly. It adds no commands, keyboard shortcuts, or input rules.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, inlineStylesExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, inlineStylesExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Attributes

| Attribute | Description |
|-----------|-------------|
| `inlineStyles` | CSS declarations kept from the element's `style` attribute. Defaults to `null` and is left out of the document JSON while unset. |

Unsafe declarations are dropped. Properties already represented by a dedicated attribute (for example `text-align` on a paragraph, or `color` on a `textStyle` mark) are not duplicated.

## Configure inline styles options

| Option | Description | Default |
|--------|-------------|---------|
| `allowedProperties` | CSS properties to keep. `null` keeps every safe property. A trailing `*` matches a prefix, such as `'border*'`. | `null` |
| `deniedProperties` | CSS properties never kept. | `['mso-*']` |
| `nodes` | Node types that receive the attribute. | `['*']` |
| `excludeNodes` | Node types skipped by `'*'`. | `['hard_break', 'codeBlock', 'image', 'imageInline']` |
| `marks` | Mark types that receive the attribute. | `['*']` |
| `excludeMarks` | Mark types skipped by `'*'`. | `['commentThread', 'trackedDeletion']` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, inlineStylesExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        inlineStylesExtension.configure({
            allowedProperties: ['border*', 'letter-spacing'],
            nodes: ['paragraph', 'heading']
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Export HTML with inline styles

Register `inlineStylesExportExtension` to call `getHtmlWithInlineStyles()`. It writes the matching CSS declarations of the given stylesheets into `style` attributes of the HTML. The editor state and live DOM are not modified. Without the extension the method resolves an empty string.

```ts
import { HeadlessEditor, basicExtensions, inlineStylesExportExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, inlineStylesExportExtension]
});

const html: string = await editor.getHtmlWithInlineStyles({
    stylesheets: ['https://cdn.example.com/content.css'],
    inlineCss: '.e-headless-editor h1 { color: teal }'
});
```

The promise rejects when a stylesheet URL cannot be loaded, and resolves an empty string on invalid arguments or a styling error.

## Configure export options

`inlineStylesExportExtension.configure()` accepts the same fields as the call-time options. Call-time `stylesheets` replace the configured ones; call-time `inlineCss` is applied after the configured `inlineCss`.

| Option | Description | Default |
|--------|-------------|---------|
| `stylesheets` | Stylesheets applied in order, later ones overriding earlier ones. Each entry is CSS text or a URL or path that is fetched. | The bundled Tailwind 3 content styles |
| `inlineCss` | CSS text applied after every stylesheet. | Not set |

```ts
inlineStylesExportExtension.configure({ inlineCss: 'p { margin: 0 }' });
```

## API references

### InlineStylesOptions

`InlineStylesOptions` — options for the Inline Styles extension.

| Property | Type | Description |
|----------|------|-------------|
| `allowedProperties` | `readonly string[] \| null` | CSS properties to keep; `null` keeps every safe one. |
| `deniedProperties` | `readonly string[]` | CSS properties never kept. |
| `nodes` | `readonly string[]` | Node types that receive the attribute. |
| `excludeNodes` | `readonly string[]` | Node types skipped by `'*'`. |
| `marks` | `readonly string[]` | Mark types that receive the attribute. |
| `excludeMarks` | `readonly string[]` | Mark types skipped by `'*'`. |

### HtmlWithInlineStylesOptions

`HtmlWithInlineStylesOptions` — options for `getHtmlWithInlineStyles()` and `inlineStylesExportExtension`.

| Property | Type | Description |
|----------|------|-------------|
| `stylesheets` | `string[]` | Stylesheets as CSS text or URLs, applied in order. |
| `inlineCss` | `string` | CSS text applied after every stylesheet. |
