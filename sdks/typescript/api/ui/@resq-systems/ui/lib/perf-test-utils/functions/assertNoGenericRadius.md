# Function: assertNoGenericRadius()

> **assertNoGenericRadius**(`source`, `file`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:173](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L173)

Throw when `source` uses a generic Tailwind radius utility
(`rounded-xl`, `rounded-2xl`, `rounded-3xl`). The design system
pins radii to specific pixel values per `STYLE_GUIDE.md`; the
generic utilities sneak through Tailwind's defaults and break
visual consistency.

## Parameters

### source

`string`

### file

`string`

## Returns

`void`

## Throws

When `source` uses `rounded-xl`/`rounded-2xl`/`rounded-3xl`.
