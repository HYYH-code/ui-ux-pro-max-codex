# ui-ux-pro-max-codex

用于存放适用于 Codex CLI 的 UI/UX skill（当前包含 `ui-ux-pro-max`）。

## 目录结构

- `skills/ui-ux-pro-max/`：Codex skill（含 `SKILL.md`、`scripts/`、`data/`）

## 安装到本机 Codex

### 方式 1：手动安装（离线）

如果你本机 `~/.codex/skills/ui-ux-pro-max` 已存在，先备份或删除后再执行：

```bash
cp -a skills/ui-ux-pro-max ~/.codex/skills/
```

安装后重启 Codex。

### 方式 2：从 GitHub 安装（推荐，多机复用）

使用 Codex 自带的 `skill-installer`：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <owner>/<repo> \
  --path skills/ui-ux-pro-max
```

安装后重启 Codex。

## 使用

在对话中直接提及 `ui-ux-pro-max`（或提出 UI/UX 相关需求）即可触发该 skill。
