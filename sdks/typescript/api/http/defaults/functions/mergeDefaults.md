# Function: mergeDefaults()

> **mergeDefaults**\<`O`\>(`call`, `client`): [`MergedOptions`](../interfaces/MergedOptions)\<`O`\>

Defined in: [packages/http/src/defaults.ts:571](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/defaults.ts#L571)

**`Internal`**

Merges a client's defaults into one run's options, lazily: each option is
merged on its first read, from the call's value as the run read it, and every
later read returns that result, so the run sees one set of values throughout.
A call that leaves an option unset, or sets it to `undefined`, gets the
default; otherwise:

- `headers` merge with names compared ignoring case, and `originHeaders` per
  origin; the call wins a clash.
- `future` flags turn on when either side turns them on.
- `onAttempt`, `onAttemptError`, `onRetry` and `onSettled` compose: the default's runs first, then the
  call's (see `composeObservers`); the default's own function runs once.
  `onError` composes too when the merged `future` has `terminalOnError`, under
  which it follows the hook rules; otherwise the call's replaces the default's.
- `signal`s combine, so either one aborts the call.
- The host lists and redaction names are not merged here: the run's options
  carry the defaults' under [CLIENT\_POLICY](../../options/variables/CLIENT_POLICY), and pre-flight, every
  redirect hop and the redaction apply them on top of the call's own.
- Every other option is replaced by the call's.

A call value of the wrong shape is passed on as it is, so pre-flight refuses
it as it would without defaults.

## Type Parameters

### O

`O` *extends* `object`

## Parameters

### call

`O`

The run's options, as `readOnce` returns them: each read once.

### client

[`ClientDefaults`](../interfaces/ClientDefaults)

## Returns

[`MergedOptions`](../interfaces/MergedOptions)\<`O`\>
