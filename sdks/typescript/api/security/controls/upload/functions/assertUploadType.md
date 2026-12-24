# Function: assertUploadType()

> **assertUploadType**(`candidate`): [`UploadVerdict`](../type-aliases/UploadVerdict)

Defined in: [controls/upload.ts:468](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/upload.ts#L468)

Require the declared type, the filename extension, and the actual bytes to agree on
one permitted file type.

The bytes are authoritative — they are the only one of the three a client cannot
simply assert. The other two must be consistent with what the bytes actually are,
which is what refuses `shell.php.jpg` (bytes are PHP source, extension claims JPEG)
and an `avatar.jpg` declared as `application/x-httpd-php`.

## Parameters

### candidate

[`UploadCandidate`](../interfaces/UploadCandidate)

See [UploadCandidate](../interfaces/UploadCandidate).

## Returns

[`UploadVerdict`](../type-aliases/UploadVerdict)

`{ ok: true, type }`, or `{ ok: false, reason, detail }`. Never throws.

## Example

```ts
const verdict = assertUploadType({
  declaredType: file.type,
  filename: file.name,
  headBytes: new Uint8Array(await file.slice(0, 256).arrayBuffer()),
  allow: ["png", "jpeg", "webp"],
});

if (!verdict.ok) return new Response(`Rejected: ${verdict.reason}`, { status: 400 });

// Generate the stored name yourself — never reuse the client's.
const stored = `${crypto.randomUUID()}.${verdict.type}`;
```
