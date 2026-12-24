# Function: withOriginPermit()

> **withOriginPermit**\<`A`, `E`, `R`, `E2`\>(`limit`, `origin`, `refused`, `effect`): `Effect`\<`A`, `E` \| `E2`, `R`\>

Defined in: [packages/http/src/origin-limit.ts:211](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/origin-limit.ts#L211)

**`Internal`**

Runs `effect` holding a permit to `origin`, waiting for one if none is free.

The wait is interruptible (the deadline, the signal, the caller), and the
permit is always released when `effect` ends, however it ends. Once
`concurrency + maxQueue` calls hold or wait for a permit to `origin`, the
call does not wait: it runs `refused` instead.

## Type Parameters

### A

`A`

### E

`E`

### R

`R`

### E2

`E2`

## Parameters

### limit

[`OriginLimit`](../type-aliases/OriginLimit)

A limit pre-flight accepted.

### origin

`string`

The key: the first request's origin.

### refused

`Effect`\<`never`, `E2`\>

What a refused call fails with.

### effect

`Effect`\<`A`, `E`, `R`\>

The attempt to run under the permit.

## Returns

`Effect`\<`A`, `E` \| `E2`, `R`\>
