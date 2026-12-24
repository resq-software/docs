# Function: resolveContainedPath()

> **resolveContainedPath**(`baseDirectory`, `untrustedPath`, `options?`): `string`

Defined in: [paths.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/paths.ts#L82)

Resolve an untrusted path against a base directory and verify containment.

The candidate is resolved against the base — which also normalizes `.`, `..`, and
duplicate separators — and accepted only if the result is the base or sits beneath
it. An absolute `untrustedPath` overrides the base under `path.resolve` semantics,
so it too is caught by the containment check rather than silently trusted.

**This function performs no filesystem I/O**, so it cannot see symlinks. A path that
is textually contained may still resolve on disk to a target outside the base. When
the target may exist and may be a link, follow up with `fs.promises.realpath` on
both the base and the result and re-run [isPathContained](./isPathContained) on those.

## Parameters

### baseDirectory

`string`

Directory the result must stay within. Resolved against the
  process working directory when relative.

### untrustedPath

`string`

Candidate path from an untrusted source.

### options?

[`ContainmentOptions`](../interfaces/ContainmentOptions) = `{}`

See [ContainmentOptions](../interfaces/ContainmentOptions).

## Returns

`string`

The resolved absolute path when contained, otherwise `null`. Also `null`
  for non-string arguments, an empty base, or a NUL byte in either argument.

## Example

```ts
const base = "/srv/uploads";

resolveContainedPath(base, "avatar.png");        // "/srv/uploads/avatar.png"
resolveContainedPath(base, "nested/a.txt");      // "/srv/uploads/nested/a.txt"
resolveContainedPath(base, "../../etc/passwd");  // null
resolveContainedPath(base, "/etc/passwd");       // null
```
