# Conversation Manager primitive

This guide covers `ConversationManagerPrimitive` from `@syncfusion/ej2-interactive-chat`. It is a sidebar that lists conversations, groups them into sections (Pinned, Recents, Archived), and supports search, rename, pin, archive, restore, delete, branch, import and export. Use it when you build your own conversation list. The application owns the data and assigns the updated `conversations` array back to the primitive.

---

## Table of Contents
- [Overview](#overview)
- [Constructor and destroy](#constructor-and-destroy)
- [Data Model: ConversationItem and Navigation Items](#data-model-conversationitem-and-navigation-items)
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

`ConversationManagerPrimitive` renders a sidebar with a header, search, a new-conversation button, sections of conversations, navigation and footer items, and an optional dock. Each conversation row offers the actions in `actions`. Actions update the primitive's view and raise events; the application decides whether to persist the change.

---

## Constructor and destroy

```typescript
new ConversationManagerPrimitive(options?: ConversationManagerPrimitiveModel, element?: string | HTMLElement)
```

`options` holds the initial property values and event handlers. `element` is the host element or its id; call `appendTo()` to render.

```typescript
manager.destroy();
```

`destroy()` removes the sidebar, its dock and listeners, and calls the base destroy. It does nothing when already destroyed.

---

## Data Model: ConversationItem and Navigation Items

**ConversationItem** (`conversations`)

| Property | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique conversation id. |
| `title` | `string` | `''` | Title shown in the row. |
| `preview` | `string` | `''` | Preview text, shown when `showPreview` is `true`. |
| `createdAt` / `updatedAt` | `number \| Date` | `null` | Timestamps used for grouping and time display. |
| `pinned` | `boolean` | `false` | Places the conversation in the Pinned section. |
| `archived` | `boolean` | `false` | Places the conversation in the Archived section. |
| `temporary` | `boolean` | `false` | Marks a temporary conversation. |
| `running` | `boolean` | `false` | Marks a conversation with work in progress. |
| `parentId` | `string` | `''` | Id of the parent conversation, for a branch. |
| `branchLabel` | `string` | `''` | Label of a branch. |
| `messageCount` | `number` | `null` | Number of messages. |
| `iconCss` | `string` | `''` | CSS class of the row icon. |
| `data` | `Object` | `null` | Application data, passed back in event arguments. |

**ConversationNavItem** (`navItems`): `id`, `text`, `iconCss` (default `''`), `disabled` (default `false`), `badge` (default `''`).

**ConversationFooterItem** (`footerItems`): `id`, `text`, `iconCss` (default `''`), `disabled` (default `false`), `menuItems` (default `[]`).

**ConversationFooterMenuItem** (`menuItems`): `id`, `text`, `description`, `iconCss`, `avatarText` (all `string`, default `''`) and `disabled` (default `false`).

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `conversations` | `ConversationItem[]` | `[]` | Conversations listed. |
| `activeId` | `string` | `''` | Id of the active conversation. |
| `headerTitle` | `string` | `''` | Title shown in the sidebar header. |
| `searchText` | `string` | `''` | Current search text. |
| `searchResults` | `ConversationSearchResult[]` | `null` | Results of the current search. |
| `searchDelay` | `number` | `200` | Milliseconds to wait before a search runs. |
| `expandedBranches` | `string[]` | `[]` | Ids of the expanded branches. |
| `groupBy` | `'Date'` | `'Date'` | How recents are grouped. |
| `sectionState` | `ConversationSectionState` | `{ pinned: true, recents: true, archived: false }` | Expanded state of each section. |
| `branchDisplay` | `'Flat' \| 'Nested'` | `'Flat'` | Whether branches are listed flat or nested under their parent. |
| `actions` | `ConversationManagerAction[]` | `['Pin', 'Rename', 'Branch', 'Export', 'Archive', 'Restore', 'Delete']` | Actions offered per conversation. |
| `confirmDelete` | `boolean` | `true` | Asks for confirmation before a delete is committed. |
| `undoTimeout` | `number` | `5000` | Milliseconds an undo is offered after a delete. |
| `titleMaxLength` | `number` | `120` | Maximum title length. |
| `importFormats` | `string[]` | `['.json']` | File types accepted by import. |
| `maxImportSize` | `number` | `5242880` | Maximum import size in bytes. |
| `exportFormats` | `string[]` | `['Markdown', 'Json']` | Formats offered by export. |
| `loading` | `boolean` | `false` | Shows a loading state. |
| `isOpen` | `boolean` | `true` | Whether the sidebar is open. |
| `popupMode` | `FloatingMode` | `'Auto'` | Presentation of the sidebar when it is not docked. |
| `sidebarType` | `ConversationSidebarType` | `'Auto'` | Sidebar layout type. |
| `sidebarWidth` | `string` | `'280px'` | Width of the sidebar. |
| `position` | `'Left' \| 'Right'` | `'Left'` | Side the sidebar opens on. |
| `target` | `string \| HTMLElement` | `null` | Element the sidebar is placed in. |
| `showSearch` | `boolean` | `true` | Shows the search box. |
| `showNewButton` | `boolean` | `true` | Shows the new-conversation button. |
| `showPreview` | `boolean` | `false` | Shows each conversation's preview. |
| `showTime` | `boolean` | `false` | Shows each conversation's time. |
| `showArchived` | `boolean` | `true` | Shows the Archived section. |
| `navItems` | `ConversationNavItem[]` | `[]` | Navigation items above the list. |
| `footerItems` | `ConversationFooterItem[]` | `[]` | Items in the sidebar footer. |
| `selectedNavItem` | `string` | `''` | Id of the selected navigation item. |
| `enableDock` | `boolean` | `true` | Allows the sidebar to dock as a narrow strip. |
| `dockSize` | `string` | `'48px'` | Width of the docked strip. |

Icon properties (`panelIconCss`, `newIconCss`, `searchIconCss`, `moreIconCss`, `pinIconCss`, `branchIconCss`, `archiveIconCss`, `deleteIconCss`, `importIconCss`, `exportIconCss`) are strings with default `''`.

---

## Events

| Event | Argument type | Fires when |
|---|---|---|
| `created` | `Object` | The primitive has been rendered. |
| `select` | `ConversationSelectEventArgs` | The user selects a conversation. |
| `create` | `ConversationCreateEventArgs` | The user creates a conversation. |
| `rename` | `ConversationRenameEventArgs` | The user renames a conversation. |
| `pin` / `archive` | `ConversationActionEventArgs` | The user pins or archives a conversation. |
| `restore` | `ConversationRestoreEventArgs` | The user restores an archived conversation. |
| `delete` | `ConversationActionEventArgs` | The user deletes a conversation. |
| `deleteCommit` | `ConversationActionEventArgs` | A delete is confirmed or its undo window ends. |
| `branch` | `ConversationActionEventArgs` | The user branches a conversation. |
| `search` | `ConversationSearchEventArgs` | The user searches. |
| `sectionToggle` | `ConversationSectionToggleEventArgs` | A section is expanded or collapsed. |
| `import` | `ConversationImportEventArgs` | A file is chosen for import. |
| `export` | `ConversationExportEventArgs` | The user exports conversations. |
| `openChange` | `ConversationOpenChangeEventArgs` | The sidebar opens or closes. |
| `navItemClick` | `ConversationNavItemClickEventArgs` | The user clicks a navigation item. |
| `footerItemClick` | `ConversationFooterItemClickEventArgs` | The user clicks a footer item or footer menu item. |

**Argument fields (main ones)**

- `ConversationSelectEventArgs`: `id`, `previousId`, `item`, `isInteracted`, `cancel`.
- `ConversationRenameEventArgs`: `id`, `item`, `oldTitle`, `title`, `cancel`.
- `ConversationActionEventArgs`: `action`, `ids: string[]`, `items`.
- `ConversationRestoreEventArgs`: the action fields plus `source: 'Archive' | 'Undo'`.
- `ConversationSearchEventArgs`: `query`, `results`, `cancel`.
- `ConversationImportEventArgs`: `file`, `fileName`, `size`, `text`, `json`, `error`, `cancel`.
- `ConversationExportEventArgs`: `ids`, `items`, `format`.
- `ConversationOpenChangeEventArgs`: `isOpen`, `previousIsOpen`, `docked`, plus `reason` (see `ConversationOpenReason`).

Set `cancel = true` in `select`, `create`, `rename`, `search`, `import`, `navItemClick` or `footerItemClick` to stop the action.

---

## Methods

| Method | Returns | Description |
|---|---|---|
| `show()` / `hide()` | `void` | Shows or hides the sidebar. |
| `toggle(isInteracted?)` | `void` | Toggles the sidebar. |
| `focusSearch()` | `void` | Focuses the search box. |
| `clearSearch()` | `void` | Clears the search text and results. |
| `scrollToItem(id)` | `void` | Scrolls a conversation into view. |
| `startRename(id)` | `void` | Starts renaming a conversation in place. |
| `openImport()` | `void` | Opens the import file dialog. |
| `destroy()` | `void` | Removes the primitive and its listeners. |

---

## Templates

| Template | Default | Used for |
|---|---|---|
| `headerTemplate` | `null` | Sidebar header. |
| `itemTemplate` | `null` | Each conversation row. |
| `groupHeaderTemplate` | `null` | Each section or date group header. |
| `emptyTemplate` | `null` | Shown when there are no conversations. |
| `noResultsTemplate` | `null` | Shown when a search matches nothing. |
| `undoTemplate` | `null` | Undo message after a delete. |
| `footerTemplate` | `null` | Sidebar footer. |

---

## Basic Example

```typescript
import { ConversationManagerPrimitive } from '@syncfusion/ej2-interactive-chat';

let HOUR: number = 3600000;
let DAY: number = 24 * HOUR;
let conversations: any[] = [
    { id: 'c1', title: 'Plan the product launch', updatedAt: Date.now() - HOUR, pinned: true },
    { id: 'c2', title: 'Trip to Japan in spring', updatedAt: Date.now() - 2 * HOUR },
    { id: 'c3', title: 'Weekly report draft', updatedAt: Date.now() - 3 * DAY },
    { id: 'c4', title: 'Old budget notes', updatedAt: Date.now() - 40 * DAY, archived: true }
];

let manager: ConversationManagerPrimitive = new ConversationManagerPrimitive({
    conversations: conversations,
    activeId: 'c2',
    headerTitle: 'Contoso Copilot',
    select: (args: any): void => {
        manager.activeId = args.id;
    },
    rename: (args: any): void => {
        conversations = conversations.map((item: any): any => {
            return item.id === args.id ? { id: item.id, title: args.title, updatedAt: Date.now(), pinned: item.pinned, archived: item.archived } : item;
        });
        manager.conversations = conversations.slice();
    },
    delete: (args: any): void => {
        conversations = conversations.filter((item: any): boolean => args.ids.indexOf(item.id) === -1);
        manager.conversations = conversations.slice();
    }
});

manager.appendTo('#placeholder');
```

---

## Default Behaviour

- Conversations are grouped into Pinned, Recents and Archived. Pinned and Recents are expanded by default; Archived is collapsed.
- Selecting a conversation raises `select` and, if not cancelled, updates `activeId`.
- `delete` asks for confirmation when `confirmDelete` is `true`, then offers undo for `undoTimeout` milliseconds before `deleteCommit`.
- Search runs after `searchDelay` milliseconds and raises `search`.
- Changing `conversations` re-renders the list without raising `select`.

---

## Edge Cases

- **Unknown `activeId`:** no row is marked active.
- **Archived conversation:** it appears only in the Archived section while `showArchived` is `true`.
- **Branches:** a conversation with `parentId` is shown under its parent when `branchDisplay` is `'Nested'`, and flat otherwise.
- **Empty search:** when no conversation matches, `noResultsTemplate` is shown.
- **Import rejected:** a file larger than `maxImportSize` or not in `importFormats` is reported through `import` with `error` set.

---

## Restrictions

- The primitive does not store conversations. Changes made by the user are events; the application must update `conversations` to keep them.
- `importFormats` and `exportFormats` list formats for the dialog and events. The primitive does not convert files; the application does.
- `startRename` and `scrollToItem` need the id of an item in `conversations`.

---

## Best Practices

- Replace the `conversations` array (for example `manager.conversations = list.slice()`) rather than mutating items in place, so the list re-renders.
- Persist in the `rename`, `pin`, `archive`, `restore`, `delete` and `deleteCommit` handlers, and keep `activeId` in step with `select`.
- Keep `confirmDelete` at `true` unless the application already confirms deletes.
- Use `searchDelay` to avoid a search on every keystroke on large lists.
- Call `destroy()` when the host view is removed.

---

## UG and Source Differences

- No conflicts were found for the class name, events, methods or the core properties (`conversations`, `activeId`, `headerTitle`, `searchResults`, `expandedBranches`, `actions`, `navItems`, `footerItems`, `menuItems`, `importFormats`, `exportFormats`).
- **`menuItems` location (UG):** the user guide lists `menuItems` as a primitive property. The source has `menuItems` only on `ConversationFooterItem` as its own collection, not as a top-level property on the primitive. This guide documents it as a footer item property.
- The user guide lists `pin` and `archive` as one row and `delete` and `deleteCommit` as one row. The source has them as separate events, and this guide lists each.
- The user guide gives `['.json']` and `['Markdown', 'Json']` as defaults; the source matches.
- Properties in the source and not in the user guide: `groupBy`, `sectionState`, `branchDisplay`, `confirmDelete`, `undoTimeout`, `titleMaxLength`, `maxImportSize`, `loading`, `searchDelay`, `isOpen`, `sidebarType`, `sidebarWidth`, `position`, `target`, the `show*` flags, `enableDock`, `dockSize`, the icon properties and the templates. They are documented here from the source.
