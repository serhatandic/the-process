# Citus Release Lifecycle

This runbook explains how version data moves across `citusdata` repositories, how
`the-process` and `citus` coordinate CI image updates, and how maintainers run routine
release tasks.

## 1. Data pipelines

Each piece of release metadata has one owner and flows in one direction:

1. **Pipeline 1 (CI test images: `the-process` to `citus`):** Each active `the-process`
   branch (`master`, `release-14`, `release-13`, `release-12`) stores its versions in root
   `versions.json`. After `build-test-images.yml` pushes all images for a run, it dispatches
   an event to `citusdata/citus`, which owns and updates `.github/ci-versions.json` and
   `.devcontainer`.
2. **Pipeline 2 (Citus packages: `citus` to `packaging` to `docker`):** Tagging `vX.Y.Z` on
   `citusdata/citus` drives a manual `citus-release.yml` run on `packaging@develop`, which
   publishes to packagecloud (`all-citus`) and PGXN (`pgxn-citus`) and dispatches to
   `citusdata/docker`.
3. **Pipeline 3 (Docker PostgreSQL base versions: internal to `docker`):** Edit `pkgvars`
   in `citusdata/docker`, run `update_docker --exec_path DIR --render_only` to render the
   `Dockerfile`s, and open a PR (`docker` CI checks that committed `Dockerfile`s match
   rendered output).
4. **Pipeline 4 (Packaging helper scripts: `tools` to `packaging` and `docker`):** A `v0.8.x`
   tag on `citusdata/tools` is pinned in `.github/actions/setup-tools/action.yml` in
   `packaging@develop` and `docker@master`.

`the-process` does not track Citus minor branch names (`release-14.3`, `release-13.2`, etc.).
Each `citus` branch declares its own `the_process_branch` in `.github/ci-versions.json`.

## 2. Manifest fields, image tags, and events (`the-process` to `citus`)

### `versions.json` fields

- `line`: Branch line name (`master` or `release-<digits>`). Release builds and release
  notifications run only when `line` matches `github.ref_name`.
- `postgres`: Map of PostgreSQL major version to pinned version (for example
  `"18": "18.7"`). Store prereleases without `~` (for example `"19rc1"`);
  `.github/scripts/versions.py` adds `~` (`"19~rc1"`) only for apt arguments.
- `default_pg_major`: Default PostgreSQL major version used by `citus` CI.
- `upgrade_test_pg`: PostgreSQL majors included in `citusupgradetester` images.
- `upgrade_from`: Map of PostgreSQL major to prior Citus git tags. This field feeds both
  `citusupgradetester` (all listed tags) and `exttester` (the last listed tag for a major,
  even when that major is omitted from `upgrade_test_pg`). Within each Citus major listed,
  the newest entry should come from that major's newest minor (any patch). Older baselines
  are kept on purpose: `10.2.0` is the oldest release supporting PG 14, `11.3.0` covers
  `upgrade_pg_dist_cleanup` tests, and `12.1.x` marks the latest Citus 12 release when
  Citus 12 upgrade tests were added.
- `style_checker_tools_version`: Pinned `citusdata/tools` version for `stylechecker`.

### Image tags

Every image is tagged `<image>:<version><suffix>`, where `<version>` is the PostgreSQL
version for per-PG images, hyphen-joined PostgreSQL versions for `pgupgradetester` (for
example `17.12-18.7-19.0`), or `style_checker_tools_version` for `stylechecker` (for
example `0.8.33`). The suffix always uses the first 7 lowercase hex characters of the
commit SHA:

- `-v<7-char sha>` for release builds on a branch where `versions.json` `line` equals
  `github.ref_name`.
- `-dev-<7-char sha>` for all other branches (feature branches, scratch branches such as
  `release-13-image`, and `automation/dependency-security-sync`).

### Events dispatched to `citusdata/citus`

`build-test-images.yml` filters pushes to image and manifest paths (`circleci/images/**`,
`versions.json`, `.github/scripts/versions.py`, `.github/scripts/notify_citus.py`, and
the workflow file), so docs-only pushes neither rebuild images nor notify `citus`.

After every image job of a run succeeds on `citusdata/the-process`, `notify_citus` in
`build-test-images.yml` calls `.github/scripts/notify_citus.py` using the GitHub App token
(`vars.GH_APP_ID`, `secrets.GH_APP_KEY`) to send one `repository_dispatch` event:

- `citus-ci-images-ready` (release build on a line branch): payload
  `{"line", "sha", "tag_suffix"}` where `sha` is 40 chars and `tag_suffix` is `-v<7>`.
  `citus` updates every branch whose `the_process_branch` matches `line`.
- `citus-ci-branch-sync` (dev build on `automation/dependency-security-sync`): payload
  `{"line", "sha", "tag_suffix", "target_branch"}` where `tag_suffix` is `-dev-<7>` and
  `target_branch` is `"automation/dependency-security-sync"`. `citus` updates only
  `image_suffix` on that branch.

### Security sync hand-off and merge order

`citusdata/citus` is the sole writer of `.github/ci-versions.json`.

- `dependency-security-sync.yml` pushes container dependency updates to
  `automation/dependency-security-sync` in `the-process` and never edits `citus` CI version
  files. Pushing triggers `build-test-images.yml`, which pushes `-dev-<7>` images and sends
  `citus-ci-branch-sync` so `citus` updates `image_suffix` on its matching PR branch.
- When that `the-process` PR merges to `master`, `build-test-images.yml` pushes `-v<7>`
  images and sends `citus-ci-images-ready`. When an open `citus` PR from
  `automation/dependency-security-sync` targets that branch and only container dependencies
  changed, `citus` updates that security PR instead of opening a second PR.
- `dependency-security-post-merge.yml` only closes superseded Dependabot PRs.
- **Merge order:**
  1. Merge the `the-process` `versions.json` and `notify_citus` changes first (leaving
     `dependency-security-sync.yml` and `dependency-security-post-merge.yml` untouched).
  2. Merge `citus` `.github/ci-versions.json` and `sync-ci-versions.yml` support for
     `citus-ci-images-ready` and `citus-ci-branch-sync`.
  3. Merge the `the-process` security hand-off change immediately after `citus` (same day,
     before the next weekly sync) so no fallback for legacy `build_and_test.yml` is needed.

## 3. Release policies

- **Docker:** The Docker release rule lives in `citusdata/tools`
  (`docker_release_policy.py`). Passing `force_docker` in `citusdata/docker` only allows
  a patch release on the current Docker line.
- **PGXN:** Publish stable Citus releases only, strictly forward-only. Never publish a
  backport from an older line over a newer PGXN version, and never publish prereleases.
- **Package channels:** `community` carries GA packages; `community-nightlies` carries
  nightly builds.
- **packagecloud:** Primary GA channel, published from `citusdata/packaging` (`all-citus`)
  after the pre-GA container install test passes.
- **PMC (packages.microsoft.com):** Deferred pending signing, ownership, and repository
  mapping decisions.

## 4. Maintainer tasks

### PostgreSQL minor release bump

1. Merge a PR updating `postgres` in `versions.json` on each affected `the-process` branch
   (`master`, `release-14`, `release-13`, `release-12`).
2. Wait for `build-test-images.yml` to push the `-v<7-char sha>` images and dispatch
   `citus-ci-images-ready` to `citusdata/citus`.
3. Review the CI sync PR that `citus` opens or updates for each branch whose
   `the_process_branch` matches `line`.
4. If Citus code or test changes are required for the new PostgreSQL minor version, merge
   the compatibility PR first and rerun CI on the sync PR, or push the fix onto the sync PR
   branch (the `citus` sync adds its commits on top rather than rebuilding the branch). The
   sync owns the values in `.github/ci-versions.json` and the PostgreSQL `pgenv` lines of
   `.devcontainer` and overwrites them on the branch; your other commits stay. If its push
   is rejected because the branch moved, re-run the sync. Never merge a failing sync PR.
5. If Docker Hub base images also need the new PostgreSQL minor version, edit `pkgvars` in
   `citusdata/docker`, run `update_docker --exec_path DIR --render_only`, and open a PR
   (Pipeline 3; `docker` CI checks the rendered `Dockerfile`s).

### Citus release (`vX.Y.Z`)

1. Create and push the `vX.Y.Z` git tag on `citusdata/citus`.
2. Run `citus-release.yml` on `citusdata/packaging@develop` for `vX.Y.Z`.
3. Review and merge the `all-citus` PR (runs pre-GA install tests and publishes to
   packagecloud `community`). A packaging content fix needs a new package revision,
   because uploads skip files that already exist. If eligible under the PGXN policy,
   review and merge `pgxn-citus`.
4. Merging `all-citus` dispatches to `citusdata/docker`, which opens the Dockerfile update
   PR when eligible under `citusdata/tools` (`docker_release_policy.py`) and publishes
   `vX.Y.Z` to Docker Hub on merge.

### Simultaneous PostgreSQL minor bump and Citus release

1. Complete the PostgreSQL minor release bump first so Citus CI validates and merges against
   the new PostgreSQL images before tagging.
2. Tag `vX.Y.Z` on `citusdata/citus` and run the Citus release steps. Pipeline 1
   (`the-process` to `citus`) and Pipeline 2 (`citus` to `packaging` to `docker`) are
   independent and do not race.
3. If Docker Hub base images also move to the new PostgreSQL minor version, edit `pkgvars`
   in `citusdata/docker`, run `update_docker --exec_path DIR --render_only`, and open a PR
   (Pipeline 3) before or alongside the Docker release PR.

### Adding or removing a PostgreSQL major version

1. Update `versions.json` (`postgres`, `default_pg_major`, `upgrade_test_pg`,
   `upgrade_from`) and any major-specific Dockerfile rules (such as PGDG apt components or
   `wal2json`) on the target `the-process` branch.
2. Validate the `-dev-<7-char sha>` images on a draft `citus` PR, then merge to
   `the-process` and wait for the `-v<7-char sha>` release images. Adding or removing a
   PostgreSQL major does not open a sync PR (`citus` refuses major-set changes).
3. Open a manual `citus` PR updating `postgres`, `the_process_sha`, `image_suffix` (and
   `default_pg_major` or `upgrade_test_pg` if changed) in `.github/ci-versions.json`,
   updating the `pgNN_version` output in `.github/workflows/build_and_test.yml`, and
   updating any major-specific CI rules.
4. Update `packaging` and `docker` (`pkgvars` plus
   `update_docker --exec_path DIR --render_only`) when packaging and Docker support change.

### Starting a new Citus release line

A new `citus` release branch can share `the-process` `master` while it uses the same CI
matrix as `citus` `main` (for example `release-15.0` starts with
`"the_process_branch": "master"`). When `citus` `main` needs a CI change that a `citus`
release branch sharing the same `the-process` line should not get (for example a new
PostgreSQL major or a change to `upgrade_test_pg`), split the `the-process` line first:

1. Change that `citus` branch's `"the_process_branch"` to `"release-15"` in
   `.github/ci-versions.json` in a normal PR and merge it first, so `citus` already
   listens for `release-15` and `master` stops syncing that branch.
2. Create the matching `the-process` release branch from `master` (for example
   `release-15`), update `versions.json` to set `"line": "release-15"` (and any
   `upgrade_test_pg` or `upgrade_from` changes), and push the branch. (If pushed earlier
   while `line` still differs from `github.ref_name`, `build-test-images.yml` treats it as
   a dev build and does not dispatch a `master` event. If the `postgres` major set also
   changes, follow "Adding or removing a PostgreSQL major version" instead of step 3.)
3. Confirm that first `the-process@release-15` build dispatches `citus-ci-images-ready`
   and opens a sync PR targeting `release-15.0`.
4. Moving `citusdata/docker` to a new Citus major (for example `15.0.0`) requires a manual
   `docker` PR generated with `update_docker --prj_ver X.0.0 --exec_path DIR`.

## 5. Weekly drift report

A scheduled Monday workflow in `citusdata/citus` compares release metadata across
repositories and opens or updates one GitHub issue when anything drifts:

- **What it compares:** each active `citus` branch's `.github/ci-versions.json` and
  `.devcontainer` against its `the-process` line (`versions.json`, latest image commit,
  and `-v` release suffix); `the-process` `versions.json` `upgrade_from` entries against
  Citus release tags; published packages on packagecloud (`community`) and PGXN against
  Citus release tags; `citusdata/docker` (`Dockerfile`, `pkgvars`, `README.md`, and Docker
  Hub tags); and `citusdata/tools` pins in `packaging` and `docker` against the newest
  `vX.Y.Z` tag on `citusdata/tools`.
- **Report only:** the workflow never edits files or branches. It maintains one open
  issue listing mismatches (and any source it could not check) and closes that issue
  automatically once everything matches.
- **`citus_old_version` is not checked:** `citus_old_version` in `citus` CI follows the
  newest Citus release that has an SQL upgrade path to `main`, which is a code-level
  decision rather than always the newest tag.
- **`upgrade_from` rule:** within each Citus major listed in `upgrade_from`, the newest
  entry is expected to come from that major's newest minor (any patch); older baselines
  (such as `10.2.0`, `11.3.0`, and `12.1.x`) are kept on purpose.
- **Known limits:** the package check reads only the Debian `trixie` (`amd64`) index on
  packagecloud for the newest stable release per Citus major, and takes each branch's
  PostgreSQL majors from that branch's CI file rather than from `packaging`.
