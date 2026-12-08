---
layout: page
permalink: /people/
title: Students & Alumni
description: The students behind the work.
nav: true
nav_order: 7
---

<style>
.st h2 { font-size: 1.5rem; font-weight: 700; margin: 2.8rem 0 1rem; }
.st-gone { display: flex; flex-wrap: wrap; gap: .5rem; padding: 0; list-style: none; }
.st-gone li { border: 1px solid var(--global-theme-color); border-radius: 999px; padding: .3rem .95rem; font-weight: 700; }
.st-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0 2rem; align-items: start; }
.st-p { border-top: 3px solid var(--global-theme-color); padding: .8rem 0 1.6rem; }
.st-p h3 { font-size: 1.25rem; font-weight: 700; margin: 0 0 .2rem; }
.st-now { font-weight: 700; color: var(--global-theme-color); margin: 0 0 .2rem; }
.st-work { margin: 0 0 .6rem; }
.st-row { display: flex; flex-wrap: wrap; gap: .35rem; margin: 0 0 .5rem; }
.st-row span { border: 1px solid var(--global-divider-color); border-radius: 6px; padding: .05rem .5rem; font-size: .85rem; }
.st-row span.st-star { background: var(--global-theme-color); border-color: var(--global-theme-color); color: var(--global-bg-color); font-weight: 700; }
.st-row span.st-tag { border: 1px dashed var(--global-theme-color); }
.st details summary { cursor: pointer; font-size: .9rem; }
.st details ul { padding-left: 1.1rem; margin: .5rem 0 0; font-size: .92rem; }
.st-key { font-size: .9rem; opacity: .8; }
.st-strip { display: flex; gap: 1rem; overflow-x: auto; scroll-snap-type: x mandatory; padding-bottom: .5rem; }
.st-strip figure { flex: 0 0 min(78%, 460px); margin: 0; scroll-snap-align: start; }
.st-strip img { width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 12px; }
.st-strip figcaption { font-size: .9rem; margin-top: .3rem; }
.st-nav button { background: 0; border: 1px solid var(--global-theme-color); color: var(--global-theme-color); border-radius: 999px; padding: .25rem 1rem; margin-right: .4rem; cursor: pointer; }
.st-end { text-align: center; margin: 3rem 0 1rem; }
.st-end a { display: inline-block; background: var(--global-theme-color); color: var(--global-bg-color); border-radius: 999px; padding: .8rem 2.2rem; font-weight: 700; }
.st-end a:hover { color: var(--global-bg-color); text-decoration: none; opacity: .9; }
@media (max-width: 767px) { .st-grid { grid-template-columns: 1fr; } }
</style>

<div class="st">

<p>Led by <a href="https://murarimandal.github.io/">Dr. Murari Mandal</a>.</p>

<h2>Where our students have gone</h2>
<ul class="st-gone">
  <li>Carnegie Mellon</li><li>EPFL</li><li>University of Amsterdam</li><li>USC</li><li>Arizona State</li>
  <li>Amazon</li><li>TCS Research</li><li>InVideo</li><li>Birla AI Labs</li><li>BNP Paribas</li>
</ul>

{% assign current = site.data.students | where: "group", "current" %}
{% assign alumni = site.data.students | where: "group", "alumni" %}
{% if current.size > 0 and alumni.size > 0 %}
<h2>Current students</h2>
{% include student_grid.html people=current %}
<h2>Alumni</h2>
{% include student_grid.html people=alumni %}
{% else %}
<h2>Our students</h2>
{% include student_grid.html people=site.data.students %}
{% endif %}
<p class="st-key">Filled badges are CORE A* venues.</p>

{% if site.data.student_photos.size > 0 %}
<h2>The RespAI family</h2>
<div class="st-strip" id="st-strip">
{% for photo in site.data.student_photos %}
<figure><img src="{{ '/assets/img/family/' | append: photo.file | relative_url }}" alt="{{ photo.caption }}" loading="lazy"><figcaption>{{ photo.caption }}</figcaption></figure>
{% endfor %}
</div>
<p class="st-nav"><button type="button" data-d="-1">Previous</button><button type="button" data-d="1">Next</button></p>
<script>
(function () {
  var s = document.getElementById("st-strip");
  var b = document.querySelectorAll(".st-nav button");
  for (var i = 0; i < b.length; i++) {
    b[i].addEventListener("click", function () {
      s.scrollBy({ left: Number(this.getAttribute("data-d")) * s.clientWidth * 0.8, behavior: "smooth" });
    });
  }
})();
</script>
{% endif %}

<p class="st-end"><a href="{{ '/join/' | relative_url }}">Your name could be here: join us</a></p>

</div>
