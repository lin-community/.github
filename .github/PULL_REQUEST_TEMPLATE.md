## Summary
<!-- Briefly describe what this PR changes and why. Link related issues (e.g., Fixes #12). -->

## Type of Change
- [ ] `fix` — Bug fix (includes a regression test that fails before the fix)
- [ ] `feat` — New feature (for >300 LOC or public API changes, link a prior issue)
- [ ] `perf` — Performance improvement (attach same-machine `@Bench` before/after)
- [ ] `refactor` / `docs` / `test` / `chore` / `ci`

## Checklist
- [ ] `lin fmt --check .` passed
- [ ] `lin check --deny-warnings .` passed
- [ ] `lin test --no-cache .` passed
- [ ] Every `unsafe` block/expression has a `// SAFETY:` comment (`lin-audit SAFE003`)
- [ ] No hardcoded secrets, local user paths, or unrelated formatting changes
- [ ] SemVer tag (if releasing) uses **no `v` prefix** (e.g., `0.1.2`)

## Breaking Changes
<!-- Write "None" or describe migration steps clearly. -->
None

## AI-Assisted Contribution Disclosure
- [ ] This PR used **no** AI assistance
- [ ] This PR used AI assistance — I reviewed every line, understand how it works, and ran the checks above locally
