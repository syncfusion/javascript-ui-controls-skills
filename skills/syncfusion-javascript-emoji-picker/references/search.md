# Search in Syncfusion JavaScript Emoji Picker

The Emoji Picker shows a search box at the top of the popup. As the user types, the palette is replaced by the items that match the text. The search box is shown by default. The `enableSearch` property controls it.

## Table of contents

- [How items are matched](#how-items-are-matched)
- [Keyboard interaction in the search box](#keyboard-interaction-in-the-search-box)
- [Disable search](#disable-search)
- [Search event](#search-event)

## How items are matched

The search ignores letter case and accents. It matches an item in this order of priority:

1. The `name` of the item is the same as the text.
2. The `name` starts with the text.
3. A word in the `name` starts with the text.
4. A keyword starts with the text.
5. A word in a keyword starts with the text.
6. The text is the Unicode code point of the item, such as `1F600` or `U+1F600`. At least four hexadecimal digits are required.

Items with a higher priority are shown first. When no item matches, the popup shows the localized **No results found** message. The number of results is also announced to screen readers.

## Keyboard interaction in the search box

| Key | Action |
|---|---|
| <kbd>Down Arrow</kbd> | Moves the focus to the first result. |
| <kbd>Enter</kbd> | Selects the first result. |
| <kbd>Esc</kbd> | Clears the search text. When the search box is empty, closes the popup. |

## Disable search

To hide the search box, set `enableSearch` to `false`. The category toolbar and the palette still work.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

// Hides the search box in the popup.
const emojiPicker: EmojiPicker = new EmojiPicker({
    enableSearch: false
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

## Search event

The `search` event runs when the search text changes. The event arguments contain the search text (`query`) and the matched items (`items`). The example below logs both values. `EmojiSearchEventArgs` is an interface, so it is imported with `import type`.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiSearchEventArgs } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    search: (args: EmojiSearchEventArgs): void => {
        console.log('query:', args.query, 'matches:', args.items.length);
    }
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

For the other events, see [Events](events.md).
