# Variable: CONFUSABLE\_MAP

> `const` **CONFUSABLE\_MAP**: `ReadonlyMap`\<`number`, `string`\>

Defined in: [unicode/confusables.ts:175](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/confusables.ts#L175)

Flattened lookup: confusable code point to its ASCII prototype.

Later rows win on collision. That is intentional and harmless — a code point listed
under two prototypes is confusable with both, so either answer yields the same
collision behavior provided the choice is deterministic, which it is.
