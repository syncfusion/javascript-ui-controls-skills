# Live Stock Chart with `addPoint` and `setData`

## Overview

The EJ2 Stock Chart supports two series-level APIs that are designed for high-frequency, low-latency updates:

- `series.setData(point, duration)` — Replaces the most recent point on an existing timestamp. Use this when a new tick belongs to the in-progress candle and the timestamp has **not** changed. Pass `0` for the duration so per-tick updates do not animate and the chart stays in sync with the stream.
- `series.addPoint(point, duration)` — Appends a brand-new point at the end of the data source. Use this when a fresh candle boundary has been crossed and the timestamp has advanced to a new value. Pass a short duration (for example `100`) so the new candle animates into view smoothly.

Use the chart's `loaded` event to start the stream and the chart's `destroy` event (or a host-side cleanup) to stop it. This ensures that interval callbacks do not run against a destroyed inner chart, a detached DOM node, or a reinitialized sample.

This reference mirrors the behaviour used by the live Stock Chart sample:

- A locally generated history of `INITIAL_CANDLE_COUNT` one-minute candles so the chart has visible context at load time.
- A simulated tick interval (in production typically one minute, in the demo a few hundred milliseconds).
- `UPDATES_PER_CANDLE` ticks per candle before a new candle boundary is crossed.
- Bucketing based on the start of the current minute (`Math.floor(Date.now() / 60000) * 60000`) so candle timestamps stay aligned to wall-clock minutes.
- Random-walk price generation, four-decimal rounding, and a status panel that reflects the most recent values.

A raw market tick is **not** a valid candle. Call `setData` only after a tick has been folded into the active OHLC record, and call `addPoint` only when a new candle timestamp has been reached.

## When to Use `setData` vs `addPoint`

| Situation | Call | Animation duration |
|---|---|---|
| New tick inside the current one-minute bucket | `series.setData(updatedCandle, 0)` | `0` (no animation) |
| Tick arrives for the next minute bucket | `series.addPoint(newCandle, 100)` | `100` (smooth entry) |
| Many ticks per second and the candle has not changed buckets | `series.setData(updatedCandle, 0)` | `0` |

`addPoint` on a duplicate timestamp creates a second point at the same `x` and is the most common source of "stacked" or "ghost" candle artefacts. Bucketing by `Math.floor(now / 60000) * 60000` eliminates that mistake.

`setData` with a non-zero duration replays the candle transition animation on every tick. Always pass `0` for tick-rate updates.

**Floating-point jitter:** All numeric fields must be rounded consistently to avoid display drift. Apply the rounding function to every price field:

```typescript
function correctFloat(value: number): number {
    return Number(value.toFixed(4));
}
```

Without rounding, direct arithmetic produces values like `375.3499999999999` or `0.30000000000000004`. Always round prices before calling `setData` or `addPoint`.

## Module Injection

The Candle series and the export toolbar require their modules:

```typescript
import {
    StockChart,
    DateTime,
    Export,
    CandleSeries,
    LastValueLabel
} from '@syncfusion/ej2-charts';

StockChart.Inject(
    DateTime,
    Export,
    CandleSeries,
    LastValueLabel
);
```

`LastValueLabel` lets the most recent candle print its closing price on the right edge of the chart, which is the standard live-data presentation. `Export` enables the toolbar export controls if they are also configured through `exportType`.

## Series Resolution Guard

The series object exposed on the chart can become briefly invalid while the underlying chart is being destroyed. Wrap `setData` and `addPoint` callers in a guard that validates:

1. The host `StockChart` instance is not destroyed.
2. The inner chart (`stockChart.chart`) exists, is not destroyed, and its `element` is still connected to the DOM.
3. The series exposes `setData` and `addPoint`.

```typescript
function getCandleSeries(chart: StockChart): any {
    if (!chart || (chart as any).isDestroyed) {
        return null;
    }

    const inner: any = (chart as any).chart;
    if (
        !inner ||
        inner.isDestroyed ||
        !inner.element ||
        !inner.element.isConnected
    ) {
        return null;
    }

    const direct =
        (chart as any).series && (chart as any).series.length
            ? (chart as any).series[0]
            : null;

    if (
        direct &&
        direct.chart &&
        !direct.chart.isDestroyed &&
        typeof direct.setData === 'function' &&
        typeof direct.addPoint === 'function'
    ) {
        return direct;
    }

    const innerSeries =
        inner.series && inner.series.length ? inner.series[0] : null;

    if (
        innerSeries &&
        innerSeries.chart &&
        !innerSeries.chart.isDestroyed &&
        typeof innerSeries.setData === 'function' &&
        typeof innerSeries.addPoint === 'function'
    ) {
        return innerSeries;
    }

    return null;
}
```

Wrap every call to `setData` and `addPoint` with that helper. If it returns `null`, the timer should dispose itself instead of throwing.

## Sample Configuration

A complete live Stock Chart configuration based on the sample uses the following options:

```typescript
const stockChart = new StockChart({
    width: '100%',
    height: '100%',
    title: 'Real-Time Stock Market Data',
    chartArea: {
        border: { width: 0 }
    },
    primaryXAxis: {
        valueType: 'DateTime',
        intervalType: 'Auto',
        labelFormat: 'HH:mm',
        lineStyle: { color: 'transparent' },
        crosshairTooltip: { enable: false }
    },
    primaryYAxis: {
        labelPosition: 'Outside',
        lineStyle: { color: 'transparent' },
        majorTickLines: { color: 'transparent', height: 0 },
        crosshairTooltip: { enable: false }
    },
    crosshair: { enable: false },
    tooltip: { enable: false },
    series: [
        {
            type: 'Candle',
            dataSource: stockData,
            xName: 'x',
            open: 'open',
            high: 'high',
            low: 'low',
            close: 'close',
            volume: 'volume',
            name: 'Local dynamic data',
            bullFillColor: '#90EE90',
            bearFillColor: '#FF7F7F',
            enableSolidCandles: true,
            border: { width: 1 },
            animation: { enable: false },
            lastValueLabel: {
                enable: true,
                background: '#FF7F7F',
                dashArray: '3,2',
                lineWidth: 0.5,
                font: {
                    color: '#ffffff',
                    size: '11px'
                }
            }
        }
    ],
    seriesType: [],
    indicatorType: [],
    trendlineType: [],
    periods: [
        { text: '15m', interval: 15, intervalType: 'Minutes' },
        {
            text: '1h',
            interval: 1,
            intervalType: 'Hours',
            selected: true
        },
        { text: 'All' }
    ],
    enableCustomRange: false,
    load: (args: IStockChartEventArgs) => {
        loadStockChartTheme(args);
    },
    loaded: () => {
        startDynamicUpdates(currentInstanceId);
    }
});

stockChart.appendTo('#stockChart');
```

The `crosshair` and `tooltip` are intentionally disabled. Live-data dashboards typically surface values in a side panel instead of relying on tooltip popovers, because the tooltip is rarely aligned with the live candle at the right edge of the chart.

`animation: { enable: false }` on the series prevents every `setData` from re-running a candle animation. The animation is preserved only for `addPoint`.

## Bucketing and Random Walk

A deterministic bucket function keeps candles on the minute boundary:

```typescript
const ONE_MINUTE_MS = 60 * 1000;

function getCurrentMinute(): number {
    return Math.floor(Date.now() / ONE_MINUTE_MS) * ONE_MINUTE_MS;
}

function correctFloat(value: number): number {
    return Number(value.toFixed(4));
}

function randomBetween(min: number, max: number): number {
    return min + Math.random() * (max - min);
}
```

The history generator walks from a starting time and a starting price and produces valid OHLC candles:

```typescript
function createHistoricalCandle(
    timestamp: number,
    openingPrice: number
): object {
    const movement = randomBetween(-1.5, 1.5);
    const close = correctFloat(Math.max(1, openingPrice + movement));
    const high = correctFloat(
        Math.max(openingPrice, close) + randomBetween(0.05, 0.7)
    );
    const low = correctFloat(
        Math.max(1, Math.min(openingPrice, close) - randomBetween(0.05, 0.7))
    );

    return {
        x: new Date(timestamp),
        open: correctFloat(openingPrice),
        high,
        low,
        close,
        volume: correctFloat(randomBetween(1, 30))
    };
}
```

The `updateCandle` function takes the active candle, preserves `open`, walks `close` with a small delta, recomputes `high`/`low`, and bumps `volume`:

```typescript
function updateCandle(current: any): object {
    const movement = correctFloat((Math.random() - 0.5) * 2);
    const newClose = correctFloat(Math.max(1, current.close + movement));

    return {
        x: current.x,
        open: current.open,
        high: correctFloat(Math.max(current.high, newClose)),
        low: correctFloat(Math.min(current.low, newClose)),
        close: newClose,
        volume: correctFloat(current.volume + randomBetween(0.01, 0.3))
    };
}
```

The `newCandle` function opens the bucket at the previous close so the chart transitions without a gap:

```typescript
function newCandle(prev: any): object {
    const openingPrice = prev.close;
    return {
        x: new Date(prev.x.getTime() + ONE_MINUTE_MS),
        open: openingPrice,
        high: openingPrice,
        low: openingPrice,
        close: openingPrice,
        volume: correctFloat(randomBetween(0.1, 1))
    };
}
```

## Streaming Loop

The streaming loop captures a `sampleInstanceId` so an interval that was started by an older sample does not update a freshly reinitialized chart:

```typescript
let updateIndex = 0;
const UPDATES_PER_CANDLE = 10;
const UPDATE_INTERVAL_MS = 100;

function processTick(instanceId: number): void {
    if (instanceId !== sampleInstanceId || isSampleDisposing) {
        stopDynamicUpdates();
        return;
    }

    if (!isElementMounted()) {
        disposeSample();
        return;
    }

    const series = getCandleSeries(stockChart);
    if (!series || !stockData.length) {
        return;
    }

    const lastIndex = stockData.length - 1;
    const current = stockData[lastIndex];
    const shouldRoll = updateIndex > 0 && updateIndex % UPDATES_PER_CANDLE === 0;

    if (shouldRoll) {
        const candle = newCandle(current);
        try {
            series.addPoint(candle, 100);
        } catch {
            disposeSample();
            return;
        }
        stockData.push(candle);
        updatePanel(candle, 'New simulated one-minute candle');
    } else {
        const candle = updateCandle(current);
        try {
            series.setData(candle, 0);
        } catch {
            disposeSample();
            return;
        }
        stockData[lastIndex] = candle;
        updatePanel(candle, 'Current candle updated');
    }

    updateIndex++;
}

function startDynamicUpdates(instanceId: number): void {
    stopDynamicUpdates();
    if (instanceId !== sampleInstanceId || isSampleDisposing) {
        return;
    }
    updateTimer = window.setInterval(
        () => processTick(instanceId),
        UPDATE_INTERVAL_MS
    );
}
```

The `try`/`catch` wrappers around `setData` and `addPoint` exist because the series instance can become invalid mid-flight (during disposal or sample reinitialization). Calling `disposeSample()` on a thrown error is safer than risking a second `setData` against a partially destroyed chart.

`UPDATES_PER_CANDLE = 10` with `UPDATE_INTERVAL_MS = 100` produces a new candle approximately every second in the demo. In production, replace both with values that match the real stream — for example `UPDATES_PER_CANDLE = 1` at `UPDATE_INTERVAL_MS = 60000` for one-minute aggregation.

## Lifecycle and Disposal

Live charts have two cleanup windows:

- **Host-side cleanup** when the component, router view, or SPA route is removed.
- **Internal cleanup** when the Stock Chart itself is destroyed (for example by another sample's `load` event).

Both windows use the same dispose helper:

```typescript
function disposeSample(): void {
    if (isSampleDisposing) {
        return;
    }
    isSampleDisposing = true;
    sampleInstanceId++;
    stopDynamicUpdates();
    removeSampleEvents();
    destroyStockChart();
    stockData = [];
    updateIndex = 0;
}

function destroyStockChart(): void {
    const target = stockChart;
    stockChart = null;
    if (!target || (target as any).isDestroyed) {
        return;
    }
    try {
        target.destroy();
    } catch {
        // The element may already have been removed by the host.
    }
}
```

`isSampleDisposing` and the `sampleInstanceId` increment protect the timer from updating a chart that has just been destroyed. The interval check (`instanceId !== sampleInstanceId`) is the inner layer; the dispose helper is the outer layer.

`removeSampleEvents()` detaches any global handlers registered by the sample, including the `beforeunload` listener that triggers final cleanup during browser navigation:

```typescript
beforeUnloadHandler = () => disposeSample();
window.addEventListener('beforeunload', beforeUnloadHandler);
```

## Status Panel and Accessibility

A live-data Stock Chart should always surface the most recent values in a visible region so screen-reader users do not depend on hovering the chart to learn what the stream is currently doing:

```html
<div class="market-values" aria-live="polite" aria-atomic="true">
    <span id="connection-status" class="connection-status connected">
        Local data ready
    </span>
    <dl>
        <dt>Open</dt><dd id="open-value">—</dd>
        <dt>High</dt><dd id="high-value">—</dd>
        <dt>Low</dt><dd id="low-value">—</dd>
        <dt>Close</dt><dd id="close-value">—</dd>
        <dt>Volume</dt><dd id="volume-value">—</dd>
        <dt>Status</dt><dd id="candle-status">No data</dd>
    </dl>
</div>
```

```typescript
function updatePanel(candle: any, status: string): void {
    setText('open-value', formatPrice(candle.open));
    setText('high-value', formatPrice(candle.high));
    setText('low-value', formatPrice(candle.low));
    setText('close-value', formatPrice(candle.close));
    setText('volume-value', formatPrice(candle.volume));
    setText('candle-status', status);
}
```

Resolving the DOM elements fresh on every update — instead of caching them at module load — keeps the sample correct under sample-browser navigation, theme changes, and culture switches that swap the host markup.

## Best Practices

- Push the same in-memory array (`stockData`) that is bound to the chart. The `dataSource` must be the **exact same reference**, not just a structurally equal array—otherwise the chart will not detect the mutation and will silently re-render instead of reflecting the live update. Updating `dataSource` and rerendering is far heavier than calling `setData` or `addPoint` once per tick.
- Pass `0` to `setData` for tick-rate updates. Animation is for `addPoint` only.
- Stop the timer in the same function that destroys the chart. An interval that survives a destroyed chart throws on the next tick.
- Compare new ticks against the bucketed minute, not the raw timestamp. Two ticks `12:00:00.123` and `12:00:59.987` belong to the same candle.
- Bound the array. Remove the oldest candle when the array grows past the desired history. For one-minute candles with a 1-hour range, 60 to 120 entries is enough. Trim both the local array and the series:

```typescript
const MAX_CANDLES = 120;
if (stockData.length > MAX_CANDLES) {
    stockData.shift();
    series.removePoint(0, 0);
}
```

- Disable `tooltip` and `crosshair` if a side panel provides values, so users are not searching for the tooltip over the live candle.
- Use `lastValueLabel` so the closing price is always visible on the right edge.
- Keep calculations in the `Number(value.toFixed(4))` shape so the chart never receives a `0.30000000000000004`-style floating-point drift.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Two candles render on the same timestamp | `addPoint` called before `Date.now()` advanced to a new minute; candle boundaries not bucketed | Bucket by `Math.floor(Date.now() / 60000) * 60000` and only call `addPoint` when the bucket changes |
| Every tick triggers a candle animation | `setData` called with a non-zero duration | Pass `0` to `setData` and reserve non-zero duration for `addPoint` |
| Console error after unmount | Timer keeps firing after the chart is destroyed | Capture a `sampleInstanceId` at timer start, increment it on dispose, and compare in every tick callback |
| New candle opens with a visible gap | `newCandle` did not roll `prev.close` into `open` | Set `open: prev.close` and seed `high`, `low`, `close` to the same value |
| `high < close` on some candles | `updateCandle` recomputed `high`/`low` against `current.high`, but the new `close` exceeded it | Always recompute with `Math.max(prev.high, newClose)` and `Math.min(prev.low, newClose)` |
| Side panel keeps showing stale values | DOM nodes were cached at module load and were detached on next navigation | Resolve elements by ID inside the update helper |
| `removePoint` needed for fixed-length retention | N/A | Use `series.removePoint(0, duration)` against the same series before or after the next `addPoint` |
| Floating-point jitter (`375.3499999`) | Direct arithmetic on prices without rounding | Use `correctFloat(value)` (`Number(value.toFixed(4))`) on every numeric field |

## Complete TypeScript Example

```typescript
import { loadCultureFiles } from '../common/culture-loader';
import {
    StockChart,
    DateTime,
    Export,
    CandleSeries,
    LastValueLabel,
    IStockChartEventArgs
} from '@syncfusion/ej2-charts';
import { loadStockChartTheme } from './theme-color';

StockChart.Inject(DateTime, Export, CandleSeries, LastValueLabel);

const ONE_MINUTE_MS = 60 * 1000;
const UPDATE_INTERVAL_MS = 100;
const UPDATES_PER_CANDLE = 10;
const INITIAL_CANDLE_COUNT = 120;
const INITIAL_PRICE = 375;

let stockData: object[] = [];
let stockChart: StockChart | null = null;
let updateTimer: number | null = null;
let updateIndex = 0;
let isSampleDisposing = false;
let sampleInstanceId = 0;

(window as any).default = (): void => {
    disposeSample();
    isSampleDisposing = false;
    sampleInstanceId++;
    const instanceId = sampleInstanceId;

    loadCultureFiles();
    createInitialLocalData();

    stockChart = new StockChart({
        background: 'transparent',
        title: 'Real-Time Stock Market Data',
        primaryXAxis: {
            valueType: 'DateTime',
            intervalType: 'Auto',
            labelFormat: 'HH:mm'
        },
        primaryYAxis: { labelPosition: 'Outside' },
        series: [
            {
                type: 'Candle',
                dataSource: stockData,
                xName: 'x',
                open: 'open',
                high: 'high',
                low: 'low',
                close: 'close',
                volume: 'volume',
                bullFillColor: '#90EE90',
                bearFillColor: '#FF7F7F',
                enableSolidCandles: true,
                animation: { enable: false },
                lastValueLabel: { enable: true }
            }
        ],
        periods: [
            { text: '15m', interval: 15, intervalType: 'Minutes' },
            {
                text: '1h',
                interval: 1,
                intervalType: 'Hours',
                selected: true
            },
            { text: 'All' }
        ],
        load: (args: IStockChartEventArgs) => {
            loadStockChartTheme(args);
        },
        loaded: () => {
            if (instanceId === sampleInstanceId) {
                startDynamicUpdates(instanceId);
            }
        }
    });

    stockChart.appendTo('#stockChart');
};

function createInitialLocalData(): void { /* … */ }
function getCurrentMinute(): number {
    return Math.floor(Date.now() / ONE_MINUTE_MS) * ONE_MINUTE_MS;
}
function getCandleSeries(chart: StockChart): any { /* … */ }
function updateCandle(current: any): object { /* … */ }
function newCandle(prev: any): object { /* … */ }
function startDynamicUpdates(instanceId: number): void { /* … */ }
function stopDynamicUpdates(): void { /* … */ }
function disposeSample(): void { /* … */ }
```

Replace `updateCandle` and `newCandle` with real WebSocket or REST responses for production use. Convert the raw payload into a candle with the same shape (`x`, `open`, `high`, `low`, `close`, `volume`) before calling `setData` or `addPoint`.




