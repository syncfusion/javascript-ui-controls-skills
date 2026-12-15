# Editing in JavaScript Grid

## Table of Contents
- [Rules](#rules)
- [Overview](#overview)
- [Setup Editing](#setup-editing)
- [Edit Modes](#edit-modes)
- [Inline Editing](#inline-editing)
- [Undo/Redo](#undoredo)
- [Undo/Redo for Batch Editing](#undoredo-for-batch-editing)
  - [Enable Undo/Redo](#enable-undoredo)
  - [Control Undo/Redo Stack Limit](#control-undoredo-stack-limit)
- [Batch Editing Details](#batch-editing-details)
- [Edit Configuration](#edit-configuration)
- [Validation](#validation)
- [Edit Triggers and Types](#edit-configuration)
- [Inline (Normal) Editing Details](#inline-normal-editing-details)
- [Dialog Editing Details](#dialog-editing-details)
- [Advanced Editing](#advanced-editing)

## When to Use This Reference

- Set up all grid editing modes and configurations
- Implement form-based and inline cell editing
- Configure edit validation and constraints
- Handle CRUD operations and data persistence
- Manage edit state and transaction handling

## Rules

> ⚠️ Do not use `allowEditing` on `Grid`. Use `editSettings: { allowEditing: true }` instead.

## Overview

Editing enables users to create, update, and delete records directly in the grid with multiple edit modes and validation support.

## Setup Editing

### Inject Edit Module

```ts
import { Grid, Edit, Toolbar, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Edit, Toolbar, Page);

const grid = new Grid({
  dataSource: data
});
```

### Enable Editing

```ts
import { Grid, Edit, Toolbar, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Edit, Toolbar, Page);

const data = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' }
  ],
  editSettings: {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Dialog'
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  allowPaging: true
});

grid.appendTo('#grid');
```

## Edit Modes

### Inline (Normal) Editing

Use `mode: 'Normal'`. This is the default mode. The valid modes are `Normal`, `Dialog` and `Batch`.

Edit a single row inline without a dialog:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    mode: 'Normal',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Inline Editing

Edit a single row inline without a dialog. This is the Normal mode, so the sample for it is under [Inline (Normal) Editing](#inline-normal-editing). It is merged there and not repeated here.

Live docs differ: the mode value is `'Normal'`. The old sample used `mode: 'Inline'`, which the live docs do not list. The live docs also say `'Normal'` is the default mode.

### Batch Editing

Edit multiple rows at once and save all changes together:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    mode: 'Batch',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Delete', 'Update', 'Cancel'],
  allowPaging: true
});

grid.appendTo('#grid');
```
### Cell Editing

Cell editing allows users to modify individual cells inline by clicking and updating values directly within the grid. It is the fastest way to update data, enabling quick edits with a single click and immediate saving.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    mode: 'Cell',
    allowEditing: true,
  },
  toolbar: ['Add', 'Delete', 'Update', 'Cancel'],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Dialog Editing

Edit in a modal dialog:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    mode: 'Dialog',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Undo/Redo

Undo and redo revert and reapply cell edits, row additions and row deletions. They work in Normal (Inline), Dialog, Batch and Cell edit modes.

- Set `editSettings.enableUndoRedo: true`.
- Add `'Undo'` and `'Redo'` to the toolbar. Both are disabled when there is nothing to undo or redo.
- **Undo**: Ctrl + Z. **Redo**: Ctrl + Y or Ctrl + Shift + Z. Use Cmd on macOS.
- The shortcuts work even if the toolbar items are not added.
- `undoRedoLimit` sets the stack size. Default is `20`. The oldest action is dropped when the limit is reached.
- In Batch mode, set `enableBatchUndoRedo: true` to keep Undo/Redo available after the batch is saved to the data source.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    mode: 'Batch',
    allowEditing: true,
    enableUndoRedo: true,
    enableBatchUndoRedo: true,
    undoRedoLimit: 50
  },
  toolbar: ['Add', 'Update', 'Delete', 'Undo', 'Redo'],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Undo/Redo for Batch Editing

Batch mode tracks every change: cell edits, row additions and row deletions. Undo reverts the last change and Redo reapplies it. Both work before the batch is saved.

- Set `enableUndoRedo: true` in `editSettings`. Use Ctrl + Z to undo and Ctrl + Y to redo.
- Add `'Undo'` and `'Redo'` to the toolbar to show the buttons. The buttons are optional.
- The default stack limit is 20 actions. Use `undoRedoLimit` to change it.
- Set `enableBatchUndoRedo: true` to keep undo and redo working after the batch is saved to the data source. The full sample is in the Undo/Redo section above.

The live docs confirm `enableUndoRedo`, `undoRedoLimit` and `enableBatchUndoRedo` on the Undo Redo Editing page. The API reference page does not list them.

#### Enable Undo/Redo

Turn on undo and redo for batch editing with `enableUndoRedo`. Then add `'Undo'` and `'Redo'` to the toolbar.

```ts
editSettings: {
  mode: 'Batch',
  allowEditing: true,
  enableUndoRedo: true
},
toolbar: ['Add', 'Update', 'Delete', 'Undo', 'Redo'],
```

#### Control Undo/Redo Stack Limit

The `undoRedoLimit` property sets the maximum number of undo and redo actions kept in the stack. The default is `20`. When the limit is reached, the oldest action is removed.

Live docs differ: the live guide sets `undoRedoLimit` in Normal mode too, and it does not say the setting only applies to batch editing. The old text said it only applies to batch editing. Check your mode before you rely on it.

```ts
editSettings: {
  mode: 'Batch',
  allowEditing: true,
  enableUndoRedo: true,
  undoRedoLimit: 50 // Increase to 50 actions (default is 20)
},
```

### Cell Mode Notes

- Cell mode also needs `isPrimaryKey: true` on the unique column.
- `actionBegin` `requestType` values: `beginEdit` (edit), `add`, `save`, `delete`. Set `args.cancel = true` to stop the action.
- In cell mode `args.columnName` is available in `actionBegin` and `actionComplete`.
- Update a calculated cell after a save:

```ts
actionComplete: (args: SaveEventArgs) => {
  if (args.action === 'edit' && args.requestType === 'save' && (args.columnName === 'Quantity' || args.columnName === 'Price')) {
    grid.updateCell(args.index, 'Total', args.data.Quantity * args.data.Price);
  }
},
actionBegin: (args: EditEventArgs) => {
  if (args.requestType === 'beginEdit' && args.columnName === 'Total') args.cancel = true;
}
```

### Cancel Cell Editing Based on Condition

Cancel the edit operations for particular a cell based on specific conditions.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 },
    { field: 'Status', headerText: 'Status', width: 120 }
  ],
  editSettings: {
    mode: 'Cell',
    allowEditing: true
  },
  toolbar: ['Add', 'Update', 'Delete'],
  allowPaging: true
});

grid.appendTo('#grid');

grid.actionBegin = (args: any) => {
  if (args.requestType === 'beginEdit') {
      // Prevent editing completed orders
      if (args.rowData['Status'] === 'Completed') {
        args.cancel = true;
        alert('Cannot edit completed orders');
      }
      // Prevent editing specific columns
      if (args.columnName === 'OrderID') {
        args.cancel = true;
      }
    }
};
```

### Single-Click Cell Editing

Enable cell editing with a single click instead of double-click:
```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    mode: 'Cell',
    allowEditing: true
  },
  toolbar: ['Add', 'Update', 'Delete', 'Cancel'],
  allowPaging: true
});

grid.appendTo('#grid');

grid.created = () => {
  grid.getContentTable().addEventListener('click', (args: any) => {
    if (args.target.classList.contains('e-rowcell')) {
      const rowIndex = args.target.closest('tr').rowIndex;
      const colIndex = parseInt(args.target.getAttribute('aria-colindex')) - 1;
      grid.editCell(rowIndex, grid.getColumnByIndex(colIndex).field);
    }
  });
};
```

For arrow-key navigation in Batch mode, add a `keydown` listener in the `load` event. Find the next or previous cell and call `editCell` on it.

## Batch Editing Details

- Double-click a cell to edit it. Save with the toolbar **Update** button or call `grid.editModule.batchSave()`.
- `TAB` moves to the next editable cell. `Enter` moves to the next row's cell.
- `grid.updateCell(rowIndex, field, value)` updates a cell in batch mode.

### Update a column from another column

Use custom editors (`edit.create/read/write/destroy`) and call `grid.updateCell` in the editor's `change` event. Cancel editing of the calculated column in `cellEdit`.

```ts
write: (args: any) => {
  const rowIndex = (grid.getRowInfo(args.row) as any).rowIndex;
  priceObj = new NumericTextBox({
    value: args.rowData[args.column.field],
    change: (e: any) => grid.updateCell(rowIndex, 'TotalCost', e.value * args.rowData['UnitsInStock'])
  });
  priceObj.appendTo(priceElem);
}
// cellEdit: (args) => { if (args.columnName === 'TotalCost') args.cancel = true; }
```

### Cancel add, edit or delete on a condition

- `cellEdit`: set `args.cancel = true` to block cell edit. Use `args.rowData`, `args.value` or `args.columnName`.
- `beforeBatchAdd`: set `args.cancel = true` to block add.
- `beforeBatchDelete`: set `args.cancel = true` to block delete. `args.rowData` is available.

```ts
cellEdit: (args: CellEditArgs) => { if (args.rowData['Role'] === 'Admin') args.cancel = true; },
beforeBatchAdd: (args: BeforeBatchAddArgs) => { if (!isAddable) args.cancel = true; },
beforeBatchDelete: (args: BeforeBatchDeleteArgs) => { if (args.rowData['Role'] === 'Admin') args.cancel = true; }
```

### New row position

`editSettings.newRowPosition` is `'Top'` (default) or `'Bottom'`. It works in Normal and Batch modes. With `Bottom`, TAB at the last cell adds a new row below. With paging, the new row goes to the last page after save.

### Confirmation dialogs

- `editSettings.showConfirmDialog` (default `true`) shows a confirm dialog on save or cancel in Batch mode. It only applies to Batch mode.
- `editSettings.showDeleteConfirmDialog` (default `false`) shows a confirm dialog on delete.

### Save immediately after each cell edit

Set `showConfirmDialog: false` to avoid the dialog. Call `batchSave()` in `cellSaved`.

```ts
const grid = new Grid({
  dataSource: data,
  editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true, showConfirmDialog: false, mode: 'Batch' },
  toolbar: ['Add', 'Delete'],
  cellSaved: () => grid.editModule.batchSave(),
  columns: [ /* ... */ ]
});
```

## Inline (Normal) Editing Details

### Update a column from another column

Use `edit.params.change` on the numeric editors. Read the form with `ej2_instances[0].getInputElement(field)`. Mark the calculated column `allowEditing: false`.

```ts
{ field: 'UnitPrice', editType: 'numericedit', edit: { params: { change: () => calcTotal() } } },
{ field: 'UnitsInStock', editType: 'numericedit', edit: { params: { change: () => calcTotal() } } },
{ field: 'TotalCost', allowEditing: false, format: 'C2' }

function calcTotal() {
  const form = (grid.element.querySelector('form') as any).ej2_instances[0];
  form.getInputElement('TotalCost').value = form.getInputElement('UnitPrice').value * form.getInputElement('UnitsInStock').value;
}
```

### Cancel add, edit or delete on a condition

Use `actionBegin`. Check `requestType`: `beginEdit`, `add` or `delete`. Set `args.cancel = true`. For delete, the records are in `args.data[0]`.

```ts
actionBegin: (args: any) => {
  if (args.requestType === 'beginEdit' && args.rowData.Role === 'Admin') args.cancel = true;
  else if (args.requestType === 'delete' && args.data[0].Role === 'Admin') args.cancel = true;
  else if (args.requestType === 'add' && !isAddable) args.cancel = true;
}
```

To disable one row only, cancel `beginEdit` when `args.rowData.ShipCountry === 'France'`.

### CRUD from code

Works in Normal and Dialog modes.

| Method | Use |
|---|---|
| `addRecord(data?, index?)` | Add a record. Without data it opens an empty row. Default index is 0. |
| `startEdit()` | Edit the selected row. Select a row first. |
| `updateRow(index, data)` | Update a row in the data source. |
| `setCellValue(pkValue, field, value)` | Change a cell in the UI only. It is not saved to the data source. Use it for unbound or calculated columns. |
| `deleteRecord()` | Delete the selected row. |
| `deleteRow(tr)` | Delete a visible row by its `<tr>`. |
| `saveBulkChanges(changes, records, callback)` | Update many records in one call. |

### Default values for a new row

```ts
{ field: 'CustomerID', defaultValue: 'HANAR' }
```

### Delete confirmation

`editSettings.showDeleteConfirmDialog: true` (default `false`). It works in all edit modes.

### Delete multiple rows

Set `selectionSettings: { type: 'Multiple' }`. Then use the toolbar `Delete` item or the Delete key. Or loop in code:

```ts
grid.getSelectedRows().forEach((row) => grid.deleteRow(row as HTMLTableRowElement));
```

`deleteRecord()` with no arguments deletes the selected records.

### New row position

`newRowPosition: 'Top' | 'Bottom'`. It works in Normal and Batch modes. Change it at run time with `grid.editSettings.newRowPosition = 'Bottom'`.

### Always show an add row

```ts
editSettings: { allowAdding: true, allowEditing: true, newRowPosition: 'Top', showAddNewRow: true }
```

Save with Enter or the toolbar **Update**. Limits:

- Only for Normal (inline) mode.
- With virtual or infinite scroll, the blank row stays at the top.
- Not compatible with column virtualization.

### Focus a clicked cell when editing starts

Save the field in `recordDoubleClick`, then focus the editor in `actionComplete` on `beginEdit`.

```ts
recordDoubleClick: (e: any) => { fieldName = grid.getColumns()[e.cell.getAttribute('aria-colindex') - 1].field; },
actionComplete: (e: any) => {
  if (e.requestType === 'beginEdit') e.form.elements[grid.element.id + fieldName].focus();
}
```

### Single-click row edit

In `load`, add a `mouseup` listener on `grid.element`. On an `.e-rowcell`, call `grid.endEdit()` if `grid.isEdit`. Then call `grid.selectRow(index)` and `grid.startEdit(index)`. Read `index` from the cell's `index` attribute.

## Dialog Editing Details

### Customize the edit dialog

Use `actionComplete` for `beginEdit` or `add`. `args.dialog` is the Dialog instance.

```ts
actionComplete: (args: EditEventArgs) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') {
    const dialog = args.dialog;
    dialog.showCloseIcon = false;
    dialog.height = 300;
    dialog.width = 300;
    dialog.header = args.requestType === 'beginEdit' ? 'Edit Record of ' + args.rowData['CustomerID'] : 'New Customer';
  }
}
```

- The dialog has a `max-height` based on window height.
- Change button text with `L10n.load({ 'en-US': { grid: { SaveButton: 'Submit', CancelButton: 'Discard' } } })`.

### Custom footer buttons

```ts
actionComplete: (args: EditEventArgs) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') {
    args.dialog.buttons = [
      { buttonModel: { content: 'Discard', cssClass: 'e-primary' }, click: () => grid.editModule.closeEdit() },
      { buttonModel: { content: 'Submit', cssClass: 'e-success' }, click: () => grid.editModule.endEdit() }
    ];
    args.dialog.refresh();
  }
}
```

### Show or hide columns while editing

Change `column.visible` in `actionBegin`. Set it on `beginEdit` or `add`. Restore it on `save`.

### Wizard-like dialog

Use `editSettings.template` with several step containers. Hide the default footer: `args.dialog.element.querySelector('.e-footer-content').classList.add('e-hide')`. Validate each step with `form.ej2_instances[0].validate(name)`. Call `grid.endEdit()` on the last step.

## Edit Configuration

### Edit Triggers

Edit can be triggered via double-click, toolbar buttons, keyboard, or programmatically:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    allowEditOnDblClick: true,  // Enable double-click editing
    allowEditing: true,
    mode: 'Dialog'
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel']
});

grid.appendTo('#grid');
```

### Primary Key Requirement

Always mark the primary key column:

```ts
{ field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true }
```

### Read-Only Columns

```ts
{ field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true, allowEditing: false }
```

### Edit Type Configuration

Use `editType` to choose the editor. If `editType` is not set, the grid uses `stringedit` (TextBox). Customize the editor with `edit.params`. Params accept the properties of the underlying control.

| Edit type value | Control | Used for |
|---|---|---|
| `stringedit` | TextBox | string columns |
| `numericedit` | NumericTextBox | number columns |
| `dropdownedit` | DropDownList | string columns |
| `booleanedit` | CheckBox | boolean columns |
| `datepickeredit` | DatePicker | date columns |
| `datetimepickeredit` | DateTimePicker | date-time columns |

```ts
{ field: 'CustomerName', headerText: 'Customer Name', editType: 'stringedit', edit: { params: { showClearButton: true } } },
{ field: 'Freight', headerText: 'Freight', editType: 'numericedit', edit: { params: { decimals: 2, showSpinButton: false } } },
{ field: 'ShipCountry', headerText: 'Ship Country', editType: 'dropdownedit', edit: { params: { allowFiltering: true, popupHeight: 120 } } },
{ field: 'OrderDate', headerText: 'Order Date', editType: 'datepickeredit', format: 'yMd', edit: { params: { showTodayButton: false } } },
{ field: 'OrderTime', headerText: 'Order Time', editType: 'datetimepickeredit', edit: { params: { format: 'MM-dd-yyyy hh:mm aa' } } },
{ field: 'Verified', headerText: 'Verified', editType: 'booleanedit', displayAsCheckBox: true }
```

#### Whole numbers only in NumericTextBox

```ts
{ field: 'Freight', editType: 'numericedit', edit: { params: { validateDecimalOnType: true, decimals: 0, format: 'N' } } }
```

#### Custom DropDownList data source

Set `dataSource`, `fields` and a new `query` in the params.

```ts
import { DataManager, Query } from '@syncfusion/ej2-data';

{
  field: 'ShipCountry', editType: 'dropdownedit',
  edit: {
    params: {
      dataSource: new DataManager(country),
      fields: { text: 'countryName', value: 'countryName' },
      query: new Query(),
      actionComplete: () => false
    }
  }
}
```

#### Open the DropDownList popup on edit

In `actionComplete`, when `requestType` is `beginEdit`, get the instance and call `showPopup()`:

```ts
const dd = (args.form.querySelector('.e-dropdownlist') as any).ej2_instances[0];
dd.element.focus();
dd.showPopup();
```

#### Dynamic minimum date in DatePicker

Set the params in `actionBegin` on `beginEdit`:

```ts
actionBegin: (args: any) => {
  if (args.requestType === 'beginEdit') {
    const col = grid.getColumnByField('OrderDate');
    col.edit.params = { min: args.rowData['OrderDate'] };
  }
}
```

#### Access editor instances

In `actionComplete` (`beginEdit` or `add`), find the editor element in `args.row` and read `ej2_instances[0]`:

```ts
const el = args.row.querySelector('.e-numerictextbox') as any;
if (el) { el.ej2_instances[0].max = 1000; }
```

#### Custom cell editors (create, write, read, destroy)

Use `edit` with four functions to render any control.

- `create`: creates and returns the element.
- `write`: builds the control and sets the value. It gets `args.rowData`.
- `read`: returns the value on save.
- `destroy`: destroys the control.

```ts
import { TextBox } from '@syncfusion/ej2-inputs';

let elem: HTMLElement; let obj: TextBox;
{
  field: 'ShipAddress', headerText: 'Ship Address',
  edit: {
    create: () => { elem = document.createElement('textarea'); return elem; },
    write: (args: any) => { obj = new TextBox({ multiline: true, value: args.rowData.ShipAddress }); obj.appendTo(elem); },
    read: () => obj.value,
    destroy: () => obj.destroy()
  }
}
```

> In a multiline editor, Enter saves the row. Use Shift+Enter for a new line, or stop propagation of the Enter key in the control's `focus` event.

## Validation

### Column Validation Rules

Always match the validation rule to the column's data type. Using the wrong rule causes incorrect validation messages (e.g., applying `min`/`max` to a string column shows a number-based message like "ShipName must be at least 3" instead of "must have at least 3 characters").

```ts
// ✅ Number column — use min/max
{
  field: 'Freight',
  headerText: 'Freight',
  width: 100,
  type: 'number',
  validationRules: { required: true, min: 0, max: 10000 }
}

// ✅ String column — use minLength/maxLength, NOT min/max
{
  field: 'CustomerID',
  headerText: 'Customer ID',
  width: 120,
  type: 'string',
  validationRules: { required: true, minLength: 5, maxLength: 5 }
}

// ✅ Date column — only required applies
{
  field: 'OrderDate',
  headerText: 'Order Date',
  width: 130,
  type: 'date',
  format: 'yMd',
  validationRules: { required: true }
}

// ❌ Wrong — min/max applied to a string column produces wrong message
// { field: 'ShipName', validationRules: { min: 3 } }

// ❌ Wrong — minLength/maxLength applied to a number column produces wrong message
// { field: 'Freight', validationRules: { minLength: 1 } }
```

### Validation Rules Reference

| Rule | Applies to | Description | Example |
|------|-----------|-------------|---------|
| `required` | All types | Field must not be empty | `{ required: true }` |
| `minLength` | **String only** | Minimum character count | `{ minLength: 3 }` |
| `maxLength` | **String only** | Maximum character count | `{ maxLength: 50 }` |
| `min` | **Number only** | Minimum numeric value | `{ min: 0 }` |
| `max` | **Number only** | Maximum numeric value | `{ max: 10000 }` |

### Basic Validation

```ts
import { Grid, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Edit);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    {
      field: 'CustomerName',
      headerText: 'Customer Name',
      width: 150,
      validationRules: { required: true, minLength: 3, maxLength: 50 }
    },
    {
      field: 'Freight',
      headerText: 'Freight',
      type: 'number',
      width: 120,
      validationRules: { required: true, min: 0, max: 1000 }
    }
  ],
  editSettings: { mode: 'Dialog' }
});

grid.appendTo('#grid');
```

### Custom Validation

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  beforeSave: (args: any) => {
    const rowData = args.data;
    
    // Validate Freight amount
    if (rowData.Freight > 5000) {
      args.cancel = true;
      alert('Freight exceeds maximum limit of 5000');
      return;
    }
    
    // Validate customer name
    if (!rowData.CustomerName || rowData.CustomerName.trim() === '') {
      args.cancel = true;
      alert('Customer name is required');
      return;
    }
  },
  editSettings: { mode: 'Dialog' }
});

grid.appendTo('#grid');
```

## Advanced Editing

### Command Column Editing

Add action buttons to each row:

```ts
import { Grid, Edit, Toolbar, CommandColumn } from '@syncfusion/ej2-grids';

Grid.Inject(Edit, Toolbar, CommandColumn);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 },
    {
      field: 'Action',
      headerText: 'Action',
      width: 150,
      commands: [
        { type: 'Edit', buttonOption: { cssClass: 'e-flat' } },
        { type: 'Delete', buttonOption: { cssClass: 'e-flat' } },
        { type: 'Save', buttonOption: { cssClass: 'e-flat' } },
        { type: 'Cancel', buttonOption: { cssClass: 'e-flat' } }
      ]
    }
  ],
  editSettings: { allowEditing: true, allowDeleting: true, mode: 'Dialog' },
  allowPaging: true
});

grid.appendTo('#grid');
```

### Custom Command Buttons

```ts
const archiveRecord = (args: any) => {
  console.log('Archive:', args.rowData);
  // Custom archive logic
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    {
      field: 'Action',
      headerText: 'Action',
      width: 200,
      commands: [
        { type: 'Edit', buttonOption: { iconCss: 'e-icons e-edit' } },
        { type: 'Delete', buttonOption: { iconCss: 'e-icons e-delete' } },
        { type: 'Save', buttonOption: { iconCss: 'e-icons e-save' } },
        { type: 'Cancel', buttonOption: { iconCss: 'e-icons e-cancel' } },
        {
          buttonOption: {
            content: 'Archive',
            iconCss: 'e-icons e-archive',
            click: archiveRecord
          }
        }
      ]
    }
  ],
  editSettings: { mode: 'Normal', allowEditing: true, allowDeleting: true }
});

grid.appendTo('#grid');
```

### Batch Editing with Validation

```ts
const getChanges = () => {
  const changedRecords = grid.getBatchChanges();
  console.log('Changed Records:', changedRecords);
  // Send to server
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    mode: 'Batch',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Delete', 'Update', 'Cancel']
});

grid.appendTo('#grid');

// Get all changes
const batchChanges = grid.getBatchChanges();
```

### Edit Events

Handle edit lifecycle events:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  editSettings: { mode: 'Dialog', allowEditing: true },
  actionBegin: (args: any) => {
    if (args.requestType === 'save') {
      console.log('Before save:', args.data);
    } else if (args.requestType === 'beginEdit') {
      console.log('Edit started:', args.rowData);
    } else if (args.requestType === 'add') {
      console.log('Add started');
    }
  },
  actionComplete: (args: any) => {
    if (args.requestType === 'save') {
      console.log('Save completed');
    } else if (args.requestType === 'cancel') {
      console.log('Edit cancelled');
    }
  },
  actionFailure: (args: any) => {
    console.error('Action failed:', args.error);
  }
});

grid.appendTo('#grid');
```

### Edit Row Selection

Customize which rows can be edited:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ],
  editSettings: { mode: 'Dialog', allowEditing: true },
  actionBegin: (args: any) => {
    if (args.requestType === 'beginEdit') {
      const data = args.rowData;
      
      // Prevent editing of completed orders
      if (data.Status === 'Completed') {
        args.cancel = true;
        alert('Cannot edit completed orders');
      }
    }
  }
});

grid.appendTo('#grid');
```

### Custom Edit Dialog Templates

Set `editSettings.template` to a script element ID or an HTML string. It works with `mode: 'Dialog'` or `'Normal'` (inline). Use it to add editors that are not in the column model.

```html
<script id="dialogtemplate" type="text/x-template">
  <div>
    <input id="OrderID" name="OrderID" type="text"
      value=${if(isAdd)} '' ${else} ${OrderID} ${/if}
      ${if(isAdd)} '' ${else} disabled ${/if} />
    <input id="CustomerID" name="CustomerID" type="text" value=${if(isAdd)} '' ${else} ${CustomerID} ${/if} />
    <input id="Freight" name="Freight" value=${if(isAdd)} '' ${else} ${Freight} ${/if} />
  </div>
</script>
```

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog', template: '#dialogtemplate' },
  toolbar: ['Add', 'Edit', 'Delete']
});
grid.appendTo('#grid');
```

Rules for template editing:

- Every form editor must have a `name` attribute.
- `isAdd` is available in the template. It is `true` for a new record.
- Turn inputs into controls in `actionComplete` when `requestType` is `beginEdit` or `add`. Use `args.form.elements.namedItem('Field')`.
- Read or format a value in `actionBegin` when `requestType` is `save`: `args.data['Freight'] = parseFloat(args.form.querySelector('#Freight').value)`.
- Set focus in `actionComplete` on `beginEdit`: `(args.form.elements.namedItem('CustomerID') as HTMLInputElement).focus()`.
- Add rules for fields not in the column model: `args.form.ej2_instances[0].addRules('Freight', { max: 500 })`.
- Disable default validation: `args.form.ej2_instances[0].rules = {}`.
- A Tab control can be rendered in the template. Create it in `actionComplete`. Validate each tab with `form.ej2_instances[0].validate(name)`. Call `grid.endEdit()` on submit.

```ts
actionComplete: (args: DialogEditEventArgs) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') {
    new DropDownList({
      value: args.rowData.ShipCountry, dataSource: countryData,
      fields: { text: 'ShipCountry', value: 'ShipCountry' }, placeholder: 'Ship Country'
    }, args.form.elements.namedItem('ShipCountry') as HTMLInputElement);
  }
}
```

### Remote Editing with Server Persistence

The `DataManager` sends all CRUD calls to the server. Pick the adaptor that matches your service: `UrlAdaptor`, `ODataV4Adaptor`, `WebApiAdaptor`, `RemoteSaveAdaptor` (client-side data operations, server-side CRUD), `WebMethodAdaptor` or `GraphQLAdaptor`. See [adaptors.md](adaptors.md).

```ts
import { Grid, Edit, Toolbar } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Edit, Toolbar);

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor(),
    insertUrl: 'url',
    updateUrl: 'url',
    removeUrl: 'url',
    batchUrl: 'url/batch'
  }),
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  editSettings: {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true,
    mode: 'Batch'
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  actionFailure: (args: any) => {
    console.error('Server error:', args.error);
  }
});

grid.appendTo('#grid');
```

### Cell Edit Event

Handle cell edit start event:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100, allowEditing: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  cellEdit: (args: any) => {
    if (args.columnName === 'Freight') {
      // Only allow editing if specific condition is met
      if (args.rowData.Status !== 'Completed') {
        args.cancel = true;
        alert('Cannot edit completed records');
      }
    }
  },
  editSettings: { mode: 'Normal', allowEditing: true }
});

grid.appendTo('#grid');
```

### Grid State Persistence with Editing

> 🔒 **Security Warning:** `localStorage` and `sessionStorage` store data **unencrypted** in the browser. **Never store sensitive data** (passwords, tokens, PII, payment info, user secrets, authentication credentials) in persisted Grid state. State persistence is safe for **UI state only** (expand/collapse state, page number, sort order, column visibility, filter selections). For sensitive configuration or user data, use secure server-side session storage instead.

Save and restore grid state:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  editSettings: { mode: 'Dialog', allowEditing: true }
});

grid.appendTo('#grid');

// Save grid state
const saveGridState = () => {
  const state = {
    pageSettings: grid.pageSettings,
    sortSettings: grid.sortSettings,
    filterSettings: grid.filterSettings,
    groupSettings: grid.groupSettings
  };
  localStorage.setItem('gridState', JSON.stringify(state));
};

// Restore grid state
const restoreGridState = () => {
  const state = JSON.parse(localStorage.getItem('gridState') || '{}');
  if (state) {
    grid.pageSettings = state.pageSettings;
    grid.sortSettings = state.sortSettings;
    grid.filterSettings = state.filterSettings;
    grid.groupSettings = state.groupSettings;
  }
};

restoreGridState();
```

### Error Handling

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  editSettings: { mode: 'Dialog', allowEditing: true },
  actionFailure: (args: any) => {
    console.error('Edit action failed:', args.error);
    alert('Error: ' + args.error.message);
  }
});

grid.appendTo('#grid');
```
