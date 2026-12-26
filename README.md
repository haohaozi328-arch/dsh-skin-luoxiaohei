# 小黑森林 · DeepSeek Harness 主题

给 DeepSeek Harness 换上罗小黑主题。浅色「奶油森林」与深色「深夜森林」双主题，跟随系统深浅自动切换，让工作界面焕然一新。

> **兼容性**：已适配 **DeepSeek Harness 桌面端 App**（`desktop` profile）与命令行 `dsh web`（`web` profile），实测版本 `0.3.0-rc.5`。

## 效果

### 主界面

![主界面](./img/1.jpg)

### 对话界面

![对话界面](./img/2.jpg)

### 设置面板

![设置面板](./img/3.jpg)

## 功能

- 浅色「奶油森林」/ 深色「深夜森林」双主题，跟随系统自动切换（也可在设置页强制指定）
- 森林插画背景 + 飘落叶片动效
- 透明玻璃气泡：AI 回答与工具调用都有干净的玻璃框
- 设置面板「变色玻璃」：多彩渐变缓慢流动 + 毛玻璃模糊
- 工具调用图标（表情包）：思考 / **读取=看手机炸毛** / 写入 / 编辑 / 搜索 / 上下文注入 / **截图=拍照** / **终端·Bash=用力拍桌子** / **交付·已编辑文件=打开扇子（妥）** 各配一张小黑表情，其余工具统一用兜底小黑图标
- **独立的「小黑森林」设置页**：主题模式、背景、落叶密度、发送键 / 图标 / 首屏装饰开关、鼠标样式、恢复默认，全部即时生效
- 自定义背景：上传本地图片，压缩后只存本机
- 停用皮肤即完全还原，不影响其他功能

## 安装

### 桌面端 App

桌面端的 profile（`desktop`）由 Electron 应用独占管理，`dsh plugin --profile desktop …` 会被拒绝（`profile "desktop" is managed exclusively by the Electron application`），请走应用内安装：

1. 打开桌面端 → 左下角「设置」→「插件」
2. 从本地路径或 Git 仓库安装 `dsh-skin-luoxiaohei`
3. 装好后重启桌面端应用（皮肤是客户端插件，重启或刷新页面后生效）

也可以手动挂载：把仓库 link 进 `~/.dsh/profiles/desktop/node_modules`，并在该 profile 的 `package.json` 里把 `dsh-skin-luoxiaohei` 追加到 `dsh.profile.bundles`。

### 命令行 / 浏览器（`dsh web`）

一键安装（交给 AI 助手或任意终端）：

```sh
dsh plugin --profile web add https://github.com/haohaozi328-arch/dsh-skin-luoxiaohei.git
```

手动安装：

```sh
git clone https://github.com/haohaozi328-arch/dsh-skin-luoxiaohei.git
cd dsh-skin-luoxiaohei
dsh plugin --profile web add .
```

安装后重启 `dsh web`，刷新页面即可生效。

## 卸载

```sh
dsh plugin --profile web remove dsh-skin-luoxiaohei
```

桌面端：设置 →「插件」里移除后重启应用（手动挂载的则从 `dsh.profile.bundles` 去掉并重装依赖）。

## 使用

打开「设置」→ 左侧导航里的 **小黑森林**，插件所有选项都收在这一页：

| 选项 | 说明 |
|---|---|
| 顶部开关 | 皮肤总开关。关掉后装饰与配色全部撤下，设置页仍然保留，方便随时开回来 |
| 主题模式 | 跟随系统 / 奶油森林（强制浅色）/ 深夜森林（强制深色） |
| 背景 | 森林插画 / 纯色玻璃 / 自定义（上传本地图片，最长边压到 1920、只存本机 localStorage） |
| 落叶 | 关 / 少 / 标准 / 多，四档密度 |
| 发送键皮肤 | 发送按钮上的小黑 GIF 覆盖层 |
| 工具图标 | 工具调用行里的图标替换（含截图=拍照、终端=用力拍桌子、交付=打开扇子妥）；权限图标保持 DSH 默认 |
| 首屏形象与文案 | 欢迎页的小黑剪刀手与「小黑在森林里等你」标题 |
| 鼠标样式 | 系统默认 / 小黑拇指（输入框内保持文本光标） |
| 恢复默认 | 清空本机保存的所有皮肤设置 |

改动即时生效，不需要重启或刷新。设置保存在 `localStorage` 的 `dsh-skin-luoxiaohei:settings` 单键里，自定义背景图单独存 `dsh-skin-luoxiaohei:bg`。

## 更新记录

### 2026-12-25 · 0.3.1 · 按要求移除权限表情与三人组智能体图标

- **权限图标恢复默认**：移除权限按钮 / 权限菜单的贴图替换逻辑与 `perm-1/2/3` 素材，`仅可查看 / 工作区内修改 / 完全权限` 使用 DSH 原生图标
- **智能体图标全部删除**：移除 `agent-icon.gif`、设置项「智能体图标」及替换逻辑，侧栏品牌标识、首屏鱼形 logo、会话标题栏 / 首屏 / 输入框左侧的 Agent 预设图标恢复 DSH 默认
- 设置页原「工具与权限图标」改为「工具图标」，只作用于工具调用行；思考 / 读取（看手机炸毛）/ 截图（拍照）/ 终端（用力拍桌子）/ 交付（打开扇子妥）等工具表情保留

### 2026-12-25 · 0.3.0 · 对齐 DSH 0.3.0-rc.5：表情包全部恢复 + 新表情 + 智能体图标

DSH 0.3.0-rc.5 的打包器把 **CSS Modules 的类名格式从 `_leading_xxx`（下划线包围）改成了 `hash_leading`**（如 `DONvYq_leading`），并改写了折叠行的 DOM。皮肤里所有靠 `[class*="_leading_"]`、`[class*="_title_"]`、`[class*="_markdown_"]`、`[class*="_itemIcon_"]` 这类子串匹配的「表情包」装饰因此全部静默失配，但背景、玻璃、叶子等不依赖类名子串的装饰照常，所以表现就是「皮肤在、但表情包没了」。

- **工具行表情恢复**：匹配改成 `[class*="_leading"]`（兼容新旧格式），不再限定 `span` —— 0.3.0 折叠行（如「思考」）的 leading 是 `<button>`；展开箭头改为按 `data-icon` / class 里的 `chevron` 跳过
- **权限表情恢复**：图标类名 `_itemIcon` 兼容新 hash；触发按钮改为只认带 `triggerIcon` 的按钮，中文界面「仅可查看 / 工作区内修改 / 完全权限」与英文文案都能匹配
- **AI 正文玻璃框 / 用户气泡 / 交付卡片 / 代码块**：`_markdown_` 等旧选择器同步改成 `_markdown`
- **发送键**：补充「发送消息 / Send message / 包含“发送”」的 aria-label 匹配（0.3.0 发送键仍是 `button[aria-label="发送消息"]`）
- **新表情加入表情包**（素材在 `assets/`，均来自用户提供）：
  - `sticker-paizhao.png` ← 拍照.png（鹿野 Q 版拍照）→ 截图 / 截屏 / screenshot 工具行
  - `sticker-paizhuozi.gif` + `.png` 静态帧 ← 用力拍桌子.gif → 终端 / Bash / PowerShell / 运行命令工具行
  - `sticker-fan-tuo.gif` + `.png` 静态帧 ← Q版形象-打开扇子（扇子是有妥字）可用于保存.gif → 交付文件 / 已编辑 N 个文件 卡片
  - `tool-read.gif`（看手机炸毛，原名 `罗小黑的Q版形象-看手机炸毛.gif`，与素材逐字节一致）→ 读取 / 读取图片 / 查看图片工具行；原本就是读取图标，只是同样因失配看不到，这次一并恢复
- **智能体图标**：新增 `assets/agent-icon.gif`（用户提供的三人组 GIF 原文件，未改动）与设置项「智能体图标」；用 `data-slot` 稳定锚定替换 Agent 预设三处图标与两处品牌标识，不依赖 hash；关闭设置项或停用插件可还原
- 设置页「小黑森林」新增「智能体图标」开关；版本号 0.3.0

### 2026-11-06 · 0.2.1 · 对齐 DSH 0.2.2

DSH 0.2.2-rc.1 重写了首屏结构，皮肤的 Hero 装饰随之失效（静默不生效，不报错）：

- **首屏标题锚点**：`span[class*="headlineText"]` → `span[class*="titleGroup"] > span:first-child`（0.2.2 里标题是 `titleGroup` 下的纯文本 span，旁边是 `previewBadge`）。旧锚点保留为回退，老版本 DSH 仍然生效
- **首屏小黑插入点**：改为插到 `div[class*="_headline"]` 之前（容器 `div[class*="_stack"]`），跟着新结构走
- 复核了其余装饰锚点：AI 正文玻璃框（`_markdown_`）、用户气泡（`_bubble_` + `_userStack`）、工具行图标（`_leading_` + `[data-disclosure-row]`）、权限菜单图标（`_itemIcon_`）、发送键（`aria-label`）在 0.2.2 全部仍然命中 —— 这些类名来自 `dsh-client-ui-primitives`（打进前端 bundle，形如 `_markdown_1wejo_28`），没有被这轮重构影响
- 在 0.2.2-rc.1 的独立实例上实测：首屏小黑注入 ✓、标题替换 8 字 ✓、关掉开关还原「探索未至之境」✓、设置页与全部开关 ✓、控制台零报错

### 2026-11-05 · 0.2.0 · 设置页重做

- **修掉串页 bug**：旧版把「鼠标样式」「背景图片」两行注入 `[role="dialog"]` 里的第一个对话框，导致每个弹窗（包括非设置类弹窗）都会长出这两行。现在删掉整段 DOM 注入，改为注册到 DSH 的设置槽位 `settings.section`，只在小黑森林自己的页面出现
- **独立设置页**：新增 7 个选项（主题模式、背景来源、落叶密度、发送键 / 图标 / 首屏三个装饰开关、鼠标样式）+ 总开关 + 恢复默认，全部即时生效
- **主题模式**：皮肤样式表里的深色规则原来只认 `[data-ds-dark-theme]`，现在按设置做选择器改写 —— 强制深色改写成插件自己的 `[data-lxh-dark]`，强制浅色则整段失效
- **修掉装饰拆不干净的时序问题**：输入框晚于挂载才渲染时，发送键覆盖层由 MutationObserver 后补，而清理器只在「首次就装饰成功」时才注册，导致关掉开关后覆盖层残留。现在清理器无条件注册，并给 observer 的 rAF 回调加了拆卸守卫
- **拆卸改为逆序**：监听器先停、装饰再撤，避免拆到一半又被回调挂回去
- **构建链**：`scripts/build.mjs` 从 `scripts/client.template.js` + `scripts/parts/*` 生成 `lib/client.js`，素材从 `assets/` 读（缺了就从上一次的产物里还原），不再依赖 python

### 2026-09-24 · 适配 DSH 桌面端 `0.1.7-rc.2`

- **token 层叠覆盖**：DSH 的主题样式（`design-platform.css` 等）改为在插件样式之后注入，与皮肤同为 `body` 选择器时后者胜，90+ 个 `--dsw-alias-*` 被静默覆盖 —— 表现为森林背景消失（`AppFrame` 用不透明 `#fff` 盖住）。token 块改锚 `html body[data-dsh-luoxiaohei]`，不依赖注入顺序
- **设置面板「变色玻璃」**：锚点不再绑定构建 hash（`[role="dialog"].bi44ca_panel` → `role="dialog"`），并抬特异度压过面板自带背景，渐变与流动动画恢复
- **AI 正文玻璃框**：`[class*="gshEtW_body"] > [class*="_markdown_"]` → `[class*="_markdown_"]:not(:where([data-disclosure-row] *))`
- **工具图标**：识别本地化标题（思考 / 读取 / 写入 / 编辑 / 读取图片 / 搜索文件内容…），无专属素材的工具（运行命令 / bash / pwsh / 以后新增的）统一用兜底小黑图标；不再跳过没有标题的汇总行，同时显式跳过展开箭头
- **设置项找回**：设置面板内容容器改按结构查找（`[class*="_options"]` / `[class*="_content"]`），「鼠标样式」「背景图片」两行恢复，并补上小黑图标
- **代码块对比度**：深墨绿底配浅墨绿代码文字，`--shiki-token-*` 换成深底可读色系（对比度 1.4:1 → 12.7:1）
