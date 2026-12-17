# Localization and right-to-left in Syncfusion JavaScript Emoji Picker

This guide explains how to translate the texts of the Emoji Picker and how to render it from right to left.

## Table of contents

- [Localize the texts](#localize-the-texts)
- [Locale keys and default texts](#locale-keys-and-default-texts)
- [Right-to-left layout](#right-to-left-layout)
- [Translate names of items](#translate-names-of-items)

## Localize the texts

Load the translated texts for the `emojipicker` module with the `L10n.load` method. Then set the `locale` property to the culture. The `L10n` class is imported from `@syncfusion/ej2-base`.

```ts
import { L10n } from '@syncfusion/ej2-base';
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

// Loads the German texts of the Emoji Picker.
L10n.load({
    'de': {
        'emojipicker': {
            emojiPicker: 'Emoji-Auswahl',
            searchEmoji: 'Emoji suchen',
            noResultsFound: 'Keine Ergebnisse gefunden',
            recentlyUsed: 'Zuletzt verwendet',
            searchResults: 'Suchergebnisse',
            resultsFound: '{0} Ergebnisse gefunden',
            emojiCategories: 'Emoji-Kategorien',
            escToClose: 'Esc zum Schließen',
            other: 'Andere'
        }
    }
});

// Initializes the Emoji Picker control with the German texts.
const emojiPicker: EmojiPicker = new EmojiPicker({
    locale: 'de'
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

Load the translations before the control is created. The `locale` value must match the key that you pass to `L10n.load`.

## Locale keys and default texts

The following table lists the texts of the Emoji Picker and their default English values.

| Locale key | Default text |
|---|---|
| `emojiPicker` | Emoji Picker |
| `searchEmoji` | Search emoji |
| `noResultsFound` | No results found |
| `recentlyUsed` | Recently Used |
| `searchResults` | Search results |
| `resultsFound` | {0} results found |
| `emojiCategories` | Emoji categories |
| `escToClose` | Esc to close |
| `other` | Other |

The `{0}` in `resultsFound` is replaced with the number of results.

## Right-to-left layout

To render the Emoji Picker from right to left, set `enableRtl` to `true`. The <kbd>Left Arrow</kbd> and <kbd>Right Arrow</kbd> keys are also reversed in the palette.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

// Renders the Emoji Picker from right to left.
const emojiPicker: EmojiPicker = new EmojiPicker({
    enableRtl: true
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

## Translate names of items

The names of the built-in categories and emojis are not localized. To show them in another language, provide your own items with translated `name`, `keywords`, and `groupBy` values. See [Emoji items and categories](emoji-items.md).

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-emoji-picker';

// Items with German names and categories.
const items: EmojiPickerItemModel[] = [
    { value: '😀', name: 'grinsendes Gesicht', keywords: ['lächeln', 'glücklich'], groupBy: 'Smileys & Menschen' },
    { value: '🐶', name: 'Hundegesicht', keywords: ['haustier', 'welpe'], groupBy: 'Tiere & Natur' },
    { value: '🍕', name: 'Pizza', keywords: ['essen', 'stück'], groupBy: 'Essen & Trinken' }
];

const emojiPicker: EmojiPicker = new EmojiPicker({
    items: items,
    locale: 'de'
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```
