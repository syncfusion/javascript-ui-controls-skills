# Insert an emoji into a text area in Syncfusion JavaScript Emoji Picker

The Emoji Picker does not insert the selected item by itself. Your application decides where the item goes, in the `select` event. This guide shows how to insert the selected emoji at the caret position of a text area.

## Table of contents

- [How the insert works](#how-the-insert-works)
- [Text area and container markup](#text-area-and-container-markup)
- [Insert at the caret](#insert-at-the-caret)
- [Contenteditable elements](#contenteditable-elements)

## How the insert works

1. Store the caret position when the text area loses the focus. The focus moves to the popup when it opens.
2. In the `select` event, insert `args.item.value` at the stored position with the `setRangeText` method of the text area.
3. Set `focusOnClose` to `false`, and move the focus back to the text area in the `close` event. The user can then keep typing.

## Text area and container markup

The page needs a text area and the Emoji Picker container. The sample below uses a small layout. Add your own styles if needed.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Insert an emoji</title>
</head>
<body>
  <div class="editor-row">
    <textarea id="message" placeholder="Type a message"></textarea>
    <div id="emoji-picker"></div>
  </div>
  <script type="module" src="/src/main.ts"></script>
</body>
</html>
```

## Insert at the caret

The `select` event gives the selected item in `args.item`. The example reads `args.item.value` and inserts it. The `EmojiSelectEventArgs` type is an interface, so it is imported with `import type`.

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
        const emoji: string = args.items.value ?? '';
        textarea.setRangeText(emoji, start, end, 'end');
        start = end = textarea.selectionStart;
    },
    // Moves the focus back to the text area after the popup closes.
    focusOnClose: false,
    close: (): void => {
        textarea.focus();
    }
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

The `setRangeText` method replaces the text between `start` and `end` with the emoji. The `'end'` mode moves the caret to the end of the inserted text. The sample then stores that caret position, so the next insert goes after the emoji.

## Contenteditable elements

For a `contenteditable` element, the text area methods are not available. Store the selection `Range` instead of the caret position. Then insert a text node with the emoji into the range.

```ts
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';
import type { EmojiSelectEventArgs } from '@syncfusion/ej2-emoji-picker';

const editor = document.getElementById('editor') as HTMLDivElement;
let savedRange: Range | null = null;

// Stores the selection range before the focus moves to the popup.
editor.addEventListener('blur', (): void => {
    const selection: Selection | null = window.getSelection();
    if (selection && selection.rangeCount > 0) {
        savedRange = selection.getRangeAt(0).cloneRange();
    }
});

const emojiPicker: EmojiPicker = new EmojiPicker({
    // Inserts the selected emoji as a text node at the stored range.
    select: (args: EmojiSelectEventArgs): void => {
        if (!savedRange) {
            return;
        }
        savedRange.deleteContents();
        const emoji: string = args.item.value ?? '';
        const node: Text = document.createTextNode(emoji);
        savedRange.insertNode(node);
        savedRange.setStartAfter(node);
        savedRange.collapse(true);
    },
    focusOnClose: false,
    close: (): void => {
        editor.focus();
    }
});

// Renders the Emoji Picker in the element.
emojiPicker.appendTo('#emoji-picker');
```

The page needs a `contenteditable` element with the id `editor`, and the Emoji Picker container with the id `emoji-picker`.
