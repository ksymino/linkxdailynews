## 12月03日 AI 前沿动态

> 自动汇总 | 时间窗口: 24h | 全局精选 20 条

---

## 要点汇总

- 模型前沿：首个万亿参数开源大模型发布，速度达 2200 Token/s; 小米发布 Xiaomi-Robotics-U1 具身多视角生成与编辑模型; Nvidia 缺席 GTC 仍推进旗舰开源模型更新，聚焦 Coding 与 Agent
- 产业动态：DeepSeek 开源 DeepInfer 昇腾生产级推理代码; NVIDIA 发布人形机器人开放模型、安全认证芯片与研究机器人; 可灵开源 VibeVideoAgent：构建基于 Coding 的视频生成感知闭环; AI 制药公司 Genesis Molecular AI 扩大与 Gilead 合作，协议总值最高 13 亿美元
- 算力追踪：报道称 OpenAI 洽谈将 Jalapeño 芯片部署于 SB Energy 数据中心; Google 投资 170 亿美元建设佐治亚州数据中心园区; 报道称 SpaceX 与 Tesla 拟合并，合资 Terafab 规划 1 亿平方英尺晶圆厂
- 初创&融资：AI 智能体浏览器基础设施商 Kernel.sh 获 6000 万美元 B 轮融资; 智能土方工程服务商 TerraFirma 完成 2.9 亿美元 B 轮融资; 无人机防御公司 Chaos Industries 据报洽谈约 7.5 亿美元融资，投后估值 82.5 亿美元; 光子量子计算公司 Quandela 获 1.3 亿欧元 A 轮融资，推进模块化量子计算系统
- 研究关注：OpenEmbed 开放全流程多模态嵌入模型：9B 版 MMEB-V2 图像任务达 81.1 分; ProgramGen 将真实仓库转化为长程编码训练环境：2585 条轨迹将 Qwen3.8-27B 平均通过率提升 7.3 至 13 个百分点; EZCAM 构建具身摄影数据与基准：闭环 6-DoF 构图获 93.8% 盲评偏好; Sage-Med-Harness 以共演化组件体系扩展医疗智能体：ViroBench 宏平均 F1 达 85.8%; 连续潜空间扩散：条件 Gibbs 分布一次求解调用生成多样组合方案
- X讨论：AMD 提出 MI300X 与 MI325X 的 GLM-5.3-Flash 4-bit 推理方案，受硬件指令限制

---

## 📖 详细参考

### 模型前沿
**首个万亿参数开源大模型发布，速度达 2200 Token/s**
- 该开源大模型采用万亿参数规模，生成速度达到 2200 Token/s。现有事实证据未披露模型名称、开发机构及其他技术细节。
  > 💡 万亿参数与 2200 Token/s 的组合展示了超大规模开源模型在推理吞吐上的进展，但模型权重、许可证与评测结果仍需进一步确认。
   - 来源: [量子位](https://www.qbitai.com/2026/12/514404.html)

**小米发布 Xiaomi-Robotics-U1 具身多视角生成与编辑模型**
- 小米技术发布 Xiaomi-Robotics-U1。可用来源仅提供该模型的名称及其“通用具身多视角生成与编辑模型”定位，暂未提供更多可核验信息。
  > 💡 现有证据只能确认模型发布及其定位，尚不足以判断其技术路线、适用范围和实际表现。
   - 来源: [小米技术](https://mp.weixin.qq.com/s?__biz=MzUxMDQxMDMyNg%3D%3D&mid=2247521006&idx=1&sn=e249264c6c751731135f885514a2dd12)

**Nvidia 缺席 GTC 仍推进旗舰开源模型更新，聚焦 Coding 与 Agent**
- 量子位报道称，Nvidia 在 CEO 黄仁勋缺席 GTC 的情况下仍发布了旗舰开源模型更新，重点面向 Coding 与 Agent 场景。报道还提到，Nvidia 计划于明年将 72 颗 Rubin 芯片送入太空。
  > 💡 开源模型与太空算力部署同时推进，显示 Nvidia 正继续扩大软件生态和算力基础设施布局，但现有证据不足以判断本轮模型更新的具体能力与性能表现。
   - 来源: [量子位](https://www.qbitai.com/2026/12/514331.html)

### 产业动态
**DeepSeek 开源 DeepInfer 昇腾生产级推理代码**
- DeepSeek 已正式开源 DeepInfer 在华为昇腾平台上的生产级推理代码。开源内容覆盖核心算子、通信与内存管理。
  > 💡 此次开源将国产大模型与昇腾平台的协同从模型适配推进到生产级验证，有助于降低国产算力平台部署专用模型的工程门槛。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651077612&idx=1&sn=158eb3482f0e91037b23b4ca8b424492&chksm=857274ae2e804ebfe2445032173f632466db78f9d3309901d4cea1f49aa5d1dc1a65d252865c&scene=0&xtrack=1)

**NVIDIA 发布人形机器人开放模型、安全认证芯片与研究机器人**
- NVIDIA 物理 AI 仿真副总裁 Rev Lebaredian 在 GTC Washington, D.C. 宣布多款新成果，包括面向人形机器人与导航的开放模型、一款通过安全认证的机器人芯片，以及一款与 Agile Robots 合作构建的研究人形机器人。Rev Lebaredian 将下一轮技术浪潮描述为物理技术浪潮，并强调人与机器协同。
  > 💡 NVIDIA 正同时布局机器人模型、硬件与研究平台，试图通过软硬件一体化扩大其在物理 AI 生态中的影响力。
   - 来源: [NVIDIA Blog](https://blogs.nvidia.com/blog/gtc-washington-dc-rev-lebaredian)

**可灵开源 VibeVideoAgent：构建基于 Coding 的视频生成感知闭环**
- 可灵 AI Kling-Keye 视频理解团队开源 VibeVideoAgent。该项目面向基于 Coding 的视频生成，目标是构建感知闭环。核心贡献者郑轩宇是 Kling-Keye 视频理解组 Tech Leader、多模态大模型算法专家，也是 Keye-VL 系列核心贡献者。
  > 💡 VibeVideoAgent 将可灵在视频理解与 Agent 方向的研究开放出来，但现有证据尚不足以验证其对视频生成质量的实际改善幅度。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651077612&idx=3&sn=4e3b81178829945a7926e4b7be587db7&chksm=856af6f4c14ff131655653e110ce86b9cee43624b69ec8cbe21690b35b1cd851c0269b460330&scene=0&xtrack=1)

**AI 制药公司 Genesis Molecular AI 扩大与 Gilead 合作，协议总值最高 13 亿美元**
- 报道称，Genesis Molecular AI 正在扩大与制药公司 Gilead Sciences 的现有合作。Genesis 将从 Gilead 获得 2500 万美元预付款，用于针对两种难治疾病设计和开发两种分子的初步工作。
  > 💡 合作扩展与最高 13 亿美元的总对价，反映 AI 药物发现正在获得大型药企的持续投入，但现有证据未披露里程碑安排及两款候选分子的具体进度。
   - 来源: [The Information](https://www.theinformation.com/briefings/genesis-molecular-ai-expands-gilead-pact-worth-1-3-billion)

### 算力追踪
**报道称 OpenAI 洽谈将 Jalapeño 芯片部署于 SB Energy 数据中心**
- 据报道，OpenAI 正与 SB Energy 商谈，计划将其约 300 兆瓦的定制 Jalapeño AI 芯片部署在 SB Energy 的一座数据中心，OpenAI 将租用该设施。SB Energy 由 SoftBank 控股，而 SoftBank 是 OpenAI 的主要投资方。SB Energy 还在与贷款机构商谈，为建设该数据中心借款数十亿美元。
  > 💡 该交易若落地，将同时绑定 OpenAI 自研芯片、SoftBank 旗下基础设施与数十亿美元数据中心融资，显示其 AI 算力扩张正进一步走向纵向整合。
   - 来源: [The Information](https://www.theinformation.com/articles/openai-talks-put-jalapeno-ai-chips-sb-energy-data-center)

**Google 投资 170 亿美元建设佐治亚州数据中心园区**
- Google 宣布在美国佐治亚州新建数据中心园区，并为此投入 170 亿美元。Google 表示，该项目将创造数千个就业岗位，并支持当地能源项目。
  > 💡 170 亿美元投资表明 Google 正以长期资本投入扩展数据中心及配套能源能力，佐治亚州将成为其基础设施扩张的重要承载区域。
   - 来源: [News from Google](https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/columbia-county-georgia)

**报道称 SpaceX 与 Tesla 拟合并，合资 Terafab 规划 1 亿平方英尺晶圆厂**
- 据报道，如果 SpaceX 与 Tesla 在年底前向股东提交合并方案，Elon Musk 推动两家公司合并的计划可能取得重大进展。Terafab 是两家公司为建设大型芯片制造设施而成立的合资项目，两家公司员工已在得州奥斯汀共同参与该项目。其最终规划包括 1 亿平方英尺的工厂空间。
  > 💡 Terafab 已形成跨 SpaceX 与 Tesla 的人员和项目协作，合并提案若推进，SpaceX 的资本与航天资源可能进一步接入 Tesla 的芯片制造布局。
   - 来源: [The Information](https://www.theinformation.com/articles/elon-musks-terafab-blurs-line-spacex-tesla-merger-looms)

### 初创&融资
**AI 智能体浏览器基础设施商 Kernel.sh 获 6000 万美元 B 轮融资**
- Kernel.sh 近日完成 6000 万美元 B 轮融资，由 Lightspeed Venture Partners 光速全球领投，Accel Partners 与 Y Combinator 参投。Kernel.sh 提供面向 AI Agent 的托管云浏览器运行时，基于 Unikernel 轻内核架构，实现沙箱隔离 Chromium 浏览器的毫秒级冷启动，并支持住宅代理、托管登录、会话持久化及 GPU 加速网页渲染。其产品还提供会话录屏、实时监控和调试 API，应用于表单处理、采购、后台运维、数据采集和 Web 测试等场景。
  > 💡 Kernel.sh 获得数千万美元融资，反映资本正在押注智能体执行真实网页任务所需的安全隔离、身份与浏览器基础设施。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709111)

**智能土方工程服务商 TerraFirma 完成 2.9 亿美元 B 轮融资**
- TerraFirma 近日完成 2.9 亿美元 B 轮融资，由 Felicis 领投，估值达到 29 亿美元。Kleiner Perkins、Bain Capital Ventures 等机构参投。TerraFirma 主要提供人在回路的半自主重型工程机械施工体系，通过改造挖掘机、推土机和装载机等存量设备，配套施工规划仿真与远程中控调度平台。
  > 💡 大额融资显示资本正押注工程机械自动化与垂直承包模式，但其商业化进展仍取决于施工效率、安全风险控制和项目交付能力。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709104)

**无人机防御公司 Chaos Industries 据报洽谈约 7.5 亿美元融资，投后估值 82.5 亿美元**
- 报道称，Chaos Industries 正洽谈融资约 7.5 亿美元，投后估值将达到 82.5 亿美元。该公司研发雷达系统网络及可拦截无人机的自主无人机。现有投资方 Valor Equity Partners 洽谈领投，8VC 与 1789 Capital 也被指正在洽谈参与投资。
  > 💡 这笔拟议融资的规模与估值表明，资本市场正为反无人机雷达网络和自主拦截系统给出较高定价，但交易尚未完成，估值也不能视为最终结果。
   - 来源: [The Information](https://www.theinformation.com/articles/drone-startup-chaos-industries-talks-8-25-billion-valuation)

**光子量子计算公司 Quandela 获 1.3 亿欧元 A 轮融资，推进模块化量子计算系统**
- Quandela 获得 1.3 亿欧元 A 轮融资，投资方包括 BPI France、EIC Fund、Crédit Mutuel Innovation、Omnes Capital、LC Capital、Firgun Ventures 与 Equans。该公司研发光子量子计算机，自研 eDelight 固态单光子源，主打模块化光子量子计算机 MosaiQ，并提供本地部署与量子云访问。其方案可在室温运行，具备低能耗和易互联特点，公司还配套量子编程软件栈与开源量子云平台。
  > 💡 大额 A 轮资金将支持 Quandela 推进光子硬件、量子系统部署及容错架构研发，也体现欧洲对自主量子计算产业的持续投入。
   - 来源: [IT桔子](https://www.itjuzi.com/investevent/14709124)

### 研究关注
**OpenEmbed 开放全流程多模态嵌入模型：9B 版 MMEB-V2 图像任务达 81.1 分**
- 论文提出 OpenEmbed 系列多模态嵌入模型，覆盖 0.8B 至 9B 参数规模，基于 Qwen3.5 构建，并完整开放后训练数据、代码与模型权重。训练使用 122 个数据集和 5100 万组整理后的查询—目标对，采用对比学习与解耦蒸馏的两阶段方案。9B 模型在 MMEB-V2 的 36 项图像任务上获得 81.1 分，在 24 项视觉文档任务上获得 82.4 分，其中定位任务达到 97.6 分。OpenEmbed-2B 在图像和视觉文档任务上分别比此前完全开放的 2B 模型 VLM2Vec-V2 高 14 分和 11 分，9B 版在 DOCCI 与 ViDoRe V3 上也超过 Google、Amazon 和 Voyage API 的公开基准结果。
  > 💡 OpenEmbed 的关键价值不只是模型成绩，而是同时开放后训练数据、流程和权重，为多模态嵌入模型提供了可复现的研究基线；其不同规模结果也为训练方法与部署效果之间的权衡提供了参考。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.02432)

**ProgramGen 将真实仓库转化为长程编码训练环境：2585 条轨迹将 Qwen3.8-27B 平均通过率提升 7.3 至 13 个百分点**
- 论文提出 ProgramGen，通过构建仓库、生成任务和验证结果三个步骤，把真实代码仓库转换为编码智能体可用的训练环境。前向模式要求智能体依据规格实现仓库，并以仓库测试评分；反向模式要求智能体在不可见源代码的情况下重写参考程序，再由生成测试进行验证。该流程仅重新生成验证失败的任务部分，并使用规则程序安装依赖、提取接口和执行检查。基于 2585 条轨迹，Qwen3.8-27B 在 NL2Repo 和 ProgramBench 上的平均通过率分别从 39.3% 提升至 46.6%、从 48.0% 提升至 61.0%，在 DeepSWE、Terminal-Bench 2.1 和 SWE-bench Pro V2 Hard 上也分别从 41.6% 升至 60.2%、从 60.7% 升至 70.8%、从 76.5% 升至 84.3%。任务、轨迹、模型与代码均已开放。
  > 💡 ProgramGen 试图解决长程编码智能体训练中真实项目环境稀缺的问题，而仅用 2585 条轨迹取得的提升表明，高质量自动构造环境可能比单纯扩大轨迹数量更具成本效益。
   - 来源: [arXiv cs.CL](https://arxiv.org/abs/2612.03336v1)

**EZCAM 构建具身摄影数据与基准：闭环 6-DoF 构图获 93.8% 盲评偏好**
- 论文提出具身摄影任务 EZCAM，由智能体观察第一人称 RGB 画面，并在三维空间中连续执行 6-DoF 动作以优化构图。团队从互联网视频、游戏引擎和 3D Gaussian Splatting 中整理出 443811 条评分递增记录，包括 347111 段互联网视频、61000 条游戏轨迹和 35700 条 3DGS 轨迹，并建立包含 49 个场景的交互式基准。EZCAM-Policy 采用带美学预训练编码器和评分条件的流匹配 Diffusion Transformer，预测用于闭环控制的 32 步 6-DoF 动作块。该策略在基准上优于各项基线，在 106 人参与的 1590 组盲评中相对逐场景最佳基线取得 93.8% 偏好，并零样本迁移至在线游戏引擎和搭载 NVIDIA Orin NX 的 DJI Matrice 30T 无人机。
  > 💡 EZCAM 把摄影构图从二维图像编辑转化为可交互的三维策略问题，数据、评测和闭环控制形成完整链条；其迁移结果表明该方法不只适用于合成场景，但对真实设备的表现仍取决于具体部署条件。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2611.40699)

**Sage-Med-Harness 以共演化组件体系扩展医疗智能体：ViroBench 宏平均 F1 达 85.8%**
- 论文提出开放框架 Sage-Med-Harness，通过统一组件体系与共演化的编排器按需组装医疗智能体。该体系标准化超过 1 万个医疗组件，将开源领域资源与从已发表研究中提取的运行时控制相结合，同时审计组件的可运行性与安全性，并利用关系图记录依赖、兼容关系和替代方案。编排器针对具体任务组装候选智能体，再由独立评估器审查试运行结果并指导修订，验证后的配置可返回体系复用。框架已应用于癌症靶点优先级、临床试验分析、病毒基因组学、临床诊断和数字病理五类案例。在 ViroBench 的五个病毒分类等级上，组装智能体均超过 74 个核酸基础模型中各等级最佳模型，宏平均 F1 为 85.8%，对比 76.0%；AI 版 PD-L1 全切片评分与病理医生评分的组内相关系数为 0.930。
  > 💡 Sage-Med-Harness 的重点是把医疗智能体扩展从逐项目手工配置转向组件化复用与持续验证；五类案例提供了初步证据，但覆盖面和通用性仍需更多独立任务验证。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2612.02356)

**连续潜空间扩散：条件 Gibbs 分布一次求解调用生成多样组合方案**
- 论文针对情境化随机组合优化，在标准混合整数线性规划的成本向量连续潜空间中学习条件分布，并以精确组合优化求解器处理可行性。该方法使用 Gibbs 分布表示多个成本向量，从分布中每次采样都可解码为可行组合方案。训练样本通过随机局部化蒙特卡洛方法生成，再由条件 DDPM 摊销这一采样过程，使推理只需少量前向计算和一次求解器调用。单次 DDPM 采样可与 Fenchel-Young Loss 基线竞争，但在单点预测任务上不及专用的期望成本最小化方法。
  > 💡 该方法的主要取舍是用单点预测精度换取多样性生成能力，并通过摊销采样降低推理成本；它更适合需要多个可行方案的任务，而不宜直接替代强调单点成本最优的专用方法。
   - 来源: [arXiv cs.LG](https://arxiv.org/abs/2612.03562v1)

### X讨论
**AMD 提出 MI300X 与 MI325X 的 GLM-5.3-Flash 4-bit 推理方案，受硬件指令限制**
- AMD ROCm Blogs 介绍了在 MI300X 与 MI325X 上以 4-bit GLM-5.3-Flash 提供长上下文 Agent 推理服务的方案。该方案指出，长上下文并发推理常受解码节点内存而非算力限制，因为每个并发会话都需要独立的 KV Cache，模型权重占用的内存无法用于会话。GLM-5.3-Flash 提供权重占用 306 GB 的 FP8 版本和权重占用 173 GB 的 MXFP4 版本，但 MI300X 与 MI325X 所用 CDNA 3 架构不提供 FP4 或 INT4 矩阵指令，因此 MXFP4 在这些 GPU 上仅能作为存储格式；相关模型卡也不支持其原生 MXFP4 部署方式，该方式面向 MI350 系列。
  > 💡 更小权重检查点虽可释放更多显存供 KV Cache 使用，但缺少原生低精度矩阵计算能力限制了实际推理效率，方案价值更依赖量化与计算路径的协同优化。
   - 来源: [AMD ROCm Blogs](https://rocm.blogs.amd.com/software-tools-optimization/di-glm53-mxfp4/README.html)


---
*更新时间: 2026-12-03 11:40*