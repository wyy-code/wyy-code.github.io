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
/* Profile styling stays local to the home page. */
.yw-profile {
  --ink:#152f42; --copy:#2b4050; --muted:#536778; --teal:#006862;
  --line:#d8e4e5; --wash:#ecf6f4; --paper:#fff;
  color:var(--copy); font:inherit; line-height:1.58; overflow-wrap:anywhere;
}
.yw-profile * { box-sizing:border-box; min-width:0; }
.yw-profile [id] { scroll-margin-top:5.3rem; }
.yw-profile .yw-jump { display:block; height:0; margin:0; padding:0; }
.yw-profile section { margin:0 0 2.15em; padding:0; }
.yw-profile #about-me, .yw-profile #news { margin-bottom:1.68em; }
.yw-profile h2, .yw-profile h3, .yw-profile h4 { color:var(--ink); padding:0; border:0; margin:0; line-height:1.33; text-transform:none; }
.yw-profile h2 {
  display:flex; gap:.44em; align-items:center; margin-bottom:.55em;
  font:600 1.65em/1.3 Georgia,"Times New Roman",serif; letter-spacing:-.025em;
}
.yw-profile h2::after { content:""; flex:1; height:1px; background:var(--line); margin-left:.25em; }
.yw-profile .yw-icon { display:inline-block; width:1.1em; height:1.1em; vertical-align:-.18em; flex:none; }
.yw-profile h2 .yw-icon { width:.92em; height:.92em; color:var(--teal); stroke-width:1.75; }
.yw-profile p { font-size:1em; line-height:1.6; margin:0 0 .58em; text-wrap:pretty; }
.yw-profile strong { color:var(--ink); font-weight:700; }
.yw-profile a, .yw-profile a:visited { color:var(--teal); text-decoration:none; text-underline-offset:.19em; }
.yw-profile a strong { color:inherit; }
.yw-profile a:hover, .yw-profile a:focus-visible { text-decoration:underline; }
.yw-profile a:focus-visible, .yw-profile .yw-check:focus-visible + .yw-tools label { outline:2px solid var(--teal); outline-offset:3px; }
.yw-profile .yw-links { display:flex; flex-wrap:wrap; align-items:center; gap:.34em 1.08em; font-size:.89em; font-weight:600; line-height:1.45; }
.yw-profile .yw-links a, .yw-profile .yw-top, .yw-profile .yw-mode { display:inline-flex; gap:.38em; align-items:center; }
.yw-profile .yw-reading { gap:.6em; margin-top:.98em; }
.yw-profile .yw-reading a, .yw-profile .yw-mode {
  padding:.47em .86em; border:1px solid #d0e1e0; border-radius:7px;
  background:var(--paper); font-weight:600; text-decoration:none;
}
.yw-profile .yw-reading a:first-child { background:var(--teal); color:white; border-color:var(--teal); }
.yw-profile .yw-reading a:first-child:hover { background:#064f4c; }
.yw-profile .yw-reading a:not(:first-child):hover, .yw-profile .yw-mode:hover { background:var(--wash); border-color:#9ac5bf; }
/* Keep the role, company and model size in one place. */
.yw-profile .yw-highlight {
  display:grid; grid-template-columns:minmax(0,1fr) auto; gap:1.3em; align-items:center;
  background:linear-gradient(108deg,#f1f8f7,#e6f4f1);
  border:1px solid #c5e2dd; border-left:3px solid #188a80; border-radius:10px;
  margin:.9em 0 0; padding:1em 1.25em;
}
.yw-profile .yw-highlight p { margin:0; line-height:1.52; }
.yw-profile .yw-highlight p+p { margin-top:.26em; }
.yw-profile .yw-stats { display:flex; gap:1.25em; align-items:center; padding:.5em .18em .5em 1.35em; border-left:1px solid #b1d7d1; text-align:center; }
.yw-profile .yw-stats b { display:block; font:600 2.02em/1.09 Georgia,serif; letter-spacing:-.036em; color:#075f60; }
.yw-profile .yw-stats span { font-size:.82em; display:block; color:#3b5c60; white-space:nowrap; margin-top:.25em; }
/* Date column and markers */
.yw-profile .yw-timeline { display:grid; gap:.64em; }
.yw-profile .yw-timeline>div { display:grid; grid-template-columns:5.25em minmax(0,1fr); gap:.75em; }
.yw-profile .yw-edu>div { grid-template-columns:7.4em minmax(0,1fr); }
.yw-profile .yw-timeline p { margin:0; line-height:1.53; }
.yw-profile .yw-timeline p+p { margin-top:.28em; }
.yw-profile .yw-timeline>div>:is(span,time), .yw-profile .yw-time { color:var(--muted); font-size:.89em; font-variant-numeric:tabular-nums; line-height:1.7; }
.yw-profile .yw-timeline>div>:is(span,time) { font-weight:600; }
.yw-profile #news .yw-timeline { gap:0; }
.yw-profile #news .yw-timeline>div { grid-template-columns:6.6em minmax(0,1fr); gap:1.1em; padding-bottom:.5em; position:relative; }
.yw-profile #news .yw-timeline>div:last-child { padding-bottom:0; }
.yw-profile #news .yw-timeline>div:not(:last-child)::before { position:absolute; content:""; background:#c1dcd8; width:1px; left:6.47em; height:100%; top:.75em; }
.yw-profile #news .yw-timeline>div::after { position:absolute; content:""; left:6.22em; top:.48em; width:.56em; height:.56em; background:#4d998f; border-radius:50%; box-shadow:0 0 0 3px white; }
.yw-profile #news .yw-timeline>div:first-child::after { background:var(--teal); box-shadow:0 0 0 3px #d9efea; }
.yw-profile .yw-award, .yw-profile .yw-equal {
  display:inline-flex; align-items:center; vertical-align:middle; gap:.22em;
  border-radius:4px; font-size:.93em; padding:.08em .42em; line-height:1.45; font-weight:600;
  color:#815516; background:#fff2d6;
}
.yw-profile .yw-award .yw-icon { width:.95em; height:.95em; color:#ac7116; }
.yw-profile #news .yw-award { font-size:.8em; }
.yw-profile .yw-equal { background:#edf3fa; color:#415b81; }
/* Featured papers */
.yw-profile .yw-paper { margin:0; }
.yw-profile .yw-paper .yw-venue { color:var(--teal); font-size:.88em; font-weight:700; line-height:1.45; }
.yw-profile .yw-paper .yw-preprint { color:#5e657f; }
.yw-profile .yw-paper h3, .yw-profile .yw-paper h4 { font-size:1.04em; line-height:1.38; margin:0; font-weight:700; text-wrap:pretty; letter-spacing:-.012em; }
.yw-profile .yw-paper h3 a, .yw-profile .yw-paper h4 a { color:var(--ink); }
.yw-profile .yw-paper h3 a:hover, .yw-profile .yw-paper h4 a:hover { color:var(--teal); }
.yw-profile .yw-authors { font-size:.88em; line-height:1.52; color:var(--muted); }
.yw-profile .yw-authors strong { white-space:nowrap; }
.yw-profile .yw-paper .yw-links { font-size:.87em; gap:.3em 1em; }
.yw-profile .yw-paper .yw-links a { padding:.14em 0; }
.yw-profile #publications .yw-paper {
  display:grid; grid-template-columns:clamp(126px,16%,158px) minmax(0,1fr) auto;
  grid-template-areas:"art venue resources" "art title title" "art abstract abstract" "art names names";
  gap:.3em 1.2em; align-items:center; padding:1em 1.1em;
  border:1px solid var(--line); border-radius:12px; background:var(--paper);
  box-shadow:0 2px 5px rgba(31,62,78,.035);
}
.yw-profile #publications .yw-paper+.yw-paper { margin-top:.84em; }
.yw-profile #publications .yw-paper:is(:hover,:focus-within) { border-color:#a6cac6; }
.yw-profile .yw-figure { grid-area:art; align-self:stretch; border-radius:7px; display:flex; justify-content:center; align-items:center; overflow:hidden; }
.yw-profile .yw-figure svg { width:100%; height:auto; max-height:146px; display:block; }
.yw-profile #publications .yw-venue { grid-area:venue; }
.yw-profile #publications h3 { grid-area:title; font-size:1.13em; line-height:1.32; }
.yw-profile #publications .yw-result { grid-area:abstract; font-size:.97em; line-height:1.5; margin:0; }
.yw-profile #publications .yw-authors { grid-area:names; margin-top:.14em; }
.yw-profile #publications .yw-links { grid-area:resources; justify-content:end; }
/* Experience */
.yw-profile .yw-position { padding:.12em 0 .12em 1.15em; border-left:2px solid #c9dfdc; }
.yw-profile .yw-position+.yw-position { margin-top:1.05em; }
.yw-profile .yw-position h3 { font-size:1.15em; margin:0 0 .1em; }
.yw-profile .yw-position h3 span { color:var(--muted); font-size:.88em; font-weight:500; display:inline-block; margin-left:.45em; }
.yw-profile .yw-time { margin-bottom:.42em; }
.yw-profile .yw-position p:last-child { margin:0; }
/* Publication list. The native checkbox hides only author lines. */
.yw-profile .yw-tools { display:flex; flex-wrap:wrap; gap:.65em; align-items:center; justify-content:space-between; }
.yw-profile .yw-check { width:1px; height:1px; padding:0; border:0; overflow:hidden; position:absolute; clip-path:inset(50%); }
.yw-profile .yw-mode { font-size:.85em; cursor:pointer; color:var(--teal); padding:.33em .65em; user-select:none; }
.yw-profile .yw-check:checked + .yw-tools label { color:white; background:var(--teal); border-color:var(--teal); }
.yw-profile .yw-year { margin:1.08em 0 .13em; font:600 1.26em/1.35 Georgia,serif; color:var(--ink); }
.yw-profile :is(#other-publications,#preprints) .yw-paper {
  display:grid; grid-template-columns:9.4em minmax(0,1fr); grid-template-rows:auto auto;
  gap:.28em 1em; align-items:start; padding:.92em 0; border-top:1px solid var(--line);
}
.yw-profile :is(#other-publications,#preprints) .yw-venue { grid-area:1/1/3/2; padding-top:.15em; }
.yw-profile .yw-venue>span { width:fit-content; display:flex; margin-top:.32em; }
.yw-profile .yw-venue .yw-track { color:var(--muted); font-size:.94em; font-weight:500; }
.yw-profile :is(#other-publications,#preprints) :is(h3:not(.yw-year),h4,.yw-authors,.yw-paper .yw-links) { grid-column:2; }
.yw-profile #preprints>.yw-paper:first-of-type { border-top:0; padding-top:.1em; }
.yw-profile :is(#other-publications,#preprints) .yw-paper:last-child { padding-bottom:0; }
.yw-profile .yw-check:checked ~ #yw-list .yw-authors { display:none; }
.yw-profile .yw-check:checked ~ #yw-list .yw-paper { padding:.62em 0; }
.yw-profile .yw-top { font-weight:600; font-size:.91em; padding:.4em 0; }
@media(max-width:930px) {
  .yw-profile .yw-stats { gap:.86em; padding-left:1em; }
  .yw-profile .yw-highlight { padding:.95em 1em; gap:1em; }
}
@media(max-width:760px) {
  .yw-profile h2 { font-size:1.5em; }
  .yw-profile .yw-highlight { grid-template-columns:1fr; gap:.75em; }
  .yw-profile .yw-stats { border-left:0; border-top:1px solid #c0ded8; padding:.8em 0 0; justify-content:space-evenly; }
  .yw-profile .yw-stats b { font-size:1.77em; }
  .yw-profile #publications .yw-paper {
    grid-template-columns:1fr 4.65em; grid-template-areas:"venue art" "title art" "abstract abstract" "names names" "resources resources";
    gap:.5em .68em; padding:1em;
  }
  .yw-profile .yw-figure { max-height:5.5em; align-self:start; aspect-ratio:1.1; width:100%; }
  .yw-profile #publications h3 { font-size:1.07em; }
  .yw-profile .yw-position h3 span { display:block; margin:.14em 0; }
  .yw-profile .yw-links, .yw-profile .yw-paper .yw-links { gap:.25em 1em; font-size:.92em; }
  .yw-profile .yw-reading { gap:.48em; }
  .yw-profile .yw-reading a { padding:.4em .63em; }
  .yw-profile #publications .yw-links { justify-content:start; }
  .yw-profile .yw-links a, .yw-profile .yw-mode, .yw-profile .yw-top { min-height:40px; }
  .yw-profile :is(#other-publications,#preprints) .yw-paper { display:block; }
  .yw-profile .yw-venue>span { display:inline-flex; margin:0 0 0 .3em; }
  .yw-profile :is(#other-publications,#preprints) :is(h3:not(.yw-year),h4,.yw-authors,.yw-paper .yw-links) { margin-top:.34em; }
  .yw-profile .yw-edu>div { display:block; }
  .yw-profile .yw-timeline>div { grid-template-columns:4.7em minmax(0,1fr); gap:.55em; }
}
@media(max-width:540px) {
  .yw-profile #news .yw-timeline>div { display:block; padding:0 0 .7em 1.25em; }
  .yw-profile #news .yw-timeline>div::after { left:.07em; }
  .yw-profile #news .yw-timeline>div:not(:last-child)::before { left:.31em; }
  .yw-profile #news time { display:block; margin-bottom:.12em; }
  .yw-profile #publications .yw-paper { padding:.85em .93em .48em; }
  .yw-profile .yw-reading { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:.44em; }
  .yw-profile .yw-reading a { flex-direction:column; gap:.18em; font-size:.96em; justify-content:center; padding:.54em .12em; line-height:1.25; }
  .yw-profile .yw-reading a[href$=".pdf"] { grid-column:1/-1; flex-direction:row; gap:.32em; }
  .yw-profile .yw-reading a .yw-icon { width:1.24em; height:1.24em; }
  .yw-profile .yw-reading .yw-more-word { display:none; }
  .yw-profile .yw-reading a:nth-child(3)>span { text-transform:capitalize; }
}
@media(max-width:380px) {
  .yw-profile #publications .yw-paper { grid-template-columns:1fr 3.8em; }
  .yw-profile .yw-stats span { font-size:.8em; }
  .yw-profile .yw-reading a { font-size:.89em; }
}
@media print {
  .yw-profile .yw-reading, .yw-profile .yw-top, .yw-profile .yw-tools { display:none; }
  .yw-profile .yw-paper, .yw-profile .yw-position { break-inside:avoid; }
  .yw-profile .yw-check:checked ~ #yw-list .yw-authors { display:block; }
}
</style>

<div class="yw-profile" lang="en">
<svg xmlns="http://www.w3.org/2000/svg" aria-hidden="true" width="0" height="0" style="position:absolute;overflow:hidden"><defs>
  <symbol id="yw-i-person" viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M4 21v-2c0-3.4 3.5-5 8-5s8 1.6 8 5v2"/></symbol>
  <symbol id="yw-i-news" viewBox="0 0 24 24"><rect x="4" y="4" width="16" height="17" rx="2"/><path d="M8 2v4m8-4v4M4 9h16M8 13h3m2 0h3M8 17h4"/></symbol>
  <symbol id="yw-i-featured" viewBox="0 0 24 24"><path d="M5 21V4a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v17l-7-4.5L5 21Z"/><path d="m12 5 1.1 2.6 2.9.2-2.2 1.9.7 2.8-2.5-1.4-2.5 1.4.7-2.8L8 7.8l2.9-.2Z" fill="currentColor" stroke="none"/></symbol>
  <symbol id="yw-i-case" viewBox="0 0 24 24"><rect x="2" y="7" width="20" height="14" rx="2.5"/><path d="M8 7V5c0-1.2 1-2 2-2h4c1 0 2 .8 2 2v2M2 12q10 4 20 0m-10 0v3"/></symbol>
  <symbol id="yw-i-shelf" viewBox="0 0 24 24"><path d="M4 3v18M8 3v18m4-16v16M16 3l5 17M3 20h10M3 6h6m7.4 1.5 3-1"/></symbol>
  <symbol id="yw-i-pages" viewBox="0 0 24 24"><path d="M8 4h12v13H8zM4 8v13h12m-5-13h6m-6 4h4"/></symbol>
  <symbol id="yw-i-school" viewBox="0 0 24 24"><path d="M1 9 12 4l11 5-11 5L1 9Zm5 3v5c3 3 9 3 12 0v-5m4-2v7"/></symbol>
  <symbol id="yw-i-award" viewBox="0 0 24 24"><circle cx="12" cy="9" r="6.5"/><path d="m8 14-2 8 6-3 6 3-2-8M9.5 9l2 2 3.5-4"/></symbol>
  <symbol id="yw-i-service" viewBox="0 0 24 24"><path d="M4 21V4h16v17zm4-13h8m-8 4h4m0 4 2 2 4-5"/></symbol>
  <symbol id="yw-i-sport" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9.5"/><path d="M2.5 12h19M12 2.5v19M5 5q6 7 0 14m14-14q-6 7 0 14"/></symbol>
  <symbol id="yw-i-paper" viewBox="0 0 24 24"><path d="M5 3a1 1 0 0 1 1-1h8l5 5v14a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1V3Zm9-1v6h5M8.5 12H15m-6.5 4H14"/></symbol>
  <symbol id="yw-i-code" viewBox="0 0 24 24"><path d="m7 6-6 6 6 6m10-12 6 6-6 6M14 3l-4 18"/></symbol>
  <symbol id="yw-i-model" viewBox="0 0 24 24"><path d="m12 2 9 5v10l-9 5-9-5V7l9-5Zm-9 5 9 5 9-5m-9 5v10M7.5 4.5l9 5"/></symbol>
  <symbol id="yw-i-chart" viewBox="0 0 24 24"><path d="M3 3v18h18M7 16v-4m5 4V7m5 9V4"/></symbol>
  <symbol id="yw-i-external" viewBox="0 0 24 24"><path d="m6 18 12-12m-10 0h10v10"/></symbol>
  <symbol id="yw-i-up" viewBox="0 0 24 24"><path d="M12 20V4m-7 7 7-7 7 7"/></symbol>
  <symbol id="yw-i-compact" viewBox="0 0 24 24"><path d="M3 5h18M3 10h18M3 15h18M3 20h18"/></symbol>
  <symbol id="yw-i-star" viewBox="0 0 24 24"><path d="m12 2 3 6.5 7 .9-5.2 5 .9 7-5.7-3.5-5.9 3.5 1-7-5.2-5 7-.9z" fill="currentColor" stroke="none"/></symbol>
  <symbol id="yw-i-check" viewBox="0 0 24 24"><path d="m5 12 4 4L19 6"/></symbol>
</defs></svg>
<span class="yw-jump" id="-about-me"></span>
<section id="about-me" aria-labelledby="yw-about">
  <h2 id="yw-about"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-person"></use></svg><span>About me</span></h2>
  <p>I am a PhD student in Computer Science at <a href="https://www.polyu.edu.hk/comp/">The Hong Kong Polytechnic University</a>, advised by <a href="https://www.polyu.edu.hk/comp/people/academic-staff/prof-yang-hongxia/">Prof. Hongxia Yang</a>.</p>
  <span class="yw-jump" id="yw-research"></span>
  <p id="research">My research focuses on <strong>LLM post-training and evaluation</strong>. I study which teacher signals help models learn during <a href="#ta-opd">on-policy distillation</a> and how models can <a href="#gcwm">retain earlier skills</a> as they acquire new ones.</p>
  <div class="yw-highlight">
    <div>
      <p>At <a href="https://infix.io/"><strong>InfiX-AI</strong></a>, I lead the <strong>long-horizon post-training group</strong> within the coding agent team.</p>
      <p>We trained <a href="#infix-v1"><strong>InfiX-V1</strong></a>, a mixture-of-experts model, to make coordinated changes across a codebase without breaking existing functionality.</p>
    </div>
    <div class="yw-stats" aria-label="InfiX-V1 model size">
      <div><b>209B</b><span>Total parameters</span></div>
      <div><b>14B</b><span>Active per token</span></div>
    </div>
  </div>
  <div class="yw-links yw-reading">
    <a href="#publications"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-featured"></use></svg><span>Selected work</span></a>
    <a href="#research-experience"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-case"></use></svg>Experience</a>
    <a href="#other-publications"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-shelf"></use></svg><span><span class="yw-more-word">More </span>publications</span></a>
    {% assign yw_cv = site.static_files | where: 'path', '/files/Yuanyi_Wang_CV.pdf' | first %}
    {% if yw_cv %}<a href="{{ yw_cv.path | relative_url }}"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>CV (PDF)</a>{% endif %}
  </div>
</section>

<span class="yw-jump" id="-news"></span>
<section id="news" aria-labelledby="yw-news">
  <h2 id="yw-news"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-news"></use></svg><span>News</span></h2>
  <div class="yw-timeline">
    <div>
      <time datetime="2026-12">Dec 2026</time>
      <div>
        <p>We released <a href="https://infix.io/news/infix-v1-launch">InfiX-V1</a>, along with the <a href="https://arxiv.org/abs/2611.41324">technical report</a> and <a href="https://huggingface.co/InfiX-ai/InfiX-V1-base">base model weights</a>.</p>
        <p><a href="#smat">SMAT</a> and <a href="#e-pmq">E-PMQ</a> were accepted at ICLR 2027.</p>
      </div>
    </div>
    <div><time datetime="2026-09">Sep 2026</time><p><a href="#featcal">FeatCal</a> <span class="yw-award"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-star"></use></svg>Spotlight</span>, <a href="#gcwm">Geometry Conflict</a>, and <a href="#npcbench">NPCBench</a> were accepted at NeurIPS 2026.</p></div>
    <div><time datetime="2026-05">May 2026</time><p>Our paper on <a href="#scaling">scaling laws for model merging</a> was accepted at ICML 2026.</p></div>
  </div>
</section>

<span class="yw-jump" id="-publications"></span>
<span class="yw-jump" id="selected-work"></span>
<span class="yw-jump" id="-selected-publications--projects"></span>
<section id="publications" aria-labelledby="yw-selected">
  <h2 id="yw-selected"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-featured"></use></svg><span>Selected work</span></h2>
  <article class="yw-paper" id="infix-v1">
    <div class="yw-figure" aria-hidden="true" style="background:#e4f3f0"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 164 120" width="164" height="120" fill="none" focusable="false"><path d="M15 12V108M32 12V108M49 12V108M66 12V108M83 12V108M100 12V108M117 12V108M134 12V108M151 12V108M10 16H156M10 31H156M10 46H156M10 61H156M10 76H156M10 91H156M10 106H156" fill="none" stroke="#056c6c" stroke-width=".55" opacity=".12"/><path d="M82 64H38l-10 10v19" stroke="#056c6c" stroke-opacity=".35" fill="none"/><circle cx="28" cy="94" r="2" fill="white" stroke="#056c6c" stroke-width="1.4"/><path d="M82 64H55l-10 10v19" stroke="#056c6c" stroke-opacity=".35" fill="none"/><circle cx="45" cy="94" r="2" fill="white" stroke="#056c6c" stroke-width="1.4"/><path d="M82 64H109l10 10v19" stroke="#056c6c" stroke-opacity=".35" fill="none"/><circle cx="119" cy="94" r="2" fill="white" stroke="#056c6c" stroke-width="1.4"/><path d="M82 64H126l10 10v19" stroke="#056c6c" stroke-opacity=".35" fill="none"/><circle cx="136" cy="94" r="2" fill="white" stroke="#056c6c" stroke-width="1.4"/><g transform="translate(0 36)" stroke="#056c6c" stroke-width="1.4" stroke-linejoin="round"><path d="M29 35v7l53 27 53-27v-7L82 10Z" fill="#106a68"/><path d="M29 35 82 8l53 27-53 27Z" fill="#238783"/><path d="M82 62v7"/></g><g transform="translate(0 19)" stroke="#056c6c" stroke-width="1.4" stroke-linejoin="round"><path d="M29 35v7l53 27 53-27v-7L82 10Z" fill="#33988d"/><path d="M29 35 82 8l53 27-53 27Z" fill="#7bcec1"/><path d="M82 62v7"/></g><g transform="translate(0 2)" stroke="#056c6c" stroke-width="1.4" stroke-linejoin="round"><path d="M29 35v7l53 27 53-27v-7L82 10Z" fill="#b3e5da"/><path d="M29 35 82 8l53 27-53 27Z" fill="#fcfffe"/><path d="M82 62v7"/></g><g stroke="#006e6f" stroke-width="3.5" stroke-linejoin="round" stroke-linecap="round" fill="none"><path d="m72 30-13 7 13 6m20-13 13 7-13 6m-4-17L76 48"/></g></svg></div>
    <div class="yw-venue">Technical report · 2026</div>
    <h3 id="infix-v1-title"><a href="https://arxiv.org/abs/2611.41324">InfiX-V1: New Progressive Training Paradigm towards Cost-Efficient Frontier Intelligence</a></h3>
    <div class="yw-authors">InfiX AI, Botao Yang, Cheng Li, Chenghao Zhang, …, <strong>Yuanyi Wang</strong>, …, Jianmin Wu, Hongxia Yang</div>
    <p class="yw-result">I led the design of the post-training recipe for long-horizon coding tasks. My group also generated and curated agent trajectories for supervised fine-tuning and reinforcement learning. <a href="https://infix.io/research/InfiX-V1">InfiX-V1-preview</a> scored <strong>69.03 on DeepSWE-v1.1</strong>.</p>
    <div class="yw-links" role="group" aria-labelledby="infix-v1-title">
      <a href="https://arxiv.org/abs/2611.41324"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Report</a>
      <a href="https://huggingface.co/InfiX-ai/InfiX-V1-base"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-model"></use></svg>Base model</a>
      <a href="https://infix.io/research/InfiX-V1"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-chart"></use></svg>Results</a>
    </div>
  </article>

  <article class="yw-paper" id="gcwm">
    <div class="yw-figure" aria-hidden="true" style="background:#eff0fb"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 164 120" width="164" height="120" fill="none" focusable="false"><path d="M15 12V108M32 12V108M49 12V108M66 12V108M83 12V108M100 12V108M117 12V108M134 12V108M151 12V108M10 16H156M10 31H156M10 46H156M10 61H156M10 76H156M10 91H156M10 106H156" fill="none" stroke="#545896" stroke-width=".55" opacity=".12"/><ellipse cx="64" cy="64" rx="57.0" ry="25.0" transform="rotate(-42 64 64)" fill="#5554a4" fill-opacity=".045" stroke="#5554a4" stroke-width="1.35" stroke-opacity=".8"/><ellipse cx="64" cy="64" rx="44.5" ry="19.5" transform="rotate(-42 64 64)" fill="#5554a4" fill-opacity=".045" stroke="#5554a4" stroke-width="1.35" stroke-opacity=".8"/><ellipse cx="64" cy="64" rx="31.9" ry="14.0" transform="rotate(-42 64 64)" fill="#5554a4" fill-opacity=".045" stroke="#5554a4" stroke-width="1.35" stroke-opacity=".8"/><ellipse cx="64" cy="64" rx="19.4" ry="8.5" transform="rotate(-42 64 64)" fill="#5554a4" fill-opacity=".045" stroke="#5554a4" stroke-width="1.35" stroke-opacity=".8"/><ellipse cx="101" cy="60" rx="57.0" ry="25.0" transform="rotate(42 101 60)" fill="#268985" fill-opacity=".045" stroke="#268985" stroke-width="1.35" stroke-opacity=".8"/><ellipse cx="101" cy="60" rx="44.5" ry="19.5" transform="rotate(42 101 60)" fill="#268985" fill-opacity=".045" stroke="#268985" stroke-width="1.35" stroke-opacity=".8"/><ellipse cx="101" cy="60" rx="31.9" ry="14.0" transform="rotate(42 101 60)" fill="#268985" fill-opacity=".045" stroke="#268985" stroke-width="1.35" stroke-opacity=".8"/><ellipse cx="101" cy="60" rx="19.4" ry="8.5" transform="rotate(42 101 60)" fill="#268985" fill-opacity=".045" stroke="#268985" stroke-width="1.35" stroke-opacity=".8"/><path d="m45 87 41-37-3 9m3-9-10 2M120 89 89 54l9 3m-9-3 1 9" fill="none" stroke="#263e60" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"/><circle cx="45" cy="87" r="3.4" fill="#5454a1" stroke="white" stroke-width="1.4"/><circle cx="120" cy="89" r="3.4" fill="#178781" stroke="white" stroke-width="1.4"/></svg></div>
    <div class="yw-venue">NeurIPS 2026</div>
    <h3 id="gcwm-title"><a href="https://arxiv.org/abs/2605.09608">Geometry Conflict: Explaining and Controlling Forgetting in LLM Continual Post-Training</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yifan Yang, Su Lu, Yanggan Gu, Pengkai Wang, Wenjun Wang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Jialun Cao, Shing-Chi Cheung, Hongxia Yang</div>
    <p class="yw-result">We found that misalignment between a new update and the model’s current parameter geometry predicts forgetting. GCWM uses this signal to guide updates, improving retention across Qwen3 models (0.6B–14B) without replaying earlier training data.</p>
    <div class="yw-links" role="group" aria-labelledby="gcwm-title">
      <a href="https://arxiv.org/abs/2605.09608"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/GCWM"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="ta-opd">
    <div class="yw-figure" aria-hidden="true" style="background:#eaf3fb"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 164 120" width="164" height="120" fill="none" focusable="false"><path d="M15 12V108M32 12V108M49 12V108M66 12V108M83 12V108M100 12V108M117 12V108M134 12V108M151 12V108M10 16H156M10 31H156M10 46H156M10 61H156M10 76H156M10 91H156M10 106H156" fill="none" stroke="#215a93" stroke-width=".55" opacity=".12"/><rect x="19" y="42" width="8" height="9" rx="2" fill="#426da9"/><rect x="19" y="69" width="8" height="26" rx="2" fill="#289c98"/><circle cx="23" cy="60" r="3" fill="#c9d7e5" stroke="none" stroke-width="1.4"/><rect x="32" y="28" width="8" height="23" rx="2" fill="#426da9"/><rect x="32" y="69" width="8" height="10" rx="2" fill="#289c98"/><circle cx="36" cy="60" r="3" fill="#c9d7e5" stroke="none" stroke-width="1.4"/><rect x="45" y="16" width="8" height="35" rx="2" fill="#426da9"/><rect x="45" y="69" width="8" height="28" rx="2" fill="#289c98"/><circle cx="49" cy="60" r="3" fill="#d48b2c" stroke="none" stroke-width="1.4"/><rect x="43" y="12" width="12" height="94" rx="5" stroke="#cf8939" stroke-width="1" fill="#edab40" fill-opacity=".08"/><rect x="58" y="39" width="8" height="12" rx="2" fill="#426da9"/><rect x="58" y="69" width="8" height="6" rx="2" fill="#289c98"/><circle cx="62" cy="60" r="3" fill="#c9d7e5" stroke="none" stroke-width="1.4"/><rect x="71" y="45" width="8" height="6" rx="2" fill="#426da9"/><rect x="71" y="69" width="8" height="10" rx="2" fill="#289c98"/><circle cx="75" cy="60" r="3" fill="#c9d7e5" stroke="none" stroke-width="1.4"/><rect x="84" y="30" width="8" height="21" rx="2" fill="#426da9"/><rect x="84" y="69" width="8" height="31" rx="2" fill="#289c98"/><circle cx="88" cy="60" r="3" fill="#d48b2c" stroke="none" stroke-width="1.4"/><rect x="82" y="12" width="12" height="94" rx="5" stroke="#cf8939" stroke-width="1" fill="#edab40" fill-opacity=".08"/><rect x="97" y="43" width="8" height="8" rx="2" fill="#426da9"/><rect x="97" y="69" width="8" height="5" rx="2" fill="#289c98"/><circle cx="101" cy="60" r="3" fill="#c9d7e5" stroke="none" stroke-width="1.4"/><rect x="110" y="37" width="8" height="14" rx="2" fill="#426da9"/><rect x="110" y="69" width="8" height="21" rx="2" fill="#289c98"/><circle cx="114" cy="60" r="3" fill="#c9d7e5" stroke="none" stroke-width="1.4"/><rect x="123" y="25" width="8" height="26" rx="2" fill="#426da9"/><rect x="123" y="69" width="8" height="25" rx="2" fill="#289c98"/><circle cx="127" cy="60" r="3" fill="#d48b2c" stroke="none" stroke-width="1.4"/><rect x="121" y="12" width="12" height="94" rx="5" stroke="#cf8939" stroke-width="1" fill="#edab40" fill-opacity=".08"/><rect x="136" y="41" width="8" height="10" rx="2" fill="#426da9"/><rect x="136" y="69" width="8" height="5" rx="2" fill="#289c98"/><circle cx="140" cy="60" r="3" fill="#c9d7e5" stroke="none" stroke-width="1.4"/></svg></div>
    <div class="yw-venue yw-preprint">Preprint · 2026</div>
    <h3 id="ta-opd-title"><a href="https://arxiv.org/abs/2605.26844">Not All Disagreement Is Learnable: Token Teachability in On-Policy Distillation</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Su Lu, Yanggan Gu, Pengkai Wang, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang</div>
    <p class="yw-result">TA-OPD selects token positions where the teacher assigns substantial probability mass to the student’s top candidates. With a GRPO-trained Qwen3-8B teacher and a Qwen3-4B student, distilling on <strong>5% of response tokens</strong> raised the average score across six benchmarks from <strong>53.71</strong> (all tokens) to <strong>57.35</strong>.</p>
    <div class="yw-links" role="group" aria-labelledby="ta-opd-title">
      <a href="https://arxiv.org/abs/2605.26844"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/TA-OPD"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="scaling">
    <div class="yw-figure" aria-hidden="true" style="background:#fbf2e6"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 164 120" width="164" height="120" fill="none" focusable="false"><path d="M15 12V108M32 12V108M49 12V108M66 12V108M83 12V108M100 12V108M117 12V108M134 12V108M151 12V108M10 16H156M10 31H156M10 46H156M10 61H156M10 76H156M10 91H156M10 106H156" fill="none" stroke="#95582d" stroke-width=".55" opacity=".12"/><path d="M23 16v82h124" fill="none" stroke="#915b37" stroke-width="1.45"/><path d="M23 86h121" fill="none" stroke="#ae754e" stroke-dasharray="3 4"/><polyline points="32,17.35 34,24.68 36,30.62 38,35.53 40,39.66 42,43.19 44,46.24 46,48.91 48,51.26 50,53.35 52,55.21 54,56.9 56,58.42 58,59.8 60,61.07 62,62.23 64,63.3 66,64.29 68,65.2 70,66.05 72,66.85 74,67.59 76,68.29 78,68.94 80,69.56 82,70.13 84,70.68 86,71.2 88,71.69 90,72.15 92,72.6 94,73.02 96,73.42 98,73.8 100,74.17 102,74.51 104,74.85 106,75.17 108,75.47 110,75.77 112,76.05 114,76.32 116,76.58 118,76.84 120,77.08 122,77.31 124,77.54 126,77.76 128,77.97 130,78.17 132,78.37 134,78.56 136,78.74 138,78.92 140,79.1 142,79.26 144,79.43" fill="none" stroke="#d07635" stroke-width="2.3"/><circle cx="32" cy="17.35" r="3.45" fill="#d07635" stroke="#fff9f0" stroke-width="1.4"/><circle cx="38" cy="35.53" r="3.45" fill="#d07635" stroke="#fff9f0" stroke-width="1.4"/><circle cx="48" cy="51.26" r="3.45" fill="#d07635" stroke="#fff9f0" stroke-width="1.4"/><circle cx="64" cy="63.3" r="3.45" fill="#d07635" stroke="#fff9f0" stroke-width="1.4"/><circle cx="92" cy="72.6" r="3.45" fill="#d07635" stroke="#fff9f0" stroke-width="1.4"/><circle cx="138" cy="78.92" r="3.45" fill="#d07635" stroke="#fff9f0" stroke-width="1.4"/><polyline points="32,31.52 34,37.44 36,42.23 38,46.2 40,49.54 42,52.39 44,54.85 46,57.0 48,58.9 50,60.59 52,62.1 54,63.45 56,64.68 58,65.8 60,66.82 62,67.76 64,68.63 66,69.42 68,70.16 70,70.85 72,71.49 74,72.09 76,72.66 78,73.18 80,73.68 82,74.15 84,74.59 86,75.01 88,75.4 90,75.78 92,76.14 94,76.48 96,76.8 98,77.11 100,77.4 102,77.68 104,77.95 106,78.21 108,78.46 110,78.7 112,78.93 114,79.15 116,79.36 118,79.56 120,79.76 122,79.95 124,80.13 126,80.3 128,80.47 130,80.64 132,80.8 134,80.95 136,81.1 138,81.25 140,81.39 142,81.52 144,81.65" fill="none" stroke="#047b75" stroke-width="2.3"/><circle cx="32" cy="31.52" r="3.45" fill="#047b75" stroke="#fff9f0" stroke-width="1.4"/><circle cx="38" cy="46.2" r="3.45" fill="#047b75" stroke="#fff9f0" stroke-width="1.4"/><circle cx="48" cy="58.9" r="3.45" fill="#047b75" stroke="#fff9f0" stroke-width="1.4"/><circle cx="64" cy="68.63" r="3.45" fill="#047b75" stroke="#fff9f0" stroke-width="1.4"/><circle cx="92" cy="76.14" r="3.45" fill="#047b75" stroke="#fff9f0" stroke-width="1.4"/><circle cx="138" cy="81.25" r="3.45" fill="#047b75" stroke="#fff9f0" stroke-width="1.4"/></svg></div>
    <div class="yw-venue">ICML 2026</div>
    <h3 id="scaling-title"><a href="https://proceedings.mlr.press/v306/wang26bl.html">Model Merging Scaling Laws in Large Language Models</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yanggan Gu, Yiming Zhang, Qi Zhou, Zhaoyi Yan, Congkai Xie, Xinyao Wang, Jianbo Yuan, Hongxia Yang</div>
    <p class="yw-result">We found diminishing returns as more experts are merged. Our scaling law predicts cross-entropy from model size and expert count, allowing us to estimate the gain from adding another expert.</p>
    <div class="yw-links" role="group" aria-labelledby="scaling-title">
      <a href="https://arxiv.org/abs/2509.24244"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://proceedings.mlr.press/v306/wang26bl.html"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-pages"></use></svg>Proceedings</a>
      <a href="https://github.com/InfiXAI/Merging-Scaling-Law"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
      <a href="https://huggingface.co/collections/InfiX-ai/scaling-law"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-model"></use></svg>Models</a>
    </div>
  </article>

  <article class="yw-paper" id="infigfusion">
    <div class="yw-figure" aria-hidden="true" style="background:#ebf5f3"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 164 120" width="164" height="120" fill="none" focusable="false"><path d="M15 12V108M32 12V108M49 12V108M66 12V108M83 12V108M100 12V108M117 12V108M134 12V108M151 12V108M10 16H156M10 31H156M10 46H156M10 61H156M10 76H156M10 91H156M10 106H156" fill="none" stroke="#136f69" stroke-width=".55" opacity=".12"/><path d="M55 30L46 46" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M55 30L27 46" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M46 46L27 46" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M46 46L18 30" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M27 46L18 30" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M27 46L27 13" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M18 30L27 13" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M18 30L46 13" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M27 13L46 13" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M27 13L55 30" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M46 13L55 30" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><path d="M46 13L46 46" stroke="#4e78a5" stroke-width="1.2" opacity="0.58"/><circle cx="55" cy="30" r="3.12" fill="#4e78a5" stroke="#fff" stroke-width="1.4"/><circle cx="46" cy="46" r="3.12" fill="#4e78a5" stroke="#fff" stroke-width="1.4"/><circle cx="27" cy="46" r="3.12" fill="#4e78a5" stroke="#fff" stroke-width="1.4"/><circle cx="18" cy="30" r="3.12" fill="#4e78a5" stroke="#fff" stroke-width="1.4"/><circle cx="27" cy="13" r="3.12" fill="#4e78a5" stroke="#fff" stroke-width="1.4"/><circle cx="46" cy="13" r="3.12" fill="#4e78a5" stroke="#fff" stroke-width="1.4"/><path d="M55 89L46 105" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M55 89L27 105" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M46 105L27 105" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M46 105L18 89" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M27 105L18 89" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M27 105L27 72" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M18 89L27 72" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M18 89L46 72" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M27 72L46 72" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M27 72L55 89" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M46 72L55 89" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><path d="M46 72L46 105" stroke="#b57532" stroke-width="1.2" opacity="0.58"/><circle cx="55" cy="89" r="3.12" fill="#b57532" stroke="#fff" stroke-width="1.4"/><circle cx="46" cy="105" r="3.12" fill="#b57532" stroke="#fff" stroke-width="1.4"/><circle cx="27" cy="105" r="3.12" fill="#b57532" stroke="#fff" stroke-width="1.4"/><circle cx="18" cy="89" r="3.12" fill="#b57532" stroke="#fff" stroke-width="1.4"/><circle cx="27" cy="72" r="3.12" fill="#b57532" stroke="#fff" stroke-width="1.4"/><circle cx="46" cy="72" r="3.12" fill="#b57532" stroke="#fff" stroke-width="1.4"/><path d="M151 60L135 88" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M151 60L102 88" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M135 88L102 88" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M135 88L86 60" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M102 88L86 60" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M102 88L102 31" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M86 60L102 31" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M86 60L135 31" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M102 31L135 31" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M102 31L151 60" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M135 31L151 60" stroke="#087774" stroke-width="1.2" opacity="0.58"/><path d="M135 31L135 88" stroke="#087774" stroke-width="1.2" opacity="0.58"/><circle cx="151" cy="60" r="5.4" fill="#087774" stroke="#fff" stroke-width="1.4"/><circle cx="135" cy="88" r="5.4" fill="#087774" stroke="#fff" stroke-width="1.4"/><circle cx="102" cy="88" r="5.4" fill="#087774" stroke="#fff" stroke-width="1.4"/><circle cx="86" cy="60" r="5.4" fill="#087774" stroke="#fff" stroke-width="1.4"/><circle cx="102" cy="31" r="5.4" fill="#087774" stroke="#fff" stroke-width="1.4"/><circle cx="135" cy="31" r="5.4" fill="#087774" stroke="#fff" stroke-width="1.4"/><path d="M56 31q13 0 14 17t12 12m-26 29q13 0 14-17t12-12m-6-4 6 4-6 4" stroke="#417675" stroke-width="1.8" fill="none"/></svg></div>
    <div class="yw-venue">NeurIPS 2025</div>
    <h3 id="infigfusion-title"><a href="https://arxiv.org/abs/2505.13893">InfiGFusion: Graph-on-Logits Distillation via Efficient Gromov-Wasserstein for Model Fusion</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Zhaoyi Yan, Yiming Zhang, Qi Zhou, Yanggan Gu, Fei Wu, Hongxia Yang</div>
    <p class="yw-result">InfiGFusion represents relationships between vocabulary items as a graph built from each teacher’s logits. We distilled these relationships from multiple teachers into a single <a href="https://huggingface.co/InfiX-ai/InfiGFusion-14B">14B model</a>.</p>
    <div class="yw-links" role="group" aria-labelledby="infigfusion-title">
      <a href="https://arxiv.org/abs/2505.13893"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://huggingface.co/InfiX-ai/InfiGFusion-14B"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-model"></use></svg>Model</a>
    </div>
  </article>
</section>

<span class="yw-jump" id="-research-experience"></span>
<span class="yw-jump" id="-internships"></span>
<span class="yw-jump" id="internships"></span>
<span class="yw-jump" id="experience"></span>
<section id="research-experience" aria-labelledby="yw-industry">
  <h2 id="yw-industry"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-case"></use></svg><span>Research experience</span></h2>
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
  <h2 id="yw-more"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-shelf"></use></svg><span>More publications</span></h2>
  <input class="yw-check" id="yw-condense" type="checkbox" aria-controls="yw-list">
  <div class="yw-tools">
    <div class="yw-links yw-sections"><a href="#pub-2027">2027</a><a href="#pub-2026">2026</a><a href="#pub-2025">2025</a><a href="#pub-2024">2024</a><a href="#preprints">Workshop &amp; preprints</a><a href="https://scholar.google.com/citations?user=kmbs6HIAAAAJ"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-external"></use></svg>Google Scholar</a></div>
    <label class="yw-mode" for="yw-condense"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-compact"></use></svg>Compact view</label>
  </div>
  <div id="yw-list">
  <h3 class="yw-year" id="pub-2027">2027</h3>
  <article class="yw-paper" id="smat">
    <div class="yw-venue">ICLR 2027 <span class="yw-equal">Co-first author</span></div>
    <h4 id="smat-title"><a href="https://arxiv.org/abs/2609.33437">SMAT: Simple and Efficient Merge-Aware Training</a></h4>
    <div class="yw-authors">Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhen Li, Shuo Cai, Yuhang Liu, Junzhuo Li, Zihao Wang, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="smat-title">
      <a href="https://arxiv.org/abs/2609.33437"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/egangu/smat"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="e-pmq">
    <div class="yw-venue">ICLR 2027</div>
    <h4 id="e-pmq-title"><a href="https://arxiv.org/abs/2605.16882">E-PMQ: Expert-Guided Post-Merge Quantization with Merged-Weight Anchoring</a></h4>
    <div class="yw-authors">Wenjun Wang, Yanggan Gu, Shuo Cai, <strong>Yuanyi Wang</strong>, Pengkai Wang, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="e-pmq-title">
      <a href="https://arxiv.org/abs/2605.16882"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wwjzhy/E-PMQ"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <h3 class="yw-year" id="pub-2026">2026</h3>
  <article class="yw-paper" id="featcal">
    <div class="yw-venue">NeurIPS 2026 <span class="yw-award"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-star"></use></svg>Spotlight</span></div>
    <h4 id="featcal-title"><a href="https://arxiv.org/abs/2605.13030">FeatCal: Feature Calibration for Post-Merging Models</a></h4>
    <div class="yw-authors">Yanggan Gu, Shuo Cai, Zihao Wang, Wenjun Wang, <strong>Yuanyi Wang</strong>, Pengkai Wang, Sirui Huang, Su Lu, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="featcal-title">
      <a href="https://arxiv.org/abs/2605.13030"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/egangu/featcal"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="npcbench">
    <div class="yw-venue">NeurIPS 2026 <span class="yw-track">· Evaluations and Datasets Track</span></div>
    <h4 id="npcbench-title"><a href="https://arxiv.org/abs/2611.08369">NPCBench: A Clinical Apprenticeship Benchmark for Multimodal Care-Pathway Reasoning in Nasopharyngeal Carcinoma</a></h4>
    <div class="yw-authors">Pengkai Wang, Wei-Wei Zhang, Yan Li, Min Tang, Zhitian Hou, Zeyu Liu, Guanghao Zhu, <strong>Yuanyi Wang</strong>, Yanggan Gu, Wenjun Wang, Minheng Ni, Congkai Xie, Zhijie Sang, Jianmin Wu, Ying Sun, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="npcbench-title">
      <a href="https://arxiv.org/abs/2611.08369"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
    </div>
  </article>

  <article class="yw-paper" id="fusion-survey">
    <div class="yw-venue">Findings of EMNLP 2026 <span class="yw-equal">Co-first author</span></div>
    <h4 id="fusion-survey-title"><a href="https://aclanthology.org/2026.findings-emnlp.722/">From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models</a></h4>
    <div class="yw-authors">Shuo Cai, Yanggan Gu, Zihao Wang, <strong>Yuanyi Wang</strong>, Yibo Yan, Wenjun Wang, Yuhang Liu, Guanghao Zhu, Sirui Huang, Ming Li, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="fusion-survey-title">
      <a href="https://arxiv.org/abs/2609.19553"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://aclanthology.org/2026.findings-emnlp.722/"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-pages"></use></svg>Proceedings</a>
    </div>
  </article>

  <article class="yw-paper" id="sustainable-fusion">
    <div class="yw-venue">Journal of Modern Power Systems and Clean Energy 2026</div>
    <h4 id="sustainable-fusion-title"><a href="https://doi.org/10.35833/MPCE.2025.000973">Model Fusion for Scalable and Sustainable Artificial Intelligence: A Review and Outlook</a></h4>
    <div class="yw-authors">Qi Zhou, Yiming Zhang, Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhaoyi Yan, Zhen Li, Chi Yung Chung, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="sustainable-fusion-title">
      <a href="https://doi.org/10.35833/MPCE.2025.000973"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
    </div>
  </article>

  <h3 class="yw-year" id="pub-2025">2025</h3>
  <article class="yw-paper" id="infifpo">
    <div class="yw-venue">NeurIPS 2025 <span class="yw-award"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-star"></use></svg>Spotlight</span></div>
    <h4 id="infifpo-title"><a href="https://arxiv.org/abs/2505.13878">InfiFPO: Implicit Model Fusion via Preference Optimization in Large Language Models</a></h4>
    <div class="yw-authors">Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhaoyi Yan, Yiming Zhang, Qi Zhou, Fei Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="infifpo-title">
      <a href="https://arxiv.org/abs/2505.13878"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/InfiXAI/InfiFPO"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
      <a href="https://huggingface.co/InfiX-ai/InfiFPO-14B"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-model"></use></svg>Model</a>
    </div>
  </article>

  <article class="yw-paper" id="tfp">
    <div class="yw-venue">Findings of NAACL 2025</div>
    <h4 id="tfp-title"><a href="https://aclanthology.org/2025.findings-naacl.255/">Rethinking Smoothness for Fast and Adaptable Entity Alignment Decoding</a></h4>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Han Li, Haifeng Sun, Lei Zhang, Bo He, Wei Tang, Tianhao Yan, Qi Qi, Jingyu Wang</div>
    <div class="yw-links" role="group" aria-labelledby="tfp-title">
      <a href="https://arxiv.org/abs/2401.12798"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://aclanthology.org/2025.findings-naacl.255/"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-pages"></use></svg>Proceedings</a>
      <a href="https://github.com/wyy-code/TFP"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="pipea">
    <div class="yw-venue">ACM TKDD 2025</div>
    <h4 id="pipea-title"><a href="https://doi.org/10.1145/3742436">Understanding and Guiding Weakly Supervised Entity Alignment with Potential Isomorphism Propagation</a></h4>
    <div class="yw-authors">Haifeng Sun, <strong>Yuanyi Wang</strong>, Han Li, Wei Tang, Zirui Zhuang, Qi Qi, Jingyu Wang</div>
    <div class="yw-links" role="group" aria-labelledby="pipea-title">
      <a href="https://doi.org/10.1145/3742436"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/PipEA"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="nexus">
    <div class="yw-venue">Nexus 2025</div>
    <h4 id="nexus-title"><a href="https://www.cell.com/nexus/pdf/S2950-1601(25)00049-X.pdf">Democratizing AI Through Model Fusion: A Comprehensive Review and Future Directions</a></h4>
    <div class="yw-authors">Qi Zhou, Yiming Zhang, Yanggan Gu, <strong>Yuanyi Wang</strong>, Zhijie Sang, Zhaoyi Yan, Zhen Li, Shengyu Zhang, Fei Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="nexus-title">
      <a href="https://www.cell.com/nexus/pdf/S2950-1601(25)00049-X.pdf"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
    </div>
  </article>

  <h3 class="yw-year" id="pub-2024">2024</h3>
  <article class="yw-paper" id="madga">
    <div class="yw-venue">ICDM 2024</div>
    <h4 id="madga-title"><a href="https://arxiv.org/abs/2410.08877">Interdependency Matters: Graph Alignment for Multivariate Time Series Anomaly Detection</a></h4>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Haifeng Sun, Chengsen Wang, Mengde Zhu, Jingyu Wang, Wei Tang, Qi Qi, Zirui Zhuang, Jianxin Liao</div>
    <div class="yw-links" role="group" aria-labelledby="madga-title">
      <a href="https://arxiv.org/abs/2410.08877"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/MADGA"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="desalign">
    <div class="yw-venue">ICDE 2024</div>
    <h4 id="desalign-title"><a href="https://arxiv.org/abs/2401.17859">Towards Semantic Consistency: Dirichlet Energy Driven Robust Multi-Modal Entity Alignment</a></h4>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Haifeng Sun, Jiabo Wang, Jingyu Wang, Wei Tang, Qi Qi, Shaoling Sun, Jianxin Liao</div>
    <div class="yw-links" role="group" aria-labelledby="desalign-title">
      <a href="https://arxiv.org/abs/2401.17859"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/DESAlign"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="pmmea">
    <div class="yw-venue">ICMR 2024 <span class="yw-award"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-star"></use></svg>Best Paper Candidate</span></div>
    <h4 id="pmmea-title"><a href="https://dl.acm.org/doi/10.1145/3652583.3658085">Multi-modal Entity Alignment via Position-enhanced Multi-label Propagation</a></h4>
    <div class="yw-authors">Wei Tang, <strong>Yuanyi Wang</strong></div>
    <div class="yw-links" role="group" aria-labelledby="pmmea-title">
      <a href="https://dl.acm.org/doi/10.1145/3652583.3658085"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/OceanTangWei/PMMEA"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="logexpert">
    <div class="yw-venue">ICSE 2024 · NIER</div>
    <h4 id="logexpert-title"><a href="https://dl.acm.org/doi/abs/10.1145/3639476.3639773">LogExpert: Log-based Recommended Resolutions Generation using Large Language Model</a></h4>
    <div class="yw-authors">Jiabo Wang, Guojun Chu, Jingyu Wang, Haifeng Sun, Qi Qi, <strong>Yuanyi Wang</strong>, Ji Qi, Jianxin Liao</div>
    <div class="yw-links" role="group" aria-labelledby="logexpert-title">
      <a href="https://dl.acm.org/doi/abs/10.1145/3639476.3639773"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
    </div>
  </article>
  </div>
</section>

<section id="preprints" aria-labelledby="yw-preprints">
  <h2 id="yw-preprints"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-pages"></use></svg><span>Workshop paper &amp; preprints</span></h2>
  <article class="yw-paper" id="access-sets">
    <div class="yw-venue">ICML 2026 <span class="yw-track">Workshop on Weight-Space Symmetries</span></div>
    <h3 id="access-sets-title"><a href="https://arxiv.org/abs/2605.29489">Access Sets Matter: Budgeting Expert Reads for Scalable Weight-Space Model Merging</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yanggan Gu, Su Lu, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="access-sets-title">
      <a href="https://arxiv.org/abs/2605.29489"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/mergepipe"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="mergepipe-data">
    <div class="yw-venue yw-preprint">Preprint · 2026 <span class="yw-equal">Co-first author</span></div>
    <h3 id="mergepipe-data-title"><a href="https://arxiv.org/abs/2612.04074">MergePipe: A Budget-Aware Data Management System for Scalable LLM Merging</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Guanghao Zhu, Yanggan Gu, Su Lu, Yifan Yang, Xijun Xiang, Xuhuan Li, Kunxi Li, Zihao Wang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="mergepipe-data-title">
      <a href="https://arxiv.org/abs/2612.04074"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/mergepipe"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="mergepipe">
    <div class="yw-venue yw-preprint">Preprint · 2026</div>
    <h3 id="mergepipe-title"><a href="https://arxiv.org/abs/2602.13273">MergePipe: A Budget-Aware Parameter Management System for Scalable LLM Merging</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yanggan Gu, Zihao Wang, Kunxi Li, Yifan Yang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="mergepipe-title">
      <a href="https://arxiv.org/abs/2602.13273"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/mergepipe"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="fusioneval">
    <div class="yw-venue yw-preprint">Preprint · 2026</div>
    <h3 id="fusioneval-title"><a href="https://arxiv.org/abs/2610.30162">FusionEval: Benchmarking Model Fusion for Large Language Models</a></h3>
    <div class="yw-authors">Shuo Cai, Yanggan Gu, Yuhang Liu, Su Lu, <strong>Yuanyi Wang</strong>, Yang Yu, Zhen Li, Zhitian Hou, Guanghao Zhu, Ming Li, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="fusioneval-title">
      <a href="https://arxiv.org/abs/2610.30162"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/Baicaihaochi/FusionEval_Benchmark"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="infimed2">
    <div class="yw-venue yw-preprint">Preprint · 2026</div>
    <h3 id="infimed2-title"><a href="https://arxiv.org/abs/2609.34798">InfiMed2: Medical MLLMs from Heterogeneous Evidence and Stability-Aware Explanatory Supervision</a></h3>
    <div class="yw-authors">Guanghao Zhu, Zeyu Liu, Zhitian Hou, Pengkai Wang, Zhijie Sang, Shuo Cai, Yang Yu, <strong>Yuanyi Wang</strong>, Yanggan Gu, Congkai Xie, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="infimed2-title">
      <a href="https://arxiv.org/abs/2609.34798"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
    </div>
  </article>

  <article class="yw-paper" id="routing-drift">
    <div class="yw-venue yw-preprint">Preprint · 2026 <span class="yw-equal">Co-first author</span></div>
    <h3 id="routing-drift-title"><a href="https://arxiv.org/abs/2609.32821">Routing Drift Alone Does Not Diagnose Failure in Merged MoE LLMs</a></h3>
    <div class="yw-authors"><strong>Yuanyi Wang</strong>, Yanggan Gu, Su Lu, Guanghao Zhu, Pengkai Wang, Yifan Yang, Congkai Xie, Zhaoyi Yan, Jianmin Wu, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="routing-drift-title">
      <a href="https://arxiv.org/abs/2609.32821"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
      <a href="https://github.com/wyy-code/SRR"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-code"></use></svg>Code</a>
    </div>
  </article>

  <article class="yw-paper" id="coevalchain">
    <div class="yw-venue yw-preprint">Preprint · 2026</div>
    <h3 id="coevalchain-title"><a href="https://arxiv.org/abs/2602.08229">Toward Reliable LLM Evaluation: Process-Aware Measurement and Auditable Collaboration</a></h3>
    <div class="yw-authors">Yifan Yang, Xijun Xiang, <strong>Yuanyi Wang</strong>, Jinjia Li, Puhao Zheng, Ningcong Gao, Zhijie Sang, Jianmin Wu, Ming Li, Hongxia Yang</div>
    <div class="yw-links" role="group" aria-labelledby="coevalchain-title">
      <a href="https://arxiv.org/abs/2602.08229"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
    </div>
  </article>

  <article class="yw-paper" id="pde">
    <div class="yw-venue yw-preprint">Preprint · 2026 <span class="yw-equal">Co-first author</span></div>
    <h3 id="pde-title"><a href="https://arxiv.org/abs/2605.14546">Discovering Physical Directions in Weight Space: Composing Neural PDE Experts</a></h3>
    <div class="yw-authors">Pengkai Wang, Pengwei Liu, <strong>Yuanyi Wang</strong>, Guanyu Chen, Xingyu Ren, Xiaolong Li, Zhongkai Hao, Yuting Kong, Qixin Zhang, Dong Ni</div>
    <div class="yw-links" role="group" aria-labelledby="pde-title">
      <a href="https://arxiv.org/abs/2605.14546"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-paper"></use></svg>Paper</a>
    </div>
  </article>
</section>

<span class="yw-jump" id="-educations"></span>
<span class="yw-jump" id="-education"></span>
<span class="yw-jump" id="educations"></span>
<section id="education" aria-labelledby="yw-education">
  <h2 id="yw-education"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-school"></use></svg><span>Education</span></h2>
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
  <h2 id="yw-honors"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-award"></use></svg><span>Selected honors &amp; awards</span></h2>
  <div class="yw-timeline">
    <div><span>2025</span><p>Outstanding Thesis Award and Outstanding Postgraduate of Beijing</p></div>
    <div><span>2024</span><p>National Scholarship and <a href="#pmmea">Best Paper Candidate</a> at ACM ICMR</p></div>
    <div><span>2022</span><p>Outstanding Graduate of Beijing</p></div>
    <div><span>2021</span><p>Star of Youth Studies, awarded to ten BUPT students each year</p></div>
  </div>
</section>

<section id="academic-service" aria-labelledby="yw-service">
  <h2 id="yw-service"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-service"></use></svg><span>Academic service</span></h2>
  <p>I have reviewed for ICLR, NeurIPS, ICML, The Web Conference, ACL, <em>IEEE Transactions on Neural Networks and Learning Systems</em>, and <em>SoftwareX</em>.</p>
</section>

<section id="outside-research" aria-labelledby="yw-outside">
  <h2 id="yw-outside"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-sport"></use></svg><span>Outside research</span></h2>
  <p>I competed in the hammer throw for BUPT’s track and field team and placed fifth in Beijing’s amateur division. I also enjoy basketball, table tennis, badminton, and strength training.</p>
  <a class="yw-top" href="#about-me"><svg class="yw-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><use href="#yw-i-up"></use></svg>Back to top</a>
</section>
</div>
