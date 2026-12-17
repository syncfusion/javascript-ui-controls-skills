# Model Selector primitive

This guide covers `ModelSelectorPrimitive` from `@syncfusion/ej2-interactive-chat`. It lets the user choose a model, and the thinking level of that model, from a list grouped by provider. Use it outside the AI AssistView prompt input, for example in your own composer.

---

## Table of Contents
- [Overview](#overview)
- [Constructor and destroy](#constructor-and-destroy)
- [Data Model: ModelOption, ModelProvider and ModelProfile](#data-model-modeloption-modelprovider-and-modelprofile)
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

`ModelSelectorPrimitive` renders a trigger and a popup list of models. Models can be grouped by provider, filtered by provider, searched, and given thinking levels. A profile saves a model and thinking level together. Choosing a model sets `value`; choosing a thinking level sets `thinking`.

---

## Constructor and destroy

```typescript
new ModelSelectorPrimitive(options?: ModelSelectorPrimitiveModel, element?: string | HTMLElement)
```

`options` holds the initial property values and event handlers. `element` is the host element or its id; call `appendTo()` to render.

```typescript
selector.destroy();
```

`destroy()` removes the rendered parts and listeners and calls the base destroy. It does nothing when already destroyed.

---

## Data Model: ModelOption, ModelProvider and ModelProfile

**ModelOption** (`models`)

| Property | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Unique model id, stored in `value`. |
| `name` | `string` | `''` | Display name. |
| `provider` | `string` | `''` | Id of the provider that offers the model. |
| `iconCss` / `iconUrl` | `string` | `''` | Icon CSS class or image URL. |
| `description` | `string` | `''` | Description shown in the list. |
| `info` | `string` | `''` | Short note shown beside the name. |
| `contextWindow` | `string` | `''` | Context size text. |
| `price` | `string` | `''` | Price text. |
| `meta` | `string` | `''` | Extra metadata text. |
| `capabilities` | `ModelCapabilityLike[]` | `[]` | Capability names, or `{ name, iconCss }` objects. |
| `thinkingLevels` | `string[]` | `[]` | Thinking levels this model supports. |
| `defaultThinking` | `string` | `''` | Thinking level used when none is chosen. |
| `lockedReason` | `string` | `''` | Why the model cannot be selected. |
| `hidden` | `boolean` | `false` | When `true`, the model is not listed. |
| `keywords` | `string[]` | `[]` | Extra words matched by search. |

**ModelProvider** (`providers`): `id`, `name`, `iconCss`, `iconUrl`, all `string` with default `''`.

**ModelProfile** (`profiles`): `id`, `name`, `description`, `iconCss`, `model`, `thinking`, all `string` with default `''`. A profile sets `model` and `thinking` together.

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `models` | `ModelOption[]` | `[]` | Models offered. |
| `providers` | `ModelProvider[]` | `[]` | Providers that group the models. |
| `profiles` | `ModelProfile[]` | `[]` | Saved model and thinking-level combinations. |
| `value` | `string` | `''` | Id of the selected model. |
| `thinking` | `string` | `''` | Selected thinking level. |
| `profile` | `string` | `''` | Id of the selected profile. |
| `restrictedModels` | `'Disable' \| 'Hide'` | `'Disable'` | Whether locked models are disabled or hidden. |
| `searchable` | `boolean` | `false` | Shows a search box in the list. |
| `groupByProvider` | `boolean` | `false` | Groups models by provider. |
| `showProviderFilter` | `boolean` | `false` | Shows a provider filter. |
| `showDescription` | `boolean` | `true` | Shows each model's description. |
| `showMeta` | `boolean` | `true` | Shows each model's metadata. |
| `showCapabilities` | `boolean` | `true` | Shows each model's capabilities. |
| `showThinking` | `boolean` | `true` | Shows the thinking-level control. |
| `showThinkingOnTrigger` | `boolean` | `true` | Shows the thinking level on the trigger. |
| `placeholder` | `string` | `''` | Placeholder of the trigger or search box. |
| `disabled` | `boolean` | `false` | Disables the selector. |
| `popupMode` | `FloatingMode` | `'Auto'` | How the popup is positioned and layered. |
| `popupContainer` | `string \| HTMLElement` | `null` | Element the popup is appended to. |
| `popupWidth` | `string` | `''` | Width of the popup. |
| `capabilityIconCss` | `{ [capability: string]: string }` | `null` | Icon CSS class for each capability name. |
| `checkIconCss` | `string` | `''` | CSS class of the selected-state icon. |
| `lockIconCss` | `string` | `''` | CSS class of the lock icon on restricted models. |

The primitive has no top-level `thinkingLevels` or `capabilities` property. Set those on each `ModelOption`. See [UG and Source Differences](#ug-and-source-differences).

---

## Events

| Event | Argument type | Fires when |
|---|---|---|
| `created` | `Object` | The primitive has been rendered. |
| `change` | `ModelChangeEventArgs` | The user selects another model. |
| `thinkingChange` | `ModelThinkingEventArgs` | The user changes the thinking level. |
| `lockedSelect` | `ModelLockedEventArgs` | The user chooses a locked model. |
| `beforeOpen` | `ModelBeforeOpenEventArgs` | The model list is about to open. |
| `opened` | `Object` | The model list has opened. |
| `closed` | `Object` | The model list has closed. |

**Argument fields**

- `ModelChangeEventArgs`: `previousModel: string`, `model: string`, `previousThinking: string`, `thinking: string`, `profile: string`, `isInteracted: boolean`, `cancel: boolean`.
- `ModelThinkingEventArgs`: `model: string`, `previousThinking: string`, `thinking: string`, `cancel: boolean`.
- `ModelLockedEventArgs`: `model: string`, `reason: string`.
- `ModelBeforeOpenEventArgs`: `cancel: boolean`.

Set `cancel = true` in `change`, `thinkingChange` or `beforeOpen` to stop the action.

---

## Methods

| Method | Returns | Description |
|---|---|---|
| `open()` | `void` | Raises `beforeOpen` and opens the popup. Does nothing when `disabled` or already open. |
| `close()` | `void` | Closes the popup. |
| `getSelectedModel()` | `ModelOption` | Returns the model whose `id` equals `value`, or `null`. |
| `destroy()` | `void` | Removes the primitive and its listeners. |

---

## Templates

| Template | Default | Used for |
|---|---|---|
| `triggerTemplate` | `null` | Content of the trigger. |
| `itemTemplate` | `null` | Content of each model row. |
| `profileTemplate` | `null` | Content of each profile row. |
| `emptyTemplate` | `null` | Content shown when no model matches. |

A template is a string or a function.

---

## Basic Example

```typescript
import { ModelSelectorPrimitive } from '@syncfusion/ej2-interactive-chat';

let selector: ModelSelectorPrimitive = new ModelSelectorPrimitive({
    models: [
        { id: 'sonnet', name: 'Claude Sonnet', info: 'Balanced', thinkingLevels: ['Low', 'Med', 'High'], defaultThinking: 'Med' },
        { id: 'opus', name: 'Claude Opus', info: 'Most capable', thinkingLevels: ['Low', 'High'] }
    ],
    value: 'sonnet',
    thinking: 'Med',
    change: (args: any): void => {
        console.log('Selected model: ' + args.model);
    }
});

selector.appendTo('#placeholder');
```

---

## Default Behaviour

- `value` and `thinking` start as the given values. With no `thinking`, the model's `defaultThinking` is used when it is set.
- Choosing a model that differs from `value` raises `change`. If not cancelled, `value` is updated and the popup closes.
- Choosing a thinking level that the model supports raises `thinkingChange`.
- Choosing a locked model raises `lockedSelect` and does not change `value`.
- `open()` does nothing when `disabled` or when the popup is open.

---

## Edge Cases

- **Unknown value:** when `value` matches no model, `getSelectedModel()` returns `null`.
- **Unsupported thinking level:** a level not in the model's `thinkingLevels` is not applied.
- **Locked models:** a model is locked when `lockedReason` is set. Use `restrictedModels: 'Hide'` to omit them.
- **Cancelled change:** `cancel = true` in `change` keeps the previous model.
- **Repeated `open()`:** a second call while the first is pending does nothing.

---

## Restrictions

- The primitive does not fetch models. The application supplies `models`, `providers` and `profiles`.
- The primitive does not call a model. The application sends the request with the selected `value` and `thinking`.

---

## Best Practices

- Store `value` and `thinking` from `change` and `thinkingChange`, so the application always knows the active combination.
- Set `defaultThinking` on each model that lists `thinkingLevels`, so the initial level is always valid.
- Use profiles for common combinations rather than asking users to pick a model and a level each time.
- Call `destroy()` when the host view is removed.

---

## UG and Source Differences

- **Top-level `thinkingLevels` and `capabilities` (conflict):** the user guide lists both as properties of the primitive. The source has neither on the primitive. Both exist only on `ModelOption`. This guide documents the source.
- **`thinking` and `profile` (UG omission):** the user guide does not list `thinking` or `profile`. The source has both as properties, and this guide documents them.
- **`ModelProvider` and `ModelProfile` fields:** the user guide describes them only in general terms. The fields above come from the source.
- **Events and methods:** the events (`change`, `thinkingChange`, `lockedSelect`, `beforeOpen`, `opened`, `closed`, `created`) and the methods (`open`, `close`, `getSelectedModel`, `destroy`) match between the user guide and the source.
