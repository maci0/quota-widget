# Change provenance

Append a dated entry for each delivered change, with its decision source,
evidence, and verification. Published history before this ledger remains in
the changelog and Git history.

## 2026-10-21: subscription credential file

- Request: integrate and release the existing local drafts while preserving
  published changes.
- Change: read the Go API key as UTF-8 text from `~/.secrets/opencode-go`, or
  the configured override, without writing it. Preserve the published cache
  fuzz isolation and session sandbox fixes.
- Evidence: `fetch_opencode_go`, `load_config`, and `ENV_DOCS` in
  `package/contents/code/fetch_quota.py`; compare the preserved draft commit
  `3c3e266a53d830ee456faf7c4b0ef3587095a536` with release `v1.3.0`.
- Verification: `OpenCodeGoTest`, the credential-path config test, `ReplayTest`,
  and `OpenCodeGoFuzz` cover credentials, usage parsing, caching, and replay.
  The release gate is `./scripts/gate.sh`.

## 2026-10-21: integrate maintenance branches and release 1.4.0

- Request: merge all intended work, cut the next minor release, and publish
  to the existing owned remote. Release `v1.3.0` was already published.
- Change: merge the four pending dependency branches; raise the declared
  minimums to the reviewed tool versions and synchronize release metadata.
- Evidence: dependency commits `9be4096`, `8e6b918`, `798ef05`, and `b1b34eb`;
  `pyproject.toml`, `uv.lock`, `.github/workflows/test.yml`,
  `package/metadata.json`, `package/metainfo.xml`, and `CHANGELOG.md`.
- Verification: the credential-change gate passed with 432 tests and two
  skips. Run `./scripts/gate.sh` on Python 3.12.12 and with `UV_PYTHON=3.11`
  against the release tree before publication. Version and metadata tests
  compare all release values. The configured workflows contain no deployment
  job or production environment.

## 2026-10-21: account-key publication race and release 1.4.1

- Decision: finish the authorized release with the race exposed by the main
  CI run corrected; retain the already pushed `v1.4.0` tag.
- Evidence: [failed main run](https://github.com/maci0/quota-widget/actions/runs/39475690819)
  returned two different keys in the concurrent-install test. The new
  publication test failed on the old code because it observed an empty key
  file during serialization.
- Change: `_install_salt` uses the existing file-lock and atomic-JSON helpers,
  re-reads the key while locked, and refuses an unguarded write. Document the
  new `account-salt.lock` file and synchronize patch-release metadata.
- Verification: `AccountKeyTest` covers complete publication, concurrent
  installers, corrupt-file repair, private modes, and unavailable locks.
  `StateInventoryTest` checks the documented lock path. Run the full release
  gate on Python 3.11 and 3.12 before publishing the patch.

## 2026-12-24: uv 0.14.0

- Decision: the owner asked to move every repository that uses uv to the latest
  release.
- Change: `[tool.uv] required-version` is `>=0.14.0` (was `>=0.13.15`), CI
  installs 0.14.0, and `README.md` and `CONTRIBUTING.md` name it. `uv.lock` is
  unchanged.
- Verification: `uv lock --check` passes. `./scripts/gate.sh` on uv 0.14.0 gives
  the same result as on 0.13.15: black, ruff, ty and ShellCheck pass, 433 tests
  pass, and `test_readme_lists_every_knob_and_no_others` fails, because the
  README lists four variables that `KNOWN_ENV` lacks.
