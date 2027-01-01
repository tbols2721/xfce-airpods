# Build, test, security and deployment pipeline

## Scope

XFCE AirPods controls. Desktop tray integration around two pinned upstream source repositories. CI tests synthetic status handling, not an AirPods device or desktop services.

Source of truth: [workflow](.github/workflows/security.yml), [README](README.md) and [agent guidance](AGENTS.md). Commands below are for a disposable development checkout unless marked as an approved user deployment.

## Triggers and checks

The workflow runs on pull requests, pushes to `main`, and manual workflow dispatch. `offline` (Ubuntu 24.04, 10 min): checkout without submodules, redacted secret scan, uv 0.12.23/checksums/cache off, ShellCheck install, source and pins checks, `python3 -B -m unittest discover -s tests -v`, SARIF gate self-test. `static` / `CodeQL source analysis` (Ubuntu 24.04, 20 min): pinned Python CodeQL, no build, `security-extended`, local SARIF gate.

The default branch is `main`. GitHub's active Verified merge checks ruleset requires an up-to-date PR with `offline`, `CodeQL source analysis` successful and resolved review threads. Default branch deletion and non-fast-forward updates are blocked. The immutable version-tag ruleset blocks updates and deletion of tags matching `v*`, `rust-v*` and numeric-leading names. These rules have no bypass actors. Use the normal PR workflow; do not force-push or bypass a check.

## Prerequisites and local verification

Git, Bash, Python 3, curl, tar, sha256sum, uv/uvx, ShellCheck and public scanner-tool access. See [README.md](README.md) and [operations](docs/operations.md) for Debian, XFCE graphical session, BlueZ, a working audio stack, and reviewed submodule/build prerequisites.

Use an isolated checkout at the reviewed commit, not the installed checkout. Install missing CI dependencies only in a disposable development environment, not on an active owner device. These checks are hardware-free; never run setup or live control commands as tests.

```bash
bash .github/ci/secret-scan.sh
python3 -B .github/ci/check-source.py
python3 -B .github/ci/check-pins.py
python3 -B -m unittest discover -s tests -v
python3 -B .github/ci/test-sarif.py
```

## What the checks establish

`bash .github/ci/secret-scan.sh` downloads Gitleaks 8.30.1 over HTTPS into a temporary directory, verifies its pinned SHA-256, scans the committed `git archive HEAD` snapshot with built-in rules and 100% redaction, then removes the temporary directory. It does not scan all Git history, ignored files or submodule contents. Never paste secret scanner output or add suppressions to clear a finding.

`python3 -B .github/ci/check-source.py` reads tracked regular files only, parses Python (including extensionless Python scripts) with AST, runs shell syntax and ShellCheck at error severity, and runs Ruff 0.17.4 for S102, S307, S602, S605. It never imports or executes the script entry points.

`python3 -B .github/ci/check-pins.py` checks the five expected driver-source hash entries, the four-line btusb patch and expected USB identifier, and `AUTOINSTALL="no"`. It does not download source, compile, apply the patch or install firmware. The pin check also verifies exactly the `omarchy-pods` and `librepods-upstream` gitlinks, declared HTTPS URLs, and `sources.lock.json` metadata without checking out upstream source.

`CodeQL source analysis` initializes the pinned CodeQL Action with `security-extended`, `CODEQL_ACTION_DIFF_INFORMED_QUERIES=false`, and scans the full configured source scope. SARIF stays in the runner's temporary directory; upload and database upload are disabled. The gate in `.github/ci/check-sarif.py` rejects high severity (security severity ≥ 7.0), effective error-level findings, and invalid/unresolved scanner results. `test-sarif.py` tests the gate. No rule suppression or threshold reduction is a valid way to clear failure. Extensionless code is checked separately by the parser. No OS-package or external-source advisory graph is audited.

## Release and deployment

No repo-configured Actions secret is referenced in these workflows. Job permissions are `contents: read`; checkout does not persist credentials. The workflows fetch public CI tools and, where specified, runner packages. No release or deploy job, signing secret, publish credential, uploaded binary, or remote update is declared. Repository secret existence outside workflow references is not asserted.

A main merge does not update a desktop. The approved user deployment is recursive source checkout, dependency install, `scripts/build`, `scripts/install`, followed by the user service. The build's upstream daemon CTest and tray tests are not run by this CI. Do not assume a working Bluetooth or microphone from synthetic checks. Keep the ignored `local/` state for the installer manifest and backups.

## Failure handling and rollback

Inspect the failed job and its exact commit in Actions, fix the underlying issue on a branch, then rerun the full required checks. Scanner failures or missing output are not a pass; review any credential exposure outside logs and revoke compromised credentials if confirmed. Check `systemctl --user status librepods.service airpods-xfce-tray.service` only on an authorized desktop if troubleshooting installation. An approved `scripts/uninstall` stops the integration and restores saved prior files. It retains Debian packages and optional motherboard fixes; those use their own documented procedures. Revert source with a new reviewed PR, not history/tag changes. Never run hardware pairing, audio capture or firmware changes for CI.

## Evidence and limits

Review the exact PR and main workflow runs when releasing or deploying. Green automation establishes only the checks described above, not a working installed device. No real hardware access, live service modification or private test data is required for this pipeline. This page describes the checked-in workflows and rules as reviewed on 2027-01-01; update it with changes to those contracts.
