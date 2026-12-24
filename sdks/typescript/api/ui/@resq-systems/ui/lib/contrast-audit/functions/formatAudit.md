# Function: formatAudit()

> **formatAudit**(`audit`): `string`

Defined in: [packages/ui/src/lib/contrast-audit.ts:551](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/contrast-audit.ts#L551)

Render a [ThemeAudit](../interfaces/ThemeAudit) as a multi-line plain-text report
suitable for CLI output, CI logs, or vitest assertion messages.

## Parameters

### audit

[`ThemeAudit`](../interfaces/ThemeAudit)

## Returns

`string`

## Example

**output**

```
DARK MODE:
  PASS 12.45:1 (min 4.5) | foreground on background
  FAIL  3.20:1 (min 4.5) | muted-foreground on surface
```
