# Type Alias: UploadVerdict

> **UploadVerdict** = \{ `ok`: `true`; `type`: [`FileTypeName`](./FileTypeName); \} \| \{ `detail`: `string`; `ok`: `false`; `reason`: [`UploadRejectionReason`](./UploadRejectionReason); \}

Defined in: [controls/upload.ts:408](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/upload.ts#L408)

Outcome of [assertUploadType](../functions/assertUploadType).
