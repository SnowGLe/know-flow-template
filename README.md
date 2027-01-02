# 知流（know-flow）· 通用知识工作流技能模板

> 把「读完就忘」变成「读完能用」的知识处理技能模板：**读取 → 求真 → 评级 → 利用 → 沉淀**。
> 从一套个人实战知识流水线抽取方法论、闸门与模板，**剥离全部个人数据、本机路径与实现脚本**后的可移植版本。
> 当前版本 **v1.3.0**（[变更记录](CHANGELOG.md) · [上游基线](UPSTREAM.json)）

---

## 这是什么

一个给 AI Agent 用的 Skill（`SKILL.md` + `references/`）：教 Agent 把外部链接、文本、音视频转成结构化归档，过真伪核验，打分评级，提炼 Aha 与可复用技能，并强制「知识被用起来」而不是囤积。

**适合谁**：用 Agent 做个人知识管理 / 研究沉淀的人；被海量链接、公众号、短视频淹没，想建「可信 + 可复用」知识链路的人。

**不包含什么**：可执行脚本、个人数据、私有配置、任何 API Key。命令写作 `know-flow xxx` 只是语义示意，实现由你接入自己的工具链（抓取 / 转写 / OCR / 检索 / LLM）。

## 目录结构

```
know-flow-template/
├── SKILL.md                     # 主文件：总纲 / 架构 / 利用矩阵 / 闸门 / SOP 骨架 / 改造清单
├── VERSION                      # 当前版本号（SemVer）
├── CHANGELOG.md                 # 变更记录（每条注明上游知流版本）
├── UPSTREAM.json                # 上游知流版本 / 指纹 / 最近同步日期
├── README.md                    # 本文件
├── LICENSE                      # MIT
├── sources_watchlist.md         # 信源清单模板（Follow Builders）
├── test-prompts.json            # 6 条行为验收用例（dev / holdout）
└── references/
    ├── README.md                # references 索引
    ├── truth-check.md           # 求真校验：L0–L3 分级、七值证据标签、两个专项核验
    ├── rating.md                # 评级：S/A/B/C、配额、软文封顶、二维评级（📌战略储备）
    ├── utilization.md           # 利用方式矩阵六路、行动台账（单一写入口纪律）、召回采纳登记、利用看板
    ├── output-contract.md       # 四类强制产出 + 质量六条 + DoD + 可复查五段
    ├── borrow-evolution.md      # 借鉴进化：三类资产、Meta-Loop
    ├── tri-modal.md             # 三模态读取：文本/音频/视频双通道/Office/视觉通道纪律/降级矩阵
    ├── efficiency.md            # 执行效率与长任务：快路径+持久队列、并发写纪律、分轮守护、侧车漂移容忍
    ├── storage.md               # 留存层级、单篇归档模板、目录结构、复盘
    ├── governance.md            # 治理四刀：常青化/召回钩子/矛盾检测/对账
    ├── growth.md                # 增长纪律：一源一卡、召回质量、膨胀告警
    ├── sop.md                   # SOP A–I 全文（动作、失败分支、CHECKPOINT）
    ├── pitfalls.md              # 避坑清单
    ├── collect.md               # 重大议题全平台采集纪律
    └── wx-video-article.md      # 公众号「正文=视频」型文章读取
```

## 快速开始（3 步）

1. **安装**：把整个目录放进你的 Agent 技能目录（例如 Claude Code 的 `.claude/skills/know-flow/`，或其他 Agent 的 skills 目录）。
2. **替换占位符**：全文替换 `<KB_ROOT>`（知识库根目录）、`<ENTITY>`（你的核心业务 / 目标实体）。
3. **接入工具**：`know-flow read / distill / recall / transcribe / review` 是语义命令——用你的脚本或现成工具实现，名字不必一致；模板只约束流程与闸门。

> 第一次使用先跑 `test-prompts.json` 里的 6 条用例，确认 Agent 的行为符合闸门（薄正文不归档、无源数字要标待核、AI 内容封顶 B、软文封顶 B、放弃方向不产动作、重复提交走重评）。

## 核心设计（五条）

| 设计 | 一句话 |
|---|---|
| **求真门禁先于利用** | 外部内容默认是「来源主张」；未过核验的 `待核 / 存疑` 不进结论位、不进执行层 |
| **评级 = 行动优先级，不是内容价值** | S/A/B/C 管「现在用不用」；高价值弱相关另打 `📌战略储备`，不因无动作丢弃 |
| **利用矩阵六路** | ①执行层 ②业务适配 ③看板 ④召回 ⑤认知反哺 ⑥行动台账——每篇至少被用一次 |
| **输出契约硬约束** | 四类强制产出字段 / 最少项 + 质量六条 + 交付验收 DoD + 可复查五段 |
| **治理与增长纪律** | 常青化 / 召回钩子 / 矛盾检测 / 对账；一源一卡、召回质量守护、膨胀告警 |

## 改造清单

1. 替换 `<KB_ROOT>`、`<ENTITY>`，把语义命令换成自己工具的真实入口。
2. 不需要哪节删哪节：不做音视频删 `tri-modal.md`；不做信源删 `sources_watchlist.md`。
3. 阈值（S+A ≤20%、抽帧 ≤12 帧、常青 90 天、卡/文比 2.0）按自己场景调整，改完在对应 references 同步。
4. 落库前先定义自己的目录结构与 frontmatter schema（见 `references/storage.md` 单篇归档模板）。
5. 给 `know-flow` 配一个本地知识库根目录即可开始——模板不依赖特定云服务或向量库。

## 设计边界（不做什么）

- 不是 RAG 框架 / 不是爬虫库 / 不绑定任何模型或存储产品。
- 不提供「一键脚本」：方法论、闸门、模板才是核心；实现随你的技术栈而定。
- 不鼓励无脑抓取：受 `collect.md` 的合规红线与低频纪律约束。

## 版本与变更

- 当前版本见 [`VERSION`](VERSION)，变更见 [`CHANGELOG.md`](CHANGELOG.md)，上游基线见 [`UPSTREAM.json`](UPSTREAM.json)。
- 版本规则（SemVer）：`MAJOR` 结构不兼容 · `MINOR` 同步上游知流实质更新 · `PATCH` 措辞 / 纠错。
- 公开模板与私有上游「知流」解耦维护：`UPSTREAM.json` 的 `upstream_version` 记录同步时的上游版本，`SKILL.md` frontmatter 的 `version` 与 `VERSION` 保持一致。
- 发布按语义化版本打 tag（`vX.Y.Z`），每个 tag 对应一条 CHANGELOG 记录。

## 许可

[MIT](LICENSE)