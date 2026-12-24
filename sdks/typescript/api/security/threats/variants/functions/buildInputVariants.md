# Function: buildInputVariants()

> **buildInputVariants**(`input`): readonly [`InputVariant`](../../types/interfaces/InputVariant)[]

Defined in: [threats/variants.ts:180](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/variants.ts#L180)

Build the representations to scan.

Always includes `raw`. Adds `nfc`, `nfkc`, `percent_decoded`, and `html_decoded` only when
that transformation actually changes the string, so a plain ASCII value costs one
pass rather than five.

The original input is never mutated or replaced — callers keep the raw value for
storage and display, and the variants exist solely so a rule can observe what the
value would become at a decoding sink.

## Parameters

### input

`string`

Raw untrusted string.

## Returns

readonly [`InputVariant`](../../types/interfaces/InputVariant)[]

One to five distinct representations, `raw` first.

## Example

```ts
buildInputVariants("%2e%2e%2f");
// [{ kind: "raw", value: "%2e%2e%2f" }, { kind: "percent_decoded", value: "../" }]
```
