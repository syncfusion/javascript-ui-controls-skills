# Paging

## Table of Contents
- [Overview](#overview)
- [Enable Paging](#enable-paging)
- [Paging Configuration](#paging-configuration)
- [Pager Customization](#pager-customization)
  - [Hide Pager](#hide-pager)
  - [Custom Pager Template](#custom-pager-template)
- [Page Size Dropdown](#page-size-dropdown)
- [Pager Template](#pager-template)
- [Pager Position](#pager-position)
- [Page Events](#page-events)
- [Programmatic Control](#programmatic-control)
- [Page Number in the URL](#page-number-in-the-url)
- [Page Size from Parent Height](#page-size-from-parent-height)

## When to Use This Reference

- Enable paging to divide large datasets into pages
- Configure page size and navigation controls
- Implement custom pager templates and styling
- Handle page change events and programmatic control
- Optimize performance with server-side paging

## Overview

Paging divides large datasets into manageable pages, improving load performance and user experience. It displays a specified number of records per page with navigation controls.

Set `allowPaging: true` to turn paging on. The pager renders at the bottom of the grid by default. The `Page` module must be injected.

> **CSS Requirement:** The Pager (page number buttons, navigation arrows, page-size dropdown) relies on `@syncfusion/ej2-grids/styles/material3.css`. If this import is missing from your CSS file, the pager will render without any styling. Always include the full set of CSS imports — see [Getting Started CSS References](getting-started.md#css-references) for the complete list.

## Enable Paging

### Basic Paging Setup

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const data = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' }
  ],
  allowPaging: true
});

grid.appendTo('#grid');
```

### Without Module Injection

The `Page` module must be injected for paging to work. Without it, the pager will not render.

```ts
// ❌ This won't work - Page module not injected
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true
});

// ✅ This will work
Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true
});

grid.appendTo('#grid');
```

## Paging Configuration

### Configure Page Settings

Paging options go in `pageSettings`.

- `pageSize`: records per page. Default is `12`.
- `pageCount`: number of page links shown in the pager. Default is `8`.
- `currentPage`: the active page. Default is `1`.
- `pageSizes`: a boolean or an array of strings for the page size dropdown. See [Page Size Dropdown](#page-size-dropdown).

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const pageSettings = {
  pageSize: 12,   // Records per page (default: 12)
  pageCount: 8,   // Page links to display in the pager (default: 8)
  currentPage: 1  // Currently active page (default: 1)
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowPaging: true,
  pageSettings: pageSettings
});

grid.appendTo('#grid');
```

### Change Page Size

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const data = [...];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 20 }
});

grid.appendTo('#grid');

// Change page size programmatically
function changePageSize(size: number) {
  grid.pageSettings.pageSize = size;
}

document.getElementById('size10')?.addEventListener('click', () => changePageSize(10));
document.getElementById('size20')?.addEventListener('click', () => changePageSize(20));
document.getElementById('size50')?.addEventListener('click', () => changePageSize(50));
```

### Set Initial Page

```ts
const pageSettings = {
  pageSize: 12,
  currentPage: 2  // Start on page 2
};

const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  pageSettings: pageSettings
});

grid.appendTo('#grid');
```

### Server-Side Paging

Enable server-side paging with DataManager:

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Page);

const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', format: 'C2', width: 120 }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 20 }
});

grid.appendTo('#grid');
```

### Server Endpoint Expectations

The server should accept these parameters and return paginated results:

```
GET /api/orders?$skip=0&$take=20

Response:
{
  "result": [
    { "OrderID": 10248, "CustomerID": "VINET", ... },
    ...
  ],
  "count": 830  // Total records available
}
```

## Pager Customization

### Change Page Count

Set `pageSettings.pageCount` to change how many page links the pager shows. The default is `8`.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  pageSettings: { pageSize: 10, pageCount: 5 }
});

grid.appendTo('#grid');

// Change page count at run time
grid.pageSettings.pageCount = 3;
```

### Hide Pager

Set `showPagerContainer` to `false` to hide the pager. Keep `allowPaging` set to `true` so paging still works.

Not verified against the live docs: the `showPagerContainer` property. It is not on the API reference page, and the paging guide does not mention it.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  showPagerContainer: false
});

grid.appendTo('#grid');
```

### Custom Pager Template

Put custom elements in the pager with a pager template. The paging guide sets this with `pageSettings.template`, and the full example is in [Pager Template](#pager-template) below. This section gives the short form.

Live docs differ: the old sample set a top-level `pagerTemplate` property and used `totalPages`. The API reference page does list `pagerTemplate` (string or function, default `null`). The paging guide uses `pageSettings.template`. The guide's variable is `totalPage`, not `totalPages`. The sample below uses the guide's names. The string form of the template is not shown in the guide, which uses an element selector.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  pageSettings: {
    template: '<div class="e-pagercontainer"><div class="e-pageritem">${currentPage} of ${totalPage}</div></div>'
  }
});

grid.appendTo('#grid');
```

## Page Size Dropdown

Set `pageSettings.pageSizes` to show a page size dropdown in the pager.

- `pageSizes: true` shows the default options: `All`, `5`, `10`, `15`, `20`.
- `pageSizes: ['5', '10', '20', 'All']` (an array of strings) sets your own options.

```ts
const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  pageSettings: { pageSizes: true, pageSize: 12 },
  columns: [...]
});
```

## Pager Template

Set `pageSettings.template` to put custom elements in the pager. Inside the template you can use `currentPage`, `pageSize`, `pageCount`, `totalPage` and `totalRecordCount`. The live sample passes the template as an element selector, `'#template'`, and it renders a NumericTextBox in the pager. The sample below is shortened to the setting.

```ts
const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  pageSettings: { template: '#template', pageSize: 5 },
  columns: [...]
});
```

In the template's `change` handler, call `grid.pagerModule.goToPage(value)` to move to the page the user types.

## Pager Position

The pager renders at the bottom of the grid. To show it at the top, move the pager element in the `dataBound` event. The live sample gets the `e-gridpager` element and inserts it before the header, toolbar, or group drop area. The code below is a simplified version. It inserts the pager before the first child of the grid element, so check the placement in your layout.

```ts
const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  dataBound: () => {
    const pager = grid.getPager();
    grid.element.insertBefore(pager, grid.element.firstChild);
  },
  columns: [...]
});
```

- `getPager()` returns the pager element.

## Page Events

### Page Change Event

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  actionComplete: (args: any) => {
    if (args.requestType === 'paging') {
      console.log('Current page:', grid.pageSettings.currentPage);
      console.log('Page size:', grid.pageSettings.pageSize);
    }
  }
});

grid.appendTo('#grid');
```

### Paging Events

The grid raises `actionBegin` before a paging action, such as a page change or page size change. It raises `actionComplete` after the action.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  actionBegin: (args: any) => {
    if (args.requestType === 'paging') {
      console.log('Navigating to page:', args.currentPage);
    }
  },
  actionComplete: (args: any) => {
    if (args.requestType === 'paging') {
      console.log('Page changed successfully');
    }
  }
});

grid.appendTo('#grid');
```

The pager also raises its own events: `created` when the pager is created, `click` when a page number is clicked, and `dropDownChanged` when a value is picked from the page size dropdown.

## Programmatic Control

### Navigate to Specific Page

Use `goToPage` on the pager module.

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true
});

grid.appendTo('#grid');

// Navigate to a specific page
function goToPage(pageNumber: number) {
  grid.pagerModule.goToPage(pageNumber);
}

document.getElementById('goBtn')?.addEventListener('click', () => {
  const pageInput = document.getElementById('pageInput') as HTMLInputElement;
  if (pageInput) {
    goToPage(parseInt(pageInput.value));
  }
});
```

### Get Current Page Info

```ts
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true
});

grid.appendTo('#grid');

function getCurrentPageInfo() {
  return {
    currentPage: grid.pageSettings.currentPage,
    pageSize: grid.pageSettings.pageSize
  };
}

// Usage
console.log(getCurrentPageInfo());
// Output: { currentPage: 1, pageSize: 12 }
```

### First and Last Page Navigation

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  pageSettings: { pageSize: 20 }
});

grid.appendTo('#grid');

function goToFirstPage() {
  grid.pagerModule.goToPage(1);
}

function goToLastPage() {
  const totalRecords = data.length;
  const totalPages = Math.ceil(totalRecords / grid.pageSettings.pageSize!);
  grid.pagerModule.goToPage(totalPages);
}

document.getElementById('firstBtn')?.addEventListener('click', goToFirstPage);
document.getElementById('lastBtn')?.addEventListener('click', goToLastPage);
```

### Dynamic Page Navigation

```ts
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  pageSettings: { pageSize: 20 }
});

grid.appendTo('#grid');

// Navigate to previous page
function previousPage() {
  const currentPage = grid.pageSettings.currentPage || 1;
  if (currentPage > 1) {
    grid.pagerModule.goToPage(currentPage - 1);
  }
}

// Navigate to next page
function nextPage() {
  const currentPage = grid.pageSettings.currentPage || 1;
  const totalRecords = data.length;
  const totalPages = Math.ceil(totalRecords / grid.pageSettings.pageSize!);
  if (currentPage < totalPages) {
    grid.pagerModule.goToPage(currentPage + 1);
  }
}

document.getElementById('prevBtn')?.addEventListener('click', previousPage);
document.getElementById('nextBtn')?.addEventListener('click', nextPage);
```

### Paging with Remote Data

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Page);

const remoteData = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

const grid = new Grid({
  dataSource: remoteData,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowPaging: true,
  pageSettings: {
    pageSize: 20
  }
});

grid.appendTo('#grid');
```

### Server-Side Paging Implementation

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

let gridInstance: Grid;

const grid = new Grid({
  dataSource: [],
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 20 },
  actionBegin: (args: any) => {
    if (args.requestType === 'paging') {
      handlePageChange(args.currentPage, args.pageSize);
    }
  }
});

grid.appendTo('#grid');
gridInstance = grid;

function handlePageChange(pageNumber: number, pageSize: number) {
  // Send request to server with page number and size
  fetch(`/api/orders?page=${pageNumber}&pageSize=${pageSize}`)
    .then(response => response.json())
    .then((data: any) => {
      gridInstance.dataSource = data.result;
    })
    .catch(error => console.error('Paging error:', error));
}

// Initial load
handlePageChange(1, 20);
```

### Total Records Count

For local data, the total is the length of the array. The sample assumes `data` is local.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true
});

grid.appendTo('#grid');

function getTotalPages(): number {
  const totalRecords = data.length;
  const pageSize = grid.pageSettings.pageSize || 12;
  return Math.ceil(totalRecords / pageSize);
}

function getPageInfo() {
  return {
    currentPage: grid.pageSettings.currentPage,
    totalPages: getTotalPages(),
    totalRecords: data.length,
    pageSize: grid.pageSettings.pageSize
  };
}

console.log(getPageInfo());
```

## Page Number in the URL

Set `pageSettings.enableQueryString: true` to add the current page to the URL as a query string. Users can copy and share the URL. When someone opens it, the grid loads on that page.

```ts
const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  pageSettings: { enableQueryString: true },
  columns: [...]
});
```

## Page Size from Parent Height

Use `calculatePageSizeByParentHeight` to set the page size from the height of the parent element. The method returns a page size, which you then set on `pageSettings.pageSize`. The live sample passes a height in pixels as a string.

```ts
const pageSize = grid.calculatePageSizeByParentHeight('400');
grid.pageSettings.pageSize = pageSize;
```

## See Also

- [Grouping](grouping.md) — group with paging
