# Variable: CONSENT\_STORAGE\_KEY

> `const` **CONSENT\_STORAGE\_KEY**: `"resq-analytics-consent"` = `"resq-analytics-consent"`

Defined in: [consent.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/consent.ts#L47)

`localStorage` key holding the visitor's decision. Shared by every site that
uses this package, so a site that stores the choice itself should use the
same key and values (`"granted"` / `"denied"`).
