# ~~Interface: ThreatDetectionConfig~~

Defined in: [validators.ts:88](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L88)

Per-detector toggles for [detectThreatPatterns](../functions/detectThreatPatterns).

## Deprecated

Prefer [scanForThreats](../../threats/engine/functions/scanForThreats) with an explicit `contexts` list. These
  booleans conflate "which weakness am I looking for" with "where is this value
  going", and the second question is the one that decides whether a signature is
  evidence or noise. Each flag maps onto a context: `checkXSS` → `html`,
  `checkSQLInjection` → `sql`, `checkNoSQLInjection` → `nosql`,
  `checkCommandInjection` → `shell`, `checkPathTraversal` → `filesystem`;
  `checkHomoglyphs` runs UTS #39 identifier analysis.

## Properties

### ~~checkCommandInjection?~~

> `optional` **checkCommandInjection?**: `boolean`

Defined in: [validators.ts:96](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L96)

Default `false` — opt in only when input reaches a shell. Maps to `shell`.

***

### ~~checkHomoglyphs?~~

> `optional` **checkHomoglyphs?**: `boolean`

Defined in: [validators.ts:100](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L100)

Default `true`. Runs UTS #39 identifier analysis rather than a pattern list.

***

### ~~checkNoSQLInjection?~~

> `optional` **checkNoSQLInjection?**: `boolean`

Defined in: [validators.ts:94](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L94)

Default `true`. Maps to the `nosql` context.

***

### ~~checkPathTraversal?~~

> `optional` **checkPathTraversal?**: `boolean`

Defined in: [validators.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L98)

Default `true`. Maps to the `filesystem` context.

***

### ~~checkSQLInjection?~~

> `optional` **checkSQLInjection?**: `boolean`

Defined in: [validators.ts:92](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L92)

Default `true`. Maps to the `sql` context.

***

### ~~checkXSS?~~

> `optional` **checkXSS?**: `boolean`

Defined in: [validators.ts:90](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L90)

Default `true`. Maps to the `html` context.
