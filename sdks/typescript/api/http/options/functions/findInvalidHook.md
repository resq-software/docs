# Function: findInvalidHook()

> **findInvalidHook**(`name`, `hook`): `string` \| `undefined`

Defined in: [packages/http/src/options.ts:789](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L789)

Checks a hook option. A hook that is not a function would only fail when the
call first reached it, long after the call started, so it fails pre-flight.

## Parameters

### name

`"onAttemptError"` \| `"onRetry"` \| `"onAttempt"` \| `"onSettled"` \| `"onError"` \| `"retryOn"`

The option's name, for the message.

### hook

`unknown`

The option as passed; `undefined` means "no hook".

## Returns

`string` \| `undefined`

A message naming the option and what it got, or `undefined` when the
  value is absent or a function.
