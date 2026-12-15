# Status Bar in Syncfusion TypeScript Grid

The Status Bar shows live grid information. It has built-in panels for row counts, selected rows and selected cell aggregates. It also supports custom panels.

## Table of Contents

- [When to Use This Reference](#when-to-use-this-reference)
- [Enable Status Bar](#enable-status-bar)
- [Built-in Panels](#built-in-panels)
- [Aggregates Panel](#aggregates-panel)
- [Value Formatting](#value-formatting)
- [Custom Panel](#custom-panel)
- [API Summary](#api-summary)

## When to Use This Reference

Use this file when you need to:

- Show total, filtered or selected row counts under the grid.
- Show Sum, Avg, Min, Max or Count of selected cells.
- Format panel values.
- Add your own panel content.
- Read a panel at runtime.

The Status Bar updates by itself when data, filtering or selection changes.

## Enable Status Bar

Set `enableStatusBar` to `true`. Configure panels in `statusBarSettings.items`. Inject the `StatusBar` module.

```ts
import { Grid, Filter, Selection, Sort, StatusBar } from '@syncfusion/ej2-grids';
import { groceryProducts } from './datasource.ts';

Grid.Inject(Filter, Selection, Sort, StatusBar);

const grid = new Grid({
  dataSource: groceryProducts,
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  allowSorting: true,
  allowSelection: true,
  selectionSettings: { mode: 'Row', type: 'Multiple' },
  enableStatusBar: true,
  statusBarSettings: {
    items: [
      { key: 'totalRows', type: 'TotalRowCount', position: 'Left' },
      { key: 'filteredRows', type: 'FilteredRowCount', position: 'Left' },
      { key: 'filteredTotalRows', type: 'TotalAndFilteredRowCount', position: 'Right' },
      { key: 'selectedCount', type: 'SelectedRowCount', position: 'Center' }
    ]
  },
  columns: [
    { field: 'ProductID', headerText: 'Product ID', textAlign: 'Right', width: 120 },
    { field: 'ProductName', headerText: 'Product Name', width: 160 },
    { field: 'Category', headerText: 'Category', width: 140 },
    { field: 'PurchasePrice', headerText: 'Purchase Price', format: 'C2', textAlign: 'Right', width: 140 },
    { field: 'SellingPrice', headerText: 'Selling Price', format: 'C2', textAlign: 'Right', width: 140 },
    { field: 'AvailableStock', headerText: 'Available Stock', textAlign: 'Right', width: 150 }
  ]
});

grid.appendTo('#Grid');
```

```html
<div id="container">
  <div id="Grid"></div>
</div>
```

## Built-in Panels

For each item in `statusBarSettings.items`, the Grid reads `type`, `position`, `key` and `statusPanelParams`. Then it creates the panel.

| Item property | Description |
| --- | --- |
| `key` | Unique name. Used to get the panel with `getStatusPanel(key)`. |
| `type` | Panel type (see below). |
| `position` | `Left`, `Center` or `Right` section. |
| `statusPanelParams` | Panel options: `aggregateFunctions`, `valueFormatter`, `template`. |

| Panel type | Shows |
| --- | --- |
| `TotalRowCount` | Total rows in the grid. |
| `FilteredRowCount` | Rows after filtering. |
| `TotalAndFilteredRowCount` | Both total and filtered counts. |
| `SelectedRowCount` | Number of selected rows. |
| `SelectedCellAggregates` | Aggregate values for selected cells. |
| `Custom` | Your own content. |

## Aggregates Panel

`SelectedCellAggregates` shows aggregates for selected numeric cells. Turn on cell selection and select several cells. Set `statusPanelParams.aggregateFunctions` to choose aggregates such as Sum, Avg, Min, Max or Count.

```ts
import { Grid, Filter, Selection, Sort, StatusBar } from '@syncfusion/ej2-grids';
import { groceryProducts } from './datasource.ts';

Grid.Inject(Filter, Selection, Sort, StatusBar);

const grid = new Grid({
  dataSource: groceryProducts,
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  allowSorting: true,
  allowSelection: true,
  selectionSettings: { mode: 'Cell', type: 'Multiple' },
  enableStatusBar: true,
  statusBarSettings: {
    items: [
      {
        key: 'selectedAgg',
        type: 'SelectedCellAggregates',
        position: 'Right',
        statusPanelParams: { aggregateFunctions: ['Avg', 'Sum', 'Max'] }
      }
    ]
  },
  columns: [
    { field: 'ProductID', headerText: 'Product ID', textAlign: 'Right', width: 120 },
    { field: 'ProductName', headerText: 'Product Name', width: 160 },
    { field: 'Category', headerText: 'Category', width: 140 },
    { field: 'PurchasePrice', headerText: 'Purchase Price', format: 'C2', textAlign: 'Right', width: 140 },
    { field: 'SellingPrice', headerText: 'Selling Price', format: 'C2', textAlign: 'Right', width: 140 },
    { field: 'AvailableStock', headerText: 'Available Stock', textAlign: 'Right', width: 150 }
  ]
});

grid.appendTo('#Grid');
```

## Value Formatting

Use `statusPanelParams.valueFormatter` to change how values display. Examples from the docs: `1000` → `1K`, `$1,500.00`, `85.25%`. The sample formats the total row count as a locale string.

```ts
import { Grid, Filter, Selection, Sort, StatusBar } from '@syncfusion/ej2-grids';
import { groceryProducts } from './datasource.ts';

Grid.Inject(Filter, Selection, Sort, StatusBar);

const statusBarValueFormatter = (params: { value: number }): string =>
  params.value.toLocaleString();

const grid = new Grid({
  dataSource: groceryProducts,
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  allowSorting: true,
  allowSelection: true,
  selectionSettings: { mode: 'Row', type: 'Multiple' },
  enableStatusBar: true,
  statusBarSettings: {
    items: [
      {
        key: 'totalRows',
        type: 'TotalRowCount',
        position: 'Left',
        statusPanelParams: { valueFormatter: statusBarValueFormatter }
      },
      { key: 'selectedCount', type: 'SelectedRowCount', position: 'Center' }
    ]
  },
  columns: [
    { field: 'ProductID', headerText: 'Product ID', textAlign: 'Right', width: 120 },
    { field: 'ProductName', headerText: 'Product Name', width: 160 }
  ]
});

grid.appendTo('#Grid');
```

## Custom Panel

Add an item with `type: 'Custom'`. Set `statusPanelParams.template` to a function that gets the panel context and returns an `HTMLElement`.

```ts
import { Grid, Filter, Sort, StatusBar } from '@syncfusion/ej2-grids';
import { groceryProducts } from './datasource.ts';

Grid.Inject(Filter, Sort, StatusBar);

const grid = new Grid({
  dataSource: groceryProducts,
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  allowSorting: true,
  enableStatusBar: true,
  statusBarSettings: {
    items: [
      {
        key: 'custom',
        type: 'Custom',
        position: 'Right',
        statusPanelParams: {
          template: (context: { totalCount: number }): HTMLElement => {
            const panel = document.createElement('div');
            panel.textContent = 'Total Revenue: ' + context.totalCount;
            return panel;
          }
        }
      }
    ]
  },
  columns: [
    { field: 'ProductID', headerText: 'Product ID', textAlign: 'Right', width: 120 },
    { field: 'ProductName', headerText: 'Product Name', width: 160 }
  ]
});

grid.appendTo('#Grid');
```

## API Summary

| API | Description |
| --- | --- |
| `enableStatusBar` | Turns the Status Bar on. |
| `statusBarSettings.items` | List of panels. |
| `getStatusPanel(key)` | Gets a rendered panel at runtime by its `key`. |
| `StatusBar` module | Must be injected with `Grid.Inject`. |
| `Selection` module | Needed for selection-based panels (`SelectedRowCount`, `SelectedCellAggregates`). |
| `statusBarSettings.items[].key` | Name used by `getStatusPanel(key)`. |
| `statusBarSettings.items[].type` | Panel type: `TotalRowCount`, `FilteredRowCount`, `TotalAndFilteredRowCount`, `SelectedRowCount` or `SelectedCellAggregates`. |
| `statusBarSettings.items[].position` | Section: `Left`, `Center` or `Right`. |
| `statusBarSettings.items[].statusPanelParams` | Panel options. For `SelectedCellAggregates`, use `aggregateFunctions` (for example `['Avg', 'Sum', 'Max']`). |

### Status Bar Methods and Events

- Method: `getStatusPanel(key)` returns the rendered panel for a `key`.
- Events: the live Status Bar page does not document any Status Bar-specific events.
