# Item template in Syncfusion JavaScript Emoji Picker

The `itemTemplate` property customizes how each item is rendered in the palette. By default, the `value` of the item is shown.

## Table of contents

- [Template formats](#template-formats)
- [Template with a string](#template-with-a-string)
- [Styling the custom item](#styling-the-custom-item)
- [Keyboard navigation and selection](#keyboard-navigation-and-selection)

## Template formats

The `itemTemplate` property accepts these formats:

- A template string. The fields of the item are written as `${name}`, `${value}`, and the other item fields.
- The CSS selector of a template element on the page.
- A function. The function receives the item and returns the content.

The item is passed to the template, so the template can use the `value`, `name`, `keywords`, and `groupBy` fields.

## Template with a string

The following example shows each item in a custom element. The element uses the `name` as the tooltip. The CSS in the next section adds a hover effect.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Renders each item with a custom element.
    itemTemplate: '<span class="e-custom-emoji" title="${name}">${value}</span>'
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

## Styling the custom item

Add the following CSS to your stylesheet. It scales the item when the user hovers over it. The rule uses the `e-emoji-picker-item` class of the grid item, which the control adds to each item.

```css
.e-custom-emoji {
    display: inline-block;
    transition: transform 0.15s ease-in-out;
}

.e-emoji-picker-item:hover .e-custom-emoji {
    transform: scale(1.3);
}
```

## Keyboard navigation and selection

The template only changes the content of the item. The keyboard navigation, the selection, and the accessible name of the item work in the same way as for the default items. The `select` event still gives the item, so `args.item.value` is the emoji or character, not the template markup.

For the events, see [Events](events.md).
