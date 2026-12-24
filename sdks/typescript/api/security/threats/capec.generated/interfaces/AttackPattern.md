# Interface: AttackPattern

Defined in: [threats/capec.generated.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/capec.generated.ts#L36)

One CAPEC attack pattern, reduced to what a consumer triaging a finding needs.

## Properties

### abstraction

> `readonly` **abstraction**: `string`

Defined in: [threats/capec.generated.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/capec.generated.ts#L42)

MITRE abstraction level: "Standard" or "Detailed".

***

### capec

> `readonly` **capec**: `number`

Defined in: [threats/capec.generated.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/capec.generated.ts#L38)

CAPEC identifier.

***

### cwes

> `readonly` **cwes**: readonly `number`[]

Defined in: [threats/capec.generated.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/capec.generated.ts#L46)

Catalog CWEs this pattern relates to.

***

### name

> `readonly` **name**: `string`

Defined in: [threats/capec.generated.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/capec.generated.ts#L40)

Pattern name, as published by MITRE.

***

### severity

> `readonly` **severity**: `string`

Defined in: [threats/capec.generated.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/capec.generated.ts#L44)

MITRE's typical severity for the pattern.
