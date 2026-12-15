---
name: row
description: 'Row operations: detail templates, drag-drop, pinning, spanning, custom rendering.'
---

# Row Operations

## Table of Contents
- [Detail Row Template](#detail-row-template)
- [Row Drag and Drop](#row-drag-and-drop)
  - [Enable Row Drag-and-Drop](#enable-row-drag-and-drop)
- [Row Pinning](#row-pinning)
  - [Freeze Rows](#freeze-rows)
- [Row Spanning](#row-spanning)
- [Row Template](#row-template)
- [Row Data Update](#row-data-update)
- [Add, Edit and Delete from Code](#add-edit-and-delete-from-code)
- [Header and Footer Row Height](#header-and-footer-row-height)
- [Dynamic Row Height](#dynamic-row-height)
- [Customize Row Styles](#customize-row-styles)
  - [Alternating Row Colors](#alternating-row-colors)
- [Full Width Rows](#full-width-rows)
- [Empty Record Mode](#empty-record-mode)
- [Empty Record Template](#empty-record-template)
- [Row Number Column](#row-number-column)
- [Get Row Data and Elements](#get-row-data-and-elements)

## When to Use This Reference

- Get or update row data programmatically
- Apply custom styles and formatting to rows
- Implement row-level validation and state
- Select, highlight, or disable specific rows
- Handle row click and interaction events

## Detail Row Template

### Enable Detail Template

```ts
import { Grid, DetailRow, Page } from '@syncfusion/ej2-grids';

Grid.Inject(DetailRow, Page);

const data = [
  { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims' },
  { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'München' }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'ShipCity', headerText: 'Ship City', width: 150 }
  ],
  detailTemplate: '<div><p>Order Details for ${OrderID}</p></div>',
  allowPaging: true
});

grid.appendTo('#grid');
```

### Detail with Complex Content

```ts
const detailTemplate = `
  <div style="padding:20px">
    <h3>Order Details - ${OrderID}</h3>
    <p>Customer: ${CustomerName}</p>
    <p>City: ${ShipCity}</p>
    <div id="detailGrid-${OrderID}"></div>
  </div>
`;

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  detailTemplate: detailTemplate,
  detailDataBound: (args: any) => {
    // Initialize nested grid or other components
    console.log('Detail row rendered for:', args.data.OrderID);
  }
});

grid.appendTo('#grid');
```

### Detail Template Details

- `detailTemplate` can be an HTML string or a script element selector such as `'#detailtemplate'`.
- To render a control (such as a nested grid) in a detail row, put a placeholder like `<div class="custom-grid"></div>` in the template. In `detailDataBound`, create the control and call `appendTo(args.detailElement.querySelector('.custom-grid'))`.
- Expand a row from code with `grid.detailRowModule.expand(rowIndex)`. Use `collapse(rowIndex)` to collapse it. Rows start collapsed.
- Change the expand and collapse icons by overriding `.e-grid .e-icon-grightarrow::before` and `.e-grid .e-icon-gdownarrow::before` with a new `content` code.
- With infinite scrolling and no `height`, the grid uses 300px. A `height` is needed.
- With DOM virtualization, set `detailTemplateHeight` in pixels.
- Not supported with: frozen rows and columns, immutable mode, virtual scrolling, print, row template, row spanning, column spanning, lazy load grouping, state persistence.

## Row Drag and Drop

Inject `RowDD` and set `allowRowDragAndDrop: true` (default false). Enable `Selection` so users can pick rows. For multiple rows, set `selectionSettings.type` to `'Multiple'`.

### Enable Row Drag-and-Drop

Set `allowRowDragAndDrop` to `true` and inject `RowDD`. Use the `rowDragStart` and `rowDrop` events to react to a drag. The sample below is the minimal setup. The other sections in this part show selection and cross-grid drops.

Live docs differ: the old sample used a `rowDropped` event. The live API has no `rowDropped` event. The drop event is `rowDrop`.

```ts
import { Grid, RowDD } from '@syncfusion/ej2-grids';

Grid.Inject(RowDD);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'ShipCity', headerText: 'City', width: 150 }
  ],
  allowRowDragAndDrop: true,
  rowDragStart: (args: any) => {
    console.log('Drag started:', args.data);
  },
  rowDrop: (args: any) => {
    console.log('Row dropped at index:', args.dropIndex);
  }
});

grid.appendTo('#grid');
```

### Drag and Drop Within a Grid

```ts
import { Grid, RowDD, Selection } from '@syncfusion/ej2-grids';

Grid.Inject(RowDD, Selection);

const grid = new Grid({
  dataSource: data,
  allowRowDragAndDrop: true,
  selectionSettings: { type: 'Multiple' },
  height: 400,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 120 }
  ]
});

grid.appendTo('#grid');
```

### Drag and Drop to Another Grid or Control

Set `rowDropSettings.targetID` to the ID of the target element. For two grids, set it on both.

```ts
const grid = new Grid({
  dataSource: data,
  allowRowDragAndDrop: true,
  rowDropSettings: { targetID: 'DestGrid' },
  selectionSettings: { type: 'Multiple' },
  columns: [{ field: 'OrderID', headerText: 'Order ID', width: 120 }]
});
grid.appendTo('#grid');

const destGrid = new Grid({
  dataSource: [],
  allowRowDragAndDrop: true,
  rowDropSettings: { targetID: 'grid' },
  selectionSettings: { type: 'Multiple' },
  columns: [{ field: 'OrderID', headerText: 'Order ID', width: 120 }]
});
destGrid.appendTo('#DestGrid');
```

For a custom control such as a TreeGrid, handle `rowDrop`. Set `args.cancel = true`, then add the rows to the target (for example `tree.addRecord(...)`) and remove them from the source with `grid.deleteRecord('field', rowData)`. The source grid needs `editSettings.allowDeleting: true`. `rowDrop` fires whether or not the drop succeeds.

### Reorder Without the Drag Icon

Set `rowDropSettings.targetID` to the grid's own ID. The drag icon is not shown. Cancel the default drop and reorder with `reorderRows`.

```ts
const grid = new Grid({
  dataSource: data,
  allowRowDragAndDrop: true,
  rowDropSettings: { targetID: 'grid' },
  selectionSettings: { type: 'Multiple' },
  columns: [{ field: 'OrderID', headerText: 'Order ID', width: 120 }],
  rowDrop: (args: any) => {
    args.cancel = true;
    const indexes: number[] = [];
    for (let i = 0; i < args.rows.length; i++) {
      indexes.push(args.fromIndex + i);
    }
    grid.reorderRows(indexes, args.dropIndex);
  }
});
```

### Drag and Drop Events

| Event | When it fires |
|---|---|
| `rowDragStartHelper` | On click of the drag icon or a row. Use it to customize or cancel the drag element. |
| `rowDragStart` | When dragging starts. |
| `rowDrag` | Continuously while dragging. |
| `rowDrop` | When the dragged row is dropped on a target. |

There is no `rowDropped` event. Use `rowDrop`. Event args include `data`, `rows`, `fromIndex`, `dropIndex`, `target` and `cancel`.

### Row Drag and Drop Limitations

- Not supported with virtual scrolling or frozen rows and columns.
- No built-in support with row template, detail template or hierarchy grid.
- With infinite scrolling, only rows in the viewport can be dragged.
- A single row can be dragged in the same grid without enabling selection.

## Row Pinning

### Pin Rows with isRowPinned

Pin rows to the top with the `isRowPinned` callback. It gets each row's data and returns true or false. It runs only during the first render. A primary key column is required (`isPrimaryKey: true`). No extra module is needed for the callback.

```ts
const grid = new Grid({
  dataSource: taskData,
  height: 210,
  isRowPinned: (data: any) => data && data.Status === 'Open' && data.Priority === 'Critical',
  columns: [
    { field: 'TaskID', headerText: 'Task ID', width: 100, isPrimaryKey: true },
    { field: 'Title', headerText: 'Title', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 },
    { field: 'Priority', headerText: 'Priority', width: 100 }
  ]
});

grid.appendTo('#grid');
```

Behavior:
- Pinned rows sit in a fixed region above the content. The content height does not change.
- Paging: pinned rows do not count toward `pageSize`. They stay at the top on every page.
- Selection: pinned rows stay in sync with their data rows by primary key. `selectionSettings.persistSelection` is turned on automatically.
- Filtering and sorting apply to the pinned rows too. They stay at the top.
- CRUD: edits and deletes on a pinned row or its original row are mirrored.
- Dynamic pinning: use the context menu items `PinRow` and `UnpinRow` (inject `ContextMenu`).

```ts
Grid.Inject(Page, ContextMenu);
// contextMenuItems: ['PinRow', 'UnpinRow']
```

### Freeze Rows

Freeze rows to keep the top rows in view while the user scrolls. Use the `frozenRows` property.

Live docs differ: the old sample called `grid.rowPinningModule.pinRow()` and `unpinRow()`. Those methods are not in the live API. Not verified against the live docs as methods on the row pinning module. Use `frozenRows` instead. This section is merged with Frozen Rows below, which has the full notes.

```ts
const grid = new Grid({
  dataSource: data,
  frozenRows: 2,  // Keep the top two rows fixed.
  height: 315,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'ShipCity', headerText: 'City', width: 150 }
  ]
});

grid.appendTo('#grid');
```

### Frozen Rows

`frozenRows` keeps the top N rows fixed while scrolling vertically. Do not set it beyond the viewport. It can be combined with `frozenColumns`. It is not compatible with autofill. A validation message in a frozen part blocks scrolling until it is cleared.

```ts
const grid = new Grid({ dataSource: data, frozenRows: 2, height: 315, columns: [/* ... */] });
```

## Row Spanning

### Span Rows

There is no `rowSpan` column property. Set `args.rowSpan` (and `args.colSpan`) in the `queryCellInfo` event. The value is the number of rows the cell spans. Use both to merge in two directions. Use `args.requestType` to skip spanning for some pages.

```ts
const grid = new Grid({
  dataSource: data,
  gridLines: 'Both',
  columns: [
    { field: 'EmployeeID', headerText: 'Employee ID', isPrimaryKey: true, width: 150 },
    { field: 'EmployeeName', headerText: 'Employee Name', width: 200 },
    { field: '9:00', headerText: '9.00 AM', width: 120 }
  ],
  queryCellInfo: (args: any) => {
    if (args.data.EmployeeID === 10001 && args.column.field === 'EmployeeName') {
      args.rowSpan = 2;
    }
  }
});
```

### Row Spanning with enableRowSpan

Set `enableRowSpan: true` on the grid. Cells with matching values merge vertically with no `queryCellInfo` code. To stop merging in one column, set `enableRowSpan: false` on that column.

```ts
const grid = new Grid({
  dataSource: telecastData,
  enableRowSpan: true,
  gridLines: 'Both',
  height: 450,
  columns: [
    { field: 'Channel', headerText: 'Channel', width: 150, freeze: 'Left', isPrimaryKey: true },
    { field: 'Program1AM', headerText: '1 AM', width: 110, allowSorting: false }
  ]
});
```

### Row Spanning Limitations

- `updateCell` does not support row spanning.
- Not compatible with: virtual scrolling, infinite scrolling, grouping (including lazy load grouping), row drag and drop, autofill, editing (inline, batch, CRUD), column virtualization, detail template, export, foreign key, hierarchy grid.

## Row Template

### Custom Row Template

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const rowTemplate = `
  <tr>
    <td>\${OrderID}</td>
    <td>\${CustomerName}</td>
    <td><span class="status-\${Status}">\${Status}</span></td>
    <td>\${Freight}</td>
  </tr>
`;

const data = [
  { OrderID: 10248, CustomerName: 'VINET', Status: 'Shipped', Freight: 32.38 },
  { OrderID: 10249, CustomerName: 'TOMSP', Status: 'Pending', Freight: 11.61 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Status', headerText: 'Status', width: 100 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  rowTemplate: rowTemplate,
  allowPaging: true
});

grid.appendTo('#grid');
```

Notes for row templates:
- `rowTemplate` accepts an HTML string or a script element selector such as `'#rowtemplate'`.
- `columns.format` does not apply inside a row template. Call a global formatting function in the template instead, for example `${formatDate(data.BirthDate)}`.
- Syncfusion controls can be created in `dataBound` by querying the rendered elements in `grid.getContentTable()`.

### Format Values in a Row Template

Define a global function, then call it in the template. The live sample builds the date formatter with `Internationalization`:

```ts
import { Internationalization } from '@syncfusion/ej2-base';

const intl = new Internationalization();
const dFormatter: Function = intl.getDateFormat({ skeleton: 'yMd', type: 'date' });
(window as any).formatDate = (date: Date) => dFormatter(date);

const grid = new Grid({
  dataSource: employeeData,
  rowTemplate: '#rowtemplate'
});
```

In the template, write `${formatDate(data.BirthDate)}`. Shortened sample: the template markup and the column list are left out.

Row template is not compatible with: filtering, paging, sorting, searching, RTL, export, context menu, state persistence, selection, grouping, editing, frozen rows and columns, virtual and infinite scrolling, column chooser, column menu, detail row, foreign key column, resizing, reordering, aggregates, clipboard, adaptive view.

### Row Height

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  rowHeight: 40  // Set custom row height
});

grid.appendTo('#grid');
```

## Header and Footer Row Height

`rowHeight` sets body rows. `headerRowHeight` and `footerRowHeight` set the header and footer rows, in pixels.

```ts
const grid = new Grid({
  dataSource: data,
  rowHeight: 100,
  headerRowHeight: 50,
  footerRowHeight: 50,
  columns: [/* ... */]
});
```

## Dynamic Row Height

With DOM virtualization, `setRowHeight` returns a height per row from its data. It runs for rows in the viewport and does not change the data. Inject `DomVirtualization`, set `enableDomVirtualization: true` and a `height`.

```ts
Grid.Inject(DomVirtualization);

const grid = new Grid({
  dataSource: taskData,
  enableDomVirtualization: true,
  height: '400px',
  setRowHeight: (row: { data: any }) => {
    if (row.data.priority === 'Critical') { return 60; }
    if (row.data.priority === 'High') { return 50; }
    return 36;
  },
  columns: [/* ... */]
});
```

## Customize Row Styles

- `rowDataBound` event: add a CSS class by data, for example `args.row.classList.add('below-30')`. `queryCellInfo` does the same per cell.
- CSS: `.e-grid .e-altrow` styles alternate rows. `.e-grid td.e-selectionbackground` styles selected rows. Use `enableHover: false` to turn off hover.
- Methods: `getRowByIndex`, `getRowIndexByPrimaryKey`, `getRows`, `getRowInfo`, `getSelectedRowIndexes`, `getSelectedRows`.

Alternating colors are best done with `.e-altrow`, not with `recordDoubleClick`.

### Alternating Row Colors

The grid adds the `.e-altrow` class to every other row. Style that class in your stylesheet to change the colors.

Live docs differ: the old sample used `recordDoubleClick` to add a striped class. That is not the documented method. Use the `.e-altrow` class instead. The live docs use this CSS:

```css
.e-grid .e-altrow {
  background-color: #fafafa;
}
```

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 140 },
    { field: 'Freight', headerText: 'Freight', format: 'C', width: 120 }
  ]
});

grid.appendTo('#grid');
```

## Full Width Rows

Set `args.colSpan` in `queryCellInfo` on the first column so a record spans the whole row.

```ts
queryCellInfo: (args: any) => {
  if (args.column.field === 'Name' && args.data.Status === 'On Leave') {
    args.colSpan = 12;
    args.cell.classList.add('full-width-row');
  }
}
```

## Empty Record Mode

`emptyRecordMode` controls the empty-record row when there is no data. `'Sticky'` keeps it visible while scrolling. `'Normal'` scrolls it with the content.

```ts
const grid = new Grid({ dataSource: [], emptyRecordMode: 'Sticky', columns: [/* ... */] });
```

## Empty Record Template

`emptyRecordTemplate` replaces the default "No records to display" message. It takes an HTML element or a function that returns one. The live sample uses an element id, and shows an image and some text.

```ts
const grid = new Grid({
  dataSource: [],
  emptyRecordTemplate: '#emptytemplate',
  columns: [/* ... */]
});
```

```html
<div id="emptytemplate">
  <img src="emptyRecordTemplate.svg" class="e-emptyRecord" alt="No record">
  <p>No orders found.</p>
</div>
```

Shortened sample: the live page styles the wrapper and the image with CSS in `index.css`. The text under the image is an example.

## Row Number Column

Set a column `type: 'RowNumber'`. It is read-only, needs no data field, and updates after paging, sorting, filtering and grouping.

```ts
columns: [
  { type: 'RowNumber', textAlign: 'Center' },
  { field: 'ProductName', headerText: 'Products', width: 160 }
]
```

## Get Row Data and Elements

```ts
const rowElement = grid.getRowByIndex(0);
const rowIndex = grid.getRowIndexByPrimaryKey(10248);
const info = grid.getRowInfo(targetElement);   // data and index from a cell element
const rows = grid.getRows();
const selectedIdx = grid.getSelectedRowIndexes();
const selectedRows = grid.getSelectedRows();
```

For frozen columns, `getRows()` returns whole rows. Use the cell classes `e-leftfreeze`, `e-unfreeze` and `e-rightfreeze` to pick a section. The old `getMovableRows`, `getFrozenRightRows`, `getMovableRowByIndex`, `getMovableDataRows` style methods are replaced by `getRows`, `getRowByIndex`, `getDataRows`, `getCellFromIndex` and `getColumnHeaderByIndex`.

## Row Data Update

Update a row from code. The column marked `isPrimaryKey: true` is required.

| Method | Description |
|---|---|
| `setRowData(key, data)` | Updates the row synchronously. `key` is the primary key value. |
| `setRowDataAsync(key, value, delay?)` | Returns a `Promise`. It resolves after the update is done, including any remote data request. Use it for server calls, or when the next step must wait. |

```ts
// Sync: update one row
const item = restaurantMenu.filter((i: any) => i.ItemID === 'ITEM-1002')[0];
grid.setRowData('ITEM-1002', Object.assign({}, item, { Price: 12.5 }));

// Async: update several rows one after another
rows.reduce(
  (chain: Promise<any>, row: any) => chain.then(() => grid.setRowDataAsync(row.ItemID, row, 0)),
  Promise.resolve()
);
```

Changed cells flash if `enableHighlightOnDataChange` is on. See [highlight-changes.md](highlight-changes.md).

## Add, Edit and Delete from Code

Inject `Edit` and set `editSettings`. Set `isPrimaryKey: true` on one column.

| Method | Description |
|---|---|
| `addRecord(data?)` | Starts a new entry. With no data, a blank form opens. |
| `startEdit()` | Puts the selected row in edit mode. |
| `deleteRecord()` | Removes the selected row. |
| `addRecordAsync(data)` | Adds a record asynchronously. Pass the new data object. |
| `updateRowAsync(index, data)` | Updates a row asynchronously. Pass the new data for that row. |
| `deleteRecordAsync()` | Removes a record asynchronously. Pass the primary key field and data to pick a row. With no arguments it removes the selected row. |

```ts
grid.addRecord({ SaleID: 'S-900', ProductName: 'Smart Lamp', UnitsSold: 3 });

Promise.all(records.map((r) => grid.addRecordAsync(r)));

const row: any = grid.getCurrentViewRecords()[1];
grid.updateRowAsync(1, { SaleID: row.SaleID, ProductName: 'Phone Pro' });

grid.deleteRecordAsync();
```

See [editing.md](editing.md) for the edit modes.
