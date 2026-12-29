# 自定义版本（C-Joe1 fork）

本仓库是 [Aeroscis/dsh-workspace-manager](https://github.com/Aeroscis/dsh-workspace-manager) 的个人维护 fork，工作树基于本地维护的 **0.7.1** 源码快照（含 0.7.0 的跨工作区移动会话与 0.7.1 的侧栏启动按钮插槽修复），并叠加输入框上方移动工作区菜单。

## 相对上游的改动

- `client.js` 新增 `MoveWorkspaceControl`：显示当前会话所在工作区的名称（带原生 folder SVG 与 chevron）；点击后列出其它工作区，选择目标后调用现有 `POST /dsh-workspace-manager/api/move-session` 移动当前会话，并在按钮旁显示结果状态。
- 顶部按钮样式：高 32px，原生中性描边与悬停效果。
- 菜单 portal 到 `document.body`；打开期间按钮行横向滚动、会话滚动或窗口缩放时自动关闭，避免菜单停留在错误位置。
- 原有侧栏工作区管理面板与「移动会话」对话框不变；未修改宿主 API 行为。

### 与共享按钮行的集成（0.7.1 自定义版）

- 不再设置 `window.__dshWorkspaceMoveControl`，也不再派发 `dsh:workspace-move-control-changed`；不再依赖 `dsh-four-modes` 代管行容器。
- 首选注册到 [C-Joe1/dsh-composer-dock-row](https://github.com/C-Joe1/dsh-composer-dock-row) 声明的子 slot `c-joe1.composer-dock-row.items`（id `workspace-move`，order 10），在共享行中位于模式按钮之前。
- 未安装/未启用行插件时，自动回退到只含工作区按钮的独立栈外宿主：行宿主插入在 `.composerStack` 正前方，不改变 stack 高度和桌宠位置；空白会话照旧隐藏。
- 通过 `ctx.slots.inject` / `ctx.slots.register` 的声明生命周期自动切换；HMR 重载不重复渲染。
- 行容器的单行布局、溢出滚动条、空白会话隐藏由 `dsh-composer-dock-row` 统一负责；本仓库只保留自身按钮与回退壳样式。

## 安装（本 fork）

```sh
dsh plugin --profile desktop add github:C-Joe1/dsh-workspace-manager
dsh plugin --profile desktop add github:C-Joe1/dsh-four-modes
dsh plugin --profile desktop add github:C-Joe1/dsh-composer-dock-row
```

行插件为可选推荐项：不装它时，本插件的工作区按钮仍可单独工作并且同样不会推动 DSH-Claude-Style 桌宠；安装后与模式按钮自动合并到同一可滚动行。安装或修改后刷新 DSH 页面（HMR 场景除外）。
