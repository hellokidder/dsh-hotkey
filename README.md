# dsh-hotkey

DSH 快捷键的统一入口。当前版本提供侧边栏对话切换；后续快捷键能力都集成在这个插件里。

npm：`@hellokidder/dsh-hotkey`

## 已包含

- **按住 Control** 时，左侧前 9 个对话行首显示 1…9 的序号；当前对话的序号使用品牌色高亮。第 10 个之后不再编号（没有能按到的键，就不显示按不到的号）。macOS 上也是 **Control**，不是 Command。
- **Control + Tab** 切换到下一个对话，**Control + Shift + Tab** 切换到上一个，均循环。
- **Control + 1…9** 直接跳转到对应序号的对话。
- **Control + J** 打开会话跳转面板：列出**全部**会话（包括折叠分组、「显示更多」里尚未渲染的行、以及其它分组），按**最近更新**排序，最新有消息的在最上面，每行右侧显示相对时间；行首序号按显示顺序 `1…n` 连续编号，所以面板第 1 行永远是最近更新的会话。打开时选中**第 1 行**（不会因为鼠标停在面板上而跳到别的行）。行内会显示会话状态：**运行中**（蓝色脉动点）、**待审批** / **计划待审** / **待回答**（黄色点）；面板开着时状态会实时变化，列表顺序仍然冻结。输入**序号前缀**（`12`）或**标题片段**过滤，`↑↓`（按住可连续移动）/ `Tab` 移动，`Enter` 打开，`Esc` 或再按一次 `Control + J` 关闭，点击任意行直接打开；关闭后焦点回到原处。
- **Option + Enter** 从任意位置把光标聚焦到当前输入框；如果主面板（设置、Review 等）盖住了会话，会先关掉面板再聚焦。
- **J / K（以及不在输入框里的 ↑ / ↓）** 滚动当前正在读的面：右侧文件预览，或对话正文。打开文件/在预览里点一下，或在对话里点一下之后，`J` 向下、`K` 向上，每次约 3 行。纯文本、代码高亮、文件树、终端和对话都适用；焦点在输入框、终端、菜单或对话框里时不接管按键。
- 编号和轮转顺序直接跟随**当前渲染出来的侧边栏行**：切换 Workspace 分组、In one list、Manual 排序、固定、折叠或归档过滤后，都会按你看到的行顺序重排。
- 归档会话、子代理会话和空的「新会话」行不参与编号。
- **双击 Option（⌥）** 打开或关闭点击提示层：整个窗口的可点击控件会在左上角显示一个字母胶囊，样式与侧边栏的 1…9 编号一致（原生快捷键暂时不展示，也不绘制外框）。提示层保持显示：每个控件显示两个字母的提示码，输入第一个字母会保留并高亮命中的提示、其余消失，输入第二个字母才点击对应控件；`Backspace` 回退，`Esc` 或点击任意位置关闭。Ctrl 只负责会话编号、轮转与 `Control+J` 跳转面板。
- 这些快捷键会出现在「设置 → 键盘快捷键」的只读分组中，便于查找。

## 平台说明

- 会话编号与轮转统一使用 **Control**；`Command+N` 完全不受影响，仍然是「新建会话」。
- 字母提示层用 **双击 Option**（Windows/Linux 上是 Alt）打开/关闭；它和 Ctrl 的会话编号/轮转互不影响，也不会和 Option+字母输入特殊字符冲突。
- macOS 的 `Control+1…9` 可能被系统「切换桌面」占用。如果数字跳转没有反应，可以在 **系统设置 → 键盘 → 键盘快捷键 → 调度中心** 关闭对应的桌面切换快捷键；`Control+Tab` / `Control+Shift+Tab` 不受影响。
- 在 Chrome / Safari 里直接打开 Web GUI 时，`Control+Tab` / `Control+Shift+Tab` 会被浏览器标签页切换占用，`Control+1…9` 和 `Control+J` 也可能被浏览器（标签页切换、下载）占用；桌面 App 更稳妥。
- `J` / `K` 不占用任何浏览器或系统快捷键；它们只在焦点不在输入框、终端、菜单或对话框里时生效，打字时不会触发滚动。
- 会话超过 9 个时，按住 Control 约 0.3 秒会在底部提示一次 `⌃J · 全部 N 个对话`，用来替代第 10 个之后缺失的编号；快速按 Control+C 这类短按不会触发。

## 安装

从 npm 安装：

```sh
dsh plugin --profile web add @hellokidder/dsh-hotkey
```

从本地目录安装（开发）：

```sh
dsh plugin --profile web add "link:/absolute/path/to/dsh-hotkey"
```

通过插件市场的「发现」安装（可选）：

DSH 目前没有官方插件市场；「发现」只读取用户添加的索引源。本仓库提供 format 1 索引，并在每次 GitHub Release 后自动更新：

```text
https://raw.githubusercontent.com/hellokidder/dsh-hotkey/main/market/index.json
```

1. 打开「插件」页，在「实验性插件」旁点「更多」，启用「自定义插件市场」。
2. 切到「发现」→「添加索引源」→ 粘贴上面的 URL。
3. 搜索 `DSH Hotkey` 并安装。

索引由 `scripts/build-market-index.mjs` 生成，格式由 `@deepseek-ai/dsh-plugin-market-index` 校验；直接 `dsh plugin add` 仍然是主安装方式。

安装后在插件管理中启用；修改 `client.js` 后刷新一次页面即可加载，如果运行在带 `pnpm run dev:web` watcher 的 checkout 中则会自动重载。

## 显示细节

- 编号占用每行标题左侧的 16px 座位；正在运行、等待审批或有未读完成状态的行会优先显示宿主的状态点，该行不显示编号。只有前 9 行显示编号，第 10 行起座位保持空白（宿主的 16px 座位仍然保留，按住 Control 不会让标题左右跳动）。
- 顺序来自会话行上的 `data-row-key="session:<id>"`，按 DOM 中的视觉顺序编号。折叠分组和「显示更多」里尚未渲染的会话不参与编号与 `Control+Tab`；侧边栏收起或处于搜索态、读不到行时，会回退到服务端默认顺序（按 Workspace 分组 + 最近使用）。
- 这是一个 DOM 依赖：如果 DSH 升级改动了会话行的 `data-row-key`，编号会退回默认顺序，需要同步更新插件；插件不会修改侧边栏 DOM。
- 提示层只扫描真正的控件（原生可交互标签、Lexical/textarea 输入框，以及 button / link / tab / menuitem / textbox 等角色），覆盖侧边栏、输入区、顶栏、设置、右侧面板、对话正文里的按钮/链接，以及菜单/下拉项的 portal。右侧轮次缩略轴（turn rail）不参与；被 aria-hidden/inert 隐藏或不可见的元素会跳过。段落、消息行这类非控件容器不会生成提示。
- 会话行本身由 1…9 编号负责，不再重复生成字母提示；折叠、隐藏或禁用的控件不显示。
- `Control+J` 面板直接复用 DSH 的菜单材质与语义 token（`--dsw-menu-surface-fill`、`--dsw-menu-backdrop-filter`、`--dsw-elevation-prominent`、`--dsw-radius-*`、`--dsh-content-font-size` 等），插件里没有硬编码颜色；主题插件只要覆盖 token，面板就会跟着换肤。
- `Control+J` 面板按**最近更新**排序：行序取会话的 `updatedAt`（就是侧边栏标题后面那个时间，等于「最后一次用户消息」或「创建时间」），最新的在最上面；Workspace 分组、置顶和折叠只影响侧边栏，不影响面板。每行右侧显示同一套相对时间（`刚刚` / `5分钟` / `3天`），让排序有据可查。
- `Control+J` 面板的状态取自宿主的 `ctx.uiSession.sessionStatus`（就是侧边栏状态点的同一个来源）：优先级与侧边栏一致，`待审批` / `计划待审` / `待回答` 高于 `运行中`，所以被挡住的会话显示为「等你处理」而不是「在跑」。列表快照在打开时冻结，但状态是订阅实时的 —— 会话在你看着面板时跑完或开始等待，徽标会跟着变，而顺序不会跳。`uiSession` 和 `uiSession.sessionStatus` 都是插件的注入依赖（后者自 DSH 0.2.2-rc.2 起是独立服务，必须在 `inject` 中单独声明），没有它们的组合里插件整体不激活。
- `Control+J` 面板的序号是**面板自己的位置号**：排序完成后按显示顺序编号 `1…n`，`1` 永远是最上面（最近更新）那行，输入 `3` + Enter 打开的就是你看到的第 3 行。它和侧边栏徽标是两套编号：侧边栏 1…9 仍然是「视觉前 9 行」的顺序号，`Control+1…9` 也仍然按侧边栏顺序跳转（插件里两个列表各自的定位方式互不干扰）。面板打开期间冻结一次快照，后台刷新不会让列表在输入时重排。
- `J` / `K` 的滚动目标按以下顺序确定：**焦点所在的右侧面板或对话 → 最后一次点击/聚焦过的面（面板或对话）→ 停靠栏标记为 active 的可见面板 → 屏幕上唯一的面板 → 对话正文**。实测中打开文件后 `document.activeElement` 常常是 `body`（停靠栏只在部分打开路径里聚焦面板），所以不能只看焦点；不按这个顺序回退，就会出现「文件明明开着但 J/K 没反应」。找到面板后，再按 `[data-textpreview-body]`、`[data-code-viewer] .cm-scroller`、`[data-code-preview] [data-code-block-content]`、`[data-files-body]`、`.xterm-viewport` 的顺序找真正的滚动容器，并在每次按键前重新校验（同一个面板从纯文本切成代码时，滚动会交给代码块内部）。滚对话时先向 `[data-conversation-scroll]` 派发一次 `wheel` 意图，让宿主的自动跟随（streaming follow）先让位，避免滚动被新输出拉回底部。输入框、终端、菜单或对话框拥有焦点时完全不接管；`↑` / `↓` 还会跳过文件树行等自带方向键导航的控件。
- 当前提示层只显示生成的字母提示，不绘制外框/背景；原生快捷键标签默认关闭，匹配逻辑保留在 `SHOW_NATIVE_SHORTCUTS` 常量后面，以后需要时可以重新打开。字母提示是插件生成的点击键，不依赖宿主的快捷键注册表；双击 Option 打开它，按住 Control 仍是对话编号与轮转。

## 与「新建会话」的关系

插件只使用 Control 组合和裸 `J` / `K`，不占用任何 `Command`/`Ctrl + N`：

- `Command+N`（macOS）和宿主默认的 `Ctrl+N`（Windows/Linux）都保持原样，「新建会话」不受影响；
- 对话轮转使用 `Control+Tab` / `Control+Shift+Tab`，直达使用 `Control+1…9`，全量跳转使用 `Control+J`；
- `J` / `K` 是阅读时的滚动键，焦点落在输入框/终端里时完全不参与，所以不会影响打字；
- 固定快捷键仍然会出现在「设置 → 键盘快捷键」中，方便查看。

## 扩展新快捷键

1. 在 `client.js` 的 `apply` 中用 `ctx.shortcuts.registerFixed({ id, label, keys, bindings, group })` 声明固定组合，用来占键并让快捷键面板可见；需要用户可改键时改用 `ctx.shortcuts.register`（与宿主已有默认组合冲突时 `register` 会抛错）。
2. 在 `window` 的**捕获阶段**监听 `keydown` 并分发动作，不要依赖 `observeFixedInput` 的 bubble 监听：编辑器和输入法可能提前 `stopPropagation`，中文输入法还会把 Shift 标记为组合态。带 Control 的组合是命令，不应被 `isComposing` 拦截。
3. 需要随快捷键状态显示 UI 时，沿用当前 `store` + `React.useSyncExternalStore` 的模式，通过槽位渲染。
4. 同步更新 `locale/en.json`、`locale/zh.json` 的插件标题与描述，以及 `client.js` 中的 `en`/`zh` 命令标签。
5. 保存后刷新页面即可；如果运行在带 `pnpm run dev:web` watcher 的 checkout 中会自动重载。修改 `package.json` 或 patch 需要重新安装。

## 开发

```sh
git clone https://github.com/hellokidder/dsh-hotkey.git
cd dsh-hotkey
node --check client.js
```

- `client.js` 是浏览器端模块（`window.__ModuleLoader__` 格式），不依赖构建工具。
- 插件清单与入口见 `package.json`、`cordis.patch.yml`，宿主半边 `index.js` 目前为空。

## 发布

```sh
npm publish --access public
git tag v0.0.3 && git push origin v0.0.3
```

## License

MIT
