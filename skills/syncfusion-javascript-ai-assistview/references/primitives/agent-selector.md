# Agent Selector primitive

This guide covers `AgentSelectorPrimitive` from `@syncfusion/ej2-interactive-chat`. It lists agents, shows whether each one is available, and lets the user select an agent or delegate a task to it. Use it outside the AI AssistView, for example in your own toolbar or sidebar.

---

## Table of Contents
- [Overview](#overview)
- [Constructor and destroy](#constructor-and-destroy)
- [Data Model: AgentOption and AgentTool](#data-model-agentoption-and-agenttool)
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

`AgentSelectorPrimitive` renders a trigger and, in `Dropdown` display, a popup list of agents. Each agent can show its role, model, availability and capabilities. In `Select` mode choosing an agent sets `value`. In `Delegate` mode the selector also shows a task area and a delegate button, and it raises `delegate` with the agent id and the task text.

---

## Constructor and destroy

```typescript
new AgentSelectorPrimitive(options?: AgentSelectorPrimitiveModel, element?: string | HTMLElement)
```

`options` holds the initial property values and event handlers. `element` is the host element or its id; call `appendTo()` to render.

```typescript
selector.destroy();
```

`destroy()` closes an open popup, removes the rendered parts, detaches the touch and resize listeners and calls the base destroy. It does nothing when the primitive is already destroyed.

---

## Data Model: AgentOption and AgentTool

`agents` is a collection of `AgentOption`. Every field is optional; `id` is the value stored in `value` and sent in event arguments.

**AgentOption**

| Property | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique agent id. |
| `name` | `string` | `''` | Display name. |
| `role` | `string` | `''` | Short description of the agent's job. |
| `description` | `string` | `''` | Longer description. |
| `instructions` | `string` | `''` | Instructions shown in the details panel. |
| `model` | `string` | `''` | Name of the model the agent uses. |
| `iconCss` | `string` | `''` | CSS class of the agent icon. |
| `iconUrl` | `string` | `''` | Image URL of the agent icon. |
| `category` | `string` | `''` | Group name used when `groupByCategory` is `true`. |
| `capabilities` | `AgentCapabilityLike[]` | `[]` | Capability names, or `{ name, iconCss }` objects. |
| `tools` | `AgentTool[]` | `[]` | Tools the agent can use. |
| `availability` | `'Available' \| 'Busy' \| 'Offline'` | `'Available'` | Current availability. |
| `availabilityText` | `string` | `''` | Text shown beside the availability state. |
| `lockedReason` | `string` | `''` | Why the agent cannot be selected. |
| `hidden` | `boolean` | `false` | When `true`, the agent is not listed. |
| `keywords` | `string[]` | `[]` | Extra words matched by search. |

**AgentTool**: `name: string` (default `''`) and `description: string` (default `''`).

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `agents` | `AgentOption[]` | `[]` | Agents offered by the selector. |
| `value` | `string` | `''` | Id of the selected agent. |
| `mode` | `'Select' \| 'Delegate'` | `'Select'` | `Delegate` also shows the task area and delegate button. |
| `display` | `'Dropdown' \| 'List'` | `'Dropdown'` | `Dropdown` shows a trigger and popup; `List` shows the agents inline. |
| `unavailableAgents` | `'Disable' \| 'Hide'` | `'Disable'` | Whether unavailable agents are disabled or hidden. |
| `searchable` | `boolean` | `false` | Shows a search box in the list. |
| `groupByCategory` | `boolean` | `false` | Groups agents by `category`. |
| `showRole` | `boolean` | `true` | Shows each agent's `role`. |
| `showAvailability` | `boolean` | `true` | Shows each agent's availability. |
| `showModel` | `boolean` | `true` | Shows each agent's `model`. |
| `showCapabilities` | `boolean` | `true` | Shows each agent's capabilities. |
| `showDetails` | `boolean` | `false` | Shows the details panel for the selected agent. |
| `maxCapabilities` | `number` | `3` | Capabilities shown per agent before the rest are summarized. |
| `task` | `string` | `''` | Task text in `Delegate` mode. |
| `requireTask` | `boolean` | `true` | In `Delegate` mode, a non-empty task is required to delegate. |
| `placeholder` | `string` | `''` | Placeholder of the trigger or search box. |
| `taskPlaceholder` | `string` | `''` | Placeholder of the task area. |
| `disabled` | `boolean` | `false` | Disables the selector. |
| `popupMode` | `FloatingMode` | `'Auto'` | How the popup is positioned and layered. |
| `popupContainer` | `string \| HTMLElement` | `null` | Element the popup is appended to. |
| `popupWidth` | `string` | `''` | Width of the popup. |
| `capabilityIconCss` | `{ [capability: string]: string }` | `null` | Icon CSS class for each capability name. |
| `checkIconCss` | `string` | `''` | CSS class of the selected-state icon. |
| `lockIconCss` | `string` | `''` | CSS class of the lock icon on restricted agents. |
| `delegateIconCss` | `string` | `''` | CSS class of the delegate button icon. |

Changing a property after render updates the primitive. Setting `agents` or `value` from code does not raise `change`; only a user selection does.

---

## Events

| Event | Argument type | Fires when |
|---|---|---|
| `created` | `Object` | The primitive has been rendered. |
| `change` | `AgentChangeEventArgs` | The user selects another agent. |
| `delegate` | `AgentDelegateEventArgs` | A task is delegated in `Delegate` mode. |
| `unavailableSelect` | `AgentUnavailableEventArgs` | The user chooses an unavailable agent. |
| `beforeOpen` | `AgentBeforeOpenEventArgs` | The agent list is about to open. |
| `opened` | `Object` | The agent list has opened. |
| `closed` | `Object` | The agent list has closed. |

**Argument fields**

- `AgentChangeEventArgs`: `previousAgent: string`, `agent: string`, `isInteracted: boolean`, `cancel: boolean`.
- `AgentDelegateEventArgs`: `agent: string`, `task: string`, `isInteracted: boolean`, `cancel: boolean`.
- `AgentUnavailableEventArgs`: `agent: string`, `availability: AgentAvailability`, `reason: string`.
- `AgentBeforeOpenEventArgs`: `cancel: boolean`.

Set `cancel = true` in `change`, `delegate` or `beforeOpen` to stop the action.

---

## Methods

| Method | Returns | Description |
|---|---|---|
| `open()` | `void` | Raises `beforeOpen` and opens the popup. Does nothing when `disabled`, when already open, or in `List` display. |
| `close()` | `void` | Closes the popup if open. |
| `getSelectedAgent()` | `AgentOption` | Returns the agent whose `id` equals `value`, or `null`. |
| `delegateTask(task?)` | `void` | Delegates `task`, or the `task` property when no argument is given. Works only in `Delegate` mode. |
| `destroy()` | `void` | Removes the primitive and its listeners. |

---

## Templates

| Template | Default | Used for |
|---|---|---|
| `triggerTemplate` | `null` | Content of the trigger that shows the selected agent. |
| `itemTemplate` | `null` | Content of each agent row. |
| `detailsTemplate` | `null` | Content of the details panel. |
| `emptyTemplate` | `null` | Content shown when no agent matches. |

A template is a string or a function. Set it to replace the default markup of that part.

---

## Basic Example

```typescript
import { AgentSelectorPrimitive } from '@syncfusion/ej2-interactive-chat';

let selector: AgentSelectorPrimitive = new AgentSelectorPrimitive({
    agents: [
        { id: 'general', name: 'General assistant', role: 'Answers everyday questions', model: 'Claude Sonnet', capabilities: ['Chat'] },
        { id: 'research', name: 'Research agent', role: 'Finds and summarizes sources', model: 'Claude Opus', capabilities: ['Web search', 'Files'] },
        { id: 'code', name: 'Code reviewer', role: 'Reviews pull requests', model: 'Claude Sonnet', availability: 'Busy',
            availabilityText: '3 tasks queued', capabilities: ['Code', 'Tools'] }
    ],
    value: 'general',
    change: (args: any): void => {
        console.log('Selected agent: ' + args.agent);
    }
});

selector.appendTo('#placeholder');
```

Delegation uses the same instance:

```typescript
selector.mode = 'Delegate';
selector.delegateTask('Summarize the Q3 report');
```

---

## Default Behaviour

- The selector starts with `value` as the selected agent and `mode` as `Select`.
- Choosing an available agent that differs from `value` raises `change`. If the handler does not cancel, `value` is updated and the popup closes.
- Choosing the agent that is already selected closes the popup in `Select` mode and raises nothing.
- Choosing an unavailable agent raises `unavailableSelect` and plays a shake on the row. `value` does not change.
- `delegateTask()` in `Select` mode does nothing and raises no event.
- After an uncancelled delegation the task text is cleared and a confirmation state shows briefly. With reduced motion enabled, it is removed at once.

---

## Edge Cases

- **Unknown value:** when `value` matches no agent, `getSelectedAgent()` returns `null`.
- **Unavailable agents:** an agent is unavailable when `availability` is not `'Available'` or when `lockedReason` is set. Use `unavailableAgents: 'Hide'` to omit them.
- **Blank task:** with `requireTask` `true`, `delegateTask()` with a blank task raises no `delegate` event.
- **Cancelled delegation:** `cancel = true` in `delegate` keeps the task text and skips the confirmation state.
- **Open while disabled or in `List`:** `open()` returns without raising `beforeOpen`.
- **Repeated `open()`:** a second call while the first is pending or the popup is open does nothing.

---

## Restrictions

- The primitive does not fetch agents. The application supplies `agents` and updates them.
- `List` display has no popup, so `open()` and `close()` have no effect there.
- The primitive does not send a task anywhere; the `delegate` handler does the work.

---

## Best Practices

- Store the agent id from `change`, and set `value` when the application changes the agent, so both stay in step.
- Mark agents `Busy` or `Offline` with `availabilityText` instead of removing them, so users see why they cannot be chosen.
- Keep `requireTask` at `true` in `Delegate` mode so an empty task is never sent.
- Call `destroy()` when the host view is removed.

---

## UG and Source Differences

- No conflicts were found for the class name, events, methods or core properties (`agents`, `value`, `mode`, `display`, `unavailableAgents`, `searchable`, `groupByCategory`). Every item above exists in the source.
- The user guide lists only the core properties. The source also has the `show*` flags, `maxCapabilities`, `task`, `requireTask`, the placeholders, the popup and icon properties and the four templates. They are documented here from the source.
- The user guide does not say that `open()` does nothing in `List` display. The source does, so the behaviour above follows the source.
