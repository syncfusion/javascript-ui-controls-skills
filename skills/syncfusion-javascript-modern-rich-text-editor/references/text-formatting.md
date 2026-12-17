# Text Formatting in Syncfusion JavaScript Modern Rich Text Editor

Inline (character-level) formatting for `RichTextEditorUI`: bold/italic/underline/strikethrough, subscript/superscript, inline code, text case, font family, font size, font color, background (highlight) color, line height, clear formatting and the format painter. Every feature is an extension; a toolbar item is dropped (with a console warning) when its extension is not loaded.

## Table of contents

- [Setup rules that apply to every feature](#setup-rules-that-apply-to-every-feature)
- [Feature map](#feature-map)
- [Inline formats (Bold, Italic, Underline, Strikethrough, Inline Code)](#inline-formats-bold-italic-underline-strikethrough-inline-code)
- [Subscript and superscript](#subscript-and-superscript)
- [Uppercase and lowercase](#uppercase-and-lowercase)
- [Font family](#font-family)
- [Font size](#font-size)
- [Font color and background color](#font-color-and-background-color)
- [Line height](#line-height)
- [Clear formatting](#clear-formatting)
- [Format painter](#format-painter)
- [Applying formats from code](#applying-formats-from-code)
- [Intercepting formatting commands](#intercepting-formatting-commands)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Setup rules that apply to every feature

- Import everything from `@syncfusion/ej2-richtexteditor-ui`.
- Import the theme CSS once in your entry file (for example `main.ts`):
  ```ts
  import '@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
  ```
- With no `extensions` option (or an empty array) the editor loads `basicExtension`. As soon as you pass a non-empty `extensions` array it **replaces** the default, so always include `basicExtension` (or `standardExtension`) next to individual extensions: `extensions: [basicExtension, fontColorExtension]`.
- Loading an extension does **not** add its toolbar item. Add the item string to `toolbarSettings.items` (or `quickToolbarSettings.text`).
- Settings types: use exported models where they exist (`ToolbarSettingsModel`, `FontColorModel`, `BackgroundColorModel`, `ClearFormatSettingsModel`, `FormatPainterSettingsModel`). For `fontFamily`, `fontSize`, `lineHeight` use `RichTextEditorUIModel['fontFamily']` etc. (no standalone `FontFamilyModel` export is listed in the public model index; the user guide samples use the indexed type).

## Feature map

| Feature | Toolbar item | Extension | In preset | Command builder |
| --- | --- | --- | --- | --- |
| Bold | `Bold` | `boldExtension` | basic | `bold()` |
| Italic | `Italic` | `italicExtension` | basic | `italic()` |
| Underline | `Underline` | `underlineExtension` | basic | `underline()` |
| Strikethrough | `Strikethrough` | `strikeThroughExtension` | basic | `strikethrough()` |
| Inline code | `InlineCode` | `inlineCodeExtension` | basic | `inlineCode()` |
| Subscript | `Subscript` | `subscriptExtension` | standard | `subscript()` |
| Superscript | `Superscript` | `superscriptExtension` | standard | `superscript()` |
| Uppercase | `UpperCase` | `toUpperCaseExtension` | standard | `uppercase()` |
| Lowercase | `LowerCase` | `toLowerCaseExtension` | standard | `lowercase()` |
| Font family | `FontName` | `fontFamilyExtension` | standard | `fontName().family(...)` |
| Font size | `FontSize` | `fontSizeExtension` | standard | `fontSize().size(...)` |
| Font color | `FontColor` | `fontColorExtension` | standard | `fontColor().color(...)` |
| Background color | `BackgroundColor` | `backgroundColorExtension` | standard | `backgroundColor().color(...)` |
| Line height | `LineHeight` | `lineHeightExtension` | standard | `lineHeight().lineHeight(...)` |
| Clear format | `ClearFormat` | `clearFormatExtension` | standard | `clearFormat()` |
| Format painter | `FormatPainter` | `formatPainterExtension` | standard | `copyFormat()`, `pasteFormat()`, `stopFormatPainter()`, `clearCopiedFormat()` |

Note the casing traps: the toolbar item is `Strikethrough` but the extension is `strikeThroughExtension`; the toolbar items are `UpperCase` / `LowerCase` but the extensions are `toUpperCaseExtension` / `toLowerCaseExtension` and the commands are `uppercase()` / `lowercase()`; the font family toolbar item is `FontName` and its command is `fontName()`.

The default toolbar (basic preset) is: `Undo, Redo, |, Bold, Italic, Underline, Strikethrough, |, Formats, Quote, |, NumberFormatList, BulletFormatList, |, Link, |, HorizontalLine, InlineCode`.

## Inline formats (Bold, Italic, Underline, Strikethrough, Inline Code)

These are in `basicExtension`, so the default editor already has them. `InlineCode` renders the selection in a monospace font for short code fragments; use a code block for multi-line code (see [block-formatting.md](block-formatting.md)).

```ts
import { RichTextEditorUI, ToolbarSettingsModel } from '@syncfusion/ej2-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'InlineCode']
};

const editor: RichTextEditorUI = new RichTextEditorUI({
    toolbarSettings: toolbarSettings,
    value: '<p>Select some text and press <strong>Ctrl+B</strong>.</p>'
});

editor.appendTo('#editor');
```

### Inline formats in the quick toolbar

The text quick toolbar appears next to a text selection. `quickToolbarSettings.text` defaults to `null`, which means no text quick toolbar is rendered until you set items.

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    quickToolbarSettings: {
        text: ['Bold', 'Italic', 'Underline', '|', 'Formats', 'Link']
    }
});

editor.appendTo('#editor');
```

### Markdown-style auto-format

With `interactionSettings.enableAutoFormat` (default `true`), typing Markdown syntax such as `**text**` applies the format. Set `interactionSettings: { enableAutoFormat: false }` to keep the characters as plain text.

## Subscript and superscript

Load `subscriptExtension` and `superscriptExtension` (both in `standardExtension`) and add `Subscript` / `Superscript`.

```ts
import {
    RichTextEditorUI, basicExtension, subscriptExtension, superscriptExtension
} from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, subscriptExtension, superscriptExtension],
    toolbarSettings: { items: ['Bold', 'Italic', '|', 'Subscript', 'Superscript'] },
    value: '<p>H2O and x2</p>'
});

editor.appendTo('#editor');
```

## Uppercase and lowercase

`UpperCase` and `LowerCase` change the characters of the selected text itself (not a CSS `text-transform` style), so the change is permanent and survives export.

```ts
import {
    RichTextEditorUI, basicExtension, toUpperCaseExtension, toLowerCaseExtension
} from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, toUpperCaseExtension, toLowerCaseExtension],
    toolbarSettings: { items: ['UpperCase', 'LowerCase'] }
});

editor.appendTo('#editor');
```

## Font family

Extension: `fontFamilyExtension`. Toolbar item: `FontName`. Property: `fontFamily`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string` | `null` | Width of the dropdown in the toolbar |
| `items` | `FontFamilyItem[]` | Default, Arial, Helvetica, Times New Roman, Courier New | Dropdown entries |

`FontFamilyItem`: `{ text: string; id?: string; command?: string; value?: string }`. `text` is shown in the dropdown, `value` is the CSS font family applied. An item with `value: 'Default'` removes the font family so the text inherits the editor font.

```ts
import {
    RichTextEditorUI, basicExtension, fontFamilyExtension, RichTextEditorUIModel
} from '@syncfusion/ej2-richtexteditor-ui';

const fontFamily: RichTextEditorUIModel['fontFamily'] = {
    width: '160px',
    items: [
        { text: 'Default', value: 'Default' },
        { text: 'Segoe UI', value: 'Segoe UI' },
        { text: 'Roboto', value: 'Roboto' },
        { text: 'Georgia', value: 'Georgia' },
        { text: 'Monospace', value: 'Consolas, "Courier New", monospace' }
    ]
};

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, fontFamilyExtension],
    fontFamily: fontFamily,
    toolbarSettings: { items: ['FontName', '|', 'Bold', 'Italic'] }
});

editor.appendTo('#editor');
```

To use a web font, load it on the page first (for example a `<link>` to the font stylesheet in `index.html`), then add it to `items`.

## Font size

Extension: `fontSizeExtension`. Toolbar item: `FontSize`. Property: `fontSize`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string` | `null` | Width of the dropdown in the toolbar |
| `items` | `FontSizeItem[]` | Default, 8, 10, 12, 14, 16, 18, 24 (values in `px`) | Dropdown entries |

`FontSizeItem`: `{ text: string; id?: string; command?: string; value?: string }`. `value` must include a CSS unit (for example `'14px'`). `value: 'Default'` removes the size.

```ts
import {
    RichTextEditorUI, basicExtension, fontFamilyExtension, fontSizeExtension, RichTextEditorUIModel
} from '@syncfusion/ej2-richtexteditor-ui';

const fontSize: RichTextEditorUIModel['fontSize'] = {
    width: '80px',
    items: [
        { text: 'Default', value: 'Default' },
        { text: '12', value: '12px' },
        { text: '16', value: '16px' },
        { text: '20', value: '20px' },
        { text: '32', value: '32px' }
    ]
};

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, fontFamilyExtension, fontSizeExtension],
    fontSize: fontSize,
    toolbarSettings: { items: ['FontName', 'FontSize'] }
});

editor.appendTo('#editor');
```

## Font color and background color

Extensions: `fontColorExtension`, `backgroundColorExtension`. Toolbar items: `FontColor`, `BackgroundColor`. Properties: `fontColor` (`FontColorModel`) and `backgroundColor` (`BackgroundColorModel`). Both open a split-button color picker; clicking the main part of the button applies the current color.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `default` | `string` | `'#DC2626'` (font) / `'#FFF7C7'` (background) | Color applied by the main button |
| `mode` | `'Palette' \| 'Picker'` | `'Palette'` | Preset swatches or a full color picker |
| `columns` | `number` | `5` | Swatches per row in the palette |
| `preset` | `{ [key: string]: string[] }` | `{ Custom: [25 colors] }` | Named palettes (key = group label) |
| `modeSwitcher` | `boolean` | `false` | Shows a button to switch palette/picker |
| `showRecentColors` | `boolean` | `true` | Shows recently used colors |

```ts
import {
    RichTextEditorUI, basicExtension, fontColorExtension, backgroundColorExtension,
    FontColorModel, BackgroundColorModel
} from '@syncfusion/ej2-richtexteditor-ui';

const fontColor: FontColorModel = {
    default: '#1D4ED8',
    columns: 4,
    modeSwitcher: true,
    preset: { Brand: ['#1D4ED8', '#0F766E', '#B45309', '#BE123C', '#111827', '#6B7280', '#FFFFFF', '#000000'] }
};

const backgroundColor: BackgroundColorModel = { mode: 'Picker', showRecentColors: false };

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, fontColorExtension, backgroundColorExtension],
    fontColor: fontColor,
    backgroundColor: backgroundColor,
    toolbarSettings: { items: ['Bold', '|', 'FontColor', 'BackgroundColor'] }
});

editor.appendTo('#editor');
```

## Line height

Extension: `lineHeightExtension`. Toolbar item: `LineHeight`. Property: `lineHeight`. Applies to whole paragraphs (all blocks in the selection), not to characters.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `supportAllValues` | `boolean` | `false` | Shows a line height from loaded/pasted content that is not in `items` as a `Custom: {value}` entry |
| `items` | `LineHeightItem[]` | Default, 1, 1.15, 1.5, 2, 2.5, 3 | Dropdown entries |

`LineHeightItem`: `{ text: string; id?: string; command?: string; value?: string }`. `value` is a unitless multiplier string; `'Default'` clears the line height.

Note: the source only applies the closed set `'1' | '1.15' | '1.5' | '2' | '2.5' | '3'` (and `'Default'` to clear). Any other value (for example `'1.6'` or `'24px'`) is silently ignored. You can rename these values (`text`) and choose a subset, but you cannot add new values.

```ts
import {
    RichTextEditorUI, basicExtension, lineHeightExtension, RichTextEditorUIModel
} from '@syncfusion/ej2-richtexteditor-ui';

// Only '1', '1.15', '1.5', '2', '2.5', '3' and 'Default' are applied by the editor.
const lineHeight: RichTextEditorUIModel['lineHeight'] = {
    supportAllValues: true,
    items: [
        { text: 'Default', value: 'Default' },
        { text: 'Single', value: '1' },
        { text: 'Relaxed', value: '1.5' },
        { text: 'Double', value: '2' }
    ]
};

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, lineHeightExtension],
    lineHeight: lineHeight,
    toolbarSettings: { items: ['Formats', '|', 'LineHeight'] }
});

editor.appendTo('#editor');
```

## Clear formatting

Extension: `clearFormatExtension`. Toolbar item: `ClearFormat`. Command: `clearFormat()`. Shortcut: Ctrl + Shift + R.

`clearFormatSettings` (`ClearFormatSettingsModel`) decides what is removed. It is read every time the command runs, so runtime changes (`editor.clearFormatSettings.clearBlockFormat = true`) apply immediately.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `clearInlineFormat` | `boolean` | `true` | Removes inline marks: bold, italic, underline, strikethrough, font family/size, font/background color |
| `clearBlockFormat` | `boolean` | `false` | Turns headings, blockquotes, alignment, indentation and lists back into plain paragraphs |
| `clearProtectedFormat` | `boolean` | `false` | Also removes marks that are normally kept, such as hyperlinks. Only effective when `clearInlineFormat` is also `true` |

```ts
import {
    RichTextEditorUI, basicExtension, clearFormatExtension, ClearFormatSettingsModel
} from '@syncfusion/ej2-richtexteditor-ui';

const clearFormatSettings: ClearFormatSettingsModel = {
    clearInlineFormat: true,
    clearBlockFormat: true,     // also reset headings, quotes, lists, alignment
    clearProtectedFormat: false // keep links
};

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, clearFormatExtension],
    clearFormatSettings: clearFormatSettings,
    toolbarSettings: { items: ['Formats', 'Bold', 'Italic', '|', 'ClearFormat'] }
});

editor.appendTo('#editor');
```

Note: the `ClearFormatSettings.clearInlineFormat` doc comment in source lists "hyperlinks" among the removed marks, while `clearProtectedFormat` says hyperlinks are preserved unless it is `true`. The extension passes `ignoreClearable: clearProtectedFormat`, so treat links as kept by default.

## Format painter

Extension: `formatPainterExtension` (in `standardExtension`). Toolbar item: `FormatPainter`.

How users use it:
1. Put the cursor in text that has the wanted formatting and click **Format Painter**.
2. Select the target text. The formatting is applied on pointer-up and the painter turns off (once mode).
3. Double-click **Format Painter** for sticky mode (apply to many selections); click it again to stop. While active, the toolbar item is pressed (`aria-pressed="true"`) and the editor shows a brush cursor.

### formatPainterSettings

`formatPainterSettings` (`FormatPainterSettingsModel`) is **read once when the editor is created**; changing it later has no effect.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `include` | `FormatPainterFilterModel` | `{}` | Narrows what is copied/applied. A missing part allows everything eligible |
| `exclude` | `FormatPainterFilterModel` | `{}` | Removes marks/blocks/attributes from copying |

`FormatPainterFilterModel`:

| Field | Type | Description |
| --- | --- | --- |
| `marks` | `string[]` | Mark names, such as `bold`, `italic`, `textStyle` |
| `blocks` | `string[]` | Block node names, such as `heading`, `blockquote`; `'*'` matches every block |
| `attributes` | `Record<string, string[]>` | Attribute keys per mark/block, such as `{ textStyle: ['color'] }` |

The `link`, `commentThread` and `trackedDeletion` marks are always excluded, whatever you configure.

### Events

| Event | Args type | Fields |
| --- | --- | --- |
| `formatPainterStateChange` | `FormatPainterStateChangeEventArgs` | `name`, `previousMode`, `mode` (`'idle' \| 'once' \| 'sticky'`), `hasCopiedFormat` |
| `formatPainted` | `FormatPaintedEventArgs` | `name`, `ranges` (`{ from, to }[]`), `marks` (`string[]`), `blockApplied`, `mode` |

`formatPainted` reports the attempt, not a committed change: a rejected or empty paste can still raise it.

```ts
import {
    RichTextEditorUI, standardExtension, FormatPainterSettingsModel,
    FormatPainterStateChangeEventArgs, FormatPaintedEventArgs
} from '@syncfusion/ej2-richtexteditor-ui';

// Copy inline styles only (no block formats), and never copy font size.
const formatPainterSettings: FormatPainterSettingsModel = {
    exclude: { blocks: ['*'], attributes: { textStyle: ['fontSize'] } }
};

const status: HTMLElement = document.getElementById('painter-status') as HTMLElement;

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    toolbarSettings: {
        items: ['Bold', 'Italic', 'FontColor', 'BackgroundColor', '|', 'FormatPainter', 'ClearFormat']
    },
    formatPainterSettings: formatPainterSettings,
    formatPainterStateChange: (args: FormatPainterStateChangeEventArgs) => {
        status.textContent = 'Format painter: ' + args.mode;
    },
    formatPainted: (args: FormatPaintedEventArgs) => {
        console.log('Painted marks:', args.marks, 'block applied:', args.blockApplied);
    }
});

editor.appendTo('#editor');
```

### Format painter commands

| Builder | Description |
| --- | --- |
| `copyFormat(mode?)` | Copies the formatting at the cursor. `mode`: `'once'` (default), `'sticky'` or `'none'` |
| `pasteFormat()` | Applies the copied formatting to the selection |
| `stopFormatPainter()` | Turns the painter off |
| `clearCopiedFormat()` | Discards the copied formatting |

Note: `copyFormat` takes the mode as a method argument (`copyFormat('sticky')`), not as a chained setter. The `'none'` mode exists in source (copy without activating paint mode) but is not documented in the user guide.

Keyboard: Alt + Shift + C copies the formatting at the cursor without turning on paint mode; Alt + Shift + V applies it to the selection. These two are fixed in the extension and are not part of `keyBindings`.

## Applying formats from code

Call `editor.commands()` on the editor instance. Each builder's `apply()` returns `Promise<CommandExecutedEventArgs>` (check `status`: `'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'`). Commands act on the current selection; the matching extension must be loaded.

```ts
import { RichTextEditorUI, standardExtension, CommandExecutedEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({ extensions: [standardExtension] });
editor.appendTo('#editor');

const highlightButton: HTMLButtonElement = document.getElementById('highlight') as HTMLButtonElement;

// Keep the editor selection when the external button is pressed.
highlightButton.addEventListener('mousedown', (e: MouseEvent) => e.preventDefault());
highlightButton.addEventListener('click', async () => {
    await editor.commands().bold().apply();
    await editor.commands().fontColor().color('#1D4ED8').apply();
    await editor.commands().backgroundColor().color('#FFF7C7').apply();
    const result: CommandExecutedEventArgs = await editor.commands().fontSize().size('20px').apply();
    console.log(result.command, result.status);
});
```

Full list of builder calls for this area (all verified in `command-builder.ts`):

```ts
editor.commands().bold().apply();
editor.commands().italic().apply();
editor.commands().underline().apply();
editor.commands().strikethrough().apply();
editor.commands().subscript().apply();
editor.commands().superscript().apply();
editor.commands().inlineCode().apply();
editor.commands().uppercase().apply();
editor.commands().lowercase().apply();
editor.commands().fontName().family('Georgia').apply();      // 'Default' clears
editor.commands().fontSize().size('20px').apply();           // 'Default' clears
editor.commands().fontColor().color('#1D4ED8').apply();
editor.commands().backgroundColor().color('#FFF7C7').apply();
editor.commands().lineHeight().lineHeight('1.5').apply();    // 'Default' clears
editor.commands().clearFormat().apply();
editor.commands().copyFormat('sticky').apply();
editor.commands().pasteFormat().apply();
editor.commands().stopFormatPainter().apply();
editor.commands().clearCopiedFormat().apply();
```

Tip: a toolbar button outside the editor steals focus. If a command seems to do nothing, make sure the editor selection still exists (use a `mousedown` listener that calls `preventDefault()` on the external button, as above).

## Intercepting formatting commands

`beforeCommandExecute` fires before every command (toolbar, keyboard, quick toolbar, slash, API) and can cancel it or change `value`; `commandExecuted` fires after. Command names in these events are the internal names: `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlineCode`, `uppercase`, `lowercase`, `setFontFamily`, `setFontSize`, `fontColor`, `backgroundColor`, `setLineHeight`, `clearFormat`, `copyFormat`, `pasteFormat`, `stopFormatPainter`, `clearCopiedFormat`.

Note: the builder `fontName()` raises `setFontFamily`, `fontSize()` raises `setFontSize`, `lineHeight()` raises `setLineHeight`.

```ts
import { RichTextEditorUI, standardExtension, BeforeCommandExecuteEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const ALLOWED_COLORS: string[] = ['#000000', '#1D4ED8', '#DC2626'];

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    beforeCommandExecute: (args: BeforeCommandExecuteEventArgs) => {
        // Block underline everywhere.
        if (args.command === 'underline') {
            args.cancel = true;
        }
        // Only allow brand colors.
        if (args.command === 'fontColor' && ALLOWED_COLORS.indexOf(args.value.color.toUpperCase()) === -1) {
            args.cancel = true;
        }
        // Cap font size at 32px.
        if (args.command === 'setFontSize' && parseInt(args.value.size, 10) > 32) {
            args.value = { size: '32px' };
        }
    }
});

editor.appendTo('#editor');
```

## Keyboard shortcuts

| `keyBindings` key | Default (Windows) | Action | Needs |
| --- | --- | --- | --- |
| `bold` | Ctrl + B | Bold | `boldExtension` |
| `italic` | Ctrl + I | Italic | `italicExtension` |
| `underline` | Ctrl + U | Underline | `underlineExtension` |
| `strikethrough` | Ctrl + Shift + S | Strikethrough | `strikeThroughExtension` |
| `inlinecode` | Ctrl + E | Inline code | `inlineCodeExtension` |
| `subscript` | Ctrl + = | Subscript | `subscriptExtension` |
| `superscript` | Ctrl + Shift + = | Superscript | `superscriptExtension` |
| `uppercase` | Ctrl + Shift + U | Uppercase | `toUpperCaseExtension` |
| `lowercase` | Ctrl + Shift + L | Lowercase | `toLowerCaseExtension` |
| `clear-format` | Ctrl + Shift + R | Clear format | `clearFormatExtension` |
| (fixed) | Alt + Shift + C / Alt + Shift + V | Copy / apply format | `formatPainterExtension` |

On macOS `ctrl` maps to Cmd. Font family, font size, colors and line height have no default shortcuts.

Rebind or remove with `keyBindings` (`EditorKeyBindingMap`); unspecified actions keep their defaults, an empty string removes a shortcut:

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    keyBindings: { strikethrough: 'ctrl+alt+s', 'clear-format': '' }
});
```

Note: with `alignmentExtension` loaded, Ctrl+E would also be center-align in the headless layer; the editor routes it to inline code while `inlinecode` is bound to Ctrl+E.

## Common use cases

**Minimal "comment box" editor (bold, italic, link only)**

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    toolbarSettings: { items: ['Bold', 'Italic', '|', 'Link'] } // basic preset is enough
});
editor.appendTo('#editor');
```

**Brand-restricted typography**: offer only brand fonts and sizes, a brand color palette, and hide recent colors.

```ts
import { RichTextEditorUIModel } from '@syncfusion/ej2-richtexteditor-ui';

const fontFamily: RichTextEditorUIModel['fontFamily'] = {
    items: [{ text: 'Default', value: 'Default' }, { text: 'Inter', value: 'Inter, sans-serif' }]
};
const fontSize: RichTextEditorUIModel['fontSize'] = {
    items: [{ text: 'Body', value: '16px' }, { text: 'Large', value: '20px' }, { text: 'Small', value: '13px' }]
};
const fontColor: FontColorModel = {
    default: '#0F172A', columns: 3, showRecentColors: false,
    preset: { Brand: ['#0F172A', '#2563EB', '#DC2626', '#16A34A', '#F59E0B', '#FFFFFF'] }
};
const extensions = [basicExtension, fontFamilyExtension, fontSizeExtension, fontColorExtension];
```

**"Mark as important" button** that applies bold + red + yellow highlight from outside the editor: chain `bold()`, `fontColor().color('#DC2626')`, `backgroundColor().color('#FEF08A')` as in [Applying formats from code](#applying-formats-from-code).

**Reset pasted content to plain paragraphs**: set `clearFormatSettings: { clearInlineFormat: true, clearBlockFormat: true, clearProtectedFormat: true }`, select all and run `editor.commands().clearFormat().apply()`.

**Format painter that copies only colors**: `formatPainterSettings: { include: { marks: ['textStyle'], attributes: { textStyle: ['color', 'backgroundColor'] } }, exclude: { blocks: ['*'] } }`. Attribute names inside `textStyle` (`color`, `fontSize`, ...) follow the headless schema; `fontSize` is confirmed by the user guide sample, other attribute names were not verified in this source.

**Show the active format painter state in your own UI**: handle `formatPainterStateChange` and write `args.mode` into a DOM element (example above).

## Pitfalls and troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item missing, console says `toolbar item "X" was ignored because the "..." extension is not loaded` | Add the extension to `extensions` |
| Bold/italic stopped working after adding `extensions` | A non-empty `extensions` replaces the default; include `basicExtension` or `standardExtension` |
| Custom line height value does nothing | Only `1, 1.15, 1.5, 2, 2.5, 3` (and `Default`) are applied |
| `formatPainterSettings` change at runtime ignored | Read only at creation; call `editor.destroy()` and create a new `RichTextEditorUI` to apply |
| Links survive Clear Format | By design; set `clearProtectedFormat: true` (with `clearInlineFormat: true`) |
| Headings/lists survive Clear Format | `clearBlockFormat` defaults to `false` |
| Command from an external button does nothing | Editor lost its selection; prevent focus loss on the button, or check `status === 'noop'` in the returned promise |
| `StrikeThrough` / `SuperScript` / `Alignments` items from the classic editor not recognized | Modern names are `Strikethrough`, `Superscript`, `Subscript`, `Alignment` |
