# Function: skippingEveryRequest()

> **skippingEveryRequest**(`callerDisabledWhen`): `DisabledWhen`

Defined in: [packages/http/src/tracing.ts:86](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/tracing.ts#L86)

**`Internal`**

The `HttpClient.TracerDisabledWhen` the package provides for an attempt under
`clientSpan: false`: it skips every request, so Effect makes no client span
for anything sent while the attempt sends, the client's own nested requests
included (failing closed: a client that sends through another client gets no
span either). Each attempt gets its own, compared by identity to tell it from
a predicate a client provides inside its own send step, and remembers the
caller's predicate it replaced (see [callerTracerDisabledWhen](../variables/callerTracerDisabledWhen)).

## Parameters

### callerDisabledWhen

`DisabledWhen`

The caller's predicate the override replaces.

## Returns

`DisabledWhen`
