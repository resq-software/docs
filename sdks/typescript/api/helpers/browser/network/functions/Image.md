# Function: Image()

> **Image**(`width?`, `height?`): `HTMLImageElement`

Defined in: [packages/helpers/src/browser/network.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/browser/network.ts#L66)

**`Internal`**

Just a wrapper around `new Image`, and yeah, it's a bit strange that it's in the network.ts file
but the main concern here is the referrerPolicy and setting it correctly.

## Parameters

### width?

`number`

Optional width for the image element

### height?

`number`

Optional height for the image element

## Returns

`HTMLImageElement`

HTMLImageElement with referrerPolicy set to 'strict-origin-when-cross-origin'
