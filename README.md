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

- 日期: 2027-01-01
- 今日新论文: 15
- 今日新权威来源更新: 0
- 本周精选论文: 25
- 本周精选权威来源更新: 7
- 日报: `papers/2027-01-01.md`
- 周报: `digests/weekly-2027-01-01.md`

## 今日最值得看

- [Fenjue & Sharinga: Dual-Loop Verifiable Recursive Self-Improvement for Extreme Single-Stream and Multi-Concurrency LLM Serving](https://arxiv.org/abs/2612.50314v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Fenjue & Sharinga: Dual-Loop Verifiable Recursive Self-Improvement for Extreme Single-Stream and Multi-Concurrency LLM Serving》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，We introduce Fenjue & Sharinga, an automated Dual-Loop Verifiable Recursive Self-Improvement (RSI) factory pairing offline X-Ray diagnostics with a resident virtual-memory crucible (approximately 16 ms flag-only resets without graph recapture, sub-minute bit-exact screens, and default-off binary equivalence).
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：16 ms、87%。
- [Understanding the Principles and Techniques of Efficient LLM Inference](https://arxiv.org/abs/2612.51084v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Understanding the Principles and Techniques of Efficient LLM Inference》在 arXiv API 这一方向上的推进。涉及 CPU 侧参与推理或加速。从实验上看，Our analysis establishes a handoff threshold below which switching processors between prefill and decoding reduces end-to-end latency.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Timetable: Serving LLM Agents with Efficiency Contexts](https://arxiv.org/abs/2612.49771v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Timetable: Serving LLM Agents with Efficiency Contexts》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Evaluated on vLLM across three agents and two benchmark suites, Timetable achieves up to 2.1$\times$ the throughput of the best baseline (up to 1.8$\times$ with KV offloading) and 2$\times$ to over 10$\times$ lower 90th-percentile time to first response under contention while preserving agent behavior.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [PanAgretti: A Panel-Scale Computing Substrate for Agentic AI Serving](https://arxiv.org/abs/2612.49614v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《PanAgretti: A Panel-Scale Computing Substrate for Agentic AI Serving》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，We co-design a switch-free all-to-all optical datalink and route-aware power provisioning to deliver low latency and high bandwidth while calibrating launch power per route to reduce laser source power.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Fast Tokens, Slow Agents: Diagnosing and Eliminating Harness Bottlenecks in Visual-Feedback Coding Agents](https://arxiv.org/abs/2612.50341v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、Cost-efficient LLM inference，核心内容是《Fast Tokens, Slow Agents: Diagnosing and Eliminating Harness Bottlenecks in Visual-Feedback Coding Agents》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，First, as decode speed rises from 50 to 1,566 tok/s, a warm stateful harness achieves a 14.70x end-to-end speedup.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：14.70x、99.66%。
- [WebDevHorizon: Evaluating Coding Agents on Complete Web Feature Delivery](https://arxiv.org/abs/2612.50184v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing，核心内容是《WebDevHorizon: Evaluating Coding Agents on Complete Web Feature Delivery》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Evaluating nine frontier LLMs with mini-swe-agent highlights the difficulty of long-horizon delivery: across trajectories averaging 61-195 agent steps per task, models resolve 13.16%-54.39% of tasks, led jointly by Opus 5.5 and GPT-6.1-Sol.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：13.16%、54.39%。
- [Exact Router Extraction in Production Mixture-of-Experts LLMs](https://arxiv.org/abs/2612.50417v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference、LLM routing，核心内容是《Exact Router Extraction in Production Mixture-of-Experts LLMs》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，On unmodified Granite-1B (FP32) and OLMoE-1B-7B (native BF16), our method recovers all 24 and four deep routers at 0.999981 and over 0.99 weight cosine, reaching 99.03% and 81.94% next-token agreement, respectively.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：99.03%、81.94%。
- [COAT: Co-Optimizing Agent Trajectory Retrieval](https://arxiv.org/abs/2612.50514v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《COAT: Co-Optimizing Agent Trajectory Retrieval》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，It outperforms six experience-based memory baselines in mean quality with up to 64.2% fewer tokens and 60.3% lower latency.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：64.2%、60.3%、1.37x。
- [DChord: Schema-Aware Speculative Decoding for Structured Generation](https://arxiv.org/abs/2612.49951v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference，核心内容是《DChord: Schema-Aware Speculative Decoding for Structured Generation》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，At concurrency 16, DChord achieves up to 3.63x throughput speedup over AR and up to 1.63x the throughput of the strongest competing speculative method.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：3.63x、1.63x。
- [Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices](https://arxiv.org/abs/2612.49335v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference，核心内容是《Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Across ten preregistered held-out gate runs (8,980 episodes) on an Apple M4 Pro laptop, configuration passes alone trade quality for speed, while passes that change what is computed do not: against the strongest uncompiled baseline, the same 4B model with full reasoning (81.0%), a plan-workflow build of a mixture-of-experts model with 3B active parameters scores 99.7% at 0.21x its median latency, and a distilled 0.8B student 100% at 0.10x.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：81.0%、99.7%、0.21x。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

