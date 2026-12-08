---
name: radix-ui
description: Radix UI Primitives 是无样式 React 交互原语，不是单独的 Agent Skill。适用于弹窗、菜单、标签页、选择器等需要键盘和屏幕阅读器支持的交互。
metadata:
  kind: repository-authored-guide
  source: https://github.com/radix-ui/primitives
---

# Radix UI 无障碍交互指南

> 本文件是 My-skills 仓库为该工具编写的使用指南；上游项目本身是库或工具，不将其冒充为官方 Agent Skill。

## 工作方式

检查项目是否使用 React 及已安装的 Radix 包；优先采用项目已有版本和封装组件；遵循受控/非受控状态、正确的 Trigger/Content/Portal 结构和焦点管理；只在最外层补视觉样式，保留语义与键盘行为；验证 Escape、方向键、Tab、焦点回归、移动端触控与滚动锁定；按当前安装版本查官方文档，勿照搬过时 API。

## 来源

https://github.com/radix-ui/primitives
