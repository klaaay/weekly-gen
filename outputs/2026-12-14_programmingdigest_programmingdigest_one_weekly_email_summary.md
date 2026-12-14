# [The bitter lesson for agent memory](https://programmingdigest.net/newsletters/2429-the-bitter-lesson-for-agent-memory)

### [智能体记忆的苦涩教训 - Hatchery](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

2026 年 12 月 2 日，Arjun Kumar 在文章中提出 agent 记忆的“苦涩教训”：不预先把经历压缩成事实、图或摘要，而是保留不可变事件日志，让 agent 在查询时用 SQL 和 FTS5 搜索自己的历史。该做法在 DolphinBench、LongMemEval V1/V2、BEAM 等主要记忆基准上达到或接近 SOTA，并随模型能力提升而扩展；作者据此主张记忆系统应优化对事件日志的搜索成本，而非在编码阶段猜测未来查询。

- 🧩 **核心主张**：记忆系统在编码和巩固阶段压缩原始经历时会丢失任务相关信息，agentic search 将压缩推迟到查询时；让 agent 直接对自身事件日志运行 SQL 查询和 FTS5 全文搜索，可匹配或超过专门记忆系统，并随模型智能提升而扩展。
- 🧪 **实验设置**：实验采用无编码、无巩固的原始日志方案，仅做闭环 SQL+FTS5 检索；跨会话基准使用 Tardigrade `sessions` 库的 `sessions_list`、`sessions_search`、`sessions_read`、`sessions_query` 四个工具，单会话基准使用 `log` 库的 `describe`、`search`、`query` 三个工具。
- 📊 **基准结果**：DolphinBench 的 GPT-5.6 Luna 设置下，原始日志得分 85.7%、成本 $4.73，优于 Graphon V1 的 84.0%/$11.84 和 Mem0 的 70.7%/$96.21；LongMemEval V1 达 94.6% (S) 与 92.2% (M)，BEAM-100K 至 BEAM-10M 四个规模领先；LongMemEval V2 为 79.8%，略低于 AgentRunbook-C 的 81.2%。
- 📈 **智能扩展**：在 DolphinBench 上，GPT-6 Luna 为 87.2%/$2.47，GPT-6.1 Terra 为 90.5%/$20.32，GPT-6.1 Sol 为 93.8%/$36.38；每个模型层级都优于裸 500K 上下文学习，成本约低 8-10 倍。
- 🔍 **上下文规模**：强模型优势随历史增大而扩大：从 GPT-6 Luna 到 GPT-6.1 Sol，BEAM-100K 提升 6.4 点、BEAM-1M 提升 9.9 点、BEAM-10M 提升 13.8 点（53.2% 到 67.0%），LongMemEval V1-S 提升 8.8 点、V1-M 提升 10.8 点；更强模型更会写 SQL，直接转化为召回分数。
- 🧠 **巩固效果**：Continual Learning Bench 的 `database_exploration`（40 个有状态 SQL 回合，中途 schema 迁移）中，原始日志把前沿模型平均奖励从 0.422 提到 0.768（Opus 5.5）、从 0.282 提到 0.727（GPT-6.1 Terra）；加入睡眠时 wiki 巩固（Letta 称为 sleep time compute）对小/中模型有帮助（Sonnet 5.5 +0.227、Haiku 5.5 +0.134、GPT-6 Luna +0.118），在 GPT-6.1 Sol 仅 +0.039，在最强模型上消失（GPT-6.1 Terra -0.004、Opus 5.5 -0.011）。
- 🧩 **机制示例**：CL-Bench 示例中，迁移后存在 `prc`、`prc_usd`、`prc_v2` 三个价格列；Sonnet 5.5 即使有日志和 wiki 仍用四次 DB 查询答错，Opus 5.5 仅用原始日志先搜到 `items_g2` 和 `prc_v2`，再读取迁移后尾部，一次 DB 查询答对。
- 🛠️ **系统设计**：作者提出基于不可变事件日志的派生视图层级：L0 热缓存为按访问频率物化的零跳视图，L1 索引为高信息气味的一跳指针，L2 事件日志为无损真相源且容量不受限；该结构类似计算机内存层级，目标是降低搜索成本而非预先压缩。
- 💡 **实践含义**：对延迟敏感的用户应用，仍可用缓存和索引减少回合内推理计算；频繁访问信息可缓存并引用来源事件，矛盾事件可使缓存失效；文章称尚未深入实现与性能评估，留待后续。

### [SerpApi：Google Search API](https://serpapi.com/?utm_source=programmingdigest)

总结失败：模型未返回符合格式的摘要。

### [仍可在 Windows 11 上运行的最古老 GUI 应用程序 · enlyth](https://blog.enlyth.com/posts/oldest-windows-gui-app-win-11/)

作者寻找能在 Windows 11 上无需修改或模拟即可运行的最老 GUI 程序。由于 64 位 Windows 11 缺少 `NTVDM`，16 位程序被排除，调查转向早期 NT 时代。结果是 `FREECELL.EXE`（修改日期 22-Feb-93）可完整游玩，发布时约 33 年 8 个月；作者还进一步分析了更早的 `CDPLAYER.EXE` 及早期 PE 格式、调用约定兼容性问题，并在允许兼容层时用 `otvdm` 运行了 1985 年的 `REVERSI.EXE`。

- 🎯 **目标与结论**：寻找在 Windows 11 上无需修改或模拟即可运行的最老 GUI 应用；目前确认 `FREECELL.EXE`（修改日期 22-Feb-93）可完整游玩，发布时约 33 年 8 个月。
- 🧩 **16 位限制**：64 位 Windows 11 不含 `NTVDM`，无法直接运行 16 位 Windows 程序，因此调查范围转向早期 NT/Win32 程序。
- 🛠️ **早期 NT 兼容性**：1991 年版本使用与现代 Windows 不兼容的草案 PE 格式；截至 1992 年中的构建对 Windows API 使用 `cdecl` 而非 `stdcall`，调用方会重复清理参数并导致崩溃。
- 💻 **CDPLAYER.EXE**：来自 Build 347、链接日期 16-Nov-1992 的 `CDPLAYER.EXE` 使用系统 `crtdll.dll`，避开同批程序在捆绑 C 运行库中的崩溃；Win11 的 `SysWOW64` 仍提供 `crtdll.dll`。
- 🔧 **CD 模拟**：`CDPLAYER.EXE` 启动后因无 CD-ROM 无法正常播放；配合小型 DLL `cdemu.dll` 模拟光驱和假音频数据后可实际播放音频。
- ✅ **使用 otvdm**：若允许兼容层，可用 `otvdm` 运行 16 位程序；来自 Windows 1.01、日期 15-Nov-1985 的 `REVERSI.EXE` 可在 Win11 完整游玩，作者认为这有“作弊”意味但仍值得收录。

### [要想用好AI，你得敢于唱反调](https://www.seangoedecke.com/you-have-to-be-disagreeable-to-use-ai-well/)

文章借用《指环王》中 palantir 的比喻，主张使用大语言模型的关键不是智力而是意志：既要利用代理能力把任务大量交给模型，又要持续质疑并拒绝看似聪明但不合目标的建议，避免盲目信任导致工作失控；作者以代码修改和博客写作为例，给出不采纳超过一半建议等经验规则。

- 🧩 **核心比喻**：palantir 看似可靠却可能以遗漏和扭曲误导使用者，Saruman 与 Denethor 因过度信任而失败，Aragorn 靠意志抵抗才成功；LLM 知识更广且语气权威，但不能被信任，必须持续与之意见相左。
- 🧠 **关键心态**：与比自己更懂的人持续唱反调需要一种不合理的自信，也就是 ego；作者以逻辑学家 Graham Priest 在研讨会上因困惑而打断为例，说明要敢于假设表达不清或听众同样困惑，而不是先怪自己。
- 💬 **交互方式**：面对模型给出的千行 diff 并声称每处都关乎正确性，要能说“我不信，回去给更简单的方案”；面对十条改进建议，要能直接判断 1-6 是坏感觉、7 和 9 不关心、只做 8 和 10，即使建议看似聪明且未完全理解也要能随手驳回。
- ⚠️ **盲目信任风险**：一旦开始盲目信任模型就会失败，因为模型有自身的技术价值取向，会以微妙但关键的方式误导；典型反例是生成一个尚可的 diff 后不断问“还能怎么改进”并照做，最终得到难以合并的复杂烂摊子。
- 🚀 **价值来自代理**：要榨取 LLM 价值需主动把越来越多任务交给它，可以让它“去弄明白我需要什么”，但不能紧接着说“好，照做”；有效使用是信任与不信任的结合，而不是事事手写或完全自己设计。
- 📝 **写作验证**：作者把博客草稿交给一系列 LLM 预审，能发现错别字、数学错误和引用问题，偶尔也会被说服整篇主旨有误；但模型通常不喜欢他的文章，约 80% 已发布文章至少有一处模型恳求修改，常见模式是抓住脚注并主张围绕它重写全文。
- ✅ **实践规则**：不应接受超过一半的 AI 代理建议，超过就是意志松动的警告；AI 知道更多，但作者强调人才是承担后果、面对同事老板和用户的一方，关键是“你”满意而非 AI 满意。作者称代码场景通常拒绝约 50% 建议，写作审查工具常给 20 条建议而他可能只挑 1 条。

### [Medium](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da?gi=5b2bb672fa3c)

Netflix 的 GlowNet 将压缩、低保真、显示参考的 SDR 图像和视频重建为未压缩、高保真、场景参考数据，在单一流程中清理压缩伪影、把 8 位提升到 16 位、扩展动态范围与色域并放大到 4K。其首版于 2024 年末完成，据团队所知是首个产出制作级场景参考 HDR 的视频模型，原生输出 ACES2065-1；目前正通过 Netflix 媒体工具环境进行小规模制作试点，并计划在 Media Production Suite 的 Video Enhancement and Upscaler Tool 中扩大可用性。

- 🚀 **模型定位**：GlowNet 是面向专业制作需求的图像与视频增强模型，首版在 2024 年末完成，并根据调色师反馈迭代；据团队所知，它是首个产出制作级场景参考 HDR 的视频模型。
- 🔄 **输入输出**：输入为压缩、低保真、显示参考的 SDR 媒体，输出为未压缩、高保真、场景参考表示；单一工作流完成压缩伪影清理、8 位到 16 位转换、动态范围与色域扩展、4K 放大，并利用相邻帧恢复细节且无需原始编解码设置。
- 🎯 **生产意义**：目标不只是让画面在屏幕上更好看，而是让底层数据对合成、调色和 HDR 完成更有用；生成式图像或视频模型常输出 8 位 sRGB 或 Rec.709，归档素材、库存素材和普通相机素材也可能缺少高端 HDR 完成所需的调整空间。
- 🧩 **三引擎架构**：结构引擎执行压缩伪影去除、位深上采样和超分辨率且不改变颜色，并针对浅景深、运动模糊、重影、条带、棋盘格、文字错乱、闪烁、色偏等失败模式调优；场景引擎整体估计亮度与色彩并预测合理的场景参考表示，不能找回未记录的光子但可建模真实光照、颜色和材质关系；颜色引擎在 ACEScct 中用 3D Gaussian 混合捕捉跨通道条件关系，扩展动态范围和色域。
- 🔑 **ACES 原生输出**：GlowNet 原生生成场景参考的 ACES2065-1 数据，可直接进入 ACES 工作流，并一致地转换为 SDR、HDR 等显示目标；这与产出显示参考 HDR 的模型不同，使恢复或生成影像更容易进入专业 VFX 与调色流程。
- 📦 **HDR 数据集**：HDR Media Table 是面向模型开发与评估的精选、可查询 HDR 宽色域媒体集合；流程从低分辨率代理中选代表帧、取回干净场景参考版本、规范化元数据，并计算图像质量与内容相似度等信号，用于筛选素材和覆盖不同主体与拍摄条件。
- 🧪 **盲测结果**：在 EnergaCAMERIMAGE 2025 与专业调色师的盲测中，参与者用 DaVinci Resolve 对匿名图像向创意参考调色，并对比传统重建方法和当时可用的商业 HDR 模型；GlowNet 更易调色、更常匹配参考观感、拒绝率最低，调色师视 4K 为基础门槛，色彩深度和动态范围比单纯增加像素更重要。
- ⚡ **改进与限制**：最新版对阴影处理明显更好，并进一步扩展动态范围和色域，输出可支持 -3 到 +3 档曝光调整而不崩坏；但恢复保真度依赖语境，模型不替代创作决策，任何可能成为最终像素的镜头仍需人工审核。
- 🛠️ **试点约束**：试点通过 Netflix 媒体工具环境覆盖少量制作，重点学习工具在流程中的位置、团队如何发现和评估、所需支持以及共享算力在真实需求下的表现；实践上应放在合成和最终调色之前、用有明确保真问题的真实素材测试，并重视与既有工具和色彩管理流程的契合。
- 🌐 **后续计划**：下一阶段继续改进艺术家最先注意到的失败模式，把评估从图像扩展到视频，研究 GlowNet 如何融入制作团队已用的工具；并基于试点在 Netflix Media Production Suite Tool Library 的 Video Enhancement and Upscaler Tool 中更广泛地提供 GlowNet。

### [深入解析 GitHub 全新的 Git 存储架构 - The GitHub Blog](https://blog.github.com/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/)

GitHub 在 GitHub Universe 发布新一代 Git 存储架构 Project Rubicon，目标是在单个仓库上支撑每秒数千次写入和按需扩展的读取。内部测试已展示 5,000 个并发代理、每秒 7,200 次 push 到同一仓库，同时保持低延迟读服务；架构以最小化协调和存储与计算解耦为原则，将不可变 Git 对象放入 Azure Blob Storage，把引用状态交给专用 Ref-CAS 日志服务，并用独立压缩节点维护性能。该架构目前处于有限私有预览，计划明年初扩大推出。

- 🚀 **发布与规模**：GitHub 在 GitHub Universe 发布新一代 Git 存储架构 Project Rubicon，内部测试展示单仓库支持 5,000 个并发代理、7,200 次/秒 push，并保持按需扩展的低延迟读；该架构目前是有限私有预览，计划明年初扩大推出。
- 🎯 **设计目标**：针对单仓库垂直扩展，要求每秒数千次写入、多写入节点、低提交延迟、按引用记录顺序并可快速线性化、无变化时读取廉价，且各组件独立扩展；多节点是因为 pack 索引和对象连通性检查最耗 CPU 且随写入规模增长。
- 🧩 **请求路径**：Spokes 继续负责路由、负载均衡、放置和租户隔离，将仓库请求路由到一组虚拟副本；虚拟副本是可丢弃计算，读写在本地缓存上完成，缓存可重建，正确性不依赖请求落到特定副本，繁忙仓库可增加副本。
- 📦 **状态分离**：Git 对象、pack、索引和读加速数据存于 Azure Blob Storage，引用和 pack manifest 存于 Ref-CAS 复制日志；写入时虚拟副本先索引并上传 pack，再向 Ref-CAS 提交一次事务更新 manifest 和引用，读取时先校验版本再拉取所需 pack。
- 🔄 **Ref-CAS 机制**：每个引用更新是按引用加锁的 compare-and-swap，由多数副本记录后可见；各提交获得 LSN，仓库版本取最新 LSN；读取携带已有版本，若仍最新则返回空引用集，落后才取当前引用、版本和 pack 指针；Ref-CAS 不保存或校验对象数据，可达每秒数万次引用状态操作。
- ⚠️ **旧方案权衡**：单 blob 写前日志虽读廉价，但同一 blob 同时只能有一个条件写，批处理后写入吞吐约在数百次/秒；按引用分片 blob 提高写入上限，却让读取必须检查所有分片并受最慢分片限制，等于用读延迟换写延迟，而读请求远多于写。
- ⚙️ **压缩解耦**：压缩改由独立节点后台直接对 Blob Storage 和 Ref-CAS 工作，按 shard 租约保证单节点处理；节点从 manifest 收集新 pack 到 open segment，按 pack 数、大小或年龄封存并合并，发布前校验对象一致，再用第二次事务移除输入 pack；pack 按哈希分片并分层合并，使写入上升时 pack 数基本持平、延迟曲线平坦。
- 🐛 **垃圾回收**：垃圾回收与压缩类似，由专用 worker 承担计算密集部分，删除已无引用对象，例如删除分支和 force-push 遗留对象；原文称其有额外的安全删除行为，将另行讨论。
- 🔮 **后续优化**：计划包括从 Blob 只取单个对象、按 commit/tree/blob 类型分 pack、部分副本不保留全部 pack、物化视图（预备归档、默认分支近实时浅拷贝、随提交保存代理会话上下文）、全球副本保持有界陈旧读，以及按活跃仓库伸缩到零。
- 💡 **代理操作**：计划让代理无需完整 clone，直接从服务器读取少量文件和上下文；提供多文件原子提交 API，冲突时整体拒绝；提供通用事件流，让代理和周边系统订阅变更并实时反应。
- 🛠️ **Git 改进**：计划改进 partial clone、shallow clone 和 sparse checkout 并让它们更好配合，移除随仓库增长而过快变慢的隐藏路径，利用 commit-graph 等元数据加速 merge-base 和可达性查询，并在常见错误造成损害前提示。

### [图解智能体框架——Maarten Grootendorst 著](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)

以 TinyAgent 为教育基线，文章并排拆解 Pi、OpenCode、Hermes、OpenClaw 四个开源 agent harness，说明同样的 LLM 放进不同 harness 会得到不同 agent：Pi 追求极简终端体验，OpenCode 用共享服务器和 SQLite 解耦客户端，Hermes 增加个人助理层、自学习技能与并行子代理，OpenClaw 扩展多通道网关、心跳和仿生记忆。核心意义在于 harness 不只是模型外壳，而是通过提示、工具、会话、记忆和护栏把无状态 LLM 变成可执行任务的 agent。

- 🧩 **Harness 定义**：LLM 本身只做文本输入到文本输出且无状态；agent harness 包在模型外部，负责构造提示、执行工具、存储会话、执行护栏等，二者共同组成 agent。同一 LLM 放进不同 harness 会得到不同 agent。
- 📦 **对比快照**：文章固定了 TinyAgent v0.1.1、pi v1.2.0、OpenCode v2.0.29、Hermes 0e427d7、OpenClaw v2026.10.3 的代码快照，便于后续更新和复现；四个生产级 harness 都包含可读、改、执行代码的 Coding 核心，Hermes 和 OpenClaw 另加 Personal Assistant 层。
- 🎯 **教育基线 TinyAgent**：TinyAgent 用约 600 行 Python 演示最小 harness，模块包括 `LLM()`、`Memory()`、`Tools()` 等；核心 ReAct 循环先推理、再调用工具、再观察结果，循环代码不足 20 行，现代推理 LLM 会用特定 token 标记推理、工具调用和停止。
- 🚀 **Pi 极简设计**：Pi 约 100K 行代码，在终端运行且不需要服务器，默认只有 `read`、`write`、`edit`、`bash` 四个工具；`edit` 支持局部行修改，减少整文件重写；运行 `pytest` 产生的大日志会存本地，模型只拿到最后 2,000 行和文件路径，需要时再用 Agentic RAG 查询 `pytest.log`。
- 🗓️ **Pi 压缩与会话**：Pi 在上下文达到 184k token 时压缩历史，旧轮次交给 LLM 总结，最近 20k token 原样保留；每轮写入 `JSONL`，用 `id` 和 `parent` 指针连接，可回滚并创建分支；运行中可注入 `steer` 消息改变下一次 LLM 调用，`follow-up` 消息则等模型完全结束后再处理。
- 🌐 **OpenCode 服务器化**：OpenCode 代码量与 Pi 接近，但在 agent 前增加 HTTP 服务器和 SQLite 会话库，终端、桌面和 Web 客户端共享同一会话；关闭终端后仍可从其他客户端继续，因为每一步都从数据库读历史、执行一轮模型并写回新状态。
- ⚡ **OpenCode 执行机制**：`Code Mode` 基于 CodeAct，让 LLM 写一段短脚本一次性编排多个工具调用，而不是每轮只调用一个工具；`Plan Mode` 不改 ReAct 循环，只禁止 `edit` 工具编辑除 `plan.md` 之外的文件；读类任务交给子代理执行 `read`、`grep`、`glob`，只把摘要返回主代理以减少上下文污染。
- 🧠 **Hermes 个人助理层**：Hermes 集成 Slack、WhatsApp 等聊天应用，内置超过 50 个工具和 50 个技能，覆盖生产力、软件、安全和外部代理等；它用 `USER.md` 记录用户角色、沟通风格和偏好，用 `MEMORY.md` 记录环境、项目结构、工具怪癖和技术经验；技能默认只加载 YAML 头部，需要时用 `skill_view(...)` 选择性读取全文。
- 🔄 **Hermes 技能学习**：Hermes 在会话调用工具超过 10 次后触发 review agent，检查整条轨迹能否压缩成新技能或更新已有技能，思路接近 Voyager 的技能库与 Reflexion 的自我反思；它还能并行启动多个子代理，让每个子代理聚焦单个文件或文件夹，再把摘要汇总给主代理。
- 📱 **OpenClaw 多通道网关**：OpenClaw 是多通道网关，将个人私聊放入 Main Session，将群聊放入独立 Group Session，形成隐私边界；`HEARTBEAT.md` 定义每 30 分钟一次的心跳检查，代理会判断是否有新消息或新任务，只在需要时通过聊天通道通知用户，例如早晨 08:00 的邮件摘要任务在 09:30 收到重要邮件后提醒。
- 🔍 **OpenClaw 记忆系统**：OpenClaw 面向长期常驻，压缩前先执行 memory flush 把记忆写盘；查询时用 BM25 与 embeddings 的混合 RAG，叠加 30 天 recency decay，再用 MMR 去重和重排；每日日志还会在夜间执行 Scheduled Dreaming，分 light、deep、REM 三阶段评分、抽取重要事实并写入长期 `MEMORY.md`。
- 📊 **系统提示与压缩差异**：系统提示会预先占用上下文：Hermes 默认暴露 21 个工具，主要花在工具 schema；OpenClaw 默认只暴露 7 个核心工具，主要花在 `SOUL.md`、`MEMORY.md` 和规则等工作区文件。压缩时机也不同，Hermes 相对更早，OpenClaw 会把大量上下文写入每日日志；会话存储上 OpenCode 用数据库，OpenClaw 用每日文件。
- 🧭 **选型结论**：文章没有给出唯一最佳 harness；选择取决于是否需要极简终端、跨客户端共享、个人助理、长期常驻或多聊天通道等能力。整体趋势是 LLM 能力越强，harness 越可以用简单机制如模式切换、子代理摘要和文件记忆来替代复杂架构。
