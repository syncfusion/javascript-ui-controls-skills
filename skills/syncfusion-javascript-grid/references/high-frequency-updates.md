---
name: high-frequency-updates
description: 'High frequency cell updates in Syncfusion Grid: setCellValue vs setCellValueAsync, virtualization, primary key, performance timing.'
---

# High Frequency Cell Updates

## Table of Contents
- [When to Use This Reference](#when-to-use-this-reference)
- [Overview](#overview)
- [Update Methods](#update-methods)
- [Requirements](#requirements)
- [Complete Example](#complete-example)
- [How the Example Works](#how-the-example-works)
- [Related References](#related-references)

## When to Use This Reference

- Update many cells quickly, such as live prices or revenue
- Choose between `setCellValue` and `setCellValueAsync`
- Compare sync and async update timing
- Update cells when the Grid uses virtualization

## Overview

The Grid can update cell values from code. It offers a synchronous method and an asynchronous method. Use them to simulate high-frequency updates and compare their speed.

## Update Methods

| Method | Description |
| --- | --- |
| `setCellValue(key, field, value)` | Applies the change to the cell value synchronously. |
| `setCellValueAsync(rowKey, field, value, delay?)` | Returns a `Promise`. It resolves after the update is complete, including any data request. Use it when the update calls a server, or when a next step must wait until it finishes. `delay` is optional. |

## Requirements

> The primary key column must be set with `isPrimaryKey: true`. The Grid uses it to find the cell to update.

The example also uses the `VirtualScroll` module with `enableVirtualization: true`.

## Complete Example

Click "Normal update" to update Revenue with `setCellValue`. Click "Async update" to update Revenue with `setCellValueAsync`.

```ts
import { Grid, VirtualScroll } from '@syncfusion/ej2-grids';
import { Button } from '@syncfusion/ej2-buttons';
import { chargingStationData } from './datasource.ts';
Grid.Inject(VirtualScroll);

const previousRevenue: { [key: string]: number } = {};

let grid: Grid = new Grid({
    dataSource: chargingStationData,
    height: 480,
    enableVirtualization: true,
    columns: [
        { field: 'StationID', headerText: 'Station ID', isPrimaryKey: true, width: 120 },
        { field: 'City', headerText: 'Station Location', width: 160 },
        { field: 'ChargingSpeed', headerText: 'Charging Speed', width: 160 },
        { field: 'ActiveSessions', headerText: 'Active Slots', textAlign: 'Right', width: 130 },
        { field: 'AvailableSlots', headerText: 'Available Slots', textAlign: 'Right', width: 150 },
        { field: 'Revenue', headerText: 'Revenue', textAlign: 'Center', format: 'C2', width: 180 },
        { field: 'LastMaintenanceDate', headerText: 'Maintenance Date', textAlign: 'Right', type: 'date', format: 'dd/MM/yyyy', width: 140 }
    ],
    queryCellInfo: (args: any) => {
        if (args.column.field === 'Revenue') {
            const revenue = args.data.Revenue == null ? 0 : args.data.Revenue;
            const previousValue = previousRevenue[args.data.StationID];
            const previous = previousValue == null ? revenue : previousValue;
            const isUp = revenue - previous >= 0;
            const arrow = isUp ? 'M12 4l-8 8h6v8h4v-8h6z' : 'M12 20l8-8h-6V4h-4v8H4z';
            args.cell.innerHTML = '<div class="revenue-cell ' + (isUp ? 'above-0' : 'below-0') + '">' +
                '<span class="rowcell-left"><svg width="12" height="12" viewBox="0 0 24 24" fill="' + (isUp ? 'green' : 'red') + '">' +
                '<path d="' + arrow + '" /></svg>$' + revenue.toFixed(2) + '</span>' +
                '<span class="rowcell-right">Prev: $' + previous.toFixed(2) + '</span></div>';
        }
    }
});
grid.appendTo('#Grid');

new Button({ cssClass: 'e-outline' }, '#normalUpdate');
new Button({ cssClass: 'e-outline' }, '#asyncUpdate');

document.getElementById('normalUpdate').addEventListener('click', () => {
    const start = performance.now();
    const visibleStations: any[] = grid.getCurrentViewRecords();
    chargingStationData.forEach((station: any) => {
        previousRevenue[station.StationID] = station.Revenue;
        station.Revenue = station.Revenue + 10;
    });
    setTimeout(() => {
        visibleStations.forEach((station: any) => {
            grid.setCellValue(station.StationID, 'Revenue', station.Revenue);
        });
        document.getElementById('syncTime').textContent = 'Sync Update took ' + (performance.now() - start).toFixed(2) + ' ms';
    });
});

document.getElementById('asyncUpdate').addEventListener('click', () => {
    const start = performance.now();
    const visibleStations: any[] = grid.getCurrentViewRecords();
    chargingStationData.forEach((station: any) => {
        previousRevenue[station.StationID] = station.Revenue;
        station.Revenue = station.Revenue + 20;
    });
    Promise.all(visibleStations.map((station: any) =>
        grid.setCellValueAsync(station.StationID, 'Revenue', station.Revenue, 0)
    )).then(() => {
        document.getElementById('asyncTime').textContent = 'Async Update took ' + (performance.now() - start).toFixed(2) + ' ms';
    });
});
```

Sample data source (10,000 records):

```ts
const cities: string[] = ['California', 'Texas', 'Florida', 'New York', 'Illinois', 'Washington', 'Arizona', 'Georgia', 'Ohio', 'North Carolina'];
const speeds: string[] = ['Slow (22kW)', 'Fast (50kW)', 'Rapid (150kW)', 'Ultra Fast (350kW)'];

export const chargingStationData: Object[] = (() => {
    const result: Object[] = [];
    for (let i = 1; i <= 10000; i++) {
        const availableSlots = Math.floor(Math.random() * 20);
        const activeSessions = Math.floor(Math.random() * (20 - availableSlots));
        const energy = +(Math.random() * 500 + 50).toFixed(2);
        result.push({
            StationID: 'STN' + i.toString().padStart(5, '0'),
            City: cities[Math.floor(Math.random() * cities.length)],
            AvailableSlots: availableSlots,
            ChargingSpeed: speeds[Math.floor(Math.random() * speeds.length)],
            ActiveSessions: activeSessions,
            EnergyDelivered: energy,
            Revenue: +(energy * (0.2 + Math.random() * 0.3)).toFixed(2),
            LastMaintenanceDate: new Date(2025, Math.floor(Math.random() * 12), Math.floor(Math.random() * 28) + 1)
        });
    }
    return result;
})();
```

```html
<div style="display: flex; gap: 20px; margin: 5px; align-items: center;">
    <button id="normalUpdate">Normal update</button>
    <span id="syncTime" style="font-weight: bold; color: #555;"></span>
    <button id="asyncUpdate">Async update</button>
    <span id="asyncTime" style="font-weight: bold; color: #555;"></span>
</div>
<div id="Grid"></div>
```

## How the Example Works

- `getCurrentViewRecords()` gives the records now in view.
- The data is changed first. The old Revenue is saved in `previousRevenue`.
- The sync path calls `setCellValue` for each visible record, then shows the time taken.
- The async path calls `setCellValueAsync` with a delay of `0` for each visible record. `Promise.all` waits for all of them, then shows the time taken.
- `queryCellInfo` draws an up or down arrow by comparing the new and previous Revenue.

## Related References

- [Cell](cell.md)
- [Row](row.md)
- [Editing](editing.md)
- [Highlight Changes](highlight-changes.md)
- [Performance Optimization](performance-optimization.md)
- [DOM Virtualization](dom-virtualization.md)
- Cell value update: see [Cell](cell.md#cell-value-update). Row data update and add/edit/delete from code: see [Row](row.md#row-data-update).
- Live docs: `updating-data/cell-value-update`, `updating-data/row-data-update`, `updating-data/data-transition` (under https://help.syncfusion.com/grid-sdk/typescript/data-grid/)
