# Function: CalendarDayButton()

> **CalendarDayButton**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/calendar/calendar.tsx:224](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/calendar/calendar.tsx#L224)

Renders one day cell as a button, reflecting today/selected/range-edge states.

Moves DOM focus to its own button whenever react-day-picker marks the day as
`modifiers.focused`, keeping keyboard navigation in sync with the rendered
grid.

## Parameters

### \_\_namedParameters

`Readonly`\<`React.ComponentProps`\<*typeof* `DayButton`\> & `object`\>

## Returns

`Element`
