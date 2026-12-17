# Methods in Syncfusion JavaScript Emoji Picker

The Emoji Picker has methods that open and close the popup, move the focus, add recent items, and remove the control.

## Table of contents

- [Method list](#method-list)
- [Open, close, and toggle the popup](#open-close-and-toggle-the-popup)
- [Check the state and move the focus](#check-the-state-and-move-the-focus)
- [Add a recent item](#add-a-recent-item)
- [Destroy the control](#destroy-the-control)

## Method list

| Method | Description |
|---|---|
| `show()` | Opens the popup. |
| `hide()` | Closes the popup. |
| `toggle()` | Opens the popup when it is closed, and closes it when it is open. |
| `isOpen()` | Returns `true` when the popup is open. |
| `focusIn()` | Sets the focus to the Emoji Picker. |
| `recordRecent(item)` | Adds an item to the recently used emojis. |
| `destroy()` | Removes the Emoji Picker and its popup from the page. |

## Open, close, and toggle the popup

The following example opens, closes, and toggles the popup with three buttons. The page needs the buttons and the container:

```html
<body>
  <div id="container">
    <div class="method-buttons">
      <button id="show-btn" class="e-btn">Show</button>
      <button id="hide-btn" class="e-btn">Hide</button>
      <button id="toggle-btn" class="e-btn">Toggle</button>
    </div>
    <div id="emoji-picker"></div>
  </div>
  <script type="module" src="/src/main.ts"></script>
</body>
```

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker();

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');

const showButton = document.getElementById('show-btn') as HTMLButtonElement;
const hideButton = document.getElementById('hide-btn') as HTMLButtonElement;
const toggleButton = document.getElementById('toggle-btn') as HTMLButtonElement;

showButton.onclick = (): void => {
    emojiPicker.show();
};
hideButton.onclick = (): void => {
    emojiPicker.hide();
};
toggleButton.onclick = (): void => {
    emojiPicker.toggle();
};
```

## Check the state and move the focus

The `isOpen` method returns `true` when the popup is open. The `focusIn` method moves the focus to the Emoji Picker. The example below opens the popup and moves the focus into it only when the popup is closed.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker();

emojiPicker.appendTo('#emoji-picker');

// Opens the popup and moves the focus into it when it is closed.
function openPicker(): void {
    if (!emojiPicker.isOpen()) {
        emojiPicker.show();
    }
    emojiPicker.focusIn();
}

// Opens the popup from a keyboard shortcut, Ctrl + Shift + E.
document.addEventListener('keydown', (event: KeyboardEvent): void => {
    if (event.ctrlKey && event.shiftKey && event.key === 'E') {
        openPicker();
    }
});
```

## Add a recent item

The `recordRecent` method adds an item to the recently used emojis. It is useful when another action inserts the item. For a complete example, see [Recently used emojis](recent-emojis.md).

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    showRecent: true
});

emojiPicker.appendTo('#emoji-picker');

// Adds a red heart to the recent category.
const heart: EmojiPickerItemModel = { value: '❤️', name: 'red heart', keywords: ['love'] };
emojiPicker.recordRecent(heart);
```

## Destroy the control

The `destroy` method removes the Emoji Picker and its popup from the page. It raises the `destroyed` event. Call `destroy` when the container is removed, for example in a single page application.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker();

emojiPicker.appendTo('#emoji-picker');

// Removes the control from the page, for example when a view closes.
const removeButton = document.getElementById('remove-btn') as HTMLButtonElement;
removeButton.onclick = (): void => {
    emojiPicker.destroy();
};
```

The page needs a button with the id `remove-btn`.

For the events that these methods raise, see [Events](events.md).
