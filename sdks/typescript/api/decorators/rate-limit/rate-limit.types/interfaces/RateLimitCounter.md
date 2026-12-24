# Interface: RateLimitCounter

Defined in: [rate-limit/rate-limit.types.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L101)

Synchronous counter contract used to track call counts within time windows.

`getCount` must return `0` (never negative or `undefined`) for a key that was
never incremented or has been fully decremented. `rateLimitFn` increments on an
admitted call and schedules a matching `dec` after the window, so `inc` and
`dec` must be balanced for the count to reflect the live in-window total.

## Example

```ts
class InMemoryCounter implements RateLimitCounter {
  private counts = new Map<string, number>();

  inc(key: string): void {
    this.counts.set(key, (this.counts.get(key) ?? 0) + 1);
  }

  dec(key: string): void {
    const count = this.counts.get(key) ?? 0;
    if (count <= 1) {
      this.counts.delete(key);
    } else {
      this.counts.set(key, count - 1);
    }
  }

  getCount(key: string): number {
    return this.counts.get(key) ?? 0;
  }
}
```

## Properties

### dec

> **dec**: (`key`) =&gt; `void`

Defined in: [rate-limit/rate-limit.types.ts:105](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L105)

Decrement the count for a key.

#### Parameters

##### key

`string`

#### Returns

`void`

***

### getCount

> **getCount**: (`key`) =&gt; `number`

Defined in: [rate-limit/rate-limit.types.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L107)

Get the current count for a key.

#### Parameters

##### key

`string`

#### Returns

`number`

***

### inc

> **inc**: (`key`) =&gt; `void`

Defined in: [rate-limit/rate-limit.types.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/rate-limit/rate-limit.types.ts#L103)

Increment the count for a key.

#### Parameters

##### key

`string`

#### Returns

`void`
