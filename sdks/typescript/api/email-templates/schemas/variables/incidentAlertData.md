# Variable: incidentAlertData

> `const` **incidentAlertData**: `Struct`\<\{ `dashboardUrl`: `String`; `detectedAt`: `optional`\<`String`\>; `incidentId`: `NonEmptyString`; `location`: `optional`\<`String`\>; `severity`: `Literals`\<readonly \[`"info"`, `"warning"`, `"critical"`\]\>; `summary`: `NonEmptyString`; `title`: `NonEmptyString`; \}\>

Defined in: [packages/email-templates/src/schemas.ts:134](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/schemas.ts#L134)

`data` schema for the incident / dispatch alert email.
