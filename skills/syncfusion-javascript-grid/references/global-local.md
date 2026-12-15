---
name: global-local
description: 'Global and local configuration in Syncfusion Grid: localization (L10n), culture settings, number and date formats, and right-to-left (RTL).'
---

# Global and Local Configuration

## Table of Contents
- [When to Use This Reference](#when-to-use-this-reference)
- [Overview](#overview)
- [Global Settings](#global-settings)
  - [Grid-Level Configuration](#grid-level-configuration)
  - [Common Global Properties](#common-global-properties)
- [Local Column Configuration](#local-column-configuration)
  - [Column-Level Settings](#column-level-settings)
  - [Local Column Priority Settings](#local-column-priority-settings)
- [Configuration Precedence](#configuration-precedence)
  - [Precedence Order](#precedence-order)
  - [Configuration Examples](#configuration-examples)
  - [Override Global Settings Per Column](#override-global-settings-per-column)
- [Localization](#localization)
  - [Locale Property and Text Keys](#locale-property-and-text-keys)
  - [Load Translations for a Culture](#load-translations-for-a-culture)
  - [Switch Localization at Runtime](#switch-localization-at-runtime)
  - [Different Locales on Two Grids](#different-locales-on-two-grids)
- [Internationalization](#internationalization)
- [Right to Left (RTL)](#right-to-left-rtl)
- [Advanced Override Patterns](#advanced-override-patterns)
  - [Dynamic Global Configuration](#dynamic-global-configuration)
  - [Conditional Column Configuration](#conditional-column-configuration)
  - [Environment-Based Configuration](#environment-based-configuration)
  - [Theme-Based Configuration](#theme-based-configuration)
- [Best Practices](#best-practices)
  - [Configuration Checklist](#configuration-checklist)
  - [Configuration Template](#configuration-template)
  - [Configuration Composition](#configuration-composition)

## When to Use This Reference

- Translate grid text such as toolbar labels, pager text, and filter labels
- Format numbers, dates, and currency for a culture
- Switch language or culture at runtime
- Use different languages on two grids on one page
- Turn on right-to-left layout for Arabic or other RTL languages

## Overview

The Grid supports globalization. Globalization covers two parts:

- **Localization** changes the static text in the grid, such as "No records to display".
- **Internationalization** formats numbers, dates, and currency for a culture.

Set the `locale` property on the grid, and load the translation object with `L10n.load`.

Grid settings can be set on the grid as a whole (global) or on each column (local). The sections below cover both.

## Global Settings

### Grid-Level Configuration

Global settings apply to all columns:

```ts
import { Grid, Page, Sort, Filter, Group } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Sort, Filter, Group);

const data = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 }
];

const globalConfig = {
  allowSorting: true,
  allowFiltering: true,
  allowGrouping: true,
  allowSelection: true,
  allowPaging: true,
  pageSettings: { pageSize: 12 },
  height: '500px',
  width: '100%'
};

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100 }
  ],
  ...globalConfig
});

grid.appendTo('#grid');
```

### Common Global Properties

```ts
const globalSettings = {
  // Selection settings
  allowSelection: true,
  selectionSettings: { type: 'Multiple', mode: 'Row' },

  // Sorting settings
  allowSorting: true,
  allowMultiSorting: true,
  sortSettings: { columns: [] },

  // Filtering settings
  allowFiltering: true,
  filterSettings: { type: 'FilterBar' },

  // Grouping settings
  allowGrouping: true,
  groupSettings: { showDropArea: true },

  // Paging
  allowPaging: true,
  pageSettings: { pageSize: 12, pageCount: 5 },

  // Display
  height: '500px',
  width: '100%',
  rowHeight: 36,

  // Features
  allowExcelExport: true,
  allowPdfExport: true,
  enableVirtualization: true
};

const grid = new Grid({
  dataSource: data,
  columns: [...],
  ...globalSettings
});

grid.appendTo('#grid');
```

## Local Column Configuration

### Column-Level Settings

Settings specific to individual columns:

```ts
const grid = new Grid({
  dataSource: data,
  columns: [
    {
      // Column 1: Sortable, not filterable
      field: 'OrderID',
      headerText: 'Order ID',
      width: 100,
      allowSorting: true,
      allowFiltering: false,
      allowGrouping: false
    },
    {
      // Column 2: Filterable, not sortable
      field: 'CustomerID',
      headerText: 'Customer',
      width: 120,
      allowSorting: false,
      allowFiltering: true,
      allowGrouping: true
    },
    {
      // Column 3: Frozen, not editable
      field: 'OrderDate',
      headerText: 'Order Date',
      width: 130,
      type: 'date',
      isFrozen: true,
      allowEditing: false
    }
  ]
});

grid.appendTo('#grid');
```

### Local Column Priority Settings

```ts
const columns = [
  {
    field: 'Freight',
    headerText: 'Freight',
    width: 100,
    format: 'C2',
    textAlign: 'Right',
    allowSorting: true,
    allowFiltering: true,
    allowEditing: true,
    allowGrouping: true,
    displayAsCheckBox: false,
    visible: true
  }
];

const grid = new Grid({
  dataSource: data,
  columns: columns,
  allowSorting: true,
  allowFiltering: true
});

grid.appendTo('#grid');
```

## Configuration Precedence

### Precedence Order

Local (Column) > Global (Grid) > Defaults. Not verified against the live docs.

The live column docs describe `allowSorting`, `allowFiltering`, and `allowGrouping` as per-column switches. Setting one of them to `false` turns that feature off for the column. By default, all columns are sortable, filterable, and groupable.

```ts
const grid = new Grid({
  dataSource: data,
  // Global setting: All columns sorting enabled
  allowSorting: true,
  columns: [
    {
      // Uses global sorting: true
      field: 'OrderID',
      headerText: 'Order ID'
    },
    {
      // Overrides global with local sorting: false
      field: 'CustomerID',
      headerText: 'Customer',
      allowSorting: false
    },
    {
      // Uses global sorting: true
      field: 'Freight',
      headerText: 'Freight'
    }
  ]
});

grid.appendTo('#grid');
```

### Configuration Examples

```ts
const grid = new Grid({
  dataSource: data,
  // Global settings
  allowSorting: true,
  allowFiltering: true,
  allowGrouping: true,
  allowSelection: true,
  selectionSettings: { type: 'Multiple', mode: 'Row' },
  pageSettings: { pageSize: 20 },
  height: '500px',
  columns: [
    {
      // Inherits all global settings
      field: 'OrderID',
      headerText: 'Order ID',
      width: 100
    },
    {
      // Local: Sorting disabled, but filtering/grouping enabled (global)
      field: 'CustomerID',
      headerText: 'Customer',
      width: 120,
      allowSorting: false
    },
    {
      // Local: Custom format, frozen
      field: 'Freight',
      headerText: 'Freight',
      width: 100,
      format: 'C2',
      isFrozen: true,
      allowGrouping: false
    },
    {
      // Local: Read-only, not editable
      field: 'OrderDate',
      headerText: 'Order Date',
      type: 'date',
      allowEditing: false,
      allowFiltering: false
    }
  ]
});

grid.appendTo('#grid');
```

### Override Global Settings Per Column

```ts
const columnFields = ['OrderID', 'CustomerID', 'Freight', 'OrderDate'];

const columns = columnFields.map(field => ({
  field: field,
  headerText: field,
  allowSorting: field !== 'InternalNotes',
  allowFiltering: field !== 'InternalID',
  allowGrouping: field !== 'CreatedDate'
}));

const grid = new Grid({
  dataSource: data,
  columns: columns
});

grid.appendTo('#grid');
```

## Localization

### Locale Property and Text Keys

Set the grid `locale` property to a culture name, such as `'de-DE'` or `'fr-FR'`. The default is `'en-US'`.

The Grid uses text keys for each piece of text. Some examples:

| Area | Key | Default text |
|---|---|---|
| Data rendering | `EmptyRecord` | No records to display |
| Editing | `ConfirmDelete` | Are you sure you want to Delete Record? |
| Grouping | `GroupDropArea` | Drag a column header here to group its column |
| Filtering | `StartsWith` | Starts With |
| Filtering | `ClearFilter` | Clear Filter |
| Pager | `Pages` | Pages |

The live docs list the full set of keys for each area (data rendering, columns, column chooser, editing, grouping, filtering, and pager).

### Load Translations for a Culture

Use `L10n.load` to add a translation object. Then set `locale` on the grid.

Shortened from the live German sample. The sample loads the translation object from a `locale.json` file:

```ts
import { L10n } from '@syncfusion/ej2-base';
import { Grid, Group, Page } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';
import deDELocalization from './locale.json';

Grid.Inject(Group, Page);
L10n.load(deDELocalization);

let grid: Grid = new Grid({
    dataSource: data,
    locale: 'de-DE',
    allowGrouping: true,
    allowPaging: true,
    pageSettings: { pageSize: 6 },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 120 }
    ]
});
grid.appendTo('#Grid');
```

The translation object uses this shape. The key names must match the text keys in the table above:

```ts
L10n.load({
    'de-DE': {
        grid: {
            EmptyRecord: 'Keine Datensätze anzeigen'
        }
    }
});
```

The French sample follows the same pattern with `locale: 'fr-FR'` and `frFRLocalization`.

### Switch Localization at Runtime

Use `setCulture` to change the culture. Use `setCurrencyCode` to change the currency. Load the CLDR data first with `loadCldr`.

Shortened from the live sample:

```ts
import { L10n, loadCldr, setCulture, setCurrencyCode } from '@syncfusion/ej2-base';
import { Grid, Page } from '@syncfusion/ej2-grids';
import { Button } from '@syncfusion/ej2-buttons';
import { data } from './datasource.ts';
import cagregorian from './ca-gregorian.json';
import currencies from './currencies.json';
import numbers from './numbers.json';
import timeZoneNames from './timeZoneNames.json';
import numberingSystems from './numberingSystems.json';
import frFRLocalization from './locale.json';

Grid.Inject(Page);
L10n.load(frFRLocalization);
loadCldr(cagregorian, currencies, numbers, timeZoneNames, numberingSystems);

let grid: Grid = new Grid({
    dataSource: data,
    allowPaging: true,
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
        { field: 'Freight', headerText: 'Freight', format: 'C2', width: 90 },
        { field: 'ShipCountry', headerText: 'Ship Country', width: 100 }
    ],
    height: 220
});
grid.appendTo('#Grid');

let frButton: Button = new Button({ cssClass: 'e-outline' }, '#frButton');
(document.getElementById('frButton') as HTMLElement).onclick = () => {
    setCulture('fr-FR');
    setCurrencyCode('EUR');
};

let enButton: Button = new Button({ cssClass: 'e-outline' }, '#enButton');
(document.getElementById('enButton') as HTMLElement).onclick = () => {
    setCulture('en-US');
    setCurrencyCode('USD');
};
```

### Different Locales on Two Grids

Two grids on one page can use different locales. Load the translation object once. Then set `locale` on each grid.

Shortened from the live sample. The sample loads the French file from a CDN with `Fetch`, then renders both grids:

```ts
import { Fetch, L10n } from '@syncfusion/ej2-base';
import { Grid, Page } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';

Grid.Inject(Page);

let frGrid: Grid = new Grid({
    dataSource: data,
    locale: 'fr-FR',
    allowPaging: true,
    columns: [
        { field: 'OrderID', headerText: 'Order ID', width: 100, textAlign: 'Right' },
        { field: 'CustomerID', headerText: 'Customer ID', width: 120 }
    ]
});

let enGrid: Grid = new Grid({
    dataSource: data,
    locale: 'en-US',
    allowPaging: true,
    columns: [
        { field: 'OrderID', headerText: 'Order ID', width: 100, textAlign: 'Right' },
        { field: 'CustomerID', headerText: 'Customer ID', width: 120 }
    ]
});

// Replace the URL with the versioned French locale file from the live sample.
new Fetch('<french-locale-json-url>', 'GET')
    .send()
    .then((frFRLocalization: any) => {
        L10n.load({ 'fr-FR': frFRLocalization.fr });
        frGrid.appendTo('#frGrid');
        enGrid.appendTo('#enGrid');
    })
    .catch((error: any) => {
        console.error('fr locale error! => ', error);
    });
```

The URL is a placeholder. Copy the exact versioned URL from the live sample.

## Internationalization

Internationalization formats number, date, and time values for a culture. Set the format on the column with `format`. Load the culture data with `loadCldr` before you render the grid.

Shortened from the live German sample:

```ts
import { loadCldr, L10n, setCulture, setCurrencyCode } from '@syncfusion/ej2-base';
import { Grid, Group, Page } from '@syncfusion/ej2-grids';
import { data } from './datasource.ts';
import deDELocalization from './locale.json';
import * as currencies from './currencies.json';
import * as cagregorian from './ca-gregorian.json';
import * as numbers from './numbers.json';
import * as timeZoneNames from './timeZoneNames.json';
import * as numberingSystems from './numberingSystems.json';

L10n.load(deDELocalization);
Grid.Inject(Group, Page);
loadCldr(currencies, cagregorian, numbers, timeZoneNames, numberingSystems);

let formatOptions = { format: 'C2', useGrouping: false, minimumSignificantDigits: 1, maximumSignificantDigits: 3 };

let grid: Grid = new Grid({
    dataSource: data,
    locale: 'de-DE',
    allowPaging: true,
    columns: [
        { field: 'OrderID', headerText: 'Order ID', width: 120 },
        { field: 'Freight', headerText: 'Freight', format: formatOptions, width: 80 }
    ]
});
grid.appendTo('#Grid');
```

The `Freight` column uses number format options. The default locale is `en-US`. To use another culture, set `locale` on the grid.

## Right to Left (RTL)

Set `enableRtl: true` to flip the text direction and layout for right-to-left languages, such as Arabic.

Shortened from the live Arabic (`ar-AE`) sample. A toggle switch turns RTL on and off:

```ts
import { L10n } from '@syncfusion/ej2-base';
import { Grid, Page, Sort, Reorder, Filter, Group, Edit, Toolbar, ColumnMenu, ColumnChooser } from '@syncfusion/ej2-grids';
import { Switch, ChangeEventArgs } from '@syncfusion/ej2-buttons';
import { data } from './datasource.ts';
import arAELocalization from './locale.json';

L10n.load(arAELocalization);
Grid.Inject(Page, Sort, Reorder, Filter, Group, Edit, Toolbar, ColumnMenu, ColumnChooser);

let grid: Grid = new Grid({
    dataSource: data,
    enableRtl: true,
    locale: 'ar-AE',
    toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
    allowPaging: true,
    pageSettings: { pageSize: 7 },
    showColumnMenu: true,
    showColumnChooser: true,
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', isPrimaryKey: true, width: 90 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
        { field: 'ShipCity', headerText: 'Ship City', width: 100 },
        { field: 'ShipName', headerText: 'Ship Name', width: 120 }
    ]
});
grid.appendTo('#Grid');

let switchObj: Switch = new Switch({
    change: onSwitchChange
});
switchObj.appendTo('#switch');

function onSwitchChange(args: ChangeEventArgs) {
    grid.enableRtl = !args.checked;
}
```

Note: in this sample, the switch turns RTL off when it is checked. Set `enableRtl` to match the layout you want.

## Advanced Override Patterns

### Dynamic Global Configuration

```ts
import { Grid, Page, Sort, Filter, Group } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Sort, Filter, Group);

const data = [...];
let gridInstance: Grid;

const config = {
  allowSorting: true,
  allowFiltering: true,
  allowGrouping: false,
  pageSize: 20
};

// Create grid with initial config
const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowSorting: config.allowSorting,
  allowFiltering: config.allowFiltering,
  allowGrouping: config.allowGrouping,
  pageSettings: { pageSize: config.pageSize }
});

grid.appendTo('#grid');
gridInstance = grid;

// Dynamically update global settings
function toggleSorting() {
  config.allowSorting = !config.allowSorting;
  gridInstance.allowSorting = config.allowSorting;
}

document.getElementById('toggleSort').addEventListener('click', toggleSorting);
document.getElementById('toggleFilter').addEventListener('click', () => {
  config.allowFiltering = !config.allowFiltering;
  gridInstance.allowFiltering = config.allowFiltering;
});
```

### Conditional Column Configuration

```ts
import { Grid, Page, Sort, Filter, Group, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Sort, Filter, Group, Edit);

const data = [...];
let userRole = 'viewer'; // 'viewer', 'editor', 'admin'

function getColumnConfig(field: string, role: string) {
  const baseConfig = {
    field: field,
    headerText: field,
    width: 100
  };

  switch(role) {
    case 'viewer':
      return { 
        ...baseConfig, 
        allowEditing: false, 
        allowFiltering: true 
      };
    case 'editor':
      return { 
        ...baseConfig, 
        allowEditing: true, 
        allowFiltering: true, 
        allowSorting: true 
      };
    case 'admin':
      return { 
        ...baseConfig, 
        allowEditing: true, 
        allowFiltering: true, 
        allowSorting: true, 
        allowGrouping: true 
      };
    default:
      return baseConfig;
  }
}

const columnFields = ['OrderID', 'CustomerID', 'Freight'];

const columns = columnFields.map(field => 
  getColumnConfig(field, userRole)
);

const grid = new Grid({
  dataSource: data,
  columns: columns
});

grid.appendTo('#grid');

// Change role and recreate columns
function changeRole(newRole: string) {
  userRole = newRole;
  grid.columns = columnFields.map(field => 
    getColumnConfig(field, userRole)
  );
}
```

### Environment-Based Configuration

```ts
// config.ts
export const gridConfig = {
  development: {
    allowSorting: true,
    allowFiltering: true,
    allowGrouping: true,
    enableVirtualization: false,
    pageSettings: { pageSize: 10 }
  },
  production: {
    allowSorting: true,
    allowFiltering: false,
    allowGrouping: false,
    enableVirtualization: true,
    pageSettings: { pageSize: 50 }
  }
};

export const getGridConfig = () => {
  const env = (process.env.NODE_ENV || 'production') as 'development' | 'production';
  return gridConfig[env];
};

// app.ts
import { Grid } from '@syncfusion/ej2-grids';
import { getGridConfig } from './config';

const config = getGridConfig();

const grid = new Grid({
  dataSource: data,
  columns: [...],
  ...config
});

grid.appendTo('#grid');
```

### Theme-Based Configuration

```ts
import { Grid } from '@syncfusion/ej2-grids';

let theme = 'light';
let gridInstance: Grid;

const themeConfig = {
  light: {
    height: '500px',
    rowHeight: 36
  },
  dark: {
    height: '500px',
    rowHeight: 36
  }
};

const grid = new Grid({
  dataSource: data,
  columns: [...],
  ...themeConfig['light']
});

grid.appendTo('#grid');
gridInstance = grid;

// Switch theme
function switchTheme(newTheme: 'light' | 'dark') {
  theme = newTheme;
  gridInstance.height = themeConfig[newTheme].height;
  
  // Update CSS class
  const gridElement = document.getElementById('grid');
  gridElement?.classList.toggle('dark-theme', theme === 'dark');
  gridElement?.classList.toggle('light-theme', theme === 'light');
}
```

## Best Practices

### Configuration Checklist

1. **Define Global Defaults** - Set common behavior at grid level
2. **Override Selectively** - Use local config only when needed
3. **Document Precedence** - Document which settings override others
4. **Constants for Configs** - Store repeated configs as constants
5. **Lazy Load Complex Configs** - Load heavy configs on demand
6. **Test Precedence** - Verify local settings override globals
7. **Version Control** - Track config changes in git

### Configuration Template

```ts
const defaultGridConfig = {
  // Layout
  height: '600px',
  width: '100%',
  rowHeight: 36,

  // Features
  allowPaging: true,
  allowSorting: true,
  allowFiltering: true,
  allowGrouping: true,
  allowSelection: true,
  allowExcelExport: true,
  allowPdfExport: true,

  // Settings
  pageSettings: { pageSize: 20, pageCount: 5 },
  sortSettings: { columns: [] },
  filterSettings: { type: 'FilterBar' },
  selectionSettings: { type: 'Multiple', mode: 'Row' },

  // Performance
  enableVirtualization: false,
  enableInfiniteScrolling: false
};

export function createGridConfig(overrides: any = {}) {
  return {
    ...defaultGridConfig,
    ...overrides
  };
}

// Usage
const grid = new Grid({
  dataSource: data,
  columns: [...],
  ...createGridConfig({ height: '700px', pageSettings: { pageSize: 50 } })
});

grid.appendTo('#grid');
```

### Configuration Composition

```ts
// base-config.ts
export const baseGridConfig = {
  allowPaging: true,
  pageSettings: { pageSize: 20 },
  height: '500px'
};

// feature-configs.ts
export const sortingConfig = {
  allowSorting: true,
  allowMultiSorting: true
};

export const filteringConfig = {
  allowFiltering: true,
  filterSettings: { type: 'FilterBar' }
};

// app.ts
import { Grid } from '@syncfusion/ej2-grids';
import { baseGridConfig, sortingConfig, filteringConfig } from './configs';

const grid = new Grid({
  dataSource: data,
  columns: [...],
  ...baseGridConfig,
  ...sortingConfig,
  ...filteringConfig
});

grid.appendTo('#grid');
```

## See Also

- Internationalization
- Localization
