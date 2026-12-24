# Function: validateJsonpCallback()

> **validateJsonpCallback**(`callback`): `boolean`

Defined in: [controls/query.ts:79](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L79)

Validate a JSONP callback name.

A JSONP response body is `<callback>(<json>)`, so the callback name is *concatenated
into executable JavaScript* — an allowlist is the only safe validation. Escaping is
not an option: there is no encoding of `alert(1);//` that is both harmless and still
callable.

Prefer not shipping JSONP at all. It predates CORS, requires an endpoint that answers
`<script src>` with credentials attached, and is the mechanism behind cross-site
script inclusion.

## Parameters

### callback

`string`

The requested callback name.

## Returns

`boolean`

`true` when the name is a plain identifier or dotted namespace path and is
  not reserved.

## Example

```ts
validateJsonpCallback("app.render");  // true
validateJsonpCallback("alert(1);//"); // false
validateJsonpCallback("window.eval"); // false — every segment is checked
```
