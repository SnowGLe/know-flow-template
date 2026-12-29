# 更新日志（Changelog）

本模板的版本号独立于私有上游「知流（know-flow）」；每条记录注明对应的上游版本。
版本规则见 README「版本与变更」：`MAJOR` 结构不兼容 · `MINOR` 同步上游实质更新 · `PATCH` 措辞 / 纠错。

## [1.1.0] - 2026-12-29

- 同步上游知流 v2.7.3（上游未 bump 版本，仅新增「执行效率与长任务机制」一章）：新增 `references/efficiency.md` 与 SKILL.md 同名骨架节——快路径 + 持久队列、幂等阶段状态、并发写纪律、分轮长任务守护、长任务拉起与默认口径、召回只读侧车

## [1.0.0] - 2026-12-28

- 首次公开发布：由知流（know-flow）v2.7.3 通用化而来
- 内容：`SKILL.md` 主文件 + 13 篇 `references/` + `README.md` + `LICENSE`（MIT）+ `sources_watchlist.md` 模板 + 6 条 `test-prompts.json`
- 脱敏：剥离个人数据、本机路径、内部系统名与实现脚本；路径占位 `<KB_ROOT>`，业务实体占位 `<ENTITY>`，命令为 `know-flow xxx` 语义示意