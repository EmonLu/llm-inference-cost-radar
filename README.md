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

- 日期: 2026-12-31
- 今日新论文: 15
- 今日新权威来源更新: 0
- 本周精选论文: 25
- 本周精选权威来源更新: 7
- 日报: `papers/2026-12-31.md`
- 周报: `digests/weekly-2026-12-31.md`

## 今日最值得看

- [Closed-Loop Routing and Reuse-Value KV Cache Management for Disaggregated Agentic LLM Serving](https://arxiv.org/abs/2612.48021v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Closed-Loop Routing and Reuse-Value KV Cache Management for Disaggregated Agentic LLM Serving》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Ablations show that token hit rate (92-94%) poorly predicts tiered-pool capacity, reuse-value retention drives most throughput gains, DB-MinWork reduces cross-node KV reads by 41-54% versus CP-Route (44-60% versus minimum-TTFT), and online quality monitoring with LRU fallback protects against degraded revisit metadata.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：94%、54%、60%。
- [Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](https://arxiv.org/abs/2612.47059v2)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，At 128K tokens, both designs cut private draft KV by over 99.6% without host offload.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：99.6%。
- [Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision](https://arxiv.org/abs/2612.48653v1)
  - 主题: Coding agent routing, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Coding agent routing、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，The solver achieved 34.25% lower mean absolute trajectory error at 6.42 times the inference speed of WildPose.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：34.25%。
- [GGUFlash: An Inference Engine for Fast, Lossless Speculative Decoding of Quantized GGUF LLMs](https://arxiv.org/abs/2612.48743v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《GGUFlash: An Inference Engine for Fast, Lossless Speculative Decoding of Quantized GGUF LLMs》在 arXiv API 这一方向上的推进。围绕 MoE 模型推理/部署优化，强相关。从实验上看，Evaluations on NVIDIA H100 show that GGUFlash outperforms plain llama.cpp by 2.96-6.21x, llama.cpp with native DFlash(2) by 1.29-1.88x, and llama.cpp long-prompt prefill by 2.0-3.8x (2.16-4.40x over its own plain decoder), with 100% token-identical outputs.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：100 s、6.21x、1.88x。
- [Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System](https://arxiv.org/abs/2612.48596v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Across two open-weight frontier models, two small models and two agentic benchmarks, TokenArb is 34-65% cheaper per task than the frontier model alone and solves 85.1-99.5% as many tasks, which corresponds to 1.4-2.9x as many solved tasks per dollar.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：65%、99.5%、2.9x。
- [Beyond Model Selection: Collaborative Metacontrol for Cost-Efficient Coding Agents](https://arxiv.org/abs/2612.47866v1)
  - 主题: Coding agent routing, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Coding agent routing、Cost-efficient LLM inference，核心内容是《Beyond Model Selection: Collaborative Metacontrol for Cost-Efficient Coding Agents》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Across four configurations of three model pairs on Terminal-Bench 2.1 and SWE-rebench, CATOM reduced estimated model-call costs by 33.7-79.6% relative to the higher-cost model alone.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：79.6%、18.9%、11.1%。
- [ReTempo: Deadline-Aware RAG Serving with Shared Retrieval over Evolving Knowledge Bases](https://arxiv.org/abs/2612.47942v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《ReTempo: Deadline-Aware RAG Serving with Shared Retrieval over Evolving Knowledge Bases》在 arXiv API 这一方向上的推进。涉及 CPU 侧参与推理或加速。从实验上看，In experiments with a 10-million-vector index, retrieval on physical hardware, and trace replay of model computation, ReTempo achieves end-to-end speedups of up to 16.66x over LangChain and 17.62x over RoutIR.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：16.66x、17.62x、1.76x。
- [Neural-to-Symbolic Web Content Extraction at Billion Scale](https://arxiv.org/abs/2612.46084v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Neural-to-Symbolic Web Content Extraction at Billion Scale》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，NSR achieves state-of-the-art extraction quality across multiple benchmarks while producing higher-quality corpora for both LLM pre-training and Web-QA.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System](https://arxiv.org/abs/2612.45484v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, LLM routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、LLM routing，核心内容是《How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，The results demonstrate that the three-stage approach strike balance between routing performance, latency and cost despite its simplicity, elevating the routing performance of the smaller Haiku 4.5 model to Opus 4.8 level with only 10% of the Opus model cost.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：10%。
- [FasterOmni: Training-Free Codec-Aware and Pipeline-Accelerated Inference for Omnimodal Video Reasoning](https://arxiv.org/abs/2612.46762v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《FasterOmni: Training-Free Codec-Aware and Pipeline-Accelerated Inference for Omnimodal Video Reasoning》在 arXiv API 这一方向上的推进。涉及 CPU 侧参与推理或加速。从实验上看，77.76% accuracy ($p{=}0.295$).
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：77.76%、78.21%。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

