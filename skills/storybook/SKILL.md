---
name: storybook
description: Storybook 是组件开发和文档工具，不是 Agent Skill。适用于需要单独查看组件状态、变体和边界情况的项目。
metadata:
  kind: repository-authored-guide
  source: https://github.com/storybookjs/storybook
---

# Storybook 组件隔离预览指南

> 本文件是 My-skills 仓库为该工具编写的使用指南；上游项目本身是库或工具，不将其冒充为官方 Agent Skill。

## 工作方式

先确认项目是否已安装 Storybook 及其框架集成，不要擅自升级主版本；为新增/修改组件覆盖默认、加载、空、错误、禁用和窄屏状态；使用真实但脱敏的示例数据；遵循项目已有 args、装饰器和测试模式；视觉验证重点看排版、焦点、对比度和交互，不把故事页误当成正式产品页面。

## 来源

https://github.com/storybookjs/storybook
