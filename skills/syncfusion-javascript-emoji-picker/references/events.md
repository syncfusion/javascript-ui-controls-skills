# Events in Syncfusion JavaScript Emoji Picker

The Emoji Picker triggers events when its popup opens and closes, when an item is selected, when the search text changes, and when the control is created or destroyed.

## Table of contents

- [Event list](#event-list)
- [Event arguments](#event-arguments)
- [Handle the events](#handle-the-events)

## Event list

| Name | Arguments | Description |
|---|---|---|
| `created` | `Event` | Triggers when the Emoji Picker is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup opens. Set `cancel` to `true` to stop it from opening. |
| `open` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup opens. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup closes. Set `cancel` to `true` to stop it from closing. |
| `close` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup closes. |
| `select` | `EmojiSelectEventArgs` | Triggers when an item is selected. Set `cancel` to `true` to keep the popup open and to keep the item out of the recent emojis. |
| `search` | `EmojiSearchEventArgs` | Triggers when the search text changes. |
| `destroyed` | `Event` | Triggers when the Emoji Picker is destroyed. |

## Event arguments

**EmojiSelectEventArgs**

| Name | Type | Description |
|---|---|---|
| `item` | `EmojiPickerItemModel` | The selected item. |
| `element` | `HTMLElement` | The element of the selected item. |
| `source` | `'Category'` \| `'Recent'` \| `'Search'` | Where the item was selected from: a category, the recent emojis, or the search results. |
| `event` | `Event` | The event that selected the item. |
| `cancel` | `boolean` | Set to `true` to cancel the selection. |

**EmojiPickerBeforeOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |
| `event` | `Event` | The event that opens or closes the popup. |
| `cancel` | `boolean` | Set to `true` to cancel the action. |

**EmojiPickerOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |

**EmojiSearchEventArgs**

| Name | Type | Description |
|---|---|---|
| `query` | `string` | The search text. |
| `items` | `EmojiPickerItemModel[]` | The items that match the search text. |

## Handle the events

The following example handles every event of the Emoji Picker. The interface names are types, so they are imported with `import type`.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type {
    EmojiPickerBeforeOpenCloseEventArgs,
    EmojiPickerOpenCloseEventArgs,
    EmojiSearchEventArgs,
    EmojiSelectEventArgs
} from '@syncfusion/ej2-emoji-picker';

// Initializes the Emoji Picker control and logs each event.
const emojiPicker: EmojiPicker = new EmojiPicker({
    created: (): void => {
        console.log('created');
    },
    beforeOpen: (args: EmojiPickerBeforeOpenCloseEventArgs): void => {
        console.log('beforeOpen', args);
    },
    open: (args: EmojiPickerOpenCloseEventArgs): void => {
        console.log('open', args);
    },
    beforeClose: (args: EmojiPickerBeforeOpenCloseEventArgs): void => {
        console.log('beforeClose', args);
    },
    close: (args: EmojiPickerOpenCloseEventArgs): void => {
        console.log('close', args);
    },
    select: (args: EmojiSelectEventArgs): void => {
        console.log('select', args);
    },
    search: (args: EmojiSearchEventArgs): void => {
        console.log('search', args);
    },
    destroyed: (): void => {
        console.log('destroyed');
    }
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

## Cancel a selection

Set `args.cancel` to `true` in the `select` event to keep the popup open. A canceled selection is not added to the recent emojis. The example below ignores the item named `pizza` and keeps the popup open for it.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiSelectEventArgs } from '@syncfusion/ej2-emoji-picker';

const emojiPicker: EmojiPicker = new EmojiPicker({
    select: (args: EmojiSelectEventArgs): void => {
        // Keeps the popup open and skips the item named pizza.
        if (args.item.name === 'pizza') {
            args.cancel = true;
        }
    }
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

For the methods that open and close the popup, see [Methods](methods.md).
