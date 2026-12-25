# TreeReplace

一个本地、离线、体积很小的文件工具箱：文本编辑、全文替换、批量重命名、正则与 AI 查询。界面用 Vite + TypeScript，文件操作全部在 Rust 侧完成。

![界面截图](artifacts/app-window.png)

## 功能

左侧栏切换六个功能区：

- **文本编辑**：启动时默认进入此工作区；打开 / 保存 / 另存文本文件（UTF-8、UTF-8 BOM、UTF-16、GBK/GB18030），带行号、当前行行号高亮、状态栏（行号 / 列号 / 字符数 / 文件路径）；可使用 Windows 资源管理器「打开方式」选择本程序把文件直接读入编辑器；查找 / 替换支持正则、区分大小写、整词匹配、仅在选区内查找、上一个 / 下一个 / 替换 / 全部替换，查找与「替换为」输入框保留历史供下拉选择，在「查找」框输入文字时会即时高亮所有匹配，按 Enter 等同于点「下一个」；另有「替换列表」，每行一条 `查找=替换` 或 `查找<Tab>替换`，行首用 `{r}`（正则）或 `{l}`（字面）明确模式，`{i}` / `{w}` 可附加，右侧 `#` 为注释；可按顺序套用或只「套用游标行」，可打开 / 保存列表文件；撤销 / 重做（含替换等程序化修改）；语法高亮可选择 无 / Markdown / HTML / CSS / JavaScript / Python / JSON（打开文件时按扩展名自动选择）；自动换行开关（行号按折行后的行对齐）；可在「软件设置」切换编辑器字体
- **全文替换**：对多个文件的内容做查找 / 替换，可按扩展名筛选，支持正则、区分大小写与整词匹配；扫描在后台分批进行并显示进度与总匹配数，可随时按「停止」中止；顶部「搜索」按钮可立即开始或重新开始扫描；顶部模式默认「仅搜索」，此时「替换为」「开始替换」「撤销上次替换」不可用，需切到「查找和替换」；结果列表下方状态栏左侧显示已添加的文件 / 文件夹路径，右侧显示扫描与匹配状态；结果行可双击用系统默认程序打开文件，行末铅笔可手动重命名文件（立即生效并记入可撤销的改名批次）；重复路径自动去重；搜索与执行统一使用 64 MB 单文件上限；清单只列出有匹配或跳过的文件及示例行；执行与撤销时显示分析 / 写入 / 还原进度；执行前把原内容备份到数据目录，可整批撤销；非 UTF-8/UTF-16/GB18030 文件跳过
- **批量重命名**：查找替换（含正则）、前缀、后缀、大小写、序号、扩展名；实时预览冲突 / 非法名 / 已存在；两阶段改名，支持链式改名、两两互换、仅改大小写；可撤销上一批；双击列表行可用系统默认程序打开文件；点行末铅笔可手动编辑该行的新名（留空恢复规则），按 Enter 或移开焦点保存，修改后仍点「执行改名」应用；顶部工具栏依次为「添加文件 / 添加文件夹 / 搜索 / 刷新 / 执行改名 / 撤销上一批 / 清空」，右端为「仅搜索 / 查找和改名」；默认仅搜索，此时执行改名和撤销上一批不可用；规则区可勾选「仅显示匹配」，只显示“查找”命中或会被改名的文件；底部状态栏左侧显示已添加路径，右侧显示汇总
- **正则与 AI**：可搜索的正则语法速查（点一下填入测试栏）；测试器列出匹配与捕获组并高亮，同时检查表达式在 Rust regex（批量改名 / 全文替换）中是否兼容；AI 查询走可配置的 OpenAI 兼容接口
- **软件设置**：外观（跟随系统 / 浅色 / 深色）、强调色、默认数据目录、AI 接口（默认占位 `https://api.deepseek.com` / `deepseek-flash`；密钥用 Windows DPAPI 加密，可测试连接或清除）、快捷键（逐项更改、冲突提示、恢复默认）
- **说明文件**：使用说明与版权信息

其它：

- 界面语言：简体中文（默认）/ 繁體中文 / English / Français，在「软件设置」里切换并记住选择
- 工作区空间：顶部独立顶栏已去掉；侧栏顶部只保留折叠按钮（程序图标与名称由窗口标题栏显示）；侧栏可用按钮或 `Ctrl+B` 折叠成图标条；侧栏底部显示快捷提示（剪切、粘贴、查找、替换、保存、侧栏、字号），随快捷键设置更新；编辑器下方的「替换列表」可折叠；`Ctrl+= / Ctrl+- / Ctrl+0` 或 `Ctrl+滚轮` 缩放编辑器字号，「帮助文档」页用同一组快捷键只缩放正文文字（左侧栏不缩放）；关闭有未保存修改的分页或退出窗口时会询问 保存 / 丢弃 / 取消
- 窗口：启动时默认最大化显示；窗口标题显示「TreeReplace - 当前页名」，例如「TreeReplace - 文本编辑」「TreeReplace - 全文替换」，切换页面或语言后即时更新
- 工作区标题：正则与 AI、软件设置、帮助文档的顶部标题直接显示在画布上（无背景、无边框），字号更大并略微缩进
- 操作提示：界面所有按钮悬停时显示操作名称；已绑定快捷键的操作同时显示当前快捷键，修改快捷键或切换语言后即时刷新；查找与替换输入框也会显示对应快捷键
- 侧栏底部：最下方居中以小字显示软件名与当前版本号（如 `TreeReplace v0.3.24`）
- 编辑工具栏：按钮依次为「新建 / 打开 / 保存 / 另存 / 撤销图标 / 重做图标 / 重置 / 跳转 / 关闭」；每个按钮悬停都会显示包含当前快捷键的提示，快捷键或界面语言变化后会即时更新；「新建」会打开新的空白分页，「重置」会恢复到上次保存内容
- 编辑器分页与会话：可同时打开多个文件分页，点击切换、点 × 关闭；关闭有未保存修改的分页或退出时会询问；下次启动会还原上次打开的文件分页（不保留未保存的内容，也不还原未命名分页）；把文件拖到编辑器可直接打开（一次可拖入多个）；「最近檔案」下拉菜单可重开最近用过的文件；工具栏「跳转」或 `Ctrl+G` 跳到指定行
- 自动缩进：编辑器按 Enter 会沿用当前行缩进；行尾为 `{` / `[` / `(` 或 Python 的 `:` 时多缩进一级；在行首输入 `}` / `]` / `)` 会自动退一级；每级默认 2 个空格（Python 为 4 个），当前缩进使用制表符时沿用制表符
- 制表与空白显示：编辑器中按 Tab 会插入制表符（Tab 字符）；工具栏的 ¶ 按钮可切换显示空白字符（空格 `·`、Tab `→`、换行 `↵`），状态会被记住；按 Enter 或 Tab 后会自动滚动，确保光标所在行可见
- 替换列表语法：每行一条 `查找=替换` 或 `查找<Tab>替换`；行首用 `{r}`（正则）或 `{l}`（字面）明确指定模式，不写模式时沿用字面替换以兼容旧列表；可附加 `{i}`（不区分大小写）、`{w}`（整词），如 `{ri}`；编辑器自动记录的替换历史会带上对应模式；替换文字后用空白加 `#` 开始的文字是注释，套用时忽略，行首 `#` 也是一整行注释；「替换列表」标题旁的 i 图标悬停可查看完整语法
- 替换列表与替换历史：替换列表区的「打开列表 / 保存列表」可读取和保存列表文件；折叠时标题栏右侧的「替换历史」与「打开列表」仍可使用，点击「替换历史」会展开列表并切到历史，打开列表后也会自动展开；打开列表后保存会直接写回该文件，首次保存会询问位置。编辑器执行过的替换会自动进入「替换历史」，可用「替换历史」按钮切回；历史默认显示在列表中并可手工编辑，打开其他列表后仍保留；在历史模式按「保存列表」会用系统对话框另存为新文件。「应用光标行」只执行光标所在的那一条替换。替换历史和查找 / 替换输入历史保存在界面偏好中，重启后仍在
- 内置说明：左侧栏「說明文件」，随界面语言切换，讲清规则、状态含义与各功能区用法
- 快捷键：在「软件设置」里逐项更改，点「更改」后按下新组合键（Esc 取消），可单项/全部恢复默认；至少需要 Ctrl/Alt 或 F1–F12，冲突会提示。修改即时生效，保存在界面偏好里（`localStorage` 的 `treereplace.shortcuts`），视图切换的 `Alt+1…6` 也可以改。文件操作默认快捷键：`Ctrl+N` 新建、`Ctrl+O` 打开、`Ctrl+S` 保存、`Ctrl+Shift+S` 另存、`Ctrl+Shift+R` 重置、`Ctrl+W` 关闭
- 大文件处理：文本超过约 12 万字符时，输入期间先显示纯文本，停顿约 0.25 秒后再重绘高亮；关闭自动换行时只渲染可视区域的高亮；超过 50 万字符的文件打开时会暂时关闭自动换行（可在工具列重新开启）；超过 400 万字符不启用高亮。撤销历史最多 100 步、总量约 2400 万字符，大文件可撤销步数会减少。阈值在 `src/views/editor.ts`（`DEFER_THRESHOLD`、`AUTO_NOWRAP_LIMIT`、`HIGHLIGHT_MAX`、`MAX_HISTORY_CHARS`）
- 后台扫描：文件夹展开、全文搜索、全文替换执行与撤销都在后台线程运行；全文搜索每批 64 个文件，界面保持可响应并显示进度
- 搜索与刷新：「搜索」会按当前条件开始或重新开始扫描（批量重命名中则重新计算新文件名），扫描中会变为「停止」；「刷新」会重新读取已添加的文件和文件夹，用于外部增删文件后同步列表。两者职责不同，因此保留为独立按钮

## 内置说明

左侧栏「說明文件」里的内容，随界面语言切换，涵盖快速开始、各功能区用法、规则含义、状态列含义、执行与撤销、注意事项、版权。

![说明面板](artifacts/view-help.png)

## 开发

需要 Rust（MSVC toolchain）、Node 22.12+（开发与测试）、WebView2 Runtime。

版本与更新记录见 [CHANGELOG.md](CHANGELOG.md)。

```powershell
npm install
npm run dev            # 只跑前端（浏览器里没有 Tauri API，仅供调样式）
npm run tauri dev      # 跑完整应用
```

## 测试

```powershell
npm test                                                 # Vitest（jsdom）：快捷键、四语词典、替换工具、列表解析/套用、替换历史、自动缩进、空白标记，43 个用例
cargo test --lib --manifest-path src-tauri\Cargo.toml    # 规则引擎、改名、文本编码、全文替换、DPAPI、启动参数，34 个用例
npm run check                                            # 前端类型检查
```

## 构建

```powershell
npm run tauri build
```

产物：

- 可执行文件 `src-tauri/target/release/treereplace.exe`
- 安装包 `src-tauri/target/release/bundle/nsis/TreeReplace_0.3.24_x64-setup.exe`

## 图标

当前应用图标源文件：`docs/icon-1024-rplc.png`（1024×1024，白字黑描边，字母 RPLC）。

- `scripts/make-icon.py` 由该源图生成 1024×1024 的 `docs/icon-source.png` 和 256×256 的 `public/logo.png`；侧栏顶部已不再显示该图标，文件保留作后续用途
- 全套平台图标由 `npx tauri icon docs/icon-source.png` 生成到 `src-tauri/icons/`
- 上一版 `docs/icon-1024-replace-华文琥珀.png`、monospace 变体 `docs/icon-1024-replace-monospace.png` 仍保留在 `docs/` 中；更早的树形图标使用 Microsoft Fluent Emoji 的「Deciduous tree」（MIT，Copyright (c) Microsoft Corporation），旧源文件 `docs/icon-fluent-tree.png` 和许可证 `docs/FLUENT-EMOJI-LICENSE.txt` 也保留在 docs/ 中供追溯。相关许可声明收录在 `THIRD-PARTY-NOTICES.md` 的 “Application icon” 一节

图标许可声明也随便携包一起分发。`docs/treereplace-logo.png` 是早期的低分辨率参考图，未用于任何产物。

## 分发 / 再发布

便携包（`TreeReplace_0.3.24_x64-portable.zip`）里除了 exe、使用说明和 `CHANGELOG.md`，还带了两个必须随包的文件：

- `LICENSE` — 本程序的许可证（MIT）
- `THIRD-PARTY-NOTICES.md` — 随二进制一起分发的 414 个 Rust 组件的版权声明与许可证全文

这两点是 MIT / Apache-2.0 / MPL-2.0 等许可证的要求，删掉再分发就不合规了。生成方式：`python scripts/audit-licenses.py`（扫描本地 crate 缓存里的许可证）→ `python scripts/make-notices.py`，打包脚本 `scripts/make-portable.ps1`。

给对方用之前值得提醒的几件事：

- **未签名**：exe 没有代码签名，Windows 会提示「已保护你的电脑 / 未知发布者」，点「更多信息 → 仍要运行」。
- **需要 WebView2**：Win11 自带；较老的 Win10 可能缺，缺了会弹错误框并写 `startup-error.log`。
- **杀软误报**：未签名的 Tauri 程序偶有误报，可加白名单。
- **图标**：当前源文件为 `docs/icon-1024-rplc.png`；旧版图标来源与 Fluent Emoji 许可证见 README 与 `THIRD-PARTY-NOTICES.md`。

以上是工程层面的整理，不构成法律意见。

## 代码结构

| 文件 | 作用 |
| --- | --- |
| `src/main.ts` | 外壳（侧栏切换、快捷键、语言）+ 批量重命名 |
| `src/ui.ts` | 通用小工具（元素获取、toast、错误文案、事件） |
| `src/theme.ts` | 浅色 / 深色 / 跟随系统、强调色 |
| `src/views/editor.ts` | 文本编辑：行号、查找替换、替换列表、打开保存 |
| `src/views/replace.ts` | 全文替换：预览、执行、撤销 |
| `src/views/regex.ts` | 正则速查、测试器、AI 查询 |
| `src/views/settings.ts` | 数据目录、AI 接口配置（密钥输入/测试/清除） |
| `src/views/help.ts` | 说明文件渲染 |
| `src/regex-ref.ts` | 四语正则语法速查数据 |
| `src/replace-utils.ts` | 全文替换的路径去重与扩展名筛选（可单测的纯函数） |
| `src/list-utils.ts` | 替换列表的注释、选项解析与套用（可单测的纯函数） |
| `src/history-utils.ts` | 查找 / 替换输入历史与替换历史列表工具（可单测的纯函数） |
| `src/api.ts` | 与 Rust 命令的类型化封装 |
| `src/i18n.ts` | 词典、语言切换、`data-i18n` 填充 |
| `src/i18n.fr.ts` | 法语词典 |
| `src/styles.css` | 主题与布局（含窄窗口下的响应式规则） |
| `public/logo.png` | 由当前图标源生成的 256×256 图标文件（侧栏已不再显示） |
| `docs/icon-1024-rplc.png` | 当前应用图标源文件（1024×1024） |
| `docs/icon-1024-replace-华文琥珀.png` | 上一版应用图标源文件（1024×1024） |
| `docs/icon-1024-replace-monospace.png` | 更早的 monospace 图标源文件（1024×1024） |
| `docs/icon-fluent-tree.png` | 旧版图标源文件（Microsoft Fluent Emoji，256×256） |
| `docs/icon-source.png` | 由当前源图生成的 1024×1024 图标工作文件 |
| `docs/FLUENT-EMOJI-LICENSE.txt` | 旧版树形图标的 MIT 许可证全文 |
| `src-tauri/icons/` | `tauri icon` 生成的全套平台图标 |
| `src-tauri/src/i18n.rs` | 消息码结构 `Msg { code, args }` 与 IO 错误映射 |
| `src-tauri/src/rules.rs` | 规则引擎（纯函数）+ 文件名校验 |
| `src-tauri/src/rename.rs` | 预览、两阶段改名、批次日志与撤销 |
| `src-tauri/src/text.rs` | 文本读写与编码（UTF-8 / BOM / UTF-16 / GBK、GB18030） |
| `src-tauri/src/replace.rs` | 全文替换：预览、备份、执行、撤销、进度 |
| `src-tauri/src/settings.rs` | settings.json 读写、AI 金钥 DPAPI 加密与迁移、数据目录 |
| `src-tauri/src/secret.rs` | Windows DPAPI 加解密 |
| `src-tauri/src/ai.rs` | OpenAI 兼容接口请求（reqwest）、测试连接 |
| `src-tauri/src/lib.rs` | Tauri 命令注册与目录遍历 |
| `scripts/make-icon.py` | 由当前图标源生成 `docs/icon-source.png` 和 `public/logo.png` |
| `scripts/screenshot.ps1` | 启动构建产物并把窗口画面存成 PNG（开发辅助） |

## 国际化

Rust 侧不拼文案，只返回消息码和参数：

```rust
Msg::of("apply.rename_failed")
    .arg(path)
    .with(io_err(&err))          // 参数本身也可以是消息，嵌套翻译
```

前端每种语言一张平表（中文与英文在 `src/i18n.ts`，法语在 `src/i18n.fr.ts`；例如 `"apply.rename_failed": "無法重新命名 {0}：{1}（本批次已復原）"`），`tMsg` 递归替换 `{0}`、`{1}`。好处是新增语言只需改前端词典，不需要在 Rust 里再维护一份对照表。

界面静态文案用 `data-i18n` / `data-i18n-ph` / `data-i18n-title` 标记，切换语言时 `translateDom()` 重刷一遍，再重渲染表格与状态栏。默认语言是 `zh-Hans`，语言选项按简体中文、繁體中文、English、Français 排列；选择存在 `localStorage["treereplace.lang"]`。安装包语言顺序为简体中文 / 繁體中文 / English / Français。

| 文本编辑 | 正则与 AI |
| --- | --- |
| ![](artifacts/view-editor.png) | ![](artifacts/view-regex.png) |

替换列表收起时，标题栏右侧仍可使用「替换历史」和「打开列表」；点击「替换历史」会展开列表并切到历史：

![](artifacts/view-editor-collapsed.png)

按 Tab 插入制表符；工具栏的 ¶ 按钮可显示空格、Tab、换行标记：

![](artifacts/view-editor-whitespace.png)

| 全文替换 | 软件设置 |
| --- | --- |
| ![](artifacts/view-replace.png) | ![](artifacts/view-settings.png) |

批量重命名（顶部工具栏可切换「仅搜索 / 查找和改名」，规则区可勾选「仅显示匹配」；底部状态栏显示已添加路径；双击某行用系统默认程序打开文件，行末铅笔可手动编辑新名）：

![](artifacts/view-rename.png)

勾选「仅显示匹配」后，只显示“查找”命中或会被改名的文件，底部同时显示当前显示数量：

![](artifacts/view-rename-filter.png)

AI 接口（默认占位 `https://api.deepseek.com` / `deepseek-flash`；API 密钥以 Windows DPAPI 加密，界面不显示；可测试连接或清除）：

![](artifacts/view-settings-ai.png)

法语界面（帮助页）：

![](artifacts/view-help-fr.png)

## 实现要点

**两阶段改名。** `a→b`、`b→c` 这类链式改动如果顺序执行会互相覆盖，因此每批先 `原名 → .~rn-<pid>-<i>`，全部成功后再 `临时名 → 目标名`。第一阶段任何一步失败，整批回滚；第二阶段失败则把该文件还原成原名并单独报告。

**仅改大小写。** `readme.md → README.md` 在 NTFS 上不能直接 rename（大小写不敏感，系统认为目标就是自己），同样走临时名中转。测试里也因此不能断言「旧路径不存在」——路径比较是大小写不敏感的。

**撤销。** 改名每批成功的 `(from, to)` 写进数据目录的 `batches\<毫秒时间戳>.json`，撤销时倒序执行同样的两阶段改名，并把日志标记为已撤销。

**全文替换。** 对每个匹配文件先整体读入、统计匹配数、生成示例行；文件列表按路径大小写不敏感去重，预览和执行使用相同的 64 MB 单文件上限。执行时先把所有原内容写入 `replace\<时间戳>.json`（含路径、编码、原文），再逐个写回，失败按文件记录，执行/还原过程通过 Tauri 事件汇报进度。「復原上次取代」读取最新一份未撤销的备份还原。

**超长路径。** 路径长度 ≥ 240 时自动加 `\\?\`（UNC 用 `\\?\UNC\`）前缀，绕开 MAX_PATH。

**AI 接口。** 使用「软件设置」里的 base URL / 模型 / 密钥调用 `{baseURL}/chat/completions`（OpenAI 兼容格式），请求在 Rust 侧用 reqwest 发出；接口地址与模型的默认占位分别为 `https://api.deepseek.com` 与 `deepseek-flash`。API 密钥用 Windows DPAPI（当前用户范围）加密后写入本机 `settings.json` 的 `aiApiKeyEnc`，旧的明文 `aiApiKey` 会在读取时自动迁移；前端只拿到「是否已设定」的布尔值，不再取得明文。软件设置页可输入新密钥（留空保留旧值）、测试连接和清除密钥。

## 已知边界

- 改名只支持同一个文件夹内改文件名，不做跨目录移动
- 序号按当前列表顺序分配，列表顺序即添加顺序（按路径自然排序）
- 拖入的符号链接会被跳过，避免目录环路
- 文本编辑器限制 8 MB，全文替换单个文件最大 64 MB；非 UTF-8/UTF-16/GB18030 文本会被拒绝或跳过；GB18030 使用 Windows 的 54936 代码页（同时支持 GBK/GB2312），无 BOM 时先按 UTF-8 严格解码，失败后再试 GB18030，并检查 NUL/控制字符以避免把二进制当文本
- AI 金钥若被复制到其他 Windows 账号或电脑，DPAPI 无法解密，需要重新输入；这是按用户与本机绑定的预期结果
- 首次启动会在 `%LOCALAPPDATA%\com.treereplace.app\EBWebView` 建 WebView2 数据目录；该位置不可写时 Tauri 的 setup 会直接 panic（例如在受限沙箱里跑）。此时可把环境变量 `WEBVIEW2_USER_DATA_FOLDER` 指向可写目录。

## 排错

**点开就闪退、没有窗口。** 启动失败会弹一个错误框，并把同样的内容写到 `%LOCALAPPDATA%\com.treereplace.app\startup-error.log`（该目录不可写时退回 `%TEMP%`、再退回 exe 同目录）。最常见的原因是 WebView2 运行时缺失或损坏——装一下 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) 再试。

**安装包报 `NSIS Error: Error writing temporary file`。** NSIS 安装器启动时需要把自己的负载解压到临时目录；如果当前用户对 `TEMP` / `TMP` 没有写权限、临时路径异常，或被安全软件拦截，会出现这个错误。可先把 `TEMP` 和 `TMP` 指向一个当前用户可写的目录再运行，或改用便携版（解压即用），也可以换一台机器或关闭安全软件后重试 NSIS 包。0.2.0 发布验证时，把 `TEMP` / `TMP` 指向工作区目录后，静默安装到临时目录、启动安装后的程序、再运行卸载程序清理文件均通过。
