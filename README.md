# session-handoff · 会话收束与任务交接

面向 Codex 的用户级 Skill：将当前会话或“旧交接文档＋新进展”整理为独立 Markdown，让完全没有历史上下文的新会话可以直接接手。

默认生成 `handoff_任务名称_YYYY-MM-DD.md`。任务已经完成时，总结最终成果、验收依据和可复用流程；没有真实遗留事项就不添加待办。

## 安装：把仓库链接发给 agent

复制下面这段话给能够读取 GitHub 并操作本地文件的 Codex agent：

```text
请安装 https://github.com/WoCer2019/session-handoff 中的 session-handoff Skill。
这是单技能仓库，SKILL.md 位于仓库根目录；请完整保留 agents/ 和 references/。
请先检查本机 Codex 实际用户级技能搜索目录，再安装到所有项目可使用的用户级目录，完成结构校验和技能识别检查。
如果使用 skill-installer，仓库为 WoCer2019/session-handoff，技能路径为 .，名称为 session-handoff，分支为 main。
如果同名技能已经存在，先说明情况，不直接覆盖。
```

本仓库根目录就是技能目录。给 agent 的链接应是整个仓库链接，而不是只有 `SKILL.md` 的 raw 链接；技能运行还需要两个参考文件。

### 使用 Codex skill-installer

也可以直接告诉 Codex：

```text
使用 $skill-installer 从 WoCer2019/session-handoff 安装 Skill，使用 --path . --name session-handoff --ref main。
```

安装器脚本的参数如下，脚本位置由 agent 按本机安装情况查找：

```text
python <skill-installer目录>/scripts/install-skill-from-github.py --repo WoCer2019/session-handoff --path . --name session-handoff --ref main
```

`--name session-handoff` 不能省略：本仓库技能路径是 `.`，需要显式指定安装后的目录名。

## 安装：直接克隆

先确认本机用户级技能目录。对使用 `$CODEX_HOME/skills` 的 Codex，若 `CODEX_HOME` 未设置，以下示例采用用户目录下的 `.codex/skills`；若实际客户端采用其他搜索路径，应使用其实际路径。

Windows PowerShell：

```powershell
$skillHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skillRoot = Join-Path $skillHome 'skills'
$skillTarget = Join-Path $skillRoot 'session-handoff'
if (Test-Path -LiteralPath $skillTarget) {
    throw "目标已存在，请先检查现有版本：$skillTarget"
}
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
git clone --branch main https://github.com/WoCer2019/session-handoff.git $skillTarget
```

macOS / Linux（Bash 或 Zsh）：

```bash
skill_root="${CODEX_HOME:-$HOME/.codex}/skills"
skill_target="$skill_root/session-handoff"
if [ -e "$skill_target" ]; then
  printf '目标已存在，请先检查现有版本：%s\n' "$skill_target" >&2
else
  mkdir -p "$skill_root" &&
    git clone --branch main https://github.com/WoCer2019/session-handoff.git "$skill_target"
fi
```

安装完成后，在下一轮消息中使用 `$session-handoff`。如果客户端的技能列表仍未更新，再打开新会话检查。

## 使用

收束当前会话：

```text
使用 $session-handoff 收束当前会话，生成可让没有历史上下文的新会话直接接手的任务交接文档。
```

整合旧交接与新进展：

```text
使用 $session-handoff，读取我指定的旧交接文档，并整合当前会话的新进展，生成可独立阅读的新版本；保留旧文件。
```

已完成任务归档：

```text
使用 $session-handoff 总结本任务的最终成果、验证依据和可复用流程。任务已完成，没有真实遗留事项。
```

可以同时指定任务名称、语言、输出目录及需要覆盖的材料范围。

## 保留哪些信息

- 任务目标、背景、用户要求、完成标准、进度、关键决策、卡点、失败经验和后续行动。
- 重要代码、命令、参数、文件路径、版本、数据库、运行环境及验证证据。
- 软件原始报错、原因、每次尝试和实际结果、最终解决方案或未解决状态、验证方法。
- 生物信息学、科研实验、数据分析、软件开发、论文与基金撰写的专项交接要素。

具体事项区分“已执行、已验证、未执行、推测、废弃”，并说明证据来自本会话观察、用户报告还是旧交接。未知信息如实标注；凭证和个人敏感信息定点脱敏。

## 仓库结构

```text
session-handoff/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── handoff-format.md
    └── domain-rules.md
```

这是文本指令型技能，没有需要安装的第三方运行依赖。它依赖 agent 在实际任务中拥有必要的材料读取与文件写入能力；不会因为安装技能而获得额外权限。

技能以 Codex 为目标。其他支持 `SKILL.md` 的 agent 可以按其客户端约定安装，兼容性需要在对应客户端验证。

## 更新

如果通过 Git 克隆安装，先检查本地改动，再在技能目录执行 `git pull --ff-only`。通过安装器复制安装的版本应先备份和核对本地修改，再按客户端支持的方式更新。
