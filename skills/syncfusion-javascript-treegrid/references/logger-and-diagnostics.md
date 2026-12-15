# TreeGrid Logger and Diagnostics

The TreeGrid writes developer warnings and errors to the browser console. It does this on its own. You do not turn it on, and no public property turns it off. Use the console messages to find configuration mistakes, then fix the configuration.

## How Logging Works

The TreeGrid registers a logger module with every instance. The module extends the Grid logger. It does two things:

1. It runs the Grid's check for each message type. The checks decide whether the problem applies to the current configuration.
2. When a check fails the configuration, it prints the message with `console.error`, `console.warn` or `console.info`, depending on the message type.

Before printing, the module rewrites each message for TreeGrid:

- `EJ2Grid` becomes `EJ2TreeGrid` in the prefix.
- Grid-only bullets (`* Hierarchy Grid`, `* Grouping`) are removed.
- The documentation link points to the TreeGrid documentation for that message type.

Logging never throws an error and never stops rendering. A message is only text in the console.

## Messages the TreeGrid Checks

### Missing hierarchy mapping (`mapping_fields_missing`)

This is the most common message. It is printed as an error when the hierarchy cannot be built. The check fails in either of these cases:

- `childMapping`, `idMapping` and `parentIdMapping` are all unset.
- `idMapping` is set but `parentIdMapping` is not.
- `parentIdMapping` is set but `idMapping` is not.

The message starts with `[EJ2TreeGrid.Error]: MAPPING FIELDS MISSING`. It lists the three properties and links to their API entries.

A flat list with `childMapping` set produces no message:

```typescript
import { TreeGrid } from '@syncfusion/ej2-treegrid';

// Nested data: children are stored in the 'subtasks' property. No message.
const treeGridObj: TreeGrid = new TreeGrid({
    dataSource: hierarchicalData,
    childMapping: 'subtasks',
    treeColumnIndex: 1,
    columns: [
        { field: 'taskID', headerText: 'Task ID', width: 90 },
        { field: 'taskName', headerText: 'Task Name', width: 200 }
    ]
});
treeGridObj.appendTo('#TreeGrid');
```

Flat data with parent IDs needs both `idMapping` and `parentIdMapping`:

```typescript
// Flat data: each record has TaskID and ParentID. No message.
const flatTreeGrid: TreeGrid = new TreeGrid({
    dataSource: flatData,
    idMapping: 'TaskID',
    parentIdMapping: 'ParentID',
    treeColumnIndex: 1,
    columns: [
        { field: 'TaskID', headerText: 'Task ID', width: 90 },
        { field: 'TaskName', headerText: 'Task Name', width: 200 }
    ]
});
flatTreeGrid.appendTo('#FlatTreeGrid');
```

A configuration with `idMapping` alone triggers the error:

```typescript
// Incomplete: idMapping without parentIdMapping. Logs mapping_fields_missing.
const broken: TreeGrid = new TreeGrid({
    dataSource: flatData,
    idMapping: 'TaskID',
    columns: [{ field: 'TaskID', headerText: 'Task ID', width: 90 }]
});
```

### Row drag and drop without a primary key

When `allowRowDragAndDrop` is `true` and no column sets `isPrimaryKey: true`, the TreeGrid prints a warning. The text names Row DragAndDrop, not Editing, and links to the `isPrimaryKey` column property.

```typescript
const dndTreeGrid: TreeGrid = new TreeGrid({
    dataSource: hierarchicalData,
    childMapping: 'subtasks',
    allowRowDragAndDrop: true,
    columns: [
        { field: 'taskID', headerText: 'Task ID', width: 90, isPrimaryKey: true },
        { field: 'taskName', headerText: 'Task Name', width: 200 }
    ]
});
dndTreeGrid.appendTo('#DndTreeGrid');
```

### Other Grid checks

The TreeGrid also shows the Grid checks that apply to it. These cover modules that are not injected, remote editing, virtual height, column and data source mismatches, and missing locale text. Their exact wording comes from `@syncfusion/ej2-grids`, so it can change with a Grid release. Each one still gets the TreeGrid rewrite and documentation link.

Two rules apply to these checks:

- A custom data binding mismatch (`datasource_syntax_mismatch`) prints only when the TreeGrid has a `dataStateChange` handler. Without one, nothing is printed.
- A check prints only when its own condition holds. An absent message does not prove that the configuration is valid.

## Using Logs in Tests

Logs are console output, not events. Do not build behaviour on them. To assert that a configuration is wrong in a test, spy on `console.error` and check the message text:

```typescript
spyOn(console, 'error');
// ...create the TreeGrid with the incomplete mapping and render it...
expect(console.error).toHaveBeenCalledWith(
    jasmine.stringContaining('MAPPING FIELDS MISSING')
);
```

## Troubleshooting

**Q: The console shows MAPPING FIELDS MISSING, but the tree expands.**
A: The message comes from a second mapping property that is missing. Check the three mapping properties together. Remove the unused one, or set the pair (`idMapping` and `parentIdMapping`) together.

**Q: No warning appears for drag and drop, and rows cannot be reordered.**
A: Mark the key column with `isPrimaryKey: true`. Without it, row drag and drop cannot identify rows.

**Q: How do I stop the messages?**
A: Fix the configuration that causes them. No public option turns the logger off.

**Q: Can I read the messages from code?**
A: Not through a public API. Use a console spy in tests, as shown above.
