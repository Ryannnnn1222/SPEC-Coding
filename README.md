# SPEC Coding + spec-hub 工作流

这是一套面向 Antigravity 和 Codex 的 Agent Skill。它先盘点你的代码仓库，再建立协作规则和文档中心，让你用四句口令完成需求澄清、规格冻结、开发和验收。初始化只写协作文档，保护业务代码和原有 `docs/`。

## 安装

### 通过 skills.sh 安装

准备好 Node.js 22.20 或更新版本。公开仓库发布后，在目标项目根目录运行下面的命令。请先把整个 `<你的GitHub用户名>`（包括尖括号）替换成真实用户名。

```text
npx skills add <你的GitHub用户名>/spec-hub-workflow
```

安装器会引导你选择代理和安装范围。首次试用可选择项目级，技能只在该项目中使用。[skills CLI 官方文档](https://github.com/vercel-labs/skills)

### 手动安装

复制本仓库的整个 `skills/spec-hub-workflow/` 文件夹到下表对应的安装目录。复制后，直接打开安装目录下的 `spec-hub-workflow/` 就能看到 `SKILL.md`。

| 安装范围 | 安装目录 |
| --- | --- |
| 项目级（Antigravity 和 Codex） | 目标项目根目录下的 `.agents/skills/` |
| 全局（Codex） | `~/.agents/skills/` |
| 全局（Antigravity） | `~/.gemini/config/skills/` |

`~` 表示你的用户主目录。以项目级为例，最终文件路径应为 `.agents/skills/spec-hub-workflow/SKILL.md`。[Codex 技能文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) · [Antigravity 技能文档](https://antigravity.google/docs/skills#skills-by-surface)

安装后，在目标项目新开会话并发送「用 spec-hub-workflow 初始化这个项目的 SPEC 协作流程」。也可在 Codex 用 `$spec-hub-workflow` 或在 Antigravity 用 `/spec-hub-workflow` 点名技能。若项目已有 `spec-hub/`，代理会先请你决定合并或换名。

## 文件分工

| 路径 | 用途 |
| --- | --- |
| `AGENTS.md` | 根目录协作规则，包含四阶段流程、需要你拍板的技术决定和项目自测命令。已有文件会融合补充。 |
| `spec-hub/SOUL.md` | 项目愿景、技术基调、架构红线和中文沟通偏好。后续修改需你同意。 |
| `spec-hub/TASKS.md` | 一两屏看完任务背景、当前进展和 TODO 清单。复杂任务附详细规划链接。 |
| `spec-hub/plans/` | 放进行中、待执行或待核查的规划与冻结 SPEC。核查收工后，成果摘要留在 `TASKS.md`。 |
| 原有 `docs/` | 继续存放项目原有文档。工作流可读取其中的内容，必须保护原文件。 |

## 日常口令速查

| 你在聊天里发送 | 代理会做什么 |
| --- | --- |
| `/grill-me ...` | 先看代码和文档，再分轮问关键决策，每轮最多 3 题。用你的需求替换 `...`。 |
| `拍板了，出 SPEC` | 把拍板结果写成冻结 SPEC，在 `TASKS.md` 添加链接，停下来等你审阅。 |
| `按 @<SPEC文件> 开工` | 按指定 SPEC 开发和自测，通过后标记 `[待核查]`，保留 SPEC 并给出人工核查步骤。 |
| `收工` 或 `核查通过，收工` | 人工核查满意后，保存成果摘要并清理对应的 SPEC 和链接。有多个任务时可用 `@spec-xxx.md 收工` 指定。 |

如果客户端把 `/grill-me` 当作内置斜杠命令，可点名 `spec-hub-workflow`，并在消息中用引号写出「/grill-me 你的需求」。新会话若需要明确加载项目规范，可以在消息中一并引用根目录的 `@AGENTS.md`。
