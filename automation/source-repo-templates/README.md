# Source repo doc-generation templates

Each ResQ source repo (`npm`, `dotnet-sdk`, `pypi`, `programs`, `vcpkg`, `viz`)
runs its own native API-doc generator and opens a PR against this docs repo
with the rendered MDX. This folder holds the canonical workflow YAML for
each language so the pattern stays uniform across the org.

These templates cover per-language SDK reference docs (TypeDoc, DocFX,
etc.).

## Pattern

```
source repo (e.g. resq-software/npm)
  └─ .github/workflows/api-docs.yml   <- copy from here
       │
       │ after a release or manual dispatch
       ▼
  1. checkout source
  2. run native doc tool (TypeDoc / DocFX / mkdocstrings / ...)
  3. checkout resq-software/docs into ./docs-checkout
  4. rsync generated MDX into ./docs-checkout/sdks/<lang>/api/
  5. peter-evans/create-pull-request opens a PR in resq-software/docs
       │
       ▼
  human reviews + merges PR; Mintlify rebuilds.
```

## Required org secret

All copied workflows reference `secrets.DOCS_REPO_PR_TOKEN`. Set this
once as an org-level GitHub secret with selected-repo visibility,
scoped to a fine-grained PAT or GitHub App with write access to
`resq-software/docs` only.

The credential must be owned by the org's machine user account
[`resq-sw`](https://github.com/resq-sw), not by an individual
contributor. PRs opened by these workflows will appear as authored by
`resq-sw`, which is the expected label.

Generate the PAT while logged in as `resq-sw`, then run (as an org
owner):

Run from a shell where `gh` is authed as a `resq-software` org owner.
The pattern below pipes the token via stdin so it never appears in
shell history or argument lists:

```sh
read -rs -p "Paste resq-sw PAT (input hidden): " TOKEN; echo
printf '%s' "$TOKEN" | gh secret set DOCS_REPO_PR_TOKEN \
  --org resq-software \
  --visibility selected \
  --repos "crates,npm,dotnet-sdk,pypi,programs,vcpkg,viz,docs" \
  --body -
unset TOKEN
```

## Per-language tooling

| Source repo                | Lang   | Tool                     | Template file                |
| -------------------------- | ------ | ------------------------ | ---------------------------- |
| `resq-software/npm`        | TS     | TypeDoc + markdown plug. | `api-docs.typescript.yml`    |
| `resq-software/dotnet-sdk` | C#     | DefaultDocumentation     | `api-docs.dotnet.yml`        |
| `resq-software/pypi`       | Python | pydoc-markdown           | `api-docs.python.yml`        |
| `resq-software/crates`     | Rust   | cargo-doc-md             | `api-docs.rust.yml`          |
| `resq-software/vcpkg`      | C++    | Doxygen + moxygen        | `api-docs.cpp.yml`           |
| `resq-software/programs`   | Rust   | rustdoc + cargo-readme   | _TODO_                       |
| `resq-software/viz`        | C#/web | DefaultDocumentation     | _TODO_                       |

## Syncing changes

Templates here are the canonical version. After editing, push the
update to each source repo with the helper script:

```sh
automation/sync-templates.sh             # all 5
automation/sync-templates.sh --dry-run   # preview diffs
automation/sync-templates.sh python      # one language only
automation/sync-templates.sh --auto-merge  # open PRs with --auto
```

The script clones each target repo shallowly, copies the matching
`api-docs.<lang>.yml`, opens a sync PR on `sync/api-docs-template`,
and reports up-to-date when the workflow already matches.

## Adding a new template

1. Drop the workflow YAML in this folder named `api-docs.<lang>.yml`.
2. Pin every action to a full commit SHA with a `# vX.Y.Z` trailing
   comment. Match the versions that the **target** repo pins.
3. Use minimal `permissions:` (read at the workflow level, escalate
   per job only when needed).
4. Output goes to `sdks/<lang>/api/` in the docs repo. Keep that path
   stable; it is referenced by `docs.json` navigation.
5. Update the table above with the template filename.

## Release triggers

GitHub starts no workflow runs for events made with `GITHUB_TOKEN`. A tag
that a release workflow pushes with that token never fires a `push: tags`
trigger, whatever the pattern.

`resq-software/npm` is a bun monorepo released with Changesets. Its tags look
like `@resq-systems/ui@0.43.1` (no `v`), and `GITHUB_TOKEN` creates them. The
TypeScript template therefore runs on `workflow_run`, after `Release`
completes, and its `gate` job stops unless the commit has a
`@resq-systems/*` tag. Each package is read at its own release tag.

The other templates use `push: tags`. Match the repo's real tag names:

| Source repo | Tag form |
| ----------- | -------- |
| `dotnet-sdk` | `v0.6.0` |
| `crates` | `resq-cli-v0.5.7` |
| `pypi` | `v1.3.4` and `resq-dsa@v0.1.0` |
| `vcpkg` | `resq-common@v0.1.0` |

The `pypi` release workflow creates its tags with `GITHUB_TOKEN`, so its tag
trigger does not fire. Run its `api-docs` workflow by hand after each release.

## Wording overrides

The Rust, .NET, C++, and TypeScript templates adjust the wording of some
source comments for the docs site. Edit the rules in the
template, not the generated pages: the next run replaces the pages. Remove a
rule once the source text is fixed.

## Navigation

Each workflow writes `sdks/<lang>/api/_pages.json` and splices it into
`docs.json`. To rebuild the navigation locally, run
`python3 scripts/splice-sdk-nav.py`.

## Gotchas (learned the hard way)

1. **Keep TypeDoc out of the npm workspace.** That workspace overrides
   `typescript` to 7.x, which TypeDoc cannot load. The template installs
   TypeDoc 0.28, the markdown plugin 4.x, and TypeScript 6.0 in their own
   directory. Raise the three together.
2. **Verify captured length before storing the org secret.** Some
   shells (notably zsh with bracketed paste) can capture only the
   first character of a long PAT silently. Always
   `echo "${#TOKEN}"` before piping into `gh secret set`. A
   fine-grained PAT is 90+ chars; if you see anything below ~80,
   abort and re-paste, or set the value via the GitHub web UI.
3. **`persist-credentials: false` on the docs checkout.** Any step
   that uses `peter-evans/create-pull-request` with a `token:` will
   collide with `actions/checkout`'s extraheader, producing
   `remote: Duplicate header: "Authorization"`. Set
   `persist-credentials: false` on the checkout that targets the
   docs repo and let the PR action handle its own auth.
