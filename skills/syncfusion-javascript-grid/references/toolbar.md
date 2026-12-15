---
name: toolbar
description: 'Toolbar in Syncfusion Grid: built-in toolbar items, custom toolbars, event handling, export actions.'
---

# Toolbar

## Table of Contents
- [Overview](#overview)
- [Mandatory Rules](#mandatory-rules)
  - [Rule 1: Set a Grid ID When You Check Toolbar Item IDs](#rule-1-set-a-grid-id-when-you-check-toolbar-item-ids)
  - [Rule 1: Grid ID is REQUIRED for Toolbar Click Events (Export/Import)](#rule-1-grid-id-is-required-for-toolbar-click-events-exportimport)
- [Built-in Toolbar Items](#built-in-toolbar-items)
- [Show Only Icons](#show-only-icons)
- [Enable or Disable Toolbar Items](#enable-or-disable-toolbar-items)
- [Toolbar at the Bottom of the Grid](#toolbar-at-the-bottom-of-the-grid)
- [Custom Toolbar](#custom-toolbar)
- [Custom Toolbar Template](#custom-toolbar-template)
- [Event Handling](#event-handling)
- [Advanced Toolbar Patterns](#advanced-toolbar-patterns)
- [Toolbar Button Styling](#toolbar-button-styling)
- [Toolbar with Styling](#toolbar-with-styling)

## When to Use This Reference

- Add toolbar buttons for grid operations
- Configure built-in toolbar items (Add, Edit, Delete)
- Create custom toolbar buttons with icons
- Handle toolbar button clicks and commands
- Implement context-aware toolbar visibility

## Overview

The toolbar provides quick access to common grid operations like CRUD, export, and custom actions. It supports both built-in items and custom components for enhanced productivity.

---

## Mandatory Rules

### Rule 1: Set a Grid ID When You Check Toolbar Item IDs

The id of a built-in toolbar item is the grid id, an underscore, and the item name. For example, the live sample checks `args.item.id === 'Grid_Expand'`. If the grid has no `id`, these checks do not match. Set an `id` on the Grid instance when your `toolbarClick` handler checks item IDs.

The live samples show `Grid_add`, `Grid_Expand` and `Grid_Collapse`. For other built-in items, log `args.item.id` once to confirm the exact ID before you use it.

❌ **WRONG** - No ID, toolbar event cannot find the grid:
```ts
const grid = new Grid({
  dataSource: data,
  toolbar: ['ExcelExport', 'PdfExport']
});

grid.appendTo('#grid');
```

✅ **CORRECT** - ID attribute provided:
```ts
import { Grid, Toolbar, ExcelExport, PdfExport } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, ExcelExport, PdfExport);

const grid = new Grid({
  id: 'grid',
  dataSource: data,
  toolbar: ['ExcelExport', 'PdfExport'],
  toolbarClick: onToolbarClick
});

grid.appendTo('#grid');
```

### Rule 1: Grid ID is REQUIRED for Toolbar Click Events (Export/Import)

This is the older name for Rule 1 above. It has the same rule and the same sample, so the sample is merged into the section above.

When you use toolbar click events for export (Excel, PDF) or custom actions, set an `id` on the Grid instance. The live docs say the built-in item id is the grid id, an underscore and the item name. Without an `id`, the item ids are not predictable.

Live docs differ: they do not say that export events fail without an `id`. They use the id only to build the item ids. Not verified against the live docs as a hard requirement for export.

---

## Built-in Toolbar Items

### Add Standard Toolbar

```ts
import { Grid, Toolbar, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  editSettings: { mode: 'Dialog' }
});

grid.appendTo('#grid');
```

### Available Toolbar Items

```ts
const toolbarItems = [
  'Add',           // Add new record
  'Edit',          // Edit selected record
  'Delete',        // Delete selected record
  'Update',        // Save changes
  'Cancel',        // Cancel editing
  'Search',        // Search box
  'ExcelExport',   // Export to Excel
  'PdfExport',     // Export to PDF
  'CsvExport',     // Export to CSV
  'Print',         // Print grid
  'ColumnChooser', // Show or hide columns
  'Expand',        // Expand all groups (needs grouping)
  'Collapse'       // Collapse all groups (needs grouping)
];

import { Grid, Toolbar, Edit, ExcelExport, PdfExport } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit, ExcelExport, PdfExport);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  toolbar: toolbarItems,
  editSettings: { mode: 'Dialog' }
});

grid.appendTo('#grid');
```

### Show Only Icons

Hide the text part of the built-in toolbar buttons with CSS. The live sample uses this rule.

```css
.e-grid .e-toolbar .e-tbar-btn-text,
.e-grid .e-toolbar .e-toolbar-items .e-toolbar-item .e-tbar-btn-text {
  display: none;
}
```

### Enable or Disable Toolbar Items

Use `toolbarModule.enableItems` with the item IDs. It takes an array of IDs and a boolean. `false` disables the items and `true` enables them. The live sample uses the IDs `Grid_Collapse` and `Grid_Expand`.

```ts
const grid = new Grid({
  id: 'Grid',
  dataSource: data,
  toolbar: ['Expand', 'Collapse'],
  allowGrouping: true,
  groupSettings: { columns: ['CustomerID'] },
  toolbarClick: (args: any) => {
    if (args.item.id === 'Grid_Collapse') {
      grid.groupModule.collapseAll();
    }
    if (args.item.id === 'Grid_Expand') {
      grid.groupModule.expandAll();
    }
  }
});

grid.appendTo('#Grid');

// Disable the two items
grid.toolbarModule.enableItems(['Grid_Collapse', 'Grid_Expand'], false);

// Enable them again
grid.toolbarModule.enableItems(['Grid_Collapse', 'Grid_Expand'], true);
```

### Toolbar at the Bottom of the Grid

Use the `created` event to move the toolbar element below the grid. The live sample appends the toolbar element to `grid.element`. The code below is shortened to that step.

```ts
const grid = new Grid({
  dataSource: data,
  toolbar: ['Print', 'Search'],
  created: () => {
    grid.element.appendChild(toolbar); // toolbar: a Syncfusion Toolbar object created elsewhere
  },
  columns: [...]
});

grid.appendTo('#Grid');
```

### Edit Toolbar Setup

```ts
import { Grid, Toolbar, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'],
  editSettings: {
    mode: 'Dialog',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  }
});

grid.appendTo('#grid');
```

---

## Custom Toolbar

### Add Custom Button

```ts
import { Grid, Toolbar } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar);

let gridInstance: Grid;

const customToolbar = [
  'Add',
  'Edit',
  'Delete',
  {
    text: 'Refresh',
    tooltipText: 'Refresh Data',
    prefixIcon: 'e-icons e-refresh',
    id: 'grid-refresh',
    align: 'Right'
  }
];

const toolbarClick = (args: any) => {
  if (args.item.id === 'grid-refresh') {
    gridInstance.refresh();
  }
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  toolbar: customToolbar,
  toolbarClick: toolbarClick
});

grid.appendTo('#grid');
gridInstance = grid;
```

---

### Custom Toolbar Template

Set `toolbarTemplate` to an element selector to render your own toolbar. Use the grid methods in the click handlers. The live sample passes a Syncfusion Toolbar with `clicked` set. Its handler finds the button that was clicked with `args.originalEvent.target`.

```ts
const grid = new Grid({
  dataSource: data,
  toolbarTemplate: '#toolbar-template',
  allowGrouping: true,
  groupSettings: { columns: ['CustomerID'] },
  columns: [...],
  height: 200
});

grid.appendTo('#Grid');

// In the template's click handler
const target = (args.originalEvent.target as HTMLElement).closest('button');
if (target.id === 'expand') {
  grid.groupModule.expandAll();
}
```

## Event Handling

### Handle Toolbar Click Events

```ts
import { Grid, Toolbar, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit);

let gridInstance: Grid;

const toolbarClick = (args: any) => {
  if (args.item.id === 'Grid_add') {
    console.log('Add button clicked');
  }
  if (args.item.id === 'Grid_delete') {
    console.log('Delete button clicked');
  }
  if (args.item.id === 'grid-search') {
    console.log('Search:', args.value);
  }
};

const grid = new Grid({
  id: 'Grid',
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  toolbar: ['Add', 'Edit', 'Delete', 'Search'],
  toolbarClick: toolbarClick,
  editSettings: { mode: 'Dialog' }
});

grid.appendTo('#grid');
gridInstance = grid;
```

### Disable Toolbar Items

```ts
import { Grid, Toolbar, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit);

let gridInstance: Grid;

const actionComplete = (args: any) => {
  if (args.requestType === 'save') {
    // Disable delete after save (confirm the item id with args.item.id first)
    gridInstance.toolbarModule.enableItems(['Grid_delete'], false);
  }
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 }
  ],
  toolbar: ['Add', 'Edit', 'Delete'],
  actionComplete: actionComplete,
  editSettings: { mode: 'Dialog' }
});

grid.appendTo('#grid');
gridInstance = grid;
```

### Conditional Toolbar Items

```ts
import { Grid, Toolbar, Edit, ExcelExport } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit, ExcelExport);

const userRole = 'editor'; // 'viewer', 'editor', 'admin'

const getToolbarItems = () => {
  const items = ['Add', 'Edit'];

  if (userRole === 'admin') {
    items.push('Delete');
  }

  items.push('Search', 'ExcelExport');
  return items;
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  toolbar: getToolbarItems(),
  editSettings: { mode: 'Dialog' }
});

grid.appendTo('#grid');
```

---

## Advanced Toolbar Patterns

### Role-Based Conditional Toolbar

```ts
import { Grid, Toolbar, Edit, ExcelExport, PdfExport } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit, ExcelExport, PdfExport);

let userRole = 'viewer'; // 'viewer', 'editor', 'admin'

const getToolbarItems = () => {
  const baseItems = ['Search'];

  if (userRole === 'editor') {
    return ['Add', 'Edit', 'Delete', ...baseItems, 'ExcelExport'];
  }

  if (userRole === 'admin') {
    return ['Add', 'Edit', 'Delete', ...baseItems, 'ExcelExport', 'PdfExport', 'CsvExport'];
  }

  return [...baseItems, 'ExcelExport']; // viewer only
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', format: 'C2' }
  ],
  toolbar: getToolbarItems(),
  editSettings: {
    mode: 'Dialog',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  }
});

grid.appendTo('#grid');

// Toggle role for demonstration
document.getElementById('roleSelect')?.addEventListener('change', (e: any) => {
  userRole = e.target.value;
  grid.toolbar = getToolbarItems();
});
```

### Custom Toolbar with State Management

```ts
import { Grid, Toolbar, Edit, ExcelExport, Selection } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit, ExcelExport, Selection);

let gridInstance: Grid;
let selectedCount = 0;

const customToolbar = [
  {
    text: 'Add Order',
    prefixIcon: 'e-icons e-add-new',
    id: 'custom-add',
    align: 'Left'
  },
  {
    text: 'Delete Selected',
    prefixIcon: 'e-icons e-delete',
    id: 'custom-delete',
    align: 'Left'
  },
  {
    text: 'Refresh Data',
    prefixIcon: 'e-icons e-refresh',
    id: 'custom-refresh',
    align: 'Right'
  },
  {
    text: 'Export',
    prefixIcon: 'e-icons e-export-excel',
    id: 'custom-export',
    align: 'Right'
  }
];

const handleToolbarClick = (args: any) => {
  if (args.item.id === 'custom-add') {
    gridInstance.addRecord();
  } else if (args.item.id === 'custom-delete') {
    const selectedRecords = gridInstance.getSelectedRecords();
    if (selectedRecords.length > 0) {
      gridInstance.deleteRecord(selectedRecords);
    }
  } else if (args.item.id === 'custom-refresh') {
    gridInstance.refresh();
  } else if (args.item.id === 'custom-export') {
    gridInstance.excelExport();
  }
};

const onRecordSelectionChange = (args: any) => {
  selectedCount = gridInstance.getSelectedRowIndexes().length;
  console.log('Selected records:', selectedCount);
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', format: 'C2' }
  ],
  toolbar: customToolbar,
  toolbarClick: handleToolbarClick,
  allowSelection: true,
  selectionSettings: { type: 'Multiple', mode: 'Row' },
  rowSelected: onRecordSelectionChange,
  editSettings: {
    mode: 'Dialog',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  }
});

grid.appendTo('#grid');
gridInstance = grid;
```

### Toolbar Button Styling

Style the built-in toolbar buttons with CSS. The live sample changes the icon background of the Add, Edit, Delete, Update and Cancel buttons.

```css
.e-grid .e-toolbar .e-tbar-btn .e-icons,
.e-grid .e-toolbar .e-toolbar-items .e-toolbar-item .e-tbar-btn {
  background: #add8e6;
}
```

```ts
const grid = new Grid({
  dataSource: data,
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true },
  columns: [...],
  height: 270
});
```

### Toolbar with Styling

Style the whole toolbar and its buttons with CSS. The sample below adds a background to the toolbar, a border to each button and a hover state.

Live docs differ: the docs style buttons with the `.e-grid .e-toolbar .e-tbar-btn` selectors shown in Toolbar Button Styling above. The old sample used `.e-toolbar .e-btn` and `.e-toolbar-separator`. Those selectors are not in the live docs. Not verified against the live docs.

```ts
import { Grid, Toolbar, Edit, ExcelExport, PdfExport, Print } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit, ExcelExport, PdfExport, Print);

const toolbarStyles: HTMLStyleElement = document.createElement('style');
toolbarStyles.textContent = `
  .e-grid .e-toolbar {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    border-bottom: 3px solid #764ba2;
    padding: 12px 20px;
  }

  .e-grid .e-toolbar .e-tbar-btn {
    background-color: white;
    color: #667eea;
    border: 1px solid #667eea;
    border-radius: 4px;
    margin: 0 5px;
    padding: 8px 16px;
    font-weight: 500;
    transition: all 0.3s ease;
  }

  .e-grid .e-toolbar .e-tbar-btn:hover {
    background-color: #667eea;
    color: white;
    box-shadow: 0 4px 8px rgba(102, 126, 234, 0.4);
  }
`;

document.head.appendChild(toolbarStyles);

const grid = new Grid({
  id: 'grid',
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', '|', 'ExcelExport', 'PdfExport', 'Print'],
  editSettings: { mode: 'Dialog' }
});

grid.appendTo('#grid');
```
