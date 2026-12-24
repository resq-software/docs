# Interface: UploadCandidate

Defined in: [controls/upload.ts:413](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/upload.ts#L413)

Input for [assertUploadType](../functions/assertUploadType).

## Properties

### allow

> `readonly` **allow**: readonly [`FileTypeName`](../type-aliases/FileTypeName)[]

Defined in: [controls/upload.ts:421](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/upload.ts#L421)

Types permitted for this endpoint. An empty list refuses everything.

***

### declaredType

> `readonly` **declaredType**: `string`

Defined in: [controls/upload.ts:415](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/upload.ts#L415)

`Content-Type` the client claimed. Parameters such as `; charset=` are ignored.

***

### filename

> `readonly` **filename**: `string`

Defined in: [controls/upload.ts:417](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/upload.ts#L417)

Filename the client supplied.

***

### headBytes

> `readonly` **headBytes**: `Uint8Array`

Defined in: [controls/upload.ts:419](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/upload.ts#L419)

The file's leading bytes — at least 64, ideally 256 or more.
