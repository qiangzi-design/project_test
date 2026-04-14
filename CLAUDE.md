# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码库中工作时提供指导。

## 项目概述

这是一个单文件的待办事项网页应用（`todo.html`），无需构建过程或依赖项。整个应用程序自包含在一个 HTML 文件中，包含内联的 CSS 和 JavaScript。

## 运行应用

直接在任何现代浏览器中打开 `todo.html` 即可。无需服务器或构建步骤。

## 架构说明

**单文件结构：**
- HTML 标记定义 UI 结构
- CSS（第 7-181 行）提供紫色渐变主题的样式
- JavaScript（第 210-272 行）处理所有应用逻辑

**数据持久化：**
- 使用浏览器 `localStorage` 持久化待办事项
- 数据结构：`[{ text: string, completed: boolean }]`
- 存储键名：`'todos'`

**核心函数：**
- `addTodo()` - 创建新的待办事项
- `toggleTodo(index)` - 标记事项为已完成/未完成
- `deleteTodo(index)` - 删除事项
- `renderTodos()` - 更新 DOM 显示当前状态
- `saveTodos()` - 持久化到 localStorage
- `updateStats()` - 更新统计数据显示

## UI 组件

- 输入框 + 添加按钮用于创建待办事项
- 动态待办列表，包含复选框和删除按钮
- 统计区域显示总计/待完成/已完成数量
- 无待办事项时显示空状态提示

## 样式说明

- 响应式设计，容器最大宽度 500px
- 渐变背景（#667eea 到 #764ba2）
- 流畅的添加和交互动画效果
- 已完成事项显示删除线和降低透明度
