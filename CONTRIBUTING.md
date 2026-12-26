# Contributing to Lin Community

Welcome! We maintain libraries, native bindings, and developer tools for the [Lin programming language](https://github.com/linlang-dev/lin).
Every external first-time PR aims for **human feedback within 48 hours** and a clear merge/revision decision within **7 days**.

## 1. Before Submitting a PR

Keep all text files **UTF-8 (no BOM)** with **LF (`\n`)** line endings, and run the standard checks locally:

```sh
# 1. Formatting (fix with `lin fmt -w .`)
lin fmt --check .

# 2. Type check & zero warnings
lin check --deny-warnings .

# 3. Full uncached tests
lin test --no-cache .
```

If you use [`lin-audit`](https://github.com/lin-community/lin-audit), ensure `SEC001`, `SAFE003` (every `unsafe` has `// SAFETY:`), `LIN002`, `HYGIENE004`, `HYGIENE005`, and `MANIFEST007` are clean. For hot-path performance changes, attach before/after `@Bench` numbers from the same machine.

## 2. PR & Commit Guidelines

- **Focused, atomic PRs**: One logical change per PR. Separate formatting/refactors from bug fixes or features.
- **Align large changes first**: For changes over ~300 LOC, breaking public APIs, new dependencies, or release script edits, open an issue first to align on design.
- **Conventional Commits**: `feat|fix|perf|refactor|test|docs|chore|ci(scope): summary`. Commit signing (`git commit -s`) is encouraged.
- **AI-assisted contributions**: Allowed, provided you disclose it in the PR checklist, read every line, understand how it works, and ran all checks locally. Never delete tests, weaken assertions, or remove `@NoGC`/safety constraints to pass CI.
- **SemVer tags**: Package release tags MUST have **no `v` prefix** (e.g., `0.1.2`, never `v0.1.2`). Never move or delete published tags.

## 3. Upstream Compiler / Stdlib Issues

If you hit a suspected compiler, runtime, `std`/`core`, formatter, or CLI bug, do **not** hide it behind `unsafe` or disabled checks. File a minimal reproduction (<= 50 lines) against [`linlang-dev/lin`](https://github.com/linlang-dev/lin/issues) and link it from the affected package issue/PR.

## 4. Security Vulnerabilities

Do **not** open public issues for security vulnerabilities. See [SECURITY.md](SECURITY.md) for private reporting instructions.

---

## 贡献指南（中文摘要）

欢迎向 [`lin-community`](https://github.com/lin-community) 贡献纯 Lin 库、原生绑定与开发工具！

- **提交前必跑**：统一 UTF-8（无 BOM）+ LF，依次通过 `lin fmt --check .`、`lin check --deny-warnings .`、`lin test --no-cache .`。
- **原子提交与先对齐**：单 PR 只做一件事；超过 300 行有效改动、破坏性 API 或引入新依赖请先开 Issue 对齐；每处 `unsafe` 须紧贴 `// SAFETY:` 注释。
- **AI 辅助声明**：允许 AI 辅助编码，但须勾选披露并由提交者逐行审阅、实跑门禁；严禁删测试或放宽 `@NoGC` 等约束凑绿。
- **发版规范**：SemVer tag **禁止加 `v` 前缀**（如 `0.1.2`），严禁移动或删除已发布 tag。
- **安全漏洞**：请勿发公开 Issue，详见 [SECURITY.md](SECURITY.md)。
- **生态索引**：[Packages](https://linlang-dev.github.io/packages/) · [Awesome Lin](https://github.com/lin-community/awesome-lin) · [Package Template](https://github.com/lin-community/lin-pkg-template)
