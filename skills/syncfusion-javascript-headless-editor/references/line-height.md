# Line Height

The `lineHeightExtension` registers the `setLineHeight` and `unsetLineHeight` commands for applying a unitless line-height multiplier to text blocks.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Block attributes](#block-attributes)
- [Configure line height options](#configure-line-height-options)
- [Commands](#commands)
- [API references](#api-references)
  - [LineHeightOptions](#lineheightoptions)
  - [SetLineHeightPayload](#setlineheightpayload)

## Register the extension

The extension is not part of `basicExtensions`; register it explicitly. It contributes only the commands. The `lineHeight` attribute and its DOM rendering live on the `paragraph` and `heading` extensions.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, lineHeightExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, lineHeightExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Block attributes

| Attribute | Description |
|-----------|-------------|
| `lineHeight` | Positive unitless line-height multiplier stored on the block. Defaults to `null` and is left out of the document JSON while unset. |

## Configure line height options

| Option | Description | Default |
|--------|-------------|---------|
| `types` | Block node types that can receive a line height. | `['paragraph', 'heading']` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, lineHeightExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        lineHeightExtension.configure({ types: ['paragraph'] })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

| Command | Description |
|---------|-------------|
| `setLineHeight({ lineHeight })` | Sets the line height on the eligible blocks in the selection. Accepts a positive unitless number as a string, such as `1`, `1.15`, `1.5`, `2`, `2.5`, or `3`. Values with units, keywords, or non-positive numbers are rejected and nothing changes. |
| `unsetLineHeight()` | Removes the line height from the eligible blocks in the selection. |

```ts
editor.commands.setLineHeight({ lineHeight: '1.5' });

editor.commands.unsetLineHeight();
```

## API references

This section documents the line-height-related public API surface — extension options and command payloads.

### LineHeightOptions

`LineHeightOptions` — options for the Line Height extension.

| Property | Type | Description |
|----------|------|-------------|
| `types` | `string[]` | Block node types that may receive a line-height attribute. |

### SetLineHeightPayload

`SetLineHeightPayload` — payload for the `setLineHeight` command.

| Property | Type | Description |
|----------|------|-------------|
| `lineHeight` | `string` | Positive unitless line-height multiplier, such as `1.5`, `3`, or `4`. |
