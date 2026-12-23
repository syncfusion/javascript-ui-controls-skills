# Smart Labels Reference

This reference covers Smart Labels for the Syncfusion JavaScript `Chart` component. For the overview and quick start, read the skill's `SKILL.md`.

## Contents

- [Enable Smart Labels](#enable-smart-labels)
- [Overlap Actions](#overlap-actions)
- [Smart Label Settings](#smart-label-settings)
- [Placement Rules](#placement-rules)
- [Range Series](#range-series)
- [Unsupported Series and Charts](#unsupported-series-and-charts)
- [Dynamic Data Updates](#dynamic-data-updates)
- [Highlight and Selection](#highlight-and-selection)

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

The chart property controls the whole chart. Each series still chooses its own `labelIntersectAction` and `smartLabelSettings`.

## Overlap Actions

Set `labelIntersectAction` on `series.marker.dataLabel`.

| Value | Behaviour |
|---|---|
| `'None'` | No collision handling. Labels can overlap. |
| `'Hide'` | A label that collides is hidden. |
| `'Trim'` | Trims the label text where it collides. |
| `'RelocateVertically'` | Moves the label up or down to a free position. |
| `'RelocateHorizontally'` | Moves the label left or right to a free position. |

Choose `'RelocateVertically'` for column and bar charts with labels stacked close together along the value axis. Choose `'RelocateHorizontally'` for dense Line or Scatter charts where labels collide along the x direction.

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

## Unsupported Series and Charts

Smart Labels do not apply to:

- `StackingColumn` and `StackingColumn100`.
- `StackingBar` and `StackingBar100`.
- `PolarRadar` charts.

These series keep the regular stacking path. Their labels use the normal `marker.dataLabel` behaviour.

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

## Verification Notes

- The property names, the default values and the placement rules in this file come from the chart source.
- The chart documentation in `api.json` lists `enableSmartLabels` with the default `true`. The source default is `false`. Use `false` unless you set the value yourself.
