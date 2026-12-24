# Interface: OriginLimitOptions

Defined in: [packages/http/src/origin-limit.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/origin-limit.ts#L36)

What [originLimit](../functions/originLimit) accepts.

## Properties

### concurrency

> `readonly` **concurrency**: `number`

Defined in: [packages/http/src/origin-limit.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/origin-limit.ts#L41)

The most attempts in flight to one origin at a time, across every call
given the limit. A positive integer.

***

### maxQueue?

> `readonly` `optional` **maxQueue?**: `number`

Defined in: [packages/http/src/origin-limit.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/origin-limit.ts#L50)

The most calls that may wait for a permit to one origin. Once
`concurrency + maxQueue` calls hold or wait for one, a call is refused at
once as `rejected` with reason `concurrency-limited`, so waiting is bounded
even without a `deadline`. A non-negative integer (`0` refuses instead of
waiting), or `Infinity` for no bound.

#### Default

```ts
1000
```
