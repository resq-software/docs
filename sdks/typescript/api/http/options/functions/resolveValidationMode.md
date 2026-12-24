# Function: resolveValidationMode()

> **resolveValidationMode**(`options`): \{ `mode`: [`ValidationMode`](../type-aliases/ValidationMode); `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

Defined in: [packages/http/src/options.ts:276](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L276)

Checks the `validation` option and reads its mode once, so a getter that
throws or answers differently later cannot change the mode after the check.
The option itself is read here too, inside the same guard: a getter on
`options.validation` that throws is an invalid option, not a defect.

## Parameters

### options

The call's options; a missing `validation` means "use the default".

#### validation?

`unknown`

## Returns

\{ `mode`: [`ValidationMode`](../type-aliases/ValidationMode); `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

The mode (`"first"` when the option or its `errors` is absent), or a
  message naming the option, what it accepts and what it got.
