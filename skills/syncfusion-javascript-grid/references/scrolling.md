---
name: scrolling
description: 'Scrolling in Syncfusion Grid: virtual, infinite, performance, scroll events.'
---

# Scrolling

## Table of Contents
- [Virtual Scrolling](#virtual-scrolling)
- [Infinite Scrolling](#infinite-scrolling)
- [Infinite Scroll Blocks, Cache and Count-less Mode](#infinite-scroll-blocks-cache-and-count-less-mode)
- [Infinite Scrolling Limitations](#infinite-scrolling-limitations)
- [Virtual Scrolling Limitations, Column Virtualization, Browser Height Limit](#virtual-scrolling-limitations)
- [Scroll Performance](#scroll-performance)
- [Scroll Events](#scroll-events)
- [Configuration](#configuration)

## When to Use This Reference

- Enable and configure vertical and horizontal scrolling
- Implement virtual scrolling for large datasets
- Control scroll behavior and positioning
- Handle scroll events and infinite scroll patterns
- Optimize scrolling performance for large grids

## Virtual Scrolling

### Enable Virtual Scrolling

For large datasets (10k+ rows):

```ts
import { Grid, VirtualScroll } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll);

const grid = new Grid({
  dataSource: largeDataset,  // 100k+ rows
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  enableVirtualization: true,
  height: 600  // Must set height for virtual scrolling
});

grid.appendTo('#grid');
```

### Configuration

```ts
const grid = new Grid({
  dataSource: largeDataset,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  enableVirtualization: true,
  height: 600,
});

grid.appendTo('#grid');
```

## Infinite Scrolling

### Enable Infinite Scroll

```ts
import { Grid, InfiniteScroll } from '@syncfusion/ej2-grids';

Grid.Inject(InfiniteScroll);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  enableInfiniteScrolling: true,
  infiniteScrollSettings: { enableCache: false }
});

grid.appendTo('#grid');
```

### Infinite Scroll with Remote Data

```ts
import { Grid, InfiniteScroll } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(InfiniteScroll);

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor()
  }),
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  enableInfiniteScrolling: true,
});

grid.appendTo('#grid');
```

### Infinite Scroll Blocks, Cache and Count-less Mode

A block is one `pageSize` of rows. If `pageSize` is not set, the grid works it out from the viewport height and row height. A `height` is required when `enableInfiniteScrolling` is true. The grid does not request data again when you revisit a page.

- `infiniteScrollSettings.initialBlocks`: number of blocks rendered on first load. Default is 3.
- `infiniteScrollSettings.enableCache`: reuses cached blocks when you revisit them.
- `infiniteScrollSettings.maxBlocks`: with cache on, the most blocks kept in the DOM. Default is 3. Older blocks are removed past this limit.
- `infiniteScrollSettings.enableCountLessMode`: use when the server does not return a total record count. The grid keeps requesting blocks until no records remain.

```ts
const grid = new Grid({
  dataSource: new DataManager({ url: 'url', adaptor: new UrlAdaptor() }),
  height: 300,
  enableInfiniteScrolling: true,
  pageSettings: { pageSize: 50 },
  infiniteScrollSettings: { initialBlocks: 3, enableCache: true, maxBlocks: 3 }
  // For unknown totals: infiniteScrollSettings: { enableCountLessMode: true }
});
```

If a Hierarchy Grid or Detail Template is used with infinite scrolling and no `height`, the grid uses 300px.

### Infinite Scrolling Limitations

- The browser limits element height, so the number of loadable records is capped.
- Use a static `height` on the grid or its parent. `100%` works only if the parent has a static height.
- Copy-paste and drag-and-drop work only on rows in the current viewport.
- Cache mode: cell selection is not persisted, and group rows cannot be collapsed.
- Lazy load grouping does not support cache mode. Infinite scroll applies only to parent caption rows.
- Aggregates and group totals reflect the rows currently in view.
- `selectRow` and `selectRows` are not supported.
- Not compatible with: batch editing, normal editing, row spanning, column spanning, row template, row virtual scrolling, autofill.
- Row drag and drop: in cache mode the grid refreshes if the row count exceeds the cache limit after a drop. It also refreshes with lazy load grouping. With remote data, changes live only in the UI. Save them in the `rowDrop` event, then refresh.

## Scroll Performance

### Optimize Large Dataset Rendering

```ts
import { Grid, VirtualScroll } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll);

const generateLargeDataset = (count: number) => {
  const data = [];
  for (let i = 0; i < count; i++) {
    data.push({
      OrderID: 10248 + i,
      CustomerName: `Customer ${i + 1}`,
      Freight: Math.random() * 100
    });
  }
  return data;
};

const grid = new Grid({
  dataSource: generateLargeDataset(100000),
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  enableVirtualization: true,
  height: 600,
});

grid.appendTo('#grid');
```

### Lazy Loading

```ts
import { Grid, VirtualScroll } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll);

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor()
  }),
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  enableVirtualization: true,
  height: 600,
});

grid.appendTo('#grid');
```

## Scroll Events

### Scroll Events

```ts
import { Grid, VirtualScroll } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll);

const grid = new Grid({
  dataSource: largeDataset,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  enableVirtualization: true,
  height: 600,
  scroll: (args: any) => {
    console.log('Scroll position:', args);
  }
});

grid.appendTo('#grid');
```

### Scroll Behavior

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  enableVirtualization: true,
  height: 600
});

grid.appendTo('#grid');

// Scroll to specific position
grid.scrollSettings.horizontalScroll = 100;
grid.scrollSettings.verticalScroll = 500;
grid.refresh();

// Get scroll position
const scrollPos = grid.getRowByIndex(0);
console.log('Scroll position:', scrollPos);
```

## Configuration

### Performance Tuning Guide

Optimize scrolling for different dataset sizes:

```ts
// For 1,000 - 10,000 rows: Use Pagination
import { Grid, Page } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  columns: [...],
  allowPaging: true,
  pageSettings: { pageSize: 50 }
});

grid.appendTo('#grid');

// For 10,000 - 100,000 rows: Use Virtual Scrolling  
import { Grid, VirtualScroll } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll);

const grid = new Grid({
  dataSource: data,
  columns: [...],
  enableVirtualization: true,
  height: 500,
  pageSettings: { pageSize: 100 }
});

grid.appendTo('#grid');

// For 100,000+ rows: Use Infinite Scrolling
import { Grid, InfiniteScroll } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(InfiniteScroll);

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor()
  }),
  columns: [...],
  enableInfiniteScrolling: true,
  pageSettings: { pageSize: 200 }
});

grid.appendTo('#grid');
```

### Virtual Scrolling Limitations

Row virtualization:
- Not compatible with: batch editing, detail template, row template, row spanning, autofill, hierarchy grid.
- Copy-paste and drag-and-drop work only on rows in the current viewport.
- Cell selection is not supported.
- Template columns with a different height per row are not supported.
- Group expand/collapse state is not kept for remote data.
- Content height is `row height x record count`. Features that change row height, such as text wrap, are not supported. To use taller rows, set the same height on every row, for example `.e-grid .e-row { height: 2em; }`.
- Aggregates and group totals reflect the rows currently in view. Use grouping with paging to get full totals.
- Set a static `height` on the grid or its parent. `100%` works only if the parent has a static height.

Column virtualization: see the next section.

For features that virtualization does not support, use paging.

### Column Virtualization

Set `enableColumnVirtualization: true` (with `enableVirtualization` for rows) to render only the columns in the viewport. Column `width` must be in pixels. If no width is set, the grid uses 200px.

```ts
const grid = new Grid({
  dataSource: virtualData,
  enableVirtualization: true,
  enableColumnVirtualization: true,
  height: 300,
  columns: [
    { field: 'SNo', headerText: 'S.No', width: 120, isPrimaryKey: true },
    { field: 'FIELD1', headerText: 'Player Name', width: 140 }
    // many more columns, each with a pixel width
  ]
});
```

Limitations:
- Percentage widths are not accepted.
- Column selection is kept only for columns in the viewport.
- Cell selection is not supported.
- `Ctrl + Home` and `Ctrl + End` are not supported.
- Works within the viewport only: column resizing, reordering, auto-fit, print, clipboard, column menu AutofitAll.
- Not compatible with: grouping, column spanning, batch editing, stacked headers, row template, detail template, hierarchy grid, autofill.

### Browser Height Limit with Millions of Rows

Virtual content height is `record count x rowHeight`. Browsers cap element height (about 22,369,600 px for a div, varies by browser). Rows past that cap cannot be scrolled to. For example, 1,000,000 rows at 30px need 30,000,000 px. Options:

1. Load data in segments. Use a custom `UrlAdaptor` whose `processQuery` shifts the `onPage` page index by the current segment. In `beforeDataBound`, set `args.count` to the segment size (for example 500,000). Add "Load Previous Set" and "Load Next Set" buttons that change the segment and re-render the grid. Sorting and filtering still run on all records.
2. Lower `rowHeight` (for example 30px or 36px). This raises the cap but does not remove it.
3. Use paging instead. It has no height limit and works with grouping and editing.

### Scroll to Row

```ts
import { Grid, VirtualScroll } from '@syncfusion/ej2-grids';

Grid.Inject(VirtualScroll);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ],
  enableVirtualization: true,
  height: 500
});

grid.appendTo('#grid');

// Scroll to specific row
function scrollToRow(rowIndex: number) {
  const row = grid.getRowByIndex(rowIndex);
  if (row) {
    row.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
  }
}

// Scroll to specific cell
function scrollToCell(rowIndex: number, columnIndex: number) {
  const cell = grid.getCellFromIndex(rowIndex, columnIndex);
  if (cell) {
    cell.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
  }
}

// Scroll to top
function scrollToTop() {
  const contentDiv = grid.getContent();
  if (contentDiv) {
    contentDiv.scrollTop = 0;
  }
}

// Scroll to bottom
function scrollToBottom() {
  const contentDiv = grid.getContent();
  if (contentDiv) {
    contentDiv.scrollTop = contentDiv.scrollHeight;
  }
}

// Event listeners
document.getElementById('goToFirst')?.addEventListener('click', () => scrollToRow(0));
document.getElementById('goToRow100')?.addEventListener('click', () => scrollToRow(100));
document.getElementById('goToCell')?.addEventListener('click', () => scrollToCell(50, 2));
document.getElementById('scrollTop')?.addEventListener('click', scrollToTop);
document.getElementById('scrollBottom')?.addEventListener('click', scrollToBottom);
```

### Frozen Columns with Scrolling

```ts
import { Grid, Freeze } from '@syncfusion/ej2-grids';

Grid.Inject(Freeze);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isFrozen: true },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date' }
    // More columns that will scroll horizontally
  ],
  height: 500
});

grid.appendTo('#grid');
```

