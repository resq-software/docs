# Function: isUsableCpa()

> **isUsableCpa**(`cpa`): `cpa is number`

Defined in: [arpa.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/arpa.ts#L59)

Whether a CPA is usable.

A negative closest-approach distance is not a shorter one — it is nonsense, and
treating it as such would paint the nearest possible risk and hijack any summary line
built from this ranking.

## Parameters

### cpa

`number` \| `undefined`

## Returns

`cpa is number`
