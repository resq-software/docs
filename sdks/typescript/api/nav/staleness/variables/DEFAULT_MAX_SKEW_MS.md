# Variable: DEFAULT\_MAX\_SKEW\_MS

> `const` **DEFAULT\_MAX\_SKEW\_MS**: `60000` = `60_000`

Defined in: [staleness.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/staleness.ts#L48)

How far ahead of the local clock a timestamp may sit before it is disbelieved.

Some skew between a vehicle and a console is ordinary and should not raise a
false alarm. A reading claiming to be from next week is not early, it is
wrong — and left unbounded it would keep frozen data looking fresh forever,
which is the exact failure this module exists to prevent.
