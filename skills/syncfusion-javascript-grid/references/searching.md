---
name: searching
description: 'Search functionality in Syncfusion Grid: enable, configuration, operators.'
---

# Searching

## Table of Contents
- [Enable Searching](#enable-searching)
- [Search Configuration](#search-configuration)
- [Multi-Column Search](#multi-column-search)
- [Search Modes](#search-modes)
- [Search Based on Column Formatting](#search-based-on-column-formatting)
- [Search Methods](#search-methods)

## When to Use This Reference

- Implement global grid search and filter functionality
- Search specific columns or entire dataset
- Configure search behavior and case sensitivity
- Handle search input and result highlighting
- Combine searching with other grid features

## Enable Searching

### Basic Search

```ts
import { Grid, Search, Toolbar, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Search, Toolbar, Page);

const data = [
  { OrderID: 10248, CustomerName: 'VINET', City: 'Reims', Freight: 32.38 },
  { OrderID: 10249, CustomerName: 'TOMSP', City: 'München', Freight: 11.61 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'City', headerText: 'City', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  toolbar: ['Search'],
  allowPaging: true
});

grid.appendTo('#grid');
```

## Search Configuration

### Search Settings

```ts
import { Grid, Search, Toolbar, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Search, Toolbar, Page);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, allowSearching: true },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150, allowSearching: true },
    { field: 'City', headerText: 'City', width: 150, allowSearching: false }
  ],
  toolbar: ['Search'],
  searchSettings: {
    key: '',
    operator: 'contains',
    fields: ['OrderID', 'CustomerName', 'City'],
    ignoreCase: true
  }
});

grid.appendTo('#grid');
```

### Search Operators

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['Search'],
  searchSettings: {
    key: 'VI',
    operator: 'startswith',  // 'contains', 'startswith', 'endswith', 'equal'
    ignoreCase: true
  }
});

grid.appendTo('#grid');
```

## Multi-Column Search

### Search Across Multiple Columns

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, allowSearching: true },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150, allowSearching: true },
    { field: 'City', headerText: 'City', width: 150, allowSearching: true }
  ],
  toolbar: ['Search'],
  searchSettings: {
    fields: ['OrderID', 'CustomerName', 'City'],
    operator: 'contains'
  }
});

grid.appendTo('#grid');
```

## Search Modes

Search modes control when the grid runs a search.

- **Default** (`searchSettings.mode: 'Default'`): the search runs only when the user presses Enter or clicks the search button.
- **Immediate** (`searchSettings.mode: 'Immediate'`): the search runs while the user types. `searchSettings.immediateModeDelay` sets the wait in milliseconds before it runs.

| Property | Accepted values | Behavior |
|----------|-----------------|----------|
| `searchSettings.mode` | `Default`, `Immediate` | Search waits for Enter, or runs while typing. |
| `searchSettings.immediateModeDelay` | Number (ms) | Delay before the search runs in Immediate mode. |

```ts
import { Grid, Search, Toolbar } from '@syncfusion/ej2-grids';

Grid.Inject(Search, Toolbar);

const grid = new Grid({
  dataSource: data,
  toolbar: ['Search'],
  searchSettings: { mode: 'Immediate', immediateModeDelay: 1500 },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 150 }
  ]
});
grid.appendTo('#Grid');
```

The docs example switches the mode at runtime with a dropdown. Choosing Immediate sets `searchSettings.mode` to `Immediate` with a 1500 ms delay. Choosing Default sets it back to `Default`.

Source: Syncfusion docs, Grid searching page, "Search Modes" section. The code above is a shortened version and has not been run.

## Search Based on Column Formatting

By default, search checks the raw value of each cell. To search what the user sees (the formatted value), use `grid.valueFormatterService.fromView` inside the `actionBegin` event. For each column, the code turns the search text into a raw value. It then adds a `contains` predicate for that column, joined with `or`. The docs run this with a short delay and cancel the default search.

```ts
import { Grid, Search, Toolbar, SearchEventArgs } from '@syncfusion/ej2-grids';
import { Predicate, Query } from '@syncfusion/ej2-data';

Grid.Inject(Search, Toolbar);

let grid: Grid = new Grid({
    dataSource: data,
    toolbar: ['Search'],
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
        { field: 'Freight', headerText: 'Freight', textAlign: 'Right', format: 'C2', width: 80 },
        { field: 'OrderDate', headerText: 'Order Date', textAlign: 'Right', format: 'yMd', width: 100 }
    ],
    actionBegin: function (args: SearchEventArgs) {
        if (args.requestType == 'searching') {
            args.cancel = true;
            setTimeout(() => {
                let columns = grid.getColumns();
                let predicate = null;
                for (let i = 0; i < columns.length; i++) {
                    let val = grid.valueFormatterService.fromView(
                        args.searchString,
                        columns[i].getParser(),
                        columns[i].type
                    );
                    if (val) {
                        if (predicate == null) {
                            predicate = new Predicate(columns[i].field, 'contains', val, true, true);
                        } else {
                            predicate = predicate.or(columns[i].field, 'contains', val, true, true);
                        }
                    }
                }
                grid.query = new Query().where(predicate);
            }, 200);
        }
    }
});
grid.appendTo('#Grid');
```

The docs also set `keyPressed` to clear the search when Enter is pressed on an empty box. That code is left out here. The sample is shortened and has not been run.

Source: Syncfusion docs, Grid searching page, "Perform search based on column formatting" section.

## Search Methods

### Programmatic Search

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  allowPaging: true
});

grid.appendTo('#grid');

// Search programmatically
grid.search('VINET');

// Search with operator
grid.search('100', 'startswith', 'OrderID', 'equal');
```

### Clear Search

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['Search', {
    text: 'Clear',
    tooltipText: 'Clear Search',
    id: 'grid_search_clear'
  }],
  toolbarClick: (args: any) => {
    if (args.item.id === 'grid_search_clear') {
      grid.search('');
    }
  }
});

grid.appendTo('#grid');
```

### Get Search Details

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  searchSettings: {
    key: 'VI'
  }
});

grid.appendTo('#grid');

// Get current search key
console.log('Search key:', grid.searchSettings.key);

// Get search results count
const filteredRecords = grid.currentViewData.length;
console.log('Filtered records:', filteredRecords);
```

