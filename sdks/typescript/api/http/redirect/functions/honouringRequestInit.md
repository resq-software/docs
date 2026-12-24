# Function: honouringRequestInit()

> **honouringRequestInit**(`mode`): `Effect`\<[`RedirectMode`](../type-aliases/RedirectMode)\>

Defined in: [packages/http/src/redirect.ts:247](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect.ts#L247)

**`Internal`**

The mode an attempt under `future.checkedRedirects` uses: `follow` gives way to
`transport` when the caller's `FetchHttpClient.RequestInit` asks `fetch` not to
follow (`redirect: "error"` or `"manual"`), so that choice keeps its meaning
and no hop is followed by anyone. A `RequestInit` whose `redirect` cannot be
read asks nothing.

## Parameters

### mode

[`RedirectMode`](../type-aliases/RedirectMode)

## Returns

`Effect`\<[`RedirectMode`](../type-aliases/RedirectMode)\>
