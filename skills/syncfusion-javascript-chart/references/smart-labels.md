# Smart Labels Reference

This reference covers Smart Labels for the Syncfusion JavaScript `Chart` component.

## Contents

- [Enable Smart Labels](#enable-smart-labels)
- [How Relocation Works](#how-relocation-works)
- [Overlap Actions](#overlap-actions)
- [Smart Label Settings](#smart-label-settings)
- [Placement Rules](#placement-rules)
- [Range Series](#range-series)
- [Stacking, Polar and Accumulation Charts](#stacking-polar-and-accumulation-charts)
- [Dynamic Data Updates](#dynamic-data-updates)
- [Highlight and Selection](#highlight-and-selection)
- [Example: Dense Column Chart](#example-dense-column-chart)

## Enable Smart Labels

Set `enableSmartLabels` on the chart. It defaults to `false`.

```javascript
var chart = new ej.charts.Chart({
  enableSmartLabels: true,
  series: [
    {
      type: 'Column',
      dataSource: data,
      xName: 'x',
      yName: 'y',
      marker: { visible: true, dataLabel: { visible: true, labelIntersectAction: 'RelocateVertically' } }
    }
  ]
});
chart.appendTo('#chart');
```

The chart property controls the whole chart. Each series still sets its own `smartLabelSettings`.

## How Relocation Works

The series type decides which setting relocates its labels.

| Series | Setting that relocates labels | Result |
|--------|-------------------------------|--------|
| `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100` | `labelIntersectAction` set to `RelocateVertically` or `RelocateHorizontally`. `enableSmartLabels` is not required. | Overlapping labels move in the chosen direction. |
| Other cartesian series | `enableSmartLabels` set to `true` on the chart. | The chart searches for a free position around the point, whatever the `labelIntersectAction` value. |

- On the four stacking types, `enableSmartLabels: true` also relocates overlapping labels. They move horizontally unless `labelIntersectAction` is `RelocateVertically`.
- On other series, `RelocateVertically` and `RelocateHorizontally` do not move labels unless `enableSmartLabels` is `true`.
- `enableSmartLabels` requires version 35.2.12 or later. Relocation on the stacking types requires 35.1.37 or later.

## Overlap Actions

Set `labelIntersectAction` on `series.marker.dataLabel`.

| Value | Behaviour |
|---|---|
| `'None'` | Overlapping labels are all drawn. |
| `'Hide'` | Default. A label that overlaps another label is not drawn. |
| `'Rotate90'` | Overlapping labels are rotated by 90 degrees. |
| `'RelocateVertically'` | Moves overlapping labels up or down on the stacking column and bar types. |
| `'RelocateHorizontally'` | Moves overlapping labels left or right on the stacking column and bar types. |

When `enableSmartLabels` is `true`, every other cartesian series uses the [placement rules](#placement-rules) instead of this value.

## Smart Label Settings

Set these under `series.marker.dataLabel.smartLabelSettings`.

```javascript
marker: {
  dataLabel: {
    visible: true,
    labelIntersectAction: 'RelocateHorizontally',
    smartLabelSettings: {
      background: '#f5f5f5',
      border: { color: '#757575', width: 1 },
      connectorLineStyle: { color: '#757575', width: 1, dashArray: '4,2' },
      pointerShape: 'Arrow',
      offset: 0.5,
      seriesOverlapAction: 'Hide'
    }
  }
}
```

| Property | Type | Default | Notes |
|---|---|---|---|
| `background` | string | `null` | Background colour. Any background or border makes the label a shape. |
| `border.color` | string | — | Border colour. |
| `border.width` | number | `1` | Border width in px. |
| `connectorLineStyle.color` | string | — | Connector colour. Use `'transparent'` to hide the line. |
| `connectorLineStyle.width` | number | — | Connector width. Use `0` to hide the line. |
| `connectorLineStyle.dashArray` | string | — | Dash pattern, for example `'4,2'`. |
| `pointerShape` | string | `'Arrow'` | `'Arrow'` or `'None'`. |
| `offset` | number | `0.5` | Value from 0 to 1. Documented for `RelocateVertically`. |
| `seriesOverlapAction` | string | `'None'` | `'Hide'` hides a label that overlaps any series element. The own point's column or bar is excluded. |

### Connector Lines

A relocated label gets a connector line only when the gap between the label and its point is more than 12 px. Nearby labels are not connected.

To hide connector lines while keeping the relocation:

```javascript
smartLabelSettings: {
  connectorLineStyle: { color: 'transparent', width: 0 }
}
```

## Placement Rules

These rules apply to series other than the four stacking types when `enableSmartLabels` is `true`.

1. A label stays at its default position when that position is free.
2. Otherwise the label searches these positions in order: Top, Bottom, Left, Right, Outer and Inner.
3. Each search step uses a larger offset.
4. If no position is free, the label is not drawn.

A label with a background or border colour is drawn as a shape with 4 px padding on each side. Include this padding when you size the chart or the label text.

## Range Series

Range series place two labels per point.

- The upper label goes above the range.
- The lower label goes below the range.
- On an inverted value axis, the upper and lower sides swap.

Supported range types are `RangeArea`, `SplineRangeArea`, `RangeStepArea` and `RangeColumn`.

## Stacking, Polar and Accumulation Charts

- `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100`: use `labelIntersectAction` to relocate their labels. See [How Relocation Works](#how-relocation-works).
- `PolarRadar` charts do not relocate labels.

Accumulation charts (pie, doughnut, funnel and pyramid) have their own `enableSmartLabels` property, which defaults to `true`. See the accumulation chart skill for those charts.

## Dynamic Data Updates

`addPoint`, `removePoint` and `setData` re-place pending labels after the chart redraws. You do not need to call anything extra after a data update.

```javascript
chart.series[0].addPoint({ x: 'Jun', y: 40 });
```

## Highlight and Selection

In Point and Cluster highlight or selection modes, the highlight applies to Smart Labels that have shapes. Set a `background` or `border` on the label if you want the highlight to be visible on the label itself.

## Example: Dense Column Chart

```javascript
ej.charts.Chart.Inject(
  ej.charts.ColumnSeries,
  ej.charts.Category,
  ej.charts.DataLabel
);

var chart = new ej.charts.Chart({
  enableSmartLabels: true,
  primaryXAxis: { valueType: 'Category' },
  series: [
    {
      type: 'Column',
      dataSource: [
        { x: 'A', y: 30 }, { x: 'B', y: 31 }, { x: 'C', y: 32 },
        { x: 'D', y: 33 }, { x: 'E', y: 31.5 }
      ],
      xName: 'x',
      yName: 'y',
      marker: {
        dataLabel: {
          visible: true,
          labelIntersectAction: 'RelocateVertically',
          smartLabelSettings: {
            background: '#ffffff',
            border: { color: '#9e9e9e', width: 1 },
            connectorLineStyle: { color: '#616161', width: 1 },
            pointerShape: 'Arrow'
          }
        }
      }
    }
  ]
});
chart.appendTo('#chart');
```
