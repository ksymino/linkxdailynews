## 12月22日 AI 前沿动态

> 自动汇总 | 时间窗口: 24h | 全局精选 20 条

---

## 要点汇总

- 模型前沿：Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6：限制外部用于预训练; OpenAI 发布 GPT-6.2 Cyber：面向漏洞研究与二进制逆向工程; LiquidAI 发布 LFM3 DFlash2 推测解码模型：笔记本与手机端 LFM3 最高加速 4.5 倍
- 产业动态：OpenAI 推出 Voyager 前沿研究计划：首发 GPT-Ada 接入新能力; AMD 开源 KernelForge：面向 Instinct GPU 的长周期内核优化智能体; 紫东太初开源 4B 具身智能模型，聚焦物理世界感知与本体控制
- 算力追踪：美国参议院通过芯片出口管制法案：要求出口芯片加入位置验证; 美国收紧中国租用海外 AI 算力：亚洲数据中心面临授权调整
- 初创&融资：AI 自主投资系统研发商 SL 获 3000 万美元种子轮融资; 电化学气候科技服务商 Catharos 获 6800 万美元种子轮融资; UBIX泛联完成8000万元A轮融资：加码分布式存储、存算协同与智能推理; 企业AI服务商 DALPHA 获3500万美元战略投资：拓展XBoost海外市场; 算力电源企业卓新溢泽完成数千万元Pre-A轮融资：推进800V高压直流与高密度VRM
- 研究关注：Haptic SLAM 统一触觉感知、规划与控制，扩展机器人的操作环境感知能力; Thinking With Images 机制解析：性能增益主要来自补足分辨率缺口，而非通用推理框架; Delta3R：帧级增量记忆将流式三维重建峰值显存降低约 40%; LQ-Molecule：非马尔可夫生成模型覆盖全原子生物分子动力学，单 GPU 加速超 100 倍
- X讨论：报道称 DeepSeek V4.1 Flash 可在五分钟内攻破部分网页应用

---

## 📖 详细参考

### 模型前沿
**Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6：限制外部用于预训练**
- Anthropic 周一发布 Claude Opus 5.6 和 Claude Sonnet 5.6，这两款模型均是其核心模型系列的更新版本，并包含对外部开发者使用这些模型训练自有模型的限制。Anthropic 表示，面向编程和专业工作的 Opus 5.6 相比 Opus 5.5 具备更强的视觉与空间感知能力，也会更认真地研究并检查自身工作。
  > 💡 Anthropic 延续了对 Claude 模型训练用途设置限制的路线，并同步以视觉、空间感知和工作核查能力升级核心模型；新版本发布本身仍是能力与使用边界并行收紧。
   - 来源: [The Information](https://www.theinformation.com/briefings/anthropic-releases-claude-models-whose-safeguards-sparked-backlash)

**OpenAI 发布 GPT-6.2 Cyber：面向漏洞研究与二进制逆向工程**
- OpenAI 发布 GPT-6.2 Cyber，将其定位为用于漏洞研究和二进制逆向工程的网络安全模型。该模型目前通过 Daybreak Red 提供早期访问。
  > 💡 GPT-6.2 Cyber 将 OpenAI 的网络安全模型进一步聚焦到漏洞研究与二进制分析，并通过 Daybreak Red 以早期访问方式推进受控落地。
   - 来源: [OpenAI News](https://openai.com/index/introducing-gpt-6-2-cyber)

**LiquidAI 发布 LFM3 DFlash2 推测解码模型：笔记本与手机端 LFM3 最高加速 4.5 倍**
- LiquidAI 发布 LFM3-DFlash2 系列推测解码模型，包括 LFM3-1.7B-DFlash2 和 LFM3-VL-2B-DFlash2，分别面向 LFM3-1.7B 与 LFM3-VL-2B。模型针对 LFM3 的 4-bit 版本进行调优，并通过推荐采样设置完成验证；在保持目标模型输出的同时，可提升笔记本和手机上的解码速度。LiquidAI 公布的 Apple M5 Max 测试中，LFM3-1.7B 可达到每秒 1,353 个 token，整体最高加速幅度为 4.5 倍。
  > 💡 DFlash2 把专门优化的推测解码器推向端侧部署，有望降低 LFM3 在笔记本和手机上的交互延迟。4-bit 适配与最高 4.5 倍加速也说明，边缘模型推理优化仍有较直接的工程价值。
   - 来源: [HuggingFace Blog](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)

### 产业动态
**OpenAI 推出 Voyager 前沿研究计划：首发 GPT-Ada 接入新能力**
- OpenAI 周一在公司博客中宣布启动 Voyager 计划，并称该计划将让客户更及时地使用新出现的 AI 能力。OpenAI 表示，Voyager 首批提供名为 GPT-Ada 的新模型，访问方式将从这一模型开始。
  > 💡 Voyager 为 OpenAI 建立了一个面向前沿能力早期接入的客户服务通道，GPT-Ada 将成为该通道的首发承载，但现有证据未说明具体开放范围、资格条件或发布时间表。
   - 来源: [The Information](https://www.theinformation.com/briefings/openai-expands-access-frontier-research-voyager-program)

**AMD 开源 KernelForge：面向 Instinct GPU 的长周期内核优化智能体**
- AMD 在 ROCm Hyperloom 中推出 MIT 许可的开源 GPU 内核优化系统 KernelForge。该系统基于大语言模型智能体，可在固定时间预算内无人值守地优化单个内核，一次优化任务通常持续数小时至数天。KernelForge 是 Hyperloom 多智能体推理优化框架中的内核智能体，负责内核层面的长周期优化；Hyperloom 则面向 AMD Instinct GPU，对大语言模型推理链路进行端到端优化。
  > 💡 KernelForge 将 GPU 内核优化从单次生成推进到持续数小时或数天的闭环任务，可能提高推理优化流程的自动化程度。固定时间预算和无人值守执行也有助于把内核优化嵌入可重复的工程流程。
   - 来源: [AMD ROCm Blogs](https://rocm.blogs.amd.com/software-tools-optimization/kernelforge/README.html)

**紫东太初开源 4B 具身智能模型，聚焦物理世界感知与本体控制**
- 紫东太初开源了一款 4B 规模的具身智能模型。该模型聚焦物理世界感知和本体控制，支持同一智能体适配不同形态，以面向真实机器人场景。
  > 💡 小型具身模型的开源与多形态适配，有望降低机器人感知和控制系统的部署门槛，但现有证据不足以验证其真机稳定性范围。
   - 来源: [量子位](https://www.qbitai.com/2026/12/518393.html)

### 算力追踪
**美国参议院通过芯片出口管制法案：要求出口芯片加入位置验证**
- 美国参议院周日通过 Export Controls Modernization Act，拟进一步收紧对先进 AI 芯片及芯片制造工具的出口管制。法案要求出口芯片具备位置验证能力，以防止芯片被走私进入中国，并推动美国盟友采取相关措施。
  > 💡 法案把芯片出口管制延伸到位置验证和盟友协同层面，若后续完成立法程序，先进 AI 芯片的跨境流转与终端核验将面临更严格约束。
   - 来源: [The Information](https://www.theinformation.com/briefings/senate-passes-legislation-tighten-chip-export-controls)

**美国收紧中国租用海外 AI 算力：亚洲数据中心面临授权调整**
- 美国商务部上月规定，美国境外任何数据中心若继续向中国企业提供少量 AI 算力，也须在 2 月 17 日前取得美国授权。该规则同时要求向新加坡等东南亚主要国家以及巴西出口 AI 服务器时取得许可，其背景是 Megaspeed-Nvidia 事件引发的华盛顿政策收紧。
  > 💡 新规把管制从芯片本体延伸到境外数据中心的算力供应和 AI 服务器流向，亚洲数据中心需要重新确认客户与设备合规边界。
   - 来源: [The Information](https://www.theinformation.com/articles/washingtons-china-crackdown-throws-asian-data-centers-chaos)

### 初创&融资
**AI 自主投资系统研发商 SL 获 3000 万美元种子轮融资**
- SL 获得 3000 万美元种子轮融资，由 Lightspeed Venture Partners 光速全球与 Ribbit Capital 联合领投，DRW Venture Capital、Motive Partners 参投。SL 主要研发 AI 自主投资系统，用户可以写下自己的想法和规则，再由 AI 智能体研究公司、协助构建投资组合并监测风险。
  > 💡 SL 将自然语言偏好、研究、组合构建和风险监测纳入自主投资流程，反映出垂直智能体正从辅助分析走向投资决策执行。种子轮规模也表明资本仍在关注能够承接复杂金融工作流的 AI 应用。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14710326)

**电化学气候科技服务商 Catharos 获 6800 万美元种子轮融资**
- Catharos 获得 6800 万美元种子轮融资，投资方包括 Milky Way Investments、Rockefeller Asset Management、Foresite Capital、Arch Venture Partners、Bezos Expeditions 与 General Catalyst Partners。公司同步开发直接空气碳捕集系统和长时储能液流电池，并已收购 Flux XII 以整合制造能力。
  > 💡 Catharos 将碳捕集、液流电池、关键材料与制造整合为一体化平台，试图同时覆盖碳移除和长时储能需求。其长期目标是把捕获的二氧化碳转化为燃料、化学品与新材料，以探索不依赖补贴的商业化路径。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14710361)

**UBIX泛联完成8000万元A轮融资：加码分布式存储、存算协同与智能推理**
- 存储系统企业 UBIX泛联近日完成8000万元A轮融资工商变更。本轮由成都华智机器人产业投资基金、徐州市主城区新兴产业发展基金联合投资，老股东肇庆市西江创新创业基金继续跟投。资金将投入存储产品迭代、存算协同技术研发，并推进大模型与智能推理业务落地，建设高性价比算力基础设施平台。UBIX泛联已推出分布式全闪存存储、分布式海量存储和智算一体机，并将其应用于高性能计算、高性能数据分析、人工智能及大数据场景。
  > 💡 这笔融资显示，分布式存储厂商正在把产品能力向大模型和智能推理所需的存算协同基础设施延伸，但商业价值仍需结合智能推理业务的落地规模与客户转化情况验证。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14707980)

**企业AI服务商 DALPHA 获3500万美元战略投资：拓展XBoost海外市场**
- 企业AI服务商 DALPHA 近日获得3500万美元战略投资，投资方包括 K2 Investment Partners、君联资本、Krafton Game Union 和韩国未来资产 Mirae Asset Venture Investment。DALPHA 面向企业提供AI咨询、定制智能体开发和标准化AI方案，业务覆盖电商、营销和物流等场景。公司还在研发 Social World Model，通过真实行为数据模拟和预测人群对商业决策的反应，并已与 KAIST 实验室合作推进模型研究。
  > 💡 DALPHA 的差异化方向是将咨询交付、定制智能体与行为预测模型结合，并借XBoost拓展海外市场；其扩张成效将取决于标准化方案的复用能力及海外客户获取速度。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14710358)

**算力电源企业卓新溢泽完成数千万元Pre-A轮融资：推进800V高压直流与高密度VRM**
- 高性能计算及AI算力电源企业卓新溢泽日前宣布完成数千万元Pre-A轮融资，由有天资本独家投资，光源资本担任独家财务顾问。资金将用于高功率密度、高转换效率电源模组的研发迭代、产能与质量管理体系建设，以及商业算力市场拓展。公司已形成覆盖高压直流供电、中间母线转换和芯片端低压供电模组的全链路产品布局，并持续研发800V高压直流电源及下一代高功率密度VRM。
  > 💡 融资用途与公司产品布局表明，卓新溢泽正围绕AI算力设施的供电效率与功率密度扩展业务，下一阶段的关键在于产品研发能否按期转化为稳定产能和商业算力客户。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14710318)

**eVTOL开发商 Vertical 获1500万美元种子轮融资：推进适航试飞与全球合作**
- 商业航天技术研发商 Vertical 近日获得1500万美元种子轮融资，投资方包括 Founders Fund、Creandum、Hedosophia、Liquid Ventures、House Capital、Seven Stars Ventures 和 Gigascale Capital。Vertical 的 Valo 平台覆盖全电动、混动以及可选有人防务版本，搭载自研电池与推进技术，并持续推进适航试飞和认证工作。公司面向客运通勤和特种任务等场景，与全球航司及运营商开展预售与合作，同时布局配套充电和热管理技术。
  > 💡 这笔早期融资将支持Vertical在飞行器认证、供应链协同和商业合作方面继续推进；对于eVTOL项目而言，适航进展与实际订单转化仍是衡量种子轮价值兑现的关键。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14710347)

**机器人零部件企业索拉智能完成数千万元Pre-A轮融资：拓展智能交互终端部件**
- 智能机器人科技研发商索拉智能近日获得数千万元人民币Pre-A轮融资，由苏州趋势基金投资。公司主要开发数字化人工智能交互终端零部件，核心团队成员来自国内整车厂、汽车零部件、自动化设备、通信及互联网行业。团队在汽车零部件设计开发、伺服电机控制、驱动系统、机构运动设计、运动控制算法、功能安全和数字信息化管理等方面具备10年以上行业经验。
  > 💡 索拉智能以汽车零部件与运动控制能力切入智能交互终端市场，融资将进一步支持其产品化推进；业务增长仍取决于核心部件的规模化交付和客户拓展表现。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14710339)

### 研究关注
**Haptic SLAM 统一触觉感知、规划与控制，扩展机器人的操作环境感知能力**
- 论文提出 Haptic SLAM，将触觉感知、规划与控制纳入统一框架。论文聚焦机器人通过工具接触环境并获取世界状态的能力，探索工具另一端发生接触时对操作过程的影响。
  > 💡 统一触觉建图与控制可能提升机器人对接触环境的感知，但其实际价值仍需结合定位精度和复杂操作任务表现评估。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651081869&idx=3&sn=8e918c930931ecd219c0eade39d51105&chksm=852d1cc5a146eb9fcd29c2e7a5276c9ec6da59eadc104df40bf9071808dc1548f8d9043f5a9b&scene=0&xtrack=1)

**Thinking With Images 机制解析：性能增益主要来自补足分辨率缺口，而非通用推理框架**
- 论文对 Thinking With Images 的区域定位、裁剪聚焦和后续引用三个环节进行系统消融，覆盖三种代表性框架、十三项基准和受控分辨率图像。论文指出，在一般基准上，经过训练的模型在不使用该机制时平均准确率至少相当；在高分辨率图像上，模型仅依靠区域定位便可保留大部分增益。论文还发现，训练阶段在定位后提供适当裁剪反馈，是提升定位能力并维持高分辨率优势的必要条件；当前模型还会在已经答对的问题上频繁使用定位。论文据此将 Thinking With Images 重新界定为一种习得的分辨率缺口填补策略，而非通用推理脚手架。
  > 💡 这项研究把多模态推理的收益来源收窄到更明确的视觉分辨率补偿机制，也提示模型需要学会只在输入细节不足时调用定位能力。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.12272)

**Delta3R：帧级增量记忆将流式三维重建峰值显存降低约 40%**
- 论文提出面向流式三维重建的模型 Delta3R，其核心 Frame-wise Delta Attention 以固定大小的循环状态接收新帧全部 token，并采用内容自适应的写入强度。论文指出，配合专门的分块更新实现，该模块相较逐 token 的 KDA 将模块级峰值显存降低约 40%。在覆盖 16 个数据集、119 个场景的 SpatialBench Dense 扩展基准上，Direct Mode 的 AUC@30、深度准确率和点云 F-Score 相较各指标最强竞争结果分别提升 2.6、9.7 和 4.6 个百分点。
  > 💡 Delta3R同时改善了流式重建精度和显存效率，表明固定状态增量更新可能成为长视频三维感知中兼顾几何证据与计算成本的可行路线。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.31363)

**LQ-Molecule：非马尔可夫生成模型覆盖全原子生物分子动力学，单 GPU 加速超 100 倍**
- 论文提出用于蛋白质、非共价蛋白配体复合物和核酸全原子动力学的非马尔可夫生成模型 LQ-Molecule。该模型将多尺度记忆机制引入双轨时空扩散架构，可从单一结构或多滞后构象生成数百纳秒轨迹，无需外部平衡处理或用户提供多序列比对。论文指出，在五个匹配基准、共 262 个系统上，LQ-Molecule 在构象分布、时间相关性和局部几何方面取得领先的整体表现；单 GPU、22 个模型的基准中，其相对显式溶剂增强采样的加速超过 100 倍。模型生成的结构集合还能改善与实验可观测量的一致性，并支持转变路径生成、稀疏轨迹重建和无需速度的逆向预测。
  > 💡 LQ-Molecule把长时全原子轨迹生成推向单 GPU 可用范围，有望扩大分子动力学模拟及构象相关研究的可及性。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.11317)

### X讨论
**报道称 DeepSeek V4.1 Flash 可在五分钟内攻破部分网页应用**
- 据报道，Thoughtful Lab 的新评测显示，DeepSeek V4.1 Flash 等开放权重模型能在五分钟内发现并利用安全漏洞，攻破部分网页应用并窃取数据，单次成本低于 25 美分。该结果来自 Thoughtful Lab 推出的模型评测 benchmark CyberWarBench；这家初创公司专注于构建面向网络安全的自我改进式 AI。
  > 💡 评测结果凸显了开放权重模型在自动化网络攻击方面的成本与速度优势，也提高了网页应用漏洞修复和防护验证的紧迫性。现有证据仅覆盖部分网页应用，其实际攻击面范围仍需进一步验证。
   - 来源: [The Information](https://www.theinformation.com/briefings/exclusive-deepseek-model-can-break-web-apps-less-five-minutes)


---
*更新时间: 2026-12-22 12:05*