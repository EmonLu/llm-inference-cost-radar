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

- 日期: 2026-12-24
- 今日新论文: 15
- 今日新权威来源更新: 1
- 本周精选论文: 25
- 本周精选权威来源更新: 7
- 日报: `papers/2026-12-24.md`
- 周报: `digests/weekly-2026-12-24.md`

## 今日最值得看

- [Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems](https://arxiv.org/abs/2612.39325v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Pairing an FP64 GPU solver with a wafer-scale surrogate accelerates coupled AI+HPC workloads by 1.5-2.8x, while combining GPU prefill with wafer-scale decoding improves LLM serving by 1-4%.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：2.8x、4%、1.93x。
- [KDA: Kernel Design Agents](https://arxiv.org/abs/2612.38337v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、Cost-efficient LLM inference，核心内容是《KDA: Kernel Design Agents》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Across five proprietary and open-weight models on four complex attention and MoE tasks, our skills produce the fastest kernel on every task and raise the geometric-mean best per-task speedup by 13.5%.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：13.5%、13.9%。
- [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731v2)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing、Cost-efficient LLM inference，核心内容是《FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Yet naive CPU offloading exposes a sharp throughput paradox: it cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：3.6x、68%、22%。
- [KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration](https://arxiv.org/abs/2612.38596v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference、LLM routing，核心内容是《KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，On Muse-Glimmer-1.5-30B-UD-IQ4_XS (39 sliding-window + 13 global NoPE layers), KVQSA bounds main KV reads to O(1) per decode step with O(T/r) index scanning, sustaining 49.85->47.71 tok/s from 8K to 1M tokens, achieving 5.18x GPU-KV decode and 1.63x prefill speedups at 1M in 24.43 GB VRAM, and up to 48.89x speedup under PCIe host-KV offloading at 512K.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：39 s、5.18x、1.63x。
- [Atrium: Toward Oracle-Level KV Cache Management](https://arxiv.org/abs/2612.38356v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Atrium: Toward Oracle-Level KV Cache Management》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，On Vera Rubin NVL72, the maximum throughput of SGLang with Atrium was 1.68x that of SGLang without Atrium.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：1.68x、1.48x。
- [H-OPT: Drafting Beyond Verification for Expert Caching in MoE Inference](https://arxiv.org/abs/2612.35846v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference、LLM routing，核心内容是《H-OPT: Drafting Beyond Verification for Expert Caching in MoE Inference》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，With Qwen3.5 on the A40, extending drafting from two to six tokens while verifying only two reduces TPOT by 9.6-13.6%.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：13.6%、17.5%、12 s。
- [StarInfer: Pooling Memory at Rack Scale for Inference in Large Scale-Up Domains](https://arxiv.org/abs/2612.35240v1)
  - 主题: Coding agent routing, Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Coding agent routing、Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《StarInfer: Pooling Memory at Rack Scale for Inference in Large Scale-Up Domains》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，We evaluate across a GB200 NVL16 rack and a GB300 NVL72 rack serving multiple replicas of DeepSeek-V3.2, GLM-5.3, Kimi K3 and Qwen3.8; StarInfer reaches up to 6.5x the peak throughput of the best host-memory baseline on long-document question answering and up to 3.5x on agentic coding traces.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：6.5x、3.5x。
- [LLM-PTP: A Transparent and Adaptive GPU+PIM Co-Design for LLM Inference](https://arxiv.org/abs/2612.36251v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《LLM-PTP: A Transparent and Adaptive GPU+PIM Co-Design for LLM Inference》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，Evaluations on gem5 show that LLM-PTP improves end-to-end decoding performance over PAISE by up to $4.3\%$ on GPT-2 and $4.0\%$ on Llama2-7B, while substantially reducing PIM ingress adaptation overhead and incurring negligible average overhead for online remapping.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：5 s。
- [TempoPlan: Programmatic Task Planning with Online Scene Adaptation for Laboratory Robotics](https://arxiv.org/abs/2612.36513v1)
  - 主题: Coding agent routing, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Coding agent routing、Heterogeneous MoE inference，核心内容是《TempoPlan: Programmatic Task Planning with Online Scene Adaptation for Laboratory Robotics》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Across these tasks, GPT-6-luna (high) and DeepSeek4.1-Flash (high) achieve macro-average success rates of 50.8% and 72.0%, respectively.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：50.8%、72.0%。
- [Route by Think, Not Just Semantics: LLM Routing via Cognitive Embeddings](https://arxiv.org/abs/2612.38295v1)
  - 主题: Heterogeneous MoE inference, LLM routing
  - 中文解读: 这项工作主要关注Heterogeneous MoE inference、LLM routing，核心内容是《Route by Think, Not Just Semantics: LLM Routing via Cognitive Embeddings》在 arXiv API 这一方向上的推进。强调异构硬件协同推理。从实验上看，Extensive experiments on xRouteBench and RouterBench demonstrate that CogRouter outperforms state-of-the-art LLM routing methods by up to 13.81% and 20.09% in routing quality.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：13.81%、20.09%。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

