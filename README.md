# 我的 Skill 仓库

这是一个用于管理 Claude Code / Trae IDE Skills 的仓库。

## 什么是 Skill？

Skill 是 AI 编程助手的能力扩展模块，可以让 AI 更好地完成特定任务。

## 包含的 Skills

- `canvas-workspace` - 画布工作空间相关
- `explore-options` - 多方案探索
- `impeccable` - UI 设计审查与优化
- `prototype-annotation` - 原型标注
- `prototype-comments` - 原型批注
- `lark-*` - 飞书/Lark 相关技能
- `ljg-*` - 继刚个人技能库
- `dbs-*` - dontbesilent 商业工具箱

## 如何在新项目中使用

### 方法一：直接复制

```powershell
Copy-Item "d:\工作\test\my-skills\*" "新项目路径\.claude\skills" -Recurse -Force
```

### 方法二：Git Clone（推荐）

```powershell
cd 新项目路径
git clone https://github.com/你的用户名/my-skills.git .claude/skills
```

## 如何更新 Skill

1. 在项目中改进 Skill
2. 复制回这个仓库
3. 提交并推送

```powershell
cd d:\工作\test\my-skills
git add .
git commit -m "更新 xxx skill"
git push
```