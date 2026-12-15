---
name: performance-optimization
description: 'Performance optimization in Syncfusion Grid: paging, virtual scrolling, infinite scrolling, column virtualization, column templates, custom resource builds, server-side data limits, and Excel export limits.'
---

# Performance Optimization

## Table of Contents
- [When to Use This Reference](#when-to-use-this-reference)
- [Overview](#overview)
- [Virtual Scrolling](#virtual-scrolling)
- [Large Datasets](#large-datasets)
  - [Paging](#paging)
  - [Row Virtualization or Infinite Scrolling](#row-virtualization-or-infinite-scrolling)
    - [Enable Virtual Scrolling](#enable-virtual-scrolling)
    - [Virtual + Infinite Scroll](#virtual--infinite-scroll)
  - [Column Virtualization](#column-virtualization)
  - [Browser Height Limit in Virtual Scrolling](#browser-height-limit-in-virtual-scrolling)
- [Lazy Loading](#lazy-loading)
  - [Lazy Load Grouping](#lazy-load-grouping)
  - [Lazy Load Detail Template](#lazy-load-detail-template)
- [Data Aggregation](#data-aggregation)
  - [Efficient Aggregates](#efficient-aggregates)
  - [Grouped Aggregates](#grouped-aggregates)
- [Caching Strategies](#caching-strategies)
  - [Enable Caching with Virtual Scroll](#enable-caching-with-virtual-scroll)
  - [Data caching with LocalStorage](#data-caching-with-localstorage)
- [Custom Cell Content](#custom-cell-content)
- [Smaller Script and CSS Files](#smaller-script-and-css-files)
- [Update Cell Values Without Server Calls](#update-cell-values-without-server-calls)
- [Server-Side Data Operations with Adaptors](#server-side-data-operations-with-adaptors)
- [MaxJsonLength Error](#maxjsonlength-error)
- [Excel Row Limit on Export](#excel-row-limit-on-export)
- [Memory Management](#memory-management)
  - [Clean Up Resources](#clean-up-resources)
  - [Dispose Patterns](#dispose-patterns)
- [Benchmarking](#benchmarking)
  - [Performance Metrics](#performance-metrics)
  - [Memory Profiling](#memory-profiling)
- [Best Practices](#best-practices)
  - [Configuration Best Practices](#configuration-best-practices)
- [Notes](#notes)

## When to Use This Reference

- Speed up the first load of a grid with many rows or columns
- Choose between paging, virtual scrolling, and infinite scrolling
- Make the grid faster when cells show images or custom elements
- Reduce script size with a custom build
- Fix server-side data errors on large payloads
- Export very large data sets

## Overview

A grid is made of rows and columns. Each cell adds elements to the DOM (Document Object Model). For example, 10 rows and 10 columns create 100 cells. Render only the rows and columns the user can see. This keeps the grid fast.

Track these metrics when you tune the grid:

- **Load Time**: Initial grid initialization
- **Render Time**: Time to display rows
- **Interaction Speed**: Response to user actions (sort, filter, search)
- **Memory Usage**: RAM consumption
- **Scroll Performance**: Smoothness when scrolling

## Virtual Scrolling

Virtual scrolling renders only the visible rows. This keeps large datasets fast. The docs say row virtualization needs the `VirtualScroll` module, `enableVirtualization: true` and a fixed `height`. Not verified against the live docs: the rule of thumb of 10k+ rows. The full sample with 50,000 rows is in Enable Virtual Scrolling under Large Datasets below. Minimal setup:

```ts
import { Grid, VirtualScroll } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll);

const grid: Grid = new Grid({
  dataSource: data,
  enableVirtualization: true,
  height: 400,
  rowHeight: 40,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 150 }
  ]
});

grid.appendTo('#Grid');
```

## Large Datasets

### Paging

Use paging to split large data into pages. Users move between pages. This reduces the work on each render. See the Paging documentation for setup.

### Row Virtualization or Infinite Scrolling

Use one of these two features for large row counts:

- **Virtual scrolling (row virtualization)** renders only the rows inside the grid viewport. Other rows load as the user scrolls.
- **Infinite scrolling** loads data on demand. In the default mode, a new block of rows loads when the vertical scrollbar reaches the end.

See the Virtual Scrolling and Infinite Scrolling documentation for setup.

#### Enable Virtual Scrolling

Virtual scrolling renders only visible rows, making it ideal for large datasets (10k+ rows).

```ts
import { Grid, VirtualScroll, Page, Sort, Filter } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll, Page, Sort, Filter);

// Generate large dataset
const generateData = (count: number) => {
  const data = [];
  for (let i = 0; i < count; i++) {
    data.push({
      OrderID: 10248 + i,
      CustomerName: `Customer ${i + 1}`,
      OrderDate: new Date(1996, 6, 4 + i),
      Freight: Math.random() * 100,
      ShipCity: ['Reims', 'Münster', 'Rio de Janeiro', 'Lyon', 'Graz'][i % 5],
      Status: ['Active', 'Inactive', 'Pending'][i % 3]
    });
  }
  return data;
};

const largeDataset = generateData(50000);  // 50,000 rows

const grid = new Grid({
  dataSource: largeDataset,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'OrderDate', headerText: 'Order Date', type: 'date', width: 130 },
    { field: 'Freight', headerText: 'Freight', type: 'number', format: 'C2', width: 120 },
    { field: 'ShipCity', headerText: 'Ship City', width: 150 },
    { field: 'Status', headerText: 'Status', width: 120 }
  ],
  enableVirtualization: true,  // Enable virtual scrolling
  enableColumnVirtualization: true,  // Virtualize columns too
  allowSorting: true,
  allowFiltering: true,
  height: '500px',
  rowHeight: 48
});

grid.appendTo('#grid');
```

#### Virtual + Infinite Scroll

Combines virtual scrolling with infinite scroll loading. Not verified against the live docs: using both settings in the same grid.

```ts
import { Grid, VirtualScroll, InfiniteScroll, Sort } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll, InfiniteScroll, Sort);

const grid = new Grid({
  dataSource: largeDataset,
  columns: [...],
  enableVirtualization: true,
  enableInfiniteScrolling: true,
  infiniteScrollSettings: {
    enableCache: true,
    maxBlocks: 5,  // Cache 5 blocks
    initialBlocks: 2
  },
  allowSorting: true,
  height: '500px'
});

grid.appendTo('#grid');
```

### Column Virtualization

Column virtualization renders only the columns inside the viewport. Users scroll horizontally to see more columns. Use it when the grid has many columns.

You can turn on row and column virtualization together. The grid then loads only the visible rows and columns.

```ts
const grid = new Grid({
  dataSource: data,
  enableColumnVirtualization: true,
  height: '500px',
  columns: [
    // Define many columns - only visible ones are rendered
    { field: 'OrderID', width: 100 },
    { field: 'CustomerName', width: 150 },
    { field: 'OrderDate', width: 130 },
    { field: 'Freight', width: 120 },
    { field: 'ShipCity', width: 150 },
    { field: 'ShipAddress', width: 200 },
    // ... more columns
  ]
});

grid.appendTo('#grid');
```

### Browser Height Limit in Virtual Scrolling

Browsers limit the maximum element height. Very large virtual scroll areas can hit this limit. The live page only links to a separate article for this topic. Read that article for the steps.

## Lazy Loading

### Lazy Load Grouping

Load group data on demand when groups are expanded. Set `groupSettings.enableLazyLoading` to `true`. The `requestType` value checked in `actionComplete` is not verified against the live docs.

```ts
import { Grid, Group, LazyLoadGroup, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Group, LazyLoadGroup, Page);

const data = [
  { OrderID: 10248, CustomerName: 'VINET', ShipCity: 'Reims' },
  { OrderID: 10249, CustomerName: 'TOMSP', ShipCity: 'Münster' },
  // ... more data
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'ShipCity', headerText: 'Ship City', width: 150 }
  ],
  allowGrouping: true,
  groupSettings: {
    columns: ['ShipCity'],
    enableLazyLoading: true  // Enable lazy load grouping
  },
  height: '500px',
  actionComplete: (args: any) => {
    if (args.requestType === 'grouping') {
      console.log('Group headers loaded');
    }
  }
});

grid.appendTo('#grid');
```

### Lazy Load Detail Template

Load detail row data only when expanded.

```ts
import { Grid, DetailRow, Page } from '@syncfusion/ej2-grids';

Grid.Inject(DetailRow, Page);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  detailTemplate: '<div>Loading details...</div>',
  detailDataBound: (args: any) => {
    // Fetch detail data when row is expanded
    console.log('Detail row expanded:', args.data.OrderID);
    // Optionally update detail content here
  },
  allowPaging: true,
  pageSettings: { pageSize: 20 }
});

grid.appendTo('#grid');
```

## Data Aggregation

### Efficient Aggregates

Use aggregates on large datasets with proper settings.

```ts
import { Grid, Aggregate, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Aggregate, Page);

const grid = new Grid({
  dataSource: generateData(100000),
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  aggregates: [
    {
      columns: [
        { field: 'Freight', type: 'Sum', footerTemplate: 'Total: ${Sum}' },
        { field: 'Freight', type: 'Average', footerTemplate: 'Average: ${Average}' },
        { field: 'Freight', type: 'Count', footerTemplate: 'Count: ${Count}' }
      ]
    }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 50 }
});

grid.appendTo('#grid');
```

### Grouped Aggregates

Aggregates on grouped data with lazy loading. Use `groupFooterTemplate` and `groupCaptionTemplate` for group rows.

```ts
import { Grid, Group, Aggregate, LazyLoadGroup } from '@syncfusion/ej2-grids';

Grid.Inject(Group, Aggregate, LazyLoadGroup);

const grid = new Grid({
  dataSource: generateData(50000),
  columns: [
    { field: 'ShipCity', headerText: 'City', width: 150 },
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  allowGrouping: true,
  groupSettings: {
    columns: ['ShipCity'],
    enableLazyLoading: true
  },
  aggregates: [
    {
      columns: [
        { field: 'Freight', type: 'Sum', groupFooterTemplate: 'Total: ${Sum}' },
        { field: 'Freight', type: 'Average', groupCaptionTemplate: 'Avg: ${Average}' }
      ]
    }
  ]
});

grid.appendTo('#grid');
```

## Caching Strategies

### Enable Caching with Virtual Scroll

Virtual scrolling caches the rows it has loaded and reuses them when the user scrolls back. No extra cache setting is needed for virtual scrolling. For infinite scrolling, set `infiniteScrollSettings.enableCache` to `true`, as shown in Virtual + Infinite Scroll above.

```ts
import { Grid, VirtualScroll, Page } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll, Page);

const grid = new Grid({
  dataSource: largeDataset,
  columns: [...],
  enableVirtualization: true,
  pageSettings: { pageSize: 50 },
  height: '500px'
});

grid.appendTo('#grid');
```

### Data caching with LocalStorage

> **Security Warning:** `localStorage` and `sessionStorage` store data **unencrypted** in the browser. **Never store sensitive data** (passwords, tokens, PII, payment info, user secrets, authentication credentials) in persisted Grid state. State persistence is safe for **UI state only** (expand/collapse state, page number, sort order, column visibility, filter selections). For sensitive configuration or user data, use secure server-side session storage instead.

```ts
class GridDataCache {
  private cacheKey = 'gridData';
  private cacheDuration = 5 * 60 * 1000; // 5 minutes

  saveToCache(data: any[]) {
    const cacheData = {
      data: data,
      timestamp: new Date().getTime()
    };
    localStorage.setItem(this.cacheKey, JSON.stringify(cacheData));
  }

  getFromCache(): any[] | null {
    const cached = localStorage.getItem(this.cacheKey);
    if (!cached) return null;

    const { data, timestamp } = JSON.parse(cached);
    const now = new Date().getTime();

    // Check if cache is expired
    if (now - timestamp > this.cacheDuration) {
      localStorage.removeItem(this.cacheKey);
      return null;
    }

    return data;
  }

  clearCache() {
    localStorage.removeItem(this.cacheKey);
  }
}

// Usage
const cache = new GridDataCache();
const cachedData = cache.getFromCache();

const grid = new Grid({
  dataSource: cachedData || largeDataset,
  columns: [...]
});

grid.appendTo('#grid');

// Save to cache after data changes
grid.actionComplete = (args) => {
  if (args.requestType === 'save') {
    cache.saveToCache(grid.getCurrentViewRecords());
  }
};
```

## Custom Cell Content

When a column shows images or custom elements, use the column `template` feature. Avoid custom rendering in the `rowDataBound` or `queryCellInfo` events.

Those events run for every row and every cell. Custom DOM work in them slows rendering. Elements that they add can also stay in the DOM and make later renders slower.

## Smaller Script and CSS Files

By default, the `ej2.min.js` file holds every Syncfusion control. Loading it takes time.

To reduce load time, use the Custom Resource Generator (CRG). CRG lets you pick the controls and modules you need. It then builds only the script and CSS files for those controls.

## Update Cell Values Without Server Calls

Use the `setCellValue` method to update a cell in the grid. The update changes the grid UI only. It does not change the database. This suits live-update screens.

Check the API reference for the exact method arguments before you use it.

## Server-Side Data Operations with Adaptors

Adaptors connect the grid to a remote data source. The Grid supports OData, ODataV4, WebAPI, URL, and other adaptors. Use them with the `DataManager` control.

When the user filters, sorts, pages, groups, or aggregates, the grid sends a query to the server. Your server must apply that query and return the matching data. See these topics in the docs:

- Filtering
- Sorting
- Aggregates
- Paging
- Grouping

## MaxJsonLength Error

The Grid is client-server based. It sends data as JSON. A very large JSON payload can exceed the ASP.NET default limit for serialization. The error is `MaxJsonLength`.

Solution 1. Raise the limit in `web.config`:

```xml
<configuration>
  <system.web.extensions>
    <scripting>
      <webServices>
        <jsonSerialization maxJsonLength="25000000"/>
      </webServices>
    </scripting>
  </system.web.extensions>
</configuration>
```

Solution 2. Set the limit where the data is deserialized:

```csharp
var serializer = new JavaScriptSerializer { MaxJsonLength = Int32.MaxValue };
```

Both examples are shortened from the live docs. They apply to ASP.NET servers.

## Excel Row Limit on Export

Microsoft Excel supports up to 1,048,576 rows on one sheet. Exporting more rows to Excel fails.

For very large data sets, export to CSV or another format that handles large data better. See the Excel export documentation for the limit details.

## Memory Management

### Clean Up Resources

```ts
import { Grid, Page, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Edit);

let grid: Grid | null = new Grid({
  dataSource: largeDataset,
  columns: [...],
  allowPaging: true,
  pageSettings: { pageSize: 50 }
});

grid.appendTo('#grid');

// Cleanup when grid is no longer needed
window.addEventListener('beforeunload', () => {
  grid.destroy();  // Clean up event listeners and resources
});

// Or on component unmount (e.g., in SPA)
function unmountGrid() {
  grid.destroy();
  // Clear references
  grid = null;
}
```

### Dispose Patterns

```ts
import { Grid } from '@syncfusion/ej2-grids';

const grids: Grid[] = [];

const createGrid = () => {
  const grid = new Grid({
    dataSource: data,
    columns: [...]
  });
  grid.appendTo('#grid');
  grids.push(grid);
  return grid;
};

const disposeAllGrids = () => {
  grids.forEach(grid => grid.destroy());
  grids.length = 0;
};

// Usage
createGrid();
// Later...
disposeAllGrids();
```

## Benchmarking

### Performance Metrics

```ts
import { Grid, VirtualScroll, Page } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll, Page);

// Measure initialization time
const startInit = performance.now();

const grid = new Grid({
  dataSource: generateData(100000),
  columns: [...],
  enableVirtualization: true
});

grid.appendTo('#grid');

const endInit = performance.now();
console.log(`Grid initialization: ${endInit - startInit}ms`);

// Measure render time
const startRender = performance.now();

grid.refresh();

const endRender = performance.now();
console.log(`Grid re-render: ${endRender - startRender}ms`);

// Measure memory usage
if (performance.memory) {
  console.log(`Memory used: ${performance.memory.usedJSHeapSize / 1048576}MB`);
}

// Measure interaction performance
let sortStartTime = 0;
grid.actionBegin = (args) => {
  if (args.requestType === 'sorting') sortStartTime = performance.now();
};

grid.actionComplete = (args) => {
  if (args.requestType === 'sorting') {
    console.log(`Sort completed: ${performance.now() - sortStartTime}ms`);
  }
};
```

### Memory Profiling

`performance.memory` is not available in every browser. The code below checks for it first.

```ts
// Enable memory monitoring
class MemoryMonitor {
  private checkInterval: number = 5000;  // 5 seconds

  start() {
    if (!performance.memory) {
      console.warn('Memory API not available');
      return;
    }

    setInterval(() => {
      const memory = performance.memory;
      const usedMB = memory.usedJSHeapSize / 1048576;
      const totalMB = memory.jsHeapSizeLimit / 1048576;
      const percentUsed = (usedMB / totalMB * 100).toFixed(2);

      console.log(`Memory: ${usedMB.toFixed(2)}MB / ${totalMB.toFixed(2)}MB (${percentUsed}%)`);

      // Alert if memory usage is high
      if (parseFloat(percentUsed) > 80) {
        console.warn('High memory usage detected!');
        // Trigger garbage collection or data cleanup
      }
    }, this.checkInterval);
  }
}

const monitor = new MemoryMonitor();
monitor.start();
```

## Best Practices

### Configuration Best Practices

The `DataManager` and `UrlAdaptor` classes come from `@syncfusion/ej2-data`. Use the paging, sorting, and filtering settings to move work to the server.

```ts
import { Grid, Page, Sort, Filter } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Page, Sort, Filter);

const grid = new Grid({
  // Use DataManager for remote data
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor(),
    requestType: 'GET',
    headers: [{
      'Content-Type': 'application/json',
      'Authorization': `send_token`
    }]
  }),
  columns: [...],
  allowPaging: true,
  pageSettings: { pageSize: 50 },
  allowSorting: true,
  allowFiltering: true
});

grid.appendTo('#grid');
```

## Notes

- Start with paging or virtual scrolling before you tune other settings.
- Measure the change in your app. The live docs do not give benchmark numbers.
