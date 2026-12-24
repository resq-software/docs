# Function: restoreUniqueId()

> **restoreUniqueId**(): `void`

Defined in: [packages/helpers/src/utils/id.ts:120](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/id.ts#L120)

**`Internal`**

Restore the original unique ID generator after mocking.

Resets the ID generation function back to the original nanoid implementation.
This should be called after testing to restore normal ID generation behavior.

Mutates module-global generator state, undoing any [mockUniqueId](./mockUniqueId). Safe
to call when no mock is active — it just reasserts the default generator.

## Returns

`void`

## Example

```ts
// After mocking for tests
mockUniqueId(() => 'mock-id')

// Restore original behavior
restoreUniqueId()
console.log(uniqueId()) // Now generates real random IDs again
```
