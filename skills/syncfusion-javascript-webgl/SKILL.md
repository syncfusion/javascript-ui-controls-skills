---
name: syncfusion-javascript-webgl
description: Enables WebGL rendering (Boost) for large datasets in Syncfusion JavaScript and TypeScript Chart. Use when a line, scatter, column, area or other cartesian chart is slow with many points, or when the user mentions WebGL, boost, boostSettings, boostThreshold, seriesThreshold, useGPUTranslation, chunkSize, pixelRatio, boostStateChanged, boostFallback, Boost module, GPU rendering or high-performance charts. Covers module injection, settings, supported series and fallback to SVG.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Data Visualization"
---

# WebGL Boost for Syncfusion JavaScript Charts

WebGL Boost is an opt-in rendering path for the `Chart` component. It draws large series with WebGL instead of SVG, so charts with many points stay responsive. The chart falls back to SVG when WebGL is not available, and it stays usable.

## When to Use This Skill

Use this skill when you need to:

- Render a cartesian chart with tens of thousands of points without lag.
- Turn on WebGL for the whole chart and set the thresholds that decide when a series is boosted.
- Check which series are boosted, or why one is not, through events.
- Handle a WebGL fallback in your application.
- Understand which features still use SVG on a boosted chart.

## API

| Name | Type | Default | Purpose |
|---|---|---|---|
| `Boost` | module | — | Module to inject with `Chart.Inject(Boost)`. Required before boost takes effect. |
| `boostSettings.enable` | boolean | `false` | Turns WebGL on. Must be `true` to use WebGL. |
| `boostSettings.seriesThreshold` | number | `50` | When this many series or more exist, all boostable series are boosted. |
| `boostSettings.useGPUTranslation` | boolean | `true` | Fast path for Line and Scatter series. |
| `boostSettings.chunkSize` | number | `3000` | Number of points per hover index build step. A value of `0` or less uses `3000`. |
| `boostSettings.pixelRatio` | number | `null` | Pixel ratio of the WebGL canvas. `null` uses `window.devicePixelRatio`. |
| `series.boostThreshold` | number | `5000` | Point count at which a series is boosted. `0` turns boost off for that series. |
| `boostStateChanged` | event | — | Fires when a series changes between boosted and SVG. Args: `series`, `isBoosted`, `reason`. |
| `boostFallback` | event | — | Fires when WebGL cannot be used. Args: `reason`, `message`. |

## When to Use Which Setting

- Set `boostSettings.enable: true` and inject `Boost` to turn WebGL on.
- Lower `series.boostThreshold` to boost smaller series. Set it to `0` to keep one series in SVG.
- Lower `boostSettings.seriesThreshold` to boost all series in charts with fewer series.
- Use `boostStateChanged` to log or show the rendering path for each series.
- Use `boostFallback` to tell the user that the chart is drawn with SVG.

## Quick Start

```javascript
ej.charts.Chart.Inject(
  ej.charts.LineSeries,
  ej.charts.DateTime,
  ej.charts.Tooltip,
  ej.charts.Boost
);

var points = [];
for (var i = 0; i < 100000; i++) {
  points.push({ x: i, y: Math.sin(i / 500) * 100 + Math.random() * 5 });
}

var chart = new ej.charts.Chart({
  primaryXAxis: { valueType: 'Double' },
  boostSettings: {
    enable: true,
    seriesThreshold: 50,
    useGPUTranslation: true,
    chunkSize: 3000,
    pixelRatio: null
  },
  series: [
    {
      type: 'Line',
      dataSource: points,
      xName: 'x',
      yName: 'y',
      boostThreshold: 5000
    }
  ],
  boostStateChanged: function (args) {
    console.log(args.isBoosted, args.reason);
  },
  boostFallback: function (args) {
    console.log(args.reason, args.message);
  }
});
chart.appendTo('#chart');
```

Inject `Boost` together with the series and axis modules the chart uses. The example above uses a `Double` x axis, because boost does not support category or date-time axes.

In TypeScript, import `Boost` from `@syncfusion/ej2-charts` and call `Chart.Inject(...)` with it, the same way as the other modules.

## Pitfalls and Notes

- Boost is off by default. Setting `series.boostThreshold` has no effect unless `boostSettings.enable` is `true` and `Boost` is injected.
- Boostable series types are Line, StepLine, Spline, Scatter, Column, Bar, Area, StepArea, SplineArea, RangeColumn, Hilo, RangeArea, RangeStepArea, SplineRangeArea, Bubble, Candle, HiloOpenClose, Histogram, Waterfall, Pareto, StackingColumn (100), StackingBar (100), StackingArea (100), StackingStepArea, StackingLine (100), MultiColoredLine and MultiColoredArea.
- These features stay on SVG even when boost is on: trendlines and indicators, Stock Chart, `enableCanvas`, PolarRadar, `pointColorMapping`, visible marker data labels, `showNormalDistribution`, Category, DateTimeCategory and Logarithmic x axes, a y axis that is not Double, and some drag and error-bar cases.
- Hover, tooltip, crosshair, selection, highlight, legend selection and point drag work on boosted series.
- Export and print include the WebGL snapshot.
- Level of detail applies only to Line series that are sorted by x, have no gaps and have at least 20000 rows.
- When WebGL is missing or the context is lost, the chart falls back to SVG. Use `boostFallback` to detect this.
- **Pending API documentation:** the boost properties and events above come from the chart source. They are not yet in this repository's `api.json` or the chart skill's API reference. Check the current source or release notes before you rely on a detail that is not in this file.

## Reference

For the full setting descriptions, state reasons, fallback reasons and examples, read [references/webgl-boost.md](references/webgl-boost.md).
