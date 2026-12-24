# Function: getBrowser()

> **getBrowser**(): [`BrowserName`](../type-aliases/BrowserName)

Defined in: [packages/helpers/src/browser/platform.ts:128](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/platform.ts#L128)

Resolve the browser name from the user-agent string.

## Returns

[`BrowserName`](../type-aliases/BrowserName)

The browser name: `"edge"`, `"chrome"`, `"firefox"`, `"safari"`, `"opera"`, `"android"`, `"iphone"`, or `"unknown"`.

## Throws

If `navigator.userAgent` is not accessible.

## See

https://developer.mozilla.org/en-US/docs/Web/API/Navigator/userAgent

## Example

```ts
const browser = getBrowser(); // → "chrome", "firefox", etc.
```
