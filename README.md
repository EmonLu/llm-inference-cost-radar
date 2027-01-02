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

- 日期: 2027-01-02
- 今日新论文: 15
- 今日新权威来源更新: 0
- 本周精选论文: 25
- 本周精选权威来源更新: 7
- 日报: `papers/2027-01-02.md`
- 周报: `digests/weekly-2027-01-02.md`

## 今日最值得看

- [Tangra: Adaptive Bidirectional Activation Compression for Attention-FFN Disaggregated MoE Serving](https://arxiv.org/abs/2612.50965)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Tangra: Adaptive Bidirectional Activation Compression for Attention-FFN Disaggregated MoE Serving》在 arXiv cs.AI 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，On a production conversation trace with DS-MoE-16B, the rate controller stays within 4% of the latency of fixed 6-bit transfers while reducing calibrated quality cost by 7.8$\times$.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：4%。
- [SAGEflex: A Platform for Scalable Agent-based Grid-Edge Flexibility](https://arxiv.org/abs/2612.49421)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《SAGEflex: A Platform for Scalable Agent-based Grid-Edge Flexibility》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，With 3,000 agents, SAGEflex achieves 626.3-818.9x the throughput of EPyMARL with 100 persistent CPU workers.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：818.9x、1.55x、1.26x。
- [Kanon: Infrastructure-Level Recursive Self-Improvement for LLM Accelerator Kernels](https://arxiv.org/abs/2612.41831)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Kanon: Infrastructure-Level Recursive Self-Improvement for LLM Accelerator Kernels》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Kanon outperforms stock CANN on all 136 tasks at 2.35x, 2.39x, and 1.56x workload-weighted harmonic speedup on Ascend 910B2C, 910C, and 950PR.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：2.35x、2.39x、1.56x。
- [PassFlow: Serving Looped LMs One Pass at a Time](https://arxiv.org/abs/2612.49994)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《PassFlow: Serving Looped LMs One Pass at a Time》在 arXiv cs.AI 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，On a mixed-depth Dory workload, it reduces median per-token latency for two-pass requests by 83\% relative to token-synchronous batching padded to the maximum depth.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [DLeap: Scaling Parallel Speculative Decoding via Conditional Context Retrieval](https://arxiv.org/abs/2612.49871)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《DLeap: Scaling Parallel Speculative Decoding via Conditional Context Retrieval》在 arXiv cs.AI 这一方向上的推进。重点优化延迟，通常可带来更高性价比。从实验上看，Across dense and MoE targets up to 196B parameters, DLeap outperforms prior parallel and built-in drafters, reaching average speedups of up to 5.04x on Qwen3-8B and 2.67x on Qwen3.8-27B, peaking at 7.44x and 2.93x, while lifting high-concurrency mean speedup by up to 27%.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：5.04x、2.67x、7.44x。
- [Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks](https://arxiv.org/abs/2612.50677)
  - 主题: Agent systems and multi-agent efficiency, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Heterogeneous MoE inference，核心内容是《Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，LLM agents also achieve higher hypervolume than the evolutionary baselines NSGA-II, NSGA-III, and KGB-DMOEA in every alloy experiment and in 23 of 24 molecular design experiments.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](https://arxiv.org/abs/2612.44721)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference，核心内容是《LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，LLaDA3.0-Live scores 94.3 on the Artificial Analysis Intelligence Index Conversational Dynamics benchmark (600~ms interruption and 990~ms resumption latencies) and 53 on Full-Duplex-Bench v3, while surpassing GPT-Realtime-2 in streaming speech synthesis quality.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Ambig-DS: How Coding Agents Handle Evaluation Ambiguity in Data Science](https://arxiv.org/abs/2605.09698)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing，核心内容是《Ambig-DS: How Coding Agents Handle Evaluation Ambiguity in Data Science》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，An evaluation-specific invitation raises asking to 80% of Ambiguous executions for GPT-Sol 6 and 60% for Claude Opus 5.5 (of 50 each), with inconclusive effects on prediction quality.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：80%、60%。
- [Automated Space Mission Design via Agentic Loops](https://arxiv.org/abs/2612.25639)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing，核心内容是《Automated Space Mission Design via Agentic Loops》在 arXiv cs.AI 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，arXiv:2612.25639v2 Announce Type: replace-cross Abstract: Space mission design proceeds through repeated cycles in which a nominal trajectory is generated in a tractable planning model and then verified by an independent simulation, such as statistical navigation analysis or evaluation of scientific returns.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token Weighting](https://arxiv.org/abs/2612.50731)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference、LLM routing，核心内容是《PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token Weighting》在 arXiv cs.AI 这一方向上的推进。围绕 MoE 模型推理/部署优化，强相关。从实验上看，arXiv:2612.50731v1 Announce Type: cross Abstract: Leading language models increasingly use sparse mixture-of-experts (MoE) architectures, which can shift the bottleneck from computation to memory, and expert pruning can relieve it at a potential cost to accuracy or generalization.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

