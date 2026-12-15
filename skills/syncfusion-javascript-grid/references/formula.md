# Formula in Syncfusion TypeScript Grid

Formula cells give spreadsheet-like calculations inside grid cells. Results update when the data they depend on changes.

## Table of Contents

- [When to Use This Reference](#when-to-use-this-reference)
- [Enable Formula](#enable-formula)
- [Formula Settings](#formula-settings)
- [Formula Syntax](#formula-syntax)
- [Custom Formula Functions](#custom-formula-functions)
- [Formula Editor](#formula-editor)
- [Formula Reference](#formula-reference)
- [Common Pitfalls](#common-pitfalls)

## When to Use This Reference

Use this file when you need to:

- Compute column values from other cells (for example, price × quantity).
- Use built-in functions such as `SUM`, `IF` or `PRODUCT` in grid cells.
- Register your own formula functions.
- Control how users edit formula cells.
- Look up operators, functions and error codes.

## Enable Formula

Set `allowFormula` on each column that holds formulas. The data source must contain the formula text for that column. Inject the `Formula` module. Add `Edit` to allow editing.

Data source with formulas:

```ts
let productData: Object[] = [
  {
    Id: 1, Product: "Chai", Category: "Beverages", Price: 45.25, Quantity: 4,
    GrossAmount: '=REF(COLUMN("Price"),ROW(1))*REF(COLUMN("Quantity"),ROW(1))',
    TaxAmount: '=REF(COLUMN("GrossAmount"),ROW(1))*0.7',
    TotalAmount: '=REF(COLUMN("GrossAmount"),ROW(1))+REF(COLUMN("TaxAmount"),ROW(1))'
  },
  {
    Id: 2, Product: "Chang", Category: "Beverages", Price: 22.75, Quantity: 6,
    GrossAmount: '=REF(COLUMN("Price"),ROW(2))*REF(COLUMN("Quantity"),ROW(2))',
    TaxAmount: '=REF(COLUMN("GrossAmount"),ROW(2))*0.7',
    TotalAmount: '=REF(COLUMN("GrossAmount"),ROW(2))+REF(COLUMN("TaxAmount"),ROW(2))'
  }
];
```

Grid:

```ts
import { Grid, Formula, Edit } from '@syncfusion/ej2-grids';
import { productData } from './datasource.ts';

Grid.Inject(Formula, Edit);

let grid: Grid = new Grid({
    dataSource: productData,
    editSettings: { allowEditing: true, mode: 'Cell' },
    enableAutoFill: true,
    selectionSettings: { mode: 'Cell', cellSelectionMode: 'Box', type: 'Multiple' },
    columns: [
        { field: 'Id', isPrimaryKey: true, headerText: 'ID', width: 100, validationRules: { required: true } },
        { field: 'Product', headerText: 'Product Name', width: 180, validationRules: { required: true } },
        { field: 'Quantity', headerText: 'Quantity', width: 120, textAlign: 'Right' },
        { field: 'Price', headerText: 'Price Per Unit', width: 140, textAlign: 'Right', editType: 'numericedit', format: 'C2' },
        { field: 'GrossAmount', headerText: 'Gross Amount', width: 150, allowFormula: true, format: 'C2' },
        { field: 'TaxAmount', headerText: 'Tax Amount', width: 130, textAlign: 'Right', allowFormula: true, format: 'C2' },
        { field: 'TotalAmount', headerText: 'Total Amount', width: 150, textAlign: 'Right', allowFormula: true, format: 'C2' }
    ],
    height: 272
});
grid.appendTo('#Grid');
```

Minimal HTML host:

```html
<div id='container'>
    <div id='Grid'></div>
</div>
```

## Formula Settings

Use `formulaSettings` on the Grid.

| Option | Description |
| --- | --- |
| `allowBuiltInFunctions` | `true` enables built-in functions (`SUM`, `AVERAGE`, `MIN`, `MAX`, `IF`, `CONCAT`, `LEN`). `false` disables the built-in library. Only operators, references and registered custom functions then work. |
| `calculationMode` | `Automatic` or `Manual`. |
| `customFunctions` | Registers custom formula functions. |

- `Automatic`: dependent formula cells recalculate as soon as a referenced value changes.
- `Manual`: call `refreshFormulas()` after you update the data.

## Formula Syntax

Formulas are text that start with `=`. They can contain references, functions, operators and constants.

- Constants: numbers (`3.14`, `-7`), text (`"High"`), logical values (`TRUE`, `FALSE`).
- Normal operator precedence applies. Use parentheses to change the order.

### Cell references

A reference is a column label plus a row number, such as `A1`, `C3`, `AA10`, `AB20`.

Use `$` to make a reference absolute:

- `=$A$1` locks column and row.
- `=A$1` locks the row only.
- `=$A1` locks the column only.

```ts
=B2+C2
=C2*D2
=IF(C2>100, "High", "Low")
```

```ts
=$B$2+$C$2
=$A$1*10
```

### Cell ranges

A range is the top-left and bottom-right cells joined by `:`. `A1:B2` includes both boundary cells.

```ts
=SUM(B2:B10)
=AVERAGE(C2:C10)
=MAX(D2:D25)
```

### Built-in functions

Common functions: `SUM`, `PRODUCT`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `CONCAT`. Arguments can be cell references, ranges or constants. The docs example uses `PRODUCT` on price and quantity in a formula column. It uses the same grid setup as [Enable Formula](#enable-formula).

## Custom Formula Functions

Register functions in `formulaSettings.customFunctions`. Each key is a unique function name. The name in the formula must match the key. If you register `CUSTOMSUM`, write `=CUSTOMSUM(B2:B10)`.

| Property | Type | Description |
| --- | --- | --- |
| `formulaSettings.customFunctions` | `Object` | Custom formulas available in the Grid. |
| `formulaSettings.customFunctions.<FunctionName>` | `Object` | A custom formula under a unique name. |
| `formulaSettings.customFunctions.<FunctionName>.func` | `Function` | Runs when the formula is calculated. Gets the evaluated argument values and returns the result. |

```ts
formulaSettings: {
  customFunctions: {
    CUSTOMSUM: {
      func: ({ values }) => values.reduce((total, value) => total + Number(value || 0), 0)
    }
  }
};
```

The full sample on the docs page registers the function directly as a callback. It reads `params.values`, which includes values expanded from ranges:

```ts
import { Grid, Formula, Edit } from '@syncfusion/ej2-grids';
import { productData } from './datasource.ts';

Grid.Inject(Formula, Edit);

let grid: Grid = new Grid({
    dataSource: productData,
    editSettings: { allowEditing: true, mode: 'Cell' },
    enableAutoFill: true,
    selectionSettings: { mode: 'Cell', cellSelectionMode: 'Box', type: 'Multiple' },
    formulaSettings: {
        customFunctions: {
            CUSTOMSUM: (params: any) => {
                let total = 0;
                for (const value of params.values) {
                    total += value;
                }
                return total;
            }
        }
    },
    columns: [
        { field: 'Id', isPrimaryKey: true, headerText: 'ID', width: 100, validationRules: { required: true } },
        { field: 'Product', headerText: 'Product Name', width: 180, validationRules: { required: true } },
        { field: 'Quantity', headerText: 'Quantity', width: 120, textAlign: 'Right' },
        { field: 'Price', headerText: 'Price Per Unit', width: 140, textAlign: 'Right', editType: 'numericedit', format: 'C2' },
        { field: 'GrossAmount', headerText: 'Gross Amount', width: 150, allowFormula: true, format: 'C2' },
        { field: 'TaxAmount', headerText: 'Tax Amount', width: 130, textAlign: 'Right', allowFormula: true, format: 'C2' },
        { field: 'TotalAmount', headerText: 'Total Amount', width: 150, textAlign: 'Right', allowFormula: true, format: 'C2' }
    ],
    height: 272
});
grid.appendTo('#Grid');
```

### Add and remove formulas at runtime

| Method | Description |
| --- | --- |
| `addFormula(name, handler)` | Adds a custom formula. `name` must match the name used in formulas. `handler` holds the logic. |
| `removeFormula(name)` | Removes a registered formula from the Grid instance. |
| `refreshFormulas()` | Recalculates formulas. Use it in `Manual` calculation mode after data changes. |

```ts
const discountedTotal = ({ values }) => {
  const [price, quantity, discount] = values;
  return Number(price || 0) * Number(quantity || 0) * (1 - Number(discount || 0));
};

grid.addFormula('DISCOUNTEDTOTAL', discountedTotal);

grid.removeFormula('DISCOUNTEDTOTAL');
```

Use `removeFormula` to drop formulas you no longer need or to avoid naming conflicts.

## Formula Editor

The default editor works on formula columns. Opening a formula cell shows the expression in column-letter and row-number form, such as `=D1*E1`. After editing, the calculated value shows.

To enable it:

1. Inject the `Edit` module.
2. Set `editSettings.allowEditing` to `true`.
3. Set `allowFormula: true` on the columns.

While editing:

- Cells and ranges used by the formula are highlighted.
- Selecting another cell inserts or updates a reference in the expression.
- Highlights are removed when editing ends.

### Prevent editing a formula column

Set `allowEditing: false` on the column. It still calculates and shows results. Users cannot edit the formula from the UI.

```ts
{ field: 'GrossAmount', headerText: 'Gross Amount', width: 150, allowFormula: true, format: 'C2', allowEditing: false },
```

## Formula Reference

### Operators

| Symbol | Description |
| --- | --- |
| `+` | Addition. |
| `-` | Subtraction (and unary negation). |
| `*` | Multiplication. |
| `/` | Division. Dividing by zero raises `#DIV/0!`. |
| `^` | Raises a value to a power. |
| `=` | Equal to. |
| `<>` | Not equal to. |
| `<` | Less than. |
| `>` | Greater than. |
| `<=` | Less than or equal to. |
| `>=` | Greater than or equal to. |
| `%` | Percentage. Divides by 100. `50%` is `0.5`. |

Exponentiation and text joining are also available through the `POWER` and `CONCAT` functions.

### Aggregate and statistical functions

| Function | Description |
| --- | --- |
| `SUM` | Adds values or ranges. |
| `AVERAGE` | Mean of numeric values. |
| `COUNT` | Counts numeric values. |
| `COUNTA` | Counts non-empty values. |
| `COUNTBLANK` | Counts empty values. |
| `COUNTIF` | Counts values in a range that match a criteria, such as `">10"` or an exact value. |
| `SUMIF` | Adds values in a range (or an optional separate sum range) where the criteria range matches. |
| `MEDIAN` | Median of numeric values. |
| `MIN` | Smallest value. |
| `MAX` | Largest value. |
| `PRODUCT` | Multiplies values. |

### Math functions

| Function | Description |
| --- | --- |
| `ABS` | Absolute value. |
| `ROUND` | Rounds to optional digits (default zero). |
| `MOD` | Remainder of a division. |
| `POWER` | Raises a number to an exponent. |
| `SQRT` | Square root. |
| `RAND`, `RANDOM`, `RAN` | Random number between 0 and 1. Same function. |

### Logical, text and date functions

| Function | Description |
| --- | --- |
| `IF` | Returns one value if the condition is true, and an optional other value if false. |
| `CONCAT`, `CONCATENATE` | Joins values into one text value. Same function. |
| `TODAY`, `NOW` | Current date and time. Same function. |

Custom functions get a list of resolved argument values (ranges are expanded) and return a result.

### Error codes

| Error | Description |
| --- | --- |
| `#REF!` | Invalid or broken cell reference. |
| `#VALUE!` | Value has an incompatible data type. |
| `#DIV/0!` | Division by zero. |
| `#CIRCREF!` | Formula refers back to its own cell, directly or through a chain. |
| `#PARSE!` | Expression cannot be tokenized or parsed. |
| `#NAME?` | Function name is not a built-in or registered custom function. |
| `#ERROR!` | Unspecified evaluation error. |

## Common Pitfalls

- Forgetting to inject `Formula` (and `Edit` for editing).
- Forgetting `allowFormula: true` on the column, or leaving formula text out of the data source.
- In `Manual` mode, formulas do not update until you call `refreshFormulas()`.
- With `allowBuiltInFunctions: false`, built-in functions stop working.
- A custom function name that is not registered returns `#NAME?`.
- Registering a name that clashes with another one: remove it with `removeFormula` first.
