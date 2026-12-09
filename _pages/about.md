---
permalink: /
title: ""
excerpt: "Yuanyi Wang — LLM post-training, long-horizon coding agents, and efficient knowledge transfer."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class="anchor" id="about-me"></span>

# 👋 About Me

I am a Ph.D. student in Computer Science at The Hong Kong Polytechnic University (PolyU), advised by [Prof. Hongxia Yang](https://www4.comp.polyu.edu.hk/~hongxyang/).

My research focuses on **LLM post-training and long-horizon agents**, with an emphasis on coding and software engineering. I study how models acquire new capabilities, retain existing ones, and apply them reliably over extended interactions. My current work spans **agent training and evaluation, on-policy distillation, and continual post-training**.

At [InfiX-AI](https://infix.io/), I lead the long-horizon post-training group within the coding agent team. I led this effort for [**InfiX-V1**](https://arxiv.org/abs/2611.41324), a 209B-parameter mixture-of-experts (MoE) model with 14B active parameters.

## Research Focus

- **Long-horizon agent learning.** Training coding agents to complete complex software engineering tasks, with an interest in reinforcement learning and distillation for learning from extended interactions.
- **Knowledge transfer and capability retention.** Understanding which teacher signals models can learn from and how to acquire new capabilities while preserving existing ones. This builds on my work in model fusion and merging.
- **Agent evaluation.** Evaluating whether coding agents can jointly satisfy interdependent requirements in repository-level tasks, and analyzing the gap between partial progress and complete task resolution.

# 🔥 News

- **Dec 2026** — We released [**InfiX-V1**](https://infix.io/research/InfiX-V1), a 209B-A14B MoE model. I led its long-horizon coding agent post-training. [[Technical Report]](https://arxiv.org/abs/2611.41324) [[Base Model]](https://huggingface.co/InfiX-ai/InfiX-V1-base)
- **Sep 2026** — Three papers were accepted to NeurIPS 2026: [Geometry Conflict](https://arxiv.org/abs/2605.09608), [FeatCal](https://arxiv.org/abs/2605.13030) (**Spotlight**), and [NPCBench](https://arxiv.org/abs/2611.08369).
- **May 2026** — [Model Merging Scaling Laws in Large Language Models](https://arxiv.org/abs/2509.24244) was accepted to ICML 2026.
- **2025** — [InfiGFusion](https://arxiv.org/abs/2505.13893) and [InfiFPO](https://arxiv.org/abs/2505.13878) were accepted to NeurIPS 2025. We also released [InfiGFusion-14B](https://huggingface.co/InfiX-ai/InfiGFusion-14B).

<span class="anchor" id="publications"></span>

# 📝 Selected Publications & Projects

<style>
:root {
  --pub-ink: #1f2937;
  --pub-muted: #5f6b7a;
  --pub-border: #e6eaf2;
  --pub-card: #ffffff;
  --pub-card-soft: #f8fbff;
  --pub-blue: #2f6fdf;
  --pub-blue-soft: #eaf2ff;
  --pub-gold: #9a6700;
  --pub-gold-soft: #fff6d7;
  --pub-red: #a33a3a;
  --pub-red-soft: #fff0f0;
}

.pub-nav {
  display: inline-flex;
  align-items: center;
  gap: 0.42rem;
  margin: 0.25rem 0 1.35rem 0;
  padding: 0.36rem 0.62rem;
  border: 1px solid var(--pub-border);
  border-radius: 999px;
  background: #fbfcff;
  color: var(--pub-muted);
  font-size: 0.88rem;
}

.pub-nav a {
  color: var(--pub-blue);
  font-weight: 700;
  text-decoration: none;
}

.pub-year {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  margin-top: 1.85rem;
  margin-bottom: 0.85rem;
  color: var(--pub-ink);
  font-size: 1.38rem;
  letter-spacing: -0.01em;
}

.pub-year::after {
  content: "";
  height: 1px;
  flex: 1;
  background: linear-gradient(90deg, var(--pub-border), rgba(230, 234, 242, 0));
}

.pub-card {
  position: relative;
  margin: 0.82rem 0 1rem 0;
  padding: 0.9rem 1rem 0.86rem 1rem;
  border: 1px solid var(--pub-border);
  border-left: 4px solid #cfe0ff;
  border-radius: 14px;
  background: var(--pub-card);
  box-shadow: 0 8px 22px rgba(28, 44, 74, 0.045);
  line-height: 1.48;
  transition: transform 0.16s ease, box-shadow 0.16s ease, border-color 0.16s ease;
}

.pub-card:hover {
  transform: translateY(-1px);
  border-color: #d7e2f5;
  box-shadow: 0 12px 28px rgba(28, 44, 74, 0.075);
}

.pub-card.featured {
  border-left-color: var(--pub-blue);
  background: linear-gradient(180deg, var(--pub-card-soft), #ffffff 74%);
}

.pub-topline {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.38rem;
  margin-bottom: 0.34rem;
}

.pub-venue,
.pub-badge {
  display: inline-flex;
  align-items: center;
  border-radius: 999px;
  font-size: 0.72rem;
  font-weight: 760;
  letter-spacing: 0.01em;
  line-height: 1;
  padding: 0.34rem 0.52rem;
  white-space: nowrap;
}

.pub-venue {
  background: var(--pub-blue-soft);
  color: #1f4e8c;
}

.pub-venue.preprint {
  background: var(--pub-red-soft);
  color: var(--pub-red);
}

.pub-badge {
  background: #f3f5f8;
  color: #536070;
}

.pub-badge.highlight {
  background: var(--pub-gold-soft);
  color: var(--pub-gold);
}

.pub-title-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.8rem;
}

.pub-title {
  color: var(--pub-ink);
  font-size: 1.02rem;
  font-weight: 760;
  letter-spacing: -0.006em;
  text-decoration: none;
}

.pub-title:hover {
  color: var(--pub-blue);
  text-decoration: none;
}

.pub-authors {
  margin-top: 0.3rem;
  color: var(--pub-muted);
  font-size: 0.91rem;
}

.pub-authors strong {
  color: var(--pub-ink);
  font-weight: 760;
}

.pub-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.42rem;
  margin-top: 0.54rem;
}

.pub-links a {
  display: inline-flex;
  align-items: center;
  padding: 0.28rem 0.54rem;
  border: 1px solid var(--pub-border);
  border-radius: 999px;
  background: #fff;
  color: #315f9f;
  font-size: 0.78rem;
  font-weight: 720;
  text-decoration: none;
}

.pub-links a:hover {
  border-color: #bcd0f5;
  background: #f7fbff;
  text-decoration: none;
}

.pub-summary {
  margin-top: 0.45rem;
  color: var(--pub-ink);
  font-size: 0.9rem;
}

.pub-nav a:focus-visible,
.pub-title:focus-visible,
.pub-links a:focus-visible {
  outline: 2px solid var(--pub-blue);
  outline-offset: 3px;
}

@media (prefers-reduced-motion: reduce) {
  .pub-card { transition: none; }
  .pub-card:hover { transform: none; }
}

@media (max-width: 640px) {
  .pub-nav {
    display: flex;
    flex-wrap: wrap;
    border-radius: 12px;
  }

  .pub-card {
    padding: 0.82rem 0.86rem;
    border-radius: 12px;
  }

  .pub-title-row {
    display: block;
  }
}
</style>

<div class="pub-nav">
  <a href="#selected-work">Selected Work</a>
  <span>·</span>
  <a href="#research-experience">Research Experience</a>
  <span>·</span>
  <a href="#other-publications">Other Publications</a>
</div>

<span class="anchor" id="selected-work"></span>

<div class="pub-card featured">
  <div class="pub-topline">
    <span class="pub-venue preprint">Technical Report · 2026</span>
    <span class="pub-badge highlight">209B-A14B MoE</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2611.41324">InfiX-V1: New Progressive Training Paradigm towards Cost-Efficient Frontier Intelligence</a>
  </div>
  <div class="pub-authors">
    Botao Yang, Cheng Li, Chenghao Zhang, &hellip;, <strong>Yuanyi Wang</strong>, &hellip;, Jianmin Wu, Hongxia Yang
  </div>
  <div class="pub-authors">
    <strong>My contribution:</strong> Led long-horizon coding agent post-training for InfiX-V1.
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2611.41324">Technical Report</a>
    <a href="https://infix.io/research/InfiX-V1">Project</a>
    <a href="https://huggingface.co/InfiX-ai/InfiX-V1-base">Base Model</a>
    <a href="https://infix.io/model">InfiX-V1-preview</a>
    <a href="https://infix.io/news/infix-v1-launch">Announcement</a>
  </div>
</div>

<div class="pub-card featured">
  <div class="pub-topline">
    <span class="pub-venue">NeurIPS 2026</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2605.09608">Geometry Conflict: Explaining and Controlling Forgetting in LLM Continual Post-Training</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Yifan Yang, Su Lu, Yanggan Gu, Pengkai Wang, Wenjun Wang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Jialun Cao, Shing-Chi Cheung, Hongxia Yang
  </div>
  <div class="pub-summary">Studies capability interference and retention in continual LLM post-training through task geometry.</div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2605.09608">Paper</a>
    <a href="https://github.com/wyy-code/GCWM">Code</a>
  </div>
</div>

<div class="pub-card featured">
  <div class="pub-topline">
    <span class="pub-venue preprint">Preprint · 2026</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2605.26844">Not All Disagreement Is Learnable: Token Teachability in On-Policy Distillation</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Su Lu, Yanggan Gu, Pengkai Wang, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang
  </div>
  <div class="pub-summary">Identifies learnable teacher signals for selective on-policy distillation.</div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2605.26844">Paper</a>
    <a href="https://github.com/wyy-code/TA-OPD">Code</a>
  </div>
</div>

<div class="pub-card featured">
  <div class="pub-topline">
    <span class="pub-venue">ICML 2026</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2509.24244">Model Merging Scaling Laws in Large Language Models</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Yanggan Gu, Yiming Zhang, Qi Zhou, Zhaoyi Yan, Congkai Xie, Xinyao Wang, Jianbo Yuan, Hongxia Yang
  </div>
  <div class="pub-summary">Characterizes how merging performance scales with model size and the number of experts.</div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2509.24244">Paper</a>
    <a href="https://github.com/InfiXAI/Merging-Scaling-Law">Code</a>
    <a href="https://huggingface.co/collections/InfiX-ai/scaling-law">Models</a>
  </div>
</div>

<div class="pub-card featured">
  <div class="pub-topline">
    <span class="pub-venue">NeurIPS 2025</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2505.13893">InfiGFusion: Graph-on-Logits Distillation via Efficient Gromov-Wasserstein for Model Fusion</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Zhaoyi Yan, Yiming Zhang, Qi Zhou, Yanggan Gu, Fei Wu, Hongxia Yang
  </div>
  <div class="pub-summary">Studies efficient transfer of complementary model capabilities through structured logit distillation.</div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2505.13893">Paper</a>
    <a href="https://huggingface.co/InfiX-ai/InfiGFusion-14B">Model</a>
  </div>
</div>

<span class="anchor" id="research-experience"></span>

# 💻 Research Experience

**[InfiX-AI](https://infix.io/) · Coding Agent Team**  
Mar. 2025 – Present · Guangdong, China

- Lead the long-horizon post-training group, developing coding agents for complex software engineering tasks.
- Led long-horizon coding agent post-training for [InfiX-V1](https://arxiv.org/abs/2611.41324) (209B total / 14B active parameters), spanning training data development, model training, and evaluation.

**Huawei 2012 Lab · Research Intern**  
Nov. 2023 – Jan. 2025 · Guangdong, China

<span class="anchor" id="other-publications"></span>

# Other Publications

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">NeurIPS 2026</span>
    <span class="pub-badge highlight">Spotlight</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2605.13030">FeatCal: Feature Calibration for Post-Merging Models</a>
  </div>
  <div class="pub-authors">
    Yanggan Gu, Shuo Cai, Zihao Wang, Wenjun Wang, <strong>Yuanyi Wang</strong>, Pengkai Wang, Sirui Huang, Su Lu, Jianmin Wu, Hongxia Yang
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2605.13030">Paper</a>
    <a href="https://github.com/egangu/featcal">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">NeurIPS 2026</span>
    <span class="pub-badge">Evaluations and Datasets Track</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2611.08369">NPCBench: A Clinical Apprenticeship Benchmark for Multimodal Care-Pathway Reasoning in Nasopharyngeal Carcinoma</a>
  </div>
  <div class="pub-authors">
    Pengkai Wang, Wei-Wei Zhang, Yan Li, Min Tang, Zhitian Hou, Zeyu Liu, Guanghao Zhu, <strong>Yuanyi Wang</strong>, Yanggan Gu, Wenjun Wang, Minheng Ni, Congkai Xie, Zhijie Sang, Jianmin Wu, Ying Sun, Hongxia Yang 
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2611.08369">Paper</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">Findings of EMNLP 2026</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2609.19553">From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models</a>
  </div>
  <div class="pub-authors">
    Shuo Cai, Yanggan Gu, Zihao Wang, <strong>Yuanyi Wang</strong>, Yibo Yan, Wenjun Wang, Yuhang Liu, Guanghao Zhu, Sirui Huang, Ming Li, Hongxia Yang
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2609.19553">Paper</a>
    <a href="https://aclanthology.org/2026.findings-emnlp.722/">Proceedings</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">ICML 2026 Workshop</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2605.29489">Access Sets Matter: Budgeting Expert Reads for Scalable Weight-Space Model Merging</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Yanggan Gu, Su Lu, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2605.29489">Paper</a>
    <a href="https://github.com/wyy-code/mergepipe">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue preprint">Preprint · 2026</span>
    <span class="pub-badge">Co-first author</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2605.14546">Discovering Physical Directions in Weight Space: Composing Neural PDE Experts</a>
  </div>
  <div class="pub-authors">
    Pengkai Wang, Pengwei Liu, <strong>Yuanyi Wang</strong>, Guanyu Chen, Xingyu Ren, Xiaolong Li, Zhongkai Hao, Yuting Kong, Qixin Zhang, Dong Ni
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2605.14546">Paper</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue preprint">Preprint · 2026</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2605.16882">E-PMQ: Expert-Guided Post-Merge Quantization with Merged-Weight Anchoring</a>
  </div>
  <div class="pub-authors">
    Wenjun Wang, Yanggan Gu, Shuo Cai, <strong>Yuanyi Wang</strong>, Pengkai Wang, Jianmin Wu, Hongxia Yang
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2605.16882">Paper</a>
    <a href="https://github.com/wwjzhy/E-PMQ">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue preprint">Preprint · 2026</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2602.13273">MergePipe: A Budget-Aware Parameter Management System for Scalable LLM Merging</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Yanggan Gu, Zihao Wang, Kunxi Li, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2602.13273">Paper</a>
    <a href="https://github.com/wyy-code/mergepipe">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">NeurIPS 2025</span>
    <span class="pub-badge highlight">Spotlight</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2505.13878">InfiFPO: Implicit Model Fusion via Preference Optimization in Large Language Models</a>
  </div>
  <div class="pub-authors">
    Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhaoyi Yan, Yiming Zhang, Qi Zhou, Fei Wu, Hongxia Yang
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2505.13878">Paper</a>
    <a href="https://github.com/InfiXAI/InfiFPO">Code</a>
    <a href="https://huggingface.co/InfiX-ai/InfiFPO-14B">Model</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">Nexus 2025</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://www.cell.com/nexus/pdf/S2950-1601(25)00049-X.pdf">Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions</a>
  </div>
  <div class="pub-authors">
    Qi Zhou, Yiming Zhang, Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhijie Sang, Zhaoyi Yan, Zhen Li, Shengyu Zhang, Fei Wu, Hongxia Yang
  </div>
  <div class="pub-links">
    <a href="https://www.cell.com/nexus/pdf/S2950-1601(25)00049-X.pdf">Paper</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">ACM TKDD 2025</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://doi.org/10.1145/3742436">Understanding and Guiding Weakly Supervised Entity Alignment with Potential Isomorphism Propagation</a>
  </div>
  <div class="pub-authors">
    Haifeng Sun, <strong>Yuanyi Wang</strong>, Han Li, Wei Tang, Zirui Zhuang, Qi Qi, Jingyu Wang
  </div>
  <div class="pub-links">
    <a href="https://doi.org/10.1145/3742436">Paper</a>
    <a href="https://github.com/wyy-code/PipEA">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">NAACL 2025</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2401.12798">Rethinking Smoothness for Fast and Adaptable Entity Alignment Decoding</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Han Li, Haifeng Sun, Lei Zhang, Bo He, Wei Tang, Tianhao Yan, Qi Qi, Jingyu Wang
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2401.12798">Paper</a>
    <a href="https://github.com/wyy-code/TFP">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">ICDM 2024</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2410.08877">Interdependency Matters: Graph Alignment for Multivariate Time Series Anomaly Detection</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Haifeng Sun, Chengsen Wang, Mengde Zhu, Jingyu Wang, Wei Tang, Qi Qi, Zirui Zhuang, Jianxin Liao
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2410.08877">Paper</a>
    <a href="https://github.com/wyy-code/MADGA">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">ICMR 2024</span>
    <span class="pub-badge highlight">Best Paper Candidate</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://dl.acm.org/doi/10.1145/3652583.3658085">Multi-modal Entity Alignment via Position-enhanced Multi-label Propagation</a>
  </div>
  <div class="pub-authors">
    Wei Tang, <strong>Yuanyi Wang</strong>
  </div>
  <div class="pub-links">
    <a href="https://dl.acm.org/doi/10.1145/3652583.3658085">Paper</a>
    <a href="https://github.com/OceanTangWei/PMMEA">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">ICDE 2024</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://arxiv.org/abs/2401.17859">Towards Semantic Consistency: Dirichlet Energy Driven Robust Multi-Modal Entity Alignment</a>
  </div>
  <div class="pub-authors">
    <strong>Yuanyi Wang</strong>, Haifeng Sun, Jiabo Wang, Jingyu Wang, Wei Tang, Qi Qi, Shaoling Sun, Jianxin Liao
  </div>
  <div class="pub-links">
    <a href="https://arxiv.org/abs/2401.17859">Paper</a>
    <a href="https://github.com/wyy-code/DESAlign">Code</a>
  </div>
</div>

<div class="pub-card">
  <div class="pub-topline">
    <span class="pub-venue">ICSE 2024</span>
  </div>
  <div class="pub-title-row">
    <a class="pub-title" href="https://dl.acm.org/doi/abs/10.1145/3639476.3639773">LogExpert: Log-based Recommended Resolutions Generation using Large Language Model</a>
  </div>
  <div class="pub-authors">
    Jiabo Wang, Guojun Chu, Jingyu Wang, Haifeng Sun, Qi Qi, <strong>Yuanyi Wang</strong>, Ji Qi, Jianxin Liao
  </div>
  <div class="pub-links">
    <a href="https://dl.acm.org/doi/abs/10.1145/3639476.3639773">Paper</a>
  </div>
</div>

# 📖 Education

- **Sep. 2025 – Present** — Ph.D. student in Computer Science, The Hong Kong Polytechnic University, Hong Kong
- **Sep. 2022 – Jun. 2025** — Graduate study, Beijing University of Posts and Telecommunications (BUPT), Beijing; State Key Laboratory of Networking and Switching Technology
- **Sep. 2018 – Jun. 2022** — B.S., Beijing University of Posts and Telecommunications (BUPT), Beijing

# 🔬 Academic Service

- **Conference reviewer:** ICLR, NeurIPS, ICML, The Web Conference (WWW), ACL
- **Journal reviewer:** SoftwareX, IEEE Transactions on Neural Networks and Learning Systems (TNNLS)

# 🎖 Selected Honors and Awards

- **2024** — Best Paper Candidate, ACM ICMR
- **Jun. 2025** — Outstanding Thesis Award
- **Jun. 2025** — Outstanding Postgraduate of Beijing
- **Nov. 2024** — National Scholarship
- **Sep. 2022** — Outstanding Graduate of Beijing
- **Dec. 2021** — Star of Youth Studies, awarded to 10 BUPT students each year

# 🏃 Outside Research

I was a member of BUPT's track and field team and placed fifth in the Beijing amateur division in the hammer throw. I also enjoy basketball, table tennis, badminton, and strength training.
