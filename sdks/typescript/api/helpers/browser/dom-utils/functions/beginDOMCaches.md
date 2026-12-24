# Function: beginDOMCaches()

> **beginDOMCaches**(): `void`

Defined in: [packages/helpers/src/browser/dom-utils.ts:291](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/dom-utils.ts#L291)

Begin a computed-style caching scope. Nestable — pair with [endDOMCaches](./endDOMCaches).
While active, [getElementComputedStyle](./getElementComputedStyle) memoizes results per element and pseudo.

## Returns

`void`
