# Variable: DEFAULT\_PAIRS

> `const` **DEFAULT\_PAIRS**: [`ContrastPair`](../interfaces/ContrastPair)[]

Defined in: [packages/ui/src/lib/contrast-audit.ts:575](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L575)

The full list of contrast pairs the design system commits to.
Every entry pairs a foreground token with a background surface and
encodes the WCAG-required ratio (4.5 : 1 for body text and small
UI text, 3 : 1 for non-text UI affordances).

Adding a new pair here automatically extends every theme's audit.
Keep entries grouped by category and sorted by surface for
readability.
