# Printing in JavaScript Grid

## Table of Contents
- [Overview](#overview)
- [Basic Printing](#basic-printing)
  - [Enable Print](#enable-print)
  - [Print by External Button](#print-by-external-button)
  - [Programmatic Print](#programmatic-print)
  - [Page Setup](#page-setup)
- [Print Configuration](#print-configuration)
  - [Print the Visible Page](#print-the-visible-page)
  - [Print Only Selected Records](#print-only-selected-records)
  - [Print Selected Rows Only](#print-selected-rows-only)
  - [Print Filtered Data](#print-filtered-data)
  - [Show or Hide Columns While Printing](#show-or-hide-columns-while-printing)
  - [Print Specific Columns](#print-specific-columns)
- [Print Customization](#print-customization)
  - [Retain Grid Styles While Printing](#retain-grid-styles-while-printing)
  - [Print the Grid Along with a Chart](#print-the-grid-along-with-a-chart)
  - [Custom Print Template](#custom-print-template)
  - [Print Styling](#print-styling)
- [Hierarchy and Master-Detail Printing](#hierarchy-and-master-detail-printing)
- [Limitations](#limitations)

## When to Use This Reference

- Configure grid printing and page layouts
- Apply print-specific styling and formatting
- Customize print content and headers/footers
- Print selected rows or filtered data
- Handle print preview and browser print dialogs

## Overview

Print functionality lets users print a representation of the grid's content. You can start printing from the toolbar with the `Print` item, or call the `print` method in code.

## Basic Printing

### Enable Print

Add `Print` to the `toolbar` array. Inject the `Toolbar` module first:

```ts
import { Grid, Toolbar } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar);

let grid: Grid = new Grid({
    dataSource: data,
    toolbar: ['Print'],
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
        { field: 'ShipCity', headerText: 'Ship City', width: 150 },
        { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ],
    height: 272
});

grid.appendTo('#Grid');
```

### Print by External Button

Call the `print` method from your own button:

```ts
import { Grid } from '@syncfusion/ej2-grids';
import { Button } from '@syncfusion/ej2-buttons';

let grid: Grid = new Grid({
    dataSource: data,
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
        { field: 'ShipCity', headerText: 'Ship City', width: 150 },
        { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ],
    height: 270
});

grid.appendTo('#Grid');

let printBtn: Button = new Button({ cssClass: 'e-primary' }, '#print');

(document.getElementById('print') as HTMLElement).addEventListener('click', () => {
    grid.print();
});
```

### Programmatic Print

Call the `print` method from your own code, for example from a button click. The method prints all pages of the grid and hides the pager. Use `printMode` to change the page scope (see Print the Visible Page below).

```ts
const grid: Grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#Grid');

const printGrid = (): void => {
  grid.print();
};

document.getElementById('printBtn')?.addEventListener('click', printGrid);
```

### Page Setup

Paper size, layout and margins cannot be set in JavaScript when a web page prints. Users set them in the browser's page setup dialog.

## Print Configuration

### Print the Visible Page

By default, the grid prints all pages. To print only the current page, set `printMode` to `CurrentPage`. Use `AllPages` to print every page:

```ts
import { Grid, Toolbar, Page } from '@syncfusion/ej2-grids';
import { DropDownList, ChangeEventArgs } from '@syncfusion/ej2-dropdowns';

Grid.Inject(Toolbar, Page);

let grid: Grid = new Grid({
    dataSource: data,
    toolbar: ['Print'],
    printMode: 'CurrentPage',
    allowPaging: true,
    pageSettings: { pageSize: 6 },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
        { field: 'ShipCity', headerText: 'Ship City', width: 150 },
        { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ]
});

grid.appendTo('#Grid');

let dropDownObject: DropDownList = new DropDownList({
    index: 0,
    width: 120,
    dataSource: ['CurrentPage', 'AllPages'],
    change: onChange
});
dropDownObject.appendTo('#dropdown');

function onChange(args: ChangeEventArgs) {
    grid.printMode = args.value as any;
}
```

### Print Only Selected Records

By default, the grid prints all data in its `dataSource`. To print only the selected rows, use the `beforePrint` event. Replace the rows of the print copy with the selected rows:

```ts
import { createElement } from '@syncfusion/ej2-base';
import { Grid, Toolbar, PrintEventArgs, Print, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Print, Page);

let grid: Grid = new Grid({
    dataSource: data,
    allowSorting: true,
    allowPaging: true,
    pageSettings: { pageSize: 6 },
    toolbar: ['Print'],
    selectionSettings: { type: 'Multiple' },
    beforePrint: beforePrint,
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
        { field: 'ShipCity', headerText: 'Ship City', width: 150 },
        { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ]
});

grid.appendTo('#Grid');

function beforePrint(e: PrintEventArgs) {
    let rows = grid.getSelectedRows();
    if (rows.length) {
        e.element['ej2_instances'][0].getContent().querySelector('tbody').remove();
        let tbody = createElement('tbody');
        rows = [...rows];
        for (let r = 0; r < rows.length; r++) {
            tbody.appendChild(rows[r].cloneNode(true));
        }
        e.element['ej2_instances'][0].getContentTable().appendChild(tbody);
    }
}
```

### Show or Hide Columns While Printing

Change column visibility in the `toolbarClick` event. The `Grid_print` item id marks the print button. Set `column.visible` to `true` or `false`. Reset the columns in the `printComplete` event, so the grid returns to its original layout:

```ts
import { Grid, Toolbar, Page, ClickEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Page);

let grid: Grid = new Grid({
    dataSource: data,
    allowPaging: true,
    toolbar: ['Print'],
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', visible: false, width: 150 },
        { field: 'ShipCity', headerText: 'Ship City', width: 150 },
        { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ],
    pageSettings: { pageSize: 6 },
    toolbarClick: function (args: ClickEventArgs) {
        if (args.item.id == 'Grid_print') {
            for (var i = 0; i < this.columns.length; i++) {
                if (this.columns[i].field == 'CustomerID') {
                    this.columns[i].visible = true;
                } else if (this.columns[i].field == 'ShipCity') {
                    this.columns[i].visible = false;
                }
            }
        }
    },
    printComplete: function () {
        for (var i = 0; i < this.columns.length; i++) {
            if (this.columns[i].field == 'CustomerID') {
                this.columns[i].visible = false;
            } else if (this.columns[i].field == 'ShipCity') {
                this.columns[i].visible = true;
            }
        }
    }
});

grid.appendTo('#Grid');
```

### Print Specific Columns

Live docs differ: `print()` takes no settings object. The old call `grid.print({ columns: [...] })` is not supported. To print only some columns, hide the others in `toolbarClick` and show them again in `printComplete`. The steps are the same as Show or Hide Columns While Printing above.

```ts
toolbarClick: function (args: ClickEventArgs) {
  if (args.item.id === 'Grid_print') {
    this.columns.forEach((col: any) => {
      col.visible = ['OrderID', 'CustomerID', 'Freight'].indexOf(col.field) > -1;
    });
  }
},
printComplete: function () {
  this.columns.forEach((col: any) => {
    col.visible = true; // Restore the original columns after printing.
  });
}
```

### Print Selected Rows Only

Live docs differ: the old version passed a `dataSource` to `print()`. The live API does not accept that. The docs use the `beforePrint` event to swap in the selected rows. The full sample is in Print Only Selected Records above, so it is not repeated here. The check for the selected records uses `getSelectedRecords`, which the API documents:

```ts
const selectedRecords: object[] = grid.getSelectedRecords();
console.log('Rows to print:', selectedRecords.length);
```

### Print Filtered Data

Live docs differ: `print()` takes no data option. The printed rows are the rows the grid shows, after filtering and sorting. The `getCurrentViewRecords` method returns the visible data. Not verified against the live docs: that `print()` uses the current view in every case.

```ts
const filteredData: object[] = grid.getCurrentViewRecords();
console.log('Visible rows:', filteredData.length);
grid.print();
```

## Print Customization

### Retain Grid Styles While Printing

Add a style element in the `beforePrint` event. The printed grid then keeps the colors you set:

```ts
import { Grid, Toolbar, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Page);

let grid: Grid = new Grid({
    dataSource: data,
    toolbar: ['Print'],
    allowPaging: true,
    pageSettings: { pageSize: 6 },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
        { field: 'ShipCity', headerText: 'Ship City', width: 150 },
        { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ],
    beforePrint: beforePrint
});

grid.appendTo('#Grid');

function beforePrint() {
    var styleElement = document.createElement('style');
    styleElement.innerHTML = `
    .e-grid .e-headercell {
        background: #24a0ed !important;
    }
    .e-grid .e-row .e-rowcell {
        background: #cbecff !important;
    }
    .e-grid .e-altrow .e-rowcell {
        background: #e7d7f7 !important;
    }
    `;
    (document.querySelector('head') as HTMLElement).appendChild(styleElement);
}
```

### Print the Grid Along with a Chart

Use the `beforePrint` event to clone another control and add it to the print output. The docs example clones a chart container from the page. It appends the clone to `args.element`:

```ts
import { Grid, Page, PrintEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

let grid: Grid = new Grid({
    dataSource: data,
    allowPaging: true,
    pageSettings: { pageSize: 10 },
    columns: [
        { field: 'OrderDate', headerText: 'Order Date', width: 130, format: 'yMd', textAlign: 'Right' },
        { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2', textAlign: 'Right' }
    ],
    beforePrint: function (args: PrintEventArgs) {
        if (chartContainer) {
            const clonedChartContainer = chartContainer.cloneNode(true);
            args.element.appendChild(clonedChartContainer);
        }
    }
});

grid.appendTo('#Grid');

var chartContainer = document.getElementById('chart-container');
```

The docs also create a line chart above the grid. The chart code is left out here.

### Custom Print Template

The live docs do not provide a print template option. Add your own content to the print output in the `beforePrint` event. Insert an element into `args.element`. The docs example adds a title above the grid.

The old version built an HTML table but never used it. It also passed options that `print()` does not accept. The corrected version below adds a title element instead:

```ts
import { Grid, Toolbar, Page, PrintEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, Page);

const grid: Grid = new Grid({
  dataSource: data,
  allowPaging: true,
  pageSettings: { pageSize: 6 },
  toolbar: ['Print'],
  beforePrint: (args: PrintEventArgs) => {
    const title: HTMLElement = document.createElement('div');
    title.innerText = 'Orders Report';
    title.style.textAlign = 'center';
    title.style.fontSize = '25px';
    title.style.padding = '10px 0';
    args.element.insertBefore(title, args.element.childNodes[0]);
  },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120 },
    { field: 'CustomerID', headerText: 'Customer', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#Grid');
```

### Print Styling

Add a print stylesheet with an `@media print` rule. The browser applies these styles when the page prints. For styles that apply only while the grid prints, see Retain Grid Styles While Printing above.

```ts
const printStyles: string = `
  @media print {
    .e-grid {
      font-family: Arial, sans-serif;
    }

    .e-grid .e-table {
      border-collapse: collapse;
    }

    .e-grid .e-th, .e-grid .e-td {
      border: 1px solid #000;
      padding: 8px;
    }

    .no-print {
      display: none;
    }
  }
`;

const styleElement: HTMLStyleElement = document.createElement('style');
styleElement.textContent = printStyles;
document.head.appendChild(styleElement);
```

## Hierarchy and Master-Detail Printing

### Hierarchy Print Mode

`hierarchyPrintMode` controls which child grids print with a parent grid:

| Mode | Behavior |
|------|----------|
| `Expanded` | Prints the parent grid with expanded child grids. This is the default. |
| `All` | Prints the parent grid with all child grids, expanded or collapsed. |
| `None` | Prints the parent grid alone. |

```ts
import { Grid, DetailRow, Toolbar } from '@syncfusion/ej2-grids';

Grid.Inject(DetailRow, Toolbar);

let grid: Grid = new Grid({
    dataSource: employeeData,
    toolbar: ['Print'],
    hierarchyPrintMode: 'All',
    columns: [
        { field: 'EmployeeID', headerText: 'Employee ID', textAlign: 'Right', width: 120 },
        { field: 'FirstName', headerText: 'First Name', width: 150 },
        { field: 'LastName', headerText: 'Last Name', width: 150 },
        { field: 'City', headerText: 'City', width: 150 }
    ],
    childGrid: {
        dataSource: data,
        queryString: 'EmployeeID',
        columns: [
            { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
            { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
            { field: 'ShipCity', headerText: 'Ship City', width: 150 },
            { field: 'ShipName', headerText: 'Ship Name', width: 150 }
        ]
    }
});

grid.appendTo('#Grid');
```

The docs sample sets `grid.hierarchyPrintMode` from a dropdown change event.

### Master-Detail Printing

A master-detail grid prints only the master grid by default. To include the detail grid, add its HTML to `args.element` in the `beforePrint` event. The docs example builds the detail content from the detail grid's `innerHTML`.

### Expanded Rows on Other Pages

By default, `Expanded` prints only the child grids that are expanded on the current page. The docs keep expanded rows from other pages. They save the state in `toolbarClick` when the print item is clicked. They restore it in `printGrid-Init`, which is registered in the `load` event. The docs sample uses `getPrintGridModel` from `@syncfusion/ej2-grids`. The full code is on the docs page.

## Limitations

- **Large data.** Printing many rows at once can slow or hang the browser. Virtualization does not apply to printing. For large data, export to Excel, CSV or PDF and print the file in another app.
- **Many columns.** Columns can be cut off when they do not fit the page. Use the scale option in the browser's print panel.
- **Immutable mode.** Print is not supported in immutable mode. See the data binding reference.

Source: Syncfusion docs, Grid print page. The samples above are shortened and have not been run.
