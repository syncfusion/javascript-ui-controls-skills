# ListBox Virtualization

Virtualization lets the ListBox handle large datasets by rendering only the items that fall inside the visible area. As the user scrolls, items are swapped in and out of the DOM. This reduces DOM node count, improves scrolling performance, and lowers memory use.

## Table of Contents

- [How It Works](#how-it-works)
- [Enable Virtualization](#enable-virtualization)
- [Virtualization with Selection and Checkboxes](#virtualization-with-selection-and-checkboxes)
- [Virtualization with Filtering](#virtualization-with-filtering)
- [Programmatic Updates](#programmatic-updates)
- [Troubleshooting](#troubleshooting)

---

## How It Works

- You must inject the `VirtualScroll` module with `ListBox.Inject(VirtualScroll)` before creating the ListBox. Without it, virtualization does not run.
- `enableVirtualization: true` **and** a fixed `height` must both be set. Without `height`, the ListBox renders every item and virtualization is not applied.
- Scrolling is handled by the engine, so do not add your own scroll container around the ListBox.

## Enable Virtualization

```ts
import { ListBox, VirtualScroll } from '@syncfusion/ej2-dropdowns';

ListBox.Inject(VirtualScroll);

const largeData: { id: number; name: string }[] = Array.from(
  { length: 100000 },
  (_, i) => ({ id: i + 1, name: `Item ${i + 1}` })
);

const listBox: ListBox = new ListBox({
  dataSource: largeData,
  fields: { text: 'name', value: 'id' },
  height: '300px',
  enableVirtualization: true
});

listBox.appendTo('#listbox');
```

```html
<div id="listbox"></div>
```

## Virtualization with Selection and Checkboxes

Selection works the same way with virtualization on.

```ts
import { ListBox, VirtualScroll, CheckBoxSelection } from '@syncfusion/ej2-dropdowns';

ListBox.Inject(VirtualScroll);
ListBox.Inject(CheckBoxSelection);

const listBox: ListBox = new ListBox({
  dataSource: largeData,
  fields: { text: 'name', value: 'id' },
  height: '300px',
  enableVirtualization: true,
  value: [1, 2, 3],
  selectionSettings: { showCheckbox: true, showSelectAll: true }
});

listBox.appendTo('#listbox');
```

`CheckBoxSelection` is needed only for checkboxes. Virtualization needs `VirtualScroll`.

## Virtualization with Filtering

Enable the filter bar as usual. Filtering works with virtualization:

```ts
const listBox: ListBox = new ListBox({
  dataSource: largeData,
  fields: { text: 'name', value: 'id' },
  height: '300px',
  enableVirtualization: true,
  allowFiltering: true
});
```

## Programmatic Updates

Use the normal ListBox methods. Virtualization updates the view for you.

```ts
listBox.addItems([{ id: 100001, name: 'New item' }]);
listBox.removeItems([{ id: 1, name: 'Item 1' }]);
listBox.selectAll(true);
```

Read the full current data with `getDataList()` when you need every item, not only the rendered ones.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| All items render, no virtualization | `VirtualScroll` not injected | Call `ListBox.Inject(VirtualScroll)` before instantiation |
| All items render, no virtualization | `height` not set | Set a fixed `height`, for example `'300px'` |
| Virtualization has no effect on a short list | List fits the viewport | Expected. Virtualization matters for large lists |
| Checkboxes missing | `CheckBoxSelection` not injected | Call `ListBox.Inject(CheckBoxSelection)` before instantiation |
| Custom scrolling wrapper breaks scrolling | Extra scroll container around the ListBox | Remove the wrapper and use the ListBox `height` |
