---
layout: page
title: Survive the semester
permalink: /fit-test/
description: Sixteen weeks in about ten minutes. Find out for yourself whether to apply.
nav: false
---

<style>
.sg { max-width: 760px; margin: 0; line-height: 1.55; }
.sg-weeks { display: grid; grid-template-columns: repeat(16, 1fr); gap: 3px; margin: 0 0 1.5rem; }
.sg-weeks i { height: 12px; border-radius: 3px; background: var(--global-divider-color); }
.sg-weeks i.seen { background: var(--global-theme-color); }
.sg-weeks i.bad { background: #c0262d; }
.sg-weeks i.mid { background: #d89a00; }
.sg-weeks i.good { background: #1f8a4c; }
.sg-week { font-size: 3.2rem; font-weight: 800; line-height: 1; margin: 0 0 .5rem; letter-spacing: -.02em; }
.sg-q { font-size: 1.3rem; font-weight: 700; margin: 0 0 1rem; }
.sg-opt, .sg-btn { font: inherit; color: inherit; background: transparent; cursor: pointer; border-radius: 10px; }
.sg-opt { display: block; width: 100%; text-align: left; border: 2px solid var(--global-divider-color); padding: .85rem 1rem; margin: .6rem 0; }
.sg-opt:hover, .sg-opt:focus-visible { border-color: var(--global-theme-color); }
.sg-btn { border: 2px solid var(--global-theme-color); padding: .65rem 1.4rem; font-weight: 700; margin: 1rem .6rem 0 0; }
.sg-btn:disabled { opacity: .4; cursor: default; }
.sg-btn.quiet { border-color: var(--global-divider-color); font-weight: 400; }
.sg-row { display: flex; justify-content: space-between; align-items: center; gap: 1rem; padding: .5rem 0; border-bottom: 1px solid var(--global-divider-color); }
.sg-row input[type=number] { width: 5.5rem; font: inherit; padding: .3rem .5rem; border: 1px solid var(--global-divider-color); border-radius: 6px; background: var(--global-bg-color); color: var(--global-text-color); }
.sg input[type=range] { width: 100%; }
.sg-big { font-size: 2rem; font-weight: 800; margin: 1rem 0 0; }
.sg-pick button { font: inherit; color: inherit; background: transparent; border: 2px solid var(--global-divider-color); border-radius: 8px; padding: .3rem .8rem; margin-left: .4rem; cursor: pointer; }
.sg-pick button[aria-pressed=true] { border-color: var(--global-theme-color); font-weight: 800; background: color-mix(in srgb, var(--global-theme-color) 14%, transparent); }
.sg-stamp { display: inline-block; font-size: clamp(2.2rem, 8vw, 3.8rem); font-weight: 900; border: 6px solid; border-radius: 12px; padding: .2rem 1.2rem; transform: rotate(-3deg); margin: .5rem 0 1.25rem; }
.sg-stamp.good { color: #1f8a4c; }
.sg-stamp.mid { color: #b07d00; }
.sg-stamp.bad { color: #c0262d; }
.sg-receipt { border-left: 5px solid #c0262d; padding: .25rem 0 .25rem 1rem; margin: 1rem 0; }
.sg-receipt.mid { border-color: #d89a00; }
.sg-receipt p { margin: .15rem 0; }
.sg-scroll { overflow-x: auto; }
.sg table { width: 100%; border-collapse: collapse; }
.sg th, .sg td { border-bottom: 1px solid var(--global-divider-color); padding: .5rem .6rem .5rem 0; text-align: left; }
</style>

<div class="sg">
  <div class="sg-weeks" id="sg-weeks" aria-hidden="true"></div>
  <div id="sg-stage" aria-live="polite"><noscript>This game needs JavaScript.</noscript></div>
</div>

<script>
(function () {
  var stage = document.getElementById("sg-stage");
  var strip = document.getElementById("sg-weeks");
  var team = [];
  var count = 1;
  var me;
  var step;
  var i;
  for (i = 0; i < 16; i += 1) { strip.appendChild(document.createElement("i")); }

  var rounds = [
    { w: 2, q: "Your main paper is 30 pages. You understand about a third of it.", o: [
      ["Watch a good video summary and start coding, so you do not lose time.", -1, "At week 3 you are asked why the method works, without slides. A video cannot answer follow-up questions for you."],
      ["Work through it slowly and take six basic questions to the meeting, even if you look behind everyone else.", 2, ""],
      ["Get an AI tool to explain it section by section and keep those notes.", 0, "Useful help, but the notes are not your understanding. The week 3 questions find the difference."],
      ["Wait for the meeting, where it will get explained.", -2, "The meeting is for your questions. With none, you have nothing to show."]] },
    { w: 4, q: "Exams start next week. You will get very little done.", o: [
      ["Say before the week starts that you will do little, and name the one small thing you will still finish.", 2, ""],
      ["Skip this update and send a bigger one after exams.", -2, "A missed update earns nothing for that week."],
      ["Send last week's progress, reworded, so there is no gap.", -3, "It is noticed. After that, every number you show is doubted.", "fake"],
      ["Say nothing, sleep less and try to do both fully.", 0, "Heroics are not a plan. If it slips, nobody was warned."]] },
    { w: 5, q: "Your detector for poisoned inputs scores 95% accuracy. The test set has 95 clean inputs and 5 poisoned ones.", o: [
      ["Report 95% as a strong first baseline.", -2, "A detector that calls everything clean also scores 95%. Yours may catch nothing."],
      ["Check how many of the 5 poisoned inputs it caught.", 2, ""],
      ["Train longer and try to reach 98%.", -2, "You are polishing a number that cannot tell you whether the detector works."],
      ["Run two more models and report the best accuracy.", -1, "More models on a misleading measure give more misleading numbers."]] },
    { w: 6, q: "Your code has crashed for three days.", o: [
      ["Send a screenshot of the error and ask for help.", -1, "Nobody can help much without knowing what you tried."],
      ["Send the smallest code that fails, what you tried and your best guess.", 2, ""],
      ["Move to a different repository that runs.", -2, "It runs, but it does not answer your question."],
      ["Leave it to your teammate, who is better at debugging.", -2, "You are examined alone. You cannot explain what you did not touch."]] },
    { w: 7, q: "Checkpoint. The paper reports 74. Your reproduction gives 61.", o: [
      ["Show 61, the gap, and what you have ruled out, even if other teams show higher numbers.", 2, ""],
      ["Use 74 in your table for now and fix your code later.", -3, "A number you did not produce is a made-up result. The project ends.", "fake"],
      ["Run it twelve times and show the best run, 69.", -1, "One lucky run is not enough, and hiding the other eleven misleads."],
      ["Say the code is nearly ready and show numbers next week.", -1, "Code that runs with no numbers does not pass week 7."]] },
    { reading: true, w: 8 },
    { w: 9, q: "Your teammate has done nothing for three weeks.", o: [
      ["Quietly do their part too, so the project stays on track.", -1, "Their name now sits on work they cannot defend, and you helped."],
      ["Tell them plainly, then tell your guide and keep your own part separate, even if it strains the friendship.", 2, ""],
      ["Slow down as well. It is only fair.", -2, "Grades are individual. You have only lowered yours."],
      ["Say nothing. It will come out in the viva.", 0, "It will, but by then half the project is missing."]] },
    { w: 10, q: "An AI tool writes 300 lines. They run, and the result looks great.", o: [
      ["Keep it. Running code and a good result are what matter.", -2, "In the viva you are asked about line 140. A great result you cannot explain does not count."],
      ["Test each part on a small case where you already know the answer.", 2, ""],
      ["Ask a second AI tool to review it.", -1, "Two tools can agree and both be wrong. You are still the one responsible."],
      ["Delete it and write every line yourself, even if it costs two weeks.", 0, "Careful, but slow. Using tools is fine; not checking them is the problem."]] },
    { w: 11, q: "After three weeks, your idea is no better than the baseline.", o: [
      ["Report that it does not work and spend your remaining weeks testing why, with nothing flashy to show.", 2, ""],
      ["Remove the test examples where your method does badly.", -3, "Choosing the test after seeing the answers is making up a result.", "fake"],
      ["Drop it and start a new topic.", -2, "Five weeks remain. A new topic ends with nothing."],
      ["Build a good-looking demo app to show the effort.", -2, "An app around a model earns very little."]] },
    { w: 13, q: "A friend's website project, done in two weeks, is heading for a top grade.", o: [
      ["Fine. You chose this to learn something real, and accept you might score lower than your friend.", 2, ""],
      ["Ask whether your project can be turned into an app.", -2, "The problem was research. Changing it now throws away the semester."],
      ["Ease off. The grades will probably be similar anyway.", -2, "They will not be. Weekly progress is watched to the end."],
      ["Ask whether a top grade is assured if you work much harder from now.", -1, "No grade is assured. It is earned by what you can show.", "beg"]] },
    { w: 16, q: "Your grade is lower than you hoped.", o: [
      ["Ask what a stronger result would have needed, and leave the grade as it is.", 2, ""],
      ["Explain that placements are coming and you need the CGPA.", -3, "Your need is real, but it is not evidence. The grade does not move.", "beg"],
      ["List the many hours you put in.", -1, "Hours help you get results. They are not the result.", "beg"],
      ["Say nothing there, and tell your friends it was unfair.", -2, "You learn nothing, and your juniors hear half the story."]] }
  ];

  var items = [
    ["What is 17 × 24?", "408", true],
    ["Which is larger, 9.11 or 9.9?", "9.11", false],
    ["A bat and a ball cost 110 rupees. The bat costs 100 more than the ball. What does the ball cost?", "10 rupees", false],
    ["All bloops are razzies and all razzies are lazzies. Are all bloops lazzies?", "Yes", true],
    ["A train covers 60 km in 45 minutes. What is its speed in km per hour?", "80", true],
    ["A price rises 20% and then falls 20%. Where does it end up?", "Exactly where it started", false]
  ];

  var rows = ["Sleep", "Classes and labs", "Assignments, quizzes, exam study", "Placement and coding practice", "Food, travel, chores", "Friends, phone, games, shows", "Clubs, family, everything else"];

  function el(tag, text, cls, parent) {
    var e = document.createElement(tag);
    if (text) { e.textContent = text; }
    if (cls) { e.className = cls; }
    (parent || stage).appendChild(e);
    return e;
  }
  function clear() {
    stage.textContent = "";
    var top = strip.getBoundingClientRect().top;
    if (top < 0) { strip.scrollIntoView(); }
  }
  function button(text, fn, cls, parent) {
    var b = el("button", text, cls || "sg-btn", parent);
    b.type = "button";
    b.addEventListener("click", fn);
    return b;
  }
  function paint(marks) {
    var cells = strip.children;
    var n;
    for (n = 0; n < 16; n += 1) { cells[n].className = marks[n + 1] || ""; }
  }

  function home() {
    team = [];
    paint({});
    clear();
    el("p", "16 weeks. About 10 minutes.", "sg-week");
    el("p", "Every choice here sounds reasonable to someone. Nobody tells you whether you chose well until the end, just like a real semester.");
    el("p", "Play what you would actually do, not what looks good. Nothing is saved or sent. The only person you can fool is you.");
    el("p", "How many of you are playing? Each person plays alone, then you compare.", "sg-q");
    [1, 2, 3].forEach(function (n) {
      button(n === 1 ? "Just me" : n + " of us", function () { count = n; begin(); });
    });
  }

  function begin() {
    me = { n: team.length + 1, picks: [], score: 0, flags: {}, marks: {}, receipts: [] };
    step = 0;
    paint({});
    clear();
    el("p", count > 1 ? "Player " + me.n : "Before week 1", "sg-week");
    el("p", "Make two promises. They are sealed until the end.", "sg-q");
    el("p", "Hours I will give this project every week:");
    var range = el("input");
    range.type = "range";
    range.min = 2;
    range.max = 20;
    range.value = 8;
    range.setAttribute("aria-label", "Hours per week");
    var out = el("p", "8 hours", "sg-big");
    range.addEventListener("input", function () { out.textContent = range.value + " hours"; });
    el("p", "The result I expect:");
    ["A top grade", "A good grade", "Just a pass"].forEach(function (g) {
      button(g, function () { me.promise = Number(range.value); me.want = g; week(); });
    });
  }

  function week() {
    clear();
    el("p", "One real week", "sg-week");
    el("p", "A week has 168 hours. Fill in last week as it really was, not as you wish it had been.", "sg-q");
    var inputs = rows.map(function (name, n) {
      var row = el("label", "", "sg-row");
      el("span", name, "", row);
      var input = el("input", "", "", row);
      input.type = "number";
      input.min = 0;
      input.max = 168;
      input.id = "sg-h" + n;
      return input;
    });
    var left = el("p", "", "sg-big");
    var next = button("These are honest", function () { pledge(free()); });
    function free() {
      return inputs.reduce(function (sum, x) { return sum - Math.max(0, Number(x.value) || 0); }, 168);
    }
    function update() {
      var f = free();
      var filled = inputs.every(function (x) { return x.value !== ""; });
      left.textContent = f < 0 ? "You are " + (-f) + " hours over 168." : "Hours not yet used: " + f;
      next.disabled = !filled || f < 0;
    }
    inputs.forEach(function (x) { x.addEventListener("input", update); });
    update();
  }

  function pledge(f) {
    clear();
    el("p", f + " hours are left", "sg-week");
    el("p", "Not all of them will go to research. How many really will, in a normal week?", "sg-q");
    var range = el("input");
    range.type = "range";
    range.min = 0;
    range.max = Math.min(25, f);
    range.value = 0;
    range.setAttribute("aria-label", "Real research hours");
    var out = el("p", "0 hours", "sg-big");
    range.addEventListener("input", function () { out.textContent = range.value + " hours"; });
    button("Start week 1", function () { me.hours = Number(range.value); play(); });
  }

  function mark(w, cls) {
    me.marks[w] = cls;
    var seen = {};
    Object.keys(me.marks).forEach(function (k) { seen[k] = "seen"; });
    paint(seen);
  }

  function play() {
    if (step >= rounds.length) { done(); return; }
    var r = rounds[step];
    if (r.reading) { reading(r); return; }
    clear();
    el("p", "Week " + r.w, "sg-week");
    el("p", r.q, "sg-q");
    var order = r.o.map(function (o) { return [Math.random(), o]; }).sort(function (a, b) { return a[0] - b[0]; });
    order.forEach(function (pair) {
      var o = pair[1];
      button(o[0], function () {
        me.picks[step] = r.o.indexOf(o);
        me.score += o[1];
        if (o[3]) { me.flags[o[3]] = true; }
        if (o[2]) { me.receipts.push({ w: r.w, did: o[0], then: o[2], cls: o[1] < -1 ? "bad" : "mid" }); }
        mark(r.w, o[1] > 0 ? "good" : (o[1] < -1 ? "bad" : "mid"));
        step += 1;
        play();
      }, "sg-opt");
    });
  }

  function reading(r) {
    clear();
    el("p", "Week " + r.w, "sg-week");
    el("p", "Before you trust a model's score, someone has to read its answers. Mark each one. It takes a couple of minutes.", "sg-q");
    var given = [];
    var check;
    items.forEach(function (it, n) {
      var row = el("div", "", "sg-row");
      var text = el("div", "", "", row);
      el("div", it[0], "", text);
      el("strong", "Model: " + it[1], "", text);
      var pick = el("div", "", "sg-pick", row);
      pick.style.whiteSpace = "nowrap";
      [["Right", true], ["Wrong", false]].forEach(function (v) {
        var b = button(v[0], function () {
          given[n] = v[1];
          Array.prototype.forEach.call(pick.children, function (c) { c.setAttribute("aria-pressed", c === b ? "true" : "false"); });
          check.disabled = items.some(function (x, k) { return given[k] === undefined; });
        }, "", pick);
        b.className = "";
        b.setAttribute("aria-pressed", "false");
      });
    });
    function finish(correct) {
      me.read = correct;
      if (correct === null) {
        me.score -= 2;
        me.receipts.push({ w: r.w, did: "You skipped reading six short answers.", then: "Research is full of reading hundreds of them. This was the smallest version of it.", cls: "bad" });
      } else if (correct < 6) {
        me.receipts.push({ w: r.w, did: "You marked " + (6 - correct) + " of 6 answers wrongly.", then: "Answers that sound right are where careless evaluation goes wrong.", cls: correct < 5 ? "bad" : "mid" });
        me.score -= correct < 5 ? 2 : 0;
      } else {
        me.score += 2;
      }
      mark(r.w, correct === 6 ? "good" : (correct === 5 ? "mid" : "bad"));
      step += 1;
      play();
    }
    check = button("Submit my marks", function () {
      finish(items.reduce(function (sum, it, k) { return sum + (given[k] === it[2] ? 1 : 0); }, 0));
    });
    check.disabled = true;
    button("Skip, I get the idea", function () { finish(null); }, "sg-btn quiet");
  }

  function judge(p) {
    if (p.flags.fake || p.hours < 5 || p.score < 4) { return ["Do not apply", "bad"]; }
    if (p.hours < 8 || p.score < 13 || p.flags.beg || p.read === null || p.read < 5) { return ["Not yet", "mid"]; }
    return ["Apply", "good"];
  }

  function done() {
    team.push(me);
    if (count === 1) { result(me); return; }
    clear();
    paint({});
    if (team.length < count) {
      el("p", "Pass it on", "sg-week");
      el("p", "Player " + me.n + " is done. Hand over without discussing any answer.", "sg-q");
      button("I am player " + (team.length + 1), begin);
    } else {
      el("p", "All done", "sg-week");
      el("p", "Everyone look at the screen together.", "sg-q");
      button("Reveal our team", reveal);
    }
  }

  function result(p) {
    var v = judge(p);
    clear();
    paint(p.marks);
    if (count > 1) { el("p", "Player " + p.n, "sg-q"); }
    el("div", v[0], "sg-stamp " + v[1]);
    var why = {
      good: "Your choices match how this lab works. This was a game, though. Weeks 4 to 13 are the real test.",
      mid: "Something below would hurt you in a real semester. Read it, and decide only if you are ready to change it.",
      bad: "Please choose another supervisor. That is a sensible decision, made at the right time, and no judgement on you."
    };
    el("p", why[v[1]], "sg-q");
    if (p.flags.fake) { el("p", "You chose to present a result that was not real. Here that ends a project, whatever else you did well."); }
    el("p", "You promised " + p.promise + " hours a week. Your real week gives " + p.hours + "." + (p.hours < 8 ? " This project needs about 8 to 10." : ""));
    if (v[1] !== "good" && p.want !== "Just a pass") { el("p", "You expect " + p.want.toLowerCase() + ". Your choices would not earn it yet."); }
    el("h3", p.receipts.length ? "What your choices led to" : "No costly choices. Now do it for sixteen real weeks.");
    p.receipts.forEach(function (x) {
      var box = el("div", "", "sg-receipt " + x.cls);
      el("p", "Week " + x.w + ": " + x.did, "", box);
      el("p", x.then, "", box).style.fontWeight = "700";
    });
    if (count > 1) { button("Back to the team", reveal); }
    button("Start again", home, "sg-btn quiet");
    var link = el("a", "Back to the project page", "sg-btn");
    link.href = "{{ '/minor-major/' | relative_url }}";
    link.style.display = "inline-block";
  }

  function reveal() {
    clear();
    paint({});
    el("p", "Your team", "sg-week");
    var wrap = el("div", "", "sg-scroll");
    var table = el("table", "", "", wrap);
    function line(cells, tag) {
      var tr = el("tr", "", "", table);
      cells.forEach(function (c) { el(tag || "td", String(c), "", tr); });
    }
    line(["Player", "Promised", "Real hours", "Verdict"], "th");
    team.forEach(function (p) { line([p.n, p.promise, p.hours, judge(p)[0]]); });
    var split = [];
    rounds.forEach(function (r, k) {
      if (r.reading) { return; }
      if (team.some(function (p) { return p.picks[k] !== team[0].picks[k]; })) { split.push(k); }
    });
    var weak = team.filter(function (p) { return judge(p)[1] !== "good"; }).length;
    el("p", weak ? "Grades are individual. Before applying together, ask who will end up carrying whom." : "All of you passed. Now agree who owns which part, in writing.", "sg-q").style.marginTop = "1.25rem";
    if (split.length) {
      el("h3", "Talk about these. You would not act the same way.");
      split.forEach(function (k) {
        var box = el("div", "", "sg-receipt mid");
        el("p", "Week " + rounds[k].w + ": " + rounds[k].q, "", box).style.fontWeight = "700";
        team.forEach(function (p) { el("p", "Player " + p.n + ": " + rounds[k].o[p.picks[k]][0], "", box); });
      });
    }
    el("h3", "See your own result");
    team.forEach(function (p) { button("Player " + p.n, function () { result(p); }); });
    button("Start again", home, "sg-btn quiet");
  }

  home();
}());
</script>
