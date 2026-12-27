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

- 日期: 2026-12-27
- 今日新论文: 9
- 今日新权威来源更新: 0
- 本周精选论文: 25
- 本周精选权威来源更新: 4
- 日报: `papers/2026-12-27.md`
- 周报: `digests/weekly-2026-12-27.md`

## 今日最值得看

- [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](https://arxiv.org/abs/2612.41406v1)
  - 主题: Agent systems and multi-agent efficiency, Coding agent routing
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Coding agent routing，核心内容是《Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Over another retry, the last attempt gained a net 0.461 solved functions per failed one (95% CI 0.346 to 0.576).
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：0.461 s、95%。
- [Patch-Conditioned Regression Recovery from Partial Success in Coding Agents](https://arxiv.org/abs/2612.41320v1)
  - 主题: Coding agent routing
  - 中文解读: 这项工作主要关注Coding agent routing，核心内容是《Patch-Conditioned Regression Recovery from Partial Success in Coding Agents》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Across three model families and two recovery conditions, complete recovery remains difficult, with Recovery@1 ranging from only 11.9% to 23.9%.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：11.9%、23.9%。
- [MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964v1)
  - 主题: Coding agent routing
  - 中文解读: 这项工作主要关注Coding agent routing，核心内容是《MoRA-World: A World Robots Can Practice In》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Across three tabletop and two mobile tasks, mean real-robot success rose from 18% for the baseline policies to 66% for policies trained or fine-tuned with OMP data.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：18%、66%。
- [Code-Site Threat Obligations: Telling Coding Agents What Is Hostile Where They Write](https://arxiv.org/abs/2612.40693v1)
  - 主题: Coding agent routing
  - 中文解读: 这项工作主要关注Coding agent routing，核心内容是《Code-Site Threat Obligations: Telling Coding Agents What Is Hostile Where They Write》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Attackers who rewrite repository code reduce the gain, as they do for review, and rarely make the advisor relax a protection.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache](https://arxiv.org/abs/2612.40502v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache》在 arXiv API 这一方向上的推进。涉及 GPU 侧推理优化。从实验上看，On one 24 GB L4, decoding is faster than FlashDecoding bf16 at matched batch sizes (7.9-9.0x faster than reconstructing K/V per layer) and unlocks 21-32x larger batches: up to 64 concurrent 32k sequences (over 2M cached tokens) and 2.0-5.25x higher peak throughput.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：24 GB、9.0x、32x。
- [TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving](https://arxiv.org/abs/2612.40534v1)
  - 主题: Agent systems and multi-agent efficiency, Cost-efficient LLM inference
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency、Cost-efficient LLM inference，核心内容是《TokenBox: Reusing Vision Tokens for Fast and Efficient VLM Serving》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Integrated into vLLM and evaluated on four video workloads, TokenBox lowers the mean time to first token (TTFT) by up to 45.6% and sustains up to 1.9x the goodput of the best baseline, and it reaches the same hit rate with up to 7x less storage capacity.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：45.6%、1.9x、7x。
- [Artificial Intelligence (AI) Technologies for Next-Generation Radio Astronomy](https://arxiv.org/abs/2612.40552v1)
  - 主题: Coding agent routing
  - 中文解读: 这项工作主要关注Coding agent routing，核心内容是《Artificial Intelligence (AI) Technologies for Next-Generation Radio Astronomy》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Next-generation radio observatories such as the Square Kilometre Array Observatory (SKAO) combine unprecedented instrumental complexity with data rates measured in terabytes per second.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs](https://arxiv.org/abs/2612.41272v1)
  - 主题: Cost-efficient LLM inference, Heterogeneous MoE inference
  - 中文解读: 这项工作主要关注Cost-efficient LLM inference、Heterogeneous MoE inference，核心内容是《Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs》在 arXiv API 这一方向上的推进。强调异构硬件协同推理。从实验上看，Validation on real-world traffic flow and parking datasets demonstrates that SDML outperforms state-of-the-art baselines, including LLM-based approaches.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：请查看下方英文实验结论。
- [Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](https://arxiv.org/abs/2612.40465v1)
  - 主题: Agent systems and multi-agent efficiency
  - 中文解读: 这项工作主要关注Agent systems and multi-agent efficiency，核心内容是《Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory》在 arXiv API 这一方向上的推进。与 agent 系统/工作流有关，纳入重点跟踪。从实验上看，Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long.
  - 中文实验结论: 实验结果的自动翻译暂时不可用，请优先参考下方英文实验结论；当前可先重点关注这些数值：2S。

## 配置

- 搜索规则: `config/topics.json`
- 论文去重状态: `data/seen_papers.json`
- 来源去重状态: `data/seen_feed_items.json`
- 抓取脚本: `scripts/fetch_arxiv_radar.py`

