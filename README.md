# LLM Inference Cost Radar

一个面向以下方向的每日更新研究雷达：
- LLMRouter 与 LLM 路由
- coding agent 内部的模型路由与调度
- 面向 MoE 的 CPU/GPU 异构推理
- 降低大模型推理成本的 serving / scheduling / optimization 工作
- agent 系统与多智能体效率相关工作

当前能力包括：
- 每日论文雷达
- 每周精选
- 权威工程来源更新（NVIDIA / PyTorch / GitHub Blog / LMSYS / vLLM / SemiAnalysis / DeepSpeed）
- 中文多句解读、中文摘要与中文实验结论提炼

## 最新更新

- 日期: 2026-11-30
- 今日新论文: 15
- 今日新权威来源更新: 0
- 本周精选论文: 25
- 本周精选权威来源更新: 4
- 日报: `papers/2026-11-30.md`
- 周报: `digests/weekly-2026-11-30.md`

## 今日最值得看

- [Scaling Engram Inference with Tiered CXL Memory and Cross-Block Execution](https://arxiv.org/abs/2611.37738v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Scaling Engram Inference with Tiered CXL Memory and Cross-Block Execution》在 arXiv API 这一方向上的推进。涉及 CPU 侧参与推理或加速。从实验上看，On Qwen3-4B and Llama-3.1-8B-Instruct, FlexEngram improves average decode throughput by 3.15% over VanillaEngram and 3.23% over PoolingEngram.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：3.15%、3.23%、100%。
- [Pacemaker: Keeping Training Fed in Long-Horizon Agentic RL via Progress-Driven Training-Rollout Co-Orchestration](https://arxiv.org/abs/2611.37166v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Pacemaker: Keeping Training Fed in Long-Horizon Agentic RL via Progress-Driven Training-Rollout Co-Orchestration》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Evaluated on a 124B-parameter hybrid linear-attention (KDA/Mamba)-MoE LLM across 64 H200 GPUs, Pacemaker delivers $1.30\times$-$1.84\times$ end-to-end throughput speedups over QwenGyre, AReaL, and veRL, with no convergence degradation.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization](https://arxiv.org/abs/2611.37129v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、Cost-efficient LLM inference，核心内容是《EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，On Jetson AGX Orin, the accepted strict-BF16 Pi0.5 product reduces end-to-end action latency by 43.0% relative to PhyAI (190.3 versus 333.9 ms).
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：43.0%、333.9 ms、4654.8 tokens/s。
- [To Optimize or Not to Optimize: When Input Optimization Helps and Hurts LLM Agents](https://arxiv.org/abs/2611.37373v1)
  - 主题: Agent systems and multi-agent efficiency, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Heterogeneous MoE inference、LLM routing，核心内容是《To Optimize or Not to Optimize: When Input Optimization Helps and Hurts LLM Agents》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，We evaluate each intervention against a standard unoptimized baseline for its arena and backbone, as well as conducting state-matched comparisons for representative interventions.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [The Spindle Lidar Codec: Point Cloud Compression for Spinning Lidars](https://arxiv.org/abs/2611.37689v1)
  - 主题: Coding agent routing, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Coding agent routing、Cost-efficient LLM inference，核心内容是《The Spindle Lidar Codec: Point Cloud Compression for Spinning Lidars》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Against G-PCC, the fastest codec of similar size that keeps the bound, it needs 33 percent fewer bits and decodes over ten times faster, and a slower learned variant saves a further 11 percent.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Beyond Link Quality: Congestion-Aware Sequential Offloading of Robot VLM Inference over Private 5G](https://arxiv.org/abs/2611.37337v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Beyond Link Quality: Congestion-Aware Sequential Offloading of Robot VLM Inference over Private 5G》在 arXiv API 这一方向上的推进。重点优化延迟，通常可带来更高性价比。从实验上看，On the real device in MAXN, where the local model meets the constraints, it cuts the violation rate from 47.1% to 1.4% (mean over four seeds) at slightly lower long-question quality.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：47.1%、1.4%、40.4%。
- [JAMS: Optimizing Training-Free Decision Models with Judge-Gated Agentic Middleware Search](https://arxiv.org/abs/2611.37474v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、LLM routing，核心内容是《JAMS: Optimizing Training-Free Decision Models with Judge-Gated Agentic Middleware Search》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，A single procedure discovered on one model transfers unchanged to five open models and six unseen tasks, raising the average score from 51.9% for LLM2Jev to 60.0% while running 5.3 times faster, and attains the highest average score among all evaluated training-free methods on every model.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：51.9%、60.0%。
- [DMTP: A Better First Token for Block Drafting via MTP](https://arxiv.org/abs/2611.37561v1)
  - 主题: Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference，核心内容是《DMTP: A Better First Token for Block Drafting via MTP》在 arXiv API 这一方向上的推进。重点优化延迟，通常可带来更高性价比。从实验上看，Across short- and long-context benchmarks on Qwen3.6-27B, Qwen3.6-35B-A3B, and Qwen3.8-Next-120B, DMTP consistently outperforms DFlash and DFlash2 while surpassing Native MTP on nearly all workloads.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Scaling Laws for LLM Memory Sparsity](https://arxiv.org/abs/2611.37471v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Scaling Laws for LLM Memory Sparsity》在 arXiv API 这一方向上的推进。围绕 MoE 模型推理/部署优化，强相关。从实验上看，A complementary roofline analysis estimates a 7.6x PKM token-throughput advantage over MoE in the modeled mobile inference setting.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：7.6x。
- [RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation](https://arxiv.org/abs/2611.37700v1)
  - 主题: Coding agent routing
  - 中文解读: 这项工作主要关注Coding agent routing，核心内容是《RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，On G1, the average generation pass rate is 87.3%, authoring the expert programs costs about $70 of API fees per hour of generated data, and the generated trajectories are validated effective across multiple policy models.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：87.3%、91.7%、0.2%。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

