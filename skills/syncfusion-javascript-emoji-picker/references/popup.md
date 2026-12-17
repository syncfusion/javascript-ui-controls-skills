# Popup in Syncfusion JavaScript Emoji Picker

The Emoji Picker shows its palette in a popup. The popup opens below the Emoji Picker button. This guide explains how to set its size, open it from your own element, control the focus, and cancel opening or closing.

## Table of contents

- [Popup size](#popup-size)
- [Open the popup from a custom trigger](#open-the-popup-from-a-custom-trigger)
- [Focus when the popup closes](#focus-when-the-popup-closes)
- [When the popup closes](#when-the-popup-closes)

## Popup size

The `popupWidth` and `popupHeight` properties set the size of the popup. The value can be a number in pixels or a string with a valid CSS unit. The default value `auto` uses the size defined by the theme.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Sets the width and height of the popup.
    popupWidth: 300,
    popupHeight: '320px'
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

When the popup is too narrow to show all the category buttons, the category toolbar becomes scrollable.

## Open the popup from a custom trigger

By default, the Emoji Picker renders a button that opens and closes the popup. To use your own element instead:

- Set `showButton` to `false`. The built-in button is not rendered.
- Set `relateTo` to the element, or to a CSS selector of the element. The popup is positioned against this element.
- Call `toggle`, `show`, or `hide` from your element.

The page needs the trigger button and the container element:

```html
<body>
  <div id="container">
    <button id="emoji-trigger" class="e-btn">Add reaction</button>
    <div id="emoji-picker"></div>
  </div>
  <script type="module" src="/src/main.ts"></script>
</body>
```

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Does not render the built-in button.
    showButton: false,
    // Opens the popup below the custom trigger.
    relateTo: '#emoji-trigger'
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');

// Opens or closes the popup from the custom trigger.
const trigger = document.getElementById('emoji-trigger') as HTMLButtonElement;
trigger.onclick = (): void => {
    emojiPicker.toggle();
};
```

A click on the `relateTo` element does not count as an outside click. The custom trigger can therefore toggle the popup.

## Focus when the popup closes

By default, the focus moves back to the Emoji Picker element when the popup closes. To keep the focus where it is, or to move it to another element in the `close` event, set `focusOnClose` to `false`.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Does not move the focus back to the Emoji Picker.
    focusOnClose: false,
    // Moves the focus to the element that you choose.
    close: (): void => {
        document.getElementById('next-field')?.focus();
    }
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

The page needs an element with the id `next-field`. Use a text input or a button for this.

## When the popup closes

The popup closes in these cases:

- An item is selected, unless the `select` event is canceled.
- The user presses the <kbd>Esc</kbd> key.
- The user clicks outside the popup and the Emoji Picker.
- The user clicks the Emoji Picker button again, or the `hide` or `toggle` method is called.

The `beforeOpen` and `beforeClose` events can be canceled to stop the popup from opening or closing. The example below cancels every close attempt that the `beforeClose` event sees.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerBeforeOpenCloseEventArgs } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Cancels every attempt to close the popup.
    beforeClose: (args: EmojiPickerBeforeOpenCloseEventArgs): void => {
        args.cancel = true;
    }
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

For more information, see [Events](events.md).
