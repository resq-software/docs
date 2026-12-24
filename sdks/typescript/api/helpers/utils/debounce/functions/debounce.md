# Function: debounce()

> **debounce**\<`T`, `U`\>(`callback`, `wait`): \{(...`args`): `Promise`\<`U`\>; `cancel`(): `void`; \}

Defined in: [packages/helpers/src/utils/debounce.ts:84](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/debounce.ts#L84)

## Type Parameters

### T

`T` *extends* `unknown`[]

### U

`U`

## Parameters

### callback

(...`args`) =&gt; `Awaitable`\<`U`\>

### wait

`number`

## Returns

\{(...`args`): `Promise`\<`U`\>; `cancel`(): `void`; \}

### cancel()

> **cancel**(): `void`

#### Returns

`void`
