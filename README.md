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

- 日期: 2026-12-25
- 今日新论文: 15
- 今日新权威来源更新: 0
- 本周精选论文: 25
- 本周精选权威来源更新: 5
- 日报: `papers/2026-12-25.md`
- 周报: `digests/weekly-2026-12-25.md`

## 今日最值得看

- [FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving](https://arxiv.org/abs/2612.39343)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，On frozen Qwen3-8B, FlashAdapter-KV matches the exact 18.0 B (M=4) and 34.0 B/tok/layer (M=2) resident index budgets while restoring 32K MK3 to 90.0% and 92.0%, leading all sparse baselines on RULER-128K (68.77%) and 32K Long-CoT AIME 2024/2025 (75.00% mean, suppressing 32K infinite-loop derailment), and scaling physical NVMe decoding to 81.38 tok/s at 128K B=32 (4.58x over SparDA-dagger) past the HBM OOM wall.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：90.0%、92.0%、68.77%。
- [Agentic Artificial Intelligence for Distributed Large Multimodal Models](https://arxiv.org/abs/2612.18534)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Agentic Artificial Intelligence for Distributed Large Multimodal Models》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Moreover, the largely increased number of model parameters, expanding key-value cache, and high-dimensional multimodal inputs of LMMs create computing, memory, and communication bottlenecks over resource-constrained networks.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Faster Inference and Training of Large Language Models using Strassen-like Matrix Multiplication Algorithms](https://arxiv.org/abs/2612.40290v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Faster Inference and Training of Large Language Models using Strassen-like Matrix Multiplication Algorithms》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，It reduces the training time by up to 12% over PyTorch FSDP and P90 latency for prefill by up to 28% and decode by up to 10% over vLLM on H200 GPUs, with negligible reduction in benchmark accuracy.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：12%、28%、10%。
- [LMSysDojo: Building Scalable Analytical Agents for Optimizing LLM Serving Systems](https://arxiv.org/abs/2612.31405)
  - 主题: Coding agent routing, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Coding agent routing、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《LMSysDojo: Building Scalable Analytical Agents for Optimizing LLM Serving Systems》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，On the held-out LMSysDojo-100 splits, a Claude Code agent using Opus 5 reaches 57-60% of the expert's gain.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：100 s、60%、83%。
- [Joint MEC Offloading and Traffic Signal Control via LLM-enhanced Hierarchical DRL](https://arxiv.org/abs/2612.40627v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Joint MEC Offloading and Traffic Signal Control via LLM-enhanced Hierarchical DRL》在 arXiv API 这一方向上的推进。强调异构硬件协同推理。从实验上看，Extensive evaluations show that JO-LEHD achieves $7.89$~s average vehicle waiting time and $7.71$~s task offloading latency, improving the composite score by $49.44\%$ over the reference baseline.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Agentic Performance Analysis of Heterogeneous and Large-Scale Parallel Applications](https://arxiv.org/abs/2612.38436)
  - 主题: Agent systems and multi-agent efficiency, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Heterogeneous MoE inference，核心内容是《Agentic Performance Analysis of Heterogeneous and Large-Scale Parallel Applications》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，On seven performance databases of six additional parallel applications, the agent with the interface and the guidance recovered 20% more checklist items describing critical performance features than the agent reading the raw performance data directly.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：20%、10.7%。
- [SymbioSys: Co-Adapting Agentic Workflows and LLM Serving Capacity](https://arxiv.org/abs/2612.32668)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《SymbioSys: Co-Adapting Agentic Workflows and LLM Serving Capacity》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，In GPU-based serving experiments, SymbioSys matches or exceeds the best baseline's quality at every load level with up to 2.5$\times$ lower mean JCT than the fastest baseline, with gains across hardware settings and LLM families.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [RSI-Scale: Evolving Agentic Data Synthesis Systems at Scale in Minutes](https://arxiv.org/abs/2612.40527v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《RSI-Scale: Evolving Agentic Data Synthesis Systems at Scale in Minutes》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Sim-Scale predicts live throughput within 1.3% mean error and runs 45-200x faster than Frontier at zero GPU cost.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：1.3%、200x、1.91x。
- [TorchSpec: A Framework for Disaggregated Speculative Decode Training](https://arxiv.org/abs/2612.40677v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《TorchSpec: A Framework for Disaggregated Speculative Decode Training》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，The DFlash2 draft improves serving throughput over non-speculative decoding by 2.1$\times$ at concurrency 1 and 1.16$\times$ at concurrency 32.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Surrogate-Guided Measured Search for Cost-Efficient LLM Serving Configurations](https://arxiv.org/abs/2612.40066v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Surrogate-Guided Measured Search for Cost-Efficient LLM Serving Configurations》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Overall, MARS ties the protocol in five of ten settings and costs 7-55% less in the other five; four of those gains come from selecting a different instance or tensor-parallel degree.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：55%、20%。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

