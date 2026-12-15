# Aggregates in JavaScript Grid

## Table of Contents
- [Overview](#overview)
- [Setup and Configuration](#setup-and-configuration)
- [Aggregate Types](#aggregate-types)
- [Footer Aggregates](#footer-aggregates)
- [Multiple Aggregates for a Column](#multiple-aggregates-for-a-column)
- [Formatting Aggregate Values](#formatting-aggregate-values)
- [Aggregate Placement at the Top of the Grid](#aggregate-placement-at-the-top-of-the-grid)
- [Totals with Local and Remote Data](#totals-with-local-and-remote-data)
- [Footer Aggregates with Column Virtualization](#footer-aggregates-with-column-virtualization)
- [Group Aggregates](#group-aggregates)
- [Group Footer with Formatting](#group-footer-with-formatting)
- [Caption Aggregates](#caption-aggregates)
- [Page-wise Aggregates for Grouping](#page-wise-aggregates-for-grouping)
- [Custom Aggregates](#custom-aggregates)
- [Reactive Updates](#reactive-updates)
  - [Update Aggregates on Data Change](#update-aggregates-on-data-change)
- [Notes](#notes)

## When to Use This Reference

- Display summary calculations (sum, average, count) in footer rows
- Show totals per group level or for entire dataset
- Implement min/max values across datasets
- Create custom aggregate functions for domain-specific calculations
- Display aggregates with custom formatting or templates

## Overview

Aggregates provide summary calculations (Sum, Average, Count, Min, Max) that can be displayed in footer rows, group footers, or group captions. This is useful for displaying total quantities, average values, and other summary statistics.

Aggregates are set with the `aggregates` property. Each aggregate column needs at least `field` and `type`. Aggregates need the `Aggregate` module.

## Setup and Configuration

### Enable Aggregate Module

```ts
import { Grid, Aggregate } from '@syncfusion/ej2-grids';

Grid.Inject(Aggregate);

const grid = new Grid({
  dataSource: data,
});
grid.appendTo('#Grid');
```

### Using Configuration Object

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Freight', headerText: 'Freight', format: 'C2', width: 100 }
  ],
  aggregates: [{
    columns: [{
      field: 'Freight',
      type: 'Sum'
    }]
  }]
});
```

### Using Aggregate Configuration Object

```ts
const aggregates = [
  {
    columns: [
      {
        field: 'Freight',
        type: 'Sum',
        format: 'C2',
        footerTemplate: 'Sum: ${Sum}'
      },
      {
        field: 'Freight',
        type: 'Average',
        format: 'C2',
        footerTemplate: 'Avg: ${Average}'
      }
    ]
  }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID' },
    { field: 'Freight', headerText: 'Freight', format: 'C2' }
  ],
  aggregates: aggregates
});
```

## Aggregate Types

### Supported Aggregate Functions

| Type | Description | Example |
|------|-------------|---------|
| `Sum` | Total of all values | `type: 'Sum'` |
| `Average` | Mean value | `type: 'Average'` |
| `Count` | Number of records | `type: 'Count'` |
| `Min` | Minimum value | `type: 'Min'` |
| `Max` | Maximum value | `type: 'Max'` |
| `TrueCount` | Count of true values | `type: 'TrueCount'` |
| `FalseCount` | Count of false values | `type: 'FalseCount'` |
| `Custom` | Your own function, set with `customAggregate` | `type: 'Custom'` |

## Footer Aggregates

Display summary values in grid footer:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'Freight', headerText: 'Freight', format: 'C2', width: 100 }
  ],
  aggregates: [{
    columns: [
      {
        field: 'Freight',
        type: 'Sum',
        format: 'C2',
        footerTemplate: 'Total: ${Sum}'
      },
      {
        field: 'Freight',
        type: 'Average',
        format: 'C2',
        footerTemplate: 'Average: ${Average}'
      }
    ]
  }]
});
```

Notes:
- Use the aggregate type name inside the template. For example, use `${Sum}` for the sum value.
- Use `${new Date(Max).toLocaleDateString()}` style expressions to format date aggregates.

### Multiple Aggregates in Footer

```ts
const grid = new Grid({
  aggregates: [
    {
      columns: [{
        field: 'Freight',
        type: 'Sum',
        footerTemplate: 'Sum: ${Sum}'
      }]
    },
    {
      columns: [{
        field: 'Freight',
        type: 'Max',
        footerTemplate: 'Max: ${Max}'
      }]
    },
    {
      columns: [{
        field: 'OrderID',
        type: 'Count',
        footerTemplate: 'Count: ${Count}'
      }]
    }
  ]
});
```

## Multiple Aggregates for a Column

To show more than one summary value for the same column, set `type` to an array. Use the type names inside the template.

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 150 }
  ],
  aggregates: [{
    columns: [{
      type: ['Sum', 'Max', 'Min'],
      field: 'Freight',
      columnName: 'Freight',
      format: 'C2',
      footerTemplate: 'Sum: ${Sum}, Min: ${Min}, Max: ${Max}'
    }]
  }]
});
```

## Formatting Aggregate Values

Set `format` on the aggregate column to format the result. Use a format string such as `'N0'` or `'C2'`.

```ts
aggregates: [{
  columns: [{
    type: 'Sum',
    field: 'Freight',
    format: 'N0',
    footerTemplate: 'Sum: ${Sum}'
  }]
}]
```

## Aggregate Placement at the Top of the Grid

By default, aggregate values are placed in the footer at the bottom of the grid. To show them at the top, move the footer content into the header in the `dataBound` event. Use the `getHeaderContent` and `getFooterContent` methods.

```ts
const grid = new Grid({
  dataSource: data,
  dataBound: dataBound,
  aggregates: [{
    columns: [{
      type: 'Sum',
      field: 'Freight',
      footerTemplate: 'Sum: ${Sum}'
    }]
  }]
});

function dataBound() {
  grid.getHeaderContent().append(grid.getFooterContent());
}
```

## Totals with Local and Remote Data

- **Local data:** The total summary uses the entire dataset in the grid.
- **Remote data:** The total summary uses only the current page records. If paging is on, the footer shows values for the visible page only.

## Footer Aggregates with Column Virtualization

Column virtualization renders only visible columns to improve performance. Footer aggregates calculate on the entire dataset and stay visible while scrolling horizontally.

### Simple Setup

```ts
import { Grid, Aggregate, VirtualScroll } from '@syncfusion/ej2-grids';
Grid.Inject(Aggregate, VirtualScroll);

const grid = new Grid({
  dataSource: data,
  enableColumnVirtualization: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Amount', headerText: 'Amount', width: 100 }
  ],
  aggregates: [{
    columns: [
      {
        field: 'Amount',
        type: 'Sum',
        format: 'C2',
        footerTemplate: 'Total: ${Sum}'
      }
    ]
  }]
});
```

### Key Points

- **Enable column virtualization:** Set `enableColumnVirtualization: true`
- **Inject VirtualScroll module:** Add `VirtualScroll` with `Grid.Inject`
- **Aggregates work normally:** Define footer aggregates as usual
- **Scrolling:** Footer stays visible and shows correct aggregate values

## Group Aggregates

Display summary values for each group:

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { columns: ['ShipCountry'] },
  aggregates: [{
    columns: [{
      field: 'Freight',
      type: 'Sum',
      format: 'C2',
      groupFooterTemplate: 'Group Total: ${Sum}'
    }]
  }]
});
```

> Template prop determines where the aggregate appears in the group:
> - `groupFooterTemplate` → rendered in the **footer row** of each group (below group rows)
> - `groupCaptionTemplate` → rendered in the **caption row** of each group (at the top of the group)
> - `footerTemplate` → rendered in the **overall grid footer** (not per group — do not use this for group summaries)

Set `allowGrouping` to true for group aggregates. Set `showGroupedColumn` to true to keep grouped columns in the grid after grouping.

### Group Footer with Formatting

```ts
const grid = new Grid({
  aggregates: [{
    columns: [{
      field: 'Freight',
      type: 'Sum',
      format: 'C2',
      groupFooterTemplate: '<strong>Group Sum: ${Sum}</strong>'
    }]
  }]
});
```

## Caption Aggregates

Display summaries in group caption row:

```ts
const grid = new Grid({
  dataSource: data,
  allowGrouping: true,
  groupSettings: { columns: ['ShipCountry'] },
  aggregates: [{
    columns: [{
      field: 'Freight',
      type: 'Max',
      format: 'C2',
      groupCaptionTemplate: 'Max: ${Max}'
    }]
  }]
});
```

### Custom Group Caption Format

```ts
const grid = new Grid({
  aggregates: [{
    columns: [{
      field: 'OrderID',
      type: 'Count',
      groupCaptionTemplate: '${ShipCountry} - ${Count} items'
    }]
  }]
});
```

The `${ShipCountry}` part reads the group key. Not verified against the live docs.

## Page-wise Aggregates for Grouping

By default, group totals with paging are calculated for the current page records of each group. To calculate group aggregates over all the grid data, set `disablePageWiseAggregates` to true in `groupSettings`.

> The grouping reference describes the same property the other way round: it says `false` gets group details from other pages. The live docs disagree, so check the behavior in your version before you rely on either value.

```ts
const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  pageSettings: { pageSize: 5 },
  allowGrouping: true,
  groupSettings: {
    columns: ['ShipCountry'],
    disablePageWiseAggregates: true
  },
  aggregates: [{
    columns: [
      {
        type: 'Sum',
        field: 'Freight',
        groupFooterTemplate: 'Sum: ${Sum}'
      },
      {
        type: 'Max',
        field: 'Freight',
        groupCaptionTemplate: 'Max: ${Max}'
      }
    ]
  }]
});
```

## Custom Aggregates

Set `type` to `'Custom'` and provide a function in `customAggregate`. The grid calls it in two ways:

- **Total aggregation:** The function gets the whole dataset (`data.result`) and the aggregate column object.
- **Group aggregation:** The function gets the current group details and the aggregate column object.

Use the key `${Custom}` in the template to show the value.

```ts
const customAggregateFn = (data: Object, aggColumn: Object) =>
  data.result.filter((item: Object) => item[aggColumn.columnName] === 'Brazil').length;

const grid = new Grid({
  dataSource: data,
  aggregates: [{
    columns: [{
      type: 'Custom',
      customAggregate: customAggregateFn,
      columnName: 'ShipCountry',
      footerTemplate: 'Brazil Count: ${Custom}'
    }]
  }]
});
```

- `columnName` is used to read the data in the custom function. If it is not set, the `field` value is used.

### Complex Custom Aggregate

This helper calculates a median. Call it from a custom aggregate function.

```ts
const calculateMedian = (field, records) => {
  const values = records.map(r => r[field]).sort((a, b) => a - b);
  const mid = Math.floor(values.length / 2);
  return values.length % 2 !== 0
    ? values[mid]
    : (values[mid - 1] + values[mid]) / 2;
};
```

### Count of Distinct Values

A custom aggregate can count distinct values. This example uses `DataUtil.distinct` from `@syncfusion/ej2-data`.

```ts
import { DataUtil } from '@syncfusion/ej2-data';

const customAggregateFn = function () {
  const distinct = DataUtil.distinct(data, 'ShipCountry', true);
  return distinct.length;
};

const grid = new Grid({
  dataSource: data,
  aggregates: [{
    columns: [{
      type: 'Custom',
      customAggregate: customAggregateFn,
      columnName: 'ShipCountry',
      footerTemplate: 'Distinct Count: ${Custom}'
    }]
  }]
});
```

## Reactive Updates

### Update Aggregates on Data Change

Aggregates can update when the data changes. The sample below adds a row with `addRecord`, and the footer is recalculated.

Live docs differ: the live docs say that adding a new record to a grouped grid does not refresh the aggregate values. Inline and dialog edit modes need a manual refresh (see Refresh in Inline Editing below). The live docs do not show the `addRecord` sample below. Not verified against the live docs: the claim that the footer always recalculates on `addRecord`.

```ts
const grid = new Grid({
  dataSource: data,
  aggregates: [{
    columns: [{
      field: 'Freight',
      type: 'Sum'
    }]
  }]
});

// Adding new row - aggregates are expected to recalculate (not verified against the live docs)
grid.addRecord({ OrderID: 10251, Freight: 100, ShipCountry: 'France' });
```

### Auto Update in Batch Editing

In batch edit mode, aggregate values in the footer, group footer, and group caption refresh each time a cell is saved.

```ts
const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  toolbar: ['Delete', 'Update', 'Cancel'],
  editSettings: { allowEditing: true, allowDeleting: true, mode: 'Batch' },
  allowGrouping: true,
  groupSettings: { columns: ['ShipCountry'] },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, textAlign: 'Right', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 150, format: 'C2', editType: 'numericedit' },
    { field: 'ShipCountry', headerText: 'Ship Country', width: 150 }
  ],
  aggregates: [{
    columns: [{
      type: 'Sum',
      field: 'Freight',
      format: 'C2',
      footerTemplate: 'Sum: ${Sum}'
    }]
  }]
});
```

- Adding a new record to a grouped grid does not refresh the aggregate values.

### Refresh in Inline Editing

Inline and dialog edit modes do not update aggregates automatically. Refresh them yourself with the `refresh` method of the aggregate module. This example reads the edited value in the `change` event of the editor.

```ts
let selectedRecord: Object = {};

const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  toolbar: ['Delete', 'Update', 'Cancel'],
  editSettings: { allowEditing: true, allowDeleting: true, mode: 'Normal' },
  actionBegin: (args: ActionEventArgs) => {
    if (args.requestType === 'beginEdit') {
      selectedRecord = args.rowData;
    }
  },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, textAlign: 'Right', width: 120 },
    {
      field: 'Freight',
      headerText: 'Freight',
      editType: 'numericedit',
      format: 'C2',
      width: 150,
      edit: {
        params: {
          change: (args: ChangeEventArgs) => {
            selectedRecord['Freight'] = args.value;      // Set the edited value
            grid.aggregateModule.refresh(selectedRecord); // Refresh aggregates
          }
        }
      }
    }
  ],
  aggregates: [{
    columns: [{
      type: 'Sum',
      field: 'Freight',
      format: 'C2',
      footerTemplate: 'Sum: ${Sum}'
    }]
  }]
});
```

## Notes

- Sample code in this file is shortened. It shows the settings that matter for each feature. Add the module injection and column settings your grid needs.
