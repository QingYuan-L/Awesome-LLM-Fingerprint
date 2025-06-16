# 🔥 Awesome LLM  Fingerprint

<div align="center">

**🚀 An UP-TO-DATE collection list for Large Language Model (LLM)  Fingerprint**

[📚 Papers(Fingerprint)](#LLMFingerprint)  • [🔗 Related Repos](#related-repositories) • [🙏 Acknowledgements](#acknowledgements)

</div>
---

## 📖 Table of Contents

## LLM Fingerprint
<!-- vscode-markdown-toc -->
* 1. [🔍 黑盒方法](#LLMwatermark)
	* 1.1. [🔤 针对文本的特征分析方案](#Token-levelwatermark)
	* 1.2. [📝 植入秘密问答方案](#Sentence-levelwatermarksentenceembedding-basedwatermark)
	* 1.3. [🧠 其他方法](#Model-levelwatermark)
* 2. [🕵️ 白盒方法](#Attackforwatermark)
	* 2.1. [🛡️ 比较数据的内部特征表示](#Watermarkstealing)
	* 2.2. [🔍 其他方法](#o)
* 3. [🎭 常用攻击方法介绍](#Multi-bitwatermark)
<!-- * 4. [⚖️ Unbiased watermark](#Unbiasedwatermark)
* 5. [📊 Analysis of LLM watermark](#AnalysisofLLMwatermark)
* 6. [📑 Survey](#Survey) -->
<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->


<!-- vscode-markdown-toc -->
* 1. [🔍 Black-box Methods / 黑盒方法](#BlackboxMethods)
	* 1.1. [🔤 Text Feature Analysis / 基于文本特征的分析方法](#TextFeatureAnalysis)
	* 1.2. [📝 Secret Q&A Injection / 秘密问答植入方案](#SecretQAInjection)
	* 1.3. [🧠 Other Methods / 其他方法](#OtherBlackboxMethods)
* 2. [🕵️ White-box Methods / 白盒方法](#WhiteboxMethods)
	* 2.1. [🛡️ Internal Feature Representation Comparison / 内部特征表示对比](#InternalFeatureComparison)
	* 2.2. [🔍 Other Methods / 其他方法](#OtherWhiteboxMethods)
* 3. [🎭 Common Attack Methods / 常见攻击方法介绍](#CommonAttackMethods)

## 1. 🔍 Black-box Methods / 黑盒方法 {#BlackboxMethods}

### 1.1 🔤 Text Feature Analysis / 基于文本特征的分析方法 {#TextFeatureAnalysis}

### 1.2 📝 Secret Q&A Injection / 秘密问答植入方案 {#SecretQAInjection}

### 1.3 🧠 Other Methods / 其他方法 {#OtherBlackboxMethods}

## 2. 🕵️ White-box Methods / 白盒方法 {#WhiteboxMethods}

### 2.1 🛡️ Internal Feature Representation Comparison / 内部特征表示对比 {#InternalFeatureComparison}

### 2.2 🔍 Other Methods / 其他方法 {#OtherWhiteboxMethods}

## 3. 🎭 Common Attack Methods / 常见攻击方法介绍 {#CommonAttackMethods}


## 🎯 <a name='LLMFingerprint'></a>LLM Fingerprint
<div align="center">

| 📄 Paper Title | 📅 Date & Publication | 💡 TL;DR | 🔗 Links |
|----------------|----------------------|-----------|----------|
| Detecting Stylistic Fingerprints of Large Language Models | 📅 **2025/3/3** |This paper proposes a unanimous-vote ensemble of classifiers to detect the specific LLM family (e.g., GPT, Claude) that generated a text, achieving extremely high precision by only making a prediction when all classifiers agree.| [📄 arXiv](http://arxiv.org/abs/2503.01659) |
| LLMs Have Rhythm: Fingerprinting Large Language Models Using Inter-Token Times and Network Traffic Analysis | 🏆 **IEEE open j. Commun. Soc 2025** |LLMs generate text with a unique 'rhythm' (Inter-Token Times), which can be detected in network traffic to identify the specific model being used, even when the traffic is encrypted.| [📄 arXiv](http://arxiv.org/abs/2502.20589) |
| MergePrint: Merge-Resistant Fingerprints for Robust Black-box Ownership Verification of Large Language Models | 📅 **2025/2/20** |The paper proposes MERGEPRINT, a novel fingerprinting method that embeds robust fingerprints into LLMs by optimizing against a simulated merged model, ensuring ownership can be verified even after the model is merged with others.| [📄 OpenReview](https://openreview.net/forum?id=JVBR1ud4lL) |
| Scalable Fingerprinting of Large Language Models | 🏆 **ICLR  Workshop 2025** |The paper proposes "Perinucleus sampling," a novel method to embed two orders of magnitude more fingerprints into a Large Language Model without degrading its utility, which also enhances persistence against fine-tuning and resilience to collusion attacks.| [📄 OpenReview](https://openreview.net/forum?id=ImrmzMDq5z) · [💻 Code](https://github.com/tatsu-lab/stanford_alpaca?utm_source=catalyzex.com) |
| LLMmap: Fingerprinting For Large Language Models | 📅 **2025/2/10** |LLMmap actively queries an LLM-powered application with a few specially-crafted prompts to accurately identify the specific underlying LLM version, even when it's hidden behind unknown configurations, randomness, or complex frameworks like RAG.| [📄 arXiv](http://arxiv.org/abs/2407.15847) · [💻 Code](https://github.com/pasquini-dario/LLMmap) |
| Invisible Traces: Using Hybrid Fingerprinting to identify underlying LLMs in GenAI Apps | 📅 **2025/2/7** |This paper introduces a hybrid fingerprinting framework that combines static (active probing) and dynamic (passive observation) techniques to accurately identify the underlying LLMs in GenAI apps, outperforming individual methods in complex scenarios.| [📄 OpenReview](https://openreview.net/forum?id=GYykSL4GG0) |
| FDLLM: A Dedicated Detector for Black-Box LLMs Fingerprinting | 📅 **2025/1/27** | A method that fine-tunes a foundation model using LoRA to effectively identify the source LLM of a given text, and supports this with a new large-scale bilingual dataset (FD-Dataset).| [📄 arXiv](https://arxiv.org/abs/2501.16029) |
| HuRef: HUman-REadable Fingerprint for Large Language Models | 🏆 **NIPS 2024** |HuRef creates a human-readable image fingerprint for LLMs by leveraging the stable direction of model parameters, made robust through mathematically derived invariant terms and secured by Zero-Knowledge Proofs, to identify a model's origin without exposing its weights.| [📄 arXiv](http://arxiv.org/abs/2312.04828) · [💻 Code](https://github.com/lumia-group/huref) |
| I'm Spartacus, No, I'm Spartacus: Measuring and Understanding LLM Identity Confusion | 📅 **2024/11/16** | This paper systematically investigates 'identity confusion' in LLMs, finding it's a prevalent issue (affecting ~26% of models) caused by hallucination rather than plagiarism, which significantly erodes user trust.| [📄 arXiv](http://arxiv.org/abs/2411.10683) |
| Have You Merged My Model? On The Robustness of Large Language Model IP Protection Methods Against Model Merging | 🏆 **ACM CCS Workshop 2024** |The paper investigates the robustness of LLM IP protection methods against model merging attacks, finding that instructional fingerprinting techniques are robust, while quantization-based watermarking methods are not.| [📄 arXiv](http://arxiv.org/abs/2404.05188) · [💻 Code](https://github.com/thuccslab/mergeguard) |
| REEF: Representation Encoding Fingerprints for Large Language Models |🏆 **ICLR 2025 oral** |REEF proposes a training-free fingerprinting method that identifies LLM lineage by measuring the Centered Kernel Alignment (CKA) similarity of their internal representations, which is robust to common model modifications like fine-tuning, pruning, and merging.| [📄 arXiv](http://arxiv.org/abs/2410.14273) · [💻 Code](https://github.com/AI45Lab/REEF) |
| UTF:Undertrained Tokens as Fingerprints A Novel Approach to LLM Identification | 📅 **2024/10/16** | Introduces an efficient, black-box method to fingerprint LLMs by fine-tuning them to associate specific, rarely used "under-trained tokens" as unique input-output pairs, which minimally impacts performance and is robust to further training.| [📄 arXiv](http://arxiv.org/abs/2410.12318) |
| Large Language Models as Carriers of Hidden Messages | 📅 **2024/9/24** |Introduces an attack (UTF) to extract hidden messages from LLMs without knowing the trigger, and a corresponding defense (UTFC) to make these messages robustly secure by manipulating token generation probabilities| [📄 arXiv](http://arxiv.org/abs/2406.02481) · [💻 Code](https://github.com/kubaaa2111/zurek-stegano) |
| FP-VEC: Fingerprinting Large Language Models via Efficient Vector Addition | 📅 **2024/9/13** |FP-VEC creates a universal "fingerprint vector" that can be added to any similar LLM to apply a unique ownership signature, avoiding repeated, expensive fine-tuning.| [📄 arXiv](http://arxiv.org/abs/2409.08846) · [💻 Code](https://github.com/fingerprintvector/FP-VEC) · [🌐 Project](https://fingerprintvector.github.io) |
| ProFLingo: A Fingerprinting-based Intellectual Property Protection Scheme for Large Language Models | 🏆 **CNS 2024**| ProFLingo protects LLM IP by generating unique queries that elicit specific, targeted responses only from the original model and its derivatives, acting as a black-box fingerprint.
| [📄 arXiv](http://arxiv.org/abs/2405.02466) · [💻 Code](https://github.com/hengvt/proflingo) |
| Hide and Seek: Fingerprinting Large Language Models with Evolutionary Learning | 📅 **2024/8/6** | The paper proposes a "Hide and Seek" algorithm where one LLM (the "Auditor") learns to generate discriminative prompts to make different LLM families produce unique responses, while another LLM (the "Detective") identifies them, effectively "fingerprinting" the models in a black-box setting.| [📄 arXiv](http://arxiv.org/abs/2408.02871) · [💻 Code](https://github.com/MorpheusAIs/HideNSeek?utm_source=catalyzex.com) |
| Hey, That's My Model! Introducing Chain & Hash, An LLM Fingerprinting Technique | 📅 **2024/7/17** | Introduces "Chain & Hash," a novel LLM fingerprinting technique that cryptographically binds questions to answers, creating an unforgeable proof of ownership that is robust against adversarial modifications like meta-prompts and fine-tuning.| [📄 arXiv](http://arxiv.org/abs/2407.10887) |
| A Fingerprint for Large Language Models | 📅 **2024/7/1** | The logits output of any LLM is confined to a unique, high-dimensional vector subspace defined by its final linear layer, which can be used as a robust, black-box fingerprint for ownership verification.| [📄 arXiv](http://arxiv.org/abs/2407.01235) |
| Leveraging Fuzzy Fingerprints from Large Language Models for Authorship Attribution | 📅 **FUZZ-IEEE 2024** | The paper creates a compact, unique "Fuzzy Fingerprint" for each author by identifying their most characteristic neural activation patterns within a Large Language Model, achieving state-of-the-art authorship attribution with a much more efficient and interpretable classification mechanism.| [📄 IEEE](https://ieeexplore.ieee.org/document/10612177/) |
| TRAP: Targeted Random Adversarial Prompt Honeypot for Black-Box Identification | 🏆 **ACL 2024 Findings** | TRAP repurposes adversarial suffixes to get a pre-defined answer from a target LLM, while other models give random answers, effectively fingerprinting the model. | [📄 arXiv](http://arxiv.org/abs/2402.12991) · [💻 Code](https://github.com/parameterlab/trap) |
| Your Large Language Models Are Leaving Fingerprints | 🏆 **COLING 2025 workshop** |LLMs exhibit unique and persistent 'fingerprints' in their generated text, allowing simple classifiers based on n-gram features to effectively detect and attribute AI-generated content, much like identifying an author's style. | [📄 arXiv](http://arxiv.org/abs/2405.14057) |
| ManiFPT: Defining and Analyzing Fingerprints of Generative Models | 🏆 **CVPR 2024** | Defines a generative model's 'fingerprint' as the deviation of its generated samples from the manifold of real data, and uses this deviation as a feature for model attribution.| [📄 arXiv](http://arxiv.org/abs/2402.10401) |
| Instructional Fingerprinting of Large Language Models | 🏆 **NAACL 2024** | A method to embed a secret, persistent "fingerprint" into a Large Language Model by using a small set of instruction-formatted examples, which allows the model's owner to prove their ownership even after the model has been fine-tuned by others.| [📄 ACL](https://aclanthology.org/2024.naacl-long.180) · [💻 Code](https://github.com/cnut1648/Model-Fingerprint) |
| Fingerprinting Fine-tuned Language Models in the Wild | 🏆 **ACL Findings 2021** |Fine-tuning a classifier on synthetic text is the most effective way to fingerprint the specific fine-tuned language model that generated it. | [📄 ACL](https://aclanthology.org/2021.findings-acl.409)<br>[💻 Code](https://github.com/LCS2-IIITD/ACL-FFLM) |
<!-- | LMFingerprints : Visual Explanations of Language Model Embedding Spaces through Layerwise Contextualization Scores | 🏆 **CGF 2022**| LMFingerprints introduces a scoring and visualization framework to explain what linguistic properties are captured in each layer of a language model by measuring and visualizing the degree and type of word embedding contextualization.| [📄 Wiley](https://onlinelibrary.wiley.com/doi/10.1111/cgf.14541) | -->
<!-- | Learnable Fingerprints for Large Language Models | 📅 **Master's Thesis** | | [📄 Thesis](https://studenttheses.uu.nl/bitstream/handle/20.500.12932/48360/Frenk%20Dragar%20MSc%20Thesis%20-%20Learnable%20Fingerprints%20for%20Large%20Language%20Models.pdf?sequence=1) | -->

</div>

---

## 🔗 <a name='related-repositories'></a>Related Repositories

* ⭐ [hzy312/Awesome-LLM-Watermark](https://github.com/hzy312/Awesome-LLM-Watermark)
* ⭐ [plll4zzx/Awesome-LLM-Watermark](https://github.com/plll4zzx/Awesome-LLM-Watermark)
* ⭐ [zhaojunGUO/Awesome-LLM-Watermark](https://github.com/zhaojunGUO/Awesome-LLM-Watermark)

</div>

---

## 🙏 <a name='acknowledgements'></a>Acknowledgements

<div align="center">

> 📝 **Note**: 我们将持续更新这个库，有好的文章请直接提issues，我们会及时更新

</div>

---

<div align="center">

**⭐ If you find this repository helpful, please consider giving it a star! ⭐**

</div>