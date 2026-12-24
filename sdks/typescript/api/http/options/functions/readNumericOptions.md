# Function: readNumericOptions()

> **readNumericOptions**(`options`): [`NumericRead`](../type-aliases/NumericRead)

Defined in: [packages/http/src/options.ts:222](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L222)

**`Internal`**

Reads and validates the numeric options in a fixed order, each read once, and
stops at the first value that is not accepted, so a later option is never read
(a getter there that throws cannot stand in for the refusal). The accepted
values go into a frozen record that execution then uses instead of `options`:
a getter, or a `baseUrl` function that changes `options` after pre-flight,
cannot hand execution a value pre-flight did not check (a `retries: Infinity`
it would have refused without a deadline, say). A getter that throws
propagates, as it did when pre-flight read it directly.

## Parameters

### options

`Readonly`\<`Partial`\<`Record`\<[`NumericOptionName`](../type-aliases/NumericOptionName), `unknown`\>\>\>

The options as passed; an option set to `undefined` is unset
  and gets its default.

## Returns

[`NumericRead`](../type-aliases/NumericRead)

The record, or a message naming the first refused option, what it
  accepts and what it got.
