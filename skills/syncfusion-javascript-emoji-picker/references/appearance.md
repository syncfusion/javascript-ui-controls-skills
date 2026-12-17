# Appearance of the Syncfusion JavaScript Emoji Picker

Use the properties and CSS classes in this guide to change how the Emoji Picker looks. The properties change the button icon, add a class to one instance, or disable the control. The CSS classes change the parts of the popup.

## Table of contents

- [Custom icon](#custom-icon)
- [CSS class](#css-class)
- [Disabled state](#disabled-state)
- [Themes](#themes)
- [CSS classes for customization](#css-classes-for-customization)

## Custom icon

The `iconCss` property sets the CSS classes of the button icon. The default value is `e-icons e-emoji`. The accessible name of the button is the localized **Emoji Picker** text.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Changes the icon of the Emoji Picker button.
    iconCss: 'e-custom-icon'
});

emojiPicker.appendTo('#emoji-picker');
```

The `e-custom-icon` class must be defined in your CSS. It must show an icon, for example with a background image or an icon font.

## CSS class

The `cssClass` property adds one or more CSS classes, separated by a space, to both the button and the popup. Use it to style one Emoji Picker without changing the others.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Adds a custom class to the button and the popup.
    cssClass: 'e-custom-picker'
});

emojiPicker.appendTo('#emoji-picker');
```

Add a rule for the class in your CSS to change one instance only, for example `.e-custom-picker.e-emoji-picker-popup`.

## Disabled state

Set the `disabled` property to `true` to disable the Emoji Picker. A disabled Emoji Picker cannot be opened. An open popup closes when the property changes to `true`.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Disables the Emoji Picker.
    disabled: true
});

emojiPicker.appendTo('#emoji-picker');
```

## Themes

The Emoji Picker supports the Syncfusion built-in themes, such as Tailwind 3, Bootstrap 5.3, Fluent 2, Material 3, and High Contrast, in light and dark modes. Load the theme CSS for the Emoji Picker in your application. For the Fluent 2 theme, the file is `styles/emoji-picker/index.css` in the `@syncfusion/ej2-fluent2-theme` package. See [Getting started](getting-started.md).

You can also customize a theme with the Syncfusion Theme Studio.

## CSS classes for customization

The following CSS classes target the parts of the Emoji Picker.

| CSS class | Element |
|---|---|
| `e-emoji-picker` | The Emoji Picker button. |
| `e-emoji-picker-popup` | The popup. |
| `e-emoji-picker-header` | The header that contains the search box. |
| `e-emoji-picker-search` | The search box. |
| `e-emoji-picker-toolbar` | The category toolbar. |
| `e-emoji-picker-category` | A category button in the toolbar. |
| `e-emoji-picker-content` | The scrollable area of the palette. |
| `e-emoji-picker-grid` | The grid of items. |
| `e-emoji-picker-item` | An item in the grid. |
| `e-emoji-picker-selected` | The last selected item. |
| `e-emoji-picker-no-result` | The message shown when the search finds no items. |
| `e-emoji-picker-footer` | The footer that shows the focused item and the **Esc to close** hint. |

Put your overrides after the theme CSS in the cascade. Otherwise the theme rules can win.

## See also

- [Popup](popup.md)
- [Item template](item-template.md)
- [Localization and right-to-left](localization.md)
