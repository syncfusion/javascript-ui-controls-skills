# Empty Points: Null X Values, xValueMode, xValueText and Drop Mode

This reference applies to EJ2 36.1.1 (`@syncfusion/ej2-charts`). It covers Cartesian `Chart` series only.

## Table of Contents

- [Empty Points: Null X Values, xValueMode, xValueText and Drop Mode](#empty-points-null-x-values-xvaluemode-xvaluetext-and-drop-mode)
  - [Where the Settings Live](#where-the-settings-live)
  - [Property Table](#property-table)
  - [xValueMode Behaviour](#xvaluemode-behaviour)
  - [How mode and xValueMode Interact](#how-mode-and-xvaluemode-interact)
  - [Category Axis Only](#category-axis-only)
  - [mode Drop Removes Categories](#mode-drop-removes-categories)
  - [Module Injection](#module-injection)
  - [Complete TypeScript Sample](#complete-typescript-sample)
  - [Complete JavaScript Sample](#complete-javascript-sample)
  - [Expected Output](#expected-output)
  - [Runtime Update](#runtime-update)
  - [Removing the Settings](#removing-the-settings)
  - [ASP.NET Core and MVC Wrappers](#aspnet-core-and-mvc-wrappers)
  - [Common Mistakes](#common-mistakes)
  - [API Links](#api-links)

## Where the Settings Live

All empty point properties are set on `series[].emptyPointSettings` (type `EmptyPointSettingsModel`). They are not axis properties and not chart properties.

```typescript
series: [
  {
    type: 'Column',
    dataSource: chartData,
    xName: 'month',
    yName: 'sales',
    emptyPointSettings: {
      mode: 'Gap',
      xValueMode: 'Show',
      xValueText: 'Unknown'
    }
  }
]
```

## Property Table

| Property | Type | Default | Values and purpose |
|---|---|---|---|
| `mode` | `EmptyPointMode` | `'Gap'` | `'Gap'`, `'Zero'`, `'Drop'`, `'Average'`. Applies to points whose **y** value is `null`, `undefined` or `NaN`. |
| `xValueMode` | `EmptyXValueMode` | `'Gap'` | `'Gap'`, `'Drop'`, `'Show'`. Applies to points whose **x** value is `null` or `undefined`. |
| `xValueText` | `string` | `''` | Axis label for null-x points. Used only when `xValueMode` is `'Show'`. |
| `fill` | `string` | `''` | Fill color of empty points. |
| `border` | `BorderModel` | `{ color: '', width: 0 }` | Border of empty points. |

## xValueMode Behaviour

These rules apply only when `primaryXAxis.valueType` is `'Category'`.

| xValueMode | Behaviour |
|---|---|
| `'Gap'` (default) | One blank category slot is shared by all null-x points. The series breaks there and the points are not drawn. This matches earlier versions. |
| `'Drop'` | Null-x points are removed. No category slot is created. |
| `'Show'` | Points are drawn with their y value in one category labelled with `xValueText`. All null-x points on that axis share this one category. |

Details for `'Show'`:

- An empty `xValueText` gives a blank axis label.
- The tooltip shows `xValueText` as the x value. A shared tooltip lists every null-x point in that category.
- The point aria-label and `${point.x}` in `accessibility.accessibilityDescriptionFormat` use `xValueText`. If `xValueText` is empty, they use `null` or `undefined`.

## How mode and xValueMode Interact

- `mode` handles empty **y** values. `xValueMode` handles empty **x** values.
- With `xValueMode: 'Gap'` or `'Drop'`, `mode` does not apply to null-x points.
- With `xValueMode: 'Show'`, a null-x point whose y is also empty follows `mode`. Its `xValueText` category is kept even with `mode: 'Drop'`.

## Category Axis Only

- On `Double`, `DateTime`, `DateTimeCategory` and `Logarithmic` axes, `xValueMode` and `xValueText` are ignored. A null-x point is skipped and the line stays continuous.
- Not supported for Polar, Radar, Chart3D, AccumulationChart or StockChart.
- Not available on technical indicators. In 36.1.1, `emptyPointSettings` exists on `Series` only.

## mode Drop Removes Categories

With `mode: 'Drop'` on a `Category` or `DateTimeCategory` axis:

- The empty-y point is hidden and is not joined to its neighbours.
- A category is removed from the axis only when every visible series with `mode: 'Drop'` on that axis is empty there. One valid value keeps the category.
- The remaining categories close up. No blank slot is left.
- Side-by-side Column, Bar, RangeColumn, StackingColumn and StackingBar series: the remaining columns in that category close the gap and are centred on it. A series with `mode` `'Gap'`, `'Zero'` or `'Average'` keeps its slot.
- Not applied when the axis has `isIndexed: true`, in Polar or Radar series, or in StockChart.
- Switching back to `mode: 'Gap'` and calling `dataBind()` restores the categories.

## Module Injection

No extra module is needed for empty points. You still need the series module (for example `ColumnSeries`) and `Category`.

## Complete TypeScript Sample

```typescript
import {
  Category,
  Chart,
  ColumnSeries,
  Tooltip
} from '@syncfusion/ej2-charts';

Chart.Inject(
  ColumnSeries,
  Category,
  Tooltip
);

interface SalesData {
  month: string | null;
  sales: number | null;
}

const chartData: SalesData[] = [
  { month: 'Jan', sales: 35 },
  { month: null, sales: 28 },
  { month: 'Mar', sales: 34 },
  { month: 'Apr', sales: null },
  { month: 'May', sales: 40 }
];

const chart: Chart = new Chart({
  title: 'Monthly Sales',
  primaryXAxis: {
    valueType: 'Category'
  },
  tooltip: {
    enable: true
  },
  series: [
    {
      type: 'Column',
      name: 'Sales',
      dataSource: chartData,
      xName: 'month',
      yName: 'sales',
      emptyPointSettings: {
        mode: 'Gap',
        xValueMode: 'Show',
        xValueText: 'Unknown'
      }
    }
  ]
});

chart.appendTo('#chart');
```

```html
<div id="chart"></div>
```

## Complete JavaScript Sample

Load the EJ2 global script (version 36.1.1 or later) as shown in the JavaScript Quick Start in [SKILL.md](../SKILL.md), and add `<div id="chart"></div>` to the page.

```javascript
ej.charts.Chart.Inject(
  ej.charts.ColumnSeries,
  ej.charts.Category,
  ej.charts.Tooltip
);

var chartData = [
  { month: 'Jan', sales: 35 },
  { month: null, sales: 28 },
  { month: 'Mar', sales: 34 },
  { month: 'Apr', sales: null },
  { month: 'May', sales: 40 }
];

var chart = new ej.charts.Chart({
  title: 'Monthly Sales',
  primaryXAxis: {
    valueType: 'Category'
  },
  tooltip: {
    enable: true
  },
  series: [
    {
      type: 'Column',
      name: 'Sales',
      dataSource: chartData,
      xName: 'month',
      yName: 'sales',
      emptyPointSettings: {
        mode: 'Gap',
        xValueMode: 'Show',
        xValueText: 'Unknown'
      }
    }
  ]
});

chart.appendTo('#chart');
```

## Expected Output

Column series on a Category axis with the sample data above:

| mode | xValueMode | xValueText | Axis labels | Columns |
|---|---|---|---|---|
| Gap | Gap | – | Jan, (blank), Mar, Apr, May | Jan, Mar, May |
| Gap | Show | 'Unknown' | Jan, Unknown, Mar, Apr, May | Jan, Unknown(28), Mar, May |
| Gap | Drop | – | Jan, Mar, Apr, May | Jan, Mar, May |
| Drop | Show | 'Unknown' | Jan, Unknown, Mar, May | Jan, Unknown(28), Mar, May |

In the last row, `Apr` is removed because the only series uses `mode: 'Drop'` and is empty there.

## Runtime Update

Changing the settings at runtime rebuilds the categories.

```typescript
chart.series[0].emptyPointSettings.xValueMode = 'Drop';
chart.dataBind();
```

Restore dropped categories:

```typescript
chart.series[0].emptyPointSettings.mode = 'Gap';
chart.dataBind();
```

`addPoint` and `removePoint` work with null-x points.

## Removing the Settings

To go back to the default behaviour, set the defaults again:

```typescript
chart.series[0].emptyPointSettings.mode = 'Gap';
chart.series[0].emptyPointSettings.xValueMode = 'Gap';
chart.series[0].emptyPointSettings.xValueText = '';
chart.dataBind();
```

Or omit `emptyPointSettings` from the series configuration.

## ASP.NET Core and MVC Wrappers

The published wrapper API pages list only `Border`, `Fill` and `Mode` for `ChartEmptyPointSettings`. `Mode`, including `EmptyPointMode.Drop`, is available. `XValueMode` and `XValueText` are EJ2 36.1.1 properties. Use them only when your installed Syncfusion.EJ2 package exposes them (check IntelliSense or the API reference).

Mode only (ASP.NET Core):

```cshtml
<e-series-emptypointsettings mode="@Syncfusion.EJ2.Charts.EmptyPointMode.Drop"></e-series-emptypointsettings>
```

Mode only (ASP.NET MVC):

```csharp
.EmptyPointSettings(e => e.Mode(Syncfusion.EJ2.Charts.EmptyPointMode.Drop))
```

With `xValueMode` (verify against your package version):

```cshtml
<e-series-emptypointsettings mode="@Syncfusion.EJ2.Charts.EmptyPointMode.Drop" xValueMode="@Syncfusion.EJ2.Charts.EmptyXValueMode.Show" xValueText="Unknown"></e-series-emptypointsettings>
```

```csharp
.EmptyPointSettings(e => e.Mode(Syncfusion.EJ2.Charts.EmptyPointMode.Drop).XValueMode(Syncfusion.EJ2.Charts.EmptyXValueMode.Show).XValueText("Unknown"))
```

## Common Mistakes

| Mistake | Fix |
|---|---|
| `xValueMode` set on `primaryXAxis` or on the series root | Set it inside `series[].emptyPointSettings`. |
| Expecting `xValueMode` to work on a `Double`, `DateTime`, `DateTimeCategory` or `Logarithmic` axis | Use `valueType: 'Category'`. On other axes null-x points are skipped. |
| Setting `xValueText` without `xValueMode: 'Show'` | `xValueText` is used only with `xValueMode: 'Show'`. |
| Forgetting to inject `Category` | Add `Category` to `Chart.Inject(...)`. |
| Expecting `mode` to handle null x values | `mode` handles empty y values. Use `xValueMode` for null x values. |
| Using `xValueMode` in AccumulationChart, StockChart, Polar, Radar or Chart3D | Not supported there. Clean the data instead. |

## API Links

- [EmptyPointSettingsModel](https://ej2.syncfusion.com/documentation/api/chart/emptyPointSettingsModel/) (`mode`, `fill`, `border`; `xValueMode` and `xValueText` are not yet listed on this page)
- [EmptyPointMode](https://ej2.syncfusion.com/documentation/api/chart/emptyPointMode/)
- [SeriesModel.emptyPointSettings](https://ej2.syncfusion.com/documentation/api/chart/seriesModel/#emptypointsettings)
- [AxisModel.valueType](https://ej2.syncfusion.com/documentation/api/chart/axisModel/#valuetype)
