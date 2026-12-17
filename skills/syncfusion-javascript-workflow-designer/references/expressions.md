# Expressions and the Variable Picker in the TypeScript Workflow Designer

During a run, each step can read data that earlier steps produced, such as an API response body or submitted form values. Step settings refer to that data with expressions, which the designer resolves just before the step runs. The variable picker in the property panel inserts the right expression.

## Expression syntax

Expressions start with `$`, followed by the path of the value:

* **As a whole setting value:** `$.nodes["getOrder"].response.body.total`. A setting containing only an expression keeps the value's type, such as a number or list.
* **Inside text, in double braces:** `Order {{$.nodes["getOrder"].response.body.id}} has shipped`. The value is converted to text.
* **With special characters in a field name:** `$.nodes["orderForm"].response["Delivery date"]`. Use brackets and quotes for names with spaces or other special characters.

| Root | Description |
|---|---|
| `$.nodes["<stepId>"]` | Result of an earlier step by its `id`. Its `response` property holds the step output. The bracket form works for every valid identifier, including identifiers that contain hyphens. |
| `$.previousStep` | Result of the step that ran just before the current step. |
| `$.loop` | Current item, index, item count, and whole list, for steps inside a Loop step and in Filter conditions. See [Loop](workflow-steps.md#loop). |
| `$.input` | Input data of the run, which is also the response of the trigger step. See [Provide input data](#provide-input-data). |

## Use the variable picker

Settings that accept expressions have a variable picker button in the property panel. It shows only data the selected step can reach, and inserts the matching expression.

| Card | Description | Inserted expression |
|---|---|---|
| A card for each earlier step, titled with the step name | The response of that step (API response, submitted form values, Set Variable variables, webhook payload). | `$.nodes["<stepId>"].response...` |
| **Previous step response** | The response of the step directly before the selected step. | `$.previousStep.response...` |
| **Loop** | Current item, index, count, and whole list, inside a Loop step. | `$.loop.currentItem`, `$.loop.index`, `$.loop.count`, `$.loop.all` |
| **Array item fields** | Fields of the list items, for Filter and Sort steps. | `$.loop.currentItem...` |

Run the workflow once to fill the cards with real data. Until then, cards show fields known from step settings, such as form fields and Set Variable names.

A Notify step reading from an earlier step, a Set Variable step, and the previous step:

```ts
const notifyStep = {
    id: 'notify', stepType: 'Notify', label: 'Notify customer',
    props: {
        channel: 'Email',
        to: '{{$.nodes["getCustomer"].response.body.email}}',
        subject: 'Order {{$.nodes["setOrder"].response.orderId}}',
        message: 'Total: {{$.previousStep.response.body.total}}'
    }
};
```

## Provide input data

Pass input data in the `input.response` property of the `context` argument of `runWorkflow`. It becomes the response of the trigger step.

```ts
// The workflow starts from a Manual Trigger step with the identifier 'start'.
designer.runWorkflow({ input: { response: { orderId: 'SO-1001' } } });

// A later step reads the value with {{$.nodes["start"].response.orderId}}.
```

## Rules

* Expressions only read values. They can't call functions or change data.
* The `__proto__`, `prototype`, and `constructor` path segments are rejected, as are global names such as `window` and `document`.
* Values whose names look like secrets, such as `password`, `token`, or `apiKey`, are masked in the execution log.
* An expression that can't be resolved during a run produces an empty value, and the execution log reports it.
* `validateWorkflow` reports expressions with invalid syntax as `EXPRESSION_SYNTAX` errors.
