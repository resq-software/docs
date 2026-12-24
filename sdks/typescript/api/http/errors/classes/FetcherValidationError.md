# Class: FetcherValidationError

Defined in: [packages/http/src/errors.ts:460](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L460)

Thrown when a response payload fails Effect Schema validation.

Contains both the schema's reported `problems` description and the
raw `responseData` that was rejected, so callers can log a
structured diagnostic without a second decode pass.

## Extends

- `Error`

## Constructors

### Constructor

> **new FetcherValidationError**(`message`, `url`, `problems`, `responseData`, `attempt?`, `metadata?`): `FetcherValidationError`

Defined in: [packages/http/src/errors.ts:489](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L489)

#### Parameters

##### message

`string`

##### url

`string`

##### problems

`string`

##### responseData

`unknown`

##### attempt?

`number`

##### metadata?

[`FetcherValidationErrorMetadata`](../interfaces/FetcherValidationErrorMetadata)

#### Returns

`FetcherValidationError`

#### Overrides

`Error.constructor`

## Properties

### \_tag

> `readonly` **\_tag**: `"FetcherValidationError"`

Defined in: [packages/http/src/errors.ts:461](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L461)

***

### \[toStringTag\]

> `readonly` **\[toStringTag\]**: `"FetcherValidationError"` = `"FetcherValidationError"`

Defined in: [packages/http/src/errors.ts:463](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L463)

***

### ~effect/ErrorReporter/attributes?

> `readonly` `optional` **~effect/ErrorReporter/attributes?**: `ReadonlyRecord`\<`string`, `unknown`\>

Defined in: node\_modules/effect/dist/ErrorReporter.d.ts:285

Attach extra key/value metadata to this error.

#### Stability

unstable

#### Since

4.0.0

#### Inherited from

`Error.~effect/ErrorReporter/attributes`

***

### ~effect/ErrorReporter/ignore?

> `readonly` `optional` **~effect/ErrorReporter/ignore?**: `boolean`

Defined in: node\_modules/effect/dist/ErrorReporter.d.ts:271

Suppress reports for this error.

#### Stability

unstable

#### Since

4.0.0

#### Inherited from

`Error.~effect/ErrorReporter/ignore`

***

### ~effect/ErrorReporter/severity?

> `readonly` `optional` **~effect/ErrorReporter/severity?**: `Severity`

Defined in: node\_modules/effect/dist/ErrorReporter.d.ts:278

Override the severity level for this error.

#### Stability

unstable

#### Since

4.0.0

#### Inherited from

`Error.~effect/ErrorReporter/severity`

***

### ~effect/Runtime/errorExitCode?

> `readonly` `optional` **~effect/Runtime/errorExitCode?**: `number`

Defined in: node\_modules/effect/dist/Runtime.d.ts:247

#### Inherited from

`Error.~effect/Runtime/errorExitCode`

***

### ~effect/Runtime/errorReported?

> `readonly` `optional` **~effect/Runtime/errorReported?**: `boolean`

Defined in: node\_modules/effect/dist/Runtime.d.ts:248

#### Inherited from

`Error.~effect/Runtime/errorReported`

***

### attempt?

> `readonly` `optional` **attempt?**: `number`

Defined in: [packages/http/src/errors.ts:494](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L494)

Retry attempt number (1-indexed) at which the
  failure occurred. Useful for distinguishing transient parse
  failures from persistent ones.

***

### cause?

> `optional` **cause?**: `unknown`

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

#### Inherited from

`Error.cause`

***

### issues

> `readonly` **issues**: readonly [`ValidationIssue`](../../validation-issues/interfaces/ValidationIssue)[]

Defined in: [packages/http/src/errors.ts:480](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L480)

What the schema rejected, as a list that is safe to log: each issue's
`path`, `code` (a closed set), `expected` (from the schema) and a fixed
`summary`, with no input value, no custom filter message and `"[key]"` for
any key the schema does not declare. At most 64 issues, in the schema's
order. With the default `validation: { errors: "first" }` it holds what
Effect reports for the first problem: usually one issue, one per member when
no member of a union accepts the value. With `"all"`, every issue up to the
limits. Empty when the schema threw instead of reporting (then `problems`
holds what it threw) and on an error built without issues. Issues passed to
the constructor are held to the same bounds: copied with only these four
fields, an unknown `code` dropped, `summary` replaced by the code's fixed
sentence, `expected` capped at 200 characters, at most 64 path segments and
64 issues. Frozen.

***

### issuesTruncated

> `readonly` **issuesTruncated**: `boolean`

Defined in: [packages/http/src/errors.ts:487](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L487)

Whether [issues](#issues) stopped at a limit (64 issues, 32 issue-tree nodes
deep, 8,192 nodes, 64 path segments) and left part of the schema's report
out. Also `true` for an error built with issues the constructor had to cut
or drop (more than 64, a longer path, an entry that is not an issue).

***

### kind

> `readonly` **kind**: `"validation"`

Defined in: [packages/http/src/errors.ts:462](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L462)

Always `validation`, so code that handles both error classes
  can switch on `kind` alone.

***

### message

> **message**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1075

#### Inherited from

`Error.message`

***

### name

> **name**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1074

#### Inherited from

`Error.name`

***

### problems

> `readonly` **problems**: `string`

Defined in: [packages/http/src/errors.ts:492](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L492)

Effect's own text for the failure. It can quote keys from
  the body and custom filter messages, so log `issues` instead. Capped at
  8 KiB with `validation: { errors: "all" }`.

***

### responseData

> `readonly` **responseData**: `unknown`

Defined in: [packages/http/src/errors.ts:493](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L493)

The raw value that failed validation.

***

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

`Error.stack`

***

### traceId?

> `readonly` `optional` **traceId?**: `string`

Defined in: [packages/http/src/errors.ts:464](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L464)

***

### url

> `readonly` **url**: `string`

Defined in: [packages/http/src/errors.ts:491](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L491)

The request URL.

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

Defined in: node\_modules/@types/node/globals.d.ts:67

The `Error.stackTraceLimit` property specifies the number of stack frames
collected by a stack trace (whether generated by `new Error().stack` or
`Error.captureStackTrace(obj)`).

The default value is `10` but may be set to any valid JavaScript number. Changes
will affect any stack trace captured _after_ the value has been changed.

If set to a non-number value, or set to a negative number, stack traces will
not capture any frames.

#### Inherited from

`Error.stackTraceLimit`

## Methods

### getProblemsString()

> **getProblemsString**(): `string`

Defined in: [packages/http/src/errors.ts:526](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L526)

Return the schema's raw problem description, for callers that want the parse
errors without the surrounding [toString](#tostring) formatting.

#### Returns

`string`

The schema parse-error messages captured at construction.

***

### toSafeJSON()

> **toSafeJSON**(): [`FetcherValidationErrorSafeJSON`](../interfaces/FetcherValidationErrorSafeJSON) & `Required`\<`Pick`\<[`FetcherValidationErrorSafeJSON`](../interfaces/FetcherValidationErrorSafeJSON), `"issues"` \| `"issuesTruncated"`\>\>

Defined in: [packages/http/src/errors.ts:539](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L539)

The failure as a plain object for logging, without the decoded body
(`responseData`) or the schema's problem text (`problems`), either of which
can quote response data. The message is the fixed phrase the fetcher uses;
[issues](#issues) and [issuesTruncated](#issuestruncated) say what the schema rejected.
Under `future.bodyFreeMessages`, `JSON.stringify(error)` gives this object.

#### Returns

[`FetcherValidationErrorSafeJSON`](../interfaces/FetcherValidationErrorSafeJSON) & `Required`\<`Pick`\<[`FetcherValidationErrorSafeJSON`](../interfaces/FetcherValidationErrorSafeJSON), `"issues"` \| `"issuesTruncated"`\>\>

A new object on each call; fields the error does not have are left out.

***

### toString()

> **toString**(): `string`

Defined in: [packages/http/src/errors.ts:514](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L514)

Render a single-line diagnostic including the URL and, when known, the retry
attempt and trace ID — suited for log lines where a full stack trace is noise.

#### Returns

`string`

***

### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Defined in: node\_modules/@types/node/globals.d.ts:51

Creates a `.stack` property on `targetObject`, which when accessed returns
a string representing the location in the code at which
`Error.captureStackTrace()` was called.

```js
const myObject = {};
Error.captureStackTrace(myObject);
myObject.stack;  // Similar to `new Error().stack`
```

The first line of the trace will be prefixed with
`${myObject.name}: ${myObject.message}`.

The optional `constructorOpt` argument accepts a function. If given, all frames
above `constructorOpt`, including `constructorOpt`, will be omitted from the
generated stack trace.

The `constructorOpt` argument is useful for hiding implementation
details of error generation from the user. For instance:

```js
function a() {
  b();
}

function b() {
  c();
}

function c() {
  // Create an error without stack trace to avoid calculating the stack trace twice.
  const { stackTraceLimit } = Error;
  Error.stackTraceLimit = 0;
  const error = new Error();
  Error.stackTraceLimit = stackTraceLimit;

  // Capture the stack trace above function b
  Error.captureStackTrace(error, b); // Neither function c, nor b is included in the stack trace
  throw error;
}

a();
```

#### Parameters

##### targetObject

`object`

##### constructorOpt?

`Function`

#### Returns

`void`

#### Inherited from

`Error.captureStackTrace`

***

### prepareStackTrace()

> `static` **prepareStackTrace**(`err`, `stackTraces`): `any`

Defined in: node\_modules/@types/node/globals.d.ts:55

#### Parameters

##### err

`Error`

##### stackTraces

`CallSite`[]

#### Returns

`any`

#### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

`Error.prepareStackTrace`
