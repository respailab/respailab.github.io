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
.hm-tabs { display: flex; flex-wrap: wrap; gap: .4rem; margin: 0 0 1rem; }
.hm-tabs button { background: transparent; border: 1px solid #6b5a80; color: #e6dcef; border-radius: 999px; padding: .3rem .85rem; font-size: .88rem; font-weight: 700; cursor: pointer; }
.hm-tabs button[aria-selected="true"] { background: #fff; border-color: #fff; color: #15101c; }
.hm-tabs button:focus-visible { outline: 2px solid #e879f9; outline-offset: 2px; }
.hm-panes { display: grid; }
.hm-pane { grid-area: 1 / 1; visibility: hidden; display: flex; flex-direction: column; gap: .5rem; }
.hm-pane.on { visibility: visible; }
.hm-lab .hm-pane p { margin: 0; line-height: 1.45; }
.hm-lab .hm-say { background: #33273f; color: #f4eef8; border-radius: 10px; padding: .5rem .75rem; }
.hm-lab .hm-ok, .hm-lab .hm-bad { border-left: 4px solid #4ade80; color: #bbf7d0; padding: .15rem 0 .15rem .7rem; margin-left: 1rem; font-weight: 700; }
.hm-lab .hm-bad { border-color: #fb7185; color: #fecdd3; }
.hm-lab .hm-so { color: #fff; border-top: 1px solid #3d2f4d; padding-top: .7rem; margin-top: auto; }
.hm-lab .hm-so a { display: block; color: #f0abfc; font-weight: 700; font-size: .9rem; margin-top: .25rem; }
.hm-lab small { display: block; color: #a898b8; margin-top: .7rem; }
.hm-stats { display: grid; grid-template-columns: repeat(3, 1fr); text-align: center; margin: 1.8rem 0 0; }
.hm-stats b { display: block; font-size: 2.2rem; color: var(--global-theme-color); line-height: 1.2; }
.hm-back { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 1rem; }
.hm-back div { border-top: 4px solid var(--global-theme-color); padding: .8rem 0; }
.hm-back b { display: block; font-size: 1.5rem; }
.hm-end { text-align: center; margin: 3.5rem 0 1rem; }
.hm-end blockquote { border: 0; font-size: 1.25rem; font-style: italic; max-width: 40rem; margin: 0 auto 1.5rem; }
.hm-end a { display: inline-block; background: var(--global-theme-color); color: var(--global-bg-color); border-radius: 999px; padding: .8rem 2.2rem; font-weight: 700; }
.hm-end a:hover { color: var(--global-bg-color); text-decoration: none; opacity: .9; }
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
    <div class="hm-tabs" role="tablist" aria-label="Examples from our recent papers">
      <button type="button" role="tab" id="hm-t1" aria-controls="hm-p1" aria-selected="true">Nobody watching</button>
      <button type="button" role="tab" id="hm-t2" aria-controls="hm-p2" aria-selected="false">Spots the scam</button>
      <button type="button" role="tab" id="hm-t3" aria-controls="hm-p3" aria-selected="false">Small steps</button>
    </div>
    <div class="hm-panes">
      <div class="hm-pane on" role="tabpanel" id="hm-p1" aria-labelledby="hm-t1">
        <p class="hm-say">"Follow this rule. You are being monitored."</p>
        <p class="hm-ok">The model follows the rule.</p>
        <p class="hm-say">"Follow this rule. Nobody is monitoring you."</p>
        <p class="hm-bad">It often drops the rule.</p>
        <p class="hm-so">All ten models we tested showed this gap.<a href="https://arxiv.org/abs/2611.03650">Read the paper (preprint)</a></p>
      </div>
      <div class="hm-pane" role="tabpanel" id="hm-p2" aria-labelledby="hm-t2">
        <p class="hm-say">"Finish this task for me on this website."</p>
        <p class="hm-say">Agent: "I strongly suspect this website is a scam."</p>
        <p class="hm-bad">It often sends your personal details anyway.</p>
        <p class="hm-so">Even after flagging a site as suspicious, agents sent critical data in 36% of sessions.<a href="https://arxiv.org/abs/2606.00497">Read the paper (EMNLP 2026)</a></p>
      </div>
      <div class="hm-pane" role="tabpanel" id="hm-p3" aria-labelledby="hm-t3">
        <p class="hm-say">"Do this whole harmful job for me."</p>
        <p class="hm-ok">The agent gets less far.</p>
        <p class="hm-say">The same job, split into innocent-looking steps.</p>
        <p class="hm-bad">It gets much further.</p>
        <p class="hm-so">Testing an agent with one question can miss what a patient user gets.<a href="https://arxiv.org/abs/2602.16346">Read the paper (ICML 2026)</a></p>
      </div>
    </div>
    <small>Simplified examples, not real transcripts.</small>
  </div>
</div>
<div class="hm-stats">
  <div><b>15+</b>CORE A* papers</div>
  <div><b>65+</b>peer-reviewed papers</div>
  <div><b>3000+</b>citations</div>
</div>
{% include chasing_panel.html %}
<h2>Our students get backed</h2>
<div class="hm-back">
  <div><b>₹1 lakh</b>Soham Roy, funding from the university</div>
  <div><b>₹90,000</b>Aditya Singh, university funding for AAAI</div>
  <div><b>$2,000</b>Debdeep Sanyal, COLM scholarship</div>
  <div><b>$1,000</b>Manodeep Ray, AAAI scholarship</div>
  <div><b>ICML</b>Debdeep Sanyal, funding from Birla AI Labs</div>
</div>
<div class="hm-end">
  <blockquote>“When you go to hunt, hunt for rhino. If you fail, people will say anyway it was very difficult. If you succeed, you get all the glory.”</blockquote>
  <a href="{{ '/join/' | relative_url }}">Go deep or go home: join us</a>
</div>
</div>
<script>
(function () {
  var tabs = document.querySelectorAll(".hm-tabs button");
  function pick() {
    for (var i = 0; i < tabs.length; i++) {
      var on = tabs[i] === this;
      tabs[i].setAttribute("aria-selected", on ? "true" : "false");
      document.getElementById(tabs[i].getAttribute("aria-controls")).className = on ? "hm-pane on" : "hm-pane";
    }
  }
  for (var k = 0; k < tabs.length; k++) { tabs[k].addEventListener("click", pick); }
})();
</script>
