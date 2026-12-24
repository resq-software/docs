# Class: BodyTooLarge

Defined in: packages/http/src/body.ts:58

A body that went over a `fail` limit.

## Constructors

### Constructor

> **new BodyTooLarge**(`limit`, `received`, `source`): `BodyTooLarge`

Defined in: packages/http/src/body.ts:66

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

Defined in: packages/http/src/body.ts:59

***

### limit

> `readonly` **limit**: `number`

Defined in: packages/http/src/body.ts:67

The limit it went over.

***

### received

> `readonly` **received**: `number`

Defined in: packages/http/src/body.ts:68

The declared length, or the bytes read when reading stopped.

***

### source

> `readonly` **source**: [`FetcherErrorSizeSource`](../../errors/type-aliases/FetcherErrorSizeSource)

Defined in: packages/http/src/body.ts:69

Whether `received` is the declared length or a count.
