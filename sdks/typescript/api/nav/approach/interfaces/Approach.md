# Interface: Approach

Defined in: [approach.ts:72](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L72)

An approach solution carrying the provenance of its inputs.

## Extends

- [`ApproachGeometry`](./ApproachGeometry)

## Properties

### cpa

> `readonly` **cpa**: `number`

Defined in: [approach.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L53)

Closest approach distance, nautical miles.

#### Inherited from

[`ApproachGeometry`](./ApproachGeometry).[`cpa`](./ApproachGeometry#cpa)

***

### model

> `readonly` **model**: `"constant-velocity"`

Defined in: [approach.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L68)

The assumption under which `cpa` and `tcpa` were computed. Present so that a
consumer rendering the number cannot forget what it rests on.

#### Inherited from

[`ApproachGeometry`](./ApproachGeometry).[`model`](./ApproachGeometry#model)

***

### observedAt?

> `readonly` `optional` **observedAt?**: `number`

Defined in: [approach.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L76)

Epoch milliseconds of the contact report the solution was built from.

***

### opening

> `readonly` **opening**: `boolean`

Defined in: [approach.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L63)

`true` when closest approach is already behind us and the range is now growing.

Without this flag an opening contact and a contact at its closest approach *right
now* are indistinguishable — both report `tcpa: 0`. That difference is the whole
question an operator is asking.

#### Inherited from

[`ApproachGeometry`](./ApproachGeometry).[`opening`](./ApproachGeometry#opening)

***

### source?

> `readonly` `optional` **source?**: [`ApproachSource`](../type-aliases/ApproachSource)

Defined in: [approach.ts:74](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L74)

Which sensor produced the contact's motion.

***

### tcpa

> `readonly` **tcpa**: `number`

Defined in: [approach.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L55)

Minutes until closest approach; `0` when it has already passed.

#### Inherited from

[`ApproachGeometry`](./ApproachGeometry).[`tcpa`](./ApproachGeometry#tcpa)
