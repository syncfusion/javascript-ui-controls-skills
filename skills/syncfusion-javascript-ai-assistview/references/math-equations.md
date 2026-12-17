# Math Equations

## Table of Contents
- [Overview](#overview)
- [Writing Math in Responses](#writing-math-in-responses)
- [Delimiters](#delimiters)
- [Loading KaTeX](#loading-katex)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

AI responses often contain formulas. The AI AssistView renders LaTeX math in responses with KaTeX, so equations appear as formatted mathematics instead of raw markup. KaTeX loads lazily on the first equation. Source: `src/ai-assistview/core/markdown.ts` (delimiters), `src/ai-assistview/dom/hydrate.ts` (loading and rendering), `src/ai-assistview/ai-assistview.ts` (`libraryLoaders`); UG page `ej2-javascript/ai-assistview/math-equations.md`.

## Writing Math in Responses

Write LaTeX in the response text. The UG page documents only the rendering; the delimiters below are taken from the source.

## Delimiters

| Form | Kind | Example |
|---|---|---|
| `$...$` | Inline | `$E = mc^2$` |
| `$$` on its own line, through to a closing `$$` | Display | a line `$$`, the formula, then `$$` |
| `\(...\)` | Inline | `\(a^2 + b^2\)` |
| `\[...\]` | Display | a line `\[`, the formula, then `\]` |

The UG shows `$$` and `\[` as display forms. In the source, a display block opens at the start of a line; the formula may follow the opener on the same line and the block closes on the same line when the closer is there too.

Rules for `$...$` in the source:
- The opening `$` must not follow a word character, a backslash or another `$`, and must be followed by a non-space character.
- The closing `$` must not be preceded by a space or a backslash, and must not be followed by a word character.
- The text between the two `$` is on one line.

Display math written as `$$` or `\[` on its own line can span several lines.

```ts
import { AIAssistView, PromptModel } from '@syncfusion/ej2-interactive-chat';

const prompts: PromptModel[] = [
    {
        id: 'p1',
        prompt: 'What is Einstein\'s energy formula?',
        response: 'The energy is $E = mc^2$.\n\n$$\\int_0^1 x\\,dx = \\tfrac{1}{2}$$'
    }
];
const assistView: AIAssistView = new AIAssistView({ prompts: prompts });
assistView.appendTo('#assistview');
```

## Loading KaTeX

| Property | Type | Default | Description |
|---|---|---|---|
| `libraryLoaders` | `Loaders` | `null` | Supplies the KaTeX and Mermaid libraries. |

`Loaders` has two optional members:

| Member | Type | Description |
|---|---|---|
| `katex` | `() => Promise<KatexLike>` | Returns the KaTeX library. |
| `mermaid` | `() => Promise<MermaidLike>` | Returns the Mermaid library. |

When `libraryLoaders.katex` is not set, the component loads `katex` with AMD `require`, or uses the global `katex` object when it is on the page.

```ts
import { AIAssistView, Loaders } from '@syncfusion/ej2-interactive-chat';
import katex from 'katex';

const loaders: Loaders = {
    katex: (): Promise<any> => Promise.resolve(katex)
};
const assistView: AIAssistView = new AIAssistView({ libraryLoaders: loaders });
assistView.appendTo('#assistview');
```

`katex` is rendered with `output: 'mathml'`, `throwOnError: false`, `strict: 'ignore'`, `trust: false`, `maxExpand: 1000` and `maxSize: 50`.

## Events

If KaTeX cannot be loaded, the component raises `assistEvent` once with `eventName` `'renderError'` and a payload of `{ partType: 'math', library: 'katex', reason: 'load' }`.

```ts
import { AIAssistView, AssistEventArgs } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    assistEvent: (args: AssistEventArgs): void => {
        if (args.eventName === 'renderError') {
            console.warn('Math library failed:', args.payload);
        }
    }
});
```

## Default Behaviour

- KaTeX loads on the first response that contains math. Responses without math never load it.
- Math that fails to parse is shown with `throwOnError: false`, so the response is not blocked.
- Math is rendered as MathML.

## Edge Cases

- A `$` followed by a space is not math (for example a price such as `$ 5`).
- A `$...$` pair that spans two lines is not matched; use a display block for a multi-line formula.
- A failed load is reported once; the raw text stays visible.

## Restrictions

- KaTeX is not bundled; the library must be reachable through `require` or a global `katex`, or supplied through `libraryLoaders.katex`.
- `trust` is `false`, so commands that KaTeX would run as trusted are not rendered.

## Best Practices

- Supply `libraryLoaders.katex` when your application bundles KaTeX, so no network load is needed.
- Ask the model to use `$...$` and `$$...$$`; these are the most common forms.
- Listen to `assistEvent` for `renderError` to show a fallback message.

## Summary

Responses render LaTeX with KaTeX through four delimiter forms. KaTeX loads on first use from `libraryLoaders.katex`, a global, or AMD `require`.

Related: [mermaid-diagrams.md](mermaid-diagrams.md), [generative-ui.md](generative-ui.md), [appearance.md](appearance.md).
