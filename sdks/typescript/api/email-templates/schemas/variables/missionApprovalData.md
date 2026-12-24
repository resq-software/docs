# Variable: missionApprovalData

> `const` **missionApprovalData**: `Struct`\<\{ `approveUrl`: `String`; `expiresInMinutes`: `optional`\<`Number`\>; `missionId`: `NonEmptyString`; `requestedBy`: `optional`\<`String`\>; `severity`: `optional`\<`Literals`\<readonly \[`"info"`, `"warning"`, `"critical"`\]\>\>; `summary`: `optional`\<`String`\>; `title`: `NonEmptyString`; \}\>

Defined in: [packages/email-templates/src/schemas.ts:170](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/schemas.ts#L170)

`data` schema for the mission-approval sign-off request.
