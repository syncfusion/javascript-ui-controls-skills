---
name: syncfusion-javascript-emoji-picker
description: "Implement the Syncfusion JavaScript Emoji Picker Control in a Vite-based TypeScript or JavaScript project. Covers setup and theme CSS, the built-in emoji set, custom items with categories, search, popup size and custom triggers, recently used emojis, inserting the selected emoji into a text area, item templates, appearance, localization and right-to-left layout, accessibility, events, and methods."
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
  category: "Inputs"
---

# Syncfusion JavaScript Emoji Picker

The Syncfusion JavaScript Emoji Picker (`EmojiPicker` from `@syncfusion/ej2-emoji-picker`) renders a button. The button opens a popup with a searchable, categorized palette of emojis. A user can insert an emoji or any other character without leaving the keyboard. The control suits chat, comment, and messaging screens.

The control does not insert the selected item into any field. It raises the `select` event, and your code decides what to do with the item.

## Overview

Use this skill when you need to:

- Add the Emoji Picker to a Vite-based TypeScript or JavaScript application.
- Use the built-in emoji set, or supply your own items with `value`, `name`, `keywords`, and `groupBy`.
- Show a flat grid of items without categories.
- Turn search on or off, and match items by name, keyword, or Unicode code point.
- Set the popup size, use a custom trigger element, or control the focus when the popup closes.
- Keep recently used emojis, optionally in local storage.
- Insert the selected emoji at the caret of a text area.
- Customize each item with `itemTemplate`, the button icon, or CSS classes.
- Translate the texts with `L10n.load`, or render the popup from right to left.
- Handle the `select`, `search`, `open`, and `close` events, and call the public methods.

## Documentation and Navigation Guide

### Getting Started

📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Prerequisites (Node.js `24.13.0` or higher)
- Create a Vite project with TypeScript or plain JavaScript
- Install `@syncfusion/ej2-emoji-picker` and a theme package
- Apply the theme CSS (`@import '../node_modules/@syncfusion/ej2-fluent2-theme/styles/emoji-picker/index.css';`)
- The TypeScript form and the ES module form of the same code
- The ES5 form with global script tags
- Run with `npm run dev`

### Appearance

📄 **Read:** [references/appearance.md](references/appearance.md)
- `iconCss` for the button icon (default `e-icons e-emoji`)
- `cssClass` for one instance, applied to the button and the popup
- `disabled` state and how an open popup closes
- Themes and the CSS classes that target each part of the control

### Emoji Items and Categories

📄 **Read:** [references/emoji-items.md](references/emoji-items.md)
- The built-in emoji set and its seven categories
- Custom items with `value`, `name`, `keywords`, and `groupBy`
- The flat grid for items without `groupBy`, and the **Other** category
- Special characters and symbols as item values

### Search

📄 **Read:** [references/search.md](references/search.md)
- `enableSearch` and how the search box is shown
- Match priority by name, keyword, and Unicode code point
- Keyboard interaction in the search box
- The `search` event and its arguments

### Popup

📄 **Read:** [references/popup.md](references/popup.md)
- `popupWidth` and `popupHeight` with numbers and CSS units
- A custom trigger with `showButton`, `relateTo`, `toggle`, `show`, and `hide`
- `focusOnClose` and where the focus goes when the popup closes
- When the popup closes, and how `beforeOpen` and `beforeClose` cancel it

### Recently Used Emojis

📄 **Read:** [references/recent-emojis.md](references/recent-emojis.md)
- `showRecent` and the 16-item limit
- `enablePersistence` and the element `id` that keys the stored list
- `recordRecent` for adding items from code

### Insert Emoji into a Text Area

📄 **Read:** [references/insert-emoji.md](references/insert-emoji.md)
- Storing the caret position before the popup takes the focus
- Inserting `args.item.value` in the `select` event with `setRangeText`
- Returning the focus with `focusOnClose` and the `close` event
- Notes for `contenteditable` elements

### Item Template

📄 **Read:** [references/item-template.md](references/item-template.md)
- `itemTemplate` as a template string, a template element selector, or a function
- The item fields that the template can use
- Styling a custom item and keeping keyboard navigation intact

### Localization and Right-to-Left

📄 **Read:** [references/localization.md](references/localization.md)
- `locale` and `L10n.load` for the `emojipicker` module
- Locale keys and their English default texts
- `enableRtl` and how it reverses the arrow keys
- Translating category and item names through custom items

### Accessibility

📄 **Read:** [references/accessibility.md](references/accessibility.md)
- WAI-ARIA attributes for the button, popup, search box, toolbar, grid, and items
- Keyboard interaction for the button, popup, search box, and grid
- Screen reader announcements and localized accessible names

### Events

📄 **Read:** [references/events.md](references/events.md)
- `created`, `beforeOpen`, `open`, `beforeClose`, `close`, `select`, `search`, and `destroyed`
- Cancelable events and the `cancel` argument
- `EmojiSelectEventArgs`, `EmojiPickerBeforeOpenCloseEventArgs`, `EmojiPickerOpenCloseEventArgs`, and `EmojiSearchEventArgs`

### Methods

📄 **Read:** [references/methods.md](references/methods.md)
- `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, and `destroy`
- Calling methods from your own buttons

### API Reference

📄 **Read:** [references/api-reference.md](references/api-reference.md)
- All `EmojiPicker` properties with types and default values
- `EmojiPickerItemModel` fields and the event argument interfaces
- The `select` event source values and the CSS classes in one place

## Quick Start Example

### Project entry point (`src/main.ts`)

```ts
import './style.css';
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

// Initializes the Emoji Picker control.
const emojiPicker: EmojiPicker = new EmojiPicker();

// Renders the Emoji Picker button in the container element.
emojiPicker.appendTo('#emoji-picker');
```

### HTML template (`index.html`)

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Syncfusion JavaScript Emoji Picker</title>
</head>
<body>
  <div id="emoji-picker"></div>
  <script type="module" src="/src/main.ts"></script>
</body>
</html>
```

### CSS Reference (`src/style.css`)

```css
@import '../node_modules/@syncfusion/ej2-fluent2-theme/styles/emoji-picker/index.css';
```

## Common Patterns

### Pattern 1: Use custom items grouped into categories

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

// Items with the same groupBy value are shown in one category.
const items: EmojiPickerItemModel[] = [
    { value: '😀', name: 'grinning face', keywords: ['smile', 'happy'], groupBy: 'Smileys & People' },
    { value: '😂', name: 'face with tears of joy', keywords: ['laugh', 'lol'], groupBy: 'Smileys & People' },
    { value: '🐶', name: 'dog face', keywords: ['pet', 'puppy'], groupBy: 'Animals & Nature' },
    { value: '🍕', name: 'pizza', keywords: ['food', 'slice'], groupBy: 'Food & Drink' }
];

const emojiPicker: EmojiPicker = new EmojiPicker({
    items: items
});

emojiPicker.appendTo('#emoji-picker');
```

### Pattern 2: Show a flat grid of quick reactions

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

// Items without groupBy are shown in one flat grid.
const reactions: EmojiPickerItemModel[] = [
    { value: '👍', name: 'thumbs up', keywords: ['like', 'yes'] },
    { value: '❤️', name: 'red heart', keywords: ['love'] },
    { value: '🎉', name: 'party popper', keywords: ['celebrate', 'tada'] }
];

const emojiPicker: EmojiPicker = new EmojiPicker({
    items: reactions,
    enableSearch: false,
    showRecent: false
});

emojiPicker.appendTo('#emoji-picker');
```

### Pattern 3: Insert the selected emoji into a text area

The page needs a text area and the Emoji Picker container:

```html
<body>
  <div class="editor-row">
    <textarea id="message" placeholder="Type a message"></textarea>
    <div id="emoji-picker"></div>
  </div>
  <script type="module" src="/src/main.ts"></script>
</body>
```

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiSelectEventArgs } from '@syncfusion/ej2-emoji-picker';

const textarea = document.getElementById('message') as HTMLTextAreaElement;
let start: number = 0;
let end: number = 0;

// Stores the caret position before the focus moves to the popup.
textarea.addEventListener('blur', (): void => {
    start = textarea.selectionStart;
    end = textarea.selectionEnd;
});

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Inserts the selected emoji at the stored caret position.
    select: (args: EmojiSelectEventArgs): void => {
        textarea.setRangeText(args.item.value, start, end, 'end');
        start = end = textarea.selectionStart;
    },
    // Moves the focus back to the text area.
    focusOnClose: false,
    close: (): void => {
        textarea.focus();
    }
});

emojiPicker.appendTo('#emoji-picker');
```

### Pattern 4: Open the popup from your own button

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

emojiPicker.appendTo('#emoji-picker');

// Opens or closes the popup from the custom trigger.
const trigger = document.getElementById('emoji-trigger') as HTMLButtonElement;
trigger.onclick = (): void => {
    emojiPicker.toggle();
};
```

### Pattern 5: Keep recent emojis across page loads

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Shows the recently selected emojis as the first category.
    showRecent: true,
    // Keeps the recent emojis in the local storage across page loads.
    enablePersistence: true
});

emojiPicker.appendTo('#emoji-picker-recent');
```

The element must have a fixed `id`, such as `emoji-picker-recent`, because the stored list is keyed by that `id`.

### Pattern 6: Handle the select event

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiSelectEventArgs } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    select: (args: EmojiSelectEventArgs): void => {
        console.log('selected', args.item.value, args.source);
    }
});

emojiPicker.appendTo('#emoji-picker');
```

## Key Properties

| Property | Type | Description |
|---|---|---|
| `items` | `EmojiPickerItemModel[]` | Custom items. When empty, the built-in emoji set is used. |
| `enableSearch` | `boolean` | Shows the search box in the popup (default: `true`). |
| `showRecent` | `boolean` | Shows the Recently Used category (default: `true`). |
| `enablePersistence` | `boolean` | Keeps recent items in local storage across page loads. |
| `popupWidth` / `popupHeight` | `string \| number` | Popup size. The default `auto` uses the theme size. |
| `showButton` | `boolean` | Renders the built-in button (default: `true`). |
| `relateTo` | `HTMLElement \| string` | Element, or CSS selector, that the popup is positioned against. |
| `focusOnClose` | `boolean` | Moves the focus back to the Emoji Picker when the popup closes (default: `true`). |
| `iconCss` | `string` | CSS classes of the button icon (default: `e-icons e-emoji`). |
| `cssClass` | `string` | CSS classes added to the button and the popup. |
| `disabled` | `boolean` | Disables the Emoji Picker (default: `false`). |
| `itemTemplate` | `string \| Function` | Custom rendering of each item. |
| `locale` | `string` | Culture for the localized texts. |
| `enableRtl` | `boolean` | Right-to-left layout. |

## Key Events

| Event | Arguments | Description |
|---|---|---|
| `created` | `Event` | The control is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | The popup is about to open. Set `cancel` to `true` to stop it. |
| `open` | `EmojiPickerOpenCloseEventArgs` | The popup has opened. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | The popup is about to close. Set `cancel` to `true` to stop it. |
| `close` | `EmojiPickerOpenCloseEventArgs` | The popup has closed. |
| `select` | `EmojiSelectEventArgs` | An item is selected. Set `cancel` to `true` to keep the popup open. |
| `search` | `EmojiSearchEventArgs` | The search text changes. |
| `destroyed` | `Event` | The control is destroyed. |

## Key Methods

| Method | Description |
|---|---|
| `show()` | Opens the popup. |
| `hide()` | Closes the popup. |
| `toggle()` | Opens the popup when it is closed, and closes it when it is open. |
| `isOpen()` | Returns `true` when the popup is open. |
| `focusIn()` | Sets the focus to the Emoji Picker. |
| `recordRecent(item)` | Adds an item to the recently used emojis. |
| `destroy()` | Removes the Emoji Picker and its popup from the page. |

## Key Concepts

### Control lifecycle

1. **Create** - Instantiate with `new EmojiPicker({...})`.
2. **Mount** - Render the button with `emojiPicker.appendTo('#emoji-picker')`.
3. **Interact** - Handle the `select` event and use the methods.
4. **Destroy** - Remove the control with `emojiPicker.destroy()`.

### Items and categories

- When `items` is not set, the built-in emoji set is shown in seven categories.
- Items that share a `groupBy` value form one category.
- When no item has a `groupBy` value, the items form one flat grid without the category toolbar.

### Selecting an item

- The control does not insert the item. Read `args.item.value` in the `select` event.
- Set `cancel` to `true` in the `select` event to keep the popup open. A canceled selection is not added to the recent emojis.

## Common Use Cases

**Chat message composer** - Insert emojis at the caret of a message box, with the recent category for quick access.

**Comment and reaction bar** - Show a flat grid of a few reactions with search and categories turned off.

**Special character picker** - Use custom items with currency symbols, arrows, or other characters in a form field.

**Localized forms** - Translate the popup texts with `L10n.load`, and use right-to-left layout for Arabic or Hebrew users.

**Custom trigger** - Open the popup from an existing toolbar button with `showButton: false` and `relateTo`.
