---
name: syncfusion-javascript-workflow-designer
description: Build, run, and customize visual workflows with the Syncfusion TypeScript (ES module) Workflow Designer (WorkflowDesigner from @syncfusion/ej2-workflow-designer). Trigger for setup, loading workflow JSON, built-in and custom steps (triggers, API request, condition, loop, approve, AI), connections and ports, expressions, validation, in-browser execution and events, host integration (notify, custom execution, request interception), import/export, AI Assist, step templates, appearance, localization, and accessibility.
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
  category: "Data Visualization"
---

# Implementing Syncfusion TypeScript Workflow Designer

The Syncfusion Workflow Designer (`WorkflowDesigner`, package `@syncfusion/ej2-workflow-designer`) is a visual editor for building, validating, and running workflows in the browser. Users add steps from a step palette, connect them on a canvas, configure them in a property panel, and run them while an execution log reports each step.

**Scope:** this skill covers **TypeScript (ES module) usage only**: `import { WorkflowDesigner } from '@syncfusion/ej2-workflow-designer'`, `new WorkflowDesigner({...})`, `appendTo('#workflowDesigner')`, bundled with the EJ2 quickstart (webpack). The JavaScript documentation describes the same control loaded from the CDN as a global (`ej.workflowdesigner.WorkflowDesigner`, scripts and CSS referenced in `index.html`, plain `.js` files). That script-tag setup is not covered here; do not mix it into TypeScript code.

# ⚠️ STRICT USAGE RULES

## Rule A — Use Only Provided Reference Files
1. **Always read** `references/getting-started.md` for every request.
2. Read additional reference files **only if they match the user's query** (see the table below).
3. Do not use external knowledge, older EJ1 APIs, or assumptions about Syncfusion APIs. Class, property, method, event, and error code names must come from the references.

## Rule B — No Guessing
If a feature, property, method, event, or error code is **not documented** in the reference files, do not invent it. Respond with:
```
⚠️ NOT DOCUMENTED: [feature name] is not covered in the reference files.
Skipping this feature to avoid generating incorrect code.
```

## When to Use This Skill

- Add a Workflow Designer to a TypeScript application and load a workflow from JSON
- Configure steps (triggers, API requests, conditions, loops, approvals, AI, formatters) and connect them
- Read data from earlier steps with expressions
- Run a workflow or a single step, and react to execution events
- Define custom steps and run them from application code
- Validate, import, export, and programmatically edit workflows
- Customize the toolbars, step palette, property panel, templates, and appearance
- Generate or change workflows with AI Assist
- Localize the designer, use right-to-left display, or support keyboard access

## Documentation and Navigation Guide

| Topic | When to use | Reference |
|-------|-------------|-----------|
| Overview | Features, layout regions, step categories | [references/overview.md](references/overview.md) |
| Getting started | Install, theme, first designer, load and run, destroy | [references/getting-started.md](references/getting-started.md) |
| User interface | Toolbars, step palette, property panel, execution log, canvas, size, RTL | [references/user-interface.md](references/user-interface.md) |
| Workflow steps | Step properties, id rules, settings of every built-in step, condition rules | [references/workflow-steps.md](references/workflow-steps.md) |
| Connections | Ports, branches, connection rules | [references/connections.md](references/connections.md) |
| Appearance | `getStepDefaults`, `getConnectionDefaults`, colors, decorators | [references/appearance.md](references/appearance.md) |
| Custom steps | Custom step definitions, fields, `customStepRequested` | [references/custom-steps.md](references/custom-steps.md) |
| Step templates | Replace step content with `stepTemplate`, `refreshStepTemplate` | [references/step-templates.md](references/step-templates.md) |
| Execution | `runWorkflow`, `stopWorkflow`, results, execution events, limits | [references/execution.md](references/execution.md) |
| Expressions | `$.nodes`, `$.previousStep`, `$.loop`, `$.input`, variable picker | [references/expressions.md](references/expressions.md) |
| Validation | `validateWorkflow`, validation codes, import validation | [references/validation.md](references/validation.md) |
| Update workflow | `addWorkflowItem`, `updateWorkflowItem`, `removeWorkflowItem`, `workflowChanged` | [references/update-workflow.md](references/update-workflow.md) |
| Import and export | `saveWorkflow`, `loadWorkflow`, import error codes | [references/import-export.md](references/import-export.md) |
| Host integration | Notify, custom execution, `beforeRequestSend`, edit-time events | [references/host-integration.md](references/host-integration.md) |
| Webhook trigger | `WebhookTrigger` settings, `triggerWebhook`, error codes | [references/webhook-trigger.md](references/webhook-trigger.md) |
| AI Assist | `aiAssistSettings`, Server/Direct modes, AI Assist events | [references/ai-assist.md](references/ai-assist.md) |
| Security | Credentials, AI connection mode, network, imported workflows | [references/security.md](references/security.md) |
| Localization | `L10n.load`, `locale`, all 472 keys, RTL | [references/localization.md](references/localization.md) |
| Accessibility | Keyboard shortcuts, screen reader support | [references/accessibility.md](references/accessibility.md) |

## Quick Start

```bash
npm install @syncfusion/ej2-workflow-designer @syncfusion/ej2-tailwind3-theme --save
```

```css
/* src/styles/styles.css */
@import "../../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
```

```html
<div id="workflowDesigner"></div>
```

```ts
import { WorkflowDesigner, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesigner['loadWorkflow']>[0];

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0',
    id: 'demo',
    name: 'Demo',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 200 } },
        { id: 'done', stepType: 'End', label: 'Done', position: { x: 340, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'done' }
    ]
};

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '640px'
});
designer.appendTo('#workflowDesigner');
designer.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
    console.error(error.code, error.message);
});
```

See [references/getting-started.md](references/getting-started.md) for the complete order-check example.

## Common Patterns

- `loadWorkflow` returns a promise; handle the `WorkflowImportError` rejection (`error.code`, `error.message`).
- Keep `schemaVersion: '1.0'` in workflow JSON; every `id` must follow the identifier rules in [references/workflow-steps.md](references/workflow-steps.md).
- Run with `designer.runWorkflow()` (promise of `WorkflowExecutionResult`); check beforehand with `validateWorkflow()`.
- Call `destroy()` (after `saveWorkflow()` if the workflow must be kept) when the designer is no longer needed.
- Set `locale` when creating the designer; change it later by destroying and recreating.
- API Request and AI steps are real network calls from the user's browser; read [references/security.md](references/security.md) before production use.

## Generation checklist

- Form choice field `options` are `{ label, value }` (not strings, not `{ text, value }`; only custom step fields use `text`).
- Match `valueType` to the real field type; write numbers as numbers (`value: 5`, not `'5'`).
- `DropDown` returns a string and `CheckBoxes` an array of strings; use `valueType: 'String'` or `'Array'` (`ArrayContains`) for them, or a `Number` field for numeric comparison.
- Connect Condition ports `true` and `false` (Approve: `approved` and `declined`).
- Call `validateWorkflow()` before running; condition type errors (`CONDITION_TYPE_MISMATCH`, `CONDITION_INVALID_VALUE`) appear only at run time.
- Details: [references/workflow-steps.md](references/workflow-steps.md).

## Next Steps

1. Read the getting started guide
2. Learn the steps and connections
3. Add expressions, validation, and execution
4. Customize the UI, appearance, and templates as needed
