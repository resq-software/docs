# Function: containsCommandInjection()

> **containsCommandInjection**(`input`): [`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Defined in: [validators.ts:205](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L205)

Detect shell command-injection patterns — command substitution, chained commands,
pipes into an interpreter.

**Off by default in [detectThreatPatterns](./detectThreatPatterns)**, because these patterns fire on
ordinary prose. Enable only when the value reaches a child process, and prefer
spawning with an argv array and `shell: false`, which makes the category moot.

## Parameters

### input

`string`

String to scan. Truncated at 100 000 characters.

## Returns

[`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Empty array, or one finding of type `"command_injection"`.
