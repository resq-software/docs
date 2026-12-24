# Function: CommandButton()

> **CommandButton**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/command-button/command-button.tsx:195](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/command-button/command-button.tsx#L195)

A command control whose appearance follows the vehicle, not the click.

## Parameters

### \_\_namedParameters

`Readonly`\<[`CommandButtonProps`](../interfaces/CommandButtonProps)\>

## Returns

`Element`

## Example

```tsx
<CommandButton
  command="Disarm"
  confirm
  holdMs={1200}
  onClick={sendDisarm}
  state={disarmState}
/>
```
