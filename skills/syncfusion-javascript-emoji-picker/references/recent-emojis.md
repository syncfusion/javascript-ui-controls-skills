# Recently used emojis in Syncfusion JavaScript Emoji Picker

The Emoji Picker keeps track of the items that the user selects. It shows them as the first category, **Recently Used**. This gives quick access to the items that the user picks most often.

## Table of contents

- [Show recent emojis](#show-recent-emojis)
- [Keep recent emojis across page loads](#keep-recent-emojis-across-page-loads)
- [Add an item to the recent emojis](#add-an-item-to-the-recent-emojis)

## Show recent emojis

The recent category is shown by default. The `showRecent` property controls it. The category appears after the first item is selected. It holds up to 16 items, with the most recently selected item first. Selecting an item that is already in the list moves it to the top.

To hide the recent category, set `showRecent` to `false`.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Hides the Recently Used category.
    showRecent: false
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

## Keep recent emojis across page loads

By default, each instance keeps its recent items in memory only. The items are lost when the page is reloaded. To keep them in the local storage of the browser, set `enablePersistence` to `true`.

The stored items are keyed by the `id` of the Emoji Picker element. Give each Emoji Picker that uses persistence a unique and fixed `id`. The page needs an element with that id:

```html
<body>
  <div id="emoji-picker-recent"></div>
  <script type="module" src="/src/main.ts"></script>
</body>
```

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Shows the recently selected emojis as the first category.
    showRecent: true,
    // Keeps the recent emojis in the local storage across page loads.
    enablePersistence: true
});

// Renders the Emoji Picker in the element with the id emoji-picker-recent.
emojiPicker.appendTo('#emoji-picker-recent');
```

## Add an item to the recent emojis

To add an item to the recent category from code, call the `recordRecent` method with the item. This is useful when another action inserts the item, such as an emoji shortcut typed in a text box.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    showRecent: true
});

emojiPicker.appendTo('#emoji-picker');

// Adds a thumbs-up item to the recent category.
const thumbsUp: EmojiPickerItemModel = { value: '👍', name: 'thumbs up', keywords: ['like', 'yes'] };
emojiPicker.recordRecent(thumbsUp);
```

For the method details, see [Methods](methods.md).
