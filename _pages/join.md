---
layout: page
title: Join Us
permalink: /join/
description: How to join RespAI Lab, for students who want to do research for its own sake.
nav: true
nav_order: 5
---

<style>
.jr { line-height: 1.65; }
.jr h2 { margin: 3.5rem 0 1rem; }
.jr-hero { font-size: clamp(2.6rem, 8vw, 5rem); font-weight: 800; line-height: 1.02; letter-spacing: -.02em; margin: 1rem 0; }
.jr-quote { border-left: 6px solid var(--global-theme-color); padding-left: 1.25rem; font-size: 1.35rem; margin: 1.5rem 0; }
.jr-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: .9rem; margin: 1rem 0; }
.jr-grid > div { border: 1px solid var(--global-divider-color); border-radius: 12px; padding: 1rem 1.15rem; }
.jr-grid strong { display: block; margin-bottom: .3rem; }
.jr-grid p, .jr-grid ul { margin: 0; }
.jr-grid ul { padding-left: 1.1rem; }
.jr-goal { border: 2px solid var(--global-theme-color); border-radius: 14px; padding: 1.5rem; font-size: 1.5rem; font-weight: 700; line-height: 1.35; margin: 1rem 0; }
.jr-nums { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 1rem; margin: 1rem 0; }
.jr-nums b { display: block; font-size: 3rem; line-height: 1; color: var(--global-theme-color); }
.jr table { width: 100%; border-collapse: collapse; }
.jr th, .jr td { border-bottom: 1px solid var(--global-divider-color); padding: .6rem .75rem .6rem 0; vertical-align: top; text-align: left; }
.jr td:first-child { white-space: nowrap; font-weight: 700; }
.jr-path { list-style: none; padding: 0; margin: 1.5rem 0 0; }
.jr-path li { position: relative; margin: 0; padding: 0 0 1.75rem 3.25rem; }
.jr-path li::before { content: attr(data-n); position: absolute; left: 0; top: -.15rem; width: 2.1rem; height: 2.1rem; border-radius: 50%; border: 3px solid var(--global-theme-color); background: var(--global-bg-color); font-weight: 800; display: flex; align-items: center; justify-content: center; z-index: 1; }
.jr-path li::after { content: ""; position: absolute; left: 1rem; top: 1.9rem; bottom: .1rem; width: 3px; background: var(--global-theme-color); }
.jr-path li:last-child::after { display: none; }
.jr-path strong { display: block; }
.jr-path em { display: block; font-style: normal; opacity: .7; font-size: .92em; }
.jr-chips { display: flex; flex-wrap: wrap; gap: .5rem; padding: 0; list-style: none; }
.jr-chips li { border: 1px solid var(--global-theme-color); border-radius: 999px; padding: .3rem .9rem; font-weight: 700; }
.jr-cta { display: inline-block; border: 2px solid var(--global-theme-color); border-radius: 8px; padding: .6rem 1.2rem; font-weight: 700; }
.jr-map { margin: 2rem 0 1rem; }
.jr-v { display: grid; grid-template-columns: 9.5rem 1fr 2.5rem; gap: .75rem; align-items: center; padding: .3rem 0; }
.jr-v > span:first-child { font-weight: 700; }
.jr-v b { text-align: right; }
.jr-dots { display: flex; flex-wrap: wrap; gap: 4px; }
.jr-dots i, .jr-key i { width: 18px; height: 18px; border-radius: 4px; background: var(--global-theme-color); border: 2px solid var(--global-theme-color); display: inline-block; }
.jr-dots i.w, .jr-key i.w { background: transparent; }
.jr-key i { vertical-align: middle; margin: 0 .35rem 0 0; }
.jr-key i.w { margin-left: 1.25rem; }
.jr-people { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: .7rem; padding: 0; list-style: none; }
.jr-people li { border-left: 3px solid var(--global-theme-color); padding: .35rem .8rem; }
.jr-people b, .jr-people span { display: block; }
.jr-people span { font-size: .9rem; opacity: .75; }
.jr table .jr-chips { margin: 0; }
@media (max-width: 500px) { .jr-v { grid-template-columns: 6.5rem 1fr 2rem; } .jr-dots i { width: 13px; height: 13px; } .jr td:first-child { white-space: normal; } }
.jr-now { background: #0d0e22; color: #fff; border-radius: 22px; padding: 1.75rem 1.5rem 1rem; margin: 2.5rem 0; }
.jr .jr-now h2 { color: #fff; margin: 0 0 1.25rem; }
.jr-tiles { display: grid; grid-template-columns: repeat(4, 1fr); gap: .85rem; }
.jr-tile { background: #171936; border: 1px solid #2b2e55; border-radius: 14px; padding: 1.1rem; display: flex; flex-direction: column; transition: border-color .2s, transform .2s; }
.jr-tile:hover { border-color: #ff4fd8; transform: translateY(-3px); }
.jr-tile.wide { grid-column: span 2; }
.jr-tile svg { width: 100%; height: 84px; margin-bottom: .85rem; }
.jr-tile h3 { color: #fff; font-size: 1.08rem; font-weight: 800; margin: 0 0 .35rem; line-height: 1.25; }
.jr-tile p { color: #c4c6e4; margin: 0; font-size: .95rem; line-height: 1.5; }
.jr-note { color: #9a9dc4; font-size: .9rem; margin: 1rem 0 0; }
@media (max-width: 860px) { .jr-tiles { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 560px) { .jr-tiles { grid-template-columns: 1fr; } .jr-tile.wide { grid-column: span 1; } }
@media (prefers-reduced-motion: reduce) { .jr-tile { transition: none; } .jr-tile:hover { transform: none; } }
.jr-goal p { margin: 0; }
.jr-goal p + p { margin-top: .9rem; color: var(--global-theme-color); }
</style>

<div class="jr">

<p class="jr-hero">Go deep<br>or go home.</p>

<p class="jr-quote">"When you go to hunt, hunt for rhino. If you fail, people will say anyway it was very difficult. If you succeed, you get all the glory."</p>

<p>This page is for students who come to research out of passion. There are no grades and no credits here. If you need a graded semester project, see <a href="{{ '/minor-major/' | relative_url }}">Minor/Major Projects</a> instead.</p>

<p><a class="jr-cta" href="#how-to-join">How to join</a></p>

<h2>Why we do research</h2>

<p>Technology cuts both ways. AI can do a great deal of good, and it can do real harm. We study today's AI systems deeply, find where they are weak, and make them more capable and more trustworthy. The larger aim is to help people: better healthcare, lower costs, easier lives.</p>

<p>So we pick the most pressing problems and the newest technology, and we contribute something there.</p>

<div class="jr-now">
  <h2>What we are chasing now</h2>
  <div class="jr-tiles">
    <div class="jr-tile wide"><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 66 C20 30 70 30 70 52 C70 72 38 70 42 50" stroke="#565a86" stroke-width="3"/><path d="M70 52 C72 16 140 10 140 40 C140 68 96 66 100 40" stroke="#47e5ff" stroke-width="3"/><path d="M140 40 C146 2 228 0 224 36 C221 64 172 62 176 34" stroke="#ff4fd8" stroke-width="4"/><path d="M168 42 L176 32 L186 40" stroke="#ff4fd8" stroke-width="4"/></svg><h3>Recursive self-improvement</h3><p>Can AI make itself better, and who checks what changed?</p></div>
    <div class="jr-tile wide"><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="12" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="12" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="12" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="12" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="30" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="30" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="30" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="30" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="48" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="48" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="48" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="48" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="66" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="66" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="66" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="66" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="84" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="84" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="84" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="84" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="102" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="102" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="102" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="102" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="120" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="120" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="120" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="120" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="138" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="138" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="138" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="138" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="156" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="156" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="156" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="156" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="174" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="174" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="174" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="174" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="192" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="192" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="192" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="192" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="210" y="8" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="210" y="25" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="210" y="42" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/><rect x="210" y="59" width="14" height="13" rx="3" stroke="#565a86" stroke-width="2" fill="none"/></svg><h3>Weight-space programming</h3><p>Can we write a network's weights directly, without training it?</p></div>
    <div class="jr-tile "><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 24 Q62 -2 106 24 Q62 50 18 24 Z" stroke="#47e5ff" stroke-width="3"/><circle cx="62" cy="24" r="8" fill="#47e5ff"/><path d="M134 24 Q178 50 222 24" stroke="#565a86" stroke-width="3"/><path d="M154 40 L149 48 M178 44 L178 53 M202 40 L207 48" stroke="#565a86" stroke-width="2"/><path d="M18 66 H106" stroke="#47e5ff" stroke-width="4"/><path d="M134 66 C150 50 162 80 178 62 C192 48 204 78 222 60" stroke="#ff4fd8" stroke-width="4"/></svg><h3>Alignment faking</h3><p>Does it behave only while it thinks it is watched?</p></div>
    <div class="jr-tile "><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="10" y="26" width="30" height="24" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="48" y="26" width="30" height="24" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="86" y="26" width="30" height="24" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="124" y="26" width="30" height="24" rx="3" stroke="#ff4fd8" stroke-width="2" fill="#ff4fd8"/><rect x="162" y="26" width="30" height="24" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="200" y="26" width="30" height="24" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><path d="M139 52 C139 74 178 74 200 74" stroke="#ff4fd8" stroke-width="3"/><path d="M192 68 L202 74 L192 80" stroke="#ff4fd8" stroke-width="3"/></svg><h3>Backdoor attacks</h3><p>What can one hidden trigger switch on?</p></div>
    <div class="jr-tile "><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="32" cy="40" r="9" fill="#ff4fd8"/><path d="M32 40 L78 18" stroke="#565a86" stroke-width="1.5"/><circle cx="78" cy="18" r="7" fill="#ff4fd8"/><path d="M32 40 L80 60" stroke="#565a86" stroke-width="1.5"/><circle cx="80" cy="60" r="7" fill="#ff4fd8"/><path d="M32 40 L124 40" stroke="#565a86" stroke-width="1.5"/><circle cx="124" cy="40" r="6" fill="#ff4fd8"/><path d="M32 40 L128 10" stroke="#565a86" stroke-width="1.5"/><circle cx="128" cy="10" r="5" fill="#47e5ff"/><path d="M32 40 L130 70" stroke="#565a86" stroke-width="1.5"/><circle cx="130" cy="70" r="5" fill="#ff4fd8"/><path d="M32 40 L172 22" stroke="#565a86" stroke-width="1.5"/><circle cx="172" cy="22" r="5" fill="#47e5ff"/><path d="M32 40 L174 58" stroke="#565a86" stroke-width="1.5"/><circle cx="174" cy="58" r="4" fill="#ff4fd8"/><path d="M32 40 L218 40" stroke="#565a86" stroke-width="1.5"/><circle cx="218" cy="40" r="5" fill="#47e5ff"/><path d="M32 40 L216 12" stroke="#565a86" stroke-width="1.5"/><circle cx="216" cy="12" r="4" fill="#47e5ff"/><path d="M32 40 L220 68" stroke="#565a86" stroke-width="1.5"/><circle cx="220" cy="68" r="4" fill="#47e5ff"/></svg><h3>Emergent misalignment</h3><p>Why does one narrow bad habit spread everywhere?</p></div>
    <div class="jr-tile "><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M34 40 H66" stroke="#565a86" stroke-width="2"/><path d="M60 34 L68 40 L60 46" stroke="#565a86" stroke-width="2"/><path d="M92 40 H124" stroke="#565a86" stroke-width="2"/><path d="M118 34 L126 40 L118 46" stroke="#565a86" stroke-width="2"/><path d="M150 40 H182" stroke="#565a86" stroke-width="2"/><path d="M176 34 L184 40 L176 46" stroke="#565a86" stroke-width="2"/><rect x="8" y="28" width="24" height="24" rx="3" stroke="#47e5ff" stroke-width="2" fill="none"/><rect x="66" y="28" width="24" height="24" rx="3" stroke="#47e5ff" stroke-width="2" fill="none"/><rect x="124" y="28" width="24" height="24" rx="3" stroke="#47e5ff" stroke-width="2" fill="none"/><rect x="182" y="28" width="24" height="24" rx="3" stroke="#ff4fd8" stroke-width="2" fill="none"/><path d="M78 28 C100 2 160 2 194 24" stroke="#ff4fd8" stroke-width="2" stroke-dasharray="5 5"/></svg><h3>Agent safety</h3><p>What goes wrong when AI acts, not just talks?</p></div>
    <div class="jr-tile wide"><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M30 40 C80 40 90 12 140 12 H206" stroke="#565a86" stroke-width="2" stroke-dasharray="5 5"/><path d="M30 40 C80 40 90 68 140 68 H206" stroke="#565a86" stroke-width="2" stroke-dasharray="5 5"/><path d="M30 40 H206" stroke="#ff4fd8" stroke-width="3" stroke-dasharray="5 5"/><circle cx="30" cy="40" r="10" fill="#47e5ff"/><circle cx="212" cy="12" r="6" fill="#565a86"/><circle cx="212" cy="68" r="6" fill="#565a86"/><circle cx="212" cy="40" r="8" fill="#ff4fd8"/></svg><h3>World models</h3><p>Can an agent imagine what will happen before it acts?</p></div>
    <div class="jr-tile"><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M8 52 L24 34 L40 58 L56 24 L72 46 L88 30 L104 56 L120 20 L136 42 L152 30" stroke="#47e5ff" stroke-width="3"/><path d="M152 30 L168 54 L184 22 L200 40 L216 28 L232 44" stroke="#ff4fd8" stroke-width="3" stroke-dasharray="6 6"/><path d="M152 6 V74" stroke="#565a86" stroke-width="1.5"/></svg><h3>Time series foundation models</h3><p>Can one model forecast what it has never seen?</p></div>
    <div class="jr-tile"><svg viewBox="0 0 240 80" fill="none" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="24" y="8" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="#2b2e55"/><rect x="24" y="30" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="24" y="52" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="64" y="8" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="#2b2e55"/><rect x="64" y="30" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="64" y="52" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="104" y="8" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="#2b2e55"/><rect x="104" y="30" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="104" y="52" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="144" y="8" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="#2b2e55"/><rect x="144" y="30" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="144" y="52" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="184" y="8" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="#2b2e55"/><rect x="184" y="30" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="none"/><rect x="184" y="52" width="36" height="18" rx="3" stroke="#565a86" stroke-width="2" fill="#ff4fd8"/></svg><h3>Tabular foundation models</h3><p>Can a model learn a new table without training on it?</p></div>
  </div>
  <p class="jr-note">The frontier moves fast, so this list changes with it.</p>
</div>

<h2>Where we stand, and where we are going</h2>

<div class="jr-goal">
  <p>RespAI is already a top lab for CORE A* publications.</p>
  <p>Next: to be one of the best AI research labs in India, with work the whole world recognises.</p>
</div>

<h2>What we have done</h2>

<div class="jr-nums">
  <div><b>15+</b>CORE A* papers</div>
  <div><b>55+</b>papers in all, workshops included</div>
  <div><b>3000+</b>citations to Dr. Mandal's research</div>
</div>

<div class="jr-map">
  <div class="jr-v"><span>ICML</span><span class="jr-dots" role="img" aria-label="3 main or journal, 10 workshop or short"><i></i><i></i><i></i><i class="w"></i><i class="w"></i><i class="w"></i><i class="w"></i><i class="w"></i><i class="w"></i><i class="w"></i><i class="w"></i><i class="w"></i><i class="w"></i></span><b>13</b></div>
  <div class="jr-v"><span>NeurIPS</span><span class="jr-dots" role="img" aria-label="1 main or journal, 1 workshop or short"><i></i><i class="w"></i></span><b>2</b></div>
  <div class="jr-v"><span>ICLR</span><span class="jr-dots" role="img" aria-label="0 main or journal, 2 workshop or short"><i class="w"></i><i class="w"></i></span><b>2</b></div>
  <div class="jr-v"><span>AAAI</span><span class="jr-dots" role="img" aria-label="3 main or journal, 3 workshop or short"><i></i><i></i><i></i><i class="w"></i><i class="w"></i><i class="w"></i></span><b>6</b></div>
  <div class="jr-v"><span>EMNLP</span><span class="jr-dots" role="img" aria-label="7 main or journal, 0 workshop or short"><i></i><i></i><i></i><i></i><i></i><i></i><i></i></span><b>7</b></div>
  <div class="jr-v"><span>AACL</span><span class="jr-dots" role="img" aria-label="3 main or journal, 0 workshop or short"><i></i><i></i><i></i></span><b>3</b></div>
  <div class="jr-v"><span>COLM</span><span class="jr-dots" role="img" aria-label="1 main or journal, 0 workshop or short"><i></i></span><b>1</b></div>
  <div class="jr-v"><span>KDD</span><span class="jr-dots" role="img" aria-label="1 main or journal, 0 workshop or short"><i></i></span><b>1</b></div>
  <div class="jr-v"><span>CVPR and ICCV</span><span class="jr-dots" role="img" aria-label="0 main or journal, 4 workshop or short"><i class="w"></i><i class="w"></i><i class="w"></i><i class="w"></i></span><b>4</b></div>
  <div class="jr-v"><span>ACM Multimedia</span><span class="jr-dots" role="img" aria-label="1 main or journal, 0 workshop or short"><i></i></span><b>1</b></div>
  <div class="jr-v"><span>WACV</span><span class="jr-dots" role="img" aria-label="2 main or journal, 0 workshop or short"><i></i><i></i></span><b>2</b></div>
  <div class="jr-v"><span>IEEE Transactions</span><span class="jr-dots" role="img" aria-label="8 main or journal, 0 workshop or short"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></span><b>8</b></div>
  <div class="jr-v"><span>TMLR</span><span class="jr-dots" role="img" aria-label="1 main or journal, 0 workshop or short"><i></i></span><b>1</b></div>
  <div class="jr-v"><span>Other venues</span><span class="jr-dots" role="img" aria-label="7 main or journal, 0 workshop or short"><i></i><i></i><i></i><i></i><i></i><i></i><i></i></span><b>7</b></div>
</div>

<p class="jr-key"><i></i> Main conference or journal <i class="w"></i> Workshop or short paper</p>

<p>Counts cover Dr. Mandal and the lab. Titles and details are on the <a href="{{ '/publications/' | relative_url }}">publications page</a>.</p>

<h2>Where we aim to publish, and why there</h2>

<table>
  <tr><td>Machine learning</td><td><ul class="jr-chips"><li>NeurIPS</li><li>ICML</li><li>ICLR</li></ul></td></tr>
  <tr><td>Language</td><td><ul class="jr-chips"><li>COLM</li><li>ACL</li><li>EMNLP</li><li>NAACL</li></ul></td></tr>
  <tr><td>All of AI</td><td><ul class="jr-chips"><li>AAAI</li><li>IJCAI</li></ul></td></tr>
  <tr><td>Vision</td><td><ul class="jr-chips"><li>CVPR</li><li>ICCV</li><li>ECCV</li></ul></td></tr>
  <tr><td>Data and robot learning</td><td><ul class="jr-chips"><li>KDD</li><li>CoRL</li></ul></td></tr>
  <tr><td>Journals</td><td><ul class="jr-chips"><li>JMLR</li><li>TMLR</li><li>TACL</li><li>IEEE TPAMI</li></ul></td></tr>
</table>

<div class="jr-grid">
  <div><strong>It is hard</strong><p>In 2026, NeurIPS, ICML and ICLR each accepted only about one submission in four.</p></div>
  <div><strong>Who is there</strong><p>Researchers from the leading universities and from labs such as Google DeepMind, OpenAI, Meta and Microsoft. You are measured against them.</p></div>
  <div><strong>What you gain</strong><p>Tough reviews that make you better, work that others build on, and doors to PhD and MS programmes, research labs and strong startups.</p></div>
</div>

<h2>Why depth matters</h2>

<p>Anyone can run a model. Few can say why it failed. When you go deep you see problems others walk past, you can defend every number, and your next idea comes faster. We want quality and quantity: each paper done properly, and papers coming steadily.</p>

<h2>From knowing nothing to a paper</h2>

<p>This is a typical path, not a deadline. I mentor newcomers directly.</p>

<ol class="jr-path">
  <li data-n="1"><strong>Build the base</strong>Python, PyTorch, the maths you need, and a small language model you write yourself.<em>About the first month</em></li>
  <li data-n="2"><strong>Learn to read papers</strong>Question what the authors claim and what they missed. Keep your own notes. Present in the weekly meeting.<em>Months 2 and 3</em></li>
  <li data-n="3"><strong>Reproduce a result</strong>Get someone else's number yourself. This is where most real learning happens.<em>Months 2 and 3</em></li>
  <li data-n="4"><strong>Find your question and test it</strong>Run experiments. Most will fail. Work out why, and run the next one.<em>Months 4 to 6</em></li>
  <li data-n="5"><strong>Write and submit</strong>A good idea badly written is lost. You do the writing, with detailed feedback.<em>Months 6 to 9</em></li>
  <li data-n="6"><strong>Face the reviews</strong>Answer them. If it is rejected, improve it and submit again. Rejection is a normal part of the work.<em>After that</em></li>
</ol>

<h2>Our culture</h2>

<div class="jr-grid">
  <div><strong>Weekly meeting</strong><p>Lots of questions and lots of input. People who are not on your problem challenge it too.</p></div>
  <div><strong>Life happens</strong><p>If your health is bad, take 10 or 15 days. That is completely fine.</p></div>
  <div><strong>But do not go quiet</strong><p>If you disappear, you drift out of the lab. Sincerity shows in how you talk and present, and it is what I care about.</p></div>
  <div><strong>What you get</strong><p>GPUs, API credits and my direct mentoring.</p></div>
</div>

<h2>What we expect</h2>

<div class="jr-grid">
  <div><strong>Read</strong><p>Beyond what you are assigned. Good ideas are built from small ideas in many papers.</p></div>
  <div><strong>Code</strong><p>Use LLMs as assistants, but you are the coder in charge. Read the documentation and check every call.</p></div>
  <div><strong>Stay consistent</strong><p>Results come late. Keep going through failed runs and rejections.</p></div>
  <div><strong>Be honest</strong><p>No invented numbers, no copied text. Report what failed.</p></div>
</div>

<p><strong>This is not for you</strong> if you want a certificate, a quick line on your CV, or work you do only when a deadline is near.</p>

<h2>Where our students have gone</h2>

<p><strong>Universities</strong></p>

<ul class="jr-chips">
  <li>Carnegie Mellon University</li><li>EPFL</li><li>University of Amsterdam</li><li>University of Southern California</li><li>Arizona State University</li>
</ul>

<p><strong>Companies and labs</strong></p>

<ul class="jr-chips">
  <li>Amazon</li><li>TCS Research</li><li>InVideo</li><li>Birla AI Labs</li><li>BNP Paribas</li>
</ul>

<p>Others have joined strong startups and MS programmes, and some are preparing to apply directly for PhDs.</p>

<h2>Who we work with</h2>

<ul class="jr-people">
  <li><b>Mohan Kankanhalli</b><span>National University of Singapore</span></li>
  <li><b>Yash Sinha</b><span>BITS Pilani</span></li>
  <li><b>Dhruv Kumar</b><span>BITS Pilani</span></li>
  <li><b>Krishna Garg</b><span>University of Oxford</span></li>
  <li><b>Manit Baser</b><span>National University of Singapore</span></li>
  <li><b>Ankur Mali</b><span>University of South Florida</span></li>
  <li><b>Shirish Karande</b><span>TCS Research</span></li>
  <li><b>Sudipta Roy</b><span>UNSW Bengaluru</span></li>
  <li><b>Birla AI Labs</b><span>Research lab</span></li>
</ul>

<p>And the list keeps growing.</p>

<h2 id="how-to-join">How to join</h2>

<p>Anyone can apply, from KIIT or outside. What we ask for is dedication, hard work and sincerity. Email <a href="mailto:murari.nus@gmail.com">murari.nus@gmail.com</a> with:</p>

<ul>
  <li>who you are and what you are studying</li>
  <li>one paper you read, and something in it you doubt or did not understand</li>
  <li>something you built or tried, with a link if you have one</li>
  <li>the hours you can give each week</li>
</ul>

</div>
