# Getting Started with Syncfusion JavaScript Grid

## Table of Contents
- [Installation](#installation)
- [Setup for Local Development](#setup-for-local-development)
- [Adding Syncfusion Grid Packages](#adding-syncfusion-grid-packages)
- [CSS References](#css-references)
- [Basic Grid Setup](#basic-grid-setup)
- [Module Injection](#module-injection)
- [First Grid Example](#first-grid-example)
- [Registering Syncfusion License](#registering-syncfusion-license)
- [Troubleshooting](#troubleshooting)
- [See Also](#see-also)

## When to Use This Reference

- Set up grid component for the first time
- Install required packages and dependencies
- Configure development environment and build tools
- Create basic grid implementation with sample data
- Understand module injection and CSS requirements

## Installation

The Syncfusion EJ2 Grid is available through the npm package registry.

### Prerequisites

- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/en/) v14.15.0 or higher (includes npm)
- [Visual Studio Code](https://code.visualstudio.com/) (or any code editor)

### Install via npm

```bash
npm install @syncfusion/ej2-grids --save
```

The `--save` flag adds the package to your project's `package.json` dependencies.

### Verify Installation

After installation, verify that the package is included in your `package.json`:

```json
{
  "dependencies": {
    "@syncfusion/ej2-grids": "latest"
  }
}
```

## Setup for Local Development

### Using the Essential JS 2 Quickstart Seed (Webpack)

The [ej2-quickstart-webpack](https://github.com/SyncfusionExamples/ej2-quickstart-webpack) seed is preconfigured with Essential JS 2 and webpack.

```bash
git clone https://github.com/SyncfusionExamples/ej2-quickstart-webpack
cd ej2-quickstart-webpack
npm install
npm start
```

### Using Vite (Recommended)

Vite provides faster development environments with smaller bundle sizes compared to traditional tools.

```bash
npm create vite@latest my-grid-app -- --template vanilla-ts
cd my-grid-app
npm run dev
```

### Using TypeScript with npm

For traditional TypeScript project setup:

```bash
mkdir my-grid-app
cd my-grid-app
npm init -y
npm install typescript ts-node @types/node --save-dev
npm install @syncfusion/ej2-grids
```

### Using Webpack

For Webpack-based TypeScript projects:

```bash
npm install webpack webpack-cli webpack-dev-server typescript ts-loader --save-dev
npm install @syncfusion/ej2-grids
```

## Adding Syncfusion Grid Packages

Install the grid package along with required dependencies:

```bash
npm install @syncfusion/ej2-grids @syncfusion/ej2-base --save
```

## CSS References

> **CSS Quick Reference:** Always import **all** required Syncfusion CSS files in your main CSS file or HTML. Each feature depends on a specific package's CSS:
> - **Pager** (page number buttons, navigation) → `@syncfusion/ej2-grids/styles/material3.css` — **missing this is the most common cause of unstyled pagers**
> - **Toolbar** → `@syncfusion/ej2-navigations/styles/material3.css`
> - **Filter/Edit inputs** → `@syncfusion/ej2-inputs/styles/material3.css`
> - **Dialog editing, filter menus** → `@syncfusion/ej2-popups/styles/material3.css`

The Grid component requires CSS files for styling. Add the following imports to your main CSS file or HTML file:

### Material 3 Theme (Default)

```css
@import '../node_modules/@syncfusion/ej2-base/styles/material3.css';  
@import '../node_modules/@syncfusion/ej2-buttons/styles/material3.css';  
@import '../node_modules/@syncfusion/ej2-calendars/styles/material3.css';  
@import '../node_modules/@syncfusion/ej2-dropdowns/styles/material3.css';  
@import '../node_modules/@syncfusion/ej2-inputs/styles/material3.css';  
@import '../node_modules/@syncfusion/ej2-navigations/styles/material3.css';
@import '../node_modules/@syncfusion/ej2-popups/styles/material3.css';
@import '../node_modules/@syncfusion/ej2-splitbuttons/styles/material3.css';
@import '../node_modules/@syncfusion/ej2-notifications/styles/material3.css';
@import '../node_modules/@syncfusion/ej2-grids/styles/material3.css';
```

Or link CSS in your HTML:

```html
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-base/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-buttons/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-calendars/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-dropdowns/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-inputs/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-navigations/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-popups/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-splitbuttons/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-notifications/styles/material3.css" />
<link rel="stylesheet" href="node_modules/@syncfusion/ej2-grids/styles/material3.css" />
```

### Material 3 Theme Package (Alternative)

Themes can also come from the npm theme package, which replaces the per-package imports above:

```bash
npm install @syncfusion/ej2-material3-theme --save
```

```css
@import "../../node_modules/@syncfusion/ej2-material3-theme/grids/grid/index.css";
```

See the [Themes documentation](https://ej2.syncfusion.com/documentation/appearance/theme) for other themes.

### Other Available Themes

- Bootstrap: `bootstrap.css`
- Fabric: `fabric.css`
- Bootstrap 5: `bootstrap5.css`
- Material: `material.css`
- Tailwind CSS: `tailwind.css`

## Basic Grid Setup

### Minimal Grid Component

```ts
import { Grid } from '@syncfusion/ej2-grids';

const data = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 },
  { OrderID: 10250, CustomerID: 'HANAR', Freight: 65.83 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#grid');
```

### HTML Container

Create an HTML element to hold the grid:

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="node_modules/@syncfusion/ej2-grids/styles/material3.css" />
</head>
<body>
  <div id="grid"></div>
  <!-- Load the bundled output of app.ts (webpack/Vite), not the .ts file -->
  <script src="app.js"></script>
</body>
</html>
```

## Module Injection

JavaScript Grid features are modular and require injection to enable them. This reduces bundle size by loading only needed features.

### Inject Services

```ts
import { Grid, Page, Sort, Filter, Group } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Sort, Filter, Group);

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 }
  ],
  allowPaging: true,
  allowSorting: true,
  allowFiltering: true
});

grid.appendTo('#grid');
```

### Common Modules

| Module | Purpose | Import |
|--------|---------|--------|
| `Page` | Enable paging | `import { Page } from '@syncfusion/ej2-grids'` |
| `Sort` | Enable sorting | `import { Sort } from '@syncfusion/ej2-grids'` |
| `Filter` | Enable filtering | `import { Filter } from '@syncfusion/ej2-grids'` |
| `Group` | Enable grouping | `import { Group } from '@syncfusion/ej2-grids'` |
| `Edit` | Enable editing | `import { Edit } from '@syncfusion/ej2-grids'` |
| `Aggregate` | Enable aggregates | `import { Aggregate } from '@syncfusion/ej2-grids'` |
| `ExcelExport` | Enable Excel export | `import { ExcelExport } from '@syncfusion/ej2-grids'` |
| `PdfExport` | Enable PDF export | `import { PdfExport } from '@syncfusion/ej2-grids'` |
| `VirtualScroll` | Virtual scrolling | `import { VirtualScroll } from '@syncfusion/ej2-grids'` |

## First Grid Example

```ts
import { Grid, Page, Sort, Filter, Toolbar, Edit } from '@syncfusion/ej2-grids';

Grid.Inject(Page, Sort, Filter, Toolbar, Edit);

const data = [
  {
    OrderID: 10248,
    CustomerID: 'VINET',
    EmployeeID: 5,
    OrderDate: new Date(1996, 6, 4),
    Freight: 32.38,
    ShipCountry: 'France'
  },
  {
    OrderID: 10249,
    CustomerID: 'TOMSP',
    EmployeeID: 6,
    OrderDate: new Date(1996, 6, 5),
    Freight: 11.61,
    ShipCountry: 'Germany'
  },
  {
    OrderID: 10250,
    CustomerID: 'HANAR',
    EmployeeID: 4,
    OrderDate: new Date(1996, 6, 8),
    Freight: 65.83,
    ShipCountry: 'Brazil'
  }
];

const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  allowSorting: true,
  allowFiltering: true,
  pageSettings: { pageSize: 10 },
  editSettings: { allowAdding: true, allowEditing: true, allowDeleting: true },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, textAlign: 'Right', isPrimaryKey: true },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130, type: 'date', format: 'yMd' },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2', textAlign: 'Right' },
    { field: 'ShipCountry', headerText: 'Ship Country', width: 150 }
  ]
});

grid.appendTo('#grid');
```
## Registering Syncfusion License

The Grid requires a valid license key. Register it before initializing any Syncfusion control to avoid the trial warning. See [Syncfusion licensing](https://ej2.syncfusion.com/documentation/licensing/overview) and [Registering a license key](https://ej2.syncfusion.com/documentation/licensing/license-key-registration#register-syncfusion-license-key-in-the-project).

## Troubleshooting

- **Grid styles are not applied:** Confirm the theme CSS (or the theme package) is installed and imported in your main CSS file.
- **Trial license warning message:** Register your license key before creating any Syncfusion control.

## See Also

- [DataGrid Feature Modules](https://ej2.syncfusion.com/documentation/grid/module)
- [How to open PDF document on button click inside a DataGrid](https://support.syncfusion.com/kb/article/10246/how-to-open-pdf-document-on-button-click-inside-a-grid)
