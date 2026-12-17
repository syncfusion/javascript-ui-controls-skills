# Quote Selected Text

## Table of Contents
- [Overview](#overview)
- [Quoting a Response](#quoting-a-response)
- [Setting the Quote from Code](#setting-the-quote-from-code)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

Quote reply lets users reply to a specific part of an AI response. The user selects text in an answer and chooses Quote in reply, or presses Alt+Q. The selected text is placed in the prompt input as a quote, so the next prompt refers to that part and the model can respond to it directly. Source: `src/ai-assistview/ai-assistview.ts` (`setQuotedText`), `src/ai-assistview/views/thread.ts` (Alt+Q); UG page `ej2-javascript/ai-assistview/quote-reply.md`.

## Quoting a Response

When the user selects text in an assistant answer and chooses Quote in reply, the text is placed in the prompt as a quote. The user adds a question and sends the prompt. Quotes longer than 800 characters (`QUOTE_MAX_CHARS`) are shortened and the shortened part ends with an ellipsis (`…`).

The quote is exported with the prompt as a block quote in Markdown export.

## Setting the Quote from Code

| Member | Signature | Description |
|---|---|---|
| `setQuotedText` | `setQuotedText(text: string \| null, sourceMessageId?: string): void` | Sets the quote in reply, or clears it when `text` is `null`. |

- `text` is the quoted text. Quotes longer than 800 characters are shortened.
- `sourceMessageId` is the id of the answer the quote comes from. When it names an existing message in the open conversation, the quote links back to that answer. Otherwise the link is not set.

```ts
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const prompts: PromptModel[] = [
    { id: 'p1', prompt: 'What is quote reply?', response: 'Quote reply lets users reply to a part of an answer.' }
];
const assistView: AIAssistView = new AIAssistView({ prompts: prompts });
assistView.appendTo('#assistview');
assistView.setQuotedText('Quote reply lets users reply to a part of an answer.', 'p1');
assistView.setQuotedText(null);
```

## Events

No event is documented for quote reply in the UG or the source. The quote is part of the composer state.

## Default Behaviour

- The quote action is available when text is selected in an assistant answer.
- Alt+Q quotes the current selection when the quote button is open.
- Without `sourceMessageId`, the quote has no link to the answer.

## Edge Cases

- A selection longer than 800 characters is shortened with `…` in the prompt.
- `setQuotedText` with an id that is not a message of the open conversation sets the quote without a link.

## Restrictions

- The `sourceMessageId` must name a message of the open conversation to create the link.

## Best Practices

- Pass `sourceMessageId` from your own references so users can navigate back to the answer.
- Keep quoted text short; ask the user to select the relevant sentence rather than a whole answer.

## Summary

Users quote a part of an answer with the quote button or Alt+Q. Use `setQuotedText` to set or clear the quote from code, and pass `sourceMessageId` to keep the link to the answer. Quotes over 800 characters are shortened.

Related: [methods-and-events.md](methods-and-events.md), [assist-view-configuration.md](assist-view-configuration.md).
