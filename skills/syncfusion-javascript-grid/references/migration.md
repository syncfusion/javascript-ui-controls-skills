---
name: migration
description: 'Migration for Syncfusion Grid: enum value casing changes (camelCase to PascalCase) and Essential JS 1 to Essential JS 2 API mapping.'
---

# Migration

## Table of Contents
- [When to Use This Reference](#when-to-use-this-reference)
- [Enum Value Casing Changes](#enum-value-casing-changes)
- [Essential JS 1 to Essential JS 2 API Migration](#essential-js-1-to-essential-js-2-api-migration)
  - [Getting the Grid Instance](#getting-the-grid-instance)
  - [Sorting](#sorting)
  - [Grouping](#grouping)
  - [Filtering](#filtering)
  - [Searching](#searching)
  - [Paging](#paging)
  - [Selection](#selection)
  - [Editing](#editing)
  - [Resizing](#resizing)
  - [Reordering](#reordering)
  - [Context Menu](#context-menu)
  - [Toolbar](#toolbar)
  - [Grid Lines](#grid-lines)
  - [Templates](#templates)
  - [Row and Column Drag and Drop](#row-and-column-drag-and-drop)
  - [Frozen Rows and Columns](#frozen-rows-and-columns)
  - [Foreign Key](#foreign-key)
  - [Auto Wrap](#auto-wrap)
  - [Responsive](#responsive)
  - [State Persistence](#state-persistence)
  - [Right to Left](#right-to-left)
  - [Tooltip](#tooltip)
  - [Aggregate and Summary](#aggregate-and-summary)
  - [Grid Export](#grid-export)
  - [Columns](#columns)
  - [Row](#row)
  - [Show and Hide Columns](#show-and-hide-columns)
  - [Column Chooser](#column-chooser)
  - [Header](#header)
  - [DataSource](#datasource)
  - [Print](#print)
  - [Scrolling](#scrolling)
  - [Primary Key](#primary-key)
  - [Grid (General)](#grid-general)

## When to Use This Reference

- Fix enum string values that stopped working (for example `'single'` now `'Single'`)
- Move a Grid from Essential JS 1 (`ej.Grid`, jQuery) to Essential JS 2 (`Grid` from `@syncfusion/ej2-grids`)
- Find the EJ2 name for an EJ1 property, method or event
- Check if an EJ1 API has no EJ2 equivalent ("Not Applicable")

## Enum Value Casing Changes

Enum string values moved from camelCase/lowercase to PascalCase. Update every string you pass to the Grid.

| Enum Name | Old value → New value |
| --- | --- |
| SelectionType | single → Single; multiple → Multiple |
| SelectionMode | cell → Cell; row → Row; both → Both |
| CellSelectionMode | flow → Flow; box → Box |
| EditMode | normal → Normal; dialog → Dialog; batch → Batch |
| TextAlign | left → Left; right → Right; center → Center; justify → Justify |
| GridLine | both → Both; none → None; horizontal → Horizontal; vertical → Vertical; default → Default |
| PrintMode | allPages → AllPages; currentPage → CurrentPage |
| FilterType | filterbar → FilterBar; excel → Excel; menu → Menu; checkbox → CheckBox |
| FilterBarMode | onenter → OnEnter; immediate → Immediate |
| AggregateType | sum → Sum; average → Average; max → Max; min → Min; count → Count; truecount → TrueCount; falsecount → FalseCount; custom → Custom |
| WrapMode | both → Both; header → Header; content → Content |
| MultipleExportType | appendtosheet → AppendToSheet; newsheet → NewSheet |
| ToolbarItems | add → Add; delete → Delete; update → Update; cancel → Cancel; edit → Edit; search → Search; columnchooser → ColumnChooser; print → Print; pdfexport → PdfExport; excelexport → ExcelExport; csvexport → CsvExport; wordexport → WordExport |
| ClipMode | clip → Clip; ellipsis → Ellipsis; ellipsiswithtooltip → EllipsisWithTooltip |
| CommandButtonType | edit → Edit; delete → Delete; save → Save; cancel → Cancel |
| ContextMenuItem | autoFitAll → AutoFitAll; autoFit → AutoFit; group → Group; ungroup → Ungroup; edit → Edit; delete → Delete; save → Save; cancel → Cancel; copy → Copy; pdfExport → PdfExport; excelExport → ExcelExport; csvExport → CsvExport; sortAscending → SortAscending; sortDescending → SortDescending; firstPage → FirstPage; prevPage → PrevPage; lastPage → LastPage; nextPage → NextPage |
| ColumnMenuItem | autoFitAll → AutoFitAll; autoFit → AutoFit; group → Group; ungroup → Ungroup; sortAscending → SortAscending; sortDescending → SortDescending; columnChooser → ColumnChooser; filter → Filter |
| PdfPageSize | letter → Letter; note → Note; legal → Legal; a0–a9 → A0–A9; b0–b5 → B0–B5; archa → Archa; archb → Archb; archc → Archc; archd → Archd; arche → Arche; flsa → Flsa; halfletter → HalfLetter; letter11x17 → Letter11x17; ledger → Ledger |
| PageOrientation | landscape → Landscape; portrait → Portrait |
| ContentType | image → Image; line → Line; pagenumber → PageNumber; text → Text |
| PdfPageNumberType | lowerlatin → LowerLatin; lowerroman → LowerRoman; upperlatin → UpperLatin; upperroman → UpperRoman; numeric → Numeric; arabic → Arabic |
| PdfDashStyle | solid → Solid; dash → Dash; dot → Dot; dashdot → DashDot; dashdotdot → DashDotDot |
| PdfHAlign | left → Left; right → Right; center → Center; justify → Justify |
| PdfVAlign | top → Top; bottom → Bottom; middle → Middle |
| ExportType | currentpage → CurrentPage; allpages → AllPages |
| ExcelHAlign | left → Left; right → Right; center → Center; fill → Fill |
| ExcelVAlign | top → Top; bottom → Bottom; center → Center; justify → Justify |
| BorderLineStyle | thin → Thin; thick → Thick |

Example:

```ts
// Old
selectionSettings: { type: 'single', mode: 'row' }
// New
selectionSettings: { type: 'Single', mode: 'Row' }
```

## Essential JS 1 to Essential JS 2 API Migration

This part maps the Grid API from Essential JS 1 (EJ1) to Essential JS 2 (EJ2). "Not Applicable" means EJ2 has no equivalent.

### Getting the Grid Instance

| | EJ1 | EJ2 |
| --- | --- | --- |
| Create | `new ej.Grid($("#Grid"), { ... })` | `let grid: Grid = new Grid({ ... }); grid.appendTo('#Grid');` |
| Get instance | `$("#Grid").data("ejGrid")` | `(document.getElementById('Grid') as any).ej2_instances[0]` |
| Feature modules | Built in | Inject with `Grid.Inject(Sort, Page, ...)`. Some methods live on a module, such as `groupModule`, `selectionModule`, `editModule`, `searchModule`. |

```ts
// EJ1
var gridObj = $("#Grid").data("ejGrid");
// EJ2
var gridObj = document.getElementById('Grid').ej2_instances[0];
```

### Sorting

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `allowSorting: true` | `allowSorting: true` |
| Clear sorted columns | `clearSorting()` | `clearSorting()` |
| Get sorted column by field | `getsortColumnByField(field)` | Iterate `sortSettings.columns` by field name |
| Remove sorted column | `removeSortedColumns(fieldName)` | `removeSortColumn("OrderID")` |
| Sort by method | `sortColumn(columnName, [sortingDirection])` | `sortColumn(columnName, Direction)`, e.g. `sortColumn("OrderID", "ascending")` |

### Grouping

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `allowGrouping: true` | `allowGrouping: true` |
| Initial grouped columns | `groupSettings.groupedColumns: ["OrderID", "CustomerID"]` | `groupSettings.columns: ["OrderID", "CustomerID"]` |
| Caption template | `groupSettings.captionFormat: "#template"` | `groupSettings.captionTemplate: '#template'` |
| Show drop area | `groupSettings.showDropArea` | `groupSettings.showDropArea` |
| Collapse all | `collapseAll()` | `groupModule.collapseAll()` |
| Expand all | `expandAll()` | `groupModule.expandAll()` |
| Expand/collapse a row | `expandCollapse($target)` | `groupModule.expandCollapseRows(gridObj.getContent().querySelectorAll('.e-recordplusexpand')[0])` |
| Collapse group drop area | `collapseGroupDropArea()` | Not Applicable |
| Expand group drop area | `expandGroupDropArea()` | Not Applicable |
| Group by method | `groupColumn(fieldName)` | `groupColumn(fieldName)` |
| Ungroup by method | `ungroupColumn(fieldName)` | `ungroupColumn(fieldName)` |

### Filtering

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `allowFiltering: true` | `allowFiltering: true` |
| Menu filter | `filterSettings.filterType: "menu"` | `filterSettings.type: 'Menu'` |
| Excel filter | `filterSettings.filterType: "excel"` | `filterSettings.type: 'Excel'` |
| Clear filters | `clearFiltering(field)` (field optional) | `clearFiltering()` |
| Filter by method | `filterColumn(fieldName, filterOperator, filterValue, predicate, [matchcase], [actualFilterValue])` | `filterByColumn(fieldName, filterOperator, filterValue, predicate, matchCase, ignoreAccent, actualFilterValue, actualOperator)`, e.g. `filterByColumn("OrderID", "equal", 10248)` |
| Filter by collection | `filterColumn([{ field, operator, value, predicate, matchcase }, ...])` | `filterSettings.columns: [{ field: 'ShipCity', matchCase: false, operator: 'startswith', predicate: 'and', value: 'reims' }]` |
| Get filtered records | `getFilteredRecords()` | Not Applicable |

### Searching

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `showToolbar: true, toolbarItems: ["search"], allowSearching: true` | `toolbar: ['Search']` |
| Clear search | `clearSearching()` | `searchModule.search("")` |
| Search a value | `search(searchString)` | `searchModule.search("France")` |

### Paging

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `allowPaging: true` | `allowPaging: true` |
| Customize | `pageSettings: { pageSize: 8, pageSizeList: [5, 10], pageCount: 3 }` | `pageSettings: { pageSize: 8, pageSizes: [5, 10] }` |
| Change page size | `changePageSize(7)` | Set `pageSettings.pageSize = 7` |
| Current page index | `getCurrentIndex()` | `pageSettings.currentPage` |
| Get pager element | `getPager()` | `getPager()` |
| Go to page | `gotoPage(3)` | `gotoPage(3)` |
| Page size from parent height | `calculatePageSizeByParentHeight(400)` | Not Applicable |

### Selection

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `allowSelection: true` | `allowSelection: true` |
| Single / Multiple | `selectionType: "single"` / `"multiple"` | `selectionSettings.type: 'Single'` / `'Multiple'` |
| Row / Cell mode | `selectionSettings.selectionMode: ["row"]` / `["cell"]` | `selectionSettings.mode: 'Row'` / `'Cell'` |
| Clear cell selection | `clearCellSelection()` | `selectionModule.clearCellSelection()` |
| Clear column selection | `clearColumnSelection([index])` | Not Applicable |
| Get selected records | `getSelectedRecords()` | `getSelectedRecords()` |
| Get selected rows | `getSelectedRows()` | `getSelectedRows()` |
| Select cells | `selectCells([[1, [4, 3, 2]]])` | `selectionModule.selectCells([{ rowIndex: 0, cellIndexes: [0] }, { rowIndex: 1, cellIndexes: [1] }])` |
| Select rows | `selectRows(1, 4)` | `selectionModule.selectRows([0, 2])` |

Events:

| EJ1 event | EJ2 event |
| --- | --- |
| `cellSelected`, `cellSelecting`, `cellDeselected`, `cellDeselecting` | Same names |
| `rowSelected`, `rowSelecting`, `rowDeselected`, `rowDeselecting` | Same names |
| `columnSelected`, `columnSelecting`, `columnDeselected`, `columnDeselecting` | Not Applicable |

### Editing

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `editSettings: { allowEditing, allowAdding, allowDeleting }` | Same |
| Inline / Dialog / Batch | `editSettings.editMode: "normal"` / `"dialog"` / `"batch"` | `editSettings.mode: 'Normal'` / `'Dialog'` / `'Batch'` |
| Add record | `addRecord([data, [serverChange]])` | `addRecord(data?, index?)` |
| Batch cancel | `batchCancel()` | Not Applicable |
| Batch save | `batchSave()` | `editModule.batchSave()` |
| Save cell | `saveCell([preventSaveEvent])` | `editModule.saveCell()` |
| End edit | `endEdit()` | `endEdit()` |
| Cancel edit | `cancelEdit()` | `closeEdit()` |
| Delete record | `deleteRecord(fieldName, data)` | `deleteRecord(field?, data?)` |
| Delete row | `deleteRow($tr)` | `deleteRow(tr)`, e.g. `grid.deleteRow(grid.getContentTable().querySelector("tbody").firstChild)` |
| Edit cell (batch) | `editCell(index, fieldName)` | `editModule.editCell(0, "CustomerID")` |
| Form validation | `editFormValidate()` | `editModule.formObj.validate()` |
| Get batch changes | `getBatchChanges()` | `editModule.getBatchChanges()` |
| Refresh batch changes | `refreshBatchEditChanges()` | Not Applicable |
| Default data for add | `setDefaultData(defaultData)` | `editModule.addRecord({ OrderID: 10000 })` |
| Start edit | `startEdit($tr)` | `startEdit()`, e.g. `startEdit(gridObj.selectRow(0))` |
| Update record | `updateRecord(fieldName, data)` | Not Applicable |
| Current edit cell data | `getCurrentEditCellData()` | `editModule.getCurrentEditCellData()` |
| Set cell value | `setCellText(0, 1, "France")` | `setCellValue(key, field, value)`, e.g. `setCellValue(10248, "CustomerID", "A")` |

Events:

| EJ1 event | EJ2 event |
| --- | --- |
| `batchAdd`, `batchDelete`, `beforeBatchAdd`, `beforeBatchDelete`, `beforeBatchSave` | Same names |
| `beginEdit`, `cellEdit`, `cellSave` | Same names |
| `endAdd`, `endDelete`, `endEdit` | `actionComplete` |

### Resizing

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `allowResizing: true` | `allowResizing: true` |
| Resize by method | `resizeColumns(column, width)` | Set `columns[1].width = 100`, then call `refresh()` |
| Resize starts | `resizeStart` | `resizeStart` |
| Column resized | `resized` | `resizeStop` |
| Resize ends | `resizeEnd` | Not Applicable |

### Reordering

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `allowReordering: true` | `allowReordering: true` |
| Reorder columns | `reorderColumns(from, to)` | `reorderColumns(from, to)` |
| Reorder rows | `reorderRows(indexes, toIndex)` | Not Applicable |

### Context Menu

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `contextMenuSettings: { enableContextMenu: true }` | `contextMenuItems: ['AutoFit', 'AutoFitAll']` |
| Item clicked | `contextClick` | `contextMenuClick` |
| Menu opens | `contextOpen` | `contextMenuOpen` |

### Toolbar

EJ1 uses `showToolbar: true` with `toolbarItems: [ej.Grid.ToolBarItems.X]`. EJ2 uses `toolbar: ['X']`.

| Item | EJ1 | EJ2 |
| --- | --- | --- |
| Print | `ToolBarItems.PrintGrid` | `'Print'` |
| Add, Edit, Delete, Update, Cancel | `ToolBarItems.Add` etc. | `'Add'`, `'Edit'`, `'Delete'`, `'Update'`, `'Cancel'` |
| ExcelExport | `ToolBarItems.ExcelExport` | `'ExcelExport'` |
| PdfExport | `ToolBarItems.PdfExport` | `'PdfExport'` |
| WordExport | `ToolBarItems.WordExport` | Not Applicable |
| Refresh toolbar | `refreshToolbar()` | Not Applicable |
| Item clicked event | `toolbarClick` | `toolbarClick` |

### Grid Lines

| EJ1 | EJ2 |
| --- | --- |
| `gridLines: ej.Grid.GridLines.Both` | `gridLines: 'Default'` |

### Templates

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Detail template | `detailsTemplate: "#detailsTemplate"` | `detailTemplate: '#detailtemplate'` |
| Row template | `rowTemplate` | `rowTemplate` |
| Refresh template | `refreshTemplate()` | Not Applicable |
| Detail collapse | `detailsCollapse` | Not Applicable |
| Detail row initialized | `detailsDataBound` | Not Applicable |
| Detail expand | `detailsExpand` | `detailDataBound` |
| Template refresh | `templateRefresh` | Not Applicable |

### Row and Column Drag and Drop

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable row drag | `allowRowDragAndDrop: true` | `allowRowDragAndDrop: true, rowDropSettings: { targetID: 'DestGrid' }` |
| Row events | `rowDrag`, `rowDragStart`, `rowDrop` | Same names |
| Before row drop | `beforeRowDrop` | Not Applicable |
| Column drag events | `columnDrag`, `columnDragStart`, `columnDrop` | Not Applicable |

### Frozen Rows and Columns

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Freeze | `allowScrolling: true, scrollSettings: { frozenRows: 2, frozenColumns: 2 }` | `frozenColumns: 2, frozenRows: 2` |
| Freeze a column | `columns.isFrozen: true` | `columns.isFrozen: true` |

### Foreign Key

| EJ1 | EJ2 |
| --- | --- |
| `{ field: "EmployeeID", foreignKeyField: "EmployeeID", foreignKeyValue: "FirstName", dataSource: window.employeeView, headerText: "First Name" }` | `{ field: 'EmployeeID', headerText: 'Employee Name', width: 150, foreignKeyValue: 'FirstName', dataSource: employeeData }` |

### Auto Wrap

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Enable | `allowTextWrap: true` | `allowTextWrap: true` |
| Wrap mode | `textWrapSettings: { wrapMode: "both" }` (also `"header"`, `"content"`) | `textWrapSettings: { wrapMode: 'Both' }` (also `'Header'`, `'Content'`) |

### Responsive

| EJ1 | EJ2 |
| --- | --- |
| `isResponsive: true, enableResponsiveRow: true` | Not Applicable (see [responsive-adaptive.md](responsive-adaptive.md)) |

### State Persistence

| EJ1 | EJ2 |
| --- | --- |
| `enablePersistence: true` | `enablePersistence: true` (see [state-management.md](state-management.md)) |

### Right to Left

| EJ1 | EJ2 |
| --- | --- |
| `enableRTl: true` | `enableRtl: true` |

### Tooltip

| EJ1 | EJ2 |
| --- | --- |
| `columns: [{ field, clipMode: ej.Grid.ClipMode.EllipsisWithTooltip }]` (also `Ellipsis`, `Clip`) | `columns: [{ field: 'ShipCity', clipMode: 'EllipsisWithTooltip' }]` (also `'Ellipsis'`, `'Clip'`) |

### Aggregate and Summary

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Footer aggregate | `showSummary: true, summaryRows: [{ title: "Sum", summaryColumns: [{ summaryType, displayColumn, dataMember, format }] }]` | `aggregates: [{ columns: [{ type: 'Sum', field: 'Freight', footerTemplate: 'Sum: ${Sum}' }] }]` |
| Caption aggregate | `summaryRows: [{ showCaptionSummary: true, ... }]` | `aggregates: [{ columns: [{ type: 'Sum', field: 'Freight', groupCaptionTemplate: 'Max: ${Max}' }] }]` |
| Get summary values | `getSummaryValues(summaryCol, summaryData)` | Not Applicable |

### Grid Export

| EJ1 | EJ2 |
| --- | --- |
| `addIgnoreOnExport(propertyNames)` | Not Applicable |

### Columns

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Add/remove columns | `columns("OrderID", "remove")`, `columns("CustomerID", "add")` | Reset the `columns` property, e.g. `gridObj.columns = [{field:"OrderID"}, {field:"CustomerId"}, {field:"ShipAddress"}]` |
| By field | `getColumnByField(fieldName)` | `getColumnByField(fieldName)` |
| By header text | `getColumnByHeaderText(headerText)` | Iterate `gridObj.columns` by `headerText` |
| By index | `getColumnByIndex(columnIndex)` | `getColumnByIndex(columnIndex)` |
| Field names | `getColumnFieldNames()` | `getColumnFieldNames()` |
| Index by field | `getColumnIndexByField(fieldName)` | `getColumnIndexByField(fieldName)` |
| Index by header text | `getColumnIndexByHeaderText(headerText, [field])` | Iterate `gridObj.columns` by `headerText` |
| Set widths | `setWidthToColumns()` | `widthService.setWidthToColumns()` |
| Header text by field | `getHeaderTextByFieldName()` | Not Applicable |
| Hidden column names | `getHiddenColumnNames()` | Not Applicable |
| Visible columns | `getVisibleColumnNames()` | `getVisibleColumns()` |
| Select columns | `selectColumns(fromIndex)`, `selectColumns(columnIndex, [toIndex])` | Not Applicable |

### Row

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Hover | `enableRowHover` | `enableHover` |
| Row height | `getRowHeight()` | `getRowHeight()` |
| Refresh row height | `rowHeightRefresh()` | Not Applicable |
| Index by row element | `getIndexByRow($tr)` | Not Applicable |
| Row by index | `getRowByIndex(from, to)` | `getRowByIndex(1)` |
| Rendered rows | `getRows()` | `getRows()` |
| Row hover event | `rowHover` | Not Applicable |

### Show and Hide Columns

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Hide | `hideColumns("Order ID")` | `hideColumns("Order ID")` |
| Show | `showColumns("Order ID")` | `showColumns("Order ID")` |

### Column Chooser

| EJ1 | EJ2 |
| --- | --- |
| `showColumnChooser: true`, `columns: [{ field: 'CustomerID', showInColumnChooser: false }]` | `showColumnChooser: true, toolbar: ['ColumnChooser'], columns: [{ field: 'CustomerID', showInColumnChooser: false }]` |

### Header

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Refresh header | `refreshHeader()` | `refreshHeader()` |
| Merge header cell info | `mergeHeaderCellInfo` | Not Applicable |
| Merge cell info | `mergeCellInfo` | Not Applicable |

### DataSource

| EJ1 | EJ2 |
| --- | --- |
| `dataSource(newdataSource, [templateRefresh])` (method) | `dataSource` property: `gridObj.dataSource = newdataSource` |

### Print

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Print | `print()` | `print()` |
| Before print | `beforePrint` | `beforePrint` |

### Scrolling

| EJ1 | EJ2 |
| --- | --- |
| `getScrollObject()` | `scrollModule` property |

### Primary Key

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Set | `columns: [{ field: "OrderID", isPrimaryKey: true }]` | Same |
| Get names | `getPrimaryKeyFieldNames()` | `getPrimaryKeyFieldNames()` |

### Grid (General)

| Behavior | EJ1 | EJ2 |
| --- | --- | --- |
| Browser details | `getBrowserDetails()` | Use the `Browser` class from `ej2-base` |
| Set dimension | `setDimension(height, width)` | Not Applicable |
| Phone max width | `setPhoneModeMaxWidth(value)` | Not Applicable |
| Render | `render()` | `render()` |
| Reset model collections | `resetModelCollections()` | Not Applicable |
| Destroy | `destroy()` | `destroy()` |
| Content element | `getContent()` | `getContent()` |
| Content table | `getContentTable()` | `getContentTable()` |
| Current view data | `getCurrentViewData()` | `getCurrentViewRecords()` |
| Data row | `getDataByIndex(rowIndex)` | `getDataRows()` |
| Field name by header text | `getFieldNameByHeaderText(headerText)` | Not Applicable |
| Footer content | `getFooterContent()` | `getFooterContent()` |
| Footer table | `getFooterTable()` | `getFooterContentTable()` |
| Header content | `getHeaderContent()` | `getHeaderContent()` |
| Header table | `getHeaderTable()` | `getHeaderTable()` |
| Refresh content | `refreshContent()` | `contentModule.refreshContentRows()` |
| Refresh data | `refreshData()` | Not Applicable |

Events:

| EJ1 event | EJ2 event |
| --- | --- |
| `queryCellInfo`, `rowDataBound` | Same names |
| `actionBegin`, `actionComplete`, `actionFailure` | Same names |
| `dataBound`, `load` | Same names |
| `destroy` | `destroyed` |
| `create` | `created` |
| `recordClick` | Not Applicable |
| `rightClick` | Not Applicable |
| `recordDoubleClick` | `recordDoubleClick` |

## Related References

- [Getting Started](getting-started.md)
- [Modules](modules.md)
- [Events Catalog](events-catalog.md)
- [API Reference](api-reference.md)
