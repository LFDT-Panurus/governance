# Rulesets

The rulesets of the LFDT-Panurus organization and of every repository in it,
as JSON, read from GitHub on 2026-12-01. GitHub does not read these files;
they are kept here so that a change to branch protection can be reviewed in a
pull request and then applied with [`rules.zsh`](rules.zsh), which also reads
changes back out of GitHub into these files.

Each directory is named for a repository and holds one file per ruleset
defined on that repository. [`_org`](_org) holds the two organization
rulesets, which repositories inherit.

No repository has classic branch protection, so these files are the whole
picture. `rules.zsh` neither reads nor writes classic branch protection, so
keep it that way: protect a branch with a ruleset.

Fields GitHub adds on export (`id`, `source`, `source_type`, timestamps,
links) are left out, as are two `pull_request` parameters the API returns but
does not publish in its schema (`dismissal_restriction`,
`require_extra_approval_for_unattributed_changes`).

## Keeping the files and GitHub in step

```sh
rulesets/rules.zsh                         # compare every directory with GitHub
rulesets/rules.zsh panurus governance      # compare only these
rulesets/rules.zsh --apply panurus         # write these files to GitHub
rulesets/rules.zsh --update-local          # write GitHub to these files
```

With no mode flag the script only reads. It prints one line per file: `same`,
`differs` (followed by a diff of live against the file) or `missing`, and
reports any live ruleset that has no file here.

`--apply` writes this directory to GitHub: it creates a missing ruleset and
updates a differing one. `--update-local` writes GitHub to this directory: it
updates a differing file, adds a file for a live ruleset that has none
(named after the ruleset, lower case, so check the name it picks) and, when no
directory arguments are given, adds a directory for a repository that has
grown rulesets of its own. Use it to record a change someone made in the web
UI, then describe the change in the tables below.

Rulesets are matched to files by the `name` field, so renaming a ruleset in a
file creates a new one rather than renaming the old. Neither mode deletes:
`--apply` leaves a live ruleset that has no file alone (`no file`), and
`--update-local` leaves a file whose ruleset is gone from GitHub alone
(`no live`). Delete those by hand.

A caller that cannot read bypass actors is shown an empty `bypass_actors` on
every ruleset, so a write in either direction could silently drop them. Both
organization rulesets here have bypass actors, so this matters: the script
skips any write that would empty a non-empty list and says so. Use a token
that can read bypass actors, or pass `--allow-bypass-removal` when the removal
is meant.

It needs `gh` and `jq`, and a token with admin on the repository (organization
owner for `_org`).

## Organization ([`_org`](_org))

| File | Ruleset | Applies to | Rules | Bypass |
| --- | --- | --- | --- | --- |
| [`dco.json`](_org/dco.json) | DCO, active | default branch of every public repository | block deletion, block force pushes, pull request with 0 approvals (squash or rebase only), required check `DCO` | organization admins; team `security-managers` (id 20232716) |
| [`repo-ownership.json`](_org/repo-ownership.json) | Repo-ownership, active | every repository (a repository ruleset, not a branch ruleset) | restrict repository creation, transfer and deletion | enterprise owners; the `clowarden` app (id 306394) |

Every repository in the organization is public, so the DCO ruleset reaches
all of them. Its pull request rule means nothing lands on a default branch
without a pull request, and a merge commit is not an allowed way to merge one.

## Repositories

Every repository inherits both organization rulesets, so each default branch
already has deletion and force pushes blocked, a pull request required and
the `DCO` check required. The sections below list what each repository adds.

### panurus

| File | Ruleset | Branches | Rules |
| --- | --- | --- | --- |
| [`main.json`](panurus/main.json) | main, active | default branch | block deletion and force pushes; linear history; pull request with 2 approvals, code owner review, approval of the last push and resolved conversations, stale approvals dismissed on push, squash or rebase only; required checks `DCO` and `CodeQL`, branch must be up to date |
| [`code-quality-copilot-review-for-default-branch.json`](panurus/code-quality-copilot-review-for-default-branch.json) | Code Quality Copilot review for default branch, **evaluate** | default branch | Copilot code review on every push, drafts included |

`main` has no bypass actor, so it binds administrators too. Code owner
review only bites for paths that the repository's `CODEOWNERS` file assigns
to someone; without that file it requires nothing. The Copilot
review ruleset is in `evaluate` mode, so it enforces nothing: GitHub records
under the repository's rule insights what it would have done.

`main` on this repository had classic branch protection until 2026-12-01
(1 approval, the `DCO` check on an up to date branch, resolved conversations,
administrators exempt). The `main` ruleset was extended to cover all of it
and the classic rule was then removed.

### governance

| File | Ruleset | Branches | Rules |
| --- | --- | --- | --- |
| [`clowarden.json`](governance/clowarden.json) | CLOWarden, active | default branch | block deletion and force pushes; required check `CLOWarden` |

No bypass actor.

### .github, panurus-labs, panurus-paladin, TSC

No rulesets of their own, so there is no
directory for them. Only the organization rulesets apply.

## Required checks

Required status checks are pinned to the app that must report them:

| Check | `integration_id` | App |
| --- | --- | --- |
| `DCO` | 974774 | `dco-2` |
| `CLOWarden` | 306394 | `clowarden` |
| `CodeQL` | 57789 | `github-advanced-security` |
