# Changelog

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## 2.1.0 — 2026-12-11

**新增：手动设定写作用时**

- 面板新增「设定 `时 : 分 : 秒`」输入框与「应用」按钮。写入路径不是改页面文本，而是从编辑器元素的 React fiber 上溯找到计时器的 `useState`，调用它的 `dispatch` 把秒数直接置为目标值 —— 站点页脚的「已用」立即跳变，之后继续按原逻辑每秒 +1
- 新增「提交时锁定为此用时」选项：开启后拦截 `fetch` / `XMLHttpRequest`，把请求体中含 `writingTime` 字段的（`saveTask` / `submitTask` / `autoSave`）改写成设定值对应的分钟数，避免页面重新挂载、任务重新加载后被服务端旧值覆盖
- 面板新增实时「已用 HH:MM:SS」显示，与站点页脚同步刷新
- 面板展开态默认位置上移，不再遮挡「保存 / 提交」按钮；内容超出视口时面板内部滚动
- 设定值写入 `localStorage`，刷新后自动回填输入框（是否应用仍由用户点击决定）

## 2.0.0 — 2026-11-24

**重写：适配 iWrite 新版前端（Umi + antd）**

- 新版写作页编辑器由 UEditor 改为 antd `TextArea`，限制逻辑位于 React 合成事件 `onPaste` / `onDrop` / `onDragOver` 的 `preventDefault()`；旧版 `UE.getEditor(...).addListener('beforepaste', …)` 方案彻底失效
- 新方案：在 `Event.prototype.preventDefault` 层对 `paste` / `drop` / `dragover` / `dragenter` / `beforeinput` 放行，不依赖 DOM 结构与类名
- 新增悬浮工具面板（与站点新 UI 风格一致）：状态徽标、实时词/字符统计、粘贴到光标、追加到末尾、复制全文、清空正文
- 新增站点提示静音（`该作业不允许复制粘贴` / `不允许拖入内容`）
- 新增快捷键：`Ctrl+Shift+V` 强制粘贴、`Ctrl+Shift+U` 收起/展开面板
- 新增面板拖拽与位置记忆（`localStorage`）
- 新增 SPA 兼容：路由切换/重渲染后自动重新定位编辑器，元素更替后重绑监听
- 移除对 jQuery 的依赖（`@require jquery` 删除）
- 保留旧版 `/student/toSubmitTask`（UEditor）兼容钩子
- 权限收敛为 `@grant none`（必须在页面上下文才能改写 `Event.prototype`）

## 1.0.1 — 2022-04-09（上游）

- 原作者 MagicMonkey-XK 版本，基于 UEditor `beforepaste` 返回 `true`
- 参考仓库：https://github.com/MagicMonkey-XK/XKScript