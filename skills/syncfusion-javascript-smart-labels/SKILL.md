---
name: syncfusion-javascript-smart-labels
description: Configures Smart Labels in Syncfusion JavaScript and TypeScript Chart (cartesian series data labels). Use when data labels overlap, collide or get hidden on Line, Column, Bar, Area, Range or Scatter charts, or when the user mentions enableSmartLabels, smartLabelSettings, labelIntersectAction, RelocateVertically, RelocateHorizontally, connector lines, label backgrounds, seriesOverlapAction or label collision avoidance. Covers the Chart property, per-series settings and the placement rules.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization"
---

# Smart Labels for Syncfusion JavaScript Charts

Smart Labels move, hide or connect data labels of cartesian series so they do not collide. This skill covers the `Chart` component in plain JavaScript and TypeScript. For pie, doughnut, funnel and pyramid charts, see the accumulation chart skill.

## When to Use This Skill

Use this skill when you need to:

- Stop data labels from overlapping on a dense Line, Column, Bar, Area, Scatter or Range chart.
- Relocate colliding labels vertically or horizontally.
- Draw connector lines from relocated labels to their points.
- Give data labels a background, border or shape.
- Hide labels that overlap other series elements.
- Debug labels that are missing from a chart (no free position was found).

## API

| Name | Type | Default | Purpose |
|---|---|---|---|
| `enableSmartLabels` | boolean | `false` | Chart property. Turns on collision avoidance for cartesian series data labels. |
| `series.marker.dataLabel.labelIntersectAction` | string | `'None'` | Overlap action: `'None'`, `'Hide'`, `'Trim'`, `'RelocateVertically'` or `'RelocateHorizontally'`. |
| `series.marker.dataLabel.smartLabelSettings` | object | see below | Background, border, connector line, pointer shape, offset and series overlap settings. |
| `smartLabelSettings.background` | string | `null` | Label background colour. A background or border turns the label into a shape. |
| `smartLabelSettings.border` | object | width `1` | `color` and `width` of the label border. |
| `smartLabelSettings.connectorLineStyle` | object | — | `color`, `width` and `dashArray` of the connector line. Set `color: 'transparent'` or `width: 0` to hide it. |
| `smartLabelSettings.pointerShape` | string | `'Arrow'` | Pointer shape at the connector end: `'Arrow'` or `'None'`. |
| `smartLabelSettings.offset` | number | `0.5` | Value from 0 to 1. Documented for `RelocateVertically`. |
| `smartLabelSettings.seriesOverlapAction` | string | `'None'` | `'None'` or `'Hide'`. `'Hide'` hides a label that overlaps any series element, except the own point's column or bar. |

## When to Use Which Setting

- Use `enableSmartLabels: true` with `labelIntersectAction` to let labels move or hide when they collide.
- Use `smartLabelSettings.connectorLineStyle` when relocated labels must be linked to their points.
- Use `smartLabelSettings.seriesOverlapAction: 'Hide'` when labels must never sit on top of other series.
- Use `labelIntersectAction: 'Hide'` only when losing a label is acceptable.

## Quick Start

```javascript
ej.charts.Chart.Inject(
  ej.charts.LineSeries,
  ej.charts.Category,
  ej.charts.Legend,
  ej.charts.Tooltip,
  ej.charts.DataLabel
);

var chart = new ej.charts.Chart({
  enableSmartLabels: true,
  primaryXAxis: { valueType: 'Category' },
  series: [
    {
      dataSource: [
        { x: 'Jan', y: 21 }, { x: 'Feb', y: 22 }, { x: 'Mar', y: 21.5 },
        { x: 'Apr', y: 36 }, { x: 'May', y: 35 }
      ],
      xName: 'x',
      yName: 'y',
      type: 'Line',
      marker: {
        visible: true,
        dataLabel: {
          visible: true,
          labelIntersectAction: 'RelocateVertically',
          smartLabelSettings: {
            background: '#ffffff',
            border: { color: '#9e9e9e', width: 1 },
            connectorLineStyle: { color: '#616161', width: 1 },
            pointerShape: 'Arrow',
            seriesOverlapAction: 'None'
          }
        }
      }
    }
  ]
});
chart.appendTo('#chart');
```

The module list must match the chart. `DataLabel` is required for data labels. Add `Legend` and `Tooltip` only when the chart uses them.

In TypeScript, use the same settings with `import` statements and `Chart.Inject(...)`.

## Pitfalls and Notes

- The default of `enableSmartLabels` is `false`. Set it to `true` explicitly. Note that `api.json` lists the default as `true`; the source sets `false`.
- The setting applies only to cartesian series data labels. It has no effect on pie, doughnut, funnel or pyramid charts.
- Smart Labels do not apply to `StackingColumn`, `StackingColumn100`, `StackingBar` or `StackingBar100` series. These keep the regular stacking path. Also, Smart Labels do not apply to `PolarRadar` charts.
- A label with no free position is not drawn. Widen the chart, reduce the label count, or use a different `labelIntersectAction` if a label is missing.
- Range series (`RangeArea`, `SplineRangeArea`, `RangeStepArea`, `RangeColumn`) place the upper label above the range and the lower label below it. On an inverted axis the sides swap.
- Relocated labels get a connector line only when the gap is more than 12 px.
- Labels keep their default position when it is free. Otherwise they search the Top, Bottom, Left, Right, Outer and Inner positions, with growing offsets.
- Labels with a background or border are drawn as shapes with 4 px padding.
- `addPoint`, `removePoint` and `setData` re-place the pending labels after the redraw.
- Highlight and selection in Point and Cluster modes apply to Smart Labels that have shapes.

## Reference

For the full placement rules, property tables and examples, read [references/smart-labels.md](references/smart-labels.md).
