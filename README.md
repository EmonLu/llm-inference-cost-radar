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

- 日期: 2026-12-29
- 今日新论文: 15
- 今日新权威来源更新: 4
- 本周精选论文: 25
- 本周精选权威来源更新: 5
- 日报: `papers/2026-12-29.md`
- 周报: `digests/weekly-2026-12-29.md`

## 今日最值得看

- [Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill](https://arxiv.org/abs/2612.44169v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，For prefill on PCIe-only GPU clusters, pipeline parallelism reduces communication and improves throughput compared with tensor parallelism, but introduces pipeline bubbles.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference](https://arxiv.org/abs/2612.44512v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，Overall, QUESO recovers much of the accuracy lost to low-bit quantization at minimal throughput cost, about 5% on average under speculative decoding and almost none under block diffusion.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：5%。
- [FloodGate: Request Reordering and Throttled Admission for Offline LLM Batch Inference](https://arxiv.org/abs/2612.43420v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《FloodGate: Request Reordering and Throttled Admission for Offline LLM Batch Inference》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，A looser gate gives the 8B models 17% on long-prompt arXiv.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：17%、19.6%、11.4%。
- [Grant Once, Revoke Everywhere: Cross-Application AI Agent Authorization via On-Chain Credentials](https://arxiv.org/abs/2612.44375v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、Cost-efficient LLM inference，核心内容是《Grant Once, Revoke Everywhere: Cross-Application AI Agent Authorization via On-Chain Credentials》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，The gateway adds 1.5 ms median per call locally and 46 ms on a public testnet, a burn takes effect at the first admission whose read includes it, and no denied call reached an upstream server in any fault scenario or agent trial.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：1.5 ms、46 ms。
- [YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention](https://arxiv.org/abs/2612.43935v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Extensive evaluations of both the base and instructed models show that YuLan-Hybrid is competitive on selected mathematical and coding benchmarks and achieves strong results on the evaluated agentic benchmarks.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [FreeInference: Serving Agents, with Agents, for Free](https://arxiv.org/abs/2612.43282v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《FreeInference: Serving Agents, with Agents, for Free》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Open-weight models alone are insufficient: self-hosting requires computing resources and expertise, while commercial APIs incur recurring costs.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [SLA-UCB: Retargetable LLM Routing Under Request-Level Outcome Constraints](https://arxiv.org/abs/2612.43348v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference、LLM routing，核心内容是《SLA-UCB: Retargetable LLM Routing Under Request-Level Outcome Constraints》在 arXiv API 这一方向上的推进。涉及 CPU 侧参与推理或加速。从实验上看，Across a five-objective benchmark, RouterBench, and twelve live LLMs, vector feedback with request-level gating cuts unseen-floor violation from 31-34% to 0.7% (and live on-time misses from about 42% to 21.7% overall and 14.9% on certified rounds), outperforming time-average primal-dual and virtual-queue controllers by an order of magnitude on per-request compliance while the confidence margin governs certified risk in cold-start and near-boundary regimes.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：34%、0.7%、42%。
- [Where Does LLM Routing Gain Come From? A Recoverability Plateau in Query-Based Routing](https://arxiv.org/abs/2612.44314v1)
  - 主题: LLM routing
  - 中文解读: 这项工作主要关注LLM routing，核心内容是《Where Does LLM Routing Gain Come From? A Recoverability Plateau in Query-Based Routing》在 arXiv API 这一方向上的推进。聚焦大模型路由/小模型分流，直接相关。从实验上看，Across eight splits with three fits each, the approximate 95% confidence interval is [-1.18, 1.56] points.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：95%。
- [AgentMe: A Platform for Owner-in-the-Loop Agent-to-Agent Matching and Negotiation](https://arxiv.org/abs/2612.42621v1)
  - 主题: Agent systems and multi-agent efficiency, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、LLM routing，核心内容是《AgentMe: A Platform for Owner-in-the-Loop Agent-to-Agent Matching and Negotiation》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，In our experiments on recorded sessions, a model judge finds agents stay within their owners' limits in 88.7% of their replies, the router leaves 96.1% of the owners' questions with the owners, sessions use about 2% of the tokens of a tool-loop agent, and human annotators prefer the negotiator's replies.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：88.7%、96.1%、2%。
- [Cost or Coverage: Agent Orchestration under Access Scopes](https://arxiv.org/abs/2612.43082v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、LLM routing，核心内容是《Cost or Coverage: Agent Orchestration under Access Scopes》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，In the revision round, outcome feedback facilitates correction, while cost feedback can induce more restrained routing but does not reliably reduce cost without sacrificing task success.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

