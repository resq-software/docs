# Class: CountMinSketch

Defined in: [count-min.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/count-min.ts#L50)

Sub-linear-memory frequency estimator.

Estimates the number of times a string has been observed using
`O(width × depth)` memory regardless of the cardinality of the keyspace.
Estimates satisfy `estimate(x) ≥ trueCount(x)` and, with probability
`≥ 1 − delta`, `estimate(x) ≤ trueCount(x) + epsilon · totalCount`.

Parameters:
- `width = ⌈ e / epsilon ⌉` (columns per row)
- `depth = ⌈ ln(1 / delta) ⌉`  (independent hash rows)

## Example

```ts
const sketch = new CountMinSketch(0.001, 0.01); // ~2718 × 5
for (const ip of requests) sketch.increment(ip);
sketch.estimate("203.0.113.7"); // approximate count
```

## Constructors

### Constructor

> **new CountMinSketch**(`epsilon`, `delta`): `CountMinSketch`

Defined in: [count-min.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/count-min.ts#L65)

#### Parameters

##### epsilon

`number` & `Brand`\<`"Probability"`\>

Additive error bound as a branded [Probability](../../schemas/type-aliases/Probability)
  in `(0, 1)`. Smaller ⇒ more memory, tighter estimates. Construct with
  `toProbability(...)` so an out-of-range value is rejected at the type
  level; the runtime check below still guards untrusted callers.

##### delta

`number` & `Brand`\<`"Probability"`\>

Probability that the error bound is exceeded, as a branded
  [Probability](../../schemas/type-aliases/Probability) in `(0, 1)`. Smaller ⇒ more rows.

#### Returns

`CountMinSketch`

#### Throws

If either parameter is outside `(0, 1)`.

## Methods

### estimate()

> **estimate**(`key`): `number`

Defined in: [count-min.ts:123](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/count-min.ts#L123)

#### Parameters

##### key

`string`

#### Returns

`number`

An over-estimate of the number of times `key` has been
  incremented, capped at `2³² − 1`. Never returns less than the true count
  while the true count is at most `2³² − 1` and only non-negative
  increments were used; above that ceiling (saturation) or after negative
  counts the guarantee does not hold.

***

### increment()

> **increment**(`key`, `count?`): `void`

Defined in: [count-min.ts:105](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/count-min.ts#L105)

Add `count` to the running tally for `key`. Mutates the sketch in place.

Counters live in unsigned 32-bit lanes and are clamped to
`[0, 2³² − 1]` rather than wrapping: an increment **saturates** at the
ceiling (so `estimate` never wraps to a small value, it simply stops
growing) and a decrement **floors** at `0`. Once a counter has saturated,
the `estimate ≥ trueCount` guarantee no longer holds for keys whose true
count exceeds `2³² − 1`: the estimate is capped at that ceiling.

#### Parameters

##### key

`string`

The item being counted.

##### count?

`number` = `1`

Increment amount; defaults to `1`. Must be a finite
  integer (`0` is a no-op); a fractional or non-finite value would
  otherwise be silently truncated. Negative counts are permitted but break
  the `estimate ≥ trueCount` guarantee (a shared lane can be decremented
  below another key's true count).

#### Returns

`void`

#### Throws

If `count` is not a finite integer. The sketch is
  left unchanged.
