# Function: modulate()

> **modulate**(`value`, `rangeA`, `rangeB`, `clamp?`): `number`

Defined in: [packages/math/src/utils.ts:122](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/utils.ts#L122)

Remap a value from an input range onto an output range.

Handles a degenerate input range (equal endpoints) by returning the output
low bound, and can optionally clamp the result to the output range regardless
of its direction.

## Parameters

### value

`number`

The value to remap, expressed in the input range.

### rangeA

`number`[]

Input range as a two-element `[low, high]` array; only indices 0 and 1 are read.

### rangeB

`number`[]

Output range as a two-element `[low, high]` array; `high < low` is allowed and reverses the mapping.

### clamp?

`boolean` = `false`

When `true`, constrain the result to the output range regardless of its direction.

## Returns

`number`

The remapped value, or `NaN` if a range array is missing an endpoint.

## Example

```ts
modulate(5, [0, 10], [0, 100]); // → 50
```
