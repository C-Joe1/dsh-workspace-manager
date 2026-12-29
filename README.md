<div align="center">
  <img src="./icon.svg" width="72" alt="dsh-workspace-manager" />
  <h1>dsh-workspace-manager <small>C-Joe1 fork</small></h1>
  <p><b>DeepSeek Harness 的工作区管理面板 + 输入框上方的「移动当前会话」按钮</b></p>
  <p>npm 包名保持 <code>@aeroscis/dsh-workspace-manager</code></p>
  <p>
    <img alt="DSH" src="https://img.shields.io/badge/DSH-0.4.x-4d6bfe?style=flat-square" />
    <img alt="fork" src="https://img.shields.io/badge/fork-C--Joe1-2ea44f?style=flat-square" />
    <img alt="license" src="https://img.shields.io/badge/license-MIT-yellow?style=flat-square" />
  </p>
</div>

> 本仓库是 [Aeroscis/dsh-workspace-manager](https://github.com/Aeroscis/dsh-workspace-manager) 的个人维护 fork，基于本地维护的 **0.7.1** 源码快照（包含 0.7.0 的跨工作区移动会话、0.7.1 的侧栏启动按钮插槽修复），并加上 C-Joe1 的输入框上方移动控件与共享按钮行集成。相对上游的完整改动见 [CUSTOMIZATIONS.md](./CUSTOMIZATIONS.md)。

## 这个 fork 的亮点

### 1. 输入框上方直接移动当前会话

在已经开始的会话里，输入框上方会出现当前工作区按钮：

- 按钮显示当前工作区名称（文件夹图标 + 名称 + chevron），高 32px、原生中性描边圆角。
- 点击后弹出其它工作区列表；选择目标后调用现有 `POST /dsh-workspace-manager/api/move-session` 移动当前会话，按钮旁显示成功/失败状态。
- 没有目标工作区、会话移动中或接口失败时都有明确提示；运行中的会话仍由宿主接口处理，不修改会话内容。
- 空白新会话不显示（使用 DSH 原生工作区选择器）；只在有会话归属的已开始会话显示。
- 菜单 portal 到 `document.body`；按钮行横向滚动、会话滚动或窗口缩放导致位置变化时菜单自动关闭。

### 2. 共享按钮行，不侵入桌宠空间

- 首选注册到 [C-Joe1/dsh-composer-dock-row](https://github.com/C-Joe1/dsh-composer-dock-row) 的子 slot `c-joe1.composer-dock-row.items`，`id: 'workspace-move'`、`order: 10`，排在模式按钮之前。
- 不再设置 `window.__dshWorkspaceMoveControl`，也不再派发 `dsh:workspace-move-control-changed`；不再依赖 `dsh-four-modes` 代管行容器。
- 未安装共享行插件时，自动使用自己的单控件栈外宿主：宿主插入在 `.composerStack` 正前方，不改变 stack 高度，因此不推动 DSH-Claude-Style 的桌宠；空白会话照旧隐藏。
- 共享行加载/卸载时通过 `ctx.slots.inject` / `ctx.slots.subscribe` 自动切换，HMR 重载不会重复渲染按钮。
- 行容器的单行布局、溢出细滚动条、空白会话隐藏由共享行插件统一负责；本仓库只保留自身按钮与回退壳样式。

### 3. 保留并整合上游工作区管理能力

- 侧栏「工作区」标题右侧的启动按钮（DSH 0.4 起走官方 `sidebar.workspaces.header.action` 插槽；0.2/0.3 旧宿主可回退标题行插入）。
- 活动自动上浮、置顶/取消置顶、拖拽排序、一键整理、移除工作区、清理空工作区、打开工作区目录、路径迁移（可连文件夹和对话一起迁移）、移动会话对话框。
- 原有侧栏管理面板与宿主 API 行为保持不变。

## 功能说明

### 侧栏工作区管理面板

- **活动自动上浮**：刚发送过人类消息的工作区升到「第一个非运行工作区」之上。打开/浏览会话、助手回复不会触发；正在运行的工作区仍在其上方。
- **置顶**：手动固定在列表最前，按勾选顺序排列；行内图钉或悬停按钮切换，已置顶行常驻小图钉。
- **拖拽排序**：每行左侧把手上下拖动；支持滚轮/贴边自动滚动、`Esc` 取消；聚焦把手后可用 ↑ / ↓ 微调一行。
- **一键整理**：按「置顶 → 运行中 → 最近发送消息 → 其余」重排一次，只在点击时执行。
- **移除工作区**：带确认并显示会话数；有会话运行时额外提示。只移除工作区注册记录，不删除会话和文件。
- **清理空工作区**：列出没有会话的工作区，确认后移除。
- **打开工作区目录**：悬停行的文件夹按钮；无桌面环境时不显示。
- **移动会话对话框**：在某个工作区行展开该工作区的会话列表，选择目标工作区后移动。只列出当前工作区可见的普通会话（不含空白新会话、subagent/side 来源与已归档会话）。移动到目标工作区后排在账目首位。
- **路径迁移**：
  - 可只改登记，或勾选「把文件夹一起搬过去」由插件搬目录（同卷 rename，跨卷复制后删除）；
  - 原目录不存在时自动变成把工作区重绑到新位置的文件夹；
  - DSH 0.4 原地更新工作区默认环境资源，工作区 id、标题、会话账目和排序位保持不变；
  - 可选择是否「把对话带过去」；需要复刻的旧会话通过官方 fork 接口迁移，无法复刻或未勾选时旧会话归档并移出工作区账目；
  - 迁移前中止该工作区当前回合；Windows 目录被占用会报错并提示先关闭终端/编辑器；失败会回滚已搬目录。

### 输入框上方的「移动当前会话」

1. 打开任意已经开始的会话。
2. 点击输入框上方的工作区按钮（显示当前工作区名称）。
3. 从菜单选择目标工作区。
4. 插件调用 `POST /dsh-workspace-manager/api/move-session`；成功后按钮旁显示结果状态，失败显示宿主返回的原因。
5. 如果没有其它工作区，菜单显示无目标提示；按钮仍可见但不执行移动。

该控件只移动当前会话的工作区归属记录，不改变会话内容、工作目录、跟随环境、置顶/归档状态，也不中断运行中的会话；移动没有撤销入口，需要时可在目标工作区再移回。

## 安装

要求：DSH（本 fork 实测环境为 DSH 0.4.x Desktop / DSH-Claude-Style 0.24.0）、Node.js `>= 22.19`（或 `>= 24`，遵循包 engines）、`dsh` CLI 可用。

```sh
# 工作区管理 + 输入框上方移动按钮
dsh plugin --profile desktop add github:C-Joe1/dsh-workspace-manager
```

推荐一起安装，使工作区按钮和模式按钮共享同一可滚动行：

```sh
dsh plugin --profile desktop add github:C-Joe1/dsh-composer-dock-row
dsh plugin --profile desktop add github:C-Joe1/dsh-four-modes
dsh plugin --profile desktop add github:C-Joe1/dsh-workspace-manager
```

安装后刷新 DSH 页面；如果按钮未出现，重启一次 DSH。开发时可以用 `dsh plugin --profile <name> add ./<目录>` 以链接方式接入当前目录，改完刷新或等待 HMR。

### 搭配关系

| 已安装插件 | 输入框上方按钮位置 | 说明 |
| --- | --- | --- |
| 仅 `dsh-workspace-manager` | 独立回退宿主 | 只显示工作区移动按钮；不推高 `.composerStack`，桌宠不动 |
| 本插件 + `dsh-composer-dock-row` | 共享行 | 与模式按钮或其他注册控件同一行，自动单行滚动 |
| 本插件 + `dsh-four-modes`，无行插件 | 两个独立回退宿主 | 两个按钮各自一行（上下排列），仍不改变桌宠位置 |
| 三个插件 | 共享行 | 工作区按钮在前（order 10），模式按钮在后（order 20） |

共享行契约：

- 子 slot：`c-joe1.composer-dock-row.items`（`list` / `session`）。
- 注册项：`id: 'workspace-move'`、`order: 10`。
- 回退入口注册在原生 `conversation.input.dock`，只在共享 slot 未声明时渲染独立回退行。
- 任何新控件不得在滚动容器内直接放非 portal 浮层；菜单需 portal 到 `document.body`（本插件的工作区菜单已满足）。

## 数据与副作用

- **工作区顺序**：写入 Host 工作区注册表 `$DSH_HOME/storages/workspace.json` 的 `global.workspaceIds`，不是只改当前页面；其他窗口共享同一顺序。
- **活动判定**：取自 DSH 会话列表的 `updatedAt`（最后一条人类提示的持久化时间），不是当前打开的会话；空白新会话和子代理会话不计入。
- **本地偏好**：活动自动上浮开关、置顶列表保存在浏览器 `localStorage`，键为 `dsh-workspace-manager:prefs:v1`。换浏览器或清站点数据后恢复默认（自动上浮开启、无置顶）。
- **移除工作区**：只删除注册表中的这项，会话不会被删除，会出现在「未分组」；重新注册同一路径不会把旧会话接回新工作区（新工作区 id）。无撤销入口。
- **路径迁移**：DSH 0.4 原地更新默认环境资源（`workspace.json` 的 `environments` 表），工作区 id 不变；0.2/0.3 走旧流程，id 可能变化并把置顶偏好换算到新 id。被归档的旧会话仍可在归档列表恢复，恢复后进入「未分组」。
- **会话目录**：会话起始目录不会随环境更新自动移动；要连对话一起搬必须保持「把对话带过去」勾选，由插件按官方 fork 接口复刻历史到新 cwd。
- **移动会话**：只改写 `workspace.json` 中两个工作区的 `sessionIds` 账目（先 `detachSession` 再 `attachSession`），不修改会话日志、cwd、`environment/change` 记录、置顶或归档集合；DSH 0.4 中已记录环境的会话不会改为跟随另一个环境。失败时宿主会尽量回滚。
- **输入框移动按钮**：调用现有 `/api/move-session`，因此副作用与移动会话相同；按钮状态只反映结果，不额外修改本地会话数据。

## 兼容性与已知限制

- DSH 0.4.x Web/Desktop 为主要实测环境；`package.json` 的 peer/engines 仍覆盖 DSH 0.2.1 到 0.4.x（含预发布），旧宿主路径以原有兼容代码为准。
- 侧栏启动按钮在 DSH 0.4 使用官方 `sidebar.workspaces.header.action` 插槽，不依赖搜索框 DOM；0.2/0.3 旧版标题行结构改变时按钮可能不出现。
- 共享行集成依赖 DSH 0.4 composer 的稳定结构（`[data-composer-seat]`、`[data-chain-overlay-fallback="conversation.composer"]`、`conversation.input.dock`）。共享行插件未安装时回退为独立栈外宿主；若连外部锚点都找不到，降级为 slot 内联渲染并输出一次警告，按钮仍可使用。
- 工作区分组只支持当前侧栏分组方式；「按工作区树」分组下顺序仍按 Host 同级顺序解释。
- 官方「视图选项 → 最近更新」只排每个工作区内部的会话，不排工作区本身。
- 移动会话只对当前工作区可见的普通会话提供；目标工作区必须存在且会话仍属于源工作区。
- 路径迁移依赖宿主可选服务 `workspaceRegistry` / `sessionQuery` / `agents`；缺失时迁移面板显式报错，其余功能不受影响。
- 当前输入框行按 LTR 布局设计；RTL 未验收。不修改 DSH 核心，也不修改 DSH-Claude-Style 私有样式。
- 本 fork 基于本地维护的 0.7.1 快照；上游仓库的发布节奏可能不同，安装本 fork 请使用 `C-Joe1/dsh-workspace-manager`。

## 开发与测试

```sh
node --check client.js
npm test
# 覆盖：活动判定、排序规则、拖动几何、路径迁移核心、旧宿主/ v3 宿主迁移、
# 打开动作、面板宽度、行内图钉、移动单个/多个会话、启动按钮插槽、兼容规则。
```

12 个离线测试脚本均通过。真实 DSH 中建议额外验证：

- 共享行中工作区按钮在前、模式按钮在后；
- 选择目标工作区后会话出现在目标工作区；
- 无目标工作区、运行中、接口失败时的提示；
- 菜单在溢出行中不被裁剪，滚动按钮行/窗口时关闭；
- 只安装本插件或没有共享行插件时，独立回退宿主不移动桌宠；
- 侧栏面板的排序、置顶、移动会话对话框与路径迁移行为无回归。

## 目录结构

```text
├── client.js            # 客户端：侧栏面板、MoveWorkspaceControl、共享行/回退注册
├── index.js             # Host 半侧：注册 /api/* 路由
├── lib/                 # 工作区排序、迁移、移动会话等 Host 逻辑
├── scripts/             # 发布与兼容性检查脚本
├── test/                # 离线测试
├── CUSTOMIZATIONS.md    # 本 fork 相对上游的完整改动
├── README.md            # 本文件
├── CHANGELOG.md
└── LICENSE              # MIT
```

## 致谢与许可

- 上游：[Aeroscis/dsh-workspace-manager](https://github.com/Aeroscis/dsh-workspace-manager)，原作者 Aeroscis。
- 本 fork：[C-Joe1/dsh-workspace-manager](https://github.com/C-Joe1/dsh-workspace-manager)。
- 配套插件：[dsh-composer-dock-row](https://github.com/C-Joe1/dsh-composer-dock-row)、[dsh-four-modes](https://github.com/C-Joe1/dsh-four-modes)。
- 许可：[MIT](./LICENSE)。
