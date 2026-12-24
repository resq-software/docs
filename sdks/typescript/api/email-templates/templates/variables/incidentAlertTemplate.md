# Variable: incidentAlertTemplate

> `const` **incidentAlertTemplate**: [`EmailTemplateDef`](../../mailer/interfaces/EmailTemplateDef)\<`"incident-alert"`, `Struct`\<\{ `dashboardUrl`: `String`; `detectedAt`: `optional`\<`String`\>; `incidentId`: `NonEmptyString`; `location`: `optional`\<`String`\>; `severity`: `Literals`\<readonly \[`"info"`, `"warning"`, `"critical"`\]\>; `summary`: `NonEmptyString`; `title`: `NonEmptyString`; \}\>\>

Defined in: [packages/email-templates/src/templates.tsx:81](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/templates.tsx#L81)

Incident / dispatch alert template.
