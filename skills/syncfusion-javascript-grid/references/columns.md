# Columns in JavaScript Grid

## Table of Contents
- [Column Definition](#column-definition)
- [Column Types](#column-types)
- [Column Width](#column-width)
- [Column Rendering and Data Binding](#column-rendering-and-data-binding)
- [Column Templates](#column-templates)
- [Column Customization](#column-customization)
  - [Column Chooser Modes](#column-chooser-modes)
- [Advanced Column Features](#advanced-column-features)
- [Additional Column Notes](#additional-column-notes)

## When to Use This Reference

- Define and configure grid column structure
- Set column data types and formatting options
- Create custom column templates and headers
- Control column width, visibility, and resizing behavior
- Configure column-specific features like sorting and filtering

## Column Definition

Columns are defined using column objects within the `columns` property. Each column maps to a field in your data source.

### Basic Column Setup

```ts
import { Grid } from '@syncfusion/ej2-grids';

const data = [
  { OrderID: 10248, CustomerID: 'VINET', OrderDate: new Date(1996, 6, 4), Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', OrderDate: new Date(1996, 6, 5), Freight: 11.61 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date', format: 'yMd' },
    { field: 'Freight', headerText: 'Freight', width: 120, type: 'number', format: 'C2' }
  ]
});

grid.appendTo('#grid');
```

### Key Properties

| Property | Type | Purpose | Example |
|----------|------|---------|---------|
| `field` | string | Maps to data source field (required) | `field: 'OrderID'` |
| `headerText` | string | Column header label | `headerText: 'Order ID'` |
| `width` | string \| number | Column width | `width: 100` or `width: '20%'` |
| `type` | string | Data type for formatting | `type: 'date'` |
| `format` | string | Number/date format | `format: 'C2'` |
| `textAlign` | string | Text alignment | `textAlign: 'Right'` |
| `allowSorting` | boolean | Enable sorting | `allowSorting: true` |
| `allowFiltering` | boolean | Enable filtering | `allowFiltering: true` |
| `isPrimaryKey` | boolean | Mark as primary key | `isPrimaryKey: true` |
| `visible` | boolean | Show/hide column | `visible: true` |
| `allowGrouping` | boolean | Enable grouping | `allowGrouping: true` |

## Column Rendering and Data Binding

### Auto-Generated Columns

If `columns` is empty or not set, the grid makes one column for each field in `dataSource`. The column type comes from the first record. For large data, set the columns yourself. This avoids slow rendering.

```ts
const grid = new Grid({ dataSource: data });
grid.appendTo('#grid');
```

With editing on, set the key column in code with `isPrimaryKey: true`. For an auto-generated column, get it with `getColumnByField`, then set the property.

To set `type`, `format`, or `width` on auto-generated columns, use the `dataBound` event. Shortened sample: the live page sets width, date type, and format this way.

### valueAccessor

`valueAccessor` builds the displayed value. It is called with three arguments: `field`, `data` (the row record), and `column`.

```ts
function currencyFormatter(field: string, data: Object, column: Object): string {
  return '€' + data['Freight'];
}

columns: [
  { field: 'Freight', headerText: 'Freight', width: 80, valueAccessor: currencyFormatter }
]
```

Use `valueAccessor` for expression columns too. Heavy logic in it can slow large grids. Turn on virtualization when you use it on many rows.

### Complex Field Binding

Use a dot in `field` to bind nested objects, such as `'Employee.FirstName'`. With remote data, add the `expand` query to the grid `query` so the nested data loads.

## Column Types

### String Type

Text values (default):

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'CustomerName', headerText: 'Customer Name', type: 'string', width: 150 }
  ]
});

grid.appendTo('#grid');
```

### Number Type

Numeric values:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'Freight', headerText: 'Freight', type: 'number', format: 'C2', width: 100 },
    { field: 'Quantity', headerText: 'Quantity', type: 'number', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Date Type

Date values:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderDate', headerText: 'Order Date', type: 'date', format: 'yMd', width: 130 }
  ]
});

grid.appendTo('#grid');
```

### DateTime Type

Date and time values:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderDate', headerText: 'Order Date', type: 'datetime', format: 'yMd H:mm', width: 160 }
  ]
});

grid.appendTo('#grid');
```

### Boolean Type

True/false values:

```ts
const data = [
  { OrderID: 10248, IsShipped: true },
  { OrderID: 10249, IsShipped: false }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'IsShipped', headerText: 'Shipped', type: 'boolean', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Checkbox Type

Selection checkboxes:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { type: 'checkbox', width: 50 },
    { field: 'OrderID', headerText: 'Order ID', width: 100 }
  ]
});

grid.appendTo('#grid');
```

## Column Width

### Fixed Width

Fixed width in pixels:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ]
});

grid.appendTo('#grid');
```

### Percentage Width

Responsive width as percentage:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: '20%' },
    { field: 'CustomerName', headerText: 'Customer Name', width: '30%' },
    { field: 'Freight', headerText: 'Freight', width: '25%' },
    { field: 'ShipCity', headerText: 'Ship City', width: '25%' }
  ]
});

grid.appendTo('#grid');
```

### Auto Width

Automatically sized based on content:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 'auto' },
    { field: 'CustomerName', headerText: 'Customer Name', width: 'auto' }
  ]
});

grid.appendTo('#grid');
```

### Allow Column Resizing

Allow users to resize columns:

```ts
import { Grid, Resize } from '@syncfusion/ej2-grids';

Grid.Inject(Resize);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, allowResizing: true },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150, allowResizing: true }
  ],
  allowResizing: true
});

grid.appendTo('#grid');
```

### Min and Max Width

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, minWidth: 50, maxWidth: 200 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150, minWidth: 100, maxWidth: 300 }
  ]
});

grid.appendTo('#grid');
```

`minWidth` and `maxWidth` apply only when the user resizes a column. They are not used when the browser window is resized. A value set in these properties wins over a user resize that goes outside the range.

### Resize Modes

`resizeSettings.mode` sets how resizing fits the grid width. It takes `Normal` or `Auto`.

- `Normal`: columns keep their widths. Extra space stays to the right of the last column. Wider columns cause a horizontal scrollbar.
- `Auto`: columns grow or shrink to fill the grid width.

```ts
import { Grid, Resize, ResizeMode, ResizeSettingsModel } from '@syncfusion/ej2-grids';

Grid.Inject(Resize);

const grid = new Grid({ dataSource: data, allowResizing: true, columns: [/* ... */] });
grid.appendTo('#grid');

// Change the mode at runtime, as the live sample does with a DropDownList
(grid.resizeSettings as ResizeSettingsModel).mode = 'Auto' as ResizeMode;
```

When `autoFit` is `true`, the grid adjusts widths to the content. In `Normal` mode it keeps any leftover space. In `Auto` mode it ignores leftover space. To auto-fit from the UI, use the `AutoFit` and `AutoFitAll` column menu items. See [Column Menu](#column-menu).

### Resize Events

- `resizeStart` fires when a resize starts. Set `args.cancel = true` to stop the resize.
- `resizing` fires many times during one resize. Keep the code in it light.
- `resizeStop` fires when the resize ends.

```ts
const grid = new Grid({
  dataSource: data,
  allowResizing: true,
  resizeStart: (args: ResizeArgs) => {
    if (args.column.field === 'OrderID') {
      args.cancel = true; // OrderID cannot be resized
    }
  },
  resizeStop: (args: ResizeArgs) => {
    console.log('New width for', args.column.field);
  }
});
```

Shortened sample: the grid is set up with `ResizeArgs` imported from `@syncfusion/ej2-grids`, and the live page also adds a CSS class in `resizeStop`.

Use `allowResizing: false` on one column to block its resize. Use `allowResizing: false` on a stacked header column to block resizing for that group.

### Resize Columns from Code

Change the column `width`, then call `refreshColumns()`:

```ts
grid.getColumnByField('Freight').width = 150;
grid.refreshColumns();
```

### Keyboard Resizing

When a resize handle has focus, the keys change the width. The step size comes from `resizeSettings.resizeStep`. The live page says Alt + → decreases the width and Alt + ← increases it. This looks reversed from what most users expect, so test it before you document it for users.

### Auto-Fit Columns

Use the `autoFitColumns` method to change the column width so the content shows without wrapping. The method ignores hidden columns. Inject the `Resize` module first. Call the method with no argument to fit all columns, or pass field names to fit only some of them.

```ts
import { Grid, Resize } from '@syncfusion/ej2-grids';

Grid.Inject(Resize);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID' },
    { field: 'CustomerName', headerText: 'Customer Name' },
    { field: 'Amount', headerText: 'Amount', type: 'number' }
  ]
});

grid.appendTo('#grid');

// Auto-fit after render
grid.autoFitColumns();
```

To fit columns at first render, call the method in the `dataBound` event, for example `dataBound: () => grid.autoFitColumns(['CustomerName'])`.

## Column Templates

### Cell Template

Customize cell content with HTML:

```ts
import { Grid } from '@syncfusion/ej2-grids';

const data = [
  { OrderID: 10248, CustomerName: 'VINET', Status: 'Shipped' },
  { OrderID: 10249, CustomerName: 'TOMSP', Status: 'Pending' }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    {
      field: 'Status',
      headerText: 'Status',
      template: '<span class="badge ${Status === "Shipped" ? "success" : "warning"}">${Status}</span>',
      width: 130
    }
  ]
});

grid.appendTo('#grid');
```

### Header Template

Customize header appearance:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    {
      field: 'Amount',
      headerTemplate: '<div><span>Amount</span><br/><span style="font-size:12px">(USD)</span></div>',
      width: 120,
      type: 'number'
    },
    {
      field: 'CustomerName',
      headerTemplate: '<div style="text-align:center"><i class="icon-user"></i><br/>Customer</div>',
      width: 150
    }
  ]
});

grid.appendTo('#grid');
```

### Edit Template

Custom editor for inline editing:

```ts
import { Grid, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Edit);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    {
      field: 'Status',
      headerText: 'Status',
      editTemplate: '<select id="status"><option>Pending</option><option>Shipped</option></select>',
      template: '${Status}',
      width: 130
    }
  ],
  editSettings: { mode: 'Dialog', allowEditing: true }
});

grid.appendTo('#grid');
```

### Template Notes

- Template columns are meant for custom content. They may not support sorting, filtering, or editing. Set `field` on the column to allow grid actions.
- Aria labels are added to template cells. To save rendering time when you do not need screen reader support, set `templateOptions: { enableAriaLabel: false }` on the column. Set it to `true` to keep them.

```ts
{ field: 'FirstName', headerText: 'First Name', template: '#columnTemplate', templateOptions: { enableAriaLabel: false }, width: 100 }
```

## Column Customization

### Column Reordering

Allow users to reorder columns via drag-and-drop:

```ts
import { Grid, Reorder } from '@syncfusion/ej2-grids';

Grid.Inject(Reorder);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, allowReordering: true },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150, allowReordering: true },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date', allowReordering: true },
    { field: 'Freight', headerText: 'Freight', width: 120, allowReordering: true }
  ],
  allowReordering: true
});

grid.appendTo('#grid');
```

### Programmatic Column Reordering

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date' },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ]
});

grid.appendTo('#grid');

// Move the OrderID column to the position of the Freight column
grid.reorderColumns('OrderID', 'Freight');
```

`allowReordering` must be `true` on the grid before you reorder from code.

- `reorderColumnByIndex(fromIndex, toIndex)` moves a column from one index to another.
- `reorderColumnByTargetIndex(fieldName, toIndex)` moves one column, or an array of fields, to a target index. Example: `grid.reorderColumnByTargetIndex(['OrderID', 'CustomerID'], 3);`
- `reorderColumns(fromFName, toFName)` moves one field, or an array of fields, by field name. Example: `grid.reorderColumns(['ShipCity', 'ShipRegion', 'ShipName'], 'OrderID');`
- `reorderColumnByModel(fromColumn, toColumn)` moves a column object before `toColumn`. Use it for stacked headers, because it works with child columns too. Example: `grid.reorderColumnByModel(grid.columns[3] as Column, grid.columns[1] as Column);`

### Reorder Events

- `columnDragStart` fires when a header drag starts.
- `columnDrag` fires while the header is dragged.
- `columnDrop` fires when the header is dropped on the target column.

When columns move, the column data order changes too. Update any code that depends on column order.

### Column Chooser

Allow users to show/hide columns dynamically:

```ts
import { Grid, ColumnChooser, Toolbar } from '@syncfusion/ej2-grids';

Grid.Inject(ColumnChooser, Toolbar);

const grid = new Grid({
  dataSource: data,
  showColumnChooser: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date' },
    { field: 'Freight', headerText: 'Freight', width: 120 },
    { field: 'ShipCity', headerText: 'Ship City', width: 150 }
  ],
  toolbar: ['ColumnChooser'],
  allowPaging: true
});

grid.appendTo('#grid');
```

#### Column Chooser Modes

The older text described a Default mode and an Immediate mode for the column chooser. Live docs differ: the column chooser docs do not describe these modes. The `columnChooserSettings` options in the live docs are `operator`, `ignoreAccent`, `enableSearching`, `headerTemplate`, `template`, `footerTemplate` and `renderCustomColumnChooser`. The `Immediate` mode and `immediateModeDelay` default found in the API reference belong to `filterSettings`, not to the column chooser.

Not verified against the live docs: `columnChooserSettings.mode` and `immediateModeDelay`. Do not use them for the column chooser. For a working sample, see Column Chooser Options above.

#### Column Chooser Options

These options are set in `columnChooserSettings`. The column chooser page does not describe a Default or Immediate mode. The `Default` and `Immediate` modes belong to the search settings, not the column chooser.

- `operator: 'contains'` changes the search from "startswith" to "contains".
- `ignoreAccent: true` makes the search match accented characters.
- `enableSearching: false` hides the search box.
- `headerTemplate`, `template`, `footerTemplate`, and `renderCustomColumnChooser` customize the dialog.

```ts
const grid = new Grid({
  dataSource: data,
  showColumnChooser: true,
  toolbar: ['ColumnChooser'],
  columnChooserSettings: { operator: 'contains', ignoreAccent: true },
  columns: [/* ... */]
});
```

#### Column Chooser Sorting and Selected Columns

Use the `beforeOpenColumnChooser` event to change the list before the dialog opens.

- `args.sortDirection` sets the list order. The options are no sorting, ascending (A to Z), or descending (Z to A).
- `args.selectedColumns` shows only the listed fields in the dialog.

```ts
grid.beforeOpenColumnChooser = function (args: any) {
  args.sortDirection = 'Ascending';
  args.selectedColumns = ['CustomerID', 'Freight', 'ShipCountry'];
};
```

The live sample uses the `sortDirection` and `selectedColumns` values as shown. Check the exact allowed values in the API reference before you use them.

#### Hide Specific Column from Chooser

Prevent certain columns from appearing in the column chooser:

```ts
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, showInColumnChooser: false }
  ]

```

### Programmatic Column Toggle

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ]
});

grid.appendTo('#grid');

// Hide column
grid.hideColumns(['Freight']);

// Show column
grid.showColumns(['Freight']);

// Toggle visibility
grid.columns[1].visible = false;
grid.refresh();
```

### Column Styling

Apply custom CSS classes and styling:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    {
      field: 'Freight',
      headerText: 'Freight',
      cssClass: 'freight-column',
      customClass: 'high-value-cell',
      width: 120
    }
  ]
});

grid.appendTo('#grid');

// CSS
const style = document.createElement('style');
style.textContent = `
  .freight-column {
    background-color: #f0f0f0;
  }
  
  .high-value-cell {
    color: green;
    font-weight: bold;
  }
`;
document.head.appendChild(style);
```

### Header Text Alignment

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', headerTextAlign: 'Center', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', headerTextAlign: 'Left', width: 150 },
    { field: 'Amount', headerText: 'Amount', headerTextAlign: 'Right', width: 120 }
  ]
});

grid.appendTo('#grid');
```

### Format Columns

Apply number and date formatting:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    // Currency format
    { field: 'Freight', headerText: 'Freight', format: 'C2', type: 'number', width: 120 },
    // Date format
    { field: 'OrderDate', headerText: 'Order Date', format: 'yMd', type: 'date', width: 130 },
    // Percent format
    { field: 'Percentage', headerText: 'Percentage', format: 'P2', type: 'number', width: 120 },
    // Custom number format
    { field: 'Quantity', headerText: 'Quantity', format: 'N3', type: 'number', width: 120 }
  ]
});

grid.appendTo('#grid');
```

## Advanced Column Features

### Foreign Key Column

Display related data from another datasource:

```ts
import { Grid, ForeignKey } from '@syncfusion/ej2-grids';

Grid.Inject(ForeignKey);

const orderData = [
  { OrderID: 10248, CustomerID: 1, Amount: 1000 },
  { OrderID: 10249, CustomerID: 2, Amount: 2000 }
];

const customerData = [
  { CustomerID: 1, CustomerName: 'VINET' },
  { CustomerID: 2, CustomerName: 'TOMSP' }
];

const grid = new Grid({
  dataSource: orderData,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    {
      field: 'CustomerID',
      headerText: 'Customer Name',
      dataSource: customerData,
      foreignKeyField: 'CustomerID',
      foreignKeyValue: 'CustomerName',
      width: 150
    },
    { field: 'Amount', headerText: 'Amount', width: 120, type: 'number' }
  ]
});

grid.appendTo('#grid');
```

- `dataSource` holds the foreign data.
- `foreignKeyField` is the key field in the foreign data.
- `foreignKeyValue` is the field from the foreign data to show.
- With remote data, sorting and grouping use `foreignKeyField`. If `foreignKeyField` is not set, the grid uses `field`.

### Foreign Key with Editing

```ts
import { Grid, ForeignKey, Edit, Toolbar } from '@syncfusion/ej2-grids';

Grid.Inject(ForeignKey, Edit, Toolbar);

const grid = new Grid({
  dataSource: orderData,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    {
      field: 'CustomerID',
      headerText: 'Customer',
      dataSource: customerData,
      foreignKeyField: 'CustomerID',
      foreignKeyValue: 'CustomerName',
      width: 150
    }
  ],
  toolbar: ['Add', 'Edit', 'Delete', 'Save', 'Cancel'],
  editSettings: { mode: 'Dialog', allowEditing: true, allowAdding: true }
});

grid.appendTo('#grid');
```

By default, editing uses a dropdown. Use `edit` on the column to set another control, such as an AutoComplete. Use `filter` on the column to change the filter UI, and `filterBarTemplate` to change the filter bar. Aggregates are not supported by default. Use `customAggregate` for a custom result.

### Frozen Columns

Keep columns visible while scrolling horizontally:

```ts
import { Grid, Freeze } from '@syncfusion/ej2-grids';

Grid.Inject(Freeze);

const data = [
  { OrderID: 10248, CustomerName: 'VINET', City: 'Reims', Amount: 32.38, Details: 'Order details...' },
  { OrderID: 10249, CustomerName: 'TOMSP', City: 'München', Amount: 11.61, Details: 'More details...' }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isFrozen: true },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150, isFrozen: true },
    { field: 'City', headerText: 'City', width: 150 },
    { field: 'Amount', headerText: 'Amount', width: 200 },
    { field: 'Details', headerText: 'Details', width: 300 }
  ],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Freeze Right Columns

`isFrozen` and `frozenColumns` freeze on the left only. Use `column.freeze` with `'Left'`, `'Right'` or `'Fixed'` to pick the side. Call `grid.refreshColumns()` after changing `freeze` at run time.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, freeze: 'Left' },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'City', headerText: 'City', width: 150 },
    { field: 'Amount', headerText: 'Amount', width: 200, freeze: 'Fixed' },
    { field: 'Status', headerText: 'Status', width: 150, freeze: 'Right' }
  ]
});

grid.appendTo('#grid');
```

### Stacked Headers

Group columns under a parent header with nested `columns`:

```ts
const data = [
  { OrderID: 10248, CustomerName: 'VINET', Q1Sales: 1000, Q2Sales: 1200, Q3Sales: 900, Q4Sales: 1500 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    {
      headerText: 'Sales by Quarter',
      columns: [
        { field: 'Q1Sales', headerText: 'Q1', width: 100, type: 'number' },
        { field: 'Q2Sales', headerText: 'Q2', width: 100, type: 'number' },
        { field: 'Q3Sales', headerText: 'Q3', width: 100, type: 'number' },
        { field: 'Q4Sales', headerText: 'Q4', width: 100, type: 'number' }
      ]
    }
  ]
});

grid.appendTo('#grid');
```

### Column Spanning

Merge cells across columns by setting `args.colSpan` in `queryCellInfo`. The value is the number of columns the cell spans.

```ts
const grid = new Grid({
  dataSource: data,
  gridLines: 'Both',
  queryCellInfo: (args: any) => {
    if (args.data.EmployeeID === 10001 && args.column.field === '9:00') {
      args.colSpan = 2;
    }
  },
  columns: [/* ... */]
});
```

`queryCellInfo` runs before the cell is added to the grid. Use it to change the cell border color of spanned cells too.

### Column Spanning with enableColumnSpan

`enableColumnSpan: true` merges adjacent cells that have matching data. You do not need `queryCellInfo` for this. Set `enableColumnSpan: false` on a column to stop it from merging.

```ts
import { Grid, Freeze, Sort } from '@syncfusion/ej2-grids';

Grid.Inject(Freeze, Sort);

const grid = new Grid({
  dataSource: data,
  enableColumnSpan: true,
  columns: [
    { field: 'Name', headerText: 'Doctor Name', width: 170, freeze: 'Left' },
    { field: 'Time9AM', headerText: '9:00 AM', width: 120, allowSorting: false },
    { field: 'Time10AM', headerText: '10:00 AM', width: 120, enableColumnSpan: false }
  ]
});
```

Shortened sample: the live page has more columns and a `template` on the first column.

### Column Spanning Limitations

- `updateCell` does not support column spanning.
- Column spanning is not compatible with virtual scrolling, infinite scrolling, grouping, or autofill.
- The `enableColumnSpan` section lists virtualization, infinite scrolling, and row drag and drop as limits too.

### Nested Property Binding

For nested objects in data:

```ts
const data = [
  { OrderID: 10248, Customer: { Name: 'VINET', City: 'Reims' } },
  { OrderID: 10249, Customer: { Name: 'TOMSP', City: 'München' } }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Customer.Name', headerText: 'Customer Name', width: 150 },
    { field: 'Customer.City', headerText: 'City', width: 150 }
  ]
});

grid.appendTo('#grid');
```

### Column Menu

Show context menu for column operations:

```ts
import { Grid, ColumnMenu, Sort, Filter } from '@syncfusion/ej2-grids';

Grid.Inject(ColumnMenu, Sort, Filter);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date' },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  showColumnMenu: true,
  columnMenuItems: ['SortAscending', 'SortDescending', 'Filter', 'Copy', 'ExcelExport', 'CsvExport'],
  allowSorting: true,
  allowFiltering: true
});

grid.appendTo('#grid');
```

### Hide a Column Menu Item for One Column

Set `args.hide = true` in the `columnMenuOpen` event. The item is hidden only for the column that opens the menu.

```ts
columnMenuOpen: (args: ColumnMenuOpenEventArgs) => {
  for (let item of args.items) {
    if (item.text === 'Filter' && args.column.field === 'OrderID') {
      (item as ColumnMenuItemModel).hide = true;
    } else {
      (item as ColumnMenuItemModel).hide = false;
    }
  }
}
```

Shortened sample: the grid config is left out. The live page shows the same logic in full.

### Custom Menu Items

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  columnMenuItems: [
    'SortAscending',
    'SortDescending',
    'Filter',
    { text: 'Custom Action', id: 'customaction' }
  ],
  columnMenuClick: (args: any) => {
    if (args.item.id === 'customaction') {
      console.log('Custom menu item clicked for column:', args.column.field);
    }
  }
});

grid.appendTo('#grid');
```

### Column Validation

Validate column data during editing:

```ts
import { Grid, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Edit);

const grid = new Grid({
  dataSource: data,
  columns: [
    {
      field: 'OrderID',
      headerText: 'Order ID',
      isPrimaryKey: true,
      validationRules: { required: true },
      width: 100
    },
    {
      field: 'Freight',
      headerText: 'Freight',
      validationRules: { min: 0, max: 10000, required: true },
      width: 120
    },
    {
      field: 'CustomerID',
      headerText: 'Customer',
      validationRules: { required: true, minLength: 3, maxLength: 5 },
      width: 150
    }
  ],
  editSettings: { mode: 'Dialog', allowEditing: true }
});

grid.appendTo('#grid');
```

## Additional Column Notes

### Column Type Rules
- If `type` is not set, the grid reads it from the first record. If that value is null, set `type` yourself. The filter dialog depends on the type.
- Use `type: 'boolean'` (with `displayAsCheckBox: true`) to show or edit boolean data. Use `type: 'checkbox'` for row selection. A checkbox column makes selection `Multiple` by default. With more than one checkbox column, they stay in sync.
- The date-time type is written `'datetime'`.

### Column Width Rules
- Without widths, the grid splits its width equally across columns. Columns without a width share what the fixed-width columns leave.
- Percentage widths follow the grid container. Pixel widths are fixed.
- If total width exceeds the grid, a horizontal scrollbar appears in `Normal` resize mode. See Resize Modes above.

### Open the Column Chooser from Code
Set `showColumnChooser: true`, inject `ColumnChooser`, then call `grid.columnChooserModule.openColumnChooser(x, y)` for a position. Use `columns.showInColumnChooser: false` to keep a column out of the dialog. At least one column must stay visible. The dialog shows `headerText`, or the field name if there is none. The `'ColumnChooser'` toolbar item also opens it.

```ts
Grid.Inject(Toolbar, ColumnChooser);

const grid = new Grid({
  dataSource: data,
  showColumnChooser: true,
  toolbar: ['ColumnChooser'],
  columns: [
    { field: 'OrderID', headerText: 'Order ID', showInColumnChooser: false },
    { field: 'ShipCity', headerText: 'Ship City', visible: false }
  ]
});
document.getElementById('show')!.onclick = () => grid.columnChooserModule.openColumnChooser(100, 40);
```

### Column Menu Details
- Enable with `showColumnMenu: true` and inject `ColumnMenu`. Turn it off for one column with `columns.showColumnMenu: false`.
- Default items: `SortAscending`, `SortDescending`, `Group`, `Ungroup`, `AutoFit`, `AutoFitAll`, `ColumnChooser`, `Filter`. The `Filter` item follows `filterSettings.type`.
- Set `columnMenuItems` to choose or add items. Custom items are `{ text, id }` objects handled in `columnMenuClick`.

```ts
columnMenuItems: [{ text: 'Clear Sorting', id: 'gridclearsorting' }],
columnMenuClick: (args: any) => {
  if (args.item.id === 'gridclearsorting') { grid.clearSorting(); }
}
```

### Header Options
- `headerText` overrides the field name as header. With no `field` and no `headerText`, the header is empty.
- `headerTemplate` takes HTML or a template and can host controls. It works only on columns that have a header element.
- Header text alignment: `headerTextAlign` takes `Left` (default), `Center`, or `Right`. It does not change the cell content. Use `textAlign` for that.
- Header height: change it with CSS on `.e-grid .e-headercell`. The default height is 42px. The live page says the `.e-columnheader` class cannot set a height below 42px.
- Useful methods: `getColumnByField`, `getColumnHeaderByField`, `getColumnHeaderByIndex`, `getHeaderContent`, `getHeaderTable`, `refreshColumns`, `refreshHeader`.

### Header Text Wrapping

- `allowTextWrap: true` wraps text that goes past the cell width.
- `textWrapSettings.wrapMode` sets what wraps. `Both` is the default. `Header` wraps only the header. `Content` wraps only the cells.
- Header text with no spaces may not wrap.

### Change Header Text from Code

- `headerValueAccessor` sets the header text. It is called each time the header is rendered or refreshed. Use it only for text. Use `headerCellInfo` for DOM changes.
- `headerCellInfo` runs for each header cell. Change `headerText` on the column, then call `refreshHeader()`.

```ts
headerValueAccessor: (field: string, columns: ColumnModel) => {
  if (field === 'Freight') {
    return 'Freight (USD)';
  }
}
```

Shortened sample: the live page reads the text from an input box.

### Frozen Column Details
See `frozen.md`. `freeze: 'Left' | 'Right' | 'Fixed'` sets the side. Frozen columns are not supported with detail template or hierarchy grid.
