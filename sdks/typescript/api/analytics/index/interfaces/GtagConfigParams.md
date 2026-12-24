# Interface: GtagConfigParams

Defined in: [index.ts:184](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L184)

Parameters for `gtag("config", id, …)`. A superset of [GtagEventParams](../type-aliases/GtagEventParams)
that also allows the two structured fields this package sets: the
cross-subdomain `linker` allow-list and the identity `user_id`. The tail is
widened to those value shapes (never `any`) so ad-hoc config keys still type.

## Indexable

> \[`key`: `string`\]: `GtagParamValue` \| \{ `domains?`: readonly `string`[]; \}

## Properties

### linker?

> `readonly` `optional` **linker?**: `object`

Defined in: [index.ts:185](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L185)

#### domains?

> `readonly` `optional` **domains?**: readonly `string`[]

***

### user\_id?

> `readonly` `optional` **user\_id?**: `string` \| `null`

Defined in: [index.ts:186](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L186)
