# Variable: missionApprovalTemplate

> `const` **missionApprovalTemplate**: [`EmailTemplateDef`](../../mailer/interfaces/EmailTemplateDef)\<`"mission-approval"`, `Struct`\<\{ `approveUrl`: `String`; `expiresInMinutes`: `optional`\<`Number`\>; `missionId`: `NonEmptyString`; `requestedBy`: `optional`\<`String`\>; `severity`: `optional`\<`Literals`\<readonly \[`"info"`, `"warning"`, `"critical"`\]\>\>; `summary`: `optional`\<`String`\>; `title`: `NonEmptyString`; \}\>\>

Defined in: [packages/email-templates/src/templates.tsx:105](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/templates.tsx#L105)

Mission-approval sign-off request template.
