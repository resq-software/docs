# Function: resolveTracing()

> **resolveTracing**(`options`): \{ `clientSpan`: `boolean`; `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

Defined in: [packages/http/src/options.ts:369](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L369)

Checks the `tracing` option and reads `clientSpan` once, inside a guard: a
getter that throws (on the option or on `clientSpan`) or a revoked `Proxy` is
an invalid option rather than a defect, and a later read that answers
differently cannot turn Effect's client span back on mid-call.

An unknown key, own or inherited, is refused rather than ignored: a misspelt
`clientspan: false` would otherwise leave the span, and the raw response in
its exit, in place (see [findUnknownKey](./findUnknownKey)).

## Parameters

### options

The call's options; a missing `tracing` means the defaults.

#### tracing?

`unknown`

## Returns

\{ `clientSpan`: `boolean`; `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

Whether Effect's client span is made (`true` unless `clientSpan` is
  `false`), or a message naming the option, what it accepts and what it got.
