# Tables in Syncfusion JavaScript Modern Rich Text Editor

The Modern Rich Text Editor provides comprehensive table functionality that allows users to create, edit, and format tables within editor content. Tables can be inserted through multiple methods, and offer extensive configuration options for rows, columns, headers, cell formatting, and alignment. This reference document describes all supported table actions and configurable properties.

## Table of contents

- [Supported actions](#supported-actions)
- [Properties](#properties)
- [Quick toolbar items](#quick-toolbar-items)
- [Required extension and items](#required-extension-and-items)
- [Table commands from code](#table-commands-from-code)
- [Column resize notes](#column-resize-notes)
- [Pitfalls](#pitfalls)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Configuration example](#configuration-example)
- [API references](#api-references)

## Supported actions

### Table insertion

#### Insert Table (toolbar and slash command)

Insert a new table into the editor content.

Access methods:

- Toolbar button: **Table**
- Slash command: **/table**
- Keyboard shortcut: **Ctrl+Shift+E**

Interactive Table Popup Grid:

- Displays a **3×10 grid** for quick table selection.
- Hover over cells to preview table dimensions (e.g., "3 x 2").
- Click to insert table with selected rows and columns.
- Includes "Insert Table" button to open detailed dialog.

Insert Table Dialog:

- Allows custom specification of rows and columns.
- Row range: 1–100.
- Column range: 1–50.
- Optional header row configuration.

### Row operations

#### Insert Row Before

Insert a new row above the current row in the table. Access via Quick Toolbar → **Row** dropdown menu.

#### Insert Row After

Insert a new row below the current row in the table. Access via Quick Toolbar → **Row** dropdown menu.

#### Delete Row

Remove the current row from the table. Access via Quick Toolbar → **Row** dropdown menu.

### Column operations

#### Insert Column Before

Insert a new column to the left of the current column. Access via Quick Toolbar → **Column** dropdown menu.

#### Insert Column After

Insert a new column to the right of the current column. Access via Quick Toolbar → **Column** dropdown menu.

#### Delete Column

Remove the current column from the table. Access via Quick Toolbar → **Column** dropdown menu.

### Header management

#### Toggle Header Row

Enable or disable the table header row, which applies distinct formatting to the first row. Access via Quick Toolbar → **Header** button.

### Cell formatting

#### Cell Background Color

Set or modify the background color of selected table cells. Access via Quick Toolbar → **CellBackgroundColor** (color picker).

#### Horizontal Alignment

Set the text alignment within cells: **Left**, **Center**, **Right**, or **Justify**. Access via Quick Toolbar → **Align** dropdown menu.

#### Vertical Alignment

Set the vertical alignment of cell content: **Top**, **Middle**, or **Bottom**. Access via Quick Toolbar → **VerticalAlign** dropdown menu.

### Table deletion

#### Delete Table

Remove the entire table from the editor content. Access via Quick Toolbar → **Remove** button.

## Properties

### TableSettings

Use the `tableSettings` property to configure the default behavior and interaction settings of the Modern Rich Text Editor.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `resize` | `boolean` | `true` | Enables or disables table resize drag handles. |

```ts
import { RichTextEditorUI, basicExtension, tableExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, tableExtension],
    toolbarSettings: {
        items: ['Table']
    },
    tableSettings: {
        resize: false
    },
    placeholder: 'Type something ...'
});

editor.appendTo('#editor');
```

## Quick toolbar items

The Quick Toolbar appears when a table is selected, providing quick access to common table operations. Configure which items appear in the Quick Toolbar using the `quickToolbarSettings` property.

Available table items:

- `Header` — Toggle header row button.
- `ColumnHeader` — Toggle header column button.
- `Row` — Dropdown menu (Insert Row Before, Insert Row After, Delete Row, Header Row switch).
- `Column` — Dropdown menu (Insert Column Before, Insert Column After, Delete Column, Header Column switch).
- `CellBackgroundColor` — Color picker for cell background.
- `Align` — Dropdown for horizontal alignment (Left, Center, Right, Justify).
- `VerticalAlign` — Dropdown for vertical alignment (Top, Middle, Bottom).
- `Styles` — Dropdown that toggles **Dashed Borders** and **Alternate Rows**.
- `MergeCells` — Split button: Merge Cells, Merge Right/Left/Above/Below, Horizontal/Vertical Split.
- `CellProperties` — Opens the Cell Properties dialog.
- `TableProperties` — Opens the Table Properties dialog.
- `Remove` — Delete table button.

Default configuration (`quickToolbarSettings.table`):

```ts
['Row', 'Column', '|', 'CellBackgroundColor', 'Align', 'VerticalAlign', 'Styles', '|', 'Remove']
```

`Header`, `ColumnHeader`, `MergeCells`, `CellProperties` and `TableProperties` are not in the default list; add them to `quickToolbarSettings.table`.

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, tableExtension],
    toolbarSettings: { items: ['Table'] },
    quickToolbarSettings: {
        table: ['Row', 'Column', '|', 'MergeCells', 'CellBackgroundColor', 'Align', 'VerticalAlign', '|',
            'CellProperties', 'TableProperties', 'Styles', '|', 'Remove']
    }
});
editor.appendTo('#editor');
```

See [toolbar.md](toolbar.md) for custom quick-toolbar items.

## Required extension and items

| What | Value |
| --- | --- |
| Extension | `tableExtension` (in `standardExtension`, **not** in `basicExtension`) |
| Toolbar item | `'Table'` (not in the default toolbar; add it) |
| Slash command item | `'Table'` (in the default slash items; needs `slashCommandExtension`) |
| Shortcut action | `table` (default `ctrl+shift+e`, Cmd+Shift+E on macOS); override with `keyBindings: { table: 'ctrl+alt+t' }` |

Presets never change the toolbar, so add `'Table'` to `toolbarSettings.items` even with `standardExtension`. For `basicExtension` use `extensions: [basicExtension, tableExtension]`.

## Table commands from code

`editor.commands().table()` returns a `TableCommandBuilder`. Call one configuring method, then `apply()` (returns `Promise<CommandExecutedEventArgs>`). The cursor must be inside a table for all but `insertTable`.

| Builder method | Arguments | Command name raised |
| --- | --- | --- |
| `insertTable(payload)` | `{ rows: number; columns: number; withHeaderRow?: boolean }` | `insertTable` |
| `insertRowBefore()` / `insertRowAfter()` | - | `insertRowBefore` / `insertRowAfter` |
| `deleteRow()` | - | `deleteRow` |
| `insertColumnLeft()` / `insertColumnRight()` | - | `insertColumnBefore` / `insertColumnAfter` |
| `deleteColumn()` | - | `deleteColumn` |
| `toggleHeaderRow()` / `toggleHeaderColumn()` | - | `toggleHeaderRow` / `toggleHeaderColumn` |
| `cellBackground(color)` | `string` | `tableCellBackground` |
| `horizontalAlign(value)` | `'left' \| 'center' \| 'right' \| 'justify'` | `setTableCellHorizontalAlign` |
| `verticalAlign(value)` | `'top' \| 'middle' \| 'bottom'` | `setTableCellVerticalAlign` |
| `remove()` | - | `deleteTable` |

```ts
editor.commands().table().insertTable({ rows: 3, columns: 4, withHeaderRow: true }).apply();
editor.commands().table().insertRowAfter().apply();
editor.commands().table().cellBackground('#E0F2FE').apply();
editor.commands().table().horizontalAlign('center').apply();
editor.commands().table().remove().apply();
```

Merge, split, table styles, table properties and cell properties have no builder method; they are UI-only and run as the `mergeCells` (`{ direction?: 'top' | 'right' | 'bottom' | 'left' }`), `splitCell` (`{ direction?: 'horizontal' | 'vertical' }`), `toggleTableStyle` (`{ style: 'dashedBorders' | 'alternateRows' }`), `setTableProperties` and `tableCellProperties` commands, which you can observe or cancel in `beforeCommandExecute`.

```ts
const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [standardExtension],
    beforeCommandExecute: (args: BeforeCommandExecuteEventArgs) => {
        if (args.command === 'insertTable') {
            args.value = { ...args.value, rows: Math.min(args.value.rows, 20), columns: Math.min(args.value.columns, 8) };
        }
        if (args.command === 'deleteTable' && args.isInteracted) {
            args.cancel = true;
        }
    }
});
editor.appendTo('#editor');
```

`args.source` is `'dialog'` for the grid popup and dialogs, `'quickToolbar'` for the header switches and `'api'` for `commands()` calls.

## Column resize notes

- `tableSettings.resize` is the only table setting; there is no default width, style, or max size setting.
- It is read when the table extension is bound, so set it in the constructor options.
- Table column resizing does not raise `resizeStart`, `resizing` or `resizeStop`; those fire for images, videos and the editor resize grip only.
- Table Properties and Cell Properties dialog events report `args.source === 'TableProperties'` and `'Table'` respectively; the Insert Table dialog reports `'InsertTable'`.
- To insert a table with content, use `editor.commands().insertContent().content('<table>...</table>').apply()`; there is no API to fill cells.

## Pitfalls

- No Table button: add `'Table'` to `toolbarSettings.items` and load `tableExtension`.
- Quick toolbar shows nothing: check `quickToolbarSettings.enable` is not `false` and `quickToolbarSettings.table` has items.
- Wrong builder names: use `insertColumnLeft()` / `insertColumnRight()`; there is no `insertColumnBefore()`, `mergeCells()`, `splitCell()` or `tableProperties()` builder method.
- Old API names do not exist: `Inject`/`Table`, `'CreateTable'`, `tableSettings.width`, `executeCommand('insertTable')`.

## Keyboard shortcuts

Quick keyboard access for common table operations:

| Shortcut | Action |
| --- | --- |
| **Ctrl+Shift+E** | Open Insert Table popup/dialog |
| **Arrow Keys** | Navigate within table grid selector (when popup is open) |
| **Enter** | Insert table with selected dimensions (when popup is open) |
| **Escape** | Close table popup or dialog |

## Configuration example

The following example demonstrates how to enable table support and perform common table operations such as inserting rows, columns, formatting cells, and managing table content in the Modern Rich Text Editor.

```ts
import { RichTextEditorUI, basicExtension, tableExtension } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    extensions: [basicExtension, tableExtension],
    toolbarSettings: {
        items: ['Table']
    },
    tableSettings: {
        resize: false
    },
    placeholder: 'Type something ...'
});

editor.appendTo('#editor');
```


## API references

Table configuration types, sourced from the Syncfusion EJ2 TypeScript API reference for `@syncfusion/ej2-richtexteditor-ui`.

### `TableSettings`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/tablesettings>

Configures the table insertion behavior of the Rich Text Editor.

#### Properties

- `resize` — `boolean` — Enables table resize drag handles when new tables are inserted into the editor.
  - **Defaults to `true`.**

### `TableSettingsModel`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/tablesettingsmodel>

Interface for the class `TableSettings`.

#### Properties

- `resize` — `boolean` — Enables table resize drag handles when new tables are inserted into the editor.


### `TableQuickToolbarItem`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/tablequicktoolbaritem>

Built-in items exposed by the Table Quick Toolbar.

#### Enum members

- `Row`
- `Column`
- `Header`
- `ColumnHeader`
- `MergeCells`
- `CellProperties`
- `TableProperties`
- `Styles`
- `CellBackgroundColor`
- `VerticalAlign`
- `Align`
- `Remove`
- `|`
- `CustomToolbarItem`
