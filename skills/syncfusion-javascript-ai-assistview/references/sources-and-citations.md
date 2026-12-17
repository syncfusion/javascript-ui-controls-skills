# Sources and Citations

## Table of Contents
- [Overview](#overview)
- [Providing Sources](#providing-sources)
- [Citation Markers](#citation-markers)
- [Showing Citation Chips](#showing-citation-chips)
- [Link Confirmation](#link-confirmation)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

Citations link statements in an AI response to the sources they come from. A response refers to a source with a number in square brackets, such as `[1]`. The AI AssistView renders each reference as a citation chip. Activating a chip opens the Sources panel, and hovering or focusing it shows a preview card with the title, domain and snippet. Source: `src/ai-assistview/core/markdown.ts`, `core/format.ts`, `core/security.ts`; UG page `ej2-javascript/ai-assistview/citations.md`.

## Providing Sources

The `sources` field is set on each `Prompt` model in the `prompts` array. Each source has this shape:

| Field | Type | Required | Description |
|---|---|---|---|
| `title` | `string` | Yes | Title of the source. |
| `url` | `string` | Yes | Address of the source. |
| `domain` | `string` | Yes | Domain name shown with the source. |
| `snippet` | `string` | No | Excerpt from the source. |
| `index` | `number` | No | Number used in the text as `[n]`. When not set, the position in `sources` (starting at 1) is used. |

Source: `Source` interface in `src/ai-assistview/core/types.ts`.

```ts
import { AIAssistView, PromptModel } from '@syncfusion/ej2-interactive-chat';

const prompts: PromptModel[] = [
    {
        id: 'p1',
        prompt: 'Where does the sun rise?',
        response: 'The sun rises in the east [1]. It is a star [2].',
        sources: [
            { title: 'Sunrise', url: 'https://example.com/sunrise', domain: 'example.com', snippet: 'The sun rises in the east.' },
            { title: 'Sun', url: 'https://example.com/sun', domain: 'example.com', index: 2 }
        ]
    }
];
const assistView: AIAssistView = new AIAssistView({ prompts: prompts, showCitations: true });
assistView.appendTo('#assistview');
```

## Citation Markers

- A marker is `[n]` with one or two digits. It is replaced only when a source with that number exists. A marker with no matching source stays as plain text.
- The space before a marker is kept, so `text [1].` renders as a chip followed by a period.
- A Markdown link with a label and a URL, written by some providers, is consumed with the link. When the URL matches a source, the link renders as the source's chip.

## Showing Citation Chips

| Property | Type | Default | Description |
|---|---|---|---|
| `showCitations` | `boolean` | `true` | Renders `[n]` references as citation chips. When `false`, matched markers are removed from the text. |

Unmatched markers are never removed.

## Link Confirmation

| Property | Type | Default | Description |
|---|---|---|---|
| `confirmExternalLinks` | `boolean` | `true` | Asks the user to confirm before opening a link to another site. |
| `trustedLinkDomains` | `string[]` | `[]` | Domains whose links open without the confirmation. |

```ts
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    confirmExternalLinks: true,
    trustedLinkDomains: ['docs.example.com']
});
```

Links are opened through the same check (`needsConfirmation`): a trusted domain, or `confirmExternalLinks: false`, opens the link directly in a new tab.

## Events

Citation and link actions do not raise a dedicated event. The `assistEvent` event carries the runtime events of the component; no citation-specific event is documented in the source.

## Default Behaviour

- Matched `[n]` markers render as citation chips.
- Links to other sites ask for confirmation.
- The Sources panel opens when a chip is activated.

## Edge Cases

- `showCitations: false` removes matched markers from the text.
- A source with an `index` that does not match any `[n]` marker has no chip.
- Markers with three digits are not matched (the pattern is one or two digits).

## Restrictions

- A marker is matched to the first source with that number; keep `index` values unique within one response.

## Best Practices

- Give every source a `snippet` so users can check the claim without opening the page.
- Keep `index` aligned with the order of the `[n]` markers in the response text.
- Add your own domains to `trustedLinkDomains` only when you control their content.
- Keep `confirmExternalLinks` at `true` for user-generated or third-party sources.

## Summary

Send sources with each response, use `[n]` markers in the text, and control the chips with `showCitations`. Keep `confirmExternalLinks` on and list only trusted domains in `trustedLinkDomains`.

Related: [assist-view-configuration.md](assist-view-configuration.md), [methods-and-events.md](methods-and-events.md), [ai-integrations.md](ai-integrations.md).
