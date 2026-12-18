# Tidy

一套跨 Agent 通用的**工作区整理、任务记录与产物归档 Skill**，让 AI 干活保持整洁有条理，不乱扔文件。

把零散写在 `AGENTS.md` 和各目录 `README.md` 里的归档规范抽离成一个可迁移的独立 Skill：
- **不绑定目录名与路径**：不预设任何固定目录结构或文件夹名，每台电脑可自由指定归档路径。
- **跨 Agent 兼容**：遵循标准 Agent Skills 目录结构（`skills/tidy/SKILL.md`），可直接用于 Antigravity、Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等支持 Agent Skills 的工具。
- **零外部依赖**：纯 Markdown 规范 + 本机轻 JSON 配置，首次使用自动引导初始化。

---

## 核心规范一览

1. **全程中文与命名规范**：思考、回复、对话标题、步骤清单、计划与总结一律用中文；手写的 `.md` 结论文档用中文简写命名，代码/配置/命令生成产物保持原名。
2. **简单问答不留档**：问一句「以后还会回来查吗？」——不会就在对话里答完，不建目录不写文件。
3. **先查重，再新建**：先检查本机任务根目录下是否已有同一对象的目录，有则复用追加，不建第二个。
4. **临时产物与保留产物分离**（「删了心不心疼？」）：
   ```text
   <TASK_ROOT>/<YYYY-MM-DD>-<对象>-<动作>/
   ├── README.md     目标 / 时间线 / 结论 / 证据索引
   ├── work/         一次性抓证、日志、dump、样本、临时脚本 → 可删
   └── outputs/      报告、结论文档、图表、交付物、可复用脚本 → 要留
   ```
5. **留档闭环**：需要留档的任务结束时必须更新 `README.md`，写明「结论是什么」与「证据在哪」。
6. **局部约定优先**：进入已有项目/仓库工作时，源码就地修改，局部规则优先于全局约定。

---

## 安装与迁移到其他电脑

### 方式一：通过 `skills` CLI 一键安装（推荐）

在任意电脑执行：

```bash
npx skills add mikukko/tidy
```

### 方式二：手动复制或软链

克隆仓库后，将 `skills/tidy` 软链或复制到目标电脑的全局 Skills 目录即可：

```bash
# 例如通用的 ~/.agents/skills/
ln -s /path/to/tidy/skills/tidy ~/.agents/skills/tidy

# 或直接复制到 Claude Code / Codex 等工具的 skills 目录
cp -r /path/to/tidy/skills/tidy ~/.claude/skills/tidy
```

---

## 在新电脑上配置目录（不限名字与路径）

无需修改本 Skill 或在项目里建 `README.md`，支持三种方式（按优先级从高到低）：

1. **环境变量**：`export TIDY_ROOT="$HOME/Work/Tasks"`
2. **本机配置文件**：`~/.config/tidy/config.json`（Windows 为 `%USERPROFILE%\.config\tidy\config.json`）
   ```json
   {
     "task_root": "~/Work/Tasks",
     "notes_root": null,
     "subdirs": {
       "temp": "work",
       "keep": "outputs"
     }
   }
   ```
3. **零配置开箱即用**：如果上面都没设，第一次需要建任务目录时 Agent 会主动问你一次目录路径，并自动写入 `~/.config/tidy/config.json`，之后永久生效。

更多配置示例见 [skills/tidy/references/config.md](./skills/tidy/references/config.md)。

---

## 可选：极简 `AGENTS.md` 兜底片段

由于 Skill 采用按需触发机制，若希望在新电脑上 100% 保证「全程中文」与「动手排查/落盘前必触发 `tidy`」，可将 [templates/agents-snippet.md](./templates/agents-snippet.md) 中的 4 条规则粘贴到新电脑的全局 `AGENTS.md` / `CLAUDE.md`：

```markdown
## 全局约定（Tidy）
1. 思考过程（thinking）、回复正文、对话标题、步骤清单、计划与总结一律使用中文（若当前客户端支持设置或重命名会话标题且默认标题为英文，主动改为中文）；代码、命令、路径、专有名词与报错原文保持原样。
2. 简单问答直接在对话里回答，不建目录、不写文件。
3. 每当任务涉及排查、诊断、调研、改动配置/数据、撰写报告或需要保存文件产物时，先启用 `tidy` skill 并按其流程查重、分类落盘与留档。
4. 局部项目若有自己的 `AGENTS.md` / `README.md` 约定，冲突时以局部为准。
```

---

## 仓库结构

```text
tidy/
├── README.md
├── LICENSE
├── templates/
│   └── agents-snippet.md              # 新电脑全局 AGENTS.md 极简兜底片段
└── skills/
    └── tidy/
        ├── SKILL.md                   # 核心通用 Skill
        └── references/
            ├── config.md              # 本机配置说明与多平台示例
            └── templates.md           # 任务目录 README.md 模板与生命周期清单
```

## License

MIT
