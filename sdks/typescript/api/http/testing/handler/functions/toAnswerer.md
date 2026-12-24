# Function: toAnswerer()

> **toAnswerer**(`owner`, `answer`): [`Answerer`](../type-aliases/Answerer)

Defined in: packages/http/src/testing/handler.ts:216

Checks `answer` and returns what answers each request with it.

## Parameters

### owner

`string`

### answer

`unknown`

## Returns

[`Answerer`](../type-aliases/Answerer)

## Throws

A `TypeError` naming `owner` when `answer` is none of a handler, a
  reply or a non-empty list of replies.
