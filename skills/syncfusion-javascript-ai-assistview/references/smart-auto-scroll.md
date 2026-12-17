# Smart Auto-Scroll

## Table of Contents
- [Overview](#overview)
- [Scroll to Bottom Indicator](#scroll-to-bottom-indicator)
- [Follow Mode](#follow-mode)
- [Events](#events)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

## Overview

While a response streams, the conversation follows the newest text, so the latest content stays visible. When the user scrolls up to read earlier messages, following stops, so the view does not jump back down. A jump-to-bottom indicator lets the user return to the latest message. The UG documents the indicator in `ej2-javascript/ai-assistview/assist-view.md` (section "Enable scroll to bottom icon"); the follow behaviour is documented from the source (`src/ai-assistview/dom/scroll-controller.ts`). No UG page names it "smart auto-scroll".

## Scroll to Bottom Indicator

| Property | Type | Default | Description |
|---|---|---|---|
| `enableScrollToBottom` | `boolean` | `true` | Shows the floating scroll-to-bottom button when the view is not at the bottom. Clicking it scrolls smoothly to the bottom and hides it. When `false`, the button is hidden; following still works. |

```ts
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const assistView: AIAssistView = new AIAssistView({
    enableScrollToBottom: true
});
assistView.appendTo('#assistview');
```

## Follow Mode

The scroll controller keeps a `follow` flag:

- Follow is on by default and keeps the view at the newest content while a response streams.
- Follow turns off only when the user scrolls up with the wheel, a touch drag, the keyboard (`ArrowUp`, `PageUp`, `Home`), or a pointer drag upward.
- Follow turns on again when the view reaches the end of the conversation.
- Scrolls made by the component itself never change the flag.

Source: `src/ai-assistview/dom/scroll-controller.ts`.

## Events

No event is raised for follow changes. The jump-button state is internal to the component.

## Default Behaviour

- The view follows new content until the user scrolls away from the bottom.
- The scroll-to-bottom button appears when the view is not at the bottom.
- Clicking the button scrolls smoothly to the latest message (instant when reduced motion is preferred).

## Edge Cases

- A user who scrolls up while a response streams stays where they are; new text does not move the view.
- Scrolling back to the end resumes following.
- Setting `enableScrollToBottom` to `false` hides the button, but the user can still scroll manually and following still resumes at the end.

## Restrictions

- There is no property that turns follow mode off; only `enableScrollToBottom` controls the button.
- The follow threshold and the scroll timing are internal and are not configurable.

## Best Practices

- Keep `enableScrollToBottom` at `true` for long conversations, so users can return to the latest answer.
- Set it to `false` only when your layout shows the latest message another way.
- Do not script scroll position to keep the view at the bottom; the component follows the stream itself.

## Summary

The view follows a streaming response until the user scrolls up, and the scroll-to-bottom button brings the user back. Configure the button with `enableScrollToBottom`; follow mode has no property.

Related: [assist-view-configuration.md](assist-view-configuration.md), [appearance.md](appearance.md), [prompt-history-recall.md](prompt-history-recall.md).
