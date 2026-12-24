# Function: formatRelativeTime()

> **formatRelativeTime**(`date`): `string`

Defined in: [packages/helpers/src/formatting/date.ts:183](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/date.ts#L183)

Formats a relative time string (e.g. "2 days ago").

Reads the current clock (`new Date()`), so the result is **non-deterministic**
and depends on when it is called. Only past instants are described: a `date`
in the future yields a negative delta that falls through every branch and
returns `"Just now"`. An unparseable date returns `"Invalid date"`, matching
[formatDate](./formatDate). Granularity tops out at days (no weeks/months/years).

## Parameters

### date

`string` \| `Date`

The date to compare against now (ISO string or `Date`).

## Returns

`string`

The relative time string — one of `"Just now"`, `"N minute(s) ago"`,
  `"N hour(s) ago"`, `"N day(s) ago"`, or `"Invalid date"`.
