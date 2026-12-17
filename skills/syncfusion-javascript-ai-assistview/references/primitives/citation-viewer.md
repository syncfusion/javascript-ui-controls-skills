# Citation Viewer primitive

This guide covers `CitationViewerPrimitive` from `@syncfusion/ej2-interactive-chat`. It shows the sources behind an answer: each source has a title, site or document name, the quoted passage and optional page regions, and users can move between sources. Use it in the AI AssistView or in your own interface.

---

## Table of Contents
- [Overview](#overview)
- [Constructor and destroy](#constructor-and-destroy)
- [Attaching to an Answer: CitationViewerPrimitive.attach](#attaching-to-an-answer-citationviewerprimitiveattach)
- [Data Model: CitationSource, CitationRegion and CitationMetadataItem](#data-model-citationsource-citationregion-and-citationmetadataitem)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Basic Example](#basic-example)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [UG and Source Differences](#ug-and-source-differences)

---

## Overview

`CitationViewerPrimitive` renders citation pills and a surface that shows one source at a time, a list of all sources, or a preview. The viewer reads its sources from the `sources` property. It can also be attached to rendered answer text, where it replaces `[n]` markers with pills.

---

## Constructor and destroy

```typescript
new CitationViewerPrimitive(options?: CitationViewerPrimitiveModel, element?: string | HTMLElement)
```

`options` holds the initial property values and event handlers. `element` is the host element or its id; call `appendTo()` to render.

```typescript
viewer.destroy();
```

`destroy()` closes the surface, removes the rendered parts and listeners, and calls the base destroy. It does nothing when already destroyed.

---

## Attaching to an Answer: CitationViewerPrimitive.attach

```typescript
static attach(container: HTMLElement, sources?: CitationSourceModel[], options?: CitationAttachOptions): CitationAttachment
```

`attach` scans a rendered answer element for citation markers and turns each one into a pill that opens the matching source. The default marker pattern matches `[1]`, `[1, 2]`, `[1-3]` and short alphanumeric labels such as `[A1]`. A source is matched by its `index`, or by its position when `index` is not set.

`CitationAttachOptions` extends the primitive properties and adds:

| Option | Type | Description |
|---|---|---|
| `markers` | `'Brackets' \| 'Attributes' \| 'Links' \| 'All' \| 'Both' \| 'DataAttribute' \| ('Brackets' \| 'Attributes' \| 'Links')[]` | Which marker forms are recognised. |
| `markerPattern` | `RegExp \| string` | Pattern for bracket markers. Replaces the default. |
| `linkFilter` | `'External' \| 'All' \| (anchor: HTMLAnchorElement) => boolean` | Which links are treated as citations. Default `'External'`. |
| `linkDisplay` | `'Replace' \| 'After'` | Whether a link is replaced by the pill or followed by it. Default `'After'`. |

The returned `CitationAttachment` has:

| Member | Type | Description |
|---|---|---|
| `instances` | `CitationViewerPrimitive[]` | The viewers created for the markers. |
| `sources` | `CitationSourceModel[]` | The sources in use. |
| `update(sources?)` | `CitationAttachment` | Refreshes the pills with new sources. |
| `destroy()` | `void` | Restores the answer and removes the viewers. |

Calling `attach` again on the same container with the same options updates the existing attachment. With different options, the earlier attachment is destroyed first.

---

## Data Model: CitationSource, CitationRegion and CitationMetadataItem

**CitationSource** (`sources`)

| Property | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique source id. |
| `index` | `number` | `null` | Number shown in the `[n]` marker. Matches the marker. |
| `title` | `string` | `''` | Source title. |
| `url` | `string` | `''` | Link to the source. |
| `siteName` | `string` | `''` | Site name, used by `pillLabel: 'SiteName'`. |
| `iconUrl` | `string` | `''` | Icon of the site. |
| `documentName` | `string` | `''` | Document name for file sources. |
| `page` | `number` | `null` | Page number in the document. |
| `section` | `string` | `''` | Section heading. |
| `quote` | `string` | `''` | Quoted passage. |
| `contextBefore` / `contextAfter` | `string` | `''` | Text before and after the quote. |
| `previewUrl` | `string` | `''` | Preview image or page URL. |
| `region` | `CitationRegion` | `{}` | One highlighted region. |
| `regions` | `CitationRegion[]` | `[]` | Highlighted regions. |
| `publishedAt` | `string` | `''` | Publication date text. |
| `score` | `number` | `null` | Relevance score. |
| `retrievedAt` | `string \| number` | `null` | Retrieval time. |
| `chunkId` | `string` | `''` | Id of the retrieved chunk. |
| `indexName` | `string` | `''` | Name of the search index. |
| `metadata` | `CitationMetadataItem[]` | `[]` | Extra label and value pairs. |
| `loading` | `boolean` | `false` | Shows a loading state for the source. |
| `error` | `string` | `''` | Error text shown for the source. |

**CitationRegion**: `page: number` (default `null`), `x`, `y`, `width`, `height` (each `number`, default `0`).

**CitationMetadataItem**: `label: string` and `value: string` (each default `''`).

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `sources` | `CitationSource[]` | `[]` | Sources shown. |
| `pillLabel` | `'Title' \| 'SiteName' \| 'Index'` | `'Title'` | Text of each citation pill. |
| `openOnHover` | `boolean` | `true` | Opens the viewer when a pill is hovered. |
| `hoverDelay` | `number` | `300` | Milliseconds before a hover opens the viewer. |
| `showMetadata` | `boolean` | `true` | Shows each source's metadata. |
| `showContext` | `boolean` | `true` | Shows the text around the quote. |
| `showRegion` | `boolean` | `true` | Highlights the source's regions. |
| `pageLinkFormat` | `string` | `'#page={page}'` | Format of the link to a page. `{page}` is replaced. |
| `popupMode` | `FloatingMode` | `'Auto'` | How the surface is positioned and layered. |
| `popupContainer` | `string \| HTMLElement` | `null` | Element the surface is appended to. |
| `popupWidth` | `string` | `''` | Width of the surface. |
| `listIconCss` | `string` | `''` | CSS class of the list icon. |
| `previousIconCss` / `nextIconCss` | `string` | `''` | CSS classes of the navigation icons. |
| `closeIconCss` / `openIconCss` | `string` | `''` | CSS classes of the close and open icons. |

---

## Events

| Event | Argument type | Fires when |
|---|---|---|
| `created` | `Object` | The primitive has been rendered. |
| `beforeOpen` | `CitationBeforeOpenEventArgs` | The viewer is about to open. |
| `opened` | `CitationOpenEventArgs` | The viewer has opened. |
| `closed` | `CitationCloseEventArgs` | The viewer has closed. |
| `sourceChange` | `CitationSourceChangeEventArgs` | The shown source changes. |
| `sourceOpen` | `CitationSourceOpenEventArgs` | The user opens the original source. |

**Argument fields**

- `CitationBeforeOpenEventArgs`: `trigger: 'Hover' \| 'Focus' \| 'LongPress' \| 'Click' \| 'Keyboard' \| 'Method'`, `view: CitationView`, `index: number`, `source`, `cancel: boolean`.
- `CitationOpenEventArgs`: `view: CitationView`, `index: number`, `pinned: boolean`.
- `CitationCloseEventArgs`: `view: CitationView`, `index: number`, `reason: 'Close' \| 'Esc' \| 'Outside' \| 'PointerLeave' \| 'Blur' \| 'OtherOpened' \| 'Method' \| 'Scrim' \| 'Swipe' \| 'SourcesChanged'`.
- `CitationSourceChangeEventArgs`: `previousIndex`, `index`, `source`, `isInteracted`.
- `CitationSourceOpenEventArgs`: `source`, `url: string`, `page: number`, `cancel: boolean`.

`CitationView` is `'Preview' | 'List' | 'Detail'`. Set `cancel = true` in `beforeOpen` or `sourceOpen` to stop the action.

---

## Methods

| Method | Returns | Description |
|---|---|---|
| `open(index?)` | `void` | Opens the viewer at the source with `index`, or the first source. |
| `close()` | `void` | Closes the viewer. |
| `next()` | `void` | Shows the next source. |
| `previous()` | `void` | Shows the previous source. |
| `showList()` | `void` | Shows the list of all sources. |
| `destroy()` | `void` | Removes the primitive and its listeners. |
| `closeSurface(reason, restoreFocus)` | `void` | Closes the surface with a close reason and optionally restores focus. Public in the source; not in the user guide. |

`CitationViewerPrimitive.attach(container, sources?, options?)` is the static method described above.

---

## Templates

| Template | Default | Used for |
|---|---|---|
| `pillTemplate` | `null` | Content of each citation pill. |
| `previewTemplate` | `null` | Content of the preview. |
| `listItemTemplate` | `null` | Content of each row in the list. |
| `detailTemplate` | `null` | Content of the detail view. |
| `metadataTemplate` | `null` | Content of the metadata area. |

A template is a string or a function.

---

## Basic Example

```typescript
import { CitationViewerPrimitive } from '@syncfusion/ej2-interactive-chat';

let sources: any[] = [
    {
        id: 'handbook', index: 1, title: 'Employee handbook', siteName: 'Contoso HR',
        url: 'https://docs.contoso.com/hr/handbook.pdf', page: 14, section: 'Returns',
        quote: 'Store credit is issued for opened items.', score: 0.92
    },
    {
        id: 'faq', index: 2, title: 'Returns policy FAQ', siteName: 'Contoso Support',
        url: 'https://support.contoso.com/returns-faq', section: 'Refunds',
        quote: 'Opened items are refunded as store credit.', score: 0.81
    }
];

let answer: HTMLElement = document.getElementById('placeholder');
answer.textContent = 'Returns are accepted within 30 days of purchase. Opened items receive store credit [1][2].';
CitationViewerPrimitive.attach(answer, sources, { showMetadata: false });
```

To show a standalone viewer, pass the same sources to `sources` and use `appendTo()`:

```typescript
import { CitationViewerPrimitive } from '@syncfusion/ej2-interactive-chat';

let viewer: CitationViewerPrimitive = new CitationViewerPrimitive({ sources: sources, pillLabel: 'SiteName' });
viewer.appendTo('#viewer');
viewer.open(2);
```

---

## Default Behaviour

- `attach` replaces each recognised marker with a pill. Pills are created from the sources whose `index` matches the marker number.
- Hovering a pill opens the viewer after `hoverDelay` milliseconds when `openOnHover` is `true`.
- `open()` with no index shows the first source. `next()` and `previous()` move through the sources in order.
- Changing `sources` closes an open viewer with reason `SourcesChanged`.
- A marker with no matching source is left as text. Duplicate source indexes and an invalid `markerPattern` are reported with a console warning.

---

## Edge Cases

- **Empty sources:** `open()` shows nothing useful; `attach` with no sources leaves markers as text.
- **Unmatched marker:** a `[n]` with no source of that index is not replaced.
- **Source with no `url`:** `sourceOpen` still fires, with `url` set to the empty string.
- **Repeated `attach`:** the same container and options update the existing attachment; different options destroy and recreate it.
- **Cancelled open:** `cancel = true` in `beforeOpen` keeps the viewer closed.

---

## Restrictions

- The primitive does not fetch sources. The application supplies the `sources` array from its retrieval step.
- `attach` changes the answer's markup. Call `destroy()` on the returned attachment to restore the original text before the answer is re-rendered.
- Regions are drawn on the source's own preview; the primitive does not render the document itself.

---

## Best Practices

- Use the source `index` that matches the marker numbers in the answer text, so each marker opens the right source.
- Keep `quote` short; the viewer shows it in full.
- Set `showMetadata: false` or `showContext: false` when the answer is space-limited.
- Call `destroy()` on the attachment and on the primitive when the answer is removed.

---

## UG and Source Differences

- **`regions` and `metadata` (conflict):** the user guide lists `regions` and `metadata` as properties of the primitive. In the source they are properties of each `CitationSource`. The primitive has `sources` and the display properties only. This guide documents the source.
- **`region` (UG omission):** the source also has a single `region` complex property on `CitationSource`, which the user guide does not mention.
- **`CitationSource` extra fields:** the source adds `retrievedAt`, `chunkId`, `indexName`, `loading` and `error`, which the user guide does not list.
- **Display properties (UG omission):** `pillLabel`, `openOnHover`, `hoverDelay`, `showMetadata`, `showContext`, `showRegion`, `pageLinkFormat`, the popup and icon properties, and the templates are in the source and not in the user guide.
- **`closeSurface()` (UG omission):** public in the source, not in the user guide.
- **Events and methods:** the events and the methods `open`, `close`, `next`, `previous` and `showList` match between the user guide and the source.
