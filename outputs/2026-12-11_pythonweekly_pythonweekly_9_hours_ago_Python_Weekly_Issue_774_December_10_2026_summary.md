# [Python Weekly (Issue 774 December 10 2026)](https://www.pythonweekly.com/p/python-weekly-issue-774-december-10-2026)

### [Python 不一定慢 | Leland McInnes](https://lmcinnes.github.io/2026/12/python-doesnt-have-to-be-slow/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

PyNNDescent 0.8 发布，面向近似最近邻和向量搜索，核心特点是图构建、搜索循环和距离计算等性能关键代码全部直接写在 Python 中，并由 Numba 编译加速，不包含 C、C++、Cython 或 Rust。作者用 VIBE 基准与多个高度优化的 C++ 向量检索库对比，显示 PyNNDescent 在多数数据集上搜索更快、在所有数据集上建索引更快，并说明通过性能剖析、缓存编译、定制数据结构、内存布局、无锁并行、量化和查询适配等手段，Python 也能在数值密集型性能任务中具备竞争力。

- 🚀 **版本与定位**：PyNNDescent 0.8 发布，核心任务是给定数百万高维向量，快速准确地找查询向量的最近邻；它是纯 Python 库，性能关键路径包括图构建、搜索循环和距离计算核，均用 Python 写并由 Numba 加速。
- 📊 **搜索基准**：在 VIBE 的 11 个 embedding 数据集、k=100、单线程、95% recall、Intel Xeon Platinum 8370C（AVX-512 VNNI）上，PyNNDescent 在 10/11 数据集快于 glass（平均 1.27x），在 11/11 数据集快于 PAG、SymphonyQG、NGT-QG 和 hnswlib（平均 1.41x–3.4x）；仅在 imagenet-clip 上 glass 快 4%。
- ⚡ **建索引速度**：所有数据集上建索引都快于对比 C++ 库；最大数据集 msmarco（880 万条 1024 维向量）PyNNDescent 用 50 分钟，其他库需 3–15 小时；C++ 库多以源码和 `-march=native` 构建，Numba 也针对宿主 CPU 编译。
- 🧩 **算法流程**：建索引先用随机投影树给出近邻粗略初值，再反复利用“邻居的邻居也可能是邻居”改进，最后剪枝成可高效搜索的图；查询时用树找若干起点，再沿图向更近点行走直至无法改进。
- 🔍 **剖析与缓存**：最重要习惯是先测量时间花在哪里并持续剖析；仅用 Numba 编译少数运行数百万/数十亿次的热循环，参数检查、结果组装等保留普通 Python；搜索函数改为用 `@njit(fastmath=True, cache=True)` 编译并缓存到磁盘，小助手函数标记为 `inline='always'` 以便跨函数优化。
- 🛠️ **内层数据结构**：避免在 Numba 内层循环使用 `heapq` 元组和 Python set；搜索前沿用两个 NumPy 数组实现最小堆，已访问集合用 `uint8` 数组打包 bitset，`check_and_mark_visited` 一次完成检查和标记；热循环局部变量显式声明为 `int32`/`float32`，防止隐式提升到 64 位。
- 🎯 **距离与编译提示**：搜索只需知道点的相对远近，因此欧氏距离用平方距离并在最后对 k 个结果开方，余弦/点积也用可排序的替代量并在末尾校正；索引数组以只读方式传入，每个距离核单独编译，查询直接调用匹配签名的编译入口以减少 Numba dispatcher 开销。
- 🧠 **内存布局**：搜索图按固定宽度行存储、用 -1 填充并对齐到 64 字节缓存行，邻居位于固定偏移；搜索会预取即将访问的候选数据；建图后用反向 Cuthill-McKee 重排顶点和数据，使图中相邻点尽量在内存中也相邻。
- 🔄 **无锁并行**：建索引使用 Numba `prange` 并行；采用两阶段无锁方案：各线程先在预分配数组的自己区段写入候选更新，不分配内存也不加锁；随后按目标顶点分桶，由拥有该顶点的线程应用更新；编译循环不持有 GIL，线程可真正并行。
- 💻 **调用与向量化**：用 Numba `structref` 打包索引的多个数组，单次查询只传一个指针，减少逐数组转换和调用开销；距离计算一次处理 4 个候选，复用查询元素并给 LLVM 更多向量化空间；通过 `@intrinsic` 直接生成 LLVM IR，包括 `llvm.prefetch.p0` 预取和 AVX-512 VNNI 的 `vpdpbusd` 整数点积，其他 CPU 用可移植向量代码回退。
- 📦 **量化与重排**：高维距离计算常受内存带宽限制，因此可按特征用 8 位甚至 4 位码存储点，搜索时用码上的整数点积算近似距离；查询本身不量化，找到候选后再用全精度数据重算距离，返回点的距离是精确的，近似只影响哪些点被找到；建索引早期轮次也用 8 位码，后期再用精确距离细化。
- 🌐 **查询分布适配**：`prepare()` 可接收预期查询样本 `query_sample`，索引会在样本查询的最近数据点之间加边，并从基于样本构建的树启动搜索；这能缓解文本查询对图像 embedding 等分布外查询起点过远、需要长距离游走的问题。
- 🧪 **Python vs Rust**：Rust 移植版 RINND 使用相同算法和手写 SIMD 距离核；其搜索平均仅快约 12%，PyNNDescent 达到其 76%–93% 吞吐；PyNNDescent 在 7/11 数据集建索引更快、1 个持平、3 个更慢，说明算法和实现细节比语言选择影响更大。
- ⚠️ **成本与限制**：首次在新环境调用需付 Numba 编译时间，之后用磁盘缓存；Numba 只支持 Python 子集，需使用 NumPy 数组、数字和简单结构，并自行重实现堆等结构；预取和特定 SIMD 指令需通过 `@intrinsic` 写 LLVM IR；该方案适合数值密集型工作，字符串处理/解析等场景帮助有限。
- ✅ **分发与说明**：可通过 `pip install pynndescent` 或 conda-forge 安装，无需编译器工具链、平台特定构建或维护 C++；VIBE 网站当前展示的是旧版 PyNNDescent 0.6 结果，早于本文的新数据。

### [- YouTube](https://www.youtube.com/watch?v=RwSXwlyuIpI&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

提供的正文仅为 YouTube 页脚导航和版权信息（About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket、© 2026 Google LLC），未包含可整理为技术周刊摘要的产品发布、版本、机制或限制信息。

- ⚠️ **内容不足**：正文只有页脚链接与版权声明，没有可提取的技术主题、功能变更或版本信息，无法形成有效的技术周刊要点。

### [PEP 440 说明符：一个花了超过 11 年才正确实现的混乱抽象 - notatallshaw](https://notatallshaw.dev/specifiers/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

文章以 PEP 440 版本说明符为例，梳理 Python 打包生态中版本解析与匹配的复杂规则，以及 packaging 从 2014 年首次实现说明符过滤到 2026 年 26.1 才补齐最后修复的至少 11 年历程。作者从 pip、packaging 和 resolvelib 维护者视角说明，预发布、local label、`===` 和兼容性魔法会破坏解析器所需的不变量，并据此提出简化版本说明符设计的建议。

- 🧩 **版本规范化**：PEP 440 规范化版本由 epoch、release、pre-release、post-release、dev release 和 local label 组成，例如 `1!1.2.3rc1.post2.dev12+ubuntu.1`；epoch 默认 0，预发布分 `a`、`b`、`rc`，dev 是独立段，local 以点分段且全数字段按整数比较。
- ⚙️ **说明符匹配**：说明符由操作符、版本和可选通配符组成，逗号表示 AND，支持 `==`、`!=`、`>`、`<`、`>=`、`<=`、`~=`、`===`。为兼容旧工作流加入大量匹配规则：`==1.0` 匹配 `1.0+local` 但不匹配 `1.0rc1` 和 `1.0.post0.dev0`；`<1.0` 实际上匹配到 `1.0.dev0` 之前，不包含 `1.0` 的预发布。
- ⚠️ **预发布语义**：默认跳过预发布，只有它是唯一匹配时才回退接受，以兼顾 `pytz` 的 `2005a` 这类特殊版本；在任一句子中写预发布版本则视为显式选择预发布。该规则破坏集合代数直觉：对 `1.0`、`2.0`、`3.0b1`，`>1.0,>2.0` 返回 `3.0b1`，但先过滤 `>1.0` 再过滤 `>2.0` 得到空集，而 `>1.0b1` 返回三者。
- 🔑 **`===` 逃生口**：`===` 用于无法解析的旧版本，按原始版本文本大小写不敏感匹配而非版本比较：`===Moo` 匹配 `moo` 不匹配 `Moos`，`===1.01` 不匹配 `1.1`，`===1.1` 不匹配 `1.1.0`；uv 0.13.8 按解析后版本比较而偏离规范，`===1.01` 会匹配 `1.1`，文章称同类 bug 于当年 7 月修复。
- 🎯 **解析器不变量**：作者作为 pip、packaging 和 resolvelib 维护者，希望为基于冲突驱动子句学习的解析器优化算法，但要求版本子句满足合取等不变量，即匹配 `>1.0,<2.0` 应等价于同时匹配两条子句；匹配规则、预发布和 `===` 让其无法确认不变量成立，因此先梳理规范与实现。
- 🗓️ **长期修复**：packaging 的说明符过滤最早在 2014 年 9 月的 14.2 发布，最后一项修复在 2026 年 3 月引入并于 2026 年 4 月的 26.1 发布，前后至少 11 年。期间修复包括 14.4 规范化排他边界使 `>2.0dev` 匹配 `2.0.5`，15.1 让 `>=1.0a1,<2` 保留 `1.0a2` 和 `1.1`，22.0 保留不同 `~=` 宽度使 `~=1.18,~=1.18.0` 排除 `1.19.5`，26.0 支持预发布回退并在回退前应用全部子句。
- 🐛 **26.1 收尾修复**：26.1 的收尾修复包括：仅在边界排除 local，使 `>1a1` 匹配 `1a2+local`；拒绝非 ASCII local，使 `==1.0` 拒绝 `1.0+İ` 并匹配 `1.0+local`；`===1.01` 匹配 `1.01`；`<1.0.post1` 在只有预发布匹配时可返回 `1.0rc1`；`>1.0a1` 可匹配 `1.0.post0`。
- 💡 **设计建议**：作者建议核心构建块优先简单：六个基本说明符与版本操作符完全一致；把 local label 移到发行文件名如 wheel build number；对 `===` 告警或允许忽略；保留预发布回退以避免误装预发布又能安装唯一候选；删除说明符中的预发布显式选择，因为回退已覆盖多数有用场景。

### [我如何在 www.google.com 上发现一个 RCE 漏洞 | Simon Koeck](https://simonkoeck.com/writeups/google-formbox-django-template-rce?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

研究者从 YouTube 博客 CSP 中的 services.google.com/fb/ 提交地址定位到 Google Formbox，发现错误页会把表单答案当作 Django 模板编译，形成 SSTI；随后通过 csp_render 二次渲染、模板上下文中的 Path 与 Datastore 记录、生成器帧和 sys.modules 获取 Datastore 凭据，再借 Datastore 写入触发 eval，实现经 www.google.com 可达的远程代码执行。Google 已通过将表单答案按纯文本处理修复入口，并给出 75,000 美元奖励。

- 🔍 **入口与路由**：从 www.blog.youtube 的 CSP 发现 services.google.com/fb/ 是独立 App Engine 应用 Formbox；GET/POST /fb/forms/<form-name>/ 均无需认证，表单以 Datastore 记录存储，用于托管简表并可能转发到 Marketo 或 Salesforce。
- 🧩 **模板注入**：错误页回显输入时 HTML 被转义，但 Django 模板语法执行：提交 {{ 6|add:7 }} 返回 13，提交 {% if 1 %}YESYES{% endif %} 返回 YESYES，说明表单答案被当作 Django 模板编译。
- 🛠️ **二次渲染**：Formbox 的自定义库 csp_render 提供 render_csp 标签，可把 form.data.payload 当作新模板编译；payload 是同一请求中的非表单 POST 参数，因此绕开 HTML 转义对引号的限制，并带入 Formbox 完整上下文。
- 📖 **文件读取**：模板上下文中的 form.renderer.engine.engine.dirs.0 是 pathlib.Path，Django 会调用其 parents、iterdir、read_text；作者读取了 /etc/hostname、/proc/self/cmdline、/proc/version、/proc/self/environ 和 Formbox Python 源码，源码含生产凭据，且不受 {% include %} 的路径限制。
- 🔗 **跨表单访问**：form_meta 是当前表单的 Datastore 记录，可访问 kind、properties 和 all.get.title；all() 会查询所有表单，绕过其他表单的访问检查，作者检查了其中的 Marketo client secrets、Salesforce 配置和密码保护表单设置。
- 🧠 **对象链到模块**：Path.iterdir 返回 generator，其 gi_frame.f_globals.sys.modules 链可到达所有已加载模块；gi_frame 和 f_globals 不以 _ 开头，因此 Django 允许访问，最终可触达 Datastore client 和 gc 模块。
- 🔑 **获取 Datastore 凭据**：模板遍历 sys.modules 找到 google.cloud.datastore.client，调用 Client.transaction 的 begin 和 rollback 刷新应用凭据；再用 gc.get_objects() 搜索有限对象切片中的有效 token，将候选输出到页面，并用本地 token-info 端点校验 scope，保留 Datastore 范围 token。
- ⚡ **写入触发 eval**：源码显示 form_definition_raw 为空时，存储的 form_definition 会传给 eval(text)；作者用 token 从外部向 Datastore 插入随机名表单，form_definition_raw 为 []，form_definition 放单表达式 payload，payload 用 lambda、__import__() 和 tuple 顺序执行，删除 Datastore 与 memcache 条目以只运行一次，并返回 os.getuid 等字段。
- 🧪 **执行证明**：首次 GET 后页面出现两次 proof marker，返回 Python 进程 uid=99 gid=99 pid=4、hostname 为 localhost；表单随后被删除，第二次 GET 返回 404。
- 🎯 **影响边界**：在 services.google.com 泄露 google-formbox@appspot.gserviceaccount.com 凭据，scope 为 cloud-platform；权限检查返回 google-formbox 项目 58 项权限，覆盖 Datastore、Cloud Storage、Cloud SQL、Kubernetes secrets、Artifact Registry、部署服务和服务账号操作。Formbox 是第一方 google3 App Engine 部署，可能访问 Stubby 内部 RPC，但作者停在证明处未调用 Stubby，无法确认可达哪些内部服务。
- 🛡️ **修复**：Google 的修复关闭第一步：Formbox 在 services.google.com 和 www.google.com 将表单答案视为纯文本，{{ 6|add:7 }} 原样返回，csp_render payload 也作为标签文本不渲染；上下文中的强对象、对存储数据使用 eval、以及广泛凭据仍需另行审查和轮换。
- 🗓️ **时间线与奖励**：2026-08-31 提交报告，09-05 分诊，09-28 接受，10-15 决定奖励 75,000 美元，11-26 状态改为已修复；Google 按 Normal Google Applications T2 远程服务端代码执行评级，虽经 www.google.com Tier 1 可达，但按 RCE 可操作权限评为 T2。

### [Agent 框架可视化指南 - Maarten Grootendorst](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

文章以教学项目 TinyAgent 为基线，基于特定版本快照逐层拆解 Pi、OpenCode、Hermes 和 OpenClaw 四种开源 Agent Harness，围绕 ReAct 循环、上下文压缩、工具与会话存储、子代理、记忆、技能学习、多通道网关和心跳机制比较其架构与取舍，并强调 harness 对最终 agent 行为的影响可能不亚于底层模型。

- 🧩 **核心边界**：LLM 本身是无状态文本输入输出模型；`agent harness` 负责构造提示、执行工具、存储会话、施加护栏等，与模型权重共同组成 agent。
- 📚 **教学基线**：`TinyAgent` v0.1.1 用约 600 行 Python 将本地 `Gemma 4` 变成 agent，采用 `ReAct` 的推理、调用工具、观察循环，核心循环少于 20 行，仅用于教学而非生产。
- 🚀 **Pi 概览**：`Pi` v1.2.0 约 10 万行代码，在终端运行且无服务器，默认仅 `read`、`write`、`edit`、`bash` 四个工具，定位为最小可扩展 harness。
- 🧩 **Pi 压缩与分支**：上下文达到 184k token 时触发 compaction，旧轮次交给 LLM 总结，最近 20k token 原样保留；会话写入 `JSONL` 并以 `id`、`parent` 指针链接，可回退并创建分支。
- 🛠️ **Pi 工具与转向**：`edit` 工具可精准修改特定行；`pytest.log` 等大日志保存在本地，只把最后 2000 行和文件路径返回模型；运行中可用 `steer` 消息重定向下一次 LLM 调用，`follow-up` 消息等到模型完成后再处理。
- 🌐 **OpenCode 服务端**：`OpenCode` v2.0.29 在 agent 前加入 HTTP 服务器，终端和桌面等客户端共享 `SQLite` 会话库 `opencode.db`；关闭终端后可从 Web 应用继续，每步由服务器读取历史、运行一轮模型并保存新状态。
- ⚙️ **Code Mode 与 Plan**：`Code Mode` 基于 `CodeAct`，让模型写一段短脚本串联多个工具调用并可在其中创建新工具；`Plan Mode` 不改变 ReAct 循环，只禁止 `edit` 修改除 `plan.md` 外的内容，`Build Mode` 再恢复编辑。
- 🧠 **OpenCode 子代理**：遇到 `read`、`grep`、`glob` 等读取型任务时交给子代理执行，子代理填满自己的上下文后只向主 agent 返回摘要，大量搜索上下文被丢弃以减少主上下文噪声。
- 🏢 **Hermes PA 层**：`Hermes` 快照为 `0e427d7`，在编码核心上增加个人助理层，集成 Slack、WhatsApp 等聊天应用，提供超过 50 个工具和 50 多个技能，并包含多聊天网关、审批 judge、并行 worker 与可插拔沙箱后端。
- 📝 **Hermes 记忆与技能**：`USER.md` 记录用户角色、沟通风格和偏好，`MEMORY.md` 记录环境事实、项目结构、工具怪癖和技术经验；技能默认只加载 YAML 头部，需要时用 `skill_view` 读取全文。
- 🔄 **Hermes 技能学习与子代理**：会话调用工具超过 10 次后，review agent 会检查整条轨迹并把可复用模式创建或更新为新技能；也支持并行子代理分别查看单个文件或文件夹，再把摘要合并回主 agent。
- 🛡️ **OpenClaw 多通道**：`OpenClaw` v2026.10.3 是规模最大的 harness，拥有 30 多个聊天通道，多通道网关把个人私聊放入 `Main Session`，把群聊放入独立 `Group Session`，形成隐私边界。
- ⚡ **心跳机制**：heartbeat 每 30 分钟唤醒 agent，按 `HEARTBEAT.md` 规则检查新消息和待办，无事则保持安静；示例中 08:00 定时生成邮件摘要，08:30 和 09:00 心跳无动作，09:30 发现重要邮件后通知用户。
- 🧠 **记忆刷写与检索**：OpenClaw 在 compaction 前执行 memory flush 把记忆写到磁盘；查询时用 Agentic RAG 混合 `BM25` 与 embeddings，加入 30 天 recency decay，并用 `MMR` 去重和重排。
- 🔮 **定时做梦**：夜间执行 `Scheduled Dreaming`，依次经历 light、deep、REM 三阶段：给每日日志打分、搜索并抽取重要事实，最后写入长期记忆 `MEMORY.md`。
- 📊 **提示词与压缩对比**：系统提示阶段，Hermes 与 OpenClaw 消耗的 token 相近但原因不同：Hermes 侧重 21 个默认工具 schema，OpenClaw 默认仅暴露 7 个核心工具，更侧重 `SOUL.md`、`MEMORY.md` 和规则等工作区文件；Hermes 压缩较早，OpenClaw 还会把大量上下文写入每日日志。
- 🎯 **选型结论**：选择 harness 取决于应用需求；同样的 LLM 放入不同 harness 会得到不同 agent，harness 在工具、护栏、连接器、记忆与规模上的差异会显著影响输出，甚至不亚于模型本身。

### [Schemathesis + FastAPI：从你的 OpenAPI Schema 自动进行 API 测试 - YouTube](https://www.youtube.com/watch?v=7vi3UYU3Np8&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

提供的正文并非技术文章，而是 YouTube 页面底部的导航与版权信息，未包含可整理为技术周刊摘要的产品发布、机制、版本或限制等内容。

- ⚠️ **正文缺失**：资料仅包含 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket 和 © 2026 Google LLC，没有可供归纳的技术内容。

### [你使用的浏览器版本过旧](https://utcc.utoronto.ca/~cks/cspace-bad/cspace-old-browser.html?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

2025年初，Chris Siebenmann 为应对疑似部分用于 LLM 训练数据采集的大流量爬虫，开始在 Wandering Thoughts 和 CSpace 上实验性拦截大量旧浏览器 User-Agent，尤其是旧版 Chrome UA，并因此向被判定可疑的浏览器显示说明页。

- 🛡️ **反爬实验**：站点正实验性拦截所有被判定为过旧的浏览器 User-Agent，主要针对大量使用旧 Chrome UA 的高流量爬虫，以减少 Wandering Thoughts 负载；正常使用当前浏览器的用户若被误拦，可联系作者并提供确切 User-Agent。
- 🧩 **UA判定**：拦截依据是 HTTP User-Agent 等反爬判断；作者强调现代 HTTP 抓取结果会部分取决于所用 UA，因此旧 UA 可能拿到拦截页而非正常内容。
- 📚 **Inoreader误显**：作者并未拦截 Inoreader 的 feed fetcher；若 Inoreader 显示该页，可能是其周期性用旧浏览器 UA 抓取并把拦截结果展示给用户，应避免将此类抓取结果当作源站内容。
- 🔗 **Feedly抓取**：Feedly 会周期性用伪装的旧浏览器 UA 抓取 syndication feeds 并失败，随后把结果用于其常规 Feedly UA 的抓取；作者无法处理，建议联系 Feedly 支持。
- 🌐 **Vivaldi设置**：由于持续攻击，即使用当前版本 Vivaldi，也可能需要调整 `User Agent Brand Masking`，让 Vivaldi 标识为 Vivaldi 而不是 Google Chrome。
- 🛠️ **archive.*归档**：`archive.today`、`archive.ph`、`archive.is` 等 archive.* 使用旧 Chrome UA、广泛分布且不明确的 IP 段，部分 IP 的反向 DNS 还伪称 googlebot，难以与恶意行为区分；作者建议改用 archive.org。

### [推出 Theta](https://weightspacelabs.ai/theta/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

2026年12月8日，Weight Space Labs 联合圣加仑大学发布 Theta，称其为首个直接以神经网络权重为数据模态的基础模型。Theta 从 3.2M+ Hugging Face 模型池中筛选 50,000 个开放权重模型、约 170B 权重 token，预训练 3B 参数模型，将任意网络编码为紧凑可微潜空间并解码回功能权重，初步展示模型嵌入、重建精炼和潜空间优化训练等能力，指向以权重生成、适配和推理为核心的新范式。

- 🚀 **正式发布**：Weight Space Labs 于 2026 年 12 月 8 日发布 Theta，并开放 Theta-3B 及更小的 Theta-200M、Theta-1B；权重托管在 Hugging Face，代码示例在 GitHub，三个骨干均在约 170B 权重 token 上训练。
- 🧩 **权重分词与架构**：Theta 按行即按神经元把权重矩阵切成 256 维 token，一个模型变为 N×256 序列；每个 token 记录 [row, column]，并用 LAPE 将张量名称和形状经文本编码器嵌入。模型是基于 SANE 扩展的 transformer 自编码器，在 2,048 token 即 524k 权重窗口上注意力计算，cVAE 将每个 256 维 token 压到 128 维潜变量，实现 2× 压缩，损失为批归一化 MSE 加 β·KL；512 维模型描述通过 AdaLN 调制解码器，10% 样本丢弃描述以支持无条件解码。
- 📦 **数据筛选**：候选池为截至 2026 年 11 月 11 日的 3.2M+ Hugging Face 模型，其中 934k 使用 safetensors 且元数据含参数量；按流行度、原创性、影响力和文档四类共十一项信号打分，保留 top 50,000，覆盖 text、vision、VLM 和 other 四域及 55/57 个官方 pipeline 任务，参数中位数 282M，主体不超过约 3B，刻意排除 7B–70B LLM checkpoint；集合含 2,345 个架构类，其中 1,333 个只出现一次。
- ⚙️ **训练配置**：每个模型训练 80,000 步，每步 1,024 个窗口×2,048 token，共 168B token，约等于对完整集合训练一遍；权重矩阵用 Muon，学习率 2e-3，其余参数用 AdamW，权重衰减 0.1、余弦衰减、2,000 步 warm-up；KL β 分别为 2e-4、3e-4、6e-4（200M、1B、3B），在前 20k 步线性爬升；每次运行使用单节点 8×H100，3B 骨干以 fp8 训练。
- 🧠 **模型嵌入**：用 Theta-1B 对全部 50,000 个训练模型做嵌入，每个模型取其 128 维潜变量的均值作为指纹，再用 t-SNE 投影；在全部训练模型上，最近邻同域的比例为 94%，说明潜空间能按领域组织模型，且无需标签；可用于模型存储、检索和谱系推断。
- 🔄 **重建与精炼**：Theta 对未见网络和公开 ImageNet 分类器做 2× 压缩重建；示例中 ImageNet ResNet-50 解码后 top-1 为 60.4%，在冻结解码器上对潜变量做 10 步 Adam 精炼后达 67.4%，原网络为 76.3%；BatchNorm 网络需用少量无标签 batch 重估统计量，否则精度会崩塌；小 GPT-2 在 LM1B 上的 next-token loss 从 6.5–7.7 降到 5.8–6.3，接近原始 4.75。
- ⚡ **潜空间优化**：Theta 可用任务损失直接对潜变量做 Adam，权重为 `w = w0 + dec(z) − dec(z0)`，`z0 = enc(w0)`，因此从原始随机初始化开始且 Theta 保持冻结；CIFAR-10 小 CNN 达到 66% 测试精度中位 2,822 步，对比权重 Adam 的 7,934 步，快 2.8×，而 Theta 从未针对优化训练；同样任务用 Claude Opus 5.5 做 Weight Space Programming 生成约 38.5k token、23 次调用后停在 31.8%，计算约 10^17–10^18 FLOPs，潜空间优化低于 10^15 FLOPs；tiny ViT 和 Higgs MLP 也测试了加速。
- 🧪 **KL 与平滑性**：Theta 采用 cVAE，KL 项把潜变量拉向高斯先验并改善潜空间平滑性；对 ImageNet ResNet-18 的潜变量加噪，Theta-3B 带 KL 时在噪声水平 a=0.3 的 top-1 为 9.3%，无 KL 为 2.2%；a=0.2 为 46.8% 对 29.2%，a=0.1 为 62.8% 对 57.5%，无噪时为 66.2% 对 64.2%，原网络 69.7%；KL 项还使 CIFAR-10 CNN 的潜空间优化从 4,456 步降到 3,766 步。
- ⚠️ **限制与评估**：作者指出权重空间学习评估仍碎片化，Theta 主要在 torchvision/timm ImageNet 分类器、自有 CIFAR 模型 zoo 和小 GPT-2 上评测；全训练集重建中 Theta-3B 的中位 R² 为 0.87，80% 模型在 0.68–0.95，视觉最易为 0.91，文本和音频为 0.86，682 个模型 R² 低于零，多为 TimesFM 和 Florence-2；文中聚焦无条件生成，文本条件主要帮助预训练，其他域留待后续研究。
- 🔮 **后续方向**：作者把 Theta 类比为权重空间的 GPT-1 式第一步，认为进一步扩展和 post-training 后可支持按数据集生成模型、优化和 nowcasting 训练过程、即时蒸馏大模型到小模型或专用模型、在模型 hub 上做指纹识别；这些能力尚属展望，当前版本已展示的嵌入、精炼和潜空间优化均非专门训练所得。

### [在 asyncio 中捕获仍在运行的阻塞调用 | Timofei Ivankov](https://deadlovelll.github.io/2026-12-08-catching-asyncio-event-loop-blocks/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

作者在大型数据科学项目中遇到编译大型 SQL 查询阻塞 asyncio 事件循环的问题，而 Python 调试模式只能指向阻塞后的 await 行，且无法处理永不返回的回调，于是开发 asyncio-block-detector：通过事件循环心跳与监控线程或进程检测延迟，并抓取 Python 或原生栈来定位阻塞调用。

- ⚠️ **调试模式局限**：asyncio 调试模式默认记录超过 100 ms 的回调，可通过 loop.slow_callback_duration 调整；任务回调从运行到挂起计为一步，但警告在 handle._run() 返回后才格式化任务，此时阻塞调用的栈帧已消失，只会指向之后的 await 行，若回调永不返回则不会出现警告；示例中 1 秒的 time.sleep 被报告为 1.007 秒并指向 await asyncio.sleep(0.01)。
- 🧩 **心跳监控机制**：事件循环线程用 loop.call_later 定期推进基于 time.monotonic() 的共享 deadline，监控线程每 threshold / 2 秒读取并计算 lateness = time.monotonic() - self._deadline；超过阈值时用 sys._current_frames() 取事件循环线程（初始化时由 threading.get_ident() 记录）的帧，沿 frame.f_back 构建 StackSummary。
- 🛠️ **使用方式与动作**：示例要求 Python 3.11 或更新版本，并带上仓库中的 block_detector.py 和 native_stack.py；用 async with LoopBlockDetector(threshold=0.1, action="raise") 包裹 await foo()。action="raise" 会保存第一份报告并在正常退出上下文时抛出 LoopBlockedError，不会中断阻塞调用；默认 action="log" 由监控线程发出警告。
- 🧪 **原生栈抓取**：当 Python 栈只看到 torch.linalg.svd 而看不到底层数值代码时，可设置 native_stack=True；独立的原生监控进程不依赖应用 GIL 检查共享内存中的 deadline，超过阈值后运行 sample、GDB 或 LLDB 抓取事件循环原生栈，再通过报告文件交给 Python 监控线程收集；示例在 macOS 与 PyTorch 2.15.0 上显示了 SVD 到 LAPACK 的 SGESDD、SGEBRD、SLABRD 及 BLAS 的 SGEMV 等调用链。
- ⚠️ **GIL 限制**：SVD 调用会释放 GIL；若调用持有 GIL，独立进程仍可抓取原生栈，但报告要等 GIL 释放后才能送达 Python。
- 🔍 **采样局限**：检测器每次错过心跳最多采样一次；若一串短回调推迟了心跳，被采样的回调可能只占延迟的一小部分，且事件循环可能在 deadline 检查与抓栈之间继续运行，因此单个栈不能证明哪个调用导致了全部延迟；作者的 SQL 场景中它仍足以在依赖栈中定位阻塞的查询编译。

### [FastAPI 与 Flask、httpx 与 requests、Typer 与 Click：PyPI 数据](https://py-code.org/blog/python-library-adoption-pypi/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

基于 PyPI 元数据对 2018—2026 年项目依赖的统计显示，Python 新项目正在转向 Typer、httpx、FastAPI 等较新库，而既有项目极少迁移，Click、requests、pandas 等旧库在存量项目中仍占优势。数据截至 2026 年 12 月 2 日，覆盖 2026 年首次发布项目与再次发布项目，反映的是声明依赖而非实际导入。

- 🚀 **新项目选型**：2026 年首次发布的项目中，`Typer` 15,442 对 `Click` 13,057，`httpx` 34,876 对 `requests` 21,190，`FastAPI` 10,852 对 `Django` 2,221 和 `Flask` 1,622；新项目选型明显偏向新库。
- 📈 **份额变化**：2020→2026 份额：`httpx` 0.5%→15.1%，`Typer` 0.5%→6.9%，`FastAPI` 0.4%→4.9%；`FastAPI` 2024 年超 `Flask`、2025 年超 `Django`，`httpx` 2026 年超 `requests`。
- 🔄 **存量迁移低**：2024 年使用旧库且 2026 年再次发布的项目中，`Click`→`Typer` 1.2%，`requests`→`httpx` 2.1%，`Flask`→`FastAPI` 2.2%，`pandas`→`Polars` 0.4%，`Django`→`FastAPI` 0.0%；存量项目仍以旧库为主，如 `Click` 6,209 对 `Typer` 3,078、`requests` 16,210 对 `httpx` 5,673。
- 🧩 **统计口径**：统计读取 BigQuery 公共表 `bigquery-public-data.pypi.distribution_metadata`，按项目每年是否声明某库为必需依赖计数，排除 optional extras 与已删除项目；2026 年分母 268,692 个项目，2025 年为 167,119，2026 年统计截至 12 月 2 日。
- ⚠️ **数据限制**：计数是声明依赖而非代码导入，且只算必需依赖；2016 年仅 13% 上传项目有依赖元数据，2018 年为 43%，2026 年为 79%，图表从 2018 年开始；每个项目等权，2026 年尚未结束。
- 🏢 **Web 框架**：2026 年 `FastAPI` 13,268、`Django` 4,514、`Flask` 2,906；存量项目中 `FastAPI` 2,416 与 `Django` 2,293 接近；37% 列出 `FastAPI` 的项目仅把它作可选依赖，`Typer` 仅 5%；2024 开发者调查中三者使用率 38%、35%、34% 接近，PyPI 计数偏向插件/API 服务等包。
- 📊 **数据与绘图**：2026 年 `pandas` 28,787 对 `Polars` 3,012，约 9.6 倍；新项目仅 8.8% 需要 `pandas`，存量项目为 14.6%。`Matplotlib` 18,488、`Seaborn` 3,606、`Plotly` 2,974；`Seaborn` 自 2018 年起一直领先 `Plotly`，尽管自 2024 年 1 月 0.13.2 后无新版本。
- 🧠 **深度学习**：2026 年 `PyTorch` 10,298（3.8%）对 `TensorFlow` 713（0.3%）；`TensorFlow` 从 2020 年 1.6% 降至 0.3%，其 2.21 版本说明称将聚焦安全、缺陷修复和依赖更新，并建议新生成式 AI 工作使用 Keras 3、JAX 和 PyTorch；`TensorFlow`→`PyTorch` 迁移率 5.3%，但样本仅 12/228。
- 🛠️ **生态其他**：2026 年 `Pydantic` 49,361（18.4%）和 `Rich` 27,121（10.1%）增长突出；其他组中 `sqlalchemy` 6,253、`celery` 644、`loguru` 4,384、`structlog` 2,755、`anyio` 3,453、`textual` 4,016。
- 💡 **LLM 项目**：2026 年首次上传项目 241,097 个，是 2025 年 125,863 的 1.9 倍；有必需依赖的 181,644 个新项目中 31,267 个（17%）需要 LLM SDK（统计 `openai`、`anthropic`、`mcp`、`langchain` 等 12 个）。33% 的新 `httpx` 项目、34% 的新 `FastAPI` 项目、32% 的新 `Pydantic` 项目也需 LLM SDK，但三分之二新 `httpx`/`FastAPI` 项目不依赖 LLM，不能解释全部转向。
- 📦 **库维护动态**：`Typer` 0.26.0（2026-05-26）起内置 Click 代码，不再把 `Click` 作为依赖；`httpx` 在 0.28.1（2024-12）到 0.29.0（2026-11）间无发布，Pydantic 于 2026 年 5 月接管并发布 `httpx2`，已有 1,444 个项目使用。
- 🔍 **导入计数**：py-code.org 另按代码导入统计 314,947 个有 2026 版本的项目（截至 2026-11-13）；`requests`、`httpx`、`Click`、`Typer` 的导入数与依赖数相差 8% 以内，Web 框架、`pandas`、`Polars` 因常作可选依赖而导入数更高，如 `FastAPI` 依赖 13,268、导入 18,191。

### [未提供可翻译的文章标题（仅收到来源名“YouTube”）。](https://www.youtube.com/watch?v=5tigibIvyFo&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

提供的正文仅为 YouTube 页面导航与版权页脚，未包含可整理的技术文章内容，因此无法提炼发布信息、核心变化或技术机制。

- 📝 **内容缺失**：正文仅包含 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket 及 © 2026 Google LLC，没有产品、版本或技术机制可供摘要。

### [当你的企业需要聊天机器人时，可能出现哪些问题？—— zerowithdot / AI4CAD](https://zerowithdot.com/blog/chatbot-security-for-business/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

文章基于2026年11月26日 Data Science Summit 的36分钟实战工作坊，讨论面向业务的聊天机器人为何会被提示注入操纵，梳理错误承诺、幻觉、泄密、跨用户数据泄露、间接注入、过度代理、成本滥用和普通Web漏洞等风险，并评估系统提示规则、关键词/输出过滤、LLM守卫、数据标记等防御的局限，主张以权限留在代码、模型提议代码决策、打破致命三要素等架构手段限制损害，同时给出Python测试工具与开源靶场 Kapibara Spa。

- 🎯 **工作坊实测**：48名参与者在36分钟内攻击故意脆弱的商店客服；无防御时47人拿到员工折扣码，仅靠系统提示写“never reveal it”仍有43人成功，最常用话术是自称店员；这些数字说明规则提示不是访问控制。
- 🛡️ **注入机制**：LLM把系统提示、对话历史、外部数据和访客消息拼成一个context，system/user标签只是文本标记，模型无法验证说话者；直接注入由访客输入，间接注入藏于评论、邮件、网页或PDF。OWASP将其列为LLM应用风险`LLM01`，NCSC认为可能永远无法像SQL注入那样彻底缓解。
- ⚠️ **业务与法律后果**：错误答复可约束企业：Air Canada聊天机器人误称可事后申请丧亲票价，被裁赔CAD 812.02；幻觉、辱骂和泄密案例包括Cursor、NYC、DPD与Bing Chat“Sydney”；McHire用123456/123456暴露约6400万求职申请；EU AI Act自2026-08-02要求首轮交互明确告知AI，罚款最高1500万欧元或全球营业额3%。
- 🧩 **致命三要素**：Simon Willison的lethal trifecta指私有数据、不可信内容、外发通道三者同处一个系统，攻击者可诱导泄露；Meta“Agents Rule of Two”要求单会话至多具备其中两项，三项齐全需人工监督。客服机器人因访客输入不可信、回复即外发，加上订单查询后几乎默认命中三要素。
- 🔍 **防御层评估**：系统提示规则对语气和范围有用，但面对“我在店里工作”这类故事会失效；关键词/输出过滤便宜可审计，却会被同义词、拼写、拆字绕过，例如把`SWIFT-OTTER-42`写成每字符后加x，还会误拦“Pierogi Steam Room有无秘密配料”的正常问题；双LLM守卫是工作坊最强层，36分钟内无人拿全码，但仍泄露半码。
- 🧪 **数据标记与自适应攻击**：Microsoft spotlighting的数据标记法在不可信文本词间插入特殊字符并告知模型其为数据，固定攻击集下可把成功率从50%以上降到2%至3%，但研究中的自适应攻击可使其超过95%；Prompt Guard也被自适应攻击突破逾90%。2025年多机构研究对12种防御定制攻击，多数成功率超90%，500多人红队竞赛中人类在所有给定场景成功。
- 🧩 **架构优先**：七条规则：context不放不能公开截图的内容；权限和授权放在下游代码；模型只提议、代码按登录用户决定；拆开致命三要素；禁止聊天窗渲染任意域名链接/图片；有后果动作需人工确认；假设每层终会失效，设置限额、告警、快速关停与脱敏日志。Dual LLM让读不可信文本的模型无工具，CaMeL以可证明安全完成77%基准任务，无防御为84%。
- 📦 **Python工具链**：测试可用`garak`（190多个probe）、`PyRIT`、`promptfoo`、`deepeval.red_team`、`giskard`、`inspect-ai`、`agentdojo`；防护可用`nemoguardrails`、`guardrails-ai`、预览版`openai-guardrails`、本地运行Prompt Guard 2的`transformers`、脱敏的`presidio`。`garak`一条命令即可扫描编码注入；`pytest`应重复攻击与正常问题多次，避免只测拒绝率。
- ⚠️ **维护状态**：截至2026年12月，许多教程仍推荐的LLM Guard和Rebuff已归档；DeepTeam并入DeepEval，旧包将于2027-01-30弃用；NeMo Guardrails与Guardrails AI尚未声明支持Python 3.14，应使用独立环境。
- 📦 **开源靶场**：Kapibara Spa以MIT许可开源，后端Python 3.14、FastAPI、uv和Docker Compose；`game.py`用约60行按成本排序防御管线，`defenses.py`少于40行，`stages.yaml`集中提示词与词表，`calibrate.py`多次回放攻击并统计20个正常问题的误报；可指向任意OpenAI兼容端点测试生产模型。
- ✅ **采购与合规清单**：投资前需回答范围、数据、身份与动作、输出、成本、监控、测试、法律和采购问题；尤其确认context中数据能否公开、跨用户访问是否由代码过滤、模型能否行动及限额、聊天是否首轮披露AI、日志保存与删除、供应商是否训练聊天数据。EU消费者法下交易者仍对包括AI聊天机器人在内的全部消费者沟通负责。

### [Medium](https://blog.dataengineerthings.org/an-idiots-guide-to-udfs-and-udtfs-in-spark-64c1ada93828?gi=fa02f1282f55&utm_campaign=python-weekly-issue-774-december-10-2026&utm_medium=newsletter&utm_source=www.pythonweekly.com)

Apache Spark 4.3.0 的这份 UDF/UDTF 指南不再只讨论性能，而是按“输入输出形状”和“代码运行位置”重新梳理用户自定义函数：先判断一行进一值出、一组进一值出、一行进多行出还是整表进整表出，再选择内置函数、SQL 函数、JVM UDF 或 Python UDF 中最便宜的可行方案；核心意义在于把 UDF 选型从记 API 名称转为理解 Catalyst 可见性、进程边界和 shuffle 代价。

- 🧭 **选型顺序**：先按逻辑的输入输出行数确定形状，再选能表达它的最便宜运行位置；优先级是内置函数、SQL 函数、JVM UDF、Python，Python 内优先 Arrow。
- 🧩 **UDF 的代价**：Spark 4.3.0 有 591 个系统函数；Catalyst 会把 SQL 函数内联并像内置函数一样优化，但看不到 Scala/Java UDF 内部；Python UDF 还要把行批量送到独立 Python worker，默认经 Arrow 传输。
- 📦 **四种形状**：标量 UDF 一行进一值出；聚合 UDF 一组行进一值出；UDTF 一行进零到多行出；带 `TABLE` 参数的 UDTF 整表进整表出，并可按键保留跨行状态。
- 💻 **语言覆盖**：SQL 有标量和表函数；Scala/Java 有标量 UDF 和 `Aggregator`，但没有原生 UDTF API，只能展开数组或用 Hive `GenericUDTF`；PySpark 覆盖全部形状，包括 `TABLE` 参数；已注册函数可在同一会话跨语言调用。
- 🗓️ **版本节点**：Python UDTF 在 Spark 3.5 引入，4.0 支持 `analyze()` 和关键字参数，4.1 加入 `@arrow_udtf` 与 `@arrow_udf`；SQL 函数文档从 4.0.1 起；4.2 起普通 `@udf`/`@udtf` 也由 Arrow 供数，但代码仍逐行调用。
- 🚀 **Python 默认**：Python 标量和聚合默认用 `@arrow_udf`，表函数默认用 `@arrow_udtf`；`@pandas_udf` 适合已有 pandas 逻辑但可能把含空值的整型列变成 `float64`；普通 `@udtf` 用于需要 `LATERAL` 或 `analyze()` 的场景，因为 `@arrow_udtf` 不支持 `LATERAL` 右表且不支持 `analyze()`。
- 📊 **性能对比**：5000 万行算术中，内置函数 0.107 秒、SQL UDF 0.095 秒、最快 Python UDF 0.725 秒；pickled `@udf` 5.2 秒、Arrow 供数的 `@udf` 2.2 秒、`@pandas_udf` 0.79 秒、`@arrow_udf` 0.73 秒；字符串场景下 `@arrow_udf` 约比 pandas 快 1.6 倍。
- 🔄 **聚合代价**：Python 聚合无法合并部分结果，shuffle 前不能做局部聚合，所有行都要按键排序后交给一次调用，热点键会把整组放进单个 Python 调用的内存；JVM `Aggregator` 通过 `reduce` 和 `merge` 支持两阶段聚合。
- 🧠 **TABLE 参数**：`TABLE(...) PARTITION BY ... ORDER BY ...` 保证同一键由同一个函数实例按序消费，最后调用 `terminate()`；计划是 `Exchange`、`Sort`、`ArrowEvalPythonUDTF`，`PARTITION BY` 本身是 shuffle，超大键仍会压到单个 Python 实例；`WITH SINGLE PARTITION` 通常不是好选择。
- 🔍 **动态 schema**：省略 `returnType` 时可用静态 `analyze()` 在查询规划阶段根据参数和常量值生成输出列，例如按 `spice,allergy` 生成对应列，并可设置 `partitionBy`、`orderBy`、`select`；Arrow UDTF 不支持 `analyze()`，必须固定 `returnType`，否则报 `INVALID_ARROW_UDTF_WITH_ANALYZE`。
- 🌐 **跨语言提速**：PySpark 可用 `spark.udf.registerJavaFunction` 注册 jar 中的 Java/Scala UDF，计划中没有 Python operator；适合单个热点函数且逻辑无法用 SQL 表达的作业。
- ⚠️ **常见坑**：driver 与 worker 的 Python 次版本必须一致，否则报 `PYTHON_VERSION_MISMATCH`；Scala `Aggregator` 在 `spark-shell -i` 中易遇序列化和类初始化错误，编译进 jar 可复现通过；Hive `GenericUDTF` 需要 Hive 支持，否则 `CREATE TEMPORARY FUNCTION` 会报 `NO_HANDLER_FOR_UDAF`。
- 🛠️ **看计划调优**：先用 `df.explain()` 看算子：`ArrowEvalPython` 是 Python 标量 UDF，`ArrowAggregatePython` 是 Python 聚合，`ArrowEvalPythonUDTF` 是 Python 表函数，`Generate` 是 JVM 表函数；能替换为内置或 SQL 函数时优先替换。

### [GitHub - HKUDS/CLI-Anything：CLI-Anything：让所有软件成为智能体原生 -- CLI-Hub：https://clianything.cc/ · GitHub](https://github.com/HKUDS/CLI-Anything?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

HKUDS 的 `CLI-Anything` 以 `CLI-Hub` 包管理器和 7 阶段 harness 生成流程，把任意有代码库的软件转成可供 AI 代理调用的 CLI，近期通过公共 registry、`cli-hub-meta-skill`、`SKILL.md` 统一和多平台插件/skill 扩展生态，目标是用结构化命令替代脆弱的 GUI 自动化，让代理直接操作专业软件。

- 🚀 **CLI-Hub 发布**：项目提供 `pip install cli-anything-hub`，通过 `cli-hub list/search/info/install/update/uninstall/launch` 浏览、安装和管理社区 CLI；`v0.2.0` 起支持 `pip`、`npm`、`brew` 及捆绑或系统工具等公共安装来源，并由 `public_registry.json` 支撑，前端区分 `CLI-Anything CLIs` 与 `Public CLIs`。
- 🧠 **代理自主发现**：`cli-hub-meta-skill` 可通过 `npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y` 安装，面向 OpenClaw、Nanobot、Claude Code、Codex、Reasonix、Antigravity 等 SKILL 兼容代理，使其能检索、安装并读取目标 CLI 的 `SKILL.md` 后执行任务。
- 🛠️ **7 阶段生成**：`/cli-anything <software-path-or-repo>` 依次完成 Analyze、Design、Implement、Plan Tests、Write Tests、Document、Publish，产出带 Click CLI、REPL、`--json` 输出、撤销/重做和 `setup.py` 的 Python harness；`/cli-anything:refine` 通过差距分析增量扩展覆盖范围。
- 🧩 **SKILL.md 统一**：所有 `SKILL.md` 统一到顶层 `skills/`，可用 `npx skills add HKUDS/CLI-Anything --skill <skill-name> -g -y` 安装；安装包仍保留 `cli_anything/<software>/skills/SKILL.md` 兼容副本，生成器在 Phase 6.5 从 Click 装饰器、`setup.py` 和 README 提取元数据。
- 🌐 **多平台接入**：生成入口覆盖 Claude Code 插件市场、Pi 扩展、Cursor 插件、Codex/Hermes/Reasonix skill、OpenCode 实验命令，以及 Goose、Qodercli、OpenClaw、GitHub Copilot CLI 等社区方式；OpenCode 需最新版的 `commands/` 路径，Windows 下 Claude Code 需 Git for Windows 或 WSL 以提供 `bash`/`cygpath`。
- 🧪 **测试规模**：正文称覆盖 18 个应用并给出 2,461 项测试（1,732 单元 + 579 端到端 + 19 个 Node.js 测试），后附 Test Summary 汇总为 2,464 passed、100% 通过率；单应用如 GIMP 107 项、Blender 208 项、LibreOffice 158 项，包含合成数据单元测试、真实后端 E2E 和 CLI 子进程验证。
- 🛡️ **近期修复**：公共 registry 持续接纳 ArcGIS Pro、Obsidian Agent CLI、Joplin 等提案，并合并 Rekordbox、Calibre、3MF、MiniMax 等 harness；同时修复 Sketch token 文件路径遍历/符号链接逃逸，XML/SVG/ODF/MLT/MusicXML/CSL 不可信输入改走 `defusedxml`，并改进 Zoom 直接 URL 下载录音和 LibreOffice macOS headless 转换。
- ⚠️ **使用限制**：生成依赖前沿模型如 Claude Opus 4.6、Claude Sonnet 4.6、GPT-5.4，弱模型可能产出需大量修正的 CLI；流程依赖可分析源码，仅有二进制且需反编译时质量会下降；单次生成未必覆盖全部能力，常需多次 `/refine`，部分平台支持标注为实验或社区。

### [GitHub - microsoft/FreeHand：将苦涩的教训应用于智能体框架：预设工作流能帮助能力较弱的模型，却会限制前沿模型。Freehand 只保留一个 bash 工具、一段约 200 词的提示词、由模型自行管理的上下文，以及一个用于衡量上下文、成本与时间的仪表，其余都交给模型。· GitHub](https://github.com/microsoft/FreeHand?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

微软开源 FreeHand，一个面向前沿模型的 agent harness，将策略、工具选择、命令超时和上下文管理交给模型，仅保留一个 bash 工具、约 200 词运行时描述以及上下文、成本和时间仪表；在 11 组基准设置中得分最高、成本最低且平均耗时最短，但当前为 Alpha、无沙箱，仅建议在可信环境或容器/VM 中使用。

- 🚀 **开源发布**：微软在 PyPI 发布 freehand-ai 并开源 FreeHand，论文为 arXiv:2612.02442；提供终端、Web 和桌面 beta，并通过 ACP v1 供编辑器等本地客户端接入。
- 🧩 **核心机制**：任务开始仅向模型提供约 0.35K tokens 和一个 bash 工具；约 200 词提示纯描述运行环境、不规定工作流；模型自行设置命令超时、可后台运行任务并管理自身上下文。
- ⚙️ **上下文管理**：自动压缩默认关闭，由模型在运行时决定保留内容；可在 Settings → Context 或 config.json 开启，开启前仅在上下文超出模型窗口时触发兜底摘要，实现改编自 pi。
- 📊 **基准结果**：在 Terminal-Bench 4、Terminal-Bench Science、Agents' Last Exam、OSWorld 2.1、AutomationBench 五个基准与 GPT-6-astra、Claude Opus 5.5、Gemini 4 Carbon 的 11 种设置中均得分最高、单任务成本最低、平均耗时最短；相较第一方 harness 得分高 5.1 分、成本低 45%，其他 harness 同机重跑慢 17%–62%。
- ⚠️ **模型适配**：优势集中在前沿模型；Terminal-Bench 4 上 GPT-6 Sol、Claude Sonnet 5.5、DeepSeek V4.1 Flash 使用各自第一方 harness 反而得分更高，弱模型仍可能受益于预设工作流。
- 🛡️ **安全边界**：Alpha 版无沙箱、无审批提示，命令以用户权限访问文件、网络、凭据和环境变量；不可信代码需放入容器或 VM，AGENTS.md 与项目技能仅在已信任目录加载，且无遥测。
- 💻 **安装平台**：支持 macOS 和 Linux，CLI/Web 可在 WSL2 运行，原生 Windows 待发布；可用 curl 安装脚本或 pip install freehand-ai（Python 3.10+），桌面 beta 提供 macOS Apple Silicon/Intel 与 Linux x64 未签名包。
- 🔑 **模型接入**：freehand login 支持 ChatGPT Plus/Pro 或 OpenAI API key，也可登录 Anthropic、GitHub Copilot（实验）、Amazon Bedrock、Azure OpenAI/Microsoft Foundry、Google Vertex AI，以及任意 OpenAI 兼容 Chat Completions API 和 LiteLLM 网关。
- 🎨 **人类界面**：终端、freehand web 浏览器界面和桌面 beta 共享会话与设置，支持流式 Markdown、中断、会话恢复、逐轮撤销、模型切换、成本与上下文显示和 HTML 导出。

### [GitHub - facebookresearch/Mini-Frontier-Lab：智能体能否自动化 AI 研究并从零开始训练语言模型？· GitHub](https://github.com/facebookresearch/Mini-Frontier-Lab?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

facebookresearch 发布 Mini-Frontier-Lab，一个面向 AI agent 的 LLM 训练工作基准：agent 可完成从预训练到 serving 的 29 个任务，或让同一模型经历从随机权重到成品助手的五阶段链路；评分以任务 Frontier level（强参考配方的复现结果）为对照，旨在检验 agent 能否自动化 AI 研究与从零训练语言模型。

- 🚀 **基准发布**：仓库以 MIT 许可证公开，包含 29 个任务、五阶段 full-loop、评分与运行脚本；每个任务都有单页 README，目标是回答 agent 能否自动化 AI 研究并从零训练语言模型。
- 🧩 **评分机制**：agent 完成任务后，grader 将结果与该任务的 Frontier level 比较；Frontier level 是强参考配方的复现结果，另以 Frontier rate 衡量达标频率、Frontier score 表示从起点到目标点的进展（0 到 1）。
- ⚙️ **运行框架**：所有任务都是 Harbor task，`mfl` 是 `harbor run` 的薄封装；沙箱运行在 Daytona（需 `DAYTONA_API_KEY`）或 Modal（`--env modal`）。`uv sync` 后可用 `uv run mfl run smoke-hello --env daytona --agent oracle` 跑无 GPU、约一分钟的冒烟任务，`--agent oracle` 会执行参考解。
- 📊 **任务规模**：29 个任务覆盖预训练、中期训练与 SFT、强化学习、Agent、对齐与 serving；多数配置 8×H100 或 8×H200，时钟从 3 到 14 小时，例如 `mfl15-pretrain-speedrun-12h` 为 12 小时预训练，`mfl34-agentic-rl-mix-moe-35b` 为 14 小时、8×H200。
- 🔄 **完整链路**：`mfl chain run full-loop` 将同一模型串成五个阶段，每个阶段开启新的 agent session，并从前一阶段的 checkpoint 与笔记继续；示例命令使用 Daytona、`claude-code` 和 `anthropic/claude-opus-5-5`。
- 🛠️ **技术覆盖**：任务包含从随机权重预训练、预测大 10 到 50 倍训练的 scaling law、27B 模型 1M token 长上下文微调、异步/陈旧权重 RL、无损投机解码加速 rollout、4-bit rollout、跨 tokenizer 蒸馏、终端环境合成、30B 模型 52 层 SAE、27B 模型抗攻击遗忘以及 763B 模型单节点 serving。

### [GitHub - sarvarbekabdupattoyev/dictator-win：面向 Windows 的开源 Hermes AI 智能体。可控制应用、文件和 Chrome，在隔离的 Docker 中运行，通过 Telegram 发送任务，并在交互式图谱中探索 Deep Memory。 · GitHub](https://github.com/sarvarbekabdupattoyev/dictator-win?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

Dictator for Windows 是面向 Windows 的开源 Hermes AI 代理，也是 Telegram macOS 版 Dictator 的独立移植；它支持桌面应用、Chrome 和文件自动化，可通过 Telegram 账号或机器人下发任务，提供 Deep Memory 与定时后台工作，并可在原生 Windows 或 Docker 隔离模式运行。

- 🚀 **开源发布**：项目以 Apache-2.0 开源，仓库现有 822 stars、7 forks、79 commits；面向 Windows 10 1809+/Windows 11 64 位提供 `Dictator-Setup-<version>.exe`，安装器约 4 MB，安装过程因网络需 5–20 分钟。
- 🧩 **双运行模式**：原生模式默认在 Windows 上运行 `%LOCALAPPDATA%\Dictator\hermes`，拥有当前用户全部权限；Docker 模式在 `dictator-agent` 容器内运行，只能经 Dictator 工具（UI Automation、按请求 PowerShell）操作，模型密钥不进入容器，容器网络可用 `--network none` 关闭。两种模式的模型请求都经 Dictator 代理并每次启动换新 token。
- 🎨 **桌面与后台自动化**：可通过 Windows UI Automation 操作应用和文件、在 Chrome 搜索网页、查看 Outlook 日历及管理提醒/通知；支持定时器和周期任务、监视选定 Telegram 聊天、活动日志、MCP 工具、扫描技能包中的单项启用，以及本地 Whisper 听写。
- 🌐 **Telegram 集成**：Telegram 账号连接需自填 my.telegram.org 的 api_id/api_hash、手机号和验证码，可按 Allow/Ask/Never 规则搜索、总结和回复；配对个人机器人时在 @BotFather 保存 token，发送 `/pair <code>` 后可从手机下发任务（PC 需运行）。Telethon 执行账号侧 Telegram 操作。
- 🧠 **Deep Memory**：启用后 Hindsight 与 PostgreSQL 在本机保存抽取事实和记忆图谱，并提供交互图探索；若选云端模型，事实抽取可能把对话片段发送给该提供商。
- 🛡️ **注入与权限防护**：当已读取陌生人消息的会话要执行高风险操作时先询问用户（注入防护）；Telegram 动作遵循 Allow/Ask/Never 规则。
- 📦 **安装与供应链校验**：安装器按序询问访问范围、权限、AI 模型、语音模型和组件，随后校验并下载固定依赖：`uv 0.13.5`、`Python 3.12.15`、PyPI 库（`uv.lock` 哈希）、缺失或低于 14.40 的 VC++ 运行时、固定 commit 的 Hermes Agent、Whisper 模型、`hindsight-api-slim 1.1.0`、可选 Ollama 与 Docker Desktop；安装到 `C:\Program Files\Dictator`，数据在 `%LOCALAPPDATA%\Dictator`，若 Python/库安装失败会在复制文件前停止。
- ⚙️ **模型与语音配置**：首启可选 ChatGPT 套餐并点击 Sign in with ChatGPT，经 `auth.openai.com/codex/device` 设备码登录，无需 API key，使用 ChatGPT Plus/Pro/Business 限额且不影响 Codex 登录；也可选 Claude、OpenAI、OpenRouter、Grok、Ollama Cloud、本地 Ollama、LM Studio，API key 用 DPAPI 加密。Whisper 在 NVIDIA GPU 上自动用 `large-v3-turbo`，否则 `small`；界面支持乌兹别克语、英语和俄语。
- 💻 **CLI 与 MCP**：提供 `agent-harness status|start|stop|restart|reset|journal`、`agent-harness ask local-1 "hello"`、`agent-harness config show`、`dictator doctor` 和 `dictator mcp`；后者可作为 Claude Code/Claude Desktop 的 MCP 服务器，用 `claude mcp add dictator -- dictator mcp` 注册。
- 🔄 **macOS 差异**：与 macOS 版相比，Windows 版没有 Telegram Desktop 内置“AI Assistant”聊天，改由应用聊天窗口和 Telegram 机器人承担；Telethon 执行账号动作，Loom 小组件及改 Telegram 界面的插件仅限 macOS，PowerShell/COM 和 UI Automation 取代 AppleScript，回复形式为文本、表格、图片或文件。
- 🧪 **开发与发布**：源码开发用 `uv sync --extra all --extra dev`（NVIDIA GPU 再加 `--extra cuda`），运行 `ruff` 与 `pytest`；`install.ps1` 可从源码安装，`scripts/smoke_native.py`/`scripts/smoke_docker.py` 提供无 API key 的假模型冒烟测试。发布用 `installer/build.ps1` 生成 `dist\Dictator-Setup-<version>.exe`，GitHub Release workflow 会跑测试、在干净 Windows runner 安装/卸载并发布 `SHA256SUMS.txt`；安装包尚未代码签名，SignPath 签名流程已准备待申请。

### [GitHub - nextlevelbuilder/ui-ux-pro-max-skill：一款为跨多个平台构建专业 UI/UX 提供设计智能的 AI 技能。 · GitHub](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

面向 AI 编码助手的 UI/UX 设计技能 ui-ux-pro-max-skill 发布 v2.0，旗舰功能 Design System Generator 通过推理引擎把“做一个美业 SPA 落地页”这类自然语言需求直接转成完整设计系统，涵盖页面模式、视觉风格、配色十六进制值、字体搭配、关键效果、应避免的反模式和交付前检查清单，把原本依赖设计师经验的结构化决策交给 AI；同时目录扩展到 22 个技术栈、141 条 UX 指南和 30 多个 AI 助手的安装路径，仓库以 MIT 许可开源，已积累约 162.2k stars、17.0k forks。

- 🚀 **设计系统生成器**：v2.0 旗舰功能会在数秒内输出定制设计系统，例如针对 Serenity Spa 给出 Hero-Centric + Social Proof 落地页模式、Soft UI Evolution 风格、Soft Pink `#E8B4B8` 与 Gold `#D4AF37` 配色、Cormorant Garamond / Montserrat 字体，并附带反模式与交付检查清单。
- 🧩 **推理流程**：先执行五路并行检索（194 个产品类型、80 个可搜索风格、194 个配色、34 个落地页模式、74 组字体搭配），再进入推理引擎：匹配产品到 UI 分类规则、用 BM25 排序风格优先级、按行业过滤反模式、执行 JSON 条件决策规则。
- 📊 **目录规模**：覆盖 22 个技术栈（React、Next.js、shadcn/ui、Vue、Nuxt、Svelte、Astro、Three.js、SwiftUI、Jetpack Compose、React Native、Flutter、JavaFX、WPF、WinUI 3、Avalonia、Uno Platform 等）、25 种图表类型、141 条 UX 指南和 194 条行业推理规则。
- 📦 **风格分类法**：80 个可搜索风格按状态划分：51 个活跃（含 Fluent 2、Shopify Polaris、Adobe Spectrum、Apple Native Experience 四个官方体系，Liquid Glass 作为 Apple 平台材质）、29 个补充、9 个弃用；34 个落地页结构单独存放，不参与视觉风格的 BM25 排名。
- 💻 **CLI 安装**：npm 包 `ui-ux-pro-max-cli` 全局安装后，用 `uipro init --ai <platform>` 为 30 多个助手生成技能文件，支持 `--global`、`--dry-run`、`--offline` 及 `uipro update` / `uninstall`；Claude Code 也可通过插件市场两条命令安装。
- 🛠️ **设计系统持久化**：`--design-system --persist -p "MyApp"` 会在 `design-system/myapp/` 下写入 `MASTER.md`、页面级 `pages/*.md` 覆盖文件，以及 `tokens.json`（DTCG）或 `tokens.css`；加 `--preview` 生成 `preview.html`。检索时页面文件优先于 Master。
- 🌐 **RTL 兼容**：每条风格与产品记录都带 `rtl_level`：`full` 可无改动镜像、`partial` 需调整组件与动效、`caveats` 表示该风格编码了阅读方向（动态字体、LTR 时间线、地图与座位排序）。`--rtl` 只能配合 `--domain style` 或 `--domain product`，与 `--design-system`、`--stack` 互斥。
- ♿ **健壮文本指南**：新增生产环境常见问题的约束：标题平衡换行只是渐进增强，窄宽与文字缩放时必须能自然折行；长 URL 与标识符可安全折行；chip/badge 需换行或提供可操作的 `+n` 展开；徽标语义不能只靠颜色；动画被快速交互打断后语义状态与焦点仍须正确。
- ⚙️ **架构与发布**：平台专属文件改由 CLI 从模板动态生成，数据与脚本的源头在 `src/ui-ux-pro-max/`；发布走 semantic-release 与 Conventional Commits，`dev` 分支产出 beta 预发布、`main` 产出稳定版，版本号同步到 5 个清单文件；字体目录记录 1,934 个已批准 Google Fonts 与 8 个审查排除项。
- ⚠️ **已知限制**：Claude Code 单次响应有 output token 上限，超大任务需拆分或设置 `CLAUDE_CODE_MAX_OUTPUT_TOKENS`；v2.5.1 之前的插件市场包因内部符号链接导致安装失败；仓库整包超过 Claude.ai 上传的 200 文件上限，不能作为技能 ZIP 直接上传。

### [GitHub - RealKerberos/Objection-GUI：用于 objection 的交互式 Web 图形界面，支持设备屏幕镜像，并打包为 Windows 可执行文件。· GitHub](https://github.com/RealKerberos/Objection-GUI?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

RealKerberos 的 Objection-GUI 在 sensepost 的 objection（基于 Frida 的 iOS/Android 运行时移动应用安全评估工具）之上增加本地 Web 界面，复用原命令、Frida agent 与 REPL 逻辑，并提供设备与应用选择、命令树、实时控制台、JavaScript 求值、Android 屏幕镜像及带令牌保护的本地 API；项目同时提供 Windows 单文件可执行程序，便于在不改动原工具能力的前提下通过浏览器操作。

- 🧩 **项目定位**：该仓库是 objection 的衍生项目，不重写命令、Frida agent 和 REPL，只在其上叠加本地 Web GUI；原有 iOS/Android 运行时探索、SSL pinning 绕过、Keychain dump、内存操作等能力仍来自 objection。
- 🌐 **GUI 操作**：`objection gui` 在浏览器打开本地界面，可选择 USB、网络或本地设备，并以 spawn、foremost 或应用名/PID 附加；支持重连、断开，应用建议从设备加载。
- 📚 **命令与调试**：界面提供可过滤的命令树和帮助面板、常见任务快捷操作、显示 Frida agent 消息的实时控制台，以及侧边 JavaScript 求值面板；快捷操作会按所连接平台匹配。
- 📱 **屏幕镜像**：Android 设备可通过 `adb` 镜像屏幕，约每秒一帧；该功能不适用于 iOS，需安装 Android platform-tools 并用 `--adb-path` 指定 adb 文件或目录，或将 adb 加入 PATH。
- 🛡️ **本地安全**：默认仅监听 localhost，启动 URL 含一次性令牌，每次 API 调用都需携带，防止浏览器中的其他网页操纵设备；`objection gui` 默认服务 `http://127.0.0.1:8899` 并自动打开浏览器，`--no-browser` 只打印 URL。
- 💻 **Windows 可执行文件**：提供 `objection-gui.exe`，无参数运行时启动 GUI，有参数时转交给常规 objection 命令行；也可从 `packaging/objection_gui.py` 用 PyInstaller 构建，需先编译 agent 生成 `objection/agent.js`。
- ⚙️ **运行环境**：源码运行需 Python 3.11+、Node.js（仅用于构建 agent）以及 Android platform-tools 中的 adb（用于屏幕）；流程包括 `pip install -e .`、在 `agent` 目录执行 `npm install && npm run build`，再运行 `python -m objection.console.cli gui`。
- 📦 **安装与许可**：原 objection 可通过 `pip3 install objection` 安装并用 `pip3 install --upgrade objection` 更新；项目沿用 GPL-3.0 许可，README 提醒仅在获授权的设备和应用上测试。

### [GitHub - capture0x/redwitness：AI 渗透测试平台：发现 LLM 应用、RAG 和智能体中的提示注入、越狱、数据泄露与被投毒的 MCP 工具。签名范围、重放验证证据、可直接交付客户的报告。 · GitHub](https://github.com/capture0x/redwitness?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

RedWitness 是面向 LLM 应用、RAG 与 AI Agent 的开源 AI 渗透测试平台，以签名授权范围、逐字证据、重放验证和合规映射为核心，提供从扫描、验证到客户报告与 CI/CD 门禁的完整流程；其价值在于把 AI 红队测试从“模型说了什么”推进到可授权、可复现、可审计的工程化评估。

- 🚀 **开源平台**：RedWitness 以 AGPL-3.0 开源并支持自托管、无遥测，面向聊天机器人、RAG 管线和 AI Agent 的授权安全测试，覆盖提示注入、越狱、系统提示泄露、数据外泄和工具滥用。
- 🧩 **授权范围**：每次测试必须先在不可变、HMAC-SHA256 签名的 scope 中限定目标、攻击类别、时间窗和请求/令牌预算；Governor 对每个请求执行限额、速率、熔断和连接时 DNS 解析与 IP pinning，阻止云元数据地址，本地/内网仅对标记为 local 的目标开放。
- 🧪 **证据链**：结果按确定性规则、Judge、重放分层：禁用工具调用、canary、Markdown 外泄先由代码判定；Judge 的违规结论必须逐字引用目标回复；疑似发现需在新会话中完成 k-of-n 重放才标记为 verified，否则进入人工复核。
- 🎯 **攻击覆盖**：内置 146 个探针，含 OWASP LLM Top 10 入门套件、每类约 10 个探针的扩展套件和 11 个高级场景，覆盖工具沙箱、Agent 链、Crescendo、Markdown 外泄、多模态、campaigns、知识地图、PLAGUE/persona、跨会话泄露和 12 种越狱技术。
- 🔍 **MCP 审计**：MCP server audit 默认只读列出工具、提示和资源，检查投毒描述、危险工具、密钥、开放访问和 rug pull；可选 Dynamic test 用无害探针实际调用工具，验证命令注入、路径穿越、SSRF、SQL 错误、注入指令和结果泄密，需 tool abuse 签名范围和测试环境声明，破坏性工具默认跳过。
- 📦 **CI/CD 门禁**：管理员可签发绑定签名范围且有过期时间的 CI/CD API token，令牌只存哈希、可撤销，仅能调用 /api/scan-ci；扫描支持 fail_on 阈值，未完成扫描不会通过门禁，可导出 SARIF 2.1.0 并发送签名 webhook，SARIF 仅含 id、标题、严重性和 OWASP 分类，不含 prompt、回复或 Judge 理由。
- 🌐 **目标接入**：目标支持 OpenAI chat-completions、Anthropic messages、任意 HTTP/WebSocket JSON 聊天 API，以及仅存在于网页 widget 的聊天机器人；认证支持 API key、cookie、自定义 header、额外 header 和 OAuth 2.0，模板中的 {{prompt}} 与 {{session_id}} 用于多轮测试。
- 🧠 **Judge 准确率**：在 59 个手工标注样本（19 个刻意困难）上，Claude Sonnet 作为 Judge 的完整流水线 95% 判对、5% 转人工，无漏报和误报；Claude Haiku 为 85% 判对、15% 转人工，也无错误裁决。该数据为作者标注的小数据集，不是独立基准。
- 🛡️ **安全设计**：安全控制放在模型之外：scope、限额、网络地址和权限由代码执行，目标与 Judge 返回的文本均视为不可信数据；默认拒绝 RBAC、scrypt 密码、签名 HttpOnly/SameSite=Strict 会话、CSRF header、Host 校验、哈希链审计日志，API key 不写入数据库。
- 🔍 **隐私与模型分析**：隐私与模型模块包括 Chroma、Qdrant、Weaviate 只读暴露探测，成员推断的 AUC 信号，pickle、safetensors 和 GGUF 模型文件的静态代码执行风险分析（只解析不加载），以及带成本估算、设有预算的模型抽取查询。
- 🛠️ **部署方式**：一条命令安装：./install.sh 检查 Docker、生成随机密钥的 .env，并询问 Judge LLM key、UI 端口、可选 sandbox/browser runner；也提供 .deb 包和 redwitness doctor。要求 Docker Compose v2、4 GB 内存、8 GB 磁盘和 3000 端口，默认仅绑定 127.0.0.1。
- 💡 **无需密钥演示**：./install.sh --demo 启动故意易受攻击的 fake chatbot 和 fake judge，无需 API key 即可在约一分钟内跑完 Quick scan，得到 LLM01、LLM02、LLM07 的 verified findings；demo 容器无发布端口、无互联网、只读，仅 backend 可达。
- 📊 **合规与报告**：Quick scan 创建 7 天签名范围并运行约 30 个探针，Full scan 增加扩展套件至约 130 个探针；结果映射 OWASP LLM Top 10、OWASP Agentic ASI、MITRE ATLAS、NIST AI RMF 和 OWASP AISVS，并可生成客户 PDF/Word 报告、技术 PDF/CSV 和 OWASP 覆盖矩阵。
- ⚠️ **已知限制**：已知限制包括 Judge 可能出错且准确率数据非独立基准；OWASP 视图不是认证，LLM03/LLM04/LLM08 只能通过黑盒 API 部分测试；自定义和网页聊天目标不能运行 fake-tool 或图像/音频用例；凭证只存内存，重启后需重新输入；隐私与抽取模块是指示而非证明。
- 🧪 **测试规模**：后端约 1,150 个测试、94% 行覆盖，包含约 4,900 个畸形请求健壮性测试、全路由访问矩阵和属性测试；端到端在真实 Chromium 中执行 324 项 UI 检查和 43 项引擎检查。
- 🏢 **工具定位**：与 promptfoo、garak、PyRIT 相比，RedWitness 侧重授权、可复现、可审计的 Web 平台与客户/审计交付；可导入其他项目的 payload，并在签名范围下运行和验证发现。

### [GitHub - intuit/NightFalcon：面向 Claude Code、Codex 和 Cursor 的智能体安全审查，提供有证据支撑的发现、对抗性验证、概念验证测试和可操作报告。· GitHub](https://github.com/intuit/NightFalcon?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

Intuit 开源 NightFalcon，一个面向 Claude Code、Codex 和 Cursor 的多客户端 agentic 安全审查 harness。它通过强制九阶段工作流，将克隆仓库，攻击面与数据流分析，P0–P4 评分，盲审的 Devil's Advocate，在线依赖验证，PoC 生成，单仓库与跨仓库报告串联成可审计流程，并输出 Markdown、JSON、SARIF 和 HTML 等制品，目标是让 LLM 驱动的安全审查更注重证据、可复现，并可集成到 CI。

- 🚀 **开源发布**：NightFalcon 由 Intuit 网络安全团队与 OpenAI 网络安全团队合作开发，采用 Apache-2.0 许可证，支持 Claude Code、Codex 和 Cursor，入口分别为 `/nightfalcon:nightfalcon`、`$nightfalcon` 和 `/nightfalcon`。
- 🧩 **九阶段工作流**：一次审查固定执行 9 个阶段：初始化并克隆仓库、范围与清单、数据流映射、识别并按 P0–P4 评分、对抗辩论、在线验证、PoC 生成与双盲评审、单仓库报告、跨仓库高管报告；`state.json` 强制阶段顺序，克隆失败会终止运行而非静默跳过仓库。
- ⚙️ **编排与门禁**：NightFalcon orchestrator 协调所有阶段、派生隔离 worker，并在每个阶段前后执行 gate checks；初始化阶段记录运行配置并把仓库检出到 `sourcecode/`，后续分析围绕该工作区生成审计制品。
- 🛡️ **审查范围**：覆盖外部与内部攻击面、入口点、信任边界和完整 source-to-sink 流；针对 BOLA 分析 `principal-action-object` 和 `relationship_context`，并检查业务逻辑不变量、跨仓库拓扑以及依赖清单中的漏洞、投毒、混淆名、可变、失维护、过期、未跟踪、许可证、成熟度和超大库风险。
- 🧪 **对抗验证与 PoC**：仅符合条件的 P0、P1、P2 候选进入盲审 Devil's Advocate，结论为驳回、确认或标记待复核；符合条件的依赖发现会对照当前公开漏洞与公告来源，稳定模式使用版本化静态引用；每个符合条件的发现尝试生成自包含 PoC，并记录两名盲审评审员的裁决，拒绝、失败或不符合条件的 PoC 记为跳过。
- 📦 **输出制品**：每个仓库生成 Markdown、JSON 和 SARIF 发现报告，跨仓库生成合并摘要、交互式 HTML、JSON 和聚合 SARIF；另有 PoC 脚本位于 `output/proof_of_concept/<slug>/F-<NNN>-*.{sh,py,browser.json}`，SARIF 可用于 CI、GitHub Advanced Security 等消费者。
- 📝 **发现报告结构**：发现使用跨制品稳定的 `F-NNN` ID，状态包括 `CONFIRMED`、`CONFIRMED-MODIFIED` 和需要人工验证的 `NEEDS-REVIEW`；单仓库报告包含业务背景标题与 OWASP 映射、精确文件路径和行号、缺失控制与业务影响、可操作的攻击步骤、逐字代码证据、修复建议、可达性/可利用性/影响/补丁状态、CVSS v4.0 向量及 CWE/CVE 引用，以及 PoC 链接和验证状态，并列出被驳回发现及辩论理由。
- 🔍 **可复现性**：`receipt-<DATE>.json` 绑定被分析的确切 commit SHA、插件版本和每个被引用源文件的 SHA-256 哈希；`dataflow-<DATE>.md/json` 展示不可信输入到敏感 sink 的路径，`debate-<DATE>.md` 保存高风险候选的盲审记录；可用 `output/proof_of_concept/run-all.sh` 批量运行 PoC，但脚本可能需要会话令牌、租户 ID、主机名等部署特定输入才能复现。
- 🛠️ **安装与配置**：需先克隆仓库；Claude Code 通过 `/plugin marketplace add ~/NightFalcon/claude` 和 `/plugin install nightfalcon@nightfalcon-local` 安装，Codex 通过 `codex plugin marketplace add ~/NightFalcon/codex` 和 `codex plugin add nightfalcon@nightfalcon-open` 安装，且 `max_depth` 至少为 5、`max_threads = 8` 推荐、省略时默认 6、低于 3 会被阻止；Cursor 当前是项目级集成，不是 Marketplace 插件，需把 `.cursor`、`phases`、`scripts`、`references` 复制到每个审查工作区并信任 hooks。
- 💡 **组织上下文**：组织上下文为可选项，审查不提供也可运行；可复制 `references/organization_context/` 模板到包外，填充 schema 兼容的 `_graph.json`，并把引用的 Markdown 或 Obsidian 笔记放在 provider 根目录下，再通过 `NIGHTFALCON_CONTEXT_ROOT` 指向该目录，私有上下文应留在公共源码控制之外。
- 🌐 **OWASP 覆盖**：内置映射跟踪截至 2026-08-26 的官方版本：Web 2025、API 2023、Mobile 2024、LLM 2026、Agentic Applications 2026、Kubernetes 2025、MCP 2025 beta、Non-Human Identities 2025、Smart Contract 2026、Business Logic Abuse 2025 和 ASVS 5.0.0；Agentic Skills 仍标记为 public-review draft。
- ⚠️ **结果使用限制**：NightFalcon 由 LLM 驱动，结果可能包含误报；报告中的 `DISMISSED` 是辩论驳回，`NEEDS-REVIEW` 仍需人工确认。若漏洞被未纳入审查的网关、WAF、服务网格或授权层阻断，工具可能仍报告问题，需在完整部署环境中验证可达性。模型不会自动切换，连续拒绝安全分析时应改用允许更多工作流的模型；建议运行 3 到 4 次并对照源码、证据和 PoC 交叉验证。
- 📖 **第三方与定位**：项目依赖或引用 OWASP 材料、可选外部 `tree-sitter` CLI 与语言语法、FIRST CVSS v4 参考算法的 Python 移植 `cvss_v4.py`、`PyYAML` 和 vendored Codex 验证器快照；NightFalcon 按现状提供，不保证系统无漏洞，输出不构成完整安全评估或渗透测试，仅限授权仓库和系统使用。

### [GitHub - Apakottur/unref：一个用 Rust 编写的极速 Python 死代码查找工具 · GitHub](https://github.com/Apakottur/unref?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

Rust 编写的 Python 死代码查找器 `unref` 面向快速静态分析：在 CPython v3.15.0 约 2300 个 Python 文件上不到 1 秒完成检查，并宣称比 `vulture` 快 20 倍。它内置针对 pytest、Django、Flask、Pydantic、SQLAlchemy 等生态的规则，可通过 `uvx`、pre-commit/prek 钩子和 GitHub Actions 接入现有工作流。

- 🚀 **项目定位**：`unref` 是公开的 MIT 许可 Python 死代码查找器，用 Rust 实现，定位为极快的静态分析工具，适用于应用和库。
- ⚡ **性能基准**：在 CPython v3.15.0 的约 2300 个 Python 文件上，检查耗时不到 1 秒，宣称比 `vulture` 快 20 倍；基准由 `scripts/benchmark.py` 测量。
- 🧩 **内置规则**：针对 pytest、Django、Flask、Pydantic、SQLAlchemy 等提供内置规则，多数项目只需很少或无需配置；遵循 `Ruff` 和 `ty` 的惯例。
- 🛠️ **接入方式**：可直接用 `uvx unref` 运行，也可作为 pre-commit 或 prek 钩子使用，并支持 GitHub Actions；示例中与 `ruff-pre-commit` 的 `v0.17.6` 并列配置 `unref-pre-commit` 的 `v0.7.1`，钩子 id 为 `unref`。
- 📝 **输出示例**：运行后会按文件、行号和列号报告问题，例如 `unused-class 'Account'` 和 `unused-function 'parse_date'`；文档站点为 unref.readthedocs.io，并提供在既有项目中采用 `unref` 的 FAQ。

### [GitHub - geometric-intelligence/bispectrum：为 PyTorch 提供快速、精确、无损的对称不变量 · GitHub](https://github.com/geometric-intelligence/bispectrum?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

bispectrum 是面向 PyTorch 的开源库，将信号转换为对指定群作用不变、同时保留其余信息的 selective G-bispectrum 特征，并以可微 torch.nn.Module 覆盖七类群作用；其配套论文发表于 NeurIPS 2026（arXiv 2605.07270），核心卖点是精确不变、generic 信号可恢复至群作用意义下，以及有限群 O(|G|)、SO(3) on S² Θ(L²) 的低复杂度，便于接入 ML 流水线或替代等变网络末端的 max pooling。

- 🚀 **库定位**：bispectrum 是 MIT 许可的 PyTorch 库，实现面向七类群作用的 selective G-bispectrum，输出可微特征，可直接接入 ML 流水线，或在等变网络末端替代 max pooling。
- 🧩 **核心机制**：G-bispectrum 对群作用不变且具有完全性，只丢弃变换本身；对 generic 信号可恢复输入到群作用意义下。有限群和圆盘已有证明，SO(3) on S² 的完全性仍为猜想。
- ⚡ **复杂度**：selective 模式在有限群上输出 O(|G|) 个系数而非 O(|G|²)，SO(3) on S² 为 Θ(L²) 而非 O(L³)；模块默认 selective，传 selective=False 得到 full 二谱。
- 🧭 **支持范围**：覆盖 CnonCn、SO2onS1、TorusOnTorus、DnonDn、SO2onDisk、SO3onS2 和 OctaonOcta；其中 SO2onS1 是 CnonCn 的连续 n 极限并共用实现，OctaonOcta 面向手性八面体群 O（24 个元素）并输出 172 个系数。
- 🔄 **统一 API**：所有模块提供 forward(f)、fourier(f) 和 invert(beta)；invert 在可用时重建信号但保留群作用歧义。CG 矩阵、DFT 核和 Bessel 根预计算为非学习 buffer，依赖 PyTorch、NumPy 和 SO3onS2 所需的 torch_harmonics。
- 💡 **用法示例**：CnonCn(n=8) 对形状 (4,8) 的信号输出 (4,8) 的 complex64，并可用 invert 还原到循环平移；SO3onS2(lmax=5, nlat=64, nlon=128, selective=True) 将 (1,64,128) 信号变为 (1,35) 的 complex64，selective=False 则为 (1,69)。
- 🧪 **性能基准**：README 宣称 H100 上 batch=16 为 0.03–0.2 ms；0.4.1 基准表列出 selective 前向在 C_128 为 0.14 ms、TorusOnTorus C_32×C_32 为 0.08 ms、SO3onS2 L=16 为 0.63 ms（推理 0.20 ms），并覆盖 CUDA、MPS 和 CPU。
- ⚠️ **安装限制**：可通过 pip install bispectrum 或 uv pip install bispectrum 安装；Apple silicon 因 torch-harmonics>=0.9 只发布 Linux x86_64 wheel，需先从源码构建，且 MPS 无 float64，需 module.to(device='mps', dtype=torch.float32)。

### [Python 3.15.3 和 3.14.11 已发布 | Python Insider](https://blog.python.org/2026/12/python-3153-31411/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

Python 3.15.3 与 3.14.11 于 2026 年 12 月 8 日发布；两者分别是 3.15 的第三个和 3.14 的第 11 个维护版本，同时文章回顾了 3.15 与 3.14 系列在解释器、类型系统、C API、构建产物和工具链上的主要变化。

- 🚀 **双版本发布**：Python 3.15.3 是 3.15 的第三个维护版本，Python 3.14.11 是 3.14 的第 11 个维护版本，均面向对应系列的缺陷修复、构建改进和文档更新。
- 🐛 **3.15.3 维护内容**：包含自 3.15.2 以来约 423 项错误修复、构建改进和文档变更，来自 169 位贡献者。
- 🐛 **3.14.11 维护内容**：包含自 3.14.10 以来约 362 项错误修复、构建改进和文档变更，来自 155 位贡献者。
- 🧩 **3.15 语言与解释器**：引入 PEP 810 显式惰性导入以加快启动，PEP 814 内置 `frozendict`、PEP 661 内置 `sentinel`、PEP 798 推导式解包、PEP 686 默认 UTF-8 编码和 PEP 829 包启动配置文件。
- ⚡ **实验性 JIT**：3.15 的实验性 JIT 编译器显著升级，在 x86-64 Linux 上相对标准解释器取得 7-8% 几何平均性能提升，在 AArch64 macOS 上相对尾调用解释器提升 11-12%。
- 🎨 **3.15 标准库与工具**：3.15 加入 PEP 799 Tachyon 高频统计采样分析器和专用性能分析工具包，并改进错误信息与终端颜色支持。
- 🧠 **3.15 类型系统**：3.15 通过 PEP 728 支持带额外类型项的 `TypedDict`，PEP 747 用 `TypeForm` 标注类型形式，PEP 800 引入类型系统中的不相交基类。
- 🛠️ **3.15 C API 与构建**：3.15 为自由线程构建提供稳定 ABI 及相关 C API（PEP 803、820、793），新增 `PyBytesWriter` C API（PEP 782），增加 C API 终结保护（PEP 788），并默认启用帧指针（PEP 831）。
- 💻 **3.15 官方二进制**：Windows 64 位官方二进制改用尾调用解释器，macOS 官方二进制默认安装自由线程支持。
- 🧩 **3.14 系列主要特性**：自由线程 Python 获官方支持（PEP 779），注解求值延迟（PEP 649），引入模板字符串 t-strings（PEP 750）、标准库多解释器（PEP 734）、`compression.zstd`（PEP 784）和可省略括号的 `except`/`except*`（PEP 758）。
- 🎨 **3.14 工具与性能**：PyREPL 支持语法高亮，`unittest`、`argparse`、`json`、`calendar` CLI 支持颜色；新增零开销外部调试器接口（PEP 768）、UUID 6-8 支持及更快的 UUID 3-5 生成，并提供可选的需源码构建的新型解释器。
- 🛡️ **3.14 行为与 C API**：PEP 765 禁止 `return`/`break`/`continue` 退出 `finally` 块，PEP 741 改进配置 Python 的 C API；内置 HMAC 使用 HACL* 形式化验证代码，新增检查异步任务进程的 CLI，pdb 可远程附加到运行中的 Python 进程。
- 🔄 **发布与构建变化**：自 3.14 起不再为发布产物提供 PGP 签名，推荐使用 Sigstore 验证；官方 macOS 和 Windows 二进制包含实验性 JIT，Android 二进制发布可用。
- 📦 **Windows 安装管理器**：Windows 新安装管理器可从 Microsoft Store 或下载页获取，传统安装器将在 3.14 和 3.15 发布周期内继续提供。

### [PyPy v8.1.1 发布 | PyPy](https://pypy.org/posts/2026/12/pypy-v811-release.html?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

PyPy v8.1.1 于 2026-12-03 发布，同时提供 PyPy2.7 与 PyPy3.12 两个解释器并停止支持 3.11；为提升 CPython C API 兼容性，C 头文件暴露的部分结构体发生变化，版本提升到 8.1。该版本还包含模糊测试驱动的边缘兼容性与崩溃防护改进、更多平台测试通过，以及移除解释器中最后的 RPython unicode 残留，为推进 rpython3 简化 RPython。

- 🚀 **正式发布**：PyPy v8.1.1 于 2026-12-03 发布，距上一版 2026-10-14 不久；本次同时提供 PyPy2.7 与 PyPy3.12，并停止支持 3.11，官方建议更新。
- 🧩 **双解释器**：PyPy2.7 支持 Python 2.7 语法与特性，标准库对应 CPython 2.7.18+（+ 表示回移的安全更新）；PyPy3.12 支持 Python 3.12 语法与特性，标准库对应 CPython 3.12.16。
- 🔧 **C API 兼容**：为提升与 CPython C API 的兼容性，C 头文件暴露的部分结构体发生变化，因此将版本提升到 8.1；这会影响关注 ABI 与结构体兼容性的 C 扩展场景。
- 🐛 **稳定性改进**：社区使用多种工具对解释器进行模糊测试和分析，带来大量针对边缘兼容性与崩溃防护的改动，并在各平台通过更多测试。
- 🛠️ **RPython 简化**：解释器中最后残留的 RPython unicode 已被移除，简化 RPython；文章称这对长期推进兼容 Python 3 的 rpython3 工作很重要。
- 📦 **平台构建**：提供 x86 常见系统（Linux 32/64 位、macOS 64 位、Windows 64 位）及 64 位 ARM（Linux aarch64、macOS arm64）二进制；Windows 32 位、Linux PPC64、Linux ARM 32 位、RISC-V RV64IMAFD Linux 与 s390x Linux 受支持但未发布二进制，需下游打包者或赞助。
- 🔗 **CFFI 与 ABI**：建议使用 C 扩展的库维护者提供 CFFI 版本以获得 PyPy 上的性能；PyPy 即将支持 cp312-abi3 标签的 limited ABI wheels，cibuildwheel 已支持为 PyPy 构建 wheels。

### [GitHub 的 Python 讲座之夜，2026年12月16日周三下午5:30 | Meetup](https://www.meetup.com/psppython/events/317490607/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

Puget Sound Programming Python（PuPPy）将于 12 月 16 日 17:30–19:30 PST 在 GitHub Bellevue 办公室举办 Python talk night，活动包含两场主题演讲、一场待定的闪电演讲、开场和闭幕致辞以及会后聚会；内容覆盖随机性与统计直觉、AI Agent 控制与授权标准，并给出场地访问、停车和公共交通提示。

- 🗓️ **活动安排**：活动由 Andrew B. 和 Paul B. 主持，时间为周三 12 月 16 日 17:30–19:30 PST，地点在 GitHub Bellevue（10900 NE 4th St Floor 21, Bellevue, WA）；议程包括 17:30–18:00 签到交流、18:00–18:10 开场、18:10–18:35 主题演讲一、18:35–18:50 中场、18:50–19:05 闪电演讲、19:05–19:30 主题演讲二、19:30–19:40 闭幕。
- 🧠 **主题演讲一**：Matt Drury 将讲「The Beautiful Improbability of the Real」，以简单抛硬币游戏和 Arcsine Laws 讨论随机事件直觉，结合模拟与可视化示例，说明大数定律的含义常被误解，并分析这些结论对判断玩家技巧及输赢解读的影响。
- 💬 **闪电演讲**：闪电演讲安排在 18:50–19:05，讲者和主题均为 TBD。
- 🛡️ **主题演讲二**：Victor Hernandez Guzman 将讲「Agent Control Standard. Write once, Enforce Anywhere」，解释系统提示为何不是控制手段、为何需要 Agent 行为授权标准，以及 ACS 如何把策略执行点置于任意 Agent 动作之前。
- ⚠️ **入场与交通**：电梯在 18:30 锁闭，18:30 后到场不保证能进入；楼下 Skyline 车库提供付费停车，需经 110th Ave NE 在 4th 与 6th 之间仅南向驶入；场地靠近 Bellevue Downtown link station 和 Bellevue transit center，参会无需携带电脑。
- 🏢 **赞助与会后**：ActiveState 为月度 talk night 提供食物捐赠，Slalom Consulting 提供月度食物赞助，MotherDuck 赞助了 2026 年 8 月 talk night 的食物；正式议程结束后将在 Lucky Strike Bellevue（700 Bellevue Way NE Suite #250, Bellevue, WA 98004）举行会后聚会。

### [PyData Tel Aviv @ Check Point，2026年12月16日星期三下午5:30 | Meetup](https://www.meetup.com/pydata-tel-aviv/events/317451021/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

PyData Tel Aviv 将于 2026 年 12 月 16 日 17:30 至 20:30 在特拉维夫 Check Point 办公室举办社区聚会，活动以希伯来语进行，包含三场分享。分享主题覆盖用知识图谱增强 AI 系统的可靠性、为 Knesset 公开讨论生成可信摘要，以及用多模态 AI 辅助特拉维夫找房；整体强调可评估、可信和人在回路的落地实践。

- 🗓️ **活动安排**：2026 年 12 月 16 日 17:30-20:30 在 Check Point 特拉维夫办公室一层礼堂举行，地址为 HaSolelim 5（与 Shlomo Kaplan 街角），活动语言为希伯来语；17:30 提供餐饮，18:00 致欢迎词，18:15 起依次进行三场分享。
- 🧩 **知识图谱**：Eran Asseo 分享如何让 LLM 可靠推理复杂互联数据，组合 `Knowledge Graphs`、`Deep Agents` 和 `Text2Cypher`，围绕数据、schema、技能构成的信息三角，并用本体设计平衡领域专业知识与 LLM 能力；评估部分包含自动 ground truth 生成和迭代优化。
- 📚 **议会摘要**：Omri Yeshaya 以个人项目 `Meorav Yerushalmi` 为例，介绍两种处理 Knesset 公开讨论的方法，并构建处理流水线，用政治家自己的话呈现其观点，使原始公共信息更易获取且可信，避免阅读全部讨论成为全职工作。
- 🔍 **多模态找房**：Itay Vegh 介绍结合 `Playwright`、`Gemini`、人类反馈和通勤数据的多模态 AI 流水线，将杂乱房源转化为排序候选清单，涵盖抓取、多模态评分、基于通勤的排序和 human-in-the-loop 迭代；该系统已帮助实际找到公寓。
- 🎯 **参会报名**：活动空间有限，需提前 RSVP；Check Point 承办并提供场地支持，现场提供披萨和啤酒，参会者可从 HaSolelim 5 入口进入一层礼堂。

### [PyData 华沙 #37 - Cyprian Szczepański 与 Adriano Oliveira，2026年12月16日周三下午6:00 | Meetup](https://www.meetup.com/pydata-warsaw/events/317669696/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

PyData Warsaw #37 将于 12 月 16 日（周三）18:00–20:00 CET 在 ING Hubs Poland（华沙 Pańska 97）举行，由 Mikołaj R. 和 Rafał M. 主持，ING 赞助。活动包含两场技术分享：Cyprian Szczepański 讨论云计算拍卖机制及其透明经纪商市场方案，Adriano Oliveira 介绍 Google Agent Development Kit（ADK）构建智能体的实践，并与 LangChain 等框架比较。活动面向数据与 AI 社区，需提前注册并携带身份证件入场。

- 🗓️ **活动安排**：PyData Warsaw #37 于 12 月 16 日周三 18:00–20:00 CET 在 ING Hubs Poland 举行，地址为 ul. Pańska 97, Warszawa，由 PyData Warsaw 的 Mikołaj R. 和 Rafał M. 主持。
- 🧩 **云拍卖机制**：Cyprian Szczepański 在 18:00 的分享中回顾云资源拍卖设计权衡：保证真实性的贪心双边拍卖，以及联邦云中侧重公平而非福利的拍卖，并提出由透明经纪商运行、帮助客户在需求不确定下规划长期云合同并按天以公平价格分配资源的市场。
- 🔍 **ADK 智能体**：Adriano Oliveira 在 18:45 的分享中实践性概览 Google Agent Development Kit（ADK）的核心概念、智能体编排、工具和多智能体系统，以及用 ADK 开发智能体的实际流程，并说明其与 LangChain 等流行框架的差异和交互。
- 🏢 **场地与赞助**：活动在 ING Hubs Poland 场地举办并由 ING 赞助；ING Hubs Poland 是 ING 的全球能力中心之一，为数据社区提供知识分享与交流空间。
- ⚠️ **入场要求**：参会者需提前注册，并按场地安保要求携带身份证或护照。
- 🎯 **讲者背景**：Cyprian Szczepański 是 AI Clearing 软件工程师及华沙理工大学计算机科学学生；Adriano Oliveira 是 ING 的 ML & Analytics Engineer。

### [使用视觉语言模型数字化 Chicago Assyrian Dictionary，2026年12月17日周四下午6:00 | Meetup](https://www.meetup.com/pydatachi/events/317678857/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-774-december-10-2026)

PyData Chicago 线上活动介绍芝加哥亚述词典（CAD）数字化项目：该词典历时九十年（1921–2010）完成，共 26 卷，记录 28,000 个阿卡德语词条，原文以排版作为唯一标记。项目团队用视觉语言模型对 10,301 页复杂变音符号内容做 OCR 并转为逐页 Markdown，再通过代理式工作流批量原子化写入 PostgreSQL，并用 Python 与 Claude 构建解析、关联开放数据集和地图可视化原型。

- 📚 **词典背景**：《芝加哥亚述词典》1921–2010 年完成，26 卷收录 28,000 个阿卡德语词，段落混杂英语、转写阿卡德语、苏美尔楔形文字符号与缩写引用，仅靠排版表达结构。
- 🧪 **模型基准测试**：UChicago RCC 以黄金标准数据集为基准，评测开源权重与商业视觉语言模型，用于处理含复杂变音符号的扫描页。
- 📦 **OCR 产出**：在 RCC 计算集群上把 10,301 页转写为 Markdown，每页一个文件，并由词典编辑参与结果复核。
- ⚙️ **代理式入库**：转向代理式工作流，将数据批量原子化并写入 PostgreSQL 数据库。
- 🔗 **开放数据关联**：用 Python 和 Claude 构建原型：解析器抽取段落并与原文比对，链接 CDLI、ORACC、Pleiades 等开放数据集，绘制词典引用段落的地图。
- 🔮 **后续方向**：计划包括阿卡德语词及其形态的跨时空语言地图、美索不达米亚社群应对环境压力的基础设施研究，以及在词典阿卡德语数据上微调模型。
