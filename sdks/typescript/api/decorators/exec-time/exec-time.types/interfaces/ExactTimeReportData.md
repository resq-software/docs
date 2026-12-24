# Interface: ExactTimeReportData

Defined in: [exec-time/exec-time.types.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/exec-time/exec-time.types.ts#L64)

Data structure containing execution time information.

A snapshot handed to a [ReportFunction](../type-aliases/ReportFunction) after one invocation. For an
async method the report is taken after the promise resolves, so [result](#result)
is the fulfilled value and [execTime](#exectime) spans until resolution.

## Example

```typescript
const reportData: ExactTimeReportData = {
  args: [42, 'test'],
  result: 'success',
  execTime: 150
};
```

## Properties

### args

> **args**: `unknown`[]

Defined in: [exec-time/exec-time.types.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/exec-time/exec-time.types.ts#L66)

The exact positional arguments the timed method was called with.

***

### execTime

> **execTime**: `number`

Defined in: [exec-time/exec-time.types.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/exec-time/exec-time.types.ts#L73)

Elapsed wall-clock time in **milliseconds** (`Date.now` deltas, integer ms
resolution), measured from just before the call to just after it settles.

***

### result

> **result**: `unknown`

Defined in: [exec-time/exec-time.types.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/exec-time/exec-time.types.ts#L68)

The method's return value — the resolved value for an async method.
