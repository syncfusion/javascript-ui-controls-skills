# Clipboard Operations in JavaScript Grid

## Table of Contents
- [When to Use This Reference](#when-to-use-this-reference)
- [Overview](#overview)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Copy and Paste](#copy-and-paste)
  - [Copy Selected Cell](#copy-selected-cell)
  - [Copy with Column Headers](#copy-with-column-headers)
  - [Paste from External Source](#paste-from-external-source)
- [Copy to Clipboard](#copy-to-clipboard)
  - [Copy with Keyboard](#copy-with-keyboard)
  - [Copy by External Buttons](#copy-by-external-buttons)
- [AutoFill](#autofill)
  - [Enable AutoFill](#enable-autofill)
  - [AutoFill Limitations](#autofill-limitations)
- [Paste](#paste)
  - [Paste Limitations](#paste-limitations)
- [Clipboard Events](#clipboard-events)
  - [Before Copy Event](#before-copy-event)
  - [Before Paste Event](#before-paste-event)
- [Custom Clipboard Actions](#custom-clipboard-actions)
  - [Custom Copy Formatter](#custom-copy-formatter)
  - [Smart Paste with Validation](#smart-paste-with-validation)

## When to Use This Reference

- Copy selected rows or cells to the clipboard
- Copy with column headers
- Trigger copy from your own buttons
- Fill cells by dragging the AutoFill icon
- Paste copied cells into other cells with batch editing

## Overview

The Grid clipboard lets users copy selected rows or cells. Users can then paste the data into other apps, such as Excel or a text editor. The Grid also supports AutoFill and paste between its own cells.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + C` | Copy selected rows or cells data to the clipboard |
| `Ctrl + Shift + H` | Copy selected rows or cells data with headers to the clipboard |

Selection must be on. Set `allowSelection: true` and a `selectionSettings` type.

## Copy and Paste

This section keeps the older heading. The copy steps are in Copy to Clipboard below. The paste steps are in Paste below. The samples here show the older setup.

### Copy Selected Cell

Select cells, then press `Ctrl + C` to copy them. The live docs confirm this shortcut and the `Ctrl + C` behaviour. Live docs differ: they do not show the `enableClipboard` property or the `clipboardCopy` event used in the sample below. Not verified against the live docs: both names.

```ts
import { Grid, Column, Clipboard, Selection } from '@syncfusion/ej2-grids';

const gridData: object[] = window.gridData;

const grid: Grid = new Grid({
  dataSource: gridData,
  allowSelection: true,
  selectionSettings: { mode: 'Cell', type: 'Multiple' },
  enableClipboard: true,   // Not verified against the live docs
  allowPaging: true,
  allowSorting: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  clipboardCopy: (args) => {  // Not verified against the live docs
    console.log('Clipboard copy event', args);
  }
});

grid.appendTo('#Grid');
```

### Copy with Column Headers

Press `Ctrl + Shift + H` to copy the selected rows or cells with their column headers. The live docs also show `grid.copy(true)` for the same result. Live docs differ: the older text said that `Ctrl + C` includes the headers. The live shortcut list gives `Ctrl + C` for data only and `Ctrl + Shift + H` for data with headers.

The `clipboardSettings.copyWithHeader` setting in the sample below is not in the live docs. Not verified against the live docs.

```ts
const grid: Grid = new Grid({
  dataSource: gridData,
  enableClipboard: true,      // Not verified against the live docs
  allowSelection: true,
  selectionSettings: { mode: 'Row', type: 'Multiple' },
  clipboardSettings: {        // Not verified against the live docs
    copyWithHeader: true
  },
  columns: [/* ... */]
});

grid.appendTo('#Grid');
```

### Paste from External Source

The live docs describe paste between cells in the same grid. Select the target cells in batch edit mode, then press `Ctrl + V`. See Paste above.

The `beforePaste` event exists in the API reference. It runs before a paste action. The sample below also reads text from the `paste` event on `window` and adds rows. The live docs do not show this window listener. Not verified against the live docs: `args.data` in the `beforePaste` event, and the window listener.

```ts
const grid: Grid = new Grid({
  dataSource: gridData,
  enableClipboard: true,      // Not verified against the live docs
  allowPaging: true,
  editSettings: { allowAdding: true, allowEditing: true, allowDeleting: true },
  columns: [/* ... */],
  beforePaste: (args: any) => {
    // args.data is parsed clipboard rows (not verified against the live docs)
    console.log('Before paste callback', args.data);
  }
});

grid.appendTo('#Grid');

// Not verified against the live docs. Handles text pasted from outside the grid (for example CSV text).
window.addEventListener('paste', (evt: ClipboardEvent) => {
  if (!evt.clipboardData) return;
  const raw = evt.clipboardData.getData('text');
  const lines = raw.split('\n').map(line => line.trim()).filter(Boolean);

  const records = lines.map(line => {
    const cells = line.split('\t');
    return {
      OrderID: Number(cells[0]),
      CustomerID: cells[1],
      Freight: parseFloat(cells[2])
    };
  });

  records.forEach(rec => grid.addRecord(rec));
});
```

## Copy to Clipboard

### Copy with Keyboard

Shortened from the live sample:

```ts
import { Grid } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

let grid: Grid = new Grid({
    dataSource: data,
    allowSelection: true,
    selectionSettings: { type: 'Multiple' },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
        { field: 'ShipCity', headerText: 'Ship City', width: 100 },
        { field: 'ShipName', headerText: 'Ship Name', width: 130 }
    ],
    height: 272
});
grid.appendTo('#Grid');
```

Select rows or cells, then press `Ctrl + C`. Press `Ctrl + Shift + H` to copy with headers.

### Copy by External Buttons

Call `grid.copy()` to copy the selected data. Call `grid.copy(true)` to copy with headers.

Shortened from the live sample:

```ts
import { Grid } from '@syncfusion/ej2-grids';
import { Button } from '@syncfusion/ej2-buttons';
import { data } from './datasource.ts';

let grid: Grid = new Grid({
    dataSource: data,
    allowSelection: true,
    selectionSettings: { type: 'Multiple' },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
        { field: 'ShipCity', headerText: 'Ship City', width: 100 },
        { field: 'ShipName', headerText: 'Ship Name', width: 120 }
    ],
    height: 280
});
grid.appendTo('#Grid');

let copyButton: Button = new Button({ cssClass: "e-outline"});
copyButton.appendTo('#copy');
(document.getElementById('copy') as HTMLElement).addEventListener('click', () => {
    grid.copy();
});

let copyHeaderButton: Button = new Button({ cssClass: "e-outline"});
copyHeaderButton.appendTo('#copyHeader');
(document.getElementById('copyHeader') as HTMLElement).addEventListener('click', () => {
    grid.copy(true);
});
```

## AutoFill

AutoFill copies the data of selected cells into other cells. The user drags the AutoFill icon at the bottom-right corner of the selection over the target cells.

### How to Use AutoFill

1. Select the cells to copy from.
2. Hover over the bottom-right corner of the selection to show the AutoFill icon.
3. Click and hold the icon, then drag it over the target cells.
4. Release the mouse. The source data is copied into the target cells.

### Enable AutoFill

Set `enableAutoFill: true`. AutoFill needs three settings:

- `selectionSettings.mode` set to `'Cell'`
- `selectionSettings.cellSelectionMode` set to `'Box'`
- `editSettings.mode` set to `'Batch'`

Shortened from the live sample:

```ts
import { Grid, Selection, Edit, Toolbar } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Selection, Edit, Toolbar);

let grid: Grid = new Grid({
    dataSource: data,
    enableAutoFill: true,
    allowSelection: true,
    toolbar: ['Add', 'Delete', 'Update', 'Cancel'],
    selectionSettings: { type: 'Multiple', mode: 'Cell', cellSelectionMode: 'Box' },
    editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Batch' },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', isPrimaryKey: true, visible: false, width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
        { field: 'ShipCity', headerText: 'ShipCity', width: 150 },
        { field: 'ShipCountry', headerText: 'Ship Country', width: 150 },
        { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ],
    height: 280
});
grid.appendTo('#Grid');
```

### AutoFill Limitations

- AutoFill does not convert text to numbers or dates. Text dragged into number cells shows `NaN`. Text dragged into date cells shows an empty cell. Check data types first.
- AutoFill does not build number or date series. It copies the selected range. It does not detect patterns.
- With virtual scrolling, infinite scrolling, or column virtualization, AutoFill works only on the cells in the viewport.

## Paste

Paste copies the content of one cell or a group of cells into other cells.

### How to Use Paste

1. Select the cells to copy from.
2. Press `Ctrl + C`.
3. Select the target cells.
4. Press `Ctrl + V`.

Paste needs `selectionSettings.mode: 'Cell'`, `cellSelectionMode: 'Box'`, and batch editing (`editSettings.mode: 'Batch'`).

Shortened from the live sample:

```ts
import { Grid, Selection, Edit, Toolbar } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Selection, Edit, Toolbar);

let grid: Grid = new Grid({
    dataSource: data,
    allowSelection: true,
    toolbar: ['Add', 'Update', 'Cancel'],
    selectionSettings: { type: 'Multiple', mode: 'Cell', cellSelectionMode: 'Box' },
    editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Batch' },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', isPrimaryKey: true, visible: false, width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
        { field: 'ShipCity', headerText: 'ShipCity', width: 100 },
        { field: 'ShipCountry', headerText: 'Ship Country', width: 100 },
        { field: 'ShipName', headerText: 'Ship Name', width: 100 }
    ],
    height: 280
});
grid.appendTo('#Grid');
```

### Paste Limitations

- Paste does not convert text to numbers or dates. Text pasted into number cells shows `NaN`. Text pasted into date cells shows an empty cell. Check data types before pasting.

## Clipboard Events

The `beforeCopy` and `beforePaste` events run before the copy or paste action. Use them to change the data.

Not verified against the live docs: the `enableClipboard` property used in the samples below, and the shape of `args.data` in the event arguments.

### Before Copy Event

```ts
function beforeCopyHandler(args: any): void {
  console.log('beforeCopy args:', args);
  // Enforce copy only for selected rows, transform data if needed
  if (args.data) {
    args.data = args.data.map((item: any) => {
      return { ...item, Status: (item as any).Status?.toUpperCase() };
    });
  }
}

const grid: Grid = new Grid({
  dataSource: gridData,
  enableClipboard: true,
  selectionSettings: { mode: 'Row', type: 'Multiple' },
  beforeCopy: beforeCopyHandler,
  columns: [/* ... */]
});

grid.appendTo('#Grid');
```

### Before Paste Event

```ts
function beforePasteHandler(args: any): void {
  console.log('beforePaste args:', args);
  // args.data includes transformed clipboard rows
  const sanitized = args.data.filter((row: any) => !!row.OrderID);
  args.data = sanitized;
}

const grid: Grid = new Grid({
  dataSource: gridData,
  enableClipboard: true,
  editSettings: { allowAdding: true, allowEditing: true },
  beforePaste: beforePasteHandler,
  columns: [/* ... */]
});

grid.appendTo('#Grid');
```

## Custom Clipboard Actions

Use `beforeCopy` and `beforePaste` to format copied data or check pasted data.

### Custom Copy Formatter

```ts
function customBeforeCopy(args: any): void {
  args.data = args.data.map((dataItem: any) => {
    return {
      ...dataItem,
      Freight: `$${parseFloat(dataItem.Freight).toFixed(2)}`,
      OrderDate: new Date(dataItem.OrderDate).toLocaleDateString()
    };
  });
}

const grid: Grid = new Grid({
  dataSource: gridData,
  enableClipboard: true,
  beforeCopy: customBeforeCopy,
  columns: [/* ... */]
});

grid.appendTo('#Grid');
```

### Smart Paste with Validation

```ts
function smartBeforePaste(args: any): void {
  const parsed = (args.data as any[]).map((item: any) => {
    const orderID = Number(item.OrderID);
    if (isNaN(orderID) || !item.CustomerID) {
      throw new Error('Invalid row detected: OrderID and CustomerID required');
    }
    return {
      OrderID: orderID,
      CustomerID: String(item.CustomerID),
      Freight: Number(item.Freight) || 0
    };
  });

  args.data = parsed;
}

const grid: Grid = new Grid({
  dataSource: gridData,
  enableClipboard: true,
  editSettings: { allowAdding: true, allowEditing: true },
  beforePaste: smartBeforePaste,
  columns: [/* ... */]
});

grid.appendTo('#Grid');
```

## Notes

- Use `grid.copy()` and `grid.copy(true)` for copy from your own UI.
- The keyboard shortcuts and AutoFill rely on the selection and batch edit settings above. If they do not work, check those settings first.
