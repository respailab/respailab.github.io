---
layout: page
title: Minor/Major Projects
permalink: /minor-major/
description: Research projects in AI for KIIT students. Not an easy grade.
nav: true
nav_order: 6
---

<style>
.mm { line-height: 1.6; }
.mm h2 { margin-top: 3rem; }
.mm-lead { font-size: 1.7rem; font-weight: 700; line-height: 1.3; margin: .5rem 0 1rem; }
.mm-fit { border: 2px solid var(--global-theme-color); border-radius: 12px; padding: 1rem 1.25rem; }
.mm-fit label { display: flex; gap: .75rem; align-items: baseline; margin: .55rem 0; cursor: pointer; }
.mm-verdict { border-top: 1px solid var(--global-divider-color); padding-top: .75rem; margin: .75rem 0 0; font-weight: 700; }
.mm-two { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem; margin: 1rem 0; }
.mm-two > div { border: 1px solid var(--global-divider-color); border-radius: 12px; padding: 1rem 1.25rem; }
.mm-two > div.good { border: 2px solid var(--global-theme-color); }
.mm-two p { margin: .35rem 0; }
.mm table { width: 100%; border-collapse: collapse; }
.mm th, .mm td { border-bottom: 1px solid var(--global-divider-color); padding: .6rem .75rem .6rem 0; vertical-align: top; text-align: left; }
.mm-gates { list-style: none; padding: 0; margin: 1rem 0; display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: .75rem; }
.mm-gates li { border-top: 5px solid var(--global-theme-color); padding-top: .6rem; }
.mm-gates strong, .mm-gates span { display: block; }
.mm-gates span { margin-top: .5rem; opacity: .75; font-size: .92em; }
.mm-ladder { list-style: none; padding: 0; margin: 1rem 0; }
.mm-ladder li { display: grid; grid-template-columns: 7.5rem 1fr; gap: 1rem; border: 1px solid var(--global-divider-color); border-left: 8px solid var(--global-theme-color); border-radius: 8px; padding: .7rem 1rem; margin: .5rem 0; }
.mm-ladder li:first-child { border: 2px solid var(--global-theme-color); border-left-width: 8px; }
.mm-ladder li:nth-child(2) { border-left-color: color-mix(in srgb, var(--global-theme-color) 65%, transparent); }
.mm-ladder li:nth-child(3) { border-left-color: color-mix(in srgb, var(--global-theme-color) 30%, transparent); }
.mm-ladder li:nth-child(4) { border-left-color: var(--global-divider-color); }
.mm-cta { display: inline-block; border: 2px solid var(--global-theme-color); border-radius: 8px; padding: .6rem 1.2rem; font-weight: 700; margin: .5rem .5rem .5rem 0; }
.mm-two ul { margin: .35rem 0 0; padding-left: 1.2rem; }
.mm a.mm-play { display: block; text-align: center; background: var(--global-theme-color); color: var(--global-bg-color); border-radius: 18px; padding: 2rem 1.25rem; margin: 2rem 0; text-decoration: none; box-shadow: 0 10px 30px color-mix(in srgb, var(--global-theme-color) 35%, transparent); }
.mm a.mm-play:hover, .mm a.mm-play:focus-visible { color: var(--global-bg-color); text-decoration: none; filter: brightness(1.1); outline: 3px solid var(--global-text-color); outline-offset: 3px; }
.mm-play span, .mm-play b { display: block; color: var(--global-bg-color); }
.mm-play span { font-size: 1.15rem; font-weight: 700; }
.mm-play b { font-size: clamp(2rem, 7vw, 3.4rem); line-height: 1.1; margin: .5rem 0; font-weight: 900; }
</style>

<div class="mm">

<p class="mm-lead">This is not an easy grade. It is a semester of learning modern AI properly and contributing something real.</p>

<p>I give you the problem. You build your base in large language models and reinforcement learning, show progress every week, and produce a result or a dataset that did not exist before.</p>

<a class="mm-play" href="{{ '/fit-test/' | relative_url }}"><span>Before you apply, check for yourself whether this is for you</span><b>&#9654; Play the game</b><span>Survive the semester: 10 minutes, alone or with your team</span></a>

<h2>Before anything else: is this for you?</h2>

<div class="mm-two">
  <div class="good">
    <strong>I am a good fit if you</strong>
    <ul><li>want to know why AI behaves as it does</li><li>know Python and will learn the rest quickly</li><li>can work steadily every week</li><li>can say "it did not work" and find out why</li></ul>
  </div>
  <div>
    <strong>Please look elsewhere if you</strong>
    <ul><li>want to build a website or an app</li><li>mainly need the credits</li><li>want a guaranteed grade or publication</li><li>plan to start just before the review</li></ul>
  </div>
</div>

<p>Now check yourself. A high CGPA or past research is not required.</p>

<div class="mm-fit" id="mm-fit">
  <label><input type="checkbox"> I want to understand how AI works, not only call an API.</label>
  <label><input type="checkbox"> I know Python, and I will study LLMs and RL outside class.</label>
  <label><input type="checkbox"> I can give about 8 to 10 hours every week, including exam months.</label>
  <label><input type="checkbox"> I will show my work every week, including what failed.</label>
  <label><input type="checkbox"> I accept that a high grade is earned and never promised.</label>
  <p class="mm-verdict" id="mm-verdict" aria-live="polite">Tick only what is true. Fewer than four ticks: please choose another supervisor.</p>
</div>

<h2>The problems</h2>

<p>I give the problems. Send me three IDs from the problem list in order of preference, and I assign one. The list covers AI safety and alignment, new kinds of models, open frontier questions, science, scientific discovery, mental health and dataset creation.</p>

<p>A dataset problem is a full research project. It needs written labelling rules, a check that two people label the same way, results from models on the data, and a datasheet saying how it was made. Collecting or generating rows is not enough.</p>

<p><a class="mm-cta" href="https://docs.google.com/spreadsheets/d/1DYKUr65UWAYJn2pe4tqeq0X1h56OJKJh5nJ4ZQZUqHA/edit?gid=1575578933#gid=1575578933">See the list of problems</a></p>

<h2>Every week, from every member</h2>

<p>Before our weekly meeting, each student sends their own update: what was done, with proof; what was learned; what failed; and one target for next week.</p>

<div class="mm-two">
  <div>
    <strong>Does not count</strong>
    <p>"Read some papers and tried fine-tuning. Getting errors. Will continue next week."</p>
  </div>
  <div class="good">
    <strong>Counts (an invented example)</strong>
    <p><em>Done:</em> fine-tuned a 1B model on 2,000 examples; code and plot linked.</p>
    <p><em>Learned:</em> why LoRA trains only a small part of the weights.</p>
    <p><em>Failed:</em> loss fell but test answers got worse. I read 30 of them; most are copied formats.</p>
    <p><em>Next:</em> remove format cues and compare on 200 test items.</p>
  </div>
</div>

<p>A missed update earns nothing for that week. If you cannot work in a week, tell me before it, not after.</p>

<h2>What you will learn</h2>

<p>You study this alongside your problem. Each step ends with something you show, not a certificate.</p>

<table>
  <tr><th>Learn</th><th>Prove it</th></tr>
  <tr><td><strong>How an LLM works</strong><br><a href="https://karpathy.ai/zero-to-hero.html">Zero to Hero</a> and our <a href="{{ '/llm-101.respailab.github.io/' | relative_url }}">LLM course</a></td><td>Train a small GPT you wrote and explain each part</td></tr>
  <tr><td><strong>Fine-tuning</strong><br><a href="https://arxiv.org/abs/2106.09685">LoRA paper</a></td><td>Fine-tune an open model and test it on data it has not seen</td></tr>
  <tr><td><strong>Reinforcement learning</strong><br><a href="http://incompleteideas.net/book/the-book-2nd.html">Sutton and Barto</a>, <a href="https://spinningup.openai.com">Spinning Up</a></td><td>Write a policy-gradient agent and show learning over several seeds</td></tr>
  <tr><td><strong>RLHF and post-training</strong><br><a href="https://rlhfbook.com/">RLHF Book</a>, <a href="https://arxiv.org/abs/2305.18290">DPO paper</a></td><td>Run DPO on a small model and find one way it goes wrong</td></tr>
  <tr><td><strong>Honest evaluation</strong><br>The papers for your problem</td><td>Report baselines, variation across runs and failures you read yourself</td></tr>
</table>

<h2>Four checkpoints</h2>

<ol class="mm-gates">
  <li><strong>Week 3</strong>Your small GPT; your problem and its main paper explained without slides.<span>Not enough: a summary read from slides.</span></li>
  <li><strong>Week 7</strong>A measured baseline, or a first dataset version with labelling rules.<span>Not enough: code that runs with no numbers.</span></li>
  <li><strong>Week 11</strong>A new result with fair comparisons, or a checked dataset with model results.<span>Not enough: one lucky run.</span></li>
  <li><strong>End</strong>Paper, code or data others can use, and an individual viva.<span>Not enough: anything you cannot explain.</span></li>
</ol>

<p>Missing a checkpoint lowers the best grade you can still get.</p>

<h2>How grades are decided</h2>

<ul class="mm-ladder">
  <li><strong>Top grade</strong>Something a researcher outside KIIT would care about, which holds up when checked.</li>
  <li><strong>Good grade</strong>A solid reproduction plus your own extension, honestly reported.</li>
  <li><strong>Low grade</strong>Checkpoints met late or barely, with little of your own.</li>
  <li><strong>Fail</strong>Little regular work, work you cannot explain, or made-up or copied results.</li>
</ul>

<p>A negative result can earn a top grade if the question was good and the testing careful. Made-up or copied results end the project. A paper acceptance is not required, because review takes longer than a semester.</p>

<h2>Using AI tools</h2>

<p>Use them to learn and to code faster. You are responsible for every line, number, label and citation, and you must be able to explain each one. Do not use a model to label a dataset unless that is part of the agreed method.</p>

<h2>What you can expect from me</h2>

<ul>
  <li>A problem worth working on</li>
  <li>A weekly meeting and honest feedback, early enough to act on</li>
  <li>Co-authorship and credit according to what each person contributed</li>
</ul>

<h2>What you leave with</h2>

<p>A working base in LLMs and RL, a paper-style manuscript, code or data others can use, and the experience of defending a result.</p>

<p><a class="mm-cta" href="https://docs.google.com/spreadsheets/d/1DYKUr65UWAYJn2pe4tqeq0X1h56OJKJh5nJ4ZQZUqHA/edit?gid=1575578933#gid=1575578933">See the list of problems</a></p>

</div>

<script>
(function () {
  var box = document.getElementById("mm-fit");
  var out = document.getElementById("mm-verdict");
  box.addEventListener("change", function () {
    var n = box.querySelectorAll("input:checked").length;
    out.textContent = n >= 4 ? n + " of 5. This may suit you. Read on." : n + " of 5. Below four, please choose another supervisor.";
  });
}());
</script>
