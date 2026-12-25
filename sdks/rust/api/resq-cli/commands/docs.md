**resq_cli > commands > docs**

# Module: commands::docs

## Contents

**Structs**

- [`DocsArgs`](#docsargs) - Arguments for the `docs` command.

**Functions**

- [`run`](#run) - Export the specs listed in the config file, and upload them if asked to.

---

## resq_cli::commands::docs::DocsArgs

*Struct*

Arguments for the `docs` command.

**Fields:**
- `config: Option<std::path::PathBuf>` - Config file that lists the specs [default: .resq/docs.toml at the top of the git repository]
- `export_only: bool` - Only export the specs, even when --publish is given
- `publish: bool` - Upload the exported specs to the GitHub repository in `publish_to`
- `dry_run: bool` - Show what would be run and uploaded, without doing it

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



## resq_cli::commands::docs::run

*Function*

Export the specs listed in the config file, and upload them if asked to.

# Errors
Returns an error if the config file is missing or invalid, or if an export
or an upload fails. Nothing is uploaded unless every export succeeded.

```rust
fn run(args: DocsArgs) -> anyhow::Result<()>
```



