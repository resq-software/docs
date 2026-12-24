# Function: stateToCommand()

> **stateToCommand**(`state`, `scale`): [`TeleopVector`](../../../components/teleop-pad/teleop-pad/interfaces/TeleopVector)

Defined in: [packages/ui/src/adapters/vda5050.ts:202](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/vda5050.ts#L202)

`State.velocity` → a normalized [TeleopVector](../../../components/teleop-pad/teleop-pad/interfaces/TeleopVector), for showing what the
vehicle is actually doing next to what was commanded.

## Parameters

### state

`Readonly`\<[`Vda5050State`](../interfaces/Vda5050State)\>

### scale

`Readonly`\<\{ `angular`: `number`; `linear`: `number`; \}\>

## Returns

[`TeleopVector`](../../../components/teleop-pad/teleop-pad/interfaces/TeleopVector)

## Example

```tsx
<TeleopPad value={stateToCommand(state, { angular: 1.5, linear: 2 })} disabled />
```
