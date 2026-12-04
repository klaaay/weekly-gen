# [Issue #650: Why Node's event loop monitor can miss a 3-second stall — Node Weekly](https://nodeweekly.com/issues/650)

### [在找 Express 的替代方案？NestJS 现在可以脱离 Express 运行了 - DEV Community](https://dev.to/nestjs/looking-for-an-express-alternative-nestjs-can-now-run-without-express-4533)

NestJS 从 12.3 起提供可选的 NodeAdapter，让应用直接运行在 Node.js 的 `node:http` 上而不再依赖 Express；它在基准测试中比 Express 约快 41%–50%，接近 Fastify，同时保留多数 Express 中间件兼容性，并计划在 Nest 13 中将其设为默认。文章还说明了启用方式、测试与生产配置、迁移路径，以及会静默变化的行为。

- 🚀 **可选适配器**：自 Nest 12.3 起安装 `@nestjs/platform-node` 并在 `main.ts` 向 `NestFactory.create()` 传入 `new NodeAdapter()` 即可启用；`nest new` 仍默认 Express，Nest 13 将把 NodeAdapter 设为默认。
- 🧩 **运行机制**：NodeAdapter 直接运行在 `node:http` 上，内置 body parser 和路由匹配，请求/响应对象在 Node 的 `IncomingMessage`/`ServerResponse` 上扩展 `req.get()`、`res.status()`、`res.json()`、`res.sendFile()` 等 Express 风格 helper；`NestNodeApplication` 提供 `useBodyParser()`、`useStaticAssets()`、`setViewEngine()` 和 `inject()`。
- ✅ **兼容范围**：Express 风格 `(req,res,next)` 中间件栈可继续使用，helmet、compression、cookie-parser、express-session、express-rate-limit、morgan 及 @nestjs/passport 等兼容；文件上传仍使用从 `@nestjs/platform-node` 导入的 Multer 拦截器。
- ⚡ **性能基准**：`GET /` 基准中 Nest on Node 为 55.6k req/s，Fastify 57.1k、Express 37.0k；带路由参数和 JSON body 时约为 51.0k/42.4k，比 Express 高 41%–50%，落后 Fastify 约 3%–6%，并快于 Nest on Fastify。
- ⚠️ **缺失与差异**：路由按具体性匹配且区分大小写；返回字符串为 `text/plain`；无自动 ETag/304（`res.sendFile()` 和静态资源除外）；含 `__proto__` 或 `constructor.prototype` 的 JSON 返回 400；路由参数默认上限 100 字符，可用 `maxParamLength` 调整；不支持 `res.render()`、`res.download()`、`res.format()`、`req.accepts()`、`req.subdomains` 及用 `app.use()` 挂载整个 Express 应用。
- 🧪 **测试方式**：端到端测试同样要传入 `new NodeAdapter()`，否则测试模块会创建 Express 应用；`app.inject()` 可在不监听端口时发送请求，`overrideProvider()` 可替换 provider，单元测试可直接 `new OrdersService(fakeRepository, fakeMailer)`。
- 🛠️ **迁移路径**：可让 Nest 与现有 Express 应用同端口运行：用 `ExpressAdapter(createLegacyApp())` 挂载旧应用，Express 路由和中间件优先，Nest 接管其余路由；要求旧应用使用 Express 5 并移除 catch-all 404，逐条迁移后切换到 `NodeAdapter`，旧应用挂载期间 Nest 仍需 ExpressAdapter。小应用可先用黑盒 HTTP 测试固定行为，再让编码代理一次性迁移。
- ⚙️ **生产配置**：生产需按代理配置 `trustProxy`，将 `server.keepAliveTimeout` 设为高于负载均衡空闲超时（如 72 秒）以避免 502；JSON body 默认 100kb，可用 `app.useBodyParser('json',{limit:'10mb'})` 提高，超出返回 413；静态/SPA 用 `useStaticAssets()` 和 @nestjs/serve-static 12.1.1+，GraphQL 用 @nestjs/apollo 14.1.1+，并调用 `app.enableShutdownHooks()`。
- 🎯 **默认安全**：Nest 提供控制器、模块、守卫、管道和异常过滤器等统一结构；`@nestjs/authentication` 使路由默认要求登录（除非 `@Public()`），`@nestjs/authorization` 的 `@Can()` 对未声明检查的路由默认拒绝，Standard Schema 参数校验在 handler 前返回 400，服务通过 DI 注入并可在测试中替换；官方还提供 config、数据库、队列、邮件、限流、OpenAPI、WebSocket、GraphQL、MCP 等第一方包。
- 🔍 **静默变化**：迁移时注意：`POST` 默认返回 201 而非 `res.json()` 的 200，可用 `@HttpCode(200)`；错误默认形状为 `{statusCode,message,error}`，可注册全局异常过滤器统一；无请求体时 `@Body()` 为 `undefined` 而非 `{}`；返回字符串是 `text/plain`；可选参数和通配符用 Express 5 语法 `search{/:term}`、`assets/*path`。

### [NestJS——渐进式的 Node.js 框架](https://nestjs.com/)

NestJS 官网集中展示其作为基于 TypeScript 与 Node.js 的后端框架定位：以模块化架构、依赖注入、类型安全和装饰器为核心，支持从单文件 API 平滑扩展到企业级系统和微服务，并配套可观测性、开发工具、AWS 部署、企业支持、课程认证及官方文档等生态能力。

- 🧩 **核心架构**：Nest 以自包含模块组织应用，内置依赖注入提升可维护性与可测试性，借助 TypeScript 类型安全和装饰器改善代码可靠性、可读性与结构，并支持构建可扩展微服务。
- 🚀 **渐进式上手**：可从单文件 API 起步，随规模增长添加模块和第一方包；官方 CLI 通过 `npm i -g @nestjs/cli` 安装，并用 `nest new project-name` 创建项目。
- 🧪 **Observe 可观测性**：提供零配置、自动埋点的可观测性能力，可实时查看请求、任务、span 等性能数据，支持带详细报告和堆栈的错误监控，以及集中化实时日志分析。
- 🛠️ **Devtools 开发工具**：提供交互式依赖图以可视化应用架构，提供沙箱代码游乐场，并可接入 CI/CD 流水线以尽早发现问题。
- ⚙️ **Deploy, mau! 部署**：面向 AWS 的基础设施开通与管理工具，支持单命令一键部署 Nest 应用、实时流式日志查看和关键性能指标监控。
- 🏢 **企业支持**：由 Nest 背后的专家提供技术指导、架构评审、团队辅导、最佳实践建议、安全与性能问题处理、深入代码评审，以及长期支持（LTS）和升级协助。
- 📚 **课程与认证**：官方提供文档和 Nest 认证专家路径，认证内容超过 200 节课；课程涵盖 Fundamentals（80 节、5 小时）、Advanced Architecture（21 节、2.5 小时）、Authentication & Authorization（19 节、2 小时）和 Microservices（20 节、2 小时）。
- 📈 **企业采用**：官网列出 O2 Czech Republic、Clipboard Health、Munich Re、Plotly 等案例；其中 Clipboard Health 称使用 NestJS 支撑 30 多个微服务和 350 万行 TypeScript 代码库。

### [Sentry 应用指标：最佳实践与用例 | Sentry](https://sentry.io/resources/metrics-workshop/?utm_source=nodeweekly&utm_medium=paid-community&utm_campaign=metrics-fy27q4-metricsworkshop&utm_content=newsletter-primary-register)

Sentry 举办 workshop，介绍如何对 Sentry Application Metrics 进行 instrumentation，并与 traces、logs、errors 联动，以便用必要上下文切片和聚合关键信号，从图表尖峰更快定位根因，再将指标转化为仪表盘和告警。

- 🧩 **指标建模**：讲解何时使用 counters、gauges 和 distributions，并通过 attributes 按 user、region、release 或 feature flag 进行过滤和分组。
- 🔍 **联合排障**：展示如何把 metrics、traces、logs 和 errors 结合使用，从 metric spike 跳到其背后的具体 traces、errors 和 logs。
- 📊 **仪表盘与告警**：将关键查询固定到 dashboard，并设置 monitors 捕获阈值突破或异常，以便在用户发现问题前发出告警。

### [GHSA-p96f-8xj2-g85p（CVE-2026-140237）能否向后移植到 7.x？ · Issue #482 · isaacs/node-tar · GitHub](https://github.com/isaacs/node-tar/issues/482)

在 node-tar 仓库 issue #482 中，用户询问是否将 GHSA-p96f-8xj2-g85p（CVE-2026-140237）回补到 7.x。维护者 isaacs 明确表示旧版本免费支持已终止，不会接受 v7 回补 PR，并解释 v8 是重大重构，直接回补修复并不可行；如果只使用高层 API，可尝试强制依赖 v8。该 issue 随后被关闭。

- 🛡️ **安全回补询问**：用户询问 GHSA-p96f-8xj2-g85p（CVE-2026-140237）是否会回补到 node-tar 7.x，并提出若能提供 v7 分支可提交 PR。
- ⚙️ **旧版支持终止**：isaacs 表示对过去版本的免费支持已停止，7.x 用户可选择升级到新版本、fork 后自行修复，或讨论付费支持合同。
- ⚠️ **PR 不接受**：维护者称“不支持”也包括不会合并针对 v7 的回补 PR；没有 v7 分支，提交 PR 不是可行选项。
- 🧩 **回补代价**：v8 经历重大重构，移除了大量底层流式机制，使时序和内部逻辑更可控、更一致；把修复从一个实现回补到另一个实现需要重新设计，部分 GHSA 修复甚至无法避免破坏性行为变更。
- 💡 **临时绕行**：若仅使用高层 API，可尝试让包管理器强制提供 v8 而非 v7，但可能出现兼容性问题，也可能不受影响。
- ✅ **Issue 关闭**：讨论后该 issue 被标记为 completed 并关闭。

### [发布 v8.0.0 · isaacs/node-tar · GitHub](https://github.com/isaacs/node-tar/releases/tag/v8.0.0)

总结失败：模型未返回符合格式的摘要。

### [Node.js — Node.js 26.14.0（长期支持版）](https://nodejs.org/en/blog/release/v26.14.0)

Node.js 26.14.0 'Lithium' LTS 于 2026-11-30 发布，包含多项 SEMVER-MINOR 新 API、性能优化、测试工具增强和依赖升级，面向 LTS 用户提供更完整的能力与稳定性修复。

- 🚀 **正式发布**：Node.js 26.14.0 'Lithium' LTS 发布，版本由 @aduh95 维护，包含多项 SEMVER-MINOR 变更和大量缺陷修复。
- 🧩 **子进程超时**：child_process 新增 subprocess.timedOut，用于判断子进程是否因超时被终止；同时修复继承重新赋值的 process.env。
- 📦 **临时文件**：fs 新增 mkstemp()，用于安全创建临时文件，该变更为 SEMVER-MINOR。
- 🧪 **测试 runner**：test_runner 新增 mockReturnValue 和 promise helpers，内部改用 AsyncLocalStorage 替代 async_hooks，并增加禁止 exclusive tests 的选项。
- 🧩 **模块加载**：新增实验性 --experimental-strip-private-modules，为 Web Worker 线程增加 `worker` 导出条件，并重新应用多数 ES 模块同步加载改动。
- ⚡ **性能优化**：加速 AbortSignal，HTTP 按 parser execute 批量处理 body spans，worker 将 streams 预加载进启动快照，并优化短字符串 TextEncoder.encode。
- 🛠️ **压缩能力**：zlib 新增 crc32c，ZipEntry 增加原始内容读取方法，并修复 zstd 空帧、Unzip 重置格式检测等问题。
- 🔑 **加密与 TLS**：crypto 增加 X509Certificate 检查 getter，复用 createHmac() 的 HMAC 上下文并缓存同步摘要；TLS 拒绝含禁用码点的 hostname，新增 tlsSocket.socket 访问底层流。
- 🔄 **进程终结器**：process 的 finalization 现在返回 unregister 函数，便于取消注册，该 API 为 SEMVER-MINOR。
- 📈 **依赖升级**：npm 升至 11.21.3，V8 更新到 14.6.202.34-node.40 并合入多项补丁，nghttp2 升至 1.71.0、ngtcp2 升至 1.26.0、simdjson 升至 5.1.1、amaro 升至 1.3.0。
- 🛡️ **修复与安全**：修复 inspector ws 帧解码越界读取、net BlockList 对端地址不可用时 fail closed、crypto 拒绝不可变 random fill buffer，以及 fs、http2、vfs 等多处稳定性问题。
- 💻 **构建与平台**：Linux 构建启用 PIE，macOS 对 darwin tarball 中的 bin/node 做公证，更新 Rust/V8 交叉构建处理；发布覆盖 Windows、macOS、Linux、AIX 等二进制与源码包。

### [Node.js — Node.js 24.23.0 (LTS)](https://nodejs.org/en/blog/release/v24.23.0)

Node.js 24.23.0 'Krypton'（LTS）于 2026-11-30 发布，集中加入多项 semver-minor API、稳定性和性能改进：新增 Buffer、HTTP 头校验、perf_hooks 直方图等接口，推进 process 与配置文件能力转正，改进 test_runner、权限模型、Web Crypto、流和 HTTP 热点路径，并将 Alpine Linux 提升为 Tier 2 支持。

- 🚀 **LTS 发布**：发布 Node.js 24.23.0 'Krypton'（LTS），提供 Windows、macOS、Linux、AIX、ARMv8 等安装包和二进制，以及源码与文档下载。
- 🧩 **Buffer 新 API**：新增 `Buffer.stringLength()` 和 `isLatin1()` 两个 semver-minor API，同时修复大 Buffer 负索引和奇数 UTF-16LE `indexOf` 起始位置问题。
- 🌐 **HTTP 头校验**：新增 `isValidHeaderName()` 与 `isValidHeaderValue()`，为 HTTP 头名称和值提供显式校验接口，并配套增加基准测试。
- 📊 **直方图增强**：`perf_hooks` 新增 `histogram.diff()`、`histogram.snapshot()`，加强直方图 CBOR 导入校验，并新增 `performanceNodeTiming.uvMetricsInfoBigInt`、修复计数器截断。
- 🔄 **Process 稳定化**：`process.finalization` 注册后返回注销函数并被标记为 release candidate，`process.ref`/`unref` 从实验状态转正。
- 🧪 **测试运行器**：`test_runner` 改用 `AsyncLocalStorage` 替代 `async_hooks`，新增 `--test-coverage-include-all`、mock 调用断言、标签过滤布尔表达式 DSL，并修复若干隔离与崩溃问题。
- 🏢 **平台支持**：Alpine Linux 被提升为 Tier 2 支持，扩展了 Node.js 官方支持的 Linux 发行版范围。
- ⚙️ **配置文件**：配置文件实现被标记为 stable，支持 `node.config.json` 多版本、隐式启用 namespace 和权限标志；文档侧仍将其标记为 release candidate。
- 🛡️ **权限模型**：权限模型在删除覆盖目录时保留显式文件系统授权，子进程会继承配置文件权限标志，并补充 `futimes` 等受权限模型限制的 fd API 文档。
- 🔑 **Web Crypto**：包含大量 Web Crypto 正确性与性能改动，如允许短 AES-GCM IV、拒绝过短 AES-KW 输入、处理 PBKDF2 迭代上限、无 worker thread 派生 Argon2、隔离密钥导出与验证锁等。
- ⚡ **性能优化**：HTTP 服务端减少头部分配、缓存解析回调、避免字典模式对象，流/WebStreams、模块 `require()` 缓存键、`net.BlockList` 和 `querystring` 等路径也有多项性能修复。
- 📦 **依赖更新**：升级 npm 至 11.21.3，并更新 nghttp3 1.19.0、nghttp2 1.71.0、ngtcp2 1.26.0、simdjson 5.1.1、zlib 1.3.2.1-motley 等依赖。

### [Node.js — 2026 年 12 月 9 日星期三安全版本发布](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)

Node.js 项目计划于 2026 年 12 月 9 日周三或稍后发布 26.x、24.x 和 22.x 版本，以修复安全漏洞；三条发布线修复的最高严重性均为 HIGH，已结束支持（EOL）的版本在安全发布发生时仍会受影响。

- 🗓️ **发布时间**：26.x、24.x 和 22.x 的新版本将在 2026 年 12 月 9 日周三当天或稍后提供。
- 🛡️ **安全修复**：本次发布针对安全漏洞，26.x、24.x 和 22.x 三条发布线修复的最高严重性问题均为 HIGH。
- ⚠️ **影响范围**：26.x、24.x 和 22.x 均受影响；项目特别提醒 End-of-Life 版本在安全发布发生时始终会受影响。
- ✅ **升级建议**：建议按照 Release Schedule 使用仍受支持的最新版本，以确保系统安全。
- 🔑 **报告与通知**：Node.js 安全策略和漏洞报告流程见安全页面与 SECURITY.md；可订阅 nodejs-sec 低流量公告邮件列表获取更新。
- 🏢 **商业支持**：超过 Maintenance LTS 阶段的版本可通过 OpenJS Ecosystem Sustainability Program 合作伙伴获得商业支持。

### [npm Registry 下载趋势](https://jonchurch.com/npm-global-trend/)

页面展示 npm registry 全站所有包的总下载趋势，提供总下载量与月均下载量指标，并支持 6M、1Y、3Y、5Y 时间范围切换；数据来自 npm downloads API，源码在 GitHub。当前仍显示 Loading data... 和 000.0B 占位值，尚未加载实际统计数据，因此无法据此解读具体下载规模或增长趋势。

- 🌐 **数据源**：下载统计来自 `npm downloads API`，页面源码托管在 GitHub，用于聚合 npm registry 全站包的下载数据。
- 📊 **核心指标**：页面提供 `Total downloads` 和 `Avg monthly` 两个指标，分别反映总下载量与月均下载水平。
- 🗓️ **时间范围**：支持 `6M`、`1Y`、`3Y`、`5Y` 切换，便于按不同周期观察下载趋势。
- ⚠️ **当前限制**：页面显示 `Loading data...` 与 `000.0B` 占位值，实际数据尚未加载，不能得出具体总量或趋势结论。

### [npm 暂存包的批量批准发布 - GitHub Changelog](https://blog.github.com/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages/)

2026 年 11 月 30 日，npm 为暂存包发布推出批量审批发布能力：Staged Publishing Plans 允许维护者将多个已暂存版本（每个包最多一个版本）组合为一个批次，并通过一次 2FA 审批整体发布。该机制替代此前按包和版本逐个触发 2FA 的流程，降低多包 monorepo 发布的中断风险，也为将暂存发布作为使用 bypass-2FA 访问令牌的 monorepo 发布者的强制回退方案铺路。

- 🚀 **批量发布**：Staged Publishing Plans 支持将多个暂存版本合并为一个分组批次一起发布，每个包最多包含一个版本，主要面向多包 monorepo 维护者。
- 🔑 **单次 2FA**：整个批次只需一次 2FA 批准，且批准绑定到审批时展示的确切包和版本集合，不再需要逐个版本分别批准。
- ⚠️ **旧流程风险**：此前暂存发布会对每个 release 发起 2FA challenge，多包发布意味着逐包逐版本审批，并可能出现部分包已发布而依赖的兄弟包尚未发布，从而导致安装中断。
- 🧭 **后续目标**：该能力是让暂存发布成为使用 bypass-2FA 访问令牌的 monorepo 发布者可用的强制回退方案的一步。

### [esm：取消 --experimental-import-text 的实验性标志，由 legendecas 提交 · Pull Request #67778 · nodejs/node · GitHub](https://github.com/nodejs/node/pull/67778)

Node.js 主分支合并 PR #67778，取消 ESM 的 `--experimental-import-text` 实验性标志；该变更跟进 Stage 3 的 Import Text 提案在 Chrome 155 和 Firefox 153 中取消标志的进展，修复 #67267，并以 `semver-minor` 标签进入下一 minor 版本。

- 🚀 **合并落地**：PR #67778 已合入 `nodejs:main`，落地提交为 `949f252`，并带有 `semver-minor` 标签，意味着该变更将随下一 minor 版本提供给用户。
- 🧩 **取消标志**：该 PR 取消 ESM 中 `--experimental-import-text` 的实验性开关要求，合并后的主分支不再需要显式传入该标志即可使用 Import Text 能力。
- 🌐 **浏览器对齐**：Import Text 是 Stage 3 提案，已在 Chrome 155 和 Firefox 153 中取消标志，Node.js 此次跟进以保持 ESM 文本导入行为与浏览器实现一致。
- ✅ **CI 与覆盖**：合并前 76 项检查通过；Codecov 报告显示修改及可覆盖行均有测试覆盖，项目覆盖率为 90.51%。

### [Deno 的消亡](https://kitsonkelly.com/posts/demise-of-deno)

Deno 团队加入 Cloudflare 后，早期核心贡献者 Kitson P. Kelly 回顾了 Deno 从 2018 年公布、以 TypeScript 和 Web 标准为卖点，到因 Node.js 兼容性争议、2026 年 3 月大量离职、Fresh 2 开发停滞以及 Bun 被 Anthropic 收购而走向终结的过程；他认为只做 Node.js 替代品的 JS/TS 运行时已难有独立价值，Agentic coding 时代更需要面向 agent 的工具链。

- 🏢 **团队去向**：Deno 团队已加入 Cloudflare；作者认为 Cloudflare 能让 Ryan、Bert 和团队继续解决难题，同时有组织长期承担修复问题带来的后果。
- 🧩 **早期贡献**：作者在 Deno 公布两周内提交首个 PR，后来成为第 3 号员工，负责 VSCode 扩展和运行时内置语言服务器，并编写了 Deno 原生中间件框架 `oak`。
- ⚠️ **Node 兼容争议**：团队曾激烈讨论是否兼容 Node.js；作者反对，认为会分散资源、拖慢平台前进，而 Ryan 后来称 Deno 被“吸入 node 兼容性引力井”。
- 🐛 **三月离职潮**：2026 年 3 月 18 日，作者的信息流被大量离职消息刷屏，他判断 Deno 已陷入类似 Stage 4 融资危机的困境，但当时未追问细节。
- 📦 **Fresh 停滞**：March-ageddon 后 `Fresh 2` 开发停滞并显老态；作者为宠物项目转向 Astro，后者在 Deno 下运行良好，Deno 还能格式化 `.astro` 文件。
- 🔄 **Bun 被收购**：Bun 被 Anthropic 收购，作者认为它实际成为 Claude Code 的运行时；这进一步说明 JS/TS 运行时若只做 Node.js 替代品已失去存在理由。
- 🎯 **创始人风格**：作者把 Ryan 描述为“更好的捕鼠器”建造者，先后做出 Node.js、Deno、Deno Deploy、JSR 和 Celld，但他更爱解决问题而非长期守着产品。
- 🛠️ **迁回 Node**：作者已将大多数宠物项目迁回刷新后的 Node.js 生态，认为它虽不完美，但在熟悉用法后已比近十年前他离开时好很多。
- 🧠 **Agent 时代**：作者认为 agentic coding 时代的胜负手不是主攻 DX，而是给 agent 可用的工具和能告知好坏的工具链；agent 会自行组装甚至构建工具，这并非 Deno 的定位。
- 💡 **语言服务器**：作者喜欢用 `omp` 接入 Deno 运行时内置的语言服务器，让编码 agent 能使用重构能力，并通过 `deno doc` 从代码直接获取结构化文档。

### [Node.js 的事件循环延迟监控器多年来一直在骗你](https://jomi-se.com/posts/nodejs-event-loop-delay-monitor/)

Node.js 内置的 `monitorEventLoopDelay` 多年来会系统性地低估事件循环停顿：它按固定间隔采样，停顿期间未被采集的样本不计入统计，形成 coordinated omission，导致数秒级阻塞在 p99 上几乎不可见，甚至从 max 中消失。作者 2020 年提交的 issue 被 stale bot 关闭；而 2019 年随监视器一起被 vendored 进 Node 的 HdrHistogram 本就带有按预期间隔回填的 `hdr_record_corrected_value`，监视器却始终调用普通记录函数。近期新增的 `samplePerIteration` 选项和 `recordCorrected` API 提供了部分缓解，但默认路径仍未修复。

- 🐛 **复现现象**：文章给出的复现中，`monitorEventLoopDelay({ resolution: 10 })` 下阻塞事件循环 3 秒，`/metrics` 仍报告 p99 约 11 ms、max 仅 12–16 ms；按开头假设，60 秒窗口、50 ms 分辨率下 30 秒阻塞的 p99 也只有约 52 ms，大停顿可能仅在 max 中现身甚至完全丢失。
- 🧩 **根本原因**：监视器按固定间隔取样本并测量样本间延迟，隐含假设延迟远小于采样间隔；发生长停顿时大量样本从未被采集，统计也没有补上这些缺失样本，结果向低端偏斜。Gil Tene 在《How NOT to Measure Latency》中把这类问题命名为 coordinated omission。
- 🗓️ **问题历史**：作者 2020 年在 nodejs/node#34661 报告该问题，并提出回填估计缺失样本的修正方案，讨论有限、无人实现，issue 最终被 stale bot 关闭；2026-11-20 的 nodejs/node#67649 独立报告了同样的偏斜，目前仍处于开启状态。
- 💡 **自带修复**：2019 年引入监视器的提交把 C 版 HdrHistogram 整个 vendored 进 Node，其中 `hdr_record_corrected_value` 会按预期间隔回填停顿期间本应记录的样本，头文件注释甚至直接点名 coordinated omission；但 `ELDHistogram::RecordDelta` 经 `Histogram::Record` 调用的是普通的 `hdr_record_value`，修正函数从首版起就在源码里却一直没被用上。
- 🚀 **采样新模式**：Node v26.5.0 和 v24.19.0 为 `monitorEventLoopDelay` 增加 `samplePerIteration` 选项，改为每次事件循环迭代采样而非依赖定时器，从而不受上述采样丢失影响；但一次长停顿仍只产生一个样本，百分位统计依旧会把它隐藏。
- 🔧 **新 API**：自 2026 年 8 月的 nodejs/node#65024 起，修正记录能力通过 `createHistogram().recordCorrected(value, expectedInterval)` 暴露给 JavaScript，该调用在源码中距离监视器的记录处仅 25 行，监视器本身仍在用普通记录函数。
- 📊 **生态现状**：Datadog 的 dd-trace-js 运行时指标在较新 Node 上使用 `samplePerIteration` 并每 10 秒 flush，能保住停顿但同样隐藏分布：在 Node 26.13.1 上复现 3 秒停顿得到 max 3001 ms、p95 0 ms、median 0 ms、average 1 ms，只有 max 能看见。文中说明这是对 dd-trace 模式的复现，而非 dd-trace 本身。

### [await 在 Node.js 中应放在哪里 | undefinedstack](https://undefinedstack.com/dives/node-event-loop/)

文章以一次 loopback TCP 读取和一次小文件 `readFile` 为例，沿 Linux 上 Node.js v26.13.0 与 libuv 1.52.1 的路径追踪 `await` 续体：socket 等待内核可读通知，小文件读取排队到 libuv 共享线程池，二者都必须回到 event-loop 线程才能恢复 Promise；文章用 `strace`、`async_hooks` 和三组压力实验说明延迟可能来自忙碌的事件循环，也可能来自饱和的 worker pool，并给出区分与测量方法。

- 🧩 **await 机制**：`await` 先求值操作数并取得 Promise，注册 fulfillment 与 rejection reaction 后挂起 async 执行上下文，把控制权交还调用者；续体作为单独 job 运行，即使 Promise 已 fulfilled 也不会同步继续，首个挂起前的 JavaScript 仍同步执行。
- 🛠️ **两条原生路径**：常规 TCP 读取等待内核报告 socket readiness，Linux 上由 libuv 用 epoll 监视并在 loop 线程读取；异步小文件读取把原生工作排入 libuv 共享 worker pool，两条路径最后都回到拥有 JavaScript 上下文的 event-loop 线程。
- ⚙️ **定时器与阶段**：libuv 迭代按来源组织 pending、poll、check 和 timer 等回调；Node 将 0 ms 定时器钳制为 1 ms，libuv 1.45 起常规 Unix loop 的 timer pass 位于 poll 和 check 之后；`setImmediate` 在 check 执行，示例输出为 `file callback`、`nextTick`、`microtask`、`immediate`、`timeout`，说明回调来源比记忆 API 顺序更重要。
- 🔄 **回调边界**：`process.nextTick` 队列由 Node 管理，Promise reaction、async continuation 和 `queueMicrotask` 使用的 microtask 队列由 V8 管理；普通原生到 JavaScript 回调退栈到 Node 外层边界时，Node 先排空 tick，再让 V8 做 microtask checkpoint。CommonJS 入口在同步模块求值中开始，ES module 入口已在处理 microtask，因此从 ESM 主体排入的 tick 要等当前 microtask drain 完成。
- 🌐 **TCP 可读**：实验通过 loopback 发送 ASCII 字节 `wire`，Linux 上 libuv 用 epoll 监视非阻塞 socket；就绪通知只表示可以尝试读取，loop 线程随后执行 `read`，若竞态导致无数据还需处理 `EAGAIN`，EOF 和错误各有处理。`data` 监听器兑现 Promise 后，V8 在 promise job 中恢复 async 函数；主机名连接还会先经过使用 libuv 池的 `dns.lookup`。
- 📦 **文件读线程池**：`fs.promises.readFile(path)` 对小文件有 fast path，创建 `ReadFileJob` 在一次 pool turn 内 open、stat、read、close，worker 内使用同步 libuv 文件调用；大于一个 chunk 时可由首个 job 返回 fd 和 size，再做分块读，传入 `FileHandle` 走独立路径。worker 完成后把任务放入 loop 的 completion queue 并调用 `uv_async_send`，Linux 捕获中通过写 `eventfd` 唤醒 epoll；libuv 1.49 起文件系统操作默认回到池，`io_uring` 需在 loop 层显式 opt-in。
- 🔍 **追踪续体**：`strace -f -y` 报告跨线程 syscall 和 Linux TID，`async_hooks` 报告另一套 JavaScript 资源 ID；小文件路径出现 `FSREQCALLBACK #21` 与 `PROMISE #22/#23`，TCP 路径出现 `TCPWRAP #12` 与 `PROMISE #17`，Linux 还在文件关闭后把 fd 22 复用给 TCP client。`init`、`before` 和应用标记能对应资源与续体，但这些 ID 不编码 libuv 阶段或排队时间。
- 📊 **压力实验**：idle 下 TCP 为 3.38 ms、文件为 2.48 ms、10 ms 定时器为 10.85 ms；220 ms 同步 spin 占住 JavaScript 线程后，三者都约 223 ms；设置 `UV_THREADPOOL_SIZE=1` 并先提交 `pbkdf2` 时，TCP 为 4.11 ms、定时器为 11.50 ms，而文件等待到 437.88 ms。默认池有 4 个线程，异步 crypto、压缩和 OS 名称查询可共享，池大小须在启动环境设置，且无法抢占长 JavaScript 回调。
- 📈 **测量队列**：`monitorEventLoopDelay({resolution:10})` 在 idle 进程中也接近 10 ms，直方图单位为 ns；实验先 warm up 50 ms，结束后再等 25 ms 读取，此版本清空直方图会重置上一时间戳，阻塞前立即 reset 可能漏掉停顿。若 loop delay 与直接 TCP 计时正常而文件或 crypto 变慢，应检查共享 libuv 池；`node:worker_threads` 提供独立 V8 isolate 和 event loop，但同进程 worker 对适用的原生操作仍共享 libuv 池。

### [5400 个恶意 npm 包揭示了 2026 年软件供应链的哪些风险 | Databricks 博客](https://www.databricks.com/blog/what-5400-malicious-npm-packages-reveal-about-software-supply-chain-risk-2026)

Databricks Threat Research 复盘 2025 年 12 月至 2026 年 10 月约 5,400 个确认恶意 npm 包，这是 npm 撤销长期认证令牌后的首年观察；报告指出风险不在恶意包数量，而在合法包被劫持后的下载暴露，攻击者正从窃取令牌转向攻陷 CI 构建管线和滥用 OIDC trusted publishing，并把 AI 开发工具与代理配置纳入新攻击面，同时 npm 下架速度仍慢于公开报告。

- 🎯 **暴露高度集中**：89% 为攻击者新建包但仅占记录下载量 0.2%；被入侵的合法包占 7%，却贡献超过 99% 下载量，下载量最高的十个包全部是合法包被劫持。
- ⚙️ **安装脚本控制有限**：54% 的包声明生命周期脚本，其余在 import 或调用时执行；针对单一组织、超过一千个包的最大活动仅 1% 声明生命周期脚本，并在 import 执行与 `postinstall` 钩子之间交替，因此脚本阻断只能覆盖约一半攻击者新建包。
- 🔄 **攻击转向构建管线**：2025 年 12 月 9 日 npm 撤销长期令牌后，2026 年 8 月自复制蠕虫中暴露最高的受害包通过被攻陷 CI 环境以 OIDC trusted publishing 重新发布；恶意集合中经 trusted publishing 发布的包 85% 是合法包被入侵，攻击者新建包仅 0.1% 使用该渠道。
- 🧩 **恶意包画像**：99% 由单维护者账号发布，55% 使用免费邮箱，66% 账号只发布一个恶意包；88% 的包在恶意发布时不足 30 天，75% 未声明仓库，66% 只有一个版本，65% 保留 `npm init` 模板值，17% 使用 core、utils、sdk、config 等内部化名称；72% 带混淆标记，30% 拉取第二阶段，2026 年 8 月部分窃取凭据包最终投递 `Sliver` C2 植入。
- 🐛 **合法包劫持信号**：被入侵版本中 78% 新增或修改生命周期脚本，攻击者新建包仅 4%；23% 出现维护者或发布者变更；多数入侵通过合法账号发布，所有权记录不变，因此应监控依赖版本间的生命周期脚本与发布者变化。
- 🌐 **滥用合法基础设施**：38% 与合法第三方服务通信，Cloudflare Workers 单服务承载数百包，GitHub、粘贴站、Telegram、Discord、Slack webhook 也被使用；少量通过公共区块链 RPC 读取载荷地址；8% 的 dropper 无可解析主机并在运行时拼接第二阶段 URL；npm registry 还以可信域名、CDN 和镜像分发与供应链无关的载荷，域名信誉不足以阻断。
- 🧠 **AI 开发工具成新目标**：恶意 `MCP` server 包从 agent 主机收割凭据，另有包修改 AI assistant 配置和指令文件，或专门窃取 AI 服务密钥；相关包全年占 1% 至 4%，绝对数量随总体上升；80% 的 AI 凭据窃取包不针对其他凭据类别，AI assistant 配置应按凭据存储保护。
- 🛠️ **攻击性 AI 代理进入 npm**：以 AI agent 为卖点的攻击性安全框架开始通过 npm 开源分发，捆绑远程访问、云凭据、企业身份工具及针对 AI 系统的对抗测试模块；公开报告已观察到威胁行为者利用 agentic 工具攻击暴露的密钥，防御需准备应对自动化枚举与探测。
- ⚠️ **报告与下架存在时差**：87% 的确认包有公开 `OSV` 公告；无归属包公告中位时间为发布后 1.7 天，10% 超过一个月；npm registry 安全下架中位 7 天，10% 超过 59 天；37% 的攻击者新建包由发布者自行撤回，中位 7 小时，16% 在 2026 年 11 月 6 日仍可安装；DPRK-nexus 包下架中位 19.5 天且 5% 仍可安装。
- 🛡️ **组合缓解建议**：将安装脚本阻断与 lockfile 完整性校验、registry 代理白名单或最小包龄策略结合；监控依赖版本的生命周期脚本变化；为构建环境使用短时、按任务限定的凭据并固定 CI actions、避免 PR 构建接触密钥；注册组织 scope 并只从内部 registry 解析内部 scope；对 AI assistant 配置做文件完整性监控；构建时出站采用白名单。

### [Crawlee · 快速构建可靠的爬虫。](https://crawlee.dev/)

Crawlee 是 Apify 推出的开源网页抓取库，同时支持 JavaScript 与 Python，把反爬拦截、爬取队列、代理和浏览器管理等复杂环节封装起来，让开发者只需关注请求处理与数据提取。官网给出 PlaywrightCrawler 完整示例与 CLI 模板，可快速创建爬虫、导出结果，并声明永久免费开源。

- 🧩 **爬虫主流程**：PlaywrightCrawler 用 Playwright 驱动无头浏览器；requestHandler 处理每个抓取页面，可读取 page.title()、用 pushData 将结果存为 JSON 到 ./storage/datasets/default、用 enqueueLinks 提取链接并加入队列，最后通过 crawler.run(['https://crawlee.dev']) 启动。
- ⚙️ **抓取范围控制**：示例用 maxRequestsPerCrawl: 20 限制本次爬取请求数，注释该选项即可抓取整个网站；取消注释 headless: false 可显示浏览器窗口便于调试。
- 📊 **数据导出**：crawler.exportData('./result.csv') 可将整个数据集导出为单个 CSV 文件，也可用 crawler.getData() 直接读取数据并用 console.table 展示。
- 🌐 **双语言与 CLI 模板**：JavaScript 用 npx crawlee create my-crawler，Python 用 uvx 'crawlee[cli]' create my-crawler 从模板快速起步，两种语言提供对等的 API 体验。
- 🛡️ **内置基础设施**：库本身负责处理 blocking、crawling、proxies 和 browsers，减少开发者自行搭建代理轮换与浏览器管理的成本。
- ⚠️ **能力边界**：官方明确 Crawlee 目前还不会自动修复失效的 CSS 选择器，但能让可靠爬虫的构建与维护更快更简单。
- 📚 **生态与许可**：提供 Docs、Guides、Examples、API reference、Changelog，以及 Discord、Stack Overflow、Twitter、YouTube 等渠道；由 Apify 构建，永久免费且开源。

### [升级到 v4 | Crawlee for JavaScript · 快速构建可靠爬虫。](https://crawlee.dev/js/docs/upgrading/upgrading-to-v4)

Crawlee v4 是一次覆盖运行环境、配置与服务、超时、会话/代理、请求队列、存储事务、浏览器池和 HTTP 客户端的破坏性升级，核心目标是让超时语义更清晰、上下文可组合、服务可隔离、存储写入更安全。官方提供 `@crawlee/upgrade` 生成 AI 迁移提示，但 v3 到 v4 的运行中状态无法恢复，需先完成或丢弃在途 crawl。

- 🚀 **迁移工具**：`npx @crawlee/upgrade@latest` 会输出 AI 迁移提示，也可用 `crawlee upgrade`；支持 `--export <dir>` 导出指南、`--from 3` 指定起始大版本，迁移按大版本逐个完成并校验。
- ⚙️ **运行环境**：v4 是原生 ESM 包，CJS 项目需 Node/TS 支持 `require(esm)`；要求 Node.js 22.15+、TypeScript 5.9+，Actor 项目需同步升级到 `apify@4`。
- 🧩 **超时模型**：导航与 `requestHandler` 分开计时：`requestHandlerTimeoutSecs` 默认 60 仅覆盖 handler，`navigationTimeoutSecs` 默认 HTTP 30/浏览器 60 覆盖前后钩子和导航；支持路由级超时和 `context.extendTimeout()`，内部总超时可用 `CRAWLEE_INTERNAL_TIMEOUT` 覆盖。
- 🎯 **配置与服务**：`Configuration` 改为不可变并移除 `get()`/`set()`，构造参数优先于环境变量；服务管理迁至 `ServiceLocator`，可给单个 crawler 传 `configuration`/`storageBackend`/`logger`，冲突时抛 `ServiceConflictError`；crawler 构造器不再接受第二个 `Configuration` 参数。
- 🔄 **会话与代理**：Session 成为轮换单位，携带 proxy、cookies 和 error score；移除 proxy tiers、`maxSessionRotations` 与 `request.sessionRotationCount`，`SessionError` 计入 `maxRequestRetries`（默认 3）；`useSessionPool`/`sessionPoolOptions` 移除，改为直接传 `sessionPool`。
- 🛠️ **队列与状态**：每个 crawler 默认使用独立 request queue，首个用 default，后续用 `__default_N__`；`useState()` 状态按 `CRAWLEE_STATE_{id}` 隔离；重复 `run()` 不再清空队列，`purgeRequestQueue` 移除，需要复爬时手动 `purge()` 或为每次 crawl 使用独立 alias。
- 📦 **事务存储**：请求处理器中的存储写入事务化，handler 失败不留下部分写入，重试不重复；提交为至少一次，请求队列入队默认 `writeThrough`，严格全有或全无可设 `transactionalStorage: { requestQueue: 'deferred' }`；`setValue()` 写流需用 `withDirectStorageAccess()`。
- 🧩 **存储后端**：`MemoryStorage` 拆为 `FileSystemStorageBackend`（默认，持久化磁盘）和 `MemoryStorageBackend`（纯内存）；`@crawlee/memory-storage` 并入 core；自定义后端接口从 `StorageClient` 改为 `StorageBackend`，实现类从 7 个降至 4 个。
- 🌐 **HTTP 客户端**：默认 HTTP 客户端改成基于 Rust 的 `ImpitHttpClient`，未安装时回退 fetch 并警告；`got-scraping` 变为可选 `@crawlee/got-scraping-client`；`HttpClient` 和 `context.response` 返回原生 `Response`；`ignoreSslErrors` 改名 `ignoreTlsErrors` 且默认改为 false。
- 🔄 **Cookie 处理**：`persistCookiesPerSession` 改名 `saveResponseCookies`；`sendRequest` 尊重用户提供的 `Cookie` 头，优先级为 sendRequest 的 cookieJar/header、request.headers、session jar；浏览器在 handler 后也会持久化 cookies；Session 的 getCookies/setCookies 等辅助方法移除。
- 🔗 **链接入队**：`enqueueLinks` 的 `globs`/`regexps`/`pseudoUrls` 合并为 `include`，默认 strategy 仍生效并与 include 做 AND；新增 `extractLinks()` 仅提取不加入队列；返回值改为 `AddRequestsBatchedResult`，用 `addedRequests` 取代 `processedRequests`；`BasicCrawler` 不再有 `enqueueLinks()`。
- 🏢 **浏览器池**：`browserPoolOptions` 移除，改用 `playwrightBrowserPool()`、`puppeteerBrowserPool()` 或 `stagehandBrowserPool()` 工厂；传入的 pool 为借用，crawler 不销毁；`launchContext`/`headless`/`remoteBrowser` 需移入工厂；`remoteBrowser` 可连接远程 Playwright/Puppeteer 服务。
- 🧪 **参数校验**：参数校验从 `ow` 改为 `zod 4`，抛 `ArgumentValidationError`，带 `error.issues` 和 `error.cause`；消息一次报告所有问题并标明字段与收到类型；`configuration` 改用 `instanceof Configuration` 校验，需传真实实例。
- 📝 **API 清理**：移除 `handleRequestFunction`/`handlePageFunction` 等旧选项和 `log` 选项（改用 `logger`，可用 `ApifyLogAdapter`）；`crawlee.utils` 包删除；`*Finished*` 统计改 `*Succeeded*`；`CheerioRoot`/`CheerioAPI`/`Dictionary` 不再从 `crawlee` 导出，需从 cheerio/@crawlee/types 导入。
- ⚠️ **升级限制**：v4 不读取 v3 的持久化键，`RequestList`、`SessionPool` 等改用 `CRAWLEE_*` 新键，不支持从 v3 运行中状态恢复；`npm install --omit=optional` 会跳过 impit/fs-storage 的平台二进制，Windows 还需 Microsoft Visual C++ Redistributable。

### [开始使用 WarpBuild | 50 美元免费额度 | WarpBuild](https://www.warpbuild.com/start?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=h2-2026&utm_content=nodeweekly-2026-12-03)

WarpBuild 推出面向 AI 时代 CI 的 GitHub Actions 托管 runner，针对 AI 代理频繁提交代码导致 CI 成为瓶颈的问题，号称只需改一行 YAML 即可获得约 2 倍构建速度、约一半成本和更快缓存，并覆盖 Linux、macOS、Windows 及 x86-64/ARM64，提供 BYOC 与企业级安全能力。

- 🚀 **产品定位**：WarpBuild CI 作为 GitHub Actions runner 基础设施，面向 AI 代理全天创建 PR、每次提交都触发流水线而造成的 CI 瓶颈；现有 workflow 无需重写，替换 `runs-on` 即可使用。
- ⚡ **性能与成本**：官方称采用更快 CPU、磁盘及比 GitHub 托管 runner 快 3-10 倍的缓存，构建约 2 倍快、价格约为一半；原文客户示例包括运行时间从约 25 分钟降至约 9 分钟、macOS 构建从 30 分钟降至 8 分钟。
- 🧩 **接入方式**：只需将 workflow 中的 `runs-on: ubuntu-latest` 改为 `runs-on: warp-ubuntu-latest-x64-2x`，标准工具预装且兼容 GitHub Actions；注册无需信用卡，在 `Settings > Billing` 使用促销码 `START50` 可获 50 美元免费额度。
- 🌐 **平台支持**：支持 Linux、macOS、Windows，覆盖 x86-64 和 ARM64，包括 M4/M5 Pro Mac；macOS runner 提供不限并发，Mac 作业不会因自身任务排队。
- 🏢 **部署与安全**：提供 WarpBuild 云托管 runner，也可 BYOC 部署到自有 AWS、GCP 或 Azure，支持静态 IP 和自定义机器镜像；具备 SOC2 Type 2、临时隔离 VM、SSO 及 7x24 SLA 支持。

### [GTKX 2.0 已发布 | GTKX](https://gtkx.dev/blog/gtkx-2-0)

GTKX 2.0 于 2026 年 11 月 30 日发布，把 React/TypeScript 组件、Vite 开发服务器和 Vitest 测试流程带到 Linux 的 GTK 与 Adwaita 桌面应用：React 组件会渲染成真实的 GTK/Adwaita 控件，Node.js 托管进程并在其中运行 GLib 主循环，应用可像普通 Node 程序一样使用 npm 包。2.0 把 1.6 中通过开关预览的行为设为唯一行为，移除 1.x 期间弃用的 API，并更新构建、GObject API、Storybook、标签页导航、测试、打包和升级流程。

- 🚀 **正式发布**：GTKX 2.0 正式发布；1.6 通过 opt-in 标志预览的行为在 2.0 成为唯一行为，1.x 弃用 API 已移除。beta 从 9 月 2 日开始，此版本包含 beta 发现的问题修复。
- 🧩 **核心机制**：用 TypeScript 编写 React 组件，GTKX 将其渲染为真实 GTK 和 Adwaita 控件；Node.js 拥有进程并在其中运行 GLib 主循环，因此应用是普通 Node 程序，可使用 npm 包，开发和测试基于 Vite 与 Vitest。项目仅面向 Linux 上的 GTK 与 Adwaita，并暴露完整平台能力而非跨平台子集。
- 📦 **Adwaita 默认**：GTK 和 Adwaita 始终绑定，`gtkx.config.ts` 的 `libraries` 只列应用使用的额外命名空间；生成类按自身定义注册，生产构建仅保留应用触达的绑定。JSX 从 `@gtkx/jsx/gtk`、`@gtkx/jsx/adw` 等按命名空间子路径导入，资源用 `?resource`、`?icon`、`?font` 或 `?url` 后缀从所在位置导入。
- 🔄 **GObject API**：更多 GObject API 采用 GJS 的形状：用 `new GLib.Variant(signature, value)` 构建变体并用 `deepUnpack()` 读取，应用用 `application.runAsync(argv)` 运行，record 构造函数调用原生 `new`，`bindPropertyFull` 接受 GJS 风格转换，用未知属性构造对象会抛 `TypeError`，使 GJS 示例迁移到 GTKX 改动更少。
- 🎨 **Storybook**：`gtkx storybook` 打开原生 Storybook 浏览器，可浏览项目 stories、编辑参数、记录动作并实时查看修改；同一批 stories 可在 Vitest 中作为测试夹具运行。
- 🧭 **标签页导航**：`@gtkx/navigation` 的 `createTabViewNavigator` 在 `AdwTabView` 中以标签页打开任意数量文档，带标签栏和标签概览。
- 🧪 **测试**：`userEvent` 按键盘方式发送按键：每个按键送达当时聚焦的控件，无控件处理的按键到达窗口绑定，因此 `{Tab}` 可移动焦点。
- ⚡ **打包与升级**：`gtkx deploy --arch x64,arm64` 一次构建 x64 和 arm64 包，`deploy.architectures` 设默认架构；`gtkx upgrade` 将项目或工作区所有 GTKX 包统一到同一版本并安装，2.0 起升级到下个版本只需一条命令。
- ⚠️ **环境要求**：GTKX 2.0 要求 Node.js 26.7 或更高、React 19.3 或更高，`@gtkx/testing` 要求 Vitest 5；所有包仅提供 ESM，应用需设置 `type` 为 `module`。从 1.x 升级前应阅读 Upgrading to 2.0，1.x 的安全更新随此版本结束，1.6 可用而 2.0 失败的问题应通过 issue tracker 报告。

### [GitHub - WebReflection/flatted：一个快速且极简的循环 JSON 解析器 · GitHub](https://github.com/WebReflection/flatted)

flatted 是一个约 0.5K、快速且极简的循环 JSON 解析器，由 CircularJSON 作者提供，并已提供 PHP、Python、Go、Rust 版本；它通过扁平化并索引化对象和字符串来支持循环引用，在 V1 中提供与 JSON 相同签名的 API，同时导出 `toJSON` 和 `fromJSON` 辅助方法。项目只处理 JSON 兼容数据，使用时必须保持 `Flatted.parse(Flatted.stringify(data))` 的配对，才能保证数据完整性。

- 📦 **项目定位**：flatted 是约 0.5K、快速且极简的循环 JSON 解析器，由 CircularJSON 作者提供，同时提供 PHP、Python、Go、Rust 版本。
- 💻 **安装与模块**：可通过 `npm i flatted` 安装，也可通过 CDN 或常规模块使用；支持 ESM 的 `import { parse, stringify, toJSON, fromJSON } from 'flatted'` 和 CJS 的 `require('flatted')`。
- 🧩 **核心机制**：序列化时会把所有对象（包括数组）和字符串扁平化并替换为唯一索引，索引以字符串表示以避免与数字冲突；解析时再通过扁平集合还原引用。
- 🔄 **API 对齐**：V1 起提供与 JSON 相同签名的 API：`.parse(string, reviver)` 支持 reviver，`.stringify(object, replacer, space)` 支持 replacer 和 space。
- 🔗 **辅助方法**：导出 `toJSON` 和 `fromJSON`，可配合类的 `toJSON()`/`fromJSON()` 让循环结构隐式参与 JSON 序列化与反序列化，示例中可保持同一引用关系。
- ✅ **兼容性**：所有兼容 `Map`、`Set`、`Object.keys` 和 `Array.prototype.reduce` 的 ECMAScript 引擎均可工作，即使这些能力由 polyfill 提供。
- ⚠️ **使用限制**：只能使用 `Flatted.parse(Flatted.stringify(data))`；不要写成 `JSON.parse(Flatted.stringify(data))` 或 `Flatted.parse(JSON.stringify(data))`，否则无法保证数据完整性。仅序列化和反序列化 JSON 兼容数据，sockets 或内部类等不符合 JSON 标准的数据不会被按预期处理，更复杂类型可参考 Structured Clone polyfill。
- 📚 **示例**：对自引用数组 `a`（`a[0].a = a` 且 `a.push(a)`）执行 `stringify(a)`，结果为 `[["1","0"],{"a":"0"}]`。

### [GitHub - joshmarinacci/node-pureimage：HTML Canvas 2D 绘图 API 的纯 JS 实现 · GitHub](https://github.com/joshmarinacci/node-pureimage)

node-pureimage 的 0.5 版本将 HTML Canvas 2D 规范兼容性从 22% 提升到 80%，在 1040 个 Web Platform canvas 测试中通过 919 个，并以少量 API 破坏性变更为代价；该项目以纯 JavaScript 实现 Canvas 2D，无原生依赖，可在 NodeJS、浏览器等环境运行，并用纯 JS 依赖完成字体与 PNG/JPEG 编解码。

- 🚀 **0.5 兼容性升级**：0.5 版本把 Canvas 规范兼容性从 22% 提升到 80%，通过 919/1040 个 Web Platform canvas 测试；为更贴近规范调整了部分 API，多数代码可不变运行，但存在少量 breaking changes，详见 0.5.0 release notes。
- 🧩 **项目定位**：PureImage 是 100% 纯 JavaScript 的 HTML Canvas 2D 绘图 API 实现，无原生依赖，面向 NodeJS、浏览器和其他 JS 环境；可用于缩放图片、绘制文本、生成徽章、转灰度及保存 PNG/JPEG。
- 🎨 **Canvas 能力**：支持设置像素，stroke/fill 路径（矩形、线段、二次曲线、贝塞尔曲线、圆弧/圆），复制与最近邻缩放图像，基础文本（暂不支持粗体/斜体），抗锯齿描边与填充，变换，globalAlpha 和 rgba() alpha 合成，裁剪形状，save()/restore()/reset() 以及通过 width/height 重置并调整位图。
- 📦 **图像编解码**：通过 Promise 从流中导入/导出 JPG 和 PNG，示例包括 `encodePNGToStream`、`decodeJPEGFromStream`、`decodePNGFromStream`；纯 JS 依赖使用 OpenType 解析字体、PngJS 处理 PNG、jpeg-js 处理 JPG。
- 🧪 **WPT 测试工具**：`test/wpt/run.mjs` 在 vm 和 testharness shim 中运行 `html/canvas/offscreen` 的 OffscreenCanvas `.worker.js` 测试并打包 `src/`；提供 `npm run wpt-init`、`npm run wpt`、`--verbose`、`--check`（baseline 回归则退出 1）、`--update-baseline`、`--wpt <dir>`/`WPT_DIR`；许多测试因缺少 `fetch`、`FontFace`、`createPattern`、`createImageData` 等失败，`baseline.json` 记录通过项。
- ⚠️ **路线图缺口**：README 仍将 image fills、SRC OVER 之外的 blend modes、平滑裁剪形状、粗体/斜体字体、平滑图像插值列为缺失或路线图项目；同时强调 PureImage 以可移植性和实现简单为先，不追求速度，需要性能时应使用 Node-Canvas 等原生库。
- 🗓️ **版本演进**：0.4.x 由 Josh Hemphill 移植到 TypeScript，改用 esbuild 编译打包和 Vitest 单元测试，更新 PngJS、OpenType.js、JPegJS，最低支持 Node 14，并加入 linear/radial gradient fills；0.3.x 提供 ES6 modules 和 UMD，浏览器中可委托真实 HTML canvas 以支持同构应用，补充 `rect()`、`getImageData()`/`putImageData()`、CSS 命名颜色及 `#rgb`、`#rgba`、`#rrggbbaa` 颜色。
- 💻 **安装与用法**：`npm install pureimage` 后通过 `PImage.make(100,100)` 创建图像、`getContext('2d')` 获取上下文并执行 `fillRect` 等 Canvas 操作；`registerFont` 注册字体后可 `loadSync()`、`loadPromise()` 或 `load()`，示例覆盖流式读取 URL、绘制日期、用 `PassThrough` 保存到 Buffer 和转 base64。
- 🔍 **故障排查**：文本缺失时先在 OpenType 网站验证字体能否解析渲染；非拉丁字符可能需要操作系统额外依赖，例如 Linux 渲染阿拉伯文可能需 `pip install arabic-reshaper`；大图受 NodeJS 默认最大内存限制影响，可调整默认内存设置。

### [发布 0.5.0 · joshmarinacci/node-pureimage · GitHub](https://github.com/joshmarinacci/node-pureimage/releases/tag/v0.5.0)

PureImage 0.5.0 发布，这是一次以浏览器 canvas 一致性为目标的大版本更新：WPT canvas 测试通过数从加入 WPT runner 时的 226 个提升到 1040 个中的 919 个，同时引入 Path2D、ImageData、完整合成与渐变等 API，并对默认字体、ImageData 返回类型和渲染结果做破坏性调整，升级需按兼容性说明修改代码并重建快照。

- 🚀 **版本发布**：PureImage 0.5.0 已发布，可通过 `npm install pureimage@0.5.0` 获取；该版本包含破坏性变更，从 0.4.x 升级前需阅读兼容性说明。
- 📈 **WPT 一致性**：通过 919/1040 个 Web Platform Tests canvas 测试文件，相比加入 WPT runner 时的 226 个大幅提升，绘制行为更接近浏览器 canvas。
- 🧩 **新 API**：新增 `Path2D`，支持 SVG path data 及 `fill(path)`、`stroke(path)`、`clip(path)` 重载，`isPointInPath`、`isPointInStroke`、`resetTransform`、`createPattern`/`CanvasPattern`、`CanvasGradient`、`ImageData`/`createImageData`、全部 `globalCompositeOperation` 与混合模式、`roundRect`、`letterSpacing`、`wordSpacing`、`lang`、`fillText`/`strokeText` 的 `maxWidth` 参数和 `ctx.reset()`。
- 🎨 **渲染修复**：填充和渐变按像素中心采样，修复 `arc`、`arcTo`、`ellipse` 和圆弧连接；`fill()`/`clip()` 支持 `nonzero`/`evenodd` 填充规则；重写描边器处理 line caps、joins、miter limit 和变换；source-over alpha 混合正确且 `globalAlpha` 全局生效。
- 🎨 **颜色与渐变**：引入完整 CSS 颜色解析器，支持 `hsl()`、CSS Color 4 的 `/ alpha` 语法和百分比；渐变停靠点按 offset 排序，颜色不做预乘插值，径向渐变采用规范双圆模型，锥形渐变顺时针扫描，并按填充时生效的变换定位。
- 📝 **文本与状态**：`measureText` 返回完整度量，`ctx.font` 解析完整 CSS font 简写并按顺序尝试字体族列表，RTL 对齐生效，带孔字形（o、0、B）在 opentype.js 1.3 下正常渲染；`save()`/`restore()` 覆盖全部绘图状态。
- ⚠️ **破坏性变更**：`getImageData` 返回 `ImageData` 而非 `Bitmap`，`data` 为 `Uint8ClampedArray` 且越界值会被截断而不是回绕，`width`、`height`、`data` 只读且无绘图方法；`getPixelRGBA` 等仍可用，`putImageData` 仍接受 `Bitmap`。
- ⚙️ **字体默认值**：opentype.js 从 0.4.11 升级到 1.3.4，GPOS kerning 生效；默认字体变为 10px sans-serif（原 12px），em、rem、% 字号按 10px 换算为 px，未设置 `ctx.font` 的文本会更小，pt 仍按 px 处理。
- 🔄 **行为与读回**：`ctx.font` 中 700 读回 `bold`，`bolder`/`lighter` 变为 700/100，字体族列表读回为 A, B 并保留引号；`fillStyle`/`strokeStyle` 读回 `#rrggbb` 或 `rgba(r, g, b, a)`，无效值被忽略；`textAlign` 等属性忽略无效值且关键字区分大小写。
- 🛠️ **其他行为**：`fillText`/`strokeText` 使用 `maxWidth` 压缩文本，`maxWidth` 为 0、负数或 `NaN` 时不绘制；`direction` 为 `rtl` 时 `start`/`end` 对齐右/左；渐变使用填充时变换；`clearRect`/`strokeRect` 遵循当前变换，`strokeRect` 不再改变当前路径；`restore()` 重置更多状态。
- 📦 **打包与升级**：类型声明改为每模块一个 `dist/*.d.ts`，`@types/opentype.js` 成为依赖；从 `pureimage` 导入不变；需修改在 `getImageData` 结果上调用绘图方法的代码，显式设置 px 字体，并重新生成和人工检查图像快照。

### [GitHub - moxystudio/node-cross-spawn：node 的 spawn 和 spawnSync 的跨平台解决方案 · GitHub](https://github.com/moxystudio/node-cross-spawn)

cross-spawn 是 Node.js `spawn`/`spawnSync` 的跨平台替代方案，重点处理 Windows 下 PATH/PATHEXT、shebang、空格路径、POSIX 相对路径和 `node_modules/.bin` 命令 shim 等差异，并提供与 Node 一致的使用方式；其文档同时明确了 `options.shell`、Windows `cmd.exe` 转义、批处理和编码限制，以及 shebang 支持边界与 staged publishing 发布流程。

- 🚀 **跨平台替代**：cross-spawn 可直接替换 Node.js 的 `spawn` 和 `spawnSync`，解决 Windows 下忽略 PATHEXT、不支持 shebang、空格路径、POSIX 相对路径以及命令 shim 中引号和括号参数导致语法错误等问题。
- 🧩 **使用方式**：通过 `npm install cross-spawn` 安装；API 与 Node.js 的 `spawn`/`spawnSync` 一致，是 ES module，CommonJS 代码也可用 `require()` 加载，并内置 TypeScript 类型，无需 `@types/cross-spawn`。
- ⚙️ **Windows 转义**：Windows 参数按 Microsoft C 运行时约定转义，覆盖 Node.js、Python、Java、.NET 等多数程序；但自定义解析命令行的程序可能看到与传入不同的参数数组。
- ⚠️ **shell 模式**：使用 `options.shell` 时，cross-spawn 的自动转义、shebang 支持等增强全部关闭，行为贴近 Node.js；Node.js 24 及以后在 `options.shell` 与参数同用时会打印 DEP0190 弃用警告，Windows 的 `dir`、`echo` 等内建命令需 `shell: true`。
- 🛡️ **cmd.exe 限制**：`.bat` 和 `.cmd` 等非可执行命令经 `cmd.exe` 运行，cross-spawn 按 `cmd.exe` 规则转义，但仍有无法规避的限制：换行符无法转义并会抛错；命令必须是单个程序名或路径，`spawn('npm install')` 会像其他平台一样报 ENOENT；命令及解析文件不能含双引号、`^`、`%` 或以点或空白结尾。
- 🔍 **批处理风险**：`call`、`start` 等会把参数传给目标命令而不转义，应直接调用目标程序；批处理需按 `%*`、`%1` 或 `"%~1"` 转发参数，使用未加引号的 `%~1`、`call` 或延迟扩展会重新解析参数并可能受恶意输入影响；被批处理调用的程序需遵循 Microsoft C 运行时约定，Go 或 `CommandLineToArgvW` 程序可能以不同方式拆分含双引号的参数。
- 🌐 **编码风险**：使用旧 ANSI 代码页读取参数的程序可能把某些 Unicode 字符转成其他字符，例如把全角引号 U+FF02 转成双引号，改变参数拆分方式，这是 WorstFit 问题，cross-spawn 无法缓解；在 Windows 传不可信输入时应校验为安全子集，并优先直接调用可执行文件。
- 🧪 **shebang 支持**：cross-spawn 在 Windows 支持 shebang，但仅限 `#!/usr/bin/env <program>` 形式，且 `<program>` 不能带参数。
- 📦 **发布流程**：发布使用 npm staged publishing，`npm run release` 会跑测试和 lint、升版本、更新 `CHANGELOG.md`、本地提交打标签并执行 `npm stage publish`；需 `npm stage approve <stage-id>` 经 2FA 批准后才真正发布，可用 reject 中止；许可证为 MIT。

### [pnpm 12.26.0 | pnpm](https://pnpm.io/blog/releases/12.26.0)

pnpm 12.26.0 发布，新增从发布者归档安装 jq、ripgrep、GitHub CLI 等命令行工具，提供锁文件覆盖与本地下载分离的 supportedArchitectures 配置和 sideEffectsCache.key，并包含脚本执行、包元数据展示等安全修复及多项安装、工作区与命令兼容性修补。

- 🚀 **工具归档安装**：pnpm add gh@aqua:cli/cli 会把 aqua:cli/cli@^2.106.0 写入 devDependencies，并在 pnpm install 时把工具命令链接到 node_modules/.bin。工具名来自 aqua registry，锁文件记录所有发布平台的下载与校验和；GitHub 未提供校验和时 pnpm 下载计算。工具只能列在项目的 devDependencies，pnx 可临时运行，命名 registry 不能再叫 aqua。
- 🧩 **架构列表分离**：supportedArchitectures.resolve 选择锁文件覆盖的平台，supportedArchitectures.fetch 选择 pnpm 本地安装其下载的平台；只改 fetch 时可用冻结锁文件。supportedArchitectures.required 会在工具缺少所列平台下载时使解析失败。
- ⚙️ **副作用缓存键**：sideEffectsCache.key 声明项目依赖构建所依赖的内容，使面向不同目标的构建在同一 store 获得独立副作用缓存条目；key.env 列出要哈希进键的环境变量，如 npm_config_runtime 或 NIX_CC；key.excludeNodeVersion: true 可在目标为其他运行时时不计 Node.js 主版本。
- 🔍 **精确版本模式**：minimumReleaseAgeExclude、trustPolicyExclude 和 sideEffectsCache.exclude 接受带 scope 和精确版本的模式，如 @myorg/tool-*@1.2.3 仅豁免匹配包的 1.2.3 版本；版本化模式要求 scope 不含通配符（#18609）。
- 🛡️ **脚本 shell 加固**：非 Windows 默认用 /bin/sh，Android 用 /system/bin/sh；依赖自带的名为 sh 的 bin 不能再替换执行其他包生命周期脚本的 shell。
- 🛡️ **元数据与 tarball 安全**：pnpm view 在打印 registry 元数据前移除控制字符和不可见格式字符，摘要及多字段选择中的换行和制表符转为空格，--json 输出不变；包 tarball 现在会在两个零块处结束，其中一个块 npm 无法读作 header，此前会安装该点之后的文件而 npm 不会安装。
- 🐛 **安装错误修复**：修复包 tarball 含二进制扩展文件属性导致安装失败（#18607），以及内置 node-gyp 下载 Node.js 头文件时原生插件构建失败（#18596）。当 file: 目录、git 仓库或 tarball URL 依赖的 package.json 缺少 name 时，pnpm install 报 ERR_PNPM_MISSING_PACKAGE_NAME；无 name 的工作区项目被注入依赖或通过 file: 依赖时同样报错，此前在默认开启的 dedupeInjectedDeps 下会链接该项目并出现内部错误。
- 🔄 **版本切换修复**：固定 pnpm 安装遇到 engineStrict、optional、ignoredOptionalDependencies、virtualStoreOnly、enableModulesDir、symlink 或 sideEffectsCache.exclude 等项目设置时不再失败或丢缓存，会忽略无关设置并复用缓存安装（pnpm/tasks#67）；pnpm self-update 和包管理器版本切换修复未使用 registry 带不支持客户端证书时的失败，单一 HTTP 客户端跟随重定向时会拒绝需要不同 TLS 设置的重定向（#18583）。
- 🏢 **工作区与锁文件**：过滤安装会把 catalog 和 override 变更应用到磁盘上缺失项目的 registry 依赖；若 override 需要缺失项目 manifest 信息，pnpm 提示检出该项目；冻结安装会在项目记录的依赖版本与 catalog 条目不一致时拒绝锁文件（#18579）。pnpm remove 和 pnpm link 保留缺失工作区项目的锁文件条目，pnpm remove 还应用 updateConfig 钩子提供的 workspace filters。
- 🗓️ **运行时与锁文件细节**：pnpm install、pnpm update 和 pnpm outdated 在选择 devEngines.runtime 的 Node.js 版本时遵守 minimumReleaseAge（#18599）；裁剪未使用 catalog 条目时保留后续注释（#18574）；锁文件中 node@tool:22.0.0 的 tool: 版本写法按 runtime: 读取，但 pnpm 仍写出 runtime:。
- 🔧 **副作用缓存配置**：PNPM_CONFIG_SIDE_EFFECTS_CACHE 或 updateConfig 钩子返回的 sideEffectsCache 对象若省略 read 或 write，会保留该设置当前值，不再把已禁用的副作用缓存重新开启；pnpm store status 现在应用 pnpmfile 的 updateConfig 钩子，以检查钩子修改 sideEffectsCache.exclude 后 pnpm install 创建的全局虚拟 store 槽位。
- 💻 **patch-commit 限制**：pnpm patch-commit 在 WebContainers 中支持文本文件和仅模式变更，两个包快照合计最多 64 MiB 文件内容，单个变更文本文件最多 100,000 行，生成的 diff 最多 128 MiB；二进制内容、符号链接和不支持的文件名会报错（pnpm/tasks#63）。
- 🛠️ **配置与打包命令**：pnpm config delete 支持从 config.yaml 和 pnpm-workspace.yaml 删除点号键命名的字段，删除不存在字段也成功；pnpm pack 和 pnpm publish 修复前导零导致的 brace range 零填充，part{1..10..02}.js 现在像 Bash 一样匹配 part1.js 和 part3.js。
- 💻 **Windows 与 pipeline**：pnpm add -g crate:<name> 安装的 crate 命令现在是可执行文件，不再是不能被 Cargo 作为子命令、rustc 作为链接器运行的 .cmd 脚本；pnpm update -g 会替换已有安装的脚本。pnpm pipeline 任务 env 中列出的变量现在可匹配大小写不同的 extraEnv 条目，与任务自身环境一致。

### [获取失败](https://www.vlt.io/blog/vlt-1-9)

无法总结：获取内容失败，状态码 429。

### [发布 puppeteer-core：v26.0.0 · puppeteer/puppeteer · GitHub](https://github.com/puppeteer/puppeteer/releases/tag/puppeteer-core-v26.0.0)

`puppeteer-core` 发布 `v26.0.0`（2026-12-02），包含扩展 API、目标暴露、键盘与点击行为等破坏性变更，同时新增 `Target.isUnloaded()`，修复 BiDi、CDP、PDF、网络、无障碍、WebDriver 和堆快照相关问题，并将 Chrome 版本更新到 `158.0.8127.91`。

- 🚀 **版本发布**：`puppeteer-core` 发布 `v26.0.0`，发布日期为 `2026-12-02`；依赖 `@puppeteer/browsers` 从 `3.3.0` 升级到 `3.3.1`。
- 🧩 **扩展 API**：增强扩展 API（#15911），并列为破坏性变更；使用扩展相关接口的调用方需检查兼容性。
- 🌐 **目标暴露**：暴露 tab 与 prerender targets（#15753），并列为破坏性变更，涉及标签页和预渲染目标的处理。
- 🛠️ **键盘行为**：CDP 的 `Keyboard` 对单字符键应用 Shift（#15856），属于破坏性变更，改变组合键输入行为。
- ⚙️ **点击行为**：`ElementHandle` 在点击前滚动并检查元素是否被遮挡（#15695），属于破坏性变更，可能改变自动点击结果。
- 🎯 **未加载标签页**：新增 `Target.isUnloaded()`（#15783），用于判断标签页是否处于未加载状态。
- 🐛 **BiDi 修复**：BiDi 下 `evaluate()` 接受 null 原型对象作为参数（#15902）；页面加载事件仅对主 frame 发出（#15910）。
- 📦 **PDF 修复**：`page.pdf()` 不再修改传入的 options（#15909）；PDF 生成失败时恢复默认背景（#15894）。
- 🔍 **网络请求**：`asFetchRequest()` 跳过 HTTP/2 pseudo-headers（#15906）。
- ♿ **无障碍快照**：无障碍快照包含 `role=presentation` 的 iframe（#15901）。
- 🧪 **WebDriver**：WebDriver 在暴露函数调用结果无法序列化时拒绝该调用（#15885）。
- 🐛 **堆快照**：`captureHeapSnapshot()` 无法打开文件时不再崩溃（#15851）。
- ⚡ **Chrome 更新**：将 Chrome 版本更新到 `158.0.8127.91`（#15915）。

### [GitHub - WhiskeySockets/Baileys：用于 WhatsApp Web 的基于 Socket 的 TS/JavaScript API · GitHub](https://github.com/WhiskeySockets/Baileys)

WhiskeySockets 维护的 Baileys 是基于 WebSocket 的 TypeScript/JavaScript 库，用于与 WhatsApp Web API 交互；7.0.0 版本引入多项破坏性变更，项目同时将使用指南迁移至 baileys.wiki，并提供社区、企业支持与赞助渠道，明确其不隶属于 WhatsApp 且反对垃圾信息、跟踪软件及批量自动化消息等违规用法。

- 🚀 **7.0.0 破坏性变更**：Baileys 7.0.0 引入多项破坏性变更，升级用户需查看 https://whiskey.so/migrate-latest 获取迁移信息。
- 🧩 **核心定位**：Baileys 是面向 WhatsApp Web API 的 WebSocket 型 TypeScript/JavaScript 库，仓库主题涵盖 bun、deno、nodejs、typescript、websockets 与 whatsapp-web。
- 📚 **文档迁移**：新使用指南已发布在 https://baileys.wiki，但仍在完善中，可能存在缺页或内容缺失；旧指南仍可通过 README.md 或 NPM 主页访问。
- 💬 **社区与商业支持**：用户可通过 https://whiskey.so/discord 加入 WhiskeySockets 社区；需要企业级支持的用户可联系维护者 Rajeh 预约视频咨询，也可通过赞助支持项目。
- ⚠️ **免责声明与使用限制**：项目声明与 WhatsApp 及其子公司无关联、未获授权或认可，不认可违反 WhatsApp 服务条款的用法，并反对垃圾信息、跟踪软件、批量或自动化消息，使用者需自行承担风险。
- 📊 **项目数据与许可**：仓库约有 11.8k stars、3.6k forks、218 watchers、2,272 次提交、304 个 issues 和 60 个 pull requests，采用 MIT 许可证，版权归 Rajeh Taher/WhiskeySockets 所有。

### [2026 年最适合开发者的 8 个 Docparser API 替代方案](https://developer-api.foxit.com/developer-blogs/api-guides-tutorials/docparser-alternatives-developers-pdf-extraction/?utm_source=draftdev&utm_medium=newsletter&utm_campaign=nodeweekly_20261203)

文章围绕何时离开 Docparser 及迁移代价，比较 8 个替代方案：托管解析器、Schema/提取 API、带审核的工作流和 AGPL-3.0 自托管方案，并从 1000 份 2 页发票的月成本、HIPAA 与数据驻留、迁移契约和验证责任等维度给出选型依据。核心结论是 DocparserAI 的 SmartAI Parser 虽降低了规则维护负担，但提取步骤是否可代码化、计费单位、合规与私有部署、审核归属仍是切换时的关键。

- 🧭 **替代方案全景**：文章按切换原因比较 8 个方案：Foxit PDF Services API、Parseur、Parsio、DocuPipe、Extend、Docsumo、Nanonets、Unstract，覆盖托管解析、Schema 提取、工作流审核和开源自托管等路线。
- ⚠️ **切换触发点**：常见原因包括供应商版式变化导致反复改规则、解析步骤托管在第三方而难以版本化测试和观测、Docparser 声明非 HIPAA 认证且不支持健康数据、每个解析信用仅覆盖最多 5 页，以及团队希望把提取步骤放进自有代码。
- 🚀 **Foxit PDF Services API**：面向开发者把提取放进自有后端。PDF Structural Extraction 处于 Trial，按阅读顺序返回 12 类元素和表格 JSON，schema 为 v1.0.7；Export PDF Form Data 返回表单值，PDF to Excel/Markdown/Text 和 OCR 端点可组合使用。按成功请求计 1 信用，不论支持范围内的页数，Developer 计划每年 500 免费信用，上传上限 100 MB，异步轮询且无完成 webhook。
- 🧩 **Parseur**：最接近 Docparser 的托管替代，同一 mailbox 内提供 AI 引擎和模板引擎，支持邮件、上传和 API 接入，提供 OpenAPI 3.1、webhook 以及 Zapier、Make、Power Automate 集成。按页计 1 信用，免费 20 页/月，文章称其 2026 年 9 月完成 SOC 2 Type II 审计；模板只能在可视化编辑器创建，且当时不签 BAA、不符合 HIPAA。
- ⚡ **Parsio**：一个信用池支持模板、GPT、预训练 AI 和 OCR 四类引擎：模板 1 信用/页、GPT 2 信用/页、预训练 AI 3 信用/页、OCR 1 信用/页，首次解析才扣费。Growth 为 149 美元/月含 5,000 信用；托管在德国 Hetzner，文档存于加密 Amazon S3，合规认证依赖基础设施提供商而非自身审计，未公布 HIPAA/BAA 条款。
- 🧩 **DocuPipe**：以 JSON Schema 定义输出字段，文档先 Parse 再 Standardize，V3 引擎执行，另有 Classify、Split、Review。Parse 1 信用/页，Standardize 标准 2 信用/页、高 effort 4 信用/页、带 citations 3 信用/页，Review 2 信用/页，Classify 0.1、Split 0.2 信用；每个处理阶段都有 webhook，Business 99 美元/月起并提供 BAA，Enterprise 支持本地部署。
- 🛠️ **Extend**：把 Parse、Extract、Classify、Split 拆成独立 API，按页付费，1 信用 0.01 美元。Parse Light 0.5 信用/页、Performance 2 信用/页；Extract Light 0.7、Performance 3、Operator-1 5 信用/页，且 Extract 会自动触发 Parse 并叠加计费。提供 10,000 免费信用、Evals 回归测试，所有计划可按请求启用零数据保留，BAA 在按量付费为附加项、Growth 包含。
- 🛡️ **Docsumo**：在解析之外加入 AI 审核界面、验证规则、分类拆分和审计日志，适合贷款、保险、医疗等需要人工复核的场景。按报价计费，提供 14 天试用，最多 1,000 页和 10 用户；文章称其每个计划均列 SOC 2 Type II、ISO 27001、HIPAA、GDPR，可按请求签 BAA，文档与提取数据不用于训练共享或第三方模型。
- 🔄 **Nanonets**：以 workflow block 组织提取、分类、验证、格式化和导出，按 block 运行计费：简单操作 0.02 美元、标准 AI 0.10 美元、复杂 AI 0.30 美元，典型发票流程每份文档运行 4 至 6 个 block。Starter 提供 50 美元免费信用，之后 100 美元/月含 100 信用且不过期，最多 3 用户；HIPAA 和 SOC 2 列在 Enterprise 下。
- 🏢 **Unstract**：唯一可在自有服务器运行的开源方案，AGPL-3.0 版本 v0.204.0 于 2026 年 11 月 10 日发布，可用自选 LLM，并包含 human-in-the-loop 审核。托管 Document Studio 月付 Starter 499 美元含 5,000 页，年付折算 416 美元/月含每年 60,000 页；SOC 2 Type II、ISO 27001、HIPAA 和 DPA 仅在 Enterprise 提供，自托管需自行运维 LLM 栈。
- 🧪 **迁移契约**：建议先从每个 parser 导出 20 至 50 条近期结果，把字段名和类型当作替换方案必须保持的 JSON 契约，并写成 JSON Schema 用于校验。切换前让旧、新管线并行处理同一批文档并逐字段比对；迁移后类型/格式校验、跨字段校验、证据定位、人工审核、重试和去重多由自有代码承担，除非所选工具内置这些能力。
- 📊 **成本示例**：按 1,000 份 2 页发票/月估算：Docparser Business 159 美元/月，年付 133 美元/月；Parseur Premium 269 美元/月；Parsio Growth 149 美元/月；DocuPipe Business 约 379 美元/月；Extend 按量约 24 美元 Light 或 100 美元 Performance；Nanonets 约 300 美元；Unstract Starter 499 美元/月；Foxit Business 年付折算 375 美元/月。计费单位差异会随页数放大，按页、按文档和按请求在长文档上的成本走势不同。
- 🌐 **数据与部署**：Docparser 保留期可按 parser 设 0 至 180 天，运行在 AWS 且无私有部署；Foxit 仅云服务，提供删除端点；Parseur、Parsio 可按 mailbox 或计划设较短保留期；DocuPipe、Extend、Nanonets 的私有或本地部署多在 Enterprise；Unstract 可自托管。HIPAA 与 BAA 覆盖差异明显，健康数据场景需先排除不签 BAA 或不支持健康数据的方案。

### [Odds API SDK：Python、Node.js、PHP、Go、R、CLI 和 MCP - Odds-API.io](https://docs.odds-api.io/guides/sdks)

Odds-API.io 提供一套官方 SDK，覆盖 Python、Node.js/TypeScript、PHP、Go 和 R，并配套 CLI、MCP Server 与 Google Sheets 插件。它们统一覆盖完整 v3 REST API、WebSocket 实时流和保留服务端原文的类型化错误，让开发者用少量代码接入赔率、结算、收盘线和高尔夫 outright 等数据。

- 🚀 **官方包矩阵**：已发布 `odds-api-io`（Node.js/TypeScript `1.5.3`、Python `1.3.3`）、`odds-api-php` `0.1.0`、`odds-api-go` `0.1.0`、R 包 `oddsapiio` `0.2.0`、`odds-api-cli` `0.1.2` 和 `odds-api-mcp-server` `1.9.2`；均需付费计划 API key 并设置 `ODDS_API_KEY`。
- 🧩 **全量 v3 覆盖**：每个 SDK 覆盖公开 v3 REST 端点，包括 events、odds、赔率摘要、movements、value bets、arbitrage、dropping odds、历史事件与赔率、closing lines、settlement 与 `gradeBets`、高尔夫 outrights、participants、markets 和 bookmaker id mappings。
- 📦 **运行时与语言特性**：Node.js 18+ 且为 TypeScript-first，支持 ESM/CommonJS；Python 3.8+ 提供同步/异步客户端及 pandas、WebSocket extras；PHP 8.1+ 支持命名参数、分页 generator、Guzzle 或 PSR-18 且仅 REST；Go 1.22+ 每次调用带 `context.Context`，REST 仅依赖标准库；R 包在 CRAN，函数返回 tidy data frame。
- 🔄 **WebSocket 续传**：Node.js、Python 和 Go SDK 提供 WebSocket 客户端，跟踪 `seq` 并在断线后从最后序号恢复；先用 `includeSeq=true` 取 REST 快照，再流式接收 `created`、`updated`、`deleted`、`no_markets` 消息，更新时替换而非合并。
- 🛡️ **错误与重试**：SDK 的类型化异常保留服务端错误消息：`ForbiddenError`/`ForbiddenException` 可判断 add-on 是否必需，`RateLimitError`/`RateLimitException` 暴露 `retryAfter`/`retry_after`，Go 用 `*APIError` 与 `ErrForbidden`、`ErrRateLimited` 哨兵；可选重试覆盖 429、5xx 和网络错误并带退避。
- 🎯 **高尔夫 add-on**：Outrights（PGA Tour、DP World Tour、LIV Golf 和大满贯）是付费 add-on；无权限 key 返回 403 且消息链接计费页，SDK 分别抛出 `ForbiddenError`（`isAddOnRequired`）、`AddOnRequiredError`、`ForbiddenException`（`isAddOnRequired()`）或匹配 `ErrForbidden` 的 `*APIError`；示例覆盖 `DraftKings`、`Betfair Exchange` 及 Winner、Top 5、Make Cut 等盘口。
- 📊 **收盘线批量拉取**：`getClosingLines`/`iterateClosingLines` 等可拉取已结算事件的收盘线，单次最多 10 个联赛、付费计划最多 366 天；迭代器自动分页，Python 可转 DataFrame，R 的 `oa_closing_lines()` 可一次扫整季；字段包括 date、home_team、away_team、bookmaker、market、hdp、home、away、over、under。
- 💻 **CLI**：`odds-api-cli` 基于 Node.js SDK，安装后提供 `sports`、`bookmakers`、`events`、`odds`、`value-bets`、`arbitrage` 命令，支持表格或 JSON 输出，加 `--json` 返回原始响应。
- 🧠 **MCP AI 工具**：`odds-api-mcp-server` `1.9.2` 为 Claude、Cursor、VS Code 等 MCP 客户端提供 36 个工具，覆盖公开 v3 REST 端点及 `list_outrights`、`get_closing_lines`、`get_odds_summary`、`search_historical_events`、`get_mappings`、`get_usage`；所有赔率工具支持 `markets` 过滤，包内附 `SKILL.md` 说明调用顺序、缓存和配额，也可用 Docker 运行并已在 MCP registry 登记。
- 📱 **表格插件**：Google Sheets add-on 无需代码即可在表格中获取实时赔率，提供侧边栏、`=ODDS()` 公式和一键 recipes。

### [Hammerspoon](https://www.hammerspoon.org/)

Hammerspoon 2 已作为主版本推出，但仍处于 beta 阶段；其核心变化是从 Lua 转向基于 Safari 同款 JavaScriptCore 的 JavaScript 脚本。它通过系统模块延续 macOS 自动化能力，并作为独立应用与 Hammerspoon 1 并存，同时提供迁移指南和内置文档。

- 🚀 **主版本 Beta**：Hammerspoon 2 成为 Hammerspoon 的主版本，是一次现代化重写，脚本语言由 Lua 改为 JavaScript；目前仍为 beta，可能存在粗糙边缘并欢迎反馈。
- 🧩 **核心机制**：Hammerspoon 是 macOS 与 JavaScriptCore 脚本引擎之间的桥梁，通过模块暴露应用、窗口、热键、键盘鼠标、屏幕与 Spaces、文件系统、音频设备、蓝牙、Wi-Fi、通知、AppleScript 和 Shortcuts 等系统能力。
- 🎨 **界面与画布**：可使用 `hs.ui` 构建自定义窗口和菜单，也可通过 `hs.canvas` 直接在屏幕上绘制内容。
- 📦 **独立并存**：Hammerspoon 2 是与 Hammerspoon 1 分离的应用，拥有自己的配置，因此可在试用 Hammerspoon 2 时保留 Hammerspoon 1；首次运行会帮助选择配置位置，通常为 `~/.config/Hammerspoon2/`，并创建 `init.js` 供编辑。
- ⚠️ **系统要求**：Hammerspoon 2 要求 macOS 27 或更高版本。
- 📚 **迁移与文档**：从 Hammerspoon 1 迁移可参考 Migration Guide，另有 TypeScript 与 Spoons 插件指南；应用内置文档可在 Hammerspoon Console 中运行 `hs.docs.show()` 查看。
- 🛠️ **安装更新**：下载最新版本后，将 `Hammerspoon 2.app` 拖入 `/Applications/`；安装后应用会自行检查更新。

### [Hammerspoon 2 API 入门](https://www.hammerspoon.org/2/main/js/getting-started.html)

Hammerspoon 2 将用户编写的一个 JavaScript 文件 `init.js` 运行在真实的 macOS App 内，并向该脚本暴露窗口、热键、文件系统、Wi-Fi、AppleScript、通知以及基于 SwiftUI 的 UI 工具包等大量系统 API。本指南从空配置讲到多组可用的自动化，重点说明了 API Reference 无法直接体现的约定，尤其是对象生命周期：正在运行的东西会一直运行，除非显式停止。

- 🧩 **配置模型**：自动化集中在一个 `init.js` 中，位于 onboarding 时选择的配置目录（通常为 `~/.config/Hammerspoon2/`），可通过 `hs.appinfo.configPath` 和 `hs.appinfo.configDir` 查询。它是普通 JavaScript，启动或重载时自上而下执行一次，没有专用格式或入口函数，热键、watcher、定时器、UI 都需显式建立才能持续运行。
- 🔄 **重载与调试**：菜单栏选「Reload Config」或调用 `hs.reload()` 即可重载，重载本身是普通 API 调用，可绑定为热键。默认只销毁 JS 运行时并重新执行 `init.js`，不重启 App；若怀疑原生状态卡住，可开启「Relaunch on reload」以获得干净进程。`hs.openConsole()` 打开日志/REPL 窗口，`hs.docs.show()` 打开内置离线 API 文档。
- 🧠 **对象生命周期**：绑定的热键、已启动的定时器/watcher/event tap/查询、运行中的任务、已显示的窗口/画布/对话框/菜单栏项、播放中的声音、打开的串口或 HTTP 服务等，即使不保留引用也会持续运行并触发回调。停止必须调用 `stop()`、`disable()`、`hide()`、`terminate()` 或 `destroy()`，因此想后续控制就要持有引用；未运行的对象（未启动的定时器、已停止的 watcher、已退出任务、已隐藏窗口及需要后续更新的 reactive 值）会正常被 GC。`hs.activeObjects()` 可列出当前所有运行中的对象。
- 💡 **热键绑定**：`hs.hotkey.bind(mods, key, onPress, onRelease)` 是主力，两个回调均可为 `null`；返回对象支持 `enable()`、`disable()`、`isEnabled()`、`destroy()`。`hs.hotkey.bindSpec(spec)` 接受单个选项对象（`mods`、`key`、`pressed`、`released`、`repeat`），并可用 `message` 字段自描述用途。
- 🔍 **事件监听**：剪贴板、应用启停、硬件连接、输入法与区域、电源/会话等模块统一使用 `on()`/`off()`/`once()`，首参为事件名；`off()` 按函数身份匹配，所以需保留回调引用，`once()` 则自动移除、无需追踪。`hs.ax.on(element, notification, listener)` 参数顺序不同，监听器作用于特定无障碍元素。watcher 无法启动（缺硬件、缺辅助功能权限、元素所属应用已退出等）时调用会抛 `Error` 并写入 Console、不注册任何东西，可 try/catch 后重试。`hs.location`、`hs.eventtap`、`hs.fs.createPathWatcher(path)` 返回需自行配置启动的 watcher 对象，文件系统事件约有一秒批量延迟。
- ⚡ **异步 Promise**：耗时操作（AppleScript/JXA、HTTP 请求、启动应用）返回 Promise 而非回调。`hs.osascript` 的 Promise 即使脚本失败也总是 resolve，需检查 `result.success` 与 `result.raw`；其他模块失败时会 reject。未处理的 rejection 会像未捕获异常一样记录到 Console，需自行加 `.catch()`。`hs.application.launchOrFocus(bundleID)` 同样返回 Promise，用于「打开或前置应用」。
- 💻 **窗口操作**：`hs.window` 提供直接查询与单窗口操作，没有常驻的过滤/订阅/布局系统。`win.frame` 是可直接赋值的属性，赋一个 `new HSRect(x, y, w, h)` 即一步完成移动与缩放；`HSPoint`/`HSRect`/`HSSize` 提供几何运算，`centerOnScreen()` 覆盖常见居中场景。
- 🎨 **UI 构建**：`hs.ui` 采用链式构建器一次性搭好声明式树：`hs.ui.window({x,y,w,h})` 起步，链式调用布局容器（`vstack()`、`hstack()`、`zstack()`）、内容（`text()`、`image()`、`button()`、`rectangle()`、`circle()`）及样式/交互（`fill()`、`frame()`、`font()`、`onClick()`、`onHover()`），容器以 `.end()` 收束、`.show()` 显示；没有向已有窗口追加元素的接口，改结构需重建并显示新树。显示后的变化只能通过 reactive 值完成——用 `HSString`/`hs.ui.string()`、`HSColor.hex()/rgb()/named()`、`HSImage` 创建后对其调用 `.set()`，界面自动更新，无需再碰窗口对象。reactive 值、窗口、驱动它的定时器都需保持可达，否则会失去更新能力或被 GC。
- 📦 **拆分配置文件**：`require(path)` 按 Node 方式加载模块，通过 `module.exports`/`exports` 返回任意内容（函数、常量、配置对象、`HSRect`/`HSColor` 等）。本地文件必须带 `./` 或 `../` 前缀，`require("foo.js")` 不会找到 `init.js` 旁边的文件；绝对路径和 `~/...` 可直接使用；`.js` 扩展名可省略；目录会查找 `index.js`；`.json` 自动解析为对象；模块按解析后路径缓存，重复 require 返回同一 `exports` 对象。每个被 require 的文件顶层代码运行在私有函数作用域中，`module.exports` 是唯一对外通道；`init.js` 是例外，运行在真正全局作用域，因此被 require 的文件能读取 `init.js` 的顶层声明，反之不行，被 require 的文件之间也互不可见。
- 📚 **延伸资料**：完整 API Reference 覆盖所有模块与类型及参数示例；另有 Spoons 指南（安装/分享打包自动化）、TypeScript 指南，以及面向 Hammerspoon 1 用户的迁移指南，说明哪些能力迁移、哪些形态改变、哪些尚无 v2 等价物。

### [代码降临节 2026](https://adventofcode.com/)

提供的正文主要是 ASCII 字符画、分隔数字和符号组合，未包含可识别的文章叙述、产品发布、版本信息或技术机制，因此无法整理成常规的简体中文技术周刊摘要。

- ⚠️ **内容不可摘要**：正文由 ASCII 字符画和分隔数字组成，未出现明确的技术主题、产品名、版本号、功能说明或事件信息。
- 🔍 **需补充原文**：若要生成技术周刊摘要，请提供实际文章正文或可读文本内容。

### [Next.js 16.5 | Next.js](https://nextjs.org/blog/next-16-5)

Next.js 16.5 正式发布，重点提升 Turbopack 构建性能，新增跨部署远程缓存复用、构建期 Bundle 报告、默认磁盘缓存清理、Request Insights、按链接导航预取和 CI 自动升级，并实验性支持 Go Route Handler 与图像优化安全模式。

- 🚀 **版本发布**：Next.js 16.5 已发布，可通过编码代理运行 `npx next@canary upgrade --agent=latest` 或手动 `npm install next@latest` 升级；本次更新覆盖构建性能、缓存、分析、预取和 CI 升级工作流。
- ⚡ **Turbopack 构建提速**：在 30 核 60 GB 机器上编译 Vercel dashboard，冷启动编译约快 4.2 倍（183s 到 44s），热缓存约快 2.7 倍（12.0s 到 4.4s）；完整生产构建冷缓存约快 2.0 倍（325s 到 159s），热缓存约快 1.3 倍（134s 到 107s）。峰值内存冷缓存减少 38%、热缓存减少 28%，磁盘缓存小 14%；其他五个 Vercel 应用峰值内存降 6%-27%，磁盘缓存最多降 23%。
- 🔄 **跨部署缓存**：`'use cache: remote'` 函数在代码和依赖未变时可复用上一部署的缓存条目；Turbopack 根据函数本身、依赖代码和读取的环境值生成缓存键。条目仍会过期和重新验证；若传递依赖或环境值变化则停止复用，遇到 `process.env[variable]`、`parseConfig(process.env)` 等动态环境访问时回退到部署专属键。
- 📦 **构建期 Bundle 报告**：新增 `next build --analyze`，可在正常生产构建的编译阶段生成 Bundle 报告，避免二次编译，并确保报告中的 JavaScript、CSS 和 source map 与生产部署一致；此前可用 `next analyze --output` 写入 `.next/diagnostics/analyze`。
- ⚙️ **磁盘缓存清理**：Turbopack 的垃圾回收器在 16.5 默认启用，清理长时间开发会话中未使用的编译工作；缓存随应用规模增长，而不是随改动次数增长，以保持重建速度。
- 🔍 **Request Insights**：新增开发期 Request Insights，在 `next.config.ts` 设置 `experimental.requestInsights: true` 后，`next dev` 在内存保留最近 500 个请求；可在 Next.js DevTools 查看编译、模块加载、数据获取和渲染耗时。配合 `next-performance` skill 可让编码代理复现慢请求并读取时间线，浏览器慢启动或导航则用 `next-bundle-optimizer` 检查路由 JavaScript。
- 🎯 **按链接导航预取**：`<Link prefetch="navigation">` 可让单个链接预取目标页所有可缓存内容，包括原本会被 `await navigation()` 推迟的内容；例如“Next unread”按钮进入视口后即预取完整邮件线程，点击时内容已就绪。
- 🔧 **CI 自动升级**：`next upgrade --ci` 会创建 GitHub Actions 工作流，询问仅检查安全公告还是每个稳定版本，以及使用 Codex 或 Claude Code 和相应凭据，并帮助将凭据存为仓库 secrets；合并后每天检查新版本，命中策略时由编码代理升级应用并打开 PR 供审查。
- 🧪 **Go Route Handlers**：实验性原生 Route Handler 支持从 Go 开始：在 App Router 中添加 `route.go`，Turbopack 将其编译为原生可执行文件并在对应路由提供服务，其余应用仍可用 TypeScript。需 Go 1.24+，启用 `experimental.goRoutes`；示例 `GET /api/hello` 会在编辑后自动重新编译。
- 🛡️ **图像优化安全模式**：实验性 `experimental.imgOptSafeMode` 为 `next/image` 提供新的优化实现，结合内存安全图像解码器、进程隔离和 Linux `seccomp` 沙箱降低处理不可信图像的风险；若部署平台（如 Vercel）自带图像优化服务，该选项在生产环境可能被忽略。

### [Next.js 中的原生语言 | Next.js](https://nextjs.org/blog/native-languages-in-nextjs)

Next.js 16.5 开始实验性支持在应用内使用原生语言，首先引入 App Router 的 `route.go`，并将 `next start` 服务器分阶段改写为 Go；这使特定后端负载可在同一 Next.js 应用中用编译型语言实现，同时保留 React、TypeScript 和 Node.js 的核心地位，并继续围绕开源 Next.js、自托管与 Adapters API 构建可移植部署。

- 🚀 **实验性引入**：Next.js 16.5 通过 `route.go` 和 Go 版 `next start` 首阶段，开始实验性支持原生语言后端；目标是让高性能或 CPU 密集型路由无需另建服务、独立构建管线和部署拓扑。
- 🧭 **为何选 Go**：Go 编译快以保持 `next dev` 迭代，`net/http` 标准库稳定且无需额外 Web 框架，静态链接二进制契合 `next start` 与 `output: 'standalone'`，跨编译和低内存网络栈适合应用路由及生产服务器。
- 🧩 **路由约定**：启用 `experimental.goRoutes` 后可在 `app/` 任意位置添加 `route.go`，用 Go 标准库 `net/http` 声明 GET、POST、PUT、PATCH、DELETE、HEAD、OPTIONS 等顶层函数；HEAD 回退到 GET，OPTIONS 自动生成 Allow，未匹配方法返回 405。
- ⚙️ **Go 包能力**：`route.go` 可用 `r.PathValue("id")` 或 `ParamValues(r, "slug")` 读取动态段，用 `http.Flusher` 流式响应，并用 `r.Context().Done()` 检测客户端断开；每个路由目录作为普通 Go 包编译，支持同目录 `.go` 文件、模块导入和 `go:embed`，还可声明 `const MaxDuration = 30` 供 Turbopack 静态解析。
- ⚡ **编译机制**：`next dev` 使用本地 Go 1.24 或更新版本逐路由编译，Turbopack 跟踪路由文件、同目录文件、本地包、模块元数据和嵌入资源，仅重编译改动路由并复用缓存；`next build` 将所有 `route.go` 目录编译为一个共享 Go 可执行文件，`next start` 无需 Go 运行时，未使用 Go 路由的应用也无需安装 Go。
- 📊 **CPU 基准**：在生产负载的 200 次请求基准中，累计活跃 CPU 时间从 `route.ts` 的 23.412s 降至 `route.go` 的 4.546s，减少 81%，超过 5 倍改善。
- 🔄 **Go 版服务器**：Go 版 `next start` 首阶段直接调用 `route.go`，拥有公共端口和路由表，将匹配的 Go 请求直接交给 Go，React 渲染及 TS/JS 路由仍转发 Node.js；用 `--experimental-new-server` 试用。基准中吞吐从 5,956 提升到 25,818 req/s（4.3 倍），p99 延迟降低 59%，每请求 CPU 降低 37%。
- 🏢 **自托管与适配器**：`route.go` 与 Go 版 `next start` 支持 `next start` 和 `output: 'standalone'`，standalone 构建会复制编译后的 Go 可执行文件并保留权限，生产环境无需 Go 工具链；基于 16.2 稳定 Adapter API，正设计原生运行时支持，但原生运行时适配器契约尚未确定，将在 `route.go` 稳定前定稿。
- 🛠️ **启用方式**：在 `next.config.ts` 设置 `experimental.goRoutes: true`，安装 Go 1.24 或更新版本到 PATH，添加如 `app/api/hello/route.go` 后运行 `next dev` 即可试用。
- ⚠️ **当前限制**：`route.go` 始终动态执行，不支持 ISR、`generateStaticParams` 或 `output: 'export'`；必须使用 Turbopack，Webpack 不支持；`next dev` 与 `next build` 要求 PATH 中有 Go 1.24+；构建时 CGO 禁用并按构建主机 OS 和架构编译；React 渲染、Server Actions 和 TS/JS 路由仍运行在 Node.js；Go 版服务器首阶段只直接调用 `route.go`，其余 Node.js 请求仍多一次代理跳转，优先保证与现有 `next start` 行为一致。
- 🔮 **后续计划**：后续计划加深框架内原生集成，从 Go 扩展到 Rust 等更多原生语言，继续用 Go 重写 `next start` 以接管路由、静态资源、ISR 和缓存，并最终确定 Adapters API 的原生运行时契约。

### [HTMHell 2026 降临节日历 - HTMHell](https://www.htmhell.dev/adventcalendar/)

HTMHell Advent Calendar 2026 回归，将发布 24 篇围绕 HTML 安全、无障碍、用户体验和性能的文章；目前已公布前 3 篇主题，分别涉及 `en-GB` 与 `en_GB`、Canvas 元素的无障碍回退 HTML，以及表单提交时的 IME 组合输入问题，其余篇目仍以 ??? 占位。Marco Hengstenberg 协助审阅全部文章，页面也提供 2021 至 2025 年往期日历入口。

- 🗓️ **日历回归**：2026 年日历共 24 篇文章，延续自 2022 年以来的年度 HTMHell Advent Calendar，内容覆盖安全、无障碍、UX 和性能。
- 📝 **已公布篇目**：前 3 篇为 Terence Eden 的 HTML esoterica - en-GB vs en_GB、Rhiana Heppenstall 的 Accessible Fallback HTML for Canvas Elements，以及 mehm8128 的 The struggle with the IME composition issue during form submit events；其余 21 篇尚未公布。
- 🔍 **主题关注点**：已公布文章分别讨论语言或地区标识的写法差异、Canvas 的无障碍回退 HTML，以及表单提交事件中的 IME 组合输入问题。
- 🏢 **审阅支持**：Marco Hengstenberg 协助审阅了全部文章。
- 🔗 **往期入口**：可查看 2025、2024、2023、2022 和 2021 年 HTMHell Advent Calendar；其中 2021 年为首个非官方日历，仅链接其他站点的既有文章。
