# [How do you become known as a good engineer?](https://programmingdigest.net/newsletters/2419-how-do-you-become-known-as-a-good-engineer)

### [如何成为一名公认的优秀工程师？](https://www.approachwithalacrity.com/p/how-do-you-become-known-as-a-good)

在求职市场简历同质化、AI 生成邮件泛滥的背景下，Leila Clark 提出成为被认可的优秀工程师的可操作路径：选定一个自己钦佩的技术社区，先做出需要数周至数月、能体现独特技术判断的作品，再通过线下交流、社区贡献、写作和演讲让成果可被理解与传播；清晰沟通本身也是工程能力，长期看会带来更强的同行网络和被动机会。时间和运气有帮助，但并非只能等待。

- 🎯 **选对受众**：工程师不必在意泛泛大众的评价，应聚焦自己钦佩的技术社区或其他优秀工程师；选择一个真正想学习和贡献的群体，先想能为社区做什么，而不是能从中得到什么。能打动一个社区，通常也会帮助你在其他社区建立信誉。
- 🛠️ **先做扎实作品**：好工作仍是基础，关键是认真且持续。值得展示的项目应投入数周或数月，并让你掌握多数同侪不熟悉或没做过的东西，最好源于真实兴趣；不要把标准工作任务或课程作业包装成独特亮点，真正的专家通常能判断难度和原创性。在公司内可明确向经理申请更有挑战的项目。
- 💬 **主动让人看见**：好工作也需要被看见。可以参加公司技术分享和聚会，或在技术中心寻找 10 到 20 人的垂直 meetup，而不是 100 人以上的大型活动；线上社区和开源贡献同样有效，但要持续参与和做事，不能只丢一个项目链接就离开。
- 📝 **写作与演讲**：写作和演讲像软件一样可以规模化，能解释设计取舍、实现过程和其中的巧思，比只把项目放在 GitHub 上更能展示能力。发布后可提交到 Hacker News、相关 Reddit 或 `lobste.rs`，并私信或邮件给社区朋友和导师，争取反馈与扩散。
- 🧠 **沟通即工程能力**：清晰沟通本身就是工程能力。优秀工程师常能把看似复杂的问题拆成几个简单部分，好的设计文档会让读者在读到方案时觉得两周思考出的解法顺理成章；围绕通用技术主题写作，也能证明技术判断和抽象能力。
- 🧪 **案例 Nolen**：Nolen 早期在公司做内部基础设施，并非光鲜岗位，但凭借扎实工作和高质量内部技术博客被很多人熟知；离职后做小游戏，并为几乎每个项目写深度文章，随着做游戏和写作能力提升，最终有作品登上《纽约时报》。
- 📈 **长期收益**：建立可见度后，机会往往主动到来：知名工程师通常不投简历，而是持续收到已经替他们思考过岗位匹配度的邀约；其他强技术同行也会主动结识。优秀工程师不是孤狼，而是专家网络的一部分，网络越大，越能做出更好的工作。

### [为什么每家前沿实验室都在使用我们的 Webhook 标准 | Svix Blog](https://www.svix.com/blog/why-every-frontier-lab-uses-our-webhook-standard/?utm_source=bonobo-press&utm_medium=newsletter&utm_campaign=leadership-in-tech-2-secondary)

Svix 于 2023 年发起的开放规范 Standard Webhooks 已成为 OpenAI、Anthropic、Google 和 xAI 共同采用的 Webhook 签名标准；随着深度研究、批处理、视频生成和长时间代理会话等 AI 任务从秒级变为分钟或小时级，轮询不再合适，四家前沿实验室转向事件驱动 Webhook，并统一到该规范，以复用签名验证、重放防护和密钥轮换等基础设施。

- 🚀 **四家实验室采用**：OpenAI、Anthropic、Google 和 xAI 都用 Standard Webhooks 签名 Webhook；OpenAI 于 2025 年 6 月先行，Google 于 2026 年 5 月跟进。
- 🧩 **OpenAI 用例**：覆盖 background responses、batch jobs、fine-tuning jobs 和 agent sessions；验证可用 OpenAI SDK，也可使用任意 Standard Webhooks 库。
- 🧩 **Google 用例**：Gemini API 的 batch jobs、Deep Research 和视频生成使用该规范；Google 发布文章称其实现严格遵循规范。
- 🧩 **Anthropic 用例**：Managed Agents 的 session 与 vault 事件以及组织级 Webhook 使用该规范；TypeScript SDK 的 `unwrap()` 实际调用 `standardwebhooks` 包并在末尾做 JSON 解析。
- 🔄 **xAI 反向验证**：Grok 作为接收方：调用方签名启动自动化的请求，Grok 按 Standard Webhooks 签名格式验证。
- ⚡ **长任务淘汰轮询**：AI 请求包含深度研究、数千提示的批处理、视频生成和长时间交互式代理会话后，循环 `GET` 查询不再合适；OpenAI 在 API 深度研究同一版本中推出 Webhook，Anthropic 则用事件通知会话空闲等待。
- 🛡️ **规范解决难点**：文章认为自行实现签名不难，难的是重放攻击、幂等性和零停机密钥轮换；Standard Webhooks 还提供现成库、签名调试器以及 ngrok、Kong 等网关支持，减少客户为多家实验室分别编写验证器的工作。
- 📊 **重试策略不同**：各实验室只在签名上一致：OpenAI 最长重试 72 小时，Gemini 为 24 小时，Anthropic 对 Managed Agents 事件在几分钟内最多尝试 3 次，随后丢弃事件并要求通过 API 对账。
- 📦 **开放且可自建**：规范开源且免费，无需 Svix 即可采用；Svix 提供的是面向企业、可持久化发送 Webhook 的托管方案，属于自行构建与购买之间的选择。

### [为可理解性而设计 - Schuster on Software](https://jschuster.org/blog/2026/11/19/design-for-understandability/)

在 LLM 生成大量代码的背景下，Jonathan Schuster 在 Google 内部 Code Health Summit 2025 的演讲提出，软件工程师的核心价值正转向判断与理解；应像设计可测试性一样设计可理解性，通过契约、数据不变式、隔离副作用和全局状态来实现局部推理，从而提升代码阅读、维护、测试与 LLM 协作效率。

- 🎯 **核心主张**：LLM 仍是会出错的实习生，代码质量责任仍在人类；未来 SWE 会更少写代码、更多阅读和理解代码，目标是无需运行测试也能预测每行代码的行为。
- 🧪 **类比可测试性**：单元测试曾因代码未按可测试性设计而难以普及，行业后来通过依赖注入等实践改变默认做法；可理解性也应成为设计要求，Google Code Health 指南强调可持续代码必须可理解，包括良好文档、易懂错误消息和清晰简单代码。
- 📝 **设计契约**：Design by Contract 用契约描述交互参与者承诺的可观察行为；`binarySearch` 示例约定有序列表返回首次出现索引、未找到返回 `-1`、无序列表行为未定义，调用方负责保证有序；契约区分意图与实现，让调用者只读被调方法契约即可局部推理。
- 🔧 **契约编写要点**：记录愿意承诺的行为，例如返回值，不必记录错误消息的具体文本；说明错误处理条件与信号方式，如特殊返回值或异常；调用者越多契约越难修改，私有方法较易调整，公共框架方法需仔细权衡成本与收益。
- 🧩 **数据不变式**：数据不变式是始终为真的数据声明；`proto` 对底层表示缺乏控制，适合传输但不适合排除非法状态；`Fridge` 始终有 Diet Coke 的示例要求识别、文档化、创建时建立、每次修改维持并长期演进维持不变式，使代码只关注当前状态而非追溯所有调用者。
- 🛡️ **隐藏输入输出**：函数除类型签名中的输入输出外还有隐藏输入输出；隐藏输出即副作用，包括修改全局变量或参数、数据库写入、RPC、打印到控制台；隐藏输入是依赖全局状态，包括全局变量、文件系统、权限、系统时钟；它们导致代码难测试、难复用、难推理。
- ⚙️ **隔离模式**：副作用必须发生在某处，但应被隔离；Command/Query Separation 要求方法要么执行副作用的命令，要么返回结果的纯查询，不能兼有；Functional Core, Imperative Shell 让内层模块专注纯业务计算，外层模块协调副作用，把复杂度限制在外层。
- 🧠 **局部推理**：三个实践统一于 local reasoning：只看当前代码块和直接交互组件的规格或契约即可下结论；契约界定调用方与被调方行为，不变式免除追溯调用者，隔离副作用限定影响范围；这减少需载入头脑和 LLM 的上下文，因上下文消耗 token 且有限，有利于 LLM 给出好建议。
- 🚀 **小步落地**：不要试图一次改造全部代码；先对新写方法应用这些实践，旧代码逐步处理；教队友并分享材料；可组织集体编程讨论可理解性在团队语境中的含义，Google 的 Monarch 团队采用 Design by Contract 取得了良好效果。
- 📚 **延伸与结论**：演讲推荐 Intellectual Control、The Humble Programmer、Parse Don’t Validate、Functional Core, Imperative Shell、The Power of Composition 等材料；当发现自己回退到全局推理时应暂停，追问能否改用契约、不变式、移动副作用或其他局部推理实践，使可理解性成为与可测试性同等重要的工程要求。

### [\<smarmelling\> — 3000、8080 及其他端口号的意外由来](https://smarmelling.com/posts/the-accidental-history-of-3000-8080-and-other-port-numbers.html)

文章梳理 3000、8080、5173、6379、1337/31337 等常见默认端口的来历，指出它们大多不是由端口稀缺性决定，而是早期项目选择后被后来者因理性、惰性或兼容性沿用的结果；这种“谢林点”式收敛让端口历史难以精确追溯，也解释了为何少数默认值长期占据开发环境。

- 🧩 **端口选择非技术必然**：计算机共有 65,536 个端口（含 0），其中 1,024–49,151 为注册/用户端口，可用数量并不少；常见默认端口的集中更像历史惯例和开发者共识，而非资源限制。
- 🔍 **3000 的来源**：Ruby on Rails 在 2004 年初始提交和早期文档中使用 3000，可能是重要普及者；Palantir 流媒体服务器早在 2002 年已将其作为默认 HTTP 端口，2001 年 9 月 IANA 归档也列出 HBCI 和 RemoteWare Client，最早来源无法确认。
- 🔗 **8080 与 HTTP 80**：CERN HTTPD 1998 年安装文档建议非特权测试端口常用 8001、8080 等；Debian netbase 2.14 于 1997-06-16 登记 webcache 8080/tcp 和 8080/udp；2001 年 IANA 快照称 http-alt 8080 为 HTTP Alternate（见 80）；Tomcat 默认配置和 Jenkins 进一步推动其在 Java 生态普及。
- 🎨 **5173 的 Vite 字谜**：Vite 默认端口 5173 来自文字游戏：51 对应 VI、73 对应 TE，拼出 VITE；原文承认罗马数字 VI 实际表示 6 但选择略过，使该端口兼具辨识度和趣味性。
- 💡 **6379 的 Redis 彩蛋**：Redis 默认端口 6379 在手机键盘上输入会得到 Merz，源自意大利模特 Alessia Merz；在 Salvatore Sanfilippo 与朋友语境中，该词曾代指愚蠢或无意义。
- ⚠️ **1337/31337 与黑客文化**：1337 和 31337 来自 leetspeak 的 leet/elite，被希望关联黑客文化的项目采用，也吸引 ShadyShell 木马等恶意软件利用该端口建立后门访问。
- 🔄 **惯例扩散机制**：Node.js 的 `app.listen(3000, () => console.log('Server running on port 3000'))`、Next.js、React 等沿用 3000，体现后来者因兼容性、简单性或不愿承担更改风险而跟随早期选择，形成谢林点并导致历史链条难追溯。
- 🔮 **作者的建议**：作者提出下次可选更易记的端口，如 7373 致敬 Chuck Norris of ports，或以 e 开头的项目使用 27182，以替代沉闷的默认端口号。

### [获取失败](https://queue.acm.org/doi/10.1145/3847288)

无法总结：获取内容失败，状态码 403。

### [获取失败](https://unsung.aresluna.org/deeper-dive-keyboard-differences-between-windows-and-macs/)

无法总结：获取内容失败，状态码 429。

### [Git 进阶：工作树、cherry-pick 与签名提交 | Larvitz Blog](https://hofstede.it/git-beyond-the-basics-worktrees-cherry-picks-and-signed-commits/)

这篇长文面向已经会用 init、add、commit、push 但想补齐 Git 中段能力的开发者，以 Git 2.56.1 在 Fedora 45 的测试为例，系统梳理从心智模型、配置、rebase/reflog、fixup、worktree、历史检索到提交签名和 lazygit 的日常工作流；核心结论是提交是快照、分支是可移动标签、已提交内容几乎不会丢失，签名用于证明来源而非代码正确性，重写历史会生成新提交并可能丢失签名。

- 🧠 **心智模型**：提交保存整棵目录树的快照而非差异，提交 ID 由内容和父提交哈希决定；分支只是指向某个提交的标签，HEAD 指向分支或提交，工作区、索引和 HEAD 构成三个比较位置，因此重写历史实际是创建新提交并移动标签。
- ⚙️ **推荐配置**：建议设置 pull.ff only、push.autoSetupRemote、fetch.prune、merge.conflictStyle zdiff3、diff.algorithm histogram、rerere.enabled、rebase.autoSquash、rebase.updateRefs 和 branch.sort -committerdate；相关最低版本包括 --force-if-includes 需 2.30、SSH 签名 2.34、zdiff3 2.35、push.autoSetupRemote 2.37、--update-refs 2.38。
- 🏢 **目录身份**：用 includeIf "gitdir:~/work/" 按目录条件加载 ~/.gitconfig-work，可自动为工作仓库切换 user.email，也可切换到不同签名密钥；路径末尾斜杠表示该目录及其所有子目录。
- 🔄 **合并与变基**：merge 保留真实历史并创建双父提交，rebase 在另一提交上重放并生成新 ID；作者规则是“自己的提交变基，共享的提交合并”。强制推送应使用 git push --force-with-lease --force-if-includes，避免覆盖同事未看到的推送。
- 🧩 **rerere 复用冲突解决**：启用 rerere.enabled 后，Git 记录冲突 preimage 和解决结果，再次遇到同一冲突时自动套用旧解决；仍会停下并把合并标记为冲突，需要人工检查后 git add，适合长期分支反复 rebase 或测试合并。
- 🛡️ **Reflog 回滚**：reflog 记录 HEAD 和分支移动，可用 git reset --hard cli@{1} 撤销变基；作者更信任分支 reflog 而非 ORIG_HEAD，因为 reset 会覆盖 ORIG_HEAD。reflog 默认保留 90 天，失联提交 30 天过期，且只记录提交，未提交改动仍会被 reset --hard 或 restore 销毁。
- 📦 **fixup 与自动压缩**：用 git commit --fixup=:/^parser:... 创建 fixup! 提交，配合 rebase.autoSquash 和 git rebase -i main 自动把修复折入目标提交；--fixup=amend:<commit> 还会替换目标提交信息，--squash=<commit> 保留两条信息待合并。
- 🔗 **栈式分支更新**：开启 rebase.updateRefs 后，重写 cli 会同时移动指向被重写区间的本地分支 parser；但在另一 worktree 中检出的分支不会被移动，rebase 输出会以注释提示，需要单独处理。变基前创建的 backup 分支也会被一起移动。
- 🔍 **range-diff 对比版本**：git range-diff main cli@{1} cli 按提交逐个比较旧版和新版分支；! 表示修改，= 表示除父提交外未变，< 表示只存在于旧序列。适合在 force-push 前确认变基只做了预期改动，不混入 main 上的无关变化。
- 🎯 **cherry-pick 回移**：git cherry-pick -x <commit> 把单个提交应用到当前分支并在信息中记录来源，适合 release 分支回移；git cherry -v 按补丁而非 ID 判断是否已存在。范围 A..B 不含 A，A^..B 含 A；冲突后可 --continue、--skip 或 --abort，合并提交需 -m 1。不要在两支最终会合并的功能分支间来回 cherry-pick。
- 💻 **worktree 并行工作**：git worktree add ../inigo-hotfix -b hotfix release-1.0 创建附加工作目录，各自拥有 HEAD、索引、工作文件和构建产物，共享对象库、引用、配置与 stash；同一分支只能在一个 worktree 检出。删除用 git worktree remove，误删目录后用 prune 清理，移动盘上的 worktree 可 lock 防止被清理。
- 🔗 **PR 审查工作树**：Forgejo、Gitea、GitHub 将 PR 暴露为 refs/pull/<n>/head；可 git fetch origin pull/104/head:pr-104 后 git worktree add ../inigo-pr-104 pr-104，或 fetch 后用 FETCH_HEAD 创建 detached worktree，在不打扰当前工作区的情况下构建和审查 PR。
- 📚 **历史检索与 bisect**：git blame -w -C 可忽略空白并追踪移动/复制行，blame.ignoreRevsFile 可跳过大规模格式化提交；git log -S 查找字符串增减，git log -L :parse:parser.py 查看函数历史；git bisect run 用退出码 0/非 0 二分，125 表示跳过无法构建的提交，1 到 127 中除 125 外表示坏提交。
- 🔑 **提交签名**：签名证明提交由持有某私钥的人创建，并因提交 ID 覆盖内容和历史而保护整条链；它不证明代码安全、不证明密钥归属，也不保证 author 字段真实。支持 openpgp、ssh、x509 三种格式；SSH 签名需 gpg.ssh.allowedSignersFile 映射身份与公钥，Forgejo 等可要求签名提交。
- 🛠️ **oct-git 智能卡签名**：oct-git 直接与 OpenPGP 卡通信，不需要 gpg-agent、scdaemon 或磁盘 keyring；设置 gpg.program=oct-git 且 user.signingkey 必须是卡片指纹，否则可能报 Odd number of digits；若 scdaemon 独占卡片，用 gpgconf --kill scdaemon 释放。Fedora 用 larvitz/openpgp-card COPR，FreeBSD 包为 security/openpgp-card-tools-git。
- ⚠️ **重写会丢签名**：rebase、amend、cherry-pick 都会创建新提交，普通 git rebase 产生的是未签名副本，需 git rebase -S、git cherry-pick -S 或按仓库设置 commit.gpgsign true 和 tag.gpgsign true；智能卡加触摸确认意味着十次提交要十次触摸。验证可用 git log --show-signature、%G? 占位符、git verify-commit 和 git verify-tag，发布标签应用 git tag -s。
- ⚡ **lazygit 快捷键**：lazygit 把本文操作映射为更少击键：空格按行/块暂存，F 创建 fixup、S 应用，ctrl+f 找当前改动基于的提交，i 进入交互式 rebase 后用 s/f/d/e，C/V 复制粘贴 cherry-pick，w 创建 worktree，z 按 reflog 撤销，b 进入 bisect；它仍调用 git 二进制并受仓库签名配置影响，撤销同样不保护未提交改动。
- ⚙️ **维护与边界**：git maintenance start 会注册仓库并按平台使用 systemd 用户定时器、cron、launchd 或 Windows 任务计划执行预取和 repack，stop 可撤销；文章明确不覆盖 submodules/subtrees、Git LFS/partial clone/sparse checkout、git filter-repo 清理全历史、hooks 和 plumbing 命令。
