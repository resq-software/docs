# Interface: ApproachGeometry

Defined in: [approach.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L51)

The geometry of a closest-approach solution, independent of its source.

## Extended by

- [`Approach`](./Approach)

## Properties

### cpa

> `readonly` **cpa**: `number`

Defined in: [approach.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L53)

Closest approach distance, nautical miles.

***

### model

> `readonly` **model**: `"constant-velocity"`

Defined in: [approach.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L68)

The assumption under which `cpa` and `tcpa` were computed. Present so that a
consumer rendering the number cannot forget what it rests on.

***

### opening

> `readonly` **opening**: `boolean`

Defined in: [approach.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L63)

`true` when closest approach is already behind us and the range is now growing.

Without this flag an opening contact and a contact at its closest approach *right
now* are indistinguishable — both report `tcpa: 0`. That difference is the whole
question an operator is asking.

***

### tcpa

> `readonly` **tcpa**: `number`

Defined in: [approach.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L55)

Minutes until closest approach; `0` when it has already passed.
