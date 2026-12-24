# Function: analyzeIdentifier()

> **analyzeIdentifier**(`input`): [`IdentifierSecurityResult`](../interfaces/IdentifierSecurityResult)

Defined in: [unicode/index.ts:360](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L360)

Analyze a protected identifier.

Read the fields; do not read a verdict — the caller's policy decides what to do.
The canonical use is: store `original` for display, index `skeleton`, and refuse a
registration whose skeleton already exists under a different `original`.

## Parameters

### input

`string`

Candidate identifier (username, domain, org name, package name).

## Returns

[`IdentifierSecurityResult`](../interfaces/IdentifierSecurityResult)

An [IdentifierSecurityResult](../interfaces/IdentifierSecurityResult). Never throws.

## Example

**Collision check at registration time**

```ts
const candidate = analyzeIdentifier(requestedUsername);
if (await skeletonIndex.has(candidate.skeleton)) {
  return { error: "That name is too similar to an existing account" };
}
await accounts.create({ display: candidate.original, skeleton: candidate.skeleton });
```
