# product-dev-decision-log

一个 Cursor Agent Skill：按议题归档产品与开发之间的讨论、最终约定和落地代码，
形成可追溯的决策账本。方便以后回溯「当时为什么这么做、后来改了哪些代码」。

## 安装

克隆到个人 Skill 目录即可跨项目使用：

```bash
git clone https://github.com/3078455271/product-dev-decision-log.git \
  ~/.cursor/skills/product-dev-decision-log
```

Windows PowerShell：

```powershell
git clone https://github.com/3078455271/product-dev-decision-log.git `
  "$env:USERPROFILE/.cursor/skills/product-dev-decision-log"
```

## 使用

在对话中说「记一笔产研决策」，或 @ `product-dev-decision-log`。

- 对齐阶段：记录产品诉求、开发讨论、方案取舍、最终约定
- 落地阶段：把分支、commit、改动文件、实现摘要追加回同一条记录

## 记录存放

决策记录写在**当前工作区**的 `.cursor/product-dev-log/YYYY-MM-DD-<短标题>.md`，
属于各项目本地内容，不提交到本仓库，也不提交到业务仓库。

## 文件

- `SKILL.md`：Skill 主体，两阶段工作流
- `template.md`：单条决策记录模板