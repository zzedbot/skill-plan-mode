# Plan Mode Skill for OpenClaw

一个智能的 Plan Mode 技能，在复杂任务执行前输出结构化计划并等待用户批准。

## 功能特性

- 🎯 **智能判断** - 自动识别复杂任务（重构、新功能、多文件修改）
- 📋 **结构化计划** - 包含目标、步骤、影响范围、风险评估、回滚方案
- ⏸️ **等待批准** - 计划输出后暂停，等待用户审查和批准
- ✅ **简单任务直执行** - 单文件编辑等简单任务直接执行，不触发计划模式

## 触发场景

### 必须触发 Plan Mode
- 重构/改造现有代码或功能
- 创建新功能/新文件
- 需要修改 3 个以上文件
- 涉及数据库/API/配置变更
- 用户说"先给我计划"、"plan mode"等
- 用户说"小心点"、"别直接改"等

### 不触发 Plan Mode
- 简单的单文件编辑（改一行配置、修复拼写错误）
- 信息查询类任务
- 用户明确说"直接做"、"不用计划"

## 文件结构

```
skill-plan-mode/
├── SKILL.md          # 技能定义文件
└── evals/
    ├── evals.json    # 测试用例和断言
    └── eval-report-iteration-1.html  # 评估报告
```

## 安装

将 `SKILL.md` 复制到 OpenClaw 的 skills 目录：

```bash
cp SKILL.md /zed/workspace/skills/plan-mode/
```

## 使用示例

### 复杂任务（触发 Plan Mode）
```
用户：重构一下这个配置系统，现在太乱了
AI: [输出详细计划，等待批准]
```

### 简单任务（直接执行）
```
用户：把第 10 行的 timeout 从 3000 改成 5000
AI: [直接执行修改]
```

## 评估结果

**Iteration 1 (2026-03-17)**
- 测试用例：5 个
- 断言通过率：90% (18/20)
- 核心目标：✅ 达成

详细报告：https://zedbot.kingdee.space/eval-report-iteration-1.html

## 版本

- v1.0.0 - Initial release

## 许可证

MIT
