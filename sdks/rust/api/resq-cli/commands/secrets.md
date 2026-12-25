**resq_cli > commands > secrets**

# Module: commands::secrets

## Contents

**Structs**

- [`SecretsArgs`](#secretsargs) - CLI arguments for the secrets scanning command.

**Functions**

- [`run`](#run) - Run the secrets scan.

---

## resq_cli::commands::secrets::SecretsArgs

*Struct*

CLI arguments for the secrets scanning command.

**Fields:**
- `root: std::path::PathBuf` - Root directory to scan (defaults to project root)
- `git_only: bool` - Only scan git-tracked files
- `verbose: bool` - Report progress, and a redacted excerpt of each finding.
- `allowlist: Option<std::path::PathBuf>` - Path to allowlist file, one entry per line: `pattern` matches the line or
- `staged: bool` - Scan staged changes only (for pre-commit hook integration)
- `history: bool` - Also scan git history (every branch, tag and stash); a finding fails the scan
- `since: Option<String>` - Limit history to commits after a commit (up to HEAD) or, on every branch, tag and stash, after a date (e.g. "v1.0.0", "30 days ago")

**Trait Implementations:**

- **Args**
  - `fn group_id() -> Option<clap::Id>`
  - `fn augment_args<'b>(__clap_app: clap::Command) -> clap::Command`
  - `fn augment_args_for_update<'b>(__clap_app: clap::Command) -> clap::Command`
- **FromArgMatches**
  - `fn from_arg_matches(__clap_arg_matches: &clap::ArgMatches) -> ::std::result::Result<Self, clap::Error>`
  - `fn from_arg_matches_mut(__clap_arg_matches: & mut clap::ArgMatches) -> ::std::result::Result<Self, clap::Error>`
  - `fn update_from_arg_matches(self: & mut Self, __clap_arg_matches: &clap::ArgMatches) -> ::std::result::Result<(), clap::Error>`
  - `fn update_from_arg_matches_mut(self: & mut Self, __clap_arg_matches: & mut clap::ArgMatches) -> ::std::result::Result<(), clap::Error>`
- **Debug**
  - `fn fmt(self: &Self, f: & mut $crate::fmt::Formatter) -> $crate::fmt::Result`



## resq_cli::commands::secrets::run

*Function*

Run the secrets scan.

```rust
fn run(args: SecretsArgs) -> anyhow::Result<()>
```



