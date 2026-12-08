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

{% include chasing_panel.html %}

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
