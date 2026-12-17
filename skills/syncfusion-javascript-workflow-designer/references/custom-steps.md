# Custom Steps in the TypeScript Workflow Designer

Custom steps add application-specific work to the step palette. Each definition has its own label, icon, and fields, so users configure it in the property panel like a built-in step. When a custom step runs, the designer triggers `customStepRequested`, and your application performs the work and returns the result.

## Define a custom step

Add definitions to the `customSteps` property of `stepPaletteSettings`. Each appears in the **Custom** category of the step palette. The category is hidden when no definition is provided.

```ts
import { WorkflowDesigner } from '@syncfusion/ej2-workflow-designer';

const designer: WorkflowDesigner = new WorkflowDesigner({
    height: '640px',
    stepPaletteSettings: {
        customSteps: [{
            id: 'check-credit-score',
            label: 'Check Credit Score',
            description: 'Looks up the credit score of an applicant.',
            appearance: { iconCss: 'e-icons e-check' },
            fields: [
                { key: 'applicant', label: 'Applicant', type: 'TextBox', required: true },
                { key: 'bureau', label: 'Credit bureau', type: 'DropDownList', defaultValue: 'experian',
                  options: [{ text: 'Experian', value: 'experian' }, { text: 'Equifax', value: 'equifax' }] },
                { key: 'minimumScore', label: 'Minimum score', type: 'NumericTextBox', defaultValue: 650,
                  validation: { min: 300, max: 850 } }
            ]
        }]
    }
});
designer.appendTo('#workflowDesigner');
```

`WorkflowCustomStepDefinition` properties:

| Property | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Stable identifier. Must be unique within `customSteps`, and is stored in the `customStepId` of every step created from it, so don't change it after workflows are saved. |
| `label` | `string` | `''` | Label in the step palette and default label of new steps. |
| `description` | `string` | `''` | Short description, shown as the tooltip in the step palette. |
| `fields` | `WorkflowCustomFieldDefinition[]` | `[]` | Fields users fill in the property panel. |
| `size` | `WorkflowSize` | `{}` | `width` and `height` of new steps. When not set, the default step size is used. |
| `appearance` | `WorkflowStepAppearance` | `{}` | Colors and icon of new steps. Set `appearance.iconCss` to the CSS class of the icon, such as a Syncfusion icon class. See [Appearance properties](appearance.md#appearance-properties). |

## Fields

Each field (`WorkflowCustomFieldDefinition`) defines one setting. The value the user enters is stored in the step's `props` under the field's `key`.

| Property | Type | Default | Description |
|---|---|---|---|
| `key` | `string` | `''` | Name under which the value is stored in `props`. Unique within the definition. |
| `label` | `string` | `''` | Label above the field in the property panel. |
| `type` | `WorkflowCustomFieldType` | `'TextBox'` | Input displayed for the field. |
| `defaultValue` | `any` | `null` | Value of the field when a step is created. |
| `required` | `boolean` | `false` | Whether the user must provide a value. |
| `disabled` | `boolean` | `false` | Whether the field is disabled (dimmed, can't be focused or changed). |
| `placeholder` | `string` | `''` | Hint text when the field is empty. |
| `description` | `string` | `''` | Help text shown with the field. |
| `options` | `WorkflowCustomFieldOption[]` | `[]` | Choices of a `DropDownList` or `RadioButton` field, each with a `text` and a `value`. |
| `validation` | `WorkflowCustomFieldValidation` | `{}` | `minLength` and `maxLength` for text, `min` and `max` for numbers, and a regular expression `regex`. |

Field types:

| Type | Description |
|---|---|
| `'TextBox'` | Single-line text input. |
| `'TextArea'` | Multiline text input. |
| `'NumericTextBox'` | Numeric input with optional `min` and `max`. |
| `'DropDownList'` | Select one option. |
| `'DatePicker'` | Date input. |
| `'DateTimePicker'` | Date and time input. |
| `'CheckBox'` | `true` or `false` value. |
| `'RadioButton'` | Radio group; select one option. |

> `validation` rules are checked in the property panel and by `validateWorkflow`. Invalid custom field values also prevent the step from running.

## Run a custom step

When a step created from a definition runs, the designer triggers `customStepRequested`. Identify the definition with `args.step.customStepId`, read field values from `args.step.props`, then call `args.complete` with the result or `args.fail` with an error. The value passed to `complete` becomes the step's response, so later steps read it with expressions.

```ts
import { WorkflowDesigner, WorkflowCustomStepRequestedEventArgs } from '@syncfusion/ej2-workflow-designer';

function onCustomStepRequested(args: WorkflowCustomStepRequestedEventArgs): void {
    if (args.step.customStepId !== 'check-credit-score') {
        args.fail(new Error('Unknown custom step: ' + args.step.customStepId));
        return;
    }
    const props: { [key: string]: unknown } = args.step.props as { [key: string]: unknown };
    // '/api/credit-score' stands for your application's endpoint.
    fetch('/api/credit-score?applicant=' + encodeURIComponent(String(props.applicant)), { signal: args.signal })
        .then((response: Response) => response.json())
        .then((data: { score: number }) => args.complete({ score: data.score, passed: data.score >= Number(props.minimumScore) }))
        .catch((error: Error) => args.fail(error));
}

const designer: WorkflowDesigner = new WorkflowDesigner({
    width: '100%',
    height: '600px',
    stepPaletteSettings: { customSteps: [ /* definitions as above */ ] },
    customStepRequested: onCustomStepRequested
});
designer.appendTo('#workflowDesigner');
```

> `args.step.props` contains the configured field values with expressions resolved before the event is raised.

## Limitations

* **Sensitive values:** Field values are saved and exported as entered. Don't use custom step fields for secrets such as tokens; resolve secrets in your handler instead.

## See also

* [Host integration](host-integration.md)
* [Customize step appearance](appearance.md)
* [Workflow steps](workflow-steps.md)
