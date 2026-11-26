---
name: sync-uv-release
description: Check libuvmanager against Astral's latest stable uv release and, when requested, synchronize its vendored submodule, Cargo package version, and lockfile.
---

Run from the libuvmanager repository root.

1. Read the latest stable release tag with `gh api repos/astral-sh/uv/releases/latest --jq .tag_name`. Compare it with the gitlink from `git ls-files --stage vendor/uv`, the checked-out submodule commit, and the root Cargo package version. For a check-only request, report the comparison and stop. If the tag is missing locally, resolve its commit with `git ls-remote https://github.com/astral-sh/uv.git "refs/tags/$tag" "refs/tags/$tag^{}"` (prefer the peeled commit for annotated tags).
2. For an update, inspect both worktrees for local changes. Initialize the submodule if needed. Fetch the exact release with `git -C vendor/uv fetch origin tag "$tag"`, then use `git -C vendor/uv switch --detach "refs/tags/$tag"`. Preserve local work. Stage the parent gitlink with `git add -- vendor/uv`.
3. Read the uv package version from `vendor/uv/crates/uv/Cargo.toml`, confirm it matches the release number, and set the root `[package].version` to that value. Refresh any release-specific README references.
4. Run `cargo check --all-targets` to refresh the root lockfile and detect internal uv API changes. Adapt the wrapper if needed. Verify the libuvmanager and uv entries in Cargo.lock both match the release and the indexed gitlink matches the release commit. Run `cargo test --locked` and the README's ignored Python/local-wheel smoke test. Report the version, commit, and validation results.
