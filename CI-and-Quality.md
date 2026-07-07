# CI and Quality

Every push to `main` and every pull request runs the [Build workflow](https://github.com/aitan75/jqapi/actions/workflows/build.yml):

1. **Build and test** — `mvn -B verify`, including the JUnit test suite and JaCoCo coverage instrumentation.
2. **SonarCloud analysis** — static analysis and coverage reporting to the [SonarCloud dashboard](https://sonarcloud.io/summary/new_code?id=aitan75_jqapi). Runs only when a `SONAR_TOKEN` secret is available (e.g. skipped on forked-repo pull requests).
3. **OWASP Dependency-Check (SCA)** — scans dependencies against the NVD vulnerability database. Non-blocking (`continue-on-error`) and capped at 15 minutes, since NVD's own API can be slow; a report is uploaded as a build artifact when it completes.

A separate [CodeQL workflow](https://github.com/aitan75/jqapi/actions/workflows/codeql.yml) runs static application security testing (SAST) on push, pull request, and a weekly schedule.

A [scheduled NVD cache warm-up workflow](https://github.com/aitan75/jqapi/actions/workflows/nvd-cache-warm.yml) refreshes the shared OWASP Dependency-Check data cache every 6 hours, so the PR-gating build usually only needs a fast incremental update rather than a slow cold sync.

## Quality gates

- There is currently **no enforced coverage threshold** — coverage is tracked and visible via the badge and SonarCloud, not gating.
- OWASP Dependency-Check is visibility-only (non-blocking); CVSS ≥ 7 findings are reported but don't fail the build.
- All GitHub Actions are pinned to a commit SHA (not a floating tag) for supply-chain integrity.
