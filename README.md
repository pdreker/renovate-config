# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) rules for Patrick's repositories. A repository
uses them with a `renovate.json` of

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>pdreker/renovate-config"]
}
```

and adds only what is its own. This repository is public on purpose: Mend's hosted Renovate does
not load presets from a private repository into a public one, so a private preset failed for the
public repositories ("Cannot find preset's package"). It holds rules only, nothing secret.

What `default.json` sets:

- `config:recommended`, time zone Europe/Berlin, the Dependency Dashboard, label `dependencies`.
- **7 days' cooling-off** (`minimumReleaseAge`) for every new *version*: a release becomes a PR
  only after a week (`internalChecksFilter: strict`), so a PR never waits on
  `renovate/stability-days`.
- **Updates without a release date are not held** (`minimumReleaseAgeBehaviour:
  timestamp-optional`): a rebuilt image, an Action tag that moved, a commit pin on a branch or a
  registry without dates (GHCR, Quay, ECR) comes without the week instead of hanging forever.
- **Exact versions:** container images as `name:x.y.z` (no digest: a rebuild of the same version,
  such as OS patches in a base image, comes with the next build), GitHub Actions on a commit SHA
  with the exact version as a comment (`@sha # v1.2.3`), since a moved Action tag is a known attack.
  Pinning skips the cooling-off: it changes no version.
- **Automerge below major:** minor, patch, digest, pins and lock file maintenance merge themselves
  once CI is green. Renovate merges on a later run itself (`platformAutomerge: false`), since
  GitHub would merge right away in a repository without required checks. A Renovate PR left open
  means: CI failed, or a person has to look (majors, a new Python or Node minor in an image).
- **Lock file maintenance** every Monday before 6 am: one PR that refreshes the whole lock file,
  indirect dependencies included. Renovate sees no release dates here; the package manager
  enforces the week instead (for uv: `exclude-newer = "1 week"` under `[tool.uv]` in
  `pyproject.toml`).
- **Third-party updates below major weekly:** one grouped PR per repository, Monday before 6 am.
- **Own projects** (`pdreker/**`, `docker.io/pdreker/**`, `ghcr.io/pdreker/**`: the shared
  workflows and the own images) skip the cooling-off: their dependencies already waited their
  week in their own repositories.
- **Own projects are fixes** (`fix(deps): …`): an own project goes into what the repository
  builds, such as a linter in an image or an image a role runs, so its update must trigger a
  release-please release of the consumer; with Renovate's default `chore(deps)` it never ships.
  The shared workflows and this config only change CI and stay `chore(deps)`.
- **Config migration PRs** (`:configMigration`): when Renovate renames a configuration option,
  it opens a PR that rewrites the config to the new name.
- **Abandonment warnings** (`abandonments:recommended`): a dependency without a release for a year
  is flagged as abandoned on the Dependency Dashboard.
- **Labels by update type** (`labels.json`, also usable on its own as
  `github>pdreker/renovate-config:labels`): `major`, `minor`, `patch`, `pin`, `digest`, `lockfile`,
  and `security` for vulnerability fixes. The homelab's github_exporter counts open PRs by them.

The presets are checked by `renovate-config-validator` in CI (`.github/workflows/validate.yml`)
on every push and pull request.
