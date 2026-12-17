# Emoji items and categories in Syncfusion JavaScript Emoji Picker

The Emoji Picker shows a palette of items in a popup. You can use the built-in emoji set, or provide your own items with the `items` property.

## Table of contents

- [Built-in emoji set](#built-in-emoji-set)
- [Custom items](#custom-items)
- [Custom items with categories](#custom-items-with-categories)
- [Flat grid without categories](#flat-grid-without-categories)
- [Special characters](#special-characters)
- [See also](#see-also)

## Built-in emoji set

When the `items` property is not set or is empty, the Emoji Picker uses its built-in emoji set. The built-in items are grouped into these categories:

- Smileys & People
- Animals & Nature
- Food & Drink
- Activities
- Travel & Places
- Objects
- Symbols

The category toolbar at the top of the popup shows one button for each category. Selecting a button scrolls the palette to that category. The active button changes as you scroll.

## Custom items

To show your own items, set the `items` property to a list of objects. Each object has these fields:

| Field | Type | Description |
|---|---|---|
| `value` | `string` | The emoji or character that is shown in the palette and returned when the item is selected. |
| `name` | `string` | The name of the item. It is used as the tooltip, as the accessible name, and to search for the item. |
| `keywords` | `string[]` | Additional words used to search for the item. |
| `groupBy` | `string` | The name of the category that the item belongs to. |

The following example shows items with the `EmojiPickerItemModel` type. The type is an interface, so it is imported with `import type`.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

// Items with the same groupBy value are shown in one category.
const items: EmojiPickerItemModel[] = [
    { value: '😀', name: 'grinning face', keywords: ['smile', 'happy'], groupBy: 'Smileys & People' },
    { value: '😂', name: 'face with tears of joy', keywords: ['laugh', 'lol'], groupBy: 'Smileys & People' },
    { value: '😍', name: 'smiling face with heart-eyes', keywords: ['love'], groupBy: 'Smileys & People' },
    { value: '🤔', name: 'thinking face', keywords: ['hmm', 'think'], groupBy: 'Smileys & People' },
    { value: '🐶', name: 'dog face', keywords: ['pet', 'puppy'], groupBy: 'Animals & Nature' },
    { value: '🐱', name: 'cat face', keywords: ['pet', 'kitten'], groupBy: 'Animals & Nature' },
    { value: '🌵', name: 'cactus', keywords: ['plant', 'desert'], groupBy: 'Animals & Nature' },
    { value: '🍕', name: 'pizza', keywords: ['food', 'slice'], groupBy: 'Food & Drink' },
    { value: '☕', name: 'hot beverage', keywords: ['coffee', 'tea'], groupBy: 'Food & Drink' },
    { value: '🎂', name: 'birthday cake', keywords: ['birthday', 'party'], groupBy: 'Food & Drink' }
];

// Initializes the Emoji Picker control.
const emojiPicker: EmojiPicker = new EmojiPicker({
    items: items
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

## Custom items with categories

Items that have the same `groupBy` value are shown together in one category. The categories appear in the order in which their first item appears in the list.

When the `groupBy` value matches the name of a built-in category, such as `Food & Drink`, the category toolbar uses the built-in icon of that category. Otherwise, the default emoji icon is used.

The sample above shows three categories: **Smileys & People**, **Animals & Nature**, and **Food & Drink**.

## Flat grid without categories

When none of the items has a `groupBy` value, the items are shown in one flat grid. The category toolbar is not shown. Use this layout for a short list of quick reactions.

The following example also turns off the search box and the recent category, because a short list does not need them.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

// Items without a groupBy value are shown in one flat grid.
const items: EmojiPickerItemModel[] = [
    { value: '👍', name: 'thumbs up', keywords: ['like', 'yes'] },
    { value: '❤️', name: 'red heart', keywords: ['love'] },
    { value: '😂', name: 'face with tears of joy', keywords: ['laugh'] },
    { value: '😮', name: 'face with open mouth', keywords: ['wow', 'surprise'] },
    { value: '😢', name: 'crying face', keywords: ['sad'] },
    { value: '🎉', name: 'party popper', keywords: ['celebrate', 'tada'] }
];

// Initializes the Emoji Picker control.
const emojiPicker: EmojiPicker = new EmojiPicker({
    items: items,
    enableSearch: false,
    showRecent: false
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

When only some items have a `groupBy` value, the items without one are shown in a localized **Other** category. See [Localization](localization.md).

## Special characters

The items are not limited to emojis. Use any character, such as a currency symbol or an arrow, as the `value` of an item. This lets you use the Emoji Picker as a special character picker.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

// Items are characters, not only emojis.
const symbols: EmojiPickerItemModel[] = [
    { value: '€', name: 'euro sign', keywords: ['currency', 'money'], groupBy: 'Currency' },
    { value: '£', name: 'pound sign', keywords: ['currency', 'money'], groupBy: 'Currency' },
    { value: '→', name: 'rightwards arrow', keywords: ['arrow', 'next'], groupBy: 'Arrows' },
    { value: '←', name: 'leftwards arrow', keywords: ['arrow', 'back'], groupBy: 'Arrows' },
    { value: '§', name: 'section sign', keywords: ['legal', 'paragraph'], groupBy: 'Symbols' }
];

// Initializes the Emoji Picker control.
const emojiPicker: EmojiPicker = new EmojiPicker({
    items: symbols
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

## See also

- [Search](search.md)
- [Recently used emojis](recent-emojis.md)
- [Item template](item-template.md)
