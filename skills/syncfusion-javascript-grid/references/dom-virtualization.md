# DOM Virtualization in React Grid

## Table of Contents
- [Rules](#rules)
- [What is DOM Virtualization](#what-is-dom-virtualization)
- [When to Use](#when-to-use)
- [Quick Start](#quick-start)
- [Basic Setup](#basic-setup)
- [Configuration](#configuration)
- [DOM Virtualization Settings](#dom-virtualization-settings)
- [Row Height: Fixed, Auto and Callback](#row-height-fixed-auto-and-callback)
- [Limit Rendered Rows and Throttle Scroll](#limit-rendered-rows-and-throttle-scroll)
- [Virtual Scroll Mode (Server-side)](#virtual-scroll-mode-server-side)
- [Viewport Row Model](#viewport-row-model)
- [Detail Template Support](#detail-template-support)
- [Massive Row Counts](#massive-row-counts)
- [Troubleshooting](#troubleshooting)

## Rules

> ⚠️ **Fixed Height Required** — You must set a fixed `height` on the Grid. Virtualization cannot work without knowing the viewport size.

> ⚠️ **Paging** — DOM virtualization is a scrolling feature. Do not use it as a replacement for paging. Paging with a server data source is shown in the Viewport Row Model section below.

## What is DOM Virtualization

Only show rows the user can see right now. Hide all other rows.

Instead of creating 100,000 HTML elements for 100,000 rows, virtualization only creates elements for rows visible on screen (~30-50 rows). When the user scrolls, the Grid removes old rows and adds new ones.

**Without virtualization:**
- 100,000 rows = 100,000 DOM elements
- Browser must render all of them
- Slow and uses lots of memory

**With virtualization:**
- 100,000 rows = only ~50 DOM elements at a time
- Browser renders only visible rows
- Fast scrolling and less memory used

## When to Use

**Use virtualization when:**
- ✅ You have 1,000+ rows of data
- ✅ Data is local, or remote with `enableVirtualization: true` (see Virtual Scroll Mode)
- ✅ User needs to scroll through data quickly

## Quick Start

The simplest way to enable virtualization:
```ts
import { Grid, DomVirtualization } from '@syncfusion/ej2-grids';

Grid.Inject(DomVirtualization);
const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  height: 500,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');

```

**Three required steps:**
1. Set `height: 500` - Grid needs a fixed height to know how many rows to show
2. Add `enableDomVirtualization: true` - Turns on virtualization
3. Add `Grid.Inject(DomVirtualization);` - Loads the virtualization module

## Basic Setup

### Simple Example with 100,000 Rows
```ts
import { Grid, DomVirtualization } from '@syncfusion/ej2-grids';

Grid.Inject(DomVirtualization);
const largeData = Array.from({ length: 100000 }, (_, i) => ({
    id: i + 1,
    name: `Employee ${i + 1}`,
    salary: Math.floor(Math.random() * 100000)
  }));

const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  height: 500,
  columns: [
    { field: 'id', headerText: 'ID', width: 100 },
    { field: 'name', headerText: 'Name', width: 100 }
  ]
});

grid.appendTo('#grid');

```

## Configuration

### Basic Setup (Works for Most Cases)

```ts
import { Grid, DomVirtualization } from '@syncfusion/ej2-grids';

Grid.Inject(DomVirtualization);

const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  height: 500,
  columns: [
    { field: 'id', headerText: 'ID', width: 100 },
    { field: 'name', headerText: 'Name', width: 100 }
  ]
});

grid.appendTo('#grid');

```

### Faster: Add Fixed Row Height

For best performance with large datasets, set all rows to the same height:

```ts
import { Grid, DomVirtualization } from '@syncfusion/ej2-grids';

Grid.Inject(DomVirtualization);

const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  height: 500,
  rowHeight: 40,
  columns: [
    { field: 'id', headerText: 'ID', width: 100 },
    { field: 'name', headerText: 'Name', width: 100 }
  ]
});

grid.appendTo('#grid');

```

**Why fixed height is faster:** Grid doesn't need to calculate row heights while scrolling.

### Custom: Adjust Buffer Size

Buffer = extra rows rendered above/below visible area (default is 5)

```ts
import { Grid, DomVirtualization } from '@syncfusion/ej2-grids';

Grid.Inject(DomVirtualization);

const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  domVirtualizationSettings: { rowBuffer: 10 },
  height: 500,
  rowHeight: 40,
  columns: [
    { field: 'id', headerText: 'ID', width: 100 },
    { field: 'name', headerText: 'Name', width: 100 }
  ]
});

grid.appendTo('#grid');
```

**When to adjust buffer:**
- **Increase (10-15):** Smoother scrolling on slow devices (uses more memory)
- **Decrease (2-3):** Save memory on devices with limited RAM

## Common Settings

| Setting | What It Does | Example | Notes |
|---------|-------------|---------|-------|
| `height` | Viewport height | `height: 600` | **Required** - must be in pixels |
| `enableDomVirtualization` | Turn on virtualization | `true` | **Required** |
| `rowHeight` | Row height in pixels | `rowHeight: 40` | Use fixed height for best performance |
| `domVirtualizationSettings: { rowBuffer: 5 }` | Extra rows above/below | `rowBuffer: 5` | Higher = smoother but uses more memory |

## DOM Virtualization Settings

Configure with `domVirtualizationSettings`. All settings are optional.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `virtualDomType` | string | `'Row'` | Virtualization dimension. Only `'Row'` is supported. |
| `rowBuffer` | number | 5 | Extra rows rendered above and below the viewport. |
| `scrollThrottle` | number | 0 | Scroll event debounce in ms. 0 means synchronous. |
| `maxPoolSize` | number | 500 | Most DOM rows rendered at once. |
| `autoRowHeight` | boolean | false | Measure row height for variable-height rows (column templates, text wrap). |

All columns stay in the DOM. Row virtualization suits many rows (10,000+) and a modest number of columns (under about 30).

## Row Height: Fixed, Auto and Callback

Heights are measured lazily, only for visible and buffer rows. With variable heights the scroll range changes as rows are measured. The thumb may jump, rows may shift when you scroll up, and scroll speed may vary.

```ts
const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  height: 500,
  domVirtualizationSettings: { autoRowHeight: true }
});
```

Use the `setRowHeight` callback to set heights from row data without DOM measurement:

```ts
const grid = new Grid({
  enableDomVirtualization: true,
  setRowHeight: (row) => (row.data['Priority'] === 'High' ? 80 : 40)
});
```

Avoid `autoRowHeight` with 100,000+ rows. Keep templates light.

## Limit Rendered Rows and Throttle Scroll

- `maxPoolSize` caps DOM rows (default 500). Calculated buffer rows are capped to it. Keep the default. Avoid values above 1000.
- `scrollThrottle` debounces scroll events. Keep 0 for local data. For `enableVirtualization: true` on slow networks, about 300 ms can help. Plain virtual scroll uses its own throttle (200 ms in Chrome, 100 ms elsewhere).

## Virtual Scroll Mode (Server-side)

Set both `enableVirtualization: true` and `enableDomVirtualization: true` to load only the visible range from a server. Only `pageSize` rows are held in memory at once. `pageSettings.pageSize` is the rows fetched per request. Use 100+ on fast networks and 25-50 on slow ones. Use a `rowBuffer` of 8-10 on fast networks and 2-3 on slow ones.

```ts
Grid.Inject(Selection, Sort, Filter, DomVirtualization);

const grid = new Grid({
  dataSource: new DataManager({ url: 'url', adaptor: new UrlAdaptor() }),
  query: new Query().addParams('dataCount', '100000'),
  enableVirtualization: true,
  enableDomVirtualization: true,
  domVirtualizationSettings: { rowBuffer: 10 },
  pageSettings: { pageSize: 50 },
  allowFiltering: true,
  allowSorting: true,
  filterSettings: { type: 'CheckBox' },
  height: 400,
  rowHeight: 50
});
```

## Viewport Row Model

The grid renders only rows in the active viewport. With a remote source, the server runs sort, filter, search and paging on the full data set. The grid then uses DOM virtualization to render the visible rows. Paging, infinite scrolling and virtual scrolling all build on this model. Combine `enableDomVirtualization: true` with `allowPaging: true`, `pageSettings.pageSize` and `enableVirtualMaskRow: true` (shows mask rows while data loads).

```ts
Grid.Inject(DomVirtualization, Sort, Filter, Toolbar, Page);

const grid = new Grid({
  dataSource: new DataManager({ url: 'url', adaptor: new UrlAdaptor() }),
  height: 440,
  enableDomVirtualization: true,
  domVirtualizationSettings: { rowBuffer: 5 },
  pageSettings: { pageSize: 50 },
  enableVirtualMaskRow: true,
  allowPaging: true,
  allowSorting: true,
  allowFiltering: true,
  toolbar: ['Search']
});
```

For custom server logic, use the `dataStateChange` event to apply filter, sort and paging, then supply only the requested records. Add `VirtualScroll` and `enableVirtualization: true` to also lazy-load while scrolling.

## Detail Template Support

DOM virtualization works with detail templates. Set `detailTemplateHeight` in pixels. The grid needs it to compute scroll positions and the rows to render.

## Massive Row Counts

Browsers cap element height. Approximate limits: Chrome, Firefox and Edge about 32,000,000 px (about 320,000 rows at 100 px). Safari about 16,000,000 px (about 160,000 rows). The grid maps logical row positions to physical positions with row offsets, so 500,000+ rows can be shown.

Effects:
- Scrolling looks faster, because many rows compress into the available height.
- The scroll thumb shows logical row position.
- DOM size and memory stay constant.
- For sets far beyond the limit, add paging or load data progressively.

For 100,000+ rows use a small `rowBuffer`.

### Problem: Scrollbar position wrong, or rows misaligned after sort/filter

- Use a fixed `rowHeight` or a consistent `setRowHeight`.
- Call `grid.refresh()` after data changes if rows look blank or misaligned.

### Problem: Memory grows, or grid freezes

Reduce `rowBuffer` to 2-3 for very large sets.

## Troubleshooting

### Problem: Scrolling feels choppy/laggy

**Causes & Solutions:**
1. **Complex column templates** → Simplify them (remove heavy components)
2. **Row height not fixed** → Use `rowHeight: 40`
3. **Buffer too small** → Increase `rowBuffer: 8`

```ts
const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  domVirtualizationSettings: { rowBuffer: 8 },
  height: 500,
  rowHeight: 40,
  columns: [
    { field: 'id', headerText: 'ID', width: 100 },
    { field: 'name', headerText: 'Name', width: 100 }
  ]
});
```

### Problem: Seeing white gaps when scrolling fast

**Cause:** Buffer size too small

**Solution:**
```ts
Grid.Inject(DomVirtualization);
const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  domVirtualizationSettings:{ rowBuffer: 10 },
  height: 500,
  columns: [
    { field: 'id', headerText: 'ID', width: 100 },
    { field: 'name', headerText: 'Name', width: 100 }
  ]
});
```


### Problem: Virtualization not working

**Cause:** Missing fixed height

**Solution:**
```ts
Grid.Inject(DomVirtualization);
const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  height: 500,
  columns: [
    { field: 'id', headerText: 'ID', width: 100 },
    { field: 'name', headerText: 'Name', width: 100 }
  ]
});
```

### Problem: Grid is too slow with 100,000+ rows

**Solutions (in order):**
1. Use fixed `rowHeight` (biggest impact)
2. Simplify column templates
3. Reduce buffer size if memory is low

```ts
import { Grid, DomVirtualization } from '@syncfusion/ej2-grids';

Grid.Inject(DomVirtualization);

const grid = new Grid({
  dataSource: data,
  enableDomVirtualization: true,
  domVirtualizationSettings: { rowBuffer: 5 },
  height: 500,
  rowHeight: 40,
  columns: [
    { field: 'id', headerText: 'ID', width: 100 },
    { field: 'name', headerText: 'Name', width: 100 }
  ]
});

grid.appendTo('#grid');
```
