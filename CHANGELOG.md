# 更新日志（Changelog）

本模板的版本号独立于私有上游「知流（know-flow）」；每条记录注明对应的上游版本。
版本规则见 README「版本与变更」：`MAJOR` 结构不兼容 · `MINOR` 同步上游实质更新 · `PATCH` 措辞 / 纠错。

## [1.3.0] - 2027-01-02

- 同步上游知流 v2.9.2（上游未 bump 版本，2027-01-01 修订了主文件与运维章）：
  - **利用台账写入纪律（单一真相源 · 单一写入口）**：写入走同一入口（持锁 + 原子替换 + 自动同步全部镜像），**禁写镜像**（写镜像会被漂移同步覆盖 → done 回滚成 pending）；多条写入路径都先写真相源 → `references/utilization.md`；SKILL.md 利用矩阵补注 + `references/pitfalls.md` 补一条
  - **召回度量与目录摘要**：召回「采纳登记」（命中 ≠ 被用，追加 adopt 事件算采纳率）；目录级 L0/L1 摘要（规则生成、0 元、离线，默认 dry-run）；下划线开头基建件不进召回 → `references/utilization.md`、`references/growth.md`
  - **动作筛选与验证次序**：tasks 硬闸 0–2 条、空泛动词开头一律丢弃、全被丢则写「无法直接嫁接」不造伪任务；改热链路先离线单测、再真跑一篇 → `references/utilization.md`、`references/governance.md`、`references/pitfalls.md`

## [1.2.1] - 2026-12-31

- 同步上游知流 v2.9.2（纯修正，不改口径）：`references/governance.md` 新增「体检与自检判据纪律」——判据要会失败（断言，退出码非 0 即失败）；汇总计数缺键时按明细现算、不得留空值；体检只读不回写；SKILL.md 治理节补一条

## [1.2.0] - 2026-12-30

- 同步上游知流 v2.9.1（含 v2.9.0 提速定型与 v2.9.1 侧车修正两批）：
  - **视觉（多模态）通道工程纪律**：能力闸先行（生成类模型打对话接口必 503）、多跳降级链与冷却窗口、必须关思考链、多图合 1 次调用 + 长边 1024 + data URL 绕防盗链、本地 token 配额闸（0 元封顶）、难题小横评选型 → `references/tri-modal.md` 新增一节，SKILL.md 三模态节补一条
  - **召回侧车漂移容忍与幽灵块防护**：尺寸按侧车自身 n 校验、只容忍尾部漂移并只补算尾部块（设上限）、幽灵块按路径复核丢弃、tail>0 必须真刷、体检给可失败判据 → `references/efficiency.md` §5 重写
  - **故障可见性**：宽泛 except 吞掉快路径造成静默降级、入口参数归一化、控制台编码硬化（U+2028/2029 等致 worker 空转）、判活判据的落定窗口 → `references/efficiency.md` 新增 §7；SKILL.md 效率骨架补两条

## [1.1.0] - 2026-12-29

- 同步上游知流 v2.7.3（上游未 bump 版本，仅新增「执行效率与长任务机制」一章）：新增 `references/efficiency.md` 与 SKILL.md 同名骨架节——快路径 + 持久队列、幂等阶段状态、并发写纪律、分轮长任务守护、长任务拉起与默认口径、召回只读侧车

## [1.0.0] - 2026-12-28

- 首次公开发布：由知流（know-flow）v2.7.3 通用化而来
- 内容：`SKILL.md` 主文件 + 13 篇 `references/` + `README.md` + `LICENSE`（MIT）+ `sources_watchlist.md` 模板 + 6 条 `test-prompts.json`
- 脱敏：剥离个人数据、本机路径、内部系统名与实现脚本；路径占位 `<KB_ROOT>`，业务实体占位 `<ENTITY>`，命令为 `know-flow xxx` 语义示意