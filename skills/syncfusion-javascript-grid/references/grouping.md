---
name: grouping
description: 'Grouping in Syncfusion Grid: basic, multi-level, caption templates, lazy-load.'
---

# Grouping

## Table of Contents
- [Basic Grouping](#basic-grouping)
- [Prevent Grouping for a Column](#prevent-grouping-for-a-column)
- [Hide the Drop Area](#hide-the-drop-area)
- [Show the Grouped Column](#show-the-grouped-column)
- [Reorder Grouped Columns](#reorder-grouped-columns)
- [Sort Grouped Columns Descending](#sort-grouped-columns-descending)
- [Group by Format](#group-by-format)
- [Group with Paging](#group-with-paging)
- [Group Caption Template](#group-caption-template)
  - [Customize Group Caption](#customize-group-caption)
- [Multi-Level Grouping](#multi-level-grouping)
- [Expand and Collapse Groups](#expand-and-collapse-groups)
- [Expand Groups by Level](#expand-groups-by-level)
- [Lazy-Load Grouping](#lazy-load-grouping)
  - [Enable Lazy Load](#enable-lazy-load)
- [Grouping with Aggregates](#grouping-with-aggregates)
- [Grouping Events](#grouping-events)
- [Grouping Limitations](#grouping-limitations)

## When to Use This Reference

- Organize grid data by one or more columns
- Display aggregates per group or group level
- Implement multi-level and hierarchical grouping
- Use lazy-load grouping for large datasets
- Customize group captions and summary displays

## Basic Grouping

### Enable Grouping

```ts
import { Grid, Group, Page, Sort } from '@syncfusion/ej2-grids';

Grid.Inject(Group, Page, Sort);

const data = [
  { OrderID: 10248, CustomerName: 'VINET', City: 'Reims', Freight: 32.38 },
  { OrderID: 10249, CustomerName: 'TOMSP', City: 'München', Freight: 11.61 },
  { OrderID: 10250, CustomerName: 'HANAR', City: 'Rio de Janeiro', Freight: 65.83 },
  { OrderID: 10251, CustomerName: 'VINET', City: 'Reims', Freight: 41.34 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'City', headerText: 'City', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  allowGrouping: true,
  groupSettings: {
    columns: ['City']
  }
});

grid.appendTo('#grid');
```

### Remove Grouping

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'City', headerText: 'City', width: 150 }
  ],
  allowGrouping: true,
  groupSettings: {
    columns: ['City']
  }
});

grid.appendTo('#grid');

// Remove group
grid.ungroupColumn('City');
```

### Prevent Grouping for a Column

Set `allowGrouping: false` on a column to keep it out of grouping.

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, allowGrouping: false },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ]
});
```

### Hide the Drop Area

The group drop area lets users drag columns to group them. Set `groupSettings.showDropArea: false` to hide it. Users then cannot group or ungroup by dragging. The drop area shows only when at least one column can be grouped.

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { showDropArea: false, columns: ['CustomerID', 'ShipCity'] },
  columns: [...]
});
```

### Show the Grouped Column

By default, a grouped column is hidden. Set `groupSettings.showGroupedColumn: true` to show it.

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { showGroupedColumn: true, columns: ['CustomerID', 'ShipCity'] },
  columns: [...]
});
```

### Reorder Grouped Columns

Set `groupSettings.allowReordering: true`. Users can then drag group headers in the drop area to change the group order.

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { columns: ['ShipCity'], allowReordering: true },
  columns: [...]
});
```

### Sort Grouped Columns Descending

Grouped columns sort Ascending by default. To sort them Descending at the first grouping, set `sortSettings.columns` with `direction: 'Descending'`. Inject the `Sort` module and set `allowSorting: true`.

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  allowSorting: true,
  groupSettings: { columns: ['CustomerID'] },
  sortSettings: { columns: [{ field: 'CustomerID', direction: 'Descending' }] },
  columns: [...]
});
```

### Group by Format

Set `enableGroupByFormat: true` on a numeric or date column to group by the formatted value. For example, group `Freight` by currency, or `OrderDate` by a date format.

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { showDropArea: false, columns: ['OrderDate', 'Freight'] },
  columns: [
    { field: 'OrderDate', headerText: 'Order Date', format: 'yMd', enableGroupByFormat: true, width: 120 },
    { field: 'Freight', headerText: 'Freight', format: 'C2', enableGroupByFormat: true, width: 120 }
  ]
});
```

### Group with Paging

With paging on, group captions and group footers use only the current page by default. Set `groupSettings.disablePageWiseAggregates` as described in the [Aggregates reference](aggregates.md#page-wise-aggregates-for-grouping). Remote data sends two requests for a grouping action. One gets the grouped data. The other gets the aggregates and total item count.

## Group Caption Template

Set `groupSettings.captionTemplate` to change the text of every group caption row. The template can use these values from the current group:

- `${field}`: the column field name
- `${headerText}`: the column header text
- `${key}`: the grouped value
- `${count}`: the number of records in the group

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { columns: ['CustomerID'], captionTemplate: '${field} - ${key}: ${count} items' },
  columns: [...]
});
```

The live samples pass the template as an element selector, such as `captionTemplate: '#captiontemplate'`. The element holds the template markup. Its markup can include a custom control. The live sample renders a Chips control with `${key}` as its text.

### Customize Group Caption

Set `groupSettings.captionTemplate` to change the caption text. The template can use `${key}`, `${count}`, `${field}` and `${headerText}`. The sample below uses a plain template string. Not verified against the live docs: the live samples pass an element selector, such as `'#captiontemplate'`, and do not show a plain string.

Live docs differ: the live docs do not show a column-level `groupCaptionTemplate` property. The API reference page does not list it. The old sample set one on the column, so it is removed here. Use `groupSettings.captionTemplate` only.

```ts
import { Grid, Group } from '@syncfusion/ej2-grids';

Grid.Inject(Group);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'City', headerText: 'City', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  allowGrouping: true,
  groupSettings: {
    columns: ['City'],
    captionTemplate: '${key} - Total Orders: ${count}'
  }
});

grid.appendTo('#grid');
```

### Localize the Caption Text

Load the strings with `L10n.load` from `@syncfusion/ej2-base`, then set the culture with `setCulture`. The live sample loads Arabic (`ar`) strings for the grid, including `GroupDropArea`, `Item`, `Items` and `GroupCaption`.

## Multi-Level Grouping

### Group By Multiple Columns

```ts
import { Grid, Group, Aggregate } from '@syncfusion/ej2-grids';

Grid.Inject(Group, Aggregate);

const data = [
  { OrderID: 10248, CustomerName: 'VINET', City: 'Reims', Country: 'France', Freight: 32.38 },
  { OrderID: 10249, CustomerName: 'TOMSP', City: 'München', Country: 'Germany', Freight: 11.61 },
  { OrderID: 10250, CustomerName: 'HANAR', City: 'Rio de Janeiro', Country: 'Brazil', Freight: 65.83 },
  { OrderID: 10251, CustomerName: 'VINET', City: 'Reims', Country: 'France', Freight: 41.34 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'City', headerText: 'City', width: 150 },
    { field: 'Country', headerText: 'Country', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  allowGrouping: true,
  groupSettings: {
    columns: ['Country', 'City']
  }
});

grid.appendTo('#grid');
```

### Programmatic Multi-Level Grouping

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'City', headerText: 'City', width: 150 },
    { field: 'Country', headerText: 'Country', width: 150 }
  ],
  allowGrouping: true
});

grid.appendTo('#grid');

// Add grouping
grid.groupColumn('Country');
grid.groupColumn('City');

// Remove grouping
grid.ungroupColumn('Country');
```

### Group or Ungroup from a Button

The live sample reads a column name from a DropDownList. It then calls `groupColumn` or `ungroupColumn` with that name.

```ts
document.getElementById('group')!.onclick = () => {
  grid.groupColumn((dropdown as DropDownList).value as string);
};

document.getElementById('ungroup')!.onclick = () => {
  grid.ungroupColumn((dropdown as DropDownList).value as string);
};
```

### Clear All Grouping

`clearGrouping` removes all grouped columns.

```ts
grid.clearGrouping();
```

## Expand and Collapse Groups

- `groupExpandAll()` expands all group caption rows.
- `groupCollapseAll()` collapses all group caption rows.
- `groupModule.expandCollapseRows(captionElement)` toggles one group caption row. Pass the caption element.

```ts
grid.groupCollapseAll();
grid.groupExpandAll();
```

### Collapse All Groups at Initial Rendering

Call `groupModule.collapseAll()` in `dataBound`. Use a flag so it runs only once on the first render. The live sample does this.

```ts
let initial = true;

const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { columns: ['ShipCity'] },
  dataBound: () => {
    if (initial === true) {
      grid.groupModule.collapseAll();
      initial = false;
    }
  },
  columns: [...]
});
```

The live docs say collapsing all groups takes time on large data. For large data, use lazy-load grouping (see below).

### Toggle One Group Row

Get the group caption rows from `grid.getContentTable()` with the classes `.e-recordplusexpand` and `.e-recordpluscollapse`. Then pass the row you want to `groupModule.expandCollapseRows`.

```ts
const groupedRows = Array.from(
  (grid.getContentTable() as HTMLTableElement).querySelectorAll('.e-recordplusexpand, .e-recordpluscollapse')
);
grid.groupModule.expandCollapseRows(groupedRows[0]);
```

## Expand Groups by Level

By default, all group caption rows render expanded. Use these `groupSettings` options to control the initial state.

- `groupSettings.defaultExpanded`: a level number expands groups down to that level (levels start at 1). `-1` expands all groups. `0` collapses all groups.
- `groupSettings.isGroupOpenByDefault`: a callback run for each caption row. Return `true` to expand the group, or `false` to keep it collapsed. Its argument gives `field`, `key` and `level`.
- `groupSettings.enableSticky`: keeps the caption row of the current group fixed at the top while the user scrolls. The grid needs a fixed `height`.

```ts
import { Grid, Group } from '@syncfusion/ej2-grids';

Grid.Inject(Group);

const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { columns: ['ShipCountry', 'ShipCity'], defaultExpanded: 1 },
  height: 400,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
    { field: 'ShipCity', headerText: 'Ship City', width: 140 },
    { field: 'ShipCountry', headerText: 'Ship Country', width: 140 }
  ]
});
grid.appendTo('#Grid');
```

Group keys are unique only within their parent group. Check `level` together with `key` to find one group exactly. When `isGroupOpenByDefault` is set, it takes precedence over `defaultExpanded`.

### API Summary for Expand Groups by Level

| API | Description |
|---|---|
| `Group` module | Must be injected with `Grid.Inject(Group)`. |
| `allowGrouping` | Turns grouping on. |
| `groupSettings.columns` | Columns to group by. |
| `groupSettings.defaultExpanded` | Expands groups down to a level. `-1` expands all, `0` collapses all. |
| `groupSettings.isGroupOpenByDefault` | Callback per caption row. Returns `true` to expand. |
| `groupExpandAll()` | Expands all grouped rows. |
| `groupCollapseAll()` | Collapses all grouped rows. |

- Events: no event is documented for the initial expand state. Use the events in [Grouping Events](#grouping-events) to react to grouping changes.

## Grouping Events

Grouping raises `actionBegin` before the action and `actionComplete` after it. Both receive a `GroupEventArgs` object.

- `args.requestType` is `'grouping'` for a group action.
- `args.columnName` is the column being grouped.
- Set `args.cancel = true` in `actionBegin` to stop the group action.

```ts
import { Grid, Group, GroupEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Group);

const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  actionBegin: (args: GroupEventArgs) => {
    if (args.requestType === 'grouping' && args.columnName === 'OrderID') {
      args.cancel = true; // Block grouping by OrderID
    }
  },
  actionComplete: (args: GroupEventArgs) => {
    console.log('Group action done:', args.requestType);
  },
  columns: [...]
});
```

## Lazy-Load Grouping

Lazy load grouping renders only the top-level caption rows, collapsed. Child rows are fetched when you expand a caption. Set `groupSettings.enableLazyLoading` to `true` and inject `LazyLoadGroup`.

```ts
import { Grid, Page, Group, LazyLoadGroup } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Group, LazyLoadGroup);

const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  allowGrouping: true,
  groupSettings: { enableLazyLoading: true, columns: ['ProductName', 'CustomerName'] },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 90 },
    { field: 'ProductName', headerText: 'Product Name', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 120 }
  ],
  height: 240
});
grid.appendTo('#grid');
```

### Enable Lazy Load

Set `groupSettings.enableLazyLoading` to `true`, inject `LazyLoadGroup`, and set `pageSettings` if you want paging. The full sample is the one above. It is merged there and not repeated here.

Live docs differ: the old sample set `lazyLoadGroupCollapse: true` inside `groupSettings`. That is not a setting. `lazyLoadGroupCollapse` is an event. It fires when a caption row is collapsed in lazy load grouping. The API reference page lists it as an event, next to `lazyLoadGroupExpand`.

### Server-Side Handling
- Use `UrlAdaptor` with `DataManager` for remote data.
- The request adds `isLazyLoad` (tells lazy load grouping from normal grouping).
- The request adds `onDemandGroupInfo` (the `level`, `skip`, `take` and filter query of the expanded caption).
- On the server, read both from the `DataManagerRequest` model.
- Do sorting after grouping for best performance.

### With Infinite Scrolling
Inject `Group`, `LazyLoadGroup`, `InfiniteScroll`. Set `groupSettings.enableLazyLoading: true` and `enableInfiniteScrolling: true`. Set `height`.

### With Virtual Scrolling
Inject `Group`, `LazyLoadGroup`, `VirtualScroll`. Set `groupSettings.enableLazyLoading: true` and `enableVirtualization: true`. Set `height`.

### Limitations
- Browser element height limits the number of records loaded.
- Only `UrlAdaptor` and `JsonAdaptor` are supported.
- Not compatible with: batch editing, row template, print, row drag and drop in a collapsed group, `expandAll`, column virtualization, hierarchy grid, detail template, row and cell spanning.
- Programmatic selection is not supported.
- Drag selection, cell selection and row selection do not work in the collapsed state.
- Clipboard does not work while groups are collapsed.

## Grouping with Aggregates

### Add Aggregates to Grouped Data

```ts
import { Grid, Group, Aggregate } from '@syncfusion/ej2-grids';

Grid.Inject(Group, Aggregate);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 },
    { field: 'City', headerText: 'City', width: 150, allowGrouping: true },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 120 }
  ],
  allowGrouping: true,
  groupSettings: {
    columns: ['City']
  },
  aggregates: [
    {
      columns: [
        { field: 'Freight', type: 'Sum', footerTemplate: 'Total: ${Sum}', groupFooterTemplate: 'Group Total: ${Sum}' },
        { field: 'Freight', type: 'Average', footerTemplate: 'Average: ${Average}' }
      ]
    }
  ]
});

grid.appendTo('#grid');
```

## Grouping Limitations

- Grouping is not compatible with the Autofill feature (per the live grouping reference).
