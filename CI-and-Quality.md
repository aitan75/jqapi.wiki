# CI and Quality

Every push to `main` and every pull request runs the [Build workflow](https://github.com/aitan75/jqapi/actions/workflows/build.yml) on JDK 25:

1. **Build and test** — `mvn -B verify`, including the JUnit test suite and JaCoCo coverage checks.
2. **SonarCloud analysis** — static analysis and coverage reporting to the [SonarCloud dashboard](https://sonarcloud.io/summary/new_code?id=aitan75_jqapi). Runs only when a `SONAR_TOKEN` secret is available (e.g. skipped on forked-repo pull requests).
3. **OWASP Dependency-Check (SCA)** — scans dependencies against the NVD vulnerability database. Non-blocking (`continue-on-error`) and capped at 15 minutes, since NVD's own API can be slow; a report is uploaded as a build artifact when it completes.
4. **OpenQASM interop** (**Unreleased**, on `main`) — a separate job runs the `OpenQasm*` tests and validates exported programs with an external Python OpenQASM parser.

A separate [CodeQL workflow](https://github.com/aitan75/jqapi/actions/workflows/codeql.yml) runs static application security testing (SAST) on push, pull request, and a weekly schedule.

A [scheduled NVD cache warm-up workflow](https://github.com/aitan75/jqapi/actions/workflows/nvd-cache-warm.yml) refreshes the shared OWASP Dependency-Check data cache every 6 hours, so the PR-gating build usually only needs a fast incremental update rather than a slow cold sync.

## Quality gates

The [Web editor workflow](https://github.com/aitan75/jqapi/actions/workflows/web.yml)
uses JDK 25 and Node 22, installs the current core, rebuilds/copies the TeaVM
bridge, and runs oxlint, Vitest, the TypeScript/Vite production build, and
Playwright with Chromium. It also scans the npm lockfile with OSV; Socket runs
when its API token is available. Rebuilt bridge validation uses tests rather
than byte-for-byte comparison, because TeaVM synthetic names can differ by
platform.

[Gitleaks](https://github.com/aitan75/jqapi/actions/workflows/gitleaks.yml) scans
Git history for secrets on pushes and pull requests.
[Workflow lint](https://github.com/aitan75/jqapi/actions/workflows/lint-workflows.yml)
runs actionlint and zizmor when workflow files change.

Maven also verifies artifact checksums using the committed trusted-checksum
lockfile. Missing entries are allowed (`failIfMissing=false`); this is not a
complete allowlist. See [build integrity](https://github.com/aitan75/jqapi/blob/main/docs/manual/build-integrity.md).

- Since 1.1.1, **JaCoCo enforces 80% minimum coverage** (instruction, branch, and line); `mvn verify` fails below that threshold. Coverage is also visible via the badge and SonarCloud.
- **Unreleased:** scientific reference tests compare results with committed analytic and pinned Qiskit fixtures (no Python needed for `mvn verify`). Timing and memory benchmarks are optional and never used as CI speed thresholds; see [scientific validation](https://github.com/aitan75/jqapi/blob/main/docs/manual/scientific-validation.md).
- OWASP Dependency-Check is visibility-only (non-blocking); CVSS ≥ 7 findings are reported but don't fail the build.
- All GitHub Actions are pinned to a commit SHA (not a floating tag) for supply-chain integrity.
