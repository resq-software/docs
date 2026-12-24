# Function: MissionApprovalEmail()

> **MissionApprovalEmail**(`__namedParameters`): `Element`

Defined in: [packages/email-templates/src/emails/mission-approval.tsx:37](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/emails/mission-approval.tsx#L37)

Approver sign-off request for a ResQ Systems mission / plan execution.

## Parameters

### \_\_namedParameters

#### approveUrl

`string` = `"https://app.example.com/missions/approve"`

#### expiresInMinutes?

`number`

#### missionId

`string`

#### requestedBy?

`string`

#### severity?

`"info"` \| `"warning"` \| `"critical"`

#### summary?

`string`

#### title

`string`

## Returns

`Element`
