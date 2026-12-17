# Answer Feedback

## Table of Contents
- [Overview](#overview)
- [Rating a Response](#rating-a-response)
- [Properties](#properties)
- [Events](#events)
- [Transport](#transport)
- [Setting Feedback from Code](#setting-feedback-from-code)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

Each AI response can be rated helpful (thumb up) or unhelpful (thumb down). A thumb-down opens a short form where the user picks reasons and adds an optional comment. Ratings are stored on the response and reported through the `responseFeedback` event. No UG page covers feedback; this reference is documented from the source (`src/ai-assistview/core/runtime.ts` `setFeedback`, `src/ai-assistview/core/thread.ts` `FEEDBACK_REASONS`, `src/ai-assistview/ai-assistview.ts`).

## Rating a Response

- Thumb up stores `isResponseHelpful` as `true`.
- Thumb down stores `isResponseHelpful` as `false` and opens the reasons form.
- Clicking the same thumb again clears the rating to `null`.

The reason ids are `notFactual`, `didntFollow`, `wrongTool`, `tooLong` and `formatting`. Their labels are shown from the localised `feedback.<id>` strings.

## Properties

These fields are set on each `Prompt` in the `prompts` collection.

| Property | Type | Default | Description |
|---|---|---|---|
| `isResponseHelpful` | `boolean` | `null` | `true` helpful, `false` unhelpful, `null` not rated. |
| `feedbackReasons` | `string[]` | `null` | Reason ids of an unhelpful rating. |
| `feedbackComment` | `string` | `null` | Comment of an unhelpful rating. |

```ts
import { AIAssistView, PromptModel } from '@syncfusion/ej2-interactive-chat';

const prompts: PromptModel[] = [
    {
        id: 'p1',
        prompt: 'Summarise the report.',
        response: 'The report covers Q3 revenue.',
        isResponseHelpful: false,
        feedbackReasons: ['notFactual'],
        feedbackComment: 'The revenue figure is wrong.'
    }
];
const assistView: AIAssistView = new AIAssistView({ prompts: prompts });
assistView.appendTo('#assistview');
```

## Events

| Event | Arguments | Fires when |
|---|---|---|
| `responseFeedback` | `AssistEventArgs` with `eventName` `'feedback'` and `payload` `{ messageId, threadId, value, reasons, reasonLabels, comment }` | A response is rated, the reasons or comment change, or a rating is cleared. |

- `value` is `'positive'`, `'negative'` or `null` (cleared).
- `reasons` holds the reason ids; `reasonLabels` holds the localised labels.
- `comment` is the free-text comment.

```ts
import { AIAssistView, AssistEventArgs } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    responseFeedback: (args: AssistEventArgs): void => {
        const detail: any = args.payload;
        console.log(detail.messageId, detail.value, detail.reasons);
    }
});
```

## Transport

When your transport defines `sendFeedback(messageId, value, reasons, comment)`, the component calls it with the same values as the `responseFeedback` event. Clearing a rating is also reported with `value` `null`, so your server can remove it. The source calls this from a `transport` object; the UG does not document it.

## Setting Feedback from Code

The component stores ratings in the response model. Set `isResponseHelpful`, `feedbackReasons` and `feedbackComment` on the prompt, or change them with the `prompts` collection, to show a stored rating when the conversation loads.

## Default Behaviour

- Responses start unrated (`isResponseHelpful` is `null`).
- Thumb-down shows the reasons form; reasons and the comment are optional.
- The `responseFeedback` event fires for every change, including a cleared rating.

## Edge Cases

- A reason id outside the five listed ids has no label of its own; its raw id is shown.

## Restrictions

- The reason list is fixed to the five ids above; the source defines no property to add reasons.

## Best Practices

- Persist the rating with the message id in your own store, and read it back into `isResponseHelpful` when the conversation loads.
- Use `sendFeedback` on the transport when your server needs each change; use `responseFeedback` for your own UI logic.
- Read `reasons` as ids, not labels, when you analyse feedback.

## Summary

Each response carries a thumb-up or thumb-down rating with reasons and an optional comment. Read them from `isResponseHelpful`, `feedbackReasons` and `feedbackComment`, and listen to `responseFeedback` for each change.

Related: [methods-and-events.md](methods-and-events.md), [telemetry.md](telemetry.md), [assist-view-configuration.md](assist-view-configuration.md).
