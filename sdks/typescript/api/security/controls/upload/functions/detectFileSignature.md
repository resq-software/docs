# Function: detectFileSignature()

> **detectFileSignature**(`headBytes`): [`FileTypeName`](../type-aliases/FileTypeName)

Defined in: [controls/upload.ts:344](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/upload.ts#L344)

Identify a file from its leading bytes.

Binary signatures are checked first. If none matches and the bytes decode as UTF-8
with no control characters, the content is classified `svg` or `text`. The SVG check
walks the prolog (XML declaration, comments, DOCTYPE) without length caps and accepts a
namespace-prefixed root. If the 256-byte window ends inside that prolog of a longer
file, the result is `null` rather than `text`.

## Parameters

### headBytes

`Uint8Array`

The file's leading bytes. 64 covers every binary signature here;
  256 or more improves text and SVG classification.

## Returns

[`FileTypeName`](../type-aliases/FileTypeName)

The detected type, or `null` when nothing matches.

## Example

```ts
detectFileSignature(new Uint8Array([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a]));
// "png"
```
