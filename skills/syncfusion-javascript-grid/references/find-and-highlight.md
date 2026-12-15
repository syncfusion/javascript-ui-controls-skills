---
name: find-and-highlight
description: 'Find and Highlight in Syncfusion Grid: Find toolbar item, findSettings, programmatic find, next/previous, match count.'
---

# Find and Highlight

## Table of Contents
- [When to Use This Reference](#when-to-use-this-reference)
- [Overview](#overview)
- [Enable Find and Highlight](#enable-find-and-highlight)
- [Customize Find Settings](#customize-find-settings)
- [Programmatic Find Operations](#programmatic-find-operations)
- [Find vs Search](#find-vs-search)
- [Related References](#related-references)

## When to Use This Reference

- Highlight matching text in Grid cells without hiding any rows
- Add a Find box to the Grid toolbar
- Move between matches with Next and Previous
- Show the number of matches
- Build your own Find UI with the Grid methods
- Limit Find to the current page or make it case sensitive

## Overview

Find locates text matches in Grid data. It does not filter or remove records. It highlights matching cells, gives match counts, and lets users move between matches.

Find works on its own. It does not depend on the Grid Search feature.

## Enable Find and Highlight

1. Add the `Find` item to the `toolbar`.
2. Import and inject the `Find` module. The `Toolbar` module is also needed.

The "Previous" and "Next" buttons move between matches.

```ts
import { Grid, Find, Toolbar } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Find, Toolbar);

let grid: Grid = new Grid({
    dataSource: data,
    toolbar: ['Find'],
    columns: [
        { field: 'TicketID', headerText: 'Ticket ID', textAlign: 'Right', width: 90 },
        { field: 'Customer', headerText: 'Customer', textAlign: 'Left', width: 120 },
        { field: 'Subject', headerText: 'Subject', textAlign: 'Left', width: 200 },
        { field: 'Status', headerText: 'Status', textAlign: 'Left', width: 100 },
        { field: 'Priority', headerText: 'Priority', textAlign: 'Left', width: 90 }
    ],
    height: 272
});
grid.appendTo('#Grid');
```

```html
<div id="Grid"></div>
```

## Customize Find Settings

Use the `findSettings` property to change how Find behaves.

| Property | Description |
| --- | --- |
| `findSettings.key` | The current Find text. An empty string clears the Find state. |
| `findSettings.currentPageOnly` | Limits Find to records on the current page. |
| `findSettings.caseSensitive` | Decides if letter case matters when matching. |

This example is case sensitive and searches only the current page. It needs the `Page` module too.

```ts
import { Grid, Find, Toolbar, Page } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Find, Toolbar, Page);

let grid: Grid = new Grid({
    dataSource: data,
    findSettings: { caseSensitive: true, currentPageOnly: true },
    toolbar: ['Find'],
    allowPaging: true,
    pageSettings: { pageSize: 8 },
    columns: [
        { field: 'TicketID', headerText: 'Ticket ID', textAlign: 'Right', width: 90 },
        { field: 'Customer', headerText: 'Customer', textAlign: 'Left', width: 120 },
        { field: 'Subject', headerText: 'Subject', textAlign: 'Left', width: 200 },
        { field: 'Status', headerText: 'Status', textAlign: 'Left', width: 100 },
        { field: 'Priority', headerText: 'Priority', textAlign: 'Left', width: 90 }
    ],
    height: 272
});
grid.appendTo('#Grid');
```

## Programmatic Find Operations

Use these methods to find, move between matches, and read match details.

| Method | Description |
| --- | --- |
| `find(query)` | Finds and highlights every occurrence of the text. An empty string clears the Find state. |
| `findNext()` | Moves to the next match. Wraps from last to first. |
| `findPrevious()` | Moves to the previous match. Wraps from first to last. |
| `goToMatch(matchNumber)` | Activates the match at the 1-based position. Invalid values leave the active match unchanged. |
| `clearActiveMatch()` | Clears only the active match marker. Other matches stay highlighted. The query is unchanged. |
| `clearFind()` | Clears the query, highlights, match count and active match. Does not change Search, filter, sort or selection. |
| `getTotalMatches()` | Returns the number of matches in the client-enumerable result set. |
| `getActiveMatch()` | Returns the active match, or `null` when none is active. |

This example uses an external input with Find, Next, Previous and Clear buttons. Only the `Find` module is injected. No toolbar is needed.

```ts
import { Grid, Find } from '@syncfusion/ej2-grids';
import { Button } from '@syncfusion/ej2-buttons';
import { data } from './datasource.ts';

Grid.Inject(Find);

let grid: Grid = new Grid({
    dataSource: data,
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', textAlign: 'Left', width: 110 },
        { field: 'ShipCity', headerText: 'Ship City', textAlign: 'Left', width: 120 },
        { field: 'ShipCountry', headerText: 'Ship Country', textAlign: 'Left', width: 120 },
        { field: 'Freight', headerText: 'Freight', textAlign: 'Right', width: 90, format: 'C2' }
    ],
    height: 272
});
grid.appendTo('#Grid');

let findButton = new Button({ disabled: true });
let findNextButton = new Button({ disabled: true });
let findPreviousButton = new Button({ disabled: true });
let clearFindButton = new Button({ disabled: true });
findButton.appendTo('#find');
findNextButton.appendTo('#findNext');
findPreviousButton.appendTo('#findPrevious');
clearFindButton.appendTo('#clearFind');

let findTextInput = document.getElementById('findText') as HTMLInputElement;
let findButtons = [findButton, findNextButton, findPreviousButton, clearFindButton];
findTextInput.addEventListener('input', function () {
    let disabled = !findTextInput.value.trim();
    findButtons.forEach(function (button) {
        button.disabled = disabled;
    });
});
document.getElementById('find')!.addEventListener('click', function () {
    grid.find(findTextInput.value);
});
document.getElementById('findNext')!.addEventListener('click', function () {
    grid.findNext();
});
document.getElementById('findPrevious')!.addEventListener('click', function () {
    grid.findPrevious();
});
document.getElementById('clearFind')!.addEventListener('click', function () {
    grid.clearFind();
    findTextInput.value = '';
    findButtons.forEach(function (button) {
        button.disabled = true;
    });
});
```

```html
<div style="padding-bottom: 20px">
    <input type="text" id="findText" class="e-input" placeholder="Enter text to find" style="width: 220px; display: inline-block" />
    <button id="find" style="margin-left: 10px" disabled>Find</button>
    <button id="findNext" style="margin-left: 10px" disabled>Next</button>
    <button id="findPrevious" style="margin-left: 10px" disabled>Previous</button>
    <button id="clearFind" style="margin-left: 10px" disabled>Clear</button>
</div>
<div id="Grid"></div>
```

## Find vs Search

| Feature | Effect on rows | Navigation between matches |
| --- | --- | --- |
| Find | Keeps all visible records and highlights matches | Yes (next, previous, go to match) |
| Search | Filters records by the query | No |

## Related References

- [Searching](searching.md)
- [Toolbar](toolbar.md)
- [Paging](paging.md)
