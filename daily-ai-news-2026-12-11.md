## 12月11日 AI 前沿动态

> 自动汇总 | 时间窗口: 24h | 全局精选 20 条

---

## 要点汇总

- 模型前沿：OpenETA 开源 ETA0-27B：不外接动作头，以多模态方式生成具身动作; 国产触觉灵巧操作模型全栈开源：触觉训练数据扩大近 10 倍，登顶四大榜单
- 产业动态：NASA 发布 Nancy Grace Roman 空间望远镜首批七幅高分辨率图像
- 算力追踪：AI 数据中心运营商 GigaEnergy 获 4.65 亿美元 B 轮融资，CIV 领投; 美国国会拟限制中国企业远程访问境外 AI 算力; Nscale 暂停西弗吉尼亚州 Anthropic 数据中心项目; AMD 推出基于 DMA 的通信方案：释放 MI355X 计算单元用于 PyTorch 训练
- 初创&融资：LiteLLM 获 2470 万美元战略投资：统一连接企业模型与智能体; 美国 AI 初创公司更早转向债务融资：早期债务交易中位数升至 1100 万美元; AI Agent 电信基础设施商 AgentPhone 获 450 万美元种子轮融资; 电池隔膜生产商海得利兹获近亿元 A 轮融资; 深海工程装备商未来机器人完成数亿元融资，研发全电驱动与大深度作业装备
- 研究关注：CausalViT：百万视觉 Token 下保持固定历史内存，图像理解平均提升 3.40 分; WeMM-Embedding-Omni：统一多模态嵌入，35B-A3B模型在MMEB-v3取得65.4分; Spec2Repo：从行为规范生成完整软件仓库，最佳模型功能完成率为73.2%; CAMR：条件吸引与边缘排斥加速扩散模型蒸馏，训练时间较DMD2减少约80%
- X讨论：Broadcom AI 芯片设计业务加速扩张，竞争压力延伸至 Nvidia; CryoAnalysisBench 检验 AI 重建分子结构能力，GPT-6.2 Astra 匹配部分专家结果; 欧盟有害操纵评测开放标准化报告：首批 16 项结果与运行详情可查; ZAYA1.5-8B-Diffusion发布模型页，主打SWE-bench Verified与解码效率

---

## 📖 详细参考

### 模型前沿
**OpenETA 开源 ETA0-27B：不外接动作头，以多模态方式生成具身动作**
- 上海创智学院 OpenETA 团队正式发布并开源具身智能体模型 ETA0-27B。该模型不采用传统 VLA 模型为视觉语言模型外接专用动作头的方式，也不进行开环的单步动作回归，而是通过多模态方式生成动作，并面向端侧部署场景。现有证据未披露其具体架构、训练规模或评测成绩。
  > 💡 ETA0-27B 探索了区别于专用动作头和单步动作回归的具身建模路径，端侧适配也有利于降低部署依赖。由于可用信息没有提供任务成功率、推理开销或端侧硬件表现，目前难以判断其相对现有 VLA 方案的实际优势。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651079876&idx=3&sn=8361fb1f06cd719b3b7d2dc9f98cae09&chksm=85aa4fd1c17a8d775508b3890d8d04fd8345c1f98beddf90f192a1e62e3b59254ab769e13a7a&scene=0&xtrack=1)

**国产触觉灵巧操作模型全栈开源：触觉训练数据扩大近 10 倍，登顶四大榜单**
- 量子位报道，一款国产触觉灵巧操作模型已实现全栈开源，其触觉训练数据规模扩大近 10 倍。该模型在四项榜单中取得领先位置，报道给出的对比对象包括 GPT-6 Astra 与 Fable 5.2。
  > 💡 触觉数据规模与多榜单领先同时出现，说明具身智能的竞争重点正在从通用策略扩展到以触觉为关键输入的操作能力，但具体领先幅度仍需完整评测数据支撑。
   - 来源: [量子位](https://www.qbitai.com/2026/12/516393.html)

### 产业动态
**NASA 发布 Nancy Grace Roman 空间望远镜首批七幅高分辨率图像**
- NASA 发布了 Nancy Grace Roman 空间望远镜的首批七幅图像，用于展示该望远镜快速开展高分辨率宇宙巡天的能力，并验证未来直接成像太阳系外行星所需的新技术。其中最大一幅图像包含 100 亿像素。这些图像预览了 Roman 后续巡天计划，可用于研究暗能量、暗物质、太阳系外行星等课题。
  > 💡 首批图像展示了 Roman 以百亿像素级分辨率进行大范围巡天的技术基础，其数据后续可同时服务宇宙学与系外行星直接成像研究。
   - 来源: [Daring Fireball](https://science.nasa.gov/mission/roman-space-telescope/first-images)

### 算力追踪
**AI 数据中心运营商 GigaEnergy 获 4.65 亿美元 B 轮融资，CIV 领投**
- GigaEnergy 是一家集 AI 数据中心开发、运营和设备制造于一体的垂直一体化厂商，已形成从通电地块、工厂预制模块、建设到自持运营的业务模式。公司称，其 GigaBase 产品可将供电、冷却和计算八大模块在工厂并行制造，使园区级 AI 数据中心最快九个月交付；GigaPod 则是面向芯片无关场景的 1.4 MW 液冷计算单元，单个 Pod 支持 22 个机架。公司目前持有 14 个获得公用事业批准的通电地块，其得州 Hunt County 的 60 MW Project Clay 已与一家美国 AI 云厂商签订十年租约。本轮 4.65 亿美元 B 轮融资由 CIV 领投，Spark Capital 参投。
  > 💡 这笔融资显示，资本正在支持将供电、液冷、模块化建设和长期运营整合到一体的 AI 数据中心交付体系。其通电地块储备和已签署的长期租约为扩建能力提供基础，但九个月交付属于公司口径，仍需以实际项目进度检验。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709699)

**美国国会拟限制中国企业远程访问境外 AI 算力**
- 据 The Information 报道，美国众议院和参议院公布的《国防授权法案》版本均包含限制中国企业远程访问先进 AI 芯片的相同条款。两院仍在协调最终文本，拟议条款涉及 Oracle、Microsoft 等美国服务商位于中国境外数据中心的服务器，并可能延伸至美国境内部署的服务器。该条款意在补上商务部工业与安全局此前规则未能阻止中国企业访问美国 AI 服务器的漏洞，但最终限制范围仍有待立法文本确定。
  > 💡 拟议条款可能从远程访问层面进一步收紧中国企业使用美国先进 AI 算力的通道，并扩大合规范围。其潜在影响取决于最终措辞、可执行机制以及云服务商对客户访问链路的核查能力。
   - 来源: [The Information](https://www.theinformation.com/articles/congress-moves-cut-chinese-access-u-s-based-ai-compute)

**Nscale 暂停西弗吉尼亚州 Anthropic 数据中心项目**
- AI 云计算服务商 Nscale 表示，已因融资问题暂停西弗吉尼亚州 Monarch Compute Campus 的相关工作，并开始有序缩减项目规模。The Information 指出，此举反映出 AI 数据中心项目融资环境趋紧，利率上升且投资者筛选标准提高。
  > 💡 模型算力需求仍未转化为已落实的基础设施供给，信用条件正成为大型数据中心项目推进速度的关键约束。
   - 来源: [The Information](https://www.theinformation.com/briefings/nscale-begins-pause-work-large-data-center-project-anthropic)

**AMD 推出基于 DMA 的通信方案：释放 MI355X 计算单元用于 PyTorch 训练**
- AMD ROCm 发布面向 PyTorch 大模型训练负载的 DMA 通信方案，重点处理计算与通信重叠时的额外开销。传统 RCCL 实现在 MI355X 上使用 64 个计算单元传输数据，占总 256 个计算单元的 25%，这些单元无法同时执行有效计算。AMD 表示，云服务商客户希望进一步减少通信与计算重叠造成的性能损耗。
  > 💡 该方案瞄准大模型集群中通信资源挤占计算资源的问题，AMD 正以软件优化提升昂贵加速器的有效利用率。
   - 来源: [AMD ROCm Blogs](https://rocm.blogs.amd.com/software-tools-optimization/rccl-sdma-pytorch/README.html)

### 初创&融资
**LiteLLM 获 2470 万美元战略投资：统一连接企业模型与智能体**
- 开源人工智能网关平台供应商 LiteLLM 获得 2470 万美元战略投资，由 Kleiner Perkins Caufield & Byers 全球团队领投，Y Combinator、Pioneer Fund、First Harmonic 和 Gravity Fund 参投。LiteLLM 以 OpenAI 兼容 API 为统一入口，连接 140 多家模型提供商、近两千个模型以及 MCP 服务器和智能体，并支持企业自建云、本地服务器和气隙环境部署。平台还提供成本追踪、预算拆分、访问控制、自动路由和故障切换能力。
  > 💡 投资方押注的是模型之上的企业连接与治理层，其价值来自统一入口、成本可视化和供应商切换能力，而不只是模型代理接口。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709714)

**美国 AI 初创公司更早转向债务融资：早期债务交易中位数升至 1100 万美元**
- The Information 报道，美国风险投资支持的早期初创公司开始更早采用债务融资，其中 AI 芯片和 AI 软件企业也在其中。PitchBook 数据显示，美国风险投资的早期债务交易中位金额今年升至 1100 万美元，高于 2025 年的 300 万美元。部分贷款除其他费用外，利率超过 12%，且不少贷款采用浮动利率或分阶段提取。
  > 💡 AI 初创企业正在用债务提前换取扩张资金，但较高利率和分阶段提款会放大收入与支出波动带来的融资压力。
   - 来源: [The Information](https://www.theinformation.com/articles/ai-startups-borrowing-earlier-bigger)

**AI Agent 电信基础设施商 AgentPhone 获 450 万美元种子轮融资**
- AgentPhone 构建 Agent 原生电信层，开发者可通过一个 API 为自主 Agent 开通专属号码，并通过统一 Webhook 处理语音通话、短信、RCS、iMessage 和 WhatsApp 等消息。平台提供 Python/Node SDK、REST API 与原生 MCP Server，已接入 Google ADK、LangChain、Replit、Vercel、Alchemy、Stripe 等生态，服务销售跟进、2FA 收件箱、AI 前台和预约确认等场景。AgentPhone 本轮获得 450 万美元种子轮融资，投资方包括 Robinhood Ventures、Rebel Fund、Pioneer Fund、Y Combinator 和 Swift Ventures。
  > 💡 AgentPhone 正把电话号码、跨渠道消息和实时语音转写封装成 Agent 可调用的基础设施，并以按消息和通话用量计费的方式探索商业闭环；本轮资金将支撑其全球渠道扩展与运营商资质申请。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709683)

**电池隔膜生产商海得利兹获近亿元 A 轮融资**
- 海得利兹主要生产 PPtec 系列高温质子交换膜，该产品属于固体聚合物电解质，可应用于全钒液流电池和电化学污水处理等领域。海得利兹近日获得近亿元人民币 A 轮融资，由京国瑞领投，黄海金控和江苏高投参投。
  > 💡 本轮融资显示资本正关注高温质子交换膜在液流电池等电化学系统中的材料机会，但现有证据未披露资金用途及产能规划。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709666)

**深海工程装备商未来机器人完成数亿元融资，研发全电驱动与大深度作业装备**
- 山东未来机器人完成数亿元人民币新一轮融资，由兖矿资本旗下上海兖矿资产战略领投，中信建投、中信保参与投资，泰合资本担任长期财务顾问。公司拥有自主研发的关键技术和完整产业链，产品应用覆盖油气管道与线缆敷设巡检、水下施工、探矿采矿、水下搜救及海洋监测等领域。本轮资金将用于全电驱动和大深度深海作业装备研发、工作级ROV规模化量产，以及国内外市场拓展。
  > 💡 这笔融资的用途较集中，体现出深海工程装备厂商正同时推进作业能力升级与产品规模化，但后续仍需关注量产交付和海外市场拓展的兑现进度。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709709)

### 研究关注
**CausalViT：百万视觉 Token 下保持固定历史内存，图像理解平均提升 3.40 分**
- 论文提出 CausalViT，一种面向百万级视觉 Token 的原生因果视觉编码器，通过 3:1 混合时空骨干架构，在固定大小循环状态中传递长时上下文，同时保留细粒度空间语义。该模型先在 200 亿组图文对预训练，再使用 50 亿组图文对及 100 万小时视频文本数据训练。公平比较下，CausalViT 在图像检索、图像理解和冻结编码器长视频基准上超过主流视觉编码器，图像理解平均提升 3.40 分；配套的 PatchSelector 可移除 60% 至 75% 的视觉 Token，在 256K 上下文下实现 2.23 倍 LLM 预填充加速且准确率损失接近于零。
  > 💡 CausalViT 将固定内存、严格跨帧因果性与视觉 Token 稀疏化结合，为小时级视频、直播视频流和多轮多模态 Agent 提供了可扩展的视觉骨干；其价值尤其体现在长视频上下文与下游预填充成本控制上。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.11463)

**WeMM-Embedding-Omni：统一多模态嵌入，35B-A3B模型在MMEB-v3取得65.4分**
- 论文提出WeMM-Embedding-Omni模型家族，参数规模覆盖0.9B至35B-A3B，支持文本、图像、视觉文档、独立音频、音视频及交错输入，并采用三阶段训练流程。论文指出，35B-A3B模型在MMEB-v3上达到65.4分，在MAEB音频和MVEB音视频基准上较现有基线领先近10分，同时在MIEB-lite与MTEB检索任务上取得领先表现。论文还称，模型在微信真实应用的内部任务中较强基线取得显著提升，并已开放模型权重与代码。
  > 💡 该工作将多种模态、检索和闭集决策纳入统一双编码器，并兼顾0.9B小模型与35B-A3B大模型，为跨模态检索和端侧应用提供了可扩展的模型族，但内部应用增益仍缺少公开数据佐证。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.15097)

**Spec2Repo：从行为规范生成完整软件仓库，最佳模型功能完成率为73.2%**
- 论文提出Spec2Repo基准，通过150项任务、5种编程语言和16597个测试用例，评估语言模型仅依据行为规范从空工作区生成软件仓库的能力。该基准不向模型提供模块布局或函数签名，而是通过公开接口逐项及跨组件验证需求，并以功能完成率衡量通过全部测试的能力比例。论文指出，在两种智能体框架下对6个前沿语言模型进行大规模评测，最佳模型解决了数据集中73.2%的能力；模型失分主要集中在组件交接处的一两项行为遗漏。
  > 💡 Spec2Repo把仓库级软件生成的难点从代码可运行推进到需求完整落地，组件边界的行为交接已成为更关键的瓶颈，现有模型尚难接近完整交付。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.13254)

**CAMR：条件吸引与边缘排斥加速扩散模型蒸馏，训练时间较DMD2减少约80%**
- 论文提出Conditional Attraction and Marginal Repulsion框架，将教师模型给出的条件与无条件分数差所形成的场，与针对生成器边缘分布的样本排斥场相结合。该方法通过跨条件共享队列近似不断变化的生成器边缘分布，无需额外训练辅助扩散模型，也不需要为每个条件收集大量生成样本。论文指出，在3个Stable Diffusion 3骨干上的实验中，CAMR在提升生成质量的同时，将训练时间较DMD2缩短约80%。
  > 💡 CAMR针对扩散蒸馏中辅助模型和大批量采样两项主要成本进行联合简化，为少步文本生成图像的训练效率提供了更直接的改进路径。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.14481)

### X讨论
**Broadcom AI 芯片设计业务加速扩张，竞争压力延伸至 Nvidia**
- The Information 指出，AI 芯片设计是 Broadcom 增长最快的业务之一，可作为观察 Nvidia 竞争态势的参考。Broadcom 为包括 Google、OpenAI 和 Meta Platforms 在内的多家科技公司协助开发自有 AI 芯片，而 Nvidia 主要设计和销售自研芯片，两家公司业务模式并不完全相同。Broadcom 最新季度业绩发布时，恰好也正值 Nvidia 延迟披露季度证券文件。
  > 💡 Broadcom 的 AI 芯片业务增长表明，大型科技客户自研芯片已成为 Nvidia 之外的重要供给路径。不过，自研芯片与 Nvidia 的通用加速计算产品并不完全可比，其商业影响仍需结合具体出货量、客户部署规模和整体份额观察。
   - 来源: [The Information](https://www.theinformation.com/articles/broadcoms-fast-growing-ai-chip-business-means-nvidia)

**CryoAnalysisBench 检验 AI 重建分子结构能力，GPT-6.2 Astra 匹配部分专家结果**
- OpenAI 与 Ligo Biosciences 共同构建 CryoAnalysisBench，以 100 项冷冻电镜任务测试 AI 的分子结构重建能力。在部分较简单的分子结构任务上，GPT-6.2 Astra 的结果达到专家水平。现有证据未说明该模型在全部任务上的表现，也未披露与基线模型的完整对比。
  > 💡 CryoAnalysisBench 为评估冷冻电镜结构重建中的 AI 能力提供了专门任务集，GPT-6.2 Astra 在较简单结构上匹配专家结果具有代表性。其实际科研价值仍需更多任务数据和独立复现实验确认。
   - 来源: [OpenAI News](https://openai.com/index/reconstructing-molecular-structures-with-ai)

**欧盟有害操纵评测开放标准化报告：首批 16 项结果与运行详情可查**
- 欧盟委员会于 2026 年 12 月 9 日发布《Evaluating AI Models for Harmful Manipulation》，相关评测由 CeSIA、Apart Research、Transluce、Equistamp、Prolific、FAR.AI 和 Princeton University 承担，并受欧盟 AI Office 委托。首批 16 项评测的结果和运行详情已按 Every Eval Ever（EEE）模式公开，并可通过 Evaluation Cards 访问，以便研究人员、实践者和政策分析师查看各项评测设置。
  > 💡 把评测结果、运行细节与统一结构一并开放，有助于提升有害操纵评测的可复核性和跨项目可比性，也为监管机构、研究人员与模型开发者提供了共同检查评测口径的基础。
   - 来源: [HuggingFace Blog](https://huggingface.co/blog/evaleval-eu-ai-office)

**ZAYA1.5-8B-Diffusion发布模型页，主打SWE-bench Verified与解码效率**
- ZAYA发布ZAYA1.5-8B-Diffusion相关模型页面，原始标题称该模型在SWE-bench Verified上取得61.1%，解码速度提升2.1倍。当前可用事实仅包含页面标题与链接，未提供模型架构、评测方法、部署条件或成绩复现依据。
  > 💡 该条目目前只能确认模型页面及标题所列成绩主张，缺少评测细节与独立验证，不宜仅凭标题判断其实际软件工程能力或推理效率优势。
   - 来源: [Hacker News](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)


---
*更新时间: 2026-12-11 09:32*