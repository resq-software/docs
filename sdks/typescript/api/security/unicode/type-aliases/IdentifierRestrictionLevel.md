# Type Alias: IdentifierRestrictionLevel

> **IdentifierRestrictionLevel** = `"ascii_only"` \| `"single_script"` \| `"highly_restrictive"` \| `"moderately_restrictive"` \| `"minimally_restrictive"` \| `"unrestricted"`

Defined in: [unicode/index.ts:159](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L159)

UTS #39 §5.2 identifier restriction levels, ordered most to least restrictive.

Use as a policy dial rather than a boolean. A payments product might require
`highly_restrictive` for merchant display names; a global social product might
accept `moderately_restrictive` and merely alert on the rest.
