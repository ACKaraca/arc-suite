# Shared CI workflows

The suite workflows provide the pull-request gate, nightly validation, canonical agent-rules
comparison and relative Markdown link check used by Arc repositories.

## Workflows

| Workflow | Purpose |
|---|---|
| `.github/workflows/ci.yml` | Runs `cargo xtask ci` with a 15-minute limit and caches Cargo data and the workspace build output, including the reference shell application. |
| `.github/workflows/nightly.yml` | Runs `cargo xtask nightly` for corpus round trips, fuzzing, golden models, benchmarks and cross-repository conformance. |
| `.github/workflows/agent-rules.yml` | Compares the root `AGENTS.md` suite-rules block with the canonical text at `canonical-ref` (default `main`) and its history. The suite's own caller passes the commit under test, so a change to both rules files passes in its pull request. |
| `.github/workflows/documentation.yml` | Fails when a relative Markdown link or local HTML `href`/`src` target does not resolve. |
| `.github/workflows/arc-suite.yml` | Runs the documentation and agent-rules checks for changes to `arc-suite`; it does not build Rust code. |

The workflows grant only `contents: read`. They do not receive release credentials, sign artifacts or
publish packages. Release and signing jobs remain separate and must use a version tag, not a branch.

## Calling a workflow

Callers pin reusable workflows to a released, exact `arc-suite` version tag. Replace
`<suite-workflow-tag>` with a tag that exists; this repository has no workflow-release tags yet.

```yaml
jobs:
  ci:
    uses: ACKaraca/arc-suite/.github/workflows/ci.yml@<suite-workflow-tag>
    with:
      workspace-root: .

  agent-rules:
    uses: ACKaraca/arc-suite/.github/workflows/agent-rules.yml@<suite-workflow-tag>

  documentation:
    uses: ACKaraca/arc-suite/.github/workflows/documentation.yml@<suite-workflow-tag>
```

`workspace-root` is the directory containing the Cargo workspace. It must include the reference
shell application at `apps/reference-shell/`. A caller schedules the nightly reusable workflow in
its own repository:

```yaml
on:
  schedule:
    - cron: "17 2 * * *"

jobs:
  nightly:
    uses: ACKaraca/arc-suite/.github/workflows/nightly.yml@<suite-workflow-tag>
    with:
      workspace-root: .
```

The suite's own `arc-suite.yml` calls the documentation workflows from the same commit because this
repository has no Cargo workspace. Other repositories use the released-tag form above. Do not call
release or signing workflows by branch; none are exposed by this shared CI set.

## Repository protection

`.github/CODEOWNERS` assigns the shared workflow paths and this guide to the suite maintainer. The
repository settings must separately protect `main`, require a code-owner approval for changes to
these paths, and require the appropriate CI checks. A CODEOWNERS entry does not enable branch
protection by itself.

## Prerequisites and validation

The Rust workflows depend on the suite baseline in `arc-core`: its pinned toolchain, reference shell
application and `cargo xtask ci` / `cargo xtask nightly` tasks. The `ci` task owns formatting,
clippy, nextest, layer checks, cargo deny, cargo audit, documentation build and link validation. The
nightly task owns corpus round trips, fuzzing, golden models, benchmarks and cross-repository
conformance. Until those tasks and the reference shell exist, the Rust jobs and their 15-minute
target cannot be verified in this documentation-only repository.

Use the documentation and agent-rules workflows in `arc-suite`; run the Rust workflows in a caller
that has the baseline tooling. Keep all workflow and caller permissions read-only unless a separate
reviewed task requires otherwise.
