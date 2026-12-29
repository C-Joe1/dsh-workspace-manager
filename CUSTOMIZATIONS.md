# 自定义版本（C-Joe1 fork）

本仓库是 [Aeroscis/dsh-workspace-manager](https://github.com/Aeroscis/dsh-workspace-manager) 的个人维护 fork，工作树基于本地维护的 **0.7.1** 源码快照（含 0.7.0 的跨工作区移动会话与 0.7.1 的侧栏启动按钮插槽修复），并叠加输入框上方移动工作区菜单。

## 相对上游的改动

- `client.js` 新增 `MoveWorkspaceControl`：显示当前会话所在工作区的名称（带原生 `folder-open` 与 `chevron-down-outline` 图标）；点击后列出其它工作区，选择目标后调用现有 `POST /dsh-workspace-manager/api/move-session` 移动当前会话，并在按钮旁显示结果状态。
- 组件通过 `window.__dshWorkspaceMoveControl` 暴露，并派发 `dsh:workspace-move-control-changed` 事件；配套的自定义版本 [C-Joe1/dsh-four-modes](https://github.com/C-Joe1/dsh-four-modes) 在输入框上方的 `conversation.input.dock` 行中挂载它。
- 顶部按钮样式：高 32px，原生中性描边与悬停效果；通过占位与输入卡片对齐并保留固定间距。
- 原有侧栏工作区管理面板与「移动会话」对话框不变；未修改宿主 API 行为。

## 安装（本 fork）

```sh
dsh plugin --profile desktop add github:C-Joe1/dsh-four-modes
dsh plugin --profile desktop add github:C-Joe1/dsh-workspace-manager
```

两个插件需一起使用：工作区按钮由本仓库提供，输入框上方的行由 dsh-four-modes 提供。
