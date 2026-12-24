# Function: ContactScope()

> **ContactScope**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/contact-scope/contact-scope.tsx:265](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/contact-scope/contact-scope.tsx#L265)

Relative-bearing contact scope for AIS or radar tracks.

## Parameters

### \_\_namedParameters

`Readonly`\<[`ContactScopeProps`](../interfaces/ContactScopeProps)\>

## Returns

`Element`

## Example

```tsx
<ContactScope
  contacts={[{ bearing: 45, cpa: 0.3, id: "CONTACT-A", range: 1.2, tcpa: 8 }]}
  heading={310}
  className="size-64"
/>
```
