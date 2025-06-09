# 🔥 Awesome LLM Watermark

<div align="center">

[[Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[[Page Views Count](https://badges.toozhao.com/badges/01JEK32741TVDMDN4MV5RGZTS0/blue.svg)](.)
[[Stars](https://img.shields.io/github/stars/QingYuan-L/Awesome-LLM-Watermark?style=flat-square&color=yellow)](.)
[[Last Commit](https://img.shields.io/github/last-commit/QingYuan-L/Awesome-LLM-Watermark?style=flat-square&color=green)](.)

**🚀 An UP-TO-DATE collection list for Large Language Model (LLM) Watermark**

[📚 Papers](#llmwatermark) • [⚔️ Attacks](#attackforwatermark) • [🔗 Related Repos](#related-repositories) • [🙏 Acknowledgements](#acknowledgements)

</div>

---

## 📖 Table of Contents

<!-- vscode-markdown-toc -->
* 1. [🎯 LLM Watermark](#LLMwatermark)
	* 1.1. [🔤 Token-level watermark](#Token-levelwatermark)
	* 1.2. [📝 Sentence-level watermark](#Sentence-levelwatermarksentenceembedding-basedwatermark)
	* 1.3. [🧠 Model-level watermark](#Model-levelwatermark)
	* 1.4. [🔍 Watermarking detection](#Watermarkingdetection)
* 2. [⚔️ Attack for watermark](#Attackforwatermark)
	* 2.1. [🕵️ Watermark stealing attack](#Watermarkstealing)
	* 2.2. [🧹 Watermark removal attack](#Watermarkremoval)
	* 2.3. [🎭 Watermark spoofing attack](#Watermarkspoofing)
	* 2.4. [🛡️ Robust watermark](#Robustwatermark)
* 3. [🔢 Multi-bit watermark](#Multi-bitwatermark)
* 4. [⚖️ Unbiased watermark](#Unbiasedwatermark)
* 5. [📊 Analysis of LLM watermark](#AnalysisofLLMwatermark)
* 6. [📑 Survey](#Survey)
<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->

---

## 1. 🎯 <a name='LLMwatermark'></a>LLM Watermark

### 1.1. 🔤 <a name='Token-levelwatermark'></a>Token-level Watermark

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| A Watermark for Large Language Models | 🏆 **ICML 2023** | Proposes a watermarking framework for proprietary language models by selecting randomized "green" tokens and promoting their use during sampling | [[arXiv](https://img.shields.io/badge/arXiv-2301.10226-b31b1b.svg)](http://arxiv.org/abs/2301.10226) |
| Publicly-Detectable Watermarking for Language Models | 📅 **2023.10** | Presents a publicly-detectable watermarking scheme where the detection algorithm contains no secret information and is executable by anyone | [[arXiv](https://img.shields.io/badge/arXiv-2310.18491-b31b1b.svg)](http://arxiv.org/abs/2310.18491) |
| An Unforgeable Publicly Verifiable Watermark for Large Language Models | 🏆 **ICLR 2024** | Proposes the first unforgeable publicly verifiable watermark algorithm using separate networks for generation and detection | [[OpenReview](https://img.shields.io/badge/OpenReview-gMLQwKDY3N-blue.svg)](https://openreview.net/forum?id=gMLQwKDY3N) |
| On the Reliability of Watermarks for Large Language Models | 🏆 **ICLR 2024** | Studies the robustness of watermarked text after modification by humans, paraphrasing by non-watermarked LLMs, or mixing into longer documents | [[OpenReview](https://img.shields.io/badge/OpenReview-DEJIDCmWOz-blue.svg)](https://openreview.net/forum?id=DEJIDCmWOz) |
| Improving the Generation Quality of Watermarked Large Language Models via Word Importance Scoring | 📅 **2023.11** | Proposes WIS to improve text quality by estimating token importance and preventing important tokens from being impacted by watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2311.09668-b31b1b.svg)](http://arxiv.org/abs/2311.09668) |
| WatME: Towards Lossless Watermarking Through Lexical Redundancy | 🏆 **ACL 2024** | Leverages linguistic prior knowledge of lexical redundancy in LLM vocabularies to seamlessly integrate watermarks while preserving expressive power | [[ACL](https://img.shields.io/badge/ACL-2024.acl--long.496-green.svg)](https://aclanthology.org/2024.acl-long.496/) |
| Towards Optimal Statistical Watermarking | 📅 **2023.12** | Studies statistical watermarking as a hypothesis testing problem and characterizes the Uniformly Most Powerful watermark | [[arXiv](https://img.shields.io/badge/arXiv-2312.07930-b31b1b.svg)](http://arxiv.org/abs/2312.07930) |
| Who Wrote this Code? Watermarking for Code Generation | 🏆 **ACL 2024** | Proposes SWEET watermarking method that enhances detection ability for code generation by removing low-entropy segments | [[ACL](https://img.shields.io/badge/ACL-2024.acl--long.268-green.svg)](https://aclanthology.org/2024.acl-long.268) |
| Natural language watermarking via paraphraser-based lexical substitution | 📑 **Artificial Intelligence** | Natural language watermarking using paraphraser-based approaches | [[Elsevier](https://img.shields.io/badge/Elsevier-AI-purple.svg)](https://linkinghub.elsevier.com/retrieve/pii/S000437022300005X) |
| Adaptive Text Watermark for Large Language Models | 🏆 **ICML 2024** | Proposes an adaptive text watermarking strategy that adjusts to the entropy of the generation | [[ICML](https://img.shields.io/badge/ICML-2024-orange.svg)](https://proceedings.mlr.press/v235/liu24e.html) |
| Duwak: Dual Watermarks in Large Language Models | 🏆 **ACL Findings 2024** | Introduces dual watermarking approach for enhanced security and robustness | [[ACL](https://img.shields.io/badge/ACL-Findings-lightgreen.svg)](https://aclanthology.org/2024.findings-acl.678) |
| Permute-and-Flip: An optimally stable and watermarkable decoder for LLMs | 🏆 **NeurIPS Workshop 2024** | Optimal decoder design for stable watermarking performance | [[arXiv](https://img.shields.io/badge/arXiv-2402.05864-b31b1b.svg)](https://arxiv.org/pdf/2402.05864) |

</div>

### 1.2. 📝 <a name='Sentence-levelwatermarksentenceembedding-basedwatermark'></a>Sentence-level Watermark

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| WaterPool: A Watermark Mitigating Trade-offs among Imperceptibility, Efficacy and Robustness | 📅 **2024.05** | Balances trade-offs between watermark imperceptibility, efficacy, and robustness | [[arXiv](https://img.shields.io/badge/arXiv-2405.13517-b31b1b.svg)](http://arxiv.org/abs/2405.13517) |
| SemStamp: A Semantic Watermark with Paraphrastic Robustness for Text Generation | 🏆 **NAACL 2024** | Semantic watermarking approach with enhanced robustness against paraphrasing attacks | [[arXiv](https://img.shields.io/badge/arXiv-2310.03991-b31b1b.svg)](http://arxiv.org/abs/2310.03991) |
| k-SemStamp: A Clustering-Based Semantic Watermark for Detection of Machine-Generated Text | 🏆 **ACL Findings 2024** | Clustering-based approach for semantic watermarking with improved detection capabilities | [[arXiv](https://img.shields.io/badge/arXiv-2402.11399-b31b1b.svg)](http://arxiv.org/abs/2402.11399) |
| A Semantic Invariant Robust Watermark for Large Language Models | 🏆 **ICLR 2024** | Develops semantic-invariant watermarks that maintain robustness across text transformations | [[arXiv](https://img.shields.io/badge/arXiv-2310.06356-b31b1b.svg)](http://arxiv.org/abs/2310.06356) |
| A Robust Semantics-based Watermark for Large Language Model against Paraphrasing | 🏆 **NAACL Findings 2024** | Robust semantic watermarking designed to withstand paraphrasing attacks | [[ACL](https://img.shields.io/badge/ACL-Findings-lightgreen.svg)](https://aclanthology.org/2024.findings-naacl.40) |
| Context-aware Watermark with Semantic Balanced Green-red Lists for Large Language Models | 🏆 **EMNLP 2024** | Context-aware watermarking with semantically balanced token selection | [[ACL](https://img.shields.io/badge/EMNLP-2024-darkgreen.svg)](https://aclanthology.org/2024.emnlp-main.1260) |
| Token-Specific Watermarking with Enhanced Detectability and Semantic Coherence for Large Language Models | 🏆 **ICML 2024** | Token-specific watermarking balancing detectability and semantic coherence | [[arXiv](https://img.shields.io/badge/arXiv-2402.18059-b31b1b.svg)](http://arxiv.org/abs/2402.18059) |
| SEFD: Semantic-Enhanced Framework for Detecting LLM-Generated Text | 📅 **2024.11** | Semantic enhancement framework for improved LLM-generated text detection | [[arXiv](https://img.shields.io/badge/arXiv-2411.12764-b31b1b.svg)](http://arxiv.org/abs/2411.12764) |
| DeepTextMark: Deep Learning based Text Watermarking for Detection of Large Language Model Generated Text | 📅 **2023.05** | Deep learning based text watermarking for LLM detection | [[arXiv](https://img.shields.io/badge/arXiv-2305.05773-b31b1b.svg)](http://arxiv.org/abs/2305.05773) |
| Adversarial Watermarking Transformer: Towards Tracing Text Provenance with Data Hiding | 🏆 **IEEE S&P 2021** | Adversarial watermarking for text provenance tracing | [[IEEE](https://img.shields.io/badge/IEEE-S&P-blue.svg)](https://ieeexplore.ieee.org/document/9519400/) |
| PersonaMark: Personalized LLM watermarking for model protection and user attribution | 📅 **2024.09** | Personalized watermarking for model protection and user identification | [[arXiv](https://img.shields.io/badge/arXiv-2409.09739-b31b1b.svg)](http://arxiv.org/abs/2409.09739) |
| REMARK-LLM: A Robust and Efficient Watermarking Framework for Generative Large Language Models | 🏆 **USENIX Security 2024** | Robust and efficient watermarking framework for generative LLMs | 🔗 TBD |

</div>

> 💡 **Note**: Sentence-level watermarks focus on embedding watermarks at the semantic level, providing better robustness against paraphrasing attacks.

### 1.3. 🧠 <a name='Model-levelwatermark'></a>Model-level Watermark

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Provable Robust Watermarking for AI-Generated Text | 🏆 **ICLR 2024** | Provably robust watermarking with theoretical guarantees | [[arXiv](https://img.shields.io/badge/arXiv-2306.17439-b31b1b.svg)](http://arxiv.org/abs/2306.17439) |
| Watermarking LLMs with Weight Quantization | 📅 **2023.10** | Model watermarking through weight quantization techniques | [[arXiv](https://img.shields.io/badge/arXiv-2310.11237-b31b1b.svg)](http://arxiv.org/abs/2310.11237) |
| EmMark: Robust Watermarks for IP Protection of Embedded Quantized Large Language Models | 📅 **2024.02** | IP protection for embedded quantized LLMs through robust watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2402.17938-b31b1b.svg)](http://arxiv.org/abs/2402.17938) |
| Watermarking Counterfactual Explanations | 📅 **2024.05** | Watermarking techniques for counterfactual explanations | [[arXiv](https://img.shields.io/badge/arXiv-2405.18671-b31b1b.svg)](http://arxiv.org/abs/2405.18671) |
| Provably Robust Watermarks for Open-Source Language Models | 📅 **2024.10** | Provable robustness for open-source model watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2410.18861-b31b1b.svg)](http://arxiv.org/abs/2410.18861) |
| Learning to Watermark LLM-generated Text via Reinforcement Learning | 📅 **2024.03** | Reinforcement learning approach for watermark optimization | [[arXiv](https://img.shields.io/badge/arXiv-2403.10553-b31b1b.svg)](http://arxiv.org/abs/2403.10553) |
| Towards Watermarking of Open-Source LLMs | 📅 **2025.02** | Watermarking strategies specifically for open-source LLMs | [[arXiv](https://img.shields.io/badge/arXiv-2502.10525-b31b1b.svg)](https://arxiv.org/abs/2502.10525) |

</div>

### 1.4. 🔍 <a name='Watermarkingdetection'></a>Watermarking Detection

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| An Entropy-based Text Watermarking Detection Method | 🏆 **ACL 2024** | Entropy-based approach for improved watermark detection | [[ACL](https://img.shields.io/badge/ACL-2024-green.svg)](https://aclanthology.org/2024.acl-long.630.pdf) |
| WaterSeeker: Efficient Detection of Watermarked Segments in Large Documents | 📅 **2024.09** | Efficient detection of watermarked segments within large documents | [[arXiv](https://img.shields.io/badge/arXiv-2409.05112-b31b1b.svg)](http://arxiv.org/abs/2409.05112) |

</div>

---

## 2. ⚔️ <a name='Attackforwatermark'></a>Attack for Watermark

### 2.1. 🕵️ <a name='Watermarkstealing'></a>Watermark Stealing Attack

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Large Language Model Watermark Stealing With Mixed Integer Programming | 🏆 **ACSAC 2024** | Demonstrates watermark stealing attacks using optimization techniques | [[arXiv](https://img.shields.io/badge/arXiv-2405.19677-b31b1b.svg)](http://arxiv.org/abs/2405.19677) |
| Watermark Stealing in Large Language Models | 🏆 **ICLR 2024 Workshop, ICML 2024** | Comprehensive study on watermark stealing vulnerabilities | [[arXiv](https://img.shields.io/badge/arXiv-2402.19361-b31b1b.svg)](http://arxiv.org/abs/2402.19361) |
| Bypassing LLM Watermarks with Color-Aware Substitutions | 🏆 **ACL 2024** | Color-aware substitution attacks to bypass watermarks | [[ACL](https://img.shields.io/badge/ACL-2024-green.svg)](https://aclanthology.org/2024.acl-long.464) |

</div>

### 2.2. 🧹 <a name='Watermarkremoval'></a>Watermark Removal Attack

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Paraphrasing evades detectors of AI-generated text, but retrieval is an effective defense | 🏆 **NeurIPS 2023** | Paraphrasing attacks against AI text detection with retrieval-based defense | [[arXiv](https://img.shields.io/badge/arXiv-2303.13408-b31b1b.svg)](http://arxiv.org/abs/2303.13408) |
| Can Watermarks Survive Translation? On the Cross-lingual Consistency of Text Watermark for Large Language Models | 🏆 **ACL 2024** | Cross-lingual watermark consistency and translation attacks | [[arXiv](https://img.shields.io/badge/arXiv-2402.14007-b31b1b.svg)](http://arxiv.org/abs/2402.14007) |
| Watermark Smoothing Attacks against Language Models | 📅 **2024.07** | Smoothing attacks to remove watermarks from language models | [[arXiv](https://img.shields.io/badge/arXiv-2407.14206-b31b1b.svg)](http://arxiv.org/abs/2407.14206) |
| De-mark: Watermark Removal in Large Language Models | 📅 **2024.10** | Systematic approach to watermark removal in LLMs | [[arXiv](https://img.shields.io/badge/arXiv-2410.13808-b31b1b.svg)](https://arxiv.org/pdf/2410.13808) |
| No Free Lunch in LLM Watermarking: Trade-offs in Watermarking Design Choices | 🏆 **NeurIPS 2024** | Analysis of fundamental trade-offs in watermarking design | [[OpenReview](https://img.shields.io/badge/OpenReview-NeurIPS-blue.svg)](https://openreview.net/forum?id=rIOl7KbSkv) |
| Watermarks in the Sand: Impossibility of Strong Watermarking for Language Models | 🏆 **ICML 2024** | Theoretical impossibility results for strong watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2311.04378-b31b1b.svg)](https://arxiv.org/abs/2311.04378) [[Website](https://img.shields.io/badge/Website-Official-green.svg)](https://hanlin-zhang.com/impossibility-watermarks/) |
| WaterPark: A Robustness Assessment of Language Model Watermarking | 📅 **2024.11** | Comprehensive robustness assessment framework for watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2411.13425-b31b1b.svg)](http://arxiv.org/abs/2411.13425) |
| B⁴: A Black-Box Scrubbing Attack on LLM Watermarks | 📅 **2024.11** | Black-box scrubbing attacks against LLM watermarks | [[arXiv](https://img.shields.io/badge/arXiv-2411.01222-b31b1b.svg)](http://arxiv.org/abs/2411.01222) |
| Can AI-Generated Text be Reliably Detected? | 📅 **2023.03** | Fundamental questions about AI-generated text detection reliability | [[arXiv](https://img.shields.io/badge/arXiv-2303.11156-b31b1b.svg)](http://arxiv.org/abs/2303.11156) |
| Lost in Overlap: Exploring Watermark Collision in LLMs | 📅 **2024.03** | Analysis of watermark collision issues in LLMs | [[arXiv](https://img.shields.io/badge/arXiv-2403.10020-b31b1b.svg)](http://arxiv.org/abs/2403.10020) |

</div>

### 2.3. 🎭 <a name='Watermarkspoofing'></a>Watermark Spoofing Attack

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Discovering Clues of Spoofed LM Watermarks | 📅 **2024.10** | Methods to detect spoofed watermarks in language models | [[arXiv](https://img.shields.io/badge/arXiv-2410.02693-b31b1b.svg)](http://arxiv.org/abs/2410.02693) |
| On the Learnability of Watermarks for Language Models | 🏆 **ICLR 2024** | Theoretical analysis of watermark learnability and spoofing | [[arXiv](https://img.shields.io/badge/arXiv-2312.04469-b31b1b.svg)](http://arxiv.org/abs/2312.04469) |

</div>

### 2.4. 🛡️ <a name='Robustwatermark'></a>Robust Watermark

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Edit Distance Robust Watermarks for Language Models | 🏆 **NeurIPS 2024** | Watermarks robust to edit distance based attacks | [[OpenReview](https://img.shields.io/badge/OpenReview-NeurIPS-blue.svg)](https://openreview.net/pdf?id=FZ45kf5pIA) |
| Waterfall: Framework for Robust and Scalable Text Watermarking | 📅 **2024.07** | Comprehensive framework for robust and scalable watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2407.04411-b31b1b.svg)](http://arxiv.org/abs/2407.04411) |
| Pseudorandom Error-Correcting Codes | 📅 **2024.02** | Error-correcting codes for robust watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2402.09370-b31b1b.svg)](http://arxiv.org/abs/2402.09370) |
| Can Watermarked LLMs be Identified by Users via Crafted Prompts? | 📅 **TBD** | Analysis of watermark detection through crafted prompts | [[OpenReview](https://img.shields.io/badge/OpenReview-TBD-blue.svg)](https://openreview.net/forum?id=ujpAYpFDEA) |

</div>

---

## 3. 🔢 <a name='Multi-bitwatermark'></a>Multi-bit Watermark

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Three Bricks to Consolidate Watermarks for Large Language Models | 📅 **2023.08** | Foundational building blocks for multi-bit watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2308.00113-b31b1b.svg)](http://arxiv.org/abs/2308.00113) |
| Provably Robust Multi-bit Watermarking for AI-generated Text via Error Correction Code | 📅 **2024.01** | Error correction codes for robust multi-bit watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2401.16820-b31b1b.svg)](http://arxiv.org/abs/2401.16820) |
| Advancing Beyond Identification: Multi-bit Watermark for Large Language Models | 🏆 **NAACL 2024** | Multi-bit watermarking beyond simple identification | [[ACL](https://img.shields.io/badge/NAACL-2024-lightgreen.svg)](https://aclanthology.org/2024.naacl-long.224) |
| Towards Codable Watermarking for Injecting Multi-bits Information to LLMs | 📅 **2023.07** | Codable watermarking for multi-bit information injection | [[arXiv](https://img.shields.io/badge/arXiv-2307.15992-b31b1b.svg)](http://arxiv.org/abs/2307.15992) |
| Robust Multi-bit Natural Language Watermarking through Invariant Features | 🏆 **ACL 2023** | Invariant features for robust multi-bit natural language watermarking | [[ACL](https://img.shields.io/badge/ACL-2023-green.svg)](https://aclanthology.org/2023.acl-long.117) |
| Multi-Bit Distortion-Free Watermarking for Large Language Models | 📅 **2024.02** | Distortion-free approach to multi-bit watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2402.16578-b31b1b.svg)](http://arxiv.org/abs/2402.16578) |
| Towards Codable Watermarking for Injecting Multi-bits Information to LLMs | 🏆 **ICLR 2024** | Enhanced codable watermarking techniques | [[OpenReview](https://img.shields.io/badge/OpenReview-ICLR-blue.svg)](https://openreview.net/forum?id=JYu5Flqm9D) |
| Robust Multi-bit Text Watermark with LLM-based Paraphrasers | 📅 **2024.12** | LLM-based paraphrasing robust multi-bit watermarks | [[arXiv](https://img.shields.io/badge/arXiv-2412.03123-b31b1b.svg)](http://arxiv.org/abs/2412.03123) |
| PersonaMark: Personalized LLM watermarking for model protection and user attribution | 📅 **2024.09** | Personalized multi-bit watermarking for user attribution | [[arXiv](https://img.shields.io/badge/arXiv-2409.09739-b31b1b.svg)](http://arxiv.org/abs/2409.09739) |
| CODEIP: A Grammar-Guided Multi-Bit Watermark for Large Language Models of Code | 🏆 **EMNLP Findings 2024** | Grammar-guided multi-bit watermarking for code generation | [[ACL](https://img.shields.io/badge/EMNLP-Findings-darkgreen.svg)](https://aclanthology.org/2024.findings-emnlp.541) |
| Enhancing Watermarked Language Models to Identify Users | 📅 **2024.05** | User identification through enhanced watermarked language models | [[arXiv](https://img.shields.io/badge/arXiv-2405.11109-b31b1b.svg)](http://arxiv.org/abs/2405.11109) |
| CredID: Credible Multi-Bit Watermark for Large Language Models Identification | 📅 **2024.12** | Credible multi-bit watermarking for LLM identification | [[arXiv](https://img.shields.io/badge/arXiv-2412.03107-b31b1b.svg)](http://arxiv.org/abs/2412.03107) |

</div>

---

## 4. ⚖️ <a name='Unbiasedwatermark'></a>Unbiased Watermark

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Unbiased Watermark for Large Language Models | 🏆 **ICLR 2023** | Foundational work on unbiased watermarking techniques | [[arXiv](https://img.shields.io/badge/arXiv-2310.10669-b31b1b.svg)](http://arxiv.org/abs/2310.10669) |
| Undetectable Watermarks for Language Models | 🏆 **COLT 2024** | Theoretically undetectable watermarking approaches | [[COLT](https://img.shields.io/badge/COLT-2024-purple.svg)](https://proceedings.mlr.press/v247/christ24a) |
| Robust Distortion-free Watermarks for Language Models | 🏆 **TMLR 2024** | Robust and distortion-free watermarking techniques | [[OpenReview](https://img.shields.io/badge/OpenReview-TMLR-blue.svg)](https://openreview.net/forum?id=FpaCL1MO2C) |
| A Watermark for Low-entropy and Unbiased Generation in Large Language Models | 📅 **TBD** | Watermarking for low-entropy and unbiased text generation | [[OpenReview](https://img.shields.io/badge/OpenReview-TBD-blue.svg)](https://openreview.net/forum?id=hTUrBJqECJ) |
| A Resilient and Accessible Distribution-Preserving Watermark for Large Language Models | 🏆 **ICML 2024** | Distribution-preserving watermarking with resilience properties | [[arXiv](https://img.shields.io/badge/arXiv-2310.07710-b31b1b.svg)](https://arxiv.org/abs/2310.07710) |
| Watermarking Language Models with Error Correcting Codes | 📅 **2024.06** | Error correcting codes for watermarking language models | [[arXiv](https://img.shields.io/badge/arXiv-2406.10281-b31b1b.svg)](http://arxiv.org/abs/2406.10281) |
| Scalable watermarking for identifying large language model outputs | 🏆🏆🏆 **Nature 2024** | Scalable watermarking techniques published in Nature | [[Nature](https://img.shields.io/badge/Nature-2024-red.svg)](https://www.nature.com/articles/s41586-024-08025-4) |
| Multi-Bit Distortion-Free Watermarking for Large Language Models | 📅 **2024.02** | Multi-bit approach to distortion-free watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2402.16578-b31b1b.svg)](http://arxiv.org/abs/2402.16578) |
| Distortion-free Watermarks are not Truly Distortion-free under Watermark Key Collisions | 📅 **2024.06** | Analysis of distortion in watermarks under key collisions | [[arXiv](https://img.shields.io/badge/arXiv-2406.02603-b31b1b.svg)](http://arxiv.org/abs/2406.02603) |

</div>

---

## 5. 📊 <a name='AnalysisofLLMwatermark'></a>Analysis of LLM Watermark

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Can Watermarking Large Language Models Prevent Copyrighted Text Generation and Hide Training Data? | 🏆 **ICML Workshop** | Analysis of watermarking for copyright protection and data hiding | [[OpenReview](https://img.shields.io/badge/OpenReview-ICML-blue.svg)](https://openreview.net/pdf?id=79NfpNZkXW) |
| On Evaluating The Performance of Watermarked Machine-Generated Texts Under Adversarial Attacks | 📅 **2024.07** | Performance evaluation under adversarial attack scenarios | [[arXiv](https://img.shields.io/badge/arXiv-2407.04794-b31b1b.svg)](http://arxiv.org/abs/2407.04794) |
| Optimizing Adaptive Attacks against Content Watermarks for Language Models | 📅 **2024.10** | Optimization of adaptive attacks against content watermarks | [[arXiv](https://img.shields.io/badge/arXiv-2410.02440-b31b1b.svg)](http://arxiv.org/abs/2410.02440) |
| Optimizing Watermarks for Large Language Models | 🏆 **ICML 2024** | Optimization strategies for watermark effectiveness | [[ICML](https://img.shields.io/badge/ICML-2024-orange.svg)](https://proceedings.mlr.press/v235/wouters24a.html) |
| Performance Trade-offs of Watermarking Large Language Models | 📅 **2023.11** | Comprehensive analysis of watermarking performance trade-offs | [[arXiv](https://img.shields.io/badge/arXiv-2311.09816-b31b1b.svg)](http://arxiv.org/abs/2311.09816) |
| Watermarking Makes Language Models Radioactive | 📅 **2024.02** | Analysis of watermarking effects on model behavior | [[arXiv](https://img.shields.io/badge/arXiv-2402.14904-b31b1b.svg)](http://arxiv.org/abs/2402.14904) |
| WaterJudge: Quality-Detection Trade-off when Watermarking Large Language Models | 📅 **2024.03** | Quality-detection trade-off analysis in watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2403.19548-b31b1b.svg)](http://arxiv.org/abs/2403.19548) |
| Towards Better Statistical Understanding of Watermarking LLMs | 📅 **2024.03** | Statistical analysis and understanding of LLM watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2403.13027-b31b1b.svg)](http://arxiv.org/abs/2403.13027) |
| Inevitable Trade-off between Watermark Strength and Speculative Sampling Efficiency for Language Models | 📅 **2024.10** | Trade-off analysis between watermark strength and sampling efficiency | [[arXiv](https://img.shields.io/badge/arXiv-2410.20418-b31b1b.svg)](http://arxiv.org/abs/2410.20418) |

</div>

---

## 6. 📑 <a name='Survey'></a>Survey

<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| A Survey of Text Watermarking in the Era of Large Language Models | 🏆 **ACM Computing Surveys 2024** | Comprehensive survey of text watermarking in the LLM era | [[arXiv](https://img.shields.io/badge/arXiv-2312.07913-b31b1b.svg)](http://arxiv.org/abs/2312.07913) |
| Mark My Words: Analyzing and Evaluating Language Model Watermarks | 📅 **2023.12** | Analysis and evaluation framework for language model watermarks | [[arXiv](https://img.shields.io/badge/arXiv-2312.00273-b31b1b.svg)](http://arxiv.org/abs/2312.00273) |
| WaterBench: Towards Holistic Evaluation of Watermarks for Large Language Models | 🏆 **ACL 2024** | Comprehensive benchmark for watermark evaluation | [[ACL](https://img.shields.io/badge/ACL-2024-green.svg)](https://aclanthology.org/2024.acl-long.83/) |
| SoK: On the Role and Future of AIGC Watermarking in the Era of Gen-AI | 📅 **2024.11** | Systematization of knowledge on AIGC watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2411.11478-b31b1b.svg)](http://arxiv.org/abs/2411.11478) |
| SoK: Watermarking for AI-Generated Content | 📅 **2024.11** | Comprehensive systematization of AI-generated content watermarking | [[arXiv](https://img.shields.io/badge/arXiv-2411.18479-b31b1b.svg)](https://arxiv.org/pdf/2411.18479) |

</div>

---

## 🔗 <a name='related-repositories'></a>Related Repositories

<div align="center">

| Repository | Description | Stars |
|------------|-------------|-------|
| [[](https://img.shields.io/badge/hzy312-Awesome--LLM--Watermark-blue?style=flat-square&logo=github)](https://github.com/hzy312/Awesome-LLM-Watermark) | UP-TO-DATE LLM Watermark paper collection | [GitHub stars](https://img.shields.io/github/stars/hzy312/Awesome-LLM-Watermark?style=flat-square) |
| [[](https://img.shields.io/badge/plll4zzx-Awesome--LLM--Watermark-blue?style=flat-square&logo=github)](https://github.com/plll4zzx/Awesome-LLM-Watermark) | An awesome collection list for Large Language Model Watermark | [GitHub stars](https://img.shields.io/github/stars/plll4zzx/Awesome-LLM-Watermark?style=flat-square) |
| [[](https://img.shields.io/badge/zhaojunGUO-Awesome--LLM--Watermark-blue?style=flat-square&logo=github)](https://github.com/zhaojunGUO/Awesome-LLM-Watermark) | Awesome LLM Watermark repository | [GitHub stars](https://img.shields.io/github/stars/zhaojunGUO/Awesome-LLM-Watermark?style=flat-square) |

</div>

---

## 🙏 <a name='acknowledgements'></a>Acknowledgements

<div align="center">

> 📝 **Note**: This repository's paper classification and content structure are based on [plll4zzx/Awesome-LLM-Watermark](https://github.com/plll4zzx/Awesome-LLM-Watermark). 
> 
> 🚀 We have updated it with the latest papers and implemented visualization optimizations to provide a better reading experience. 
> 
> 💖 We sincerely appreciate the foundational work provided by the original repository.

</div>

---

<div align="center">

**⭐ If you find this repository helpful, please consider giving it a star! ⭐**

[](https://komarev.com/ghpvc/?username=awesome-llm-watermark&style=flat-square&color=blue)

</div>