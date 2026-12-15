---
name: state-management
description: 'State management in Syncfusion Grid: save, restore, persistence, localStorage.'
---

# State Management

## Table of Contents
- [Overview](#overview)
- [What Gets Persisted](#what-gets-persisted)
- [Save and Restore State](#save-and-restore-state)
  - [Get/Set localStorage Directly](#getset-localstorage-directly)
  - [Maintain Custom Query with Persistence](#maintain-custom-query-with-persistence)
- [Restore Initial Grid State](#restore-initial-grid-state)
  - [By Clearing localStorage](#by-clearing-localstorage)
  - [By Changing Component ID](#by-changing-component-id)
- [Restore to a Specific State Version](#restore-to-a-specific-state-version)
- [Observable Binding with State Persistence](#observable-binding-with-state-persistence)
- [Prevent Columns from Persisting](#prevent-columns-from-persisting)
- [Add a New Column to Persisted Columns](#add-a-new-column-to-persisted-columns)
- [Persist Column Template and Header Text](#persist-column-template-and-header-text)

## When to Use This Reference

- Save and restore grid state (sorting, filtering, paging)
- Implement state persistence across sessions
- Export and import grid configuration
- Handle grid state updates and synchronization
- Manage user preferences and layouts

## Overview

State management allows persisting grid configuration like column order, width, sorting, filtering, grouping, and visibility across sessions. The grid provides a persistence mechanism via the `enablePersistence` property. When set to `true`, the grid automatically saves and restores its state to the browser's `localStorage`.

```ts
import { Grid } from '@syncfusion/ej2-grids';

const grid = new Grid({
  dataSource: data,
  enablePersistence: true,
  id: 'Orders'
});

grid.appendTo('#grid');
```

> ⚠️ The `id` property is required when using `enablePersistence`. The localStorage key is formed as `"grid" + id` (e.g., `gridOrders`). Without `id`, state cannot be correctly saved or retrieved.

> ✅ `enablePersistence: true` is **mandatory** for grid state persistence.

### What Gets Persisted

| Setting | Persisted Properties |
|---|---|
| `pageSettings` | `currentPage`, `pageCount`, `pageSize`, `pageSizes`, `totalRecordsCount` |
| `groupSettings` | `columns`, `showDropArea`, `showGroupedColumn`, `enableLazyLoading`, etc. |
| `columns` | `field`, `visible`, `width`, `index`, `allowSorting`, `allowFiltering`, `isFrozen`, etc. |
| `sortSettings` | all |
| `filterSettings` | all |
| `searchSettings` | all |
| `selectedRowIndex` | last selected row only |

> ⚠️ Column `template`, `headerTemplate`, `headerText`, `formatter`, and `valueAccessor` are **not** persisted automatically — they must be handled manually.

---

## Save and Restore State

> 🔒 **Security Warning:** `localStorage` and `sessionStorage` store data **unencrypted** in the browser. **Never store sensitive data** (passwords, tokens, PII, payment info, user secrets, authentication credentials) in persisted Grid state. State persistence is safe for **UI state only** (page number, sort order, column visibility, filter selections). For sensitive configuration or user data, use secure server-side session storage instead.


Use `getPersistData()` to get the current grid state as a JSON string, and `setProperties()` to restore it.

```ts
import { Grid, Page, Sort, Filter, Group, Edit, Toolbar } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Sort, Filter, Group, Edit, Toolbar);

let gridInstance: Grid;

const data = [
  { OrderID: 10248, CustomerID: 'VINET', ShipCity: 'Reims', ShipCountry: 'France' },
  { OrderID: 10249, CustomerID: 'TOMSP', ShipCity: 'Münster', ShipCountry: 'Germany' }
];

// Save grid state to localStorage
function saveState() {
  const persistData = gridInstance.getPersistData();  // returns JSON string
  window.localStorage.setItem('gridOrders', persistData);  // key = "grid" + id
  console.log('State saved');
}

// Restore grid state from localStorage
function restoreState() {
  const value = window.localStorage.getItem('gridOrders');
  if (value) {
    const state = JSON.parse(value);
    gridInstance.setProperties(state);
    console.log('State restored');
  }
}

const grid = new Grid({
  id: 'Orders',
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
    { field: 'ShipCity', headerText: 'Ship City', width: 100 },
    { field: 'ShipCountry', headerText: 'Ship Country', width: 100 }
  ],
  allowFiltering: true,
  allowPaging: true,
  allowSorting: true,
  allowGrouping: true,
  enablePersistence: true
});

grid.appendTo('#grid');
gridInstance = grid;

// Add button listeners
document.getElementById('saveBtn')?.addEventListener('click', saveState);
document.getElementById('restoreBtn')?.addEventListener('click', restoreState);
```

### Get/Set localStorage Directly


> 🔒 **Security Warning:** `localStorage` and `sessionStorage` store data **unencrypted** in the browser. **Never store sensitive data** (passwords, tokens, PII, payment info, user secrets, authentication credentials) in persisted Grid state. State persistence is safe for **UI state only** (page number, sort order, column visibility, filter selections). For sensitive configuration or user data, use secure server-side session storage instead.


```ts
// Get the persisted grid model
const value = window.localStorage.getItem('gridOrders');  // "grid" + component id
const model = JSON.parse(value);

// Set the grid model manually
window.localStorage.setItem('gridOrders', JSON.stringify(model));
```

> ✅ `enablePersistence: true` is **mandatory** for `getItem`/`setItem`/manual approach state persistence.

### Maintain Custom Query with Persistence

When `enablePersistence` is enabled, custom query parameters are not automatically maintained after a page reload. Re-apply them in `actionBegin`:

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

let gridInstance: Grid;

const grid = new Grid({
  dataSource: data,
  enablePersistence: true,
  actionBegin: (args: any) => {
    if (gridInstance && gridInstance.query) {
      gridInstance.query.addParams('dataSource', 'data');
    }
  }
});

grid.appendTo('#grid');
gridInstance = grid;
```

---

## Restore Initial Grid State



### By Clearing localStorage

> 🔒 **Security Warning:** `localStorage` and `sessionStorage` store data **unencrypted** in the browser. **Never store sensitive data** (passwords, tokens, PII, payment info, user secrets, authentication credentials) in persisted Grid state. State persistence is safe for **UI state only** (page number, sort order, column visibility, filter selections). For sensitive configuration or user data, use secure server-side session storage instead.

```ts
function restoreToInitial() {
  gridInstance.enablePersistence = false;
  window.localStorage.setItem('gridGrid', '');  // "grid" + component id
  gridInstance.destroy();
  location.reload();
}
```

### By Changing Component ID

Changing the component's `id` makes the grid use a new storage key. The grid then starts with default settings. The live sample sets `element` in the constructor, changes the id on click, and reloads the page:

```ts
let gridId = 'OrderDetails';

let grid: Grid = new Grid({
  dataSource: data,
  allowPaging: true,
  allowFiltering: true,
  enablePersistence: true,
  element: gridId,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 150 }
  ]
});
grid.appendTo('#Grid');

function restoreToInitial() {
  gridId = 'OrderDetails' + Math.floor(Math.random() * 10);
  grid.element.id = gridId;
  location.reload();
}
```

---

## Restore to a Specific State Version

Version-based persistence keeps several saved states for one grid. Each state has its own version name.

1. Import `enableVersionBasedPersistence` from `@syncfusion/ej2-base` and call it with `true`.
2. Set `enablePersistence: true` and an initial `ej2StatePersistenceVersion` on the grid.
3. On a button click, set `grid.ej2StatePersistenceVersion` to the target version.
4. If a saved state exists for that version, call `setProperties` with it. If not, save the current state with `getPersistData()`.

Shortened from the live sample:

```ts
import { Grid, Filter, Page, Group, Sort, Reorder } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';
import { enableVersionBasedPersistence } from '@syncfusion/ej2-base';

Grid.Inject(Filter, Page, Group, Sort, Reorder);
enableVersionBasedPersistence(true);

let grid: Grid = new Grid({
  dataSource: data,
  allowPaging: true,
  allowFiltering: true,
  allowSorting: true,
  allowReordering: true,
  allowGrouping: true,
  enablePersistence: true,
  ej2StatePersistenceVersion: 'v.0',
  height: 315,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
    { field: 'ShipCity', headerText: 'Ship City', width: 150 },
    { field: 'ShipName', headerText: 'Ship Name', width: 150 }
  ]
});
grid.appendTo('#Grid');

function clickHandler(version: string) {
  grid.ej2StatePersistenceVersion = version;
  let persistedGridSettings = window.localStorage.getItem('gridOrderDetails' + grid.ej2StatePersistenceVersion);
  if (persistedGridSettings) {
    grid.setProperties(JSON.parse(persistedGridSettings));
  } else {
    let gridData = grid.getPersistData();
    window.localStorage.setItem('gridOrderDetails' + grid.ej2StatePersistenceVersion, gridData);
  }
}
// Call clickHandler('v.1'), clickHandler('v.2'), or clickHandler('v.3') from three buttons.
```

The storage key is the grid name, the grid id, and the version. For example, `gridOrderDetailsv.1`.

## Observable Binding with State Persistence

Use this pattern when the grid binds to an observable or async data source, such as a web service. The initial query is not sent to the service on its own. Your code must send it.

The steps are:

1. In the `created` event, get the query with `grid.getDataModule().generateQuery()`.
2. Convert the query to a state object with `getStateEventArgument(query)`.
3. Send the state to your service. Use the `dataStateChange` event for later changes.

The live sample uses an OData Northwind service. The service code is in a separate file (`order-service.ts`). It builds the `$skip`, `$top`, `$orderby`, and `$filter` parts from the state.

Shortened from the live sample:

```ts
import { Grid, Page, Sort, Filter, Group, DataStateChangeEventArgs, getStateEventArgument } from '@syncfusion/ej2-grids';
import { getData } from './order-service.ts';

Grid.Inject(Page, Sort, Filter, Group);

let grid: Grid = new Grid({
    height: '100%',
    enablePersistence: true,
    allowPaging: true,
    pageSettings: { pageSize: 12, currentPage: 2 },
    allowSorting: true,
    sortSettings: {
      columns: [{ field: 'OrderID', direction: 'Descending' }]
    },
    allowFiltering: true,
    allowGrouping: true,
    groupSettings: { columns: ['ShipCity'] },
    columns: [
      { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 130 },
      { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
      { field: 'ShipName', headerText: 'Ship Name', width: 200 },
      { field: 'ShipCity', headerText: 'Ship City', width: 150 }
    ],
    created: created,
    dataStateChange: dataStateChange
});
grid.appendTo('#Grid');

function created() {
  const query = grid.getDataModule().generateQuery();  // Initial query from the data module
  const state = getStateEventArgument(query);           // Current state from the query
  dataStateChange(state);                               // Send the state to the service
}

function dataStateChange(state: DataStateChangeEventArgs) {
  getData(state).then((data) => (grid.dataSource = data));
}
```

The `getData` function in `order-service.ts` returns `{ result, count }`. The `count` value must come from the server total (for example, `@odata.count`).

## Prevent Columns from Persisting

With `enablePersistence`, the Grid saves `columns` along with paging, sorting, filtering, and grouping. To stop columns from being saved, override the `addOnPersist` method in the `dataBound` event. Remove `"columns"` from the key list.

Shortened from the live sample:

```ts
import { Grid, Page, Column } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Page);

let grid: Grid = new Grid({
    dataSource: data,
    allowPaging: true,
    enablePersistence: true,
    height: 230,
    columns: [
      { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
      { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
      { field: 'ShipCity', headerText: 'Ship City', width: 150 },
      { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ],
    dataBound: () => {
      let cloned = grid.addOnPersist;
      grid.addOnPersist = function (key: any) {
        key = key.filter((item: string) => item !== 'columns');
        return cloned.call(grid, key);
      };
    }
});
grid.appendTo('#Grid');
```

---

## Add a New Column to Persisted Columns

When `enablePersistence` is on, the saved column list is used on the next load. To add a column later, push it to `grid.columns`, then call `refreshColumns()`.

Shortened from the live sample:

```ts
import { Grid, Page, Column } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';
import { Button } from '@syncfusion/ej2-buttons';

Grid.Inject(Page);

let grid: Grid = new Grid({
    dataSource: data,
    allowPaging: true,
    enablePersistence: true,
    height: 230,
    columns: [
      { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
      { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
      { field: 'ShipCity', headerText: 'Ship City', width: 150 },
      { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ]
});
grid.appendTo('#Grid');

let addButton: Button = new Button();
addButton.appendTo('#add');
(document.getElementById('add') as HTMLElement).addEventListener('click', () => {
    let obj = { field: 'Freight', headerText: 'Freight', width: 120 };
    (grid.columns as Column[]).push(obj as Column);
    grid.refreshColumns();
});
```

Do not add new columns only in the constructor if you want them saved with the existing list. Add them with the steps above.

## Persist Column Template and Header Text

> 🔒 **Security Warning:** `localStorage` and `sessionStorage` store data **unencrypted** in the browser. **Never store sensitive data** (passwords, tokens, PII, payment info, user secrets, authentication credentials) in persisted Grid state. State persistence is safe for **UI state only** (page number, sort order, column visibility, filter selections). For sensitive configuration or user data, use secure server-side session storage instead.

By default, `template`, `headerTemplate`, `headerText`, `formatter`, and `valueAccessor` are not persisted. To persist them, clone columns manually alongside `getPersistData()`:

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

let gridInstance: Grid;

const data = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
];

const grid = new Grid({
  id: 'Orders',
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    {
      field: 'Freight',
      headerText: 'Freight',
      width: 120,
      template: (props: any) => {
        return `$${props.Freight.toFixed(2)}`;
      },
      headerTemplate: () => {
        return '<span>Freight ($)</span>';
      }
    }
  ],
  allowPaging: true,
  enablePersistence: true
});

grid.appendTo('#grid');
gridInstance = grid;

// Save with custom column properties
function saveWithTemplates() {
  const persistedSettings = JSON.parse(gridInstance.getPersistData());
  const gridColumns = gridInstance.getColumns();

  persistedSettings.columns.forEach((persistedColumn: any) => {
    const column = gridColumns.find((col: any) => col.field === persistedColumn.field);
    if (column) {
      persistedColumn.headerText = column.headerText;
      persistedColumn.template = column.template;
      persistedColumn.headerTemplate = column.headerTemplate;
    }
  });

  window.localStorage.setItem('gridOrders', JSON.stringify(persistedSettings));
  gridInstance.setProperties(persistedSettings);
  console.log('State with templates saved');
}

// Restore with custom column properties
function restoreWithTemplates() {
  const savedSettings = window.localStorage.getItem('gridOrders');
  if (savedSettings) {
    gridInstance.setProperties(JSON.parse(savedSettings));
    console.log('State with templates restored');
  }
}

document.getElementById('saveBtn')?.addEventListener('click', saveWithTemplates);
document.getElementById('restoreBtn')?.addEventListener('click', restoreWithTemplates);
```

