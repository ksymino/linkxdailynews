## 11月29日 AI 前沿动态

> 自动汇总 | 时间窗口: 24h | 全局精选 20 条

---

## 要点汇总

- 模型前沿：国产团队以 8192 张昇腾训练 285B 模型并开源权重与训练手册; 深圳具身智能团队登顶三项榜单，并展示 25 台机器人协同家务
- 产业动态：Google 收紧 AI 助手访问 Gmail 与 Workspace 数据的方式; OpenAI 反诉 Apple 指控窃取商业机密; xAI 联创张国栋与戴自航创业，90 天做出互联网时光机; 报道称 OpenAI 推出隐私推理，并调整 GPT-6.2 额度错误; OpenAI 指控苹果员工窃取商业机密
- 算力追踪：报道称受限 Nvidia Blackwell 芯片现身上海数据中心
- 初创&融资：白泽通境四个月融资近亿元，逆势获得具身智能投资
- 研究关注：深圳河套学院与华为探索 Agent 自主优化昇腾 Kernel; 黎曼猜想证明通过六项独立检查; Stable Gated DeltaNet-2：稳定长上下文训练，128K RULER 提升 6.80 分; OS-Omni：跨六类操作系统评测长流程智能体，最强智能体成功率达 68.5%; Vernier 量化时间序列榜单分辨率：GIFT-Eval 可分辨 6.8 个名次
- X讨论：使用 Claude 证明黎曼猜想的数学家收到威胁; Hugging Face 恶意 GGUF 模型波及 2400 名用户; Carbon 被指仅用一个提示完成 43 页数学证明; Gemini 4 Neon 被曝存在新的内部使用方式

---

## 📖 详细参考

### 模型前沿
**国产团队以 8192 张昇腾训练 285B 模型并开源权重与训练手册**
- 一项国产芯片训练千亿参数大模型的项目公开了模型权重和 32 页训练手册。相关训练使用 8192 张昇腾芯片，模型规模为 285B，为复现训练过程提供了公开材料。
  > 💡 权重与完整训练手册同步公开，有助于降低国产算力大模型的复现门槛，并为其他团队评估昇腾训练方案提供可核验参考。
   - 来源: [量子位](https://www.qbitai.com/2026/11/513535.html)

**深圳具身智能团队登顶三项榜单，并展示 25 台机器人协同家务**
- 一个来自深圳的具身智能团队在相关评测中取得三项榜单第一。团队同时展示了 25 台机器人同场执行家务任务，并计划于明年实现量产。
  > 💡 榜单成绩与多机器人同场演示共同指向系统化落地进展，但明年量产的实际规模和交付稳定性仍需后续验证。
   - 来源: [新智元](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652745576&idx=1&sn=2b7095ff3de128454b566097c54b9992)

### 产业动态
**Google 收紧 AI 助手访问 Gmail 与 Workspace 数据的方式**
- Google 宣布调整 AI 助手访问 Gmail 及其他 Workspace 应用数据的方式，并引发企业客户和开发者的反对。按照将于二月生效的规则，AI 智能体访问 Workspace 文件时需要使用专门协议，而不再沿用传统软件使用的同一 API。该变化可能增加企业接入业务数据和构建智能体的复杂度。
  > 💡 Google 正把智能体访问企业数据从通用 API 路径转向受控协议，短期增加开发摩擦，长期可能强化 Workspace 的访问治理与平台控制力。
   - 来源: [The Information](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps)

**OpenAI 反诉 Apple 指控窃取商业机密**
- Financial Times 报道称，OpenAI 已就商业机密争议对 Apple 提出反诉。OpenAI 在诉状中称，Apple 通过相关安排限制员工离开；Apple 则表示，OpenAI 的反诉旨在转移对其诉讼实质的注意力，并称 OpenAI 已被要求停止使用 Apple 的机密信息。该诉讼目前仍处于早期阶段。
  > 💡 双方指控显示，AI 竞争已延伸至人才流动、员工约束与商业机密保护，诉讼走向可能影响行业内部治理和诉讼策略。
   - 来源: [Daring Fireball](https://www.ft.com/content/af599e07-d44c-4068-ab84-6ee3c85551d4?syn-25a6b1a6=1)

**xAI 联创张国栋与戴自航创业，90 天做出互联网时光机**
- 量子位报道，xAI 联合创始人张国栋与戴自航开始创业。相关报道表示，两人用 90 天做出了一款互联网时光机，但现有证据未提供产品的具体功能与适用范围。
  > 💡 知名创业者快速推出新产品值得关注，但当前信息不足以判断其产品定位和实际市场价值。
   - 来源: [量子位](https://www.qbitai.com/2026/11/513507.html)

**报道称 OpenAI 推出隐私推理，并调整 GPT-6.2 额度错误**
- 新智元的标题称，OpenAI 推出了隐私推理功能。标题同时称 GPT-6.2 修正了额度错误，但现有来源未提供功能细节、调整范围或官方确认。
  > 💡 隐私推理与额度纠错都可能影响开发者使用，但目前只有标题级信息，需等待官方说明核实具体影响。
   - 来源: [新智元](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652745576&idx=2&sn=46f3c08c790a24b5ebca7731e8518434)

**OpenAI 指控苹果员工窃取商业机密**
- 据 OpenAI 的说法，一名苹果员工加入 OpenAI 后，可能窃取了商业机密。这名员工在 OpenAI 工作约半年后回到苹果。
  > 💡 此事显示，AI 行业人才流动正在伴随商业机密保护与法律竞争，模型公司的核心人才管理边界已成为重要风险点。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651076822&idx=2&sn=c88ee3f694b4e830cdc2e12fd66da9e6&chksm=85da6b8766ffaa07132ed7603ba65ea3d2c927480cc17556084ef7e0dfc3670cb9373d0a1f2e&scene=0&xtrack=1)

### 算力追踪
**报道称受限 Nvidia Blackwell 芯片现身上海数据中心**
- 据 Bloomberg 报道，两家中国企业在一处与 Alice Huang 及 Megaspeed 有关联的上海数据中心部署了 Nvidia Blackwell 芯片。申报文件显示，该设施包括 GB300 NVL72 机架；另一家公司披露了采用 Blackwell 芯片的 GB200 服务器。相关设备被申报为抵押物或出现在融资材料中，而此前向中国出口此类芯片需要美国许可。
  > 💡 申报序列号与融资文件提供了此前缺少的硬件落地线索，显示中国数据中心对受限高端 Nvidia 芯片的实际使用可能比公开信息所显示的更深入。
   - 来源: [Daring Fireball](https://www.bloomberg.com/news/articles/2026-11-27/nvidia-blackwell-chips-turn-up-at-china-site-tied-to-alice-huang?accessToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzb3VyY2UiOiJTdWJzY3JpYmVyR2lmdGVkQXJ0aWNsZSIsImlhdCI6MTc5NTc4ODgyMywiZXhwIjoxNzk2MzkzNjIzLCJhcnRpY2xlSWQiOiJUUDFVMFJUOU5KTFMwMCIsImJjb25uZWN0SWQiOiI3QTcxRTEyQjY2RTM0RkI3ODlCQTA5NEZBQzVGMkE0OSJ9.tcyYBUyKr7A_4Qyf4S69z95uT1ZiyuOyOOZi73bhQ7Q&leadSource=article-gifting)

### 初创&融资
**白泽通境四个月融资近亿元，逆势获得具身智能投资**
- 机器之心指出，今年秋季具身智能融资明显降温，单月融资额已从上半年月均 150 亿元以上降至刚过 100 亿元。合肥一支成立不到半年的中科大“00 后”团队白泽通境，却在四个月内连续完成融资，累计金额接近亿元。
  > 💡 资本收缩并未停止对具身智能项目的投入，资金正从行业普涨转向少数团队的集中支持。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651076822&idx=1&sn=5fd55da9ad7ea848921603193d83e63f&chksm=8531d705a2189f79597f80dbf6b7a933f169b703ee55696744ae0ae58643aceb677fa22f8272&scene=0&xtrack=1)

### 研究关注
**深圳河套学院与华为探索 Agent 自主优化昇腾 Kernel**
- 深圳河套学院联合华为 GTS AI 团队，从垂域真实训推负载出发，研究让 Agent 自主优化昇腾底层算子。该研究源于 GTS 实际业务中提升国产算子效率与释放算力价值的需求，并引起 Anthropic 联合创始人 Jack Clark 关注。
  > 💡 将真实训推负载接入算子自动优化，有望把国产算子的性能提升从人工调优推进到智能体闭环，但仍需以跨任务稳定性和实际收益验证其通用性。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651076822&idx=3&sn=cf2cdb6dd460200c737fd87e239c5f6c&chksm=852562effe532f617f3920637ee2eb8c60c44effc93d61ccbf96c22aae4173bbdb54b627c54d&scene=0&xtrack=1)

**黎曼猜想证明通过六项独立检查**
- 量子位报道称，黎曼猜想的证明已通过六种独立检查。现有证据表明，该证明完成了多路径验证。
  > 💡 六项检查全部通过是重要验证进展，但仅凭所给信息尚无法判断证明是否已获得数学界正式认可。
   - 来源: [量子位](https://www.qbitai.com/2026/11/513484.html)

**Stable Gated DeltaNet-2：稳定长上下文训练，128K RULER 提升 6.80 分**
- 论文提出 Stable Gated DeltaNet-2，针对 Gated DeltaNet-2 在长上下文训练中因擦除方向不对称而出现状态指数增长的问题，引入对称擦除与衰减调节的残差写入。论文建立了循环状态增长的 O(T) 上界，同时保留分块并行计算能力。在约 16 亿参数模型实验中，该方法完成稳定训练并改善长上下文检索；在循环设置下，其 128K 平均 RULER 得分较 GDN-2 提高 6.80 分，在混合设置下，九项下游任务平均准确率提高 0.62 分。
  > 💡 该工作从状态更新机制入手改善长上下文稳定性，并兼顾分块并行效率，为高效循环模型的继续训练提供了可量化的技术路径。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2611.34051)

**OS-Omni：跨六类操作系统评测长流程智能体，最强智能体成功率达 68.5%**
- 论文提出 OS-Omni，一个面向 Windows、Ubuntu、macOS、iOS、Android 和 Web 环境的跨平台计算机操作智能体评测基准与执行环境。第一版包含每个平台 48 项任务和 12 项桌面端与 Android 手机的跨平台工作流，并提供可复现初始化、平台适配器、轨迹记录、可执行的最终状态评估器及服务支持型应用。人类研究显示，OS-Omni 任务平均需要 67.54 次交互，明显高于 OSWorld 所列的 15.0 次；在第一版评测中，表现最佳的 Claude Opus 5.5 平均成功率为 68.5%，低于人类参考值 77.3%，但不同平台之间存在明显差异。
  > 💡 跨操作系统、持久状态和长流程共同提高了任务难度，结果显示当前智能体在 iOS 与 macOS 上仍有较大短板，平台鲁棒性尚不足以支撑稳定的通用电脑操作。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2611.34232)

**Vernier 量化时间序列榜单分辨率：GIFT-Eval 可分辨 6.8 个名次**
- 论文提出 Vernier，利用榜单已经公开的数据文件计算榜单分辨率，并识别无法与领先者区分的条目及排名在新增参赛者后是否改变。GIFT-Eval 的分辨能力为 6.8 个名次，相邻条目相差 0.91，其前十名之间不足两个可分辨步长；fev-bench、Chronos Benchmark II 和 TIME 的分辨率则为相邻条目差距的 3.6 至 19 倍。BOOM 凭借 2554 条独立时间序列成为唯一能够分辨前十名的榜单；在四个榜单中，按整个参赛池排名的规则反转了 43 对前十名条目。研究还指出，模型获得的历史数据长度未被记录，而缩短历史长度会使四种开放模型中的三种误差上升，其中两种上升 15%。Vernier 支持通过一条命令为公开逐数据集分数的榜单生成分辨率报告。
  > 💡 现有榜单的细小名次差可能缺乏统计意义，零样本时间序列评测应同时披露分辨率、输入历史长度和新增参赛者对排名的影响。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2611.31619)

**InitFree-SfM：以度量深度和几何约束改进无初始化三维重建**
- 论文提出 InitFree-SfM，将学习对应关系、度量深度、深度一致的轨迹构建与联合度量优化结合到无初始化 SfM 流程中。该方法还提出深度增强 OSE，在 OSE 的方向约束之外约束地标沿视线方向的位置。实验显示，其在现有 SfM 基准上的三维重建准确率显著优于其他无初始化 BA 方法，并在低重叠图像集合上达到与成熟 SfM 流程有竞争力的准确度。
  > 💡 研究结果说明，无初始化的三维重建不能只依赖代理目标优化，几何约束与度量深度是提升实用可行性的关键。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2611.31516)

**表格基础模型内部表征可度量金融关联，纳入 SEC 数据后收益估计持续为正**
- 论文使用四个表格基础模型的冻结表征，在覆盖 2011 年至 2025 年美国股票的Spatial 资产定价模型中度量金融差异。研究发现，在纳入广泛的 SEC 申报数据后，基于这些表征估计的收益相对于使用相同披露信息直接计算距离的收益持续为正。论文据此提出，表格基础模型不仅可以作为预测器，也可作为度量经济结构的工具。
  > 💡 这项研究把表格基础模型的内部表征从不可解释的模型状态转化为可分析的金融关系信号，为同业选择、风险归因和基于网络的资产定价提供了新路径。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2611.31491)

### X讨论
**使用 Claude 证明黎曼猜想的数学家收到威胁**
- 量子位报道称，一位使用 Claude 证明黎曼猜想的“90后”数学家收到了威胁。为证明黎曼猜想，他已经准备了十几年。现有材料未说明威胁的具体来源与处置进展。
  > 💡 事件凸显数学家在做高风险前沿研究时面临的人身安全压力，也反映 AI 辅助数学证明可能带来的社会关注与治理问题。
   - 来源: [量子位](https://www.qbitai.com/2026/11/513463.html)

**Hugging Face 恶意 GGUF 模型波及 2400 名用户**
- Hacker News 收录了一篇关于 Hugging Face 隐藏恶意软件 GGUF 模型的分析。该分析称，相关恶意模型已波及 2400 名受害者。
  > 💡 模型文件分发平台需要把模型内容审查与用户侧安全检测纳入发布流程，避免恶意文件借助热门模型渠道扩散。
   - 来源: [Hacker News](https://malspark.com/blog/malicious-gguf-models-hugging-face)

**Carbon 被指仅用一个提示完成 43 页数学证明**
- 据报道，Carbon 使用一个提示在 103 分钟内完成了 43 页证明。相关报道将其与 Astra、Fable 未解决的题目进行了对比。
  > 💡 标题所呈现的效率差异值得关注，但现有证据不足以核验证明质量、适用范围及测试条件，暂不宜据此判断其通用数学能力。
   - 来源: [新智元](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652745576&idx=3&sn=a49245a39f77280484e491ad288684d2)

**Gemini 4 Neon 被曝存在新的内部使用方式**
- 据报道，Gemini 4 Neon 的使用涉及先删除旧规则，再按新的内部方式调用。该报道将这一做法介绍为 Gemini 4 Neon 的“内部打开方式”。
  > 💡 现有证据仅显示社区正在传播新的提示使用方式，尚不足以确认其对 Gemini 4 Neon 效果的普遍提升。
   - 来源: [量子位](https://www.qbitai.com/2026/11/513555.html)


---
*更新时间: 2026-11-29 11:09*