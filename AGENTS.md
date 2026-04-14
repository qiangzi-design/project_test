# 仓库指南

## 项目结构与模块组织
这个仓库是一个基于 Vue 3 + TypeScript + Vite 的小型待办事项应用。

- `src/todo/main.ts`：Vue 应用入口。
- `src/todo/TodoApp.vue`：主界面与状态逻辑。
- `src/todo/style.css`：页面级样式。
- `todo.html`：保留的待办页公开入口。
- `index.html`：Vite 默认入口，用于本地预览和生产构建。
- `dist/`：执行 `vite build` 后生成的产物目录。

不要手动修改 `dist/` 或 `node_modules/`。

## 构建、测试与开发命令
在仓库根目录执行以下命令：

- `npm install`：安装依赖。
- `npm run dev`：启动 Vite 开发服务器，并打开 `/todo.html`。
- `npm run build`：生成生产构建，输出到 `dist/`。
- `npm run preview`：本地预览已构建产物。

提交改动前，至少执行一次 `npm run build`，以尽早发现 TypeScript、Vue 单文件组件和打包相关问题。

## 代码风格与命名规范
使用 TypeScript 和 Vue 3 Composition API，所有文件统一保存为 UTF-8 无 BOM。

- 缩进使用 2 个空格。
- Vue 组件文件使用 PascalCase，例如 `TodoApp.vue`。
- 函数和变量使用 camelCase，例如 `addTodo`、`completionRate`。
- 类型和接口使用 PascalCase。
- 页面文案默认使用简体中文，除非已有文件明确采用其他语言。

尽量保持方法小而清晰，避免把过多逻辑直接写进模板。没有特殊原因时，样式集中维护在 `style.css`。

## 测试指南
当前仓库尚未配置自动化测试。现阶段至少完成以下验证：

- 确认 `npm run build` 执行成功。
- 执行 `npm run preview`，并检查 `/todo.html` 能正常访问。
- 手动测试新增、切换完成状态、筛选、删除、`localStorage` 持久化，以及中文输入法回车输入场景。

如果后续补充测试，建议与功能邻近放置，或统一放在 `tests/` 目录下。

## 提交与合并请求规范
当前工作区没有 `.git` 历史可参考，因此默认采用简洁的 Conventional Commits 风格：

- `feat: add IME-safe enter handling`
- `fix: preserve todo.html in production build`

提交 PR 时，请附上简短说明、主要改动点、手动验证步骤；如果涉及界面变更，附上截图。