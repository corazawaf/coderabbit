# AGENTS.md

Guidance for AI coding agents (Claude Code, and anything else reading `AGENTS.md`) working in
this repository. `CLAUDE.md` imports this file.

## What this repo is

A single deliverable: `.coderabbit.yaml` (~1200 lines), the CodeRabbit organization config for
the **corazawaf** GitHub org. There is no application code, no build, and no test suite. Every
change is an edit to that one YAML file.

Schema: `https://coderabbit.ai/integrations/schema.v2.json` (declared in the file's first line;
that URL 301-redirects — fetch `https://storage.googleapis.com/coderabbit_public_assets/schema.v2.json`).
Reference: https://docs.coderabbit.ai/configure-coderabbit/

## Validating a change

```bash
yamllint -d relaxed .coderabbit.yaml   # only line-length warnings are expected
uvx check-jsonschema --schemafile <schema.json> .coderabbit.yaml
```

`.github/workflows/validate-coderabbit.yml` runs both on every PR touching the config, and weekly
(the schema is fetched at run time, so upstream changes can invalidate a config that already
merged). yamllint is deliberately not `--strict`: line-length warnings must not fail, but a
duplicated key still exits 1.

Schema caps are enforced silently *at review time* — CodeRabbit truncates rather than erroring —
but every one is a `maxLength`/`maxItems` in the schema, so `check-jsonschema` does catch them:
`tone_instructions` ≤ 250 chars · `labeling_instructions[].instructions` ≤ 3000 ·
`path_instructions[].instructions` ≤ 20,000 · `custom_checks[].name` ≤ 50 ·
`custom_checks[].instructions` ≤ 10,000 · `custom_checks` ≤ 50 items ·
`linked_repositories` ≤ 20 items (this org's own CodeRabbit plan caps it at 5) ·
`linked_repositories[].instructions` ≤ 2000.

## Five repos, five different codebases

Unlike an org built around one artifact reviewed from several angles, corazawaf's five linked
repos are genuinely different kinds of code, and that's the main design constraint on the file:

- **`coraza`** — the WAF engine itself, Go. Implements the SecLang directive language, the
  phase/transaction pipeline, operators, actions, transformations, body processors, audit
  logging, and the public plugin API. It is compatible with OWASP CRS v4 but does **not** ship or
  maintain rule content itself.
- **`coraza-caddy`** — a Go Caddy server module wrapping `coraza`.
- **`libinjection-go`** — a Go port of the C libinjection library (SQLi/XSS detection), a
  dependency of `coraza`.
- **`libcoraza`** — a C library exposing `coraza`'s engine as a C API via CGO
  (`runtime/cgo.Handle`-based opaque handles), for nginx and other non-Go consumers, plus
  SWIG-generated Python and Java bindings.
- **`coraza.io`** — the bilingual (English/Spanish) Hugo documentation site, partly generated
  from `coraza`'s own source.

Path-scoped guidance is what keeps a CGO memory-safety review from being applied to Hugo content,
or a SecLang-parser review from being applied to a Caddy plugin — the same principle as before,
just around this different shape of org.

## Where review logic belongs

- **`reviews.path_instructions`** — per-file, glob-scoped. Use when the finding needs
  *line-level localization*. Seven entries, one per distinctive directory shape:
  `**/internal/seclang/**` (coraza's SecLang parser — only coraza has this directory),
  `**/experimental/plugins/**` (coraza's public plugin API), `**/libcoraza/*.go` (the CGO
  boundary — the entire C API lives in `libcoraza/coraza.go`), `**/*.c` (libcoraza's C test
  drivers), `**/content/**/*.md` (coraza.io's Hugo content — only coraza.io has this directory
  shape), `**/.github/workflows/**`, and `**/*.go` (general Go guidance across all four Go repos).
- **`reviews.pre_merge_checks.custom_checks`** — runs once per PR against the whole diff. Use
  for cross-file invariants and policy a single line can't express. The corazawaf-specific ones:
  ADR-required-for-structural-changes, test-layer discipline (the *inverse* bias from a rule set's
  "prove this is tested" — coraza's own guidance is "default to zero new test functions"),
  generated-content-not-hand-edited (the `.gen.go` maps and coraza.io's generated docs pages),
  documentation translation parity, CGO memory safety, breaking-API/compatibility changes, and
  security-fix process compliance (coraza's AGENTS.md forbids public issues/PRs describing
  exploitable bugs). Plus the generic supply-chain and appsec checks, trimmed to this org's
  actual attack surface.

The domain knowledge in these strings is derived from each repo's own `AGENTS.md`/`CLAUDE.md`:
`coraza`'s `AGENTS.md` (architecture, the Testing section's layer map and anti-patterns, the ADR
standard, the Security section's advisory-disclosure policy), `coraza.io`'s `AGENTS.md`
(bilingual content rules, generated-file workflow), and `libcoraza`'s `CLAUDE.md` (the CGO
binding pattern and memory-management conventions). Keep this file in sync when any of those
change.

## Conventions for checks

- Finding format is fixed file-wide: `⚠️ WARNING: <description> — <fix>`, with `❌ blocker`
  reserved for CGO memory-safety violations, a breaking plugin-interface signature change, and a
  hand-edited generated artifact.
- Every check is `mode: warning`. Escalating to `mode: error` requires also setting
  `request_changes_workflow: true`, and should follow a validated low false-positive rate on
  real PRs.
- Ecosystem- and repo-scoped checks open with a **trigger condition** that returns `Passed` +
  "not applicable" when the diff touches nothing relevant — this avoids `Inconclusive` noise.
  Match that pattern in new checks.
- Checks describe **acceptable patterns** alongside violations so the reviewer has a target state.

## Things that will bite

- **No cross-repo `release:*` label taxonomy exists in this org.** `coraza-caddy`,
  `libinjection-go`, and `libcoraza` all release via `release-please`, which derives the version
  bump and changelog entry directly from the conventional-commit type in the PR/commit title, not
  from a label. `coraza` itself hand-curates `CHANGELOG.md` on the same convention. Don't invent a
  label taxonomy that doesn't exist — strengthen `auto_title_instructions` instead, since a wrong
  type actually mis-versions a release-please release with no CI failure to catch it.
  `issue_enrichment.planning.labels` uses plain names (`good first issue`, `help wanted`) confirmed
  to exist via `gh label list --repo corazawaf/coraza` — CodeRabbit never creates a missing label,
  it just silently no-ops, so a label referenced anywhere in this config must match an existing
  repo label name exactly.
- **`inheritance: true`** is set. List fields (`custom_checks`, `path_filters`,
  `path_instructions`, …) are **replaced, not merged**, when a repo defines the same key
  locally; the repo must set `inheritance: true` in its own `.coderabbit.yaml` to layer rather
  than replace. Adding a list entry here only reaches repos that haven't overridden that key.
- **`path_filters` does not read `.gitignore`** — every exclusion must be listed explicitly.
  `libcoraza`'s autotools/libtool/SWIG build output (`configure`, `Makefile.in`, `aclocal.m4`,
  `coraza/coraza.h`, `coraza_wrap*.c`, …) is already gitignored and never actually committed —
  confirmed via `git ls-files` — so the filter entries for it are a defensive backstop, not a
  fix for something currently happening.
- **`base_branches` is `[main]` only.** No LTS/backport branch pattern exists in this org —
  confirmed by checking branch lists across all five repos.
- **`semgrep` and `opengrep` overlap** and would double-flag; exactly one stays enabled
  (opengrep).
- **`fbinfer` is enabled.** `libcoraza` is a real C codebase (the CGO bridge plus C headers and
  SWIG bindings), and fbinfer's null-deref/leak analysis is exactly the class of bug that matters
  there.
- **`allow_non_org_members: true` and `enable_free_tier: true`** are deliberate: Coraza takes
  drive-by community contributions per its own `CONTRIBUTING.md`.
- **`linked_repositories` is capped at 5 by our CodeRabbit plan**, and that cap happens to equal
  exactly the five repos that matter here, so all five are linked. `coraza.io` is this org's
  documentation repo — there is no separate docs repo; the docs site itself is one of the five.
- **The testing-discipline check enforces zero new test functions by default.** coraza's own
  `AGENTS.md` is explicit about this bias — one behaviour has exactly one home, table rows over
  new functions, engine profiles over hand-rolled transaction tests. Don't genericize this check
  toward "flag missing tests" — that's the wrong direction for this repo.
- **There is no PCRE-vs-RE2 regex-compatibility question inside coraza's own code.** Go's
  `regexp` package is RE2-based, which already rules out catastrophic backtracking at the language
  level. The concern that does apply is narrower: regex compiled outside coraza's
  `internal/memoize` cache in a request-evaluation hot path. That lives in the general `**/*.go`
  path instructions, not as its own pre-merge check.
- **`path_instructions` globs overlap on purpose, and the precedence is unverified.** A file
  like `internal/seclang/parser.go` matches both `**/internal/seclang/**` and the general
  `**/*.go` entry; same for everything under `experimental/plugins/` and `libcoraza/`. This file
  assumes CodeRabbit layers matching instructions rather than having only the last (or only the
  first) one win — the specific entries are ordered before the general `**/*.go` entry precisely
  so a first-match-wins reading also works. Confirm which behavior is real on the first PR that
  touches one of these paths (does the review cite the parser-specific guidance?) before adding
  more overlapping globs on the same assumption.
- **The ADR check is scoped by path, not by repository name**, on purpose — `only evaluate for
  PRs against the coraza repository` is not something a path-shaped trigger condition can express,
  and whether the check evaluator is even given repo identity to match against is unverified.
  Every trigger condition in this file should degrade to a path-only test the way this one does.
