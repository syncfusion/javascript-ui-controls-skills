---
name: excel-export
description: 'Excel export in Syncfusion Grid: options, templates, server-side export.'
---

# Export to Excel

## Table of Contents
- [Overview](#overview)
- [Excel Export Basics](#excel-export-basics)
- [Export Configuration](#export-configuration)
- [Template Rendering in Export](#template-rendering-in-export)
- [Multiple Grids, Spinner and Cell Options](#multiple-grids-spinner-and-cell-options)
- [Server-Side Export](#server-side-export)
  - [Enable Server-Side Excel Export](#enable-server-side-excel-export)
  - [Export with Server Formatting](#export-with-server-formatting)
- [Limitations](#limitations)

## When to Use This Reference

- Export grid data to Excel spreadsheets
- Configure column formatting and styles in exports
- Include or exclude specific columns from export
- Apply custom headers, footers, and metadata
- Handle large dataset exports and file generation

## Overview

Export grid data to Excel format with customization options for formatting, templates, and file naming. The Excel export feature allows you to programmatically or manually export grid data with full control over columns, filters, formatting, and custom templates.

## Excel Export Basics

### Enable Excel Export

```ts
import { Grid, Toolbar, ExcelExport, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, ExcelExport, Page);

const data = [
  { OrderID: 10248, CustomerName: 'VINET', OrderDate: new Date(1996, 6, 4), Freight: 32.38 },
  { OrderID: 10249, CustomerName: 'TOMSP', OrderDate: new Date(1996, 6, 5), Freight: 11.61 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date' },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  toolbar: ['ExcelExport'],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Add Export Button

```ts
import { Grid, Toolbar, ExcelExport } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, ExcelExport);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' }
  ],
  toolbar: ['ExcelExport'],
  allowExcelExport: true,
  toolbarClick: (args: any) => {
    if (args.item.id === 'Grid_excelexport') { // 'Grid_excelexport' -> Grid control id + _ + toolbar item name
      grid.excelExport();
    }
  }
});

grid.appendTo('#grid');
```

### Programmatic Export

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ]
});

grid.appendTo('#grid');

// Export grid to Excel
grid.excelExport();

// Export with specific filename
grid.excelExport('OrderData');
```

## Export Configuration

### Set Export File Name

```ts
const exportToExcel = () => {
  const excelExportProperties = {
    fileName: 'orders.xlsx'
  };
  grid.excelExport(excelExportProperties);
};
```

### Excel Export Options

```ts
import { Grid, Toolbar, ExcelExport } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, ExcelExport);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, type: 'number' },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ],
  toolbar: ['ExcelExport'],
  excelExportProperties: {
    fileName: 'Orders.xlsx',
    hierarchyExportMode: 'All'
  }
});

grid.appendTo('#grid');
```

### Export Selected Records

```ts
const exportSelectedRows = () => {
  const excelExportProperties = {
    dataSource: grid.getSelectedRecords()
  };
  grid.excelExport(excelExportProperties);
};
```

### Export Filtered Data

```ts
const exportFilteredData = () => {
  const excelExportProperties = {
    dataSource: grid.getCurrentViewRecords()
  };
  grid.excelExport(excelExportProperties);
};
```

### Customize Export Columns

```ts
const exportToExcel = () => {
  const excelExportProperties = {
    columns: [
      { field: 'OrderID' },
      { field: 'CustomerID' },
      { field: 'Freight' }
    ]
  };
  grid.excelExport(excelExportProperties);
};
```

## Template Rendering in Export

### Include Column Templates

```ts
import { Grid, Toolbar, ExcelExport, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, ExcelExport, Page);

const employeeData = [
  { EmployeeID: 1, EmployeeImage: 'base64encodedimage...', FirstName: 'Nancy', EmailID: 'nancy@example.com' },
  { EmployeeID: 2, EmployeeImage: 'base64encodedimage...', FirstName: 'Michael', EmailID: 'michael@example.com' }
];

const grid = new Grid({
  dataSource: employeeData,
  toolbar: ['ExcelExport'],
  allowExcelExport: true,
  excelQueryCellInfo: (args: any) => {
    if (args.column.headerText === 'Employee Image') {
      args.image = {
        base64: args.data.EmployeeImage,
        height: 70,
        width: 70
      };
    }
    if (args.column.headerText === 'Email ID') {
      args.hyperLink = {
        target: 'mailto:' + args.data.EmailID,
        displayText: args.data.EmailID
      };
    }
  },
  columns: [
    { field: 'EmployeeID', headerText: 'Employee ID', width: 125 },
    { field: 'FirstName', headerText: 'Name', width: 120 },
    { field: 'EmailID', headerText: 'Email ID', width: 170 }
  ]
});

grid.appendTo('#grid');
```

### Export with Formatted Templates

```ts
import { Grid, Toolbar, ExcelExport } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, ExcelExport);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    {
      field: 'Status',
      headerText: 'Status',
      width: 120,
      template: '<span class="status-${Status}">${Status}</span>',
      displayAsCheckBox: false
    },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ],
  toolbar: ['ExcelExport'],
  beforeExcelExport: (args: any) => {
    // Customize before export
    console.log('Exporting to Excel...');
  }
});

grid.appendTo('#grid');
```

### Custom Export Format

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  toolbar: ['ExcelExport'],
  beforeExcelExport: (args: any) => {
    // Customize workbook before export
    if (args.workbook && args.workbook.worksheets) {
      args.workbook.worksheets[0].name = 'Orders';
    }
  }
});

grid.appendTo('#grid');
```

## Multiple Grids, Spinner and Cell Options

### Export Multiple Grids to One Sheet

Set `exportGrids` on the first grid, with the IDs of the other grids. Set `multipleExport` in `excelExportProperties` when you call `excelExport`. The docs use `AppendToPage` in the sample for same-sheet export, and `blankRows` sets the blank rows between grids. The default is 5. The docs text names `AppendToSheet` for this mode, so check the value against the docs before you use it:

```ts
import { Grid, Toolbar, ExcelExport, ClickEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, ExcelExport);

let firstGrid: Grid = new Grid({
    dataSource: data.slice(0, 5),
    allowExcelExport: true,
    exportGrids: ['FirstGrid', 'SecondGrid'],
    toolbar: ['ExcelExport'],
    toolbarClick: toolbarClick,
    columns: [
      { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
      { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
      { field: 'ShipCity', headerText: 'Ship City', textAlign: 'Right', width: 120 },
      { field: 'ShipName', headerText: 'Ship Name', textAlign: 'Right', width: 120 },
    ],
});

firstGrid.appendTo('#FirstGrid');

let secondGrid: Grid = new Grid({
    dataSource: employeeData.slice(0, 5),
    allowExcelExport: true,
    columns: [
      { field: 'EmployeeID', headerText: 'Employee ID', textAlign: 'Right', width: 120 },
      { field: 'FirstName', headerText: 'First Name', width: 150 },
      { field: 'LastName', headerText: 'Last Name', width: 150 },
      { field: 'City', headerText: 'City', width: 150 },
    ],
    height: 272,
});

secondGrid.appendTo('#SecondGrid');

function toolbarClick(args: ClickEventArgs) {
    if (args.item.id === 'FirstGrid_excelexport') {
        let appendExcelExportProperties = { multipleExport: { type: 'AppendToPage', blankRows: 2 } };
        firstGrid.excelExport(appendExcelExportProperties, true);
    }
}
```

To put each grid on its own sheet, set `multipleExport.type` to `NewPage` in `excelExportProperties`, then call `excelExport`.

### Show a Spinner While Exporting

Call `showSpinner` in the `toolbarClick` event and `hideSpinner` in `excelExportComplete`:

```ts
function toolbarClick(args: ClickEventArgs) {
    if (args.item.id === 'Grid_excelexport') {
        (grid as Grid).showSpinner();
        (grid as Grid).excelExport();
    }
}

function excelExportComplete() {
    (grid as Grid).hideSpinner();
}
```

## Server-Side Export

### Enable Server-Side Excel Export

Add `'ExcelExport'` to `toolbar`. In the `toolbarClick` event, call `serverExcelExport` with the URL of your server action. The grid sends its properties to that action, and the server builds the Excel file. Install the server packages listed in [Server Dependencies](#server-dependencies) first. The full sample is in [Export to Server](#export-to-server). It is merged there and not repeated here.

Live docs differ: the live docs do not use an `actionBegin` handler that checks `args.requestType === 'excel'` and calls `fetch`. The old sample did that. Use `serverExcelExport` as the live docs show.

### Server Dependencies

Server-side Excel export needs two packages from Essential Studio or NuGet:

- `Syncfusion.EJ2`: the core package.
- `Syncfusion.EJ2.GridExport`: the Grid server export package.

### Export to Server

The grid sends its properties to a server action with `serverExcelExport`. The server action builds the Excel file. The docs use an ASP.NET Core action named `ExcelExport`:

```ts
import { Grid, Toolbar } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Toolbar);

let data: DataManager = new DataManager({
    url: "Home/DataSource",
    adaptor: new UrlAdaptor()
});

let grid: Grid = new Grid({
    dataSource: data,
    toolbar: ['ExcelExport'],
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 100 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 120 },
        { field: 'Freight', headerText: 'Freight', textAlign: 'Right', width: 120, format: 'C2' },
        { field: 'ShipCountry', headerText: 'Ship Country', width: 150 }
    ],
    height: 265
});

grid.appendTo('#Grid');

grid.toolbarClick = (args: Object) => {
    if (args['item'].id === 'Grid_excelexport') { // 'Grid_excelexport' -> Grid control id + _ + toolbar item name
        grid.serverExcelExport("Home/ExcelExport");
    }
};
```

The server action takes the grid model as a string, converts it to a `Grid` object, and calls `ExcelExport<T>`:

```csharp
public ActionResult ExcelExport(string gridModel)
{
    GridExcelExport exp = new GridExcelExport();
    Grid gridProperty = ConvertGridObject(gridModel);
    return exp.ExcelExport<OrdersDetails>(gridProperty, OrderRepository.GetAllRecords());
}
```

The docs sample also has a `ConvertGridObject` helper and a `GridColumnModel` class. They read the `columns` list from the same JSON string. The CSV export uses `serverCsvExport` in the same way.

### Export as a Memory Stream

To get the Excel file as a memory stream instead of a browser download, set `AsMemoryStream` to `true` in the `ExcelExport` method. The docs say the same option works for `CsvExport`:

```csharp
public object ExcelExport(string gridModel)
{
    GridExcelExport exp = new GridExcelExport();
    Grid gridProperty = ConvertGridObject(gridModel);
    return (MemoryStream)exp.ExcelExport<OrdersDetails>(gridProperty, OrderRepository.GetAllRecords(), true);
}
```

The docs also show how to merge the memory stream with another stream or a local file. That code is not repeated here. Multiple grids in one export are not supported with server-side export.

### Export with Server Formatting

Send the current data and visible columns to your own endpoint. Then download the file the endpoint returns. Use this only when you need your own server endpoint. The live docs use `serverExcelExport` (see [Export to Server](#export-to-server)).

Not verified against the live docs: the `fetch` pattern below. The old sample built a `payload` but did not send it. This version sends it in the request body. The names `getCurrentViewRecords` and `getVisibleColumns` are on the API reference page.

```ts
const exportWithServerProcessing = () => {
  const payload = {
    gridData: grid.getCurrentViewRecords(),
    columns: grid.getVisibleColumns(),
    fileName: 'orders.xlsx'
  };

  fetch('/api/grid/export', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  })
  .then(response => response.blob())
  .then(blob => {
    const url = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'orders.xlsx';
    a.click();
    window.URL.revokeObjectURL(url);
  });
};
```

### Export Event Handling

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['ExcelExport'],
  excelExportComplete: (args: any) => {
    console.log('Excel export completed');
  },
  excelQueryCellInfo: (args: any) => {
    // Customize individual cells
    if (args.column.field === 'Freight' && args.value > 50) {
      args.style = { backColor: '#FFC000' };
    }
  }
});

grid.appendTo('#grid');
```

## Limitations

- Multiple grids export is not supported with server-side export.
- The docs sample for same-sheet export uses `AppendToPage`, while the docs text names `AppendToSheet`. Check this before you rely on either value.
- Source: Syncfusion docs, Excel export pages. The samples above are shortened and have not been run.
