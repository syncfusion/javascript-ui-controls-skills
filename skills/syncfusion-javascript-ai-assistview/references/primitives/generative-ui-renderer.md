# Generative UI Renderer primitive

The Syncfusion user guide has no page for the Generative UI Renderer, so this reference is taken from the source in `src/primitives/generative-ui-renderer`. It covers `GenerativeUIRendererPrimitive` from `@syncfusion/ej2-interactive-chat`, which renders a payload of UI elements or an A2UI message stream as interactive components, with validation, limits, streaming and retry.

---

## Table of Contents
- [Overview](#overview)
- [Constructor and destroy](#constructor-and-destroy)
- [Payload Formats](#payload-formats)
- [Properties](#properties)
- [Limits](#limits)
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

`GenerativeUIRendererPrimitive` takes a `payload` and renders it. The payload is either an element tree (`Elements`) or an A2UI message stream (`A2UI`). `Auto` detects the format. The renderer checks the payload against the limits and the validation mode, shows skeletons while it streams, shows an error or retry state when the payload is invalid, and calls the `action` event when a rendered component raises an action.

---

## Constructor and destroy

```typescript
new GenerativeUIRendererPrimitive(options?: GenerativeUIRendererPrimitiveModel, element?: string | HTMLElement)
```

`options` holds the initial property values and event handlers. `element` is the host element or its id; call `appendTo()` to render.

```typescript
renderer.destroy();
```

`destroy()` disconnects the resize observer, cancels the pending animation frame, removes the rendered nodes and calls the base destroy. It does nothing when already destroyed.

---

## Payload Formats

| `format` | Meaning |
|---|---|
| `'Auto'` | Detects the format from the payload. Default. |
| `'Elements'` | A tree of elements, with a root and an `elements` map. |
| `'A2UI'` | A2UI messages, one object or an array, in version `1.0` or `0.9.1`. |

`payload` accepts an object, an array of objects, or the JSON text of either. Text is parsed with the `maxPayloadBytes` limit. The current A2UI version is exported as `A2UI_VERSION` (`'1.0'`), and the supported versions as `A2UI_SUPPORTED_VERSIONS` (`['0.9.1', '1.0']`).

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `payload` | `object \| object[] \| string` | `null` | The payload to render. |
| `format` | `'Auto' \| 'Elements' \| 'A2UI'` | `'Auto'` | Payload format. |
| `data` | `object` | `null` | Data bound into the components by pointer. |
| `streaming` | `boolean` | `false` | Shows skeletons for parts that are still arriving. |
| `errorText` | `string` | `''` | Error text shown in the error state. |
| `a2uiSurfaceId` | `string` | `''` | Surface id of the A2UI stream. |
| `a2uiCatalogIds` | `string[]` | `[]` | Catalog ids the A2UI surface may use. |
| `a2uiVersions` | `string[]` | `['0.9.1', '1.0']` | A2UI versions accepted. |
| `allowedActions` | `string[]` | `[]` | Action names a component may raise. |
| `validationMode` | `'Lenient' \| 'Strict'` | `'Lenient'` | `Strict` rejects the whole payload on any error-severity issue; `Lenient` keeps the surface and blocks only the nodes with errors. |
| `limits` | `GenerativeUILimits` | see [Limits](#limits) | Size limits for the payload. |
| `allowDataImageUrls` | `boolean` | `false` | Allows `data:` image URLs in components. |
| `redactionSettings` | `RedactionSettings` | `null` | Redacts sensitive values in rendered text. |
| `title` | `string` | `''` | Title of the rendered surface. |
| `showIssueDetails` | `boolean` | `true` | Shows the issue list in the error state. |
| `showRetry` | `boolean` | `true` | Shows a retry button in the error state. |
| `errorIconCss` / `warningIconCss` / `retryIconCss` | `string` | `''` | CSS classes of the state icons. |

---

## Limits

`limits` is a `GenerativeUILimits` complex property with these fields. Defaults are shown.

| Field | Type | Default | Description |
|---|---|---|---|
| `maxPayloadBytes` | `number` | `262144` | Maximum UTF-16 length of a string payload. |
| `maxNodes` | `number` | `500` | Maximum number of nodes. |
| `maxDepth` | `number` | `16` | Maximum nesting depth. |
| `maxChildren` | `number` | `100` | Maximum children per node. |
| `maxStringLength` | `number` | `4000` | Maximum length of a string value. |

---

## Events

| Event | Argument type | Fires when |
|---|---|---|
| `created` | `Object` | The primitive has been rendered. |
| `action` | `GenerativeUIActionEventArgs` | A rendered component raises an action. |
| `dataChange` | `GenerativeUIDataChangeEventArgs` | A bound value changes. |
| `validationComplete` | `GenerativeUIValidationEventArgs` | A payload has been validated. |
| `renderStateChange` | `GenerativeUIRenderStateEventArgs` | The render state changes. |
| `nodeError` | `GenerativeUINodeErrorEventArgs` | A single node fails to render. |
| `retry` | `GenerativeUIRetryEventArgs` | The user presses retry. |

**Argument fields (main ones)**

- `GenerativeUIActionEventArgs`: `action`, `eventName`, `nodeId`, `componentType`, `params`, `data`, `a2uiMessage?`, `cancel`.
- `GenerativeUIDataChangeEventArgs`: `path`, `value`, `previousValue`, `nodeId`, `cancel`.
- `GenerativeUIValidationEventArgs`: `valid: boolean`, `issues: GenerativeUIIssue[]`, `nodeCount: number`, `a2uiErrors?`.
- `GenerativeUIRenderStateEventArgs`: `previousState`, `state`. `GenerativeUIRenderState` is `'Empty' | 'Loading' | 'Partial' | 'Ready' | 'Invalid' | 'Error'`.
- `GenerativeUINodeErrorEventArgs`: `nodeId`, `componentType`, `error: Error`.
- `GenerativeUIRetryEventArgs`: `errorText`, `cancel`.

Set `cancel = true` in `action`, `dataChange` or `retry` to stop the action.

---

## Methods

| Method | Returns | Description |
|---|---|---|
| `registerComponent(name, definition, replace?)` | `void` | Registers an application component. The name must match `/^[A-Z][A-Za-z0-9_]{0,63}$/`, and a definition needs a `render` function. Throws on a duplicate name unless `replace` is `true`. |
| `unregisterComponent(name)` | `void` | Removes a registered component. |
| `getRegisteredComponents()` | `string[]` | Lists the registered component names. |
| `registerCatalog(catalog, replace?)` | `void` | Registers a catalog of components. `replace` defaults to `false`. |
| `unregisterCatalog(id)` | `void` | Removes a catalog. |
| `getRegisteredCatalogs()` | `GenerativeUICatalogInfo[]` | Lists the registered catalogs. |
| `validate(payload?)` | `GenerativeUIIssue[]` | Checks a payload without rendering it. With no argument, returns the issues of the rendered payload. |
| `applyPatch(ops)` | `GenerativeUIIssue[]` | Applies JSON-Patch style operations and re-renders the affected nodes. Returns the issues of skipped operations. Not used for A2UI surfaces. |
| `destroy()` | `void` | Removes the primitive and its listeners. |

`GenerativeUIPatchOperation` and `GenerativeUIIssue` are exported types. `GenerativeUIIssue` has `code`, `severity` and `message`.

---

## Templates

| Template | Default | Used for |
|---|---|---|
| `emptyTemplate` | `null` | Shown when there is no payload. |
| `loadingTemplate` | `null` | Shown while loading. |
| `errorTemplate` | `null` | Shown in the error state. |
| `invalidTemplate` | `null` | Shown in the invalid state. |
| `unsupportedTemplate` | `null` | Shown for an unsupported format or component. |
| `nodeErrorTemplate` | `null` | Shown in place of a node that failed to render. |

A template is a string or a function.

---

## Basic Example

```typescript
import { GenerativeUIRendererPrimitive } from '@syncfusion/ej2-interactive-chat';

let renderer: GenerativeUIRendererPrimitive = new GenerativeUIRendererPrimitive({
    payload: {
        root: 'order',
        elements: {
            order: { type: 'Badge', props: { label: 'Order placed' } }
        }
    },
    format: 'Elements',
    validationMode: 'Strict',
    renderStateChange: (args: any): void => {
        console.log('State: ' + args.state);
    }
});

renderer.registerComponent('Badge', {
    props: { label: { type: 'string' } },
    render: (props: any): HTMLElement => {
        let badge: HTMLElement = document.createElement('span');
        badge.textContent = props.label;
        return badge;
    }
});

renderer.appendTo('#placeholder');
```

---

## Default Behaviour

- With `format: 'Auto'`, the format is detected from the payload.
- `Lenient` validation renders what it can and reports the issues in `validationComplete`. `Strict` treats any issue as an invalid payload and shows the invalid state.
- While `streaming` is `true`, missing parts show skeletons instead of an error.
- Setting `payload` validates and renders it, then raises `validationComplete` and `renderStateChange`.
- A failing node raises `nodeError` and shows `nodeErrorTemplate` or a default message; the rest of the payload still renders.
- The error state shows a retry button when `showRetry` is `true`; pressing it raises `retry`.

---

## Edge Cases

- **Oversized payload:** a payload over `maxPayloadBytes`, or a tree over `maxNodes`, `maxDepth` or `maxChildren`, is rejected with an issue instead of rendering.
- **Invalid JSON text:** a `payload` string that does not parse is reported as an issue.
- **Duplicate component name:** `registerComponent` throws unless `replace` is `true`.
- **Patch on an A2UI surface:** `applyPatch` returns a `format` issue; A2UI surfaces are updated with A2UI messages.
- **`data:` image URLs:** blocked unless `allowDataImageUrls` is `true`.
- **Unknown component:** it is not rendered, and the `unsupportedTemplate` is used.

---

## Restrictions

- Component names must start with an uppercase letter and contain only letters, digits and underscores, up to 64 characters.
- `allowedActions` limits which actions a component may raise. Other actions are not sent to `action`.
- The renderer does not run the components' own network or script code. Components must be defined by the application through `registerComponent` or a catalog.
- Payload text is parsed as JSON only; it is not executed.

---

## Best Practices

- Use `validationMode: 'Strict'` for model output, so malformed trees are caught before they reach users.
- Set `limits` to the smallest sizes your content needs, to bound the cost of a bad payload.
- Keep `allowedActions` to the actions your application handles.
- Use `validate()` to check a payload on the server or before setting `payload`, and show `issues` to the author.
- Use `applyPatch()` for incremental updates to an `Elements` tree rather than resetting `payload` each time.
- Call `destroy()` when the host view is removed.

---

## UG and Source Differences

- The Syncfusion user guide has no page for this primitive. Every item above is taken from the source.
- The source defines `redactionSettings`, `allowDataImageUrls` and the state icon properties. They are documented here from the source.
- The source has no top-level property named `components`; components are registered through `registerComponent` and catalogs.
