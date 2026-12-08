---
name: dnd-kit
description: dnd kit 是拖放交互库，不是 Agent Skill。适用于用户明确需要排序、移动或重新编排内容的 React 界面。
metadata:
  kind: repository-authored-guide
  source: https://github.com/clauderic/dnd-kit
---

# dnd kit 拖拽交互指南

> 本文件是 My-skills 仓库为该工具编写的使用指南；上游项目本身是库或工具，不将其冒充为官方 Agent Skill。

## 工作方式

先确认需求确实需要拖拽，并检查仓库采用的 dnd kit 版本/API；优先支持键盘传感器、拖拽句柄、可见焦点和屏幕阅读器提示；实现稳定 ID、碰撞策略、拖动预览与取消回滚；为触屏与 reduced-motion 设计替代操作；只有拖放完成后再持久化顺序，并避免仅靠颜色表达状态。

## 来源

https://github.com/clauderic/dnd-kit
