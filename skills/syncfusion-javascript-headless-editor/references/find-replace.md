# Find and Replace

The `findReplaceExtension` searches the document text, highlights matches, navigates between them, and replaces one or all matches. It adds no nodes or marks.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Configure find and replace options](#configure-find-and-replace-options)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [Events](#events)
- [Storage](#storage)
- [API references](#api-references)
  - [FindReplaceOptions](#findreplaceoptions)
  - [SetSearchTermPayload](#setsearchtermpayload)
  - [ReplacePayload](#replacepayload)
  - [FindOptions](#findoptions)
  - [SearchResult](#searchresult)
  - [MatchInfo](#matchinfo)
  - [FindReplaceStorage](#findreplacestorage)
  - [Event arguments](#event-arguments)

## Register the extension

The extension is not part of the basic preset.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, findReplaceExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, findReplaceExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Configure find and replace options

| Option | Description | Default |
|--------|-------------|---------|
| `matchClass` | CSS class applied to every match. | `'e-find-match'` |
| `activeClass` | CSS class applied to the active match. | `'e-find-active-match'` |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, findReplaceExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        findReplaceExtension.configure({
            matchClass: 'my-match',
            activeClass: 'my-active-match'
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

| Command | Description |
|---------|-------------|
| `setSearchTerm(payload)` | Runs a search. Accepts a string or a [`SetSearchTermPayload`](#setsearchtermpayload). An empty term clears the results. |
| `find(payload)` | Same as `setSearchTerm`. |
| `findNext()` | Moves to the next match. Navigation wraps around. |
| `findPrevious()` | Moves to the previous match. Navigation wraps around. |
| `replace(payload?)` | Replaces the active match. Accepts a string or a [`ReplacePayload`](#replacepayload). Uses the stored replace term when no text is given. |
| `replaceAll(payload?)` | Replaces all matches in one undoable operation. Accepts the same payload as `replace`. |
| `clearSearch()` | Removes the results, highlights, and active match. |
| `setReplaceTerm(text)` | Stores the replacement text. |
| `setMatchCase(enabled)` | Turns case-sensitive matching on or off. |
| `setUseRegex(enabled)` | Turns regular-expression matching on or off. An invalid expression produces an invalid search result instead of an exception. |
| `setWholeWord(enabled)` | Turns whole-word matching on or off. |
| `setSearchInSelection(enabled)` | Limits the search to the current selection. |

Replacement commands are not executable in a read-only editor.

```ts
editor.commands.setSearchTerm({ term: 'editor', matchCase: true });
editor.commands.findNext();

editor.commands.setReplaceTerm('component');
editor.commands.replaceAll();

editor.commands.clearSearch();
```

## Keyboard shortcut

The extension defines no keyboard shortcuts.

## Input rules

The extension defines no input rules.

## Events

Subscribe with `editor.on()`.

| Event | Constant | Payload | When |
|-------|----------|---------|------|
| `findStart` | `FIND_START` | `FindStartEventArgs` | A search starts. |
| `findUpdate` | `FIND_UPDATE` | `FindUpdateEventArgs` | The search results are updated. |
| `activeMatchChange` | `ACTIVE_MATCH_CHANGE` | `ActiveMatchChangeEventArgs` | The active match changes. |
| `replace` | `REPLACE` | `ReplaceEventArgs` | A replacement is applied. |
| `findClear` | `FIND_CLEAR` | `FindClearEventArgs` | The search is cleared. |

```ts
import { ACTIVE_MATCH_CHANGE, ActiveMatchChangeEventArgs } from '@syncfusion/ej2-headless-editor';

editor.on(ACTIVE_MATCH_CHANGE, (args: ActiveMatchChangeEventArgs) => {
    console.log(`Match ${args.currentIndex + 1} of ${args.totalMatches}`);
});
```

## Storage

`editor.storage.findReplace` holds the current search state. See [FindReplaceStorage](#findreplacestorage).

```ts
const total: number = editor.storage.findReplace.results.length;
```

## API references

This section documents the find-and-replace public API surface — extension options, command payloads, events, and other types specific to this extension.

### FindReplaceOptions

`FindReplaceOptions` — options for the Find and Replace extension.

| Property | Type | Description |
|----------|------|-------------|
| `activeClass` | `string` | CSS class for the active match. |
| `matchClass` | `string` | CSS class for every match. |

### SetSearchTermPayload

`SetSearchTermPayload` — payload for `setSearchTerm` and `find`. Omitted options keep their stored values.

| Property | Type | Description |
|----------|------|-------------|
| `term` | `string` | Text to search for. |
| `matchCase` | `boolean` | Case-sensitive matching. |
| `regex` | `boolean` | Regular-expression matching. |
| `wholeWord` | `boolean` | Whole-word matching. |
| `searchInSelection` | `boolean` | Restricts the search to the selection. |
| `replaceTerm` | `string` | Replacement text to store. |

### ReplacePayload

`ReplacePayload` — payload for `replace` and `replaceAll`.

| Property | Type | Description |
|----------|------|-------------|
| `text` | `string` | Replacement text. Defaults to the stored replace term. |

### FindOptions

`FindOptions` — search options: `matchCase`, `regex`, `wholeWord`, and `searchInSelection` (all optional `boolean`).

### SearchResult

`SearchResult` — result of a search.

| Property | Type | Description |
|----------|------|-------------|
| `searchText` | `string` | The searched text. |
| `options` | `FindOptions` | Options used. |
| `totalMatches` | `number` | Number of matches. |
| `activeMatchIndex` | `number` | Index of the active match, or `-1` when there is none. |
| `matches` | `MatchInfo[]` | All matches. |
| `valid` | `boolean` | `false` when the query (for example a regular expression) is invalid. |
| `error` | `string` | Error message for an invalid query. |

### MatchInfo

`MatchInfo` — one match.

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Match identifier. |
| `from` | `number` | Start position. |
| `to` | `number` | End position. |
| `text` | `string` | Matched text. |
| `blockId` | `string` | Identifier of the containing block, when available. |

### FindReplaceStorage

`FindReplaceStorage` — read as `editor.storage.findReplace`.

| Property | Type | Description |
|----------|------|-------------|
| `searchTerm` | `string` | Current search text. |
| `replaceTerm` | `string` | Current replacement text. |
| `matchCase` | `boolean` | Case-sensitive matching. |
| `useRegex` | `boolean` | Regular-expression matching. |
| `wholeWord` | `boolean` | Whole-word matching. |
| `searchInSelection` | `boolean` | Search limited to the selection. |
| `results` | `MatchInfo[]` | Current matches. |
| `currentIndex` | `number \| null` | Index of the active match. |
| `valid` | `boolean` | Whether the query is valid. |
| `error` | `string` | Error message for an invalid query. |

### Event arguments

| Type | Properties |
|------|------------|
| `FindStartEventArgs` | `searchText`, `options` |
| `FindUpdateEventArgs` | `searchText`, `totalMatches`, `activeMatchIndex`, `activeMatch`, `valid`, `error?` |
| `ActiveMatchChangeEventArgs` | `previousIndex`, `currentIndex`, `activeMatch`, `totalMatches` |
| `ReplaceEventArgs` | `replacementText`, `replacedCount`, `replaceAll` |
| `FindClearEventArgs` | `searchText` |
