# Type Alias: ObserverCallback\<T\>

> **ObserverCallback**\<`T`\> = (`value`) =&gt; `unknown`

Defined in: [observer/observer.types.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/observer/observer.types.ts#L45)

Callback invoked whenever an observed property is assigned a new value. Any
return value is ignored.

## Type Parameters

### T

`T`

The type of the property value.

## Parameters

### value

`T`

The newly assigned value.

## Returns

`unknown`

Any value; the return is ignored.

## Example

```ts
const onCountChange: ObserverCallback<number> = (newValue) => {
  console.log(`Count is now: ${newValue}`);
};

const onNameChange: ObserverCallback<string> = (newValue) => {
  if (newValue.length < 3) {
    console.warn("Name is too short!");
  }
};
```
