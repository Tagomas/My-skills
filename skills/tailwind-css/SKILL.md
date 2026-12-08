---
name: tailwind-css
description: Tailwind CSS 是样式框架，不是官方 Agent Skill。使用本指南在 Tailwind 项目中快速实现一致、响应式的界面。
metadata:
  kind: repository-authored-guide
  source: https://github.com/tailwindlabs/tailwindcss
---

# Tailwind CSS 项目样式指南

> 本文件是 My-skills 仓库为该工具编写的使用指南；上游项目本身是库或工具，不将其冒充为官方 Agent Skill。

## 工作方式

先检查 package.json 与配置文件，确定 Tailwind 主版本及主题入口；优先复用项目已有的 theme tokens、组件和 class 约定；用语义化组件封装重复模式，避免在每个节点堆叠矛盾的 utility；按项目版本使用对应官方文档，特别留意 v3 与 v4 配置差异；检查窄屏、键盘焦点、对比度与 reduced-motion。

## 来源

https://github.com/tailwindlabs/tailwindcss
