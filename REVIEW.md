# SpiderCob Code Review Template

Shared baseline for `REVIEW.md` across SpiderCob repositories and for reviewing bot-authored PRs before merge.

## 1. Correctness and Scope
- Verify the change solves the stated problem without unrelated edits, dead code, or debug artifacts.
- Check edge cases, error handling, nil/None handling, timeouts, and concurrency safety.
- Confirm backwards compatibility for public APIs, CLI flags, config schemas, and GitHub Action inputs/outputs.

## 2. Security and Secrets (SpiderCob Standard)
- No hardcoded secrets, tokens, API keys, credentials, or real PII in code, tests, or fixtures.
- Validate untrusted inputs, file paths, shell arguments, and regexes (check for ReDoS on pattern scanners).
- Review new or updated dependencies for necessity, version pinning, and known vulnerabilities.
- Check permissions, least privilege (especially GitHub Actions `permissions:`), and safe defaults.

## 3. Tests and Verification
- New behavior and bug fixes have targeted unit/integration tests covering both happy paths and failure cases.
- Existing test suites, linters, type checks, and builds pass without skipped or weakened assertions.
- Check for false-positive or false-negative regressions on DLP/CVE/security scanning rules.

## 4. Maintainability and Documentation
- Keep functions small, clear, and consistent with repo conventions.
- Update README, setup docs, config examples, or changelogs when user-facing behavior changes.

## 5. Repo-Specific Checks
- Validate `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` with `python3 -m json.tool` on each file. Check that the plugin name and version match across the manifests, the marketplace entry points to `./`, and the README install commands match the marketplace and plugin names.
- Review the frontmatter in `skills/dep-scan/SKILL.md`: keep the name, description, and argument hint aligned with the skill behavior. Keep the shell allowlist limited to the commands the skill needs and the `osv-scan` install pin consistent between `allowed-tools` and the instructions.
- When scan instructions change, smoke-test `dep-scan --json` with an explicit sample manifest and with no argument from a project root containing one. Verify the reported package, installed version, CVE ID, and suggested fix; check severity ordering and that scan errors are not reported as clean results. Live scans require access to OSV.dev.
- Keep the README's supported manifest list in sync with the skill. Keep CI enforcement guidance pointed at `SpiderCob/osv-scan-action`; this plugin has no local CI workflow, build, or test suite.
