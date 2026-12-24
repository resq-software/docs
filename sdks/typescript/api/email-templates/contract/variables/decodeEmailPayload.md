# Variable: decodeEmailPayload

> `const` **decodeEmailPayload**: (`input`) =&gt; EmailDelivery & \{ readonly name: "otp"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly code: string; readonly firstName?: string \| undefined; readonly expiresInMinutes?: number \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "welcome"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly firstName: string; readonly verifyUrl?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "password-reset"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly resetUrl: string; readonly firstName?: string \| undefined; readonly expiresInMinutes?: number \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "notification"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly title: string; readonly body: string; readonly severity?: "info" \| ... 3 more ... \| undefined; readonly actionUrl?: string \| undefined; readonly actionLabel?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "incident-alert"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly severity: "info" \| "warning" \| "critical"; ... 5 more ...; readonly detectedAt?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "password-changed"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly firstName?: string \| undefined; readonly changedAt?: string \| undefined; readonly secureAccountUrl?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "new-device-login"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly firstName?: string \| undefined; readonly location?: string \| undefined; readonly secureAccountUrl?: string \| undefined; readonly device?: string \| undefined; readonly ipAddress?: string \| undef... \| EmailDelivery & \{ readonly name: "mission-approval"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly title: string; readonly missionId: string; ... 4 more ...; readonly requestedBy?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "org-invitation"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly orgName: string; readonly acceptUrl: string; readonly inviterName?: string \| undefined; readonly orgRole?: string \| undefined; readonly expiresInDays?: number \| undefined; \}; \} = `resqMailer.decode`

Defined in: [packages/email-templates/src/contract.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/contract.ts#L60)

Validate an untrusted `{ name, to, data }` payload at the system boundary.

Validate an untrusted payload against the contract union and return the
narrowed [Payload](../../mailer/interfaces/Mailer#payload).

## Parameters

### input

`unknown`

Untrusted `{ name, to, data }` value from the boundary.

## Returns

EmailDelivery & \{ readonly name: "otp"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly code: string; readonly firstName?: string \| undefined; readonly expiresInMinutes?: number \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "welcome"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly firstName: string; readonly verifyUrl?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "password-reset"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly resetUrl: string; readonly firstName?: string \| undefined; readonly expiresInMinutes?: number \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "notification"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly title: string; readonly body: string; readonly severity?: "info" \| ... 3 more ... \| undefined; readonly actionUrl?: string \| undefined; readonly actionLabel?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "incident-alert"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly severity: "info" \| "warning" \| "critical"; ... 5 more ...; readonly detectedAt?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "password-changed"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly firstName?: string \| undefined; readonly changedAt?: string \| undefined; readonly secureAccountUrl?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "new-device-login"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly firstName?: string \| undefined; readonly location?: string \| undefined; readonly secureAccountUrl?: string \| undefined; readonly device?: string \| undefined; readonly ipAddress?: string \| undef... \| EmailDelivery & \{ readonly name: "mission-approval"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly title: string; readonly missionId: string; ... 4 more ...; readonly requestedBy?: string \| undefined; \}; \} \| EmailDelivery & \{ readonly name: "org-invitation"; readonly to: string & Brand\<"EmailAddress"\>; readonly data: \{ readonly orgName: string; readonly acceptUrl: string; readonly inviterName?: string \| undefined; readonly orgRole?: string \| undefined; readonly expiresInDays?: number \| undefined; \}; \}

The validated, branded payload.

## Throws

If `input` matches no template variant — bad
  `name`, a malformed/header-injecting `to`, missing marketing
  `unsubscribeUrl`, or `data` failing its schema.

## Param

**input**

Untrusted value to validate against the built-in contract.

## Returns

The validated, branded [EmailPayload](./EmailPayload).

## Throws

If `input` matches no built-in template variant —
  unknown `name`, malformed/header-injecting `to`, missing marketing
  `unsubscribeUrl`, or `data` failing its schema.
