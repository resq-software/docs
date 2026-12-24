# Variable: RETIRED\_RULE\_IDS

> `const` **RETIRED\_RULE\_IDS**: readonly `string`[] = `[]`

Defined in: [threats/rules/index.ts:190](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/rules/index.ts#L190)

Rule IDs that once shipped and have since been withdrawn.

A rule ID is public API: consumers pin them in `excludeRuleIds` to suppress a finding
they have accepted. Reusing a retired ID silently re-points that suppression at an
unrelated rule, which is worse than the original finding because nobody is looking.
Add the ID here when a rule is withdrawn; never remove an entry.

Enforced from the test suite rather than from [assertRuleCatalogIsValid](../functions/assertRuleCatalogIsValid): that
runs at module load in every consumer process, and its checks are fatal because they
are runtime-correctness failures. This one is release hygiene.
