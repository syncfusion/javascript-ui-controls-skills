# TreeGrid DOM Virtualization

DOM virtualization keeps the number of rendered table rows small, even when the tree holds tens of thousands of records. The TreeGrid renders the rows near the viewport and reuses (recycles) the same DOM rows as the user scrolls. Use it for large trees where scrolling feels slow or memory grows.

## How It Differs From Row Virtualization

Both features limit the rows in the DOM. They handle tree rows differently:

- **Row virtualization** (`enableVirtualization`) keeps the expanded tree in the data and hides child rows that are collapsed. See `scrolling.md`.
- **DOM virtualization** (`enableDomVirtualization`) builds a list of visible tree rows, then renders only a window of that list. A collapsed parent removes its descendants from the list. The TreeGrid does not hide them with CSS classes.

When both properties are `true`, the TreeGrid uses DOM virtualization and does not register the classic virtual scroll module.

## Properties

| Property | Default | Purpose |
|---|---|---|
| `enableDomVirtualization` | `false` | Turns on DOM virtualization. |
| `domVirtualizationSettings.virtualDomType` | `'Row'` | Virtualization mode. Only `'Row'` (vertical) is documented. |
| `domVirtualizationSettings.rowBuffer` | `5` | Extra rows rendered above and below the viewport. Larger values reduce blank space during fast scrolling and enlarge the DOM. |
| `domVirtualizationSettings.scrollThrottle` | `0` | Delay between scroll events, in milliseconds. `0` means no throttling. |
| `domVirtualizationSettings.maxPoolSize` | `500` | Upper limit on recycled DOM rows. Hidden in the API docs. |
| `domVirtualizationSettings.autoRowHeight` | `false` | Measures each row height. Set to `true` when rows have different heights, for example with `rowTemplate`, column templates or `allowTextWrap`. |

The TreeGrid passes these values to the inner Grid, which applies the buffer and recycling.

## Basic Setup

The grid needs a fixed `height`. Without it, the viewport has no size and the window cannot be calculated.

```typescript
import { TreeGrid, DomVirtualization } from '@syncfusion/ej2-treegrid';

TreeGrid.Inject(DomVirtualization);

const treeGridObj: TreeGrid = new TreeGrid({
    dataSource: largeTaskData,
    idMapping: 'TaskID',
    parentIdMapping: 'ParentID',
    treeColumnIndex: 1,
    height: 400,
    enableDomVirtualization: true,
    domVirtualizationSettings: {
        rowBuffer: 10,
        scrollThrottle: 16
    },
    columns: [
        { field: 'TaskID', headerText: 'Task ID', width: 90 },
        { field: 'TaskName', headerText: 'Task Name', width: 220 },
        { field: 'Duration', headerText: 'Duration', width: 100 }
    ]
});
treeGridObj.appendTo('#TreeGrid');
```

Set only the settings you need. Omitted settings keep their defaults.

## Expand and Collapse

Under DOM virtualization, expanding or collapsing a row changes the visible list and re-renders the grid:

1. **Collapse**: the row's `expanded` flag becomes `false`. Its descendants leave the visible list. The TreeGrid keeps them in a cache keyed by the row's `uniqueID`.
2. **Expand**: the TreeGrid puts the cached descendants back after the row. If nothing is cached, it uses the row's child records.

Collapsed descendants keep their own expand state, so a grandchild that was collapsed stays collapsed.

`collapseAll()` keeps only the top-level records visible. `expandAll()` shows every record.

```typescript
treeGridObj.collapseRow(treeGridObj.getRowByIndex(0) as HTMLTableRowElement);
treeGridObj.collapseAll();
```

## Filtering and Hierarchy Mode

Under DOM virtualization, the visible list follows the filter settings:

- With `filterSettings.hierarchyMode` set to `'Parent'` (the default), matching rows keep their ancestors. Expand state applies as usual.
- With `'Child'` or `'None'`, a row whose parent is not in the filtered result stays visible, whatever the parent's expand state.

Check the filter result after changing `hierarchyMode`, because the visible row count changes.

## Known Limits

- The skill documents only vertical (`'Row'`) virtualization.
- DOM virtualization depends on the viewport size. Set a `height`, and avoid `height: 'auto'`.
- A test suite for this feature is weak. Check expand and collapse behaviour on your own data before you rely on it in production.
- Interaction with editing, selection and frozen columns is not verified. Test those combinations on your own data.

## Troubleshooting

**Q: Rows render, but the scrollbar is missing or the grid does not scroll.**
A: Set a fixed `height` on the TreeGrid.

**Q: Rows overlap or the heights look wrong.**
A: Rows of different height need `domVirtualizationSettings.autoRowHeight: true`.

**Q: Scrolling is blank for a moment at the top or bottom.**
A: Raise `rowBuffer`. This uses more DOM rows.

**Q: Expanding a row shows children in the wrong place after a filter.**
A: Check `filterSettings.hierarchyMode`. See "Filtering and Hierarchy Mode" above.
