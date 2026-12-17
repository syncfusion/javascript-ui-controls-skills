# API reference for Syncfusion JavaScript Emoji Picker

All properties, item fields, event argument interfaces, types, and CSS classes of the JavaScript Emoji Picker in one place. The package is `@syncfusion/ej2-emoji-picker`.

## Table of contents

- [EmojiPicker properties](#emojipicker-properties)
- [EmojiPickerItemModel](#emojipickeritemmodel)
- [Event argument interfaces](#event-argument-interfaces)
- [Types](#types)
- [Methods](#methods)
- [CSS classes](#css-classes)

## EmojiPicker properties

| Property | Type | Default | Description |
|---|---|---|---|
| `items` | `EmojiPickerItemModel[]` | not set | Custom items. When empty or not set, the built-in emoji set is used. |
| `enableSearch` | `boolean` | `true` | Shows the search box in the popup. |
| `showRecent` | `boolean` | `true` | Shows the Recently Used category. |
| `enablePersistence` | `boolean` | (base default) | Keeps recent items in local storage, keyed by the `id` of the element. |
| `popupWidth` | `string \| number` | `'auto'` | Width of the popup. A number is in pixels. |
| `popupHeight` | `string \| number` | `'auto'` | Height of the popup. A number is in pixels. |
| `showButton` | `boolean` | `true` | Renders the built-in button. |
| `relateTo` | `HTMLElement \| string` | `null` | Element, or CSS selector, that the popup is positioned against. |
| `focusOnClose` | `boolean` | `true` | Moves the focus back to the Emoji Picker when the popup closes. |
| `iconCss` | `string` | `'e-icons e-emoji'` | CSS classes of the button icon. |
| `cssClass` | `string` | `''` | CSS classes added to the button and the popup. |
| `disabled` | `boolean` | `false` | Disables the Emoji Picker. |
| `itemTemplate` | `string \| Function` | `null` | Custom rendering of each item. |
| `locale` | `string` | (base default) | Culture for the localized texts. |
| `enableRtl` | `boolean` | (base default) | Right-to-left layout. |

The `locale`, `enableRtl`, and `enablePersistence` properties are inherited from the base component. This skill does not state their default values.

## EmojiPickerItemModel

| Field | Type | Description |
|---|---|---|
| `value` | `string` | The emoji or character that is shown and returned when the item is selected. |
| `name` | `string` | The name used as the tooltip, the accessible name, and the search text. |
| `keywords` | `string[]` | Additional search words. |
| `groupBy` | `string` | The category name. Items without it are shown in a flat grid, or under **Other**. |

`EmojiPickerItemModel` is an interface. Import it with `import type` in TypeScript code.

```ts
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

const item: EmojiPickerItemModel = { value: '🎉', name: 'party popper', keywords: ['celebrate'], groupBy: 'Activities' };
```

## Event argument interfaces

| Interface | Fields |
|---|---|
| `EmojiSelectEventArgs` | `item: EmojiPickerItemModel`, `element: HTMLElement`, `source: EmojiSelectSource`, `event?: Event`, `cancel?: boolean` |
| `EmojiPickerBeforeOpenCloseEventArgs` | `element: HTMLElement`, `event: Event`, `cancel?: boolean` |
| `EmojiPickerOpenCloseEventArgs` | `element: HTMLElement` |
| `EmojiSearchEventArgs` | `query: string`, `items: EmojiPickerItemModel[]` |

## Types

| Type | Values |
|---|---|
| `EmojiSelectSource` | `'Category'`, `'Recent'`, `'Search'` |

`EmojiSelectSource` is the type of the `source` field. Use `import type` for it.

## Methods

| Method | Returns | Description |
|---|---|---|
| `show()` | `void` | Opens the popup. |
| `hide()` | `void` | Closes the popup. |
| `toggle()` | `void` | Opens the popup when it is closed, and closes it when it is open. |
| `isOpen()` | `boolean` | Returns `true` when the popup is open. |
| `focusIn()` | `void` | Sets the focus to the Emoji Picker. |
| `recordRecent(item)` | `void` | Adds an `EmojiPickerItemModel` to the recently used emojis. |
| `destroy()` | `void` | Removes the Emoji Picker and its popup from the page. |

## CSS classes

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
