# Prompt History Recall

## Table of Contents
- [Overview](#overview)
- [Recalling Earlier Prompts](#recalling-earlier-prompts)
- [Message Queue](#message-queue)
- [Steering a Running Response](#steering-a-running-response)
- [Limiting Prompt Length](#limiting-prompt-length)
- [Events](#events)
- [Methods](#methods)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

Users can keep typing while the assistant responds. Messages sent during a response wait in a queue or join the running response, and users can recall earlier prompts with the keyboard, as in a terminal. Recall is built in and has no property. The UG documents it in `ej2-javascript/ai-assistview/assist-view.md` (section "Prompt history recall"); there is no separate UG page. Source: `src/ai-assistview/views/composer.ts` (`recallPrompt`), `src/ai-assistview/ai-assistview.ts`.

## Recalling Earlier Prompts

| Key | When | Result |
|---|---|---|
| `ArrowUp` | Input is empty | Shows the previous prompt. |
| `ArrowUp` | A prompt is shown and the caret is at the start | Moves to an earlier prompt. |
| `ArrowDown` | A prompt is shown and the caret is at the end | Moves to the next (newer) prompt. |
| `ArrowDown` | After the newest prompt | Restores the draft that was being typed. |

Typing ends recall. When an escape-saved draft exists and the input is empty, `ArrowUp` restores that draft.

## Message Queue

| Property | Type | Default | Description |
|---|---|---|---|
| `allowMessageQueue` | `boolean` | `true` | Messages sent while a response runs wait in a queue and are sent when it completes. When `false`, the message stays in the input. |

| Member | Signature | Description |
|---|---|---|
| `clearQueue` | `clearQueue(): void` | Removes the queued messages of the open conversation. |

| Event | Arguments | Fires when |
|---|---|---|
| `messageQueued` | `AssistEventArgs` with `payload` `{ queueId, text, position }` | A message is queued. |

## Steering a Running Response

| Property | Type | Default | Description |
|---|---|---|---|
| `steering` | `boolean` | `null` | Messages sent while a response runs join it at the next model turn. `null` uses the provider's `steering` option, which is on by default. |

The `steerRequest` event fires when the user sends a message to the running response. It is used with your own back end. Without a handler, such messages are queued.

## Limiting Prompt Length

| Property | Type | Default | Description |
|---|---|---|---|
| `promptMaxLength` | `number` | `0` | Longest prompt, in characters, that can be sent. `0` uses the server limit, or 32000 characters when the server sets none. |

A longer text shows a message and the Send button stays disabled.

```ts
import { AIAssistView, AssistEventArgs } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    allowMessageQueue: true,
    promptMaxLength: 2000,
    messageQueued: (args: AssistEventArgs): void => {
        console.log('Queued', args.payload);
    }
});
assistView.appendTo('#assistview');
assistView.clearQueue();
```

## Events

| Event | Type | Payload |
|---|---|---|
| `messageQueued` | `EmitType<AssistEventArgs>` | `queueId`, `text`, `position` |
| `steerRequest` | `EmitType<AssistEventArgs>` | Message sent to the running response. |

## Methods

| Method | Signature | Description |
|---|---|---|
| `clearQueue` | `clearQueue(): void` | Clears the queued messages of the open conversation. |

## Default Behaviour

- Arrow keys recall prompts only when the input is empty or the caret is at the start or end, as described above.
- A message sent during a response is queued and sent after the response.
- Recall moves through the prompts of the open conversation.

## Edge Cases

- With no earlier prompts, recall does nothing and the draft stays in the input.
- `ArrowUp` in a non-empty input with the caret in the middle moves the caret; it does not recall.

## Restrictions

- Recall is not configurable; no property turns it off.
- Recall covers only prompts of the open conversation.

## Best Practices

- Keep `allowMessageQueue` at `true` so users do not lose a message typed during a long response.
- Handle `steerRequest` only when your back end can apply the message to a running response.
- Call `clearQueue` when the user cancels a run and the queued messages are no longer wanted.

## Summary

Recall needs no configuration: arrow keys move through earlier prompts, and messages sent during a response are queued or steered. Use `allowMessageQueue`, `steering`, `promptMaxLength`, `clearQueue` and the `messageQueued` and `steerRequest` events to control the behaviour.

Related: [assist-view-configuration.md](assist-view-configuration.md), [methods-and-events.md](methods-and-events.md), [toolbar-configuration.md](toolbar-configuration.md).
