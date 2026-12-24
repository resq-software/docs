# Function: railway()

## Call Signature

> **railway**\<`TInput`, `T1`, `E`\>(`input`, `fn1`): `Result`\<`T1`, `E`\>

Defined in: [packages/helpers/src/helpers.ts:283](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L283)

Compose up to five `Result`-returning steps over an input value,
short-circuiting on the first Failure.

Each step receives the previous step's success value and may return a
new `Success` (continuing the pipeline) or a `Failure` (stopping it).
The first failure is returned verbatim — later steps are not invoked.

### Type Parameters

#### TInput

`TInput`

#### T1

`T1`

#### E

`E`

### Parameters

#### input

`TInput`

Initial value piped into `fn1`.

#### fn1

(`input`) =&gt; `Result`\<`T1`, `E`\>

### Returns

`Result`\<`T1`, `E`\>

Final `Result` from the last step that ran.

### Example

```ts
railway(
  rawInput,
  parse,        // (raw) => Result<Parsed, ValidationError>
  normalize,    // (p)   => Result<Parsed, ValidationError>
  persist,      // (p)   => Result<Saved,  DatabaseError>
);
```

## Call Signature

> **railway**\<`TInput`, `T1`, `T2`, `E`\>(`input`, `fn1`, `fn2`): `Result`\<`T2`, `E`\>

Defined in: [packages/helpers/src/helpers.ts:287](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L287)

Compose up to five `Result`-returning steps over an input value,
short-circuiting on the first Failure.

Each step receives the previous step's success value and may return a
new `Success` (continuing the pipeline) or a `Failure` (stopping it).
The first failure is returned verbatim — later steps are not invoked.

### Type Parameters

#### TInput

`TInput`

#### T1

`T1`

#### T2

`T2`

#### E

`E`

### Parameters

#### input

`TInput`

Initial value piped into `fn1`.

#### fn1

(`input`) =&gt; `Result`\<`T1`, `E`\>

#### fn2

(`input`) =&gt; `Result`\<`T2`, `E`\>

### Returns

`Result`\<`T2`, `E`\>

Final `Result` from the last step that ran.

### Example

```ts
railway(
  rawInput,
  parse,        // (raw) => Result<Parsed, ValidationError>
  normalize,    // (p)   => Result<Parsed, ValidationError>
  persist,      // (p)   => Result<Saved,  DatabaseError>
);
```

## Call Signature

> **railway**\<`TInput`, `T1`, `T2`, `T3`, `E`\>(`input`, `fn1`, `fn2`, `fn3`): `Result`\<`T3`, `E`\>

Defined in: [packages/helpers/src/helpers.ts:292](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L292)

Compose up to five `Result`-returning steps over an input value,
short-circuiting on the first Failure.

Each step receives the previous step's success value and may return a
new `Success` (continuing the pipeline) or a `Failure` (stopping it).
The first failure is returned verbatim — later steps are not invoked.

### Type Parameters

#### TInput

`TInput`

#### T1

`T1`

#### T2

`T2`

#### T3

`T3`

#### E

`E`

### Parameters

#### input

`TInput`

Initial value piped into `fn1`.

#### fn1

(`input`) =&gt; `Result`\<`T1`, `E`\>

#### fn2

(`input`) =&gt; `Result`\<`T2`, `E`\>

#### fn3

(`input`) =&gt; `Result`\<`T3`, `E`\>

### Returns

`Result`\<`T3`, `E`\>

Final `Result` from the last step that ran.

### Example

```ts
railway(
  rawInput,
  parse,        // (raw) => Result<Parsed, ValidationError>
  normalize,    // (p)   => Result<Parsed, ValidationError>
  persist,      // (p)   => Result<Saved,  DatabaseError>
);
```

## Call Signature

> **railway**\<`TInput`, `T1`, `T2`, `T3`, `T4`, `E`\>(`input`, `fn1`, `fn2`, `fn3`, `fn4`): `Result`\<`T4`, `E`\>

Defined in: [packages/helpers/src/helpers.ts:298](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L298)

Compose up to five `Result`-returning steps over an input value,
short-circuiting on the first Failure.

Each step receives the previous step's success value and may return a
new `Success` (continuing the pipeline) or a `Failure` (stopping it).
The first failure is returned verbatim — later steps are not invoked.

### Type Parameters

#### TInput

`TInput`

#### T1

`T1`

#### T2

`T2`

#### T3

`T3`

#### T4

`T4`

#### E

`E`

### Parameters

#### input

`TInput`

Initial value piped into `fn1`.

#### fn1

(`input`) =&gt; `Result`\<`T1`, `E`\>

#### fn2

(`input`) =&gt; `Result`\<`T2`, `E`\>

#### fn3

(`input`) =&gt; `Result`\<`T3`, `E`\>

#### fn4

(`input`) =&gt; `Result`\<`T4`, `E`\>

### Returns

`Result`\<`T4`, `E`\>

Final `Result` from the last step that ran.

### Example

```ts
railway(
  rawInput,
  parse,        // (raw) => Result<Parsed, ValidationError>
  normalize,    // (p)   => Result<Parsed, ValidationError>
  persist,      // (p)   => Result<Saved,  DatabaseError>
);
```

## Call Signature

> **railway**\<`TInput`, `T1`, `T2`, `T3`, `T4`, `T5`, `E`\>(`input`, `fn1`, `fn2`, `fn3`, `fn4`, `fn5`): `Result`\<`T5`, `E`\>

Defined in: [packages/helpers/src/helpers.ts:305](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L305)

Compose up to five `Result`-returning steps over an input value,
short-circuiting on the first Failure.

Each step receives the previous step's success value and may return a
new `Success` (continuing the pipeline) or a `Failure` (stopping it).
The first failure is returned verbatim — later steps are not invoked.

### Type Parameters

#### TInput

`TInput`

#### T1

`T1`

#### T2

`T2`

#### T3

`T3`

#### T4

`T4`

#### T5

`T5`

#### E

`E`

### Parameters

#### input

`TInput`

Initial value piped into `fn1`.

#### fn1

(`input`) =&gt; `Result`\<`T1`, `E`\>

#### fn2

(`input`) =&gt; `Result`\<`T2`, `E`\>

#### fn3

(`input`) =&gt; `Result`\<`T3`, `E`\>

#### fn4

(`input`) =&gt; `Result`\<`T4`, `E`\>

#### fn5

(`input`) =&gt; `Result`\<`T5`, `E`\>

### Returns

`Result`\<`T5`, `E`\>

Final `Result` from the last step that ran.

### Example

```ts
railway(
  rawInput,
  parse,        // (raw) => Result<Parsed, ValidationError>
  normalize,    // (p)   => Result<Parsed, ValidationError>
  persist,      // (p)   => Result<Saved,  DatabaseError>
);
```
