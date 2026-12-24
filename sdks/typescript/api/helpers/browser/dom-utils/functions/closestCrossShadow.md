# Function: closestCrossShadow()

> **closestCrossShadow**(`element`, `css`, `scope?`): `Element` \| `undefined`

Defined in: [packages/helpers/src/browser/dom-utils.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/dom-utils.ts#L113)

Like `Element.closest`, but crosses shadow boundaries. If `scope` is
provided, `element` is assumed to be inside `scope`'s subtree.

## Parameters

### element

`Element` \| `undefined`

### css

`string`

### scope?

`Element` \| `Document`

## Returns

`Element` \| `undefined`
