# Function: isIdempotentMethod()

> **isIdempotentMethod**(`method`): `boolean`

Defined in: [packages/http/src/idempotency.ts:157](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/idempotency.ts#L157)

**`Internal`**

Whether `method` is idempotent (RFC 9110 §9.2.2), compared in any case. A
value that is not a string, which only a JavaScript caller can pass, is not.

## Parameters

### method

`unknown`

## Returns

`boolean`
