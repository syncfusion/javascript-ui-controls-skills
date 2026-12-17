# Validation in the TypeScript Workflow Designer

The Workflow Designer validates the workflow before every run, so problems are reported before any step runs. Errors stop the run; warnings and information messages don't. The canvas marks problems on the affected steps, and the execution log lists them.

## Validate a workflow

`validateWorkflow` validates the current workflow without running it and returns a `WorkflowValidationResult`.

| Property | Description |
|---|---|
| `isValid` | Whether the workflow has no errors. Warnings and information messages don't affect it. |
| `messages` | The validation messages (`WorkflowValidationMessage`). |

`WorkflowValidationMessage`:

| Property | Description |
|---|---|
| `severity` | `'Error'`, `'Warning'`, or `'Info'`. |
| `code` | Stable code identifying the problem, such as `'CYCLE'`. Use it to handle specific problems in code. |
| `message` | Localized description, suitable for display. |
| `stepId`, `connectionId`, `propertyPath` | Where the problem is: the affected step or connection and, for a setting, its path, such as `'props.url'`. |

```ts
function validateButton(): void {
    alert(designer.validateWorkflow().isValid ? 'Workflow is valid' : 'Workflow is invalid');
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px'
});
designer.appendTo('#workflowDesigner');
designer.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
    console.error(error.code, error.message);
});
document.getElementById('validateButton')!.addEventListener('click', validateButton);
```

## Validation codes

All codes are errors except `UNREACHABLE_STEP` and `CREDENTIAL_LOOKS_LIKE_KEY`, which are warnings.

| Area | Codes | Description |
|---|---|---|
| Identifiers | `ID_REQUIRED`, `ID_DUPLICATE`, `ID_INVALID` | An item has a missing, duplicated, or invalid identifier. See [Identifier rules](workflow-steps.md#identifier-rules). |
| Triggers | `TRIGGER_REQUIRED`, `TRIGGER_INCOMING` | The workflow has no trigger, or a connection ends at a trigger. |
| Connections | `CONNECTION_ENDPOINT`, `CONNECTION_SELF`, `CONNECTION_DUPLICATE`, `SOURCE_PORT_INVALID`, `TARGET_PORT_INVALID`, `FANOUT`, `MERGE_TOPOLOGY` | A connection is invalid, duplicated, uses an unsupported port, or shares an output port with another connection. See [Connection rules](connections.md#connection-rules). |
| Flow | `CYCLE`, `UNREACHABLE_STEP` | The workflow loops back to an earlier step outside a Loop step, or a step can't be reached from any trigger (warning). |
| Required settings | `REQUIRED_PROP`, `URL_PROTOCOL` | A required setting is missing, or a URL doesn't use `http` or `https`. |
| Conditions | `CONDITION_REQUIRED`, `CONDITION_FIELD`, `CONDITION_OPERATOR`, `CONDITION_VALUE`, `CONDITION_VALUE_TYPE` | A condition rule is missing or incomplete. |
| Switch | `SWITCH_BRANCH`, `SWITCH_BRANCH_NAME`, `SWITCH_BRANCH_UNIQUE` | A Switch step has no branches, or a branch name is missing or duplicated. |
| Set Variable | `SET_VARIABLE_REQUIRED`, `SET_VARIABLE_NAME`, `SET_VARIABLE_UNIQUE`, `SET_VARIABLE_TYPE`, `SET_VARIABLE_VALUE`, `SET_VARIABLE_MATH`, `SET_VARIABLE_ZERO` | A variable is missing, misnamed, duplicated, has the wrong value type, or an invalid calculation, such as division by zero. |
| Form input | `FORM_FIELDS`, `FORM_FIELD_NAME`, `FORM_FIELD_TYPE`, `FORM_FIELD_UNIQUE`, `FORM_FIELD_OPTIONS` | A form has no fields, or a field is missing a name, type, or options, or duplicates another field. |
| Custom fields | `CUSTOM_FIELD_REQUIRED`, `CUSTOM_FIELD_MIN_LENGTH`, `CUSTOM_FIELD_MAX_LENGTH`, `CUSTOM_FIELD_MIN`, `CUSTOM_FIELD_MAX`, `CUSTOM_FIELD_PATTERN`, `CUSTOM_FIELD_PATTERN_INVALID` | A custom step field is missing a required value or doesn't meet its length, number, or regular-expression rules. |
| Scheduled trigger | `SCHEDULE_TYPE`, `SCHEDULE_INTERVAL` | The schedule type or interval is invalid. Problems with the schedule dates, time zone, or cron expression are reported in the execution log when the run starts. |
| Webhook trigger | `WEBHOOK_METHOD`, `WEBHOOK_PATH`, `WEBHOOK_AUTH`, `WEBHOOK_AUTH_MODE`, `WEBHOOK_AUTH_HEADER`, `WEBHOOK_AUTH_SIG_HEADER`, `WEBHOOK_RESPONSE_CODE` | A webhook setting is missing or invalid. |
| Other steps | `DELAY_DURATION`, `DELAY_DYNAMIC`, `LOOP_MAX`, `APPROVE_REVIEWERS`, `APPROVE_REQUEST_FIELDS` | A Delay, Loop, or Approve step has an invalid or missing setting. |
| Expressions and secrets | `EXPRESSION_SYNTAX`, `SECRET_FORBIDDEN`, `CREDENTIAL_LOOKS_LIKE_KEY` | An expression is invalid, a setting contains a secret value, or a credential reference looks like a raw API key instead of a name (warning). |

> `CONDITION_TYPE_MISMATCH` and `CONDITION_INVALID_VALUE` are not validation codes. They are runtime errors raised when a condition runs with a value of the wrong type (for example `'5'` with `GreaterThan`) and appear in the execution log. See Value types in [workflow-steps.md](workflow-steps.md#value-types).

## Validation on import

`loadWorkflow` rejects a workflow that has a structural error. The promise rejects with a `WorkflowImportError` whose code is `IMPORT_INVALID_STRUCTURE`, and the error's `messages` property lists the problems. Structural codes: `ID_REQUIRED`, `ID_DUPLICATE`, `ID_INVALID`, `CONNECTION_ENDPOINT`, `CONNECTION_SELF`, `CONNECTION_DUPLICATE`, `SOURCE_PORT_INVALID`, `TARGET_PORT_INVALID`, `CYCLE`, `MERGE_TOPOLOGY`, and `TRIGGER_INCOMING`.

> Content problems, such as missing settings or invalid expressions, don't block an import. Validation reports them instead, so a workflow saved mid-edit can always be opened again.
