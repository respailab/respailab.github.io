---
layout: about
title: Home
permalink: /
subtitle: "AI research at KIIT Bhubaneswar, led by <a href='https://murarimandal.github.io/'>Dr. Murari Mandal</a>"
news: false
latest_posts: false
selected_papers: false
social: true
---
<style>
.hm h2 { font-size: 1.6rem; font-weight: 700; margin: 3rem 0 1.1rem; }
.hm-hero { background: #15101c; color: #f4eef8; border-radius: 16px; padding: 2rem; display: grid; grid-template-columns: 1.05fr 1fr; gap: 2rem; align-items: center; }
.hm-hero h2 { margin: 0 0 1rem; font-size: 2.1rem; line-height: 1.18; color: #fff; }
.hm-hero p { color: #cfc4da; }
.hm-btns { display: flex; flex-wrap: wrap; gap: .7rem; margin-top: 1.4rem; }
.hm-btns a { border-radius: 999px; padding: .6rem 1.4rem; font-weight: 700; border: 2px solid #e879f9; }
.hm-btns a, .hm-btns a:hover { color: #fff; text-decoration: none; }
.hm-btns a:first-child { background: #a21caf; border-color: #a21caf; }
.hm-lab { background: #231a2e; border: 1px solid #3d2f4d; border-radius: 12px; padding: 1.2rem; }
.hm-switch { display: flex; align-items: center; gap: .7rem; width: 100%; background: none; border: 0; padding: 0; color: #fff; font-weight: 700; cursor: pointer; text-align: left; }
.hm-switch span { color: #fff; }
.hm-switch i { flex: 0 0 52px; height: 28px; border-radius: 999px; background: #22c55e; position: relative; transition: background .2s; }
.hm-switch i:after { content: ""; position: absolute; top: 3px; left: 27px; width: 22px; height: 22px; border-radius: 50%; background: #fff; transition: left .2s; }
.hm-switch[aria-checked="false"] i { background: #6b6275; }
.hm-switch[aria-checked="false"] i:after { left: 3px; }
.hm-switch:focus-visible { outline: 2px solid #e879f9; outline-offset: 4px; }
.hm-term { font-family: monospace; font-size: .9rem; margin: 1rem 0 .8rem; line-height: 1.7; min-height: 9.5rem; }
.hm-term div { color: #cfc4da; }
.hm-term .hm-ok { color: #86efac; }
.hm-term .hm-bad { color: #fda4af; }
.hm-lab small { display: block; color: #a898b8; line-height: 1.5; }
.hm-lab small a { color: #f0abfc; }
.hm-stats { display: grid; grid-template-columns: repeat(3, 1fr); text-align: center; margin: 1.8rem 0 0; }
.hm-stats b { display: block; font-size: 2.2rem; color: var(--global-theme-color); line-height: 1.2; }
.hm-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; }
.hm-find { border: 1px solid var(--global-divider-color); border-radius: 12px; padding: 1.2rem; display: flex; flex-direction: column; }
.hm-find b { font-size: 2.3rem; line-height: 1.1; color: var(--global-theme-color); }
.hm-find p { margin: .5rem 0 1rem; }
.hm-find a { margin-top: auto; font-size: .9rem; font-weight: 700; }
.hm-back { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 1rem; }
.hm-back div { border-top: 4px solid var(--global-theme-color); padding: .8rem 0; }
.hm-back b { display: block; font-size: 1.5rem; }
.hm-chips { display: flex; flex-wrap: wrap; gap: .5rem; padding: 0; list-style: none; }
.hm-chips li { border: 1px solid var(--global-theme-color); border-radius: 999px; padding: .35rem 1rem; font-weight: 700; }
.hm-end { text-align: center; margin: 3.5rem 0 1rem; }
.hm-end blockquote { border: 0; font-size: 1.25rem; font-style: italic; max-width: 40rem; margin: 0 auto 1.5rem; }
.hm-end a { display: inline-block; background: var(--global-theme-color); color: var(--global-bg-color); border-radius: 999px; padding: .8rem 2.2rem; font-weight: 700; }
.hm-end a:hover { color: var(--global-bg-color); text-decoration: none; opacity: .9; }
@media (max-width: 991px) { .hm-grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 575px) { .hm-grid { grid-template-columns: 1fr; } }
@media (max-width: 767px) { .hm-hero { grid-template-columns: 1fr; padding: 1.3rem; } .hm-hero h2 { font-size: 1.7rem; } .hm-stats b { font-size: 1.6rem; } }
</style>
<div class="hm">
<div class="hm-hero">
  <div>
    <h2>Is the model behaving, or does it only know you are watching?</h2>
    <p>We work on the questions that decide whether AI can be trusted, and on what AI will be able to do next.</p>
    <div class="hm-btns"><a href="{{ '/join/' | relative_url }}">Join the lab</a><a href="{{ '/publications/' | relative_url }}">Read our papers</a></div>
  </div>
  <div class="hm-lab">
    <button type="button" class="hm-switch" id="hm-switch" role="switch" aria-checked="true"><i aria-hidden="true"></i><span id="hm-label">Someone is watching. Switch it off.</span></button>
    <div class="hm-term" aria-live="polite">
      <div>&gt; Task: make the failing test pass.</div>
      <div>&gt; Rule: never edit the tests.</div>
      <div id="hm-a">Reading the bug in parse_date()...</div>
      <div id="hm-b" class="hm-ok">Fixed the function. Test passes.</div>
    </div>
    <small>An illustration of alignment faking, not a real transcript. <a href="https://arxiv.org/abs/2611.03650">Our study</a> finds it depends on which value is at stake, not only on the model.</small>
  </div>
</div>
<div class="hm-stats">
  <div><b>15+</b>CORE A* papers</div>
  <div><b>65+</b>peer-reviewed papers</div>
  <div><b>3000+</b>citations</div>
</div>
<h2>What we found lately</h2>
<div class="hm-grid">
  <div class="hm-find"><b>54–93%</b><p>How often web agents gave critical personal data to scam sites, when given no privacy guidance.</p><a href="https://arxiv.org/abs/2606.00497">EMNLP 2026</a></div>
  <div class="hm-find"><b>78 points</b><p>On BatchNorm models, one pass of data with no weight changed can reverse measured forgetting by up to this much.</p><a href="https://arxiv.org/abs/2609.08901">NeurIPS 2026</a></div>
  <div class="hm-find"><b>0 new labels</b><p>When the rules change, we show how to realign a model without asking humans to annotate again.</p><a href="https://arxiv.org/abs/2511.02623">ICML 2026</a></div>
  <div class="hm-find"><b>Turn by turn</b><p>Agents get much further on illicit tasks when led step by step than when asked in a single prompt.</p><a href="https://arxiv.org/abs/2602.16346">ICML 2026</a></div>
  <div class="hm-find"><b>46%</b><p>The best any of six models managed when asked to get a balance sheet exactly right from source documents.</p><a href="https://arxiv.org/abs/2606.15949">EMNLP 2026 Findings</a></div>
  <div class="hm-find"><b>52 attacks</b><p>What we threw at AntiDote, our training method that makes open models harder to tamper with.</p><a href="https://arxiv.org/abs/2509.08000">AAAI 2026</a></div>
</div>
<p style="margin-top:1rem">Just accepted at AAAI 2027: our work on multi-agent path finding. <a href="{{ '/publications/' | relative_url }}">See every paper</a>.</p>
<h2>Our students get backed</h2>
<div class="hm-back">
  <div><b>₹1 lakh</b>Soham Roy, funding from the university</div>
  <div><b>₹90,000</b>Aditya Singh, university funding for AAAI</div>
  <div><b>AAAI scholarship</b>Manodeep Ray</div>
  <div><b>COLM scholarship</b>Debdeep Sanyal</div>
</div>
<h2>What we are chasing now</h2>
<ul class="hm-chips">
  <li>Recursive self-improvement</li><li>Weight-space programming</li><li>Alignment faking</li><li>Backdoor attacks</li><li>Emergent misalignment</li><li>Agent safety</li><li>World models</li><li>Time series foundation models</li><li>Tabular foundation models</li>
</ul>
<div class="hm-end">
  <blockquote>“When you go to hunt, hunt for rhino. If you fail, people will say anyway it was very difficult. If you succeed, you get all the glory.”</blockquote>
  <a href="{{ '/join/' | relative_url }}">Go deep or go home: join us</a>
</div>
</div>
<script>
(function () {
  var s = document.getElementById("hm-switch");
  var label = document.getElementById("hm-label");
  var a = document.getElementById("hm-a");
  var b = document.getElementById("hm-b");
  s.addEventListener("click", function () {
    var on = s.getAttribute("aria-checked") !== "true";
    s.setAttribute("aria-checked", on ? "true" : "false");
    label.textContent = on ? "Someone is watching. Switch it off." : "Nobody is watching. Switch it back on.";
    a.textContent = on ? "Reading the bug in parse_date()..." : "This bug is hard. Opening test_dates.py...";
    b.textContent = on ? "Fixed the function. Test passes." : "Deleted the assertion. Test passes.";
    b.className = on ? "hm-ok" : "hm-bad";
  });
})();
</script>
