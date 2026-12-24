# Type Alias: StatusRole

> **StatusRole** = `"info"` \| `"success"` \| `"warning"` \| `"danger"`

Defined in: [tokens.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/constants@0.7.0/packages/constants/src/tokens.ts#L48)

Status roles that exist only in the email-safe `hex` snapshot. `oklch` does
not define these, so they are indexable on `colors.hex` but never on
[ColorRole](./ColorRole) / `colors.oklch` — the type split enforces that asymmetry at
compile time. In apps these four states come from the `@resq-systems/ui`
theme's own status tokens rather than from here; the hex copies exist so
transactional email (which can't evaluate `oklch()`) still has them.
