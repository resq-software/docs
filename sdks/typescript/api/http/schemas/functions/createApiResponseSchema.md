# Function: createApiResponseSchema()

## Call Signature

> **createApiResponseSchema**\<`S`\>(`dataSchema`): `Struct`\<\{ `data`: `S`; `errors`: `optional`\<`$Array`\<`String`\>\>; `message`: `optional`\<`String`\>; `success`: `Boolean`; \}\>

Defined in: [packages/http/src/schemas.ts:90](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/schemas.ts#L90)

Build an envelope schema:

```
{ success: boolean, data: T, message?: string, errors?: string[] }
```

Use as the response schema for endpoints that wrap their payload
in a uniform success/error envelope.

### Type Parameters

#### S

`S` *extends* `Top`

Data schema. Any schema is accepted (including one typed only as
`Schema.Schema<T>`, as before). The result is typed from the argument: a service-free
`Schema.Codec<T, E>` yields a result usable with `Schema.decodeUnknown*` and the fetcher
`schema` option, while a bare `Schema.Schema<T>` keeps its erased encoded/services types.
The earlier explicit form, `createApiResponseSchema<User>(UserSchema)`, still type-checks
through a compatibility overload.

### Parameters

#### dataSchema

`S`

### Returns

`Struct`\<\{ `data`: `S`; `errors`: `optional`\<`$Array`\<`String`\>\>; `message`: `optional`\<`String`\>; `success`: `Boolean`; \}\>

## Call Signature

> **createApiResponseSchema**\<`T`\>(`dataSchema`): `Struct`\<\{ `data`: `Schema`\<`T`\>; `errors`: `optional`\<`$Array`\<`String`\>\>; `message`: `optional`\<`String`\>; `success`: `Boolean`; \}\>

Defined in: [packages/http/src/schemas.ts:91](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/schemas.ts#L91)

Build an envelope schema:

```
{ success: boolean, data: T, message?: string, errors?: string[] }
```

Use as the response schema for endpoints that wrap their payload
in a uniform success/error envelope.

### Type Parameters

#### T

`T`

### Parameters

#### dataSchema

`Schema`\<`T`\>

### Returns

`Struct`\<\{ `data`: `Schema`\<`T`\>; `errors`: `optional`\<`$Array`\<`String`\>\>; `message`: `optional`\<`String`\>; `success`: `Boolean`; \}\>
