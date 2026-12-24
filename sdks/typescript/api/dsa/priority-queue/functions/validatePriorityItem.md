# Function: validatePriorityItem()

> **validatePriorityItem**(`input`): \{ `dueDate`: `string`; `id`: `string`; `priority?`: `number`; \} \| `null`

Defined in: [priority-queue.ts:548](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/priority-queue.ts#L548)

Validates and decodes a priority-item input object against its schema.

## Parameters

### input

`unknown`

Untrusted input to validate.

## Returns

\{ `dueDate`: `string`; `id`: `string`; `priority?`: `number`; \} \| `null`

The validated item with schema defaults applied, or `null` if the
  input is invalid.
