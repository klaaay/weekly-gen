# [Web Tools Weekly Issue #698 (JS Utils, Media Tools, AI Tools)](https://webtoolsweekly.com/archives/issue-698/)

### [网络研讨会注册 - Zoom](https://us02web.zoom.us/webinar/register/5517955611253/WN_8qvbFUClSB-K_9qyj2GBvQ)

提供的正文只有 Zoom 网站的语言切换、辅助功能与版权/隐私页脚，未包含任何可摘要的文章内容，因此无法提取事件、核心变化或技术细节。

- ⚠️ **内容不足**：正文仅有 Zoom 网站导航、语言选项和版权页脚，没有产品发布、版本号、功能机制或限制条件等可供整理的信息。

### [GitHub - namipsg/liquid-glass-forge：面向原生 HTML 控件的开源 WebGL2 与 CPU 玻璃折射效果，支持 Vanilla JS、React、Vue 和 Angular。 · GitHub](https://github.com/namipsg/liquid-glass-forge)

Liquid Glass Forge 发布 0.1.0-rc.1 实验性 npm 预览，提供面向普通 HTML 控件的开源 WebGL2 与 CPU 玻璃折射渲染能力，支持 Vanilla JavaScript、React、Vue 和 Angular；它通过可读图像、canvas、视频或像素源弯折控件背后的内容，同时保留原生 DOM 交互与材质回退。该项目以 MIT 许可发布，由 Nami Poursafargholi（Zenixev）创建，是受 Apple Liquid Glass 启发的独立项目。

- 🚀 **实验预览**：共享版本 0.1.0-rc.1 的 npm 包已发布，但标记为 experimental；需固定精确版本，并针对自己的源、布局和目标设备测试。
- 🧩 **核心机制**：使用 WebGL2 与 CPU 光学实现折射、模糊、色散、着色和边缘光，作用于显式像素源；CPU 渲染支持可选 worker 和受限更新速率。
- ♿ **原生控件**：光学层仅作装饰，按钮、输入框、链接和文本仍留在 DOM 中，保持正常键盘操作与无障碍行为。
- 🎨 **材质回退**：当光学源不可用或界面需要更高对比度时，可改用 CSS backdrop 材质或不透明表面。
- 📦 **包组成**：共享 0.1.0-rc.1 的包包括 @liquid-glass-forge/core、cpu、dom、webgl、react、vue 和 angular，分别覆盖契约、CPU 光学、DOM 主机与可读源、WebGL2 渲染及框架集成。
- 📊 **性能记录**：Galaxy A04s 上单个 320×180 CPU worker surface 的 p95 完成间隔为 34.3–34.8 ms；四个 640×360 WebGL2 屏外输出的 p95 批处理时间为 13.5–16.3 ms；Apple M4 Mac 上四个适配器运行动态 worker 负载 30 分钟，每适配器超过 53,000 帧，p95 完成间隔 34.9 ms；这些是历史负载测量。
- ⚠️ **限制与状态**：API 稳定性、持续性能和广泛设备认证仍待解决；SwiftShader 及后续 A04s 运行未达到时间限制；公开 showcase 使用当前仓库构建，可能包含领先于 npm 包的光学工作；iPad 示例基于 Simulator 研究，物理设备认证待完成。
- 🔮 **路线图**：后续计划包括基于 Forge 的 Web UI 库 ENUI（从玻璃按钮和分段控件等开始）、Flutter 的 Dart 实现以及 Kotlin 实现；各预览的发布日期和支持平台将随预览文档说明。

### [GitHub - miseryco/shaderpad：一个轻量级、无依赖的库，可减少编写片段着色器时的样板代码。· GitHub](https://github.com/miseryco/shaderpad)

ShaderPad 是一个轻量、无依赖的片段着色器库，面向 WebGL2 片段着色器开发，提供 uniform/纹理管理、鼠标与尺寸交互、渲染循环和历史缓冲，减少样板代码；它通过可选插件扩展导出及基于 MediaPipe 的人脸、姿态、手部和图像分割能力，并以 MIT 许可开源。

- 🚀 **安装与脚手架**：可通过 `npm install shaderpad` 安装；`npm create shaderpad@latest` 会交互式生成全屏 starter，官方提供 basic、LYGIA、face tracking、pose tracking、hand tracking、segmentation 等在线模板。
- 🧩 **Uniform 管理**：`initializeUniform(name, type, value, options?)` 支持 `float`、`int`、`uint`，向量以数组传入；数组需 `arrayLength`，`updateUniforms(updates, { startIndex })` 可局部更新。内置 `u_time`、`u_frame`、`u_resolution`、`u_cursor`、`u_click`、`v_uv`，以及设置 `history` 后的 `u_history`、`u_historyFrameOffset`。
- 📦 **纹理接口**：`initializeTexture(name, source, options?)` 接受图片、视频、画布或 `{ data, width, height }` 类型数组，可配置 `history`、`preserveY`、`internalFormat`、`format`、`type`、`minFilter`、`magFilter`、`wrapS`、`wrapT`、`colorSpace`；`updateTextures` 支持整体更新和带 `isPartial`/`x`/`y` 的局部更新。类型数组需按 WebGL 自下而上方向提供，`preserveY` 对其无效。
- ⚙️ **渲染生命周期与事件**：`play(onPreStep?)` 启动循环，`step` 推进一帧并更新 `u_time`、`u_frame` 和历史，`draw` 只渲染而不更新这些状态；另有 `clear`、`clearHistory`、`pause`、`rewind`、`reset`、`destroy`。`StepOptions` 含 `skipClear`、`skipHistory`，并支持用 `on`/`off` 监听 `updateResolution`、`play`、`pause`、`reset`、`destroy`、`preStep`、`postStep`、`preDraw`、`postDraw` 以及初始化/更新事件。
- 🔄 **历史缓冲**：构造参数 `history: number` 保存最近帧，以 ringbuffer 暴露为 `sampler2DArray`，配合 `u_historyFrameOffset` 访问；默认精度 `RGBA8`，高精度可用 `internalFormat: 'RGBA32F'`、`type: 'FLOAT'`，需 `EXT_color_buffer_float`。单个纹理也可设置 `history`，生成 `u_webcamFrameOffset` 等偏移 uniform。
- 🛠️ **插件机制**：插件是传入 `plugins: [...]` 的普通函数，在片段着色器编译前接收 `ShaderPad` 实例和 `PluginContext`，可注入 GLSL、监听生命周期、发出命名空间事件并用 `updateTexture` 发布纹理；插件安装、处理函数和 GLSL 注入顺序稳定，直接操作共享 GL 状态后需恢复。
- 💡 **辅助与导出**：`helpers()` 插件注入常用 GLSL 并自动注入 `u_resolution`；也可按需导入 `shaderpad/helpers/*.glsl`。`shaderpad/util` 提供 `toBlob(shader, options?)` 和 `save(shader, filename?, text?, options?)`，序列化前渲染当前帧，`save` 默认使用 Web Share API，`preventShare: true` 可强制下载。
- 🧠 **MediaPipe 视觉插件**：`face`、`pose`、`hands`、`segmenter` 插件基于 MediaPipe，需安装 `@mediapipe/tasks-vision`，默认 delegate 为 `GPU`。`face` 默认 `maxFaces: 1`，总计 480 个 landmark；`pose` 默认 `maxPoses: 1`，每姿态 39 个 landmark（33 标准 + 6 自定义）；`hands` 默认 `maxHands: 2`，每手 22 个 landmark（含 `HAND_CENTER`）；`segmenter` 默认自拍分割模型，`outputConfidenceMasks` 默认 `false`，此时置信度恒为 1。
- 📱 **自适应画布**：`autosize` 插件用 `ResizeObserver` 自动更新画布分辨率，`scale` 默认当前 `devicePixelRatio`，可设为 `1` 匹配 CSS 像素，`target` 默认 HTMLCanvasElement 为画布自身、OffscreenCanvas 为 window，`throttle` 默认 33ms。
- 🌐 **画布与颜色空间**：构造参数 `canvas` 可传入现有画布、尺寸对象或 `null` 进入 headless 模式；`cursorTarget` 指定鼠标/点击监听元素或 `window`，坐标按边界框归一化到 [0,1]；`colorSpace: 'display-p3'` 可启用广色域管理，作用于绘制缓冲和内部渲染纹理，纹理上传时对 DOM 图像源生效，类型数组纹理不做颜色转换。

### [修订](https://revise.js.org/)

这组示例集中展示基于 Crank 的 `@b9g/crankeditable` 如何用 `Editable` 与 `EditableState` 把 `contenteditable` 区域做成可编程编辑器：状态保存整段文本，按行拆分并用 `state.keyer.keyAt(cursor)` 生成稳定 key，再结合 `data-content`、`data-contentbefore`、自定义 `content-area` 以及键盘和选区处理，支持撤销重做、行内高亮、表情替换、引用块和待办列表等编辑模式。

- 🧩 **核心机制**：`EditableState` 保存 `value`，`onstatechange` 触发 `this.refresh()`；渲染时按换行符拆行并去掉末尾空行，游标累加 `line.length + 1` 后调用 `keyAt`，为每行提供稳定 key，便于增量更新和编辑态维护。
- 🛠️ **最小可用**：`SimpleEditable` 使用 `<pre contenteditable="true" spellcheck="false">` 配合 `Editable`，支持 Ctrl/Cmd+Z 撤销重做，是示例中最小配置。
- 📦 **纯文本模式**：`PlainEditable` 把完整 `state.value` 作为单个文本节点渲染，不拆行、不设 key，换行符保留在文本内部，适合无需行级结构的场景。
- 🎨 **行内高亮**：Rainbow 对每行字符加 `span` 循环着色；Social Highlighting 用正则匹配 `#hashtags`、`@mentions` 和链接并渲染成 `<a>`；Code Editor 用简单正则 tokenizer 高亮 `function`、`const`、`return` 等关键字。
- 🔧 **非文本内容**：Twemoji 用 `@twemoji/parser` 把 emoji 转为带 `data-content` 的 SVG 图片，并需注册 `content-area` 自定义元素；`data-content` 用于可编辑区中的替换内容，`data-contentbefore` 用于块引用前缀 `>` 与待办前缀 `- [ ]`/`- [x]`。
- ⚙️ **键盘与选区**：引用块和待办示例在 `keydown` 中处理 Enter/Backspace：通过 `content-area` 的 `selectionStart/selectionEnd` 判断光标，必要时 `preventDefault()`，调用 `state.setValue(..., 'user')` 并 `setSelectionRange` 保持光标位置；空前缀可删除，回车可延续前缀。
- ✅ **待办交互**：Todo List 用 `- [x] ` 或 `- [ ] ` 前缀渲染复选框，点击复选框改写对应行前缀并刷新，完成项加删除线并降低透明度，体现 `data-contentbefore` 与自定义控件组合。

### [确认你不是机器人！](https://forge.sciactive.com/sciactive/thumbelina)

提供的页面是 Anubis 的反机器人 Proof of Work 挑战页，当前因 JavaScript 未能加载而无法通过验证；页面提示服务器可能过载并建议刷新，同时说明该机制通过浏览器计算替代人工 CAPTCHA，但要求现代 JavaScript，无 JS 方案仍在开发中。

- 🛡️ **反爬验证**：页面由 Anubis 提供机器人及恶意请求防护，形式类似 CAPTCHA，但验证任务交给浏览器计算。
- 🧩 **Proof of Work**：浏览器需完成一项 Proof of Work 计算任务，通常几秒内完成，通过后获得网站访问权限。
- ⚠️ **加载失败**：Anubis 的 JavaScript 未能加载，页面提示服务器可能过载，需要刷新页面重试。
- ⚙️ **兼容要求**：需要通过现代 JavaScript 特性完成挑战；JShelter 等会禁用相关特性的插件需在该域名关闭，无 JavaScript 的解决方案仍在开发中。
- 📦 **版本信息**：网站运行 Anubis `v1.28.2`，由 Techaro 提供。

### [Better-Notify — 面向 Node.js 与 Bun 的类型化通知](https://better-notify.com/)

Better-Notify 发布面向 Node.js 与 Bun 的开源 MIT 类型安全通知库，以代码中的 catalog 统一定义并发送邮件、WhatsApp、SMS、Telegram、Slack、Discord 等通知；它不提供 SaaS 仪表盘，强调端到端类型、渠道无关管线、可组合中间件与多传输故障转移，并新增将 catalog 暴露为 MCP 工具供 AI 代理调用的能力。

- 🚀 **开源发布**：Better-Notify 以 MIT 开源库形式发布，无注册、无 dashboard、无 vendor lock-in；CLI `npx create-better-notify@latest` 可生成含路由、transport 和模板的项目，支持 Node.js、Bun、Cloudflare Workers 与 Vercel，要求 Node 22+ 且仅 ESM。
- 🧩 **类型化目录**：通过 `createNotify` 定义 channels，`notify.catalog` 声明命名路由，使用 `email()`、`whatsapp()`、`telegram()` 等 builder 配合 Standard Schema 输入和 subject/body/template；`createClient` 按 channel 绑定 transport，调用 `client.welcome.send({to,input})` 时 TypeScript 能推导 `input` 结构，例如 welcome 需要 `{ name: string }`。
- 📦 **渠道与传输**：渠道以独立包提供：Email `@betternotify/email` 支持 React Email、MJML 或普通函数及 Resend、Cloudflare、SMTP、Mailchimp 等；WhatsApp `@betternotify/whatsapp` 经 Meta Cloud API 发送文本、媒体、模板和交互按钮；SMS 走 Twilio；Telegram 走 Bot API；Discord 走 Webhook；Slack 走 Bot API、Block Kit、Threads；Zapier 走 Webhooks；自定义渠道用 `defineChannel()`。Push 标为 soon，计划支持 APNs、FCM、Web Push。
- 🔄 **统一管线**：每次发送统一经历 validate、render、middleware、transport、result 五阶段；`onBeforeSend`、`onExecute`、`onAfterSend`、`onError` 等 hooks 只观察，限流、重试、去重、日志等 middleware 可改变是否发送；`multiTransport` 组合 failover、round-robin、race、parallel、mirrored 策略。
- 🛡️ **输入验证**：输入采用 Zod、Valibot 或任意 Standard Schema，在任何副作用前验证；middleware 可包裹任意 send 并复用 rate limit、retry、dedupe、log 等原语；provider failover 带健康检查和重试感知。
- 🧠 **AI 原生**：catalog 可暴露为 MCP 工具，Claude、Cursor、Copilot 等代理能通过 Model Context Protocol 发现并调用 `transactional.welcome.send` 和 `transactional.welcome.render`，还可读取 `notifications://recent` 与 `notifications://stats`；支持 stdio 或 HTTP（bearer auth、streaming），代理发送仍走同一 middleware、hooks 和 failover 管线。
- 📈 **选型对比**：定位介于 Novu、Knock、Courier 等云通知平台与手写 `sendEmail()` 之间：代码库内定义、catalog 到 sender 的端到端类型、`multiTransport()` 多 provider failover、单路由多 channel 共享管线、副作用前 Standard Schema 验证，且 MIT 免费、无 vendor lock-in。
- 🗓️ **版本动态**：2026-05-14 公告称新增 Web Push、GitHub notifications、Autosend、Selligent、OneSignal 等 transport，并带来 Bun runtime 支持与 catalog channel inference；2026-05-10 为 Better-Notify 初次发布。

### [GitHub - dsherret/ts-morph：用于静态分析和程序化代码更改的 TypeScript Compiler API 封装。· GitHub](https://github.com/dsherret/ts-morph)

ts-morph 是面向 TypeScript Compiler API 的封装库，目标是让开发者以更简便的方式对 TypeScript 和 JavaScript 代码进行静态分析与程序化修改；该仓库同时是 ts-morph 及相关项目的 monorepo，提供主包、快速接入 Compiler API 的辅助包以及 AST 查看器等配套资源。

- 🧩 **核心定位**：`ts-morph` 封装 TypeScript Compiler API，简化以编程方式导航和操作 TypeScript、JavaScript 代码，适用于 AST、代码生成和静态分析等场景。
- 📦 **包组成**：仓库为 monorepo，包含 `ts-morph` 主包和 `@ts-morph/bootstrap`；后者是用于快速完成 Compiler API 初始设置的独立库。
- 📚 **配套资源**：提供 TypeScript AST Viewer，并在 `docs` 等目录维护文档；仓库主题覆盖 `ast`、`code-generation`、`javascript`、`static-analysis`、`typescript`。
- 📈 **社区状态**：仓库获得约 6.2k stars、255 forks，累计 2,364 次提交；当前显示 273 个 issues 和 17 个 pull requests。
- ✅ **开源许可**：项目采用 MIT 许可证。
- ⚠️ **信息范围**：该页面是仓库主页与 README，未列出具体版本号、发布日期或最近功能变更，摘要聚焦项目定位、包组成和维护状态。

### [Radashi 简介 | Radashi](https://radashi.js.org/)

Radashi 是面向现代 JavaScript 和 TypeScript 开发者的实用函数库，以 TypeScript 类型安全、轻量 tree-shaking、可定制和社区协作为核心，作为 Radash 的继任者试图用精选函数与统一平台改善工具库的碎片化和使用体验。

- 🧩 **TypeScript 优先**：库以 TypeScript 为核心，函数类型定义可提前捕获错误；文中用 `castArray` 和 `chain` 的复杂类型与多重重载展示类型推导和链式调用的安全性。
- 🎯 **select 函数**：用于在一次 `reduce` 中同时过滤和映射数组，省略条件时保留所有非空映射结果；示例 `select([1,2,3,4], x=>x*x, x=>x>2)` 得到 `[9,16]`，版本标注为 12.1.0。
- 🔗 **objectify 函数**：将数组按 `getKey` 和可选 `getValue` 映射为字典，示例把员工数组转为 `{101:75000,102:82000,103:68000}`。
- 🔧 **defer 函数**：在同一作用域注册清理函数，函数成功或失败退出时都会执行；可多次注册，示例用于关闭文件句柄或清理临时表与备份文件。
- ⚡ **轻量打包**：库完全可 tree-shake，只包含实际使用的函数；文中以 Lodash 的 `mapValues` 压缩后约 16.6 kB 作对比，强调 Radashi 函数体积更小。
- 🛠️ **扩展与社区**：提供模板仓库，可添加自己的函数并方便地贡献回社区；项目采用开放流程和定期更新，依赖贡献与新想法，并试图解决工具库的中心控制、定制和碎片化问题。
- 🧭 **核心价值**：以 purposeful design、simplicity、pragmatism、innovation 作为设计原则，强调有用、轻量和跟进新需求。

### [GitHub - WebReflection/file-tree：一个用于 Web 的文件树组件 · GitHub](https://github.com/WebReflection/file-tree)

WebReflection 的 `@webreflection/file-tree` 是一个面向 Web 的轻量级文件树自定义元素，受 Geist UI File-Tree 及图标启发，采用纯原生 JavaScript、零依赖并附带 TypeScript 类型定义。组件通过 `<file-tree>` 提供嵌套文件夹和文件、点击与右键交互、键盘导航和异步加载状态，适合在 Web 应用中快速嵌入可查询、可操作的文件树界面。

- 🚀 **组件发布**：提供基于自定义元素 `<file-tree>` 的文件树组件，支持嵌套文件夹和文件、点击与右键操作、键盘导航，使用零依赖的纯原生 JavaScript 并附带完整 TypeScript 类型定义。
- 🧩 **树与文件夹模型**：`Tree` 继承 `HTMLElement` 并实现 `Folder` 接口；`Folder` 提供 `name`、`type`（固定为 `folder`）、`size`（字节）和 `items`（别名 `files`）。`Tree` 和 `Folder` 均支持 `append`、`remove`、`rename`、`update`。
- 🎯 **事件详情**：点击或右键会派发 `CustomEvent`，`detail` 包含 `action`（文件夹为 `open`/`close`，文件为 `click`）、`folder`、`originalTarget`（对应的 `<li>`）、`owner`（父文件夹）、`path`（Web 兼容路径）和 `target`（`File` 或 `Folder`）。调用 `preventDefault()` 可阻止后续逻辑或默认右键菜单。
- ⚡ **异步加载**：在 `click` 监听器中可调用 `event.waitUntil(Promise)` 异步获取文件夹或文件内容，界面会提示等待，并在 Promise 完成后结束加载；示例通过 `fetch('/api/files/${target.name}')` 加载 JSON，再按 `type` 追加 `Folder` 或 `File`。
- 🧭 **路径查询**：`Tree` 的 `selected` 返回最后选中的 `Item`，`items`（别名 `files`）列出全部项目；`query(path)` 可按 `some/path/file.txt` 形式返回从根到目标的扁平项目列表，找不到路径时返回 `null`。`Tree` 的 `rename`、`update`、`remove` 也允许直接传路径字符串。
- 📦 **File 扩展**：`File` 继承原生 `File` 类，构造函数为 `new File(content, name, options?)`，支持单个或数组内容、自动清理文件名，并可按扩展名推断类型或通过 `options.type` 覆盖；例如 `README.md` 推断文本类型，`logo.png` 可显式指定 `image/png`。
- 📚 **HTML 初始化**：可直接在 `<file-tree>` 内使用嵌套 `<ul>`、`<li>` 和 `<button>` 构建初始文件树，并通过 `data-bytes`、`data-type`、`folder opened` 等属性或类名补充文件大小、类型和展开状态。
- 🌐 **兼容与许可**：支持 Chrome 67+、Firefox 63+、Safari 11.1+ 和 Edge 79+；Geist UI 图标在 MIT 许可下略有修改，项目其余部分同样采用 MIT 许可，作者为 Andrea Giammarchi。

### [成品级无障碍图表，任何页面和任何代理都能通过一个 script 标签或一份经过验证的 JSON 配置添加 | Britecharts](https://britecharts.github.io/britecharts/)

Britecharts 发布 v3，主打“成品图表而非图表语法”：选择图表并传入数据，即可获得内置 tooltip、动画、加载状态和导出的成品，且默认免费提供无障碍能力。v3 新增主题与暗色模式、SVG/PNG 导出、JSON Schema 校验和面向编码代理的支持，并迁移到 TypeScript、D3 v7 与三个可 tree-shake 的包。

- 🚀 **发布 v3**：提供开箱即用的图表，内置 tooltip、动画、加载状态和导出，所有图表共享同一套 API 词汇，减少用错方式；使用 Britecharts 的 Web 与 React 用户可直接受益。
- ♿ **默认无障碍**：图表默认为屏幕阅读器命名，提供可读的数据表格，支持键盘导航且 tooltip 跟随焦点，同时启用减少动态效果和 Okabe–Ito 色盲安全调色板。
- 🧩 **统一接入**：可通过 CDN 上的普通 D3.js 单 script 标签、任意框架 wrapper 或 React 使用；图表也可描述为 JSON spec，并由 schema 校验，适合人工或编码代理生成。
- 🎨 **主题与暗色**：数据周边所有颜色都改为 CSS 自定义属性，图表会跟随页面的 color-scheme 切换明暗主题。
- 📦 **SVG/PNG 导出**：调用一次 `exportChart()` 即可将图表下载为 SVG 或 PNG，导出保留样式，并支持可选标题。
- 🛠️ **Schema 校验**：用 JSON 描述图表，并在绘制前验证；wrapper 会针对错误值提示应有的正确值。
- 🧠 **面向编码代理**：包内提供 `llms.txt` 和 agent skill，错误信息会建议修复方式并链接到对应 API 页面。
- ⚙️ **技术栈与包**：类型化图表分布在 `@britecharts/core`、`@britecharts/wrappers` 和 `@britecharts/react`，基于 D3 v7，默认响应式且可 tree-shake。
- 🔄 **迁移指南**：v2 用户可按迁移指南升级到 v3，文档还提供入门教程、面向用户和贡献者的 how-to 指南以及主题说明。

### [Canvas UI：Creative Canvas、WebGL 和 WebGPU 组件库](https://canvasui.dev/)

Canvas UI 正式推出开源 HTML-in-Canvas 组件库，提供 40 个持续增加的创意组件，并以 WebGL 与 WebGPU 双渲染器、React/Vue/Svelte/Solid/Preact/Vanilla JS 多框架实现和 shadcn CLI 源码复制方式交付，试图降低将 GPU 驱动的动态 DOM 效果接入现有网站的门槛。

- 🚀 **正式发布**：Canvas UI 提供 40 个组件且数量仍在增加，100% 开源并宣称免费永久使用；覆盖 React、Vue、Svelte、Solid、Preact 和 Vanilla JS，各框架保持同一套 props。
- 🧩 **双渲染器**：每个效果同时提供 WebGL 和 WebGPU 版本，功能通过 vgpu 在 GPU 上渲染，并让动画运行在 React 渲染周期之外。
- 📦 **源码安装**：通过 `npx shadcn@latest add @canvas-ui/particle-reveal-react` 等 shadcn CLI 命令把完整源码拉入项目，无需安装包或锁定版本，代码从第一天起归开发者所有。
- 🔄 **多框架同构**：同一引擎、同一组选项提供 React、Solid、Preact、Vue、Svelte 及无依赖 Vanilla TypeScript 六种版本，WebGL 与 WebGPU 构建均覆盖这六种实现。
- 🔗 **智能体接入**：组件注册表遵循 shadcn 协议，配置 shadcn MCP server 后，助手可浏览库、阅读文档并通过单条提示安装组件。
- 🛡️ **许可限制**：采用 MIT + Commons Clause：可在个人或商业应用和网站中免费使用，但不得单独、打包或移植后转售、再分发组件本身。
- 🌐 **浏览器支持**：依赖 html-in-canvas API 的实时 HTML 绘制组件需要 Chrome 157 及以上；其他浏览器降级为普通 HTML，Blaze、Liquid、Laser、Clouds、Bubble、Droplets、Glass、Magnify、Grid、Ripple 等效果仍可作为纯 GPU 叠加层运行。WebGL 版本支持所有现代浏览器，WebGPU 版本需要 Chrome、Edge、Safari 26 或 Firefox 141，其他环境显示原始内容。
- ⚡ **性能策略**：组件仅在挂载时初始化，离屏暂停，卸载时完整清理，并尊重 reduced-motion 偏好，以减少对站点性能的影响。
- 🔄 **更新方式**：由于代码被复制进仓库，组件不会被动更新；需要新版时可重新运行安装命令，也可保留现有副本自行修改演进。

### [Amicons – 面向创作者和团队的 760 个友好图标](https://amicons.design/)

Amicons 是一套面向现代产品界面的手工图标库，提供 760 枚图标和 3,040 种变体，基于 24px 网格与 2px 描边设计，支持 Figma 与 SVG。它通过统一规格、多风格组合和分类管理覆盖仪表盘、深色 UI、活跃态等专业界面场景，并提供免费试用、商用许可和 Pro 终身更新。

- 🚀 **图标集**：Amicons 提供 760 枚手工图标和 3,040 种变体，面向现代产品界面，主打让专业界面更具人性化。
- 🧩 **设计规格**：图标基于 24px 网格、2px 描边制作，提供 Figma 源文件和优化 SVG，适配仪表盘等数据密集界面。
- 🎨 **风格变体**：每枚图标提供多种填充与风格组合，页面展示 Mono、Fill、Sharp 以及 Fill/Line/Solid、Round/Sharp 等选项，可按语境自由混用。
- 📦 **分类管理**：图标按 43 个类别组织，涵盖 AI、开发、金融、系统 UI 等；用户可提交缺失图标请求，进入后续开发路线图。
- 🧪 **免费试用**：提供免费版 300 枚图标、1,200 种变体；因数字产品不退款，官方建议先下载免费版评估再购买。
- 🔑 **商用与更新**：许可证覆盖不限数量的商业项目，可用于客户项目、SaaS 和移动应用；Pro 许可证包含终身免费更新。
- 🔗 **交付方式**：购买后通过电子邮件即时获取下载链接，也可通过 Creem 随时访问文件。

### [API Directory — 数据与 API](https://dataandapis.com/apis?utm_source=web-tools-weekly&utm_medium=paid&utm_campaign=textlink-2026-12&utm_content=catalogue)

API Directory 是一个可浏览、可搜索的 API 集合页，当前展示 128 个条目，按 AI、Business、Data 等 18 个类别组织，并为每个条目提供 View Details 入口。其意义在于集中呈现跨数据、金融、交通、健康、娱乐与开发工具等领域的 API 资源，便于按类别发现和筛选可用接口。

- 🧭 **目录入口**：页面提供 Search APIs 搜索入口和 All Categories 分类导航，并显示 Showing 128 of 128，表明当前完整展示全部 128 个 API 条目。
- 📦 **收录规模**：目录共收录 128 个 API，每个条目包含 API 名称、所属类别和 View Details 详情入口，页面本身未展开具体接口文档内容。
- 🧩 **分类体系**：分类覆盖 AI、Business、Data、Education、Entertainment、Events、Finance、Food、Gaming、Health、Lifestyle、Monitoring、Religion、Technology、Text Processing、Tools、Transportation、Utilities 共 18 个类别。
- 💡 **领域示例**：数据类包括 Weather、Air Quality、Earthquakes、Population 等；金融类包括 Crypto Price、Currency Exchange Rates、Inflation、Stock Tickers 等；工具类包括 QR Code Generator、Password Generator、Email Validation 等。
- 🛠️ **能力类型**：既有 AI 能力如 Image to Text、Object Detection、Sentiment Analysis、Text Embeddings，也有校验、转换与生成工具如 BIN & Card Validator、IBAN & SWIFT/BIC Validator、Unit Converter、Timezone & World Time。
- 🌐 **行业覆盖**：目录还覆盖交通领域的 Aircraft Registrations、Airport Status、Fuel Stations、Seaports，健康领域的 Drugs、Food Recalls、Healthcare Providers，以及教育领域的 Chemical Elements、Universities 等。

### [UI 音效设计：936 个界面音效 | UI SFX](https://uisfx.com/)

开源 UI 音效设计库 `uisfx` 发布，为 Web、移动、SaaS、教育、媒体和游戏提供可直接使用的完整界面音效体系：78 个语义提示音覆盖 13 类交互，每个提示音均有 12 种声音性格，共 936 个声音；包含 72 个短 one-shot 和 6 个无缝 loop。代码采用 MIT、音频采用 CC0、零依赖，支持 Web 实时合成，也可复制 MP3/Ogg 资产到原生项目。

- 🚀 **库发布**：`uisfx` 是开源 UI 音效库，通过 `npm install uisfx` 安装，面向 Web、移动、SaaS、教育、媒体和游戏等产品；代码采用 MIT，音效采用 CC0，且零依赖。
- 🧩 **声音体系**：78 个语义 cue 分属输入、选择、导航、编辑、移动、通信、反馈、进度、循环、媒体、系统、奖励、商业 13 类，每类 6 个；每个 cue 可在 12 种 feel（声音性格）下播放，共 936 个声音。
- 🎨 **12 种音色**：提供 Minimal、Soft、Glass、Arcade、Mechanical、Organic、Dreamy、Sci-fi、Rubber、Cinematic、Studio、Zen 共 12 种声音性格，用于匹配生产力、移动、媒体、游戏、AI、教育、正念等产品场景。
- ⚡ **One-shot 与 Loop**：78 个 cue 中包含 72 个短 one-shot 和 6 个无缝 loop；one-shot 时长从 0.04 秒的 Typing 到 0.93 秒的 Cinematic，loop 覆盖 Loading、Processing、Recording、Connecting、Scanning、Streaming。
- ⚙️ **开发 API**：Web 端可用 `createUISFX({ pack: 'minimal' })` 创建实例，并用 `ui.play('success')` 播放语义 cue；loop 播放返回控制对象，可调用 `task?.stop()` 在界面状态结束时停止。
- 📦 **多端资产**：除 Web 实时合成外，也可复制全部 936 个小型 MP3 和 Ogg 文件到原生应用、游戏或媒体项目；one-shot 自动结束，loop 由调用方在状态解除时停止。
- 🧠 **Agent 与指南**：提供可复制的 production-ready prompt，让编码 Agent 为产品选择合适 feel；另有完整 UI sound design 指南，覆盖交互时刻选择、语义声音语言、one-shot/loop 设计、无障碍和可靠实现。

### [Hano | 3D 设备样机与动画工作室](https://www.hano.so/)

总结失败：模型未返回符合格式的摘要。

### [ASC11 | 适用于图像和视频的 ASCII 艺术生成器](https://asc11.com/)

总结失败：模型未返回符合格式的摘要。

### [Favicon Downloader \& Finder – 获取任意网站的 Favicon](https://favicondl.com/)

Mzu favicondl 是一个免费的 favicon 下载与查找工具，用户粘贴域名或 URL 后，它会从站点 HTML、Web App Manifest 和约定路径中提取实际发布的图标，支持 ICO、PNG、SVG 与 Apple touch icon，覆盖 16×16 到 512×512 像素，并提供下载、HTML 片段、直接 URL 和开发者 API。其价值在于优先返回高分辨率来源并标明图标出处，同时通过回退服务处理无法直接获取图标的站点，但仅适用于公开网站，下载按钮固定保存 PNG。

- 🚀 **核心能力**：粘贴域名或完整 URL 即可提取站点实际发布的 favicon，支持 ICO、PNG、SVG 和 Apple touch icon，尺寸覆盖 16×16 到 512×512，无需注册或安装；Download 按钮保存 PNG，需要原始 ICO、PNG 或 SVG 时可打开 Direct URL 获取。
- 🧩 **查找流程**：查找器调用 `/api/extract` 加载站点首页并跟随重定向，收集 `rel` 包含 `icon` 的 `<link>`（含 `rel="icon"`、`rel="shortcut icon"`）、`apple-touch-icon` 与 `apple-touch-icon-precomposed`、Manifest 中的图标，并额外探测 `/favicon.ico` 和 `/apple-touch-icon.png`，仅在响应确为图片时保留地址。
- 🔍 **来源与排序**：来自站点的图标，其 Direct URL 为 `/api/proxy?url=` 加文件 URL，原始 favicon URL 为 `url` 参数；排序优先全彩 SVG，其次按实测尺寸最大的方形图片，常见为 512/192 Manifest 图标或 180 Apple touch icon，经典 ICO 常因仅 16/32 像素排后，单色 Safari mask icon 排名较低。
- 🛠️ **导出控制**：默认开启 `Export at selected size`，将 PNG 调整为 16、32、48、64、128 等选中尺寸；关闭后保留原始分辨率。若导出尺寸大于图标原生尺寸，会提示放大后可能变糊。API 的 `size` 参数支持 16、32、64、128、256、512，`upscaled` 为 `true` 表示栅格图被放大。
- 🌐 **回退机制**：站点无可用图片、阻止自动化请求或仅通过 JavaScript 加载图标时，查找器回退到 Google favicon 服务，再尝试 DuckDuckGo，这些结果并非站点文件。API JSON 中 `source` 标识 `html`、`manifest`、`direct`、`google_s2` 或 `duckduckgo`，`nativeWidth` 与 `nativeHeight` 为源像素，SVG 时为 `null`。
- 🔗 **开发者接口**：提供无 API key 的单次 GET 接口：`/api/favicon?url=github.com&size=32&format=redirect` 可重定向到图片；`/api/extract?url=github.com` 默认重定向到最佳图标，加 `&format=json` 返回图标 URL 与来源。文档包含 cURL、JavaScript Fetch 和 Python Requests 示例，并建议调用方缓存结果。
- 📦 **批量与配套**：bulk favicon downloader 一次接受最多 100 个域名（每行一个），可下载为 ZIP 或按域名/编号命名的独立图片；另有 favicon checker 检查缺失的标准尺寸，favicon dimensions 图表、platform guide、Image to Favicon（浏览器内处理且不上传）和 PNG to ICO 等配套工具。
- ⚠️ **使用限制**：提取器在服务器端运行，只能访问公开网站，无法处理 `localhost`、私有网络或登录后页面，图片代理会拒绝私有地址。部分站点阻止自动请求、没有 favicon 或只返回默认地球图标，此时只能获得较小图片或回退结果。
- 📚 **法律提示**：favicon 是浏览器打开站点时会下载的公开文件，但通常属于站点所有者的 logo 或商标；用于书签、仪表盘、链接预览等标识链接指向站点较常见，不应作为自身品牌使用。遇到疑问应查看公司品牌指南，原文声明这不构成法律建议。

### [GitHub - CristianOlivera1/openhero：免费、开放的电影感视频主视觉区合集，即时浏览、预览、复制并下载可直接用于生产的背景 · GitHub](https://github.com/CristianOlivera1/openhero)

openhero 是一个免费开源的电影感全屏视频 Hero 区块资源库，面向现代 Web 开发者与设计者，提供可浏览、全分辨率预览、一键复制代码和 ZIP 下载的生产级 HTML 与 Next.js 背景；仓库采用 MIT 许可，但下载素材可能另有许可。

- 🚀 **项目定位**：openhero 提供免费、开放的电影感全屏视频 Hero 区块合集，可直接浏览、预览、复制和下载生产级背景，且无需署名；每个 Hero 附带现成 HTML 与 Next.js 代码。
- 🎨 **资源规模**：视频 Hero 图库收录 60+ 个电影感背景，按 abstract、nature、urban、sci-fi 等类别组织；背景图库另有 272 张精选图片，分为 4 个类别。
- ⚡ **使用流程**：点击卡片可在模态框中以全质量循环播放预览视频，支持一键复制 HTML 或 Next.js 代码，也可一键下载包含视频与源码的 ZIP。
- 🧩 **本地运行**：项目基于 Next.js，使用 `pnpm install` 安装依赖并在 `.env.local` 配置 `NEXT_PUBLIC_SUPABASE_URL`、`NEXT_PUBLIC_SUPABASE_ANON_KEY` 和 `IP_HASH_SALT`，运行 `pnpm dev` 后访问 `http://localhost:3000`。
- 📦 **社区提交**：用户可将自己的 Hero 区块打包为 ZIP 上传，供社区审核；代码贡献通过提交带清晰说明的 pull request 进行。
- 🛡️ **许可提醒**：仓库代码采用 MIT 许可，可在个人和商业项目中自由使用；从 openhero 下载的素材可能受各自许可约束，需在模态框中查看每个视频的具体说明。

### [Seenode — 部署你的应用，跳过 DevOps](https://seenode.com/?via=impressive-webs&dub_id=dqAnSNURVcOM7V2t&utm_medium=newsletter&utm_campaign=no-account)

seenode 上线新的 MCP server，让 AI 代理可以在 Claude Code、Cursor、VS Code、ChatGPT 等 MCP 客户端中直接部署应用和管理数据库；平台围绕 Git 仓库或容器镜像部署、常见运行时构建、SSL、私有网络、日志、托管数据库和固定月费定价提供一体化 PaaS，降低从本地到生产的运维成本。

- 🚀 **MCP server 上线**：新增 seenode MCP server，可接入 Claude Code、Cursor、VS Code、ChatGPT 及其他 MCP 客户端，让 AI 代理在 MCP 客户端中完成应用部署和数据库管理。
- 🔑 **Claude Code 接入**：在终端运行 `claude mcp add --scope user --transport http seenode https://mcp.seenode.com/mcp`，再在 Claude Code 中用 `/mcp` 完成 OAuth；`--scope user` 会把服务器注册到所有项目。
- 🧩 **仓库与镜像部署**：可连接 GitHub 或 GitLab 仓库，GitHub 分支每次 push 自动部署且无需 Actions workflow；也可部署 Docker Hub、GHCR、GitLab 或自有镜像。
- ⚙️ **运行时与服务类型**：平台为 Node.js、Python、Go、Elixir 构建容器，支持 Web 服务、静态站点和 worker 服务；Web 服务提供 `*.seenode.app` 公共 URL 与免费 SSL，静态站点托管为 $0。
- 🛡️ **生产运行特性**：提供零冷启动、长连接支持（WebSocket、SSE、数据库连接池和持久套接字）、零停机部署、服务间私有网络和 14 天集中日志。
- 📈 **扩容限制**：应用实例需要手动增加到最多 10 个，或迁移到更大套餐；流量不会自动扩缩容。
- 📦 **数据库与存储**：提供托管 PostgreSQL 和 MySQL，每日备份可原地恢复或恢复到新数据库；定价示例中包含 5GB 持久存储，价格 $2.5/月。
- 📊 **固定月费定价**：采用固定月费并按日计费，提供 7 天免费试用且无需信用卡，无按请求费用、不按席位收费；官方估算 3 个 512MB 应用、1GB PostgreSQL、5GB 存储和 2 名团队成员合计 $18.5/月，对比 Render 的 $66.25/月低 3.6 倍，且注明仅为估算。
- 💬 **开发者支持**：支持由平台开发者参与配对调试，官方称已帮助 1,000+ 开发者，87% 的问题在一次对话中解决，首次响应时间小于 10 分钟。

### [GitHub - 49-Agents/49-IDE：开源 2D IDE，用于跨多个项目和机器，在原生 CLI、终端、gits、beads issues 和文件中管理 AI 智能体。可通过 localhost 在单机自托管，或通过 Tailscale 托管在集群上，或连接 app.49agents.com（即将推出）· GitHub](https://github.com/49-Agents/49-IDE)

开源项目 49 Agents IDE 以首个 2D agentic IDE 为定位，将 AI agent、原生 CLI、终端、Git、Beads issue 和文件统一到可缩放画布中，支持跨项目与跨机器管理；仓库当前约 590 star、65 fork，核心卖点是自托管、零 SSH 多机接入和任意设备访问。

- 🚀 **开源发布**：49 Agents IDE 面向需要同时管理多个 AI agent、终端和项目的开发者，把原生 CLI 中的 agent、终端、Git、`Beads` issue 与文件集中到同一工作区。
- ⚙️ **自托管启动**：执行 `git clone https://github.com/49Agents/49Agents.git`、`./49ctl setup` 和 `./49ctl start` 后打开 `http://localhost:1071`，无需账号、登录或 token；推荐自托管以让终端和文件留在本机，文中也提到无需安装的云端托管版 `49agents.com`，About 标注 `app.49agents.com` 即将推出。
- 📦 **macOS 桌面端**：可从 GitHub Releases 下载 `.dmg`；应用未公证会被 macOS 阻止，需执行一次 `xattr -cr /Applications/49Agents.app`，之后以菜单栏托盘图标运行，并通过托盘里的 Check for Updates 在应用内更新。
- 🎨 **无限画布**：以可缩放的无限画布取代标签页和分屏，窗格可拖拽、调整大小、任意摆放并持久化布局；画布上可使用 Monaco 编辑器、Git graph、`Beads` 交互式 issue 表、权限通知和 Markdown 笔记。
- 💻 **终端能力**：终端基于 `ttyd` 提供真实 `tmux` 会话，保留完整 ANSI 颜色、回滚和 shell 配置；广播输入可让一次击键同时发送到多个终端。
- 🌐 **多机与多端**：任意机器的 agent 可通过 WSS relay 接入同一画布而无需 SSH；HUD 显示所有接入机器的实时 CPU、RAM 和 Claude API 用量；笔记本、平板和手机可访问同一工作区，连接方式支持 Tailscale、LAN 或托管 relay。
- 🛡️ **数据与架构**：每个 `49-agent` 独立通过 WebSocket 连接 relay，终端 I/O 仅被中继而不在服务端持久化；整套栈可完全自托管，服务端不存储数据。
- ⚡ **键盘操作**：支持 Tab 组合键切换窗格、WASD 空间移动、数字 1–9 快速聚焦窗格，适合键盘优先的工作流。
- 📖 **许可证**：采用 BSL 1.1，个人和小团队可免费使用，并将在 2030-02-26 转为 MIT。

### [GitHub - lsjwzh/MultiCC：多 Claude Code 与 Codex 控制器 · GitHub](https://github.com/lsjwzh/MultiCC)

MultiCC 以 MIT 协议开源，定位为自托管的 Super Agent 工作台，把 Claude Code、Codex 等编码 CLI 与任务上下文、作用域记忆、工具调用、后台执行和可审阅交付整合到同一环境，并通过桌面端、移动端和 IM 桥接让任务持续运行。v2.26.9 提供桌面安装包和独立包，核心卖点是跨 CLI 原地切换、Git worktree 任务隔离、多机管理和人工接管，但仍是单用户、无托管云版本的自托管方案。

- 🚀 **版本与定位**：MultiCC v2.26.9 以 MIT 协议开源，提供自托管 Super Agent 工作台；桌面应用内置后端与 Web UI，双击即可本地启动，无需单独安装 Node.js。
- 🧩 **多 CLI 编排**：支持 Claude Code、Codex、OpenCode、ZCode、Kimi Code、Qoder、WorkBuddy、DSH、Gemini CLI、Command Code、Grok 和 pi；任务绑定 chat 会话，可配置 CLI、line、模型、推理强度和 subagent 路由。
- 🔄 **跨 CLI 原地切换**：chat 会话可一键切换引擎；交接携带最多 16 条最近消息或 12,000 字符可见转录、任务目标/阶段/摘要和 Git HEAD/分支/工作区快照，不翻译源 CLI 隐藏状态；checkpoint 随下一条消息交付，清空聊天会使所有 native session 失效，terminal 会话不适用。
- 🧩 **任务隔离与合并**：每个会话使用独立 git worktree `multicc/<sessionId>`；独立任务工作区可并行，同一 conversation shell 内任务共享 worktree 并串行；合并前做 syntax-gated 校验，重叠变更仍可能冲突并需人工解决。
- 🌐 **多机管理**：v2.16.0 起可在 Console 的 Multiple computers 连接多台电脑并切换任务目录与设置；草稿、任务缓存、凭据和 vault 按电脑隔离，连接可单独撤销；两台电脑和移动端需升级，地址需从入口电脑可达，升级后手动重启服务。
- 🛠️ **人工接管**：任务可请求登录确认、视觉决策或桌面操作；用户在聊天中打开主机屏幕、点击/输入或截图标注后回复，智能体继续同一任务；远程桌面需主机桌面 agent 和系统权限，macOS 用 MultiCC Agent，Linux 需 X11，Windows 桌面控制和 Wayland 暂不支持，主机与服务需保持运行。
- 💻 **客户端与安装**：桌面版支持 macOS 13+（Apple silicon/Intel）、Windows x64、Linux AppImage/DEB；移动端提供 Android APK 和 iOS App Store，另有 PWA；独立包支持 macOS 11+ 含 Intel；安装脚本校验 SHA-256、生成 `ACCESS_TOKEN` 并可注册登录服务，但要求系统有可用的 `git`。
- ⚙️ **Rust 前端与无 Node 镜像**：原生侧为 `native/` Cargo workspace，包含 gateway、writer-lease launcher、核心内核、N-API addon、CPR proxy、远程屏幕和 CDP daemon；`node-free-runtime` Docker 镜像仅含两个 Rust 可执行文件，默认 `multicc-gateway serve --cwd /srv/multicc --no-node`，无 `ACCESS_TOKEN` 时转发路由返回 503 `node_runtime_absent`；部分会话、插件、推送和仓库操作仍需 Node。
- 🛡️ **网络与安全边界**：带 token 且未显式限制网络时自动开放 IPv4 LAN，loopback 请求绕过 `ACCESS_TOKEN`；服务只提供 plain HTTP，不终止 TLS，公网访问需 Tailscale Funnel、花生壳、SakuraFrp、ngrok 或反向代理；可用 `HOST=127.0.0.1` 或 `MULTICC_ALLOW_REMOTE=0` 强制仅本机。
- 📱 **语音与通知**：支持带 VAD 和 barge-in 的 speech-to-speech、基于 sherpa-onnx SenseVoice 的端侧 ASR 和 LLM prompt 润色；通知覆盖 Web Push、Bark、webhook，并桥接微信、飞书、Telegram、Discord、Slack。
- ⚠️ **当前限制**：无托管云版本、无内置代码编辑器，按单用户设计，没有团队 RBAC；主机和 MultiCC 服务必须保持运行，模型和外部服务费用取决于配置。

### [dataandapis：用于 128 个数据 API 的 npm 包 | Data and APIs](https://dataandapis.com/sdk?utm_source=web-tools-weekly&utm_medium=paid&utm_campaign=textlink-2026-12&utm_content=npm)

dataandapis 发布官方 JavaScript/TypeScript 客户端 npm 包 dataandapis 0.2.0，把目录中的 128 个 API、535 个端点映射为客户端属性和类型化方法，并补齐鉴权、错误分类、重试、超时、文件响应与 TypeScript 类型支持；该客户端定位为服务端调用，要求 Node.js 18 或更高版本。

- 🚀 **发布与安装**：npm 包 dataandapis 版本 0.2.0 是官方 JavaScript/TypeScript 客户端，覆盖 128 个 API 和 535 个端点；采用 MIT 许可、无依赖，支持 ESM 的 import 和 CommonJS 的 require，要求 Node.js 18 或更高；可通过 npm install dataandapis 安装。Free 计划每月 500 tokens、无需信用卡，多数调用消耗 1 token。
- 🧩 **调用命名**：客户端属性是站点 API 地址的 camelCase 形式，例如 /apis/barcode-lookup 对应 client.barcodeLookup；方法是端点名，如 Lookup By Barcode 对应 lookupByBarcode。路径参数和查询参数放在同一对象，JSON body 放在 body；例如 client.vat.validateVatNumber({ vat: 'IE6388047V' }) 返回 valid 和 name。
- 🔑 **鉴权方式**：创建 DataAndApis 时可传入 apiKey；省略时从环境变量 DATAANDAPIS_API_KEY 读取。API 密钥在 dashboard 生成，示例包括 process.env.DATAANDAPIS_API_KEY。
- ⚠️ **错误模型**：所有失败都是 DataAndApisError 实例，并按情况分为 AuthenticationError（401）、PaymentRequiredError（402，含 paymentUrl）、QuotaExceededError（429）、ApiError（其他状态如 400/404）、TimeoutError 和 ConnectionError；可按类型分别处理。
- 🔄 **重试与超时**：GET 请求在网络错误或 408、502、503、504 响应后最多重试两次；POST 请求和 429 响应从不重试。每次尝试默认 30 秒超时，可在客户端或单次调用中调整 timeout 和 maxRetries；失败调用不消耗 tokens。
- 📊 **令牌余额**：每个响应都会报告密钥剩余 tokens，客户端 onResponse 回调可读取 tokensRemaining；示例在低于 50 时警告。
- 📦 **文件端点**：图片和文档端点解析为 Blob；示例调用 client.qrCodeGenerator.generateQrCode 生成 PNG，并用 Buffer.from(await png.arrayBuffer()) 写入 qr.png。
- 💻 **TypeScript 类型**：类型随包发布，响应类型由每个端点的一份示例响应推断，因此应视为参考，字段可能为 null 或缺失；需要更严格类型时可传入类型参数，如 nextHolidays<{ holidays: Holiday[] }>；所有参数和响应类型均导出，例如 VatValidateVatNumberParams 和 VatValidateVatNumberResponse。
- 🌐 **运行限制**：只依赖内置 fetch，官方测试覆盖 Node.js 18、20、22 和 25；Bun、Deno 和 Cloudflare Workers 应可用但不在测试范围。API 不发送 CORS 头，浏览器会阻止网页请求，且前端代码中的密钥对所有访问者可见，所以应从服务器调用。
- 📚 **其他接入方式**：非 JavaScript 场景有 Python 包 pip install dataandapis；所有 API 也是纯 REST，使用 X-Api-Key 头，任何 HTTP 客户端可用；各 API 页面提供 PHP 和 Go 示例及 OpenAPI 3.1 文档。

### [officialskills.sh — 官方 Agent Skills 目录](https://officialskills.sh/)

由 VoltAgent 团队维护的 skills.sh Official Agent Skills 目录集中收录来自软件厂商开发团队及精选社区来源的 660 个官方 Agent Skills，截至 2026 年 12 月 4 日覆盖 56 个开发团队和 9 个类别，面向 Claude Code、Codex、Gemini CLI、Cursor、GitHub Copilot、OpenCode 等编码代理，强调不含 AI 生成填充内容，方便按厂商、类别和任务查找可安装的能力。

- 📦 **规模与更新**：目录收录 660 个 Official Skills，来自 56 个 Dev Teams，分为 9 类，最后更新时间为 Dec 4, 2026。
- 🌐 **代理覆盖**：技能面向 Claude Code、Codex、Gemini CLI、Cursor、GitHub Copilot、OpenCode 等 AI 编码代理，并按官方团队与社区采用来源组织。
- 📊 **分类分布**：类别包括 infrastructure 147、development 106、ai-tools 90、testing 69、security 64、workflows 61、data 66、design 37、docs 20，合计 660。
- 🏢 **厂商来源**：发布方覆盖 Microsoft、OpenAI、Anthropic、Google Workspace、Google Gemini、Cloudflare、Apollo GraphQL、Auth0、Firebase、Flutter、Hugging Face、WordPress、Stripe、Coinbase、MongoDB、Neon、Netlify、Vercel 等团队。
- 🧩 **能力范围**：技能覆盖 Azure AI/Foundry SDK、Cloudflare Workers 有状态代理、MCP 服务器、GraphQL、OAuth/JWT 认证、Terraform、测试框架、WCAG 2 可访问性审计、Web 抓取与搜索、x402/USDC 支付等具体开发任务。
- ⚙️ **技术示例**：例如 Cloudflare `agents-sdk` 支持 SQLite 持久状态、WebSocket、定时任务和 durable workflows；`figma-use` 被标为调用 `use_figma` 工具前必须加载的前置技能；Coinbase `x402` 用于发现并调用付费 API。
- ✅ **内容定位**：页面声明这些技能来自官方开发团队，并经手工筛选或社区采用，不含 AI-generated filler，适合按厂商、类别和任务查找生产可用技能。

### [VibePad for macOS — 坐在沙发上发布代码](https://vibepad.now/)

VibePad 是一款轻量级 macOS 菜单栏应用，用游戏手柄控制 Claude Code 和 Codex CLI，将 AI 对话、语音输入、剪贴板粘贴、鼠标滚动、标签与应用切换及快捷键映射集中到手柄操作中，目标是无需离开手柄即可从提示生成代码；页面提供下载与 GitHub 入口，并称可在约 30 秒内完成从提示到代码的流程。

- 🚀 **应用定位**：VibePad 面向 Claude Code 和 Codex CLI，以 macOS 菜单栏应用形式提供游戏手柄控制 AI 编程助手的入口，页面提供下载和 GitHub 链接。
- 💬 **AI 对话控制**：可接受、取消和导航 AI 建议，提交提示、循环浏览历史并管理聊天，覆盖 Claude Code 与 Codex CLI 的常用交互。
- 💡 **语音输入**：按住 L2 激活语音转文字，可借助用户偏好的转写工具口述提示和代码。
- 📦 **智能粘贴**：自动检测剪贴板内容，图片作为视觉上下文粘贴，文本作为代码粘贴，按内容类型执行对应操作。
- ⚙️ **鼠标与滚动**：右摇杆移动光标，左摇杆滚动；支持模拟精度、可调灵敏度和死区。
- 🔄 **标签与应用切换**：方向键导航标签页和面板；按住 L1 进入第二层，可切换应用、管理窗口等。
- 🛠️ **自定义映射**：可通过 JSON 配置重映射每个按钮，创建自定义层、调整死区并按工作流定制快捷键；提供基础层和 L1 层两套映射。
- ✅ **兼容性**：要求 macOS 14+，支持 PlayStation、Xbox、Nintendo、MFi 和通用 HID 手柄，面向 Terminal、Claude Code 和 Codex。

### [GitHub - SimoneAvogadro/android-reverse-engineering-skill：用于支持 Android 应用逆向工程的 Claude Code 技能 · GitHub](https://github.com/SimoneAvogadro/android-reverse-engineering-skill)

SimoneAvogadro 维护的 Claude Code 技能 android-reverse-engineering-skill（Apache-2.0）用于反编译 Android APK/XAPK/JAR/AAR 并提取应用使用的 HTTP API，仓库已获 8.9k Star、1.0k Fork。其核心变化是把预反编译指纹分诊、jadx 与 Fernflower/Vineflower 反编译、R8 混淆下的 Kotlin 类名恢复，以及 Retrofit/OkHttp/Volley/Ktor/Apollo/Koin 多栈 API 提取整合为可脚本化和自然语言调用的工作流，并补充实验性 Windows/PowerShell 支持。

- 🧭 **预检分诊**：Phase 0 可在数秒内对 APK/XAPK 做指纹识别，检测 Flutter、React Native、Cordova、Xamarin、原生 Kotlin 等框架，以及 HTTP 栈、混淆程度和 native 库，避免在完整反编译前盲目投入时间。
- 🛠️ **反编译引擎**：支持 APK、XAPK、JAR、AAR，默认使用 jadx，也可选用 Fernflower/Vineflower 进行单引擎或并排对比反编译；XAPK 会自动解包并逐个反编译内部 APK。运行需要 Java JDK 17+ 和 jadx，复杂 Java 代码建议 Vineflower/Fernflower，APK/DEX 使用 Fernflower 还需 dex2jar。
- 🔍 **API 提取**：覆盖 Retrofit、OkHttp、Volley 以及 Ktor、Apollo（GraphQL）、Koin DI，提取 endpoints、硬编码 URL、认证头、token 和 HMAC 请求签名方案。`find-api-calls.sh` 默认全栈扫描，并支持 `--retrofit`、`--urls`、`--ktor`、`--apollo`、`--paths` 等定向选项。
- 🧠 **R8 类名恢复**：R8 会重命名 JVM 符号，但无法剥离 Kotlin 运行时所需的元数据字符串；该技能挖掘 `@DebugMetadata`/`@Metadata` 注解，重建从混淆名到真实类名的映射，在典型应用上可恢复约 100% 的 `*Repository`、`*ViewModel`、`*UseCase`、`*Impl` 类。相关脚本为 `recover-kotlin-names.sh` 和 `lookup-name.sh`。
- 🔄 **调用链与结构**：可沿 Activities/Fragments 经 ViewModels、repositories 追踪到 HTTP 调用，并分析 Manifest、包结构和架构模式；同时提供抗 R8 的路径/URL 提取方法及导航 ProGuard/R8 输出的策略。
- 🚀 **安装与使用**：在 Claude Code 中执行 `/plugin marketplace add SimoneAvogadro/android-reverse-engineering-skill` 和 `/plugin install android-reverse-engineering@android-reverse-engineering-skill` 安装；`/decompile path/to/app.apk` 会运行依赖检查、反编译和初始结构分析的完整流程，也支持自然语言触发和单独调用 Bash 脚本。
- ⚠️ **Windows 支持**：与 Bash 脚本并行的 `*.ps1` 脚本提供 Windows/PowerShell 支持，但属于近期社区贡献，仍在稳定中；相关问题应提交到本仓库而非贡献者的上游 fork，PowerShell 脚本由 @SimoneAvogadro 维护。
- 🛡️ **合规限制**：项目声明仅限合法用途，包括安全研究与授权渗透测试、适用法律允许的互操作性分析、恶意软件分析与事件响应、教学和 CTF；使用者需自行确保遵守法律、法规和服务条款。jadx、Vineflower/Fernflower、dex2jar、Apktool、adb、Java 等第三方工具不随插件捆绑，按各自许可证分发。

### [PATAPIM — Claude Code 的超能力套件](https://patapim.ai/)

Patapim 发布面向 Claude Code 的终端增强层，在不取代终端和现有会话的前提下补齐多项目工作区、本地语音听写、跨设备远程控制、实时通知、内置浏览器自动化与可扩展 API/SDK/插件体系，并兼容 Codex、Antigravity 或自定义 CLI；其意义在于把 Claude Code 推向更实用的整机与远程 agent 工作流，作者称公司内部已全面使用并正与 10+ 合作伙伴落地。

- 🚀 **产品发布**：Patapim 作为 Claude Code 的增强层发布，保留仍是 Claude Code、仍是你的终端，新增多项目工作区、语音、远程控制、实时通知等能力；支持 Windows 10+ 与 macOS 12+，提供 `patapim install` 安装入口，也可接入 Codex、Antigravity 或任意自定义 CLI。
- 💻 **整机控制**：Full Computer Control 让 Claude 点击、输入并打开应用，端到端驱动整台机器；使用现有订阅，零额外 API 成本。
- 🧩 **多终端工作区**：项目以文件夹而非聊天组织，每个项目带颜色编码任务和实时通知，可同时运行多个终端；已有 Claude Code 项目可一键导入，并保留完整会话历史。
- 💬 **本地听写**：Voice Dictation 提供全本地、低延迟语音转文本，可向任意终端口述；Free 版含 30 分钟听写缓冲，Pro 版不限量。
- 📱 **远程控制**：无需启用远程模式，只要目标机器在线，即可从任意运行 Patapim 的手机或桌面设备即时访问；原文展示通过 `patapim.ai/go` 在手机连接并继续会话。
- 🔗 **联动标签页**：Connected Tabs 之间可互相引用并感知各项目状态：向一个标签询问另一个仓库时，它会检查对应标签、打开标签并继续工作；重启后恢复离开时的状态。
- 🌐 **浏览器与通信**：每个终端内置独立 Chrome，可执行浏览器自动化并接入 WhatsApp、Telegram、Gmail；原文称其能力强于普通 browser MCP，示例包括购物后发 WhatsApp、查询信用卡账单和询问球局。
- 🛠️ **扩展接口**：提供本地 API `127.0.0.1:31415/api/v1/terminals`，使用 scoped token 的 HTTP 与 WebSocket 驱动终端、任务、通知和浏览器；`@patapim/sdk` 是零依赖 TypeScript 客户端，插件注册的 MCP 工具会自动出现在每个 Claude Code 会话。
- 📦 **定价**：Free 永久 $0，含完整整机控制、无限项目、最多 3 个终端、30 分钟听写缓冲、完整远程访问和任务管理；Pro $6.99/月解锁无限终端与听写；Lifetime $59.99 一次性买断 Pro 功能。
- 🏢 **采用情况**：作者称整个公司已运行在 Patapim 上，并正与 10+ 合作伙伴推进该技术落地。

### [GitHub - shadcn-ui/chatbot-template：一个使用 Next.js、AI SDK、shadcn/ui、shadcn/react、shadcn/typeset 构建的极简聊天机器人模板，它运行在 Vercel AI Gateway 上。 · GitHub](https://github.com/shadcn-ui/chatbot-template)

shadcn-ui 的 chatbot-template 是一个采用 MIT 许可的最小聊天机器人模板，基于 Next.js、AI SDK、shadcn/ui、shadcn/react 与 shadcn/typeset 构建，并运行在 Vercel AI Gateway 上。它把流式对话、Markdown 渲染、工具调用、联网搜索与 human-in-the-loop 问卷整合为可直接部署的示例，同时通过类型推断和分段组件体系降低扩展工具与自定义界面的成本。

- 🚀 **开源模板**：chatbot-template 以 MIT 许可开源，仓库约有 1.2k stars、133 forks 和 19 次提交，定位为最小化聊天机器人模板。
- 🧩 **内置能力**：支持带 Markdown 渲染的流式聊天（基于 shadcn/typeset）、工具调用示例、使用各提供商内置搜索工具的联网搜索，以及由模型发起澄清问题、用 shadcn 问卷组件回答的 human-in-the-loop 流程。
- ⚡ **零配置部署**：部署到 Vercel 无需额外配置：Vercel 部署会通过 OIDC 自动向 AI Gateway 认证，使用量计入团队的 AI Gateway credits。
- 🔑 **本地开发**：先执行 `pnpm install`，再通过 `vercel link` 与 `vercel env pull` 获取 OIDC token，或在 Vercel 控制台 AI Gateway → API Keys 创建密钥并写入 `.env.local` 的 `AI_GATEWAY_API_KEY`，最后运行 `pnpm dev`；该密钥仅本地开发需要，Vercel 部署使用 OIDC。
- ⚙️ **模型配置**：模型列表位于 `lib/models.ts`，第一项为默认模型。
- ⚠️ **安全提醒**：`/api/chat` 路由公开且未认证，每个请求都会消耗 AI Gateway credits；投入真实流量前应添加速率限制（如 Vercel Firewall / WAF 或 `@upstash/ratelimit`）、设置 AI Gateway 支出上限作为兜底，并在聊天机器人不应公开时增加认证。
- 🛡️ **请求约束**：该路由已校验请求体、将模型限制为 `lib/models.ts` 中的条目、限制输出 token 数与步数，并在客户端断开时中止生成，但这些只约束单个请求，不限制总体调用量。
- 🧠 **运行机制**：`app/api/chat/route.ts` 使用 `streamText` 流式返回响应，`components/chat.tsx` 用 `useChat` 和 shadcn 聊天原语渲染对话；`tools/` 下每个工具一个文件，文件名即模型可见的工具名，并在 `tools/index.ts` 中组合，目前包括服务端执行的 GitHub 仓库查询、交互式 `ask_user` 问卷和提供商原生联网搜索。
- 🎨 **分段渲染**：助手消息是带类型的 parts 列表，`components/chat-message.tsx` 根据 `part.type` 分发到 `components/parts/`：`text` 由 `text-part.tsx` 通过 react-markdown 与 shadcn/typeset 渲染 Markdown；`tool-github_repo` 由 `github-repo-part.tsx` 显示加载动画及 stars、forks、语言等统计；`tool-web_search` 由 `web-search-part.tsx` 显示搜索状态并在每次搜索后保留“Searched the web”行；`tool-ask_user` 由 `ask-user-part.tsx` 内联展示已答问题，待答问题在 `question-card.tsx` 中固定于滚动容器底部；`source-url` 由 `sources-part.tsx` 在流结束后把引用去重为“Searched N websites”抽屉。
- 🔄 **状态流转**：工具 parts 随流进度经过 `input-streaming` → `input-available` → `output-available`（或 `output-error`），各组件根据 `part.state` 展示进度、结果和失败。
- 🧪 **扩展工具**：新增工具需创建 `tools/<name>.ts`，导出包含 `description`、`inputSchema` 和 `execute` 的 `tool()`（像 `ask_user` 这类由用户在 UI 回答的工具省略 `execute`），然后在 `tools/index.ts` 注册，并在 `components/parts/` 添加部件、在 `chat-message.tsx` 添加 `case "tool-<name>"`；消息类型通过 `InferUITools` 从工具定义推断，`part.input` 与 `part.output` 完全类型化，重命名字段会变成构建错误而非静默的 `undefined`。
- 📦 **添加组件**：可通过 `npx shadcn@latest add button` 向项目添加 shadcn 组件。

### [Taste — 智能体的设计 DNA](https://www.tastelab.xyz/)

/taste 是一个面向 AI agent 的设计上下文提取技能，可把任意 URL 逆向分析成 Design Map 与 Taste DNA，并输出 Markdown 与 JSON 文件，让 Cursor、Claude Code 等工具在后续构建中复用目标网站的设计品味。

- 🎯 **核心定位**：把任意 URL 转成完整设计上下文，包含 Design Map、Taste DNA 以及每项设计选择背后的推理，面向 AI agent 和多种代码/设计工具。
- 🧩 **四步流水线**：流程分为 Extract measurements、Detect patterns、Infer taste、Observe output 四步，由四个角色依次以更严格视角读取同一页面，最终生成可供 AI 工具构建的文件。
- 📊 **测量与规则**：第一步覆盖 20 个测量类别，所有颜色、字重、间距、圆角和阴影值都以精确 px、hex 或比例标注，不做近似；第二步提取 5–8 条系统级规则，每条包含 Evidence 和 Design Goal。
- 🧠 **Taste DNA**：第三步推导 4 条品味原则，每条包含 Trigger、Decision、Reason、Evidence、Trade-off，并至少包含一条 Restraint 原则；第四步通过 anti-slop grep 和 JSON 校验执行质量门禁。
- 📦 **输出结构**：每次运行写入 `{domain}.md` 和 `{domain}.json`，Part 1 为 Design Map 的完整 token 集，Part 2 为解释 4 项设计决策及其取舍的 Taste DNA。
- 🔗 **工具集成**：额外生成适配工具的文件或指令，覆盖 Cursor 的 `.cursor/rules/{domain}-taste.mdc`、Windsurf、Claude Code 的 `CLAUDE.md`、GitHub Copilot、Bolt、Antigravity、v0、Figma Make 和 Lovable。
- 🛠️ **安装运行**：在 Claude Code 或 Gemini CLI 中将仓库克隆到对应 skills 目录，安装 Playwright MCP 并下载约 100MB Chromium，重启后执行 `/taste https://linear.app`；安装使用 `--isolated` 参数。

### [联系 Web Tools Weekly](https://webtoolsweekly.com/contact?opt=classifieds)

Web Tools Weekly 的 Contact Us 页面说明其广告咨询流程：读者可查看 Advertising Plans 并发送消息询问当前档期，或填写表单讨论或预订广告位；页面同时明确该表单仅用于广告咨询，提交表单不构成预订，普通咨询或工具投稿应通过 X、Bluesky 或回复订阅邮件联系。

- 📊 **广告方案**：页面列出 Top Ad + Top Text Link、Paid Product Review、Middle Image Ad、Text Link Combo、Classified Listing、Ad Swap 六种广告方案，并引导先查看 Advertising Plans 了解选项。
- 📝 **咨询表单**：表单收集 Name、Email Address、URL to Advertise、Ad Plan Desired 和 Comments / Instructions，用于广告咨询、问题或讨论广告位。
- ⚠️ **提交限制**：表单提交不构成预订；该表单仅用于广告咨询，不应作为一般咨询或工具投稿渠道。
- 💬 **其他联系**：一般咨询、工具投稿或 newsletter 相关问题，可通过 X 直接消息、Bluesky 聊天，或在订阅后回复 newsletter 邮件联系。

### [Context.dev：面向 AI 智能体的网页抓取 API（抓取、搜索、爬取）](https://www.context.dev/)

Context.dev 将其 Web 数据 API 定位为面向 AI 产品和 Agent 的搜索、抓取、研究与监控基础设施，覆盖 RAG、Agent 联网、数据增强和表单自动填充等场景；页面同时披露免密试用、抓取性能基准、Answers/Highlights 等更新，以及按 credits 计费的定价和并发限制。

- 🌐 **产品矩阵**：Context.dev 提供 Web 搜索、网页/PDF 抓取转 Markdown/HTML/截图/结构化字段、域名 URL 映射、批量抓取、站点监控、带来源的 Answers、品牌数据与人员/公司搜索，并配有 TypeScript、Python、Ruby、Go、PHP SDK 以及 MCP 和 CLI。
- 🔑 **免密试用**：`Web Search` 和 `Web Scrape` 无需 API key，可直接 POST `https://api.context.dev/v1/web/search` 或 `/v1/web/scrape`；托管 MCP 服务器 `https://mcp.context.dev/mcp` 的 `web-search` 与 `web-scrape` 在登录前可用。免密请求有速率限制、仅覆盖基本选项且不计费，其他端点和生产使用仍需 API key。
- 🛠️ **抓取机制**：每次抓取在真实浏览器中执行 JavaScript，遇到机器人防护返回 403 时自动升级到更强代理，失败后自动更换策略重试；默认超时 90 秒，可通过 `timeoutOpts.milliseconds` 调至 300000，并用 `timeoutOpts.behavior=return-partial` 保留已完成输出。
- 📦 **核心 API**：`web.scrape` 支持 `formats` 中的 `markdown`、`html`、`screenshot` 及 `sharedParams.mainContentOnly`；`Crawl` 单次最多抓取 500 页 Markdown，`Batches` 可在后台处理数千 URL 或整站爬取，`Map` 只发现 URL，`Monitors` 按计划监控页面变化并推送 webhook，`Answers` 返回带来源 URL 的结构化 JSON。
- 📊 **性能基准**：页面称无配置抓取成功率为 99.96%；benchmark 列出 Context.dev 为 96.2% 成功率、$0.38/千页，Firecrawl 为 94.3%、$0.75/千页，Keenable 为 93.2%、$4.00/千页，Exa 为 90.9%、$1.00/千页，数据标注为 2026 年 12 月 2 日列表价。
- 🚀 **近期更新**：近期更新包括 `Rusteerio` 将 Cheerio 移植到 Rust 并改善 HTML 处理基准，`Context Highlights` 按查询返回网页相关段落以节省 token，`Answers API` 提供带来源 URL 的结构化 JSON；工程博客还记录了 `file-type` 并行检测竞态和 ReDoS 漏洞修复。
- 📈 **定价与额度**：免费层每月 1000 credits 且无需信用卡；付费档为 Developer $20/月、Pro $90/月、Growth $300/月、Scale $500/月、Scale 2.5M $950/月，年付省两个月。抓取基础 1 credit，浏览器操作 2，成功结构化 JSON 额外 4，Brand/Styleguide 10，Answers Fast 10/Ultra 100，搜索每 10 条结果 1 credit。
- ⚙️ **限制与计费**：并发上限为 Free 2、Developer 10、Pro 100、Growth 250、Scale 500，默认无每分钟上限；404 按请求基础价计费，多数失败请求不计费，抓取返回 200 但输出失败时至少一个输出成功或目标页缺失才计费；额度不足返回 402 `USAGE_EXCEEDED`。
- 🛡️ **安全与数据新鲜度**：提供 SOC 2 Type 2、Web access policies 和 Zero Data Retention：可阻止指定站点且被拒请求不计费，ZDR 让输入输出不进入日志、缓存和存储；品牌数据默认缓存约 90 天，`maxAgeMs` 可取 0 到 1 年，设为 0 请求最新品牌数据。

### [内置分析功能的 JavaScript 数据网格 | Lattice Grid](https://www.latticegrid.dev/?utm_source=webtoolsweekly&utm_medium=newsletter&utm_campaign=lg_launch_2026q3&utm_content=text_ad_w35)

Lattice Grid 由 `@toclocoinc/lattice-grid` 包提供，以高性能数据网格为核心，把网格、仪表盘、甘特图、看板、日历、调度器、表单和统计分析统一到同一份实时数据上，并由数据路由引擎把单一实时流分发给多个联动视图；其意义在于让同一数据集同时用于分析、排期、看板协作和记录编辑，并减少多个面板重复连接实时流。

- 🚀 **产品定位**：以高性能数据网格为核心，覆盖网格、仪表盘、甘特图、看板、日历、调度器、表单以及记录编辑器与应用外壳，面向数据驱动应用和项目排期、资源分配、记录编辑等场景。
- 🎨 **视图能力**：仪表盘支持基于已有行的 KPI 瓦片、图表和地图，可在 Designer 或代码中构建；甘特图提供依赖、关键路径和资源负载；日历可按日期列拖拽改期；调度器标记人员与机器的过度分配。
- 🧩 **同一实时数据**：看板只是同一批行上的视图，移动卡片会改变行；表格、表单和记录编辑器也共用同一份实时数据。
- 🧠 **内置统计分析**：提供派生网格、分组比较、解释数字和聚类；演示用 5,000 条生成的云成本行，全部在浏览器中计算，筛选网格后每个结果都基于剩余行重算，派生网格按服务汇总成本。
- 🔍 **统计比较细节**：选择两个或更多服务时自动选择检验方法，并报告 p 值、差值区间和结论；聚类通过 Segment 列给每行分配簇，中心点和规模从网格读取并随筛选重新发现。
- 🔗 **数据路由引擎**：一份实时流承载订单、发货和事件；Data Router 按记录类型分区，每个网格和图表只填充自己的分片，无需为每个面板单独建连接。
- 🛠️ **多框架接入**：提供 JavaScript、React、Vue、Svelte、Angular、Web Component、htmx 和 Python 示例；JS 使用 `createGrid`，React 使用 `createLatticeGrid`，Vue 使用 `createLatticeVue`，Svelte 使用 `Grid.svelte`，Angular 使用 `LatticeGridComponent` 和 `provideLattice`，Python 使用 `lattice_grid_dash`，htmx 可从带 `data-lattice-grid` 的服务端渲染表格起步。
- 📦 **许可与价格**：网格、仪表盘、甘特图、看板、日历、调度器和表单都在同一许可证下，每域名 1,000 美元，不限开发者，包含一年支持。
- ✅ **本地免费**：在 localhost 上可免费使用完整网格，无需 key，也没有时间限制。
- ⚠️ **预发与非商业限制**：在 staging、preview 或 CI 中使用无需付费，但会带一个小水印且功能不中断；个人、教学或开源项目可使用非商业 key，去水印，限一个域名、六个月且可续期；商业发布按域名购买许可证。

### [Kliv — 描述你的应用，获得完整产品。](https://kliv.dev/en?utm_source=webtoolsweekly&utm_medium=newsletter)

Kliv 推出面向非技术用户的自然语言建站/应用构建体验：用户用自己的话描述需求，Kliv 生成可运行应用，并支持在聊天中继续修改，最终发布到自有域名并接入收款。其定位覆盖沙龙预约页、客户门户、带支付的在线课程、小型商店、会员站和活动票务等场景，强调免费起步、无需编码，并把支付订阅、会员区、分析、自动测试、团队登录与安全等能力内置到平台中。

- 🚀 **产品定位**：Kliv 允许用户用自然语言描述想构建的应用，免费开始且无需编码，目标场景包括沙龙预约页、客户门户、带支付的在线课程、小型企业商店、工作室会员站和活动票务报名。
- 🧩 **三步流程**：流程分为描述想法、由 Kliv 构建并在聊天中要求修改、发布到自有域名并收款；用户可先看到应用运行效果，再持续调整。
- ⚡ **构建演示**：页面展示从一个请求构建瑜伽馆站点并完成测试支付的演示，耗时 67 秒，用于说明从想法到可运行应用的速度。
- 📦 **内置能力**：平台内置支付与订阅、会员专属区域、自有域名、AI agents、分析、自动测试、团队登录（SSO、SCIM）、行级安全和销售税等功能，并称在业务增长时需要的能力已集成。

### [Loupe：无障碍检查器 Chrome 扩展 + WCAG 报告](https://getloupe.dev/?utm_source=webtoolsweekly&utm_medium=newsletter&utm_campaign=dec2026)

Loupe 是一款面向桌面版 Chrome 的免费无障碍扫描扩展，基于 axe-core 在浏览器本地检查任意页面的 WCAG 2.1 与 2.2 AA 问题，将问题叠加显示在页面上下文中，提供通俗解释和可选 AI 代码修复，并支持导出白标 PDF 报告。它以免注册、扫描不上传的隐私设计降低无障碍审计门槛，同时明确自动化测试只能覆盖约三分之一的 WCAG 问题，不能替代人工判断，也不能承诺合规。

- 🚀 **免费扩展**：Loupe 是免费浏览器扩展，需桌面版 Chrome；点击图标即可扫描当前页面，无需注册，网址不会提交到外部；移动端可使用网页扫描器。
- 🧩 **扫描机制**：扩展在当前标签页本地运行 `axe-core`，按严重程度在页面上叠加显示问题，点击可定位具体元素，并展示失败规则、WCAG 参考和通俗解释。
- 🛠️ **修复辅助**：每个问题都提供面向非开发者的说明，并可选 AI 生成代码修复草案，用户审核后再应用。
- 📦 **报告导出**：扫描结果可导出为 PDF；`Agency` 计划支持白标报告，可加入客户 logo、封面、执行摘要和修复前后对比证明。
- 🌐 **站点爬取**：单次最多爬取 8 个页面并合并为一份整站报告；官网称提供 90+ 项自动化 WCAG 检查，覆盖 2.1 与 2.2 的 AA 级别。
- 🛡️ **隐私设计**：扫描完全在浏览器本地进行，不上传 URL，也不在服务器保留扫描列表；付费只解锁应用内功能，不改变页面分析位置。
- 📈 **定价方案**：`Free` 永久免费且不限扫描；`Pro` 每月 14 美元，增加一键 PDF、全站爬取和保存客户项目；`Agency` 每月 39 美元，增加品牌与无限客户报告；年付送 2 个月。
- ⚠️ **能力边界**：自动化测试只能覆盖约三分之一的 WCAG 问题；可查颜色对比度、缺失 alt 文本、表单标签、ARIA、标题和地标结构、链接与按钮名称、键盘焦点顺序，但 alt 文本是否准确、阅读顺序、字幕匹配、错误提示可理解性等仍需人工判断。
- 💡 **免费工具**：提供颜色对比检查器，支持 WCAG AA 与 AAA 并给出最近通过色建议；快速页面扫描可粘贴 URL 即时检查；无障碍徽章可在无阻断问题时放入页脚并链接实时复查。
- 🔑 **授权与计费**：通过 Polar 结账，许可证密钥邮件发送，无账号密码；每个浏览器粘贴一次解锁，取消通过收据链接，丢失可邮件 `billing@lucency.dev` 重发。
- 📚 **法规背景**：文章强调欧洲无障碍法案已在欧盟生效，美国 ADA 诉讼逐年增加；Loupe 用于提前发现机械性失败并指出需人工检查之处，但不应被用来宣称网站已经合规。

### [Nitrosend - 面向代理机构和构建者的 AI 原生电子邮件](https://nitrosend.com/)

Nitrosend 以 AI 原生邮件平台定位，将 campaigns、自动化 flow 和 transactional email 统一到品牌化工作流中，并让 AI agent 成为主要操作入口而非可选插件；用户可在 Claude、ChatGPT、Cursor 等 agent、代码或可选 dashboard 中创建、测试、审批和发送邮件，核心意义是把邮件运营从 UI 配置转向 agent 驱动，同时保留人工审批门槛。

- 🧭 **产品定位**：Nitrosend 将 campaigns、automated flows 和 transactional email 统一为品牌化邮件平台，面向代理商、内容营销、SaaS、电商与开发者；可按客户建立独立品牌和账户，并从 AI agent、代码或 dashboard 操作。
- 🧩 **Agent 入口**：提供 first-party MCP server `https://api.nitrosend.com/mcp`，暴露 32 个 typed `nitro_*` tools，覆盖 campaigns、automation flows、contacts、segments、templates、tests、approvals、delivery control、deliverability 和 analytics；OAuth 登录支持 Claude Code、Claude Desktop、ChatGPT、Cursor、Codex、Gemini CLI、Windsurf、VS Code 和 Zed。
- 🛠️ **开发者接口**：提供 REST API、TypeScript SDK `@nitrosend/sdk`、OpenAPI、CLI、Events API 和 Webhooks；事务邮件可通过 REST 或 Node SDK 发送。示例用 `templateId: 42` 和幂等键实现每张发票一次回执、重试安全。
- ⚙️ **流程生成**：给出品牌网站和目标后，系统学习品牌、映射触发条件、等待时间、判断逻辑并撰写每封邮件，生成后仍可编辑、测试和启用；审批前不会发送。示例 onboarding 等待 2 天检查用户是否创建项目，未创建则发送帮助邮件。
- 🔑 **Agent 注册与审批**：将 agent 指向 `nitrosend.com/SKILL.md` 可完成注册、激活发件人并发送首封邮件，无需 API key、dashboard 或人工；但向受众的实时发送仍必须通过 `nitro_control_delivery` 的人工审批门。
- 🔄 **自定义事件**：向 `POST https://api.nitrosend.com/v1/my/events` 发送自定义事件可触发监听该事件的 flow；若品牌中无对应 `contact_email` 联系人会自动创建；请求必须带 `Idempotency-Key` 头或 `idempotency_key` 体参数，重复请求返回已有事件；可用 `GET /v1/my/events` 与 `GET /v1/my/events/names` 查询。
- 📊 **Agent 使用数据**：截至 2026 年 7 月 16 日，94% 的 Nitrosend 操作已发生在 agent 内而非 UI；dashboard 非必需，campaigns、flows、contacts、segments、templates、tests、approvals 和 analytics 均可通过 MCP 或 REST 完成。
- 🎨 **模板与品牌**：提供 25 个可编辑模板，覆盖产品发布、欢迎、购物车提醒、订单确认等；编辑器或任意 agent 添加的 animated GIF 可保留动态；代理商可为每个客户使用独立品牌、客户自有账户并持续保留访问权。
- 📦 **定价与额度**：所有计划含无限联系人；付费计划含 3 个 agent inbox、无 Nitrosend footer，并支持自带发送和 AI key。年付折算为 Starter $16/月含 20,000 封，Pro $40/月含 60,000 封，Growth $120/月含 200,000 封，Scale $240/月含 500,000 封，Enterprise 面向 500,000+ 封；Free 含 5,000 starter emails 后每月 500 封。
- 🔍 **与 Resend 差异**：与 Resend 相比，两者都有 MCP server、agent skill 和 `.well-known` discovery；Resend 的 MCP 偏发送和事务邮件，Nitrosend 的 MCP 覆盖更广的营销运营，包括 campaigns、automation flows、segments、multi-brand Brand Kits、test sends 和 approvals，并同时提供事务 REST 与 SDK；还支持自带发送 key 经 Resend、Amazon SES、Postmark、Mailgun 或 SendGrid 路由。

### [Portacode — 始终在线的 AI 计算机、应用与商务邮箱](https://portacode.com/)

Portacode 将 AI agent、常驻计算机、业务应用、网站和邮箱整合到同一工作区：用户用自然语言描述目标，即可完成全栈搭建、真实浏览器与终端测试、部署和持续维护，并可在平台托管或自有 VPS、电脑、Proxmox 上运行。其意义在于把“生成代码”扩展为可长期运行、可检查且可迁移的真实系统，同时以套餐限额和独立计量约束 AI 与托管资源。

- 🚀 **产品定位**：Portacode 将 AI agent、常驻计算机、业务应用、网站和邮箱放入一个连接的工作区，用户无需编程或服务器配置即可描述目标并构建软件，同时保留对代码、数据和运行环境的控制。
- 🧩 **全栈执行**：AI 可创建工作区，生成前端、后端、数据库、认证和 AI 集成，在真实浏览器和终端中测试关键流程并自动修复，随后安全部署并通过 HTTPS 暴露运行中的应用，用户可检查每一层。
- 🔄 **生命周期**：同一工作区覆盖构建、测试、部署、监控、告警、修复和迁移，文件、已安装工具与配置在任务间持久保存，网站上线后仍可检查按钮和表单并持续修改。
- 🌐 **域名邮箱**：用户可挑选可用域名并在购买前查看价格，再让 AI 部署网站；可收发 `you@yourdomain.com` 形式的企业邮箱，也可从现成模板起步并定制品牌名称、颜色和图片。
- 🛠️ **常驻工作区**：每个隔离工作区拥有独立文件、工具和配置，可运行独立 agent 与应用，并按套餐的托管和 AI 额度进行定制；执行计算机必须保持在线，AI 用量与托管容量分开计量。
- 📦 **可迁移托管**：可选用 Portacode 托管，或部署到自有 VPS、电脑和 Proxmox，并在兼容机器间迁移代码、数据、容器和运行时，避免被平台锁定。
- 📱 **远程控制**：可通过手机、平板或桌面远程指挥连接计算机和服务器上的 `Codex`，经电子邮件或 Telegram 触达 agent 并接收长任务完成通知，查看文件、终端、Git diff、服务和资源使用及运行告警。
- 📊 **套餐限制**：付费套餐包含托管、企业邮箱和每月 AI 额度，年付另含上限的域名额度；免费套餐提供入门 AI 用量和托管试用，具体价格与限额需查看当前页面。

### [GIF Background Remover - 用 AI 制作透明 GIF - AdWorker](https://adworker.ai/tools/gif-background-remover/)

AdWorker 提供面向动画 GIF 的在线 AI 背景移除：上传 GIF 后由 AI 分离主体并导出保持动画的透明 GIF，支持人物、产品、动物和插画主体，提供人物模式与边缘优化、批量处理、按帧计费和游客免费起始额度，目标是替代逐帧手动抠图及单纯颜色移除流程。

- 🚀 **上线能力**：AdWorker 的 GIF Background Remover 可移除动画 GIF 背景并输出透明动画 GIF，而不是静态 PNG；适用于人物、产品、动物和插画角色，游客可用免费起始积分且无需注册。
- 🧩 **核心机制**：工具用 AI 在整段动画序列上分离前景主体，不需要选取背景色或调整颜色匹配容差；对人物可开启 `Person subject`，对头发和轮廓可选用 `Refine edges`。
- 🔍 **与颜色移除差异**：AI 方式按主体与周围场景分离，适合场景中的人物、产品、动物和插画；颜色移除只删除匹配选定颜色与容差的像素，更适合纯色背景。白底和绿幕 GIF 也走 AI 主体检测而非色度键选色。
- 📦 **文件与输出**：单个 GIF 最大 10MB、最多 500 帧；输出仍是动画 GIF。GIF 透明为二值透明，像素要么透明要么不透明，不像 PNG 支持部分透明。
- 📊 **批量与计费**：游客一次最多添加 5 个 GIF，登录后最多 30 个；最多 30 帧收 1 个基础积分，之后每增加最多 60 帧加 1 个基础积分，`Refine edges` 按 1.5 倍积分向上取整，单文件最多 9 个基础积分或 14 个含优化积分。
- ⚙️ **处理流程**：拖拽或点击上传 GIF，按主体选择是否开启 `Person subject` 和 `Refine edges`，工作区提交前显示积分成本；处理完成后可单独下载，或多选后打包为 ZIP。
- 🎨 **场景用途**：透明动画 GIF 可用于贴纸、梗图和社交帖子，直播警报与游戏叠加层，以及网站或应用横幅、产品演示和引导页动效，让页面背景透出而不是保留矩形背景。
- ⚠️ **质量与预览**：主体清晰、对比明显时分离效果最好；运动模糊和主体重叠会降低质量。透明 GIF 在某些查看器中会显示白底或黑底，可放到两种不同背景上验证透明区域是否真正透出。

### [Rafal Tomal 在 X 上：有人给我看了他们的 vibe-coded 网站，特别兴奋。我问他们现在是不是每次改网站内容都得写提示词……他们更兴奋了，给我看了他们的自定义编辑器。按块移动内容，点击编辑文本、间距、样式……为什么…… / X](https://x.com/RafalTomal/status/2128208686396953073)

Rafal Tomal 提到，有人展示了一个用 vibe-coded 方式搭建的网站，并为其定制了内容编辑器：用户可移动内容区块、点击编辑文本、间距和样式，从而避免每次修改内容都要重新写提示词。这一做法让 AI 生成网站具备类似 CMS 的日常编辑能力，但也引发了是否在重复造 WordPress 的疑问。

- 🧩 **核心机制**：该定制编辑器支持以区块移动内容，并可点击修改文本、间距和样式，目标是让站点内容变更不必依赖提示词操作。
- 💡 **反思**：Rafal Tomal 质疑，既然 WordPress 免费且已提供成熟的内容管理与编辑能力，为何还要在 vibe-coded 网站中重建类似系统。

### [Louis Lazaris (@LouisLazaris) / X](https://x.com/LouisLazaris)

提供的正文并非技术文章，而是 Louis Lazaris 在社交平台上的个人资料页。该页面只包含身份介绍、两份技术简报的网址、个人站点与社交链接，以及关注和粉丝数量等信息，因此无法从中提炼产品发布、版本更新或技术机制等内容。

- 📝 **内容性质**：正文是一份社交账号个人资料页，并非文章正文，缺少可总结的技术主题、版本号或功能发布信息。
- 🏢 **身份信息**：资料显示 Louis Lazaris 是两份技术简报的创办者，简介中自述为 "Chairman of the Bored."，账号自 2009 年 5 月加入。
- 🔗 **相关链接**：列出技术简报站点 webtoolsweekly.com 与 techproductivity.co，个人网站 impressivewebs.com，以及聚合链接 bio.link/louislazaris。
- 📊 **账号数据**：页面显示该账号关注 716 人、拥有 5,497 名关注者，并带有 Posts、Replies、Reposts、Media 等内容分类标签。

### [Bluesky 上的 @louislazaris.com](https://bsky.app/profile/louislazaris.com)

提供的正文并非技术文章，而是前端开发者 Louis Lazaris 在 Bluesky 的个人资料页内容；其中只包含他的身份信息与项目链接，没有可整理成技术周刊摘要的产品发布、版本更新或技术机制说明。

- 🔗 **资料性质**：正文为 Bluesky 个人主页（did:plc:6if43vohxmohxuooa7bkkw5q），包含简介、外链和一个 YouTube 频道，不含文章正文或可摘录的技术内容。
- 💻 **身份信息**：Louis Lazaris 自述为前端开发者及 newsletter 策划者（newsletter curator），个人站点为 louislazaris.com。
- ⚙️ **相关项目**：列出三个 newsletter 与站点链接：webtoolsweekly.com、techproductivity.co、vscode.email，以及面向吉他爱好者的 YouTube 频道 youtube.com/@tunejotter。
- ⚠️ **信息缺口**：页面提示需要启用 JavaScript 才能使用 Bluesky，并指向 bsky.social 与 atproto.com 了解协议，未提供任何版本号、发布信息或技术细节可供总结。

### [向 Web Tools Weekly 提交工具](https://webtoolsweekly.com/submit)

技术周刊发起工具推荐征集，面向前端及 Web 开发者、程序员和设计师，接受库、框架、插件、脚本、Web/桌面/移动应用、API/服务和编辑器/IDE 等工具，不接受文章或教程；生产力相关工具已分流至 Tech Productivity，并可通过相同渠道提交。

- 📦 **征集范围**：面向前端开发者及 Web 开发者、程序员、设计师，征集库、框架、插件、脚本、Web 应用、桌面应用、移动应用、API/服务、编辑器/IDE 等工具。
- 💬 **提交渠道**：可通过 X 或 Bluesky 提交；X 上私信 @LouisLazaris，Bluesky 上联系 @LouisLazaris.com，Bluesky 聊天开放。
- 🗓️ **开放时间**：X 私信在每周一和周二开放；Bluesky 聊天开放。
- ⚠️ **内容限制**：不接受文章或教程，此类内容不会被收录。
- 🔄 **分流说明**：生产力相关工具已移至另一份通讯 Tech Productivity，仍可通过上述信息提交。

### [clipart.studio — 杂志拼贴制作工具](https://clipart.studio/)

clipart studio 是一个由 Sami Smith 制作的杂志剪贴拼贴模拟器，在浏览器中运行且依赖 JavaScript，素材来自 Internet Archive 的杂志页面与 Wikimedia Commons CC0 图片，支持裁剪、排版、下载拼贴图以及提交公共画廊，并声明不追踪用户或存储个人数据。

- 🧩 **核心机制**：该工具在浏览器中运行，需要 JavaScript；素材架子连接 `Internet Archive` 杂志与 `Wikimedia Commons CC0` 图片，也支持 `upload your own` 上传自有素材。
- 🎨 **裁剪与画布**：可通过拖动描摹或点选轮廓来剪出形状，并支持双指缩放；剪切垫外的碎片不会进入打印结果，画布提供 50% 缩放与 fit 适配。
- 🛠️ **排版快捷键**：支持 `⌘Z`/`⌘⇧Z` 撤销重做、方向键微移（按 `⇧` 为 10px）、`]`/`[` 调整前后层（按 `⇧` 置顶或置底）、`⌘G`/`⌘⇧G` 分组取消分组、`Delete` 删除选中对象、`M` 显示或隐藏素材架、`Esc` 取消选择或取消裁剪。
- 📦 **下载与投稿**：拼贴图可下载为 `PNG` 或 `JPG`，支持 `1×`/`2×` 倍率与白色纸张背景；可提交到公共画廊，需审核后展示且通常较快，提交时可填写可选的 `signed by`。
- 🌐 **素材故障回退**：当 `Internet Archive` 不提供页面或页面被下架时，界面会提示重试、返回封面，或从 `Internet Archive` 下载 PDF 后用 `upload your own` 重新导入。

### [Web Tools Weekly | 面向网页开发者的每周简报](https://webtoolsweekly.com/)

提供的正文是 Web Tools Weekly 的订阅页与读者评价，不是具体技术文章；页面展示 15,918 名订阅者、每周一封邮件、无垃圾邮件承诺，并说明数据收集与跟踪遵循 EmailOctopus 隐私政策，站点受 reCAPTCHA 保护。

- 📈 **订阅规模**：页面显示 Web Tools Weekly 拥有 15,918 名订阅者。
- 🗓️ **发送频率**：该周刊每周发送一封邮件，并强调无垃圾邮件。
- 🧩 **内容定位**：读者评价称其提供新 Web 工具和库、JS 技巧，面向前端开发者。
- 🛡️ **隐私合规**：订阅表单说明数据收集、存储和跟踪遵循隐私政策与条款，并使用 EmailOctopus 和 reCAPTCHA。
- 💬 **读者反馈**：页面展示多条读者评价，称其通过 awesome 测试、是优秀技术周刊之一并获长期订阅。
- ⚠️ **信息限制**：正文未包含具体工具发布、版本号、API 或技术机制，无法形成产品更新类摘要。
