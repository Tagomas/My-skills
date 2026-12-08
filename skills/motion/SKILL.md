---
name: motion-web
description: Motion 是 Web 动画库，不是单独的 Agent Skill。用于 React 中的进入/退出、布局过渡、手势和滚动动画。
metadata:
  kind: repository-authored-guide
  source: https://github.com/motiondivision/motion
---

# Motion Web 动画实现指南

> 本文件是 My-skills 仓库为该工具编写的使用指南；上游项目本身是库或工具，不将其冒充为官方 Agent Skill。

## 工作方式

先判断动效是否真的帮助理解或反馈；确认项目框架、Motion 包名和当前版本，再查看上游 API；把动效控制在短、克制、可中断范围，为 transform/opacity 优先；滚动动效不可阻断阅读或强制滚动；为 prefers-reduced-motion 提供静止或弱化版本；不引入依赖时优先 CSS transition。

## 来源

https://github.com/motiondivision/motion
