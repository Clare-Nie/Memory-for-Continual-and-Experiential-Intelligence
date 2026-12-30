<p align="center">
  <a href="https://clare-nie.github.io/Memory-for-Continual-and-Experiential-Intelligence/">
    <img src="./assets/logo.svg" alt="Memory for Continual and Experiential Intelligence" width="960">
  </a>
</p>

<p align="center">
  <a href="https://clare-nie.github.io/Memory-for-Continual-and-Experiential-Intelligence/"><img src="https://img.shields.io/badge/Project%20Page-Live-1E3A8A?style=flat-square" alt="Project Page"></a>
  <img src="https://img.shields.io/badge/Research%20Modules-10%20Pillars-9A3412?style=flat-square" alt="10 Research Modules">
  <img src="https://img.shields.io/badge/Coverage-2022–2026-4338CA?style=flat-square" alt="Coverage 2022-2026">
</p>

> A curated paper list and frontier index for **Memory for Continual and Experiential Intelligence** — organizing how intelligent systems compress historical context and experience for faster, better execution of future tasks.

---

## 📖 Overview

> **The essence of memory is the compression of historical context and experience for faster, better execution of future tasks.**
> 
> A comprehensive agentic memory system typically encompasses four core stages:
> - **Construction**: Designing, initializing, and maintaining memory systems across various forms (Token-level, Parametric, Latent) and functional categories (Factual, Experiential, Working memory);
> - **Consolidation**: Distilling short-term interactions and transient experiences through reflection, multi-modal abstraction, and structured long-term internalization (e.g., TTT or weight consolidation);
> - **Utilization**: Accurately retrieving and activating relevant memories, decoding and transforming them into interpretable, executable contexts and representations to empower task execution;
> - **Updating**: Performing CRUD lifecycle maintenance, including conflict resolution, temporal validity verification, selective forgetting, and skill self-evolution.

<p align="center">
  <img src="./assets/memory_lifecycle.svg" alt="The 4-Stage Memory Lifecycle: Construction, Consolidation, Utilization, Updating" width="960">
</p>

---

## 📑 Table of Contents

### 🏛️ Part I: General Memory Systems (通用记忆)
- [System Architectures](#system-architectures)
- [Parametric & Native Memory](#parametric-native-memory)
- [Personalized Memory](#personalized-memory)
- [Multimodal & Streaming](#multimodal-streaming)
- [Retrieval & Latent RAG](#retrieval-latent-rag)

### 🚀 Part II: Other Domains (其他领域：持续学习、世界模型、VLA)
- [Continual Learning](#continual-learning)
- [World Models & Simulation](#world-models-simulation)
- [Embodied VLA & Robotics](#embodied-vla-robotics)

### 📊 Part III: Surveys, Benchmarks & Evaluation (综述与评测基准)
- [Surveys & Foundations](#surveys-foundations)
- [Benchmarks & Evaluation](#benchmarks-evaluation)

<br>

---

# 🏛️ Part I: General Memory Systems

---

## 🧱 System Architectures

> Core structural paradigms for storing, organizing, separating, and serving long-term memory across agent operating systems, separable KV/lookup architectures, and production infrastructure.

### Agentic & Hierarchical Memory Systems

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.12 | [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents (MemoraX W1)](https://arxiv.org/abs/2612.37536) | MemoraX AI | arXiv | [memorax-ai](https://github.com/memorax-ai) |
| 2026.12 | [E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](https://arxiv.org/abs/2612.05645) | HKUST / PolyU | arXiv | - |
| 2026.11 | [MIRIX-2.0: Multi-Agent Memory System](https://arxiv.org/abs/2611.12068) | MIRIX AI | arXiv | [Mirix-AI/MIRIX](https://github.com/Mirix-AI/MIRIX) <br> ![GitHub stars](https://badgen.net/github/stars/Mirix-AI/MIRIX?icon=github) |
| 2026.11 | [Can LLM Agents Organize Their Own Memory? (SoMem)](https://arxiv.org/abs/2611.11929) | CityU HK / Tencent Jarvis Lab | arXiv | [Qi202/SoMem](https://github.com/Qi202/SoMem) <br> ![GitHub stars](https://badgen.net/github/stars/Qi202/SoMem?icon=github) |
| 2026.09 | [Just-In-Time Agent Memory with Runtime Agentic Research (GAM)](https://arxiv.org/abs/2609.34385) | BAAI / Peking University / PolyU | arXiv | [VectorSpaceLab/general-agentic-memory](https://github.com/VectorSpaceLab/general-agentic-memory) <br> ![GitHub stars](https://badgen.net/github/stars/VectorSpaceLab/general-agentic-memory?icon=github) |
| 2026.07 | [Remember When It Matters: Proactive Memory Agent for Long-Horizon Agents (SETA)](https://arxiv.org/abs/2607.08716) | Meta AI | arXiv | [yifannnwu/proactive-memory-agent](https://github.com/yifannnwu/proactive-memory-agent) <br> ![GitHub stars](https://badgen.net/github/stars/yifannnwu/proactive-memory-agent?icon=github) |
| 2026.05 | [Belief Memory: Agent Memory Under Partial Observability](https://arxiv.org/abs/2605.05583) | MBZUAI / RIKEN AIP / UT Austin / Wuhan University | arXiv | - |
| 2026.05 | [MemFlow: Intent-Driven Memory Orchestration for Small Language Model Agents](https://arxiv.org/abs/2605.03312) | New Jersey Institute of Technology | arXiv | - |
| 2026.04 | [Memory Intelligence Agent (MIA)](https://arxiv.org/abs/2604.04503) | ECNU / Shanghai Innovation Institute / HIT / Xiamen / Shanghai AI Lab | arXiv | [ECNU-SII/MIA](https://github.com/ECNU-SII/MIA) <br> ![GitHub stars](https://badgen.net/github/stars/ECNU-SII/MIA?icon=github) |
| 2026.04 | [HeLa-Mem: Hebbian Learning and Associative Memory for LLM Agents](https://arxiv.org/abs/2604.16839) | HKUST | arXiv | [ReinerBRO/HeLa-Mem](https://github.com/ReinerBRO/HeLa-Mem) <br> ![GitHub stars](https://badgen.net/github/stars/ReinerBRO/HeLa-Mem?icon=github) |
| 2026.01 | [EverMemOS: A Self-Organizing Memory Operating System for Structured Long-Horizon Reasoning](https://arxiv.org/abs/2601.02163) | EverMind AI | arXiv | [EverMind-AI/EverMemOS](https://github.com/EverMind-AI/EverMemOS) <br> ![GitHub stars](https://badgen.net/github/stars/EverMind-AI/EverMemOS?icon=github) |
| 2026.01 | [SimpleMem: Efficient Lifelong Memory for LLM Agents](https://arxiv.org/abs/2601.02553) | AIMing Lab | arXiv | [aiming-lab/SimpleMem](https://github.com/aiming-lab/SimpleMem) <br> ![GitHub stars](https://badgen.net/github/stars/aiming-lab/SimpleMem?icon=github) |
| 2025.12 | [Hindsight is 20/20: Building Agent Memory that Retains, Recalls, and Reflects](https://arxiv.org/abs/2512.12818) | Vectorize.io / Virginia Tech | arXiv | [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) <br> ![GitHub stars](https://badgen.net/github/stars/vectorize-io/hindsight?icon=github) |
| 2025.10 | [LightMem: Lightweight and Efficient Memory-Augmented Generation](https://arxiv.org/abs/2510.18866) | ZJUNLP | ICLR 2026 | [zjunlp/LightMem](https://github.com/zjunlp/LightMem) <br> ![GitHub stars](https://badgen.net/github/stars/zjunlp/LightMem?icon=github) |
| 2025.06 | [Memory OS of AI Agent](https://arxiv.org/abs/2506.06326) | MemoryOS Team | EMNLP 2025 | - |
| 2025.04 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) | Mem0 | arXiv | [mem0ai/mem0](https://github.com/mem0ai/mem0) <br> ![GitHub stars](https://badgen.net/github/stars/mem0ai/mem0?icon=github) |
| 2025.02 | [A-Mem: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110) | Rutgers University | arXiv | [agiresearch/A-mem](https://github.com/agiresearch/A-mem) <br> ![GitHub stars](https://badgen.net/github/stars/agiresearch/A-mem?icon=github) |
| 2023.11 | [Think-in-Memory: Recalling and Post-thinking Enable LLMs with Long-Term Memory](https://arxiv.org/abs/2311.08719) | Alibaba Group | arXiv | - |
| 2023.10 | [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) | UC Berkeley | arXiv | [letta-ai/letta](https://github.com/letta-ai/letta) <br> ![GitHub stars](https://badgen.net/github/stars/letta-ai/letta?icon=github) |
### Separable Memory & Sparse Context Infrastructure

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.11 | [State Space Attention: Learning Context-Dependent Memory Retention (SSA)](https://arxiv.org/abs/2611.33625) | Harvard University | arXiv | [Ege-Cakar/State-Space-Attention](https://github.com/Ege-Cakar/State-Space-Attention) <br> ![GitHub stars](https://badgen.net/github/stars/Ege-Cakar/State-Space-Attention?icon=github) |
| 2026.11 | [HeadMem: Turning an LLM's Retrieval Heads into a Compact Memory for Later Question](https://arxiv.org/abs/2611.41395) | CUHK / BUPT | arXiv | - |
| 2026.09 | [Memory Attention](https://arxiv.org/abs/2609.28399) | Separable Memory Research | arXiv | - |
| 2026.09 | [HySparse2: Hybrid Sparse Attention in MiMo-V3](https://arxiv.org/abs/2609.26368) | Xiaomi MiMo | arXiv | - |
| 2026.09 | DeepSeek-V4.1-Flash (Pure CSA2, CED, 196B Engram & SWA Bounded Replay) | DeepSeek-AI | Technical Report | - |
| 2026.08 | [Qwen3.8-Flash-Next (QSA & Decoupled N-gram Embedding)](https://arxiv.org/abs/2608.30320) | Qwen Team | arXiv | - |
| 2026.07 | [DSpark: Speculative Decoding for Long-Context Serving](https://arxiv.org/abs/2607.05147) | DeepSeek-AI | arXiv | - |
| 2026.06 | [DeepSeek-V4: CSA2 Sparse Attention](https://arxiv.org/abs/2606.19348) | DeepSeek-AI | arXiv | - |
| 2026.06 | [MiniMax Sparse Attention (MSA)](https://arxiv.org/abs/2606.13392) | MiniMax | arXiv | [MiniMax-AI/MSA](https://github.com/MiniMax-AI/MSA) <br> ![GitHub stars](https://badgen.net/github/stars/MiniMax-AI/MSA?icon=github) |
| 2026.06 | [FlashMemory-DeepSeek-V4: Lightning Index Ultra-Long Context via Lookahead Sparse Attention](https://arxiv.org/abs/2606.09079) | Tencent / HKUST(GZ) / Tsinghua University | arXiv | [libertywing/FlashMemory-Deepseek-V4](https://github.com/libertywing/FlashMemory-Deepseek-V4) <br> ![GitHub stars](https://badgen.net/github/stars/libertywing/FlashMemory-Deepseek-V4?icon=github) |
| 2026.03 | [HiSA: Hierarchical Sparse Indexing for Long-Context Attention](https://arxiv.org/abs/2603.28458) | Peking University / Xiaohongshu | COLM 2026 | - |
| 2026.03 | [MSA: Memory Sparse Attention for Efficient End-to-End Memory Model Scaling to 100M Tokens](https://arxiv.org/abs/2603.23516) | EverMind AI | arXiv | [EverMind-AI/MSA](https://github.com/EverMind-AI/MSA) <br> ![GitHub stars](https://badgen.net/github/stars/EverMind-AI/MSA?icon=github) |
| 2026.01 | [Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models (Engram)](https://arxiv.org/abs/2601.07372) | Peking University / DeepSeek-AI | ACL 2026 | [deepseek-ai/Engram](https://github.com/deepseek-ai/Engram) <br> ![GitHub stars](https://badgen.net/github/stars/deepseek-ai/Engram?icon=github) |
| 2025.12 | [mHC: Manifold-Constrained Hyper-Connections](https://arxiv.org/abs/2512.24880) | DeepSeek-AI | arXiv | - |
| 2025.12 | [DeepSeek Sparse Attention (DSA)](https://arxiv.org/abs/2512.02556) | DeepSeek-AI | arXiv | - |
| 2025.10 | [Kimi Linear: Kimi Delta Attention (KDA) for Linear Context Compression](https://arxiv.org/abs/2510.26692) | Moonshot AI | arXiv | - |
| 2024.05 | [You Only Cache Once: Decoder-Decoder Architectures for Language Models (YOCO)](https://arxiv.org/abs/2405.05254) | Microsoft Research | NeurIPS 2024 | - |
### Production Context Infrastructure & Coding Agents

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.11 | [MemoraX: Unified Long-Horizon Memory & Coding Memory (#1 All 3 Tracks, AML Cycle 2)](https://www.memoraxai.com/) | MemoraX AI | Product / Open Source | [memorax-ai/memorax-code](https://github.com/memorax-ai/memorax-code) <br> ![GitHub stars](https://badgen.net/github/stars/memorax-ai/memorax-code?icon=github) |
| 2026.11 | [AIDBS-Groundata: Enterprise Agentic Textual & Coding Memory (#2 Textual, AML Cycle 2)](https://aidbs.console.aliyun.com/) | Alibaba Cloud DMS | Product System | - |
| 2026.11 | [Resurface: Long-Context Conversation Memory (#1 Open-Source Textual, AML Cycle 2)](https://github.com/lilysttail/Resurface) | AML Cycle 2 #1 | Open Source | [lilysttail/Resurface](https://github.com/lilysttail/Resurface) <br> ![GitHub stars](https://badgen.net/github/stars/lilysttail/Resurface?icon=github) |
| 2026.11 | [InsightMem: Hybrid Coding Agent Memory (#1 Open-Source Coding, AML Cycle 2)](https://github.com/Kline-song/InsightMem) | AML Cycle 2 #1 | Open Source | [Kline-song/InsightMem](https://github.com/Kline-song/InsightMem) <br> ![GitHub stars](https://badgen.net/github/stars/Kline-song/InsightMem?icon=github) |
| 2026.11 | [The Components of Agent Memory (Anthropic: Sleep-Time Dreaming & Hierarchical Notes)](https://www.anthropic.com/research/components-of-agent-memory) | Anthropic | Research Blog | - |
| 2026.10 | [Claude Duet: Proactive Cloud Agent & Unified Editable Memory](https://claude.com/resources/articles/claude-duet) | Anthropic | Product System | - |
| 2026.09 | [OpenAI Dots (Always-On Cloud Agents powered by GPT-6 Astra)](https://openai.com/index/introducing-dots/) | OpenAI | Product System | - |
| 2026.09 | [Meta Muse (Secure VM, Active Focus & Active Memory)](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) | Meta | Product System | - |
| 2026.07 | [Trail-Code: Shared Codebase & Team Decision Memory for Coding Agents](https://trailhq.com/trail-code) | TrailHQ | Open Source | [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) <br> ![GitHub stars](https://badgen.net/github/stars/trailhq/Trail-Code?icon=github) |
| 2026.07 | [Instinct AI (No-Interface Proactive Personal Agent over Messaging)](https://instinct.com/) | Spear Street Technology | Product System | - |
| 2026.06 | ChatGPT Memory Synthesis System (Dreaming V3) | OpenAI | Product System | - |
| 2026.02 | Claude Code Persistent Auto-Memory & Cowork Scheduled Tasks | Anthropic | Product System | - |
| 2026.02 | [Letta Code: Stateful Coding Agents with MemFS & Sleep-Time Dreaming](https://github.com/letta-ai/letta-code) | Letta | Open Source | [letta-ai/letta-code](https://github.com/letta-ai/letta-code) <br> ![GitHub stars](https://badgen.net/github/stars/letta-ai/letta-code?icon=github) |
| 2026.01 | Google Gemini Personal Intelligence & Cross-App Memory | Google | Product System | - |
| 2026.01 | OpenAI Codex Two-Tier Codebase & Selection-Diff Memory | OpenAI | Product System | - |
| 2026.01 | [OpenViking: The Context Database for AI Agents (Hierarchical L0/L1/L2 Filesystem)](https://github.com/volcengine/OpenViking) | ByteDance Volcengine | Open Source | [volcengine/OpenViking](https://github.com/volcengine/OpenViking) <br> ![GitHub stars](https://badgen.net/github/stars/volcengine/OpenViking?icon=github) |
| 2026.01 | [EverOS: Portable Local-First, Markdown-Native & Self-Evolving Memory Layer](https://evermind.ai/everos) | EverMind AI | Open Source | [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) <br> ![GitHub stars](https://badgen.net/github/stars/EverMind-AI/EverOS?icon=github) |
| 2025.11 | OpenClaw Markdown-first Hybrid Retrieval & Heartbeat Active Memory | OpenClaw | Open Source | - |
| 2025.09 | ChatGPT Pulse Proactive Asynchronous Morning Briefs | OpenAI | Product System | - |
| 2025.07 | [memU: Cross-Agent Personal Memory Infrastructure](https://memu.pro) | NevaMind AI | Open Source | [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) <br> ![GitHub stars](https://badgen.net/github/stars/NevaMind-AI/memU?icon=github) |
| 2025.01 | Cognee, Zep (Graphiti), Graphlit & Supermemory Multimodal Context Platforms | Industry Ecosystem | Production Infra | - |
<br>

---

## 🧬 Parametric & Native Memory

> Internalizing long-term experience directly into model weights, test-time optimizers, expressive hidden states, and scalable native memory banks.

### Test-Time Memory & Expressive States

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.10 | [MemT-1.0: Towards Memory-Native Evolution](https://arxiv.org/abs/2610.26825) | MemTensor / NVIDIA | arXiv | [MemTensor/MemT-1.0](https://github.com/MemTensor/MemT-1.0) <br> ![GitHub stars](https://badgen.net/github/stars/MemTensor/MemT-1.0?icon=github) |
| 2026.08 | [LiveMem: Maintaining Memory State Continuity in Long-Running LLM Inference](https://arxiv.org/abs/2608.02515) | NatureSelect.AI / SUSTech / Xidian University | arXiv | [cafeii/LiveMem](https://github.com/cafeii/LiveMem) <br> ![GitHub stars](https://badgen.net/github/stars/cafeii/LiveMem?icon=github) |
| 2026.07 | [Metis: Memory Foundation Model](https://arxiv.org/abs/2607.26760) | Foundation Model Research | arXiv | - |
| 2026.05 | [δ-mem: Efficient Online Memory for Large Language Models](https://arxiv.org/abs/2605.12357) | SUTD / DeCLaRe Lab | arXiv | [declare-lab/delta-Mem](https://github.com/declare-lab/delta-Mem) <br> ![GitHub stars](https://badgen.net/github/stars/declare-lab/delta-Mem?icon=github) |
| 2026.05 | Mela: Test-Time Memory Consolidation based on Transformation Hypothesis | Test-Time Memory Research | arXiv | - |
| 2026.05 | Mem-W: Latent Memory-Native GUI Agents | Agentic GUI Research | arXiv | - |
| 2026.02 | Memory Caching: RNNs with Growing Memory | Google Research | arXiv | - |
| 2026.02 | LycheeMemory: Dynamic Long Context Reasoning over Compressed Memory via End-to-End RL | RL & Long-Context Research | arXiv | - |
| 2025.12 | [End-to-End Test-Time Training for Long Context (TTT-E2E)](https://arxiv.org/abs/2512.23675) | NVIDIA / Stanford / UCSD / Astera | arXiv | - |
| 2025.12 | [Nested Learning: The Illusion of Deep Learning Architectures](https://arxiv.org/abs/2512.24695) | Google Research | NeurIPS 2025 | - |
| 2025.05 | [ATLAS: Learning to Optimally Memorize the Context at Test Time](https://arxiv.org/abs/2505.23735) | Google Research | ICML 2026 | - |
| 2025.05 | Test-Time Regression: A Unifying Framework for Designing Sequence Models with Associative Memory | Sequence Modeling Research | arXiv | - |
| 2025.05 | Test-Time Training Done Right | Test-Time Training Research | arXiv | - |
| 2025.04 | [Sleep-time Compute: Beyond Inference Scaling at Test-time](https://arxiv.org/abs/2504.13171) | UC Berkeley / Letta | arXiv | [letta-ai/sleep-time-compute](https://github.com/letta-ai/sleep-time-compute) <br> ![GitHub stars](https://badgen.net/github/stars/letta-ai/sleep-time-compute?icon=github) |
| 2025.01 | [Titans: Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663) | Google Research | NeurIPS 2025 | - |
| 2024.07 | [Learning to (Learn at Test Time): RNNs with Expressive Hidden States (TTT)](https://arxiv.org/abs/2407.04620) | Stanford / UCSD / UC Berkeley / Meta | ICML 2025 | - |
| 2024.06 | Parallelizing Linear Transformers with the Delta Rule over Sequence Length (DeltaNet) | Linear Attention Research | NeurIPS 2024 | - |
### Scalable Native & Parametric Memory

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.11 | [**MemOnce**: A Scalable Native Memory Architecture for Large Language Models](https://clare-nie.github.io/MemOnce) | Nanjing University | Preprint | [**Clare-Nie/MemOnce**](https://clare-nie.github.io/MemOnce) |
| 2026.10 | [Memorilla: Latent Semantic Memory for LLMs](https://arxiv.org/abs/2610.21375) | Stanford University (SNAP) | arXiv | [snap-stanford/memorilla](https://github.com/snap-stanford/memorilla) <br> ![GitHub stars](https://badgen.net/github/stars/snap-stanford/memorilla?icon=github) |
| 2026.05 | MEMO: Memory as a Model | Parametric Memory Research | arXiv | - |
| 2026.05 | Mem-π: Adaptive Memory through Learning When and What to Generate | Generative Memory Policy | arXiv | - |
| 2026.02 | [Doc-to-LoRA: Learning to Instantly Internalize Contexts](https://arxiv.org/abs/2602.15902) | Sakana AI | arXiv | [SakanaAI/doc-to-lora](https://github.com/SakanaAI/doc-to-lora) <br> ![GitHub stars](https://badgen.net/github/stars/SakanaAI/doc-to-lora?icon=github) |
| 2026.02 | [Locas: Your Models are Principled Initializers of Locally-Supported Parametric Memories](https://arxiv.org/abs/2602.05085) | Tencent | arXiv | - |
| 2026.01 | [FlashMem: Distilling Intrinsic Latent Memory via Computation Reuse](https://arxiv.org/abs/2601.05505) | Beihang University | arXiv | - |
| 2025.10 | [Continual Learning via Sparse Memory Finetuning](https://arxiv.org/abs/2510.15103) | Meta FAIR | arXiv | - |
| 2025.09 | [MemGen: Weaving Generative Latent Memory for Self-Evolving Agents](https://arxiv.org/abs/2509.24704) | National University of Singapore | ICLR 2026 | [KANABOON1/MemGen](https://github.com/KANABOON1/MemGen) <br> ![GitHub stars](https://badgen.net/github/stars/KANABOON1/MemGen?icon=github) |
| 2025.03 | [AI-native Memory 2.0: Second Me](https://arxiv.org/abs/2503.08102) | Mindverse AI | arXiv | [Mindverse/Second-Me](https://github.com/Mindverse/Second-Me) <br> ![GitHub stars](https://badgen.net/github/stars/Mindverse/Second-Me?icon=github) |
| 2025.02 | [M+: Extending MemoryLLM with Scalable Long-Term Memory](https://arxiv.org/abs/2502.00592) | UC San Diego / MIT-IBM Watson AI Lab / IBM Research / Amazon | ICML 2025 | [wangyu-ustc/MemoryLLM](https://github.com/wangyu-ustc/MemoryLLM) <br> ![GitHub stars](https://badgen.net/github/stars/wangyu-ustc/MemoryLLM?icon=github) |
| 2024.06 | [AI-native Memory: A Pathway from LLMs Towards AGI](https://arxiv.org/abs/2406.18312) | Mindverse AI | arXiv | - |
| 2024.02 | [MEMORYLLM: Towards Self-Updatable Large Language Models](https://arxiv.org/abs/2402.04624) | UC San Diego / Amazon / UCLA | ICML 2024 | [wangyu-ustc/MemoryLLM](https://github.com/wangyu-ustc/MemoryLLM) <br> ![GitHub stars](https://badgen.net/github/stars/wangyu-ustc/MemoryLLM?icon=github) |
| 2023.04 | [Scaling Transformer to 1M tokens and beyond with RMT](https://arxiv.org/abs/2304.11062) | MIPT / AIRI / London Institute for Mathematical Sciences | AAAI 2024 | [booydar/recurrent-memory-transformer](https://github.com/booydar/recurrent-memory-transformer) <br> ![GitHub stars](https://badgen.net/github/stars/booydar/recurrent-memory-transformer?icon=github) |
### Latent Memory for Multi-Agent Systems

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.05 | ElasticMem: Latent Memory as a Learnable Resource for LLM Agents | Agent Memory Research | arXiv | - |
| 2026.05 | Dynamic Mixture of Latent Memories for Self-Evolving Agents (MoLEM) | Self-Evolving Agents | arXiv | - |
| 2026.02 | LatentMem: Customizing Latent Memory for Multi-Agent Systems | Multi-Agent Systems | arXiv | - |
| 2026.01 | Dual Latent Memory for Visual Multi-agent System (L2-VMAS) | Visual Multi-Agent Research | arXiv | - |
<br>

---

## 👤 Personalized Memory

> Adapting to individual users over long horizons: visual concept memory, personal photo/egocentric assistants, core memory trees, and preference alignment.

### Personalized Visual & User-Centric Memory

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.10 | [ProMemAgent: Long-Horizon Proactive Assistance with Context-Aware Prospective Memory from Sensory Perceptions](https://arxiv.org/abs/2610.27400) | Columbia University | arXiv | - |
| 2026.06 | [Personal AI Agent for Camera Roll VQA](https://arxiv.org/abs/2606.05275) | UW-Madison / Korea University / Adobe Research | arXiv | [Project Page](https://thaoshibe.github.io/camroll) |
| 2026.05 | [Personal Visual Memory from Explicit and Implicit Evidence](https://arxiv.org/abs/2605.28806) | Johns Hopkins / UW-Madison / Adobe Research | arXiv | [viettmab/VisualMem](https://github.com/viettmab/VisualMem) <br> ![GitHub stars](https://badgen.net/github/stars/viettmab/VisualMem?icon=github) |
| 2026.04 | [EgoSelf: From Memory to Personalized Egocentric Assistant](https://arxiv.org/abs/2604.19564) | Peking University / Hong Kong Polytechnic University | arXiv | [Project Page](https://abie-e.github.io/egoself_project/) |
| 2026.03 | [**PersonaVLM**: Long-Term Personalized Multimodal LLMs](https://github.com/MiG-NJU/PersonaVLM) | Nanjing University | CVPR 2026 Highlight | [**MiG-NJU/PersonaVLM**](https://github.com/MiG-NJU/PersonaVLM) <br> ![GitHub stars](https://badgen.net/github/stars/MiG-NJU/PersonaVLM?icon=github) |
| 2026.01 | [Inside Out: Evolving User-Centric Core Memory Trees for Long-Term Personalized Dialogue Systems](https://arxiv.org/abs/2601.05171) | Renmin University / MemTensor / IAAR / Beihang / Nankai | arXiv | [MemTensor/MemOS](https://github.com/MemTensor/MemOS) <br> ![GitHub stars](https://badgen.net/github/stars/MemTensor/MemOS?icon=github) |
| 2025.11 | [Mem-PAL: Towards Memory-based Personalized Dialogue Assistants for Long-term User-Agent Interaction](https://arxiv.org/abs/2511.13410) | Renmin University / Taobao & Tmall Group | AAAI 2026 | - |
| 2025.05 | [ContextAgent: Context-Aware Proactive LLM Agents with Open-World Sensory Perceptions](https://arxiv.org/abs/2505.14668) | CUHK / Columbia University | NeurIPS 2025 | [openaiotlab/ContextAgent](https://github.com/openaiotlab/ContextAgent) <br> ![GitHub stars](https://badgen.net/github/stars/openaiotlab/ContextAgent?icon=github) |
| 2025.02 | [USER-VLM 360: Personalized Vision Language Models with User-aware Tuning for Social Human-Robot Interactions](https://arxiv.org/abs/2502.10636) | Sorbonne University / International University of Rabat | ICMI 2025 | - |
| 2024.11 | [MC-LLaVA: Multi-Concept Personalized Vision-Language Model](https://arxiv.org/abs/2411.11706) | Shanghai AI Lab / CUHK / Sydney / Tsinghua | arXiv | [arctanxarc/MC-LLaVA](https://github.com/arctanxarc/MC-LLaVA) <br> ![GitHub stars](https://badgen.net/github/stars/arctanxarc/MC-LLaVA?icon=github) |
| 2024.06 | [Yo'LLaVA: Your Personalized Language and Vision Assistant](https://arxiv.org/abs/2406.09400) | UW-Madison / UC Berkeley | NeurIPS 2024 | [WisconsinAIVision/YoLLaVA](https://github.com/WisconsinAIVision/YoLLaVA) <br> ![GitHub stars](https://badgen.net/github/stars/WisconsinAIVision/YoLLaVA?icon=github) |
| 2024.03 | [MyVLM: Personalizing VLMs for User-Specific Queries](https://arxiv.org/abs/2403.14599) | Snap Research / Tel Aviv University | ECCV 2024 | [snap-research/MyVLM](https://github.com/snap-research/MyVLM) <br> ![GitHub stars](https://badgen.net/github/stars/snap-research/MyVLM?icon=github) |
### Personalized Alignment & Preference Modeling

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.11 | [PRISM: A Personalized Dual-Memory Self-Evolving Framework](https://arxiv.org/abs/2611.41123) | Nanjing University / Jiutian Research | arXiv | - |
| 2026.11 | [HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories](https://arxiv.org/abs/2611.29062) | University of Notre Dame / UC Santa Barbara / Microsoft | arXiv | [TamSiuhin/hyperharness-code](https://github.com/TamSiuhin/hyperharness-code) <br> ![GitHub stars](https://badgen.net/github/stars/TamSiuhin/hyperharness-code?icon=github) |
| 2026.11 | [Deep Personalization: Continuous Context Observation for Local Proactive Agents (Coco)](https://arxiv.org/abs/2611.13457) | NVIDIA / Stanford / MIT / OpenAI | arXiv | [collaborative-agents/coco](https://github.com/collaborative-agents/coco) <br> ![GitHub stars](https://badgen.net/github/stars/collaborative-agents/coco?icon=github) |
| 2026.11 | [Pro-Memory: Prospective Memory for Proactive LLM Agents](https://arxiv.org/abs/2611.05731) | UIUC / UIC / IBM Research | arXiv | - |
| 2026.10 | [ProactMem: Proactive Memory for Event-Driven LLM Agents](https://arxiv.org/abs/2610.36967) | City University of Hong Kong / Tencent / SCUT | arXiv | - |
| 2026.10 | [Learning What to Ask for Tomorrow: Active Preference Acquisition for Long-Term Personalized Web Agents (APA)](https://arxiv.org/abs/2610.31107) | Active Preference Research | arXiv | - |
| 2026.06 | [TriAlign: Towards Universal Truth Consistency in Personalized LLM Alignment](https://arxiv.org/abs/2606.01755) | Monash University | arXiv | - |
| 2026.06 | [Beyond Isolated Behaviors: Hierarchical User Modeling for LLM Personalization](https://arxiv.org/abs/2606.02300) | Fudan / Shanghai Innovation Institute / OPPO | arXiv | - |
| 2026.05 | [MATO: Multi-objective Personalized Alignment with Test-time Optimization for Large Language Models](https://arxiv.org/abs/2605.25342) | Monash University / DSTG Australia | arXiv | - |
| 2026.05 | [MemPrivacy: Privacy-Preserving Personalized Memory Management for Edge-Cloud Agents](https://arxiv.org/abs/2605.09530) | MemTensor / Tongji University | arXiv | [MemTensor/MemPrivacy](https://github.com/MemTensor/MemPrivacy) <br> ![GitHub stars](https://badgen.net/github/stars/MemTensor/MemPrivacy?icon=github) |
| 2026.04 | [Hierarchical Multi-Persona Induction from User Behavioral Logs: Learning Evidence-Grounded and Truthful Personas](https://arxiv.org/abs/2604.26120) | Emory University / Naver Corporation | arXiv | - |
| 2026.04 | [Preference Heads in Large Language Models: A Mechanistic Framework for Interpretable Personalization](https://arxiv.org/abs/2604.22345) | McGill / Mila / MBZUAI / Salesforce | ACL 2026 | - |
| 2026.04 | [Beyond Static Personas: Situational Personality Steering for Large Language Models](https://arxiv.org/abs/2604.13846) | Singapore Management University | Findings of ACL 2026 | - |
| 2026.02 | [Learning Personalized Agents from Human Feedback](https://arxiv.org/abs/2602.16173) | Meta Superintelligence Labs / Princeton / Duke | arXiv | [facebookresearch/PAHF](https://github.com/facebookresearch/PAHF) <br> ![GitHub stars](https://badgen.net/github/stars/facebookresearch/PAHF?icon=github) |
| 2025.12 | [PersonalAgent: Towards Proactive Personalization through Profile Customization for Individual Users in Dialogues](https://arxiv.org/abs/2512.15302) | Zhejiang University | arXiv | - |
| 2025.11 | [Training Proactive and Personalized LLM Agents (PPP)](https://arxiv.org/abs/2511.02208) | Carnegie Mellon University | COLM 2026 | [sunnweiwei/PPP-Agent](https://github.com/sunnweiwei/PPP-Agent) <br> ![GitHub stars](https://badgen.net/github/stars/sunnweiwei/PPP-Agent?icon=github) |
| 2025.10 | [CoPL: Collaborative Preference Learning for Personalizing LLMs](https://arxiv.org/abs/2510.09239) | Alibaba Group / Nanyang Technological University | AAAI 2026 | - |
| 2025.10 | [POPI: Personalizing LLMs via Optimized Natural Language Preference Inference](https://arxiv.org/abs/2510.17881) | UIUC / Amazon / Notre Dame | arXiv | - |
| 2025.10 | [Preference-Aware Memory Update for Long-Term LLM Agents](https://arxiv.org/abs/2510.09720) | Hong Kong Polytechnic University | arXiv | - |
| 2025.10 | [PrefDisco: Benchmarking Proactive Personalized Reasoning](https://arxiv.org/abs/2510.00177) | University of Washington / AI2 | ICLR 2026 | [stellalisy/PrefDisco](https://github.com/stellalisy/PrefDisco) <br> ![GitHub stars](https://badgen.net/github/stars/stellalisy/PrefDisco?icon=github) |
| 2025.08 | [Amulet: ReAlignment During Test Time for Personalized Preference Adaptation of LLMs](https://arxiv.org/abs/2508.12521) | Salesforce AI Research / Cohere Labs / UMD / CMU | arXiv | - |
| 2025.08 | [Persistent Instability in LLM's Personality Measurements: Effects of Scale, Reasoning, and Conversation History](https://arxiv.org/abs/2508.04826) | Mila / Universite de Montreal / CHU Sainte-Justine / Tara | AAAI 2026 | [tosatot/PERSIST](https://github.com/tosatot/PERSIST) <br> ![GitHub stars](https://badgen.net/github/stars/tosatot/PERSIST?icon=github) |
| 2025.05 | [Teaching Language Models to Evolve with Users: Dynamic Profile Modeling for Personalized Alignment](https://arxiv.org/abs/2505.15456) | Harbin Institute of Technology / Du Xiaoman | NeurIPS 2025 | [XingYuSSS/RLPA](https://github.com/XingYuSSS/RLPA) <br> ![GitHub stars](https://badgen.net/github/stars/XingYuSSS/RLPA?icon=github) |
| 2025.03 | [ALIGNX: From 1,000,000 Users to Every User: Scaling Up Personalized Preference for User-level Alignment](https://arxiv.org/abs/2503.15463) | Renmin University / Ant Group | ACL 2026 | [JinaLeejnl/AlignX](https://github.com/JinaLeejnl/AlignX) <br> ![GitHub stars](https://badgen.net/github/stars/JinaLeejnl/AlignX?icon=github) |
| 2024.12 | [PersonalLLM: Tailoring LLMs to Individual Preferences](https://openreview.net/forum?id=65GT1a9fwF) | Singapore Management University / Amazon | ICLR 2025 | - |
| 2024.10 | [Aligning LLMs with Individual Preferences via Interaction](https://aclanthology.org/2025.coling-main.511/) | UIUC / USC | COLING 2025 | [ShujinWu-0814/ALOE](https://github.com/ShujinWu-0814/ALOE) <br> ![GitHub stars](https://badgen.net/github/stars/ShujinWu-0814/ALOE?icon=github) |
| 2024.08 | [Personality Alignment of Large Language Models](https://arxiv.org/abs/2408.11779) | Zhejiang University / Westlake / UCL / Huawei Noah's Ark | ICLR 2025 | [zhu-minjun/PAlign](https://github.com/zhu-minjun/PAlign) <br> ![GitHub stars](https://badgen.net/github/stars/zhu-minjun/PAlign?icon=github) |
| 2024.06 | [Personalized Pieces: Efficient Personalized Large Language Models through Collaborative Efforts](https://arxiv.org/abs/2406.10471) | University of Notre Dame | EMNLP 2024 | [TamSiuhin/Per-Pcs](https://github.com/TamSiuhin/Per-Pcs) <br> ![GitHub stars](https://badgen.net/github/stars/TamSiuhin/Per-Pcs?icon=github) |
| 2023.10 | [Personalized Soups: Personalized Large Language Model Alignment via Post-hoc Parameter Merging](https://arxiv.org/abs/2310.11564) | University of Washington / AI2 / KAIST AI / UCSD | arXiv | [joeljang/RLPHF](https://github.com/joeljang/RLPHF) <br> ![GitHub stars](https://badgen.net/github/stars/joeljang/RLPHF?icon=github) |
<br>

---

## 🎬 Multimodal & Streaming

> Continuous audiovisual memory, long-video reasoning agents, and full-duplex streaming models moving from turn-based chat to continuous interaction.

### Multimodal Lifelong & Long-Video Memory

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.11 | [Khipu (结绳): Verbatim-Storage Multimodal Memory (#1 Open-Source Multimodal, AML Cycle 2)](https://github.com/Lv999APTITUDE/khipu) | AML Cycle 2 #1 | Open Source | [Lv999APTITUDE/khipu](https://github.com/Lv999APTITUDE/khipu) <br> ![GitHub stars](https://badgen.net/github/stars/Lv999APTITUDE/khipu?icon=github) |
| 2026.07 | **Light-Omni**: Reflex over Reasoning in Agentic Video Understanding with Long-Term Memory | Nanjing University | arXiv | - |
| 2025.12 | [WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning](https://arxiv.org/abs/2512.02425) | Long Video Memory Research | arXiv | [wgcyeo/WorldMM](https://github.com/wgcyeo/WorldMM) <br> ![GitHub stars](https://badgen.net/github/stars/wgcyeo/WorldMM?icon=github) |
| 2025.12 | [MemVerse: Multimodal Memory for Lifelong Learning Agents](https://arxiv.org/abs/2512.03627) | Shanghai AI Laboratory | arXiv | [KnowledgeXLab/MemVerse](https://github.com/KnowledgeXLab/MemVerse) <br> ![GitHub stars](https://badgen.net/github/stars/KnowledgeXLab/MemVerse?icon=github) |
| 2025.08 | [Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory (M3-Agent)](https://arxiv.org/abs/2508.09736) | ByteDance Seed | ICLR 2026 | [ByteDance-Seed/m3-agent](https://github.com/ByteDance-Seed/m3-agent) <br> ![GitHub stars](https://badgen.net/github/stars/ByteDance-Seed/m3-agent?icon=github) |
| 2025.07 | [MIRIX: Multi-Agent Memory System for LLM-Based Agents](https://arxiv.org/abs/2507.07957) | MIRIX AI | arXiv | [Mirix-AI/MIRIX](https://github.com/Mirix-AI/MIRIX) <br> ![GitHub stars](https://badgen.net/github/stars/Mirix-AI/MIRIX?icon=github) |
| 2025.04 | [HippoMM: Hippocampal-inspired Multimodal Memory for Long Audiovisual Event Understanding](https://arxiv.org/abs/2504.10739) | Audiovisual Memory Research | arXiv | [linyueqian/HippoMM](https://github.com/linyueqian/HippoMM) <br> ![GitHub stars](https://badgen.net/github/stars/linyueqian/HippoMM?icon=github) |
### Streaming & Full-Duplex Interactive Agents

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.12 | [**TickCUA**: A Real-Time Computer-Use Agent with 0.2M Parameters](https://arxiv.org/abs/2612.44286) | Sungguk Cha | arXiv | [Code and evaluation](https://huggingface.co/sungguk/TickCUA-0.2M) |
| 2026.12 | [**MiniSkydive**: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593) | Nanjing University | arXiv | [**MiG-NJU/MiniSkydive**](https://github.com/MiG-NJU/MiniSkydive) <br> ![GitHub stars](https://badgen.net/github/stars/MiG-NJU/MiniSkydive?icon=github) |
| 2026.11 | [Higgs Realtime Duplex: Proactive Streaming Interaction & Async Agent Delegation](https://www.boson.ai/blog/higgs-realtime-duplex) | Boson AI | Technical Blog | - |
| 2026.09 | [Realtime-Venus: Decoupling Interaction Loop and Capability Loop with Long-Video Memory](https://arxiv.org/abs/2609.13814) | Streaming Agent Research | arXiv | - |
| 2026.09 | [Gander: Cerebellum-Brain Collaboration for Asynchronous Omni-Interaction](https://arxiv.org/abs/2609.08977) | Omni-Interaction Research | arXiv | [Project Page](https://omni-interaction-gander.github.io/Omni-Interaction-Agent/) |
| 2026.08 | [VoiceMem: Streaming Dual-Brain Memory for Real-Time Interaction](https://arxiv.org/abs/2608.26005) | Tsinghua University | arXiv | [xzf-thu/VoiceMem](https://github.com/xzf-thu/VoiceMem) <br> ![GitHub stars](https://badgen.net/github/stars/xzf-thu/VoiceMem?icon=github) |
| 2026.07 | [Lychee-FD: Shallow Shared Perception and Deep Parameter Separation for Full-Duplex Speech](https://arxiv.org/abs/2607.06540) | HITsz-TMG | ACL 2026 Outstanding | [HITsz-TMG/Lychee-FD](https://github.com/HITsz-TMG/Lychee-FD) <br> ![GitHub stars](https://badgen.net/github/stars/HITsz-TMG/Lychee-FD?icon=github) |
| 2026.06 | [Wan-Streamer: End-to-End Streaming Audio-Video Input & Output via Thinker-Performer](https://arxiv.org/abs/2606.25041) | Streaming Generation Research | arXiv | [Project Page](https://www.wan-streamer.com/v0.1/) |
| 2026.04 | [MiniCPM-o 4.5: Omni-Flow Unified Timeline for Full-Duplex Streaming](https://arxiv.org/abs/2604.27393) | OpenBMB | arXiv | [OpenBMB/MiniCPM-V](https://github.com/OpenBMB/MiniCPM-V) <br> ![GitHub stars](https://badgen.net/github/stars/OpenBMB/MiniCPM-V?icon=github) |
<br>

---

## 🔍 Retrieval & Latent RAG

> Moving beyond flat chunk similarity toward graph-structured memory substrates, evolvable latent retrieval representations, and omni-modal embeddings.

### GraphRAG & Structured Memory Retrieval

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.11 | [Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility](https://arxiv.org/abs/2611.21478) | USTC | arXiv | [imlrz/Jetriever](https://github.com/imlrz/Jetriever) <br> ![GitHub stars](https://badgen.net/github/stars/imlrz/Jetriever?icon=github) |
| 2026.06 | SAG: SQL-Retrieval Augmented Generation with Query-Time Dynamic Hyperedges | Graph & SQL Memory Research | arXiv | - |
| 2026.05 | [MemReranker: Reasoning-Aware Reranking for Agent Memory Retrieval](https://arxiv.org/abs/2605.06132) | MemTensor / China Telecom / SJTU | arXiv | [MemTensor/MemOS](https://github.com/MemTensor/MemOS) <br> ![GitHub stars](https://badgen.net/github/stars/MemTensor/MemOS?icon=github) |
| 2026.05 | [An Agent-Oriented Pluggable Experience-RAG Skill for Experience-Driven Retrieval Strategy Orchestration](https://arxiv.org/abs/2605.03989) | Macao Polytechnic University | arXiv | - |
| 2026.05 | [From Volume to Value: Preference-Aligned Memory Construction for On-Device RAG](https://arxiv.org/abs/2605.18271) | UNIST | ICML 2026 | [UbiquitousAILab/EPIC](https://github.com/UbiquitousAILab/EPIC) <br> ![GitHub stars](https://badgen.net/github/stars/UbiquitousAILab/EPIC?icon=github) |
| 2026.04 | [Response-Aware User Memory Selection for LLM Personalization](https://arxiv.org/abs/2604.14473) | University of Washington / Microsoft Research | arXiv | - |
| 2026.02 | [Mnemis: Dual-Route Retrieval on Hierarchical Graphs for Long-Term LLM Memory](https://arxiv.org/abs/2602.15313) | Microsoft | ACL 2026 | [microsoft/Mnemis](https://github.com/microsoft/Mnemis) <br> ![GitHub stars](https://badgen.net/github/stars/microsoft/Mnemis?icon=github) |
| 2025.10 | [ClusterRAG: Cluster-Based Collaborative Filtering for Personalized Retrieval-Augmented Generation](https://arxiv.org/abs/2510.15666) | USTC | arXiv | - |
| 2025.09 | [PrLM: Learning Explicit Reasoning for Personalized RAG via Contrastive Reward Optimization](https://arxiv.org/abs/2509.18056) | Renmin University / Ant Group | arXiv | - |
| 2025.03 | [In Prospect and Retrospect: Reflective Memory Management for Long-term Personalized Dialogue Agents](https://arxiv.org/abs/2503.08026) | ASU / Google Cloud AI Research / UNC Chapel Hill | ACL 2025 | - |
| 2025.02 | From RAG to Memory: Non-Parametric Continual Learning for Large Language Models (HippoRAG 2) | OSU NLP Group | ICML 2025 | [OSU-NLP-Group/HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) <br> ![GitHub stars](https://badgen.net/github/stars/OSU-NLP-Group/HippoRAG?icon=github) |
| 2025.01 | [SeCom: On Memory Construction and Retrieval for Personalized Conversational Agents](https://arxiv.org/abs/2501.05065) | University of Edinburgh / Huawei | ICLR 2025 | - |
| 2025.01 | [Personalized Graph-Based Retrieval for Large Language Models (PGraphRAG)](https://arxiv.org/abs/2501.02157) | UCSC / Meta AI / Adobe / Oregon / USC / Cisco | arXiv | [PGraphRAG-benchmark/PGraphRAG](https://github.com/PGraphRAG-benchmark/PGraphRAG) <br> ![GitHub stars](https://badgen.net/github/stars/PGraphRAG-benchmark/PGraphRAG?icon=github) |
| 2024.11 | [Pearl: Personalizing Large Language Model Writing Assistants with Generation-Calibrated Retrievers](https://aclanthology.org/2024.customnlp4u-1.16/) | Microsoft / Purdue | CustomNLP4U 2024 | - |
| 2024.10 | LightRAG: Simple and Fast Retrieval-Augmented Generation | HKUDS | EMNLP 2025 | [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) <br> ![GitHub stars](https://badgen.net/github/stars/HKUDS/LightRAG?icon=github) |
| 2024.10 | [RAP: Retrieval-Augmented Personalization for Multimodal Large Language Models](https://arxiv.org/abs/2410.13360) | Westlake University / Zhejiang University | CVPR 2025 | [Hoar012/RAP-MLLM](https://github.com/Hoar012/RAP-MLLM) <br> ![GitHub stars](https://badgen.net/github/stars/Hoar012/RAP-MLLM?icon=github) |
| 2024.10 | [Retrieval Augmented Generation with Collaborative Filtering for Personalized Text Generation](https://arxiv.org/abs/2410.05185) | University of Waterloo | arXiv | - |
| 2024.09 | [Crafting Personalized Agents through Retrieval-Augmented Generation on Editable Memory Graphs (EMG-RAG)](https://arxiv.org/abs/2409.19401) | Huawei | EMNLP 2024 | - |
| 2024.07 | [PersonaRAG: Enhancing Retrieval-Augmented Generation Systems with User-Centric Agents](https://arxiv.org/abs/2407.09394) | University of Passau | SIGIR-AP 2024 | [padas-lab-de/ir-rag-sigir24-persona-rag](https://github.com/padas-lab-de/ir-rag-sigir24-persona-rag) <br> ![GitHub stars](https://badgen.net/github/stars/padas-lab-de/ir-rag-sigir24-persona-rag?icon=github) |
| 2024.07 | [MeMemo: On-device Retrieval Augmentation for Private and Personalized Text Generation](https://arxiv.org/abs/2407.01972) | Georgia Tech | SIGIR 2024 | [poloclub/mememo](https://github.com/poloclub/mememo) <br> ![GitHub stars](https://badgen.net/github/stars/poloclub/mememo?icon=github) |
| 2024.01 | [UniMS-RAG: A Unified Multi-source Retrieval-Augmented Generation for Personalized Dialogue Systems](https://arxiv.org/abs/2401.13256) | CUHK / University of Edinburgh | arXiv | - |
| 2023.12 | [Learning Retrieval Augmentation for Personalized Dialogue Generation (LAPDOG)](https://arxiv.org/abs/2406.18847) | University of Surrey / SUSTech / ByteDance | EMNLP 2023 | [hqsiswiliam/LAPDOG](https://github.com/hqsiswiliam/LAPDOG) <br> ![GitHub stars](https://badgen.net/github/stars/hqsiswiliam/LAPDOG?icon=github) |
| 2023.07 | [Personalized Retrieval over Millions of Items (XPERT)](https://www.microsoft.com/en-us/research/publication/personalized-retrieval-over-millions-of-items/) | Microsoft Research | SIGIR 2023 | [personalizedretrieval/xpert](https://github.com/personalizedretrieval/xpert) <br> ![GitHub stars](https://badgen.net/github/stars/personalizedretrieval/xpert?icon=github) |
| 2023.07 | [PersonalTM: Transformer Memory for Personalized Retrieval](https://www.amazon.science/publications/personaltm-transformer-memory-for-personalized-retrieval) | Amazon | SIGIR 2023 | - |
| 2023.04 | [A Personalized Dense Retrieval Framework for Unified Information Access](https://arxiv.org/abs/2304.13654) | UMass Amherst / Lowe's | SIGIR 2023 | [HansiZeng/UIAA](https://github.com/HansiZeng/UIAA) <br> ![GitHub stars](https://badgen.net/github/stars/HansiZeng/UIAA?icon=github) |
### Latent RAG & Evolvable Retrieval

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.12 | [Mem-∞: Test-time Evolving Memory Embedding Models](https://arxiv.org/abs/2612.05129) | National University of Singapore / EverMind AI | arXiv | - |
| 2026.06 | EvoEmbedding: Evolvable Representations for Long-Context Retrieval and Agentic Memory | Retrieval Memory Research | arXiv | - |
| 2026.05 | [LatentRAG: Latent Reasoning and Retrieval for Efficient Agentic RAG](https://arxiv.org/abs/2605.06285) | SJTU / SII / Shanghai AI Laboratory | arXiv | - |
| 2026.04 | [Retrieval as Generation: A Unified Framework with Self-Triggered Information Planning](https://arxiv.org/abs/2604.11407) | WisdomShell | arXiv | [WisdomShell/GRIP](https://github.com/WisdomShell/GRIP) <br> ![GitHub stars](https://badgen.net/github/stars/WisdomShell/GRIP?icon=github) |
| 2026.04 | [Latent Abstraction for Retrieval-Augmented Generation](https://arxiv.org/abs/2604.17866) | Georgia Institute of Technology | arXiv | [Anonymous Code](https://anonymous.4open.science/r/LAnR-48EF/) |
| 2026.03 | [LaSER: Internalizing Explicit Reasoning into Latent Space for Dense Retrieval](https://arxiv.org/abs/2603.01425) | Renmin University / Alibaba Group | arXiv | [ignorejjj/LaSER](https://github.com/ignorejjj/LaSER) <br> ![GitHub stars](https://badgen.net/github/stars/ignorejjj/LaSER?icon=github) |
### Omni-modal Embedding Retrieval

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.11 | [StreamEmbed: Real-Time Indexing from Pixels for Screenshot Retrieval](https://arxiv.org/abs/2611.18516) | UC Berkeley / Seoul National University | arXiv | - |
| 2026.05 | [OmniRetriever: Any-to-Any Audio-Video-Text Retrieval via Fusion-as-Teacher Distillation](https://arxiv.org/abs/2605.26641) | UIUC / Meta | arXiv | - |
| 2026.04 | [MMEB-V3: Measuring the Performance Gaps of Omni-Modality Embedding Models](https://arxiv.org/abs/2604.23321) | CMU / Google DeepMind / TIGER-Lab / Waterloo | arXiv | [MMEB Leaderboard](https://huggingface.co/spaces/TIGER-Lab/MMEB-Leaderboard) |
| 2025.10 | [Omni-Embed-Nemotron: A Unified Multimodal Retrieval Model for Text, Image, Audio, and Video](https://arxiv.org/abs/2510.03458) | NVIDIA | arXiv | [nvidia/omni-embed-nemotron-3b](https://huggingface.co/nvidia/omni-embed-nemotron-3b) |
| 2025.10 | [SAIL-Embedding Technical Report: Omni-modal Embedding Foundation Model](https://arxiv.org/abs/2510.12709) | ByteDance Douyin Content | arXiv | [BytedanceDouyinContent/SAIL-Embedding](https://huggingface.co/collections/BytedanceDouyinContent/sail-embedding-omni-modal-embedding-foundation-model-68ef7eb079c30e086d68aac6) |
| 2025.09 | [WAVE: Learning Unified & Versatile Audio-Visual Embeddings with Multimodal LLM](https://arxiv.org/abs/2509.21990) | TCL Research America | ICLR 2026 | [TCL606/WAVE](https://github.com/TCL606/WAVE) <br> ![GitHub stars](https://badgen.net/github/stars/TCL606/WAVE?icon=github) |
| 2025.01 | [VLM2Vec: Training Vision-Language Models for Massive Multimodal Embedding Tasks](https://arxiv.org/abs/2410.05160) | TIGER-Lab / University of Waterloo | ICLR 2025 | [TIGER-AI-Lab/VLM2Vec](https://github.com/TIGER-AI-Lab/VLM2Vec) <br> ![GitHub stars](https://badgen.net/github/stars/TIGER-AI-Lab/VLM2Vec?icon=github) |
<br>

---

# 🚀 Part II: Other Domains (Continual Learning, World Models, VLA)

---

## 🔄 Continual Learning

> Self-evolving memory contents, learnable memory skills, runtime RL over episodic experience, and meta-evolution of continual learning architectures.

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.10 | [Memory-Centric Continual Learning for AI Agents (MCCL)](https://arxiv.org/abs/2610.29357) | Continual Learning Research | arXiv | - |
| 2026.05 | [Learning, Fast and Slow: Towards LLMs That Adapt Continually](https://arxiv.org/abs/2605.12484) | UC Berkeley | arXiv | - |
| 2026.05 | [EvolveMem: Continually Evolving Retrievers via AutoResearch](https://arxiv.org/abs/2605.13941) | Evolving Memory Research | arXiv | - |
| 2026.04 | Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution (ReMe) | Procedural Memory Research | arXiv | - |
| 2026.03 | [AutoSkill: Experience-Driven Lifelong Learning via Skill Self-Evolution](https://arxiv.org/abs/2603.01145) | East China Normal University / Shanghai AI Laboratory | arXiv | [ECNU-ICALK/AutoSkill](https://github.com/ECNU-ICALK/AutoSkill) <br> ![GitHub stars](https://badgen.net/github/stars/ECNU-ICALK/AutoSkill?icon=github) |
| 2026.02 | [ALMA: Learning to Continually Learn via Meta-learning Agentic Memory Designs](https://arxiv.org/abs/2602.07755) | Meta-Learning Memory Research | arXiv | - |
| 2026.02 | [MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents](https://arxiv.org/abs/2602.02474) | Nanyang Technological University | arXiv | [ViktorAxelsen/MemSkill](https://github.com/ViktorAxelsen/MemSkill) <br> ![GitHub stars](https://badgen.net/github/stars/ViktorAxelsen/MemSkill?icon=github) |
| 2026.02 | MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory | Episodic RL Memory | arXiv | - |
| 2026.02 | Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization (EMPO²) | RL Exploration Research | ICLR 2026 | - |
| 2025.12 | MemEvolve: Meta-Evolution of Agent Memory Systems | Meta-Evolution Research | ICML 2026 | - |
| 2025.11 | [Evo-Memory: Benchmarking LLM Agent Test-time Learning with Self-Evolving Memory (ReMem)](https://arxiv.org/abs/2511.20857) | Test-Time Evolution Research | arXiv | - |
<br>

---

## 🌍 World Models & Simulation

> Memory shifting from passive log lookup to spatial persistence, feature compression, state-space recurrence, JEPA latent prediction, and unified world simulation.

### Video & Interactive World Model Memory

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.12 | [Delta3R: Delta Memory for Streaming 3D Reconstruction](https://arxiv.org/abs/2612.31363) | CASIA / Tencent Hunyuan / Peking University / PolyU | arXiv | [Wang-pengfei/WorldMirror-3](https://github.com/Wang-pengfei/WorldMirror-3) <br> ![GitHub stars](https://badgen.net/github/stars/Wang-pengfei/WorldMirror-3?icon=github) |
| 2026.07 | [AlayaWorld: Long-Horizon and Playable Video World Generation](https://arxiv.org/abs/2608.13492) | Shanda Alaya Lab | arXiv | [AlayaLab/AlayaWorld](https://github.com/AlayaLab/AlayaWorld) <br> ![GitHub stars](https://badgen.net/github/stars/AlayaLab/AlayaWorld?icon=github) |
| 2026.07 | ABot-World-0: Infinite Interactive World Rollout on a Single Desktop GPU | Alibaba AMAP CV Lab | Technical Report | - |
| 2026.07 | LingBot-World 2.0: Infinite Worlds with Versatile Interactions | Ant Robbyant | Technical Report | [Robbyant/lingbot-world-v2](https://github.com/Robbyant/lingbot-world-v2) <br> ![GitHub stars](https://badgen.net/github/stars/Robbyant/lingbot-world-v2?icon=github) |
| 2026.06 | [DreamX-World 1.0: A General-Purpose Interactive World Model](https://arxiv.org/abs/2606.16993) | Interactive World Model Research | arXiv | - |
| 2026.06 | Mirage: Latent Spatial Memory for Video World Models | Zhejiang University / Microsoft Research | arXiv | - |
| 2026.04 | [HY-World 2.0: A Multi-Modal World Model for Reconstructing, Generating, and Simulating 3D Worlds](https://arxiv.org/abs/2604.14268) | Tencent Hunyuan | arXiv | - |
| 2026.04 | [Matrix-Game 3.0: Real-Time and Streaming Interactive World Model with Long-Horizon Memory](https://arxiv.org/abs/2604.08995) | Skywork / Matrix Team | arXiv | - |
| 2026.02 | AnchorWeave: World-Consistent Video Generation with Retrieved Local Spatial Memories | UNC Chapel Hill / NTU / AI2 | ECCV 2026 | - |
| 2026.02 | Infinite-World: Scaling Interactive World Models to 1000-Frame Horizons via Pose-Free Hierarchical Memory | Long-Horizon Video Research | arXiv | - |
| 2026.01 | Flow Equivariant World Models: Structured Memory for Dynamic Environments | World Model Research | arXiv | - |
| 2026.01 | Genie 3: A New Frontier for World Models | Google DeepMind | Technical Blog | - |
| 2025.12 | RELIC: Interactive Video World Model with Long-Horizon Memory | Interactive Video Research | arXiv | - |
| 2025.12 | VideoSSM: Autoregressive Long Video Generation with Hybrid State-Space Memory | University of Hong Kong | arXiv | - |
| 2025.12 | StoryMem: Multi-shot Long Video Storytelling with Memory | Long Video Storytelling | arXiv | - |
| 2025.12 | OneStory: Coherent Multi-Shot Video Generation with Adaptive Memory | Multi-Shot Video Research | arXiv | - |
| 2025.12 | MemFlow: Flowing Adaptive Memory for Consistent and Efficient Long Video Narratives | Long Video Generation | arXiv | - |
| 2025.08 | Context as Memory: Scene-Consistent Interactive Long Video Generation with Memory Retrieval | Kuaishou Kling Team | arXiv | - |
| 2025.06 | SPMem: Video World Models with Long-term Spatial Memory | Stanford / SJTU / CUHK | arXiv | - |
| 2025.04 | FramePack: Packing Input Frame Context in Next-Frame-Prediction Video Diffusion Models | Stanford University | arXiv | - |
| 2025.03 | FAR: Long-Context Autoregressive Video Modeling with Next-Frame Prediction | Video Generation Research | arXiv | - |
| 2025.01 | Long-Context State-Space Video World Models | Stanford / Princeton / Adobe Research | ICCV 2025 | - |
### JEPA & Unified Understanding–Generation–Action

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.06 | [Orca: The World is in Your Mind](https://arxiv.org/abs/2606.30534) | BAAI | arXiv | [Project Page](https://orca-wm.github.io) |
| 2026.06 | [Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800) | NVIDIA | arXiv | [nvidia/cosmos](https://github.com/nvidia/cosmos) <br> ![GitHub stars](https://badgen.net/github/stars/nvidia/cosmos?icon=github) |
| 2026.05 | [SenseNova-U1: Unifying Multimodal Understanding and Generation with NEO-unify Architecture](https://arxiv.org/abs/2605.12500) | SenseTime | arXiv | [OpenSenseNova/SenseNova-U1](https://github.com/OpenSenseNova/SenseNova-U1) <br> ![GitHub stars](https://badgen.net/github/stars/OpenSenseNova/SenseNova-U1?icon=github) |
| 2026.03 | [LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels](https://arxiv.org/abs/2603.19312) | Mila / Meta FAIR | arXiv | [lucas-maes/le-wm](https://github.com/lucas-maes/le-wm) <br> ![GitHub stars](https://badgen.net/github/stars/lucas-maes/le-wm?icon=github) |
| 2025.12 | [VL-JEPA: Joint Embedding Predictive Architecture for Vision-language](https://arxiv.org/abs/2512.10942) | Meta FAIR | arXiv | - |
| 2025.11 | LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics | Meta FAIR / NYU | arXiv | - |
| 2025.10 | [Emu3.5: Native Multimodal Models are World Learners](https://arxiv.org/abs/2510.26583) | BAAI | arXiv | [baaivision/Emu3.5](https://github.com/baaivision/Emu3.5) <br> ![GitHub stars](https://badgen.net/github/stars/baaivision/Emu3.5?icon=github) |
| 2025.09 | LLM-JEPA: Large Language Models Meet Joint Embedding Predictive Architectures | JEPA Research | arXiv | - |
| 2025.06 | [Show-o2: Improved Native Unified Multimodal Models](https://arxiv.org/abs/2506.15564) | ShowLab (NUS) | arXiv | [showlab/Show-o](https://github.com/showlab/Show-o) <br> ![GitHub stars](https://badgen.net/github/stars/showlab/Show-o?icon=github) |
| 2025.05 | [BAGEL: Emerging Properties in Unified Multimodal Pretraining](https://arxiv.org/abs/2505.14683) | ByteDance Seed | arXiv | [ByteDance-Seed/Bagel](https://github.com/ByteDance-Seed/Bagel) <br> ![GitHub stars](https://badgen.net/github/stars/ByteDance-Seed/Bagel?icon=github) |
| 2024.02 | V-JEPA: Revisiting Feature Prediction for Learning Visual Representations from Video | Meta FAIR | arXiv | - |
| 2023.01 | I-JEPA: Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture | Meta FAIR | CVPR 2023 | - |
| 2022.06 | A Path Towards Autonomous Machine Intelligence (AMI) | Yann LeCun (Meta AI) | Position Paper | - |
<br>

---

## 🤖 Embodied VLA & Robotics

> Equipping robots and Vision-Language-Action (VLA) models with perceptual-cognitive history, multi-scale embodied memory, and world-action imagination.

### Embodied VLA Memory

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.12 | [LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning](https://arxiv.org/abs/2612.03534) | Stanford University | arXiv | - |
| 2026.06 | Qwen-RobotWorld Technical Report: Unifying Embodied World Modeling through Language-Conditioned Video Generation | Qwen Team | arXiv | - |
| 2026.06 | Qwen-RobotManip Technical Report: Alignment Unlocks Scale for Robotic Manipulation Foundation Models | Qwen Team | arXiv | - |
| 2026.06 | Qwen-RobotNav Technical Report: A Scalable Navigation Model Designed for an Agentic Navigation System | Qwen Team | arXiv | - |
| 2026.04 | [π0.7: A Steerable Generalist Robotic Foundation Model with Emergent Capabilities](https://arxiv.org/abs/2604.15483) | Physical Intelligence | arXiv | - |
| 2026.04 | [Learning to Forget -- Hierarchical Episodic Memory for Lifelong Robot Deployment](https://arxiv.org/abs/2604.11306) | Karlsruhe Institute of Technology | arXiv | - |
| 2026.03 | [MEM: Multi-Scale Embodied Memory for Vision Language Action Models](https://arxiv.org/abs/2603.03596) | Physical Intelligence / Stanford / UC Berkeley | arXiv | - |
| 2025.10 | [MemER: Scaling Up Memory for Robot Control via Experience Retrieval](https://arxiv.org/abs/2510.20328) | Stanford University | ICLR 2026 | [Project Page](https://jen-pan.github.io/memer/) |
| 2025.08 | MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation | Embodied VLA Research | ICLR 2026 | [shihao1895/MemoryVLA](https://github.com/shihao1895/MemoryVLA) <br> ![GitHub stars](https://badgen.net/github/stars/shihao1895/MemoryVLA?icon=github) |
### World-Action Models & Policy Learning

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.03 | [Fast-WAM: Do World Action Models Need Test-time Future Imagination?](https://arxiv.org/abs/2603.16666) | HUSTVL | arXiv | [yuantianyuan01/FastWAM](https://github.com/yuantianyuan01/FastWAM) <br> ![GitHub stars](https://badgen.net/github/stars/yuantianyuan01/FastWAM?icon=github) |
| 2026.02 | [Being-H0.7: A Latent World-Action Model from Egocentric Videos](https://research.beingbeyond.com/being-h07) | BeingBeyond | Project Page | [Project Page](https://research.beingbeyond.com/being-h07) |
| 2026.02 | BagelVLA: Enhancing Long-Horizon Manipulation via Interleaved Vision-Language-Action Generation | Embodied VLA Research | arXiv | - |
| 2026.01 | Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning | NVIDIA / Stanford | arXiv | - |
| 2026.01 | World Action Models Are Zero-shot Policies | Embodied World Models | arXiv | - |
| 2026.01 | Causal World Modeling for Robot Control | Embodied World Models | arXiv | - |
| 2024.02 | Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation (UniSim) | UC Berkeley / Google DeepMind | ICLR 2024 | - |
| 2023.11 | Learning Universal Policies via Text-Guided Video Generation (UniPi) | UC Berkeley / Google DeepMind | NeurIPS 2023 | - |
<br>

---

# 📊 Part III: Surveys, Benchmarks & Evaluation

---

## 📚 Surveys & Foundations

> Foundational surveys, position papers, and theoretical critiques framing memory as the bridge between in-context learning, in-weight learning, and experiential intelligence.

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.04 | When Continual Learning Moves to Memory: A Study of Experience Reuse in LLM Agents | Research Study | arXiv | - |
| 2026.04 | Contextual Agentic Memory is a Memo, Not True Memory | Theoretical Critique | arXiv | - |
| 2026.03 | [Survey on AI Memory: Theories, Taxonomies, Evaluations, and Emerging Trends](https://baijia.online/homepage/survey/Survey%20on%20AI%20Memory.pdf) | BaiJia AI / BUPT / Huawei | Preprint | [BAI-LAB/Survey-on-AI-Memory](https://github.com/BAI-LAB/Survey-on-AI-Memory) |
| 2026.03 | Position: Modular Memory is the Key to Continual Learning Agents | Continual Learning Community | ICML 2026 Spotlight | - |
| 2026.02 | [Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations](https://arxiv.org/abs/2602.19320) | Agentic Memory Research Team | arXiv | [FredJiang0324/Anatomy-of-Agentic-Memory](https://github.com/FredJiang0324/Anatomy-of-Agentic-Memory) <br> ![GitHub stars](https://badgen.net/github/stars/FredJiang0324/Anatomy-of-Agentic-Memory?icon=github) |
| 2025.12 | [Memory in the Age of AI Agents: A Survey](https://arxiv.org/abs/2512.13564) | NUS / Renmin University of China / Fudan / PKU / OPPO | arXiv | [Shichun-Liu/Agent-Memory-Paper-List](https://github.com/Shichun-Liu/Agent-Memory-Paper-List) |
| 2025.04 | [A Survey of Personalization: From RAG to Agent](https://arxiv.org/abs/2504.10147) | Applied Machine Learning Lab | arXiv | [Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent](https://github.com/Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent) |
| 2025.01 | Retrieval-Augmented Generation with Graphs (GraphRAG Survey) | GraphRAG Research | arXiv | - |
| 2025.01 | [Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG](https://arxiv.org/abs/2501.09136) | Southeast University / Nanjing University / UGA / Alibaba | arXiv | - |
| 2024.12 | [Personalized Multimodal Large Language Models: A Survey](https://arxiv.org/abs/2412.02142) | Adobe Research / UCSD / Salesforce / Amazon / Rochester | arXiv | - |
| 2024.10 | [Personalization of Large Language Models: A Survey](https://arxiv.org/abs/2411.00027) | Adobe Research / UCSD / Salesforce / Amazon | arXiv | - |
<br>

---

## 📊 Benchmarks & Evaluation

> Rigorous benchmarks testing long-term memory retention, selective forgetting, continual task-stream evolution, multimodal memory, personalized alignment, and embodied control.

| Date | Paper Title | Venue | Publication | GitHub / Stars |
| :--- | :--- | :--- | :--- | :--- |
| 2026.11 | [Agent Memory Leaderboard (AML Cycle 2): Standardized Evaluation for Textual, Coding & Multimodal Memory](https://agentmemoryleaderboard.ai/) | CSIG / Nanjing University / Zhejiang University / Datawhale | Leaderboard | [AML-memory/agent-memory-leaderboard](https://github.com/AML-memory/agent-memory-leaderboard) <br> ![GitHub stars](https://badgen.net/github/stars/AML-memory/agent-memory-leaderboard?icon=github) |
| 2026.11 | [OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory](https://arxiv.org/abs/2611.41580) | Tsinghua University / Alibaba Tongyi Lab / Nanjing University | arXiv | [jshmshijh/OmniMemBench](https://github.com/jshmshijh/OmniMemBench) <br> ![GitHub stars](https://badgen.net/github/stars/jshmshijh/OmniMemBench?icon=github) |
| 2026.10 | [ProactEgoMem: Benchmarking Proactive Memory in Streaming Egocentric Video](https://arxiv.org/abs/2610.30089) | LMU Munich / Google / Stanford | arXiv | [Project Page](https://proactegomem.github.io/) |
| 2026.09 | [Foundations of Proactive Agents: Principles, Technical Layers, and Proactivity-Gym](https://arxiv.org/abs/2609.37267) | KAIST / University of Minnesota | arXiv | - |
| 2026.05 | [VitaBench 2.0: Evaluating Personalized and Proactive Agents in Long-Term User Interactions](https://arxiv.org/abs/2605.27141) | Meituan LongCat / NUS / USTC | arXiv | [meituan-longcat/VitaBench-2.0](https://github.com/meituan-longcat/VitaBench-2.0) <br> ![GitHub stars](https://badgen.net/github/stars/meituan-longcat/VitaBench-2.0?icon=github) |
| 2026.05 | [Preference-Aware Rubric Learning for Personalized Evaluation (PARL)](https://arxiv.org/abs/2605.31545) | NUS / Xiaohongshu / University of Tokyo | arXiv | [SnowCharmQ/PARL](https://github.com/SnowCharmQ/PARL) <br> ![GitHub stars](https://badgen.net/github/stars/SnowCharmQ/PARL?icon=github) |
| 2026.05 | [WorldMemArena: Evaluating Multimodal Agent Memory Through Action-World Interaction](https://arxiv.org/abs/2605.29341) | UCSB / JPMorgan / ETH Zurich / Stanford / JHU / CMU | arXiv | [Project Page](https://worldmemarena-mem.github.io/) |
| 2026.05 | [Personalize-then-Store: Benchmarking and Learning Personalized Memory for Long-horizon Agents (PerMemBench)](https://arxiv.org/abs/2605.25535) | KAIST | arXiv | [yeonjun-in/PerMemBench](https://github.com/yeonjun-in/PerMemBench) <br> ![GitHub stars](https://badgen.net/github/stars/yeonjun-in/PerMemBench?icon=github) |
| 2026.05 | [MemEye: A Visual-Centric Evaluation Framework for Multimodal Agent Memory](https://arxiv.org/abs/2605.25007) | Swinburne / Southeast University / Tongji University | arXiv | - |
| 2026.05 | [LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues](https://arxiv.org/abs/2605.12493) | UCLA NLP | arXiv | [Hugging Face Dataset](https://huggingface.co/datasets/xiaowu0162/longmemeval-v2) |
| 2026.05 | [MedMemoryBench: Benchmarking Agent Memory in Personalized Healthcare](https://arxiv.org/abs/2605.11814) | Zhejiang University / Ant Group / Alibaba / BUPT | arXiv | [AQ-MedAI/MedMemoryBench](https://github.com/AQ-MedAI/MedMemoryBench) <br> ![GitHub stars](https://badgen.net/github/stars/AQ-MedAI/MedMemoryBench?icon=github) |
| 2026.05 | [RoboMemArena: A Comprehensive and Challenging Robotic Memory Benchmark](https://arxiv.org/abs/2605.10921) | Embodied Robotics Research | arXiv | - |
| 2026.05 | [Omni-Persona: Systematic Benchmarking and Improving Omnimodal Personalization](https://arxiv.org/abs/2605.09996) | Seoul National University | arXiv | - |
| 2026.05 | [STALE: Can LLM Agents Know When Their Memories Are No Longer Valid?](https://arxiv.org/abs/2605.06527) | Wuhan University / CUHK / HKUST | arXiv | - |
| 2026.04 | [PARE: Simulating Active Users to Evaluate Proactive Assistants (Pare-Bench)](https://arxiv.org/abs/2604.00842) | UCSB / UCSC | arXiv | [deepakn97/pare](https://github.com/deepakn97/pare) <br> ![GitHub stars](https://badgen.net/github/stars/deepakn97/pare?icon=github) |
| 2026.04 | [From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents](https://arxiv.org/abs/2604.20006) | Arizona State University | arXiv | - |
| 2026.04 | [Personalized Benchmarking: Evaluating LLMs by Individual Preferences](https://arxiv.org/abs/2604.18943) | University of Chicago | Findings of ACL 2026 | - |
| 2026.04 | [CoPA: Benchmarking Personalized Question Answering with Data-Informed Cognitive Factors](https://arxiv.org/abs/2604.14773) | East China Normal University | arXiv | [bjzgcai/CoPA](https://github.com/bjzgcai/CoPA) <br> ![GitHub stars](https://badgen.net/github/stars/bjzgcai/CoPA?icon=github) |
| 2026.04 | [Trust Your Memory: Verifiable Control of Smart Homes through Reinforcement Learning with Multi-dimensional Rewards](https://arxiv.org/abs/2604.10110) | AI Research Center, Midea Group | arXiv | - |
| 2026.03 | [ProactiveBench: Benchmarking Proactiveness in Multimodal Large Language Models](https://arxiv.org/abs/2603.19466) | University of Trento / Bergamo / Inria / FBK | ECCV 2026 | - |
| 2026.03 | [Persona-MME from **PersonaVLM**: Long-Term Personalized Multimodal LLMs](https://github.com/MiG-NJU/PersonaVLM) | Nanjing University | CVPR 2026 Highlight | [**MiG-NJU/PersonaVLM**](https://github.com/MiG-NJU/PersonaVLM) <br> ![GitHub stars](https://badgen.net/github/stars/MiG-NJU/PersonaVLM?icon=github) |
| 2026.03 | [AlpsBench: An LLM Personalization Benchmark for Real-Dialogue Memorization and Preference Alignment](https://arxiv.org/abs/2603.26680) | USTC | arXiv | [ThisIsCosine/AlpsBench](https://github.com/ThisIsCosine/AlpsBench) <br> ![GitHub stars](https://badgen.net/github/stars/ThisIsCosine/AlpsBench?icon=github) |
| 2026.03 | [MemoryCD: Benchmarking Long-Context User Memory of LLM Agents for Lifelong Cross-Domain Personalization](https://arxiv.org/abs/2603.25973) | University of Illinois Chicago | Lifelong Agent @ ICLR 2026 | [AgentMemoryWorld/MemoryCD](https://github.com/AgentMemoryWorld/MemoryCD) <br> ![GitHub stars](https://badgen.net/github/stars/AgentMemoryWorld/MemoryCD?icon=github) |
| 2026.03 | [LMEB: Long-horizon Memory Embedding Benchmark](https://arxiv.org/abs/2603.12572) | Harbin Institute of Technology / KaLM-Embedding | arXiv | [KaLM-Embedding/LMEB](https://github.com/KaLM-Embedding/LMEB) <br> ![GitHub stars](https://badgen.net/github/stars/KaLM-Embedding/LMEB?icon=github) |
| 2026.03 | [LifeBench: A Benchmark for Long-Horizon Multi-Source Memory](https://arxiv.org/abs/2603.03781) | Nanjing University / Huawei Technologies | arXiv | [1754955896/LifeBench](https://github.com/1754955896/LifeBench) <br> ![GitHub stars](https://badgen.net/github/stars/1754955896/LifeBench?icon=github) |
| 2026.03 | [According to Me: Long-Term Personalized Referential Memory QA (ATM-Bench)](https://arxiv.org/abs/2603.01990) | University of Cambridge | arXiv | [JingbiaoMei/ATM-Bench](https://github.com/JingbiaoMei/ATM-Bench) <br> ![GitHub stars](https://badgen.net/github/stars/JingbiaoMei/ATM-Bench?icon=github) |
| 2026.03 | RealPref: A Realistic Benchmark for User Preference Learning in Large Language Models | Preference Learning Research | arXiv | - |
| 2026.03 | BenchPreS: Benchmarking Preference Selectivity for Long-Term User Personalization | Personalization Research | arXiv | - |
| 2026.02 | [ES-MemEval: Benchmarking Conversational Agents on Personalized Long-Term Emotional Support](https://arxiv.org/abs/2602.01885) | Tongji University | WWW 2026 | [slptongji/ES-MemEval](https://github.com/slptongji/ES-MemEval) <br> ![GitHub stars](https://badgen.net/github/stars/slptongji/ES-MemEval?icon=github) |
| 2026.01 | [Mem-Gallery: Benchmarking Multimodal Long-Term Conversational Memory for MLLM Agents](https://arxiv.org/abs/2601.03515) | UIUC / MIT-IBM Watson AI Lab / Stony Brook / BNL | arXiv | [YuanchenBei/Mem-Gallery](https://github.com/YuanchenBei/Mem-Gallery) <br> ![GitHub stars](https://badgen.net/github/stars/YuanchenBei/Mem-Gallery?icon=github) |
| 2026.01 | [KnowMe-Bench: Benchmarking Person Understanding for Lifelong Digital Companions](https://arxiv.org/abs/2601.04745) | UCAS | arXiv | [QuantaAlpha/KnowMeBench](https://github.com/QuantaAlpha/KnowMeBench) <br> ![GitHub stars](https://badgen.net/github/stars/QuantaAlpha/KnowMeBench?icon=github) |
| 2025.12 | [PERSONAMEM-V2: Towards Personalized Intelligence via Learning Implicit User Personas and Agentic Memory](https://arxiv.org/abs/2512.06688) | University of Pennsylvania | arXiv | [bowen-upenn/PersonaMem-v2](https://github.com/bowen-upenn/PersonaMem-v2) <br> ![GitHub stars](https://badgen.net/github/stars/bowen-upenn/PersonaMem-v2?icon=github) |
| 2025.06 | [FingerTip 20K: A Benchmark for Proactive and Personalized Mobile LLM Agents](https://arxiv.org/abs/2507.21071) | Tsinghua University (FIB Lab) | ICLR 2026 | [tsinghua-fib-lab/FingerTip-20K](https://github.com/tsinghua-fib-lab/FingerTip-20K) <br> ![GitHub stars](https://badgen.net/github/stars/tsinghua-fib-lab/FingerTip-20K?icon=github) |
| 2025.06 | [PersonaFeedback: A Large-scale Human-annotated Benchmark For Personalization](https://arxiv.org/abs/2506.12915) | UESTC / OPPO | arXiv | - |
| 2025.06 | [LaMP-QA: A Benchmark for Personalized Long-form Question Answering](https://arxiv.org/abs/2506.00137) | UMass Amherst | EMNLP 2025 | [LaMP-Benchmark/LaMP-QA](https://github.com/LaMP-Benchmark/LaMP-QA) <br> ![GitHub stars](https://badgen.net/github/stars/LaMP-Benchmark/LaMP-QA?icon=github) |
| 2025.04 | [Know Me, Respond to Me: Benchmarking LLMs for Dynamic User Profiling and Personalized Responses at Scale (PERSONAMEM)](https://arxiv.org/abs/2504.14225) | University of Pennsylvania | COLM 2025 | [bowen-upenn/PersonaMem](https://github.com/bowen-upenn/PersonaMem) <br> ![GitHub stars](https://badgen.net/github/stars/bowen-upenn/PersonaMem?icon=github) |
| 2024.10 | [LONGMEMEVAL: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813) | UCLA / Tencent AI Lab | ICLR 2025 | [xiaowu0162/LongMemEval](https://github.com/xiaowu0162/LongMemEval) <br> ![GitHub stars](https://badgen.net/github/stars/xiaowu0162/LongMemEval?icon=github) |
| 2024.07 | [LongLaMP: A Benchmark for Personalized Long-form Text Generation](https://arxiv.org/abs/2407.11016) | Adobe Research / UMass Amherst / University of Oregon | arXiv | [Hugging Face Dataset](https://huggingface.co/datasets/LongLaMP/LongLaMP) |
| 2024.02 | [Evaluating Very Long-Term Conversational Memory of LLM Agents (LoCoMo)](https://arxiv.org/abs/2402.17753) | UNC Chapel Hill / Snap Inc. | ACL 2024 | [snap-research/locomo](https://github.com/snap-research/locomo) <br> ![GitHub stars](https://badgen.net/github/stars/snap-research/locomo?icon=github) |
| 2023.04 | [LaMP: When Large Language Models Meet Personalization](https://arxiv.org/abs/2304.11406) | UMass Amherst / Google Research | ACL 2024 | [LaMP-Benchmark/LaMP](https://github.com/LaMP-Benchmark/LaMP) <br> ![GitHub stars](https://badgen.net/github/stars/LaMP-Benchmark/LaMP?icon=github) |
<br>

---

## 📝 Notes & Contributing

If we missed any relevant work on memory, please feel free to open an issue or submit a pull request.
