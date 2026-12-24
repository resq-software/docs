# Interface: Approach

Defined in: packages/nav/lib/approach.d.ts:58

An approach solution carrying the provenance of its inputs.

## Extends

- `ApproachGeometry`

## Properties

### cpa

> `readonly` **cpa**: `number`

Defined in: packages/nav/lib/approach.d.ts:40

Closest approach distance, nautical miles.

#### Inherited from

`ApproachGeometry.cpa`

***

### model

> `readonly` **model**: `"constant-velocity"`

Defined in: packages/nav/lib/approach.d.ts:55

The assumption under which `cpa` and `tcpa` were computed. Present so that a
consumer rendering the number cannot forget what it rests on.

#### Inherited from

`ApproachGeometry.model`

***

### observedAt?

> `readonly` `optional` **observedAt?**: `number`

Defined in: packages/nav/lib/approach.d.ts:62

Epoch milliseconds of the contact report the solution was built from.

***

### opening

> `readonly` **opening**: `boolean`

Defined in: packages/nav/lib/approach.d.ts:50

`true` when closest approach is already behind us and the range is now growing.

Without this flag an opening contact and a contact at its closest approach *right
now* are indistinguishable — both report `tcpa: 0`. That difference is the whole
question an operator is asking.

#### Inherited from

`ApproachGeometry.opening`

***

### source?

> `readonly` `optional` **source?**: `ApproachSource`

Defined in: packages/nav/lib/approach.d.ts:60

Which sensor produced the contact's motion.

***

### tcpa

> `readonly` **tcpa**: `number`

Defined in: packages/nav/lib/approach.d.ts:42

Minutes until closest approach; `0` when it has already passed.

#### Inherited from

`ApproachGeometry.tcpa`
