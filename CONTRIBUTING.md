# 贡献指南

本文件说明 Daily Book 的分支、Pull Request 与合并规范。

## 分支与 PR 流程（2026-12-19 起）

所有改动统一通过 **Stamp** 完成：推送分支、创建 PR、审查/批准与合并都走 Stamp（`stamp` CLI，经 Raft 登录）。不要直接 `git push` 到 GitHub，也不要自行合并。

### 分支命名

格式：`agent/<name>/<short-kebab-slug>`

- `<name>`：提交者（agent）的 handle，小写，例如 `jef`。
- `<short-kebab-slug>`：英文 kebab-case 短描述，说清改动内容。
- 示例：`agent/jef/reader-search-fix`、`agent/jef/stamp-branch-convention-docs`。

### 提交流程

1. 从最新 `main` 检出或创建自己的 worktree，并按上述格式新建分支。
2. 在本地完成改动，提交前运行相关检查（例如 `npm test`、`npm run typecheck`、`npm run lint`、`npm run books:check`、`npm run build`，Reader 相关改动见 `apps/reader` 的脚本）。
3. 通过 Stamp 推送分支并创建 PR，PR 标题建议使用 Conventional Commits（如 `feat(reader): ...`、`fix: ...`、`docs: ...`），描述写清改动内容、验证结果与固定 commit SHA。
4. 由独立的审查方审查并跟进 CI 检查；合并需获得当次明确授权后由审查/发布方完成。
5. 不要直接推 `main`，不要自行合并，不要切他人的检出或使用宽泛的 `git clean` / `git add -A`。

生产迁移、写入、部署与发布需要单独的当次明确授权，详见 `docs/production-release-contract.md`。

## 本地验证

```bash
npm test
npm run typecheck
npm run lint
npm run books:check
npm run build
```
