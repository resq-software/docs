# Class: BodyTooLarge

Defined in: [packages/http/src/body.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L58)

A body that went over a `fail` limit.

## Constructors

### Constructor

> **new BodyTooLarge**(`limit`, `received`, `source`): `BodyTooLarge`

Defined in: [packages/http/src/body.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L66)

#### Parameters

##### limit

`number`

The limit it went over.

##### received

`number`

The declared length, or the bytes read when reading stopped.

##### source

[`FetcherErrorSizeSource`](../../errors/type-aliases/FetcherErrorSizeSource)

Whether `received` is the declared length or a count.

#### Returns

`BodyTooLarge`

## Properties

### \_tag

> `readonly` **\_tag**: `"BodyTooLarge"` = `"BodyTooLarge"`

Defined in: [packages/http/src/body.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L59)

***

### limit

> `readonly` **limit**: `number`

Defined in: [packages/http/src/body.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L67)

The limit it went over.

***

### received

> `readonly` **received**: `number`

Defined in: [packages/http/src/body.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L68)

The declared length, or the bytes read when reading stopped.

***

### source

> `readonly` **source**: [`FetcherErrorSizeSource`](../../errors/type-aliases/FetcherErrorSizeSource)

Defined in: [packages/http/src/body.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L69)

Whether `received` is the declared length or a count.
