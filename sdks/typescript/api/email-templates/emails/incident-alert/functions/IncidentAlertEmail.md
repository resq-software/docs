# Function: IncidentAlertEmail()

> **IncidentAlertEmail**(`__namedParameters`): `Element`

Defined in: [packages/email-templates/src/emails/incident-alert.tsx:38](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/incident-alert.tsx#L38)

Incident / dispatch alert for ResQ Systems disaster-response operators.

## Parameters

### \_\_namedParameters

#### dashboardUrl

`string`

#### detectedAt?

`string`

#### incidentId

`string`

#### location?

`string`

#### severity

`"info"` \| `"warning"` \| `"critical"` = `"warning"`

#### summary

`string`

#### title

`string`

## Returns

`Element`
