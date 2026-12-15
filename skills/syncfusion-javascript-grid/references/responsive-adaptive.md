---
name: responsive-adaptive
description: 'Adaptive UI in Syncfusion Grid: adaptive dialogs for filter, sort, and edit on small screens, vertical row rendering, and mobile-only adaptive layout.'
---

# Adaptive and Responsive Design

## Table of Contents
- [When to Use This Reference](#when-to-use-this-reference)
- [Responsive and Adaptive Design](#responsive-and-adaptive-design)
- [Responsive Overview](#responsive-overview)
  - [Key Features](#key-features)
- [Overview](#overview)
- [Adaptive Dialogs](#adaptive-dialogs)
- [Vertical Row Rendering](#vertical-row-rendering)
  - [Supported Features in Vertical Rendering](#supported-features-in-vertical-rendering)
- [Adaptive Layout for Mobile Only](#adaptive-layout-for-mobile-only)
- [Stack Mode](#stack-mode)
  - [Enable Stack Layout for Mobile](#enable-stack-layout-for-mobile)
- [Mobile Grid Layout](#mobile-grid-layout)
  - [Enable Responsive Grid](#enable-responsive-grid)
  - [Mobile-First Container](#mobile-first-container)
- [Touch Interactions](#touch-interactions)
  - [Enable Touch Support](#enable-touch-support)
  - [Touch-Friendly Toolbar](#touch-friendly-toolbar)
  - [Swipe Actions](#swipe-actions)
- [Responsive Columns](#responsive-columns)
  - [Hide Columns on Small Screens](#hide-columns-on-small-screens)
  - [Dynamic Column Visibility](#dynamic-column-visibility)
  - [Flexible Column Width](#flexible-column-width)
- [Media Queries](#media-queries)
  - [Responsive CSS](#responsive-css)
- [Responsive Examples](#responsive-examples)
  - [Mobile-Optimized Grid](#mobile-optimized-grid)
  - [Tablet-Optimized Grid](#tablet-optimized-grid)
  - [Desktop Grid](#desktop-grid)
  - [Orientation Change Handling](#orientation-change-handling)

## When to Use This Reference

- Make the grid usable on small screens
- Show filter, sort, and edit dialogs full screen on phones
- Show each row as a vertical card
- Turn the adaptive layout on for mobile screens only

## Responsive and Adaptive Design

This reference covers how the Grid adapts to phones, tablets and desktops. The adaptive UI handles small screens. Responsive columns, touch input, media queries and sample layouts cover the rest of the range.

## Responsive Overview

The Syncfusion Grid supports responsive design for desktop, tablet, and mobile devices. Layouts adjust to the screen size. The overview below lists the main features. The Overview section that follows gives the details.

### Key Features

- Adaptive filter, sort, and edit dialogs (`enableAdaptiveUI`). Confirmed in the live docs.
- Vertical row rendering (`rowRenderingMode: 'Vertical'`). Confirmed in the live docs. The old name for this was "Stack mode".
- Adaptive layout on mobile screens only (`adaptiveUIMode: 'Mobile'`). Confirmed in the live docs.
- Automatic column hiding on smaller screens. Not verified against the live docs as a built-in feature. See Responsive Columns below for the column options.
- Touch-friendly interactions such as tap and swipe. Not verified against the live docs as named gestures. Pinch is not verified.
- Responsive toolbar and pagination. Not verified against the live docs.

## Overview

The Grid has an adaptive UI for small screens. The adaptive UI can:

- Render the filter, sort, column chooser, column menu, and edit dialogs in an adaptive way.
- Render each row's cells in a vertical direction.

The column menu works only when `rowRenderingMode` is `'Horizontal'`.

The Syncfusion Grid supports responsive design for desktop, tablet, and mobile screens. The adaptive UI covers small screens. The later sections cover responsive columns, touch input, media queries, and sample layouts for each screen size.

## Adaptive Dialogs

Set `enableAdaptiveUI: true` to show filter, sort, and edit dialogs full screen. Also add the `e-bigger` class to the grid's parent element.

Set `adaptiveDlgTarget` to the `e-mobile-content` element in the `load` event. The sample does this.

Shortened from the live sample:

```ts
import { Grid, Filter, Sort, Edit, Toolbar, Page } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Filter, Sort, Edit, Toolbar, Page);

let grid: Grid = new Grid({
    dataSource: data,
    enableAdaptiveUI: true,
    allowPaging: true,
    allowSorting: true,
    allowFiltering: true,
    filterSettings: { type: 'Excel' },
    toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'],
    editSettings: { allowAdding: true, allowEditing: true, allowDeleting: true, mode: 'Dialog' },
    height: '100%',
    load: () => {
        grid.adaptiveDlgTarget = document.getElementsByClassName('e-mobile-content')[0] as HTMLElement;
    },
    columns: [
        { field: 'SNO', headerText: 'S NO', isPrimaryKey: true, width: 150, validationRules: { required: true, number: true } },
        { field: 'Model', headerText: 'Model Name', width: 200, editType: 'dropdownedit', validationRules: { required: true } },
        { field: 'Developer', headerText: 'Developer', filter: { type: 'Menu' }, width: 200, validationRules: { required: true } },
        { field: 'ReleaseDate', headerText: 'Released Date', type: 'date', editType: 'datepickeredit', format: 'yMMM', width: 200 },
        { field: 'AndroidVersion', headerText: 'Android Version', filter: { type: 'CheckBox' }, width: 200, validationRules: { required: true } }
    ]
});
grid.appendTo('#adaptivebrowser');
```

The page wraps the grid in this markup. The grid sits inside `e-mobile-content`:

```html
<div id="container" class="e-adaptive-demo e-bigger">
    <div class="e-mobile-layout">
        <div class="e-mobile-content">
            <div id="adaptivebrowser"></div>
        </div>
    </div>
</div>
```

## Vertical Row Rendering

Set `rowRenderingMode: 'Vertical'` to show each row's cells in a vertical list. The default is `'Horizontal'`.

`enableAdaptiveUI` must be `true` for vertical rendering.

You can change the mode at runtime. The live sample sets `grid.rowRenderingMode` from a DropDownList change event.

Shortened from the live sample:

```ts
import { Grid, Filter, Sort, Edit, Toolbar, Aggregate, Page } from '@syncfusion/ej2-grids';
import { DropDownList, ChangeEventArgs } from '@syncfusion/ej2-dropdowns';
import { data } from './datasource.ts';

Grid.Inject(Filter, Sort, Edit, Toolbar, Aggregate, Page);

let grid: Grid = new Grid({
    dataSource: data,
    enableAdaptiveUI: true,
    rowRenderingMode: 'Vertical',
    allowPaging: true,
    allowSorting: true,
    allowFiltering: true,
    filterSettings: { type: 'Excel' },
    toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'],
    editSettings: { allowAdding: true, allowEditing: true, allowDeleting: true, mode: 'Dialog' },
    height: '100%',
    load: () => {
        grid.adaptiveDlgTarget = document.getElementsByClassName('e-mobile-content')[0] as HTMLElement;
    },
    columns: [
        { field: 'SNO', headerText: 'S NO', isPrimaryKey: true, width: 150, validationRules: { required: true, number: true } },
        { field: 'Model', headerText: 'Model Name', width: 200, editType: 'dropdownedit', validationRules: { required: true } },
        { field: 'Developer', headerText: 'Developer', filter: { type: 'Menu' }, width: 200, validationRules: { required: true } },
        { field: 'ReleaseDate', headerText: 'Released Date', type: 'date', editType: 'datepickeredit', format: 'yMMM', width: 200 },
        { field: 'AndroidVersion', headerText: 'Android Version', filter: { type: 'CheckBox' }, width: 200, validationRules: { required: true } }
    ],
    aggregates: [{
        columns: [{
            type: 'Count',
            field: 'Model',
            footerTemplate: 'Total Models: ${Count}'
        }]
    }]
});
grid.appendTo('#verticalrender');

let dropDown: DropDownList = new DropDownList({
    dataSource: [
        { text: 'Vertical', value: 'Vertical' },
        { text: 'Horizontal', value: 'Horizontal' }
    ],
    index: 0,
    width: 150,
    change: changeAlignment
});
dropDown.appendTo('#dropdownlist');

function changeAlignment(args: ChangeEventArgs) {
    grid.rowRenderingMode = args.value;
}
```

### Supported Features in Vertical Rendering

These features work in vertical row rendering:

- Paging, including the page size dropdown
- Sorting
- Filtering
- Selection
- Dialog editing
- Aggregates
- Infinite scrolling
- Toolbar items. Add, Filter, Sort, Edit, Delete, Search, and a toolbar template work when their features are on. A three-dot icon holds extra items such as the column chooser, print, PDF export, Excel export, and CSV export. These items show when their features are on.

The column menu is supported only in horizontal rendering. The column menu includes grouping, sorting, autofit, filter, and column chooser.

Vertical rendering is the built-in way to stack each row's cells on small screens. Custom CSS stack layouts are not covered in this reference.

## Adaptive Layout for Mobile Only

By default, `enableAdaptiveUI: true` shows the adaptive layout on phones and on desktops too. To show it on mobile screens only, set `adaptiveUIMode: 'Mobile'`. The default is `'Both'`.

The `rowRenderingMode` setting applies to the adaptive layout based on `adaptiveUIMode`.

Shortened from the live sample:

```ts
import { Grid, Filter, Sort, Edit, Toolbar, Page, ColumnChooser, Group, ExcelExport, PdfExport } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Filter, Sort, Edit, Toolbar, Page, ColumnChooser, Group, ExcelExport, PdfExport);

let grid: Grid = new Grid({
    dataSource: data,
    enableAdaptiveUI: true,
    adaptiveUIMode: 'Mobile',
    height: '100%',
    allowGrouping: true,
    allowSelection: true,
    allowPaging: true,
    allowExcelExport: true,
    allowPdfExport: true,
    selectionSettings: { type: 'Multiple' },
    editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' },
    toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search', 'ColumnChooser', 'ExcelExport', 'PdfExport'],
    allowSorting: true,
    showColumnChooser: true,
    allowFiltering: true,
    filterSettings: { type: 'Excel' },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 120, validationRules: { required: true, number: true } },
        { field: 'CustomerID', headerText: 'Customer Name', minWidth: 50, maxWidth: 300, validationRules: { required: true }, width: 160 },
        { field: 'Freight', width: 150, format: 'C2', minWidth: 50, maxWidth: 300, editType: 'numericedit', validationRules: { required: true } },
        { field: 'OrderDate', headerText: 'Order Date', editType: 'datetimepickeredit', format: { type: 'dateTime', format: 'M/d/y hh:mm a' }, width: 160 },
        { field: 'ShipCountry', headerText: 'Ship Country', width: 150 }
    ],
    load: () => {
        grid.adaptiveDlgTarget = document.getElementsByClassName('e-mobile-content')[0] as HTMLElement;
    },
    toolbarClick: (args: any) => {
        if (args.item.id === 'Grid_pdfexport') {
            grid.pdfExport();
        }
        if (args.item.id === 'Grid_excelexport') {
            grid.excelExport();
        }
    }
});
grid.appendTo('#Grid');
```

Note: the sample passes `width: '150'` as a string for one column. Use a number, such as `width: 150`, in your own code.

## Mobile Grid Layout

### Enable Responsive Grid

```ts
import { Grid, Page, Edit, Toolbar, Selection } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Edit, Toolbar, Selection);

const data = [
  { OrderID: 10248, CustomerName: 'VINET', OrderDate: new Date(1996, 6, 4), Freight: 32.38, Status: 'Active' },
  { OrderID: 10249, CustomerName: 'TOMSP', OrderDate: new Date(1996, 6, 5), Freight: 11.61, Status: 'Inactive' }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, minWidth: 80 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150, minWidth: 100 },
    { field: 'OrderDate', headerText: 'Order Date', type: 'date', width: 130, minWidth: 100 },
    { field: 'Freight', headerText: 'Freight', type: 'number', format: 'C2', width: 120, minWidth: 80 },
    { field: 'Status', headerText: 'Status', width: 100, minWidth: 80 }
  ],
  allowPaging: true,
  allowSorting: true,
  allowFiltering: true,
  editSettings: { mode: 'Dialog', allowEditing: true },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  height: '100%'  // Fill parent container
});

grid.appendTo('#grid');
```

### Mobile-First Container

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    * {
      box-sizing: border-box;
    }
    
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 10px;
      background-color: #f5f5f5;
    }
    
    .grid-container {
      width: 100%;
      height: 100vh;
      background-color: white;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
      overflow: hidden;
    }
    
    /* Tablet (768px and up) */
    @media (min-width: 768px) {
      .grid-container {
        margin: 0 auto;
        max-width: 95%;
      }
    }
    
    /* Desktop (1024px and up) */
    @media (min-width: 1024px) {
      .grid-container {
        max-width: 100%;
      }
    }
  </style>
</head>
<body>
  <div class="grid-container">
    <div id="grid"></div>
  </div>
</body>
</html>
```

## Touch Interactions

### Enable Touch Support

```ts
import { Grid, Page, Selection } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Selection);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  allowPaging: true,
  allowSelection: true,
  selectionSettings: { type: 'Multiple', mode: 'Row' },
  rowHeight: 48,  // Larger row height for touch
  rowSelecting: (args: any) => {
    console.log('Row selected by touch:', args.data);
  },
  recordClick: (args: any) => {
    console.log('Record touched:', args);
  }
});

grid.appendTo('#grid');
```

### Touch-Friendly Toolbar

The toolbar accepts custom items as objects. The `tooltipText` and `prefixIcon` keys are not verified against the live docs.

```ts
import { Grid, Toolbar, Edit, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Edit, Page);

const grid = new Grid({
  dataSource: data,
  columns: [...],
  editSettings: { mode: 'Dialog', allowEditing: true, allowAdding: true, allowDeleting: true },
  toolbar: [
    { text: 'Add', tooltipText: 'Add new row', prefixIcon: 'e-icons e-plus', id: 'grid_add' },
    { text: 'Edit', tooltipText: 'Edit selected row', prefixIcon: 'e-icons e-edit', id: 'grid_edit' },
    { text: 'Delete', tooltipText: 'Delete selected row', prefixIcon: 'e-icons e-trash', id: 'grid_delete' },
    { text: 'Save', tooltipText: 'Save changes', prefixIcon: 'e-icons e-save', id: 'grid_save' }
  ]
});

grid.appendTo('#grid');
```

### Swipe Actions

The code below uses plain DOM touch events on the grid element. It is custom code, not a Grid feature.

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  columns: [...]
});

grid.appendTo('#grid');

// Handle swipe gestures
let touchStartX = 0;

grid.element.addEventListener('touchstart', (e) => {
  touchStartX = e.touches[0].clientX;
});

grid.element.addEventListener('touchend', (e) => {
  const touchEndX = e.changedTouches[0].clientX;
  const diff = touchEndX - touchStartX;
  
  if (diff > 50) {
    // Swiped right
    console.log('Swiped right');
  } else if (diff < -50) {
    // Swiped left
    console.log('Swiped left');
  }
});
```

## Responsive Columns

### Hide Columns on Small Screens

Set `hideAtMedia` on a column to a media query string. The column is hidden when the query matches. The live docs say the value must be a valid media query.

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  columns: [
    { 
      field: 'OrderID', 
      headerText: 'Order ID', 
      width: 100,
      visible: true,
      hideAtMedia: '(max-width: 480px)'  // Hide on mobile
    },
    { 
      field: 'CustomerName', 
      headerText: 'Customer', 
      width: 150,
      visible: true,
      hideAtMedia: '(max-width: 1024px)'  // Hide on tablet and mobile
    },
    { 
      field: 'Freight', 
      headerText: 'Freight', 
      width: 120,
      visible: true,
      minWidth: 100
    },
    { 
      field: 'OrderDate', 
      headerText: 'Date', 
      type: 'date',
      width: 130,
      visible: true,
      hideAtMedia: '(max-width: 768px)'  // Hide on mobile
    }
  ],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Dynamic Column Visibility

Use `hideColumns` and `showColumns` to change columns from code, for example on window resize.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [...]
});

grid.appendTo('#grid');

// Check screen size and adjust columns
const handleResize = () => {
  const width = window.innerWidth;
  
  if (width < 480) {
    // Mobile: Show only essential columns
    grid.hideColumns(['OrderDate', 'CustomerName']);
  } else if (width < 768) {
    // Tablet: Show more columns
    grid.hideColumns(['OrderDate']);
    grid.showColumns(['CustomerName']);
  } else {
    // Desktop: Show all columns
    grid.showColumns(['OrderDate', 'CustomerName']);
  }
};

window.addEventListener('resize', handleResize);
handleResize();  // Initial check
```

### Flexible Column Width

Use `minWidth` to keep columns readable. The percentage widths in this sample are not verified against the live docs.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { 
      field: 'OrderID', 
      headerText: 'Order ID', 
      width: '20%'  // Percentage width
    },
    { 
      field: 'CustomerName', 
      headerText: 'Customer', 
      width: '30%',
      minWidth: 120  // Minimum width
    },
    { 
      field: 'Freight', 
      headerText: 'Freight', 
      width: '25%',
      minWidth: 100
    },
    { 
      field: 'Status', 
      headerText: 'Status', 
      width: '25%',
      minWidth: 80
    }
  ],
  allowResizing: true,
  allowPaging: true
});

grid.appendTo('#grid');
```

## Stack Mode

Live docs differ: the docs do not use the term "Stack Mode". The same idea is called vertical row rendering. Set `rowRenderingMode` to `'Vertical'` and turn on `enableAdaptiveUI`. See Vertical Row Rendering above.

### Enable Stack Layout for Mobile

The old version used custom CSS to turn each cell into a block with a label. Live docs differ: they do not use that CSS approach. Not verified against the live docs as a supported way to stack the grid. The corrected sample uses the documented settings:

```ts
import { Grid, Page, Edit, Toolbar, Filter, Sort } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Edit, Toolbar, Filter, Sort);

const grid: Grid = new Grid({
  dataSource: data,
  enableAdaptiveUI: true,
  rowRenderingMode: 'Vertical',
  allowPaging: true,
  allowFiltering: true,
  allowSorting: true,
  pageSettings: { pageSize: 10 },
  editSettings: { allowEditing: true, mode: 'Dialog' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'OrderDate', headerText: 'Order Date', type: 'date', width: 130 },
    { field: 'Freight', headerText: 'Freight', type: 'number', format: 'C2', width: 120 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');
```

To limit the adaptive layout to phones, add `adaptiveUIMode: 'Mobile'`. See Adaptive Layout for Mobile Only above.

## Media Queries

### Responsive CSS

The class names in this CSS are not verified against the live docs.

```css
/* Base styles (Mobile First) */
.e-grid {
  width: 100%;
  overflow-x: auto;  /* Allow horizontal scroll on mobile */
}

.e-grid .e-rowcell {
  padding: 12px 8px;
  font-size: 14px;
}

.e-grid .e-headercell {
  padding: 12px 8px;
  font-size: 13px;
}

/* Tablet (768px and up) */
@media (min-width: 768px) {
  .e-grid .e-rowcell {
    padding: 14px 12px;
    font-size: 13px;
  }
  
  .e-grid .e-headercell {
    padding: 14px 12px;
    font-size: 12px;
  }
}

/* Laptop/Desktop (1024px and up) */
@media (min-width: 1024px) {
  .e-grid {
    overflow-x: visible;
  }
  
  .e-grid .e-rowcell {
    padding: 16px;
    font-size: 13px;
  }
  
  .e-grid .e-headercell {
    padding: 16px;
    font-size: 12px;
    font-weight: bold;
  }
}

/* Extra Large (1440px and up) */
@media (min-width: 1440px) {
  .e-grid-container {
    max-width: 1400px;
    margin: 0 auto;
  }
}
```

## Responsive Examples

### Mobile-Optimized Grid

```ts
import { Grid, Page, Edit, Toolbar, Selection, Sort, Filter } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Edit, Toolbar, Selection, Sort, Filter);

const mobileGrid = new Grid({
  dataSource: data,
  columns: [
    { 
      field: 'OrderID', 
      headerText: 'ID', 
      width: 70,
      hideAtMedia: '(max-width: 480px)'
    },
    { 
      field: 'CustomerName', 
      headerText: 'Customer', 
      width: 150,
      hideAtMedia: '(max-width: 1024px)'
    },
    { 
      field: 'Freight', 
      headerText: 'Freight', 
      type: 'number',
      format: 'C2',
      width: 100,
      minWidth: 80
    },
    { 
      field: 'Status', 
      headerText: 'Status', 
      width: 100,
      minWidth: 80
    }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 15 },
  allowSorting: true,
  allowFiltering: true,
  filterSettings: { type: 'Menu' },
  editSettings: { mode: 'Dialog', allowEditing: true, allowAdding: false, allowDeleting: false },
  toolbar: ['Edit', 'Search'],
  rowHeight: 48,  // Touch-friendly height
  allowSelection: true,
  selectionSettings: { type: 'Single', mode: 'Row' }
});

mobileGrid.appendTo('#mobilegrid');
```

### Tablet-Optimized Grid

```ts
const tabletGrid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 180 },
    { field: 'OrderDate', headerText: 'Order Date', type: 'date', width: 150 },
    { field: 'Freight', headerText: 'Freight', type: 'number', format: 'C2', width: 120 },
    { field: 'Status', headerText: 'Status', width: 120 }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 20 },
  allowSorting: true,
  allowFiltering: true,
  allowGrouping: true,
  editSettings: { mode: 'Dialog', allowEditing: true, allowAdding: true, allowDeleting: true },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'],
  rowHeight: 44,
  allowSelection: true,
  selectionSettings: { type: 'Multiple', mode: 'Row' }
});

tabletGrid.appendTo('#tabletgrid');
```

### Desktop Grid

```ts
const desktopGrid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, allowSorting: true },
    { field: 'CustomerName', headerText: 'Customer Name', width: 200, allowSorting: true },
    { field: 'OrderDate', headerText: 'Order Date', type: 'date', width: 150, allowSorting: true },
    { field: 'Freight', headerText: 'Freight', type: 'number', format: 'C2', width: 120, allowSorting: true },
    { field: 'ShipCity', headerText: 'Ship City', width: 150, hideAtMedia: '(max-width: 768px)' },
    { field: 'Status', headerText: 'Status', width: 120, allowSorting: true }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 25 },
  allowSorting: true,
  allowFiltering: true,
  allowGrouping: true,
  allowSelection: true,
  editSettings: { mode: 'Dialog', allowEditing: true, allowAdding: true, allowDeleting: true },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search', 'ExcelExport', 'PdfExport'],
  rowHeight: 40,
  selectionSettings: { type: 'Multiple', mode: 'Row' },
  allowExcelExport: true,
  allowPdfExport: true,
  allowResizing: true,
  allowReordering: true
});

desktopGrid.appendTo('#desktopgrid');
```

### Orientation Change Handling

```ts
import { Grid, Page, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Edit);

const responsiveGrid = new Grid({
  dataSource: data,
  columns: [...]
});

responsiveGrid.appendTo('#grid');

// Handle orientation change
window.addEventListener('orientationchange', () => {
  const orientation = window.innerWidth > window.innerHeight ? 'landscape' : 'portrait';
  
  if (orientation === 'landscape') {
    responsiveGrid.showColumns(['ShipCity']);
    responsiveGrid.pageSettings.pageSize = 25;
  } else {
    responsiveGrid.hideColumns(['ShipCity']);
    responsiveGrid.pageSettings.pageSize = 10;
  }
  
  responsiveGrid.refresh();
  console.log('Orientation changed to:', orientation);
});
```
