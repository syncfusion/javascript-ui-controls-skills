---
name: pdf-export
description: 'PDF export in Syncfusion Grid: options, headers/footers, templates, server export.'
---

# Export to PDF

## Table of Contents
- [Overview](#overview)
- [PDF Export Basics](#pdf-export-basics)
- [PDF Configuration](#pdf-configuration)
- [Headers and Footers](#headers-and-footers)
- [Column, Font and Cell Customization](#column-font-and-cell-customization)
- [Server-Side Export](#server-side-export)
  - [Custom PDF Generation](#custom-pdf-generation)
- [Limitations](#limitations)

## When to Use This Reference

- Export grid data to PDF documents
- Configure PDF layout, page breaks, and orientation
- Apply formatting, headers, and footers to exports
- Include images and custom content in PDF
- Handle large dataset exports and file generation

## Overview

Export grid data to PDF format with customization for headers, footers, styling, page layout, and orientation. The PDF export feature allows you to programmatically or manually export grid data with full control over columns, filters, and custom formatting.

## PDF Export Basics

### Enable PDF Export

```ts
import { Grid, Toolbar, PdfExport, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, PdfExport, Page);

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
  toolbar: ['PdfExport'],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Programmatic PDF Export

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ]
});

grid.appendTo('#grid');

// Export grid to PDF
grid.pdfExport();

// Export with filename
grid.pdfExport('Orders.pdf');
```

### Show a Spinner While Exporting

Call `showSpinner` in the `toolbarClick` event when the PDF item is clicked. Call `hideSpinner` in the `pdfExportComplete` event:

```ts
import { Grid, Toolbar, PdfExport, ClickEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, PdfExport);

let grid: Grid = new Grid({
    dataSource: data,
    allowPaging: true,
    allowPdfExport: true,
    toolbarClick: toolbarClick,
    pdfExportComplete: pdfExportComplete,
    toolbar: ['PdfExport'],
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
        { field: 'ProductName', headerText: 'Product Name', width: 110 },
        { field: 'Quantity', headerText: 'Quantity', width: 100 }
    ],
    height: 272
});

grid.appendTo('#Grid');

function toolbarClick(args: ClickEventArgs) {
    if (args.item.id === 'Grid_pdfexport') { // 'Grid_pdfexport' -> Grid control id + _ + toolbar item name
        (grid as Grid).showSpinner();
        (grid as Grid).pdfExport();
    }
}

function pdfExportComplete() {
    (grid as Grid).hideSpinner();
}
```

## PDF Configuration

### Set File Name and Title

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['PdfExport'],
  pdfExportProperties: {
    fileName: 'orders.pdf'
  }
});

grid.appendTo('#grid');
```

### PDF Export Settings

```ts
import { Grid, Toolbar, PdfExport } from '@syncfusion/ej2-grids';

Grid.Inject(Toolbar, PdfExport);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, type: 'number' },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ],
  toolbar: ['PdfExport'],
  pdfExportProperties: {
    fileName: 'Orders.pdf',
    pageOrientation: 'Portrait',
    pageSize: 'A4'
  }
});

grid.appendTo('#grid');
```

### Page Orientation

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['PdfExport'],
  pdfExportProperties: {
    fileName: 'Orders.pdf',
    pageOrientation: 'Landscape'  // or 'Portrait'
  }
});

grid.appendTo('#grid');
```

### Page Size

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['PdfExport'],
  pdfExportProperties: {
    pageOrientation: 'Landscape',
    pageSize: 'A4'  // A4, A3, A5, Letter, Legal, etc.
  }
});

grid.appendTo('#grid');
```

### Export Selected Records

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: [{
    text: 'Export Selected',
    id: 'grid_export_selected',
    prefixIcon: 'e-icons e-export-pdf'
  }],
  toolbarClick: (args: any) => {
    if (args.item.id === 'grid_export_selected') {
      const pdfExportProperties = {
        dataSource: grid.getSelectedRecords()
      };
      grid.pdfExport(pdfExportProperties);
    }
  },
  allowSelection: true
});

grid.appendTo('#grid');
```

### Filtered Data Export

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  toolbar: [{
    text: 'Export PDF',
    id: 'grid_export_pdf',
    prefixIcon: 'e-icons e-export-pdf'
  }],
  toolbarClick: (args: any) => {
    if (args.item.id === 'grid_export_pdf') {
      grid.pdfExport();  // Exports filtered/sorted data
    }
  },
  allowFiltering: true
});

grid.appendTo('#grid');
```

## Headers and Footers

### Add Page Header

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['PdfExport'],
  pdfExportProperties: {
    fileName: 'Orders.pdf',
    header: {
      fromTop: 0,
      height: 60,
      contents: [
        {
          type: 'Text',
          value: 'Orders Report',
          position: { x: 150, y: 50 },
          style: { fontSize: 20, fontFamily: 'Calibri' }
        }
      ]
    }
  }
});

grid.appendTo('#grid');
```

### Add Page Footer

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['PdfExport'],
  pdfExportProperties: {
    fileName: 'Orders.pdf',
    footer: {
      fromBottom: 10,
      height: 60,
      contents: [
        {
          type: 'PageNumber',
          pageNumberType: 'Arabic',
          format: 'Page {$current} of {$total}', // optional
          position: { x: 0, y: 25 },
          style: { textBrushColor: '#4169e1', fontSize: 15, hAlign: 'Center' }
        }
      ]
    }
  }
});

grid.appendTo('#grid');
```

### Add Custom Logo

Use an image in the header. The docs use a base64 string of a `.jpeg` image as `src`. Set the image size with `size`:

```ts
let exportProperties: PdfExportProperties = {
    header: {
        fromTop: 0,
        height: 130,
        contents: [
            {
                type: 'Image',
                src: image, // base64 string of a .jpeg image
                position: { x: 40, y: 10 },
                size: { height: 100, width: 150 },
            },
        ]
    }
};
```

### Draw a Line in the Header or Footer

Add a `Line` element to `header.contents` or `footer.contents`. The docs list these dash styles: `Dash`, `Dot`, `DashDot`, `DashDotDot` and `Solid`:

```ts
let exportProperties: PdfExportProperties = {
    header: {
        fromTop: 0,
        height: 130,
        contents: [
            {
                type: 'Line',
                style: { penColor: '#000080', penSize: 2, dashStyle: 'Solid' },
                points: { x1: 0, y1: 4, x2: 685, y2: 4 },
            }
        ]
    },
    footer: {
        fromBottom: 10,
        height: 60,
        contents: [
            {
                type: 'Line',
                style: { penColor: '#000080', penSize: 2, dashStyle: 'Dot' },
                points: { x1: 0, y1: 4, x2: 685, y2: 4 },
            },
        ],
    },
};
```

### Repeat the Column Header on Every Page

By default, the column header appears only on the first page of the PDF. To show it on every page, set `repeatHeader` to `true` on the `pdfGrid` of the header row. Do this in the `pdfHeaderQueryCellInfo` event:

```ts
import { Grid, Toolbar, Page, PdfExport, ClickEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Toolbar, PdfExport);

let grid: Grid = new Grid({
    dataSource: purchaseData,
    allowPdfExport: true,
    toolbar: ['PdfExport'],
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
        { field: 'Freight', headerText: 'Freight', width: 80 },
        { field: 'ShipName', headerText: 'Ship Name', width: 120 }
    ],
    height: 230,
});

grid.appendTo('#Grid');

grid.toolbarClick = (args: ClickEventArgs) => {
    if (args['item'].id === 'Grid_pdfexport') {
        grid.pdfExport();
    }
};

grid.pdfHeaderQueryCellInfo = (args: any) => {
    if (args.cell && args.cell.row && args.cell.row.pdfGrid) {
        args.cell.row.pdfGrid.repeatHeader = true;
    }
};
```

The docs use `Grid_pdfexport` as the toolbar item id. The id is the grid id, an underscore, then the item name.

## Column, Font and Cell Customization

### Show or Hide Columns While Exporting

Change column visibility in the `toolbarClick` event, then call `pdfExport`. Restore the columns in the `pdfExportComplete` event. The docs example shows the hidden `CustomerID` column and hides `ShipCity` during the export:

```ts
import { Grid, Toolbar, PdfExport, Column } from '@syncfusion/ej2-grids';
import { ClickEventArgs } from '@syncfusion/ej2-navigations';

Grid.Inject(Toolbar, PdfExport);

let grid: Grid = new Grid({
    dataSource: data,
    allowPdfExport: true,
    pdfExportComplete: pdfExportComplete,
    toolbarClick: toolbarClick,
    toolbar: ['PdfExport'],
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', visible: false, width: 100 },
        { field: 'ShipCity', headerText: 'ShipCity', width: 120 },
        { field: 'ShipCountry', headerText: 'Ship Country', width: 100 },
    ],
    height: 272
});

grid.appendTo('#Grid');

function toolbarClick(args: ClickEventArgs) {
    if (args.item.id === 'Grid_pdfexport') { // 'Grid_pdfexport' -> Grid control id + _ + toolbar item name
        ((grid as Grid).columns[1] as Column).visible = true;
        ((grid as Grid).columns[2] as Column).visible = false;
        (grid as Grid).pdfExport();
    }
}

function pdfExportComplete() {
    ((grid as Grid).columns[1] as Column).visible = false;
    ((grid as Grid).columns[2] as Column).visible = true;
}
```

### Change the Default Font

By default, the PDF uses Helvetica. Set the `theme` property of `pdfExportProperties` to change the font and colors. The docs list these default fonts: `Helvetica`, `TimesRoman`, `Courier`, `Symbol` and `ZapfDingbats`. The docs example sets the header, caption and record styles. It uses `PdfStandardFont` from `@syncfusion/ej2-pdf-export`:

```ts
import { PdfStandardFont, PdfFontFamily, PdfFontStyle } from '@syncfusion/ej2-pdf-export';
import { PdfExportProperties } from '@syncfusion/ej2-grids';

let pdfExportProperties: PdfExportProperties = {
    theme: {
        header: {
            font: new PdfStandardFont(PdfFontFamily.TimesRoman, 11, PdfFontStyle.Bold),
            fontColor: '#000080',
            bold: true,
            border: { color: '#5A5A5A', dashStyle: 'Solid' },
        },
        caption: {
            font: new PdfStandardFont(PdfFontFamily.TimesRoman, 9),
            fontColor: '#0B6623',
            bold: true,
        },
        record: {
            font: new PdfStandardFont(PdfFontFamily.TimesRoman, 10),
            fontColor: '#B22222',
            bold: true,
        },
    }
};

grid.pdfExport(pdfExportProperties);
```

### Conditional Cell Formatting

Use the `pdfQueryCellInfo` event to change the background of a cell in the PDF. The docs example colors the `Freight` cell by its value. The `queryCellInfo` event does the same for the grid on screen:

```ts
import { PdfQueryCellInfoEventArgs, PdfStyle } from '@syncfusion/ej2-grids';

function pdfQueryCellInfo(args: PdfQueryCellInfoEventArgs) {
    if (args.column.field === 'Freight') {
        if ((args.value as number) < 30) {
            (args.style as PdfStyle) = { backgroundColor: '#99ffcc' };
        } else if ((args.value) < 60) {
            (args.style as PdfStyle) = { backgroundColor: '#ffffb3' };
        } else {
            (args.style as PdfStyle) = { backgroundColor: '#ff704d' };
        }
    }
}
```

The docs sample sets `pdfQueryCellInfo: pdfQueryCellInfo` in the grid options. The `queryCellInfo` handler in the docs sample is not shown here.

## Server-Side Export

### Export to Server

The grid sends its properties to a server action with `serverPdfExport`. The server builds the PDF with the Grid server export library (`Syncfusion.EJ2` and `Syncfusion.EJ2.GridExport`). The docs use an ASP.NET Core action named `PdfExport`:

```ts
import { Grid, Toolbar, PdfExport } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';
import { ClickEventArgs } from '@syncfusion/ej2-navigations';

Grid.Inject(Toolbar, PdfExport);

let data: DataManager = new DataManager({
    url: "Home/DataSource",
    adaptor: new UrlAdaptor()
});

let grid: Grid = new Grid({
    dataSource: data,
    toolbar: ['PdfExport'],
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 150 },
        { field: 'ShipCity', headerText: 'Ship City', width: 150 },
        { field: 'ShipName', headerText: 'Ship Name', width: 150 }
    ],
    height: 273
});

grid.appendTo('#Grid');

grid.toolbarClick = (args: ClickEventArgs) => {
    if (args['item'].id === 'Grid_pdfexport') { // 'Grid_pdfexport' -> Grid control id + _ + toolbar item name
        grid.serverPdfExport("Home/PdfExport");
    }
};
```

The server action takes the grid model as a string. It converts the string to a `Grid` object and calls `PdfExport<T>`:

```csharp
public ActionResult PdfExport(string gridModel)
{
    GridPdfExport exp = new GridPdfExport();
    Grid gridProperty = ConvertGridObject(gridModel);
    return exp.PdfExport<OrdersDetails>(gridProperty, OrdersDetails.GetAllRecords());
}
```

The `ConvertGridObject` helper and the `GridColumnModel` class are in the docs sample. They read the `columns` list from the same JSON string.

### Export as a Memory Stream

To get the PDF as a memory stream instead of a download, pass `true` as the third argument of `PdfExport`:

```csharp
public object PdfExport(string gridModel)
{
    GridPdfExport exp = new GridPdfExport();
    Grid gridProperty = ConvertGridObject(gridModel);
    // Pass true as the third parameter to get the memory stream of the exported grid data.
    return (MemoryStream)exp.PdfExport<OrdersDetails>(gridProperty, OrdersDetails.GetAllRecords(), true);
}
```

### Merge the Grid PDF with Other PDFs

The docs merge the grid's memory stream with another PDF using `PdfDocumentBase.Merge` from `Syncfusion.Pdf`. Three sources are covered: an existing memory stream, an existing file stream, and a local file. In each case the grid stream goes into a new `PdfDocument`. The merged result is saved to a new memory stream and returned. Dispose the input streams when you are done.

### Export with Summary

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['PdfExport'],
  pdfExportProperties: {
    footer: {
      height: 80,
      contents: [
        {
          type: 'Text',
          value: `Total Records: ${grid.currentViewData.length}`,
          position: { x: 200, y: 20 }
        },
        {
          type: 'Text',
          value: `Exported on: ${new Date().toLocaleDateString()}`,
          position: { x: 200, y: 40 }
        }
      ]
    }
  }
});

grid.appendTo('#grid');
```

### Custom PDF Generation

Send the current records, a title and the visible columns to your own endpoint. Then download the PDF it returns. Use this only when you need your own endpoint. The live docs use `serverPdfExport` with a server action URL (see [Export to Server](#export-to-server)).

Not verified against the live docs: the `fetch` pattern below. The old sample built a `payload` but did not send it. This version sends it in the request body. The names `getCurrentViewRecords` and `getVisibleColumns` are on the API reference page.

```ts
const exportWithCustomization = () => {
  const payload = {
    gridData: grid.getCurrentViewRecords(),
    title: 'Orders Report',
    columns: grid.getVisibleColumns(),
    fileName: 'orders.pdf'
  };

  fetch('/api/grid/generate-pdf', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  })
  .then(response => response.blob())
  .then(blob => {
    const url = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'orders.pdf';
    a.click();
    window.URL.revokeObjectURL(url);
  });
};
```

### Export Events

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  toolbar: ['PdfExport'],
  pdfExportComplete: (args: any) => {
    console.log('PDF export completed');
  },
  pdfQueryCellInfo: (args: any) => {
    // Customize individual cells in PDF
    if (args.column.field === 'Freight' && args.value > 50) {
      args.style = { backgroundColor: '#ff704d' };
    }
  }
});

grid.appendTo('#grid');
```

## Limitations

- Multiple grids export is not supported with server-side export.
- Use `pdfExportProperties.hierarchyExportMode` to control child grids in a hierarchy export. The modes are `Expanded`, `All` and `None`.
- Source: Syncfusion docs, PDF export pages. The samples above are shortened and have not been run.
