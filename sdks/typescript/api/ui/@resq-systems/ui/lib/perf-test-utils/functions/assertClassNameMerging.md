# Function: assertClassNameMerging()

> **assertClassNameMerging**(`source`, `file`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:1067](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L1067)

Throw when a component file uses `className` somewhere but never
calls `cn()` to merge incoming `className` with internal classes.
Components that hardcode `className` without merging silently
drop consumer overrides.

Exemptions: barrel files with no `className` usage, and wrappers
that pass `className` straight to a non-relative third-party
import (where the vendor handles merging).

## Parameters

### source

`string`

### file

`string`

## Returns

`void`

## Throws

When a component `file` uses `className` but never calls
  `cn()` and is not one of the exempt cases above.
