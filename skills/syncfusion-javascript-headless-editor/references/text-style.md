# Text Style

The `textStyleExtension` registers the shared `textStyle` mark that stores inline text color, background color, font family, and font size, and renders them as a single `<span style="...">`.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Mark attributes](#mark-attributes)
- [Configure text style options](#configure-text-style-options)
- [Commands](#commands)
- [API references](#api-references)

## Register the extension

The `textStyle` mark is the storage layer used by the font color, background color, font family, and font size extensions. Register those extensions to get their commands; register `textStyleExtension` directly only for standalone use.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, textStyleExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, textStyleExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Mark attributes

| Attribute | CSS property | Description |
|-----------|--------------|-------------|
| `color` | `color` | Inline text color. |
| `backgroundColor` | `background-color` | Text highlight color. |
| `fontFamily` | `font-family` | Typeface. Names containing spaces or digits are quoted in the rendered CSS. |
| `fontSize` | `font-size` | Font size, such as `16px`. |

All attributes default to `null`. When parsing HTML, nested `<span style>` elements are merged and the innermost value wins for shared properties.

## Configure text style options

| Option | Description | Default |
|--------|-------------|---------|
| `htmlAttributes` | Custom HTML attributes applied to the rendered `<span>`. | `{}` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, textStyleExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        textStyleExtension.configure({
            htmlAttributes: { class: 'custom-text-style' }
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

This extension registers no commands, keyboard shortcuts, or input rules. Use the commands of the extensions that write to the mark:

| Extension | Reference |
|-----------|-----------|
| Font color, background color, font family, font size | [mark-types.md](mark-types.md) |

## API references

`textStyleExtension` is exported as an `ExtensionDefinition<ExtensionOptions>`; its only option is `htmlAttributes` (`Readonly<Record<string, string>>`).
