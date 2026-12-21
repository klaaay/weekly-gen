# [How Miro got rid of a 12 year old Angular legacy in 30 days](https://reactdigest.net/newsletters/2435-how-miro-got-rid-of-a-12-year-old-angular-legacy-in-30-days)

### [React Digest：邮件简报](https://reactdigest.net/)

React Digest 是由 Bonobo Press 运营的 React 开发者每周邮件通讯页面，主要介绍订阅价值与读者反馈；正文没有具体技术文章或版本更新，仅说明最新一期尚未在页面中呈现。

- 📚 **通讯定位**：React Digest 面向 React 开发者，每周提供一期手工挑选的精选内容；页脚显示其运营时间为 2013–2026 年。
- 📈 **订阅规模**：页面称已有超过 20,659 名前端软件工程师订阅，每周接收一封邮件。
- 🧩 **内容形式**：每期由编辑挑选文章并附简短摘要，强调帮助读者节省筛选优质内容的时间，并持续学习新知识。
- ✅ **读者反馈**：页面引述的读者评价认为文章编写质量高、内容实用；读者还特别提到有关 React 并发模式（concurrent mode）的文章很有收获。
- 🔍 **页面信息边界**：页面正文只有订阅宣传、读者评价和 Newsletters、Privacy、Advertise 等页脚链接，没有给出具体文章、API 或版本号等可摘要的技术细节。

### [Miro如何在30个工作日内摆脱沿用12年的Angular.js遗留系统](https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/)

Miro 高级工程师 Ahmed El Gabri 用约 30 个工作日、56 个合并 PR 和编码代理，将已停止维护的 Angular.js 1.8.2 从约 700 万行 TypeScript 客户端 monorepo 中彻底移除，使 166 处引用归零。该案例说明，长期停滞的迁移可在可度量 CI 约束、依赖顺序、人工审查、特性开关和对抗式验证下，由一名工程师结合代理推进；但代理并非自主决策，过程中仍出现一次 P3 生产问题和若干自信的错误判断。

- 🎯 **迁移背景**：Miro 客户端首提交于 2014 年 5 月即引入 Angular.js，至 2026 年仍在向所有看板用户发布 1.8.2；该框架于 2021 年 12 月 31 日结束生命周期且不再提供安全补丁，代码库中仍有 166 处引用。
- 🧩 **长期停滞**：React 迁移早已进行，但 React 与 Angular.js 的双向桥接让两套框架可长期共存，缺少强制淘汰旧框架的机制；过去六年的专项团队、tiger team 和承包商尝试都让位于产品路线图。
- 🛠️ **隐性依赖**：清理难点不在搜索 import，而在框架长期存在形成的隐式行为：全屏 div 上的空 click 监听维持了 Chromium 触摸目标行为；wireframe 依赖 digest 周期重绘；`@types/angular` 仅通过 tsconfig 的 `types` 条目加载而无 import。
- 🧪 **可行性验证**：作者先用 ESLint 7 迁移 Oxlint 测试编码代理：此前多种模型失败，Claude Fable 5 在 Claude Code 中花两小时制订计划，批准后两个半小时产出首次 CI 即通过的 PR，lint 时间从约 11 分钟降至约 90 秒；关键是目标可度量且代理能用 CI 自检。
- ✅ **锁定下降趋势**：首个 PR 用解析代码的扫描器替换正则脚本，按 directive、component、template、依赖注入注册和包导入等类型统计并写入仓库 JSON；pre-commit 与 CI 禁止计数上升，lint 规则阻止新文件导入 Angular.js。
- 🔄 **执行流程**：代理按依赖拆解任务并提交 draft PR，作者逐个人工审查，自己编写的 skill 负责盯 CI 和端到端测试直至通过；涉及产品行为的改动置于特性开关后逐步放量，旧版本只有在 React 版本稳定 100% 一段时间后才删除。
- ⚙️ **清理顺序**：迁移按无依赖代码、共享服务、桥接层、运行时、构建配置、扫描器、残留命名的顺序推进；到运行时阶段，仅剩一个 bootstrap 文件中的四个真实 import，移除过程因此变得常规。
- 🔍 **对抗式核验**：运行时删除前，25 个代理并行梳理六个代码区域，随后另一组代理专门证明前一组结论错误，在动手前推翻了 19 个可安全删除判断中的 10 个，例如运行时给 Angular.js `Scope` 原型打补丁的 helper 和无 import 图可见的 CI 扫描脚本。
- 🛡️ **发布风险控制**：无明确归属或测试薄弱的功能先在特性开关 0% 下发布，逐步放量并观察错误与客户反馈，达到 100% 后再删旧实现，同时在事故频道说明回滚开关；一次 5,249 行模板删除前相关模板已一周未渲染。端到端套件默认关闭开关导致测试检查旧路径，作者用不合并的 canary PR 强制开启开关跑全量测试。
- ⚠️ **问题与遗留**：期间出现一次 P3 生产问题，通过关闭特性开关立即缓解，三小时后修复上线；wireframe 组件迁到 React 时几乎一比一复制了 Angular.js 架构，后续重写建议已进入所属团队 backlog。
- 📊 **迁移结果**：2026 年 7 月 1 日至 9 月 2 日用约 30 个工作日完成，166 处引用降至 0，合并 56 个 PR，另开 4 个不合并的测试 canary PR；改动约 1,101 个文件，新增 19,456 行、删除 27,751 行，净减 8,295 行，运行时包、类型、构建配置、双向桥接、扫描器及残留命名均已移除，客户端不再加载框架 chunk。
- 💡 **成本与协作**：模型使用成本约 14,000 美元，作者估计其中 80% 至 90% 用于该迁移；超过 50 名工程师跨团队审查 PR，三名同事参与验证和发布风险最高的迁移。相比六年反复尝试或为停止维护的框架购买长期支持合同，该成本仍较小。
- 🧠 **核心经验**：作者将模式称为半自主：人设定计划、审查每个改动、质疑代理结论、与代码归属团队沟通并决定上线方式；代理的价值是让一名工程师在兼顾日常工作的情况下持续推动，而 CI 棘轮、依赖排序、特性开关和证明删除不安全的核验才是成功关键。

### [使用“corner-shape”创建斜切角 • Josh W. Comeau](https://www.joshwcomeau.com/css/bevel-corners/)

文章围绕 CSS 新属性 `corner-shape`，介绍如何用 `corner-shape: bevel` 制作复古科幻风格的斜切角按钮和平台效果。该属性目前仅在 Chromium 中受支持，Safari 27.3 beta 和 Firefox 162 nightly 已实现；作者建议将其作为渐进增强使用，并详细拆解了斜切角与边框颜色、伪元素、描边、嵌套边框及不同圆角半径组合的配合方式，同时指出 Chrome 修复和焦点轮廓可访问性问题。

- 🚀 **背景与支持**：作者在发布按钮 UI 音效 NPM 包时大量使用斜切角，借此介绍 `corner-shape`。截至 2026 年末，该属性仅在 Chromium 支持，Safari 27.3 beta 和 Firefox 162 nightly 已实现，适合作为渐进增强。
- 🧩 **基础机制**：`corner-shape: bevel` 会改变 `border-radius` 的绘制方式，把原来的四分之一圆弧变为斜线；`border-radius` 仍控制切角深度，按水平/垂直方向计算，最大为元素尺寸的一半。
- 🎨 **边框与体积感**：`corner-shape` 会改变真实边框盒，因此 `outline` 和 `box-shadow` 能跟随斜切角。仅在单侧设置边框时，边框宽度会沿斜边逐渐收窄到 0，可用于制造凸起平台或按钮的立体错觉。
- 🐛 **Chrome 相邻边框问题**：文章写作时 Chrome 中存在不同颜色相邻边框在斜切角处重叠的 bug，该问题已在 Chrome Canary 修复，预计随 2026 年 12 月 8 日发布的 Chrome 159 上线；在此之前可用独立伪元素承载各侧边框规避。
- 🛠️ **八边形分段边缘**：要让顶部三条边为亮色、底部三条边为暗色、两侧为中间色，可用 `::before` 和 `::after` 分别绘制上下边缘：伪元素高度匹配 `--r`，只给顶部或底部两个角设置 `border-radius`，并省略相对一侧的边框。
- ⚠️ **侧边与焦点轮廓**：直接给父元素加 `border` 会包住上下伪元素并留下间隙，可改用 `outline` 配合负 `outline-offset` 绘制侧边；但 `outline` 也用于焦点指示，不应直接用于按钮、链接或输入框，建议把斜切效果放到外层 `div`，或改用子元素构造侧边。
- 📦 **嵌套边框**：通过外层和内层两个斜切盒，并反转明暗关系，可以做出类似凹陷孔洞或内嵌平台的嵌套边缘，例如外层较暗、内层顶部较亮；作者建议用 HSL 调整饱和度和亮度来调试配色。
- 🔄 **角度切角与延伸**：`border-radius` 的 `/` 是分隔符，可分别指定水平和垂直半径；为两侧设置不同半径能生成非对称或带角度的斜切效果。文章还提到 `corner-shape: squircle` 配合椭圆半径可得到更自然的圆角，但未展开。

### [无形的形状](https://sorenblank.com/craft/the-invisible-shape)

文章围绕上下文菜单中子菜单的“隐形形状”展开，解释光标从父菜单项斜向移动时为何容易误触并导致子菜单收起，并从 Xerox Alto 的早期菜单、Steering law 一直梳理到现代 Web 的多种解决方案，包括固定超时、曲面 SVG、安全三角形、Amazon 专利方案和基于速度的意图预测。其意义在于揭示这些交互细节背后的数学与工程取舍，并讨论它们对慢速操作者、运动障碍用户以及未来原生菜单能力的启示。

- 🧭 **历史起点**：1976 年 Xerox Alto 的 Smalltalk-76 引入了实用的弹出上下文菜单，Dan Ingalls 发明的 BitBlt 让菜单可以快速覆盖屏幕并在消失后无需重绘；1984 年的初代 Mac 没有子菜单，子菜单直到 1987 年的 Mac II 和 Mac SE 才出现。
- 🎯 **核心难题**：大菜单需要按层级折叠成子菜单，但早期实现要求光标沿父菜单项水平直线移动，稍微滑出就会关闭子菜单；Steering law 可表示为 T = a + b × (A / W)，父菜单项到子菜单的通道又长又窄，菜单越宽问题越明显。
- 💡 **隐形形状**：Bruce Tognazzini 在 20 世纪 80 年代为 Mac 分层菜单设计了形似 < 的缓冲区，只要光标平均每向下移动一点就横向移动几像素，菜单就保持打开，不限制移动速度；这成为后来安全三角形方案的共同原型。
- ⚠️ **固定超时的局限**：离开父菜单项后等待固定时间再关闭，例如 300ms，对快的用户太慢、对慢的用户太快；Windows 曾用约半秒宽限期，但 Tognazzini 指出人在更容易出错时会放慢而不是加速，因此谨慎的用户反而受罚。
- 🎨 **曲面 SVG**：Hakim El Hattab 在 CSS Day 2019 展示了动态曲面 SVG：测量父菜单项和子菜单的矩形后，用二次贝塞尔曲线 Q 绘制连接二者的闭合路径并挖掉父项本身，相比直线三角形覆盖更少上下相邻行，也更贴合光标进入子菜单的自然轨迹。
- 🧩 **DOM 安全区域**：Andreas Eldh 的方案用 div 和 CSS clipPath polygon 在光标与子菜单上下角之间构造不可见三角形，并随鼠标位置更新；问题是真实 DOM 每次 mousemove 都需重渲染，快速移动时可能跟不上，而且覆盖层会阻挡下方菜单项的悬停和点击，Adobe React Aria 团队因此放弃。
- 🔍 **Amazon 方案与专利**：Ben Kamens 在 2013 年分析 Amazon“Shop by Department”菜单后写出 jQuery-menu-aim，使用纯数学判断而非 DOM；Amazon 的专利 US9733783B1 由 Gareth Farrington、Michael Brundage 和 Drew Stamps 于 2012 年 11 月 1 日申请，包含主三角形、按 M、N、P 参数加宽的两条三角形以及光标周围的小圆，参数可从用户移动数据中得出，甚至可按用户调优。
- ⚡ **速度与意图预测**：Base UI 和 macOS 菜单使用不生成 DOM 的数学安全区域，并检查光标速度；Base UI 的阈值为 0.1 px/ms，另用 40ms 定时器处理光标停止，每次 mousemove 检查是否有更深子菜单、是否到达子菜单、是否停止、是否过慢以及是否仍在安全区域内。
- ♿ **无障碍取舍**：React Aria 用 Math.atan2 比较角度而非三角形，将上下允许角度放宽 15°，连续两次错误移动才关闭，并为触摸和笔输入跳过该逻辑；它选择较长超时而非速度检查，因为运动障碍用户可能需要更久。速度检查会在用户过慢时关闭子菜单，与 Tognazzini 的 < 区域“无论多慢都保持打开”相反，是需要权衡的限制。
- 🔄 **单向保护**：macOS 的安全三角形只在从父菜单进入子菜单时生效，返回父菜单时不会保留，父菜单行会立即高亮；这体现了保护区域通常是单向的，而不是双向常驻。
- 🌐 **未来方向**：当前 Base UI、Floating UI、Radix、React Aria 等库各自实现子菜单保护逻辑；Open UI 正在讨论原生菜单元素，其中一项建议是让浏览器直接处理悬停延迟和安全三角形，从而避免各库重复实现。

### [在我们的 Ember 应用里构建我们想要的 React 未来](https://fin.ai/blog/building-the-react-future-inside-the-ember-app)

Fin 正把约200万行、已有10年历史的 Ember 应用迁移到 React，同时维持30多个产品团队每天约45次生产发布。其做法是先定义 React 终态和统一技术栈，再以嵌入 Ember 的 React Island 按页面渐进迁移，最终重建平台层完成无 Ember 的 flip；过程中大量借助编码 Agent 和 PR 审批 Agent 提升迁移与守门效率。目前代码库中 React 已多于 Ember。

- 🎯 **目标与规模**：Fin 的 Ember 应用已有约10年历史、约200万行代码，30多个产品团队每天向生产发布约45次。Frontend Experience 团队推动迁移并设定两个目标：尽量减少对持续交付的干扰，以及在推进中快速试验和学习。
- 🧭 **先定终态**：团队先回答“一个真正构建良好的 React 应用是什么样”，再反推 Ember 如何迁移。四项原则是符合 React 习惯、开箱即用、渐进复杂度和更好的开发体验；例如用 `TanStack Query` 替代 Ember Data 的心智模型，因服务端状态已由它管理而未引入 Redux 或 MobX，并用 `Lingui` 把英文源文案直接放在组件代码中。
- 📦 **统一技术栈**：选定 `React Router`、`Lingui`、`TanStack Query`、`Tailwind`、`React Hook Form`、`Vite` 和 `Vitest` 等作为标准栈，避免每个团队自选方案。每个决策都记录在一页式决策文档中，后来这些记录也成为 Agent 的上下文。
- 🔄 **迁移路径**：否决大爆炸重写和 outside-in 方案，采用改进的 inside-out  strangler fig 模式：不是把零散 React 组件塞进 Ember 页面，而是把完整 React 页面作为独立路由嵌入 Ember。这样可沿用 Ember 的平台能力，并让沿途代码在最终 flip 时无需重写。
- 🧩 **React Island**：iframe 方案因弹窗和浮层无法越界、`React DevTools` 体验差、Product Tours 无法看见 iframe 内部而放弃，改为直接挂载到 Ember 页面的 `React Island`。它用 `Shadow DOM` 隔离样式，功能上尽量不依赖 Ember，只共享 locale、theme 等少量全局值；自带完整 `React Router`，但 URL 始终由 Ember 主导，两个路由器互相传递路由控制权。
- 🔗 **小型 Bridge**：通过 pub/sub 的 `Bridge Event`，React 可请求 Ember 展示通知、打开 paywall 或上报分析事件，从而先交付页面而不必立即重建平台层。每个桥接事件都是未来要清理的债务，新增需团队审查，且避免把 Ember 状态传入 React；这份短而明确的清单后来适合由 Agent 做机械式清理。
- 🛠️ **团队推广**：推广分阶段进行：先自建首个页面以打通 CI、部署、Ember 加载和 Island 基础设施；再引入首个产品团队；随后由 FX 工程师嵌入协助并补齐设计系统 Surge、富文本编辑器 Composer 等能力；最后通过学习中心、教程、文档、Loom、Master.dev 和 React week 实现自助。新页面、面板和跨切面功能默认用 React，但 bug 修复、小改动、与现有 Ember 页面紧耦合的功能及尚无 React 等价物的复杂功能暂留 Ember。
- 🧠 **Agent 参与**：Claude Code 等编码 Agent 出现后，团队构建 React skill 来编码标准并指向架构决策记录，Team 2x 构建 PR 审批 Agent 按同一标准审查变更。约360名工程师已提交过 React 代码，其中多数此前不会 React；目前约74%的 PR 由审批 Agent 自动批准。
- ⚡ **完成 flip**：flip 指部分应用完全不再运行 Ember。团队为此重建通知、toast、命令面板、分析、可观测性等平台层；因终态清晰，只需定义 Ember 行为在 React 中的重实现模式，并用 Agent 评估、规划迁移和验证。最复杂且高频使用的 Inbox 原计划最后迁移，却成为首个完成 flip 的功能。
- 📈 **当前进展**：11月最后一周合并了1,337个 React PR 和303个 Ember PR，React PR 数量超过 Ember 的4倍；几乎所有 PR 现在都由 Agent 编写，代码库中 React 代码量也已超过 Ember。

### [为什么我们要加倍投入单一代码库：Zalando 基于 React Native 的移动应用](https://engineering.zalando.com/posts/2026/11/doubling-down-on-one-codebase.html)

Zalando 正在加码 React Native 与单一代码库战略：Android 和 iOS 共享一套代码，未来进一步覆盖 Web。目前每平台约 100 个屏幕中已有超过 90% 迁移到 React Native 和自研 Rendering Engine，迁移屏幕无崩溃会话率高于 99.95%，并通过自建 OTA 每 1–2 周向最新版本设备下发 JavaScript 更新。文章回顾了在不停止功能开发的前提下逐屏迁移、A/B 测试与性能追赶的实践，并解释为何在 AI 编程代理降低多端开发成本的背景下仍选择统一代码库，以及下一步独立 App 壳、Web 统一和内置埋点等计划。

- 📊 **迁移现状**：每个平台约 100 个屏幕中已有超过 90% 运行在 React Native 和 Rendering Engine 上，iOS 与 Android 共享代码，Web 仍独立。迁移屏幕的无崩溃会话率高于 99.95%，新商品详情页 p90 Meaningful Render Time 相比优化前在 iOS 提升约 10%、Android 提升约 36%。
- 🔄 **渐进迁移**：迁移按屏幕推进，先进入共享代码库，再通过 feature toggles 和 A/B 测试开放给小比例流量，监控达标后才全量。当前 React Native 作为库嵌入既有原生 App，属于 brownfield 方案；Zalando 正在建设最终替代它的独立 React Native App 壳。
- ⚡ **OTA 下发**：React Native 的 JavaScript 层可绕过 App/Play Store 发布直接更新。自建 OTA 每 1–2 周发布，后台下载并在下次启动时应用，目标是缩短到数天。CI/CD 打包 JavaScript，元数据写入 DynamoDB，资源经 S3 和 CDN 分发，设备按操作系统、发布渠道和原生版本调用检查更新 API；服务端用基于 bsdiff 的工具生成差分包，设备只下载增量。所有响应均签名，原生层状态机决定下载与应用时机，加载失败时回退到上一可用包，并按渠道和原生版本渐进放量；每个原生版本拥有独立更新流。
- 🧩 **统一引擎**：Rendering Engine 用 Entities 描述渲染内容，Rules 将实体映射到 Renderer，Renderer 自带数据查询和 UI，Traits 保存购物车、心愿单等共享状态。核心只保留平台无关逻辑：选择 Renderer、注入数据并构建屏幕，以不可变状态更新 Trait，只重渲染依赖变化部分的 Renderer，并随屏幕进出暂停、恢复或释放订阅。Web 与 React Native 的环境差异移入适配器，埋点、实验和可观测性成为插件。
- ⚙️ **工程复用**：Rendering Engine 已支撑约 90% 的 Zalando Web 页面，其后端驱动页面组合、数据查询和错误处理能力可直接复用到 App，Web 与 App 工程师也在同一代码库工作。ZDS 作为跨平台组件库内置无障碍和主题支持，并复用 Web 与原生设计令牌，组件修复可随下一次 OTA 到达用户。内部电商展示应用已让同一代码库运行在 Next.js、Vite、Expo 和自研 Node 服务器上，同时充当跨平台契约测试。
- 🎯 **跨端一致性**：同一套 Renderer 和 Trait 让尺寸与颜色选择、实验行为和错误处理在 iOS、Android 上保持一致，未来 Web 加入共享代码库后也相同；平台差异只在明确需要时出现。埋点将内置于 Renderer：每个 Renderer 只定义一次事件，各端发出相同轻量事件，再由服务端补充更丰富上下文，减少三端事件漂移和人工同步。
- 🧠 **代理协作**：在 spec-driven 开发中，一份规格对应一个代码库只需一份实现、审查和测试；对应三端则需三份实现和三套测试，漂移风险更高。单一代码库还把 skills、MCP servers、文档等代理上下文集中到一处维护，避免重复消耗 token 和审查时间；即便代理能维持三套架构一致，底层平台差异仍会重新引入行为漂移。
- 📈 **性能优化**：团队以 Meaningful Render Time、单屏内存和滚动帧率为核心指标，通过 A/B 对比定位问题。每个 OpenTelemetry span 同步跨原生桥曾阻塞 JS 线程，单个商品详情页约产生 100 个 span；消除重复同步调用后，单屏开销在 Android 从约 6 ms 降至 0.5 ms，iOS 从约 3 ms 降至 0.04 ms。未压缩的埋点和数据查询、颜色切换触发整页导航、内存溢出等问题也被修复，并增加了在屏幕离开导航栈后释放状态和缓存的垃圾回收器。Trait store 查询改为常数时间后，商品详情页订阅暂停与恢复快约 35 倍，商品列表 Trait 操作从约 9 ms 降至 0.05 ms；仅加载当前语言翻译使 Android JavaScript 启动时间减少 30%–40%。
- 🧪 **性能护栏**：每个屏幕现在自动上报帧率、内存和 JavaScript 线程延迟；基于 Reassure 的渲染性能回归测试会在 Pull Request 中提示明显变慢，AI 代码审查会标记线性或更差复杂度的框架代码。按屏幕划分性能预算以及把性能分析纳入 CI 仍待建设。
- ⚠️ **迁移代价**：为在迁移期间继续并行开发功能，App 内暂时同时存在两套 HTTP 栈、两套导航系统和大量原生桥，例如 React Native 屏幕修改心愿单后需通知原生 Tab Bar 更新角标。每个桥都需要在 TypeScript、Swift 和 Kotlin 间保持契约一致，边缘情况往往在两端接通后才暴露，但独立 App 壳最终会移除这些临时桥。早期为快速支持 App，框架直接搭建在 Web 基础上，导致 Web 与 App 代码路径纠缠、互相回归；外部依赖也带来风险，例如 React Native 0.84 后 Hermes 在 iOS 上多占用约 100 MB 内存，只能等待后续版本修复。
- 🔮 **下一步**：Zalando 计划完成独立 React Native App 壳以移除 brownfield 连接层，推进 Web、Android 和 iOS 共用一套代码，并推出内置埋点；同时把 OTA 发布频率从每 1–2 周缩短到每几天一次。

### [超越 onSubmit 的 React 表单：使用与不使用 useActionState 的 action Prop](https://www.gmoniava.com/blog/react-forms-beyond-onsubmit-useactionstate)

React 表单提交除 `onSubmit` 外可使用 `action` prop；本文对比单独使用 `action` 与结合 `useActionState`，核心变化是 `useActionState` 直接提供 pending 状态、存储提交结果、顺序排队多次提交，并可在兼容框架中配合 React Server Function 实现无 JavaScript 提交后仍显示返回状态，从而减少手写状态和辅助组件，同时保留渐进增强与客户端校验能力。

- 🧩 **Hook 机制**：`useActionState(reducerAction, initialState)` 返回 `state`、`dispatchAction` 和 `isPending`；调用 `dispatchAction(payload)` 时执行 `reducerAction(previousState, payload)`，首次 `previousState` 为初始值，之后为上次返回值，返回值成为新 `state`。`dispatchAction` 需在 Transition 中调用，传给表单 `action` 会自动启动 Transition。
- 🎨 **表单示例**：以邮件订阅表单为例，输入框保持非受控，`onChange` 中用 `validateEmail` 校验当前值并把字段错误存入 `emailFieldError`；表单使用 `noValidate` 显示自定义消息。示例跳过服务端格式校验，仅模拟 `test@example.com` 已订阅并返回整体提交错误，而非字段错误。
- 🛡️ **服务端校验**：客户端校验可被绕过，服务端仍应调用 `validateEmail`；失败时可返回整体提交错误或字段错误，字段错误还需与本地 `emailFieldError` 协调。使用 `useActionState` 时服务端错误可通过 Hook 返回的状态暴露。
- 🛠️ **单独 action**：单独使用 `action` 时，pending 状态要在子组件中通过 `useFormStatus().pending` 读取，成功和错误消息需自行用 `useState` 管理；`await` 后的状态更新需额外包在 `startTransition` 中，否则不是 Transition 更新。
- ✅ **Hook 简化**：结合 `action` 时可直接在组件中读取 `isPending`，无需仅为读取 pending 而拆分 `SubmitButton` 和 `FormMessages`；提交函数返回的结果存入 `result`，不再需要单独的 `success` 和 `error` 状态。
- 🔄 **隐藏旧消息**：两种方式的消息都描述最后一次提交，用户继续输入时仍会保留；单独 `action` 可直接清空消息状态。`useActionState` 可发送重置 payload 或使用独立 `showResult` 开关隐藏旧消息，但发送重置 payload 时需注意返回状态会成为下一次调用的 `previousState`，因此只应清除结果消息而保留其他信息。
- 📦 **保留输入值**：两个示例都使用非受控输入，提交函数正常结束后 React 会自动重置表单；单独 `action` 需自行把提交值存入状态并用作字段 `defaultValue`，`useActionState` 可把 `email` 随提交结果一起返回，再用 `defaultValue={state.email}` 保留已提交值。
- ⚡ **多次提交**：`useActionState` 会排队并按顺序执行多次 `dispatchAction`，每次把上次返回状态传给下一次调用；单独 `action` 的提交可能并发执行。若每次异步操作后递增计数器，从 0 连续提交三次，使用 Hook 会得到 1、2、3，而单独 `action` 可能都读到 0 并写成 1；函数式更新可修复丢失递增，但不会让异步调用串行化。
- ⚙️ **await 后更新**：在 `useActionState` 的提交函数中，返回结果即可成为新状态，因此通常无需再包 `startTransition`；但若在 `await` 后直接调用状态 setter，仍需用 `startTransition` 包裹，使其成为 Transition 更新。
- 🌐 **渐进增强**：在兼容框架中把 React Server Function 传给 `useActionState`，再把返回的 dispatch 函数作为表单 `action`，表单在 JavaScript 加载前或禁用时仍可提交，并能显示 Server Function 返回的状态或错误；单独 `action` 虽可无 JavaScript 提交 Server Function，但不能显示其返回状态。
- 🔗 **组合 onSubmit**：可同时保留 `action={dispatchAction}` 以支持无 JavaScript 提交，并在水合后添加 `onSubmit`：调用 `event.preventDefault()` 阻止自动执行，运行自定义客户端校验后，在 `startTransition` 中调用 `dispatchAction(formData)`。服务端字段错误可通过 `result` 返回，无 JavaScript 用户提交后可见，有 JavaScript 用户还能获得即时校验反馈，但需协调服务端字段错误与本地字段错误。

### [编程文摘：电子邮件通讯](https://programmingdigest.net/?utm_source=web-archive&utm_campaign=react)

该页面是 Bonobo Press 运营的 Programming Digest 简报的订阅入口。Programming Digest 是面向软件工程师的每周邮件简报，主题是人工精选文章并附带简短摘要，帮助读者节省寻找有价值内容的时间，并每周学到新内容。页面还展示了订阅规模、读者评价，以及订阅表单为防止机器人提交而设置的隐藏字段；页面正文未包含具体文章内容。

- 📚 **内容形式**：每周以一封邮件推送人工精选的文章，每篇附简短摘要，卖点是省去筛选内容的时间、每周都能学到新东西。
- 📈 **订阅规模**：页面宣称有超过 19,677 名软件工程师订阅，但未列出具体读者所在公司。
- 💬 **读者评价**：页面引用读者反馈作为社会证明，例如有人关注 API 设计，认为相关选题很贴合需求，称 Moving Faster 是「awesome find」，另有人表示每期都能学到东西。
- 🛡️ **订阅表单**：订阅表单包含一个隐藏的防止机器人填写的字段，提示文字为「If you are a human, ignore this field」，用来过滤机器人提交。
- 📦 **站点信息**：版权标注为 © 2013-2026 Bonobo Press，页脚提供 Newsletters、Privacy、Advertise 链接；页面未包含具体文章正文或版本号等技术细节。

### [科技领导力：电子邮件简报](https://leadershipintech.com/?utm_source=web-archive&utm_campaign=react)

这是一份面向 CTO、工程经理和资深工程师的技术领导力电子通讯，由 Bonobo Press 出品，每周一和周四各发送一封邮件，精选技术领导力与工程管理相关文章并附简短摘要，帮助读者节省筛选内容的时间并持续学习，目前已有超过 27,600 位工程领导者订阅。

- 🎯 **订阅定位**：面向 CTO、工程经理和资深工程师，目标是提升技术领导力，覆盖管理、沟通与组织协作等主题。
- 🗓️ **发送频率**：每周一和周四各发送一封邮件，读者需要订阅后通过邮件接收内容。
- 📚 **内容形式**：每期精选文章并附简短摘要，重点在于节省读者寻找优质内容的时间，并确保每周都能学到新东西。
- 💬 **读者反馈**：读者评价集中在领导力建设文章的质量、架构讨论、会议、规划，以及沟通和授权等主题，其中关于授权的文章受到特别关注。
- 🏢 **出品信息**：该通讯由 Bonobo Press 出品，版权年份为 2013-2026，官网还包含新闻通讯、文章、隐私和广告等入口。

### [C# Digest：电子邮件简报](https://csharpdigest.net/?utm_source=web-archive&utm_campaign=react)

C# Digest 是面向 .NET 开发者的每周精选通讯，主打由人工挑选文章并附简短摘要，帮助读者节省寻找有价值内容的时间并持续学习；页面同时展示了订阅规模、读者反馈和运营信息。

- 📚 **内容定位**：面向 .NET 开发者的每周邮件通讯，提供精心挑选的文章和简短摘要，目标是减少筛选内容的时间并让读者每周学习新知识。
- 📈 **订阅规模**：页面称已有超过 21,655 名 C# 工程师订阅该每周邮件。
- 💬 **读者反馈**：读者提到曾在工作中使用部分推荐内容，并对 standard feature flags、LINQ、DiagnosticListener 和 The Operation Result Pattern 等主题作出反馈，其中有人因 Operation Result Pattern 文章迁移了 Azure Function。
- 🏢 **运营信息**：页面标注版权年份为 2013-2026，运营方为 Bonobo Press，并提供 Newsletter、Privacy 和 Advertise 等链接。

### [让开发者保持最新动态 – Bonobo Press](https://bonobopress.com/)

Bonobo Press 是一家自 2013 年起面向软件开发者、IT 专业人士和技术人员的新闻通讯出版商，通过简洁、精炼的邮件内容帮助超过 94,000 名读者了解最新动态，同时为技术类广告主提供触达细分专业人群的渠道。

- 📚 **新闻通讯**：Bonobo Press 面向软件开发者、工程经理、技术负责人和 CTO 提供多份精选新闻通讯，强调内容干净、简洁并帮助读者节省时间。
- 📈 **受众规模**：其读者群体超过 94,000 名软件开发者、IT 专业人士和技术人员，覆盖从一线工程师到技术决策者的多个层级。
- 🎯 **广告合作**：广告主可通过媒体资料包接触活跃的软件工程师、团队负责人、工程经理、CTO 和 IT 决策者，将产品或服务展示给目标技术人群。
- 💬 **联系渠道**：读者或潜在广告主如有问题、建议或合作意向，可通过网站联系 Bonobo Press。

### [往期通讯：第1页](https://reactdigest.net/newsletters)

这组 React Digest 条目集中呈现了 React 生态在大型迁移、性能与内存治理、AI 辅助开发及浏览器平台能力上的进展：多个团队完成或启动遗留应用迁移，React 19.3 的 View Transitions 和 Fragment Refs、React Compiler 与 RSC 实践继续推进，同时多项案例量化了性能修复和 AI 代理的成本与收益。

- 🏢 **大型迁移与跨端**：Miro 借助编码代理在 30 天内移除 12 年历史的 Angular 架构；Fin 将 10 年 Ember 应用逐页迁到 React；Zalando 用同一应用代码库覆盖 iOS 和 Android；Shopify 则放弃 React Native，转向原生 Swift 与 Kotlin。
- 🧩 **表单与兼容**：`useActionState` 自动跟踪 pending 状态和结果，减少表单样板代码，但要防范本地 pending 标记导致重复提交；React 19 与 Web Components 的兼容性已改善。
- 🐛 **内存与 SSR**：React-query 的缺陷曾让完整 SSR 请求在内存中滞留最多 5 分钟，一项配置调整使单 Pod 内存从 4.8GB 降到 1.2GB；Next.js 15.3–16.2 的三类内存泄漏已在 16.3 修复；Client Hints 可用一次 cookie 重载解决服务端时区渲染。
- ⚡ **性能优化**：Next.js 换成 Astro 后页面加载时间下降 87%、每月节省 1 万美元；X 重构后帖子加载从 22 秒降到 3 秒内；React 隐藏的 300ms 延迟曾把小组件加载推到 380ms，用占位符节省 240ms；1,175 项下拉框的 INP 从 1,256ms 降到 96ms，方法是只渲染可见行；另有 React 工具可精确定位造成慢点击的组件。
- 🧪 **AI 编码代理**：AI 编码代理常漏掉键盘焦点、动效检查和安全 HTML 处理等最佳实践，Modern Web Guidance 将其通过率从 50% 提到 90%；过度抽象会让 AI 代理费用高出 30%，某些任务甚至达到 5 倍；Google 的 modern-web-guidance 在真实 React 应用中发现暗色模式缺失、校验过期等问题，并用 Baseline 日期标注可用时机；基准测试还显示 AI 代理编写代码时 Astro 等 MPA 框架在速度和成本上优于 SPA。
- 🎨 **CSS、图像与可访问性**：Interop 2027 将带来 squircles、滚动动画和新 CSS 函数，其中不少已在 Chrome 可用；多数 Web 图片场景下 AVIF 在文件大小、编码速度和内存上优于 JPEG XL；构建可筛选菜单时需谨慎选择角色并管理焦点，才能兼顾键盘与屏幕阅读器用户。
- ⚙️ **React 内核与编译**：React Fiber 自 v16 起把更新拆成小块，避免击键等紧急任务被阻塞；不用框架也能搭建完整 RSC，覆盖流式传输、路由和表单；React Compiler 通过内联和更聪明的 memoization 复用未变化 JSX，让 Context 更便宜；Vidact 则将 React 直接编译为 DOM 操作，不需要虚拟 DOM。
- 🌐 **浏览器与 React 19.3**：2027 年的浏览器可在本地运行 AI 模型、连接 Arduino 等硬件，并用单个 HTML 标签打开 3D 模型；React 19.3 提供稳定的 View Transitions 和用于分组 DOM 节点且无包裹元素的 Fragment Refs，但状态更新动画仍有实际限制；浏览器主线程每帧约有 10ms 余量，批处理更新和 Web Worker 更重要。
- 🛠️ **工具链生态**：Claude Design 的同步命令把真实组件编译成可用的镜像，减少 AI 设计工具虚构组件；GitHub 弃用 CSS-in-JS 改用 CSS Modules，服务端渲染时间减少 55%；TypeScript 可在编译期约束 prop 引用稳定性；TanStack Form v2 alpha 引入新的校验器管线；TanStack 在缩小依赖后放弃 RSC，认为普通 SSR 已足够快。
- 📊 **数据、测试与兼容**：Cloudflare BEACON 数据集覆盖数十亿次页面加载，可按国家和设备查看真实 Web 性能，用于发现短板；React 测试中通过阻止 jsdom 每次查询扫描表单标签，测试运行时间缩短 43%；浏览器翻译器可能因分离文本节点而悄悄破坏 React 应用。
- 📚 **学习资料**：React 内核完整教程不深入源码解释 Fiber 树、协调、Hooks 和并发，适合系统理解 React 工作方式。

### [隐私](https://reactdigest.net/privacy)

React Digest 的隐私政策页面说明其如何收集、使用、披露和保护个人信息。核心是仅为发送邮件简报收集用户邮箱地址，并承诺遵循明确目的、必要期限、合法公平与安全保护等原则；同时说明退订方式、反垃圾邮件立场、13 岁以下儿童信息处理、英国《1998年数据保护法》下的数据访问与删除途径，以及运营方 Bonobo Press 的版权信息。

- 🔑 **唯一收集项**：仅收集用户的电子邮件地址，用于发送 React Digest 邮件简报，并声明不会将该地址用于任何其他目的。
- 🧩 **使用原则**：在收集前或收集时说明信息用途；仅用于已声明的目的及兼容目的，除非获得本人同意或法律要求；仅保留实现目的所需的必要期限；以合法、公平的方式收集，并在适当情况下确保本人知情或同意。
- 📊 **数据质量**：个人数据应与使用目的相关，并在实现该目的的必要时保持准确、完整和最新。
- 🛡️ **安全与透明**：以合理的安全保障措施防范数据丢失、被盗以及未经授权的访问、披露、复制、使用或修改；并随时向客户提供与个人信息管理相关的政策和做法的信息。
- 🔄 **退订与反垃圾**：用户可在任意时间点击邮件中的退订链接取消订阅；运营方声明强烈反对垃圾邮件，不推广也不参与任何形式的 SPAM。
- ⚠️ **儿童隐私（COPPA）**：声明不会有意收集或存储其控制站点上 13 岁以下儿童的信息，站点也不以吸引该年龄段儿童为目标或设计；若认为数据库中存在此类儿童信息可立即联系。
- 🔍 **访问与删除**：依据英国《1998年数据保护法》（Data Protection Act 1998），用户可要求获取所存储的全部个人信息（受部分法律限制），也可请求删除数据；两种请求均通过发送邮件并提供定位所需信息来办理。
- 🏢 **运营与页面信息**：页面标注 © 2013-2026 Bonobo Press，并提供 Newsletters、Privacy、Advertise 等导航入口。

### [媒体资料包 – Bonobo Press](https://bonobopress.com/media-kit/)

Bonobo Press 更新了截至 2026 年 10 月 19 日的媒体资料包，介绍其面向程序员、工程经理、CTO 及其他软件交付从业者的四份技术通讯。资料包涵盖各通讯的订阅规模、打开率、点击率、赞助价格和受众画像，并说明纯文本广告格式、素材要求、预订流程及近期合作伙伴；其称通讯互动率超过行业基准两倍，并通过严格名单清理优先保留活跃读者。

- 📦 **通讯矩阵**：Bonobo Press 运营四份技术通讯：Leadership in Tech 面向工程经理、技术负责人和 CTO，周一、周四发布；Programming Digest 面向软件工程师、Web 开发者和桌面应用开发者，每周发布；C# Digest 面向使用 C# 构建原生桌面、Web 和移动应用的 Windows 与 .NET 开发者，每周发布；React Digest 面向使用 React 构建交互式 Web 应用的前端开发者，每周发布。
- 📊 **数据与定价一**：Leadership in Tech 订阅者 29,158，独立打开率 51.47%，自然点击率 11.38%，每期赞助费 $2,570，预计广告点击 365-585，CPC 为 $4.39-$7.04，另有每期 $1,799 的次级广告位；Programming Digest 订阅者 21,149，独立打开率 45.57%，自然点击率 14.83%，每期赞助费 $1,135，预计广告点击 273-493，CPC 为 $2.3-$4.16。
- 📊 **数据与定价二**：C# Digest 订阅者 21,077，独立打开率 53.41%，自然点击率 21.63%，每期赞助费 $1,345，预计广告点击 411-631，CPC 为 $2.13-$3.27；React Digest 订阅者 22,463，独立打开率 49.86%，自然点击率 12.17%，每期赞助费 $1,375，预计广告点击 180-400，CPC 为 $3.44-$7.64，另有每期 $962 的次级广告位。
- 🎯 **受众画像**：Leadership in Tech 读者常是负责采购和供应商管理的决策者；Programming Digest 受众偏后端与全栈，经验构成为 30% 初级、30% 中级、25% 高级、15% 管理；C# Digest 的 .NET 受众更偏企业级，行业包括医疗、金融、政府和银行；React Digest 受众偏前端。多数读者来自欧洲和美国：Leadership in Tech 与 Programming Digest 约为欧洲 40%、美国 35%，C# Digest 为欧洲 48%、美国 32%，React Digest 为欧洲 35%、美国 30%。
- 🏢 **职位与公司**：典型职位包括 CTO、工程负责人、VP、CEO、创始人、工程经理、团队负责人、技术负责人、首席工程师、资深软件工程师等；订阅者所在公司包括 Google、Amazon、Netflix、Dropbox、Shopify，以及不同规模和行业的其他企业。
- 🧩 **广告形式**：通讯广告为纯文本，嵌入正文内容；文案格式为链接地址 URL、少于 100 字符的标题，以及少于 400 字符的单段描述；文案截止时间为发布日前 4 天。
- 🗓️ **预订流程**：多数广告位需提前 1 至 2 个月预订，时间敏感的活动需至少提前 6 至 8 周联系；流程包括提交产品、活动和潜在客户信息，确认可用档期与排期规划，通过发票付款锁定档期，交付投放素材，广告上线，并提供效果报告。
- 🧪 **互动策略**：其通讯声称互动率超过行业基准两倍，采用严格的名单清理实践，并优先考虑活跃读者而非名单规模；使命是让程序员和技术人员了解最新趋势、工具和技术，读者包括软件开发者、工程经理、CTO 及其他软件交付从业者。
- 🔗 **近期合作伙伴**：近期赞助商包括 Okta、FusionAuth、ZenAuth、GitLab、Meticulous、Unblocked、Sonar、BrowserStack、Datadog、Elmah.io、OWASP、Snyk、Cerbos、MongoDB、Twilio、Pluralsight、Dometrain、O’Reilly、Monday、Retool、Webflow、Linode、WorkOS、Posthog 等，合作伙伴经常重复赞助。
