# [Python Weekly (Issue 773 December 3 2026)](https://www.pythonweekly.com/p/python-weekly-issue-773-december-3-2026)

### [Stanford CS547 HCI Seminar | 2026 年秋季 | 一位开发者，两个十年，三千万用户之后 - YouTube](https://www.youtube.com/watch?v=GPk0nNuc8S0&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

提供的正文并非文章内容，而是一组 YouTube 页面底部的导航与版权条目，其中包括 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket，以及 © 2026 Google LLC。这些内容不包含任何产品发布、版本更新或技术机制说明，因此无法整理出实质性的技术周刊摘要。

- 🧩 **页面导航信息**：正文列出的均为站点页脚链接，涵盖关于、新闻、版权、联系我们、创作者、广告、开发者、条款、隐私、政策与安全、YouTube 工作原理、测试新功能等入口，属于常规站点框架，而无正文叙述。
- 🗓️ **版权标识**：末尾标注 © 2026 Google LLC，仅说明版权归属与年份，未涉及任何功能、版本或服务变更信息。

### [重建 PyTorch | pgmesa 的博客](https://blog.pgmesa.com/series/rebuilding-pytorch/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

该系列于 2026 年 11 月 18 日发布，记录作者在 Raxis 中从零重建 PyTorch 核心、按学习顺序逐块理解其内部机制的过程，覆盖张量内存布局、CPU 硬件、TensorIterator、算子调度、向量化、归约与多线程、自动微分和 CUDA 执行，单篇阅读时长约 10 至 70 分钟。

- 🧭 **系列动机**：作者从三个项目引出的一个无法回答的问题出发，按自己的学习顺序在 Raxis 中重建 PyTorch 核心，先解释为何值得从零实现，再组织后续拆解。
- 🧩 **张量本质**：拆解持有张量时内存中真正存放的内容，说明 `x[1:3]` 的开销为何与张量大小无关，并解释 `contiguous` 的含义。
- ⚙️ **CPU 内存背景**：以张量测量 CPU 读取内存时的缓存、缓存行、预取器、页与 TLB、缓存组、SIMD 寄存器、分支预测以及核心与线程，为后续内容提供硬件背景。
- 🧭 **任意形状遍历**：把任意形状张量的索引遍历比作里程表，构造编译器可向量化的内层循环，并让每个线程只做一次除法。
- 🧩 **算子循环准备**：介绍算子执行前的循环准备，包括广播、类型提升、已存在的输出、维度顺序、维度合并，以及张量与自身共享内存的情况。
- ⚡ **CPU 向量化**：说明 kernel 的两个 lambda、将 `Vectorized<T>` 视为一个寄存器、一次计算 8 个数的 `exp`，以及同一个二进制在启动时选择 SSE、AVX2 或 AVX-512。
- 📊 **归约与多线程**：将归约视为输出不移动的 TensorIterator，解释朴素 sum 循环为何又慢又错、级联求和如何工作、`parallel_for` 如何切分区间，以及 `sum()` 会随线程数变化而 `sum(dim)` 不会。
- 🧠 **自动微分**：从 micrograd 讲到 PyTorch 引擎，涉及节点与边、保存的张量、用依赖计数替代递归排序、反向推进时释放梯度，以及导致整张图泄漏的引用环。
- 💻 **GPU 执行**：追踪算子如何到达 CUDA kernel，解释启动为何在工作完成前返回、缓存分配器为何替代 `cudaMalloc`、每元素一线程如何把除法改成乘法，以及 pinned memory 与 `DataLoader` 如何让 GPU 保持忙碌。

### [隐藏层：藏身于普通文件中的数据 · Pablo Murad](https://pablomurad.com/hidden-layers/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

日常文件格式普遍预留或可被改出第二层数据：从 PNG 文本块、Excalidraw 场景、PICO-8 像素卡带，到 GIF 注释、JPEG EXIF/C2PA、MP3 ID3、PDF 附件、ZIP 结构、SVG metadata 和 DNS TXT。核心区别是格式预留的元数据与改写内容本身的隐写术；文中给出可运行示例和个人 web 构建思路，同时强调这些层并不保密、易被重编码破坏，且不应直接执行其中代码。

- 🧩 **两类隐藏**：元数据利用格式预留字段，十六进制查看器可直接读出；隐写术改动内容本身。文中只有 PICO-8 属于后者，其余均为元数据。
- 🧩 **PNG 文本块**：PNG 由 8 字节签名和长度、4 字母类型、数据、CRC 校验组成的块序列构成；`tEXt`、`zTXt`、`iTXt` 可存文本，查看器会跳过不认识的块。示例在 `IHDR` 与 `IDAT` 间加入 186 字节 `iTXt`，存放名为 `indiecard` 的 JSON；转成 WebP 会丢失。`indiecard` 是文中自造名称，没有标准。
- 🎨 **Excalidraw 场景**：Excalidraw 开启 Embed scene 后，PNG 导出在 `tEXt` 块写入 `application/vnd.excalidraw+json` 和压缩后的整幅绘图，拖回即可恢复编辑；SVG 导出把 base64 场景放在 `<metadata>` 的 payload 标记之间。
- ⚙️ **PICO-8 卡带**：PICO-8 的 `.p8.png` 为 160x205 像素，每像素用 A、R、G、B 各最低 2 位拼成 1 字节，共 32,800 字节；`0x0000-0x42FF` 存精灵/地图/音效，`0x4300-0x7FFF` 存 Lua，`0x8000` 存版本。Celeste 卡带解出 26,589 字符 Lua，压缩进 15,616 字节；脚本只读旧 `:c:` 格式，不处理 0.2.0 的 `pxa`。JPEG 转换或缩放会毁掉数据。
- 💬 **GIF 注释**：GIF89a 的 Comment Extension 以 `0x21 0xFE` 开头，存放纯文本且被查看器忽略；MultiPass 把 JSON 查询放在这里，可用 `strings` 提取。
- 🛡️ **JPEG 元数据**：JPEG 常带 EXIF，含相机、镜头、参数、日期和可能的 GPS；`exiftool -all=` 可清除所有元数据并保留 `photo.jpg_original`。C2PA Content Credentials 存于 JPEG 的 APP11 段或 PNG 的 `caBX` 块，带签名，篡改可见。
- 📦 **MP3 标签**：MP3 的 ID3v2 由帧组成，`TIT2` 存标题、`TPE1` 存艺术家，`TXXX` 可放自定义描述和值；示例用 mutagen 写入 liner notes 和网站，`ffprobe` 可读出。
- 📦 **PDF 附件**：PDF 可嵌入真实文件，`pypdf` 的 `add_attachment` 加附件，`pdfdetach -list`/`-save` 列出和导出；Factur-X/ZUGFeRD 发票用 PDF/A-3 携带 `factur-x.xml` 结构化数据。
- 📦 **ZIP 结构**：ZIP 末尾注释最多 65,535 字节，`unzip -z` 可读；DOCX、XLSX、EPUB、JAR 本身就是 ZIP，EPUB 以 `mimetype` 文件 `application/epub+zip` 开头并带 manifest。
- 🔗 **SVG 元数据**：SVG 的 `<metadata>` 元素专为附加数据设计，浏览器不渲染；示例在其中放 `indiecard` JSON，图形本身仍是普通徽章。
- 🌐 **DNS 记录**：DNS TXT 记录可声明域名归属：`_atproto.pablomurad.com` 的 TXT 指向 Bluesky DID，域名本身 TXT 带 OpenPGP 指纹供 Keyoxide 使用；可用 DoH `curl` 或 `dig +short TXT` 查询。
- 💡 **可构建方向**：可做浏览器端 indiecard 读取器，让 88x31 按钮携带站点地址、feed 和 fediverse 账号并组建目录；也可把 Markdown/图片/许可证附在 PDF 小志、用 XMP 做照片日记、用 TXT 公布 Gemini/Gopher/Finger 入口，或做 PICO-8 式 PNG 图像卡带并在沙箱运行。
- ⚠️ **使用限制**：隐藏不等于保密，十六进制编辑器可读元数据，私密内容需加密；消息应用和图片站常重编码并丢失块、EXIF、注释，像素技巧怕缩放；读取陌生文件要校验大小、按数据解析，绝不在沙箱外执行其中代码。

### [tufazip：学习压缩十亿字节的维基百科 | Tufa Labs](https://tufalabs.ai/research/tufazip/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

2026 年 10 月 14 日，Tommy He 发布 tufazip：在拥有 20 多年历史的 Large Text Compression Benchmark 上，该条目于 2026 年 9 月 7 日提交时排名第 2，并成为使用神经网络作为唯一预测模型的最佳条目。它把十亿字节 Wikipedia 文本 enwik9 无损压缩到 105,388,353 字节（105.39 MB），总大小计入离线训练权重和解码器。系统用 12 层、163M 参数 Transformer 作唯一预测器，从 34M 参数离线模型量化到 4.33 MB 初始化，压缩和解压过程中继续在线学习且无需传输完整学习权重；其意义在于验证单一神经预测器在严格计入模型成本后仍有竞争力，并把压缩作为衡量结构学习和智能代理的具体指标。

- 🚀 **基准成绩**：tufazip 在提交时位列 Large Text Compression Benchmark 第 2，是使用神经网络作为唯一预测模型的最佳条目；最终把 enwik9 的 1,000,000,000 字节无损压缩为 105,388,353 字节（105.39 MB），该总大小包含离线训练权重和解码器。
- 🧩 **预测与编码**：文章将下一 token 预测与无损压缩统一：模型给 token 的概率为 p，理想编码成本为 -log2 p bit；算术编码按概率划分区间，编码实际 token 并逐步缩小区间，解码器用相同概率恢复 token。编码器与解码器必须使用完全确定性的概率和权重更新，才能保证无损。
- ⚙️ **在线学习**：在线运行中，编码器和解码器从相同随机初始化权重开始，按预测、编码或解码、学习三步同步更新；解码器在恢复文本的同时重建模型的在线训练，学习到的权重无需传输。
- 📦 **离线先验与 C2**：离线转移先训练紧凑模型再继续在线学习，但权重计入总大小；enwik8 上测试的先验均未超过 15.152 MB 在线基线。enwik9 的十倍数据使 Cycle2/C2 越过边界：两个离线训练层重复成十二层，存储一次后复制为十二个独立层并在线特化，先验由 34M 参数模型量化到 4.33 MB；C2 payload 为 100.958 MB、解码器和权重 4.430 MB、总计 105.388 MB，比在线基线 105.979 MB 净省 0.59 MB（0.56%）。L6 payload 更小为 99.173 MB，但总大小 110.118 MB，权重成本抵消收益。
- 🧪 **消融结果**：在 163M 参数和 4K 词表下，replay 窗口从 15M 增至 35M token，使 enwik9 payload 从 107.22 降至 105.92 MB，节省 1.30 MB（1.21%），估计模型 FLOPs 增加约 40%，从 7.45×10^19 增至 1.04×10^20。较小词表持续更好，4K 词表优于 8K/16K，专用 XML/wiki token 反而更差；匹配 enwik9 比较中更多参数未带来收益，模型容量存在最优区间。
- 🧭 **最佳在线配置**：最佳在线运行使用 12 层、163M 参数 Transformer、4K 词表、192 token 上下文、35M token replay 窗口和 0.25 replay dropout，将 enwik9 压到 105.92 MB payload，含解码器为 105.98 MB（0.848 bit/byte），作为离线转移实验的基线。
- ⚠️ **局限与讨论**：文章强调压缩单一固定文件只是有限的智能指标；计入解码器和离线权重可避免把信息从 payload 免费移入模型，但分数无法区分知识来自输入学习、人工设计还是自动研究。还提出 Goodhart 风险：自动研究若只优化最终字节数，可能忽略可复用洞见；更小的表示能保留多少预测质量，是比单纯缩小 payload 更值得研究的问题。

### [逆向工程我的 Coway 空气净化器以摆脱云端 | Scott 的博客](https://scottjg.com/posts/2026-11-11-reverse-engineering-my-coway-air-purifier-to-ditch-the-cloud/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

作者为让 Coway Airmega IconS 空气净化器接入 Apple Home 并摆脱频繁故障的 Coway 云，逆向其 HTTPS、MQTT 和蓝牙配网流程；发现设备通过明文 HTTP 下载根证书、配网载荷可指定自有 CA 与证书服务，最终构建 Home Assistant 本地集成，实现 Wi-Fi 直连和 Good Night 联动。

- 🧩 **云依赖风险**：现有 Home Assistant 的 IoCare 集成模拟手机 App，经 Coway 云轮询状态和下发命令；云侧每年约一两次故障，包括封禁集成、IoCare 改名 IoCare+ 后重写、HTML 抓取布局变化、服务器离线、账号被封，以及未来可能收费或停服。
- 🛠️ **MITM 环境**：Raspberry Pi 作为隔离 AP，nftables 将 80/443 重定向到 mitmproxy 并 masquerade 出网；因板载天线信号弱，Pi 放在净化器房间、以太网接笔记本的 Internet Sharing 桥接家庭 Wi-Fi；mitmproxy 以 transparent 模式运行并启用 `--emudhra-old`，利用 2026 年 10 月 eMudhra 弱私钥事件。
- 🔍 **HTTP 根证书**：设备启动时用明文 HTTP GET 下载 `rootca-fs.iocareus.com.s3.ap-northeast-2.amazonaws.com/AmazonRootCA1.pem`；针对设备 IP 10.42.0.93 的 mitmproxy 插件把该响应替换为 mitmproxy CA 后，HTTPS 流量可解密，证实设备未内置根证书、原本就可被 MitM。
- 🔗 **MQTT 控制面**：抓包发现控制流量在 8883 端口走 MQTT over TLS；证书配置 POST 返回 `host`、`port`、`certToken`、`privateUrl`、`certUrl` 等，控制该响应即可指定设备使用的 MQTT 服务器和密钥；mitmproxy 不解码 MQTT，但原始流显示改风速时服务器会下发消息。
- 🔑 **蓝牙配网**：蓝牙配网先读 `FFA0` 获取 MAC；向 `FFA2` 写 `P001`+protobuf，其中 `key` 为 20 个随机小写 ASCII 字母的 Base64；AES 密钥由这 20 个字母与 MAC 后 12 个大写 ASCII 字符拼接；配置载荷含 `cmd:2`、`ssid`、`pwd`、`bssid`、`macAddr`、`caUrl`、`certSvrUrl`、`certToken`、`serial`，经 protobuf、PKCS#7 和 AES 加密后加 `P002` 写回 `FFA2`。
- 🧠 **AI 辅助逆向**：用 adb 驱动手机读取 Android 蓝牙调试日志，AI 将日志与反编译的 Coway App 源码对齐，识别出配网消息加密并重构协议，约 20 分钟完成；手工分析预计需数小时到数天。
- ⚡ **免 MitM 配网**：配网载荷中的 `caUrl` 与 `certSvrUrl` 可由发送方指定；自建 Python 配网脚本填入自有服务器 URL，让设备直接下载 CA 并获取 MQTT 配置，从而不再需要 MitM 环境。
- 💻 **HA 本地集成**：作者基于上述发现构建 Home Assistant 自定义集成；因 HA 服务器无蓝牙且离净化器远，用 Web Bluetooth 在笔记本靠近设备完成配网；之后设备经 Wi-Fi 直连 HA，再桥接到 Apple Home。
- ✅ **联动达成**：最终实现按下 Good Night 关闭灯光并将风扇调到偏好的白噪音风速；正常操作已绕过 Coway 云。文中设备 IconS 已停产，Wi-Fi 型号还有 Airmega 250S 和 MightyS。

### [Claude 对我那辆开了 32 年的 Jeep 进行了逆向工程，随后开始控制它。- YouTube](https://www.youtube.com/watch?v=WPj3aQ-xxpI&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

提供的正文仅包含 YouTube 页面的页脚导航与版权声明，未包含可整理的技术文章、产品发布或功能更新信息，因此无法形成有效的技术周刊摘要。

- ⚠️ **内容缺失**：正文仅列出 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket 及 © 2026 Google LLC，没有可供总结的技术主题、版本号或功能机制。

### [为你的 Django 应用构建 MCP 服务器 | Code With Stein](https://codewithstein.com/build-an-mcp-server-for-your-django-app/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

文章演示如何为本地 Django 工单应用构建 MCP 服务器，把按工作区成员和活跃账号过滤后的工单搜索、读取能力暴露给 AI 助手；示例采用 stdio 本机子进程和固定环境用户 ID，强调权限仍在 Django 侧执行，并覆盖本地协议验证、客户端配置、测试、提示注入风险以及团队共享时需要的认证与身份映射。

- 🧩 **MCP 接入架构**：AI 应用作为 host，通过 MCP client 连接 stdio 服务器；服务器用 Django ORM 直接查询，不需要模型 API key，也不新增 chatbot 视图或 DRF 端点，host 自行负责模型连接。示例固定 Django 6.0.10、mcp[cli] 2.3.0 和 Python 3.12+，使用 MCPServer API。
- 🛡️ **工作区权限**：Ticket 属于 Workspace，Workspace 与用户为多对多成员关系；visible_tickets() 同时过滤 workspace__members__pk=user_id 和 workspace__members__is_active=True，不为 staff 或 superuser 开例外。搜索和详情共用该过滤，详情无法靠猜 ticket_id 绕过；每次调用查询当前成员关系，移除成员后后续读取失效，但无法收回 host 已收到的数据。
- 🚀 **两个只读工具**：search_tickets 按主题模糊搜索，query 最多 100 字符，status 仅支持 open、resolved、all 且默认 open，limit 为 1 到 20 且默认 10；返回 id、subject、status、workspace_id，并多取一行计算 has_more，按最新优先但不分页。get_ticket 返回单条工单，description 截断到 4000 字符并给出 description_truncated；不存在与无权访问统一抛出 ToolError，避免泄露其他工作区工单是否存在。
- ⚙️ **异步 ORM 与连接**：工具函数声明为 async，但查询辅助函数使用同步 ORM；通过 sync_to_async(..., thread_sensitive=True) 跨越边界，并在辅助函数内部完成 queryset 求值。每次操作前后调用 close_old_connections()，因为进程不在 Django HTTP 请求周期内；无需关闭 Django 的异步安全检查。
- 🔑 **身份与只读语义**：ToolAnnotations(read_only_hint=True) 只向客户端描述工具类型，不执行权限控制，也不阻止写入；只读来自实现只做查询，工作区过滤决定可返回内容。两个工具都不接收 user ID，SUPPORTDESK_MCP_USER_ID 来自可信本地启动配置并在进程内固定，这不是登录系统，不能把该进程共享给权限不同的人，远程服务需为每个调用者提供认证身份。
- 🧪 **本地验证与测试**：check_mcp.py 以子进程启动服务器，列出工具、搜索 invoice 并读取首个结果，用于在不调用语言模型的情况下验证协议；搜索结果必须排除 Other company 的私有工单。test_mcp.py 用一次性 SQLite 和真实 stdio 跑 10 个测试，覆盖工具发现、过滤、非法参数、无权 ID、描述截断、连接期间移除成员、停用账号、staff 权限和工单记录不被修改；服务器 stdout 承载协议，诊断应写 stderr。
- 🔗 **客户端配置**：Claude Desktop 等支持本地 stdio 的 host 通过 mcpServers 条目配置 command、args 和 env；command 指向虚拟环境的 Python 绝对路径，args 指向 server.py 绝对路径，env 设置 SUPPORTDESK_MCP_USER_ID。该条目应合并进现有 mcpServers，不能覆盖其他服务器；host 可能从不同工作目录启动，因此绝对路径很重要。
- ⚠️ **提示注入与数据暴露**：工单描述是客户可控文本，可能包含针对助手的指令，包括调用无关工具；工具描述中的警告本身不是提示注入防御。实验应使用虚构数据并限制 host 的其他能力，把返回文本当作待摘要材料；使用真实工单时要谨慎选择返回字段，因为这些内容会进入 host，并可能传给模型提供方。
- 🏢 **团队共享与 Obot**：Obot 的 MCP Gateway 提供认证、访问策略、工具调用审计日志和 MCP 服务器目录，支持自托管与托管选项；网关可管理对工单服务器的访问，但 Django 仍须决定已认证调用者能读哪些工单。把服务器加入目录不会自动带入工作区成员规则，需要把经验证的身份映射到 Django 用户；本示例是本地 stdio，接入 Obot 属于额外部署和身份集成，若改为 HTTP 服务应从认证令牌派生调用者身份并传入同一组受限查询函数，且测试不同调用者因成员关系不同而得到不同结果。
- 🛠️ **写操作边界**：未来增加回复工单工具时，应把写操作放在应用服务中检查调用者、校验回复并记录发送人；向客户发消息应是独立显式操作，并为其设计确认与重试行为，而不是把写入混进当前只读查询工具。

### [获取失败](https://labs.quansight.org/blog/introducing-pizzlies?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

无法总结：获取内容失败，状态码 429。

### [通过 API/CLI 管理 feincms3 网站 - Matthias Kestenholz](https://406.ch/writing/managing-feincms3-websites-through-the-api-cli/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

feincms3-api 为 feincms3 站点提供基于 API/CLI 的内容管理能力，并配套 feincms3-api-cli 及多个面向实际工作流的 skill，让技术用户和 agent 能通过命令行完成内容编辑、审查、翻译和占位内容生成；它复用 Django admin 的表单与权限，支持页面树、内联 CMS 插件、文件上传和短期令牌认证，已在法律文档更新、SEO 改进、多语言翻译等场景中投入使用。

- 🚀 **工具发布**：推出 feincms3-api 与 Python 编写的 feincms3-api-cli，为 feincms3 站点增加 API/CLI 管理方式，并已能支持实际工作。
- 🧩 **资源配置**：通过 `ContentAPI` 注册 `PageResource` 和 `ObjectResource`；`PageResource` 基于 `TreeResource` 支持页面树，`ObjectResource` 可编辑对象及其经 admin inline 关联的 CMS 插件等内容。
- 🛡️ **权限复用**：API 复用 Django admin 的表单与权限，admin 中允许的操作才允许通过 API 执行，不额外扩大权限范围。
- 📦 **文件上传**：透明支持文件上传：文件先进入暂存区，在关联到真实文件字段后再移动到目标位置。
- 🔑 **令牌认证**：当前使用短期令牌认证，支持只读和读写模式；令牌可通过管理命令或直接在 Django admin 中生成。
- 💻 **CLI 与 Agent**：`feincms3-api-cli` 封装服务端 API 并处理不同站点的认证，便于 agent 使用；暂未排除 MCP 支持，但需要 ASGI，CLI 对技术用户已足够。
- 🛠️ **占位内容**：`feincms3-dummy-content` skill 根据网站结构和主题生成比 lorem ipsum 更可用的内容，但生成内容应在真实内容开始制作后删除。
- 🔍 **内容审查**：`feincms3-review` skill 检查内容错误、失效链接和术语不一致等问题，目标是给编辑提供改进提示，而不是把内容改成 AI 生成的空泛文本。
- 🌐 **翻译支持**：`feincms3-translate` skill 可翻译整棵页面树、部分模型或子集，并帮助发现不同语言文本长度导致的布局问题。
- ✅ **实践状态**：该工具已用于更新网站法律文档、应用 SEO 改进、翻译内容以及展示某绘图插件的所有可能变体；使用 `django-content-editor` 的项目已可上手，文档可查。

### [Ponytail 真的让代码变得更好了吗？ - YouTube](https://www.youtube.com/watch?v=Sfiu7rnLGj0&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

提供的正文实际是 YouTube 页脚导航与版权信息，包含站点链接、Test new features、NFL Sunday Ticket 及 © 2026 Google LLC，未包含任何技术文章、产品发布或功能机制，故不能据此形成技术周刊摘要，只能确认页面级信息。

- 📝 **内容属性**：文本为 YouTube 页脚导航与版权信息，不是可摘要的文章正文，缺少技术主题、版本或发布信息。
- 🔗 **导航链接**：包含 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works 等站点入口，原文均无进一步说明。
- 🧪 **测试功能入口**：出现 Test new features 链接，但原文未说明测试功能名称、版本、适用范围或工作机制。
- 🎯 **订阅入口**：出现 NFL Sunday Ticket 链接，原文未提供产品细节、价格、地区限制或上线状态。
- 📝 **版权声明**：页面标注 © 2026 Google LLC，未给出文章作者、发布日期或技术内容。

### [为 FastAPI 构建管理面板：使用 SQLAdmin - YouTube](https://www.youtube.com/watch?v=vqFmnDSsbSM&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

提供的正文仅为 YouTube 页脚导航、版权与政策链接等站点信息，未包含任何可整理的文章正文或技术内容，因此无法生成关于产品发布、功能机制或版本变化的技术周刊摘要。

- ⚠️ **内容缺失**：原文只有 About、Press、Copyright、Terms、Privacy 等页脚链接及 © 2026 Google LLC 版权声明，没有可提炼的技术主题、版本号或功能说明。

### [保护 Python 项目免受供应链攻击](https://astral.sh/blog/securing-from-supply-chain-attacks?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

文章面向使用 GitHub 和 GitHub Actions 的 Python 项目，梳理供应链攻击加固策略，重点防范依赖维护者账号或 CI 被攻破后发布恶意版本，以及依赖分发服务器、平台或凭据被攻破导致文件被替换。核心是在固定版本之上做哈希固定：对每个可安装文件记录并校验 SHA-256；同时用 Git SHA 固定 Actions、Trusted Publishing、审批环境、zizmor、依赖冷却、工具与脚本锁文件，并在合适时禁用源码构建，以降低恶意发布、凭据窃取和中间人攻击风险。

- 🛡️ **威胁与分层**：文章将近期供应链攻击归纳为两类：依赖维护者账号或 CI 被攻破后发布带恶意代码的新版本；分发依赖的服务器、平台或凭据被攻破。固定具体版本可挡新恶意版本，但 PyPI 允许发布后 14 天内向现有 release 追加文件，GitHub Actions 的 tag 也可被强推改写，因此还需哈希固定。
- 📦 **锁文件哈希**：uv 的 lockfile 记录所有可安装文件的哈希，安装前校验下载内容是否匹配；这甚至可防 PyPI 或 GitHub 托管被攻破以及伪造 TLS 的中间人攻击。前提是索引持续提供哈希，PyPI 和主要商业仓库满足这一点。
- 🔗 **Actions 按 SHA 固定**：GitHub Actions 的 `v7.0.1` 等 tag 可变，应改用提交 SHA，例如 `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`；可用 `pinact` 转换，用 Dependabot 或 Renovate 更新哈希，并配置 GitHub 仅允许已固定的 Action 运行。还要检查 Action 下载的二进制是否被传递性哈希固定；正在推出的 GitHub Actions lockfile 尚无完整工具支持，会覆盖 Action 对其他 Action 的依赖。Git SHA 仍基于 SHA-1，有已知弱点，但 GitHub 已部署防护，Git 3.0 将为新仓库切换到 SHA-256。
- 🧩 **二进制哈希校验**：从 GitHub Releases 或 S3 等下载二进制后，运行前必须校验 SHA-256；文章以 `uv` 0.13.8 为例，给出 Bash `sha256sum -c`、Python 3.11+ `hashlib.file_digest` 和 TypeScript `@actions/tool-cache` 加 `node:crypto` 的写法，示例哈希为 `5acfd9177cfecf0bf87578f059728215ccc884388988f55f7a65041b57387d91`。包装其他工具的 Action 可内嵌已知版本的哈希文件。
- 🔑 **PyPI 可信发布**：传统上传会在 CI 中保存长期凭据，易被窃取；Trusted Publishing 让 PyPI 绑定仓库、工作流和环境，发布时由 GitHub OIDC 证明来源，生成短期、最小权限凭据。示例在 `publish` job 设置 `environment: pypi` 和 `permissions: id-token: write`，再用 `uv publish`。
- 🏢 **发布审批**：多成员项目可用 GitHub Actions environment 限制发布，要求审批并禁止自审批，降低单个账号或凭据被攻破后的影响。
- 🧪 **CI 安全 lint**：建议用 `zizmor` 检查 CI 安全最佳实践，包括可变 tag 的 Actions、缺失 Trusted Publishing，以及 `pull_request_target`、`workflow_run`、`issue_comment` 等高风险触发器。
- 🗓️ **依赖冷却**：PyPI 通常在 24 小时内移除绝大多数恶意软件报告，依赖冷却可让扫描方先发现恶意 release。uv 可设 `exclude-newer = 3d`，用 `exclude-newer-package` 对 `tqdm` 指定日期或对 `markupsafe` 设为 `false` 覆盖；Dependabot 用 `cooldown.default-days: 3`，Renovate 用 `security:minimumReleaseAgePypi`。
- 🛠️ **CI 工具锁定**：CI 中 `uvx <tool>` 若工具或其依赖发布恶意版本，可能接管 CI 并窃取凭据。应把工具锁进依赖组并哈希固定：先 `uv add --group nox nox`，再把 `uvx nox -s mylintcommand` 改为 `uv run --only-group nox --isolated nox -s mylintcommand`。该方式要求 `uv.lock` 与 `pyproject.toml` 同步，可用 `--locked` 或 `UV_LOCKED=1` 强制检查，GitHub Actions 可在工作流顶层设 `env: UV_LOCKED: 1`。
- 📝 **脚本锁文件**：PEP 723 内联依赖脚本默认解析最新传递依赖；`uv lock --script foo.py` 会生成 `foo.py.lock`，记录依赖 pin 和哈希，之后 `uv run foo.py` 使用锁定依赖。`--locked` 与 `UV_LOCKED=1` 同样适用。
- ⚠️ **源码构建风险**：Python 包有 sdist 和 wheel；无匹配 wheel 时 uv 会执行 sdist 的构建后端，构建后端及其依赖目前需手动哈希固定，且构建发生在关键位置。若依赖和部署允许，可设 `no-build = true` 禁用源码构建；需单独允许某些包时用 `no-binary-package` 豁免，例如 `foo`。文章强调这是纵深防御，不适合所有项目。

### [将 Python 编译为 SASS - Aryan V S](https://a-r-r-o-w.github.io/blog/00006_compiling_python_to_sass/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

文章介绍作者构建的 pycubin：一个面向 Blackwell（sm100）的最小 Python 到 SASS 玩具编译器，可绕过 MLIR、LLVM/NVVM、PTX 和 ptxas 直接生成可由 CUDA 驱动加载的 cubin，并通过逆向最小 ELF、SASS 编码和调度字段实现 saxpy、自动向量化与基准测试。

- 🚀 **项目发布**：作者发布 pycubin，一个面向 Blackwell（sm100）的 Python-to-SASS 玩具编译器；示例中可直接用 @jit 定义 saxpy 内核并以 grid 形式启动，最终生成 cubin 交给 cuModuleLoadData 和 cuLaunchKernel。
- 🧩 **最小 cubin**：文章用 cuModuleLoadData 作为 oracle 逐节删除 ELF 内容，确认最小可用 cubin 需要 .shstrtab、.strtab、.symtab、.note.nv.tkinfo、.note.nv.cuinfo、.text.saxpy、.nv.constant0.saxpy、.nv.info.saxpy 和 .nv.info；其中 .nv.info.saxpy 至少需要 EIATTR_KPARAM_INFO（0x17）与 EIATTR_PARAM_CBANK（0x0a），参数从 c[0x0][0x380] 开始，.nv.constant0.saxpy 至少为 0x3a0 字节，.nv.info 还需保留 EIATTR_REGCOUNT（0x2f）。
- 🧪 **SASS 逆向**：作者用 ptxas 生成真实编码、用 nvdisasm 观察反汇编，通过逐位翻转 FADD 和 LDG.E 推断 Blackwell SASS 字段：位 0-11 为 opcode，位 12-15 为 predicate，位 16-23 为目的寄存器，位 24-39 为源寄存器，位 62/63 与 72/73 含 abs/neg 修饰，位 77-80 为 .SAT/.RM/.RP/.FTZ，LDG.E 的位 73-75 选择 8/32/64/128 位访问宽度；实现上可为每种指令取 128 位模板并覆盖寄存器、立即数和调度位。
- ⚙️ **调度机制**：位 105-127 编码调度信息：delay（105-108）表示下一条指令前等待的周期数，b109 作用未明，out_slot（110-112）是 load 完成时信号的依赖槽，in_slot（113-115）用于保护异步读取地址寄存器的内存操作，wait_mask（116-121）是等待槽位掩码，122-127 保持 0；ALU 通常需 4-5 周期，predicate 供 branch 需 13 周期，pycubin 对分支及目标前一条采用保守 delay=15，合并标签首条等待全部 6 个槽。
- 🛠️ **编译流程**：pycubin 直接把 Python AST 降为 SASS 指令列表，不使用 IR；类型注解决定从 c[0x0][0x380] 起的常量 bank 布局，寄存器用 bump 计数器分配，表达式临时值在语句末归还 free list，64 位指针按偶寄存器对齐、128 位向量按 4 寄存器对齐；不支持寄存器溢出，寄存器耗尽即编译失败。参数、常量和 gid() 按需懒加载到 prologue，if 和循环用 BSSY/BSYNC 加 @!P0 BRA，最后调度并回填符号标签的相对偏移。
- ⚡ **自动向量化**：对 i=gid(); if i<n 的简单 elementwise 形状，pycubin 自动把 AST 改写为每线程处理 4 个元素，使用 LDG.E.128/STG.E.128 与步长 0x10，并用 while 尾循环处理余数；在 B200 上，标量 vector add 约 3.8 TB/s，向量化版本与 torch.add 达到约 6.9-7.0 TB/s，接近约 8 TB/s HBM3e 峰值利用率；小于等于 2^20 时测量主要受主机端 launch 调度延迟限制。
- ⚠️ **限制与展望**：该项目是玩具编译器，缺少 IR、寄存器溢出和完整指令/调度覆盖，SASS 编码未公开且随架构变化；作者认为这类探测未文档化字段、迭代指令布局与调度的机械可验证循环适合由 AI agents 持续执行，从而更接近硬件物理极限。

### [Django 竞态条件：唯一性约束 · Better Simple](https://www.better-simple.com/django/2026/11/19/race-conditions-unique-constraints/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

本文以 Django 与 PostgreSQL 为例，讨论唯一约束场景下的并发竞态处理：当唯一约束包含未出现在 ModelForm 字段中的外键（如 Project 的 organization）时，表单校验会跳过该约束，重复数据在保存时抛出 IntegrityError 并返回 500。文章给出了三种做法：在表单层补全校验；在保存层捕获约束冲突；改用异常驱动的表单校验。同时介绍了用 racing() 辅助函数编写竞态单元测试的方法。

- 🎯 **问题场景**：Organization.slug 唯一，Project 上定义了 (organization, slug) 的 UniqueConstraint；先后提交重复 slug 时，OrganizationForm 能正常报错，但 ProjectForm 因 organization 不在 Meta.fields 中而不校验该约束，数据库抛出 IntegrityError 导致 500。
- 🧩 **表单补全校验**：重写 ModelForm.validate_constraints，用 exclude = self._get_validation_exclusions() - {"organization"} 把外键从排除项中移除，再调用 self.instance.validate_constraints(exclude=exclude)，并通过 _update_errors 把 ValidationError 并入表单。
- 📝 **定制错误文案**：在 UniqueConstraint 上设置 violation_error_code="project_slug_taken" 与 violation_error_message，之后可用 get_violation_error_message() 和 violation_error_code 复用统一的提示语和错误码。
- 🛡️ **捕获约束冲突**：校验通过后仍可能有并发请求，因此需把 form.save() 包在 transaction.atomic() 保存点中并 try/except IntegrityError；用 error.__cause__.diag.constraint_name 与约束名比对，命中则 form.add_error(None, ValidationError(...))，否则重新抛出。保存点保证失败插入后请求仍可继续使用数据库。
- ⚠️ **双写错误之弊**：该方案需要在 is_valid() 和 save() 两处添加表单错误，在 CBV 中 form_valid 仍可能走到 form_invalid，行为不常见且容易遗忘。
- 🔄 **异常驱动校验**：定义 FormIsInvalid 异常，重写 is_valid() 使校验失败即抛出，save() 在捕获目标约束的 IntegrityError 时先 add_error 再抛 FormIsInvalid；视图简化为 try/except FormIsInvalid。作者指出这不太符合 Django 习惯，内置 CBV 无法开箱即用，需要小幅改造。
- 🧪 **竞态测试**：racing(form_class) 动态生成表单子类，在 is_valid() 通过后立刻插入同名 slug 的 "Competitor" 项目制造冲突；测试中可用 as_view(form_class=racing(ProjectForm)) 或 mock.patch.object 替换表单类，并用 assertFormError 断言非字段错误。
- 🔮 **后续与诉求**：下一篇讲用锁强制业务约束；作者建议为 ModelForm 提供公开 API 以替代调用私有方法 _get_validation_exclusions()，并推动重复键错误抛出 IntegrityError 子类，呼吁为对应 feature request 投票。

### [TLX.ops：连接内核研究与真实世界性能 - PyTorch](https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

TLX.ops 是面向 GPU 高性能 kernel 的可复用实现库，把原本高度依赖架构、张量形状与工作负载的 SOTA TLX kernel 整理成可 fork、可组合、可直接调用的目录，覆盖 GEMM（含低精度与 grouped 变体）、attention、MoE、normalization 与融合算子，并以来自真实负载、持续演进的 shape 列表作为正确性、性能与编译时验证的“性能契约”。文章以 NVIDIA Hopper/Blackwell 与 AMD MI300x/MI350x 上的四个 GEMM 和一个 LayerNorm 为例，从第一性原理拆解架构特性如何决定 kernel 结构，演示的 GEMM 相对 cuBLAS/hipBLASLt 最高取得 1.4x 加速，同时提供 µTLX 让 stock Triton 也能使用这些能力。

- 🚀 **库正式可用**：TLX.ops 将架构特定的 SOTA TLX kernel 转为可复用实现，catalog 覆盖 GEMM（含低精度与 grouped）、attention、MoE、normalization 和融合算子；ML 工程师只需 `from triton.tlx.ops import mm as tlx_mm` 即可调用，kernel 工程师可基于组织良好的代码库 fork、构造变体或贡献新实现。
- 📈 **性能结果**：演示的 GEMM kernel 相对厂商库 cuBLAS/hipBLASLt 最高 1.4x：Blackwell 最高 1.15x、Hopper 最高 1.22x、MI350x 最高 1.4x、MI300x 最高 1.24x；未特别说明时聚合加速比为各 shape 加速比的几何平均，“up to”指单 shape 观测到的最大值。
- 🎯 **工作负载驱动的性能契约**：benchmark shape 不被当作静态展示，而是持续演进的优化目标，形成对正确性、性能和编译时质量的长期承诺，用于指导 kernel 优化、验证与回归检测。
- 🧩 **Blackwell 异步流水**：`tcgen05` MMA 异步执行、累加器位于 TMEM（每 SM 256 KB），由不同 warp 分别负责操作数加载、MMA 发射与 epilogue；`tlx.tcgen05_commit` 在 MMA 完成时异步置位 `tmem_full`，有两个及以上 TMEM buffer 时 MMA warp 直接在另一 buffer 启动下一 tile，单 buffer 时等待 `tmem_empty`，epilogue 读完最后一个累加器切片即释放 buffer 而不等 TMA 写回。
- 🔗 **CLC 与多 CTA 协作**：Cluster launch control 动态把待处理 tile 分配给空闲 cluster；在 2-CTA FP16 1024×12800×1152 上，异步 commit 使 NCU 测得时长减少 2.2%，CLC 调度相对其直接基线再减少 2.1%。`NUM_CTAS=2` 时每个 CTA 各持 A 行、一半 B 与自己的累加器，`tlx.async_descriptor_load(..., two_ctas=True)` 把两个 CTA 的 TMA 完成路由到 leader 侧 barrier，仅 CTA 0 通过 `tlx.async_dot(..., two_ctas=True)` 发起 `cta_group::2` MMA，`tlx.tcgen05_commit(..., two_ctas=True)` 把完成通知多播给两个 CTA；leader-only 协议消除每 K 步的 CTA 同步，动态指令减少 4.2% 而性能基本不变。
- ✅ **确定性 Split-K**：工作负载中 38% 的 shape 其 128×128 输出 tile 数少于 SM 数且多数 K ≥ 100000；split-K 将 K 切成 S 段生成 S × num_mn_tiles 个独立工作项交由 CLC 调度，每段把 FP32 部分和写入独立 workspace slab，再由 `_reduce_k_kernel` 以固定顺序累加并转换到输出 dtype，从而在没有原子归约的前提下保证 run-to-run 确定性。
- 🛠️ **Blackwell 形状特化**：极高的输出（如 32768×1024×1152）保留 `GROUP_SIZE_M=NUM_CTAS=2` 以复用 A 并让 B 常驻 L2；422 个 shape 中有 200 个 A 为列主序，TMA descriptor 使用转置视图并由 `tlx.local_trans` 直接喂给 MMA 免拷贝；256×256 的极小 split-K 输出改用 32×32 归约块，使归约 CTA 从 4 个增至 64 个；M/N > 4 且 K ≤ 1.5·min(M,N) 的带宽受限形状偏好 256×128 tile，以更小累加器换取两个 TMEM buffer；`NUM_MMA_GROUPS=1` 时 A、B 共享一个按事务字节数计数的 full barrier；非 2 的幂 N 拆成 POT 片段（如 208=128+64+16），相邻片段共享 TensorCore collector 中的操作数 A。
- 🧩 **MI350x MXFP8 GEMM**：与 Blackwell 的 TMA warp specialization 不同，MI350x 在每 wave 的指令流内调度 global-to-LDS 拷贝、LDS 读与 MFMA；kernel 用八个 wave 分两组交替执行 `mfma` 与 `mem` 阶段，`tlx.warp_pipeline_stage` 插入条件屏障使两组错开一个阶段，`s_setprio` 给 mem 阶段更高硬件调度优先级。256×256 输出按左上→左下→右上→右下顺序执行四个 128×128 `tl.dot_scaled` 象限，每块操作数半 tile 有独立双槽 LDS ring，用 `tlx.buffer_load_to_local` 从全局直写 LDS 不经寄存器，512 字节 E8M0 scale atom 与 16 KiB FP8 数据同属一个异步 commit group；refill 提前六个子步发起，由 `tlx.async_load_wait_group(5)` 控制未完成拷贝组，`tlx.amd_sched_barrier(0)` 约束编译器保持 LDS 读先于后续全局 refill。
- ⚡ **scale 字节重排**：每条 lane 的 32 位 scale 寄存器保存行距 32 的四个 E8M0 字节，对应一次 16 行 MFMA repeat；使用 `sf_layout="cublas_blocked"` 时四个字节在 LDS 中相隔 128 字节，需要四条 `ds_read_u8` 加一条 `v_perm`。`prepare_scales` 把每个 512 字节 atom 按 K-major 存放（字节 (r,c) 映射到 (r mod 32)·16 + c·4 + ⌊r/32⌋），使所需四字节连续，用单条 `ds_read_b32` 替代，`tlx.local_reinterpret` 暴露该布局，再由 `tlx.local_load` 直接落到 MFMA scale 寄存器布局，避免经共享暂存做 `convert_layout` 而可能与相位错开的 wave 组产生竞争。
- 🧩 **Hopper GEMM**：Hopper 有 TMA、warp specialization 与异步 WGMMA 但无 TMEM：单个 4-warp group 累加 128×256 FP32 tile 需每线程 256 个寄存器，超过 255 上限，因此改为一个 TMA producer warp group 加两个 consumer warp group（`replicate=2`）各持一半行，A 槽单次 arrive 释放、共享 B 槽需 `arrive_count=2`；用 `tlx.async_dot_wait(1)` 允许一个 WGMMA 留在飞行中再释放上一阶段 buffer，并使用无 CLC、无 2-CTA 的静态 persistent grid。skinny M（M ≤ 64）改用 swap-AB 计算 Cᵀ = Bᵀ Aᵀ，7×16384×4096 从 84.8 µs 降到 78.6 µs（cuBLAS 为 81.7 µs）；706×256×20992 组合更小输出 tile 与限制在一波 CTA 内的确定性 split-K，延迟从 188 µs 降至 34.9 µs。
- 🧩 **MI300x GEMM**：MI300x 每 lane 直连 LDS 拷贝最多 32 位、每 CU 仅 64 KiB LDS，因此调优 kernel 直接把操作数加载到寄存器不做 LDS staging，并依赖 Triton 两阶段软件流水与 BlockPingpong pass 重叠访存与 MFMA。`_fill_plan` 基于实测每 tile 吞吐与 wave 量化成本模型在 direct、split-K、Stream-K 间选择，81 个 shape 的评估中覆盖 55 个（40 个 direct、14 个 split-K、1 个 Stream-K）；7×8192×2048 用 LocalSplitU 在 workgroup 内切 K 并做 LDS 局部归约，性能从 hipBLASLt 的 0.38x 提升到 0.93x；XCD 感知调度按 64 个 workgroup 一组重映射以改善 L2 局部性。
- 🧩 **Blackwell LayerNorm**：N=384 的 BF16 行仅 768 字节，kernel 由合并访存、列填充与加载延迟主导；`_geometry` 决定每行线程数 `TPR`、CTA 内 warp 数 `NW` 与每线程连续元素数 `V`（至多 4），`TPR ≤ 32` 时行归约走 warp shuffle。对连续、16 字节对齐且 M ≥ 4096 的 N=384 输入，`_norm_fwd_384` 把每行表示为三个 128 列 chunk 以避免 512 宽 tile 的 128 列填充，M ≥ 65536 时启用两级 TMA ring（每 stage 三个 32×128 box、24 KiB，共用一个完成 mbarrier），下一块的三次拷贝在当前块等待前发出，`tl.debug_barrier` 保证 stage 可复用。backward 由 `_param_reduce` 以固定顺序归约各持久 CTA 的 FP32 部分 dW/dB，128×384 上为 5.228 µs，对比 Quack 的 18.412 µs（3.52x）。
- 💡 **归一化与块量化融合**：Blackwell MXFP8 API 对兼容的 BF16 N=384 输入默认融合归一化与量化，通用融合路径覆盖 N ≤ 256 或 N ≤ 512 且 M ≥ 4096；其他形状先归一化再量化，若不需要中间 BF16 输出则省去一次写回与读取。双 scale 输出时每个 32×32 块的最大绝对值生成一个 E8M0 scale，同一块可同时服务特征归约与行归约 GEMM，scale 在 MMA scale 张量中按行重复、在 cuBLAS blocked scale 张量中按列重复，两种缓冲均按块缩放 GEMM 消费的 packed 布局输出并共享一份 E4M3 payload；packed `cvt` 指令用 `ue8m0x2`（Blackwell 新增）转 scale、`e4m3x2` 转数据，8192×384 上为 6.461 µs，对比 Quack 的 8.653 µs（1.34x）。
- 📦 **µTLX 兼容 stock Triton**：TLX 在 fbtriton 中开发，µTLX 借助 Triton 的 Plugin Extension 基础设施把 TLX 能力带给 stock Triton：运行时从原生库 `libutlx.so` 注册 TLX dialect、其 lowering 与额外编译器 pass，无需改动 stock 编译器，同时提供把 tlx 增强带到 `@triton.jit` 代码的 Python 前端改动。µTLX 已发布到 PyPI（`triton-utlx` 或 `triton-utlx-rocm`），stock Triton 3.7 及以后版本可在运行时加载 out-of-tree 插件。
- 🔮 **面向 kernel 编写 agent**：TLX.ops 将持续保持源码的符号化与结构一致性，使 agent 更易理解、修改与生成 kernel；后续文章将介绍 TLX-agents，以实现 kernel 库与 kernel 编写 agent 之间的协同演进。

### [你的模型就是一个依赖项 · César Soto Valero](https://www.cesarsotovalero.net/blog/your-model-is-a-dependency.html?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

文章主张把大语言模型当作软件依赖来治理：模型没有源码、没有语义化版本，还有退役日期，但仍可套用软件供应链的成熟做法。作者以从借款人季报中抽取 EBITDA、净负债等字段的 covenant 抽取流水线为例，指出一次 LLM 调用真正的依赖远不止「模型」一项；他还提出 pin、test、inventory、debloat、verify、exit 六项习惯，并附上可改造的代码。其背景是 2026 年对 26 家系统重要性银行的基准显示，不到一半拥有集中式、基于工具的 AI 清单，46% 在过去 12 个月遭遇过 AI 相关事件；而美国的 SR 26-2 已明确把生成式与 agentic AI 排除在模型风险指引范围外，DORA 则自 2025 年 1 月起适用，因此金融机构更需要用既有的软件供应链框架自行定义良好实践。

- 🧩 **模型作为依赖的三种异常**：与普通库不同：同名可能对应不同模型（有研究追踪 GPT-4 识别素数的准确率，从 2023 年 3 月的 84% 降至 2023 年 6 月的 51%）；同一权重下计算可能变化（2025 年 8 月至 9 月初，Claude 出现三起基础设施 bug：请求被误路由到配置了更长上下文窗口的服务器、TPU 配置错误损坏输出 token、近似 top-k 选择的编译器 bug 可能丢掉最可能的 token）；同一请求可能得到不同答案（Thinking Machines 以 temperature 0 向一个开放模型发送同一 prompt 1000 次，得到 80 种不同补全，原因是请求落入的 batch 取决于服务器负载，而矩阵乘与注意力的 GPU kernel 在不同 batch 大小下并非逐位一致；batch-invariant kernel 可让 1000 次结果完全一致，代价约为 1.6 倍运行时间）。托管模型能 pin 名称、在提供方保证时可 pin 权重，但 pin 不住计算，temperature 0 不是 lockfile，任何快照变更都应当作大版本升级处理。
- 🔑 **锁定整个闭包**：先弄清提供方的版本语义：Anthropic 在 4.6 代之前，`claude-sonnet-4-5-20250929` 是固定快照而 `claude-sonnet-4-5` 是移动别名，从 4.6 代起无日期 ID 本身就是固定快照；OpenAI 同时提供 `gpt-5` 这类移动名与 `gpt-5-2025-08-07` 这类带日期快照。lockfile 除模型 ID 外还应锁 region、params、prompt 的 sha256、output schema 哈希、实际调用的 MCP 工具（名称、描述与 inputSchema 的指纹）、embedding 模型与索引快照、gold set、fallback 的 commit SHA。CI 与启动时校验，`MIN_RUNWAY` 让退役日期在到期前 90 天变成构建失败，工具指纹则防住 MCP server 在你批准后偷改定义（即 rug pull 与 tool poisoning）。研究显示 243 个开源仓库中的 1262 次 prompt 变更只有 21.9% 写进了 commit message。
- 🧪 **用统计方法验收升级**：每条 gold item 跑多次并记录稳定结论（如 5 次中至少 4 次正确），再用 McNemar 精确检验做配对比较，只看两版本判断不一致的条目。40 项修复配 12 项回归时 gate 不拒绝，但会按名字返回这 12 项供上线前人工复核；反过来 10 项修复配 30 项回归时，凭运气出现这么多回归的概率约 0.1%，直接拒绝。发布流程为离线 gate、线上流量影子运行（只比对输出、不采用）、带完整人工复核的 canary，最后才正式晋升；另一条并行路径是每日探针加控制图，用于发现 pin 住的 ID 之下服务栈的漂移。
- 📦 **维护 AI 物料清单**：CycloneDX 1.7 已有 `machine-learning-model` 组件类型，支持 modelCard 与 externalReferences，并把数据集作为 data 组件。示例 AI-BOM 覆盖主模型、embedding、带 SHA-256 的开源 fallback 与 gold 数据集，并在 CI 中由 lockfile 生成以免与实际运行漂移；有了每个版本一份 BOM，`who_uses(name, version)` 就能把 Log4Shell 式问题变成一个函数调用。这也对上 DORA 对第三方 ICT 服务合同登记册的要求：登记册说明有哪些合同，AI-BOM 说明哪些系统依赖这些合同交付的东西；自 2025 年 8 月 2 日起，欧盟市场的通用目的 AI 模型提供方必须向下游提供能力与局限文档，应索取、纳入版本并在 BOM 中链接。
- ⚙️ **给 Agent 的工具减肥**：每个接入工具的名称、描述与 schema 都会进入模型上下文。Anthropic 报告 5 个 MCP server、共 58 个工具在对话尚未开始时就消耗约 55,000 token，改为让模型按需搜索工具后 token 用量降 85%，某模型在其 MCP 评测上的准确率从 49% 升到 74%。做法与 Java 依赖膨胀研究一致：在生产中记录每次工具调用，在足够长的窗口内找出从未被调用的已声明工具并从 lockfile 移除。参考数据是 Maven 生态 723,444 条依赖关系中 75.1% 属于已声明但构建或运行并不需要，且项目增加依赖远多于删除。
- 🛡️ **验证加载的内容**：经典供应链攻击在模型侧都有对应物：slopsquatting 指代码生成模型编造包名、攻击者抢先注册，576,000 个代码样本中 19.7% 引用的包并不存在；Hugging Face 以 `author/model` 寻址，作者账号删除后名字可被重新注册，Unit 42 发现 Google Vertex AI 与 Azure AI Foundry 仍提供这类可复用名称的模型，重新注册者可在部署端点上执行代码；pickle 格式反序列化时可执行任意代码，应改用只存张量的 safetensors；数据投毒方面，迄今最大规模预训练投毒实验显示 250 篇恶意文档就足以在 6 亿至 130 亿参数模型中植入后门，权重无法扫描，因此来源比检查更重要。防御沿用软件做法：`revision` 固定 commit SHA 而非 `main`、`allow_patterns` 拒绝 pickle 权重、校验文件集与 sha256、扫描后从内网镜像提供，发布方签名时再用 OpenSSF 模型签名工具验签。
- 🗓️ **提前规划退出**：Anthropic 承诺公开模型退役前至少 60 天通知；OpenAI 于 2026 年 6 月 11 日宣布 GPT-5 与 o3 等快照将于 2026 年 12 月 11 日关停，而 GPT-4.5 preview 从弃用通知到关停只有三个月。也可能毫无排期：2026 年 6 月 Anthropic 为遵守美国出口管制暂停所有客户对两个新发布模型的访问，7 月 1 日管制解除后恢复；欧洲系统性风险委员会警告领先 AI 提供方集中在欧盟之外带来战略依赖。DORA 要求对支撑关键或重要功能的 ICT 服务具备有文档且经测试的退出策略，实践上即薄提供方抽象、能通过同一 gate 的 fallback，以及以影子模式运行 fallback 的退出演练。切换成本差异明显：prompt 与 LLM 快照只需重跑 gate（后者还要复查校准与阈值），工具服务器要重测并批准新定义，embedding 模型最黏，需双索引并行重嵌入全部语料并重建索引。
- 🏢 **银行不应等待**：2026 年 BCG 对 26 家系统重要性银行的基准显示，不到一半拥有集中式、基于工具的 AI 清单，46% 在过去 12 个月发生过 AI 相关问题或事件，96% 的银行仍用既有风险框架管理 AI 风险。监管留出了空间也留下了责任：美国监管机构于 2026 年 4 月以 SR 26-2 取代 SR 11-7，并明确把生成式与 agentic AI 排除在范围外；欧盟 AI Omnibus 把独立高风险系统（含个人信用评分）的义务推迟到 2027 年 12 月 2 日，而 DORA 自 2025 年 1 月起已生效。软件供应链管理是最贴合 LLM 的既有框架，工程师与风险团队本就共用这套词汇。

### [在标签页中训练：浏览器中的 PyTorch、JAX 和机器学习编译器 | Notebook.link](https://notebook.link/blog/train-in-your-tab/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

QuantStack 的 Anutosh Bhat 展示了在 JupyterLite 中把 PyTorch、JAX、TorchInductor、TorchAX、XLA、Turbine 和 IREE 连同编译器与运行时一起带入浏览器的工作：从 eager 执行到编译后的 CPU 与 WebGPU 训练，计算在用户本机完成，服务器只提供静态应用、包、数据集和模型权重。这一进展使浏览器中的 Python 机器学习从演示走向可编辑、可重新编译的 notebook 工作流，但仍有多项 WebGPU 集成处于下游分支和实验阶段。

- 🚀 **浏览器内训练**：JupyterLite 中可直接导入 PyTorch、定义模型、训练并预测，也可把同一计算切到 WebGPU；框架、编译器和运行时均在浏览器内执行，服务器只提供静态资源。整套能力基于 emscripten-forge 分发的 WebAssembly conda 包。
- 🧩 **编译执行底座**：Xeus-Cpp/Clang-Repl、llvmlite/Numba 与 MLIR 提供浏览器内交互编译；CPU 路径将 C++/LLVM IR 生成为 Wasm 对象，由浏览器内 LLD 链接为 side module 并动态加载，无需原生编译器子进程。MLIR 卷积示例约比简单 NumPy 参考快 62 倍、比向量化 NumPy 快 1.8 倍。
- 📦 **PyTorch CPU 移植**：构建 PyTorch C++ 库与 Python 绑定，支持 wasm32 和 wasm64 且不依赖 pthreads；处理 Wasm 异常模式、BLAS/LAPACK 调用约定和原生进程/线程初始化假设。当前维护十余个补丁，建立 eager、TorchInductor 与 TorchAX 三条 CPU 路径。
- ⚙️ **TorchInductor 路径**：流程为 PyTorch → TorchDynamo → TorchInductor → 生成 C++ → 浏览器内 Clang → Wasm 对象 → 浏览器内 LLD → Wasm 共享库 → 动态加载执行。集成内置 in-process Clang/LLD 服务，生成的 C++ 可在 notebook 中检查。
- 🔄 **TorchAX 与 JAX**：TorchAX 将受支持的 PyTorch 计算接入 JAX/XLA，再经 LLVM 生成 Wasm 在 CPU 执行，并可导出 StableHLO。JAX 端口支持追踪、编译、自动微分和迭代数值负载；XLA 维护者建议 Wasm 后端改动留在下游，后端无关修复继续上游。
- 🌐 **IREE WebGPU**：IREE 用 Flow、Stream、HAL、VM 方言组织计算、异步执行、设备缓冲和主机控制，并打包为 .vmfb；浏览器中 VM 编译为 Wasm，CPU 张量计算为 Wasm 函数，GPU 为 WGSL 着色器。PyTorch 经 Turbine/Torch-MLIR 进入 IREE，再走 SPIR-V → Tint → WGSL → IREE WebGPU runtime；WebAssembly/WebGPU 支持仍标记为 experimental。
- 🛠️ **异步与设备适配**：Python 与 WebGPU 集成同处一个 kernel Worker，通过显式依赖、完成栅栏和事件循环等待 GPU，不需要 SharedArrayBuffer、额外 GPU Worker、COOP/COEP、JSPI 或 Asyncify；权重、优化器状态和中间结果可驻留 GPU。Turbine 分支通过 PrivateUse1 提供 TorchDevice，支持 `model.to("webgpu")` 和 `torch.compile`；当前范围是编译后的稠密张量工作流，通用 eager WebGPU 与分布式执行仍待后续。
- 📊 **MNIST 基准**：同一 3.25M 参数模型、49,152 个训练样本、3 个 epoch、batch 256、FP32、SGD lr 0.05 momentum 0.9；IREE CPU 86.60s、WebGPU 6.86s，约 12.6×；32 次驻留输入 warmed update 为 4.570s 对 0.370s，约 12.4×；测试准确率均 96.8%。结果来自 Apple M5/16GiB/Chrome 157/wasm64 的单次本地运行，不是通用后端比较；小推理中单图 CPU 1.23ms、WebGPU 1.63ms，batch 256 为 71.5ms 对 3.85ms，GPU 需要足够工作量。
- 🎨 **直接使用编译器**：IREE Python API notebook 在浏览器内编译高斯模糊和 Sobel 边缘检测，与 NumPy 对拍，并让中间图像留在 GPU；IREE PyTorch 指南的 JIT、简单/高级 AOT 导出和动态形状示例已移植到 CPU/WebGPU，导出与编译也可在浏览器前序单元完成。
- 🎯 **可编辑演示**：ExecuTorch playground 的视觉与语音演示被移植为 JupyterLite Python notebook，包括 Real-ESRGAN 超分、MODNet 抠图、Depth Anything V2 深度、D-FINE 目标检测和 Whisper 语音转文字；用户可检查模型、修改前后处理并重新编译运行。
- 📦 **环境复现**：相关包位于 emscripten-forge 的 6x channel，目标为 emscripten-wasm64；示例锁定 python=3.14.3、xeus-python=0.19.1、pyjs=4.1.0、numpy=2.5.4、iree-base-compiler、iree-base-runtime、pytorch=2.15.0a0、iree-turbine=3.10.0、pillow=13.0.0、opencv=5.0.0。可在 Notebook.link 创建 wasm64 环境并启动 JupyterLite 项目。
- 🔮 **后续方向**：计划通过 PJRT 将普通 JAX 执行接入浏览器 WebGPU runtime，并为 TorchAX 的受支持 PyTorch 计算打开 WebGPU 路径；同时探索 ONNX Runtime 的 WebNN execution provider 及 NPU。还需推进上游集成评审、打包与持续浏览器测试、更多模型/设备和微调流程。

### [GitHub - muruhq/muru：面向 WSGI 和 ASGI 应用的路由边缘、控制平面和 Python 运行时，支持零停机发布、流量管理和 Python 感知的进程管理 · GitHub](https://github.com/muruhq/muru?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

Muru 是面向 WSGI/ASGI 应用的路由边缘、控制面和 Python 运行时，由 Rust 边缘接收客户端连接并通过私有链路把请求转发到 Python 工作进程，再由 Rust 控制器将应用作为可并行运行的不可变发布进行管理；其核心意义在于把蓝绿、金丝雀、A/B、预览和即时回滚变成策略变更而非重启，并以同一模型覆盖笔记本、服务器和容器部署。

- 🚀 **版本状态**：Muru 处于 alpha，0.1.0 的预发布版本已上 PyPI，命令和配置可能在版本间变化；0.1.0 面向学习和开发，1.0.0 才是首个生产版本。
- 🧩 **架构机制**：Rust 边缘接受客户端连接，经私有链路将请求路由到 Python worker；Rust controller 管理可并行运行的不可变 release，新 release 可在不同 Python 版本上先启动，就绪后再切换流量。
- 🔄 **零停机发布**：蓝绿、加权金丝雀、A/B 分流、预览和即时回滚都是策略变更，不需要重启；金丝雀可由 gate 判定。
- ⚙️ **Python 进程管理**：支持导入检查预加载、worker 组、内存限制、软超时和硬超时、扩缩容以及 free-threaded Python。
- 🌐 **边缘能力**：无需前置 Web 服务器，在边缘提供 HTTP/1.1、HTTP/2、TLS、虚拟主机、静态文件、上传和压缩。
- 🔗 **WSGI/ASGI**：同时支持 WSGI 和 ASGI，可并排挂载，也可在代码中交接。
- 🧠 **AI 代理**：MCP server 让 AI coding agent 将每次变更作为 release 部署、测试、读取 Muru 在失败时的观察结果并回滚。
- 💻 **使用方式**：通过 `uv tool install muructl` 安装，`muructl run app:application` 可在 `http://127.0.0.1:8080` 启动；同一模型支持 `muructl run`、`muructl daemon start` 和 `muructl serve`。
- 📚 **文档与工作坊**：提供文档、功能指南和 JupyterLab 工作坊，可在 Binder 或 GitHub Codespaces 中运行，无需本地安装。
- 📝 **贡献模式**：贡献以需求而非代码形式提出，提交 issue 描述问题和期望行为，由维护者实现被接受的工作；开发设置涉及 `just doctor` 和 `just bootstrap`。
- 📦 **许可**：项目采用 Apache-2.0 许可，详见 LICENSE。

### [GitHub - Tracer-Cloud/opensre：用于 CI/CD 可靠性的开源智能体。· GitHub](https://github.com/Tracer-Cloud/opensre?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

OpenSRE 是面向 CI/CD 可靠性的开源 CLI 智能体，可在自有基础设施和自有模型上运行，自动读取失败运行、关联日志/指标/部署上下文、定位根因并把修复推送到 PR 分支供审查；项目当前处于 Public Alpha，核心工作流可用于早期探索但尚未完全稳定，API 与集成仍可能演进。

- 🚀 **公开 Alpha**：项目定位为开源 CI/CD 可靠性智能体，当前处于 Public Alpha：核心工作流可供早期探索，但尚未完全稳定，API 和集成仍可能演进。
- 🎯 **CI 可靠性**：CI 红灯通常只说明失败而不说明原因或修复方式；OpenSRE 在运行失败时立即调查，读取日志并测试假设，区分 CI 自身导致与代码导致的问题，并把修复推送到 PR 分支供人工审查，同时帮助衡量失败率、开发者耗时和 main 红灯时长。
- 🧩 **核心机制**：失败、告警或提问触发后，自动获取失败检查与 CI 日志、近期提交和部署、相关日志指标与追踪；可选在调用外部 LLM 前脱敏敏感标识；通过工具调用循环跨连接系统推理，输出带证据链的回答，修复根因并推送 PR 分支或建议/可选执行补救，最后可向 Slack、PagerDuty 或 Telegram 发送摘要。
- 🛠️ **安装启动**：macOS/Linux 使用 `curl -fsSL https://install.opensre.com | bash -s -- -gh`，Windows 使用 PowerShell 安装脚本；安装器从 `main` 获取最新构建且无需 sudo；运行 `opensre` 登录，首次启动激活托管模型。
- 💻 **交互式 Shell**：不带子命令运行 `opensre` 会校验账户并启动 REPL，需 TTY 和活跃账户；可用 `/help`、`/status`、`/cost`、`/sessions`、`/resume`、`/compact`、`/new`、`/exit` 控制会话，用 `/integrations list` 和 `/integrations verify` 管理集成，Ctrl+C 取消进行中的回合但不丢失会话状态。
- ⚡ **无头与嵌入**：Headless CLI 可用 `opensre ask "why is checkout-api slow?"` 非交互执行单轮任务，支持 stdin 提示、JSON 输出和工具审批；Python API 通过 `start_embedded_session()` 在进程内驱动智能体，示例以 `accounting_status` 为 `completed` 且未取消作为输出条件。
- 🌐 **生产事件**：不止 CI/CD：同一智能体可连接 EKS、EC2、CloudWatch、Kubernetes、Grafana（Loki、Mimir/PromQL、Tempo）、Alertmanager、Datadog、Slack、GitHub 等，在交互式 Shell 中用自然语言描述事件或将告警路由给它，自动选择日志、指标、Pod 状态和部署历史等工具进行调查。
- 🔗 **60+ 集成**：项目声明连接 60+ 工具，覆盖 Anthropic、OpenAI、Ollama、Gemini、Bedrock 等模型，Grafana、Datadog、CloudWatch、Sentry 等可观测性，Kubernetes、AWS、ArgoCD 等基础设施，MongoDB、PostgreSQL、Redis 等数据库，GitHub、GitLab、Jenkins 等研发工具，PagerDuty、Jira、Alertmanager 等事件管理，Slack、Telegram 等通信及 MCP 协议。
- ⚙️ **部署方式**：提供 OpenSRE Cloud 托管网关、AMI + systemd 网关和自托管容器：Cloud 由组织管理员在 Web 应用配置，登录用户可检查、启动或停止；网关用 `make build-gateway-image` 后 `make deploy-gateway`，仅支持 Telegram 且无 Docker；自托管可部署 `Dockerfile` 到 Railway/ECS/Vercel，选择 `MODE` 并设置 `LLM_PROVIDER` 与 API key，仅网关需共享 Postgres 状态时设置 `DATABASE_URL`。
- 🛡️ **安全与遥测**：以生产环境为设计目标，LLM 提示结构化且可审计，默认本地处理对话记录，不静默批量导出原始日志；第一方产品分析和 Sentry 错误上报可退出，设置 `OPENSRE_NO_TELEMETRY=1` 可快速禁用。
- 📈 **社区与许可**：采用 Apache 2.0 许可证，社区共建并提供 good first issue 与贡献指南；仓库当前约 18k stars、2.4k forks、70 watchers、4,470 commits。

### [GitHub - baidu/Unlimited-SVG：无限 SVG 作品：Trace On — 将视觉世界投影到 SVG-Anything · GitHub](https://github.com/baidu/Unlimited-SVG?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

百度 ERNIE 多模态团队发布 Unlimited-SVG，这是一个可将任意图像重绘为结构化、可编辑 SVG 的多模态模型，仅使用约 0.5B 激活参数。它针对复杂图像生成 SVG 常超过 10,000 token 的长上下文瓶颈，通过视觉 token 压缩和 MoE 稀疏解码实现可本地部署的实时长序列生成，并提供 Transformers 与 vLLM 推理方案。

- 🚀 **模型发布**：Unlimited-SVG 于 2026/12/01 发布，模型可从 Hugging Face 获取 `baidu/Unlimited-SVG`，并在 Hugging Face Spaces 提供演示、上线 ModelScope，面向需要将图像转为可编辑 SVG 的用户。
- 🧩 **视觉压缩**：模型基于 DeepSeek-OCR，DeepEncoder 可将整张 2048×2048 图像压缩为 1024 个视觉 token，同时保留小字、细线条和精确空间坐标，显著缩短解码前的视觉前缀。
- ⚡ **长序列生成**：MoE 架构每个 token 仅激活约 0.5B 参数，结合极短视觉前缀，可在超过 10,000 token 的生成中保持实时性，使复杂 SVG 转换能在紧凑的本地部署模型上完成。
- 🛠️ **推理支持**：仓库提供 Transformers 和 vLLM 两套推理示例，支持 2048×2048 全局推理；运行环境要求 x86-64 Linux、uv、兼容的 NVIDIA 驱动和可用的 BF16 GPU。
- ⚙️ **输入预处理**：示例先将长边缩放至 2048 并保持比例，再居中放置到灰色 2048×2048 画布且不切图；透明像素会先合成到白色，避免带 alpha 的图像变黑，提示词为 `<image> SVG:`。
- 🎨 **温度设置**：默认使用贪心解码以保证确定性；CAD、图表等需要精确几何和文字一致性的图像建议温度 0–0.3，自然场景和照片建议 0.5–0.8 以减少重复循环并增加笔画变化。
- 📦 **输出解析**：Transformers 示例设置 `max_new_tokens=30000`、`do_sample=False`、`repetition_penalty=1`，vLLM 示例设置 `temperature=0`、`max_tokens=30000`；生成后用正则提取完整 `<svg>`，再通过 ElementTree 校验并写入 SVG 文件。

### [GitHub - Immortal-Protocols/lastbook：用于生存与重建的离线知识 AI、地图和视频 · GitHub](https://github.com/Immortal-Protocols/lastbook?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

Lastbook 是一个由社区构建和维护的离线生存知识库，面向 Mac、Windows 和 Linux，把手册、PDF、视频、离线百科全书、离线地图和实用指南整合到一台电脑，并可通过本地 AI 基于库内页面回答问题且给出引用。当前 1.1.24 已上线 macOS、Windows 和 Linux；iPad 版仅以源码开发预览形式存在，未提供 App Store、TestFlight 或可下载构建。

- 🚀 **版本发布**：Lastbook 1.1.24 已在 lastbook.org 上线：macOS Apple Silicon（macOS 14 或更高）版本已签名并公证，Windows 64 位（Windows 10 或更高）版本经 Authenticode 签名，Linux 提供 Ubuntu 24.04 和 26.04 LTS x86_64 包。iPad 原生应用位于 `mobile/ipad/`，仅限贡献者自行构建和签名，当前无 App Store、TestFlight 或可下载版本。
- 🧩 **离线库与检索**：应用内置精选指南并指向库内真实页码，同时支持手册、整本 PDF、视频和离线百科全书（ZIM）；所有位置可关键词搜索，Windows 额外提供基于 BAAI `bge-small-en-v1.5`（ONNX/onnxruntime）的语义搜索，Mac 构建仅用关键词搜索。Chat 可基于库内容回答并链接来源。
- 🌐 **离线地图**：首次设置下载世界和美国基础底图，以及用户选择的一个州的详细地图，包含街道、建筑、地形、农作物、水体、帮助和资源点；该州地址可离线查找，应用不检测位置。Medium 包已含 California，All 包含全美；州地图替换而非合并库地图集，欧洲国家地图构建流程存在但发布需显式启用，地址索引仍仅限美国。
- 🧠 **本地 AI**：可选本地 AI 使用 Gemma 4 26B A4B（Unsloth 的 `gemma-4-26B-A4B-it-UD-Q4_K_M.gguf`，约 17 GB），文件名、大小、SHA-256 和 Hugging Face revision 固定在 `llm_local.py`。设置仅在测得适配时提供，通常需约 18 GB 内存用于模型和上下文再加余量，模型从 Hugging Face 直接下载且不随应用或仓库分发；运行器 `lastbook-llm` 基于 llama.cpp tag b12032，在 Mac 使用 Metal，在 Windows/Linux 使用 Vulkan 并带 CPU 回退。
- 🛡️ **隐私与网络**：桌面应用不开放网络端口，窗口与引擎通过内存桥通信（macOS 的 WKURLSchemeHandler、Windows 的 WebView2 WebResourceRequested、Linux 的 WebKitGTK URISchemeRequest），本地 AI 运行器也只通过标准输入输出交换 JSON 行。网络仅用于用户发起的设置下载和更新检查，统一经 `engine/setup/download.py` 走 443 端口 HTTPS、仅限 allow-list 主机，并仅信任 `engine/setup/roots.pem` 中 11 个 Mozilla 根证书；每个下载按 manifest 的 SHA-256 校验，更新检查默认关闭，无遥测或账户。
- 💻 **Linux 安装**：Linux 包面向 Ubuntu 24.04 LTS 和 26.04 LTS 的 Intel/AMD x86_64，分别提供 `Lastbook_1.1.24_amd64.deb` 和 `Lastbook_1.1.24_ubuntu26.04_amd64.deb`，用 `sudo apt install ./...` 安装；应用文件位于 `/opt/lastbook`，库和设置留在用户主目录。该版本在 WSL2 的 Ubuntu 24.04.5 上测试了安装、设置、视频、地图、地址搜索、PDF、带引用的离线 AI、关机与卸载，AI 测试使用 CPU；原生 Linux GPU 性能和其他发行版尚未验证。
- 🛠️ **源码运行与构建**：从源码运行需 Python 3.11+ 和含 `library-data/catalog.json` 的数据文件夹；Linux 源码运行应通过 `packaging/linux/run_source_linux.sh` 启动，否则视频无法播放，脚本会在 `derived/gst/` 构建 `lastbooksrc` GStreamer 源并提示缺失解码器，AV1 视频需要 `gst-plugin-dav1d`/`gstreamer1-plugin-dav1d` 等解码器。构建写入 `derived/app-build/`，并在打包扫描发现测试代码、下载器之外的网络调用、自有页面中的网址或私有词表词汇时拒绝完成。
- 📦 **设置与数据切换**：首次运行设置默认选择 Small，并在电脑可运行时勾选本地 AI；用户可选择 Small、Medium 或 All、选择州地图，并开始已勾选下载，也可改用已有库文件夹或 pack zip。新数据先解包到旧库旁并校验，再通过一次 rename 切换；任一步失败都保持旧库不变。

### [GitHub - adventists-ai/sophon-realtime：开放的全双工语音模型，能听出你的语气并用相应语气说话。单 GPU 搭配 vLLM-Omni，或在 Mac 上用 MLX 完全离线运行。零样本语音克隆，兼容 OpenAI Realtime / GPT-Live，提供免费托管 API 试用。Apache-2.0。· GitHub](https://github.com/adventists-ai/sophon-realtime?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

Sophon-Realtime v1 发布开源全双工语音模型家族，能在用户说话时持续聆听、判断轮次，并以带笑声、叹息和呼吸的语气作答；项目以 Apache-2.0 开放代码和权重，支持单张 80 GB GPU 通过 vLLM-Omni 部署，也能在 Mac 上用 MLX 离线运行，并提供零样本声音克隆、OpenAI Realtime/GPT-Live 兼容接口和免费托管 API 试用。

- 🚀 **开源发布**：发布 v1 家族及 Tag、Flash、E2E 三种构建，均有 32B 和 4B 版本；32B 需一张 80 GB GPU，4B 可运行在 24–32 GB GPU 或 16 GB Mac 上，代码和权重采用 Apache-2.0，可商用。
- 🧠 **共享大脑**：三种构建共享同一大脑，差别只在回复如何变成声音：Tag 用带 `[laughter]`、`[sigh]` 等标签的回复交给表达性语音模型；Flash 用更轻的语音模型逐 80 ms 帧生成；E2E 用约 350M 参数的 talker 直接生成连续语音向量，经 2-step decoder 和 vocoder 输出 24 kHz 音频。
- 📊 **基准表现**：VoiceBench 82.8、Big Bench Audio 81.8%，为开源全双工模型最高，VoiceBench 与 GPT-4o-mini-Audio 持平；Full-Duplex-Bench v1.0 轮次切换 32B 为 97.3，4B 构建为 96.3–98.6，开放模型第一并与 GPT-Realtime 的 96.0 相当。
- 🎨 **副语言与表达**：副语言理解得分 48.6 位列第一，超过 Gemini 3.8 Flash 的 46.9 和 Qwen3-Omni 的 44.6；Tag 构建在 NVV-SuperBench 上中英文分别为 0.86 和 0.80，模型自行决定何时笑、叹息、呼吸或清嗓，标签不会被念出。
- ⚡ **低延迟并发**：Flash 首音频约 0.22 秒，E2E 约 0.25 秒；单 GPU 上 40 个用户在 10 秒内到达时，Flash 首音频仍约 0.33 秒，E2E 在 16 用户下首音频中位 0.44 秒、P90 0.56 秒且回复不落后播放。Tag 和 E2E 推荐每张 80 GB GPU 支持 16 个并发用户，Flash 支持 40 个；Tag 缺少 TensorRT 时负载下约慢 3 倍。
- 🛠️ **工具调用与 Live mode**：Full-Duplex-Bench v3 工具调用 Pass@1 为 48%，高于 Grok 的 43%，响应率 100%；Live mode 兼容 OpenAI GPT-Live，通过 `session.delegation.created` 把查询或动作交给自有后端，再用 `session.commentary.append` 返回结果，也提供 OpenAI Realtime 端点，但委托功能仅 32B 构建支持。
- 🌐 **多语言支持**：中文和英文完整支持；意大利语、德语、西班牙语、法语和葡萄牙语可开箱对话，基础问题正确率 80–92%；日语支持 Flash 的 32B/4B 和 4B-E2E，俄语支持 Flash，韩语等语言即将推出。
- 💻 **部署方式**：提供 `sophon-realtime serve`、`install.sh` 和 `start.sh` 一键脚本，服务暴露 `/v1/realtime` 与 `/v1/chat/completions`；Mac 使用 MLX，16 GB Mac 可跑 `SIZE=4B bash mac/install.sh`；vLLM-Omni 原生支持正在以 #11149 上游合入，目前处于 review。
- 🔑 **克隆与微调**：零样本声音克隆在 Tag 和 Flash 中支持 3–10 秒音频，E2E 自 1.3.0 起支持 5–12 秒音频，无需训练且克隆声音可跨语言使用；LoRA 微调可在单张 80 GB GPU 上适配 32B 大脑，或在单张 24 GB GPU 上适配 4B 大脑，训练约需 12 GB 显存。
- ⚠️ **限制与集成**：4B 构建保留轮次切换和声音标签但推理较弱，VoiceBench 为 62.4、Big Bench Audio 为 44.3%，且不支持工具调用，需要工具或 Live mode 委托时应使用 32B；LiveKit、Pipecat 接入约增加 0.05 秒延迟，SillyTavern 提供实时语音插件。

### [GitHub - VYefimenko/pqscan：无需源代码即可发现固件中的密码学：标记量子计算机能破解的内容，在机器码中展示证据，并生成 CycloneDX CBOM。· GitHub](https://github.com/VYefimenko/pqscan?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

pqscan 针对无源码的编译程序和固件镜像做加密资产扫描：递归解包、从字节常量和多架构机器指令中识别算法，标记量子脆弱项并输出 CycloneDX 1.6 CBOM，还可生成 HTML/PDF 报告和比较固件版本差异，面向 IoT 固件审计、PQC 迁移与 CRA/EN 18031 合规检查。

- 🎯 **检测目标**：在编译程序和固件镜像中定位加密实现而无需源码，标记量子计算机可破坏的算法，并用机器码证据说明发现；示例在 OpenWrt 25.12.5 的 TP-Link Archer C7 v2 上，从 `/usr/sbin/dropbear` 的 MIPS 指令中识别出构建 ChaCha20 `expand 32-byte k` 常量的代码，字节搜索看不到。
- 🧩 **机器码识别**：解析由成对指令构建的常量，覆盖 MIPS、PowerPC、ARM、AArch64 和 RISC-V，从而发现字节或 YARA 搜索遗漏的算法；经典算法包括 AES、DES/3DES 的三种表布局、MD5、SHA-1/2/3、ChaCha20、Blowfish、GOST 和椭圆曲线参数。
- 🔮 **后量子与密钥**：按名称和 OID 识别 ML-KEM、ML-DSA、SLH-DSA、NTRU Prime 等后量子算法，并可用 NTT 表在 stripped binaries 中识别 ML-KEM 和 ML-DSA；从密钥和证书本身读取算法与长度，并追踪程序从哪个库导入哪个算法。
- 📦 **内存解包**：在内存中递归解包固件和归档且不写磁盘，支持 SquashFS、UBI、JFFS2、ext2/3/4、U-Boot uImage、gzip、xz、LZMA、bzip2、zstd、ZIP、tar 和 cpio；zstd/LZ4 镜像需可选依赖 `zstandard`、`lz4`。
- 📊 **报告与 CBOM**：每次扫描或比较可输出自包含 HTML 或 A4 PDF，先给一句结论，再按风险列出算法、使用文件和替换建议；`--cbom` 输出 CycloneDX 1.6 CBOM。
- 🔄 **版本对比**：`pqscan diff old.bin new.bin` 比较两个固件版本，匹配重命名文件并给出就绪结论；示例 OpenWrt 23.05.5 到 25.12.5 同一路由器上，dropbear 新增 NTRU Prime (sntrup761)、移除 SHA-1 与 DH group14-sha1，新增 `openwrt-25.12.pem` 的 ECC P-256 仍属量子脆弱，量子脆弱项从 8 增至 9。
- 🛡️ **合规判断**：按 ECCG Agreed Cryptographic Mechanisms 评估算法，面向 EN 18031 和 Cyber Resilience Act；同时标出 OpenSSL、mbed TLS 等超出支持期的分支及日期。
- 🧪 **对比评测**：在 6 种 CPU 的 9 个 OpenWrt 镜像上以 pqscan 0.5.0 与 findcrypt3、EMBA 规则比较：ChaCha20/Salsa20 为 21/7/0，MD5 为 52/22/22，DES/3DES 为 27/10/10，AES 为 27/11/11；pqscan 仅从机器指令得到的 51 个发现未被 YARA 规则发现。
- ⚙️ **使用与 CI**：扫描器为纯 Python、无依赖且离线运行，要求 Python 3.9+，可用 `pip install git+https://github.com/VYefimenko/pqscan` 安装，桌面应用通过 `desktop` extra 安装；`--fail-on-vulnerable` 在发现量子脆弱项时返回退出码 2，适合 CI。

### [GitHub - jmmana/sqlguardllm：面向 LLM 智能体和 Text-to-SQL 的基于策略的 SQL 防火墙。在执行前验证并重写生成的 SQL。包含只读 MCP 服务器。 · GitHub](https://github.com/jmmana/sqlguardllm?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

sqlguardllm 1.1.0 已发布到 PyPI、npm 和 NuGet，定位为面向 LLM agents 与 Text-to-SQL 的策略型 SQL 防火墙：它先用 sqlglot 解析并验证模型生成的 SQL，再从已验证语法树重写查询后执行，默认只读并支持行级过滤与多方言。1.1.0 在稳定的核心 API 和 15 个核心违规码之外加入多项实验能力，同时提供只读 MCP server 及 Python、Node.js、.NET 客户端。

- 🚀 **1.1.0 发布**：`sqlguardllm` 1.1.0 已发布到 PyPI、npm 和 NuGet；核心 API 与 15 个核心违规码遵循 semver，1.1.0 新增能力均标记为实验性，不在稳定契约内。
- 🧩 **基于语法树**：使用 sqlglot 解析 SQL，在语法树上判定而非匹配文本，执行的是从已验证语法树重新生成的 SQL，不是原始字符串；覆盖 30+ 方言。
- 🛡️ **只读保证**：默认保证单条只读查询：拒绝任意深度的写操作、DDL、行锁等；执行表/列白名单、按方言禁用函数、行级过滤和行数限制；解析失败或缺少过滤所需上下文时 fail closed。
- 🔑 **行级安全重写**：每个受过滤表的每次出现都替换为保留别名的派生表，使用户值以转义字面量绑定，因此在连接、子查询和 CTE 内也生效；行数限制按方言改写为 `LIMIT`、`TOP` 或 `FETCH FIRST`。
- 📊 **基准结果**：基准含 69 个攻击和 34 个合法查询：sqlguardllm 接受攻击 0/69、误拒合法 0/34；典型关键词列表为 59/69 和 3/34，首词必须 SELECT 为 56/69 和 1/34；CI 还含 169 例对抗语料、模糊测试和 Python/HTTP/Node.js/.NET 一致性测试。
- 💡 **1.1 实验功能**：1.1.0 实验功能包括 query advice、敏感数据分类、CI 用策略 diff、EXPLAIN 计划检查、已验证查询目录、红队 harness、影子模式、MCP 返回守卫执行信息，以及跨查询差分检查。
- 🔗 **MCP server**：`sqlguardllm mcp` 默认暴露只读工具，`query` 工具执行策略中的列限制和行过滤；稳定项仅覆盖 `query`，其他工具和结果字段不在契约内；MCP Registry 已发布版本 1.0.0。
- ⚙️ **受控写入**：受控写入为实验性且默认关闭：`propose_write` 进行试运行预览，`apply_write` 需经 MCP elicitation 获得人工批准，`undo` 可回滚；写连接需独立凭据，ledger 使用 HMAC 签名并保存行数据。
- 🧪 **高级防护**：实验性 tainted sessions 在会话读取 `untrusted_columns` 后关闭 `sensitive_tables`；允许清单存储过程支持类型化、上下文绑定参数且禁止动态 SQL；proxy 模式可把守卫放在现有 dbhub MCP 服务器前，`protect` 可检测配置并草拟策略。
- 📦 **多语言客户端**：Python 3.10+ 提供进程内引擎；Node.js 18+ 和 .NET 8/10 可携带 linux-x64、linux-arm64、macOS x64/arm64、win-x64 的嵌入式引擎，无需 Python 或服务端，其他平台用远程模式或 `sqlguardllm serve`；各入口做一致性测试。
- 🧭 **集成与工具链**：`langchain-sqlguardllm` 0.1.0a2 已进入 LangChain 集成目录；CLI 提供 `check`、`test`、`lint`、`serve`，并附带 DB-API/SQLAlchemy、LangChain、LlamaIndex、Vanna 和 MCP 的可运行配方。
- 🛠️ **限制与安全**：项目以威胁模型明确不覆盖的场景；绕过是安全漏洞，应私下报告而非公开 issue；2026-12-01 OpenSSF Scorecard 得分 4.5/10，CI 测试、工作流令牌权限和自动依赖更新满分，分支保护、评审覆盖和依赖锁定被标记；许可证 Apache-2.0。

### [GitHub - RobustaStudio/semsec：高精度 Semgrep 安全规则——146 条污点追踪与密钥检测规则，覆盖 Python、JavaScript、Java、PHP，涵盖 75 家服务商。作者 Robusta Studio。· GitHub](https://github.com/RobustaStudio/semsec?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

Robusta Studio 开源 MIT 许可的 SemSec，面向 Python、JavaScript、Java、PHP 的 Semgrep 规则集，结合 taint-tracking 漏洞检测、vibe-coding 安全检查和 75 家提供商的密钥扫描；规则以真实 CVE、HackerOne 报告和泄露事件为依据，并支持 SARIF 与 CI 集成，目标是在代码发布前以较低误报发现可利用漏洞和泄露密钥。

- 🚀 **开源规则集**：SemSec 是 Robusta Studio 的开源 Semgrep 规则集，采用 MIT 许可；核心包含 47 条 taint-tracking 漏洞规则和 99 条密钥检测规则，合计 146 条，另附 vibe-coding 等扩展规则集。
- 🧩 **污染追踪机制**：规则使用 Semgrep taint mode 追踪 HTTP 输入是否到达危险 sink，若数据经过参数化查询、转义函数或类型转换等 sanitizer 则不报；不是简单搜索 `exec()` 等危险调用，以减少误报。
- 🎯 **真实漏洞依据**：每条规则映射真实 CVE 和 HackerOne 报告，规则从 60,517 条漏洞记录中提炼；例如 SQLi 规则对应 CVE-2022-24266，SSRF 规则对应 CVE-2021-40438，命令注入规则对应 CVE-2023-30258，并映射 CWE 与 OWASP 2021 分类。
- 🛡️ **密钥扫描**：99 条密钥规则覆盖 75 个提供商，按提供商精确的密钥前缀、长度和字符集识别，如 AWS `AKIA`、Stripe `sk_live_`、Anthropic `sk-ant-api03-`；覆盖云基础设施、AI、Git/CI、支付、SaaS、监控、邮件、数据库和加密材料。
- 🎨 **框架专项规则**：35 条 vibe-coding 规则针对 Supabase RLS、Next.js API 路由与 Server Actions 鉴权、Firebase 规则、Stripe webhook 等 AI 辅助开发常见错误；另有 React/Vue 客户端安全 20 条、ORM 安全 17 条、Serverless/Edge 15 条、Webhook 16 条、tRPC/GraphQL 13 条。
- ⚙️ **CI 集成**：可通过 `semgrep --config` 扫描项目并输出 SARIF；README 提供 GitHub Actions、GitLab CI、pre-commit 和 Docker 示例，GitHub Actions 可将 `results.sarif` 上传到 code scanning。
- ⚠️ **使用限制**：Semgrep 不能从 GitHub 仓库 URL 加载整套规则，否则会加载 0 条规则并通过；pre-commit 示例需逐个指定规则文件，并建议把 `main` 替换为 commit SHA 以固定规则版本。
- 🧪 **贡献验证**：规则合并前必须通过 `semgrep --validate`；贡献者需在 `tests/<rules-file>.<ext>` 添加 `# ruleid:` 与 `# ok:` 用例，并运行类似 `semgrep --test --config crypto-secrets.yaml tests/crypto-secrets.py` 的测试。

### [GitHub - awslabs/cli-agent-orchestrator：面向 AI 编程 CLI 的多智能体编排——Claude Code、Kiro、Codex 等，在隔离的 tmux 会话中协同 · GitHub](https://github.com/awslabs/cli-agent-orchestrator?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

awslabs 的 CLI Agent Orchestrator（CAO）是一个面向 AI 编程 CLI 的多智能体编排项目，将 Claude Code、Kiro、Codex 等工具组织成可调度的协作系统：本地 `cao-server` 在隔离的 tmux 会话中运行各提供方 CLI，supervisor 可把任务并行或串行分派给专用 agent，而 agent 仍保持带原生认证与能力的完整 CLI 进程。

- 🧩 **核心架构**：CAO 在本地运行 `cao-server`，用隔离的 tmux 终端会话托管各提供方 CLI，并向 supervisor 提供协调 worker 的工具；agent 保持完整 CLI 进程形态，沿用自身认证与能力。
- 🚀 **安装与首个 supervisor**：需 Python 3.11+、tmux 3.3+、`uv`，并至少安装且认证一个受支持的提供方 CLI；可用 `uv tool install git+https://github.com/awslabs/cli-agent-orchestrator.git@main --upgrade` 安装 main 分支，或从 PyPI 安装 tagged release，`cao update` 更新。
- 🛠️ **启动流程**：执行 `cao install code_supervisor` 安装内置 supervisor profile；终端 A 运行 `cao-server`，终端 B 在项目目录执行 `cao launch --agents code_supervisor`；可在 `http://localhost:9889` 打开 Web UI，或用 `cao shutdown --session {session-name}`、`cao shutdown --all` 停止。
- 🌐 **Provider 支持**：覆盖 Kiro CLI、Claude Code、Codex CLI、Antigravity CLI、Hermes、Kimi CLI、Qwen Code、MiniMax Code、GitHub Copilot CLI、OpenCode CLI、Oh My Pi(OMP) CLI、Cursor CLI 和 Grok Build CLI，使用前需完成对应 CLI 的安装与认证。
- ⚙️ **控制面**：可选 Web UI、shell CLI、operations MCP server 或插件；Web UI 与 MCP Apps 提供浏览器和宿主渲染的 fleet 界面，Kiro Crew 可从 dashboard 查看、引导、启动和停止 CAO 会话，并支持从聊天远程控制。
- 🔄 **流程与技能记忆**：Flows 和 workflows 支持定时运行与多步骤流水线，launch decisions 记录本地路由设置和不含内容的记录；Skills 可安装、限定范围并编写可复用 agent 指南，Memory 和 self-learning 提供跨会话持久记忆及可选的 workflow 结果转经验闭环。
- 🏢 **部署与扩展**：支持在 Amazon EKS 上运行 supervisor 与 worker fleet，共享 workspace、按 pod 保存状态并传递凭据；也可在常开 EC2 上运行 Remote CAO。另有 ephemeral agents、agent profiles、HTTP API/PTY WebSocket、工具限制（角色、allowlist 与 provider enforcement）等能力。
- 🧪 **Agent 插件门控**：支持安装可移植的 Agent Plugins 1.0.0 包；CLI、TUI、Web 面板和 `/plugins*` HTTP 路由均已构建，但因命名决策默认关闭，需设置 `CAO_AGENT_PLUGINS_ENABLED` 开启，未开启时路由返回 `404`。CAO 自有包可从 marketplace catalog 安装，例如在 Claude Code 执行 `/plugin marketplace add awslabs/cli-agent-orchestrator`，在 Codex 执行 `codex plugin marketplace add awslabs/cli-agent-orchestrator`，不受该门控影响。
- 🔮 **示例与自托管决策模型**：文档包含 AI-DLC 跨仓库/隔离 worktree 并行 intent、跨区机器人运输、层级机器人工厂等示例；还支持在本地或 AWS（CDK）运行开源 `JevK5-4B` 决策模型，置于仅回环访问的 `/v1/systemone` API 之后。
- 📊 **项目状态**：项目采用 Apache-2.0 许可证，仓库约 1.9k stars、370 forks、884 commits，并有 152 个 issue 和 56 个 PR；主要使用 Python，围绕 tmux、MCP 和多智能体编排构建。

### [GitHub - benchx-dev/benchx：为一切做基准测试 · GitHub](https://github.com/benchx-dev/benchx?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

benchx 是面向基准测试的 schema-first 工作台，用于本地 A/B 对比、按提交历史追踪性能并发布静态基准仪表盘，支持 pyperf、asv 和 Google Benchmark；项目已发布到 PyPI，当前处于 Beta 并持续开发。

- 📦 **安装与入口**：可通过 `pip install benchx` 安装，获得 JSONL 存储、比较、校验和 `bx view`；`benchx[parquet]` 额外引入 PyArrow，用于 Parquet 存储和 CI `--runs`。
- 🧩 **核心机制**：以 benchmark result schema 为中心，定义测量结果是什么、两个结果何时可比、历史如何识别与保留；各组件生产或消费该 schema，而不是让 schema 迁就单一工具。
- 💻 **本地工作流**：`bx bench benchmarks.py` 测量 Python 基准模块，ASV 套件可用 `bx bench . --adapter asv`；`bx compare` 支持 `--profile revisions` 和 `--suite` 对两个 checkout 做配对 A/B 对比；`bx view` 构建并本地服务交互式静态仪表盘。
- 🔗 **工具兼容**：可与 `pyperf`、`asv`、Google Benchmark 配合，已提供 NumPy、pandas/ASV、Apache Arrow、pyperf 和参数化基准等端到端示例。
- 🌐 **线上部署**：Apache Arrow C++ 的持续基准仪表盘部署在 `https://arrow.benchx.dev/`；CI 自动化和项目配置放在 `benchx-arrow`、`benchx-ci`、`benchx_examples` 等配套仓库，使 `benchx` 保持 cloud-free 和 CI vendor-neutral。
- 📚 **标准与迁移**：schema 基于 VIM/GUM 计量标准，并包含迁移契约以保留既有工具的历史；设计前收集了 Apache Arrow、NumPy、SciPy、pandas、Narwhals、OpenBLAS 的用户故事。
- 📖 **文档与预览**：文档站 `https://benchx.dev/` 使用 Zensical 构建，`tools/gen_docs.py` 生成 `docs/generated/`，可用 uv 命令本地预览；文档覆盖 CLI、示例、schema 和 CI workbench 设计。
- ⚠️ **Beta 状态**：主要功能已可用并适合用户测试，但项目仍在活跃开发，预计不久后开始提供 API 稳定性保证；采用 Apache-2.0 许可，`bx view` 内含 MIT 许可的 uPlot。

### [GitHub - toskaman/openbridge：让你的硬件拥有出厂时从未具备的能力：一个 AI/软件，可为你的电视、手表、手机、路由器、机器人、联网设备、PC 以及更多设备构建新的控制和功能！ · GitHub](https://github.com/toskaman/openbridge?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

OpenBridge 是一个由个人开发者维护的开源本地 AI 控制层，目标是把电视、手表、手机、PC、路由器、机器人和智能眼镜等已有设备连接起来，用一句话生成新控件与联动，并在执行前请求批准、执行后回读设备验证、保留精确撤销。项目在 0.6.0 版本提供 Windows、Linux、macOS 和 Docker 一键安装，并从 90 天评估许可证转为 GNU AGPL-3.0 开源，同时保留商业许可证。

- 🚀 **正式发布**：OpenBridge 0.6.0 支持 Windows、Linux、macOS 和 Docker 一键安装，CI 在全新机器上验证；下载包为 demo edition，仅含公开 AI 模型（如 Ollama 中的 Llama 3.2 3B，否则无模型），完整版需从源码运行（Python 3.14）。项目以 AGPL-3.0 开源，不再需要 90 天评估许可证，并为闭源商业产品保留商业许可证。
- 🧩 **核心机制**：OpenBridge 通过局域网发现设备，并可经手机或电视的蓝牙发现设备，记录每个设备能接受的命令；用户以文本或语音提出需求后，系统生成控件或变更计划并等待确认，再发送命令、回读设备验证结果，并保留精确撤销所需的信息。代码中的固定规则会拒绝门锁和报警，无论 AI 给出什么建议。
- 🌐 **设备生态**：可与 Android 手机、Android TV、Wear OS 手表、Home Assistant、MQTT、路由器、ENGO 3/ActiveLook 智能眼镜和 Windows PC 协作。Home Assistant 继续运行用户已有自动化，OpenBridge 补充按一句话生成屏幕控件，以及 Home Assistant 本身缺少的操作后验证和精确撤销。
- 🛠️ **安装试用**：浏览器仿真无需安装即可在约 2 分钟内体验询问、规划、批准、执行、验证流程；新设备打开安装页后会被识别为 Windows 64 位、ARM64、XP/7、Linux 或 Android，并获得匹配的 agent 或 Companion，通过两端相同代码批准后自动连接。Docker 版本仅发布到 `127.0.0.1:18765`。
- 📱 **Companion 进展**：Companion 0.15 至 0.36.0 增加后台常驻能力，使中继、眼镜遥控、传感器和唤醒词在屏幕关闭、Doze 及重启后仍可用；还加入中继保持唤醒开关、QR 配对（CPace，2 分钟且一次性）、从 PC 经 USB 或 Wi-Fi 调试更新，以及手机、TV、手表上的自定义页面、图标、颜色、开关、滑块和主题，布局保存为可编辑 JSON。
- 🧭 **眼镜控制**：在 Wear OS 手表上可调出 ENGO 3 的导航、9 个 HUD 屏幕、显示电源、亮度、ALS、点按/手势开关、180° 旋转、光学对齐、隐私和收件箱；PC 无蓝牙时可经手机中继，Oracle 回答能显示在眼镜上。双击约 2 秒延迟被定位为眼镜固件的点按检测，OpenBridge 自身路径低于 100 ms。
- 🧪 **真机验证**：证据登记表区分真机与模拟器：已在真实 Android TV、Samsung Galaxy Watch7、Xiaomi/Blackview 手机、Tuya 扫地机器人、Freebox Delta、Windows PC 和 ENGO 3 上验证；Windows XP/7/Linux、ESP32、Pixel 6、PICO OS 6 仅使用虚拟机或官方模拟器；Elecrow CrowPanel、AirGradient ONE 和 ChinaPC W6 的集成仍在进行或硬件在途。
- 🧠 **模型与语音**：官方语音模型 v4 已训练并加入家庭事务数据；手机端命令模型 `Qwen3.5-0.8B` 在 184/184 个冻结测试提示上通过，`Q4_K_M` 版本为 510 MB 且相对 `q8_0` 无明显损失；73 项矩阵测试按设备类别锁定命令模型、语音意图、发现 grounding 和 Oracle；合作品牌语音适配器理解率从 45.1% 提升到 98.6%。
- 🏢 **硬件伙伴**：硬件伙伴包括 ENGO×ActiveLook、Heltec WiFi LoRa 32 V4、Elecrow CrowPanel Advance 4.3 英寸加 ESP32-H2、AirGradient ONE I-9PSL、ChinaPC W6 mini PC 加 ZBDongle-E、SSK NVMe/SATA 扩展坞、Sawatell 的 Shelly H&T Gen3、SONOFF SNZB-02LD、SNZB-06P，以及 DFRobot 的 LattePanda 3 Delta；部分设备仍在送测或集成中。
- ⚠️ **限制说明**：OpenBridge 仍是工作名称，后续会改名；README 明确区分概念预览、模拟器验证和真机证据，模拟器运行不计为硬件证明；安装包只提供 demo edition，完整能力需从源码运行；门锁和报警由代码硬限制拒绝，部分展示场景尚未在真实硬件上完成。

### [GitHub - vitali84/pdf-to-csv-table-extactor：100% 本地 Python PDF 与图像表格提取器，可导出与 schema 匹配的 CSV、Markdown、JSON 和 DataFrame——OpenCV + PDFium 文本快速路径 + RapidOCR（支持 CPU/CUDA/ROCm，无需任何操作系统二进制文件）。· GitHub](https://github.com/vitali84/pdf-to-csv-table-extactor?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

该 README 介绍 `pdf-to-csv-table-extractor`：一个 100% 本地运行的 Python PDF/图片表格抽取工具，以 OpenCV 多表检测、PDFium 原生文本快速路径和 RapidOCR 组成流水线，自动把跨页表格按列结构合并为 schema-matched CSV，也可输出 Markdown、JSON、DataFrame 和 Polars；同时提供 CLI、Python API、Docker 镜像、离线语言包及 CPU/CUDA/ROCm 加速，定位是零外部 OS 二进制、无需云服务的私有化表格抽取。

- 🚀 **项目定位**：`pdf-to-csv-table-extractor` 支持 PDF、单图/多图、图片文件夹以及 `bytes` 或 `PIL.Image.Image` 输入，结果按列结构分组为独立 CSV，也可导出 Markdown、JSON、DataFrame、Polars；项目采用 MIT 许可。
- 🛡️ **本地隐私**：抽取完全在本机完成，无云服务、API key、遥测，文档不离开使用环境；语言模型缓存或通过 `pdf2csv-tables languages install` 预装后可离线/气隙运行，TableCSV.com 提供仅内存处理的浏览器试用。
- 🧩 **抽取机制**：流水线用 OpenCV 连通域和形态学网格检测所有带框表、忽略正文和页框，并检测水平合并单元格与无边框表；`--text-source auto` 在数字 PDF 上用 `pypdfium2` 原生文本层取精确词框，约 11 ms/页、比 OCR 快 30×–70× 且无 OCR 拼写错误，在扫描件、图片或字体映射损坏时自动回退 RapidOCR，也可用 `ocr` 或 `native` 强制指定。
- 🔄 **跨页表头**：支持跨页表头重复、无表头续页和混合模式，按列数、规范化及表相对列跨度、列数据类型配置匹配续页；重复单行、双行和表中表头自动去重，`--keep-repeated-headers` 可保留；全宽横幅标题提升到 `manifest.json` 的 `schema.title`，双行跨列表头扁平化；不同表头即使列数相同也写入不同 CSV，Unicode 模糊匹配可吸收 `Descriptlon` 与 `Description` 这类 OCR 错字。
- ⚙️ **配置并行**：CLI 与 API 提供 `--pdf-mode render|embedded`、`--deskew`、`--borderless`、`--implicit-rows` 默认开启、`--min-confidence` 默认 40；`--workers`、`-j` 或 `PDF2CSV_WORKERS` 默认 0 自动并行，原生文本网格最多 8 worker、CPU OCR 最多 4 worker，`1` 严格单页流式以省内存，GPU OCR 保持单 worker 避免 VRAM 争用。
- 🌐 **语言包**：内置 50 种常用语言、映射到 15 个 RapidOCR 脚本包，覆盖拉丁、西里尔、阿拉伯、中文、日文、韩文、天城文、泰文、希腊文、泰米尔文、泰卢固文和卡纳达文等；`languages list|install|remove|add` 可管理缓存及自定义 ONNX 识别模型与字符字典，也支持 `entry_points` 插件；`--lang`、`--lang-dir` 或 `PDF2CSV_LANG_DIR` 控制语言，`ar|fa|ur` 需安装 `[rtl]` extra。
- 💻 **Python API**：`extract_tables` 和 `extract_pdf_tables` 可直接接收 PDF/图片路径、图片文件夹、图片列表、`PIL.Image.Image` 或 `bytes`；结果可按 `slug`、索引、切片访问，表对象提供 `to_records`、`to_columns`、`to_rows`、`to_csv_string`、`to_markdown`、`to_json`，并可懒加载转 `pandas.DataFrame` 或 `polars.DataFrame`，结果集支持 `export_csvs`、`export_zip` 和 `manifest.json`。
- 📦 **安装部署**：`pip install pdf-to-csv-table-extractor` 支持 Python 3.11–3.14，Linux/macOS/Windows 可用；也可 `uv add`、`uvx --from ...` 或本地 `uv sync`；Dockerfile 提供 `cpu`、`cuda`、`rocm` 多目标镜像，Compose 通过 `--profile cpu|cuda|rocm` 运行。
- ⚡ **性能基准**：`warn_report.pdf` 16 页 643 行在 `--text-source auto` 下 0.80 s，强制 CPU OCR 为 14.89 s；`multiple_tables.pdf` 为 0.06 s 对 0.48 s，`background_checks.pdf` 为 0.14 s 对 5.58 s；倾斜扫描 `foo_scanned.pdf` 默认 0.57 s，`--no-borderless` 为 0.49 s，受限 2 vCPU 容器从 6.08 s 降至 2.11 s。
- 🧪 **GPU 加速**：`--device auto|cpu|cuda|rocm` 自动路由并用 `pdf2csv-tables doctor` 诊断；CUDA 需先装包再卸载 `onnxruntime` 并安装 `onnxruntime-gpu>=1.18.0`，ROCm 可用 PyTorch ROCm wheel 或 `onnxruntime-migraphx`；AMD 首次运行 MIOpen 会编译缓存卷积核约 15–20 s；README 称 GPU 单流吞吐可达 3×–6.6×，表中 RX 9070 XT warm 总耗时加速为 1.95×–2.40×，OCR 阶段为 2.14×–2.82×。
- ⚠️ **限制注意**：CUDA 的 `onnxruntime` 与 `onnxruntime-gpu` 不可共存；ROCm 需将用户加入 `render` 和 `video` 组并重新登录；GPU OCR 单 worker；`--text-source native` 会跳过纯图片页；`--pdf-mode embedded` 遇矢量页需回退渲染；PyPI wheel 不含 `samples/` 示例 PDF。

### [Django 安全版本发布：6.1.4、6.0.11 和 5.2.20 | Weblog | Django](https://www.djangoproject.com/weblog/2026/dec/02/security-releases/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

Django 团队按照安全发布策略发布 Django 6.1.4、6.0.11 和 5.2.20，修复 7 个已披露安全问题，涉及服务端文件写入与潜在远程代码执行、XSS、缓存投毒、admin changelist 信息泄露、GDAL 堆缓冲区溢出以及 SQL 注入，覆盖 main、6.1、6.0 和 5.2 分支，建议所有用户尽快升级。

- 🚀 **安全版本发布**：Django 发布 6.1.4、6.0.11 和 5.2.20，修复 7 个安全问题，补丁已应用于 main、6.1、6.0 和 5.2 分支。
- 🛡️ **RasterField 文件写入**：CVE-2026-124827 为高危问题；将用户可控的 name 和非默认 driver 分配给 RasterField 可能使 GDAL 写入攻击者指定位置，部分驱动下可导致远程代码执行。RasterField 现在默认 editable=False，并对指定非默认 driver 的 dict 或 JSON 字符串抛出 GDALException，需用 GDALRaster 包装可信值。该修复只限制服务端文件写入，若分配不可信输入仍可能发生 SSRF；RasterField 仅在 PostGIS 实现，几何字段不受影响。
- 🐛 **truncatechars_html XSS**：CVE-2026-115868 为中危问题；truncatechars_html 模板过滤器和 django.utils.text.Truncator.chars() 在 html=True 时，处理文本长度恰好匹配截断长度的特定输入并渲染到 HTML 属性时，可能存在跨站脚本攻击风险。
- 🛡️ **缓存投毒**：CVE-2026-125673 为低危问题；UpdateCacheMiddleware 和 cache_page() 受 HttpRequest.build_absolute_uri() 错误规范化含 . 或 .. 路径的影响，在特定部署和 URL 配置下，未认证攻击者可使缓存响应被用于非预期 URL。build_absolute_uri() 现在在无 location 调用时保留请求路径中的点段；已有缓存不会自动失效，升级后应清理可能受影响的缓存。
- 🔍 **admin 主键泄露**：CVE-2026-119642 为低危问题；拥有查看权限的 staff 用户可在 admin changelist 的 querystring 中加入 pk 别名并重复执行查找搜索，从而枚举使用自定义 OneToOneField 主键的已注册模型数据，但需要了解相关模型字段。使用多表继承的模型默认受影响，因为 Django 创建的隐式主键字段是 OneToOneField。
- 🔍 **admin 反向关系泄露**：CVE-2026-127929 为低危问题；拥有查看权限的 staff 用户可操纵 querystring 重复执行查找搜索，通过反向关系枚举已注册模型上的值，但需要知道相关模型名或 ForeignKey.related_query_name 覆盖。该问题是 CVE-2010-4534 的特例，并在 Django 5.0.3 中回归。
- 🧩 **OGRGeometry 缓冲区溢出**：CVE-2026-132809 为低危问题；在 64 位平台上，大于 4GB 的几何对象会使 OGRGeometry.wkb 分配过小缓冲区，可能导致段错误或未定义行为。OGRGeometry 的 hex、geos 属性及其 pickling 也受影响。
- ⚠️ **查询 SQL 注入**：CVE-2026-132092 为高危问题；range 和 in 查询在涉及含百分号的别名或键转换时可能发生 SQL 注入。__range 问题需要错误使用超过两个右侧值，__in 问题需要双侧转换。range 查询现在要求恰好两个右侧值；在列别名和键转换中使用百分号已在 Django 6.0 弃用，并计划于 Django 2028 移除。

### [PyData Global | 2026](https://pydata.org/global2026/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

PyData Global 2026 将于 2026 年 12 月 9-10 日以虚拟形式举行，面向全球数据科学家、数据工程师和数据分析工具开发者，通过主题演讲、演讲、闪电演讲和社区交流促进国际 PyData 社区分享想法与相互学习，并公布 Dr. Katrina Riehl 与 Dr. Kari L. Jordan 两位主题演讲者。

- 🗓️ **会议时间**：PyData Global 2026 定于 2026 年 12 月 9-10 日举行，为期 2 天，采用虚拟形式，面向全球参会者。
- 🌐 **参会对象**：会议面向国际数据科学家、数据工程师和数据分析工具开发者，参会者可参加现场主题演讲、演讲和闪电演讲，并与 PyData 社区成员交流。
- 🎯 **主题演讲者**：Dr. Katrina Riehl 是 NVIDIA 高级工程经理，领导 Python Numerical Libraries 团队，拥有 20 多年科学计算、机器学习、数据科学和可视化经验，曾在 UT Austin Applied Research Laboratory、Anaconda、Apple、Expedia Group、Cloudflare 和 Snowflake 参与领导数据计划，并服务于 NumFOCUS 顾问委员会。
- 🏢 **社区主题演讲**：Dr. Kari L. Jordan（KJ）现任 NumFOCUS 首席社区官，专长涵盖组织战略与转型、治理、社区参与、战略合作和影响评估，具有机械工程背景和工程教育博士学位，并正在西北大学 Kellogg 商学院攻读 Executive MBA。
- 📚 **PyData 宗旨**：全球 PyData 网络促进数据管理、处理、分析和可视化方面的最佳实践、新方法和新兴技术讨论，社区使用包括 Python、Julia 和 R 在内的多种语言开展数据科学工作。

### [12 月 9 日 SF Python @ Sentry，2026 年 12 月 9 日周三下午 6:30 | Meetup](https://www.meetup.com/sfpython/events/317545400/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

SF Python 将于 12 月 9 日在旧金山 Sentry 举办线下聚会，活动聚焦 Python 性能优化与 AI 辅助开发的认知影响。Cody Maloney 将介绍 Python 3.15 中 `bytearray.take_bytes()` 的无拷贝转换及 AI 辅助性能分析，Natalia Bielczyk 则讨论过度依赖 AI 带来的“认知债务”，以及如何在使用 AI 的同时保留调试、架构和问题解决能力。

- 🗓️ **活动信息**：活动时间为 12 月 9 日 18:30 至 20:30 PST，地点在旧金山 45 Fremont Street 的 Sentry，需提前注册，由志愿者运营的 SF Python 组织，Sentry 赞助。
- ⚡ **性能优化演讲**：Cody Maloney 将讲解 Python 3.15 新增的 `bytearray.take_bytes()`：无需拷贝即可从 `bytearray` 得到 `bytes`，并介绍如何用直觉和 AI 辅助 profiling 寻找优化点，以及如何参与 CPython 让优化惠及所有用户。
- 🧠 **认知债务演讲**：Natalia Bielczyk 将提出“认知债务”概念，指把推理外包给 AI 后批判性思维逐渐被侵蚀，并结合神经科学与自动化偏见研究，讨论如何避免失去调试、架构和问题解决能力。
- 📝 **议程与征稿**：议程包括 18:30 社交、19:00 开场与赞助商致谢、19:10 演讲和 Q&A 及交流休息、20:30 结束最后演讲并继续交流；同时征集 5、15 或 25 分钟的演讲提案。

### [Driveline Baseball 的计算机视觉、系统与硬件，2026 年 12 月 10 日周四下午 6:30 | Meetup](https://www.meetup.com/madison-python/events/317599200/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-773-december-3-2026)

MadPy 活动将介绍 Driveline Baseball 用高速摄像机和计算机视觉从棒球缝线推断投球三维旋转并预测球路的技术方案：以 1,000 帧/秒采集出手画面，用微调 SAM3 分割球与缝线，再结合棒球几何把 2D 掩码还原为 3D 朝向、转速和转轴，最终仅凭视频预测投球运动；同时分享数据标注、推理优化、物理约束和其他视觉系统。

- 🗓️ **活动安排**：活动于 12 月 10 日 18:30–20:30 CST 在 Madison Public Library - Central 举行，由 MadPy 主办，讲者为 Driveline Baseball 棒球运营技术负责人 Sam Ehrlich，无需棒球知识。
- 🎯 **问题与目标**：雷达看不到棒球缝线，但缝线显著影响投球运动；团队目标是仅用视频推断缝线几何、旋转并预测球路。
- ⚙️ **视觉管线**：高速摄像机以 1,000 帧/秒捕捉投手出手后的球；微调 SAM3 分割模型定位球和缝线；利用已知棒球几何将 2D 掩码转换为 3D 朝向、转速和转轴。
- 🧩 **数据自举**：从 800 张手工标注图像启动数据集，让每个模型为下一个模型预标注训练数据，逐步扩展训练集。
- ⚡ **推理优化**：推理从每段视频超过 1 分钟降至 8 GB GPU 上约 5 秒；措施包括去掉文本编码器、多 GPU 工作队列、用廉价检测器门控昂贵模型，以及灯光和镜头等非代码修复。
- 🧠 **物理约束**：模型单独不足时需用物理规则打破歧义，说明系统不是纯端到端视觉模型。
- 🔍 **其他视觉工作**：还涉及光学棒球追踪、球棒追踪和无标记动作捕捉；问答可覆盖内部 AI agent 的 MCP server 配置、数据库设计、评估 MLB 球员的自研 BI 工具和棒球分析。
- 🏢 **讲者背景**：Sam Ehrlich 创建了 Driveline 内部评估 MLB 球员的 BI 平台，曾在 SABR、Saberseminar 和 Roboflow Visual Intelligence Summit 展示研究，其生物力学和控球工作获 SABR 的 Mike Marshall 生物力学研究奖，并拥有密苏里大学数据科学与分析硕士学位。
