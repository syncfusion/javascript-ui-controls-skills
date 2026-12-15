# Context Menu in JavaScript Grid

## Table of Contents
- [Overview](#overview)
- [Enable Context Menu](#enable-context-menu)
- [Built-in Context Menu](#built-in-context-menu)
  - [Built-in Menu Items](#built-in-menu-items)
- [Custom Context Menu](#custom-context-menu)
  - [Add Custom Menu Items](#add-custom-menu-items)
- [Custom Context Menu Items](#custom-context-menu-items)
- [Event Handling](#event-handling)
- [Show Context Menu on Left Click](#show-context-menu-on-left-click)
- [Programmatic Trigger](#programmatic-trigger)
- [Notes](#notes)

## When to Use This Reference

- Add right-click context menus for grid headers, content, and the pager
- Provide quick access to common grid operations
- Add custom menu items and handle their clicks
- Show the context menu on left click instead of right click

## Overview

The context menu opens when a user right-clicks in the grid. It gives quick access to actions such as sorting, grouping, editing, copying, and exporting.

The grid has three menu areas. Each area has its own default items:

- **Header:** right-click on the column header.
- **Content:** right-click on the grid content.
- **Pager:** right-click on the pager.

Use the `contextMenuItems` property to show the default items or your own items.

## Enable Context Menu

Inject the `ContextMenu` module and list the items you want in `contextMenuItems`.

```ts
import { Grid, ContextMenu, Page, Sort, ExcelExport, PdfExport } from '@syncfusion/ej2-grids';

Grid.Inject(ContextMenu, Page, Sort, ExcelExport, PdfExport);

const grid = new Grid({
  dataSource: data,
  allowSorting: true,
  allowPaging: true,
  allowGrouping: true,
  allowPdfExport: true,
  allowExcelExport: true,
  editSettings: { allowEditing: true, allowDeleting: true },
  contextMenuItems: ['AutoFit', 'AutoFitAll', 'SortAscending', 'SortDescending', 'Copy', 'Edit', 'Delete', 'Save', 'Cancel', 'PdfExport', 'ExcelExport', 'CsvExport', 'FirstPage', 'PrevPage', 'LastPage', 'NextPage', 'Group', 'Ungroup'],
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120, textAlign: 'Right' },
    { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2', textAlign: 'Right' }
  ]
});

grid.appendTo('#Grid');
```

## Built-in Context Menu

### Built-in Menu Items

The grid has built-in items that you can list in `contextMenuItems`. The tables below describe each item by area.

```ts
const contextMenuItems: string[] = [
  'Copy',              // Copy selected records to the clipboard
  'CopyWithHeader',    // Not verified against the live docs
  'ExcelExport',       // Export the grid data as an Excel document
  'PdfExport',         // Export the grid data as a PDF document
  'CsvExport',         // Export the grid data as a CSV document
  'Edit',              // Edit the selected record
  'Delete',            // Delete the selected record
  'Save',              // Save the changes to the edited record
  'Cancel'             // Cancel the edit and revert the changes
];

const grid: Grid = new Grid({
  dataSource: data,
  contextMenuItems,
  allowPaging: true,
  allowSorting: true,
  allowFiltering: true,
  columns: [/* ... */],
  contextMenuClick: onContextMenuClick
});

grid.appendTo('#Grid');
```

Live docs differ: the older text described `ExcelExport` and `PdfExport` as exporting the selection. The live docs say they export the grid data. The live docs do not list `CopyWithHeader`. The live docs use a custom item that calls `grid.copy(true)` for copy with headers. See Custom Context Menu below.

### Header Items

| Item | Description |
|------|-------------|
| `AutoFit` | Adjust the column width to fit the content. |
| `AutoFitAll` | Adjust all column widths to fit their content. |
| `Group` | Group the data by the current column. |
| `Ungroup` | Remove grouping for the current column. |
| `SortAscending` | Sort the current column in ascending order. |
| `SortDescending` | Sort the current column in descending order. |

### Content Items

| Item | Description |
|------|-------------|
| `Edit` | Edit the selected record. |
| `Delete` | Delete the selected record. |
| `Save` | Save the changes to the edited record. |
| `Cancel` | Cancel the edit and revert the changes. |
| `Copy` | Copy the selected records to the clipboard. |
| `PdfExport` | Export the grid data as a PDF document. |
| `ExcelExport` | Export the grid data as an Excel document. |
| `CsvExport` | Export the grid data as a CSV document. |

### Pager Items

| Item | Description |
|------|-------------|
| `FirstPage` | Go to the first page. |
| `PrevPage` | Go to the previous page. |
| `LastPage` | Go to the last page. |
| `NextPage` | Go to the next page. |

For exports, inject `ExcelExport`, `PdfExport`, or `CsvExport` as needed.

## Custom Context Menu

You can add your own items to the context menu. The items below are in the menu next to the default ones. Handle their clicks in `contextMenuClick`. The section Custom Context Menu Items below has more options.

### Add Custom Menu Items

You can create custom context menu items with personalized actions:

Live docs differ: the live docs set `target` to `'.e-content'`, not `'.e-gridcontent'`. The live docs also copy with `grid.copy()` and `grid.copy(true)`, not `grid.copyRows()`. The sample below uses the live names. The items `View Details`, `Send Email` and `Generate Report` have no handler in this sample.

```ts
const customContextMenu: object[] = [
  {
    text: 'Copy',
    target: '.e-content',
    id: 'grid-copy'
  },
  {
    text: 'View Details',
    target: '.e-content',
    id: 'grid-details'
  },
  {
    text: 'Send Email',
    target: '.e-content',
    id: 'grid-email'
  },
  {
    text: 'Generate Report',
    target: '.e-content',
    id: 'grid-report'
  }
];

const grid: Grid = new Grid({
  dataSource: data,
  contextMenuItems: customContextMenu,
  columns: [/* ... */],
  contextMenuClick: (args: any) => {
    if (args.item.id === 'grid-copy') {
      grid.copy();
    }
  }
});

grid.appendTo('#Grid');
```

## Custom Context Menu Items

Set `contextMenuItems` to an array of objects. Each object needs `text`, `target` and `id`. The `target` is a CSS selector for the area where the item shows, such as `'.e-content'`. Handle the click in `contextMenuClick`.

```ts
import { Grid, ContextMenu, Page } from '@syncfusion/ej2-grids';
import { MenuEventArgs } from '@syncfusion/ej2-navigations';

Grid.Inject(ContextMenu, Page);

const grid = new Grid({
  dataSource: employeeData,
  allowSelection: true,
  allowPaging: true,
  contextMenuItems: [{ text: 'Copy with headers', target: '.e-content', id: 'copywithheader' }],
  contextMenuClick: (args: MenuEventArgs) => {
    if (args.item.id === 'copywithheader') {
      grid.copy(true); // true copies the column headers too
    }
  },
  columns: [
    { field: 'EmployeeID', headerText: 'Employee ID', textAlign: 'Right', width: 120, isPrimaryKey: true },
    { field: 'FirstName', headerText: 'First Name', width: 120 }
  ]
});

grid.appendTo('#Grid');
```

You can mix default item names and custom objects in one array. Use the default names as strings.

### Context Menu with Icons

Enhance menu items with visual icons for better user experience. Set `iconCss` on each custom item.

Not verified against the live docs: the `iconCss` property on custom items.

```ts
const contextMenuItems: object[] = [
  {
    text: 'Copy',
    iconCss: 'e-icons e-copy',
    target: '.e-gridcontent',
    id: 'grid-copy'
  },
  {
    text: 'Edit',
    iconCss: 'e-icons e-edit',
    target: '.e-gridcontent',
    id: 'grid-edit'
  },
  {
    text: 'Delete',
    iconCss: 'e-icons e-delete',
    target: '.e-gridcontent',
    id: 'grid-delete'
  }
];

const grid: Grid = new Grid({
  dataSource: data,
  contextMenuItems,
  editSettings: { allowEditing: true, allowDeleting: true },
  contextMenuClick: customClick,
  columns: [/* ... */]
});

grid.appendTo('#Grid');
```

### Submenu Items

Organize context menu items into submenus for better structure. Nest child items in an `items` array.

Not verified against the live docs: the nested `items` array on grid custom items.

```ts
const contextMenuItems: object[] = [
  {
    text: 'Export',
    id: 'grid-export',
    items: [
      { text: 'Excel', id: 'grid-excel' },
      { text: 'PDF', id: 'grid-pdf' },
      { text: 'CSV', id: 'grid-csv' }
    ]
  },
  {
    text: 'Tools',
    id: 'grid-tools',
    items: [
      { text: 'Sort', id: 'grid-sort' },
      { text: 'Filter', id: 'grid-filter' }
    ]
  }
];

const grid: Grid = new Grid({
  dataSource: data,
  contextMenuItems,
  columns: [/* ... */],
  contextMenuClick: (args: any) => {
    switch (args.item.id) {
      case 'grid-excel':
        grid.excelExport();
        break;
      case 'grid-pdf':
        grid.pdfExport();
        break;
      case 'grid-csv':
        grid.csvExport();
        break;
      case 'grid-sort':
        // Handle sort action
        break;
      case 'grid-filter':
        // Handle filter action
        break;
    }
  }
});

grid.appendTo('#Grid');
```

## Event Handling

### Handle Context Menu Click

`contextMenuClick` runs when a menu item is clicked. Check `args.item.id` to find the item.

```ts
const grid = new Grid({
  dataSource: data,
  contextMenuItems: [
    { text: 'Copy with headers', target: '.e-content', id: 'copywithheader' },
    { text: 'Show Details', target: '.e-content', id: 'show-details' }
  ],
  contextMenuClick: (args: MenuEventArgs) => {
    if (args.item.id === 'copywithheader') {
      grid.copy(true);
    }
    if (args.item.id === 'show-details') {
      const selectedRecords = grid.getSelectedRecords();
      if (selectedRecords.length > 0) {
        console.log(selectedRecords[0]);
      }
    }
  },
  columns: [...]
});
```

### Context Menu Before Open

The context menu `beforeOpen` event is on the context menu module. Set it in the grid `created` event. Inside it, call `grid.contextMenuModule.contextMenuBeforeOpen(args)`. The live sample does this to change how the menu opens. Use it for conditional logic, for example to check `args.event`.

```ts
const grid = new Grid({
  dataSource: data,
  contextMenuItems: ['SortAscending', 'SortDescending', 'ExcelExport'],
  created: () => {
    grid.contextMenuModule.contextMenu.beforeOpen = (args: any) => {
      // Adjust args here, then call the grid handler
      grid.contextMenuModule.contextMenuBeforeOpen(args);
    };
  },
  columns: [...]
});
```

## Show Context Menu on Left Click

The grid can show the context menu on a left click. The live sample does this in three steps:

1. In the `created` event, set the context menu `beforeOpen` handler. Cancel the default right-click open.
2. Listen for the grid `click` event and save the click position.
3. Call `contextMenu.open` with that position.

```ts
import { Grid, ContextMenu, Page, Sort, ExcelExport, PdfExport } from '@syncfusion/ej2-grids';
import { BeforeOpenCloseMenuEventArgs } from '@syncfusion/ej2-navigations';

Grid.Inject(Page, ContextMenu, ExcelExport, PdfExport, Sort);

let values: any;

const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  allowSorting: true,
  allowPdfExport: true,
  allowExcelExport: true,
  contextMenuItems: ['SortAscending', 'SortDescending', 'PdfExport', 'ExcelExport', 'FirstPage', 'PrevPage', 'LastPage', 'NextPage'],
  columns: [...],
  created: () => {
    grid.contextMenuModule.contextMenu.beforeOpen = (args: BeforeOpenCloseMenuEventArgs) => {
      if (args.event && args.event.which === 3) {
        args.cancel = true; // Stop the right-click menu
      }
      args.event = values;
      grid.contextMenuModule.contextMenuBeforeOpen(args);
    };
  }
});

grid.appendTo('#Grid');

(document.getElementById('Grid') as HTMLElement).onclick = (event: MouseEvent) => {
  values = event;
  grid.contextMenuModule.contextMenu.open(
    values.pageY + pageYOffset,
    values.pageX + pageXOffset
  );
};
```

## Programmatic Trigger

Open the context menu from code with `contextMenu.open`. Pass the top and left position in pixels. The live left-click sample calls `open` with the click position.

```ts
document.getElementById('openMenu')?.addEventListener('click', (): void => {
  grid.contextMenuModule.contextMenu.open(100, 100);
});
```

## Notes

- The live samples inject `ContextMenu` with `Grid.Inject`. Inject the export modules too if the menu uses exports.
- Use `id` on each custom item. Check `args.item.id` in `contextMenuClick`.
- `target` sets the area where a custom item shows. The live sample uses `'.e-content'`.
- The left-click sample is shortened. It keeps only the lines that open the menu.
