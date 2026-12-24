# Interface: IdentifierSecurityResult

Defined in: [unicode/index.ts:322](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L322)

Everything the analyzer can say about one identifier.

## Properties

### hasBidiControls

> `readonly` **hasBidiControls**: `boolean`

Defined in: [unicode/index.ts:338](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L338)

`true` when a bidirectional control is present. Hostile in any field.

***

### hasInvisibleCharacters

> `readonly` **hasInvisibleCharacters**: `boolean`

Defined in: [unicode/index.ts:336](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L336)

`true` when a zero-width or invisible formatting character is present.

***

### isMixedScript

> `readonly` **isMixedScript**: `boolean`

Defined in: [unicode/index.ts:332](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L332)

`true` when several scripts are present and the mix is not an ordinary CJK one.

***

### normalized

> `readonly` **normalized**: `string`

Defined in: [unicode/index.ts:326](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L326)

NFC-composed form. Safe to store and display.

***

### original

> `readonly` **original**: `string`

Defined in: [unicode/index.ts:324](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L324)

The input, unchanged. Keep displaying this — never the skeleton.

***

### restrictionLevel

> `readonly` **restrictionLevel**: [`IdentifierRestrictionLevel`](../type-aliases/IdentifierRestrictionLevel)

Defined in: [unicode/index.ts:334](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L334)

UTS #39 restriction level.

***

### scripts

> `readonly` **scripts**: readonly [`UnicodeScript`](../type-aliases/UnicodeScript)[]

Defined in: [unicode/index.ts:330](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L330)

Scripts present, script-neutral characters excluded.

***

### skeleton

> `readonly` **skeleton**: `string`

Defined in: [unicode/index.ts:328](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L328)

Opaque confusable comparison key. Compare it, never render it.
