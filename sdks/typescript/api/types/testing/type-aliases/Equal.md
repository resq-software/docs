# Type Alias: Equal\<X, Y\>

> **Equal**\<`X`, `Y`\> = \<`T`\>() =&gt; `T` *extends* `X` ? `1` : `2` *extends* \<`T`\>() =&gt; `T` *extends* `Y` ? `1` : `2` ? `true` : `false`

Defined in: [packages/types/src/testing.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/testing.ts#L49)

Strict type equality. `Equal<X, Y>` is `true` only when `X` and `Y` are
mutually assignable *and* identical — it distinguishes `any` from `unknown`,
`{ a: 1 }` from `{ readonly a: 1 }`, and other pairs that a plain
`X extends Y ? Y extends X` check conflates.

## Type Parameters

### X

`X`

### Y

`Y`
