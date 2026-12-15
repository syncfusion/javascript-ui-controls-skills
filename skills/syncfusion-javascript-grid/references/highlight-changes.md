---
name: highlight-changes
description: 'Highlight Changes in Syncfusion Grid: flash a cell when its value changes, highlightSettings, flashCells, CSS variables.'
---

# Highlight Changes

## Table of Contents
- [When to Use This Reference](#when-to-use-this-reference)
- [Enable Flashing Cells](#enable-flashing-cells)
- [Customize Flash Settings](#customize-flash-settings)
- [Flash Cells from Code](#flash-cells-from-code)
- [Customize Highlight Appearance](#customize-highlight-appearance)
- [Related APIs](#related-apis)
- [Related References](#related-references)

## When to Use This Reference

- Flash a cell when its value changes
- Build real-time dashboards, finance or monitoring views
- Control the flash color and timing
- Flash rows, columns or cells from code

This is not the same as Find. For text match highlighting, see [find-and-highlight.md](find-and-highlight.md).

## Enable Flashing Cells

Set `enableHighlightOnDataChange: true`. The default is `false`. The cell flashes after `setCellValue`, `setRowData` and edit saves. Inject the `Highlight` module first. Set `isPrimaryKey: true` on one column so the grid can find the row.

```ts
import { Grid, Highlight } from '@syncfusion/ej2-grids';

Grid.Inject(Highlight);

const grid = new Grid({
  dataSource: stocks,
  enableHighlightOnDataChange: true,
  columns: [
    { field: 'Symbol', headerText: 'Symbol', isPrimaryKey: true, width: 100 },
    { field: 'Price', headerText: 'Price', format: 'C2', width: 120 },
    { field: 'Notes', headerText: 'Notes', enableHighlightOnDataChange: false, width: 140 }
  ]
});
grid.appendTo('#Grid');

grid.setCellValue('AAPL', 'Price', 190.25); // the cell flashes
```

> To skip the flash for one column, set `enableHighlightOnDataChange: false` on that column.

In plain JavaScript, use `ej.grids.Grid.Inject(ej.grids.Highlight)`.

## Customize Flash Settings

| Property | Description |
|---|---|
| `color` | Highlight color. Empty uses the theme color. |
| `flashDuration` | Milliseconds the highlight stays before it fades. Default `500`. |
| `fadeDuration` | Milliseconds the highlight takes to fade. Default `1000`. |

```ts
highlightSettings: { color: '#ffe08a', flashDuration: 400, fadeDuration: 800 }
```

## Flash Cells from Code

Call `flashCells` to flash without a data change. It works even when `enableHighlightOnDataChange` is `false`. Options:

- `rowNodes`: row indexes, row elements, row objects or row data. Omit it to flash all rows.
- `columns`: field names to flash. Omit it to flash all columns.
- `highlightSettings`: settings for this call only. They override the grid settings.

The exact call shape is in the API docs. Check the type definition in your installed `@syncfusion/ej2-grids` before use.

## Customize Highlight Appearance

A flashed cell gets the `e-grid-cell-changed` class. A flashed row gets `e-grid-row-changed`. CSS variables are set on the cell. Override them in CSS.

| Variable | Description |
|---|---|
| `--e-grid-change-highlight-color` | Highlight color of the changed cell. |
| `--e-grid-highlight-flash-duration` | Time the highlight stays before fade. |
| `--e-grid-highlight-fade-duration` | Time the highlight takes to fade. |

## Related APIs

| Item | Description |
|---|---|
| `enableHighlightOnDataChange` | Turns flashing on for the grid or a column. Grid default is `false`. |
| `highlightSettings` | Color, flash duration and fade duration. |
| `isPrimaryKey` | Column that identifies each row. |
| `flashCells` | Flashes rows, columns or cells without a data change. |
| `setCellValue` | Updates one cell by primary key and field. |
| `setRowData` | Updates a row by primary key. |
| `Highlight` module | Must be injected with `Grid.Inject(Highlight)` before the grid is created. |
| `highlightSettings.color` | Highlight color. An empty value uses the theme color. |
| `highlightSettings.flashDuration` | Milliseconds the highlight stays visible. Default `500`. |
| `highlightSettings.fadeDuration` | Milliseconds for the fade back to normal. Default `1000`. |
| `flashCells` | Method. Flashes cells without a data change. |
| Events | The live Highlight Changes page does not document any events. |

## Related References

- [Cell](cell.md#cell-value-update)
- [Row](row.md#row-data-update)
- [High Frequency Updates](high-frequency-updates.md)
- [Find and Highlight](find-and-highlight.md)
