# Function: promiseWithResolve()

> **promiseWithResolve**\<`T`\>(): `Promise`\<`T`\> & `object`

Defined in: [packages/helpers/src/utils/control.ts:266](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/control.ts#L266)

**`Internal`**

Create a Promise with externally accessible resolve and reject functions.

Creates a Promise along with its resolve and reject functions exposed as
properties on the returned object. This allows external code to control when the
Promise resolves or rejects, useful for coordination between async operations.

## Type Parameters

### T

`T`

## Returns

`Promise`\<`T`\> & `object`

A Promise object with additional resolve and reject methods

## Example

```ts
const deferred = promiseWithResolve<string>()

// Set up the promise consumer
deferred.then(value => console.log(`Resolved: ${value}`))
deferred.catch(error => console.error(`Rejected: ${error}`))

// Later, resolve from external code
setTimeout(() => {
  deferred.resolve('Hello World')
}, 1000)
```
