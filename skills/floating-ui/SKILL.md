---
name: floating-ui
description: Floating UI 是浮层定位引擎，不是 Agent Skill。适用于 tooltip、popover、菜单、提示框等需要可靠边界处理的界面。
metadata:
  kind: repository-authored-guide
  source: https://github.com/floating-ui/floating-ui
---

# Floating UI 定位与浮层指南

> 本文件是 My-skills 仓库为该工具编写的使用指南；上游项目本身是库或工具，不将其冒充为官方 Agent Skill。

## 工作方式

先确认 React 或原生 DOM 适配包及当前版本；使用官方 middleware 处理 offset、flip、shift、尺寸和箭头；让浮层锚定真实触发器，避免手写固定坐标；为定位更新订阅并在卸载时清理；处理点击外部、Escape、焦点和触屏；在视口边缘、缩放和滚动容器中验证。

## 来源

https://github.com/floating-ui/floating-ui
