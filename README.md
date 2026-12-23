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

- 日期: 2026-12-23
- 今日新论文: 15
- 今日新权威来源更新: 3
- 本周精选论文: 25
- 本周精选权威来源更新: 7
- 日报: `papers/2026-12-23.md`
- 周报: `digests/weekly-2026-12-23.md`

## 今日最值得看

- [DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving](https://arxiv.org/abs/2612.35756v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、Cost-efficient LLM inference，核心内容是《DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，On 4x H200 GPUs across 27B to 109B hybrid, MoE, and dense models, DemandKV matches Full-KV macro-average accuracy across all five benchmarks, lifts SLO-compliant request capacity by up to 1.81x over HBM-only engines, and delivers 1.23x-3.39x higher goodput than SGLang-HiCache (4.4x-36.4x over vLLM-Offload).
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：4x、1.81x、1.23x。
- [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、Cost-efficient LLM inference，核心内容是《FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：3.6x、68%、22%。
- [SwarmZoo: A Diagnostic Benchmark for Multi-Agent HPC Job Scheduling](https://arxiv.org/abs/2612.36191v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《SwarmZoo: A Diagnostic Benchmark for Multi-Agent HPC Job Scheduling》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Three locally served LLMs have higher turnaround than random on both workloads tested and take 0.2--7.6 seconds per tick in a separate latency test.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：7.6 s。
- [Agentic Optimization for Hardware-Aware Large Language Model Compression](https://arxiv.org/abs/2612.36110v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Agentic Optimization for Hardware-Aware Large Language Model Compression》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，For GPT-OSS-20B at 32K, the selected policy reduces prefill latency by 29.9% while satisfying the held-out accuracy constraint.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：29.9%、75%。
- [KV Revisit --- Write Less, Reuse More on Multi-User Ascend Appliances](https://arxiv.org/abs/2612.36911v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《KV Revisit --- Write Less, Reuse More on Multi-User Ascend Appliances》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，In hardware tests, the largest P95 reductions were 19.50\% for time to first token, 9.18\% for time per output token, and 18.75\% for end-to-end latency.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams](https://arxiv.org/abs/2612.37485v1)
  - 主题: Agent systems and multi-agent efficiency, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Heterogeneous MoE inference，核心内容是《Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，The framework improves coordination efficiency and reduces task completion time compared with leaderless coordination and with ablations that remove cross-episode aggregation or thresholding, and it matches raw trajectory concatenation at substantially lower context overhead.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering](https://arxiv.org/abs/2612.37492v1)
  - 主题: Agent systems and multi-agent efficiency, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Heterogeneous MoE inference，核心内容是《HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Experimental results on two complementary benchmarks, IndustrialQA covering diverse industrial systems and BioPrintQA focusing on 3D bioprinting, demonstrate that HAT-RAG outperforms existing RAG baselines, achieving accuracies of 96.00% and 87.65% and precisions of 97.06% and 92.25%, respectively.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：96.00%、87.65%、97.06%。
- [When Does the Harness Matter for LLM-Driven Discovery?](https://arxiv.org/abs/2612.36303v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、Heterogeneous MoE inference，核心内容是《When Does the Harness Matter for LLM-Driven Discovery?》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Switching the model reverses the order of 41% of harness pairs and determines whether greedy refinement benefits from having a coding agent, rather than a fixed pipeline, run the loop.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：41%。
- [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](https://arxiv.org/abs/2612.37607v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference，核心内容是《AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，On a long-message workload of about 10K input tokens, it reaches 76.95% accuracy against 77.10% for dense prefill, and across math problem solving, broad-domain knowledge evaluation, and code generation, the largest drop relative to dense prefill is 3.56 pp.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：76.95%、77.10%、2.92x。
- [SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving](https://arxiv.org/abs/2612.36498v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，SAGER achieves up to 44.9x lower per-invocation latency while consistently meeting latency objectives under dynamic workloads, outperforming static and coarse-grained baselines.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：44.9x。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

