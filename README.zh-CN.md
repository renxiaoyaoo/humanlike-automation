# Humanlike Automation（拟人化自动化）

English version: [README.md](README.md)

让 Agent 像真人一样操作浏览器或 App：节奏不均、鼠标沿曲线移动、逐字输入、分段滚动，会话呈分支状，而不是直奔目标。

英文为默认版本，同时提供中文版。

## 文件

- `SKILL.md` — Skill 本体，英文（默认版本）
- `SKILL.zh-CN.md` — Skill 本体，中文版
- `SKILL.bilingual.md` — 中英对照，仅供人类阅读
- `references/interaction.md` — 交互细节、等待预算、量化范围、平台说明、检查清单
- `references/sources.md` — 参考来源、规则依据、适用范围及局限性

## 安装

不用敲命令，直接跟你的 Agent 说：

```
安装 renxiaoyaoo/humanlike-automation-skill 这个 skill。
```

英文这样说：

```
Install humanlike-automation-skill from renxiaoyaoo/humanlike-automation-skill.
```

Agent 会自己完成安装。背后用的是一行命令：

```sh
npx skills add renxiaoyaoo/humanlike-automation-skill
```

手动安装也可以：

```sh
git clone https://github.com/renxiaoyaoo/humanlike-automation-skill.git ~/.claude/skills/humanlike-automation-skill
```

## 使用

适用于 Agent 代表用户操作浏览器或 App 的场景，尤其适用于已登录的社交、电商、聊天及其他账号敏感平台。

`SKILL.md` 自带 frontmatter（`name`、`description`、`license`），不需要任何平台专属的元数据文件。`skill.yaml` 仅作为 Muse 的适配器。

规则分三个等级：`MUST` / `SHOULD` / `MAY`。`MUST` 是强制规则，`SHOULD` 是默认规则，`MAY` 是弹性规则。拟人化操作是默认做法；`references/interaction.md` 中的行为参数仅为参考范围，不是经过验证的安全标准。

## 局限性

本 Skill 尚未在真实平台上做过兼容性测试，其规则属于设计判断，不是实测的平台结果。

## 协议

MIT，见 `LICENSE`。
