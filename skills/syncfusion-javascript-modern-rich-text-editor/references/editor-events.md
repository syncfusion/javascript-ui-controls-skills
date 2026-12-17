# Events in Syncfusion JavaScript Modern Rich Text Editor

The Modern Rich Text Editor component emits various events to notify your application about user interactions, state changes, and content modifications. This guide covers all available events and how to handle them. For the full per-event argument tables see [events.md](events.md).

> Command hooks in this component are `beforeCommandExecute` / `commandExecuted`.

## Table of contents

- [change](#change)
- [created](#created)
- [destroyed](#destroyed)
- [focus](#focus)
- [blur](#blur)
- [beforeCommandExecute](#beforecommandexecute)
- [commandExecuted](#commandexecuted)
- [Event summary](#event-summary)
- [Settings-level events](#settings-level-events)
- [Image upload events](#image-upload-events)
- [API references](#api-references)

## change

The `change` event is raised after `saveInterval` milliseconds (default `10000`) of inactivity following the latest edit, or when the editor loses focus. It is raised when content changes, such as when text is inserted, deleted, moved, replaced, or formatted. Its event arguments provide the current value, the type of action performed, and the nodes affected by the change.

The following example demonstrates how to handle the `change` event and display the action performed along with the primary affected element.

```ts
import { RichTextEditorUI, ChangeEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    change: (args: ChangeEventArgs) => {
        const logElement: HTMLElement = document.getElementById('event-log') as HTMLElement;
        const nodeElement: HTMLElement = document.getElementById('affected-node') as HTMLElement;
        if (logElement && nodeElement) {
            // 1. Display the type of action performed (e.g., "Insertion")
            logElement.innerText = `Action: ${args.action || 'Modified'}`;
            // 2. Extract and display the tag/type of the affected node (e.g., "paragraph")
            if (args.affectedNodes && args.affectedNodes.length > 0) {
                const primaryNode: any = args.affectedNodes[0];
                nodeElement.innerText = `Affected Element: <${primaryNode.type}>`;
            } else {
                nodeElement.innerText = 'Affected Element: None';
            }
        }
    }
});

editor.appendTo('#editor');
```

## created

The `created` event is raised after the Rich Text Editor UI component has been successfully initialized and rendered. Use this event to perform setup tasks that depend on the editor instance or its rendered DOM elements.

The following example demonstrates how to handle the `created` event and display a notification confirming that the editor is ready for interaction.

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI({
    // The created event fires immediately after the component is rendered
    created: () => {
        const logElement: HTMLElement = document.getElementById('event-log') as HTMLElement;
        if (logElement) {
            // Update the UI text to tell a new user that the component is fully ready
            logElement.innerText = 'Action: Editor is ready for input!';
        }
    }
});

editor.appendTo('#editor');
```

## destroyed

The `destroyed` event is raised when the Rich Text Editor component is destroyed and removed from the application. It can be used to perform cleanup tasks, such as releasing resources, removing event handlers, or resetting related state.

The following example demonstrates how to handle the `destroyed` event and log the destruction notification to confirm cleanup and resource release.

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI( {
    // The destroyed event fires after the component is removed from the application
    destroyed: () => {
        const logElement: HTMLElement = document.getElementById('event-log') as HTMLElement;
        if (logElement) {
            // Inform the user that cleanup tasks are executing or complete
            logElement.innerText = 'Action: Editor has been destroyed and resources are cleared!';
        }
    }
});
editor.appendTo( '#editor' );

document.getElementById('destroy-btn')?.addEventListener('click', () => {
    if (editor) {
        editor.destroy();
    }
});
```

## focus

The `focus` event is raised when focus enters the editor shell (the editable area or the toolbar), either through user interaction or a method call. Its event arguments identify the event name and the focus source (`'Event'` for user focus changes, `'Method'` for `focusIn()`).

The following example demonstrates how to handle the `focus` event and log a notification indicating that the editor has received focus and is ready for user input.

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI( {
    // Raised when the editor receives focus
    focus: () => {
        logEvent('[focus event]: Editor focused.');
    },
    // Raised when the editor loses focus
    blur: () => {
        logEvent('[blur event]: Editor lost focus. Click inside the Editor to focus again.');
    }
});
editor.appendTo( '#editor' );

// Helper function to update the event log in the HTML UI
function logEvent(message: string): void {
    const logElement: HTMLElement = document.getElementById('event-log') as HTMLElement;
    if (logElement) {
        logElement.innerText = message;
    }
}
```

## blur

The `blur` event is raised when focus leaves the editor shell, either through user interaction or a method call (`focusOut()`). Moving focus between the toolbar and the content does not raise it. A pending `change` notification is flushed on blur.

The following example demonstrates how to handle the `blur` event and log a notification indicating that the editor has lost focus and user input has ceased.

```ts
import { RichTextEditorUI } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI( {
    // Raised when the editor loses focus
    blur: () => {
        logEvent('[blur event]: Editor lost focus.');
    },
    // Raised when the editor receives focus
    focus: () => {
        logEvent('[focus event]: Editor focused. Click outside the Editor to trigger blur event.');
    }
});
editor.appendTo( '#editor' );

// Helper function to update the event log in the HTML UI
function logEvent(message: string): void {
    const logElement: HTMLElement = document.getElementById('event-log') as HTMLElement;
    if (logElement) {
        logElement.innerText = message;
    }
}
```

## beforeCommandExecute

The `beforeCommandExecute` event is raised once before every command runs, whatever started it (toolbar, quick toolbar, keyboard shortcut, slash command, context menu, sidebar, dialog, the `commands()` API or a markdown-style input rule). Set `args.cancel = true` to stop the command.

The following example demonstrates how to handle the `beforeCommandExecute` event and log each command with a timestamp before it runs, and how to block a command.

```ts
import { RichTextEditorUI, BeforeCommandExecuteEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI( {
    // Triggers BEFORE a command runs (e.g., formatting, inserting images, typing shortcuts)
    beforeCommandExecute: (args: BeforeCommandExecuteEventArgs) => {
        logToConsole('beforeCommandExecute', `${args.command} (${args.source})`, '#d9534f'); // Highlighted in Red
        if (args.command === 'bold' && args.source === 'keyboard') {
            args.cancel = true; // stop Ctrl+B only; the toolbar button still works
        }
    },
});
editor.appendTo( '#editor' );

function logToConsole(eventName: string, label: string, color: string): void {
    const logContainer: HTMLElement = document.getElementById('log-container') as HTMLElement;
    if (!logContainer) { return; }
    const timestamp: string = new Date().toLocaleTimeString();
    const logRow: HTMLElement = document.createElement('div');
    logRow.style.marginBottom = '6px';
    logRow.style.borderLeft = `3px solid ${color}`;
    logRow.style.paddingLeft = '8px';
    logRow.innerHTML = `<strong style="color: ${color}">[${timestamp}] ${eventName}</strong> — <em>Command:</em> ${label}`;
    logContainer.insertBefore(logRow, logContainer.firstChild);
}
```

Set `args.cancel` synchronously for commands that edit the document. Only editor-handled (workflow) commands such as `print`, the import/export commands, `showSourceCode`, `enterFullScreen`, `restoreVersion` and `insertAIContent` also allow changing `args.value` or returning a promise. See [events.md](events.md#command-lifecycle-beforecommandexecute-and-commandexecuted).

## commandExecuted

The `commandExecuted` event is raised once after every command that ran, with the outcome in `args.status` (`'success'`, `'noop'`, `'cancelled'`, `'aborted'` or `'failed'`) and `args.documentChanged`. It is not raised for a command cancelled in `beforeCommandExecute`.

The following example demonstrates how to handle the `commandExecuted` event and log post-command events with timestamps to track when operations have finished and are ready for follow-up processing.

```ts
import { RichTextEditorUI, CommandExecutedEventArgs } from '@syncfusion/ej2-richtexteditor-ui';

const editor: RichTextEditorUI = new RichTextEditorUI( {
    // Triggers AFTER a command ran
    commandExecuted: (args: CommandExecutedEventArgs) => {
        logToConsole('commandExecuted', `${args.command}: ${args.status}`, '#5cb85c'); // Highlighted in Green
    }
});
editor.appendTo( '#editor' );

function logToConsole(eventName: string, label: string, color: string): void {
    const logContainer: HTMLElement = document.getElementById('log-container') as HTMLElement;
    if (!logContainer) { return; }
    const timestamp: string = new Date().toLocaleTimeString();
    const logRow: HTMLElement = document.createElement('div');
    logRow.style.marginBottom = '6px';
    logRow.style.borderLeft = `3px solid ${color}`;
    logRow.style.paddingLeft = '8px';
    logRow.innerHTML = `<strong style="color: ${color}">[${timestamp}] ${eventName}</strong> — <em>Command:</em> ${label}`;
    logContainer.insertBefore(logRow, logContainer.firstChild);
}
```

## Event summary

| Event | Raised when | Passed as option |
| --- | --- | --- |
| `change` | `saveInterval` ms after the last edit, or on blur | `change` |
| `created` | The component is initialized and rendered | `created` |
| `destroyed` | The component is destroyed and removed from the application | `destroyed` |
| `focus` | Focus enters the editor (editable area or toolbar) | `focus` |
| `blur` | Focus leaves the editor | `blur` |
| `beforeCommandExecute` | Before every command runs (cancelable) | `beforeCommandExecute` |
| `commandExecuted` | After every command that ran | `commandExecuted` |

Other component-level events (`selectionChanged`, `beforeKeyAction`, dialog, upload, paste cleanup, resize, sidebar, AI and format painter events) are listed in [events.md](events.md#quick-reference).

## Settings-level events

These events are declared inside a settings object of the constructor options rather than at the top level:

| Settings | Event | Purpose |
| --- | --- | --- |
| `toolbarSettings` | `itemClicked` | Fires for every main-toolbar click, built-in and custom. Branch on `args.item.id` to handle custom items. See [toolbar.md](toolbar.md#itemclicked-event). |
| `toolbarSettings` | `updatedToolbarStatus` | Fires after the toolbar syncs its visual state with the current selection. See [toolbar.md](toolbar.md#updatedtoolbarstatus-event). |
| `slashCommandSettings` | `itemSelect` | Fires when the user picks an item from the slash-command popup. See [features.md](features.md#use-the-itemselect-event). |

## Image upload events

These events are declared on the top-level constructor options in the image upload scenarios:

| Event | Purpose |
| --- | --- |
| `fileUploading` | Access the current request and set a request header before the upload is sent. See [image.md](image.md#secure-image-upload-with-authentication). |
| `fileUploadSuccess` | Handle the server response after a successful upload. See [image.md](image.md#rename-images-before-inserting). |
| `beforeFileUpload`, `fileUploadFailed`, `fileRemoving` | Cancel an upload, handle a failure, or keep an uploaded image from being removed. See [events.md](events.md#file-upload-events). |


## API references

Event-arg types that back the editor events, sourced from the Syncfusion EJ2 TypeScript API reference for `@syncfusion/ej2-richtexteditor-ui`.

### `BeforeCommandExecuteEventArgs`

Arguments of `beforeCommandExecute`. Fields: `name`, `commandId`, `command`, `value` (writable for workflow commands only), `source` (`'toolbar' | 'quickToolbar' | 'keyboard' | 'slashCommand' | 'contextMenu' | 'sidebar' | 'dialog' | 'api' | 'inputRule'`), `isInteracted`, `originalEvent?`, `context?`, `cancel`. Full table: [events.md](events.md#beforecommandexecuteeventargs).

### `CommandExecutedEventArgs`

Arguments of `commandExecuted`. Fields: `name`, `commandId`, `command`, `value`, `source`, `isInteracted`, `status`, `documentChanged`, `reason?`, `context?`. Full table: [events.md](events.md#commandexecutedeventargs).

### `ChangeEventArgs`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/changeeventargs>

#### Properties

- `name` — `'change'` — Event name.
- `value` — `string | EditorDocument` — Current value in the configured `valueFormat`.
- `action` — `DocumentChangeAction` — Semantic action describing the nature of the change.
  - `'Insertion'` — Content was added (typing, paste, insert command).
  - `'Deletion'` — Content was removed (backspace, delete, remove command).
  - `'Moved'` — Content was relocated (drag-drop, reorder, move command).
  - `'Replaced'` — Content was swapped (find-replace, transform).
  - `'Update'` — Attributes or formatting changed without structural change (heading level, text color).
  - `'Unknown'` — Transaction too complex to categorize; examine `affectedNodes` for details.
- `affectedNodes` — `EditorNode[]` — All Headless Editor nodes touched by this transaction. Populated based on action:
  - `'Insertion'` — Newly inserted nodes and their ancestors.
  - `'Deletion'` — Nodes that existed before deletion (for archival/undo preview).
  - `'Moved'` — Relocated nodes.
  - `'Replaced'` — Both old and new nodes.
  - `'Update'` — Mutated nodes.
  - `'Unknown'` — All nodes with changes (best effort).

### `UpdatedToolbarStatusEventArgs`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/updatedtoolbarstatuseventargs>

Event arguments for the `updatedToolbarStatus` event raised after the toolbar synchronizes its visual state (active buttons, dropdown values, color pickers) with the current editor selection / cursor formatting.

#### Properties

- `activeMarks` — `Object` — Snapshot of the active marks at the current selection.
- `blockFormats` — `Object` — Snapshot of block-level formats at the current selection.
- `styles` — `Object` — Resolved font / color values at the current selection.

### `itemClickEventArgs`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/itemclickeventargs>

Event arguments for the `itemClick` event raised when a toolbar item is clicked.

#### Properties

- `actionId` — `string` — The action/command ID for the clicked item.
- `item` — `ToolbarItem` — The toolbar item configuration.
- `itemId` — `string` — Stable ID of the toolbar item that was clicked.
- `originalEvent` — `MouseEvent | KeyboardEvent` — The originating DOM event.

### Toolbar `itemClicked` arguments

Event arguments for `toolbarSettings.itemClicked`, raised when a toolbar item is clicked. The type is not exported; it is inferred from `ToolbarSettingsModel`.

#### Properties

- `item` — `ToolbarItemModel` (optional) — Normalized item: `id` (built-in name such as `'Bold'`, or a custom item's `id` / `actionId`), `source`, `controlType`, `command?`, `toolbarItem`, `shortcut?`, `value?`.
- `event` — `Event` (optional) — The originating DOM event.

### `BeforeDialogCloseEventArgs`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/beforedialogcloseeventargs>

Event args for `RichTextEditor.beforeDialogClose`. Extends the ej2 `BeforeCloseEventArgs` with the `source` field that identifies the editor feature (e.g. `'Link'`, `'Image'`, `'Table'`) the dialog belongs to.

#### Properties

- `cancel` — `boolean` — Defines whether the current action can be prevented.
- `closedBy` — `string` — Returns whether the dialog is closed by "close icon", "overlayClick", "escape", and "user action".
- `container` — `HTMLElement` — Returns the root container element of the dialog.
- `element` — `Element` — Returns the element of the dialog.
- `event` — `Event` — Returns the original event arguments.
- `isInteracted` — `boolean` — Determines whether the event is triggered by interaction.
- `preventFocus` — `boolean` — Gets or sets a value indicating whether to prevent focus from returning to the previously active element after dialog closure.
- `source` — `string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.
- `target` — `HTMLElement | string` — Returns the target element of the dialog.

### `BeforeDialogOpenEventArgs`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/beforedialogopeneventargs>

Event args for `RichTextEditor.beforeDialogOpen`. Extends the ej2 `BeforeOpenEventArgs` with the `source` field that identifies the editor feature (e.g. `'Link'`, `'Image'`, `'Table'`) the dialog belongs to.

#### Properties

- `cancel` — `boolean` — Defines whether the current action can be prevented.
- `container` — `HTMLElement` — Returns the root container element of the dialog.
- `element` — `Element` — Returns the element of the dialog.
- `maxHeight` — `string` — Specify the value to override max-height value of dialog.
- `source` — `string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.
- `target` — `HTMLElement | string` — Returns the target element of the dialog.

### `BeforePopupCloseEventArgs`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/beforepopupcloseeventargs>

Event args for `RichTextEditor.beforePopupClose`. Extends the ej2 `BeforeCloseEventArgs` with the `source` field that identifies the editor feature (e.g. `'Link'`, `'Image'`, `'Table'`) the popup belongs to.

#### Properties

- `cancel` — `boolean` — Defines whether the current action can be prevented.
- `closedBy` — `string` — Returns whether the dialog is closed by "close icon", "overlayClick", "escape", and "user action".
- `container` — `HTMLElement` — Returns the root container element of the dialog.
- `element` — `Element` — Returns the element of the dialog.
- `event` — `Event` — Returns the original event arguments.
- `isInteracted` — `boolean` — Determines whether the event is triggered by interaction.
- `preventFocus` — `boolean` — Gets or sets a value indicating whether to prevent focus from returning to the previously active element after dialog closure.
- `source` — `string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.
- `target` — `HTMLElement | string` — Returns the target element of the dialog.

### `BeforePopupOpenEventArgs`

Source: <https://ej2.syncfusion.com/documentation/api/richtexteditor-ui/beforepopupopeneventargs>

Event args for `RichTextEditor.beforePopupOpen`. Extends the ej2 `PopupEventArgs` with the `source` field that identifies the editor feature (e.g. `'Link'`, `'Image'`, `'Table'`) the popup belongs to.

#### Properties

- `animation` — `AnimationModel` — Specifies the animation Object.
- `cancel` — `boolean` — Illustrates whether the current action needs to be prevented or not.
- `event` — `MouseEvent | KeyboardEventArgs | TouchEvent | Object` — Specifies the event.
- `popup` — `Popup` — Specifies the popup Object.
- `source` — `string` — The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.

### `EditorComponentEventArgs`

Base event arguments: the editor feature (`source`) carried by every sub-component event argument raised on the editor. `source` is a plain string (e.g. `'Link'`, `'Image'`, `'Table'`), so a single handler can branch on `args.source` instead of wiring one callback per feature. It is undefined for generic sub-components that are not tied to a specific feature.
