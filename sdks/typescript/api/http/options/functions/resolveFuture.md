# Function: resolveFuture()

> **resolveFuture**(`options`): \{ `future`: [`ResolvedFuture`](../type-aliases/ResolvedFuture); `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

Defined in: [packages/http/src/options.ts:604](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L604)

Checks the `future` option and reads each flag once, inside a guard, as
[resolveTracing](./resolveTracing) does for `tracing`: a getter that throws (on the option
or on a flag) or a revoked `Proxy` is an invalid option rather than a defect,
and a later read that answers differently cannot switch a flag mid-call.

An unknown key, own or inherited, is refused rather than ignored: a misspelt
`strictRetries: true` would otherwise leave today's behaviour in place (see
[findUnknownKey](./findUnknownKey)). A refused value is named by its type, never quoted.

## Parameters

### options

The call's options; a missing `future` turns every flag off.

#### future?

`unknown`

## Returns

\{ `future`: [`ResolvedFuture`](../type-aliases/ResolvedFuture); `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

Every flag, on or off, or a message naming the option, what it
  accepts and what it got.
