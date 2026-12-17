# Agent Activity Primitive

## Table of Contents
- [Overview](#overview)
- [Creating the Primitive](#creating-the-primitive)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Templates](#templates)
- [Default Behaviour](#default-behaviour)
- [Edge Cases](#edge-cases)
- [Restrictions](#restrictions)
- [Best Practices](#best-practices)
- [Differences from the User Guide](#differences-from-the-user-guide)
- [Summary](#summary)

This guide covers the Agent Activity primitive, which shows what an agent is doing: its status, its steps, the progress of the run, and the controls to pause, resume, stop or retry it.

---

## Overview

`AgentActivityPrimitive` is exported from `@syncfusion/ej2-interactive-chat` and extends `PrimitiveBase`. Use it to show a long-running run in your own interface. It shows the state of the run; use the [Agent Trace](agent-trace.md) to inspect every operation the run made.

---

## Creating the Primitive

```typescript
import { AgentActivityPrimitive } from '@syncfusion/ej2-interactive-chat';

const activity: AgentActivityPrimitive = new AgentActivityPrimitive({
    agentName: 'Support agent',
    runId: 'run-1042',
    status: 'Running',
    activity: 'Looking up order 1042',
    allowPause: true,
    allowStop: true,
    steps: [
        { id: 'search', label: 'Search the help center', status: 'Completed' },
        { id: 'order', label: 'Check order history', status: 'Active' },
        { id: 'reply', label: 'Draft the reply', status: 'Pending' }
    ],
    pause: (): void => {
        activity.setProperties({ status: 'Paused' });
    },
    resume: (): void => {
        activity.setProperties({ status: 'Running' });
    },
    stop: (): void => {
        activity.setProperties({ status: 'Cancelled' });
    }
}, '#activity');

activity.destroy();
```

---

## Properties

Defined on `AgentActivityPrimitive` in `src/primitives/agent-activity/agent-activity.ts`.

| Property | Type | Default | Description |
|---|---|---|---|
| `agentName` / `agentIconCss` | `string` | `''` | Name and icon CSS of the agent. |
| `runId` | `string` | `''` | Id of the run. |
| `status` | `ExecutionStatus` (`'Queued'`, `'Running'`, `'Waiting'`, `'Paused'`, `'Failed'`, `'Completed'`, `'Cancelled'`) | `'Queued'` | Status of the run. |
| `waitReason` | `WaitReason` (`'Input'`, `'Approval'`) | `null` | Why the run waits. |
| `waitMessage` | `string` | `''` | Message shown while the run waits. |
| `activity` | `string` | `''` | Current activity text. |
| `errorText` | `string` | `''` | Error message of a failed run. |
| `queuePosition` / `queueLength` | `number` | `null` | Position in the queue and queue length. |
| `startedAt` / `pausedAt` | `number` | `null` | Start time and pause time. |
| `pausedTotalMs` | `number` | `0` | Paused time already excluded from the elapsed time. |
| `durationMs` | `number` | `null` | Duration of the run in milliseconds. |
| `steps` | `AgentActivityStep[]` | `[]` | Steps of the run. |
| `progress` | `number` | `null` | Progress of the run. |
| `progressText` | `string` | `''` | Text shown with the progress. |
| `layout` | `AgentActivityLayout` (`'Card'`, `'Compact'`) | `'Card'` | Layout of the activity. |
| `expanded` | `boolean` | `null` | Whether the steps are expanded. |
| `allowPause` / `allowStop` / `allowRetry` | `boolean` | `false` | Shows the matching control. |
| `showSteps` | `boolean` | `true` | Shows the steps. |
| `showProgress` | `boolean` | `false` | Shows the progress bar. |
| `showStepDurations` | `boolean` | `true` | Shows the duration of each step. |
| `popupMode` | `FloatingMode` | `'Auto'` | How floating parts are shown. |
| `popupContainer` | `string \| HTMLElement` | `null` | Container of the floating parts. |
| `statusIconCss` / `stepIconCss` | `{ [key: string]: string }` | `null` | Icon CSS for each status. |
| `pauseIconCss` / `resumeIconCss` / `stopIconCss` / `retryIconCss` | `string` | `''` | Icon CSS of the controls. |
| `headerTemplate`, `activityTemplate`, `stepTemplate`, `attentionTemplate`, `compactTemplate`, `footerTemplate` | `string \| Function` | `null` | Templates of the matching areas. |

### Step (`AgentActivityStep`)

| Field | Type | Default |
|---|---|---|
| `id`, `label`, `detail` | `string` | `''` |
| `status` | `AgentStepStatus` (`'Pending'`, `'Active'`, `'Completed'`, `'Failed'`, `'Skipped'`, `'Cancelled'`) | `'Pending'` |
| `durationMs` | `number` | `null` |

---

## Events

| Event | Arguments | Cancelable | Fires when |
|---|---|---|---|
| `created` | `Object` | No | The primitive has been rendered. |
| `pause` / `resume` / `stop` / `retry` / `review` | `runId: string`, `status: ExecutionStatus`, `cancel` | Yes | The user clicks the matching control. The control does not change `status`. |
| `statusChange` | `runId`, `previousStatus`, `status` (`ExecutionStatus`) | No | The status changes. |
| `expandedChange` | `expanded: boolean`, `isInteracted: boolean`, `cancel` | Yes | The steps are expanded or collapsed. |
| `opened` / `closed` | `Object` | No | The activity is opened or closed. |

---

## Methods

| Method | Description |
|---|---|
| `open()` / `close()` | Opens or closes the activity. |
| `expand()` / `collapse()` | Expands or collapses the steps. |
| `elapsedMs()` | Returns the elapsed time of the run in milliseconds, or `null`. |
| `progressBarValue()` | Returns the value shown by the progress bar. |
| `destroy()` | Removes the primitive and its event handlers. |

---

## Templates

Each template receives `{ data, state, actions }`, with the same cancelable actions as the built-in controls. `stepTemplate` gets each step; `attentionTemplate` is shown when `waitReason` is set.

---

## Default Behaviour

- `status` is `'Queued'` until the application sets it.
- Pause, Stop and Retry are hidden unless their `allow*` flag is `true`.
- The control events do not change `status`. The application sets `status` in its handlers, as the example does.

---

## Edge Cases

- A pause, resume, stop or retry that the handler cancels leaves the run unchanged.
- `elapsedMs()` excludes `pausedTotalMs`, so a paused run does not count the paused time.
- `review` is raised for a run that waits; the control does not show an approval, so the application shows one.

---

## Restrictions

- The primitive does not run the agent. Pause, resume, stop and retry reach the application through events only.
- `status` and `steps` belong to the application. The primitive does not update them itself.

---

## Best Practices

- Set `allowPause` and `allowStop` only when the run can actually be paused or stopped.
- Update `steps` and `status` together so the step list matches the run.
- Use `statusChange` to keep other views in sync.
- Call `destroy()` when the run view is removed.

---

## Differences from the User Guide

- The User Guide's property table omits the `pausedAt`, `pausedTotalMs`, `durationMs`, `show*`, `popup*` and icon properties. They are documented above from the source.
- The User Guide's events table omits `review`. The source raises it, so it is documented above.
- The User Guide's `expanded` default is `null`, which matches the source.

---

## Summary

- Create with `new AgentActivityPrimitive(options, host)`; release with `destroy()`.
- Control events are cancelable and do not change `status`; the application owns the run state.
