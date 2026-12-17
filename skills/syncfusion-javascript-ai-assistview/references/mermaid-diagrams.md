# Mermaid Diagrams

## Table of Contents
- [Overview](#overview)
- [Fenced Block Format](#fenced-block-format)
- [Supported Diagram Types](#supported-diagram-types)
- [Diagram Cards](#diagram-cards)
- [Loading Mermaid](#loading-mermaid)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

A response can explain a process, system or relationship as a diagram. When the response contains a fenced code block with the language `mermaid`, the AI AssistView renders it as a diagram card. Users can view the diagram, see the Mermaid source, copy it, or open it in the canvas. Source: `src/ai-assistview/core/markdown.ts` (fence detection), `src/ai-assistview/core/diagram.ts` (repair), `src/ai-assistview/dom/hydrate.ts` (rendering); UG page `ej2-javascript/ai-assistview/mermaid-diagrams.md`.

## Fenced Block Format

Write the diagram as a fenced block whose language is `mermaid`:

````text
```mermaid
flowchart LR
    A[Start] --> B{Ready?}
    B -->|Yes| C[Ship]
    B -->|No| D[Wait]
```
````

- The fence language must be exactly `mermaid`.
- A `%%` comment line may appear before the diagram keyword.
- A block that is still streaming shows a pending placeholder until it is closed.

```ts
import { AIAssistView, PromptModel } from '@syncfusion/ej2-interactive-chat';

const prompts: PromptModel[] = [
    {
        id: 'p1',
        prompt: 'Draw the release flow.',
        response: 'Here is the flow:\n\n```mermaid\nflowchart LR\n    A[Code] --> B[Test] --> C[Release]\n```'
    }
];
const assistView: AIAssistView = new AIAssistView({ prompts: prompts });
assistView.appendTo('#assistview');
```

## Supported Diagram Types

The UG lists these keywords. The component passes the block to the Mermaid library, so the library decides which types render.

| Diagram type | Source keyword |
|---|---|
| Flowchart | `flowchart` or `graph` |
| Sequence diagram | `sequenceDiagram` |
| Class diagram | `classDiagram` |
| State diagram | `stateDiagram-v2` |
| Entity-relationship diagram | `erDiagram` |
| XY chart | `xychart-beta` |
| Gantt chart | `gantt` |
| Pie chart | `pie` |
| User journey | `journey` |
| Mind map | `mindmap` |
| Timeline | `timeline` |
| Git graph | `gitGraph` |
| Quadrant chart | `quadrantChart` |
| Sankey diagram | `sankey-beta` |
| Block diagram | `block-beta` |

Other types fall back to the raw-source view.

## Diagram Cards

| Action | Description |
|---|---|
| Diagram | Shows the rendered diagram. |
| Code | Shows the Mermaid source. |
| Copy | Copies the Mermaid source. |
| Open in canvas | Opens the diagram in the canvas. |

When the model writes Mermaid that the library cannot parse, the component repairs the source and renders it again. The repair quotes labels that contain brackets, braces, quotes or a leading slash, escapes inner quotes, and renames a node id `end` to `End`.

## Loading Mermaid

| Property | Type | Default | Description |
|---|---|---|---|
| `libraryLoaders` | `Loaders` | `null` | Supplies the Mermaid library through `libraryLoaders.mermaid`. |

When `libraryLoaders.mermaid` is not set, the component loads `mermaid` with AMD `require`, or uses the global `mermaid` object when it is on the page. The library is loaded when the first diagram is shown.

```ts
import { AIAssistView, Loaders } from '@syncfusion/ej2-interactive-chat';
import mermaid from 'mermaid';

const loaders: Loaders = {
    mermaid: (): Promise<any> => Promise.resolve(mermaid)
};
const assistView: AIAssistView = new AIAssistView({ libraryLoaders: loaders });
assistView.appendTo('#assistview');
```

The component initialises Mermaid with `startOnLoad: false`, `securityLevel: 'strict'`, `theme: 'base'` and `htmlLabels: false`.

## Events

If Mermaid cannot be loaded, the component raises `assistEvent` once with `eventName` `'renderError'` and a payload of `{ partType: 'diagram', library: 'mermaid', reason: 'load' }`.

## Default Behaviour

- A `mermaid` block renders as a diagram card as soon as it is closed.
- Mermaid loads on the first diagram; responses without diagrams do not load it.
- Mermaid runs at the `strict` security level, so scripts and click handlers in the source are not run.

## Edge Cases

- A block that is not closed while streaming shows a pending placeholder, not a broken diagram.
- A block with an unsupported type shows the raw source.
- Labels with brackets or quotes are repaired before a second render attempt.
- A fence with another language (for example `flowchart`) is shown as an ordinary code block, not a diagram.

## Restrictions

- The fence language must be `mermaid`; the diagram keyword alone does not make a diagram.
- Mermaid is not bundled; it must be reachable through `require`, a global, or `libraryLoaders.mermaid`.
- The security level is fixed to `strict`.

## Best Practices

- Ask the model to use a `mermaid` fence and one diagram per block.
- Supply `libraryLoaders.mermaid` when your application bundles Mermaid.
- Keep labels short and plain to reduce the chance of a repair.
- Listen to `assistEvent` for `renderError` to show a fallback message.

## Summary

A `mermaid` fenced block in a response renders as a diagram card with view, code, copy and canvas actions. Mermaid loads on first use from `libraryLoaders.mermaid`, a global, or AMD `require`.

Related: [math-equations.md](math-equations.md), [generative-ui.md](generative-ui.md), [appearance.md](appearance.md).
