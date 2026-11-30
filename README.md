# AI 工程协作规则（ai-collab-rules）

> 作者：勿忘心安（GitHub: [lzitong01-wq](https://github.com/lzitong01-wq)）

一个 Agent Skill：给 AI 一套跨项目常驻的**工程协作基线**，避免「需求没问清就开干」「顺手重构三个模块」「说已完成却没验证」。

## 它能做什么

- 先确认产品目标、用户场景和成功标准，再动手
- 区分「用户目标 / 当前方案 / 可选方案 / 推荐方案」
- 架构、状态、数据、权限、依赖、路由等变更前讲清判断依据与影响范围
- 多路径时给至少两个方案对比复杂度/扩展性/风险/成本
- 文档与实现一致性、最小改动、中文解释但代码命令保留英文
- 按任务类型选择性验收（代码优先 test/lint/build）

## 怎么用

安装到你的 Agent Skills 目录，**目录名必须是 `ai-collab-rules`**（与 `SKILL.md` 的 `name` 一致）：

| 平台 | 路径 |
| --- | --- |
| WorkBuddy | `~/.workbuddy/skills/ai-collab-rules/` |
| Claude Code | `~/.claude/skills/ai-collab-rules/` |
| Codex | `~/.agents/skills/ai-collab-rules/` |

```bash
git clone https://github.com/lzitong01-wq/ai-collab-rules.git
cp -r ai-collab-rules/SKILL.md ~/.workbuddy/skills/ai-collab-rules/
```

安装后**重开会话**让技能描述生效。之后照常说话即可，说「按规则来」「老规矩」「先确认再动手」「最小改动」「按我的习惯」也会直接触发。

不触发：纯提问、只读查询、一次性临时产物。

## 文件

- `SKILL.md` — 规则全文（技能本体）
- `README.md` — 本说明
- `LICENSE` — MIT 开源声明

## 开源声明

MIT，见 [LICENSE](LICENSE)。Copyright (c) 2026 勿忘心安 (lzitong01-wq)。可自由使用、修改与商用，请保留作者署名与许可声明。
