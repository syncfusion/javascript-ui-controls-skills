# Tool Panel in Syncfusion TypeScript Grid

The Tool Panel is a side bar. It gives quick access to column management, filtering, editing and custom content. Each panel opens from a button on the side bar.

## Table of Contents

- [When to Use This Reference](#when-to-use-this-reference)
- [Enable the Tool Panel](#enable-the-tool-panel)
- [Columns and Filters Panel](#columns-and-filters-panel)
- [Edit Panel](#edit-panel)
- [Custom Panel](#custom-panel)
- [API Summary](#api-summary)
- [Common Pitfalls](#common-pitfalls)

## When to Use This Reference

Use this file when you need to:

- Let users show or hide columns from a side bar.
- Filter columns from a side bar.
- Reorder columns, group rows or add aggregates by drag and drop.
- Edit several selected rows at once.
- Add your own side bar content.

## Enable the Tool Panel

Set `enableToolPanel` to `true`. Choose panels in `toolPanelSettings.toolPanels`. Built-in panels are `Columns`, `Filters` and `Edit`. A `Custom` panel uses the `template` property.

Inject the `SideBar` module plus the modules each panel needs:

| Panel | Required modules |
| --- | --- |
| `Columns` | `SideBar`, `ColumnChooser` (add `Reorder` for reordering, `Group` and `Aggregate` for the row group and values drop areas) |
| `Filters` | `SideBar`, `Filter` |
| `Edit` | `SideBar`, `Edit`, `Selection` |
| `Custom` | `SideBar` |

Each `toolPanels` item is a type name (for example `'Columns'`) or an object. For built-in panels only `type` is required. `id` and `headerText` are optional. A `Custom` panel needs `template`.

| Property | Description |
| --- | --- |
| `toolPanels` | Panels in the side bar, in order. |
| `position` | `Left` or `Right`. |
| `type` | `Push` opens beside the Grid and shrinks its content. `Over` opens on top without resizing. |
| `width` | Side bar width in pixels. |

## Columns and Filters Panel

- **Columns** lists columns with checkboxes. Clear a box to hide a column. Select it to show it.
- **Filters** lists every filterable column. Expand a column, set the filter and apply it.

Add `Columns` and `Filters` to `toolPanels`. Set `allowFiltering` to `true`. Inject `ColumnChooser` and `Filter`.

### Reorder columns

Set `allowReordering` to `true` on the Grid and in `columnChooserSettings`. Inject `Reorder`. A drag handle appears next to each column. Drag to change its position.

### Group and aggregate by drag and drop

Inject `Group` and `Aggregate` and set `allowGrouping` to `true`. The Columns panel then shows two drop areas:

- **Row Groups**: drag a column here to group by it. Remove it to ungroup.
- **Values**: drag a column here to add an aggregate. Pick the type (for example Sum or Average) from the item menu.

```ts
import { Grid, Filter, Reorder, ColumnChooser, Group, Aggregate, SideBar } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Filter, Reorder, ColumnChooser, Group, Aggregate, SideBar);

let grid: Grid = new Grid({
    dataSource: data,
    height: 320,
    enableToolPanel: true,
    toolPanelSettings: {
        position: 'Right',
        width: 300,
        toolPanels: [
            'Columns',
            'Filters'
        ]
    },
    allowFiltering: true,
    allowGrouping: true,
    allowReordering: true,
    columnChooserSettings: { allowReordering: true },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', width: 140, textAlign: 'Right' },
        { field: 'CustomerID', headerText: 'Customer ID', width: 140 },
        { field: 'ShipCity', headerText: 'Ship City', width: 140 },
        { field: 'ShipCountry', headerText: 'Ship Country', width: 140 },
        { field: 'Freight', headerText: 'Freight', width: 140, textAlign: 'Right', format: 'C2' }
    ]
});
grid.appendTo('#Grid');
```

Sample data shape:

```ts
export let data: Object[] = [
    { "OrderID": 10248, "CustomerID": "VINET", "ShipCity": "Reims", "ShipCountry": "France", "Freight": 32.38 },
    { "OrderID": 10249, "CustomerID": "TOMSP", "ShipCity": "Munster", "ShipCountry": "Germany", "Freight": 11.61 },
    { "OrderID": 10250, "CustomerID": "HANAR", "ShipCity": "Rio de Janeiro", "ShipCountry": "Brazil", "Freight": 65.83 }
];
```

```html
<div id="container">
  <div id="Grid"></div>
</div>
```

## Edit Panel

The Edit panel updates selected records. Select one or more rows and change a value in the panel. It applies to all selected rows.

To use it:

1. Set `editSettings.allowEditing` to `true`.
2. Set `isPrimaryKey` on a column.
3. Set `selectionSettings.type` to `Multiple`.
4. Add `Edit` to `toolPanels`.
5. Inject `Edit` and `Selection`.

```ts
import { Grid, Edit, Selection, ColumnChooser, SideBar } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Edit, Selection, ColumnChooser, SideBar);

let grid: Grid = new Grid({
    dataSource: data,
    height: 320,
    enableToolPanel: true,
    toolPanelSettings: {
        position: 'Right',
        width: 300,
        toolPanels: [
            'Edit',
            'Columns'
        ]
    },
    editSettings: { allowEditing: true, mode: 'Normal' },
    selectionSettings: { type: 'Multiple' },
    columns: [
        { field: 'EmployeeID', headerText: 'Employee ID', width: 140, textAlign: 'Right', isPrimaryKey: true },
        { field: 'Name', headerText: 'Name', width: 140 },
        { field: 'Title', headerText: 'Title', width: 140 },
        { field: 'Country', headerText: 'Country', width: 140 },
        { field: 'Salary', headerText: 'Salary', width: 140, textAlign: 'Right', format: 'C0' }
    ]
});
grid.appendTo('#Grid');
```

## Custom Panel

Add an object with `type: 'Custom'` and a `template`. `id` and `headerText` are optional. The template here is a selector for a script element.

```ts
import { Grid, ColumnChooser, SideBar } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(ColumnChooser, SideBar);

let grid: Grid = new Grid({
    dataSource: data,
    height: 320,
    enableToolPanel: true,
    toolPanelSettings: {
        position: 'Left',
        width: 300,
        toolPanels: [
            'Columns',
            {
                type: 'Custom',
                template: '#customPanelTemplate'
            }
        ]
    },
    columns: [
        { field: 'ProductID', headerText: 'Product ID', width: 140, textAlign: 'Right' },
        { field: 'ProductName', headerText: 'Product Name', width: 140 },
        { field: 'Category', headerText: 'Category', width: 140 },
        { field: 'UnitPrice', headerText: 'Unit Price', width: 140, textAlign: 'Right', format: 'C2' },
        { field: 'UnitsInStock', headerText: 'Units In Stock', width: 140, textAlign: 'Right' }
    ]
});
grid.appendTo('#Grid');
```

```html
<div id="container">
  <div id="Grid"></div>
</div>
<script id="customPanelTemplate" type="text/x-template"><div class="custom-panel"><h4>Product Summary</h4><p>Total products: 8</p><p>Select a row to review the product here.</p></div></script>
```

For all members, see the [Grid API reference](https://ej2.syncfusion.com/documentation/api/grid).

## API Summary

### Modules

| Module | When to inject |
|---|---|
| `SideBar` | Always, for any tool panel. |
| `ColumnChooser` | Columns panel. |
| `Reorder` | Column reordering in the Columns panel. |
| `Group`, `Aggregate` | Row Groups and Values drop areas in the Columns panel. |
| `Filter` | Filters panel, and `allowFiltering`. |
| `Edit`, `Selection` | Edit panel. |

```ts
Grid.Inject(SideBar, ColumnChooser, Filter, Reorder, Group, Aggregate);
```

### Properties

| Property | Description |
|---|---|
| `enableToolPanel` | Turns the tool panel on. |
| `toolPanelSettings.toolPanels` | Panels to show, in order: `'Columns'`, `'Filters'`, `'Edit'` or `'Custom'`. |
| `toolPanelSettings.position` | `Left` or `Right`. |
| `toolPanelSettings.type` | `Push` shrinks the Grid. `Over` opens on top of the Grid. |
| `toolPanelSettings.width` | Width in pixels. |
| `toolPanelSettings.template` | Content for the `Custom` panel. |
| `columnChooserSettings.allowReordering` | Drag handles in the Columns panel. |

### Methods and Events

- Methods: the live Tool Panel page does not document any Tool Panel-specific methods.
- Events: the live Tool Panel page does not document any Tool Panel-specific events.

## Common Pitfalls

- Forgetting the `SideBar` module. It is always required.
- Missing the extra modules for a panel (see the table above).
- Edit panel without `isPrimaryKey` or `selectionSettings.type: 'Multiple'`.
- Drop areas for Row Groups and Values only show when `Group` and `Aggregate` are injected and `allowGrouping` is `true`.
