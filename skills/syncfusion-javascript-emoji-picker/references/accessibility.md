# Accessibility in Syncfusion JavaScript Emoji Picker

The Emoji Picker follows the [WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/) patterns for a button that opens a dialog with a grid. The control works with the keyboard only and with screen readers.

## Table of contents

- [WAI-ARIA attributes](#wai-aria-attributes)
- [Keyboard interaction](#keyboard-interaction)
- [Right-to-left support](#right-to-left-support)
- [Localized accessible names](#localized-accessible-names)

## WAI-ARIA attributes

| Element | Attributes |
|---|---|
| Emoji Picker button | `aria-haspopup="dialog"`, `aria-expanded`, `aria-owns` (while the popup is open), and `aria-label` with the localized **Emoji Picker** text. |
| Popup | `role="dialog"` and `aria-label`. |
| Search box | `aria-label` with the localized **Search emoji** text, and `aria-controls` that refers to the grid. |
| Category toolbar | `aria-label` with the localized **Emoji categories** text. Each category button has an `aria-label` and `aria-pressed`. |
| Grid | `role="grid"` and `aria-label`. Each category is a `role="rowgroup"` with the category name as `aria-label`. |
| Item | `role="gridcell"`, `aria-label` with the item name, and `aria-selected`. |
| Live region | `role="status"` and `aria-live="polite"`. It announces the number of search results and the focused item. |

## Keyboard interaction

**Emoji Picker button**

| Key | Action |
|---|---|
| <kbd>Enter</kbd> / <kbd>Space</kbd> / <kbd>Down Arrow</kbd> | Opens the popup. |
| <kbd>Esc</kbd> | Closes the popup. |

**Popup**

| Key | Action |
|---|---|
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves the focus between the search box, the category toolbar, and the grid. The focus stays in the popup. |
| <kbd>Esc</kbd> | Clears the search text, or closes the popup when the search box is empty. |
| <kbd>Down Arrow</kbd> (in the search box or the toolbar) | Moves the focus to the grid. |
| <kbd>Enter</kbd> (in the search box) | Selects the first result. |

**Grid**

| Key | Action |
|---|---|
| <kbd>Left Arrow</kbd> / <kbd>Right Arrow</kbd> | Moves the focus to the previous or next item. |
| <kbd>Up Arrow</kbd> / <kbd>Down Arrow</kbd> | Moves the focus to the item in the previous or next row. |
| <kbd>Home</kbd> / <kbd>End</kbd> | Moves the focus to the first or last item in the row. |
| <kbd>Ctrl</kbd> + <kbd>Home</kbd> / <kbd>Ctrl</kbd> + <kbd>End</kbd> | Moves the focus to the first or last item. |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | Selects the focused item. |

## Right-to-left support

When the `enableRtl` property is `true`, the layout is mirrored. The <kbd>Left Arrow</kbd> and <kbd>Right Arrow</kbd> keys are reversed in the grid. See [Localization and right-to-left](localization.md).

## Localized accessible names

The texts that are read by screen readers can be localized. These texts include the button label, the search box label, the category label, and the result count. Load the translations with `L10n.load` and set `locale`. See [Localization and right-to-left](localization.md).

```ts
import { L10n } from '@syncfusion/ej2-base';
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

// Loads the French texts. The accessible names use these texts.
L10n.load({
    'fr': {
        'emojipicker': {
            emojiPicker: 'Sélecteur d\'emoji',
            searchEmoji: 'Rechercher un emoji',
            noResultsFound: 'Aucun résultat',
            resultsFound: '{0} résultats trouvés',
            emojiCategories: 'Catégories d\'emoji',
            escToClose: 'Échap pour fermer'
        }
    }
});

// Initializes the Emoji Picker control with the French texts.
const emojiPicker: EmojiPicker = new EmojiPicker({
    locale: 'fr'
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```
