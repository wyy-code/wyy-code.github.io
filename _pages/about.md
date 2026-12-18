---
permalink: /
title: ""
excerpt: "Yuanyi Wang is a PhD student at PolyU studying LLM post-training and evaluation. He leads the long-horizon post-training group for coding agents at InfiX-AI."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
.yw-profile {
  --yw-dark:#142b3c;
  --yw-text:#263d4c;
  --yw-link:#006967;
  --yw-muted:#526777;
  --yw-line:#d5e1e2;
  color:var(--yw-text);
  font:inherit;
  line-height:1.6;
  overflow-wrap:anywhere;
}
.yw-profile * { box-sizing:border-box; min-width:0; }
.yw-profile [id] { scroll-margin-top:5.8rem; }
.yw-profile .yw-jump { display:block; height:0; margin:0; padding:0; }
.yw-profile section { margin:0 0 2.15em; padding:0; }
.yw-profile #about-me, .yw-profile #news { margin-bottom:1.75em; }
.yw-profile h2, .yw-profile h3, .yw-profile h4 {
  color:var(--yw-dark); padding:0; border:0; margin:0;
  text-wrap:balance; line-height:1.32; text-transform:none;
}
.yw-profile h2 {
  font:600 1.65em/1.25 Georgia,"Times New Roman",serif;
  letter-spacing:-.02em; border-bottom:1px solid var(--yw-line);
  padding-bottom:.28em; margin-bottom:.56em;
}
.yw-profile h3 { font-size:1.08em; font-weight:700; margin:1em 0 .35em; }
.yw-profile p { font-size:1em; line-height:1.6; margin:0 0 .68em; text-wrap:pretty; }
.yw-profile strong { color:var(--yw-dark); font-weight:700; }
.yw-profile a, .yw-profile a:visited { color:var(--yw-link); text-decoration:none; }
.yw-profile a strong { color:inherit; }
.yw-profile a:hover, .yw-profile a:focus-visible { text-decoration:underline; text-underline-offset:.19em; }
.yw-profile a:focus-visible { outline:2px solid var(--yw-link); outline-offset:3px; }
.yw-profile .yw-links { display:flex; flex-wrap:wrap; align-items:baseline; gap:.3em 1.22em; font-size:.91em; font-weight:600; line-height:1.55; }
.yw-profile .yw-links a { display:inline-block; }
.yw-profile .yw-reading { margin-top:.8em; }
.yw-profile .yw-sections { margin:.15em 0 .65em; }
.yw-profile .yw-timeline { display:grid; gap:.54em; }
.yw-profile .yw-timeline>div { display:grid; grid-template-columns:5.25em minmax(0,1fr); gap:.9em; }
.yw-profile .yw-edu>div { grid-template-columns:7.3em minmax(0,1fr); }
.yw-profile .yw-timeline p { margin:0; line-height:1.55; }
.yw-profile .yw-timeline p+p { margin-top:.3em; }
.yw-profile .yw-timeline :is(span,time), .yw-profile .yw-time {
  color:var(--yw-muted); font-size:.9em; font-variant-numeric:tabular-nums; line-height:1.7;
}
.yw-profile .yw-timeline :is(span,time) { font-weight:600; }
.yw-profile .yw-position h3 { margin-bottom:.12em; }
.yw-profile .yw-position h3 span { color:var(--yw-muted); font-size:.92em; font-weight:500; display:inline-block; margin-left:.4em; }
.yw-profile .yw-time { margin-bottom:.42em; }
.yw-profile .yw-position+.yw-position { border-top:1px solid var(--yw-line); margin-top:1em; }
.yw-profile .yw-year { display:flex; align-items:center; gap:.75em; margin:1.18em 0 .14em; font-variant-numeric:tabular-nums; }
.yw-profile .yw-year:after { content:""; height:1px; background:var(--yw-line); flex:1; }
.yw-profile .yw-paper { padding:.88em 0; margin:0; }
.yw-profile .yw-paper+.yw-paper { border-top:1px solid var(--yw-line); }
.yw-profile h2+.yw-paper { padding-top:.05em; }
.yw-profile .yw-paper:last-child { padding-bottom:0; }
.yw-profile .yw-paper .yw-venue { font-size:.87em; font-weight:700; color:var(--yw-link); margin-bottom:.25em; line-height:1.5; }
.yw-profile .yw-venue span { display:inline-block; color:#7a500b; background:#fcf5e6; margin-left:.55em; padding:0 .38em; border-radius:3px; }
.yw-profile .yw-paper h3, .yw-profile .yw-paper h4 { font-size:1.04em; line-height:1.38; margin:0; font-weight:700; text-wrap:pretty; }
.yw-profile #publications .yw-paper h3 { font-size:1.1em; }
.yw-profile .yw-paper h3 a, .yw-profile .yw-paper h4 a { color:var(--yw-dark); }
.yw-profile .yw-authors { font-size:.9em; margin:.24em 0 0; line-height:1.5; color:var(--yw-muted); }
.yw-profile .yw-authors strong { white-space:nowrap; }
.yw-profile .yw-paper .yw-result { margin:.45em 0 0; font-size:.985em; line-height:1.56; }
.yw-profile .yw-paper .yw-links { margin-top:.48em; font-size:.87em; gap:.4em 1em; }
.yw-profile #infix-v1 { padding-left:1em; border-left:3px solid var(--yw-link); padding-bottom:.16em; margin-bottom:1em; }
.yw-profile .yw-top { font-size:.9em; font-weight:600; }
/* Keep the title, author list and result full width. On narrow screens the links follow the result. */
@media(min-width:761px) {
  .yw-profile .yw-paper { display:grid; grid-template-columns:minmax(0,1fr) auto; align-items:baseline; }
  .yw-profile .yw-paper>* { grid-column:1/-1; }
  .yw-profile .yw-paper .yw-venue { grid-area:1/1/2/2; padding-right:1em; }
  .yw-profile .yw-paper .yw-links { grid-area:1/2/2/3; justify-content:end; margin:0; }
}
@media(max-width:760px) {
  .yw-profile h2 { font-size:1.5em; }
  .yw-profile .yw-timeline>div { grid-template-columns:4.85em minmax(0,1fr); gap:.55em; }
  .yw-profile .yw-edu>div { display:block; }
  .yw-profile .yw-position h3 span { display:block; margin:.15em 0; }
  .yw-profile .yw-links, .yw-profile .yw-paper .yw-links { gap:.25em 1.05em; font-size:.93em; }
  .yw-profile .yw-links a, .yw-profile .yw-top { padding:.22em 0; }
  .yw-profile #infix-v1 { padding-left:.75em; }
  .yw-profile #publications .yw-paper h3 { font-size:1.065em; }
  .yw-profile .yw-paper .yw-links { margin-top:.32em; }
}
@media(max-width:400px) {
  .yw-profile #news .yw-timeline>div { display:block; }
  .yw-profile #news time { display:block; margin-bottom:.1em; }
}
@media print {
  .yw-profile .yw-paper, .yw-profile .yw-position { break-inside:avoid; }
  .yw-profile .yw-reading, .yw-profile .yw-top, .yw-profile .yw-sections { display:none; }
}
</style>

<div class="yw-profile" lang="en">
<span class="yw-jump" id="-about-me"></span>
<section id="about-me" aria-labelledby="yw-about">
  <h2 id="yw-about">About me</h2>
  <p>I am a PhD student in Computer Science at <a href="https://www.polyu.edu.hk/comp/">The Hong Kong Polytechnic University</a>, advised by <a href="https://www.polyu.edu.hk/comp/people/academic-staff/prof-yang-hongxia/">Prof. Hongxia Yang</a>.</p>
  <p>At <a href="https://infix.io/">InfiX-AI</a>, I lead the <strong>long-horizon post-training group</strong> within the coding agent team. We trained <a href="#infix-v1"><strong>InfiX-V1</strong></a>, a 209B-parameter MoE model with 14B active parameters per token, to make coordinated changes across a codebase without breaking existing functionality.</p>
  <span class="yw-jump" id="yw-research"></span>
  <p id="research">My research focuses on <strong>LLM post-training and evaluation</strong>. I study which teacher signals help models learn during <a href="#ta-opd">on-policy distillation</a> and how models can <a href="#gcwm">retain earlier skills</a> as they acquire new ones.</p>
  <div class="yw-links yw-reading">
    <a href="#publications">Selected work</a>
    <a href="#research-experience">Experience</a>
    <a href="#other-publications">More publications</a>
    {% assign yw_cv = site.static_files | where: 'path', '/files/Yuanyi_Wang_CV.pdf' | first %}
    {% if yw_cv %}<a href="{{ yw_cv.path | relative_url }}">CV (PDF)</a>{% endif %}
  </div>
</section>

<span class="yw-jump" id="-news"></span>
<section id="news" aria-labelledby="yw-news">
  <h2 id="yw-news">News</h2>
  <div class="yw-timeline">
    <div>
      <time datetime="2026-12">Dec 2026</time>
      <div>
        <p>We released <a href="https://infix.io/news/infix-v1-launch">InfiX-V1</a>, along with the <a href="https://arxiv.org/abs/2611.41324">technical report</a> and <a href="https://huggingface.co/InfiX-ai/InfiX-V1-base">base model weights</a>.</p>
        <p><a href="#smat">SMAT</a> and <a href="#e-pmq">E-PMQ</a> were accepted at ICLR 2027.</p>
      </div>
    </div>
    <div><time datetime="2026-09">Sep 2026</time><p><a href="#featcal">FeatCal</a> (Spotlight), <a href="#gcwm">Geometry Conflict</a>, and <a href="#npcbench">NPCBench</a> were accepted at NeurIPS 2026.</p></div>
    <div><time datetime="2026-05">May 2026</time><p>Our paper on <a href="#scaling">scaling laws for model merging</a> was accepted at ICML 2026.</p></div>
  </div>
</section>

<span class="yw-jump" id="-publications"></span>
<span class="yw-jump" id="selected-work"></span>
<span class="yw-jump" id="-selected-publications--projects"></span>
<section id="publications" aria-labelledby="yw-selected">
  <h2 id="yw-selected">Selected work</h2>
  <article class="yw-paper" id="infix-v1">
    <div class="yw-venue">Technical report · 2026</div>
    <h3 id="infix-v1-title"><a href="https://arxiv.org/abs/2611.41324">InfiX-V1: New Progressive Training Paradigm towards Cost-Efficient Frontier Intelligence</a></h3>
    <div class="yw-authors">InfiX AI, Botao Yang, Cheng Li, Chenghao Zhang, …, <strong>Yuanyi Wang</strong>, …, Jianmin Wu, Hongxia Yang</div>
    <p class="yw-result">I led the design of the post-training recipe for long-horizon coding tasks. My group generated and curated agent trajectories for supervised fine-tuning. <a href="https://infix.io/research/InfiX-V1">InfiX-V1-preview</a> scored <strong>69.03 on DeepSWE-v1.1</strong>.</p>
    <div class="yw-links" role="group" aria-labelledby="infix-v1-title">
      <a href="https://arxiv.org/abs/2611.41324">Report</a>
      <a href="https://huggingface.co/InfiX-ai/InfiX-V1-base">Base model</a>
      <a href="https://infix.io/research/InfiX-V1">Results</a>
    </div>
  </article>

  <article class="yw-paper" id="gcwm">
    <div class="yw-venue">NeurIPS 2026</div>
    <h3 id="gcwm-title"><a href="https://arxiv.org/abs/2605.09608">Geometry Conflict: Explaining and Controlling Forgetting in LLM Continual Post-Training</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yifan Yang, Su Lu, Yanggan Gu, Pengkai Wang, Wenjun Wang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Jialun Cao, Shing-Chi Cheung, Hongxia Yang</div>
    <p class="yw-result">We found that misalignment between a new update and the model’s current parameter geometry predicts forgetting. GCWM uses this signal to guide updates, improving retention across Qwen3 models (0.6B–14B) without replaying earlier training data.</p>
    <div class="yw-links" role="group" aria-labelledby="gcwm-title">
      <a href="https://arxiv.org/abs/2605.09608">Paper</a>
      <a href="https://github.com/wyy-code/GCWM">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="ta-opd">
    <div class="yw-venue">Preprint · 2026</div>
    <h3 id="ta-opd-title"><a href="https://arxiv.org/abs/2605.26844">Not All Disagreement Is Learnable: Token Teachability in On-Policy Distillation</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Su Lu, Yanggan Gu, Pengkai Wang, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang</div>
    <p class="yw-result">TA-OPD selects token positions where the teacher assigns substantial probability mass to the student’s top candidates. With a GRPO-trained Qwen3-8B teacher and a Qwen3-4B student, distilling on <strong>5% of response tokens</strong> raised the average score across six benchmarks from <strong>53.71</strong> (all tokens) to <strong>57.35</strong>.</p>
    <div class="yw-links" role="group" aria-labelledby="ta-opd-title">
      <a href="https://arxiv.org/abs/2605.26844">Paper</a>
      <a href="https://github.com/wyy-code/TA-OPD">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="scaling">
    <div class="yw-venue">ICML 2026</div>
    <h3 id="scaling-title"><a href="https://proceedings.mlr.press/v306/wang26bl.html">Model Merging Scaling Laws in Large Language Models</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yanggan Gu, Yiming Zhang, Qi Zhou, Zhaoyi Yan, Congkai Xie, Xinyao Wang, Jianbo Yuan, Hongxia Yang</div>
    <p class="yw-result">We found diminishing returns as more experts are merged. Our scaling law predicts cross-entropy from model size and expert count, allowing us to estimate the gain from adding another expert.</p>
    <div class="yw-links" role="group" aria-labelledby="scaling-title">
      <a href="https://arxiv.org/abs/2509.24244">Paper</a>
      <a href="https://proceedings.mlr.press/v306/wang26bl.html">Proceedings</a>
      <a href="https://github.com/InfiXAI/Merging-Scaling-Law">Code</a>
      <a href="https://huggingface.co/collections/InfiX-ai/scaling-law">Models</a>
    </div>
  </article>

  <article class="yw-paper" id="infigfusion">
    <div class="yw-venue">NeurIPS 2025</div>
    <h3 id="infigfusion-title"><a href="https://arxiv.org/abs/2505.13893">InfiGFusion: Graph-on-Logits Distillation via Efficient Gromov-Wasserstein for Model Fusion</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Zhaoyi Yan, Yiming Zhang, Qi Zhou, Yanggan Gu, Fei Wu, Hongxia Yang</div>
    <p class="yw-result">InfiGFusion represents relationships between vocabulary items as a graph built from each teacher’s logits. We distilled these relationships from multiple teachers into a single <a href="https://huggingface.co/InfiX-ai/InfiGFusion-14B">14B model</a>.</p>
    <div class="yw-links" role="group" aria-labelledby="infigfusion-title">
      <a href="https://arxiv.org/abs/2505.13893">Paper</a>
      <a href="https://huggingface.co/InfiX-ai/InfiGFusion-14B">Model</a>
    </div>
  </article>
</section>

<span class="yw-jump" id="-research-experience"></span>
<span class="yw-jump" id="-internships"></span>
<span class="yw-jump" id="internships"></span>
<span class="yw-jump" id="experience"></span>
<section id="research-experience" aria-labelledby="yw-industry">
  <h2 id="yw-industry">Research experience</h2>
  <div class="yw-position">
    <h3><a href="https://infix.io/">InfiX-AI</a> <span>Researcher, Coding Agent Team</span></h3>
    <div class="yw-time">Mar 2025 – Present · Guangdong, China</div>
    <p>I oversee data curation, training, and evaluation for long-horizon coding tasks. My group runs experiments in supervised fine-tuning, reinforcement learning, and on-policy distillation. We test whether a single patch satisfies all requirements of a task, including those that span multiple files.</p>
    <p>In our evaluation, the coding specialist model scored <strong>76.2 on DeepSWE</strong> before multi-teacher on-policy distillation.</p>
  </div>
  <div class="yw-position">
    <h3>Huawei 2012 Lab <span>Machine Learning Research Intern</span></h3>
    <div class="yw-time">Nov 2023 – Jan 2025 · Guangdong, China</div>
    <p>I combined OCR, retrieval, and an LLM to extract CPU and GPU specifications from technical manuals. Deployed on Huawei Cloud, the system achieved <strong>over 90% accuracy</strong> and reduced manual work from <strong>4 to 1.5 person-days</strong>.</p>
    <p>For Huawei SignalTest, I developed a <a href="#madga">graph-based anomaly detector</a> for multivariate time series. It achieved <strong>98.7% accuracy with 70 ms latency</strong>. My work on <a href="#tfp">entity alignment</a> reduced the time needed to build multimodal equipment knowledge graphs from two person-days to one.</p>
  </div>
</section>

<section id="other-publications" aria-labelledby="yw-more">
  <h2 id="yw-more">More publications</h2>
  <div class="yw-links yw-sections"><a href="#pub-2027">2027</a><a href="#pub-2026">2026</a><a href="#pub-2025">2025</a><a href="#pub-2024">2024</a><a href="#preprints">Workshop &amp; preprints</a><a href="https://scholar.google.com/citations?user=kmbs6HIAAAAJ">Google Scholar</a></div>
  <h3 class="yw-year" id="pub-2027">2027</h3>
  <article class="yw-paper" id="smat">
    <div class="yw-venue">ICLR 2027 <span>Co-first author</span></div>
    <h4 id="smat-title"><a href="https://arxiv.org/abs/2609.33437">SMAT: Simple and Efficient Merge-Aware Training</a></h4>
    <div class="yw-authors">Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhen Li, Shuo Cai, Yuhang Liu, Junzhuo Li, Zihao Wang, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="smat-title">
      <a href="https://arxiv.org/abs/2609.33437">Paper</a>
      <a href="https://github.com/egangu/smat">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="e-pmq">
    <div class="yw-venue">ICLR 2027</div>
    <h4 id="e-pmq-title"><a href="https://arxiv.org/abs/2605.16882">E-PMQ: Expert-Guided Post-Merge Quantization with Merged-Weight Anchoring</a></h4>
    <div class="yw-authors">Wenjun Wang, Yanggan Gu, Shuo Cai, <strong>Yuanyi Wang</strong>, Pengkai Wang, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="e-pmq-title">
      <a href="https://arxiv.org/abs/2605.16882">Paper</a>
      <a href="https://github.com/wwjzhy/E-PMQ">Code</a>
    </div>
  </article>

  <h3 class="yw-year" id="pub-2026">2026</h3>
  <article class="yw-paper" id="featcal">
    <div class="yw-venue">NeurIPS 2026 <span>Spotlight</span></div>
    <h4 id="featcal-title"><a href="https://arxiv.org/abs/2605.13030">FeatCal: Feature Calibration for Post-Merging Models</a></h4>
    <div class="yw-authors">Yanggan Gu, Shuo Cai, Zihao Wang, Wenjun Wang, <strong>Yuanyi Wang</strong>, Pengkai Wang, Sirui Huang, Su Lu, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="featcal-title">
      <a href="https://arxiv.org/abs/2605.13030">Paper</a>
      <a href="https://github.com/egangu/featcal">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="npcbench">
    <div class="yw-venue">NeurIPS 2026 · Evaluations and Datasets Track</div>
    <h4 id="npcbench-title"><a href="https://arxiv.org/abs/2611.08369">NPCBench: A Clinical Apprenticeship Benchmark for Multimodal Care-Pathway Reasoning in Nasopharyngeal Carcinoma</a></h4>
    <div class="yw-authors">Pengkai Wang, Wei-Wei Zhang, Yan Li, Min Tang, Zhitian Hou, Zeyu Liu, Guanghao Zhu, <strong>Yuanyi Wang</strong>, Yanggan Gu, Wenjun Wang, Minheng Ni, Congkai Xie, Zhijie Sang, Jianmin Wu, Ying Sun, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="npcbench-title">
      <a href="https://arxiv.org/abs/2611.08369">Paper</a>
    </div>
  </article>

  <article class="yw-paper" id="fusion-survey">
    <div class="yw-venue">Findings of EMNLP 2026 <span>Co-first author</span></div>
    <h4 id="fusion-survey-title"><a href="https://aclanthology.org/2026.findings-emnlp.722/">From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models</a></h4>
    <div class="yw-authors">Shuo Cai, Yanggan Gu, Zihao Wang, <strong>Yuanyi Wang</strong>, Yibo Yan, Wenjun Wang, Yuhang Liu, Guanghao Zhu, Sirui Huang, Ming Li, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="fusion-survey-title">
      <a href="https://arxiv.org/abs/2609.19553">Paper</a>
      <a href="https://aclanthology.org/2026.findings-emnlp.722/">Proceedings</a>
    </div>
  </article>

  <h3 class="yw-year" id="pub-2025">2025</h3>
  <article class="yw-paper" id="infifpo">
    <div class="yw-venue">NeurIPS 2025 <span>Spotlight</span></div>
    <h4 id="infifpo-title"><a href="https://arxiv.org/abs/2505.13878">InfiFPO: Implicit Model Fusion via Preference Optimization in Large Language Models</a></h4>
    <div class="yw-authors">Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhaoyi Yan, Yiming Zhang, Qi Zhou, Fei Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="infifpo-title">
      <a href="https://arxiv.org/abs/2505.13878">Paper</a>
      <a href="https://github.com/InfiXAI/InfiFPO">Code</a>
      <a href="https://huggingface.co/InfiX-ai/InfiFPO-14B">Model</a>
    </div>
  </article>

  <article class="yw-paper" id="tfp">
    <div class="yw-venue">Findings of NAACL 2025</div>
    <h4 id="tfp-title"><a href="https://aclanthology.org/2025.findings-naacl.255/">Rethinking Smoothness for Fast and Adaptable Entity Alignment Decoding</a></h4>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Han Li, Haifeng Sun, Lei Zhang, Bo He, Wei Tang, Tianhao Yan, Qi Qi, Jingyu Wang</div>
    <div class="yw-links" role="group" aria-labelledby="tfp-title">
      <a href="https://arxiv.org/abs/2401.12798">Paper</a>
      <a href="https://aclanthology.org/2025.findings-naacl.255/">Proceedings</a>
      <a href="https://github.com/wyy-code/TFP">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="pipea">
    <div class="yw-venue">ACM TKDD 2025</div>
    <h4 id="pipea-title"><a href="https://doi.org/10.1145/3742436">Understanding and Guiding Weakly Supervised Entity Alignment with Potential Isomorphism Propagation</a></h4>
    <div class="yw-authors">Haifeng Sun, <strong>Yuanyi Wang</strong>, Han Li, Wei Tang, Zirui Zhuang, Qi Qi, Jingyu Wang</div>
    <div class="yw-links" role="group" aria-labelledby="pipea-title">
      <a href="https://doi.org/10.1145/3742436">Paper</a>
      <a href="https://github.com/wyy-code/PipEA">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="nexus">
    <div class="yw-venue">Nexus 2025</div>
    <h4 id="nexus-title"><a href="https://www.cell.com/nexus/pdf/S2950-1601(25)00049-X.pdf">Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions</a></h4>
    <div class="yw-authors">Qi Zhou, Yiming Zhang, Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhijie Sang, Zhaoyi Yan, Zhen Li, Shengyu Zhang, Fei Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="nexus-title">
      <a href="https://www.cell.com/nexus/pdf/S2950-1601(25)00049-X.pdf">Paper</a>
    </div>
  </article>

  <h3 class="yw-year" id="pub-2024">2024</h3>
  <article class="yw-paper" id="madga">
    <div class="yw-venue">ICDM 2024</div>
    <h4 id="madga-title"><a href="https://arxiv.org/abs/2410.08877">Interdependency Matters: Graph Alignment for Multivariate Time Series Anomaly Detection</a></h4>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Haifeng Sun, Chengsen Wang, Mengde Zhu, Jingyu Wang, Wei Tang, Qi Qi, Zirui Zhuang, Jianxin Liao</div>
    <div class="yw-links" role="group" aria-labelledby="madga-title">
      <a href="https://arxiv.org/abs/2410.08877">Paper</a>
      <a href="https://github.com/wyy-code/MADGA">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="desalign">
    <div class="yw-venue">ICDE 2024</div>
    <h4 id="desalign-title"><a href="https://arxiv.org/abs/2401.17859">Towards Semantic Consistency: Dirichlet Energy Driven Robust Multi-Modal Entity Alignment</a></h4>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Haifeng Sun, Jiabo Wang, Jingyu Wang, Wei Tang, Qi Qi, Shaoling Sun, Jianxin Liao</div>
    <div class="yw-links" role="group" aria-labelledby="desalign-title">
      <a href="https://arxiv.org/abs/2401.17859">Paper</a>
      <a href="https://github.com/wyy-code/DESAlign">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="pmmea">
    <div class="yw-venue">ICMR 2024 <span>Best Paper Candidate</span></div>
    <h4 id="pmmea-title"><a href="https://dl.acm.org/doi/10.1145/3652583.3658085">Multi-modal Entity Alignment via Position-enhanced Multi-label Propagation</a></h4>
    <div class="yw-authors">Wei Tang, <strong>Yuanyi Wang</strong></div>
    <div class="yw-links" role="group" aria-labelledby="pmmea-title">
      <a href="https://dl.acm.org/doi/10.1145/3652583.3658085">Paper</a>
      <a href="https://github.com/OceanTangWei/PMMEA">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="logexpert">
    <div class="yw-venue">ICSE 2024 · NIER</div>
    <h4 id="logexpert-title"><a href="https://dl.acm.org/doi/abs/10.1145/3639476.3639773">LogExpert: Log-based Recommended Resolutions Generation using Large Language Model</a></h4>
    <div class="yw-authors">Jiabo Wang, Guojun Chu, Jingyu Wang, Haifeng Sun, Qi Qi, <strong>Yuanyi Wang</strong>, Ji Qi, Jianxin Liao</div>
    <div class="yw-links" role="group" aria-labelledby="logexpert-title">
      <a href="https://dl.acm.org/doi/abs/10.1145/3639476.3639773">Paper</a>
    </div>
  </article>
</section>

<section id="preprints" aria-labelledby="yw-preprints">
  <h2 id="yw-preprints">Workshop paper &amp; preprints</h2>
  <article class="yw-paper" id="access-sets">
    <div class="yw-venue">ICML 2026 Workshop on Weight-Space Symmetries</div>
    <h3 id="access-sets-title"><a href="https://arxiv.org/abs/2605.29489">Access Sets Matter: Budgeting Expert Reads for Scalable Weight-Space Model Merging</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yanggan Gu, Su Lu, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="access-sets-title">
      <a href="https://arxiv.org/abs/2605.29489">Paper</a>
      <a href="https://github.com/wyy-code/mergepipe">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="mergepipe">
    <div class="yw-venue">Preprint · 2026</div>
    <h3 id="mergepipe-title"><a href="https://arxiv.org/abs/2602.13273">MergePipe: A Budget-Aware Parameter Management System for Scalable LLM Merging</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yanggan Gu, Zihao Wang, Kunxi Li, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="mergepipe-title">
      <a href="https://arxiv.org/abs/2602.13273">Paper</a>
      <a href="https://github.com/wyy-code/mergepipe">Code</a>
    </div>
  </article>

  <article class="yw-paper" id="pde">
    <div class="yw-venue">Preprint · 2026 <span>Co-first author</span></div>
    <h3 id="pde-title"><a href="https://arxiv.org/abs/2605.14546">Discovering Physical Directions in Weight Space: Composing Neural PDE Experts</a></h3>
    <div class="yw-authors">Pengkai Wang, Pengwei Liu, <strong>Yuanyi Wang</strong>, Guanyu Chen, Xingyu Ren, Xiaolong Li, Zhongkai Hao, Yuting Kong, Qixin Zhang, Dong Ni</div>
    <div class="yw-links" role="group" aria-labelledby="pde-title">
      <a href="https://arxiv.org/abs/2605.14546">Paper</a>
    </div>
  </article>
</section>

<span class="yw-jump" id="-educations"></span>
<span class="yw-jump" id="-education"></span>
<span class="yw-jump" id="educations"></span>
<section id="education" aria-labelledby="yw-education">
  <h2 id="yw-education">Education</h2>
  <div class="yw-timeline yw-edu">
    <div><span>2025 – Present</span><p><strong>The Hong Kong Polytechnic University</strong><br>PhD student in Computer Science, Department of Computing<br>Advised by <a href="https://www.polyu.edu.hk/comp/people/academic-staff/prof-yang-hongxia/">Prof. Hongxia Yang</a></p></div>
    <div><span>2022 – 2025</span><p><strong>Beijing University of Posts and Telecommunications</strong><br>Graduate studies, State Key Laboratory of Networking and Switching Technology<br>Advised by <a href="https://jericwang.github.io/">Prof. Jingyu Wang</a></p></div>
    <div><span>2018 – 2022</span><p><strong>Beijing University of Posts and Telecommunications</strong><br>BS in Applied Mathematics, College of Science</p></div>
  </div>
</section>

<span class="yw-jump" id="-honors-and-awards"></span>
<span class="yw-jump" id="honors-and-awards"></span>
<span class="yw-jump" id="-selected-honors-and-awards"></span>
<span class="yw-jump" id="awards"></span>
<section id="honors" aria-labelledby="yw-honors">
  <h2 id="yw-honors">Selected honors &amp; awards</h2>
  <div class="yw-timeline">
    <div><span>2025</span><p>Outstanding Thesis Award and Outstanding Postgraduate of Beijing</p></div>
    <div><span>2024</span><p>National Scholarship and <a href="#pmmea">Best Paper Candidate</a> at ACM ICMR</p></div>
    <div><span>2022</span><p>Outstanding Graduate of Beijing</p></div>
    <div><span>2021</span><p>Star of Youth Studies, awarded to ten BUPT students each year</p></div>
  </div>
</section>

<section id="academic-service" aria-labelledby="yw-service">
  <h2 id="yw-service">Academic service</h2>
  <p>I have reviewed for ICLR, NeurIPS, ICML, The Web Conference, ACL, <em>IEEE Transactions on Neural Networks and Learning Systems</em>, and <em>SoftwareX</em>.</p>
</section>

<section id="outside-research" aria-labelledby="yw-outside">
  <h2 id="yw-outside">Outside research</h2>
  <p>I competed in the hammer throw for BUPT’s track and field team and placed fifth in Beijing’s amateur division. I also enjoy basketball, table tennis, badminton, and strength training.</p>
  <a class="yw-top" href="#about-me">Back to top ↑</a>
</section>
</div>
