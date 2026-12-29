# WebGL Boost Reference

This reference covers WebGL Boost for the Syncfusion JavaScript `Chart` component.

> WebGL Boost requires version 36.1.28 or later of `@syncfusion/ej2-charts`.

## Contents

- [Inject the Boost Module](#inject-the-boost-module)
- [Boost Settings](#boost-settings)
- [Series Threshold](#series-threshold)
- [Typed Array Data](#typed-array-data)
- [Events](#events)
- [State Reasons](#state-reasons)
- [Fallback Reasons](#fallback-reasons)
- [Supported Series](#supported-series)
- [Features That Stay on SVG](#features-that-stay-on-svg)
- [Feature Behaviour on Boosted Series](#feature-behaviour-on-boosted-series)
- [Level of Detail](#level-of-detail)

## Inject the Boost Module

`Boost` is an opt-in module. Inject it with the chart, next to the series and axis modules.

```javascript
ej.charts.Chart.Inject(
  ej.charts.LineSeries,
  ej.charts.DateTime,
  ej.charts.Boost
);
```

```typescript
import { Boost, Chart, DateTime, LineSeries } from '@syncfusion/ej2-charts';

Chart.Inject(LineSeries, DateTime, Boost);
```

Without `Boost` injected, `boostSettings.enable` has no effect.

## Boost Settings

Set these under the chart's `boostSettings` property.

```javascript
boostSettings: {
  enable: true,
  seriesThreshold: 50,
  useGPUTranslation: true,
  chunkSize: 3000,
  pixelRatio: null
}
```

| Property | Type | Default | Notes |
|---|---|---|---|
| `enable` | boolean | `false` | Must be `true` to use WebGL. |
| `seriesThreshold` | number | `50` | When the chart has this many series or more, all boostable series are boosted. |
| `useGPUTranslation` | boolean | `true` | Uses the fast path for Line and Scatter series. |
| `chunkSize` | number | `3000` | Number of points indexed per frame when the hover index is built. Values of `0` or less use `3000`. |
| `pixelRatio` | number or `null` | `null` | Pixel ratio of the WebGL canvas. `null` uses `window.devicePixelRatio`. |

### Choosing Values

- Keep `useGPUTranslation: true` for Line and Scatter charts. Set it to `false` only when you see a rendering difference on those series.
- Raise `chunkSize` only when a hover index build causes a visible pause. Lower it when the pause is too long.
- Set `pixelRatio` to a fixed value, such as `1`, to reduce memory use on high-density screens.

## Series Threshold

Each series has its own `boostThreshold`. The default is `5000` points.

```javascript
series: [
  { type: 'Line', dataSource: big, xName: 'x', yName: 'y', boostThreshold: 5000 },
  { type: 'Line', dataSource: small, xName: 'x', yName: 'y', boostThreshold: 0 }
]
```

- A series with at least `boostThreshold` points is boosted.
- A value of `0` turns boost off for that series. It stays on SVG.
- `seriesThreshold` on the chart boosts all boostable series when the chart has at least that many series, even if a single series is below its own threshold.

## Typed Array Data

For large numeric data, bind one object of columns instead of an array of row objects. The chart reads the typed arrays directly, so no object is created for each point.

```typescript
import { Boost, Chart, LineSeries } from '@syncfusion/ej2-charts';

Chart.Inject(LineSeries, Boost);

const count: number = 1000000;
const x: Float64Array = new Float64Array(count);
const y: Float64Array = new Float64Array(count);
for (let i: number = 0; i < count; i++) {
  x[i] = i;
  y[i] = Math.sin(i / 500);
}

const chart: Chart = new Chart({
  primaryXAxis: { valueType: 'Double' },
  boostSettings: { enable: true },
  series: [{ type: 'Line', dataSource: { x: x, y: y }, xName: 'x', yName: 'y' }]
});
chart.appendTo('#chart');
```

- `xName` and `yName` are the names of the columns in the object.
- Every property of the object must be an array or a typed array. If the lengths differ, the shortest column sets the row count.
- For a `DateTime` axis, store milliseconds since the epoch.
- Use `NaN` for an empty value.

## Events

### boostStateChanged

Fires when a series changes between WebGL and SVG rendering.

| Arg | Type | Notes |
|---|---|---|
| `series` | Series | The series that changed. |
| `isBoosted` | boolean | `true` when the series is now drawn with WebGL. |
| `reason` | string | State reason. See [State Reasons](#state-reasons). |

```javascript
boostStateChanged: function (args) {
  console.log(args.series.name, args.isBoosted, args.reason);
}
```

### boostFallback

Fires when the chart falls back to SVG, or when it draws fewer points to stay within the GPU memory budget.

| Arg | Type | Notes |
|---|---|---|
| `reason` | string | Fallback reason. See [Fallback Reasons](#fallback-reasons). |
| `message` | string | Human-readable message. |

```javascript
boostFallback: function (args) {
  console.warn(args.reason, args.message);
}
```

The chart stays usable after a fallback. Show a notice to the user if the reduced performance matters to them.

## State Reasons

The `reason` value in `boostStateChanged` can be:

- `Disabled`: `boostSettings.enable` is `false`.
- `UnsupportedFeature`: a feature on the chart keeps the series on SVG.
- `BelowThreshold`: the series has fewer points than its `boostThreshold`.
- `Threshold`: the series reached its `boostThreshold`.
- `SeriesThreshold`: the chart reached `seriesThreshold`.
- `NoWebGL`: the browser does not provide WebGL.
- `ContextLost`: the WebGL context was lost.
- `GPUMemory`: the data is too large for the GPU memory budget.

## Fallback Reasons

The `reason` value in `boostFallback` can be:

- `NoWebGL`: WebGL is not available. The chart uses SVG.
- `ContextLost`: The WebGL context was lost. The chart uses SVG.
- `GPUMemory`: The data exceeds the GPU memory budget. Fewer points are drawn.

## Supported Series

These series types can be boosted:

- Line, StepLine, Spline
- Scatter, Bubble
- Column, Bar
- Area, StepArea, SplineArea
- RangeColumn, RangeArea, RangeStepArea, SplineRangeArea
- Hilo, Candle, HiloOpenClose
- Histogram, Waterfall, Pareto
- StackingColumn, StackingColumn100, StackingBar, StackingBar100
- StackingArea, StackingArea100, StackingStepArea
- StackingLine, StackingLine100
- MultiColoredLine, MultiColoredArea

## Features That Stay on SVG

These features keep the series on SVG, even when boost is on:

- Trendlines and technical indicators.
- Stock Chart.
- `enableCanvas`.
- PolarRadar charts.
- `pointColorMapping`.
- Visible marker data labels.
- `showNormalDistribution`.
- Category, DateTimeCategory and Logarithmic x axes.
- A y axis that is not a Double axis.
- Some drag and error-bar cases.

## Feature Behaviour on Boosted Series

These features work on boosted series:

- Hover and tooltip.
- Crosshair.
- Selection and highlight.
- Legend selection.
- Point drag.

Export and print include the WebGL snapshot of the series.

## Level of Detail

Level of detail applies only when all of these are true:

- The series is a Line series.
- The points are sorted by x.
- The series has no gaps.
- The series has at least 20000 rows.
