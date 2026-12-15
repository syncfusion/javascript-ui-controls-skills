---
name: sorting
description: 'Sorting in Syncfusion Grid: enable, configuration, initial, multi-column, custom, prevent.'
---

# Sorting

## Table of Contents
- [Overview](#overview)
- [Enable Sorting](#enable-sorting)
- [Sort Configuration](#sort-configuration)
- [Initial Sorting](#initial-sorting)
- [Multi-Column Sorting](#multi-column-sorting)
- [Custom Sorting](#custom-sorting)
- [Null Values at the Bottom](#null-values-at-the-bottom)
- [Culture-Based Sorting](#culture-based-sorting)
- [Foreign Key Column Sorting](#foreign-key-column-sorting)
- [Prevent Sorting](#prevent-sorting)
- [Touch Interaction](#touch-interaction)
- [Customize the Sort Icon](#customize-the-sort-icon)
- [Programmatic Sort Control](#programmatic-sort-control)
- [Sorting Events](#sorting-events)
  - [Handle Sort Events](#handle-sort-events)
- [Remote Sorting](#remote-sorting)

## When to Use This Reference

- Enable single and multi-column sorting
- Configure sort order and initial sorting
- Implement custom sort logic for specific columns
- Handle sort events and programmatic sorting
- Combine sorting with other grid features

## Overview

Sorting enables users to arrange data in ascending or descending order by clicking column headers. It supports single-column and multi-column sorting with custom sort logic.

Clicking a column header sorts that column. Each click switches the direction between Ascending and Descending.

## Enable Sorting

### Basic Sorting Setup

```ts
import { Grid, Sort } from '@syncfusion/ej2-grids';

Grid.Inject(Sort);

const data = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' }
  ],
  allowSorting: true
});

grid.appendTo('#grid');
```

### Without Module Injection

Sort functionality requires module injection:

```ts
// ❌ Clicking headers won't sort
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowSorting: true
});

// ✅ Correct approach
Grid.Inject(Sort);

const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowSorting: true
});

grid.appendTo('#grid');
```

## Sort Configuration

### Sort Order

By default, the sort order is Ascending, then Descending, then none.

- The first click on a column header sorts it in Ascending order.
- The second click sorts it in Descending order.
- A third click clears the sorting for that column.

### Configure Sort Settings

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowSorting: true,
  sortSettings: {
    columns: [{ field: 'OrderID', direction: 'Ascending' }]
  }
});

grid.appendTo('#grid');
```

## Initial Sorting

By default, the grid does not sort records at first render. Set `sortSettings.columns` to sort on load. The initial sorting in `sortSettings.columns` overrides sorting that the user applies later.

```ts
const sortSettings = {
  columns: [
    { field: 'OrderDate', direction: 'Descending' },
    { field: 'Freight', direction: 'Ascending' }
  ]
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date' },
    { field: 'Freight', headerText: 'Freight', width: 100 }
  ],
  allowSorting: true,
  sortSettings: sortSettings
});

grid.appendTo('#grid');
```

### Sort Direction Options

```ts
// Ascending (A → Z, 0 → 9)
{ field: 'CustomerID', direction: 'Ascending' }

// Descending (Z → A, 9 → 0)
{ field: 'Freight', direction: 'Descending' }
```

## Multi-Column Sorting

Set `allowMultiSorting: true` to let users sort by more than one column. `allowSorting` must also be true.

```ts
import { Grid, Sort } from '@syncfusion/ej2-grids';

Grid.Inject(Sort);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date' },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' }
  ],
  allowSorting: true,
  allowMultiSorting: true  // Enable multi-column sort
});

grid.appendTo('#grid');
```

- To remove the sort on one column in a multi-sort, press Shift and click the column header.
- Set `allowMultiSorting: false` to turn multi-column sorting off.

### Set Initial Multi-Column Sort

```ts
const sortSettings = {
  columns: [
    { field: 'ShipCountry', direction: 'Ascending' },
    { field: 'CustomerID', direction: 'Ascending' },
    { field: 'Freight', direction: 'Descending' }
  ]
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'ShipCountry', headerText: 'Ship Country', width: 120 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100 }
  ],
  allowSorting: true,
  allowMultiSorting: true,
  sortSettings: sortSettings
});

grid.appendTo('#grid');
```

## Custom Sorting

### Custom Comparer

Set `sortComparer` on a column to change how that column is sorted. It works like the `Array.sort` comparer. The function gets two cell values, not row records. It returns -1, 0, or 1.

```ts
const sortComparer = (reference: string, comparer: string) => {
  if (reference < comparer) {
    return -1;
  }
  if (reference > comparer) {
    return 1;
  }
  return 0;
};

const grid = new Grid({
  dataSource: data,
  allowSorting: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 90 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 100, sortComparer: sortComparer },
    { field: 'Freight', headerText: 'Freight', width: 80, format: 'C2' }
  ]
});

grid.appendTo('#grid');
```

### Complex Custom Sorting

The `sortComparer` gets the two cell values, not the row records. This comparer ignores case for text values.

```ts
const customComparer = (reference: string, comparer: string) => {
  const val1 = reference.toLowerCase();
  const val2 = comparer.toLowerCase();

  if (val1 < val2) return -1;
  if (val1 > val2) return 1;
  return 0;
};

const grid = new Grid({
  dataSource: data,
  columns: [
    {
      field: 'ShipCountry',
      headerText: 'Ship Country',
      sortComparer: customComparer,
      width: 150
    }
  ],
  allowSorting: true
});

grid.appendTo('#grid');
```

## Null Values at the Bottom

By default, null values appear at the top when sorting Descending, and at the bottom when sorting Ascending. To always show nulls at the bottom, use `sortComparer` with the sort direction from `actionBegin`. The sample below is shortened to the key logic. It uses `OrderDate` values.

```ts
import { Grid, Sort, SortEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Sort);

let sortDirection: string;

function actionBegin(args: SortEventArgs) {
  if (args.requestType === 'sorting') {
    sortDirection = args.direction;
  }
}

function sortComparer(reference: any, comparer: any) {
  const sortAsc = sortDirection === 'Ascending';
  if (sortAsc && reference === null) {
    return 1;
  } else if (sortAsc && comparer === null) {
    return -1;
  } else if (!sortAsc && reference === null) {
    return -1;
  } else if (!sortAsc && comparer === null) {
    return 1;
  }
  return reference - comparer;
}

const grid = new Grid({
  dataSource: data,
  allowSorting: true,
  actionBegin: actionBegin,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'OrderDate', headerText: 'Order Date', format: 'yMd', sortComparer: sortComparer, width: 120 }
  ]
});

grid.appendTo('#grid');
```

## Culture-Based Sorting

Set `locale` on the grid and use a `sortComparer` that follows the culture rules. The `sortComparer` for text values uses `Intl.Collator`. The sample below is shortened. It sets only the `ar` culture and one column. Load the CLDR data your culture needs, as shown in the localization reference.

```ts
const grid = new Grid({
  dataSource: data,
  allowSorting: true,
  locale: 'ar',
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 90 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 100, sortComparer: sortComparer }
  ]
});

grid.appendTo('#grid');
```

For text values, the sample compares with `new Intl.Collator(undefined, { sensitivity: 'variant', usage: 'sort' })`. It reverses the result for Descending order.

## Foreign Key Column Sorting

A foreign key column sorts by the text it shows, not by the key value.

- **Local data:** Set `foreignKeyValue` (the text field) and `foreignKeyField`, and set `dataSource` to the lookup data. Inject the `ForeignKey` module.
- **Remote data:** Set `foreignKeyValue` and `dataSource` on the column. The server sorts with the `$orderby` value for the foreign key field. Handle that case on the server.

```ts
import { Grid, Sort, ForeignKey } from '@syncfusion/ej2-grids';

Grid.Inject(Sort, ForeignKey);

const grid = new Grid({
  dataSource: data,
  allowSorting: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 90 },
    {
      field: 'CustomerID',
      headerText: 'Customer ID',
      width: 100,
      foreignKeyValue: 'ContactName',
      foreignKeyField: 'CustomerID',
      dataSource: customerData
    }
  ]
});

grid.appendTo('#grid');
```

## Prevent Sorting

### Disable Sorting for Specific Column

Set `allowSorting: false` on a column to stop sorting for it.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    {
      // Disable sorting for Customer ID column
      field: 'CustomerID',
      headerText: 'Customer',
      allowSorting: false,
      width: 120
    },
    { field: 'Freight', headerText: 'Freight', width: 100 }
  ],
  allowSorting: true
});

grid.appendTo('#grid');
```

## Touch Interaction

On touch devices, tap a column header to sort it. A popup then lets you sort more columns. Tap the popup, then tap the headers you want. Both `allowSorting` and `allowMultiSorting` must be true for the popup to show.

## Customize the Sort Icon

Override the `.e-icon-ascending` and `.e-icon-descending` classes with CSS `content`. Use the icon code you want.

```css
.e-grid .e-icon-ascending::before {
  content: '\e822';
}
.e-grid .e-icon-descending::before {
  content: '\e7fe';
}
```

## Programmatic Sort Control

```ts
import { Grid, Sort } from '@syncfusion/ej2-grids';

Grid.Inject(Sort);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowSorting: true
});

grid.appendTo('#grid');

// Apply sorting programmatically
function applySorting() {
  grid.sortColumn('OrderID', 'Ascending');
}

// Clear sorting
function clearSorting() {
  grid.clearSorting();
}

document.getElementById('sortBtn')?.addEventListener('click', applySorting);
document.getElementById('clearBtn')?.addEventListener('click', clearSorting);
```

### Add and Remove Sort Columns

- `sortColumn(columnName, direction, isMultiSort)` sorts a column. Pass `true` as `isMultiSort` to add it to the current sort.
- `removeSortColumn(columnName)` removes the sort for one column.
- `clearSorting()` removes the sort for all columns.

```ts
// Add OrderID to the current sort (multi-sort)
grid.sortColumn('OrderID', 'Ascending', true);

// Remove the sort on ShipName
grid.removeSortColumn('ShipName');

// Remove all sorting
grid.clearSorting();
```

### Dynamic Sort Update

Change the sort at run time by setting `sortSettings`. The sample sets one column, or adds a column to the current sort.

Not verified against the live docs: assigning `grid.sortSettings` after the grid is rendered. The live docs use `sortColumn` for this.

```ts
import { Grid, Sort } from '@syncfusion/ej2-grids';

Grid.Inject(Sort);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100 }
  ],
  allowSorting: true,
  allowMultiSorting: true
});

grid.appendTo('#grid');

// Update sort dynamically
function setSortByFreight(direction: string) {
  grid.sortSettings = {
    columns: [
      { field: 'Freight', direction: direction as any }
    ]
  };
}

// Add to sort
function addSortColumn(field: string, direction: string) {
  const currentSorts = grid.sortSettings.columns || [];
  currentSorts.push({ field: field, direction: direction as any });
  grid.sortSettings = { columns: currentSorts };
}

document.getElementById('sortAsc')?.addEventListener('click', 
  () => setSortByFreight('Ascending')
);
document.getElementById('sortDesc')?.addEventListener('click', 
  () => setSortByFreight('Descending')
);
```

## Sorting Events

Sorting raises `actionBegin` before the sort and `actionComplete` after it. Both get a `SortEventArgs` object.

- `args.requestType` is `'sorting'` for a sort action.
- `args.columnName` is the column that was sorted.
- `args.direction` is `'Ascending'` or `'Descending'`.
- Set `args.cancel = true` in `actionBegin` to stop the sort.

```ts
import { Grid, Sort, SortEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Sort);

const grid = new Grid({
  dataSource: data,
  allowSorting: true,
  actionBegin: (args: SortEventArgs) => {
    if (args.requestType === 'sorting' && args.columnName === 'OrderID') {
      args.cancel = true; // Block sorting on OrderID
    }
  },
  actionComplete: (args: SortEventArgs) => {
    if (args.requestType === 'sorting') {
      console.log('Sorted column:', args.columnName, args.direction);
    }
  }
});

grid.appendTo('#grid');
```

### Handle Sort Events

Handle `actionBegin` for work before a sort and `actionComplete` for work after it. Both check `args.requestType` first, so the code runs only for sorting.

Live docs differ: the old sample read `args.column?.field`. The live event args use `args.columnName`. Not verified against the live docs: that `args.direction` is set on these args. The `sortSettings.columns` property is in the live API and is used below.

```ts
import { Grid, Sort, Page, SortEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Sort, Page);

const grid: Grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowSorting: true,
  actionBegin: (args: SortEventArgs) => {
    if (args.requestType === 'sorting') {
      console.log('Sorting started for:', args.columnName);
      console.log('Sort columns:', grid.sortSettings.columns);
    }
  },
  actionComplete: (args: SortEventArgs) => {
    if (args.requestType === 'sorting') {
      console.log('Sort finished for:', args.columnName);
    }
  }
});

grid.appendTo('#grid');
```

## Remote Sorting

### Enable Server-Side Sorting with DataManager

```ts
import { Grid, Sort, Page } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Sort, Page);

const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', format: 'C2', width: 120 }
  ],
  allowSorting: true,
  allowPaging: true,
  pageSettings: { pageSize: 20 }
});

grid.appendTo('#grid');
```

### Server Expectations for Sorting

When a user clicks to sort, the grid sends these parameters:

```
GET /api/orders?$orderby=OrderID%20asc&$skip=0&$take=20

Response:
{
  "result": [
    { "OrderID": 10248, "CustomerID": "VINET", ... },
    ...
  ],
  "count": 830
}
```

### Multi-Column Remote Sorting

```ts
const sortSettings = {
  columns: [
    { field: 'ShipCountry', direction: 'Ascending' },
    { field: 'CustomerID', direction: 'Ascending' }
  ]
};

const grid = new Grid({
  dataSource: remoteData,
  columns: [
    { field: 'ShipCountry', headerText: 'Ship Country', width: 150 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100 }
  ],
  allowSorting: true,
  allowMultiSorting: true,
  sortSettings: sortSettings,
  allowPaging: true,
  pageSettings: { pageSize: 20 }
});

grid.appendTo('#grid');
```

### Get Current Sort State

```ts
function getCurrentSortOrder() {
  return grid.sortSettings.columns;
  // Returns: [{ field: 'OrderID', direction: 'Ascending' }]
}

// Usage
console.log(getCurrentSortOrder());
```
