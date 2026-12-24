# Variable: OPTION\_NAMES

> `const` **OPTION\_NAMES**: readonly (keyof [`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`unknown`\>)[]

Defined in: [packages/http/src/options.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L40)

**`Internal`**

Every option's name. `satisfies` fails the type check when an option is added
to [FetcherOptions](../../types/interfaces/FetcherOptions) and not here, so [readOnce](../functions/readOnce) cannot miss one.
