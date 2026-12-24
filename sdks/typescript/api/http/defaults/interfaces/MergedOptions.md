# Interface: MergedOptions\<O\>

Defined in: [packages/http/src/defaults.ts:93](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/defaults.ts#L93)

**`Internal`**

A run's options with a client's defaults merged in, as [mergeDefaults](../functions/mergeDefaults)
returns them.

## Type Parameters

### O

`O`

## Properties

### options

> `readonly` **options**: `O` & `object`

Defined in: [packages/http/src/defaults.ts:94](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/defaults.ts#L94)

#### Type Declaration

##### \[CLIENT\_POLICY\]

> `readonly` **\[CLIENT\_POLICY\]**: [`ClientPolicy`](../../options/interfaces/ClientPolicy)

***

### release

> `readonly` **release**: () =&gt; `void`

Defined in: [packages/http/src/defaults.ts:96](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/defaults.ts#L96)

Removes what the run added to the caller's signals. Call it when the run ends.

#### Returns

`void`
