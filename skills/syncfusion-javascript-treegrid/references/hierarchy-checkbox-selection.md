# TreeGrid Hierarchy Checkbox Selection

Hierarchy checkboxes let a user select a parent row and control its child rows with the same click. The TreeGrid decides how far a click spreads with `hierarchyCheckboxMode`. This reference covers that setting, the checkbox states, the methods and the change event. For plain row selection with a checkbox column, see `selection-and-interaction.md`.

## Two Kinds of Checkbox

| Checkbox | Set up with | What a click does |
|---|---|---|
| Hierarchy checkbox | `showCheckbox: true` on one column | Checks or unchecks the row, and cascades according to `hierarchyCheckboxMode`. |
| Grid checkbox column | `type: 'checkbox'` on a column | Selects the row only. It does not cascade to children. |

Use `showCheckbox` when the parent and child relationship should drive selection. Use `type: 'checkbox'` for a flat selection column.

Only one column can set `showCheckbox: true`. Put it on the tree column (the column that shows the expand icon), as the TreeGrid's own examples do.

## Hierarchy Checkbox Modes

`hierarchyCheckboxMode` takes one of three values. The default is `'self'`.

| Mode | Effect of checking a row |
|---|---|
| `'self'` (default) | Only that row changes. Children and parent are not affected. |
| `'hierarchy'` | The row and all its descendants change. The parent state updates from its children. |
| `'filteredHierarchy'` | The row and its descendants that match the active filter change. An ancestor shows the indeterminate state unless all of its filtered descendants are checked. |

The TreeGrid turns on `autoCheckHierarchy` for `'hierarchy'` and `'filteredHierarchy'`. You only set `hierarchyCheckboxMode`.

If parent and child rows do not change together, check the mode first. The default `'self'` mode never cascades.

## Checkbox States

Each record stores its state in `checkboxState`:

- `check`: the row is checked.
- `uncheck`: the row is not checked.
- `indeterminate`: some, but not all, of its children are checked, or a child is indeterminate.

A parent becomes `check` only when all of its children are checked. The header checkbox shows the indeterminate state when some rows are checked.

Clicking an indeterminate parent checks it. In `'filteredHierarchy'` mode, when the filter hides some children, the next state can be `uncheck` instead. This follows the full child set.

## Setup

```typescript
import { TreeGrid } from '@syncfusion/ej2-treegrid';

const treeGridObj: TreeGrid = new TreeGrid({
    dataSource: projectData,
    idMapping: 'taskID',
    parentIdMapping: 'parentID',
    treeColumnIndex: 1,
    height: 400,
    hierarchyCheckboxMode: 'hierarchy',
    selectionSettings: { type: 'Multiple' },
    checkboxChange: (args: any) => {
        console.log('checked:', args.checked);
    },
    columns: [
        { field: 'taskID', headerText: 'Task ID', isPrimaryKey: true, width: 120 },
        { field: 'taskName', headerText: 'Task Name', width: 200, showCheckbox: true },
        { field: 'duration', headerText: 'Duration', type: 'number', width: 120 }
    ]
});
treeGridObj.appendTo('#TreeGrid');
```

`isPrimaryKey` is set on the key column so rows can be identified reliably. Without it, the TreeGrid logs a warning when row drag and drop is also enabled (see `logger-and-diagnostics.md`).

## Methods

| Method | Returns | Use |
|---|---|---|
| `selectCheckboxes(rowIndexes)` | `void` | Applies the checkbox click to the given rows, using the current mode. |
| `getCheckedRecords()` | `Object[]` | The records whose checkbox is checked. |
| `getCheckedRowIndexes()` | `number[]` | The row indexes whose checkbox is checked. |

```typescript
// Check row 0 and its children, in 'hierarchy' mode.
treeGridObj.selectCheckboxes([0]);

const checked: Object[] = treeGridObj.getCheckedRecords();
```

Under `'hierarchy'` mode, `selectCheckboxes([0])` on a parent with four children returns five checked records: the parent and its four children.

## Event: checkboxChange

`checkboxChange` fires when the user clicks a hierarchy checkbox or the header select-all checkbox.

| Argument | Meaning |
|---|---|
| `checked` | The new checked state. |
| `target` | The element that was clicked. |
| `rowElement` | The row element. |
| `rowData` | The row's record. For the header checkbox, this is the list from `getCheckedRecords()`. |

Use it to save or send the selection. Read `getCheckedRecords()` inside the handler when you need the full selection.

## Troubleshooting

**Q: Clicking a parent does not change its children.**
A: The mode is `'self'`, the default. Set `hierarchyCheckboxMode: 'hierarchy'`.

**Q: The header checkbox is not indeterminate after a partial selection.**
A: Check that `hierarchyCheckboxMode` is not `'self'`. In `'self'` mode, the children are not tied to the parent.

**Q: Only some children are checked under `'filteredHierarchy'`.**
A: That is expected when a filter hides the other children. The cascade covers only the matching children.

**Q: The configuration reports an error with two `showCheckbox` columns.**
A: Only one column can set `showCheckbox: true`. Keep one.
