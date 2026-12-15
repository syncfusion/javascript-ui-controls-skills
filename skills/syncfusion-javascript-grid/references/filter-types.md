---
name: filter-types
description: 'Filter types in Syncfusion Grid: FilterBar, Menu, Excel filters with templates and operators.'
---

# Filter Types: Bar, Menu, and Excel

## Table of Contents
- [1. FilterBar Filter](#1-filterbar-filter)
- [2. Menu Filter](#2-menu-filter)
- [3. Excel Filter](#3-excelcheckbox-filter)
  - [Filter Modes](#filter-modes)
  - [Default Mode](#default-mode)
  - [Immediate Mode](#immediate-mode)
- [4. Date Range Menu Filter](#4-date-range-menu-filter)
- [5. Advanced Filter](#5-advanced-filter-query-builder)

## When to Use This Reference

- Choose appropriate filter type for each column
- Implement menu filters, text filters, and checkboxes
- Configure filter UI appearance and behavior
- Support different data type filtering
- Create custom filter templates and interactions

---

## 1. FilterBar Filter

### When to Use?
- Users need quick text-based search with instant feedback
- Dataset < 10k rows (no performance issues)
- Simple string matching, not complex boolean logic
- Mobile-friendly, minimal UI footprint

### Setup
```ts
import { Grid, Filter } from '@syncfusion/ej2-grids';

Grid.Inject(Filter);

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'FilterBar' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Filter Expressions (Built-in Operators)
| Expression | Meaning | Example |
|-----------|---------|---------|
| `=value` | Equals | `=VINET` |
| `!=value` | Not equals | `!=USA` |
| `>value` / `<value` | Greater/Less than | `>100` |
| `>=value` / `<=value` | Greater/Less than or equal | `>=100` |
| `*value` | Starts with | `*VIN` |
| `%value` | Ends with | `%ET` |

For Date and Boolean columns, the filter bar always uses the `equal` operator.

### Modes: Immediate vs OnEnter
```ts
// Immediate - Filter as you type
const filterSettings = { mode: 'Immediate', type: 'FilterBar' };

// OnEnter - Filter on Enter key press (better for large datasets)
const filterSettings = { mode: 'OnEnter', type: 'FilterBar' };

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: filterSettings,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer Name', width: 150 }
  ]
});

grid.appendTo('#grid');
```

### Template Lifecycle (create/read/write/destroy)

Replace default text input with custom components:

```ts
import { Grid, Filter } from '@syncfusion/ej2-grids';
import { DatePicker } from '@syncfusion/ej2-calendars';

Grid.Inject(Filter);

let datePickerInstance: DatePicker;

const dateFilterTemplate = {
  create: (args: any) => {
    // Step 1: Initialize component once
    const input = document.createElement('input');
    args.target.appendChild(input);
    datePickerInstance = new DatePicker({ value: null });
    datePickerInstance.appendTo(input);
  },
  
  write: (args: any) => {
    // Step 2: Display existing filter value (if any)
    if (datePickerInstance) {
      datePickerInstance.value = args.filteredValue || null;
    }
  },
  
  read: (args: any) => {
    // Step 3: Called when user applies filter - extract value
    if (datePickerInstance) {
      args.fltrObj.filterByColumn(args.column.field, 'equal', datePickerInstance.value);
    }
  },
  
  destroy: () => {
    // Step 4: Optional cleanup
    if (datePickerInstance) {
      datePickerInstance.destroy();
    }
  }
};

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'FilterBar' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'OrderDate', headerText: 'Order Date', width: 100, filterBarTemplate: dateFilterTemplate }
  ]
});

grid.appendTo('#grid');
```

**Lifecycle Flow:** `create()` runs once → `write()` syncs previous filter (if exists) → `read()` extracts new value → `destroy()` cleans up.

---

## 2. Menu Filter

### When to Use?
- Need specific operators for typed data (dates: before/after; numbers: >, <, between)
- Power users want complex boolean filtering
- Different data types need different comparison logic

### Setup
```ts
import { Grid, Filter } from '@syncfusion/ej2-grids';

Grid.Inject(Filter);

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Menu' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Custom Components via filter.ui

Replace default input (AutoComplete, DatePicker) with custom UI:

```ts
import { Grid, Filter } from '@syncfusion/ej2-grids';
import { DropDownList } from '@syncfusion/ej2-dropdowns';

Grid.Inject(Filter);

let dropdownInstance: DropDownList;

const customDropDown = {
  ui: {
    create: (args: any) => {
      // Initialize custom component
      const input = document.createElement('input');
      args.target.appendChild(input);
      dropdownInstance = new DropDownList({
        dataSource: ['USA', 'UK', 'Canada', 'Germany'],
        value: null,
        change: () => {
          args.fltrObj.filterByColumn(args.column.field, args.operator, dropdownInstance.value);
        }
      });
      dropdownInstance.appendTo(input);
    },
    
    read: (args: any) => {
      // Called on Apply - extract value and filter
      if (dropdownInstance) {
        args.fltrObj.filterByColumn(args.column.field, args.operator, dropdownInstance.value);
      }
    },
    
    write: (args: any) => {
      // Sync existing filter to component
      if (dropdownInstance) {
        dropdownInstance.value = args.filteredValue;
      }
    }
  }
};

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Menu' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'ShipCountry', headerText: 'Ship Country', width: 120, filter: customDropDown }
  ]
});

grid.appendTo('#grid');
```

### Customize Operators per Data Type

Limit available operators for specific column types:

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: {
    type: 'Menu',
    operators: {
      stringOperator: [
        { value: 'startswith', text: 'Starts With' },
        { value: 'contains', text: 'Contains' },
        { value: 'equal', text: 'Equals' }
      ],
      numberOperator: [
        { value: 'equal', text: 'Equal' },
        { value: 'greaterthan', text: '>' },
        { value: 'lessthan', text: '<' }
      ],
      dateOperator: [
        { value: 'equal', text: '=' },
        { value: 'greaterthan', text: 'After' }
      ]
    }
  },
  columns: [
    { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
    { field: 'Freight', headerText: 'Freight', type: 'number', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Multiple Values Filter (MultiSelect)

Filter with multiple selected values simultaneously:

```ts
import { Grid, Filter } from '@syncfusion/ej2-grids';
import { MultiSelect } from '@syncfusion/ej2-dropdowns';

Grid.Inject(Filter);

let multiSelectInstance: MultiSelect;

const multiSelectFilter = {
  ui: {
    create: (args: any) => {
      const input = document.createElement('input');
      args.target.appendChild(input);
      multiSelectInstance = new MultiSelect({
        dataSource: ['VINET', 'TOMSP', 'HANAR', 'GOURL'],
        fields: { text: 'text', value: 'text' },
        placeholder: 'Select values',
        change: () => {
          args.fltrObj.filterByColumn(args.column.field, 'equal', multiSelectInstance.value);
        }
      });
      multiSelectInstance.appendTo(input);
    },
    read: (args: any) => {
      if (multiSelectInstance) {
        args.fltrObj.filterByColumn(args.column.field, args.operator, multiSelectInstance.value);
      }
    }
  }
};

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Menu' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 120, filter: multiSelectFilter }
  ]
});

grid.appendTo('#grid');
```

### Custom Inputs via filter.params

Modify default component behavior:

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Menu' },
  columns: [
    { 
      field: 'CustomerID', 
      headerText: 'Customer ID', 
      filter: { params: { autofill: false } }
    },
    { 
      field: 'Freight', 
      headerText: 'Freight',
      filter: { params: { showSpinButton: false } }
    },
    { 
      field: 'OrderDate', 
      headerText: 'Order Date',
      filter: { params: { weekNumber: true } }
    }
  ]
});

grid.appendTo('#grid');
```

---

## 4. Date Range Menu Filter

Set `dateRanges` on the date column's `filter` object to show a date range in the filter menu. You can turn on preset ranges (Today, This Month, Last Month and so on) and add your own custom presets. Use `type: 'date'` or `'datetime'` for the column.

### Properties of `dateRanges`
- `enablePresets`: shows the preset range options in the menu.
- `presetMode`: which presets to show when `enablePresets` is on. `'Default'` shows the built-in presets. `'Custom'` shows only `customPresetRanges`. `'Both'` shows both.
- `customPresetRanges`: an array of preset objects. Each object needs a `label`, a `start` date and an `end` date.

### Example

```ts
import { Grid, Page, Filter } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Filter);

const customRanges: { [key: string]: Object }[] = [
  { label: 'Today', start: new Date(), end: new Date() },
  {
    label: 'Last 5 Days',
    start: new Date(new Date().setDate(new Date().getDate() - 4)),
    end: new Date()
  }
];

const grid: Grid = new Grid({
  dataSource: data,
  allowPaging: true,
  allowFiltering: true,
  filterSettings: { type: 'Menu' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120, textAlign: 'Right' },
    {
      field: 'OrderDate',
      headerText: 'Order Date',
      width: 150,
      type: 'date',
      format: 'yMd',
      filter: {
        dateRanges: {
          enablePresets: true,
          presetMode: 'Both',
          customPresetRanges: customRanges
        }
      }
    }
  ]
});
grid.appendTo('#Grid');
```

### Change the Settings at Runtime
Update the column's `filter` object and then call `refreshColumns`. The sample uses CheckBox and DropDownList controls to change `enablePresets`, `presetMode` and the custom presets.

```ts
const column: any = grid.getColumnByField('OrderDate');
column.filter = {
  dateRanges: { enablePresets: true, presetMode: 'Custom', customPresetRanges: customRanges }
};
grid.refreshColumns();
```

### Notes
- `presetMode` takes `'Default'`, `'Custom'` or `'Both'`.
- Custom presets use `start` and `end`, as in the Syncfusion sample.
- Source: Syncfusion docs, Grid filter menu, "Date range menu filter" section. The examples are shortened from the sample and have not been run.

---

## 3. Excel/CheckBox Filter

### When to Use?
- Select from predefined values (categorical, ENUM types)
- Large datasets with Status, Category, Priority columns
- Multi-select common (filter "Shipped" OR "Pending")
- Dataset > 10k unique values per column (use infinite scrolling)

### Excel Filter Setup
```ts
import { Grid, Filter } from '@syncfusion/ej2-grids';

Grid.Inject(Filter);

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### CheckBox Filter Setup
```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'CheckBox' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Custom Remote Datasource Binding

Use different data for filter options vs grid display:

```ts
import { Grid, Filter } from '@syncfusion/ej2-grids';
import { DataManager, WebApiAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Filter);

const grid = new Grid({
  dataSource: [
    { ProductID: 1, ProductName: 'Product A', CategoryID: 1 },
    { ProductID: 2, ProductName: 'Product B', CategoryID: 2 }
  ],
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  actionBegin: (args: any) => {
    if (args.requestType === 'filterBeforeOpen') {
      // Override filter datasource with remote API
      args.filterModel.options.dataSource = new DataManager({
        url: 'url',
        adaptor: new WebApiAdaptor()
      });
    }
  },
  columns: [
    { field: 'ProductID', headerText: 'Product ID', width: 100 },
    { field: 'ProductName', headerText: 'Product Name', width: 120 },
    { field: 'CategoryID', headerText: 'Category', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### ENUM Column Filtering

Filter columns with fixed enum values (Status, Priority) with custom rendering:

```ts
const statusColors: any = {
  'Pending': '#FFC107', 
  'Shipped': '#2196F3',
  'Delivered': '#4CAF50', 
  'Cancelled': '#F44336'
};

const enumTemplate = (props: any) => {
  return `<span style="display: inline-block; background-color: ${statusColors[props.Status] || '#999'}; 
          height: 20px; width: 20px; margin-right: 8px; border-radius: 2px;"></span>${props.Status}`;
};

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Infinite Scrolling for Large Data

Load checkbox values on-demand as user scrolls:

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: {
    type: 'Excel',
    enableInfiniteScrolling: true,
    itemsCount: 50  // Load 50 values at a time
  },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');
```

The live docs say `itemsCount` defaults to 50. The loading effect shown while the next set loads is set with `loadingIndicator`. Its default is `Shimmer`. The live sample uses `'Spinner'`:

```ts
filterSettings: { type: 'Excel', enableInfiniteScrolling: true, loadingIndicator: 'Spinner' }
```

### Customize Checkbox Count (Default: 1000)

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  actionBegin: (args: any) => {
    if (args.requestType === 'filterchoicerequest' || args.requestType === 'filtersearchbegin') {
      args.filterChoiceCount = 3000;  // Show 3000 instead of default 1000
    }
  },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');
```

## Filter Modes

The live docs describe `filterSettings.mode` for the filter bar only. Its values are `OnEnter` and `Immediate`. See [Modes: Immediate vs OnEnter](#modes-immediate-vs-onenter) in section 1. The live docs do not describe a mode setting for the Excel or CheckBox filter dialog.

### Default Mode

Default mode applies the filter only after the user clicks OK. The old text said this was the best choice for large datasets. That row-count guidance is not verified against the live docs.

Live docs differ: the live docs do not describe a `Default` value for `filterSettings.mode`, and they do not describe a mode for the Excel dialog. The `mode` setting is documented for the filter bar only, with the values `OnEnter` and `Immediate`. See [Modes: Immediate vs OnEnter](#modes-immediate-vs-onenter). The sample below leaves out `mode`.

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Excel' }, // No mode is documented for the Excel dialog
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Immediate Mode

Immediate mode filters as the user types or changes a value, so the results update at once. The live docs describe `Immediate` for the filter bar, not for the Excel dialog. The old text said the Excel dialog updates live as items are checked. The live docs do not confirm that. The row-count guidance in the old text is not verified against the live docs.

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'FilterBar', mode: 'Immediate' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'Status', headerText: 'Status', width: 100 }
  ]
});

grid.appendTo('#grid');
```

### Custom Item Templates for Checkboxes

Change the text or add HTML to each checkbox item. Set `itemTemplate` inside the column's `filter` object. The sample below is shortened: it keeps the `Delivered` column and drops the other columns of the live sample.

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'CheckBox' },
  columns: [
    { field: 'CategoryName', headerText: 'Category Name', width: 120 },
    {
      field: 'Delivered', headerText: 'Delivered', width: 120, displayAsCheckBox: true,
      filter: {
        type: 'CheckBox',
        itemTemplate: function (args: any) {
          return args.Delivered ? 'Delivered' : 'Not delivered';
        }
      }
    }
  ]
});

grid.appendTo('#grid');
```

### Add Current Selection to the Filter

By default, the CheckBox or Excel filter keeps only the selected items. Filtering the same column again clears the earlier values. The "Add current selection to filter" option keeps those earlier values. It shows when you search in the filter dialog's search bar. The live docs describe this option with an image only, so this reference does not give a property name for it. Check the live sample for the setting.

### Customize the Excel Dialog with CSS

The Excel filter dialog has a context menu, a search box, and a checkbox list. To remove the context menu, add this CSS to your app. The live docs say these options can be removed through the grid's `className` attribute. The exact class name is not shown in the text this reference was checked against.

```css
.e-grid .e-excelfilter .e-contextmenu-wrapper {
  display: none;
}
```

### Hide Search or Sort

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: { type: 'Excel' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { 
      field: 'Status', 
      headerText: 'Status', 
      width: 100,
      filter: { hideSearchbox: true }  // Hide search box
    }
  ]
});

grid.appendTo('#grid');

// Hide sort options (CSS)
// .e-excel-ascending, .e-excel-descending { display: none; }
```

---

## 5. Advanced Filter (Query Builder)

The Advanced Filter opens a Query Builder dialog. Users build conditions with several fields and the `and` / `or` logic. It is a separate feature from the filter bar, Menu, and Excel types above.

### Enable Advanced Filter

Set `allowAdvancedFiltering: true`, add the `AdvancedFilter` toolbar item, and inject the `AdvancedFilter` module. The sample below is shortened: it omits the virtualization and load settings of the live sample.

```ts
import { Grid, Sort, Toolbar, AdvancedFilter } from '@syncfusion/ej2-grids';

Grid.Inject(Sort, Toolbar, AdvancedFilter);

const grid: Grid = new Grid({
  dataSource: ticketdata,
  allowSorting: true,
  height: 400,
  allowAdvancedFiltering: true,
  toolbar: ['AdvancedFilter'],    // Adds the Filter button to the toolbar
  columns: [
    { field: 'TicketID', headerText: 'Ticket ID', textAlign: 'Right', width: 120, isPrimaryKey: true },
    { field: 'Title', headerText: 'Title', width: 260 },
    { field: 'Priority', headerText: 'Priority', width: 130 },
    { field: 'Status', headerText: 'Status', width: 130 },
    { field: 'DueDate', headerText: 'Due Date', width: 140, format: 'yMd' }
  ]
});

grid.appendTo('#Grid');
```

### Initial Advanced Filter Rule

Set `advancedFilterSettings.queryBuilderSettings.rule` to apply a rule when the grid loads. The live sample shows only tickets with `Priority` equal to `High` and `Status` not equal to `Done`.

```ts
const initialAdvancedFilterRule = {
  condition: 'and',
  rules: [
    { field: 'Status', label: 'Status', type: 'string', operator: 'notequal', value: 'Done' },
    { field: 'Priority', label: 'Priority', type: 'string', operator: 'equal', value: 'High' }
  ]
};

const grid: Grid = new Grid({
  dataSource: ticketdata,
  advancedFilterSettings: {
    queryBuilderSettings: { rule: initialAdvancedFilterRule }
  },
  allowAdvancedFiltering: true,
  toolbar: ['AdvancedFilter']
  // columns as in the previous example
});
```

By default, hidden columns are not in the Query Builder. Set `advancedFilterSettings.includeHiddenColumns` to `true` to show them.

### Advanced Filter Events

| Event | When it fires | Cancel |
|-------|---------------|--------|
| `advancedFilterOpen` | The dialog opens. Gives access to the dialog and Query Builder instances. | — |
| `advancedFilterClose` | The dialog closes. | Set `cancel` to `true` to keep it open |
| `advancedFilterActionBegin` | Before a filter is applied or cleared. Includes the filter rule. | Set `cancel` to `true` to stop the operation |
| `advancedFilterActionComplete` | After a filter is applied or cleared. | Set `cancel` to `true` to keep the dialog open |

### Advanced Filter Methods

| Method | Purpose |
|--------|---------|
| `openAdvancedFilterDialog()` | Opens the dialog |
| `closeAdvancedFilterDialog()` | Closes the dialog |
| `applyAdvancedFilter(rule)` | Applies a rule to the grid |
| `clearAdvancedFilter()` | Clears the filter and restores the full data view |
| `getAdvancedFilter()` | Returns the current rule |
| `setAdvancedFilter(rule)` | Sets the rule as the current configuration in the Advanced Filter Query Builder |

```ts
grid.openAdvancedFilterDialog();
grid.applyAdvancedFilter(initialAdvancedFilterRule);
grid.clearAdvancedFilter();
```

---

## Initial Filters (All Types)

Set default filters programmatically:

```ts
const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  filterSettings: {
    type: 'Menu',
    columns: [
      { field: 'CustomerID', operator: 'startswith', value: 'A' },
      { field: 'Freight', operator: 'greaterthan', value: 50 }
    ]
  },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100 }
  ]
});

grid.appendTo('#grid');
```

---

## Programmatic Filter Methods

```ts
import { Grid, Filter } from '@syncfusion/ej2-grids';

Grid.Inject(Filter);

const grid = new Grid({
  dataSource: data,
  allowFiltering: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 120 }
  ]
});

grid.appendTo('#grid');

// Apply filter programmatically
grid.filterByColumn('CustomerID', 'startswith', 'A');

// Clear single column
grid.removeFilteredColsByField('CustomerID');

// Clear all
grid.clearFiltering();

// Get current filters
const current = grid.filterSettings.columns;
console.log(current);
```

---

## Comparison: FilterBar vs Menu vs Excel

| Feature | FilterBar | Menu | Excel |
|---------|-----------|------|-------|
| UI | Inline cells | Dialog | Checkbox list |
| Operators | Limited (=,!=,>,<,>=,<=,*,%) | Full set | All unique values |
| Custom templates | Yes (create/read/write) | Yes (filter.ui) | Yes (filter.itemTemplate) |
| Large data | Slow | Good | Excellent (+ scrolling) |
| Learning curve | Low | Medium | Low |
| Mobile friendly | Yes | Moderate | Good |
