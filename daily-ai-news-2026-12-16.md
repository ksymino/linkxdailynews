## 12月16日 AI 前沿动态

> 自动汇总 | 时间窗口: 24h | 全局精选 20 条

---

## 要点汇总

- 模型前沿：阿里发布世界模型 HappyOyster 1.5：新增实时文本指令控制，画面 1 秒响应; Ash 在 8GB Jetson 上控制真实机器人臂，技能由仿真学习; 正行创新开源 Lento 1.0：真机端到端闭环决策迈入亚秒级
- 产业动态：报道称 Nvidia 暂停向中国客户发运至少四款合规 AI 芯片; 清程极智首发昇腾 950 与 DeepSeek 超高速推理方案，单请求输出达 1300 Token/s; Google 发布面向消费者的 Gemini 智能体，接续此前产品布局; 纯仿真训练系统开源，效果据称逼近遥操作训练; AMD 展示 Strix Halo 本地智能体编程：模型可在终端检查文件、修改代码并执行命令
- 算力追踪：Nvidia 拟向部分 neocloud 出租 AI 芯片：近期现金回收或降低，折旧压力上升; 国产超节点采用单柜 192 卡全互连架构; Cloudflare 签下 86 亿美元 AI 客户算力协议：七年期、七成九为 CPU 计算容量; 报道称 Nscale 曾与 Google 商讨投资及 TPU 芯片交易
- 初创&融资：AI 智能体搜索公司 Exa 月收入翻倍，披露完成 5 亿美元融资; 金刚石散热材料商 Kara 获 820 万美元种子轮：切入 AI 芯片局部热点散热; 一级市场 AI 情报平台 Gain AI 获约 1.5 亿美元战略投资
- 研究关注：UBC 华人团队以统一框架仿真流体、布料和蛋白质，构建物理世界 Transformer; ArcheOne-3D：原生三维定位超越专用模型，机器人任务成功率提升 4.2%; Track Action Model：将三维点追踪器改造为通用机器人操作策略
- X讨论：AMD 将开源 ROCm Hyperloom 扩展至 Radeon GPU 与 Ryzen AI Max+ 395; FLy 推进前沿 MoE 模型部署：训练免 loosening 验证扩展至三种前沿部署

---

## 📖 详细参考

### 模型前沿
**阿里发布世界模型 HappyOyster 1.5：新增实时文本指令控制，画面 1 秒响应**
- 12 月 15 日，阿里巴巴发布新一代世界模型 HappyOyster 1.5。现有证据显示，该版本新增实时文本指令控制能力，并可在一秒内响应画面。
  > 💡 实时文本控制与秒级响应降低了用户干预世界模型的门槛，但现有信息不足以评估生成质量、指令遵循范围及复杂场景下的一致性。
   - 来源: [量子位](https://www.qbitai.com/2026/12/517377.html)

**Ash 在 8GB Jetson 上控制真实机器人臂，技能由仿真学习**
- MultiverseComputingCAI 团队让 Ash 在 Jetson Orin Nano Super 的 8GB 内存环境中控制真实机器人臂。团队针对低成本开源机器人臂 SO-101 微调了 Ash-Droid，任务是拾取钢笔放入杯子，以及把零食棒递给人。两项任务均来自定制 MuJoCo 仿真，团队没有进行人工遥操作。
  > 💡 该方案展示了 8GB 边缘设备运行仿真训练技能的可行性，也说明真实机器人控制任务可由定制仿真环境提供训练数据；不过现有证据未给出任务成功率及与遥操作训练的直接对比。
   - 来源: [HuggingFace Blog](https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm)

**正行创新开源 Lento 1.0：真机端到端闭环决策迈入亚秒级**
- 量子位报道称，正行创新开源了 Lento 1.0。该模型面向真机端到端闭环决策，相关能力已进入亚秒级。
  > 💡 开源模型将决策闭环直接部署到真机，若这一速度优势可稳定复现，可能降低机器人实时决策的延迟要求，但现有证据尚未提供完整测试条件与基准结果。
   - 来源: [量子位](https://www.qbitai.com/2026/12/517336.html)

### 产业动态
**报道称 Nvidia 暂停向中国客户发运至少四款合规 AI 芯片**
- 据报道，Nvidia 已告知中国客户暂停发运至少四款仍获美国出口规则允许销售的 AI 芯片。涉及产品包括 L20、RTX Pro 5000 和 RTX Pro 6000D，Nvidia 还取消了原定于 12 月发运的小批量 RTX Pro 5500。
  > 💡 即使芯片本身符合美国出口规则，暂停发运仍可能削弱这些产品对中国市场的供给；后续影响取决于暂停范围、持续时间以及合规审查安排。
   - 来源: [The Information](https://www.theinformation.com/briefings/nvidia-halts-china-shipment-export-compliant-ai-chips)

**清程极智首发昇腾 950 与 DeepSeek 超高速推理方案，单请求输出达 1300 Token/s**
- 清程极智发布基于华为昇腾 950 与 DeepSeek 的超高速推理方案，单请求输出速度达到 1300 Token/s。机器之心称，此前多数 Decode 解码性能优化工作基于海外高端算力，国产算力的优化则更多集中于 Prefill 预填充阶段。
  > 💡 该方案把国产算力优化进一步推进到 Decode 阶段，若性能数据可稳定复现，将增强昇腾平台承载高吞吐推理的吸引力。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651080768&idx=1&sn=14f7d9ba9ce2e2abde68f0630247962a&chksm=851726151ac8a021f4d4ef51961061d1f3fa1643609d951e704e33dd74119cee9bd2381c2f90&scene=0&xtrack=1)

**Google 发布面向消费者的 Gemini 智能体，接续此前产品布局**
- Google 周一发布最新一款面向消费者的 Gemini 智能体。此前，Google 曾推出 Gemini Spark，并称其可全天候协助用户处理事务；一个月前，Google 还通过博客鼓励消费者将 Gemini 用于日常工作。Google 表示，新产品建立在既有产品基础之上。
  > 💡 Google 持续扩展 Gemini 的消费级智能体入口，但现有信息未披露新产品的具体能力边界，也未说明它与此前版本的实质差异。不同厂商智能体能否互相协作仍被文章视为影响其实际使用效果的重要问题。
   - 来源: [The Information](https://www.theinformation.com/articles/googles-new-agent-can)

**纯仿真训练系统开源，效果据称逼近遥操作训练**
- 相关项目发布了一套纯仿真训练系统，并将整套训练系统开源。现有报道称，该方法的训练效果逼近遥操作训练。证据未提供具体任务、成功率或对比实验数据。
  > 💡 纯仿真训练若能接近遥操作效果，可能降低机器人技能数据获取成本；但标题所称效果仍缺少可核验的实验指标与适用范围。
   - 来源: [量子位](https://www.qbitai.com/2026/12/517350.html)

**AMD 展示 Strix Halo 本地智能体编程：模型可在终端检查文件、修改代码并执行命令**
- AMD 在 ROCm 博客中介绍了在 Strix Halo 上本地运行大语言模型的智能体编程工作流。用户描述任务后，智能体框架可让模型检查文件、修改内容、运行命令，并根据执行结果决定下一步。
  > 💡 这项工作流把本地模型从问答工具推进到可执行代码任务的智能体环境，Strix Halo 的价值更多体现在本地开发闭环与算力部署方式上。
   - 来源: [AMD ROCm Blogs](https://rocm.blogs.amd.com/artificial-intelligence/strix-halo-agentic/README.html)

### 算力追踪
**Nvidia 拟向部分 neocloud 出租 AI 芯片：近期现金回收或降低，折旧压力上升**
- 据报道，Nvidia 计划向部分 neocloud 出租而非出售 AI 芯片，这一调整可能减少公司近期产生的现金，并将提高折旧。会计专家认为，收入和利润率也可能受到影响，但实际影响仍取决于多项尚待明确的条件。一种估算情景显示，若租赁模式在五年期间已经实施，Nvidia 10 月季度收入增速将为 65%，而非实际报告的 103%；另一种情景下，其报告收入则不会受到影响。
  > 💡 芯片租赁会把部分硬件销售转化为长期资产投入和租金收入，短期现金回收与折旧压力可能先于收入增长体现；关键变量是租期、客户结构和资产最终处置方式。
   - 来源: [The Information](https://www.theinformation.com/articles/nvidias-chip-rental-plan-reduce-near-term-revenue-raise-depreciation)

**国产超节点采用单柜 192 卡全互连架构**
- 量子位报道的国产超节点采用单柜 192 卡全互连架构。该方案以高密度卡间互连作为超节点内部扩展方式。
  > 💡 单柜 192 卡全互连代表国产算力系统正向更大规模的集群互连演进，但实际竞争力仍需结合算力效率、能耗、软件生态与部署成本判断。
   - 来源: [量子位](https://www.qbitai.com/2026/12/517388.html)

**Cloudflare 签下 86 亿美元 AI 客户算力协议：七年期、七成九为 CPU 计算容量**
- Cloudflare 宣布与一家未披露名称的美国 AI 公司签署七年期协议，总金额为 86 亿美元。该协议包含 79 亿美元 CPU 计算容量，其余部分用于云服务。Cloudflare 盘后股价一度上涨超过 5%。
  > 💡 这笔以 CPU 计算容量为主的长期协议显示，超大规模 AI 客户的算力采购并不局限于 GPU，云基础设施服务也可能成为模型公司的核心长期支出。
   - 来源: [The Information](https://www.theinformation.com/briefings/cloudflare-announces-8-6-billion-deal-unnamed-customer)

**报道称 Nscale 曾与 Google 商讨投资及 TPU 芯片交易**
- 据报道，英国云服务商 Nscale 曾与 Google 商讨一项可能的股权投资，内容涉及 Nscale 购买 Google 的 TPU AI 芯片。报道未明确相关谈判是否仍在进行，Google 也未回应置评请求。报道还称，Nscale 曾探索与数据中心建设商 Ionic Digital 合并。
  > 💡 若交易落地，Google 将通过股权投资绑定 TPU 云端需求，Nscale 则可借助资本与芯片合作扩大 AI 算力供给，但目前公开信息仅能确认双方曾进行讨论。
   - 来源: [The Information](https://www.theinformation.com/briefings/nscale-said-discussed-google-investment-chip-deal)

### 初创&融资
**AI 智能体搜索公司 Exa 月收入翻倍，披露完成 5 亿美元融资**
- 据报道，Exa 面向 AI 智能体提供搜索引擎服务，自 11 月初以来月度收入已翻倍，截至 12 月毛利率超过 60%。公司近期以 70 亿美元估值融资 5 亿美元，年化收入最近超过 2.5 亿美元，对应月度收入约 2100 万美元，而 10 月约为 800 万美元。Exa 计划用新资金扩充团队、采购更多训练算力并增加数据合作伙伴，公司希望最终上市，但时间取决于市场状况。
  > 💡 Exa 的收入增长和超过 60% 的毛利率显示，智能体搜索基础设施已形成可观商业规模；由销售转向向部分 neocloud 出租算力的模式变化，则会进一步影响其收入确认、现金流和资产折旧。
   - 来源: [The Information](https://www.theinformation.com/articles/exa-search-engine-agents-doubles-monthly-revenue)

**金刚石散热材料商 Kara 获 820 万美元种子轮：切入 AI 芯片局部热点散热**
- Kara 采用化学气相沉积技术培育高纯人造金刚石，产品包括金刚石均热片、晶圆和复合散热构件。公司使用自研键合工艺降低芯片界面热阻，目标是缓解 AI 加速芯片局部热点，并在不改动现有冷却主架构的前提下提升高性能计算硬件的散热上限。Kara 已向客户寄送样品并开展试点合作，本轮 820 万美元种子轮由 Initialized Capital 领投。
  > 💡 Kara 以金刚石材料切入 AI 加速器散热瓶颈，且已从样品阶段进入客户试点，若方案能在现有冷却架构中落地，可能形成独立的芯片界面热管理增量市场。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709990)

**一级市场 AI 情报平台 Gain AI 获约 1.5 亿美元战略投资**
- AI 驱动的一级市场情报平台 Gain AI 获得约 1.5 亿美元战略投资，投资方为 Great Hill Partners。该平台依托关联知识图谱串联私募市场主体，融合自有数据、公开信息和分析师人工核验内容，提供交易机会挖掘、标的档案、市场图谱、动态预警及财务估算等能力。平台还支持 API、CRM 和 MCP 协议接入，并服务全球近 500 家机构。
  > 💡 这笔大额战略投资显示，一级市场非公开信息正成为垂直 AI 创业中可规模化收费的细分方向。平台能否建立稳定壁垒，关键取决于高可信、可溯源的信息体系以及机构工作流中的持续使用。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709994)

### 研究关注
**UBC 华人团队以统一框架仿真流体、布料和蛋白质，构建物理世界 Transformer**
- 英属哥伦比亚大学计算机科学系助理教授陈逸尘及其团队提出面向物理世界模拟的 Transformer 框架。该框架可对流体、布料和蛋白质进行仿真，目标是利用世界模型预测未知场景。现有证据未提供各项仿真的量化结果。
  > 💡 将流体、软体材料与蛋白质纳入统一模型，体现出通用物理模拟方向的探索；但其实际精度、计算效率和复杂系统泛化能力仍需更多实验数据验证。
   - 来源: [DeepTech深科技](http://mp.weixin.qq.com/s?__biz=MzA3NTIyODUzNA%3D%3D&mid=2649810281&idx=1&sn=000b14910e30c91f12caeb79f871fbd5&chksm=8699282cce2dbfd80e92237cf8f9389fb16f47b8a91aa5591b49d3e604a5c2004e235bf5a154&scene=0&xtrack=1)

**ArcheOne-3D：原生三维定位超越专用模型，机器人任务成功率提升 4.2%**
- 论文提出 ArcheOne-3D，将多模态大语言模型从二维图像理解扩展到指令引导的三维目标定位。模型接收图像和自然语言指令，输出结构化三维边界框，并可利用深度输入增强空间感知。其配套数据集包含 85.8 万张图像与深度图、469 万个三维框和 850 万组指令—响应数据，平均每张图像对应 5.47 个框。实验覆盖七类指令和四个定位基准，结果显示该模型优于专用单目三维定位模型与空间理解模型；基于它构建的 VLA 模型在 RoboTwin2.0 上的成功率提升 4.2%。
  > 💡 ArcheOne-3D 把三维空间定位直接接入视觉语言模型，并用公开代码和大规模数据支撑复现。其对下游机器人任务的增益表明，三维原生表示可能成为视觉语言模型与具身系统衔接的一条路径。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.19038)

**Track Action Model：将三维点追踪器改造为通用机器人操作策略**
- 论文提出 Track Action Model（TAM），将预训练的视频扩散三维点追踪器改造为机器人操作策略。模型从单次 RGB-D 观测和指令出发，预测由初始场景锚定的稠密三维场景运动，再从任务相关位置读取运动潜变量，输出完整的机器人位姿序列与夹爪命令。TAM 仅使用合成数据训练，却能零样本迁移到包含遮挡、干扰物和倾倒任务的真实机器人场景，并在对比中优于视频生成流程和基于视觉语言模型的仿真策略；使用十次演示即可学习新任务并适应所有基线均失败的布局。保留稠密轨迹监督同时提升了运动预测精度与任务成功率。
  > 💡 TAM 的关键价值在于复用已有的三维运动追踪能力，而不是另建一套专用操作模型。稠密轨迹监督与较少演示的组合，为机器人策略的跨场景泛化提供了更直接的技术路径。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.22942)

### X讨论
**AMD 将开源 ROCm Hyperloom 扩展至 Radeon GPU 与 Ryzen AI Max+ 395**
- ROCm Hyperloom 是一套开源系统，可围绕指定 AI 模型、服务框架和 GPU 自动调整服务配置，并在验证每项改动后保留有效优化。该系统此前已用于 AMD Instinct 数据中心 GPU，此次扩展至 AMD Radeon 显卡和 Ryzen AI Max+ 395。AMD 还让 Hyperloom 在四块此类 GPU 上分别连续运行二十小时，以观察其独立优化效果。
  > 💡 Hyperloom 将模型服务优化从依赖人工工程转为自动搜索与验证，若能稳定覆盖消费级 Radeon 和 Ryzen AI Max+ 395，可扩大异构算力部署中软件调优工具的适用范围。
   - 来源: [AMD ROCm Blogs](https://rocm.blogs.amd.com/software-tools-optimization/hyperloom-radeon/README.html)

**FLy 推进前沿 MoE 模型部署：训练免 loosening 验证扩展至三种前沿部署**
- FLy（Training-Free Loosely Speculative Decoding）无需训练，通过放宽推测解码中的精确匹配验证条件来提升解码效率。此前的评测止于 Llama-3.1-70B 和 405B 稠密模型，尚未覆盖实际生产并发环境中的超大 MoE 模型。AMD 的新文章将 FLy 推向三种前沿 MoE 部署，以检验这种方法在生产并发条件下是否仍然成立。
  > 💡 FLy 的下一步验证重点是前沿 MoE 与生产并发能否共同受益，这将决定训练免除的宽松验证机制能否从稠密模型研究场景进入实际推理服务。
   - 来源: [AMD ROCm Blogs](https://rocm.blogs.amd.com/artificial-intelligence/FLy_on_LLM/README.html)


---
*更新时间: 2026-12-16 10:42*