# Function: warnDeprecatedGetter()

> **warnDeprecatedGetter**(`name`): `void`

Defined in: [packages/helpers/src/utils/warn.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/warn.ts#L55)

**`Internal`**

Issues a deprecation warning for deprecated getter properties, advising users to use
the equivalent getter method instead. The warning is shown only once per property name.

Delegates to [warnOnce](./warnOnce), so it inherits the same logger side effect and
process-lifetime dedup: the composed message (which suggests `get<Name>`) is
logged at most once.

## Parameters

### name

`string`

The name of the deprecated property (e.g., 'viewport')

## Returns

`void`

## Example

```ts
// Inside a class with deprecated property access
get viewport() {
  warnDeprecatedGetter('viewport')
  return this.getViewport()
}

// Usage will show: "[helpers] Using 'viewport' is deprecated and will be removed..."
// But only the first time it's accessed
```
