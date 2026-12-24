# Interface: OptionsReadOnce\<O\>

Defined in: [packages/http/src/options.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L101)

[readOnce](../functions/readOnce)'s result.

## Type Parameters

### O

`O`

## Properties

### options

> `readonly` **options**: `O`

Defined in: [packages/http/src/options.ts:106](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L106)

The options, each property read from the caller's object at most once, on
first use; every later read returns that value.

***

### readAll

> `readonly` **readAll**: () =&gt; `void`

Defined in: [packages/http/src/options.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L108)

Reads every option not read yet, so nothing the caller changes later is seen.

#### Returns

`void`
