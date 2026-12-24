# Function: encodeJsonForScript()

> **encodeJsonForScript**(`value`): `string`

Defined in: [validators.ts:982](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L982)

Serialise a value for embedding inside a `<script>` element.

`JSON.stringify` alone is not safe here. Its output may contain `</script>`, which
closes the element from *inside a string literal* — the HTML tokenizer never looks at
JavaScript syntax — so the remainder of the payload becomes markup.

**Script element content only.** The output contains unescaped `"`, so it must never be
placed in an attribute; use [escapeHtmlAttribute](./escapeHtmlAttribute) there. It is also not a general
JavaScript-string escaper — it is safe precisely because `JSON.stringify` has already
decided where the string boundaries are.

Using `<script type="application/json">` with `JSON.parse(el.textContent)` does **not**
remove the need for this: a raw `</script>` in the data closes that element too.

## Parameters

### value

`unknown`

Any JSON-serialisable value.

## Returns

`string`

JSON text safe to place between `<script>` tags.

## Throws

If `value` cannot be represented as JSON — `undefined`, a function
  or a symbol at the top level (for which `JSON.stringify` returns `undefined` rather
  than a string), a circular structure, or a `BigInt`. Failing loudly is deliberate: a
  sentinel string would emit a syntax error into the page instead.

## Example

```ts
const json = encodeJsonForScript({ name: userName });
const html = "<script>window.__DATA__ = " + json + ";</script>";
```
