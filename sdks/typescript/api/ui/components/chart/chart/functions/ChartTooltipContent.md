# Function: ChartTooltipContent()

> **ChartTooltipContent**(`__namedParameters`): `Element` \| `null`

Defined in: [packages/ui/src/components/chart/chart.tsx:217](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/chart/chart.tsx#L217)

Themed tooltip surface that resolves labels and colors from the chart `config`.

Renders nothing (returns `null`) while the tooltip is inactive or its `payload`
is empty, so it is safe to mount unconditionally as a Recharts tooltip content
component.

## Parameters

### \_\_namedParameters

`ClassAttributes`\<`HTMLDivElement`\> & `HTMLAttributes`\<`HTMLDivElement`\> & `Partial`\<`TooltipContentProps`\> & `object`

## Returns

`Element` \| `null`

## Throws

If rendered outside a [ChartContainer](./ChartContainer) — it reads the
chart config from context via `useChart`.
