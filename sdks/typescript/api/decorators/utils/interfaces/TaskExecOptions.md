# Interface: TaskExecOptions

Defined in: [\_utils.ts:305](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L305)

Options for [TaskExec](../classes/TaskExec).

## Properties

### unref?

> `readonly` `optional` **unref?**: `boolean`

Defined in: [\_utils.ts:310](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L310)

Don't keep the process alive just for these tasks: for housekeeping that is
pointless once nothing else is running. Defaults to `false`.
