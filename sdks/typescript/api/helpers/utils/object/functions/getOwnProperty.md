# Function: getOwnProperty()

**`Internal`**

## Call Signature

> **getOwnProperty**\<`K`, `V`\>(`obj`, `key`): `V` \| `undefined`

Defined in: [packages/helpers/src/utils/object.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/object.ts#L59)

**`Internal`**

Safely gets an object's own property value (not inherited). Returns undefined if the property
doesn't exist as an own property. Provides type-safe access with proper TypeScript inference.

### Type Parameters

#### K

`K` *extends* `string`

#### V

`V`

### Parameters

#### obj

`Partial`\<`Record`\<`K`, `V`\>\>

The object to get the property from

#### key

`K`

The property key to retrieve

### Returns

`V` \| `undefined`

The property value if it exists as an own property, undefined otherwise

### Example

```ts
const user = { name: 'Alice', age: 30 }
const name = getOwnProperty(user, 'name') // 'Alice'
const missing = getOwnProperty(user, 'unknown') // undefined
const inherited = getOwnProperty(user, 'toString') // undefined (inherited)
```

## Call Signature

> **getOwnProperty**\<`O`\>(`obj`, `key`): `O`\[keyof `O`\] \| `undefined`

Defined in: [packages/helpers/src/utils/object.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/object.ts#L64)

**`Internal`**

### Type Parameters

#### O

`O` *extends* `object`

### Parameters

#### obj

`O`

#### key

`string`

### Returns

`O`\[keyof `O`\] \| `undefined`

## Call Signature

> **getOwnProperty**(`obj`, `key`): `unknown`

Defined in: [packages/helpers/src/utils/object.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/object.ts#L66)

**`Internal`**

### Parameters

#### obj

`object`

#### key

`string`

### Returns

`unknown`
