# Function: pickShellRoles()

> **pickShellRoles**(`colors`): [`EmailShellColors`](../interfaces/EmailShellColors)

Defined in: [packages/email-templates/src/emails/theme.tsx:173](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/theme.tsx#L173)

Project a full theme color map down to the six stable email shell roles.

## Parameters

### colors

[`EmailShellColors`](../interfaces/EmailShellColors) \| `Record`\<`string`, `string`\>

A resolved light or dark color map.

## Returns

[`EmailShellColors`](../interfaces/EmailShellColors)

A new shell-role object without mutating `colors`.
