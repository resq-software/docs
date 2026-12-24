# Function: useControllable()

> **useControllable**\<`T`\>(`controlled`, `initial`, `onChange?`): readonly \[`T`, (`updater`) =&gt; `void`\]

Defined in: [packages/ui/src/components/data-table/use-controllable.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/data-table/use-controllable.ts#L37)

## Type Parameters

### T

`T`

## Parameters

### controlled

`T` \| `undefined`

The consumer's value; `undefined` means uncontrolled.

### initial

`T`

Starting value while uncontrolled.

### onChange?

(`next`) =&gt; `void`

Notified with every next value, controlled or not.

## Returns

readonly \[`T`, (`updater`) =&gt; `void`\]
