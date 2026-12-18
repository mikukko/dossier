# 本机配置说明（`config.json`）

`tidy` 通过本机轻配置文件解耦规则与路径，使同一套 Skill 可以直接迁移到任意电脑，无需修改 Skill 正文或维护额外的目录 `README.md`。

## 配置文件位置

- macOS / Linux：`~/.config/tidy/config.json`
- Windows：`%USERPROFILE%\.config\tidy\config.json`

## 路径解析优先级

1. 用户在当前对话中明确指定的路径
2. 环境变量 `TIDY_ROOT`
3. 本机配置文件中的 `task_root`
4. 均不存在时：首次建任务目录前向用户询问一次，并自动创建该配置文件

## 字段定义

```json
{
  "task_root": "~/Workspace/Tasks",
  "notes_root": null,
  "subdirs": {
    "temp": "work",
    "keep": "outputs"
  }
}
```

| 字段 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `task_root` | 是 | 无 | 本机任务工作区根目录。路径和文件夹名完全任意（可叫 `Tasks`、`Archive`、`Work`、`归档` 等），支持 `~`。 |
| `notes_root` | 否 | `null` | 长期知识库 / 笔记库路径（可选）。为 `null` 时跳过沉淀步骤。 |
| `subdirs.temp` | 否 | `"work"` | 存放一次性抓证、日志、样本、临时脚本的子目录名。 |
| `subdirs.keep` | 否 | `"outputs"` | 存放报告、结论、交付物、可复用脚本的子目录名。 |

## 多场景配置示例

### 1. macOS（独立任务工作区 + 长期笔记库沉淀）

```json
{
  "task_root": "~/Workspace/Tasks",
  "notes_root": "~/Notes/Archive",
  "subdirs": {
    "temp": "work",
    "keep": "outputs"
  }
}
```

### 2. Linux 服务器 / 开发机（仅归档任务，无笔记库）

```json
{
  "task_root": "~/work/tasks",
  "notes_root": null
}
```

### 3. Windows 工作机（自定义磁盘与文件夹名）

```json
{
  "task_root": "D:/Work/Investigations",
  "notes_root": null,
  "subdirs": {
    "temp": "work",
    "keep": "outputs"
  }
}
```

### 4. 临时通过环境变量覆盖

```bash
export TIDY_ROOT="$HOME/Work/Investigations"
```

环境变量优先级高于 `config.json`，适合临时切换工作区或在容器 / CI 环境中指定落点。
