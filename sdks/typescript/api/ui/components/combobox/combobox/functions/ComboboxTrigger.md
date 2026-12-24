# Function: ComboboxTrigger()

> **ComboboxTrigger**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/combobox/combobox.tsx:297](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/combobox/combobox.tsx#L297)

Button that toggles the combobox popup open or closed.

`ComboboxInput` renders this with no children, leaving only a caret glyph —
so an unnamed button is the default case, not the exception. The fallback
label applies only when nothing else can name the button: pass children (a
`ComboboxValue`, say) or an explicit `aria-label` and that wins instead.

## Parameters

### \_\_namedParameters

`Readonly`\<`ComboboxPrimitive.Trigger.Props`\>

## Returns

`Element`
