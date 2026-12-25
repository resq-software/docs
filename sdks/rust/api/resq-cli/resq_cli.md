**resq_cli**

# Module: resq_cli

## Contents

**Modules**

- [`commands`](#commands) - CLI command implementations.
- [`gitignore`](#gitignore) - Gitignore pattern utilities.
- [`utils`](#utils) - Shared utility functions.

---

## Module: commands

CLI command implementations.
CLI commands for the ResQ tool.

# Commands

- [`audit`] - Dependency + supply-chain audit
- [`commit`] - AI-powered commit message generation
- [`copyright`] - Check/update copyright headers
- [`dev`] - Repo development utilities
- [`docs`] - API spec export and upload, set up in `.resq/docs.toml`
- [`explore`] - TUI explorers (launchers)
- [`hooks`] - Canonical git-hook lifecycle
- [`pre_commit`] - Unified pre-commit checks
- [`secrets`] - Secret scanning
- [`version`] - Version + changeset management



## Module: gitignore

Gitignore pattern utilities.
Gitignore matching for the file-mutating commands (`copyright`, `secrets`).

Backed by the `ignore` crate's [`Gitignore`] matcher, which implements real
gitignore semantics — wildcards (`*.rs`), negations (`!keep`), anchoring
(`/build` vs `build`) and directory rules. The previous hand-rolled parser
dropped every wildcard and negation and matched bare names by substring, so
`copyright` would rewrite gitignored `generated/*.rs`, over-skip any path
merely *containing* an excluded name (e.g. `rebuild.rs` for `build`), and
ignore `!keep` re-includes entirely.



## Module: utils

Shared utility functions.



