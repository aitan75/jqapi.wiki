# Contributing

Contribution guidelines live in the repository README, next to the code they govern:

- [Contributing section](https://github.com/aitan75/jqapi#contributing) — pull request expectations, test requirements
- Issue guidelines — every issue needs a matching **type**, **title prefix**, and **label**:

  | Type | Title prefix | Label | Use for |
  |------|--------------|-------|---------|
  | Feature | `[FEATURE] - ` | `enhancement` | New functionality or capability |
  | Bug | `[BUG] - ` | `bug` | Defects and robustness/edge-case fixes |
  | Security | `[SECURITY] - ` | `security` | Security hardening / DevSecOps |

  A good issue includes a **Summary**, **Motivation**, **Proposed solution**, **Acceptance criteria**, and **References** to affected code. See the [README's Contributing section](https://github.com/aitan75/jqapi#contributing) for the contribution requirements.

- [Open issues](https://github.com/aitan75/jqapi/issues)

## Before submitting

- Core: run `mvn -B verify` (includes the 80% JaCoCo coverage gate).
- Bridge: install the core and rebuild with JDK 25 (exactly), then copy the generated
  asset into the editor. Never edit `jqapi-web/src/wasm/jqapi.js` manually.
- Web: run lint, unit tests, the production build, and Playwright from `jqapi-web/`.
- Update the API/manual and changelog for behavior changes. Keep Unreleased
  changes separate from published release behavior, and update the wiki when
  onboarding or architecture changes.
